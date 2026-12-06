# Use hooks and snapshot alternatives with File Pool CSI

Group snapshots are not active in the File Pool CSI driver. Take VM or volume snapshots instead, and run exec or http hooks around replication syncs.

> **Tutorial Series:** [Index](TUTORIAL.md) | [Part 1: Pool Creation](TUTORIAL-01-POOL-CREATION.md) | [Part 2: Snapshots & Clones](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md) | **Part 3 of 17** | [Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md) | [Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md) | [Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) | [Part 7: Monitoring](TUTORIAL-07-MONITORING.md) | [Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md) | [Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md) | [Part 10: Backup & Restore](TUTORIAL-10-BACKUP-AND-RESTORE.md) | [Part 11: Instant VM Snapshots](TUTORIAL-11-INSTANT-VM-SNAPSHOTS.md) | [Part 12: Replicating Running VMs](TUTORIAL-12-REPLICATING-RUNNING-VMS.md) | [Part 13: Failover of Running VMs](TUTORIAL-13-FAILOVER-OF-RUNNING-VMS.md) | [Part 14: Console Restore](TUTORIAL-14-CONSOLE-RESTORE.md) | [Part 15: VM from the Catalog](TUTORIAL-15-VM-FROM-THE-CATALOG.md) | [Part 16: Console Backups, Clones & Receiver](TUTORIAL-16-CONSOLE-BACKUPS-CLONES-RECEIVER.md) | [Part 17: Restore Files from a Backup](TUTORIAL-17-RESTORE-FILES-FROM-A-BACKUP.md)

The examples run on a ROKS cluster in eu-de with OpenShift Virtualization turned on.

![The pre-sync hook freezes the application pod, the sync runs, and the post-sync hook thaws the pod](images/tutorial-03-sync-hooks.drawio.svg)

By the end of this part you will know:

- Why a `VolumeGroupSnapshot` does nothing, and which feature to use for each case.
- Which hook types the driver runs and where.
- How to freeze and thaw an application around a replication sync.

## Terms used in this part

- **VolumeGroupSnapshot**: the Kubernetes API object that asks for one snapshot of several PVCs at the same moment.
- **Hook**: a command or web request that the driver runs before or after an operation.
- **ReplicationPolicy**: the custom resource that copies pool volumes to a destination on a schedule.
- **Freeze and thaw**: pause an application's writes so a copy is consistent, then let writes continue.

## Group snapshots are not active

The driver does not act on a `VolumeGroupSnapshot` record. Nothing watches it, its hooks never run, and the CSI group snapshot service is not registered. Kubernetes' own group snapshot API cannot reach the driver. The console does not show group snapshots.

Because of this, this part has no hands-on steps for group snapshots. What remains is what you can use today.

---

## Alternatives to group snapshots

| You want | Use |
|----------|-----|
| One snapshot of one volume | A `VolumeSnapshot`. See [Part 2](TUTORIAL-02-SNAPSHOTS-AND-CLONES.md). |
| One restore point for all disks of a running VM | An OpenShift VM snapshot. It freezes the guest first, and the driver copies all pool disks of the VM at one point in time. See [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md#snapshots-and-clones). |
| Instant VM disk snapshots | The KubeVirt `Sidecar` feature gate. See [VM-INSTANT-SNAPSHOTS.md](VM-INSTANT-SNAPSHOTS.md). |
| Several plain volumes at one point in time | Stop or freeze the application, then snapshot each volume. A snapshot of a volume that is being written is not one point in time. |

A snapshot of a running VM does not need group snapshots. KubeVirt does not use them. The design notes are in [VOLUME-GROUP-SNAPSHOTS.md](VOLUME-GROUP-SNAPSHOTS.md) and [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md#volume-group-snapshots).

---

## Hooks

A hook is a command or a web request that the driver runs before or after an operation. Use a hook to freeze an application before a copy and thaw it afterwards.

Hooks work today on a `ReplicationPolicy`, in `spec.preSyncHooks` and `spec.postSyncHooks`. They run before and after each replication sync. [Part 6, Step 7](TUTORIAL-06-REPLICATION-AND-FAILOVER.md) has a working example.

### Hook types

| Type | Use Case | Configuration |
|------|----------|---------------|
| `exec` | Run a command in an application pod (freeze, thaw, flush buffers) | `podSelector`, `namespace`, `container` (optional), `command` |
| `http` | Call an HTTP endpoint (backup coordinator, monitoring) | `url` (must start with `http://` or `https://`), `method` (`GET`, `POST` or `PUT`; default `POST`), `headers` |

Every hook also has a `name`, a `timeoutSeconds` (default 30, minimum 1) and an `onError` value.

### Example: freeze and thaw with exec hooks

```yaml
spec:
  preSyncHooks:
    - name: freeze-app
      type: exec
      exec:
        podSelector:
          app: myapp
        namespace: my-namespace
        command: ["sh", "-c", "touch /data/frozen"]
      timeoutSeconds: 30
      onError: Abort
  postSyncHooks:
    - name: thaw-app
      type: exec
      exec:
        podSelector:
          app: myapp
        namespace: my-namespace
        command: ["sh", "-c", "rm -f /data/frozen"]
      timeoutSeconds: 30
      onError: Continue
```

The hook runs in the first pod that matches `podSelector`. The diagram at the top of this page shows the order: freeze, sync, thaw.

### Hook error handling

| `onError` | Behavior |
|-----------|----------|
| `Abort` (default) | A failed hook (timeout, non-2xx response, connection refused) stops the operation. Use it for a freeze that must work. |
| `Continue` | A failed hook is recorded and the operation goes on. Use it for notifications. |

---

## Next steps

The remaining parts of the series are independent of each other:

- **[Part 4: Pool Configuration](TUTORIAL-04-POOL-CONFIGURATION.md)** -- Multi-tier pools, allocation strategies, auto-expansion, and share draining
- **[Part 5: Golden Images](TUTORIAL-05-GOLDEN-IMAGES.md)** -- Optional golden image provisioning for KubeVirt (not shown in the console)
- **[Part 6: Replication & Failover](TUTORIAL-06-REPLICATION-AND-FAILOVER.md)** -- Cross-region DR with direct NFS and driver-to-driver modes
- **[Part 7: Monitoring](TUTORIAL-07-MONITORING.md)** -- Prometheus metrics, alerts, and Grafana dashboards
- **[Part 8: Migration & Console](TUTORIAL-08-MIGRATION-AND-CONSOLE.md)** -- PVC migration tool and OpenShift console plugin
- **[Part 9: COS Bucket for Backups](TUTORIAL-09-COS-BACKUP-BUCKET.md)** -- Locked COS bucket, a restricted key, and a CBR rule
- The [tutorial index](TUTORIAL.md) lists Parts 10 to 17.
