# Why does my IBM VPC File Pool CSI volume fail?

Find the symptom, cause and fix for failed PVCs, pools, NFS mounts, snapshots, backups, replication and VMs on the IBM VPC File Pool CSI driver.

![Diagram: a StorageClass selects a pool for a PVC. The PVC request reaches the controller, which allocates from a FileSharePool. The pool calls the VPC API to create a VPC file share with a mount target. The node agent mounts the share over NFS on TCP port 2049 and bind-mounts it into the pod. Five numbered places show where problems appear.](images/troubleshooting-map.drawio.svg)

[Download the diagram](images/troubleshooting-map.drawio.svg) to open and edit it in draw.io.

Bold labels are where a problem shows up. Grey labels are components that are rarely the cause.

1. Problems with PVCs: a PVC stays `Pending`.
2. Problems with pools: a pool is stuck, degraded or full.
3. Problems with the controller: the controller crashes or does not process requests.
4. Problems with the VPC API: the VPC rejects or limits a call.
5. Problems with NFS mounts: a pod cannot mount or use the share.

Each entry in this page has three parts: what's happening, why it's happening and how to fix it.

## Terms used in this page

- **PVC**: PersistentVolumeClaim, a request for storage that the driver serves from a pool.
- **FileSharePool**: the custom resource that groups VPC file shares. The driver carves PVCs out of them.
- **SubVolume**: the custom resource that records one PVC's folder on a share.
- **Share and mount target**: a VPC file share is an NFS file system. Its mount target is the IP address that nodes mount it from.
- **Controller and node agent**: the controller runs in a Deployment and talks to the Kubernetes and VPC APIs. The node agent runs on every node and mounts the shares.
- **CDI**: Containerized Data Importer, the KubeVirt component that copies images onto VM disks.
- **StorageProfile**: the CDI object that tells the OpenShift Virtualization console which access mode and volume mode a StorageClass uses.

## Quick diagnostic checklist

Run these five commands first when investigating any issue:

```bash
# 1. Are the driver pods running?
kubectl get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller
kubectl get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node

# 2. What state are the pools in?
kubectl get filesharepools

# 3. What does the PVC say?
kubectl describe pvc <pvc-name>

# 4. Controller logs (last 100 lines)
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=100

# 5. Node agent logs on the affected node
NODE=$(kubectl get pod <pod-name> -o jsonpath='{.spec.nodeName}')
NODE_POD=$(kubectl get pod -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node --field-selector spec.nodeName=${NODE} -o name)
kubectl logs -n kube-system ${NODE_POD} -c csi-node --tail=100
```

## Problems with PVCs

### Why is my PVC pending with "pool not found"?

#### What's happening

PVC stays in `Pending` with event message `pool "xyz" not found`.

#### Why it's happening

The `pool` parameter in the StorageClass doesn't match any `FileSharePool` CR name.

#### How to fix it

```bash
# List available pools
kubectl get filesharepools

# Check the StorageClass pool parameter
kubectl get storageclass <sc-name> -o jsonpath='{.parameters.pool}'
```

Ensure the pool name in the StorageClass's `parameters.pool` exactly matches the `metadata.name` of a `FileSharePool` CR. Names are case-sensitive.

### Why is my PVC pending with "pool has no available capacity"?

#### What's happening

PVC stays in `Pending` with event message `pool has no available capacity`.

#### Why it's happening

All shares in the pool are fully allocated and the pool cannot auto-expand (either `autoExpand: false` or `maxShares` reached).

#### How to fix it

```bash
# Check pool utilization
kubectl get filesharepools
kubectl get filesharepool <pool-name> -o jsonpath='{.status.totalAllocatedGB}/{.status.totalCapacityGB}'

# Option 1: Increase maxShares to allow more shares
kubectl patch filesharepool <pool-name> --type merge -p '{"spec":{"maxShares":20}}'

# Option 2: Delete unused PVCs to free capacity
# (Changing spec.shareSizeGB only sets the size of shares created afterwards.
#  Existing shares keep their size.)
kubectl get subvolumes -l storage.ibmcloud.io/pool=<pool-name> -o wide
```

### Why is my PVC pending with "pool is expanding, retry shortly"?

#### What's happening

PVC stays in `Pending` with event message `pool is expanding, retry shortly`.

#### Why it's happening

A new VPC file share is being created. This is normal — VPC share creation takes 30-90 seconds. The PVC will bind once the share becomes stable.

#### How to fix it

Wait 2-3 minutes. If still pending after 5 minutes, check controller logs:

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=100 | grep -i "error\|fail\|share"
```

Common sub-causes for prolonged expansion:
- VPC API rate limiting (429 responses) — the controller retries automatically
- VPC file share quota exceeded (300 shares per account) — see [Problems with the VPC API](#problems-with-the-vpc-api)
- Invalid profile or zone in the pool spec

### Why is my PVC pending with "tier not found"?

#### What's happening

PVC stays in `Pending` with event message referencing an unknown tier.

#### Why it's happening

The StorageClass references a `tier` parameter that doesn't match any tier defined in the pool's `spec.tiers` list.

#### How to fix it

```bash
# Check available tiers in the pool
kubectl get filesharepool <pool-name> -o jsonpath='{.spec.tiers[*].name}'

