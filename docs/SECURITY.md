# Secure the IBM VPC File Pool CSI driver and report flaws

Report a vulnerability in the IBM VPC File Pool CSI driver, see which versions get security fixes, and learn how the driver and its cluster are hardened.

![Diagram: in the cluster, the storage-secret-sidecar injects the IBM Cloud API key into the controller, which runs non-root with least-privilege RBAC and calls the VPC API with that key. The node agent runs as root and mounts the VPC file share over unencrypted NFS on TCP port 2049, which a security group restricts. The replication receiver checks a bearer token.](images/security.drawio.svg)

[Download the diagram](images/security.drawio.svg) to open and edit it in draw.io.

Bold labels are security controls described in this page. The grey label is the VPC API that the controller calls.

1. Secret isolation: the API key never reaches a ConfigMap or a PVC annotation (section "Security Design").
2. The controller runs non-root with leader election, least-privilege RBAC and path validation (section "Security Design").
3. The node agent needs root to mount NFS (section "Pod Security Standards").
4. A security group limits the share's mount target to TCP 2049, and NFS is not encrypted in transit (sections "VPC Security Groups" and "NFS Encryption in Transit").
5. The replication receiver checks a bearer token (section "Replication Receiver Transport").

## Terms used in this page

- **SCC**: SecurityContextConstraints, the OpenShift object that decides which security settings a pod may use.
- **RBAC**: role-based access control, the Kubernetes rules that decide which objects a service account may read or change.
- **root_squash**: an NFS setting that maps the client's root user to an unprivileged user on the server.
- **Mount target**: the IP address in the VPC from which a node mounts a file share.
- **Receiver**: the pod in a destination cluster that accepts replicated data from a source cluster.
- **Feature gate**: a switch in KubeVirt that turns an optional feature on for the whole cluster.

## Supported Versions

Security fixes go into the next release, on the latest minor version only. Earlier versions get no fixes: upgrade to the latest release to receive one. The [changelog](../CHANGELOG.md) names the latest release; at the time of writing it is v0.19.5.

| Version | Supported |
|---------|-----------|
| Latest minor version (v0.19.x) | Yes |
| Earlier versions (v0.18.x and earlier) | No |

Table 1. Which versions receive security fixes.

## Reporting a Vulnerability

Report security vulnerabilities in private. A public GitHub issue exposes them before a fix exists.

To report a vulnerability:

1. **GitHub Private Advisory** (preferred) — go to the repository's **Security** tab and click **Report a vulnerability** to open a private advisory.
2. **Email** — send details to the repository maintainers. Include a description of the vulnerability, steps to reproduce, and the potential impact.

You receive an acknowledgment within 48 hours. We will work with you to understand the issue and coordinate a fix before any public disclosure.

## Security Design

The IBM VPC File Pool CSI Driver incorporates several security properties by design:

- **Leader election** — the controller uses controller-runtime leader election to prevent concurrent instances from corrupting pool state. Only one controller actively reconciles at a time.
- **Path validation** — all subdirectory operations validate paths against `^/pvcs/pvc-[a-f0-9-]{36}$` and reject directory traversal attempts (`..`, symlinks outside the share root). This prevents a malicious PVC name from escaping the share directory.
- **No secrets in logs** — API keys, tokens, and credentials are never logged. Share IDs, mount target IPs, and pool names are logged for debugging.
- **Soft NFS mounts by default** — mount options default to `soft,timeo=600,retrans=3`. Custom StorageClass mount flags are merged with (not replaced by) these safe defaults, so `soft` is always present unless explicitly overridden with `hard`. This prevents accidental removal of the `soft` safety net.
- **Webhook cert isolation** — webhook TLS certificate secret volumes use `defaultMode: 0400`, restricting private key access to the owner (the controller container).
- **RBAC least-privilege** — the controller ServiceAccount has only the permissions required to watch/update FileSharePool and SubVolume CRs, read ConfigMaps for VPC config, and manage PV/PVC objects. The node agent ServiceAccount is further restricted to node-level operations.
- **Secret isolation** — on managed ROKS/ROVS/IKS clusters, IBM Cloud API keys are injected by the `storage-secret-sidecar` and never stored in user-accessible ConfigMaps or PVC annotations.

## Hardening the network

Three measures protect NFS traffic between worker nodes and the file shares: the encryption status of the transport, a network policy and a security group.

### NFS Encryption in Transit

