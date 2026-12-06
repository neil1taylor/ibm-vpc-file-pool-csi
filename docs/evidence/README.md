# Evidence for README.md (the site landing page)

Sources: the README text before this rewrite (git history of `README.md`), `docs/CONTEXT.md`, `docs/FEATURES.md`, `CONTRIBUTING.md`, `mkdocs.yml`.

Statements kept and their source:
- Why pooling (300 shares, 30-90 seconds, 10 GB minimum): the earlier README text; the same figures are in `docs/FEATURES.md` Overview and `docs/USER-GUIDE.md` How It Works.
- The status table: the earlier README table. Only "(issue #196)" was removed from the Move-volumes row.
- The components table: the earlier README table, unchanged.
- The custom resources list: the earlier README list, unchanged.
- Kubernetes 1.28 or later, `kubectl`, `helm` 3: the earlier README Prerequisites. `docs/INSTALL.md` Cluster Requirements gives the same 1.28+.
- Diagram `images/readme-architecture.drawio.svg` was already on the page and is kept. Its labels match the Components table.

Removed from the page and where it went:
- "Test Coverage" table and "510+ tests, all passing with -race": test status; not on a landing page. The numbers are not re-run here and could not be verified.
- "Development" make targets: the same commands are in `CONTRIBUTING.md` (Makefile table).
- "Getting Started" install and pool YAML: replaced by a pointer to START-HERE.md and INSTALL.md, which have the run steps. The commands (`make deploy`, `make helm-install`) were not run in a recorded test; INSTALL.md uses `helm upgrade --install`.
- The Documentation tables: replaced by the numbered Reading order, built from the current H1 of each page.
- The Glossary: replaced by a short "Terms used in this page" and the link to `docs/CONTEXT.md`. The abbreviations section is already in CONTEXT.md ("Abbreviations and services"). The terms below are not in CONTEXT.md; they are kept here word for word for the CONTEXT.md owner to merge.

## Glossary terms not in CONTEXT.md (verbatim from the earlier README)

### IBM Cloud VPC

| Term | Definition |
|------|-----------|
| **dp2** | The only VPC file share profile. IOPS range from 100 to 96,000; if `spec.iops` is not set, each share gets 100 IOPS whatever its size |
| **IOPS** | I/O Operations Per Second; the performance budget for a share, shared by all PVCs on that share |
| **VPC Access Mode** | The older file share access control mode. Shares are exported under a shared FQDN and differ by their NFS export path. Existing shares still work. The driver no longer creates them |
| **Security Group Mode** | The file share access control mode the driver uses for every new share. A security group on the mount target's virtual network interface decides who can mount. By default it is the cluster's own security group |
| **root_squash** | NFS server mapping of root (UID 0) to nobody (UID 65534); always enabled on VPC file shares, cannot be disabled |
| **initial_owner** | VPC API parameter setting the UID/GID ownership of the share's root directory at creation time |
| **Transit Gateway** | IBM Cloud service connecting VPCs across regions over the private backbone; required for cross-region replication |

### NFS

| Term | Definition |
|------|-----------|
| **NFSv4.1** | Network File System protocol version 4.1; adds session trunking and directory delegation over v4.0. Required by VPC file shares. |
| **sec=sys** | NFS security flavor using standard Unix UID/GID credentials (AUTH_UNIX); required for `chown` to work on VPC shares |
| **sec=null** | NFS security flavor using anonymous authentication; VPC shares negotiate this by default, making all files UID 99 |
| **soft mount** | NFS mount option that returns I/O errors after a timeout; prevents pods from hanging when the NFS server is unreachable |
| **hard mount** | NFS mount option that retries I/O indefinitely until the server responds; can cause pods to hang permanently |
| **timeo** | NFS mount option: timeout per RPC attempt in deciseconds (default 600 = 60 seconds) |
| **retrans** | NFS mount option: number of RPC retransmissions before a soft mount returns an error (default 3) |
| **rsize / wsize** | NFS mount options controlling read/write buffer sizes in bytes (typically negotiated to 1 MB) |
| **close-to-open** | NFS consistency model: changes to a file become visible to other clients only after the writer calls `close()` and the reader calls `open()` |
| **bind-mount** | Linux mount operation that makes a directory accessible at a second mount point; used to expose individual subdirectories into pod paths |

