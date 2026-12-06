# Create and use volumes with the IBM VPC File Pool CSI driver

Use pools, PVCs, snapshots and clones with the IBM VPC File Pool CSI driver on ROKS, ROVS or IKS. This guide is for application and cluster users.

For the meaning of project words such as pool, share, SubVolume and snapshot, see [CONTEXT.md](CONTEXT.md).

## Terms used in this guide

- **Pool** (`FileSharePool`): a group of VPC file shares that the driver manages. Each volume is a folder on one share.
- **Share**: an IBM Cloud VPC file share.
- **SubVolume**: the record the driver keeps for each volume.
- **StorageClass**: the Kubernetes object that a claim names to pick a storage backend. The driver makes one for each pool.
- **PVC**: a PersistentVolumeClaim, a request for a volume.

## How It Works

The IBM VPC File Pool CSI Driver changes the relationship between PVCs and VPC file shares. Instead of one PVC creating one share, many PVCs share a common pool of large file shares. Each PVC gets its own subdirectory on a share.

![With the stock driver each PVC gets its own 10 GB share; with this driver many PVCs share one 2 TB share, each in its own subdirectory](images/user-guide-pooling.drawio.svg)

This means PVCs provision in under a second (a mkdir vs. a 30-90 second API call), you use a fraction of your 300-share quota, and small PVCs don't each waste a 10 GB minimum allocation.

---

## Quick Start

Get a PVC running in 4 steps:

```bash
# 1. Create a pool (if one doesn't exist yet)
kubectl apply -f examples/basic/pool.yaml
kubectl get filesharepools -w          # Wait for Phase: Ready (~60 seconds)

# 2. Create a StorageClass
kubectl apply -f examples/basic/storageclass.yaml

# 3. Create a PVC
kubectl apply -f examples/basic/pvc.yaml
kubectl get pvc my-app-data            # Should be Bound within seconds

# 4. Use the PVC in a pod
kubectl apply -f examples/basic/pod.yaml
kubectl logs my-app-pod                # Should print "Hello from pool CSI"
```

See `examples/` for more patterns: multi-zone, StatefulSet, shared RWX, tiered performance, custom permissions, and data retention.

---

## Concepts

### FileSharePool

A `FileSharePool` is a cluster-scoped custom resource that defines a pool of VPC file shares. It specifies the zone, storage profile, share size, and capacity management rules. The driver's controller watches these resources and ensures enough VPC file shares exist to serve PVC requests.

You can have multiple pools for different use cases — for example a high-IOPS pool for databases and a standard pool for application configs.

### SubVolume

A `SubVolume` is a cluster-scoped custom resource that tracks a single PVC's allocation. It records which share the PVC's subdirectory lives on, the mount target IP, the subdirectory path, and the requested capacity. SubVolumes are created automatically when you create a PVC and deleted when the PVC is deleted.

### StorageClass

A standard Kubernetes `StorageClass` that references a pool by name. You create PVCs against this StorageClass just like any other CSI driver.

---

## Managing Pools

### Creating a Pool

```yaml
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: general-purpose
spec:
  zone: us-south-1
  profile: dp2
  shareSizeGB: 2000
  maxShares: 10
  initialShares: 1
  autoExpand: true
  expandThresholdPercent: 80
  allocationStrategy: spread
  defaultPermissions: "0755"
  defaultUID: 1000    # UID owner for subdirectories
  defaultGID: 1000    # GID owner for subdirectories
  # Authentication is handled globally via secret-common-lib (no secretRef needed)
  mountOptions:
    - nfsvers=4.1
    - soft
    - timeo=600
    - retrans=3
```

```bash
kubectl apply -f pool.yaml
```

Wait for the pool phase to become `Ready`:

```bash
kubectl get filesharepools
```

```
NAME              ZONE         PROFILE  SHARES  CAPACITY  ALLOCATED  PVCS  PHASE
general-purpose   us-south-1   dp2      1       2000      0          0     Ready
```

### Pool Sizing Guidance