# Check the StorageClass tier parameter
kubectl get storageclass <sc-name> -o jsonpath='{.parameters.tier}'
```

Ensure the tier name in the StorageClass matches a tier defined in the `FileSharePool` spec.

### Why is my PVC pending with "VPC API authentication failed"?

#### What's happening

PVC stays in `Pending` and controller logs show `authentication failed` or `401 Unauthorized`.

#### Why it's happening

The API key secret is missing, invalid, or expired.

#### How to fix it

```bash
# Verify the secret exists
kubectl get secret -n kube-system storage-secret-store
kubectl get secret -n kube-system ibm-cloud-credentials

# Verify the configmap exists
kubectl get configmap -n kube-system ibm-cloud-provider-data

# Test the API key (if you have access to it)
ibmcloud login --apikey <key> --no-region
ibmcloud is shares --output json | jq length
```

On managed clusters (ROKS/ROVS/IKS), the `storage-secret-store` secret is maintained by the platform. If it's missing, contact IBM Cloud support. On self-managed clusters, recreate the secret per the instructions in [API-KEY-SETUP.md](API-KEY-SETUP.md).

## Problems with VMs

### Why does my VM show "No bootable device"?

#### What's happening

VM starts and reaches `Running` status, but the console shows "No bootable device" or a UEFI shell instead of booting the OS.

#### Why it's happening

The boot disk image is in **qcow2 format** instead of raw. KubeVirt passes filesystem-PVC images to QEMU with `"driver":"file"` (raw protocol, no qcow2 format layer). QEMU reads the qcow2 headers (`QFI\xfb` magic) as raw MBR/GPT data and finds no valid boot sector.

This happens when cloud images (distributed as qcow2) are written directly to the PVC without converting to raw. CDI converts the image automatically, and the pool's golden images are made by CDI.

Run these commands to check the disk format:

```bash
# Check the disk format from the virt-launcher pod
LAUNCHER=$(kubectl get pods -n <namespace> -l kubevirt.io/domain=<vm-name> -o name)
kubectl exec -n <namespace> ${LAUNCHER} -c compute -- \
  dd if=/var/run/kubevirt-private/vmi-disks/rootdisk/disk.img bs=1 count=4 2>/dev/null | od -A x -t x1
# If output shows: 51 46 49 fb → qcow2 format (QFI magic). Should be raw.
```

#### How to fix it

If the image came from CDI or from the pool's golden images, check the DataVolume with `kubectl describe dv`. If you wrote the image yourself, stop the VM, re-run your downloader pod with qcow2→raw conversion, then restart:
```bash
virtctl stop <vm-name> -n <namespace>
# Run a pod with qemu-img to convert (see TUTORIAL-01-POOL-CREATION.md, Step 6):
# qemu-img convert -f qcow2 -O raw /boot/disk.qcow2 /boot/disk.img
virtctl start <vm-name> -n <namespace>
```

See [TUTORIAL-01-POOL-CREATION.md](TUTORIAL-01-POOL-CREATION.md#download-the-os-image-to-the-boot-pvc) and [VM-DISK-FORMATS.md](VM-DISK-FORMATS.md) for details.

### Why does a VM with instant snapshots not start?

#### What's happening

The VM does not start. One of these messages appears:

- `admission webhook "vm-hook.storage.ibmcloud.io" denied the request: ... need the KubeVirt Sidecar feature gate`
- `... a snapshot Job changes the disk now`
- `sidecar feature gate is not enabled in kubevirt-config, invalid entry metadata.annotations.hooks.kubevirt.io/hookSidecars`
- `Could not open '/var/run/kubevirt-private/vmi-disks/<volume>/disk.img': Permission denied` (VMI event `SyncFailed`)

#### Why it's happening

- The first message: the VM's disks have instant snapshots and the `Sidecar` gate is off.
- The second message: a Job adds or merges a snapshot file of the stopped VM.
- The third message: the gate was turned off after the VM got its hook. The cause is the same as for the first message.
- The fourth message: the VM started without the hook, so it tried to write a frozen snapshot file. This is the safety stop: nothing was written.

Run these commands to see the disk chain and the hook state:

```bash
kubectl get subvolume <pv-name> -o jsonpath='{.status.diskChain}{"\n"}{.status.chainOperation}{"\n"}'
kubectl get vmi <vm> -n <ns> -o jsonpath='{.metadata.annotations.storage\.ibmcloud\.io/disk-tops}{"\n"}'
```

#### How to fix it

- First and third messages: turn the gate on (see [VM-INSTANT-SNAPSHOTS.md](VM-INSTANT-SNAPSHOTS.md)), or remove the snapshots with `kubectl pool-snapshots flatten <vm> -n <namespace>`.
- Second message: wait. KubeVirt starts the VM when the Job is done.
- Fourth message: check that the controller and its webhook run (`kubectl get mutatingwebhookconfiguration | grep vm-hook`), and that the ConfigMap `ibm-vpc-file-pool-vm-hook` exists in the VM's namespace, then restart the VM.

### Why does the OpenShift Virtualization console say "no accessMode specified in StorageProfile" for the pool StorageClass?

#### What's happening

When creating a VM through the OpenShift Virtualization UI using the `ibm-vpc-file-pool` StorageClass, the UI shows:
> "no accessMode specified in StorageProfile ibm-vpc-file-pool"

#### Why it's happening

KubeVirt's CDI auto-creates a `StorageProfile` CR for each StorageClass. For known CSI drivers, CDI auto-populates `claimPropertySets` (access modes + volume mode). For our custom driver, CDI can't determine the correct settings, so the field is empty and the UI doesn't know what access mode to use.

#### How to fix it

**Automatic fix (v0.11.0+):** The controller detects CDI at startup and automatically patches the StorageProfile with `claimPropertySets: [{accessModes: ["ReadWriteMany"], volumeMode: Filesystem}]` during reconciliation. No manual step required.

Manual workaround (pre-v0.11.0):
```bash
kubectl patch storageprofile ibm-vpc-file-pool --type merge \
  -p '{"spec":{"claimPropertySets":[{"accessModes":["ReadWriteMany"],"volumeMode":"Filesystem"}]}}'
