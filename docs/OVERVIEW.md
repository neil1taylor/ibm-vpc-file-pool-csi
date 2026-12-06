# Understand How the IBM VPC File Pool CSI Driver Works

The driver has two parts: a controller that picks a file share for each new PVC and a node agent that mounts it into the pod. This page explains each.

For the full technical reference, see [Architecture](ARCHITECTURE.md). For the meaning of project words such as pool, share and SubVolume, see [CONTEXT.md](CONTEXT.md).

## Terms used in this page

- **PVC**: a PersistentVolumeClaim, the request a user makes for storage.
- **CR**: a custom resource, a Kubernetes object that the driver defines. A SubVolume CR records one allocation.
- **Deployment**: a Kubernetes workload that keeps a set number of identical pods running.
- **DaemonSet**: a Kubernetes workload that runs one pod on every worker node.
- **Leader election**: when several replicas run, only one does the work and the others wait to take over.
- **Bind-mount**: a mount that makes an existing directory visible at a second path. Here it shows one subdirectory of a share inside a pod.
- **Pool, share and SubVolume**: defined in [CONTEXT.md](CONTEXT.md#storage).

## The Two Main Pieces

The driver runs two things on your cluster:

1. **Controller** (one instance) — decides *where* each PVC goes
2. **Node Agent** (one per worker node) — does the actual *mounting*

![A created PVC goes to the controller, which records a SubVolume CR; the node agent then mounts the share and bind-mounts the subdirectory into the pod](images/overview-controller-and-node-agent.drawio.svg)

## Controller

The controller is a Deployment (single replica with leader election). It handles volume lifecycle at the cluster level.

**When a PVC is created**, the controller:

1. Looks at the pool of pre-created VPC file shares
2. Picks a share that has enough free space (using a spread or binpack strategy)
3. Creates a **SubVolume CR** to record the allocation — "PVC X lives on share Y at path `/pvcs/pvc-xyz`"
4. Returns the share's NFS IP and subdirectory path back to Kubernetes

This takes less than a second because it's just picking an existing share and writing a CR — no VPC API calls.

**When a PVC is deleted**, the controller removes the SubVolume CR and updates capacity tracking.

### Pool Manager (runs inside the controller)

The Pool Manager is a background reconciler that handles the slow VPC API work so the controller doesn't have to:

- Creates new VPC file shares when the pool is running low on space (auto-expansion). A PVC request that finds no share with room, with `autoExpand` on, also creates one itself and is told to retry.
- Monitors share health via the VPC API
- Marks unhealthy shares as draining (no new PVCs, existing ones keep working)
- Updates pool status and Prometheus metrics

VPC API calls take 30-90 seconds each, which is why they happen here in the background. The one exception is auto-expand: a PVC create request that finds no share with room calls the VPC API itself (see [Architecture](ARCHITECTURE.md)).

For the Pool Manager interface and reconciliation data flows, see [Architecture > Pool Manager](ARCHITECTURE.md#3-pool-manager).

## Node Agent

The node agent is a DaemonSet (one pod per worker node). It handles the actual NFS mounts and bind-mounts.

**When a pod starts** that uses a pooled PVC, the node agent on that node:

1. **Mounts the NFS share** — at the staging folder kubelet gives for this volume, if that folder is not already mounted. Uses `soft,timeo=600,retrans=3` so pods get errors instead of hanging if NFS goes down.
2. **Creates the subdirectory** — `/pvcs/pvc-xyz` on the share, if it doesn't already exist (with the configured UID/GID/permissions).
3. **Bind-mounts the subdirectory** into the pod's volume path. The pod only sees its own subdirectory, not the whole share.

**When a pod stops**, the node agent removes the bind-mount. The NFS mount stays as long as another pod on that node still uses the same volume.

### Mount Caching

The node agent keeps one NFS mount per staged volume. A second pod on the same volume reuses that mount. A different volume on the same share is mounted again (the volume ID includes the PV name, so kubelet gives it its own staging folder). Each pod gets its own bind-mount of its volume's subdirectory.

```
NFS mount (1 per staged volume):
  10.240.1.5:/ → <staging folder of volume aaa>/
  10.240.1.5:/ → <staging folder of volume bbb>/

Bind-mounts (1 per pod):
  <staging folder of aaa>/pvcs/pvc-aaa/ → Pod A /data/
  <staging folder of aaa>/pvcs/pvc-aaa/ → Pod A2 /data/   (reuses the mount)
  <staging folder of bbb>/pvcs/pvc-bbb/ → Pod B /data/
```

For cross-zone IP selection and the nsenter mount wrapper, see [Architecture > CSI Node Agent](ARCHITECTURE.md#2-csi-node-agent-daemonset).

## Other Components

These run inside the controller pod but handle specialized tasks:

| Component | What it does | More detail |
|-----------|-------------|-------------|
| **IBM VPC Client** | Thin wrapper around the VPC file share API. All VPC calls go through here. | [IBM VPC API](IBM-VPC-API.md) |
| **Clone Worker** | Copies data for volume clones in the background. Every clone runs async, in a Kubernetes Job. | [Volume Cloning](VOLUME-CLONING.md) |
| **Replication Controller** | Disaster recovery and backup copies. It copies plain volumes with rsync and running VMs with QEMU, on a schedule. | [Cross-Region DR](CROSS-REGION-DR.md) |
| **Backup Controller** | Turns each `BackupPolicy` into replication policies that copy to a snapshot pool, and reports the state of each backed-up volume. | [Backup and Recovery](BACKUP-RECOVERY.md) |
| **Hook Orchestrator** | Runs pre/post lifecycle hooks (exec commands in pods, or HTTP webhooks) for replication. | [Architecture > Hook Orchestrator](ARCHITECTURE.md#8-hook-orchestrator) |
| **Admission Webhooks** | Validates CRD fields at admission time so bad configs are rejected immediately. | [Architecture > Admission Webhooks](ARCHITECTURE.md#9-admission-webhooks) |

## What Lives Where

All state is stored in Kubernetes CRDs — no external database, no ConfigMaps for state.

| CRD | Purpose |
|-----|---------|
| **FileSharePool** | Defines a pool: zone, share size, max shares, allocation strategy, auto-expand settings |
| **SubVolume** | Tracks one PVC's allocation: which share, subdirectory path, requested size |
| **Snapshot** | A copy of one volume on the same share (see [CONTEXT.md](CONTEXT.md#snapshot)) |
| **ReplicationPolicy** | Replication schedule and configuration |
| **BackupPolicy** | What to back up, how often and for how long |
| **BackupRestore** | One request to restore a backup into a new PVC |
| **VolumeGroupSnapshot** | Not active. Nothing acts on it |

For full CRD definitions, see [CRD Specification](CRD-SPEC.md).

## Summary

| | Controller | Node Agent |
|---|---|---|
| **Runs as** | Deployment (1 replica) | DaemonSet (1 per node) |
| **Job** | Pick shares, record allocations, manage pool | Mount NFS, bind-mount subdirs into pods |
| **Calls VPC API?** | Yes (via Pool Manager, in background) | No |
| **CRD access** | Read/write FileSharePool + SubVolume | Read-only (gets info from CSI RPCs) |
| **Speed** | CreateVolume < 1 second | NFS mount 1-5 seconds, bind-mount < 1 second |

## Next steps

- [ARCHITECTURE.md](ARCHITECTURE.md) gives the full design.
- [INSTALL.md](INSTALL.md) installs the driver.
- [CONTEXT.md](CONTEXT.md) defines the terms.
