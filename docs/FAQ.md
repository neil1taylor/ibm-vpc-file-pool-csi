# Find answers about the IBM VPC File Pool CSI driver

Answers to common questions about the IBM VPC File Pool CSI driver: how it differs from the stock driver, sizing, VMs, performance, backups and errors.

![Diagram: workload pods and VMs mount PVCs. The CSI Controller and Pool Manager serve each PVC as one folder from a FileSharePool, which holds VPC file shares and adds more when it fills.](images/faq-driver.drawio.svg)

[Download the diagram](images/faq-driver.drawio.svg) to open and edit it in draw.io.

The diagram shows how a claim becomes a folder on a shared file share. The answers use these words. For the project's other words, such as restore point and snapshot pool, see [CONTEXT.md](CONTEXT.md).

## Terms used in this page

- **Pool** (`FileSharePool`): a group of VPC file shares that the driver manages. Each volume is a folder on one share.
- **Share**: an IBM Cloud VPC file share.
- **PVC**: a PersistentVolumeClaim, a request for a volume.
- **CDI**: the Containerized Data Importer, the KubeVirt component that imports and copies VM disk images.

---

## General

### How is this different from the stock IBM VPC File CSI driver?

The stock driver creates one VPC file share per PVC (1:1 mapping). This driver pools many PVCs as subdirectories within a small number of large shares. PVC creation drops from 30-90 seconds to under 1 second, you use a fraction of your 300-share quota, and small PVCs don't each waste a 10 GB minimum allocation. See [FEATURES.md — Comparison Table](FEATURES.md#comparison-table) for a full feature-by-feature comparison.

### Can I run both drivers at the same time?

