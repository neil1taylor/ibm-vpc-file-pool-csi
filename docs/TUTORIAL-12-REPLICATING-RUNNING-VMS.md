# Replicate running VMs to a second cluster with File Pool CSI

Copy a running VM and all its disks to a second cluster while it keeps running, then check each copy shows one restore point and its consistency.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | [Part 3: Group Snapshots & Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | [Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | [Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | [Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | [Part 10: Backup & Restore](TUTORIAL-10-BACKUP-AND-RESTORE.md) | [Part 11: Instant VM Snapshots](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md) | **Part 12 of 17** | [Part 13: Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | [Part 14: Console Restore](TUTORIAL-14-CONSOLE-RESTORE.md) | [Part 15: VM from the Catalog](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | [Part 16: Console Backups, Clones & Receiver](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | [Part 17: Restore Files from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

**Time:** about 1 hour, most of it waiting for the first copy. The feature is Experimental. Read [CROSS-REGION-DR.md](CROSS-REGION-DR.md), "Running VM disks", for the design and the measured results.

![QEMU writes a staging file, a Job sends it over HTTPS to the receiver, and the receiver applies it to the disk and keeps undo files](images/tutorial-12-vm-copy.drawio.svg)

[Download the diagram](images/tutorial-12-vm-copy.drawio.svg) to open and edit it in draw.io.

Grey labels exist before the tutorial. Bold labels are created in this tutorial.

1. The `ReplicationPolicy` `vm-to-dr` sets the schedule and how long restore points are kept.
2. A Job on the source cluster sends each copy over HTTPS.
3. The receiver on the destination cluster accepts copies that carry the token.
4. The volume `repl-destination-data` in the pool `dr-vm-pool` holds the replicated disks.
5. The undo files are the restore points.

By the end of this tutorial you will have:

- A destination pool, a receiver volume and a receiver on the destination cluster.
- A replication policy that copies a running VM with all its disks every 15 minutes.
- A first full copy where every disk shows the same restore point.
- An incremental copy that sends only the changed blocks, and the restore points it adds.

## Terms used in this tutorial

- **Restore point**: the time of one consistent copy of all the disks of a VM. The words are defined in [CONTEXT.md](CONTEXT.md).
- **Change list**: the record QEMU keeps of the blocks that changed since the last copy.
- **Receiver**: the service on the destination cluster that accepts copies over HTTPS and applies them to the replicated disks.
- **Undo file**: a file where the receiver saves the old contents of a block before it changes the block. The undo files are the restore points.
- **QEMU**: the program that runs the VM's virtual hardware. It writes the copy.
- **Guest agent**: `qemu-guest-agent`, the program in the guest that freezes its file systems for a consistent copy.
- **Consistency**: `FileSystemConsistent` means the guest froze its file systems for the copy. `CrashConsistent` means it did not.
- **cert-manager**: the Kubernetes add-on that makes the receiver's TLS certificate.

## How a copy works

The copy runs in five stages:

1. The controller freezes the guest file systems for a short time. QEMU (the program that runs the VM) starts a copy of every disk of the VM at that one point in time. The guest thaws.
2. QEMU writes the copy slowly, so the VM keeps its speed. By default the speed is adaptive and starts at 15 MB/s for each disk (see `vmCopyAdaptive` in Step 3). With `vmCopyAdaptive: false` it is a fixed 20 MB/s.
3. A Job sends the copy to the receiver on the destination cluster. The receiver applies it.
4. QEMU keeps a change list. The next copy holds only the blocks that changed.
5. Before the receiver changes a block, it saves the old contents in an undo file. The undo files are restore points.

## Before you begin

- Two clusters, with the driver on both: the **source** (where the VM runs) and the **destination** (the DR cluster). The clusters reach each other over HTTPS. The source cluster needs no NFS route to the destination.
- A running VM on a pool StorageClass on the source cluster, with the guest agent (`qemu-guest-agent`) running. Without the guest agent, copies are crash consistent. [Part 1](TUTORIAL-01-POOL-CREATION.md#create-the-vm) shows a VM on pool volumes. This tutorial and Part 13 call it `my-vm`, with the root disk on the PVC `my-vm-rootdisk` and a data disk on `my-vm-datadisk`.
- `oc`, `helm`, `jq`, `openssl`, `virtctl`, and the repository checkout (for the chart). Use the chart from the same release as the driver image that runs on the destination cluster.
- The source nodes must be able to reach the receiver's address on the destination cluster. The address is a Route on the destination cluster's ingress, which on ROKS and ROVS is a public address, so the nodes need outbound internet access.
- cert-manager on the destination cluster. A new ROKS or ROVS cluster has none. Install it once, with a pinned version (see [INSTALL.md](INSTALL.md)):

  ```bash
  kubectl --kubeconfig ${DR_KUBECONFIG} apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.20.4/cert-manager.yaml
  kubectl --kubeconfig ${DR_KUBECONFIG} get pods -n cert-manager
  ```

  Without cert-manager, use the Route's TLS (see the note in Step 2).
- A pool on the destination cluster with room for the receiver volume (Step 1) and a pool zone that exists on the destination cluster.

Set the names. This tutorial calls the VM `my-vm` in the namespace `vms` and the source pool `vm-pool`:

```bash
export SRC_KUBECONFIG=~/.kube/source-config
export DR_KUBECONFIG=~/.kube/dr-config
export NS=vms
export VM=my-vm
export SRC_POOL=vm-pool
export DR_POOL=dr-vm-pool
src() { oc --kubeconfig "${SRC_KUBECONFIG}" "$@"; }
dr() { oc --kubeconfig "${DR_KUBECONFIG}" "$@"; }
```

Check the VM on the source cluster:

```bash
src get vmi -n ${NS} ${VM} -o jsonpath='{.status.phase}{" agent="}{.status.conditions[?(@.type=="AgentConnected")].status}{"\n"}'
```

**Expected:** `Running agent=True`.

## Step 1: Make the destination pool and the receiver volume

On the **destination** cluster, make a pool. The receiver runs as UID 107, the same user as QEMU. Give the pool the same owner, so a failed-over VM can open its disk.

```bash
export ZONE=$(dr get nodes -o jsonpath='{range .items[*]}{.metadata.labels.topology\.kubernetes\.io/zone}{"\n"}{end}' | sort | uniq -c | sort -rn | awk 'NR==1{print $2}')

cat <<EOF | dr apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: FileSharePool
metadata:
  name: ${DR_POOL}
spec:
  zone: ${ZONE}
  profile: dp2
  shareSizeGB: 500
  iops: 3000
  maxShares: 1
  initialShares: 1
  autoExpand: false
  defaultUID: 107
  defaultGID: 107
  defaultPermissions: "0777"
EOF

dr get filesharepool ${DR_POOL}
```

Wait for `Ready`. A share takes a minute or two.

The output shows:

```
NAME           ZONE      PROFILE   SHARES   CAPACITY   ALLOCATED   PVCS   PHASE
dr-vm-pool    eu-de-2   dp2       1        500        0           0      Ready
```

The receiver needs a volume that is big enough for all the disks you replicate, plus room for restore points:

```bash
cat <<EOF | dr apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: repl-destination-data
  namespace: kube-system
spec:
  accessModes: [ReadWriteMany]
  storageClassName: ${DR_POOL}
  resources:
    requests:
      storage: 200Gi
EOF
```

The claim is `Bound` at once.

## Step 2: Start the receiver

Make a token. Both clusters need it.

```bash
export REPL_TOKEN=$(openssl rand -hex 32)

dr create secret generic repl-receiver-token -n kube-system --from-literal=token="${REPL_TOKEN}"
```

Enable the receiver on the destination cluster. Use the release name and chart path of your install:

```bash
helm upgrade ibm-vpc-file-pool-csi charts/ibm-vpc-file-pool-csi \
  --kubeconfig ${DR_KUBECONFIG} -n kube-system --reset-then-reuse-values \
  --set replicationReceiver.enabled=true \
  --set replicationReceiver.pvcName=repl-destination-data \
  --set replicationReceiver.authSecretName=repl-receiver-token \
  --set replicationReceiver.tls.enabled=true
```

**Expected:** `Release "ibm-vpc-file-pool-csi" has been upgraded.` and a new revision. The controller pod restarts.

The receiver writes whole disks through NFS. Pages of files on NFS count against the container's memory limit, so the memory use of a busy receiver stays near the limit; that is normal, because the kernel drops the pages as it needs room. The receiver forces its data out every 32 MiB and drops the cached pages, and the default limit is `1Gi` (see [HELM-VALUES.md](HELM-VALUES.md)). Older versions with a `512Mi` limit were killed (`OOMKilled`) during the first copy of an 11 GiB disk.

The chart makes a Deployment, a Service, a TLS certificate (it needs cert-manager) and, on OpenShift, a Route.

**No cert-manager?** Install it (see the prerequisites). Without it the command above fails with `no matches for kind "Certificate" in version "cert-manager.io/v1"` (nothing is changed). Use the Route's TLS instead: set `--set replicationReceiver.tls.enabled=false`. The Route then ends the TLS with the cluster's ingress certificate, which is signed by a public CA. The source trusts it without a CA Secret, so skip the `repl-receiver-ca` Secret below and leave `destinationCACertSecretRef` out of the policy in Step 3. See [Part 6, Step 6c](TUTORIAL-06-REPLICATION-AND-FAILOVER.md#step-6c-enable-the-receiver-via-helm).

Check the receiver and get the address:

```bash
dr get pods -n kube-system -l app.kubernetes.io/component=replication-receiver
export RECEIVER_HOST=$(dr get route -n kube-system -l app.kubernetes.io/component=replication-receiver -o jsonpath='{.items[0].spec.host}')
echo https://${RECEIVER_HOST}
```

**Expected:** one pod `1/1 Running` (after about 45 to 85 seconds), and a host name. The chart also made the Certificate `ibm-vpc-file-pool-csi-receiver` (`READY True`) and the Secret `ibm-vpc-file-pool-csi-receiver-certs`.

```
NAME                                                          READY   STATUS    RESTARTS   AGE
ibm-vpc-file-pool-csi-replication-receiver-787bbccf98-8szq8   1/1     Running   0          46s
https://ibm-vpc-file-pool-csi-replication-receiver-kube-system.<cluster id>.eu-de.containers.appdomain.cloud
```

Copy the token (and, if the receiver has its own certificate, the CA certificate) to the **source** cluster:

```bash
# Only with the receiver's own certificate (cert-manager):
dr get secret ibm-vpc-file-pool-csi-receiver-certs -n kube-system -o jsonpath='{.data.ca\.crt}' | base64 -d > /tmp/receiver-ca.crt
src create secret generic repl-receiver-ca -n kube-system --from-file=ca.crt=/tmp/receiver-ca.crt

# Always:
src create secret generic repl-source-token -n kube-system --from-literal=token="${REPL_TOKEN}"
```

(`base64 -d` is `base64 -D` on older macOS.)

## Step 3: Make the replication policy

On the **source** cluster, make a policy for the pool that holds the VM disks. The policy copies every volume of the pool. To copy only some, add `subVolumeSelector` (see [Part 6](TUTORIAL-06-REPLICATION-AND-FAILOVER.md#step-4-direct-nfs-replication)).

```bash
cat <<EOF | src apply -f -
apiVersion: storage.ibmcloud.io/v1alpha1
kind: ReplicationPolicy
metadata:
  name: vm-to-dr
spec:
  sourcePoolName: ${SRC_POOL}
  destinationEndpoint: https://${RECEIVER_HOST}
  destinationAuthSecretRef: repl-source-token
  destinationCACertSecretRef: repl-receiver-ca   # leave this line out if the Route provides the TLS
  destinationBasePath: /repl
  schedule: 15m
  maxRetries: 3
  maxParallelSyncs: 2
  vmCopyAdaptive: true
  restorePointKeepHours: 24
EOF
```

The fields that matter for a VM:

- `vmCopyAdaptive` (default `true`) makes the copy of each disk start at 15 MB/s, speed up while the share the VM reads is quiet, and slow down when the share's average latency passes `vmCopyMaxLatencyMs` (default 15 ms). `vmCopySpeedLimitMBps` sets the highest speed; by default there is none. With `vmCopyAdaptive: false` it is the fixed speed instead (default 20; `0` means no limit). At 20 MB/s a VM kept 93% of its write speed in a measured run. The copy counts empty space too, so a first copy of a large disk takes long.
- `restorePointKeepHours` is how long the destination keeps earlier restore points. It is `24` by default. The disk uses more space the more the VM writes.
- `schedule` is how often a new copy starts.

## Step 4: Watch the first copy

```bash
src get replicationpolicy vm-to-dr
src get replicationpolicy vm-to-dr -o json | jq -c '.status.subVolumeStatuses[] | {sv: .subVolumeName[0:16], phase: .vmCopy.phase, restorePoint: .copyRestorePoint, consistency, err: .lastError}'
```

**Expected a minute after the apply:** the policy is `Active` and both disks are `Copying`. The `DEST` column stays empty for a receiver policy.

```
NAME            SOURCE          DEST   SCHEDULE   PHASE    LAST SYNC
vm-to-dr       vm-pool                15m        Active   53s
{"sv":"pvc-65968d12-062","phase":"Copying","restorePoint":null,"consistency":null,"err":null}
{"sv":"pvc-fbe4c104-cd1","phase":"Copying","restorePoint":null,"consistency":null,"err":null}
```

The phase of a copy is `Copying` while QEMU writes the staging file, and `Sending` while a Job applies it at the destination. The first copy is a full copy. At a fixed 20 MB/s (`vmCopyAdaptive: false`), a 20 GB disk needs about 17 minutes, and a 100 GB disk about 1.5 hours. With the default adaptive speed, the first copy of the two disks in this tutorial took 11 minutes.

**Expected after the first copy:** every disk of the VM has the same `copyRestorePoint`, `consistency` is `FileSystemConsistent`, and `vmCopy` is empty (`null` in the output).

```
{"sv":"pvc-65968d12-062","phase":null,"restorePoint":"08:17:15Z","consistency":"FileSystemConsistent","err":null}
{"sv":"pvc-fbe4c104-cd1","phase":null,"restorePoint":"08:17:15Z","consistency":"FileSystemConsistent","err":null}
```

A 20 GiB root disk and a 2 GiB data disk (about 2 GB used) took 11 minutes in all. A 12 GiB root disk and a 3 GiB data disk took about 8 minutes, with one restore point for both disks. The first status can appear several minutes after you create the policy.

> **If a copy fails,** the status shows it: `lastError` of the disk says `apply Job failed for <volume> (<reason>)`, for example when the receiver was restarted during the upload. The next cycle starts a new copy by itself. A receiver that was killed while it stored records cuts away the damaged end of its upload record, and the Job resumes. You do not need to clean up. To see why a Job failed, read the log of its pod while it runs: `src logs -n kube-system <pod>`.

`consistency` can also be `CrashConsistent`. Then `consistencyReason` says why, for example that the guest agent did not answer. A VM that starts from a crash consistent copy may need a file-system check, as after a power loss.

## Step 5: Watch an incremental copy and the restore points

Write something in the guest, and wait for the next cycle (15 minutes):

```bash
KUBECONFIG=${SRC_KUBECONFIG} virtctl ssh -n ${NS} cloud-user@vmi/${VM} -i <key> -c 'head -c 50000000 /dev/urandom | sudo tee /var/tmp/big >/dev/null; sync'
src get replicationpolicy vm-to-dr -o json | jq -c '.status.subVolumeStatuses[] | {sv: .subVolumeName[0:16], restorePoint: .copyRestorePoint, bytes: .bytesSynced, points: .restorePoints, oldest: .oldestRestorePoint}'
```

Change `cloud-user` to the user of your guest image. Set the cluster with the `KUBECONFIG` variable, as in the command. With `virtctl ssh --kubeconfig ...` the connection helper reads the default kubeconfig instead, and the command fails with `virtualmachineinstance ... "my-vm" not found`. If `ssh` says `Too many authentication failures`, add `-i <key> -t "-o IdentitiesOnly=yes"`.

**Expected:** the second copy starts 15 minutes after the first and takes about a minute. It sends far less than the disk size. The numbers depend on what the guest writes, and a running guest writes all the time. In the example output the root disk sent 52690944 bytes, about the 50 MB you wrote. In another run, the root disk sent 115 MB and the data disk 130 MB. `restorePoints` is now `1`, and `oldestRestorePoint` is the first restore point. Each further copy adds a restore point, until `restorePointKeepHours` passes.

```
{"sv":"pvc-65968d12-062","restorePoint":"08:32:15Z","bytes":null,"points":1,"oldest":"08:17:15Z"}
{"sv":"pvc-fbe4c104-cd1","restorePoint":"08:32:15Z","bytes":52690944,"points":1,"oldest":"08:17:15Z"}
```

`bytesSynced` is empty for a disk that did not change (here the data disk). A disk of a running guest often changes a little, so you may see a number for both disks.

## What changes a copy

- **Live migration** of the VM cancels the copy.
- **A restart or a move** of the VM loses the change list. The next copy sends only the blocks that differ from the destination disk.
- **A hot-plugged disk** is skipped.
- **A snapshot** of the VM at the same time makes the copy wait. Copies and snapshots of one VM take turns.
- **A stopped VM** is copied as a folder, as a plain volume is. A stopped VM whose disk has instant snapshots is not copied (see [Part 11](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md)).
- **A running VM that has instant snapshots** gets a full copy after each snapshot.

## See it in the console

Open the replication policy page. For each disk, it shows the restore point of the last copy and whether it is file-system or crash consistent. It also shows the restore points and the phase of a copy in progress. See [Part 8](TUTORIAL-08-MIGRATION-AND-CONSOLE.md).

## Clean up

On the source cluster:

```bash
src delete replicationpolicy vm-to-dr
src delete secret -n kube-system repl-receiver-ca repl-source-token --ignore-not-found
```

Delete the temporary objects of a policy if any are left (the controller removes them when a copy ends). Use the policy name, because other policies have temporary objects too:

```bash
src delete jobs,pvc -n kube-system -l storage.ibmcloud.io/repl-policy=vm-to-dr --ignore-not-found
src delete pv -l storage.ibmcloud.io/repl-policy=vm-to-dr --ignore-not-found
```

On the destination cluster, keep the receiver and the data if you go on to [Part 13](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md). To remove them:

```bash
helm upgrade ibm-vpc-file-pool-csi charts/ibm-vpc-file-pool-csi --kubeconfig ${DR_KUBECONFIG} -n kube-system --reuse-values --set replicationReceiver.enabled=false
dr delete pvc -n kube-system repl-destination-data
dr delete secret -n kube-system repl-receiver-token
dr delete filesharepool ${DR_POOL}
```

## Summary

- A policy copies a running VM at one point in time for all disks, and sends only changed blocks after the first copy.
- The status says which restore point a copy shows and how consistent it is.
- The destination keeps restore points so you can start the VM from an earlier restore point.

## Next steps

To remove what this tutorial made, follow [Clean up](#clean-up).

- [Part 13: Failover of running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md)