```

Verification:
```bash
kubectl get storageprofile ibm-vpc-file-pool -o jsonpath='{.spec.claimPropertySets}'
# Should output: [{"accessModes":["ReadWriteMany"],"volumeMode":"Filesystem"}]
```

### Why does the OpenShift Virtualization console say "no accessMode specified in StorageProfile" for another StorageClass?

#### What's happening

When creating a VM that references a non-pool StorageClass (e.g. `ibmc-vpc-file-1000-iops`, `ibmc-vpc-file-5-iops`), the UI shows:
> "no accessMode specified in StorageProfile ibmc-vpc-file-1000-iops"

#### Why it's happening

CDI creates a StorageProfile for every StorageClass, but can't auto-detect access modes for all CSI drivers. The stock IBM VPC File CSI StorageClasses may also be missing `claimPropertySets`.

**Note:** The pool CSI controller only auto-patches StorageProfiles for its own pool StorageClasses. Third-party or stock StorageClasses must be patched manually.

#### How to fix it

```bash
# Patch the stock IBM VPC File CSI StorageProfiles
kubectl patch storageprofile ibmc-vpc-file-1000-iops --type merge \
  -p '{"spec":{"claimPropertySets":[{"accessModes":["ReadWriteMany"],"volumeMode":"Filesystem"}]}}'

# Repeat for other stock StorageClasses as needed
kubectl patch storageprofile ibmc-vpc-file-5-iops --type merge \
  -p '{"spec":{"claimPropertySets":[{"accessModes":["ReadWriteMany"],"volumeMode":"Filesystem"}]}}'
```

Verification:
```bash
kubectl get storageprofile <name> -o jsonpath='{.spec.claimPropertySets}'
# Should output: [{"accessModes":["ReadWriteMany"],"volumeMode":"Filesystem"}]
```

### Why is the CDI copy pod OOMKilled when a VM disk is copied onto a pool?

#### What's happening

A VM made from a catalog image with its boot disk on a pool does not start. The DataVolume keeps restarting. The CDI copy pod shows `OOMKilled`. The progress goes back to zero each time.

#### Why it's happening

CDI's copy pods have a default memory limit of 600 MB. When they write onto NFS, the file cache counts against that limit, so the pod is killed. The controller keeps the limit at least 8Gi through `HyperConverged` `spec.resourceRequirements.storageWorkloads`. The limit is too low if the check is off (`cdi.copyPodMemoryLimit` is empty), if the controller cannot patch `HyperConverged`, or if something put the old value back, such as an update of IBM's add-on on ROVS.

Run these commands to check the limit:

```bash
# The limit CDI uses (limits.memory is 8Gi or more)
oc get cdi -o jsonpath='{.items[0].spec.config.podResourceRequirements}'

# The HyperConverged setting the controller manages
oc get hyperconverged -n openshift-cnv kubevirt-hyperconverged \
  -o jsonpath='{.spec.resourceRequirements.storageWorkloads}'

# Did the controller raise the limit? Look for a warning in its log, and check the metric
# vpc_file_pool_cdi_copy_limit_raised_total
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller | grep -i "CDI copy pod memory limit"
```

#### How to fix it

1. Check that `cdi.copyPodMemoryLimit` is not empty (default `8Gi`).
2. Check the controller's ClusterRole allows `get`, `list` and `patch` on `hco.kubevirt.io` `hyperconvergeds`.
3. The controller corrects the limit within 5 minutes. Restart the controller to make it check at once.
4. If a raise happens again and again, something resets the value. On ROVS, IBM says the add-on cannot be modified, so ask IBM support.
5. Delete the failed DataVolume and create the VM again. The copy starts from zero.

## Problems with shares

### Why does a share have no mount target IP?

#### What's happening

A share in pool status shows `ipAddress: null` or empty `mountTargetIP`. PVCs allocated to this share have PVs with an empty `server` field, causing NFS mount failures.

#### Why it's happening

The share's mount target was never created, failed, or does not yet have a mount path. Before this release, shares created by auto-expansion had no mount target at all. The pool shows phase `Degraded`, and its `SharesReady` condition has reason `NoMountTarget` and names the shares. Volume requests get a retriable error and the pool does not add shares.

#### How to fix it

**Automatic recovery:** The reconciler finds stable shares with no mount target and creates one in security group access mode, in the worker subnet of the pool's zone. If that fails, it tries again on the next reconcile and logs `Failed to create mount target for share`.

Manual check:
```bash
# Shares and their mount target addresses
kubectl get fsp <pool-name> -o jsonpath='{range .status.shares[*]}{.shareID}{"\t"}{.mountTargetIP}{"\t"}{.exportPath}{"\t"}{.state}{"\n"}{end}'
kubectl get fsp <pool-name> -o jsonpath='{.status.conditions[?(@.type=="SharesReady")].message}'

# The share's access mode and mount targets
ibmcloud is share <share-id> --output json | jq '.access_control_mode, .mount_targets'
```

Common causes of a failed mount target:
- No worker subnet in the pool's zone. The controller log says `no cluster subnet in the pool's zone`. Set `spec.zone` to a zone that has workers.
- The cluster security group cannot be found (`security group "kube-<id>" not found`). Set `spec.securityGroupIDs` on the pool.
- The share uses **VPC access mode** (`access_control_mode` is `vpc`). IBM no longer allows new VPC-mode mount targets. The share must be converted to security group mode.

