# Tune File Pool CSI performance: NFS, shares, IOPS and nodes

Tune File Pool CSI performance with NFS mount options, share sizing, allocation strategy, IOPS planning, node settings and fio or PoolBench benchmarks.

## Terms used in this page

- **NFS mount options**: settings such as `soft`, `timeo` and `rsize` that control how a node talks to a share.
- **IOPS**: input/output operations per second, the speed limit of a VPC file share.
- **Allocation strategy**: `spread` places new PVCs on the share with the most free capacity; `binpack` fills shares one after another.
- **Noisy neighbor**: a PVC that uses so much of a share's IOPS that other PVCs on the same share slow down.
- **fio**: a disk benchmark tool that this page runs in a pod.
- **PoolBench**: the driver's own benchmark that runs VMs on a share.

---

## NFS Mount Options

### Why `soft` Not `hard`

The driver defaults to `soft` NFS mounts. This is a deliberate safety choice:

| Option | Behavior | Risk |
|--------|----------|------|
| `hard` | Retries NFS operations indefinitely until the server responds | Pods hang forever if the NFS server is unreachable. `kubectl exec`, `kubectl logs`, and even `kubectl delete pod` can all block. The only fix is a node reboot. |
| `soft` | Returns an error after `timeo × retrans` timeout | Pods get I/O errors, but remain responsive. The application can handle the error, and the pod can be deleted and rescheduled. |

**Always use `soft` for pool-based storage.** A single NFS share serves many PVCs — a hard-mount hang on one share blocks every pod on that node that uses that share.

### timeo and retrans

```yaml
mountOptions:
  - soft
  - timeo=600     # 60 seconds (in deciseconds) per NFS RPC attempt
  - retrans=3     # Retry 3 times before returning error
```

- **Total timeout:** `timeo × retrans = 600 × 3 = 1800 deciseconds = 180 seconds`
- For latency-sensitive workloads, lower `timeo` to 100 (10 seconds) with `retrans=5`
- For batch/background workloads, keep the defaults — they handle transient NFS blips without spurious errors

### rsize and wsize

The NFS read/write buffer sizes default to negotiation between client and server. On IBM VPC File Storage, the server typically negotiates 1 MB (1048576 bytes).

```yaml
mountOptions:
  - rsize=1048576
  - wsize=1048576
```

Explicitly setting these is usually unnecessary, but can help if:
- You see unexpectedly low throughput on large sequential reads/writes
- Your workload does many small random I/Os (smaller buffers like 32768 can reduce latency)

### NFSv4.1

Always use NFSv4.1:

```yaml
mountOptions:
  - nfsvers=4.1
```

NFSv4.1 adds:
- **Session trunking** — multiple TCP connections for higher throughput
- **Directory delegation** — reduces round trips for metadata operations
- **pNFS support** — parallel data access (if the server supports it)

IBM VPC File Storage supports NFSv4.1 natively. Do not use NFSv3 — it lacks these features and requires additional ports (portmapper, mountd).

### Encryption in Transit

IBM documents encryption in transit for VPC file shares: IPsec for zonal shares and TLS for regional shares, set up on the compute host. The driver mounts every share with these options, so its NFS traffic is not encrypted:

```yaml
mountOptions:
  - nfsvers=4.1
  - sec=sys
```

Setting `spec.encryptionInTransit: true` on a pool only creates the mount target with `transit_encryption` set to `user_managed`. It does not change the mount options or set up encryption on the node. IBM states that encryption in transit can affect performance and that workloads with synchronous writes can see a substantial impact, and that the impact is found by benchmarking with and without it ([IBM, Encryption in transit](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit)).

---

## Share Sizing Strategy

### Sizing by Workload Type

| Workload | Share Size | PVC Size (typical) | PVCs per Share | Notes |
|----------|-----------|-------------------|----------------|-------|
| General (configs, logs, small apps) | 1000-2000 GB | 1-10 GB | 100-2000 | Most common. Optimize for PVC count. |
| Databases, analytics | 2000-4000 GB | 50-500 GB | 4-80 | Fewer, larger PVCs. Consider IOPS isolation. |
| CI/CD ephemeral | 500-1000 GB | 1-5 GB | 100-1000 | High churn. Use `binpack` to consolidate. |
| ML/AI training data | 4000-16000 GB | 500-4000 GB | 1-30 | Large datasets. Maximize throughput. |
| Shared team storage | 4000+ GB | N/A (1 large PVC) | 1-10 | Few large PVCs shared via RWX. |