| Workload Type | Suggested Profile | Share Size | IOPS | Strategy |
|---------------|-------------------|------------|------|----------|
| General workloads (configs, logs, small apps) | dp2 | 1000-2000 GB | 1,000 | spread |
| Databases, analytics | dp2 | 2000-4000 GB | set `spec.iops` (higher) | spread |
| CI/CD ephemeral volumes | dp2 | 500-1000 GB | unset (100) | binpack |
| Shared team storage | dp2 | 4000+ GB | 1,000 or more | spread |

Rules of thumb:
- A `shareSizeGB` that holds 50-200 PVCs avoids adding a share often. If most PVCs are 1-5 GB, a 1 TB share gives you 200-1000 PVCs per share.
- **maxShares** controls your maximum VPC file share quota usage per pool. With 300 shares per account, budget across your pools and the stock IBM CSI driver.
- **expandThresholdPercent** at 80% means a new share is created when 80% of the pool's total capacity is allocated. This gives a buffer so PVCs don't fail while the new share is being created (30-90 seconds).
- **allocationStrategy**: `spread` distributes PVCs evenly across shares (better fault isolation); `binpack` fills shares before starting new ones (fewer shares used, but higher blast radius if one fails).

### Viewing Pool Status

```bash
# Summary
kubectl get filesharepools

# Detailed status with per-share breakdown
kubectl get filesharepool general-purpose -o yaml
```

The status section shows each share's ID, mount target IP, total/allocated capacity, PVC count, and health state.

### Multi-Zone Clusters

Each pool lives in one zone (`spec.zone`), and all its shares are created in that zone. In security group access mode, each share has one mount target, in that zone. A pool without `accessorZones` serves only volumes in its own zone. To let nodes in other zones use the pool, list those zones in `spec.accessorZones`: the volumes then also accept pods in those zones, which mount the share across zones through the home-zone mount target, and the pool's StorageClass waits for the first consumer before it binds. IBM documents cross-zone mounting for security group mode; this project has not tested it on a multi-zone cluster. The `subnetID` of an accessor zone is not used.

Cross-zone traffic adds latency. To keep data and traffic in one zone, create one pool per zone:

```yaml
# pool-south-1.yaml
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: general-us-south-1
spec:
  zone: us-south-1
  # ...rest of spec
---
# pool-south-2.yaml
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: general-us-south-2
spec:
  zone: us-south-2
  # ...rest of spec
```

