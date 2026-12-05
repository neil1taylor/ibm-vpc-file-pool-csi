# Evidence for TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md (page-shape pass)

Changed on the page:
- Title, short description, nav line order, Terms, "By the end" list and the builder diagram (moved from Step 4 to the top) added. "Prerequisites" is now "Before you begin"; "Next" is "Next steps".
- "In the lab" removed from measured examples: a snapshot of a 20 GiB disk took 3 seconds; a merge of a nearly empty disk took under a minute; a restore took 2.5 minutes for a 20 GiB disk and 5.5 minutes for a 32 GiB disk (two lab runs). The page states them as example results without the cluster.
- Bold run-in labels "With the chart" and "By the end" cases became plain sentences. "Expected" blocks keep their output.

Sources: all commands and outputs are the page's earlier text from recorded lab runs of the VM snapshot, delete, restore and `kubectl pool-snapshots flatten` flows (see `docs/VM-INSTANT-SNAPSHOTS.md` and `docs/specs/2026-10-21-instant-vm-snapshots.md`). No command was added or removed.

Not verified:
- The warning that Red Hat does not support the KubeVirt `Sidecar` feature gate and that OpenShift Virtualization then reports `TaintedConfiguration=True` has no link on the page; it comes from the earlier text and the design doc. Cite the Red Hat page when one is found.
- The Terms entries for qcow2 and QEMU are general descriptions, not tested statements.

Diagram `images/tutorial-11-snapshot-chain.drawio.svg` (layout `diagrams/tutorial-11-snapshot-chain.json`) replaces the earlier hand-drawn file of the same name. File names `snap-50edf7f051e750e9.qcow2`, `snap-6d00c53ed10caf34.qcow2`, `disk.img`, `my-vm-snap2`, `my-vm-restore`, `my-vm-copy` appear in Steps 3 to 6.
