# Pool IBM Cloud VPC file shares with the File Pool CSI driver

The IBM VPC File Pool CSI driver gives each Kubernetes volume claim a subdirectory on a few shared IBM Cloud VPC file shares, not one file share per claim.

![The workload pod gets its mount from the CSI Node Agent; the CSI Controller calls the Pool Manager, which calls the IBM VPC Client and the VPC File Share API](docs/images/readme-architecture.drawio.svg)

The diagram shows the parts of the driver. The CSI Controller handles volume requests and asks the Pool Manager for space. The Pool Manager calls the IBM VPC Client, which calls the VPC File Share API when a pool needs a new share. The CSI Node Agent on each worker mounts the share and bind-mounts the volume's folder into the workload pod.

## Terms used in this page

- **Pool** (`FileSharePool`): a group of VPC file shares that the driver manages. Each volume is a folder on one of the shares.
- **Share**: an IBM Cloud VPC file share, an NFS file system that you pay for by size.
- **SubVolume**: the record the driver keeps for each volume. It names the share, the folder and the requested size.
- **PVC**: a PersistentVolumeClaim, a request for a volume.
- **CSI**: Container Storage Interface, the Kubernetes standard that storage drivers follow. See the [CSI documentation](https://kubernetes-csi.github.io/docs/).
- **ROKS** and **ROVS**: Red Hat OpenShift on IBM Cloud, and the same service set up to run VMs with KubeVirt (Red Hat OpenShift Virtualization Service).

The project's other words (restore point, snapshot pool, tier, drain, golden image and the rest) are defined once in [CONTEXT.md](docs/CONTEXT.md).

## Why pool file shares

The standard IBM VPC file CSI driver creates one VPC file share per PVC. That mapping meets three limits quickly:

- **Quota:** VPC accounts cap at 300 file shares. A cluster with many small PVCs uses them up.
- **Speed:** Creating a VPC file share takes 30-90 seconds, and pods wait for storage meanwhile.
- **Cost:** Each share has a 10 GB minimum and its own billing line. Hundreds of small PVCs mean hundreds of minimums.

Pooling reverses the model. The driver pre-provisions a few large shares and hands out subdirectories within them. Creating a subdirectory is instant and makes no VPC API call, and many PVCs share the capacity of one share. A VMware datastore works the same way: one NFS export holds many volumes.

## How it works

A `FileSharePool` custom resource defines a pool of VPC file shares. Each PVC gets a subdirectory on an existing share of the pool:

```
VPC File Share (1 TB)
├── /pvcs/pvc-aaa...    <- PVC-1 (10 GB quota)
├── /pvcs/pvc-bbb...    <- PVC-2 (50 GB quota)
└── /pvcs/pvc-ccc...    <- PVC-3 (20 GB quota)
```

This reduces VPC API calls, speeds up PVC provisioning (a `mkdir` instead of 30-90 seconds for a share), and lowers cost by consolidating storage.

## What the driver does today

**Included** means the feature is in the latest release (the Since column names the first release that had it) and in the driver today, with its maturity: **GA** (ready for production), **Beta** (tested, may change) or **Experimental** (works in the lab; use only for data you can lose). **In progress** means it is being built. **Agreed, not built** means the spec is agreed and building has not started. **Proposed** means a spec is still under review. [FEATURES.md](docs/FEATURES.md) has the details.

The table lists each use case, its status and the release that first had it.

| Use case | Status | Since | Notes |
| --- | --- | --- | --- |
| Many volumes on a few shared file shares | Included, GA | v0.1.0 | The core of the driver. A volume is ready in under a second. |
| A pool grows by itself when it fills | Included, GA | v0.1.0 | New shares are added in the background. Pools are in one zone. |
| Several pools and speed tiers in one cluster | Included, Beta | v0.2.0 | One StorageClass per pool or tier. |
| Take a share out of service (drain) | Included, GA | v0.4.0 | From the command line or the console. |
| VMs from the OpenShift catalog on a pool | Included, Beta | v0.14.0 | The driver raises the memory limit of OpenShift's disk copy pods, which otherwise run out of memory on NFS. |
| Snapshot and restore one volume | Included, Beta | v0.4.0 | A full copy on the same share. |
| Snapshot of a running VM, all disks at one point in time | Included, Beta | v0.14.0 | A short guest freeze. Red Hat does not support the method. |
| Instant VM snapshots (no copy) | Included, Experimental | v0.14.0 | Needs a KubeVirt setting that Red Hat does not support. |
| Clone a volume | Included, Beta | v0.4.0 |  |
| Move volumes from another storage class into a pool | Included, Beta | v0.4.0 | Works for a user with only the edit role since this release. |
| Scheduled backups to a backup pool, with restore points | Included, Experimental | v0.14.0 | Restore and delete from the command line or the console. |
| A second backup copy in IBM Cloud Object Storage | Included, Experimental | v0.14.0 | Locked bucket; key held in Key Protect. |
| Browse a backup and restore single files | Included, Experimental | v0.16.0 | Console file browser and `kubectl backup restore-files`. Part 10 and Part 17 of the tutorials use it. |
| Copy volumes to another cluster on a schedule | Included, Beta | v0.5.0 | Direct NFS or HTTPS receiver. |
| Copy running VMs to another cluster, rewind and fail over | Included, Experimental | v0.14.0 | Restore points; `kubectl failover`. Red Hat does not support the method. |
| Recover from a replication in the console | Included, Experimental | v0.16.0 | The Recovery page and the `Failover` resource. |
| Continuous protection of VMs, recovery point of seconds | Agreed, not built |  | The spec is agreed. Zerto and Veeam CDP are products with a similar aim (an approximate comparison for orientation). |
| Survive the loss of a zone | Agreed, not built |  | The spec is agreed. |
| Snapshot of a whole pool | Agreed, not built |  | The spec is agreed. |
| Metrics and alerts | Included, GA | v0.2.0 | On OpenShift, user workload monitoring must be on ([MONITORING.md](docs/MONITORING.md)). |
| OpenShift console pages | Included, Beta | v0.12.0 | Pools, volumes, snapshots, replication, backups, monitoring, with help on each card and column. |
| Group snapshots (`VolumeGroupSnapshot`) | Not active |  | The code exists; nothing acts on it. A VM snapshot already gives one restore point for all its disks. |
| Golden image syncer | Hidden |  | Use the standard OpenShift catalog instead. |

## Components

The table names each component of the driver, where its code lives and what it does.

| Component | Location | Role |
|-----------|----------|------|
| CSI Controller | `pkg/driver/controller.go` | gRPC handlers for volume lifecycle |
| CSI Node Agent | `pkg/driver/node.go` | NFS mount + bind-mount into pods |
| Pool Manager | `pkg/pool/manager.go` | Core brain: allocation, deallocation, expansion, snapshots, clones |
| Share Selection | `pkg/pool/share.go` | Spread (most free) or binpack (least free) strategy |
| Clone Worker | `pkg/pool/clone_worker.go` | Async clone operations |
| Replication Controller | `pkg/pool/replication_controller.go` | Cross-region disaster recovery with incremental rsync |
| Hook Orchestrator | `pkg/hooks/` | Lifecycle hooks (exec + HTTP) for replication |
| Admission Webhooks | `pkg/webhook/` | Validating webhooks for all CRD types |
| Migration CLI | `pkg/migrate/` | Migrate PVCs from stock IBM CSI driver |
| IBM VPC Client | `pkg/ibmcloud/client.go` | Thin wrapper around VPC file share API |
| CRD Types | `api/v1alpha1/` | FileSharePool, SubVolume, Snapshot, ReplicationPolicy, BackupPolicy, BackupRestore, VolumeGroupSnapshot (not active), Hook |

## Custom resources

- **FileSharePool** (cluster-scoped) — defines a pool of VPC file shares with allocation strategy, auto-expansion, and capacity limits
- **SubVolume** (cluster-scoped) — tracks individual PVC allocations: which share, subdirectory path, requested size, and clone/snapshot state
- **Snapshot** (cluster-scoped) — tracks a snapshot of a SubVolume on the same share
- **ReplicationPolicy** (cluster-scoped) — defines replication from a pool to a destination, with pre/post-sync lifecycle hooks and incremental rsync
- **BackupPolicy** (cluster-scoped) — backs up the PVCs and VMs it selects into a snapshot pool, on a schedule
- **BackupRestore** (cluster-scoped) — one request to restore a backup into a new PVC
- **VolumeGroupSnapshot** (cluster-scoped) — not active; nothing acts on it

## Get started

You need Kubernetes 1.28 or later, an IBM Cloud VPC, and `kubectl` and `helm` (version 3). [START-HERE.md](docs/START-HERE.md) takes you from an empty pool to a first volume. [INSTALL.md](docs/INSTALL.md) installs the driver and sets up the IBM Cloud API key.

## Reading order

### Get started

1. [Getting started with the IBM VPC File Pool CSI driver](docs/START-HERE.md)
2. [Install the IBM VPC File Pool CSI driver on IBM Cloud](docs/INSTALL.md)
3. [Create and use volumes with the IBM VPC File Pool CSI driver](docs/USER-GUIDE.md)
4. [Review the features of the IBM VPC File Pool CSI driver](docs/FEATURES.md)
5. [Find answers about the IBM VPC File Pool CSI driver](docs/FAQ.md)

### Tutorials

6. [Choose a tutorial for the IBM VPC File Pool CSI driver](docs/TUTORIAL.md)
7. [Create a File Pool CSI pool, PVCs and a KubeVirt VM](docs/TUTORIAL-01-POOL-CREATION.md)
8. [Take snapshots and clones with the File Pool CSI driver](docs/TUTORIAL-02-SNAPSHOTS-AND-CLONES.md)
9. [Use hooks and snapshot alternatives with File Pool CSI](docs/TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md)
10. [Configure File Pool CSI pools with tiers and draining](docs/TUTORIAL-04-POOL-CONFIGURATION.md)
11. [Provision golden images on File Pool CSI pool storage](docs/TUTORIAL-05-GOLDEN-IMAGES.md)
12. [Replicate File Pool CSI volumes to DR and fail over](docs/TUTORIAL-06-REPLICATION-AND-FAILOVER.md)
13. [Monitor File Pool CSI pools with Prometheus and Grafana](docs/TUTORIAL-07-MONITORING.md)
14. [Migrate PVCs to File Pool CSI and use the console plugin](docs/TUTORIAL-08-MIGRATION-AND-CONSOLE.md)
15. [Create a locked COS backup bucket for File Pool CSI](docs/TUTORIAL-09-COS-BACKUP-BUCKET.md)
16. [Back up and restore a volume with File Pool CSI BackupPolicy](docs/TUTORIAL-10-BACKUP-AND-RESTORE.md)
17. [Take instant snapshots of running VMs with File Pool CSI](docs/TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md)
18. [Replicate running VMs to a second cluster with File Pool CSI](docs/TUTORIAL-12-REPLICATING-RUNNING-VMS.md)
19. [Fail over running VMs to a DR cluster with File Pool CSI](docs/TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md)
20. [Restore a File Pool CSI snapshot in the OpenShift console](docs/TUTORIAL-14-CONSOLE-RESTORE.md)
21. [Create a VM from the catalog on a File Pool CSI pool](docs/TUTORIAL-15-VM-FROM-THE-CATALOG.md)
22. [Back up and replicate File Pool CSI volumes in the console](docs/TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md)
23. [Restore single files from a File Pool CSI backup](docs/TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

### Plan and configure

24. [Configure the File Pool CSI driver with Helm chart values](docs/HELM-VALUES.md)
25. [Set up IBM Cloud credentials for the File Pool CSI driver](docs/API-KEY-SETUP.md)
26. [Plan File Pool CSI capacity: pools, shares, IOPS and quota](docs/CAPACITY-PLANNING.md)
27. [Plan VPC Networking for the IBM VPC File Pool CSI Driver](docs/VPC-NETWORKING.md)
28. [Configure File Pool CSI custom resources: CRD reference](docs/CRD-SPEC.md)
29. [Deployment Notes: IBM VPC File Pool CSI Driver on ROVS](docs/DEPLOYMENT-NOTES.md)
30. [Upgrade the IBM VPC File Pool CSI driver between versions](docs/UPGRADE-GUIDE.md)

### Operate

31. [Operate the File Pool CSI driver: daily checks and runbooks](docs/DAY2-OPERATIONS.md)
32. [Monitor the File Pool CSI driver: metrics, alerts, dashboard](docs/MONITORING.md)
33. [Back up and recover File Pool CSI volumes on IBM Cloud](docs/BACKUP-RECOVERY.md)
34. [Create KubeVirt VM golden images on File Pool CSI pools](docs/GOLDEN-IMAGE-WORKFLOW.md)
35. [Secure the IBM VPC File Pool CSI driver and report flaws](docs/SECURITY.md)
36. [Why does my IBM VPC File Pool CSI volume fail?](docs/TROUBLESHOOTING.md)
37. [Tune File Pool CSI performance: NFS, shares, IOPS and nodes](docs/PERFORMANCE-TUNING.md)
38. [Known limitations of the File Pool CSI driver](docs/KNOWN-LIMITATIONS.md)
39. [Get help with the IBM VPC File Pool CSI driver](docs/SUPPORT.md)

### Understand the design

40. [Understand How the IBM VPC File Pool CSI Driver Works](docs/OVERVIEW.md)
41. [Look Up the Terms Used by the IBM VPC File Pool CSI Driver](docs/CONTEXT.md)
42. [Review the IBM VPC File Pool CSI Driver Architecture](docs/ARCHITECTURE.md)
43. [Understand IBM VPC File Pool CSI Data Consistency](docs/CONSISTENCY-MODEL.md)
44. [Understand VM Disk Formats on File Pool CSI NFS Volumes](docs/VM-DISK-FORMATS.md)
45. [Implement the CSI gRPC interface in the File Pool CSI driver](docs/CSI-INTERFACE.md)
46. [Call the IBM VPC API from the File Pool CSI driver](docs/IBM-VPC-API.md)
47. [Create and manage volume clones with File Pool CSI driver](docs/VOLUME-CLONING.md)
48. [Take instant VM snapshots with the File Pool CSI driver](docs/VM-INSTANT-SNAPSHOTS.md)
49. [Plan coordinated volume group snapshots in File Pool CSI](docs/VOLUME-GROUP-SNAPSHOTS.md)
50. [Replicate File Pool CSI volumes to another region for DR](docs/CROSS-REGION-DR.md)

### Releases and examples

51. [Read the release history of the IBM VPC File Pool CSI driver](CHANGELOG.md)
52. [Apply File Pool CSI example manifests with kubectl](examples/README.md)

## Next steps

- Start with [Getting started](docs/START-HERE.md) to make a first pool and volume.
- [Install the driver](docs/INSTALL.md) on your own cluster and set up its [credentials](docs/API-KEY-SETUP.md).
- Pick a tutorial from [the tutorial index](docs/TUTORIAL.md).

## License

[Apache License 2.0](LICENSE)