Yes. The pool driver uses provisioner name `vpc-file-pool.csi.ibm.io` while the stock driver uses `vpc.file.csi.ibm.io`. They run independently with separate StorageClasses. Use the stock driver for workloads needing dedicated IOPS isolation (e.g., databases), and the pool driver for everything else. See [USER-GUIDE.md — Coexistence](USER-GUIDE.md#coexistence-with-the-stock-ibm-csi-driver).

### Does this work on OpenShift (ROKS or ROVS)?

Yes, fully supported. The driver supports ROKS 4.14 through 4.17. The node agent requires the `privileged` SCC (standard for CSI drivers), and the Helm chart includes the necessary configuration. See [USER-GUIDE.md — Compatibility Matrix](USER-GUIDE.md#compatibility-matrix).

### Does this work on IBM Cloud Satellite?

No. The driver requires IBM Cloud VPC infrastructure (it calls the VPC file share API directly). For Satellite locations, consider the community `csi-driver-nfs` with your own NFS server. See [KNOWN-LIMITATIONS.md — IBM Cloud Satellite](KNOWN-LIMITATIONS.md#ibm-cloud-satellite).

---

## Storage & Capacity

### How many PVCs can fit on a single share?

There is no hard limit in the driver. The practical limit depends on share capacity and the NFS server's metadata handling. In testing, hundreds of PVCs per share work well. Target 50-200 PVCs per share for general workloads. See [CAPACITY-PLANNING.md](CAPACITY-PLANNING.md) for sizing guidance.

### Is per-PVC quota enforced?

Quotas are advisory (soft enforcement). The driver tracks requested vs. actual usage and exposes it via Prometheus metrics, but NFS does not support per-directory hard quotas. Monitor usage via `NodeGetVolumeStats` or Prometheus alerts. See [KNOWN-LIMITATIONS.md — Quota Enforcement](KNOWN-LIMITATIONS.md#quota-enforcement).

### What happens when a pool is full?

New PVC requests fail with "pool has no available capacity." Options: increase `maxShares`, increase `shareSizeGB`, or delete unused PVCs. If `autoExpand` is enabled and `maxShares` is not reached, the pool creates new shares automatically. See [TROUBLESHOOTING.md — Pool Full](TROUBLESHOOTING.md#why-is-my-pvc-pending-with-pool-has-no-available-capacity).

### Can I shrink a PVC?

No. Kubernetes does not support PVC shrinking (this is a platform-wide constraint, not specific to this driver). You can only expand PVCs.

### What happens to data when I delete a PVC?

It depends on the StorageClass reclaim policy: `Delete` removes the subdirectory and data, and `Retain` keeps the PersistentVolume, the SubVolume and the data for manual clean-up. There is no archive mode. See [USER-GUIDE.md — Deleting a PVC](USER-GUIDE.md#deleting-a-pvc).

---

## Performance

### Is NFS slower than block storage?

For sequential I/O, NFS throughput is comparable to block storage (100-500 MB/s depending on share IOPS profile). Random I/O latency is slightly higher (1-5 ms vs <1 ms for block). NFS is well-suited for most workloads except latency-sensitive databases requiring sub-millisecond I/O. See [PERFORMANCE-TUNING.md — Expected Performance Ranges](PERFORMANCE-TUNING.md#expected-performance-ranges).

### Do PVCs on the same share compete for IOPS?

Yes. All PVCs share the share's total IOPS budget with no per-PVC isolation. One PVC doing heavy I/O can affect others on the same share. Mitigations: use tiered pools for IOPS-sensitive workloads, use `spread` strategy to distribute load, or use the stock IBM CSI driver for workloads needing dedicated IOPS. See [PERFORMANCE-TUNING.md — Noisy Neighbor Risk](PERFORMANCE-TUNING.md#noisy-neighbor-risk).

### How do I benchmark storage performance?

Deploy an `fio` pod with a PVC from the pool and run sequential and random I/O tests. See [PERFORMANCE-TUNING.md — Benchmarking](PERFORMANCE-TUNING.md#benchmarking) for ready-to-use fio pod YAML and interpretation guidance.

---

## KubeVirt

### How do I set up VMs with pool storage?

Configure the pool with `defaultUID: 107`, `defaultGID: 107`, and `defaultPermissions: "0777"`. Import cloud images with a CDI DataVolume (registry source) on the pool StorageClass, or create PVCs directly, write raw images to them, and reference the PVCs in the VM spec using `persistentVolumeClaim`. See [KNOWN-LIMITATIONS.md — CDI Compatibility](KNOWN-LIMITATIONS.md#cdi-containerized-data-importer-compatibility) for the full workflow.

### My VM shows "No bootable device" — what's wrong?

The boot disk is in qcow2 format instead of raw. KubeVirt requires raw format for filesystem-mode PVCs. Convert with `qemu-img convert -f qcow2 -O raw`. See [TROUBLESHOOTING.md — No bootable device](TROUBLESHOOTING.md#why-does-my-vm-show-no-bootable-device).

### Why doesn't CDI work with this driver?

It does. CDI registry import onto a pool StorageClass works, and the pool's golden image syncer (a Hidden feature) uses it. A CDI host-assisted clone onto the pool from other storage (such as Ceph) ran out of memory in CDI's upload pod. See [KNOWN-LIMITATIONS.md — CDI Compatibility](KNOWN-LIMITATIONS.md#cdi-containerized-data-importer-compatibility).

---

## Security

### Can one PVC access another PVC's data on the same share?

Under normal operation, no. Each PVC is bind-mounted at its own subdirectory, and the kernel enforces bind-mount boundaries. However, a privileged pod with host filesystem access could theoretically access the staging mount. Use `PodSecurityAdmission` or `SecurityContextConstraints` to prevent privileged pods in tenant namespaces, and use separate pools for different trust levels. See [TROUBLESHOOTING.md — Cross-PVC data visibility](TROUBLESHOOTING.md#can-a-pod-read-data-from-other-pvcs-on-the-same-share).

### Is NFS traffic encrypted?

No. The driver mounts every share with `sec=sys` and does not set up IPsec, TLS or Kerberos, so NFS traffic is not encrypted in transit. IBM documents IPsec for zonal shares and TLS for regional shares, both set up on the compute host with its Mount Helper utility ([IBM, Encryption in transit](https://cloud.ibm.com/docs/vpc?topic=vpc-file-storage-vpc-eit)). Data at rest is encrypted with provider-managed or customer-managed keys. See [KNOWN-LIMITATIONS.md — NFS Encryption in Transit](KNOWN-LIMITATIONS.md#nfs-encryption-in-transit) and [SECURITY.md](SECURITY.md).

---

## Data Protection

### How fast are snapshots?

A snapshot of a plain volume is a full directory copy (`cp -a`). Speed is proportional to data size: ~1 GB takes 5-15 seconds, ~100 GB takes 5-15 minutes. A snapshot of a VM disk is a QEMU copy, or an instant snapshot (nothing is copied) where the KubeVirt `Sidecar` feature gate is on. A snapshot uses share capacity: a copy uses as much as the source data. A snapshot stays on the same share as its volume, so it does not protect you from losing the share. See [BACKUP-RECOVERY.md](BACKUP-RECOVERY.md) for scheduling and retention strategies.

### What's the best backup strategy?

It depends on your workload. For application data, use scheduled snapshots + cross-region replication. For databases, use application-level backup (pg_dump, etc.) with pool snapshots as a secondary layer. For VMs, use a snapshot of the running VM (all its disks show one restore point) or a `BackupPolicy`. You do not need to stop the VM. See [BACKUP-RECOVERY.md — Strategy Recommendations](BACKUP-RECOVERY.md#backup-strategy-by-workload-type).

---

## Troubleshooting

### My PVC is stuck in Pending

Check the PVC events (`kubectl describe pvc <name>`) for the specific error message: "pool not found" (StorageClass misconfigured), "no available capacity" (pool full), or "expanding, retry shortly" (normal — wait 2-3 minutes). See [TROUBLESHOOTING.md — PVC Issues](TROUBLESHOOTING.md#problems-with-pvcs) for all cases.

### I'm getting "permission denied" errors

UID/GID mismatch between the pod's `securityContext` and the StorageClass's `uid`/`gid` parameters. Set `runAsUser`/`runAsGroup` to match, or use `fsGroup`. See [TROUBLESHOOTING.md — Permission denied](TROUBLESHOOTING.md#why-does-my-pod-get-permission-denied-when-it-writes-to-the-volume).

### How do I upgrade the driver?

Follow the [UPGRADE-GUIDE.md](UPGRADE-GUIDE.md) — it covers pre-flight checks, version-specific notes for every release, CRD upgrades, and rollback procedures.

---

## Next steps

Continue with these pages.

- [USER-GUIDE.md](USER-GUIDE.md) — Comprehensive end-user guide
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — Full troubleshooting runbook
- [FEATURES.md](FEATURES.md) — Complete feature catalog
- [KNOWN-LIMITATIONS.md](KNOWN-LIMITATIONS.md) — Platform constraints and workarounds