### Why does a PV have an empty NFS server field?

#### What's happening

Pod stuck in `ContainerCreating` with mount error. The PV's `spec.csi.volumeAttributes.server` is empty.

#### Why it's happening

(pre-v0.11.0) `selectShare` did not filter by `MountTargetIP`. A share with no mount target was selected for allocation.

#### How to fix it

Upgrade to v0.11.0+ (adds the mount target IP guard). For existing broken PVs, delete the PVC and recreate it — the new allocation will only pick shares with populated mount target IPs.

```bash
# Check if a PV has an empty server
kubectl get pv <pv-name> -o jsonpath='{.spec.csi.volumeAttributes.server}'

# If empty, delete and recreate the PVC
kubectl delete pvc <pvc-name> -n <namespace>
# Recreate the PVC YAML — the new allocation picks a healthy share
```

## Problems with NFS mounts

### Why does the NFS mount fail with "exit status 32"?

#### What's happening

Pod stuck in `ContainerCreating` with event `MountVolume.SetUp failed: mount failed: exit status 32`.

#### Why it's happening

The node agent cannot mount the NFS share. Almost always a networking issue.

#### How to fix it

1. **Check security groups** — TCP port 2049 must be allowed between worker nodes and VPC file share mount targets:
   ```bash
   # Find the security group attached to your worker nodes
   ibmcloud ks worker ls --cluster <cluster-name> --output json | jq '.[0].networkInterfaces[0].securityGroups'

   # Check rules on that security group
   ibmcloud is security-group-rules <sg-id> --output json | jq '.[] | select(.port_min <= 2049 and .port_max >= 2049)'
   ```

2. **Test connectivity from the node**:
   ```bash
   # Get the mount target IP for the share
   # A SubVolume is named after the PV (pvc-<uuid>), not the claim
   PV=$(kubectl get pvc <pvc-name> -n <namespace> -o jsonpath='{.spec.volumeName}')
   kubectl get subvolume ${PV} -o jsonpath='{.spec.shareMountTargetIP}'

   # Debug from the worker node
   kubectl debug node/<node-name> -it --image=busybox -- sh -c "nc -zv <mount-target-ip> 2049"
   ```

3. **Check VPC network ACLs** — subnet-level ACLs can also block NFS traffic:
   ```bash
   ibmcloud is subnet <subnet-id> --output json | jq '.network_acl'
   ```

### Why does the mount fail with "mkdir .../pvcs: permission denied"?

#### What's happening

Pod stuck in `ContainerCreating` with event `MountVolume.SetUp failed ... mkdir .../globalmount/pvcs: permission denied`.

#### Why it's happening

(pre-v0.9.0, and security group mode before this release) The driver was mounting the NFS server root (`server:/`) instead of the share-specific export path (`server:/share_abc123`). The export path is specific to each share in both access modes. The NFS server root is owned by UID 99, mode 0711, so the CSI node (mapped to UID 65534 by root_squash) cannot create directories there.

#### How to fix it

Upgrade to v0.9.0+. The driver now correctly parses and uses the export path from the VPC API's `MountPath` field. Existing shares are automatically backfilled during health checks.

Verification:
```bash
# Check the PV volume context — "share" is not "/"
kubectl get pv <pv-name> -o jsonpath='{.spec.csi.volumeAttributes.share}'
# Should output something like: /7a5c6b10_6c24_48a5_9eff_d58978cabd4b

# Check the pool share status
kubectl get filesharepool <pool-name> -o jsonpath='{.status.shares[0].exportPath}'
```

### Why does my pod get "permission denied" when it writes to the volume?

#### What's happening

Pod starts but gets `permission denied` when writing to the volume.

#### Why it's happening

The UID/GID in the pod's `securityContext` doesn't match the subdirectory ownership set by the StorageClass.

#### How to fix it

```bash
# Check what UID/GID the subdirectory was created with
PV=$(kubectl get pvc <pvc-name> -n <namespace> -o jsonpath='{.spec.volumeName}')
kubectl get subvolume ${PV} -o jsonpath='uid={.spec.uid} gid={.spec.gid}'

# Check the pod's security context
kubectl get pod <pod-name> -o jsonpath='{.spec.containers[0].securityContext}'
```

Solutions:
- Set `runAsUser`/`runAsGroup` in the pod spec to match the StorageClass `uid`/`gid`
- Use `fsGroup` in the pod's security context to have Kubernetes chown the mount
- Create a StorageClass with `uid` and `gid` matching your application's requirements

### Why does my pod get "Stale file handle" after a share recovers?

#### What's happening

Pod gets `Stale file handle` errors after a VPC file share was temporarily unavailable.

#### Why it's happening

The NFS client kernel handle is stale. Since the driver uses `soft` mount options, the mount times out eventually, but the kernel can cache the stale handle.

#### How to fix it

```bash
# Identify the node where the pod runs
NODE=$(kubectl get pod <pod-name> -o jsonpath='{.spec.nodeName}')

# Check the node agent logs for the mount state
NODE_POD=$(kubectl get pod -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node --field-selector spec.nodeName=${NODE} -o name)
kubectl logs -n kube-system ${NODE_POD} -c csi-node --tail=50

# The simplest fix is to delete the pod — the kubelet will re-mount on restart
kubectl delete pod <pod-name>
```