### PVC Density Guidelines

- **Target 50-200 PVCs per share** for general workloads. This keeps metadata operations fast and limits blast radius.
- **Under 50 PVCs per share** for database workloads where IOPS isolation matters.
- **Over 200 PVCs per share** is fine for configs and logs where individual PVCs do minimal I/O.

### Large vs. Small Shares

| Approach | Pros | Cons |
|----------|------|------|
| Fewer large shares (4+ TB) | Fewer VPC quota entries, less management overhead, more room for growth | Higher blast radius (share failure affects more PVCs), longer share creation time |
| Many small shares (500 GB-1 TB) | Lower blast radius, faster creation, finer-grained capacity control | Uses more VPC quota, more management overhead |

**Recommendation:** Start with 2 TB shares. This balances quota efficiency with blast radius. Increase to 4+ TB only if you're hitting the 300-share quota limit.

### maxShares Budget Planning

VPC accounts have a 300 file share quota. Budget across all consumers:

```
Total VPC shares available:     300
Stock IBM CSI driver shares:   - 50  (existing 1:1 PVCs)
Manually created shares:       - 10
Safety buffer:                 - 40
Available for pool CSI:         200

Pool allocations:
  general-purpose (maxShares):   50
  high-iops (maxShares):         20
  ci-cd (maxShares):             30
  Total pool CSI:               100  (within budget)
```

Check your current usage: `ibmcloud is shares --output json | jq length`

---

## Allocation Strategy Analysis

The pool manager supports two share selection strategies: `spread` and `binpack`. The strategy is set per pool in `spec.allocationStrategy`.

### Spread Strategy

**How it works:** When a new PVC is allocated, the manager selects the share with the most free capacity. PVCs are distributed evenly across all shares.

![Spread: the Pool Manager sends each new PVC to the share with the most free space, so nine PVCs end up evenly over three shares, each 30% used](images/performance-tuning-spread.drawio.svg)

**Pros:**
- Lower blast radius — if one share fails, only ~1/N of PVCs are affected
- More even IOPS distribution across shares
- Better for long-lived workloads

**Cons:**
- More shares used at any given time
- Auto-expansion triggers earlier (all shares fill up together)

### Binpack Strategy

**How it works:** When a new PVC is allocated, the manager selects the share with the least free capacity that still fits the request. Shares are filled sequentially.

![Binpack: the Pool Manager sends new PVCs to the fullest share that still fits, so five PVCs fill Share-1 (90% used), two are on Share-2, and Share-3 is empty](images/performance-tuning-binpack.drawio.svg)

**Pros:**
- Fewer shares in active use — saves VPC quota
- Easier to drain and decommission individual shares
- Better for ephemeral/CI workloads with high churn

**Cons:**
- Higher blast radius — one share holds most of the PVCs
- IOPS contention on the active share
- If the active share fails, many PVCs are affected

### When to Switch

| Signal | Action |
|--------|--------|
| Hitting 300-share quota | Switch to `binpack` to consolidate |
| Share failure affected too many PVCs | Switch to `spread` for isolation |
| CI/CD workloads with short PVC lifetimes | Use `binpack` — shares naturally drain |
| Production databases | Use `spread` — isolate blast radius |
| Mixed workloads | Create separate pools: `spread` for prod, `binpack` for CI |

### Monitoring Allocation Balance

```promql
# Share utilization variance (high variance = uneven, low = evenly spread)
stddev by (pool) (vpc_file_pool_share_allocated_gb) / avg by (pool) (vpc_file_pool_share_allocated_gb)

# PVC count per pool
vpc_file_pool_pvc_count
```

---

## IOPS Planning

### VPC File Storage IOPS Model

VPC file shares have one profile, `dp2`. It accepts 100 to 96,000 IOPS per share and 10 to 32,000 GB. If you do not set `spec.iops`, the VPC gives each share 100 IOPS, whatever its size. IOPS does not grow with share size, and there is no burst IOPS.

Set `spec.iops` on the pool to get more. The driver passes it to the VPC. IBM limits the IOPS by share size, and the pool's admission check refuses a pair that is out of range, with a message that names the allowed range. The limits (IBM's [File Storage for VPC profiles](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-profiles), `dp2`):

