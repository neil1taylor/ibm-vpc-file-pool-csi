# Evidence for VM-INSTANT-SNAPSHOTS.md (page-shape pass)

Moved off the page:
- Test environment: hand tests on a ROVS lab cluster (rovslab-prod-eude), ROVS 4.21, OpenShift Virtualization 4.21.17, 21 Oct 2026, with `virsh` in the VM pod and the hook from a ConfigMap. The page keeps "ROVS with OpenShift Virtualization 4.21" and the measured results.
- The `cp --reflink` refusal ("Operation not supported") was observed on the lab share on 21 Oct 2026.
- "Not tested yet" (Windows with two disks, driver code end to end) is now stated as "no measured result"; table cells "not tested" became "no result".
Added: Terms section (QEMU, QCOW2 overlay, chain, feature gate, guest freeze, hook), definitions taken from the page's own explanation.
Not verified in this pass: whether KubeVirt restarts its own components when the feature gate list changes (the page already says the guide has not checked it).
Existing diagrams `images/vm-instant-snapshots-*.drawio.svg` were kept; no layout JSON in repo.

## Readability pass, 6 December 2026
- "at 20 MB/s by default" replaced: the default copy speed is adaptive and starts at 15 MB/s (CRD-SPEC, UPGRADE-GUIDE).
