# Evidence for KNOWN-LIMITATIONS.md (light pass)

Test labels moved off the page:
- Group snapshots on ROVS 4.21: tested 19 Oct 2026. Nothing calls the group snapshot RPCs; csi-snapshotter runs without group snapshots turned on and knows only the upstream groupsnapshot.storage.k8s.io API. GitHub issue 14.
- CDI measurements: lab cluster rovslab, 20 October 2026. The copy of RHEL 9 from Ceph onto a pool was killed for lack of memory 3 of 3 times, and finished in 77 s with a 2 GB limit. The page keeps the figures under "Measured results:".

Diagram `images/known-limitations.drawio.svg` (layout `diagrams/known-limitations.json`), added in the shape pass. It draws the driver at the highest level; every label maps to a section of the page: "Quota Enforcement", "Snapshots and Clones", "Cross-Region Replication and Disaster Recovery", "NFS Encryption in Transit", "VPC Account Quota" (300 file shares, from the page section "VPC Account Quota"; "NFS, not encrypted" from "NFS Encryption in Transit"; "full copies on the share" from "Snapshots and Clones"; "bind mount" from the architecture in ARCHITECTURE.md).
The page text is unchanged; only the diagram block was added. Statements on the page keep the sources they had; no command on the page was added or removed.