Then create a StorageClass per zone, or a single StorageClass with `volumeBindingMode: WaitForFirstConsumer` and topology awareness (the driver will pick the pool matching the pod's zone).

### Expanding a Pool Manually

If `autoExpand` is `false` or you want to proactively add capacity:

```bash
# Option 1: Increase maxShares and let the reconciler add shares as needed
kubectl patch filesharepool general-purpose --type merge -p '{"spec":{"maxShares":15}}'

# Option 2: Lower expandThresholdPercent so the reconciler adds a share sooner
# (Changing shareSizeGB only sets the size of shares created afterwards;
#  existing shares keep their size.)
```

### Draining a Share

If you need to take a share out of rotation (e.g., for maintenance or migration), the pool manager supports a draining state where no new PVCs are allocated to that share but existing PVCs continue to work. This is managed automatically when the VPC API reports a share as degraded.

To drain a share by hand, add its ID to `spec.drainShares` on the pool. See [DAY2-OPERATIONS.md](DAY2-OPERATIONS.md).

---

## StorageClasses

### Default StorageClass

The installation creates a default StorageClass:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ibm-vpc-file-pool
provisioner: vpc-file-pool.csi.ibm.io
parameters:
  pool: general-purpose
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
  - soft
  - timeo=600
  - retrans=3
```

### Custom StorageClasses

Create StorageClasses for different use cases:

```yaml
# High-security: specific UID/GID, restricted permissions
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ibm-vpc-file-pool-secure
provisioner: vpc-file-pool.csi.ibm.io
parameters:
  pool: general-purpose
  uid: "65534"
  gid: "65534"
  permissions: "0700"
reclaimPolicy: Delete
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
  - soft
  - timeo=600
  - retrans=3
---
# Retain data after PVC deletion
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ibm-vpc-file-pool-retain
provisioner: vpc-file-pool.csi.ibm.io
parameters:
  pool: general-purpose
reclaimPolicy: Retain
volumeBindingMode: Immediate
allowVolumeExpansion: true
mountOptions:
  - nfsvers=4.1
  - soft
  - timeo=600
  - retrans=3
```

### StorageClass Parameters Reference

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `pool` | Yes | — | Name of the `FileSharePool` CR to allocate from |
| `uid` | No | Pool's `defaultUID` | Unix UID owner for the subdirectory |
| `gid` | No | Pool's `defaultGID` | Unix GID owner for the subdirectory |
| `permissions` | No | Pool's `defaultPermissions` | Unix permissions (e.g., `"0755"`) |

---

## Working with PVCs

### Creating a PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-data
  namespace: default
spec:
  accessModes:
    - ReadWriteMany        # NFS supports RWX natively
  storageClassName: ibm-vpc-file-pool
  resources:
    requests:
      storage: 5Gi
```

```bash
kubectl apply -f pvc.yaml

# PVC should bind within seconds
kubectl get pvc my-app-data
```

### Access Modes

Since the underlying storage is NFS, all access modes work:

| Mode | Supported | Description |
|------|-----------|-------------|
| `ReadWriteOnce` (RWO) | Yes | Single node read-write |
| `ReadOnlyMany` (ROX) | Yes | Multiple nodes read-only |
| `ReadWriteMany` (RWX) | Yes | Multiple nodes read-write |
| `ReadWriteOncePod` (RWOP) | Yes | Single pod read-write (K8s 1.29+) |

**RWX is the natural fit** for this driver since NFS is inherently multi-reader/writer. Use it for shared storage across replicas, batch jobs, and cross-pod data.

### Using a PVC in a Pod

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
        - name: app
          image: my-app:latest
          volumeMounts:
            - name: data
              mountPath: /data
          securityContext:
            runAsUser: 1000        # Should match StorageClass uid
            runAsGroup: 1000       # Should match StorageClass gid
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: my-app-data
```

### Expanding a PVC

```bash
# Edit the PVC to request more storage
kubectl patch pvc my-app-data -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'

# Check the new size
kubectl get pvc my-app-data
```

Expansion is nearly instant — the driver updates the allocation tracking in the SubVolume CR. No VPC API call is needed unless the share itself needs to grow.

**Note:** You can only expand, not shrink. This is a Kubernetes-wide constraint on PVCs.

### Deleting a PVC

```bash
kubectl delete pvc my-app-data
```

What happens depends on the StorageClass's reclaim policy:

- **Delete** (default): The subdirectory and all its contents are removed from the share. The SubVolume CR is deleted. Capacity is freed in the pool.
- **Retain** (`reclaimPolicy: Retain` on the StorageClass): Kubernetes keeps the PersistentVolume and never asks the driver to delete it. The SubVolume CR and the subdirectory stay too. Clean them up by hand when the data is no longer needed.

### Viewing SubVolumes

```bash
# All subvolumes
kubectl get subvolumes

# Detailed view
kubectl get subvolumes -o wide

# Filter by pool
kubectl get subvolumes -l storage.ibmcloud.io/pool=general-purpose

# Filter by share
kubectl get subvolumes -l storage.ibmcloud.io/share-id=r006-xxxx

# Detailed status for a specific subvolume
kubectl get subvolume pvc-abc123 -o yaml
```

---

## Create a VM with its boot disk on a pool

Use the standard OpenShift Virtualization catalog. The driver needs no special image setup.

1. In the OpenShift console, open **Virtualization** and then the **Catalog**.
2. Pick a catalog image, such as CentOS Stream 9 or RHEL 9, and an instance type.
3. For the boot disk, choose the pool's StorageClass.
4. Create the VM.

CDI copies the catalog image onto the pool, then the VM starts. [Part 15 of the tutorial series](TUTORIAL-15-VM-FROM-THE-CATALOG.md) walks through it. In one test run, a RHEL 9 VM had its guest agent about 103 seconds after it was created.

The controller keeps the memory limit of CDI's copy pods at least 8Gi. Without it, the copy pod is killed for lack of memory. On ROVS, IBM manages the virtualization settings; see [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md#cdi-containerized-data-importer-compatibility). If a copy fails, see [TROUBLESHOOTING.md](TROUBLESHOOTING.md#why-is-the-cdi-copy-pod-oomkilled-when-a-vm-disk-is-copied-onto-a-pool).

Golden images (`spec.goldenImages`) are hidden and kept for possible later use. See [GOLDEN-IMAGE-WORKFLOW.md](GOLDEN-IMAGE-WORKFLOW.md).

---

## Snapshots

### Creating a Snapshot

Create a `VolumeSnapshot` referencing an existing PVC to capture a point-in-time copy of the data:

```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: my-app-snapshot
  namespace: default
spec:
  volumeSnapshotClassName: ibm-vpc-file-pool
  source:
    persistentVolumeClaimName: my-app-data
```

```bash
kubectl apply -f snapshot.yaml

# Check snapshot status
kubectl get volumesnapshot my-app-snapshot
```

For a plain volume, the snapshot is a directory copy under `/pvcs/.snapshots/` on the same share, and its creation time is proportional to data size. For a VM disk, it is a QEMU copy or an instant snapshot (see [CONTEXT.md](CONTEXT.md#snapshot)).

### Restoring from a Snapshot

Create a new PVC with `dataSource` referencing the snapshot:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-restored
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: ibm-vpc-file-pool
  resources:
    requests:
      storage: 5Gi
  dataSource:
    name: my-app-snapshot
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
```

### Deleting a Snapshot

```bash
kubectl delete volumesnapshot my-app-snapshot
```

This removes the snapshot directory and frees capacity on the share.

---

## Volume Cloning

### Cloning a PVC

Create a new PVC with `dataSource` referencing an existing PVC:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-app-clone
  namespace: default
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: ibm-vpc-file-pool
  resources:
    requests:
      storage: 5Gi          # Must be >= source PVC size
  dataSource:
    kind: PersistentVolumeClaim
    name: my-app-data        # Source PVC in the same namespace
```

```bash
kubectl apply -f clone-pvc.yaml

# Check clone status
kubectl get subvolumes -l storage.ibmcloud.io/clone-source
```

Every clone is asynchronous, whatever the volume size. The PVC binds immediately but pods wait in `ContainerCreating` until the background copy completes. Monitor progress via the SubVolume CR's `cloneStatus` field.

### Clone Consistency

- For full consistency, scale down the application or pause writes before cloning.
- If the source is being actively written to, each file is individually consistent (NFS close-to-open), but cross-file relationships are not guaranteed.
- **Do not clone running VM disk images** — the clone will be corrupt.

---

## Volume Group Snapshots

> **Not active.** The driver does not act on `VolumeGroupSnapshot` records. The hooks never run and there is no plan to turn them on. The examples below do nothing. A running VM with several disks does not need group snapshots: its snapshots show one restore point already (see [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md)).

Group snapshots coordinate the snapshot of multiple related PVCs in a single operation.

### Creating a Group Snapshot

```yaml
apiVersion: storage.ibmcloud.io/v1alpha1
kind: VolumeGroupSnapshot
metadata:
  name: myapp-group-snap
spec:
  poolName: general-purpose
  sourcePVCs:
    - pvcName: myapp-data
      pvcNamespace: default
    - pvcName: myapp-wal
      pvcNamespace: default
    - pvcName: myapp-config
      pvcNamespace: default
  failurePolicy: Abort          # Abort or Continue
```

```bash
kubectl apply -f group-snapshot.yaml

# Check group snapshot status
kubectl get volumegroupsnapshots myapp-group-snap
```

### Group Snapshot Consistency

Without quiesce hooks (current implementation), group snapshots provide **best-effort coordinated** consistency — SubVolumes are copied sequentially with an inconsistency window equal to the total copy duration.

For workloads requiring cross-PVC consistency, scale down the application before taking the group snapshot.

### Deleting a Group Snapshot

```bash
kubectl delete volumegroupsnapshot myapp-group-snap
```

This deletes all member snapshots and frees the associated capacity.

---

## Coexistence with the Stock IBM CSI Driver

This driver runs alongside the stock `ibm-vpc-file-csi-driver` without conflict. They use different provisioner names:

| Driver | Provisioner Name |
|--------|-----------------|
| Stock IBM File CSI | `vpc.file.csi.ibm.io` |
| Pool File CSI (this driver) | `vpc-file-pool.csi.ibm.io` |

Use the stock driver for workloads that need a dedicated share with isolated IOPS (e.g., a high-traffic database). Use the pool driver for everything else — application configs, shared data, CI/CD volumes, log storage, and any workload where fast provisioning and efficient quota usage matter more than per-PVC IOPS isolation.

Both StorageClasses can exist at the same time. Pods pick which driver to use by referencing the appropriate StorageClass.

---

## Monitoring

### Prometheus Metrics

The controller exposes metrics on `:8080/metrics`. Scrape this endpoint with Prometheus or use the ServiceMonitor if your cluster runs the Prometheus Operator.

The table lists the key metrics.

| Metric | Type | Description |
|--------|------|-------------|
| `vpc_file_pool_capacity_gb` | Gauge | Total capacity across all shares in a pool |
| `vpc_file_pool_allocated_gb` | Gauge | Total allocated (requested) capacity in a pool |
| `vpc_file_pool_pvc_count` | Gauge | Number of active PVCs in a pool |
| `vpc_file_pool_share_count` | Gauge | Number of VPC file shares in a pool |
| `vpc_file_pool_allocations_total` | Counter | Cumulative PVC allocations (by pool; status `success`, `error`, `deallocate_success` or `deallocate_error`) |
| `vpc_file_pool_allocation_duration_seconds` | Histogram | Time to allocate a PVC (under 1 second in steady state) |
| `vpc_file_pool_api_calls_total` | Counter | VPC API calls (by operation, success/error) |
| `vpc_file_pool_api_call_duration_seconds` | Histogram | VPC API call duration |

### Recommended Alerts

```yaml
# Pool near capacity
- alert: FileSharePoolNearCapacity
  expr: vpc_file_pool_allocated_gb / vpc_file_pool_capacity_gb > 0.9
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "File share pool {{ $labels.pool }} is over 90% allocated"

# Pool at max shares
- alert: FileSharePoolAtMaxShares
  expr: vpc_file_pool_share_count >= on(pool) group_left max by(pool) (vpc_file_pool_max_shares)
  for: 1m
  labels:
    severity: critical
  annotations:
    summary: "File share pool {{ $labels.pool }} has reached max shares and cannot auto-expand"

# PVC allocation failures
- alert: FileSharePoolAllocationFailures
  expr: rate(vpc_file_pool_allocations_total{status="error"}[5m]) > 0
  for: 2m
  labels:
    severity: warning
  annotations:
    summary: "PVC allocations failing in pool {{ $labels.pool }}"

# VPC API errors
- alert: VPCAPIErrors
  expr: rate(vpc_file_pool_api_calls_total{status="error"}[5m]) > 0.1
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "VPC API errors detected for {{ $labels.operation }}"
```

### Checking Pool Health

```bash
# Quick health check
kubectl get filesharepools

# If a pool shows "Degraded", check which share is unhealthy
kubectl get filesharepool <pool-name> -o jsonpath='{range .status.shares[*]}{.shareID}{"\t"}{.state}{"\n"}{end}'

# Check controller logs for reconciliation errors
kubectl logs -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller -c csi-controller --tail=50
```

---

## Troubleshooting

Here are the three most common issues. For the full troubleshooting guide (pool issues, VPC API errors, mount debugging, metrics, logging), see [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

### PVC Pending: "pool not found"

The `pool` parameter in the StorageClass doesn't match any `FileSharePool` CR name. Verify with:
```bash
kubectl get filesharepools
kubectl get storageclass <sc-name> -o jsonpath='{.parameters.pool}'
```

### NFS mount failed

TCP port 2049 is blocked between worker nodes and NFS mount targets. Check security group rules. See [TROUBLESHOOTING.md — Mount Issues](TROUBLESHOOTING.md#why-does-the-nfs-mount-fail-with-exit-status-32) for detailed steps.

### Permission denied

UID/GID mismatch between the pod's `securityContext` and the StorageClass's `uid`/`gid` parameters. See [TROUBLESHOOTING.md — Permission denied](TROUBLESHOOTING.md#why-does-my-pod-get-permission-denied-when-it-writes-to-the-volume) for details.

---

## Frequently Asked Questions

**Q: Can I use this with OpenShift?**
Yes. The driver is fully compatible with ROKS and ROVS (Red Hat OpenShift on IBM Cloud). On OpenShift, the node agent requires the `privileged` SCC, which is standard for all CSI node agents. The chart's ClusterRole lets the node agent use the `privileged` SCC. If your cluster does not grant it, bind the SCC to the node agent's ServiceAccount with `oc adm policy add-scc-to-user privileged -z <node service account> -n kube-system`.

**Q: What happens if a VPC file share goes down?**
All PVCs on that share will experience I/O errors until the share recovers. IBM VPC File Storage has 99.999% availability with HA-paired nodes, so this is extremely rare. The pool manager will detect the degraded state and stop allocating new PVCs to that share. Existing PVCs recover automatically when the share comes back.

**Q: Can I migrate existing PVCs from the stock IBM CSI driver to this driver?**
Not in-place — Kubernetes doesn't support changing a PV's CSI driver. You would need to create a new PVC with the pool StorageClass, copy the data (e.g., with `rsync` in a pod that mounts both PVCs), then switch your application to the new PVC. The `kubectl migrate` plugin does this for you. See [TUTORIAL-08-MIGRATION-AND-CONSOLE.md](TUTORIAL-08-MIGRATION-AND-CONSOLE.md).

**Q: Is there per-PVC quota enforcement?**
Currently, quotas are advisory (soft enforcement). The driver tracks allocated vs. requested capacity in SubVolume CRs, and the metrics/alerts system will warn you when a PVC exceeds its allocation. Hard per-subdirectory quotas depend on NFS server-side project quota support, which IBM VPC File Storage does not currently expose. If hard quotas are critical for your use case, use the stock IBM CSI driver for those specific workloads.

**Q: How many PVCs can I have per share?**
There's no hard limit in the driver. The practical limits are the share's total capacity and the NFS server's ability to handle concurrent connections. In testing, hundreds of PVCs per share work well. If you're running thousands, monitor NFS connection counts and consider spreading across more shares (use the `spread` allocation strategy).

**Q: Can I use this across multiple availability zones?**
Yes. One pool serves pods in every zone through the share's single mount target, which sits in the pool's zone. This has not yet been tested on a multi-zone cluster. Cross-zone traffic adds latency. To avoid it, create one pool per zone with separate StorageClasses. See [Multi-Zone Clusters](#multi-zone-clusters).

**Q: Does this work with IBM Cloud Satellite?**
This driver targets IBM Cloud VPC infrastructure specifically (it uses the VPC API to create file shares). For Satellite locations with their own storage backends, the community `csi-driver-nfs` may be more appropriate since it works with any existing NFS server.

---

## Compatibility Matrix

| Component | Minimum Version | Tested With |
|-----------|----------------|-------------|
| Kubernetes | 1.28 | 1.28, 1.29, 1.30, 1.31 |
| OpenShift (ROKS) | 4.14 | 4.14, 4.15, 4.16, 4.17 |
| Infrastructure | VPC Gen2 | VPC Gen2 only (Classic not supported) |
| Helm | v3.10 | v3.10+ |
| CSI sidecar: csi-provisioner | v4.0 | v4.0, v5.0 |
| CSI sidecar: csi-resizer | v1.10 | v1.10, v1.11 |
| CSI sidecar: liveness-probe | v2.12 | v2.12, v2.13 |
| NFS | v4.1 | NFSv4.1 |

---

## Next steps

Continue with these pages.

- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — Comprehensive troubleshooting guide
- [PERFORMANCE-TUNING.md](PERFORMANCE-TUNING.md) — NFS mount optimization, IOPS planning, benchmarking
- [CONTRIBUTING.md](https://github.com/neil1taylor/ibm-vpc-file-pool-csi/blob/main/CONTRIBUTING.md) — Developer guide for contributing to the project
- [examples/](https://github.com/neil1taylor/ibm-vpc-file-pool-csi/tree/main/examples) — Ready-to-use YAML examples for common deployment patterns
