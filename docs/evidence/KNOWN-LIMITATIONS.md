# Evidence for KNOWN-LIMITATIONS.md (light pass)

Test labels moved off the page:
- Group snapshots on ROVS 4.21: tested 19 Oct 2026. Nothing calls the group snapshot RPCs; csi-snapshotter runs without group snapshots turned on and knows only the upstream groupsnapshot.storage.k8s.io API. GitHub issue 14.
- CDI measurements: lab cluster rovslab, 20 October 2026. The copy of RHEL 9 from Ceph onto a pool was killed for lack of memory 3 of 3 times, and finished in 77 s with a 2 GB limit. The page keeps the figures under "Measured results:".

Diagram `images/known-limitations.drawio.svg` (layout `diagrams/known-limitations.json`), added in the shape pass. It draws the driver at the highest level; every label maps to a section of the page: "Quota Enforcement", "Snapshots and Clones", "Cross-Region Replication and Disaster Recovery", "NFS Encryption in Transit", "VPC Account Quota" (300 file shares, from the page section "VPC Account Quota"; "NFS, not encrypted" from "NFS Encryption in Transit"; "full copies on the share" from "Snapshots and Clones"; "bind mount" from the architecture in ARCHITECTURE.md).
The page text is unchanged; only the diagram block was added. Statements on the page keep the sources they had; no command on the page was added or removed.

## encryption-in-transit
- **Statement:** the driver mounts with `sec=sys`, does not run Mount Helper and sets up no Kerberos, IPsec or TLS; `spec.encryptionInTransit: true` creates the mount target with `transit_encryption` set to `user_managed` and changes no mount option. IBM documents IPsec for zonal shares and TLS (stunnel) for regional shares, and lists RHCOS 4.1 and newer and bare metal servers among the hosts Mount Helper supports.
- **Source (code):** `pkg/util/mountoptions.go` (`sec=sys`), `pkg/ibmcloud/vpc_client.go` `securityGroupMountTarget` (`user_managed`), `pkg/ibmcloud/vpc_client_test.go` `TestCreateFileShare_WithEncryptInTransit`. No `krb5`, `stunnel`, `ipsec` or Mount Helper reference exists in `pkg/` or `cmd/`.
- **Source (IBM):** Encryption in transit, https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit ; Mount Helper, https://cloud.ibm.com/docs/vpc?topic=vpc-fs-mount-helper-utility (its supported-OS table lists RHCOS 4.1 and newer).
- **Replaces:** earlier text that said NFS used Kerberos (`sec=krb5p`) and, elsewhere, that IPsec is unsupported on bare metal and RHCOS. Neither statement matches the code or the IBM pages read.
- **Gap:** the meaning of `user_managed` is not stated on the IBM pages read; Mount Helper was not run on a ROKS or ROVS worker with this driver's mounts. The Go comment on the CRD type (`api/v1alpha1/filesharepool_types.go`) still says Kerberos; it is code and was not changed here. The "20-30%" throughput figure was removed from the docs as unsourced.

## Readability pass, 6 December 2026
- "Cross-Zone Node Failover" said accessor zones create mount targets in several zones. The code (`pkg/pool/reconciler.go`, `ensureAccessorMountTargets`) records the home-zone mount target address for each accessor zone and creates no other mount target. The page now says so.