IBM documents two ways to encrypt NFS traffic between a compute host and a file share: IPsec for zonal shares and TLS through stunnel for regional shares ([IBM, Encryption in transit](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit)). The [Mount Helper utility](https://cloud.ibm.com/docs/vpc?topic=vpc-fs-mount-helper-utility) sets up either one on the compute host, and IBM lists RHCOS 4.1 and newer, and bare metal servers, among the hosts it supports. The driver does not run Mount Helper and mounts every share with `sec=sys`, so its NFS traffic is not encrypted in transit. Setting `spec.encryptionInTransit: true` on a pool creates the mount target with `transit_encryption` set to `user_managed`. It does not change the mount options, and the driver sets up no Kerberos, IPsec or TLS. NFS traffic between the worker nodes and the share is unencrypted. VPC network isolation and security groups limit who can reach the share. See `KNOWN-LIMITATIONS.md` for details.

### Network Policies

Restrict NFS traffic to only the worker nodes and VPC file share mount targets:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-nfs-egress
  namespace: kube-system
spec:
  podSelector:
    matchLabels:
      app: ibm-vpc-file-pool-csi-node
  policyTypes:
    - Egress
  egress:
    - ports:
        - protocol: TCP
          port: 2049
```

### VPC Security Groups

Lock down the security group attached to VPC file share mount targets:

- Allow **TCP 2049** (NFS) inbound only from the worker node subnet CIDR
- Deny all other inbound traffic to mount targets
- Review security group rules after any subnet change

## Hardening the workloads

Three areas need a decision in production: the identity each workload runs as, the transport of the replication receiver and the KubeVirt feature gate for instant VM snapshots.

### Pod Security Standards

The image runs as user 65532 by default (`USER` in the Dockerfile). The chart sets a security context on each workload; every value can be overridden (see `HELM-VALUES.md`).

| Workload | Runs as | Hardening | Why |
|----------|---------|-----------|-----|
| Controller (`csi-controller`, includes the webhooks) | non-root (65532, or the OpenShift-assigned user) | no privilege escalation, drop ALL capabilities, `runAsNonRoot`, seccomp `RuntimeDefault` | It needs no root: it talks to the Kubernetes and VPC APIs only |
| Controller sidecars | unchanged | no privilege escalation, drop ALL capabilities | Their user is left alone so the sockets they share keep working |
| Node agent (`csi-node`) | root, privileged | none; `runAsUser: 0` is explicit | It mounts NFS on the host and needs root and mount propagation |
| Node driver registrar | root, unchanged | none | It writes into the root-owned kubelet registration directory |
| Console plugin | 1001 (nginx image) | no privilege escalation, drop ALL, `runAsNonRoot`, seccomp | Already non-root |
| Replication receiver | 107 | no privilege escalation, drop ALL, `runAsNonRoot`, seccomp | 107 is required to own the VM disks |
| Hook Jobs (sidecar gate, console plugin register) | 65534 | already hardened, read-only root | Unchanged |
| Jobs the controller creates (clone, copy, replication, backup, export, restore, Kopia, rsync) | root or the QEMU user (107), set in the Job | none | They read and write the NFS share under `root_squash` and `sec=sys`, which needs root or UID 107, and the OpenShift `anyuid` SCC. Locking them down is not safe without a lab test |

Table 2. Security context of each workload

`readOnlyRootFilesystem` is not set on the controller, node agent, console plugin or receiver: it has not been tested that they write nowhere else.

The default image tag is `v` plus the chart `appVersion`, not `latest`.

### Replication Receiver Transport

The receiver's own TLS (`replicationReceiver.tls.enabled`) is **off by default**. This is a deliberate choice, not an oversight.

- On OpenShift the Route still encrypts the traffic from the source cluster: the router terminates TLS (`edge`) and refuses plain HTTP. The unencrypted part is only the hop from the router to the receiver pod inside the destination cluster.
- Turning it on needs cert-manager, and the source cluster must trust the receiver certificate (the self-signed default needs a CA Secret on the source). Making it the default would break installs that work today.
- Turn it on when the receiver is reached without an OpenShift Route (for example a LoadBalancer or Ingress that passes traffic through), or when you do not trust the destination cluster's pod network. See `CROSS-REGION-DR.md`.
- The receiver also checks a bearer token (compared in constant time, at least 32 characters) and accepts only `pvc-<uuid>` folders. It runs under its own ServiceAccount with no API token.

### KubeVirt Sidecar Feature Gate

Instant VM snapshots need the KubeVirt `Sidecar` feature gate. The Helm value `vmSnapshots.enableSidecarGate` (off by default) turns it on.

- The gate is cluster-wide. Once it is on, anyone who can create or edit a VM can add a hook sidecar container to that VM's pod with the `hooks.kubevirt.io/hookSidecars` annotation. The container runs under the namespace's normal pod security rules.
- The chart never turns the gate off, not on upgrade and not on uninstall, because VMs with instant snapshots cannot start without it.
- The hook Job that turns it on may only get and update the `HyperConverged` object named `kubevirt-hyperconverged`.
- Red Hat does not support settings made through the `kubevirt.kubevirt.io/jsonpatch` annotation.

To limit hook sidecars to the driver's own hook, add a validating admission policy that rejects any VM whose `hooks.kubevirt.io/hookSidecars` annotation names a container other than the one the driver sets.

## Browsing backups securely

Browsing a backup shows files of one namespace to a person who may be in another. The design keeps the trust small:

- **One door.** People never reach helper pods, `BackupBrowse` objects or Secrets. The backup gateway takes their own token, checks it with a token review, and checks `get backupfiles` in the claim's namespace with a SubjectAccessReview on **every** call. A refusal looks the same whether the volume exists or not.
- **A restore needs rights on both sides.** `kubectl backup restore-files` goes through the gateway, which checks, as the user and on every call, `get backupfiles` in the namespace of the backed-up claim, then `create` (and for an existing claim `update`, and `create` on pods, because writing into a claim is the same power as mounting it) on claims in the target namespace. The source right is checked first and nothing is looked up for a user without it. The gateway takes the existing claim's UID after both checks, so a claim deleted and made again is refused. A restore is shown only to the user who asked. The audit Event names the user and the paths.
- **File restore writes only what it makes.** The restore Job is the driver program, not a shell. Paths come in a file, never as arguments. The backup is read-only and read through handles that refuse links and `..`; the target is written the same way: every name is made new (`O_EXCL`, `O_NOFOLLOW`, `mkdirat`, `symlinkat`) in a folder reached one name at a time without following a link, so a link planted in a claim cannot send a write elsewhere. Nothing is written over a file, nothing is written into a claim that holds a VM disk, setuid and setgid are removed, and the claim's UID is pinned so a claim deleted and made again is refused. The Job has no service account token and keeps only the `CHOWN` and `FOWNER` capabilities. Into an existing claim it writes a hidden folder and renames it at the end.
- **Own namespace.** Helper pods and the per-session Secrets (a token and a TLS key) live in `ibm-vpc-file-pool-csi-browse`, which holds nothing else. The gateway may read Secrets only there; it has no Secret rights in the driver namespace, where the IBM Cloud API key is. The namespace is labelled Pod Security `baseline`; on OpenShift one SCC lets the helper run as root with no capability, no escalation and no host path.
- **Encrypted, pinned.** The gateway talks to a helper over TLS and trusts exactly the certificate made for that session. Another session's certificate, or any other, is refused. The user's token is never sent to the helper, and the session token is never sent to the user.
- **Read-only, no links.** The helper mounts only that volume's backup read-only, has no service account token, and never follows a symbolic link (`openat2` with `RESOLVE_BENEATH` and `NO_SYMLINKS`).
- **Bound to the session.** Everything a session makes is named by the session's UID, so a session deleted and made again with the same name cannot reach the old one's Secret or pod.
- **Audit.** Starts, downloads and closes are Events with the user and the path; no contents, no tokens.
- **Limits.** 15 minutes idle, 2 hours at most, 5 open sessions (2 per namespace), 50 GiB for one download.

A cluster administrator can read every backup. Do not give `backup-file-reader` to people who may not read a namespace's data.

## Supply chain and keys

### Image Pinning

Pin container image tags to digests in production Helm values to prevent supply-chain attacks:

```yaml
image:
  repository: de.icr.io/ibm-vpc-file-pool-csi/driver
  tag: v0.2.0@sha256:<digest>
```

### API Key Rotation

- Rotate IBM Cloud API keys on a regular schedule
- On managed clusters, the `storage-secret-sidecar` handles key refresh automatically
- On self-managed clusters, update the Kubernetes Secret and restart the controller pod

## Next steps

- [API-KEY-SETUP.md](API-KEY-SETUP.md) sets up the credentials.
- [VPC-NETWORKING.md](VPC-NETWORKING.md) covers security groups and the network.
- [UPGRADE-GUIDE.md](UPGRADE-GUIDE.md) moves to a release with security fixes.
