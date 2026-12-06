# Take instant snapshots of running VMs with File Pool CSI

Take a snapshot of a running VM in seconds whatever the disk size, delete one while the VM runs, restore one to a new VM and remove all snapshots.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | [Part 3: Group Snapshots & Hooks](TUTORIAL-03-GROUP-SNAPSHOTS-AND-HOOKS.md) | [Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | [Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | [Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | [Part 10: Backup & Restore](TUTORIAL-10-BACKUP-AND-RESTORE.md) | **Part 11 of 17** | [Part 12: Replicating Running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md) | [Part 13: Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | [Part 14: Console Restore](TUTORIAL-14-CONSOLE-RESTORE.md) | [Part 15: VM from the Catalog](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | [Part 16: Console Backups, Clones & Receiver](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | [Part 17: Restore Files from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

**Time:** about 45 minutes. The restore is a copy, so it takes longer for a large disk. The feature is Experimental. Read [VM-INSTANT-SNAPSHOTS.md](VM-INSTANT-SNAPSHOTS.md) and the limits in [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md#instant-vm-disk-snapshots-experimental) first.

![After two snapshots the disk is a chain of three files: the VM writes to the newest, and each file is backed by the one before. A snapshot object adds a file, and a restore makes a new VM from a snapshot.](images/tutorial-11-snapshot-chain.drawio.svg)

[Download the diagram](images/tutorial-11-snapshot-chain.drawio.svg) to open and edit it in draw.io.

Grey labels exist before the tutorial. Bold labels are created in this tutorial.

1. The newest file is the one the running VM writes to.
2. The file frozen by the first snapshot.
3. The original `disk.img`, now the base of the chain.
4. `VirtualMachineSnapshot` `my-vm-snap2` adds a file in seconds.
5. `VirtualMachineRestore` `my-vm-restore` copies a snapshot to new PVCs.
6. `my-vm-copy` is the new VM that holds the restored disk.

By the end of this tutorial you will have:

- Turned on the `Sidecar` feature gate that instant snapshots need.
- Taken two snapshots of a running VM and seen the disk become a chain of three files.
- Deleted the first snapshot while the VM ran.
- Restored the second snapshot to a new VM.
- Removed all snapshots of the VM with `kubectl pool-snapshots flatten`.

## Terms used in this tutorial

- **Instant snapshot**: a snapshot made by adding a new file in front of the disk file instead of copying the disk. The words are defined in [CONTEXT.md](CONTEXT.md#instant-snapshot).
- **Chain**: the ordered list of files of one disk. The VM writes to the newest file. Each file is backed by the one before it.
- **qcow2**: the QEMU disk file format that supports backing files. Each snapshot file is a qcow2 file.
- **QEMU**: the program that runs the VM's virtual hardware. It merges files while the VM runs.
- **Sidecar gate**: the KubeVirt `Sidecar` feature gate. The driver's VM hook runs as a sidecar container, so the gate must be on.
- **HyperConverged**: the OpenShift Virtualization object that holds the KubeVirt settings.
- **SubVolume**: the driver's record of one PVC on a pool. Its `status.diskChain` lists the disk files.
- **Flatten**: delete all snapshots of a VM so each disk is one `disk.img` again.

> **Red Hat does not support the KubeVirt `Sidecar` feature gate** that this feature needs. OpenShift Virtualization then reports `TaintedConfiguration=True`. Use a test cluster. On ROVS, IBM's add-on manages the `HyperConverged` object; the driver changes one field of it.

## Before you begin

- OpenShift Virtualization on your cluster, and `virtctl`.
- A running VM whose disks are PVCs on a pool StorageClass. Its guest runs the guest agent (`qemu-guest-agent`). This tutorial calls the VM `my-vm` in the namespace `vms`. Change the names to match yours.
- Each disk file (`disk.img`) is owned by the QEMU user (UID 107). The driver makes the frozen file read-only from inside the VM pod, as UID 107, and only the owner can do that. If another user owns the file, the driver refuses before it changes anything: the VolumeSnapshot or VM snapshot fails with a message that names the owner, and the disk chain stays as it was. A disk that you made by hand as root on NFS (as in [Part 1](TUTORIAL-01-POOL-CREATION.md)) is owned by `nobody` unless you run `chown 107:107` on it. Run the `chown`, then take the snapshot again.
- A VolumeSnapshotClass for the driver exists. The chart makes `ibm-vpc-file-pool` (see `volumeSnapshotClass` in [HELM-VALUES.md](HELM-VALUES.md)).
- The driver runs with the admission webhooks on, and `vmSnapshots.method=auto` (the chart default). See [HELM-VALUES.md](HELM-VALUES.md).

```bash
export NS=vms
export VM=my-vm
oc get vmi -n ${NS} ${VM} -o jsonpath='{.status.phase}{"\n"}'
```

**Expected:** `Running`.

## Step 1: Turn on the Sidecar gate

Check the gate first:

```bash
oc get kubevirt -A -o jsonpath='{.items[0].spec.configuration.developerConfiguration.featureGates}{"\n"}'
```

**Expected:** a list of feature gates, for example:

```
["CPUManager","Snapshot","ExpandDisks","HostDevices","VMExport","KubevirtSeccompProfile","WithHostModelCPU","HypervStrictCheck","VideoConfig","HotplugVolumes","Sidecar"]
```

If the list contains `"Sidecar"`, go to step 2. Otherwise turn it on. Choose one way.

With the chart: upgrade the release with `vmSnapshots.enableSidecarGate=true`. A Job turns the gate on after each install and upgrade. It adds one entry to the `kubevirt.kubevirt.io/jsonpatch` annotation of `HyperConverged` and keeps the other entries.

```bash
helm upgrade <release> charts/ibm-vpc-file-pool-csi -n kube-system --reuse-values \
  --set vmSnapshots.enableSidecarGate=true
```

By hand: use the script `hack/sidecar-gate.sh` in the repository, run from the root of a clone (`git clone https://github.com/neil1taylor/ibm-vpc-file-pool-csi.git`). It edits only its own entry:

```bash
hack/sidecar-gate.sh on <cluster name> <kubeconfig>
```

Check again. The gate shows after a minute or two, because KubeVirt reconciles it.

**Expected:** the list now contains `"Sidecar"`.

The chart never turns the gate off. Turning it off is always a step you take (see [Step 7](#step-7-remove-all-snapshots-flatten)).

## Step 2: Find the disk files

The VM has one volume for each disk. Each volume is a PVC, and each PVC has a SubVolume. Before any snapshot, a disk is one file, `disk.img`:

```bash
export CLAIM=$(oc get vm -n ${NS} ${VM} -o jsonpath='{.spec.template.spec.volumes[0].persistentVolumeClaim.claimName}')
export PV=$(oc get pvc -n ${NS} ${CLAIM} -o jsonpath='{.spec.volumeName}')
echo "claim ${CLAIM}, volume ${PV}"
oc get subvolume ${PV} -o jsonpath='{.status.diskChain}{"\n"}'
```

**Expected:** the claim and volume names, then an empty line:

```
claim my-vm-rootdisk, volume pvc-afcb739e-c370-4bc5-a99a-4d3f0a0b6f55
```

`status.diskChain` is empty for a volume with no snapshots. If your VM boots from a `dataVolume` volume, use `.dataVolume.name` in place of `.persistentVolumeClaim.claimName`.

## Step 3: Take a snapshot of the running VM

A `VirtualMachineSnapshot` snapshots all disks of the VM at the same point in time. OpenShift freezes the guest for that restore point. You can also use the VM Snapshots tab in the console.

```bash
cat <<EOF | oc apply -n ${NS} -f -
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: ${VM}-snap1
spec:
  failureDeadline: 1h
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: ${VM}
EOF

oc wait -n ${NS} vmsnapshot/${VM}-snap1 --for=jsonpath='{.status.phase}'=Succeeded --timeout=300s
```

**Expected:** `virtualmachinesnapshot.snapshot.kubevirt.io/my-vm-snap1 condition met`. It takes 3 seconds for a 20 GiB disk. The VM keeps running.

Look at the disk now:

```bash
oc get subvolume ${PV} -o jsonpath='{.status.diskChain}{"\n"}'
```

**Expected:** a list with two files, for example `["snap-6d00c53ed10caf34.qcow2","disk.img"]`. The newest file is first. The VM now writes to `snap-6d00c53ed10caf34.qcow2`. `disk.img` is the snapshot and is read-only. Nothing was copied.

To see how each disk snapshot was made, find the `Snapshot` resource of the first disk:

```bash
VSC=$(oc get vmsnapshot -n ${NS} ${VM}-snap1 -o jsonpath='{.status.virtualMachineSnapshotContentName}')
VS=$(oc get vmsnapshotcontent -n ${NS} ${VSC} -o json | jq -r '.spec.volumeBackups[0].volumeSnapshotName')
CONTENT=$(oc get volumesnapshot -n ${NS} ${VS} -o jsonpath='{.status.boundVolumeSnapshotContentName}')
HANDLE=$(oc get volumesnapshotcontent ${CONTENT} -o jsonpath='{.status.snapshotHandle}')
oc get snapshots.storage.ibmcloud.io ${HANDLE##*/} -o jsonpath='{.metadata.annotations.storage\.ibmcloud\.io/snapshot-method}{"\n"}'
```

**Expected:** `instant`. If it says `vm` or `file`, the snapshot was a copy. Read `status.methodReason` of the `Snapshot`. The usual reason is that the Sidecar gate is off.

## Step 4: Take a second snapshot

Make a change in the guest first, so the snapshots differ. Then snapshot again.

```bash
virtctl ssh -n ${NS} cloud-user@vmi/${VM} -c 'echo two | sudo tee /var/tmp/marker-two && sync'

cat <<EOF | oc apply -n ${NS} -f -
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineSnapshot
metadata:
  name: ${VM}-snap2
spec:
  failureDeadline: 1h
  source:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: ${VM}
EOF

oc wait -n ${NS} vmsnapshot/${VM}-snap2 --for=jsonpath='{.status.phase}'=Succeeded --timeout=300s
oc get subvolume ${PV} -o jsonpath='{.status.diskChain}{"\n"}'
```

Change the user name in `virtctl ssh` to the user of your guest image. `virtctl ssh` needs an SSH key in the guest. If it does not find your key, add `-i <key>`. If you have many keys in your SSH agent, the login fails with `Too many authentication failures`; add `-t "-o IdentitiesOnly=yes"` as well. A VM that has only a password (like the one in Part 1) cannot use it: log in on the console and make the file there.

**Expected:** a chain of three files, for example `["snap-50edf7f051e750e9.qcow2","snap-6d00c53ed10caf34.qcow2","disk.img"]`. A disk may have at most 16 snapshots.

## Step 5: Delete the first snapshot while the VM runs

A file in the chain cannot just be deleted, because newer files depend on it. The driver merges the next newer file into it, and QEMU does this while the VM runs.

```bash
oc delete vmsnapshot -n ${NS} ${VM}-snap1
oc get subvolume ${PV} -o jsonpath='{.status.diskChain}{" "}{.status.chainOperation}{"\n"}'
```

While the merge runs, `status.chainOperation` names it (`chain-live-rm-snapshot-<id>`). No other snapshot or merge of the disk starts then. A merge takes about as long as copying the changed parts, not the whole disk. Repeat the command until `chainOperation` is empty.

**Expected:** first the chain with the operation, then the chain with two files and no operation. The merge of a nearly empty disk takes under a minute.

```
["snap-50edf7f051e750e9.qcow2","snap-6d00c53ed10caf34.qcow2","disk.img"] chain-live-rm-snapshot-fb58fadd-dac8-4b4c-b328-1653813b6f9b
["snap-50edf7f051e750e9.qcow2","disk.img"]
```

The VM was never stopped.

## Step 6: Restore a snapshot to a new VM

OpenShift restores a snapshot by making new PVCs. The driver writes each with one sparse copy of the snapshot (`qemu-img convert`). The restore is a copy, so it takes time in proportion to the data.

```bash
cat <<EOF | oc apply -n ${NS} -f -
apiVersion: snapshot.kubevirt.io/v1beta1
kind: VirtualMachineRestore
metadata:
  name: ${VM}-restore
spec:
  target:
    apiGroup: kubevirt.io
    kind: VirtualMachine
    name: ${VM}-copy
  virtualMachineSnapshotName: ${VM}-snap2
EOF

oc wait -n ${NS} vmrestore/${VM}-restore --for=jsonpath='{.status.complete}'=true --timeout=3600s
```

If your VM has a network interface with a fixed MAC address, add these two lines under `spec` of the restore, so the copy does not clash with the original. Do not add them for a VM with no fixed MAC address: the restore then stops with `remove operation does not apply: doc is missing path`.

```yaml
  patches:
    - '{"op":"remove","path":"/spec/template/spec/domain/devices/interfaces/0/macAddress"}'
```

**Expected:** `virtualmachinerestore.snapshot.kubevirt.io/my-vm-restore condition met` after 2.5 minutes for a 20 GiB disk (5.5 minutes for a 32 GiB disk). The copy keeps the `runStrategy` of the original, so it starts by itself. If it is `Halted`, run `virtctl start ${VM}-copy -n ${NS}`. The new VM has the file `/var/tmp/marker-two`.

A snapshot of a VM disk cannot be cloned. Restore the snapshot instead.

## Step 7: Remove all snapshots (flatten)

To go back to plain disks, delete all snapshots of the VM. The `flatten` command does it and waits until every disk is one `disk.img` again.

```bash
kubectl pool-snapshots flatten ${VM} -n ${NS}
```

**Expected:** the command lists the snapshots and asks you to type the VM name. Then it deletes them and ends with the lines in this example. Use `--yes` to skip the question.

```
VM vms/my-vm: disks with instant snapshots: rootdisk
These snapshots will be deleted. Their data is merged into the disks and cannot be restored:
  VirtualMachineSnapshot my-vm-snap2
Type the VM name (my-vm) to go on: Deleted. Waiting for the merges...
Done: every disk of vms/my-vm is a plain disk.img.
```

The command is built with `make build-pool-snapshots` (the file is `bin/kubectl-pool_snapshots`; put it on your `PATH`).

A VM with snapshots does not start while the Sidecar gate is off. Flatten first, then remove the `Sidecar` entry from the `kubevirt.kubevirt.io/jsonpatch` annotation, or run `hack/sidecar-gate.sh off`.

## Clean up

```bash
oc delete vm -n ${NS} ${VM}-copy --ignore-not-found
oc delete vmrestore -n ${NS} ${VM}-restore --ignore-not-found
oc delete vmsnapshot -n ${NS} ${VM}-snap1 ${VM}-snap2 --ignore-not-found
```

The disk that the restore made goes with the copy VM, so there is nothing more to delete.

## Things to know

- Backups and replication of a disk with instant snapshots make a full copy after each snapshot. A stopped VM's disk with snapshots is not copied until the VM runs or the disk is flattened.
- A VM with snapshots gets a small extra container (the VM hook) when it starts. The driver adds it by itself. The hook needs the Sidecar gate.
- Hot-plugged disks are not supported.

## Next steps

To remove what this tutorial made, follow [Clean up](#clean-up).

- [Part 12: Replicating running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md)
- [Part 10: Backup and restore](TUTORIAL-10-BACKUP-AND-RESTORE.md)