| Share size (GB) | Allowed IOPS |
|---|---|
| 10 - 39 | 100 - 1,000 |
| 40 - 79 | 100 - 2,000 |
| 80 - 99 | 100 - 4,000 |
| 100 - 499 | 100 - 6,000 |
| 500 - 999 | 100 - 10,000 |
| 1,000 - 1,999 | 100 - 20,000 |
| 2,000 - 3,999 | 200 - 40,000 |
| 4,000 - 7,999 | 300 - 40,000 |
| 8,000 - 15,999 | 500 - 64,000 |
| 16,000 - 32,000 | 2,000 - 96,000 |

For example, 3,000 IOPS needs a share of at least 80 GB, and 10,000 IOPS needs at least 500 GB. IBM's API does not return this table, so the driver keeps its own copy (`pkg/ibmcloud/share_profiles.go`). Higher IOPS costs more.

### IOPS Sharing Model

All PVCs on a share compete for the share's total IOPS. There is no per-PVC IOPS isolation.

**Example:** A share with 6000 IOPS (`spec.iops: 6000`) and 100 PVCs gives each PVC an average of 60 IOPS — enough for configs and logs, but not enough for a database.

### Noisy Neighbor Risk

One PVC doing heavy sequential I/O can starve other PVCs on the same share.

**Mitigations:**
1. **Tiered pools:** Create separate pools for different IOPS requirements
2. **Spread strategy:** Distributes PVCs more evenly, reducing per-share contention
3. **Dedicated shares:** For truly IOPS-sensitive workloads, use the stock IBM CSI driver (1:1 PVC-to-share)

### Calculating Required IOPS

```
Total IOPS needed = Sum of (PVC_count × avg_IOPS_per_PVC)

Example:
  50 app configs at 5 IOPS each     =   250 IOPS
  20 logging PVCs at 50 IOPS each   = 1,000 IOPS
  5 database PVCs at 500 IOPS each  = 2,500 IOPS
  Total                              = 3,750 IOPS

→ A share with `spec.iops: 6000` handles this with headroom
→ Put database PVCs on a separate high-IOPS pool for isolation
```

### Tiered Pools for IOPS Isolation

```yaml
# Standard pool — general workloads
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: standard-pool
spec:
  profile: dp2
  shareSizeGB: 2000
  # iops not set: the VPC gives each share 100 IOPS
  allocationStrategy: spread
  # ...

---
# High-IOPS pool — databases, analytics
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: high-iops-pool
spec:
  profile: dp2
  shareSizeGB: 4000
  iops: 24000                # IOPS per share (costs more)
  maxShares: 5               # Limit quota usage
  allocationStrategy: spread
  # ...
```

See `examples/tiered/` for complete examples.

---

## Capacity Planning

### expandThresholdPercent Tuning

This setting controls when the pool manager creates a new VPC file share. The tradeoff is safety vs. cost:

| Threshold | Behavior | Tradeoff |
|-----------|----------|----------|
| 60% | New share created when 60% allocated | Safer: more buffer for burst workloads. More expensive: shares sit partially empty. |
| 80% (default) | New share created when 80% allocated | Balanced: enough buffer for typical growth (30-90s to create a share). |
| 95% | New share created when 95% allocated | Cheaper: shares are well-utilized. Riskier: PVCs may fail if burst exceeds the 5% buffer during share creation. |

**Recommendation:**
- **80%** for production workloads with steady growth
- **70%** for workloads with unpredictable bursts (CI/CD, batch jobs)
- **90%** for stable workloads where PVC creation rate is slow and predictable

### initialShares for Burst Workloads

If you deploy many PVCs at once (e.g., a batch job that creates 50 PVCs), set `initialShares` high enough to absorb the burst without triggering expansion:

```yaml
spec:
  initialShares: 3            # Pre-create 3 shares
  shareSizeGB: 2000           # 6 TB total capacity from the start
  autoExpand: true
  expandThresholdPercent: 80
```

**Math:** If each PVC requests 10 GB and you expect an initial burst of 200 PVCs:
- Total burst: 200 × 10 GB = 2000 GB
- At 80% threshold, each 2 TB share absorbs ~1600 GB
- You need `initialShares: 2` minimum (1600 × 2 = 3200 GB > 2000 GB)
- Use `initialShares: 3` for safety