### CSI (Container Storage Interface)

| Term | Definition |
|------|-----------|
| **Provisioner** | The CSI driver identifier in a StorageClass (e.g., `vpc-file-pool.csi.ibm.io`); determines which driver handles PVC requests |
| **Sidecars** | Standard Kubernetes CSI helper containers (csi-provisioner, csi-resizer, csi-snapshotter, liveness-probe, node-driver-registrar) that translate Kubernetes events into CSI gRPC calls |
| **NodeStageVolume** | CSI RPC that mounts the entire NFS share at the staging folder kubelet gives for the volume; called once per staged volume on a node |
| **NodePublishVolume** | CSI RPC that bind-mounts a SubVolume's subdirectory from the staging path into the pod's volume path |
| **VolumeContentSource** | Field in `CreateVolume` indicating the new volume should be populated from an existing snapshot or volume (clone) |
| **fsGroupPolicy** | CSI driver spec field controlling whether kubelet recursively `chown`s mounts to the pod's `fsGroup`; set to `None` to avoid failures with root_squash |
| **StorageClass** | Kubernetes resource that maps PVCs to a provisioner and its parameters (pool name, tier, UID/GID, mount options) |

### KubeVirt / OpenShift Virtualization

| Term | Definition |
|------|-----------|
| **CDI** | Containerized Data Importer — KubeVirt component that imports, clones, and uploads VM disk images into PVCs |
| **DataImportCron** | CDI resource that periodically imports OS images from a registry into golden image PVCs on a schedule |
| **DataSource** | CDI resource pointing to a bootable disk PVC; appears in the OpenShift Virtualization **InstanceTypes** catalog tab |
| **DataVolume** | CDI resource that combines PVC creation with data import/clone in a single object. The pool's golden image syncer makes one per golden image |
| **VolumePopulator** | Kubernetes mechanism CDI uses to populate PVCs |
| **StorageProfile** | CDI resource auto-created per StorageClass; defines access modes, volume mode, and clone strategy for CDI operations |
| **Template** | OpenShift resource defining a complete VM blueprint (CPU, memory, disks, network); appears in the **Templates** catalog tab |
| **InstanceType** | KubeVirt resource defining a CPU/RAM preset; paired with a DataSource (image) to create a VM from the InstanceTypes tab |
| **virt-handler** | KubeVirt DaemonSet component on each node that manages VM lifecycle; calls `chown(107, 107)` on filesystem-mode PVC mount directories |
| **virt-launcher** | KubeVirt pod that runs the QEMU process for a single VM |
| **QEMU** | Open-source machine emulator used by KubeVirt to run VMs; requires raw format disk images for filesystem-mode PVCs |
| **qcow2** | QEMU Copy-On-Write disk image format; cloud images are distributed as qcow2 but must be converted to raw for KubeVirt filesystem PVCs |

### Kubernetes

| Term | Definition |
|------|-----------|
| **Finalizer** | Kubernetes metadata that prevents a resource from being deleted until a controller removes it; used on pools to block deletion while SubVolumes exist |
| **Leader Election** | Pattern ensuring only one controller replica actively reconciles at a time; prevents concurrent pool state corruption |
| **OwnerReference** | Kubernetes metadata linking a child resource to its parent; enables automatic garbage collection (e.g., auto-created StorageClasses deleted with their pool) |
| **Admission Webhook** | Kubernetes extension that validates or mutates resources on create/update; the driver uses validating webhooks on all CRD types |
| **SCC** (SecurityContextConstraints) | OpenShift resource controlling pod security permissions; the node agent requires the `privileged` SCC (standard for CSI drivers) |


Facts not verified: Kubernetes 1.28+ for every cluster type; the figures 300 shares and 30-90 seconds are IBM VPC limits and timings quoted from the earlier text, with no cited URL.

## Readability pass, 6 December 2026
- Two rows said "In progress" for features that are built: file restore from a backup (Part 17 runs it) and recovery from a replication in the console (the Recovery page and the `Failover` resource, in CHANGELOG v0.16.0). Both are now "Included, Experimental, v0.16.0". Links to unpublished spec files removed.
