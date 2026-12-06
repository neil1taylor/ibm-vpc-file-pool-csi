# Migrate PVCs to File Pool CSI and use the console plugin

Move a PVC from the stock IBM VPC File CSI driver to a File Pool CSI pool with kubectl migrate, then turn on the OpenShift Console plugin and tour its pages.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | [Part 3: Group Snapshots & Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | [Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | **Part 8** | [Part 9: COS Backup Bucket](TUTORIAL-09-COS-BACKUP-BUCKET.md)

Run these steps on a ROKS cluster in eu-de with OpenShift Virtualization turned on. The examples use the zone `eu-de-1`; use a zone your cluster has.

![Diagram: inside the OpenShift cluster, the kubectl migrate command reads data from the PVC legacy-app-data on the stock StorageClass ibmc-vpc-file-1000-iops and copies it to the PVC legacy-app-data-pooled on the StorageClass ops-pool, which is stored in the FileSharePool ops-pool. The console plugin ibm-vpc-file-pool-csi shows and manages the pool.](images/tutorial-08-migration-and-console.drawio.svg)

[Download the diagram](images/tutorial-08-migration-and-console.drawio.svg) to open and edit it in draw.io.

Everything in the picture is created in this tutorial, so every label is bold.

1. The pool `ops-pool` receives the migrated data.
2. The test PVC `legacy-app-data` lives on the stock IBM VPC File driver.
3. `kubectl migrate` plans, dry-runs and runs the copy.
4. The new PVC `legacy-app-data-pooled` is on the pool StorageClass.
5. The console plugin `ibm-vpc-file-pool-csi` adds pool pages to the OpenShift Console.

By the end of this tutorial you will have:

- A pool and a PVC on the stock driver with test data.
- That PVC migrated to the pool, with the file checksums matching after the copy. A 10 GiB claim holding 5 MB of data migrated in 10 seconds.
- The console plugin enabled and a tour of its pages.

## Terms used in this tutorial

- **Stock driver**: the IBM VPC File CSI driver that ships with ROKS. It gives each PVC its own VPC file share.
- **StorageClass**: the object that tells Kubernetes which driver and settings to use for a PVC.
- **`kubectl migrate`**: the kubectl plugin from this repository that finds PVCs on the stock driver and copies their data into pool-backed PVCs.
- **Dry run**: a migration run that prints what it would do and changes nothing.
- **Console plugin**: an OpenShift dynamic plugin that adds pages to the web console. This one adds "IBM VPC File Pools" under Storage.
- **SubVolume**: the record the driver keeps for each PVC stored inside a pool share.


## Before you begin

You need the File Pool CSI driver installed (see [Install](INSTALL.md)) and Go, to build `kubectl migrate`. Verify that the driver is running:

```bash
# Controller pod (6/6 Running)
oc get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=controller

# Node pods (2/2 Running on each schedulable node)
oc get pods -n kube-system -l app.kubernetes.io/name=ibm-vpc-file-pool-csi,app.kubernetes.io/component=node

# CSI Driver registered
oc get csidriver vpc-file-pool.csi.ibm.io
```

For the migration section, the stock IBM VPC File CSI driver must also be installed (standard on ROKS clusters):

```bash
oc get csidriver vpc.file.csi.ibm.io
```

For the console plugin section, you need OpenShift 4.14+ with the ConsolePlugin v1 API:

```bash
oc api-resources | grep consoleplugins
```

---

## Step 1: Set Up Variables and Namespace

```bash
export POOL_NAME=ops-pool
export TUTORIAL_NS=pool-tutorial-ops

oc create namespace ${TUTORIAL_NS}
```

---

## Step 2: Create a Pool

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: ${POOL_NAME}
spec:
  zone: eu-de-1
  profile: dp2
  shareSizeGB: 100
  iops: 100
  maxShares: 3
  initialShares: 1
  autoExpand: true
  expandThresholdPercent: 80
  allocationStrategy: spread
  defaultPermissions: "0777"
  defaultUID: 107
  defaultGID: 107
EOF
```

Wait for the pool to reach `Ready`:

```bash
oc get filesharepools ${POOL_NAME} -w
```

Verify the auto-created StorageClass:

```bash
oc get sc ${POOL_NAME}
```

---

## Step 3: Install kubectl-migrate

The migration CLI is a kubectl plugin that discovers PVCs on the stock driver and copies their data to pool-backed PVCs.

### Build from Source

Change to the folder where you cloned the `ibm-vpc-file-pool-csi` repository, then build the plugin:

```bash
go build -o kubectl-migrate ./cmd/migrate/
```

### Install to PATH

```bash
sudo cp kubectl-migrate /usr/local/bin/
chmod +x /usr/local/bin/kubectl-migrate
```

### Verify

```bash
kubectl migrate version
```

Expected output:

```
kubectl-migrate dev
```

---

## Step 4: Create a Test PVC on the Stock Driver

To demonstrate migration, create a PVC using the stock IBM VPC File CSI driver's StorageClass and write test data to it:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: legacy-app-data
  namespace: ${TUTORIAL_NS}
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: ibmc-vpc-file-1000-iops
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: legacy-writer
  namespace: ${TUTORIAL_NS}
spec:
  restartPolicy: Never
  containers:
    - name: writer
      image: busybox
      command:
        - sh
        - -c
        - |
          echo "Important application data - migration test" > /data/app-config.txt
          echo "Database export 2024-01-15" > /data/db-export.sql
          dd if=/dev/urandom of=/data/binary-blob.bin bs=1M count=5
          echo "Migration source verification checksum:"
          md5sum /data/*.txt /data/*.sql /data/*.bin
          ls -la /data/
          sleep 3600
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: legacy-app-data
EOF
```

**What this does:**
- Creates a PVC on the stock IBM VPC File CSI driver
- Writes several test files (text config, SQL export, binary blob)
- Prints checksums for verification after migration

Wait for the pod to be running, then capture the checksums:

```bash
oc get pod legacy-writer -n ${TUTORIAL_NS} -w
# Wait until Running, then:
oc logs legacy-writer -n ${TUTORIAL_NS}
```

Note the checksums from the output -- you will compare these after migration to verify data integrity.

Stop the writer pod (migration requires the PVC to not be actively mounted by running pods):

```bash
oc delete pod legacy-writer -n ${TUTORIAL_NS}
```

---

## Step 5: Migration Plan

Discover which PVCs are eligible for migration:

```bash
kubectl migrate plan \
  --namespace ${TUTORIAL_NS} \
  --storage-class ibmc-vpc-file-1000-iops \
  --target-pool ${POOL_NAME}
```

Expected output:

```
Migration Plan
==============
Namespace:          pool-tutorial-ops
Source StorageClass: ibmc-vpc-file-1000-iops
Target Pool:        ops-pool
PVCs found:         1
Total size:         10 GiB

NAME              SIZE (GiB)  PHASE   SHARE ID        PODS
legacy-app-data   10          Bound   r010-xxxxxxxx#r010-yyyyyyyy   (none)

To migrate a PVC, run:
  kubectl migrate execute --namespace pool-tutorial-ops --pvc <PVC_NAME> --target-pool ops-pool --target-storage-class <POOL_SC>
```

**What this does:**
- Scans the namespace for PVCs using the specified StorageClass
- Shows each PVC's size, phase, backing share ID, and any pods currently mounting it
- The `PODS` column shows `(none)` because we deleted the writer pod -- migration requires no active mounts

---

## Step 6: Migration Dry Run

Preview what the migration will do without making any changes:

```bash
kubectl migrate execute \
  --namespace ${TUTORIAL_NS} \
  --pvc legacy-app-data \
  --target-pool ${POOL_NAME} \
  --target-storage-class ${POOL_NAME} \
  --dry-run
```

**What this does:**
- Validates the source PVC exists and is not actively mounted
- Validates the target pool exists and has capacity
- Shows the migration plan without creating any resources

Expected output:

```
[dry-run] Would create target PVC pool-tutorial-ops/legacy-app-data-pooled (size: 10Gi, storageClass: ops-pool)
[dry-run] Would create migration pod pool-tutorial-ops/migrate-legacy-app-data
[dry-run] Would rsync data from legacy-app-data to legacy-app-data-pooled
[dry-run] Source PVC would NOT be deleted

SUCCESS: dry-run completed
```

---

## Step 7: Migration Execute

Run the actual migration:

```bash
kubectl migrate execute \
  --namespace ${TUTORIAL_NS} \
  --pvc legacy-app-data \
  --target-pool ${POOL_NAME} \
  --target-storage-class ${POOL_NAME}
```

**What this does:**
- Creates a new PVC (`legacy-app-data-pooled`) on the pool driver
- Spawns a temporary migration pod (`migrate-legacy-app-data`) that mounts both the source and target PVCs
- Uses rsync to copy all data from the source PVC to the target PVC, then compares file counts
- Reports success when the copy completes

The command waits for the new PVC, starts the pod, streams the rsync log, and ends with the `SUCCESS` line:

```
SUCCESS: Migration completed in 27s. New PVC: pool-tutorial-ops/legacy-app-data-pooled. Update your workloads to use the new PVC, then delete the old PVC when ready.
```

If you stop the command early, or run it in another terminal, watch the migration pod with:

```bash
kubectl migrate status --namespace ${TUTORIAL_NS}
```

Expected output during migration:

```
POD                         SOURCE PVC       TARGET PVC              PHASE      STARTED
migrate-legacy-app-data     legacy-app-data  legacy-app-data-pooled  Running    10:30:15
```

Wait for the phase to show `Succeeded`:

```bash
# Poll until complete
while true; do
    kubectl migrate status --namespace ${TUTORIAL_NS} 2>/dev/null | grep -q Succeeded && break
    sleep 5
done
kubectl migrate status --namespace ${TUTORIAL_NS}
```

Expected output on completion:

```
POD                         SOURCE PVC       TARGET PVC              PHASE      STARTED
migrate-legacy-app-data     legacy-app-data  legacy-app-data-pooled  Succeeded  10:30:15
```

### Verify Data Integrity

Mount the new pool-backed PVC and compare checksums:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: migration-verifier
  namespace: ${TUTORIAL_NS}
spec:
  restartPolicy: Never
  containers:
    - name: verifier
      image: busybox
      command:
        - sh
        - -c
        - |
          echo "Migrated data verification checksums:"
          md5sum /data/*.txt /data/*.sql /data/*.bin
          echo ""
          echo "File listing:"
          ls -la /data/
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: legacy-app-data-pooled
EOF
```

Wait for the verifier to complete, then compare:

```bash
oc get pod migration-verifier -n ${TUTORIAL_NS} -w
# Wait for Completed, then:
oc logs migration-verifier -n ${TUTORIAL_NS}
```

The checksums match the ones from Step 4, and all files are present with identical sizes.

Verify the new PVC is on the pool:

```bash
# New PVC is on the pool StorageClass
oc get pvc legacy-app-data-pooled -n ${TUTORIAL_NS}

# SubVolume exists
oc get subvolumes -o wide | grep legacy-app-data-pooled

# Pool shows the allocation
oc get filesharepools ${POOL_NAME}
```

Clean up the migration pod and verifier:

```bash
oc delete pod migration-verifier -n ${TUTORIAL_NS}
```

> **Production note:** After verifying the migrated data, update your application's PVC reference from `legacy-app-data` to `legacy-app-data-pooled`, then delete the original PVC to free the stock VPC file share.

---

### Migrate in the console

The console can do the same migration. On the Pools tab, choose **Migrate volumes into a pool**.

1. Choose the source storage class and the namespace. The table lists the claims.
2. A claim that a pod uses cannot move: the row names the pods. Stop the application first.
3. Choose **Migrate** on the row. A box opens with the target pool already chosen and the free space of the pool (for example "90 GB free in pool ops-pool"). Change the pool if you need to, and choose **Start migration**. The page refuses a claim that does not fit the free space of the pool.
4. The page makes the new claim `<name>-pooled` and the pod `migrate-<name>`, as the `kubectl migrate` tool does. When the row says "Copied. Switch your application to `<name>-pooled`, then delete the old claim when you are sure.", point your application at the new claim. A claim with no data was copied in under 20 seconds. The page also shows claims that you already moved with `kubectl migrate`, as "Copied", and greys out their button.

The page never deletes the old claim. Delete it yourself when you are sure the new one is right.

## Step 8: Console Plugin -- Enable

The OpenShift Console dynamic plugin provides a visual interface for managing pools, SubVolumes, snapshots, and replication policies.

### Enable via Helm

The plugin is on by default. If you installed the chart with `consolePlugin.enabled=false`, turn it on:

```bash
helm upgrade ibm-vpc-file-pool-csi charts/ibm-vpc-file-pool-csi \
  -n kube-system \
  --reuse-values \
  --set consolePlugin.enabled=true
```

**What this does:**
- Deploys the console plugin as a 2-replica Deployment in `kube-system`
- Creates a Service on port 9443 with TLS certificates auto-provisioned by the OpenShift service-ca operator
- Registers a ConsolePlugin CR with the OpenShift Console
- Runs a hook Job that adds the plugin to the console's plugin list and keeps the other plugins

### Verify

```bash
# ConsolePlugin CR exists
oc get consoleplugin ibm-vpc-file-pool-csi

# Plugin pods are running
oc get pods -n kube-system -l app.kubernetes.io/component=console-plugin

# Plugin is registered with the console
oc get console.operator.openshift.io cluster -o jsonpath='{.spec.plugins}'
```

Expected output:

```
["ibm-vpc-file-pool-csi"]
```

After a few seconds, refresh the OpenShift Console. A new "IBM VPC File Pools" item appears under Storage in the left sidebar.

---

## Step 9: Console Plugin -- Tour

The console plugin adds the following pages to the OpenShift Console. The pages are tabs of one "IBM VPC File Pools" page under Storage: Overview, Pools, SubVolumes, Snapshots, Replication, Backups, Monitoring and PoolBench. This part tours the first five and Monitoring. The Backups tab is in [Part 16](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md).

### Overview

The first tab shows a high-level overview of all pools:

- **Stat cards** at the top: Total Pools (with health indicator), Total Capacity (allocated vs total), Total SubVolumes, and Active Alerts (pools not in Ready state)
- **Firing alerts** (only when an alert fires): a table of alert name, severity and the pool it is about
- **Performance metrics row**: Allocation rate (per hour), P95 allocation latency (color-coded: green < 100ms, yellow < 500ms, red > 500ms), and VPC API health (calls/min, error rate, P95 latency)
- **Capacity breakdown**: Aggregate capacity donut chart on the left, per-pool capacity bars on the right with share count indicators
- **Replication status** (conditional -- only shown when ReplicationPolicy CRs exist): Replication lag per policy (color-coded), sync rate, and consecutive failures
- **Operations activity**: Snapshot count and clone count with average duration
- **Recent activity table**: The 10 most recently created SubVolumes with name, pool, PVC, size, phase, and age

### Pools (FileSharePool)

- **List page**: All FileSharePools with capacity bars, share counts, phase status, zone, and profile. Click any pool name to view details.
- **Create page**: A step-by-step wizard with preset configurations (Standard Workloads, KubeVirt VMs, High-IOPS Database). Configure zone, profile, share size, IOPS, max shares, allocation strategy, auto-expand settings, and default permissions. Includes a YAML editor fallback for advanced users.
- **Details page**: Full pool specification, status summary, list of shares with IDs and mount target IPs, capacity bar, and associated SubVolumes table.

### SubVolumes

- **List page**: Filterable list of all SubVolumes with columns for name, pool, PVC namespace/name, size, share ID, and phase. Filter by pool name or phase.
- **Create**: the list is read-only, because the driver writes SubVolumes. To add a volume, create a claim; the **Create volume (PVC)** button starts that.
- **Details page**: SubVolume spec (pool, PVC reference, requested GB, share ID, sub-path), status (phase, clone status), and conditions table.

### Snapshots

- **List page**: The Snapshot records the driver writes, with pool, source SubVolume, size, phase, ready and age. The list is read-only. Banners at the top of the page say that VM snapshots are instant, and that snapshots of a running VM are not supported by Red Hat.
- **Create snapshot**: the button starts a new snapshot. The driver writes the Snapshot record.
- **Details page**: Snapshot metadata, source SubVolume reference, creation timestamp, and restore action.

For the disk of a running VM, a snapshot is a QEMU copy or an instant snapshot, not a plain file copy. See [Part 2](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md).

### Replication Policies

- **List page**: All ReplicationPolicy CRs with source pool, destination, mode (direct NFS or driver to driver), schedule, lag indicator (color-coded), and phase.
- **Create page**: Wizard for configuring replication mode, source and destination pools, schedule (an interval such as `15m`), parallel sync count, and hook configuration. Validates destination connectivity.
- **Details page**: Policy spec, current lag (gauge), last sync time, consecutive failure count, replicated SubVolume list, and conditions table.

### Monitoring

- **Time range selector** at the top (1h, 6h, 24h, 7d)
- **Capacity overview**: Donut chart and per-pool capacity bars with PVC and share counts
- **Stat cards**: Total PVCs, utilization percentage (color-coded), VPC API health, and replication status
- **Time series charts**: Capacity utilization over time, PVC count over time, VPC API call rate (by status), VPC API P95 latency
- **Allocation activity** (expandable section): Allocation rate over time and P95 allocation latency over time
- **Replication charts** (conditional): Replication lag and sync rate over time
- **Prometheus connection diagnostic**: Shows a warning banner if Prometheus is unreachable or if no CSI driver metrics are found, with instructions to enable the ServiceMonitor

---

## Cleanup

```bash
POOL_NAME=ops-pool
TUTORIAL_NS=pool-tutorial-ops

# 1. Delete pods and PVCs
oc delete pods --all -n ${TUTORIAL_NS} --force --grace-period=0 --ignore-not-found
oc delete pvc --all -n ${TUTORIAL_NS} --timeout=60s

# 2. Grace period for CSI to cascade SubVolume deletes
sleep 5

# 3. Force-clean orphan SubVolumes
for sv in $(oc get subvolumes.storage.ibmcloud.io \
    -l storage.ibmcloud.io/pool=${POOL_NAME} -o name 2>/dev/null); do
    oc patch "$sv" --type=merge -p '{"metadata":{"finalizers":null}}'
done
oc delete subvolumes.storage.ibmcloud.io \
    -l storage.ibmcloud.io/pool=${POOL_NAME} --ignore-not-found

# 4. Delete pool (force-remove finalizer if stuck)
oc delete filesharepool ${POOL_NAME} --timeout=60s || {
    oc patch filesharepools.storage.ibmcloud.io ${POOL_NAME} \
        --type=merge -p '{"metadata":{"finalizers":null}}'
    oc delete filesharepool ${POOL_NAME}
}

# 5. Delete namespace
oc delete namespace ${TUTORIAL_NS} --timeout=60s

# 6. Verify VPC shares are being deleted
ibmcloud is shares
```

> **Note:** The console plugin remains enabled after cleanup. To disable it, upgrade with the plugin off. A hook Job removes only this plugin from the console's plugin list:
> ```bash
> helm upgrade ibm-vpc-file-pool-csi charts/ibm-vpc-file-pool-csi \
>   -n kube-system \
>   --reuse-values \
>   --set consolePlugin.enabled=false
> ```

---

## Quick Reference

| What | Command |
|------|---------|
| Build migrate CLI | `go build -o kubectl-migrate ./cmd/migrate/` |
| Migration plan | `kubectl migrate plan --namespace <ns> --storage-class <sc> --target-pool <pool>` |
| Migrate PVC (dry run) | `kubectl migrate execute --namespace <ns> --pvc <name> --target-pool <pool> --target-storage-class <sc> --dry-run` |
| Migrate PVC | `kubectl migrate execute --namespace <ns> --pvc <name> --target-pool <pool> --target-storage-class <sc>` |
| Migration status | `kubectl migrate status --namespace <ns>` |
| Enable console plugin | `helm upgrade ... --set consolePlugin.enabled=true` |
| Check plugin status | `oc get consoleplugin ibm-vpc-file-pool-csi` |
| Plugin pods | `oc get pods -n kube-system -l app.kubernetes.io/component=console-plugin` |
| Disable plugin | Remove only this entry from `spec.plugins` (see the note under Cleanup); never set the list to `[]`, which disables every plugin |

---

## Helm Values Reference (Console Plugin)

```yaml
consolePlugin:
  enabled: true                     # The console plugin is on by default
  image:
    repository: de.icr.io/ibm-vpc-file-pool-csi/console-plugin
    tag: latest
  replicas: 2                       # Plugin pod replicas
  port: 9443                        # HTTPS port (TLS auto-provisioned by service-ca)
  resources:
    requests:
      cpu: 10m
      memory: 50Mi
    limits:
      memory: 128Mi
```

---

## Next steps

Clean up first. Then continue with [Part 9](TUTORIAL-09-COS-BACKUP-BUCKET.md), or read the series summary here.

## Series Summary

This concludes the 9-part tutorial series for the IBM VPC File Pool CSI Driver. Here is a summary of what each part covers:

| Part | Tutorial | What You Learned |
|------|----------|------------------|
| 1 | [Pool Creation, PVCs, and KubeVirt VMs](TUTORIAL-01-POOL-CREATION.md) | Created a pool, provisioned PVCs, launched a VM with NFS-backed disks |
| 2 | [Snapshots and Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | Point-in-time snapshots, restore from snapshot, clones |
| 3 | [Group Snapshots and Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | Not active: the driver does not act on group snapshots |
| 4 | [Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | Multi-tier pools, allocation strategies, auto-expansion, share draining |
| 5 | [Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | Hidden, optional feature: golden image provisioning from CDI sources |
| 6 | [Replication and Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | Cross-region DR with direct NFS and driver-to-driver modes, failover |
| 7 | [Monitoring](TUTORIAL-07-MONITORING.md) | Prometheus metrics, ServiceMonitor, alerting rules, Grafana dashboard |
| 8 | [Migration and Console Plugin](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | PVC migration from stock driver, OpenShift console plugin walkthrough |
| 9 | [A COS bucket for backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | Manual setup of a locked, versioned COS bucket for backup export |

For production operations, see:
- [Day 2 Operations](DAY2-OPERATIONS.md) -- Health checks, draining, failover procedures
- [Troubleshooting](TROUBLESHOOTING.md) -- Common issues and solutions
- [Monitoring](MONITORING.md) -- Full metrics reference and PromQL cookbook
- [Capacity Planning](CAPACITY-PLANNING.md) -- Sizing guidance and cost estimation
