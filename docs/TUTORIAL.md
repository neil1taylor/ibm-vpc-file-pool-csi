# Choose a tutorial for the IBM VPC File Pool CSI driver

Pick a File Pool CSI tutorial. Each of the 17 parts has its own setup and cleanup, and Part 1 creates the first pool, PVCs and a VM on NFS-backed storage.

New to the driver? Start with [Getting started](START-HERE.md). The words used here are defined in [CONTEXT.md](CONTEXT.md). After Part 1, follow the parts in the order shown in [Reading order](#reading-order).

The tutorials run on a ROKS cluster with OpenShift Virtualization turned on.

---

## Tutorials

| Part | Tutorial | What you do |
|------|----------|-------------------|
| 1 | [Pool Creation, PVCs, and KubeVirt VMs](TUTORIAL-01-POOL-CREATION.md) | Create a pool, provision PVCs, launch a VM with NFS-backed boot and data disks |
| 2 | [Snapshots and Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | Point-in-time snapshots, restore from snapshot, clones (asynchronous, Job-based) |
| 3 | [Group Snapshots and Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | Group snapshots are not active; what to use instead, and lifecycle hooks on replication |
| 4 | [Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | Multi-tier pools, spread vs binpack strategies, auto-expansion, share draining |
| 5 | [Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | CDI native mode and custom syncer for automatic KubeVirt golden image provisioning |
| 6 | [Replication and Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | Direct NFS and driver-to-driver cross-region replication, pause/resume, failover CLI |
| 7 | [Monitoring](TUTORIAL-07-MONITORING.md) | Prometheus metrics (37 metrics), ServiceMonitor, alerting rules, Grafana dashboard |
| 8 | [Migration and Console Plugin](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | PVC migration from stock driver, OpenShift console plugin walkthrough |
| 9 | [COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | Locked COS bucket, a key that cannot delete or unlock, a CBR rule that limits it to the cluster |
| 10 | [Backup and Restore](TUTORIAL-10-BACKUP-AND-RESTORE.md) | Back up a volume on a schedule to a snapshot pool, list the restore points, restore one, delete backups |
| 11 | [Instant VM Snapshots](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md) | Turn on the Sidecar gate, snapshot a running VM in seconds, merge, restore, flatten |
| 12 | [Replicating Running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md) | Copy a running VM with all disks at one point in time to a second cluster through a receiver |
| 13 | [Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | Plan, rewind and fail over replicated VMs with `kubectl failover` |
| 14 | [Restore a Snapshot in the Console](TUTORIAL-14-CONSOLE-RESTORE.md) | Make a snapshot and restore it to a new PVC in the OpenShift console |
| 15 | [Make a VM from the Catalog on a Pool](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | Pick a catalog image and an instance type, choose the pool's StorageClass for the boot disk, and let CDI copy the image |
| 16 | [Backups, Clones and Replication Setup in the Console](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | Schedule and restore backups, clone a volume, and set up a replication receiver in the console |
| 17 | [Get Back One File from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md) | Browse a backup, download a file, restore chosen files into a new or existing PVC, in the console and inside a VM disk |

---

## Reading Order

![Part 1 comes first; Parts 2 to 17 follow from it, with Part 3 after Part 2, Part 5 after Part 4, Part 13 after Part 12 and Part 17 after Part 10](images/tutorial-reading-order.drawio.svg)

Parts 2 to 16 are independent of each other, except that Part 3 follows Part 2, Part 5 follows Part 4, Part 13 follows Part 12 and Part 17 follows Part 10. Pick the parts that match your use case.

---

## Prerequisites (All Parts)

Every tutorial assumes:

1. **ROKS or ROVS cluster** with OpenShift Virtualization enabled (for VM tutorials)
2. **CSI driver deployed** — controller and node pods running:
   ```bash
   oc get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi
   ```
3. **IBM Cloud CLI** with VPC infrastructure plugin (`ibmcloud is`)
4. **`oc` and `virtctl`** CLI tools installed
5. **A clone of the repository.** Several parts build a command-line tool (`make build-backup`, `make build-failover`), run a script from `hack/` or `scripts/`, or install from `charts/`. Run those commands from the root of the clone:
   ```bash
   git clone https://github.com/neil1taylor/ibm-vpc-file-pool-csi.git
   cd ibm-vpc-file-pool-csi
   ```

---

## Namespace Convention

Each tutorial uses a unique namespace to avoid conflicts:

| Part | Namespace |
|------|-----------|
| 1 | `pool-tutorial` |
| 2 | `pool-tutorial-snapshots` |
| 3 | none (Part 3 has no steps to run) |
| 4 | `pool-tutorial-config` |
| 5 | `pool-tutorial-golden` |
| 6 | `pool-tutorial-repl` |
| 7 | `pool-tutorial-monitoring` |
| 8 | `pool-tutorial-ops` |
| 10 | `pool-tutorial-backup` |
| 11 | `vms` (your own VM) |
| 12 | `vms` (your own VM) |
| 13 | `vms` (your own VM) |
| 14 | `pool-tutorial-console` |
| 17 | `pool-tutorial-backup` (continues Part 10) |

Tutorials can be run concurrently on the same cluster without interference.

---

## Next steps

After the tutorials, read these pages.

- [Architecture](ARCHITECTURE.md) — system design and component diagram
- [CRD Spec](CRD-SPEC.md) — all CRD definitions
- [Features](FEATURES.md) — complete feature catalog
- [Troubleshooting](TROUBLESHOOTING.md) — common issues and solutions
- [Install Guide](INSTALL.md) — build, deploy, Helm chart