If many pods on the same node are affected, the node agent will detect the stale mount during the next staging operation and remount.

### Why does the NFS mount fail with nsenter or namespace errors?

#### What's happening

Pod stuck in `ContainerCreating` and node agent logs show errors related to `nsenter`, `mount namespace`, or `/proc/1/ns/mnt`.

#### Why it's happening

The node DaemonSet is not running with `hostPID: true`, so the nsenter mount wrapper cannot access the host's mount namespace via `/proc/1`.

#### How to fix it

```bash
# Verify hostPID is enabled on the DaemonSet
kubectl get daemonset -n kube-system ibm-vpc-file-pool-csi-node -o jsonpath='{.spec.template.spec.hostPID}'
# Should output: true

# If false, patch it:
kubectl patch daemonset -n kube-system ibm-vpc-file-pool-csi-node --type merge \
  -p '{"spec":{"template":{"spec":{"hostPID":true}}}}'
```

The nsenter wrapper at `/usr/local/bin/mount` routes NFS mounts through `nsenter --mount=/proc/1/ns/mnt --root=/proc/1/root` (host namespace) and bind mounts through the container's local `/usr/bin/mount`.

### Why does my pod hang on file I/O?

#### What's happening

Pod hangs indefinitely on file operations. `kubectl exec` into the pod also hangs.

#### Why it's happening

If the NFS mount was configured with `hard` instead of `soft`, the kernel retries indefinitely when the NFS server is unreachable.

#### How to fix it

The driver defaults to `soft` mounts to prevent this scenario. Custom mount flags from the StorageClass are merged with the safe defaults, so `soft` is always present unless the StorageClass explicitly includes `hard`. If you see this:

1. Verify the StorageClass `mountOptions` do not include `hard`:
   ```bash
   kubectl get storageclass <sc-name> -o jsonpath='{.mountOptions}'
   ```

2. If `hard` was specified, update the StorageClass to remove it (or replace with `soft`) and recreate affected PVCs
3. For immediate relief, force-delete the stuck pod:
   ```bash
   kubectl delete pod <pod-name> --force --grace-period=0
   ```

## Problems with pools

### Why is my pool stuck in Initializing?

#### What's happening

`kubectl get filesharepools` shows phase `Initializing` for more than 5 minutes.

#### Why it's happening

The initial VPC file share creation is failing.

#### How to fix it

```bash
# Check pool events
kubectl describe filesharepool <pool-name>

# Check controller logs for VPC API errors
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=100 | grep -i "error\|fail"
```

The log message names the cause:

