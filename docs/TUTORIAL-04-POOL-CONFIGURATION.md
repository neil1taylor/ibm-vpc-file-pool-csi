# Configure File Pool CSI pools with tiers and draining

Create File Pool CSI pools with performance tiers, spread and binpack allocation, auto-expansion and share draining, and check each result with oc.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | [Part 3: Group Snapshots & Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | **Part 4 of 17** | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | [Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | [Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | [Part 10: Backup & Restore](TUTORIAL-10-BACKUP-AND-RESTORE.md) | [Part 11: Instant VM Snapshots](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md) | [Part 12: Replicating Running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md) | [Part 13: Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | [Part 14: Console Restore](TUTORIAL-14-CONSOLE-RESTORE.md) | [Part 15: VM from the Catalog](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | [Part 16: Console Backups, Clones & Receiver](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | [Part 17: Restore Files from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

Run these steps on a ROKS cluster in eu-de with OpenShift Virtualization turned on. The examples use the zone `eu-de-1`.

![Diagram: inside the OpenShift cluster, the PVCs standard-data and premium-data use the StorageClasses tiered-pool-standard and tiered-pool-premium. Each StorageClass routes to the VPC file share of its tier in the pool tiered-pool.](images/tutorial-04-pool-configuration.drawio.svg)

[Download the diagram](images/tutorial-04-pool-configuration.drawio.svg) to open and edit it in draw.io.

Every label is bold because the tutorial creates every item in it. The diagram shows the tiered pool from Steps 1 and 2. The later steps use other pools.

1. The pool `tiered-pool` holds one VPC file share for each tier.
2. The PVCs `standard-data` and `premium-data` request storage, one for each tier.
3. The controller creates one StorageClass for each tier.

By the end of this tutorial you will have:

- Created a pool with a standard tier and a premium tier and checked that PVCs land on the share of their tier.
- Compared the `spread` and `binpack` allocation strategies.
- Triggered auto-expansion and watched the pool add a share.
- Drained a share and read the drain status.

## Terms used in this tutorial

- **FileSharePool**: the custom resource that describes a pool of VPC file shares. The driver serves many PVCs from one pool.
- **VPC file share**: an NFS file share in IBM Cloud VPC. A pool owns one or more of them.
- **SubVolume**: the custom resource that records one PVC as a directory on a share.
- **PVC**: a PersistentVolumeClaim, a request for storage that a pod or VM uses.
- **StorageClass**: the object that tells Kubernetes which driver and which pool serve a PVC.
- **Tier**: a named set of share settings (profile, size, IOPS, share count) inside one pool.
- **IOPS**: input/output operations per second, the speed setting of a share.
- **Allocation strategy**: the rule that picks the share for a new PVC: `spread` or `binpack`.
- **Draining**: marking a share so that it takes no new PVCs while its existing ones are removed.

## Before you begin

You need the File Pool CSI driver installed (see [Install](INSTALL.md)). Check that the driver is running:

```bash
# Controller pod (6/6 Running)
oc get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller

# Node pods (2/2 Running on each schedulable node)
oc get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node

# CSI Driver registered
oc get csidriver vpc-file-pool.csi.ibm.io
```

Set the shell variable that names the tutorial namespace, then create the namespace:

```bash
export TUTORIAL_NS=pool-tutorial-config
oc create namespace ${TUTORIAL_NS}
```

## Step 1: Create a tiered pool and check its StorageClasses

A multi-tier pool creates different classes of storage within a single pool. Each tier has its own VPC share profile, size, IOPS, and share count. The controller auto-creates one StorageClass per tier, named `<pool>-<tier>`.

### Create the tiered pool

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: tiered-pool
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 100
  maxShares: 4
  initialShares: 0
  autoExpand: true
  expandThresholdPercent: 80
  allocationStrategy: spread
  defaultPermissions: "0755"
  tiers:
    - name: standard
      profile: dp2
      shareSizeGB: 100
      iops: 100
      maxShares: 2
      initialShares: 1
    - name: premium
      profile: dp2
      shareSizeGB: 100
      iops: 1000
      maxShares: 2
      initialShares: 1
EOF
```

**What this does:**
- Creates a pool named `tiered-pool` with two performance tiers
- The `standard` tier creates 100 GB shares at 100 IOPS (cost-effective for bulk storage)
- The `premium` tier creates 100 GB shares at 1000 IOPS (high performance for databases or VMs)
- Each tier pre-creates 1 share immediately and can expand to 2 shares
- The top-level `profile`/`shareSizeGB`/`maxShares`/`initialShares` fields are ignored when tiers are defined

Watch the pool initialize (each tier creates its initial share, so expect 2 VPC shares):

```bash
oc get filesharepools tiered-pool -w
```

Wait until `PHASE` shows `Ready`:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
tiered-pool   eu-de-1   dp2       2        200        0           0      Ready
```

### Check the auto-created StorageClasses

The controller creates one StorageClass per tier. Each StorageClass includes a `tier` parameter that routes PVCs to the correct tier's shares.

```bash
oc get sc tiered-pool-standard tiered-pool-premium
```

Expected output:

```
NAME                     PROVISIONER                  RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION   AGE
tiered-pool-standard     vpc-file-pool.csi.ibm.io     Delete          Immediate           true                   30s
tiered-pool-premium      vpc-file-pool.csi.ibm.io     Delete          Immediate           true                   30s
```

Inspect the parameters to confirm tier routing:

```bash
oc get sc tiered-pool-standard -o yaml | grep -A5 parameters
oc get sc tiered-pool-premium -o yaml | grep -A5 parameters
```

Expected:

```yaml
# tiered-pool-standard
parameters:
  permissions: "0755"
  pool: tiered-pool
  tier: standard

# tiered-pool-premium
parameters:
  permissions: "0755"
  pool: tiered-pool
  tier: premium
```

## Step 2: Create PVCs on each tier and check where they land

### Create the PVCs

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: standard-data
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: tiered-pool-standard
  resources:
    requests:
      storage: 5Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: premium-data
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: tiered-pool-premium
  resources:
    requests:
      storage: 5Gi
EOF
```

**What this does:**
- `standard-data` is allocated on a standard-tier share (100 IOPS)
- `premium-data` is allocated on a premium-tier share (1000 IOPS)

Verify both PVCs are Bound:

```bash
oc get pvc -n ${TUTORIAL_NS}
```

Expected:

```
NAME             STATUS   VOLUME          CAPACITY   ACCESS MODES   STORAGECLASS             AGE
standard-data    Bound    pvc-aaaa...     5Gi        RWX            tiered-pool-standard     10s
premium-data     Bound    pvc-bbbb...     5Gi        RWX            tiered-pool-premium      10s
```

### Check that SubVolumes land on different shares

```bash
oc get subvolumes -o wide
```

Expected output shows each SubVolume on a different share with a different tier:

```
NAME          POOL          SHARE              SIZE   PVC             NAMESPACE              PHASE
pvc-aaaa...   tiered-pool   r010-standard-..   5      standard-data   pool-tutorial-config   Bound
pvc-bbbb...   tiered-pool   r010-premium-..    5      premium-data    pool-tutorial-config   Bound
```

The share IDs will differ because each tier has its own set of VPC file shares. Confirm the tier field in the pool status:

```bash
oc get filesharepool tiered-pool -o jsonpath='{range .status.shares[*]}{.shareName} tier={.tier}{"\n"}{end}'
```

Expected:

```
tiered-pool-standard-share-1 tier=standard
tiered-pool-premium-share-1 tier=premium
```

### Check the pool capacity

```bash
oc get filesharepools tiered-pool
```

Expected:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
tiered-pool   eu-de-1   dp2       2        200        10          2      Ready
```

The pool shows 200 GB total capacity (100 GB per tier) with 10 GB allocated across 2 PVCs.

## Step 3: Create a spread pool and a binpack pool

The `allocationStrategy` field controls how PVCs are distributed across shares within a pool:

- **`spread`** (default) distributes PVCs evenly across all available shares, reducing the blast radius if a single share has problems
- **`binpack`** fills one share as much as possible before using the next, minimizing the number of active shares

### Create the spread pool

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: spread-pool
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 100
  iops: 100
  maxShares: 3
  initialShares: 2
  autoExpand: false
  allocationStrategy: spread
  defaultPermissions: "0755"
EOF
```

**What this does:**
- Creates a pool with 2 pre-created shares (100 GB each)
- Uses `spread` strategy: new PVCs are distributed evenly across shares
- `autoExpand: false` prevents creating a third share, so we can observe the distribution on exactly 2 shares

Wait for `Ready`:

```bash
oc get filesharepools spread-pool -w
```

### Create the binpack pool

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: binpack-pool
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 100
  iops: 100
  maxShares: 3
  initialShares: 2
  autoExpand: false
  allocationStrategy: binpack
  defaultPermissions: "0755"
EOF
```

**What this does:**
- Same configuration as `spread-pool`, but uses `binpack` strategy
- New PVCs will fill the first share before allocating to the second

Wait for `Ready`:

```bash
oc get filesharepools binpack-pool -w
```

## Step 4: Allocate PVCs on each pool and compare the distributions

### Allocate the PVCs

Create 6 small PVCs on the spread pool:

```bash
for i in $(seq 1 6); do
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: spread-pvc-${i}
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: spread-pool
  resources:
    requests:
      storage: 2Gi
EOF
done
```

Create 6 small PVCs on the binpack pool:

```bash
for i in $(seq 1 6); do
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: binpack-pvc-${i}
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: binpack-pool
  resources:
    requests:
      storage: 2Gi
EOF
done
```

Wait for all PVCs to bind:

```bash
oc get pvc -n ${TUTORIAL_NS} | grep -E 'spread|binpack'
```

### Compare the distributions

Check SubVolume placement for the spread pool:

```bash
echo "=== Spread Pool ==="
oc get subvolumes -l storage.ibmcloud.io/pool=spread-pool -o custom-columns=\
NAME:.metadata.name,SHARE:.spec.shareID,SIZE:.spec.requestedGB,PVC:.spec.pvcName
```

Expected: PVCs are distributed roughly evenly (3 per share). The rows are sorted by SubVolume name (a random ID), not by PVC name, so your order will differ:

```
NAME          SHARE                SIZE   PVC
pvc-aaaa...   r010-share-1-...     2      spread-pvc-1
pvc-bbbb...   r010-share-2-...     2      spread-pvc-2
pvc-cccc...   r010-share-1-...     2      spread-pvc-3
pvc-dddd...   r010-share-2-...     2      spread-pvc-4
pvc-eeee...   r010-share-1-...     2      spread-pvc-5
pvc-ffff...   r010-share-2-...     2      spread-pvc-6
```

Check SubVolume placement for the binpack pool:

```bash
echo "=== Binpack Pool ==="
oc get subvolumes -l storage.ibmcloud.io/pool=binpack-pool -o custom-columns=\
NAME:.metadata.name,SHARE:.spec.shareID,SIZE:.spec.requestedGB,PVC:.spec.pvcName
```

Expected: PVCs are packed onto the first share until it has more allocations, then overflow to the second:

```
NAME          SHARE                SIZE   PVC
pvc-gggg...   r010-share-1-...     2      binpack-pvc-1
pvc-hhhh...   r010-share-1-...     2      binpack-pvc-2
pvc-iiii...   r010-share-1-...     2      binpack-pvc-3
pvc-jjjj...   r010-share-1-...     2      binpack-pvc-4
pvc-kkkk...   r010-share-1-...     2      binpack-pvc-5
pvc-llll...   r010-share-1-...     2      binpack-pvc-6
```

Verify the pool-level allocation summary:

```bash
oc get filesharepools spread-pool binpack-pool
```

Expected:

```
NAME           ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
spread-pool    eu-de-1   dp2       2        200        12          6      Ready
binpack-pool   eu-de-1   dp2       2        200        12          6      Ready
```

Both pools show the same totals (200 GB capacity, 12 GB allocated, 6 PVCs), but the distribution across shares differs. In a production environment:
- Use **spread** when you want to minimize the impact of a single share failure (fewer PVCs affected per share)
- Use **binpack** when you want to minimize the number of VPC shares in use (cost optimization)

## Step 5: Create the expand pool and trigger expansion

When `autoExpand: true`, the pool manager automatically creates new VPC file shares when the pool-wide allocation percentage exceeds `expandThresholdPercent`. This prevents the pool from reaching capacity and rejecting new PVC requests.

### Create the expand pool

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: expand-pool
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 20
  iops: 100
  maxShares: 3
  initialShares: 1
  autoExpand: true
  expandThresholdPercent: 80
  allocationStrategy: spread
  defaultPermissions: "0755"
EOF
```

**What this does:**
- Creates a pool with a single 20 GB share
- `expandThresholdPercent: 80` means a new share is created when more than 80% of capacity is allocated (i.e., when more than 16 GB is allocated on a 20 GB share)
- `maxShares: 3` caps expansion at 3 shares (60 GB total)

Wait for `Ready`:

```bash
oc get filesharepools expand-pool -w
```

Expected:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
expand-pool   eu-de-1   dp2       1        20         0           0      Ready
```

### Allocate PVCs to trigger expansion

First, allocate PVCs that stay under the 80% threshold:

```bash
for i in $(seq 1 3); do
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: expand-pvc-${i}
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: expand-pool
  resources:
    requests:
      storage: 5Gi
EOF
done
```

Check the pool (15 GB allocated out of 20 GB = 75%, under the 80% threshold):

```bash
oc get filesharepools expand-pool
```

Expected:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
expand-pool   eu-de-1   dp2       1        20         15          3      Ready
```

Now allocate one more PVC to push past 80%:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: expand-pvc-4
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: expand-pool
  resources:
    requests:
      storage: 2Gi
EOF
```

**What this does:**
- Allocates 2 more GB, bringing the total to 17 GB / 20 GB = 85%, which exceeds the 80% threshold
- The pool manager triggers proactive expansion by creating a new VPC file share

## Step 6: Watch the expansion and check it in VPC

### Watch the expansion

```bash
oc get filesharepools expand-pool -w
```

Expected phase transitions:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
expand-pool   eu-de-1   dp2       1        20         17          4      Ready
expand-pool   eu-de-1   dp2       2        40         17          4      Ready
```

**What happened:**
1. The pool detected 85% utilization (over the 80% threshold)
2. The pool stayed `Ready` while the new VPC file share was being created. In one test run the `Expanding` phase did not show. `SHARES` stayed at 1 and changed to 2 only when the share was ready, about a minute later
3. The pool then showed 2 shares and 40 GB capacity

### Check the new share with the VPC CLI

```bash
ibmcloud is shares | grep expand-pool
```

Expected — two shares:

```
r010-xxxx...   expand-pool-share-1   eu-de-1   dp2   20    stable   ...
r010-yyyy...   expand-pool-share-2   eu-de-1   dp2   20    stable   ...
```

## Step 7: Check that new PVCs use the new share

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: expand-pvc-5
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: expand-pool
  resources:
    requests:
      storage: 5Gi
EOF
```

Because the pool uses `spread` strategy, the new PVC lands on the new, less-loaded share:

```bash
oc get subvolumes -l storage.ibmcloud.io/pool=expand-pool -o custom-columns=\
NAME:.metadata.name,SHARE:.spec.shareID,SIZE:.spec.requestedGB,PVC:.spec.pvcName
```

Verify the updated capacity:

```bash
oc get filesharepools expand-pool
```

Expected:

```
NAME          ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
expand-pool   eu-de-1   dp2       2        40         22          5      Ready
```

## Step 8: Start draining a share

Share draining allows you to evacuate a specific VPC file share so it can be decommissioned. When a share is added to `spec.drainShares`, the pool manager:

1. Marks the share's state as `draining`
2. Excludes it from new PVC allocations
3. Tracks the number of remaining SubVolumes in `status.drainStatus`
4. Reports `drained: true` when the share has zero SubVolumes and zero snapshots

![A share added to drainShares becomes draining, takes no new PVCs, and is drained when it holds no SubVolumes or snapshots](images/tutorial-04-share-draining.drawio.svg)

### Pick the share to drain

Use the `expand-pool` from Steps 5 to 7. Find the share ID of the first share (the one with more PVCs):

```bash
DRAIN_SHARE_ID=$(oc get filesharepool expand-pool -o jsonpath='{.status.shares[0].shareID}')
echo "Share to drain: ${DRAIN_SHARE_ID}"
```

Check how many SubVolumes are on this share:

```bash
oc get subvolumes -l storage.ibmcloud.io/pool=expand-pool -o custom-columns=\
NAME:.metadata.name,SHARE:.spec.shareID,PVC:.spec.pvcName | grep "${DRAIN_SHARE_ID}"
```

### Add the share to drainShares

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: expand-pool
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 20
  iops: 100
  maxShares: 3
  initialShares: 1
  autoExpand: true
  expandThresholdPercent: 80
  allocationStrategy: spread
  defaultPermissions: "0755"
  drainShares:
    - "${DRAIN_SHARE_ID}"
EOF
```

**What this does:**
- Adds the share ID to `spec.drainShares`
- The reconciler marks the share state as `draining`
- No new PVCs will be allocated on this share

### Check that the drain started

```bash
oc get filesharepool expand-pool -o yaml | grep -A15 "drainStatus:"
```

Expected:

```yaml
  drainStatus:
  - shareID: r010-xxxx...
    remainingSubVolumes: 4
    drained: false
    drainStartedAt: "<timestamp>"
```

While a share drains, the pool phase is `Degraded`. This is by design: a draining share counts as not fully healthy. The phase returns to `Ready` after you remove the share from `spec.drainShares`.

Check the share state changed to `draining`:

```bash
oc get filesharepool expand-pool -o yaml | grep -B2 -A8 "shareID: ${DRAIN_SHARE_ID}"
```

Expected: `state: draining`

## Step 9: Check that new PVCs avoid the share and finish the drain

### Check that new PVCs avoid the draining share

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: drain-test-pvc
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: expand-pool
  resources:
    requests:
      storage: 2Gi
EOF
```

Check which share the new PVC landed on:

```bash
oc get subvolumes -l storage.ibmcloud.io/pool=expand-pool -o custom-columns=\
NAME:.metadata.name,SHARE:.spec.shareID,PVC:.spec.pvcName | grep drain-test-pvc
```

The share ID is the second share, not the draining one.

### Delete the PVCs on the draining share to complete the drain

Identify which PVCs are on the draining share:

```bash
DRAIN_PVCS=$(oc get subvolumes -o json | jq -r \
  ".items[] | select(.spec.shareID == \"${DRAIN_SHARE_ID}\") | .spec.pvcName")
echo "PVCs on draining share: ${DRAIN_PVCS}"
```

Delete those PVCs. Run this loop in `bash`. In `zsh` (the macOS default) the unquoted variable is not split into words, so the loop runs once with all names joined and fails. In `zsh`, use `for pvc in ${=DRAIN_PVCS}; do` instead.

```bash
for pvc in ${DRAIN_PVCS}; do
    oc delete pvc "${pvc}" -n ${TUTORIAL_NS} --timeout=30s
done
```

Then check the drain status. The status changes on the next pool reconcile, which can take a few minutes, so repeat the command until `drained` is `true`:

```bash
oc get filesharepool expand-pool -o yaml | grep -A15 "drainStatus:"
```

Expected (once all PVCs are deleted):

```yaml
  drainStatus:
  - shareID: r010-xxxx...
    remainingSubVolumes: 0
    drained: true
    drainStartedAt: "<timestamp>"
```

**What happened:**
- As each PVC was deleted, the CSI driver deleted the corresponding SubVolume
- The reconciler recounted remaining SubVolumes and updated `remainingSubVolumes`
- When the count reached 0, the share was marked `drained: true`

> **Note:** The draining mechanism does not automatically delete the VPC file share. You must remove the share ID from `spec.drainShares` and manually delete the VPC share via `ibmcloud is share-delete <SHARE_ID>` if you want to reclaim VPC quota.

## Cleanup

Clean up all pools and resources created in this tutorial. Delete in reverse dependency order.

```bash
# 1. Delete all PVCs in the tutorial namespace
oc delete pvc --all -n ${TUTORIAL_NS} --timeout=60s

# 2-3. Wait for the driver to delete the SubVolumes (about 35 seconds in one test
#      run). Do not delete SubVolumes by hand while this runs.
for i in $(seq 1 30); do
    [ -z "$(oc get subvolumes.storage.ibmcloud.io -o name 2>/dev/null \
        -l 'storage.ibmcloud.io/pool in (tiered-pool,spread-pool,binpack-pool,expand-pool)')" ] && break
    sleep 5
done

# 4. Delete pool-owned PVs
oc get pv -o json | jq -r '
    .items[]
    | select(.spec.csi.driver == "vpc-file-pool.csi.ibm.io")
    | select(.spec.csi.volumeAttributes.pool | test("tiered-pool|spread-pool|binpack-pool|expand-pool"))
    | .metadata.name' | xargs -r oc delete pv

# 5. Delete pools (force-remove finalizers if stuck)
for POOL in expand-pool binpack-pool spread-pool tiered-pool; do
    oc delete filesharepool ${POOL} --timeout=60s --ignore-not-found || {
        oc patch filesharepools.storage.ibmcloud.io ${POOL} \
            --type=merge -p '{"metadata":{"finalizers":null}}'
        oc delete filesharepool ${POOL} --ignore-not-found
    }
done

# 6. Delete namespace
oc delete namespace ${TUTORIAL_NS} --timeout=60s --ignore-not-found

# 7. Verify VPC shares are being deleted
ibmcloud is shares
```

## Quick Reference

| What | Command |
|------|---------|
| List pools | `oc get filesharepools` |
| Pool YAML (full status) | `oc get filesharepool <name> -o yaml` |
| List StorageClasses for a pool | `oc get sc -l storage.ibmcloud.io/pool=<name>` |
| StorageClass parameters | `oc get sc <name> -o yaml \| grep -A5 parameters` |
| SubVolumes by pool | `oc get subvolumes -l storage.ibmcloud.io/pool=<name> -o wide` |
| SubVolume share placement | `oc get subvolumes -o custom-columns=NAME:.metadata.name,SHARE:.spec.shareID,PVC:.spec.pvcName` |
| Pool share details | `oc get filesharepool <name> -o jsonpath='{.status.shares}'` |
| Drain status | `oc get filesharepool <name> -o yaml \| grep -A15 drainStatus` |
| VPC shares | `ibmcloud is shares` |
| Pool phase | `oc get filesharepool <name> -o jsonpath='{.status.phase}'` |
| Controller logs | `oc logs -n kube-system -l app.kubernetes.io/component=controller -c csi-controller --tail=50` |

## FileSharePool Configuration Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `spec.zone` | string | (required) | VPC availability zone (e.g., `eu-de-1`) |
| `spec.profile` | string | (required) | VPC file storage profile. `dp2` is the only one VPC offers |
| `spec.shareSizeGB` | int64 | 1000 | Size in GB per share (10-32000) |
| `spec.iops` | *int64 | (optional) | IOPS per share (min 100). The webhook rejects a value that IBM does not allow for the share size. For example, a share of 10 to 39 GB allows 100 to 1000 |
| `spec.maxShares` | int32 | 10 | Maximum shares (1-100) |
| `spec.initialShares` | int32 | 1 | Shares to pre-create (min 0) |
| `spec.autoExpand` | bool | true | Auto-create shares when capacity is low |
| `spec.expandThresholdPercent` | int32 | 80 | Allocation % that triggers expansion (50-95) |
| `spec.allocationStrategy` | enum | spread | `spread` or `binpack` |
| `spec.encryptionInTransit` | bool | false | Creates the mount target with `transit_encryption` set to `user_managed`; the driver mounts with `sec=sys` and sets up no encryption |
| `spec.defaultPermissions` | string | "0755" | Unix permissions for subdirectories |
| `spec.defaultUID` | *int64 | (optional) | Owner UID for subdirectories |
| `spec.defaultGID` | *int64 | (optional) | Owner GID for subdirectories |
| `spec.resourceGroup` | string | (optional) | IBM Cloud resource group ID |
| `spec.tags` | []string | (optional) | IBM Cloud tags for created shares |
| `spec.securityGroupIDs` | []string | (optional) | VPC security groups for each share's mount target. When empty, the cluster's own group `kube-<cluster ID>` is used |
| `spec.mountOptions` | []string | (optional) | Additional NFS mount options |
| `spec.accessorZones` | []AccessorZone | (optional) | Cross-zone mount targets |
| `spec.tiers` | []ShareTier | (optional) | Multi-tier configuration |
| `spec.drainShares` | []string | (optional) | VPC share IDs to drain |
| `spec.goldenImages` | *GoldenImageConfig | (optional) | Golden image syncer config. Hidden in the console and optional. See [Part 5](TUTORIAL-05-GOLDEN-IMAGES.md) |

### ShareTier Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | string | (required) | Tier identifier (lowercase alphanumeric + hyphens) |
| `profile` | string | (required) | VPC file storage profile |
| `shareSizeGB` | int64 | (required) | Size in GB per share (10-32000) |
| `iops` | *int64 | (optional) | IOPS per share. If unset, the VPC chooses it (100 for dp2) |
| `maxShares` | int32 | (required) | Maximum shares for this tier (1-100) |
| `initialShares` | int32 | 1 | Shares to pre-create for this tier |

### Pool Status Phases

| Phase | Description |
|-------|-------------|
| `Initializing` | Pool is creating its first VPC shares |
| `Ready` | Pool is operational and accepting PVCs |
| `Expanding` | A new VPC share is being created |
| `Degraded` | One or more shares are unhealthy |
| `Full` | All shares are at `maxShares` and allocation exceeds threshold |

### Share States

| State | Description |
|-------|-------------|
| `creating` | VPC share is being provisioned |
| `stable` | Share is healthy and accepting allocations |
| `draining` | Share is excluded from new allocations (drain in progress) |
| `degraded` | Share is unhealthy |
| `deleting` | Share is being deleted |

## Next steps

Now that you understand pool configuration, explore the rest of the series. Golden images are optional:

- **[Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md)** -- Optional golden image provisioning for KubeVirt VMs (hidden in the console)
- **[Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md)** -- Cross-region DR with direct NFS and driver-to-driver modes
- **[Part 7: Monitoring](TUTORIAL-07-MONITORING.md)** -- Prometheus metrics, alerts, and Grafana dashboards
- **[Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md)** -- PVC migration tool and OpenShift console plugin
- **[Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md)** -- Locked COS bucket, a restricted key, and a CBR rule
