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