| Log message | Cause | Fix |
|---|---|---|
| `authentication failed` | Invalid API key | See [PVC pending with VPC API authentication failed](#why-is-my-pvc-pending-with-vpc-api-authentication-failed) |
| `quota exceeded` | 300 share account limit | Delete unused shares in VPC console or via `ibmcloud is shares` |
| `zone not found` | Invalid zone in pool spec | Verify zone matches your worker nodes: `kubectl get nodes -o jsonpath='{.items[*].metadata.labels.topology\.kubernetes\.io/zone}'` |
| `profile not found` | Invalid storage profile | Use `ibmcloud is share-profiles` to list valid profiles |
| `security group` or `2049` | NFS port blocked | Add TCP 2049 inbound rule to worker node security groups |

Table 1. Log messages seen while a pool stays in Initializing, with cause and fix.

### Why is my pool in the Degraded phase?

#### What's happening

`kubectl get filesharepools` shows phase `Degraded`.

#### Why it's happening

One or more VPC file shares in the pool are unhealthy (the VPC API reports their lifecycle state as something other than `stable`).

#### How to fix it

```bash
# Identify the unhealthy share(s)
kubectl get filesharepool <pool-name> -o jsonpath='{range .status.shares[*]}{.shareID}{"\t"}{.state}{"\n"}{end}'

# Check the share in VPC
ibmcloud is share <share-id> --output json | jq '{lifecycle_state, health_state, health_reasons}'
```

The pool manager automatically stops allocating new PVCs to degraded shares. Existing PVCs on the share continue to work if the NFS mount is still functional. Once the VPC API reports the share as `stable` again, the pool phase returns to `Ready`.

If the share is permanently failed, the pool manager will eventually need to migrate affected SubVolumes. This is currently a manual process — delete the affected SubVolumes and let the PVCs rebind.

### Why is my pool stuck in Expanding?

#### What's happening

Pool stays in `Expanding` phase for more than 10 minutes.

#### Why it's happening

A new VPC file share is being created but the creation is taking longer than expected, or the VPC API call failed silently.

#### How to fix it

```bash
# Check controller logs for the expansion status
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=200 | grep -i "expand\|share\|create"

# Check if the share was created in VPC but not yet detected
ibmcloud is shares --output json | jq '.[] | select(.name | contains("<pool-name>"))'
```

The controller retries share creation automatically. If it's stuck, check VPC API quotas and rate limits.

### Why is my pool Full?

#### What's happening

Pool phase is `Full`. New PVCs fail with `pool has no available capacity`.

#### Why it's happening

The pool has created the maximum number of shares (`maxShares`) and all are fully allocated.

#### How to fix it

```bash
# Option 1: Increase maxShares (check your VPC quota first)
ibmcloud is shares --output json | jq length  # Current total shares
kubectl patch filesharepool <pool-name> --type merge -p '{"spec":{"maxShares":20}}'

# Option 2: Identify and remove unused PVCs
# (Changing spec.shareSizeGB only sets the size of shares created afterwards.
#  Existing shares keep their size.)
kubectl get subvolumes -l storage.ibmcloud.io/pool=<pool-name> --sort-by=.metadata.creationTimestamp
```

### Why can't I delete a pool?

#### What's happening

`kubectl delete filesharepool <name>` hangs or the pool stays in `Terminating`. The pool's `DeletionBlocked` condition says why: `ActiveSubVolumes` or `SnapshotsExist`.

#### Why it's happening

The pool has a finalizer that prevents deletion while SubVolumes still reference its shares, or while snapshots keep their data on them. Deleting the shares would delete that data.

#### How to fix it

If the reason is `SnapshotsExist`, delete the pool's VolumeSnapshots first:
```bash
kubectl get snapshots.storage.ibmcloud.io -o json |
  jq -r '.items[] | select(.spec.poolName=="<pool-name>") | .metadata.name'
# Find the VolumeSnapshot of each one through its VolumeSnapshotContent, and delete it.
```

A `Snapshot` that failed or never finished, and whose VolumeSnapshot is already deleted, is removed by the controller within a few minutes. A `Snapshot` that is ready is never removed this way: delete its VolumeSnapshot.

If the reason is `ActiveSubVolumes`, delete the PVCs that use the pool first, then delete the pool:

```bash
# List SubVolumes in the pool
kubectl get subvolumes -l storage.ibmcloud.io/pool=<pool-name>

# Delete all PVCs backed by this pool first: list them, then delete each one
kubectl get pvc -A -o json | jq -r '.items[] | select(.spec.storageClassName=="<sc-name>") | "\(.metadata.namespace) \(.metadata.name)"'

# Wait for SubVolumes to be cleaned up
kubectl get subvolumes -l storage.ibmcloud.io/pool=<pool-name> -w

# Then retry pool deletion
kubectl delete filesharepool <pool-name>
```

If SubVolumes are stuck in a finalizer loop, check the controller logs for errors during cleanup.

## Problems with the controller

### Why is the controller in CrashLoopBackOff?

#### What's happening

The controller pod is in `CrashLoopBackOff`.

#### Why it's happening

The last log lines of the crashed container name the cause. The table lists the messages and what each means.

| Log message | Cause | Fix |
|---|---|---|
| `failed to load credentials` | Missing API key secret | Verify `storage-secret-store` or `ibm-cloud-credentials` secret exists in `kube-system` |
| `dial unix /var/lib/csi/sockets/...` | CSI socket not ready | Restart the pod; check that volumes are mounted correctly |
| `panic: assignment to entry in nil map` | Bug in initialization | File an issue with full stack trace |
| `OOMKilled` | Insufficient memory | Increase controller memory limit in Helm values or deployment manifest |

Table 2. Controller crash messages with cause and fix.

#### How to fix it

Read the crash logs, find the message in Table 2 and apply its fix:

```bash
# Check the previous crash logs
kubectl logs -n kube-system <controller-pod> -c csi-controller --previous

# Check all containers in the pod
kubectl describe pod -n kube-system <controller-pod>
```

### Why does no controller replica process PVCs?

#### What's happening

Multiple controller replicas running but no PVCs being processed.

#### Why it's happening

Leader election failed or is stuck. Only the leader processes requests.

#### How to fix it

```bash
# Check which pod holds the leader lease
kubectl get lease -n kube-system ibm-vpc-file-pool-csi-leader -o yaml

# Check controller logs for leader election messages
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=50 | grep -i "leader"
```

If the leader lease is held by a dead pod, delete the lease to force re-election:
```bash
kubectl delete lease -n kube-system ibm-vpc-file-pool-csi-leader
```

### Why does a PVC stay Pending with no provisioner events?

#### What's happening

PVCs stay in `Pending` with no events from the provisioner.

#### Why it's happening

The CSI provisioner sidecar can't communicate with the driver's gRPC socket.

#### How to fix it

```bash
# Check sidecar logs
kubectl logs -n kube-system <controller-pod> -c csi-provisioner --tail=50

# Verify the CSI driver is registered
kubectl get csidriver vpc-file-pool.csi.ibm.io

# Check all containers are running in the controller pod
kubectl get pod -n kube-system <controller-pod> -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.ready}{"\n"}{end}'
```

## Problems with data

### Can a pod read data from other PVCs on the same share?

No, under normal operation. Each PVC is bind-mounted at its own subdirectory (`/pvcs/pvc-<uuid>`). The kernel enforces bind-mount boundaries — a process cannot traverse out of the mount point.

A privileged pod (`privileged: true`) with host filesystem access can access the NFS staging mount and see all subdirectories. Three measures limit this:
- Use `PodSecurityAdmission` (Kubernetes) or `SecurityContextConstraints` (OpenShift) to prevent privileged pods in tenant namespaces
- Use separate pools for workloads with different trust levels
- Use the `spread` allocation strategy to minimize how many PVCs share a single share

### Why are there SubVolumes with no PVC?

#### What's happening

`kubectl get subvolumes` shows SubVolume CRs whose corresponding PVC no longer exists.

#### Why it's happening

The PVC deletion event was missed by the controller (e.g., controller was down during deletion), or the `DeleteVolume` gRPC call failed.

#### How to fix it

```bash
# Find orphaned SubVolumes (SubVolume exists but PVC doesn't)
for sv in $(kubectl get subvolumes -o jsonpath='{.items[*].metadata.name}'); do
  ns=$(kubectl get subvolume $sv -o jsonpath='{.spec.pvcNamespace}')
  pvc=$(kubectl get subvolume $sv -o jsonpath='{.spec.pvcName}')
  if ! kubectl get pvc -n $ns $pvc &>/dev/null; then
    echo "Orphaned: $sv (PVC $ns/$pvc not found)"
  fi
done

# Delete orphaned SubVolumes (this frees pool capacity but does NOT delete the subdirectory data)
kubectl delete subvolume <name>

# To also clean up the subdirectory data, note the share and path before deleting:
kubectl get subvolume <name> -o jsonpath='Share: {.spec.shareID}, Path: {.spec.subPath}'
```

### Why are there subdirectories on a share with no SubVolume?

#### What's happening

Subdirectories exist on the NFS share but no corresponding SubVolume or PVC exists.

#### Why it's happening

The SubVolume CR was deleted (for example by hand) but the subdirectory cleanup failed or was skipped.

Run these commands to find the orphaned subdirectories:

```bash
# Mount the share and list subdirectories (from a debug pod)
kubectl debug node/<node-name> -it --image=busybox -- sh
# The node's file system is under /host. On ROKS the kubelet directory is /var/data/kubelet.
ls /host/var/data/kubelet/plugins/vpc-file-pool.csi.ibm.io/staging/<share-id>/pvcs/

# Compare with known SubVolumes
kubectl get subvolumes -l storage.ibmcloud.io/share-id=<share-id> -o jsonpath='{.items[*].spec.subPath}'
```

#### How to fix it

Orphaned subdirectories consume share capacity but don't affect pool tracking (the pool counts capacity from SubVolume CRs, not filesystem usage). To reclaim space, delete the orphaned directories from a debug pod or via direct NFS access.

## Problems with the VPC API

### Why do VPC API calls return 403 Forbidden?

#### What's happening

Controller logs show `403 Forbidden` or `not authorized` from VPC API calls.

#### Why it's happening

The API key's IAM role doesn't have sufficient VPC Infrastructure permissions.

#### How to fix it

Required IAM roles:
- **VPC Infrastructure Services: Editor** — minimum for creating/managing file shares
- **VPC Infrastructure Services: Administrator** — needed if managing security groups

```bash
# Check the service ID's policies
ibmcloud iam service-policies <service-id>

# Add Editor role for VPC Infrastructure
ibmcloud iam service-policy-create <service-id> --roles Editor --service-name is
```

### Why do VPC API calls fail with "quota exceeded"?

#### What's happening

Controller logs show `quota exceeded` or `shares_per_account limit reached`.

#### Why it's happening

VPC accounts have a default limit of 300 file shares. This includes shares from all sources (pool CSI, stock CSI, manually created).

#### How to fix it

```bash
# Check current share count
ibmcloud is shares --output json | jq length

# List shares to find candidates for cleanup
ibmcloud is shares --output json | jq '.[] | {name, id, size, created_at, lifecycle_state}'

# Delete unused shares
ibmcloud is share-delete <share-id> --force
```

To request a quota increase, open an IBM Cloud support ticket.

**Prevention:** Budget your 300-share quota across pools. If you have 3 pools with `maxShares: 10` each, that's 30 shares for the pool CSI. Leave room for the stock CSI driver and any manually created shares.

### Why do VPC API calls return 429?

#### What's happening

Controller logs show `429` responses or `rate limit exceeded` from VPC API calls.

#### Why it's happening

The VPC API has per-account rate limits. Multiple controllers or frequent reconciliation can hit these limits.

#### How to fix it

The driver includes built-in rate limiting and automatic retry with exponential backoff. If you're still hitting limits:

1. Check if other VPC API consumers are using the same account (Terraform, other controllers)
2. Reduce the number of pools or increase the reconciliation interval
3. Set `initialShares` high enough to avoid burst creation during initial setup

## Problems with backups and replication

### Why did backups stop when the snapshot pool is above 85% full?

#### What's happening

`kubectl get backuppolicies` shows phase `Error`, and no new backups appear. Run this command to read the phase and the message:

```bash
kubectl get backuppolicy <name> -o jsonpath='{.status.phase}{"\n"}{.status.message}{"\n"}'
```

#### Why it's happening

The message says how full the snapshot pool's share is. At 85% the policy stops new backups. It never deletes backups to make room.

#### How to fix it

Make room. The backups resume by themselves when use falls to 85% or less.

- Shorten `spec.keepFor` on the policy, or remove the backups of a volume you no longer need (`kubectl backup delete`, see [BACKUP-RECOVERY.md](BACKUP-RECOVERY.md)).
- Or add shares to the snapshot pool.

The alert `VPCFilePoolSnapshotPoolNearlyFull` fires at 75%, so you can act first.

### Why does a volume have no recent backup?

#### What's happening

A volume has no backup from the last scheduled run. Run these commands to list its backups and read the policy status:

```bash
kubectl backup list --policy <name>
kubectl get backuppolicy <name> -o yaml    # status.volumes[].lastError is the last error of each volume
```

#### Why it's happening

A `Suspended` policy (`status.phase`) makes no backups. Otherwise `status.volumes[].lastError` for the volume names the error. The controller log has the line `Failed to create replication resources` when a copy could not start.

#### How to fix it

Resume a suspended policy. For an error, fix the cause that `lastError` names.

### Why is replication late or failing?

#### What's happening

A destination lags behind its source, or copies fail. Run these commands to read the policy state:

```bash
kubectl get replicationpolicies
kubectl get replicationpolicy <name> -o jsonpath='{.status.phase}{"\n"}{.status.consecutiveFailures}{"\n"}{.status.lastError}{"\n"}'
```

#### Why it's happening

- Phase `Paused` with the annotation `storage.ibmcloud.io/paused: "true"` was paused by a person.
- A high `consecutiveFailures` with a `lastError` is a failing copy. The error names the cause (for example the destination is not reachable).
- A volume error "apply Job was gone before its result was read" means the finished apply Job was deleted (its time limit is 10 minutes) before the controller read it, for example after a long pause.

#### How to fix it

- Remove the pause with `kubectl annotate replicationpolicy <name> storage.ibmcloud.io/paused-`.
- For a failing copy, check the destination, then look at the controller log for the policy name.
- For the "apply Job was gone" error, no action is needed: the controller runs the Job again by itself and the copy finishes on the next cycle.
- Deleting a policy while copies run removes their temporary Jobs, PVCs and PVs in `kube-system` within one controller cycle.

## Problems with metrics

### Why does Prometheus show no vpc_file_pool metrics?

#### What's happening

No `vpc_file_pool_*` metrics in Prometheus.

#### Why it's happening

Either the controller does not serve its metrics endpoint, or Prometheus has no scrape target for it (no ServiceMonitor, or no scrape configuration).

#### How to fix it

Work through these four checks in order:

1. **Verify the metrics endpoint is up:**
   ```bash
   kubectl port-forward -n kube-system svc/ibm-vpc-file-pool-csi-metrics 8080:8080
   curl http://localhost:8080/metrics | grep vpc_file_pool
   ```

2. **Check ServiceMonitor** (if using Prometheus Operator):
   ```bash
   kubectl get servicemonitor -n kube-system ibm-vpc-file-pool-csi
   ```

3. **Check Prometheus targets** — look for the controller's metrics endpoint in the Prometheus UI under Status > Targets

4. **Manual scrape config** (if not using Prometheus Operator):
   ```yaml
   - job_name: 'vpc-file-pool-csi'
     kubernetes_sd_configs:
       - role: pod
         namespaces:
           names: ['kube-system']
     relabel_configs:
       - source_labels: [__meta_kubernetes_pod_label_app_kubernetes_io_component]
         regex: controller
         action: keep
       - source_labels: [__meta_kubernetes_pod_container_port_number]
         regex: "8080"
         action: keep
   ```

### Why do the metrics not match the real state?

#### What's happening

Metrics show values that don't match reality (e.g., `vpc_file_pool_pvc_count` disagrees with `kubectl get subvolumes | wc -l`).

#### Why it's happening

Metrics are updated during the reconciliation loop. If reconciliation is paused or failing, metrics become stale.

#### How to fix it

```bash
# Check the last reconciliation time
kubectl get filesharepool <pool-name> -o jsonpath='{.status.lastReconcileTime}'

# Force reconciliation by annotating the pool
kubectl annotate filesharepool <pool-name> reconcile-trigger=$(date +%s) --overwrite
```

## Log levels and filters

### klog V-levels

The driver uses `klog/v2` structured logging. Control verbosity with the `--v` flag or Helm value `logLevel`. The table lists the levels.

| Level | What it logs | When to use |
|---|---|---|
| `V(0)` | Errors and critical warnings | Always on (default) |
| `V(2)` | Normal operations: share selected, subdir created, PVC allocated | Default for production |
| `V(4)` | Detailed: full request/response, capacity calculations, share scoring | Debugging allocation issues |
| `V(6)` | Trace: function entry/exit, lock acquisition, every API call | Debugging timing/concurrency |

Table 3. klog levels, what each logs and when to use it.

### Enabling verbose logging

Helm:
```bash
helm upgrade ibm-vpc-file-pool-csi charts/ibm-vpc-file-pool-csi/ \
  --namespace kube-system \
  --set logLevel=4
```

Raw manifests:
```bash
# Edit the controller deployment
kubectl edit deployment -n kube-system ibm-vpc-file-pool-csi-controller
# Add --v=4 to the container args
```

Temporarily (no restart):
```bash
# Not supported — klog doesn't support runtime level changes.
# You must restart the pod with the new --v flag.
```

### Log filtering tips

```bash
# Allocation events
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller | grep "Allocated\|Deallocated"

# VPC API calls
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller | grep "vpc\|api\|share"

# Errors only
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller | grep -i "error\|fail\|panic"

# Specific PVC
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller | grep "pvc-<uuid>"

# Node mount operations
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node -c csi-node | grep "mount\|stage\|publish"
```

## Getting Help

If you cannot resolve the issue:

1. Collect diagnostics with the script from the repository. Run it from the root of a clone (`git clone https://github.com/neil1taylor/ibm-vpc-file-pool-csi.git`):
   ```bash
   bash scripts/collect-diagnostics.sh
   ```
It writes `csi-diagnostics-<time>.txt`. It holds driver versions, pools, volumes, snapshots, backup and replication policies, driver logs and recent events. It never reads a Secret and it removes values that look like keys or tokens. Read the file before you send it.

2. Open a GitHub issue with:
   - Cluster type (IKS/ROKS/ROVS) and version
   - Driver version (image tag)
   - The `csi-diagnostics-<time>.txt` file
   - Steps to reproduce

See [SUPPORT.md](SUPPORT.md) for where to start.

## Next steps

- [SUPPORT.md](SUPPORT.md) says how to open a support case.
- [DAY2-OPERATIONS.md](DAY2-OPERATIONS.md) has the daily checks.
- [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) lists known limits.