### Monitoring Queries for Capacity Planning

```promql
# Current pool utilization (should stay below expandThresholdPercent)
vpc_file_pool_allocated_gb / vpc_file_pool_capacity_gb * 100

# Allocation rate (PVCs per hour) — use for growth projection
rate(vpc_file_pool_allocations_total{status="success"}[1h]) * 3600

# Projected time to full (hours) at current allocation rate
(vpc_file_pool_capacity_gb - vpc_file_pool_allocated_gb)
/ (rate(vpc_file_pool_allocated_gb[1h]) * 3600)

# Share creation rate (should be rare — <1 per hour in steady state)
rate(vpc_file_pool_api_calls_total{operation="create_share"}[1h]) * 3600
```

---

## Node-Level Optimization

### Mount Caching

The CSI node agent mounts NFS once per staged volume (kubelet gives each volume its own staging folder, because the volume ID includes the PV name). This means:

- **First pod on a volume on a node**: NFS mount (1-2 seconds)
- **A second pod on the same volume on the same node**: bind-mount only (~10 ms)
- **A different volume on the same share**: its own NFS mount

The number of NFS mounts on a node follows the number of staged volumes, not the number of shares.

### Worker Node NFS Client Tuning

For high-throughput workloads, increase the NFS client's TCP slot table on worker nodes:

```bash
# Check current value (default is 2)
cat /proc/sys/sunrpc/tcp_slot_table_entries

# Increase to 128 for higher concurrency (requires remount to take effect)
echo 128 > /proc/sys/sunrpc/tcp_slot_table_entries
```

This allows more concurrent NFS RPC calls per mount, which improves throughput for workloads with many parallel readers/writers.

**On ROKS/ROVS/IKS:** Worker node tuning requires a DaemonSet with privileged access to modify sysctl settings. Example:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nfs-tuning
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: nfs-tuning
  template:
    metadata:
      labels:
        app: nfs-tuning
    spec:
      hostPID: true
      containers:
        - name: tuner
          image: busybox:latest
          command:
            - sh
            - -c
            - |
              sysctl -w sunrpc.tcp_slot_table_entries=128
              sleep infinity
          securityContext:
            privileged: true
```

### Security Group Optimization

Each worker node connects to NFS shares via the mount target IP. The VPC security group must allow:

| Direction | Protocol | Port | Source/Destination |
|-----------|----------|------|--------------------|
| Outbound | TCP | 2049 | Mount target IPs (or 0.0.0.0/0 within VPC) |
| Inbound | TCP | 2049 | Mount target IPs (for NFS callbacks) |

**Tip:** If you have many shares, create a single security group rule with the VPC CIDR (e.g., `10.240.0.0/16`) instead of individual IPs. This avoids hitting the security group rule limit (50 rules per group).

### Node Count and Share Fanout

Each share can have up to 64 mount targets. Each node that accesses a share creates one NFS connection to the mount target. Consider the math:

```
Nodes: 20
Shares per pool: 5
Strategy: spread

Each node potentially mounts all 5 shares = 100 mount target connections total
Each share has 20 node connections (well under the 64 limit)
```

With `binpack`, most PVCs are on 1-2 shares, so most nodes only connect to 1-2 mount targets — fewer connections, less NFS server overhead.

---

## Benchmarking

### PoolBench: VMs on a Share

To find how many VMs a share carries, use PoolBench (the **PoolBench** tab under VPC File Pools in the console). It makes its own pool, adds Linux and Windows test VMs in steps, finds the knee, and can also restart all VMs, run a patch window, live-migrate and snapshot VMs under load. The results of the lab runs are in [CAPACITY-PLANNING.md](CAPACITY-PLANNING.md#how-many-vms-one-share-carries-measured). The fio examples below are for a single PVC.

### fio Pod for Sequential I/O

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fio-sequential
  namespace: default
spec:
  containers:
    - name: fio
      image: nixery.dev/fio
      command:
        - fio
        - --name=seqwrite
        - --rw=write
        - --bs=1M
        - --size=1G
        - --numjobs=1
        - --time_based
        - --runtime=60
        - --group_reporting
        - --filename=/data/testfile
        - --output-format=json
      volumeMounts:
        - name: data
          mountPath: /data
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
  restartPolicy: Never
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: bench-pvc
```

