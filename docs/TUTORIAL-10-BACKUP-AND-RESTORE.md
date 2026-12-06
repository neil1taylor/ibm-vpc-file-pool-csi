# Back up and restore a volume with File Pool CSI BackupPolicy

Back up a File Pool CSI volume on a schedule into a snapshot pool, change it, restore the first restore point to a new PVC, and delete the backups.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | [Part 3: Group Snapshots & Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | [Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | [Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | [Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | **Part 10 of 17** | [Part 11: Instant VM Snapshots](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md) | [Part 12: Replicating Running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md) | [Part 13: Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | [Part 14: Console Restore](TUTORIAL-14-CONSOLE-RESTORE.md) | [Part 15: VM from the Catalog](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | [Part 16: Console Backups, Clones & Receiver](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | [Part 17: Restore Files from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

**Time:** about 30 minutes, most of it waiting for backups. Backups are Experimental. See [BACKUP-RECOVERY.md](BACKUP-RECOVERY.md) for the full reference.

![A BackupPolicy copies the volume into the snapshot pool, and kubectl backup restore makes a new PVC from a chosen restore point](images/tutorial-10-backup-restore.drawio.svg)

[Download the diagram](images/tutorial-10-backup-restore.drawio.svg) to open and edit it in draw.io.

Bold labels are created in this tutorial.

1. The data pool `tut-data` holds the PVC `files` that you protect.
2. The BackupPolicy `tut-nightly` copies labelled PVCs every 5 minutes.
3. The snapshot pool `tut-backups` holds only the backups.
4. `kubectl backup restore` reads one restore point.
5. The new PVC `files-first` holds the restored files.

By the end of this tutorial you will have:

- Made a data pool, a snapshot pool and a PVC with files in it.
- Made a BackupPolicy and seen the first backup in `kubectl backup list`.
- Changed the files and waited for a second restore point.
- Restored the first restore point to a new PVC and checked its files.
- Deleted the backups of the volume.

## Terms used in this tutorial

- **BackupPolicy**: a cluster-wide resource that selects PVCs by label and copies them into a snapshot pool on a schedule.
- **Snapshot pool**: a `FileSharePool` that holds only backups. The driver refuses a snapshot pool that holds a volume.
- **Restore point**: one kept copy of a volume, at a point in time. The words are defined in [CONTEXT.md](CONTEXT.md).
- **PVC**: PersistentVolumeClaim, a request for a volume that the driver serves from a pool.
- **FileCopy**: the consistency of a backup of a plain volume. Files are copied one by one.

## Before you begin

- The driver runs on your cluster with the admission webhooks on (the chart default). See [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md).
- The `kubectl-backup` plugin is on your path. Build it with `make build-backup` and copy `bin/kubectl-backup` to a directory in your `PATH`. Check it with `kubectl backup version`.
- Your login can create cluster-wide resources (pools and policies).

## Step 1: Set variables and make the namespace

```bash
export NS=pool-tutorial-backup
export DATA_POOL=tut-data
export SNAP_POOL=tut-backups
export POLICY=tut-nightly

oc create namespace ${NS}
```

## Step 2: Make a data pool and a snapshot pool

The data pool holds your volume. The snapshot pool holds only backups, so a lost or full data share does not take the backups with it. The driver refuses a snapshot pool that holds any volume, and it refuses to make a volume on a pool that a policy uses as its snapshot pool.

Pick the zone of your cluster's workers:

```bash
export ZONE=$(oc get nodes -o jsonpath='{range .items[*]}{.metadata.labels.topology\.kubernetes\.io/zone}{"\n"}{end}' | sort | uniq -c | sort -rn | awk 'NR==1{print $2}')
echo ${ZONE}
```

```bash
for p in ${DATA_POOL} ${SNAP_POOL}; do
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: ${p}
spec:
  zone: ${ZONE}
  profile: dp2
  shareSizeGB: 100
  iops: 3000
  maxShares: 1
  initialShares: 1
  autoExpand: false
  allocationStrategy: spread
  defaultPermissions: "0777"
EOF
done
```

Wait until both pools are `Ready`. A share takes one to three minutes.

```bash
oc get filesharepool ${DATA_POOL} ${SNAP_POOL}
```

**Expected:** `PHASE` is `Ready` for both. The driver also makes a StorageClass with the name of each pool.

## Step 3: Make a volume and write some files

The label `backup: "yes"` on the PVC is what the policy selects.

```bash
cat <<EOF | oc apply -n ${NS} -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: files
  labels:
    backup: "yes"
spec:
  storageClassName: ${DATA_POOL}
  accessModes: [ReadWriteMany]
  volumeMode: Filesystem
  resources:
    requests:
      storage: 1Gi
EOF
```

Run a pod that writes the first content and then waits:

```bash
cat <<EOF | oc apply -n ${NS} -f -
apiVersion: v1
kind: Pod
metadata:
  name: files-writer
spec:
  containers:
    - name: writer
      image: registry.access.redhat.com/ubi9/ubi-minimal:latest
      command: ["/bin/bash", "-c"]
      args:
        - |
          mkdir -p /data/a
          echo first > /data/a/1
          echo first > /data/keep
          touch /data/written
          sleep 36000
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: files
EOF

oc wait -n ${NS} --for=condition=Ready pod/files-writer --timeout=300s
oc exec -n ${NS} files-writer -- test -f /data/written && echo written
```

**Expected:** `written`.

## Step 4: Make the backup policy

The policy backs up every PVC with the label `backup=yes` in the namespace `pool-tutorial-backup`, every 5 minutes, and keeps each backup for 48 hours. The shortest schedule is one minute. The shortest keep time is one hour.

```bash
cat <<EOF | oc apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: BackupPolicy
metadata:
  name: ${POLICY}
spec:
  snapshotPool: ${SNAP_POOL}
  schedule: 5m
  keepFor: 48h
  namespaces: [${NS}]
  selector:
    matchLabels:
      backup: "yes"
EOF
```

Check the policy:

```bash
oc get backuppolicy ${POLICY}
```

**Expected:** `PHASE` is `Active`, with the columns `POOL`, `SCHEDULE`, `KEEP`, `PHASE` and `VOLUMES` (`VOLUMES` is `1`). `PHASE` can be empty for about 20 seconds after the apply; run the command again. If it is `Error`, run `oc get backuppolicy ${POLICY} -o jsonpath='{.status.message}'`. The usual cause is a snapshot pool that is not `Ready` yet.

The controller makes a `ReplicationPolicy` named `backup-${POLICY}-...` for each source pool. Do not edit it. The backup controller sets it back.

## Step 5: Wait for the first backup

```bash
kubectl backup list --policy ${POLICY}
```

Repeat until the row for `${NS}/files` shows a time under `LAST BACKUP`. This takes as long as the first copy: about 25 seconds for a small volume. The row can show `sync in progress` in the `ERROR` column until the first copy ends.

The output shows one row for the volume:

```
POLICY     VOLUME                    VM  LAST BACKUP           OLDEST                POINTS  CONSISTENCY  STATE   ERROR
tut-nightly  pool-tutorial-backup/files  -   10:05:12Z  -                     0       FileCopy     active
```

`FileCopy` means the volume is a plain volume. The files were copied one by one, so the backup is only as consistent as the files. See [CONTEXT.md](CONTEXT.md#file-copy). `POINTS` counts the earlier restore points you can restore. It is `0` after the first backup, and `OLDEST` is `-` until there is an earlier restore point.

Write down the time under `LAST BACKUP`. This is the first restore point.

```bash
export FIRST=$(oc get backuppolicy ${POLICY} -o jsonpath='{.status.volumes[0].lastBackupTime}')
echo ${FIRST}
```

## Step 6: Change the volume and wait for a second backup

```bash
oc exec -n ${NS} files-writer -- bash -c 'echo second > /data/a/1; echo new > /data/b; rm /data/keep'
```

Wait for `POINTS` to reach `1`:

```bash
kubectl backup list --policy ${POLICY}
```

**Expected:** `POINTS` is `1`, and `OLDEST` is the first restore point, a few seconds before `FIRST` (the time of the first copy is a little earlier than the time the policy reports). It takes about 5 minutes at this schedule. A new restore point is made every 5 minutes whether or not the files change, so `POINTS` is higher if you waited longer. Restore a restore point from before the change: `FIRST`, or `OLDEST`. A restore uses the newest restore point at or before the time you give.

## Step 7: Restore the first restore point to a new PVC

A restore makes a new PVC. It never writes over a volume that exists. The command waits until the copy ends.

```bash
kubectl backup restore --policy ${POLICY} --pvc ${NS}/files --to ${NS}/files-first \
  --restore-point ${FIRST} --wait
```

**Expected:** the command prints the phases (`Provisioning`, `Restoring`; `Pending` shows if the restore has to wait), then `Done: pool-tutorial-backup/files-first holds the backup of <time>`, where `<time>` is the restore point at or before `FIRST`. It takes about a minute. The new PVC uses the StorageClass of the backed-up claim, unless you pass `--storage-class`. Without `--restore-point`, the restore uses the latest backup.

Mount the new PVC and look at it:

```bash
cat <<EOF | oc apply -n ${NS} -f -
apiVersion: v1
kind: Pod
metadata:
  name: files-check
spec:
  restartPolicy: Never
  containers:
    - name: check
      image: registry.access.redhat.com/ubi9/ubi-minimal:latest
      command: ["/bin/bash", "-c"]
      args: ["cat /data/a/1; ls /data"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: files-first
EOF

oc wait -n ${NS} --for=jsonpath='{.status.phase}'=Succeeded pod/files-check --timeout=300s
oc logs -n ${NS} files-check
```

**Expected:** the output is `first`, then a listing with `a`, `keep` and `written`, and no `b`. The restored volume holds the files as they were at the first restore point.

The pod waits while the copy runs. A pod that mounts the new PVC does not start until the restore ends.

## Step 8: See the state of the restore

```bash
oc get backuprestore
```

**Expected:** one row, `PHASE` `Done`. A failed restore shows `Failed`, and `status.message` says why.

## Step 9: Delete the backups of a volume

This step deletes the backups that [Part 17](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md) reads, so do Part 17 first if you plan to.

First stop the policy from backing up the volume. Remove the label, then wait for the next list to show the volume as `retained` (this takes 6 to 20 seconds; the controller notices at its next pass).

```bash
oc label pvc -n ${NS} files backup-
kubectl backup list --policy ${POLICY}
```

Delete the backups. The command measures them, shows the paths and the size, and asks you to type the volume as `namespace/name`:

```bash
kubectl backup delete --policy ${POLICY} --pvc ${NS}/files
```

Use `--yes` instead of the typed answer in a script. Without a terminal, the command refuses to continue unless you pass `--yes` (`Error: this is not an interactive shell ... add --yes to confirm`). The command ends with `Removed the backups of pool-tutorial-backup/files (60.0 KiB).` The size depends on the number of restore points: 9 restore points were 156.0 KiB. One of the paths it shows ends in `.moments`. That is the stored folder name, from before the rename to restore point, and it stays. The list can show the volume as `retained` for a while after that. The controller never deletes backups by itself before the keep time. The command refuses while the policy still backs up the volume, and while a restore of the volume runs.

## Clean up

Delete the pods, the restore and browse resources, the policy, the namespace and the pools:

```bash
oc delete pod -n ${NS} files-writer files-check --ignore-not-found --force --grace-period=0
oc get backuprestore,backupfilerestore,backupbrowse
oc delete backuprestore <name> [<name> ...]
oc delete backupfilerestore <name> [<name> ...]
oc delete backupbrowse <name> [<name> ...]
oc delete backuppolicy ${POLICY}
oc delete namespace ${NS} --timeout=120s
oc delete filesharepool ${DATA_POOL} ${SNAP_POOL}
```

Deleting a policy keeps its backups on the share. Deleting a pool deletes its VPC shares and everything on them, including backups. The driver blocks the pool delete while volumes or snapshots remain on it, so wait for the namespace to go first. `BackupRestore`, `BackupFileRestore` and `BackupBrowse` are not in the namespace, so delete them yourself, by name with the commands in this section, before the pools. Never use `--all` on a shared cluster: it removes the restores and sessions of other people. A browse pod that still runs holds a claim on the share and blocks the pool delete.

## VMs

A `BackupPolicy` backs up a VM through its disks. If any disk of a VM has the label, all its disks are backed up together at one point in time. The status shows `FileSystemConsistent` or `CrashConsistent`. Restore each disk at the same `--restore-point` and make a VM from the new PVCs. See [BACKUP-RECOVERY.md](BACKUP-RECOVERY.md#backups-to-a-snapshot-pool).

## Summary

- A backup policy copies selected volumes into a snapshot pool on a schedule.
- `kubectl backup list` shows each volume, its restore points and its consistency.
- `kubectl backup restore` makes a new PVC at any kept restore point.
- `kubectl backup delete` removes backups on purpose.

## Next steps

To remove the resources of this tutorial, follow [Clean up](#clean-up).

- [Part 14: Restore a snapshot in the console](TUTORIAL-14-CONSOLE-RESTORE.md)
- [Part 9: A COS bucket for backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) sends backups out of the VPC.
