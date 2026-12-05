# Evidence for SECURITY.md (shape pass)

Changes in this pass: title and short description rewritten; diagram, terms and numbered key added; "Hardening Checklist" (1349 words) split into three H2 groups ("Hardening the network", "Hardening the workloads", "Supply chain and keys"); "Browsing backups" promoted to its own H2; the issue number (#92) removed from the "Browsing backups" text; "v0.18.x and below" reworded to "and earlier". No security statement was added, removed or changed.

Sources of the statements (all unchanged from the page before this pass):
- Security Design list: repository code (`pkg/util` path validation, controller-runtime leader election, chart RBAC templates, `storage-secret-sidecar` injection described in API-KEY-SETUP.md).
- Pod Security Standards table: chart `values.yaml` and templates (documented in HELM-VALUES.md); the note that `readOnlyRootFilesystem` is not set and that locking down the Jobs is not safe is the page's own statement that it was not lab tested.
- Replication receiver transport and KubeVirt sidecar gate: chart values `replicationReceiver.tls.enabled`, `vmSnapshots.enableSidecarGate`; the Red Hat statement on `kubevirt.kubevirt.io/jsonpatch` is the page's own claim without a link.
- NFS encryption in transit: KNOWN-LIMITATIONS.md section "NFS Encryption in Transit" cites https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit.
- Browsing backups: issue #92 design (backup gateway, helper pods, limits of 15 minutes idle, 2 hours, 5 sessions, 50 GiB); issue number moved here.

Diagram `images/security.drawio.svg` (layout `diagrams/security.json`): every label comes from the page text: `storage-secret-sidecar`, controller non-root and least-privilege RBAC, node agent root and privileged, TCP 2049, bearer token, "NFS, not encrypted".

Not verified in this pass: the supported-versions table (the page says the changelog names the latest release, v0.19.5); the owner confirmed it in the earlier light pass. No command on the page was run in this pass.

## encryption-in-transit
- **Statement:** the driver mounts with `sec=sys`, does not run Mount Helper and sets up no Kerberos, IPsec or TLS; `spec.encryptionInTransit: true` creates the mount target with `transit_encryption` set to `user_managed` and changes no mount option. IBM documents IPsec for zonal shares and TLS (stunnel) for regional shares, and lists RHCOS 4.1 and newer and bare metal servers among the hosts Mount Helper supports.
- **Source (code):** `pkg/util/mountoptions.go` (`sec=sys`), `pkg/ibmcloud/vpc_client.go` `securityGroupMountTarget` (`user_managed`), `pkg/ibmcloud/vpc_client_test.go` `TestCreateFileShare_WithEncryptInTransit`. No `krb5`, `stunnel`, `ipsec` or Mount Helper reference exists in `pkg/` or `cmd/`.
- **Source (IBM):** Encryption in transit, https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit ; Mount Helper, https://cloud.ibm.com/docs/vpc?topic=vpc-fs-mount-helper-utility (its supported-OS table lists RHCOS 4.1 and newer).
- **Replaces:** earlier text that said NFS used Kerberos (`sec=krb5p`) and, elsewhere, that IPsec is unsupported on bare metal and RHCOS. Neither statement matches the code or the IBM pages read.
- **Gap:** the meaning of `user_managed` is not stated on the IBM pages read; Mount Helper was not run on a ROKS or ROVS worker with this driver's mounts. The Go comment on the CRD type (`api/v1alpha1/filesharepool_types.go`) still says Kerberos; it is code and was not changed here. The "20-30%" throughput figure was removed from the docs as unsourced.