### fio Pod for Random I/O

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: fio-random
  namespace: default
spec:
  containers:
    - name: fio
      image: nixery.dev/fio
      command:
        - fio
        - --name=randread
        - --rw=randread
        - --bs=4K
        - --size=1G
        - --numjobs=4
        - --time_based
        - --runtime=60
        - --group_reporting
        - --iodepth=32
        - --filename=/data/testfile
        - --output-format=json
      volumeMounts:
        - name: data
          mountPath: /data
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
  restartPolicy: Never
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: bench-pvc
```

### Expected Performance Ranges

These ranges are for IBM VPC File Storage with the `dp2` profile, measured in-zone (same AZ as the share):

| Metric | Expected Range | Notes |
|--------|---------------|-------|
| Sequential read (1M blocks) | 100-500 MB/s | Depends on share size and IOPS profile |
| Sequential write (1M blocks) | 100-400 MB/s | Slightly lower than read due to NFS write semantics |
| Random read IOPS (4K blocks) | 1000-48000 | Depends on share IOPS allocation |
| Random write IOPS (4K blocks) | 1000-48000 | Similar to random read |
| Latency (random 4K read) | 1-5 ms | In-zone latency; cross-zone adds 1-3 ms |
| Metadata ops (create/stat/delete) | 1000-5000 ops/s | NFS metadata operations per mount |

### Interpreting Results

- **Results under the expected range:** Check security group rules, node NFS client settings, and share IOPS allocation
- **High latency variance:** May indicate noisy neighbors on the same share — check PVC count and IOPS usage per share
- **Throughput plateau:** You may be hitting the share's IOPS limit — check `ibmcloud is share <id>` for current IOPS

### Benchmarking Tips

1. **Warm up the mount** before benchmarking — the first I/O after mount is slower due to NFS connection setup
2. **Test with realistic block sizes** — 4K for databases, 1M for log/backup workloads
3. **Run from the same zone** as the share — cross-zone adds 1-3 ms latency
4. **Test with multiple jobs** (`--numjobs=4`) to measure concurrency limits
5. **Compare with stock CSI** — run the same fio test on a dedicated 1:1 PVC to establish the NFS baseline; the pool CSI result matches it, because the driver uses the same NFS shares

### Benchmark Pool Setup

Benchmarks need a share large enough to provide representative IOPS. Without `spec.iops`, every share gets 100 IOPS, so results show only that floor. Set `spec.iops` to the value you plan to use in production. The VPC limits the maximum IOPS by share size (for example, 10,000 IOPS needs at least 500 GB), so pick a share size that allows it. Use a share size close to production, such as 2 TB.

Create a dedicated benchmark pool with a single share and no auto-expansion to keep it simple and avoid burning VPC quota:

```yaml
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: bench-pool
spec:
  zone: us-south-1          # Match your worker node zone
  profile: dp2
  shareSizeGB: 2000          # 2 TB
  iops: 6000                 # Set the IOPS you plan to use in production
  maxShares: 1
  initialShares: 1
  autoExpand: false
  allocationStrategy: spread
  defaultUID: 1000
  defaultGID: 1000
  defaultPermissions: "0755"
```

```bash
# Create the benchmark pool
kubectl apply -f bench-pool.yaml
kubectl get filesharepools bench-pool -w    # Wait for Phase: Ready (~60s)
```

Delete the pool when benchmarking is complete to free the VPC share quota:

```bash
kubectl delete pvc bench-pvc -n default
kubectl delete filesharepool bench-pool
```

### Benchmark PVC Setup

```bash
# Create a PVC for benchmarking
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: bench-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: bench-pool
  resources:
    requests:
      storage: 100Gi
EOF

# Wait for binding
kubectl get pvc bench-pvc -w

# Run the benchmark
kubectl apply -f fio-sequential.yaml
kubectl logs fio-sequential --follow

# Clean up
kubectl delete pod fio-sequential fio-random
kubectl delete pvc bench-pvc
```

## Next steps

- [CAPACITY-PLANNING.md](CAPACITY-PLANNING.md) sizes pools and shares.
- [MONITORING.md](MONITORING.md) shows the metrics to watch.
