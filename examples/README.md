# Apply File Pool CSI example manifests with kubectl

Apply ready-made File Pool CSI manifests for pools, StorageClasses, PVCs and pods with kubectl apply -f. The basic example runs end to end.

![Diagram: the basic example creates a FileSharePool named general-purpose, which creates a VPC file share in us-south-1, then a StorageClass general-purpose that names the pool, a PVC my-app-data that uses the class, and a pod my-app-pod that mounts the PVC.](../docs/images/examples-basic.drawio.svg)

[Download the diagram](../docs/images/examples-basic.drawio.svg) to open and edit it in draw.io.

Bold labels are created by the basic example, numbered in the order of the files. Grey labels are created by the pool.

## Terms used in this page

- **FileSharePool**: the driver's resource that owns a set of VPC file shares and allocates volumes from them.
- **StorageClass**: the Kubernetes object that tells the driver which pool serves a PVC.
- **PVC**: PersistentVolumeClaim, a pod's request for storage.
- **ReadWriteMany (RWX)**: an access mode that lets several pods on different nodes mount the same volume.
- **WaitForFirstConsumer**: a StorageClass setting that creates the volume only when a pod that uses it is scheduled, so the volume lands in the pod's zone.

## Prerequisites

Before you use these examples, check that:
1. The CSI driver is installed ([INSTALL.md](../docs/INSTALL.md))
2. At least one `FileSharePool` is `Ready` (the `basic/` example creates one)
3. A StorageClass exists for the pool (the `basic/` example creates one)

## Examples

Each directory under `examples/` holds one deployment pattern:

| Directory | Description |
|-----------|-------------|
| [basic/](basic/) | Minimal setup: pool, StorageClass, PVC, and pod |
| [multi-zone/](multi-zone/) | Pools across availability zones with WaitForFirstConsumer |
| [statefulset/](statefulset/) | StatefulSet with volumeClaimTemplates |
| [shared-rwx/](shared-rwx/) | ReadWriteMany PVC shared across deployment replicas |
| [tiered/](tiered/) | Performance tiers: standard and high-IOPS pools |
| [custom-permissions/](custom-permissions/) | Restricted UID/GID/permissions via StorageClass |
| [retain/](retain/) | Keep data after PVC deletion (`reclaimPolicy: Retain`) |
| [kubevirt-golden-image/](kubevirt-golden-image/) | Pool with the golden image syncer on, and a script that creates a VM from a template |

## Quick Start

```bash
# 1. Create the pool and StorageClass
kubectl apply -f examples/basic/pool.yaml
kubectl apply -f examples/basic/storageclass.yaml

# 2. Wait for the pool to be Ready (30-90 seconds for initial share creation)
kubectl get filesharepools -w

# 3. Create a PVC and pod
kubectl apply -f examples/basic/pvc.yaml
kubectl apply -f examples/basic/pod.yaml

# 4. Verify
kubectl get pvc my-app-data          # STATUS is Bound
kubectl logs my-app-pod              # prints "Hello from pool CSI"
```

## Cleanup

```bash
# Delete examples in reverse order
kubectl delete -f examples/basic/pod.yaml
kubectl delete -f examples/basic/pvc.yaml
kubectl delete -f examples/basic/storageclass.yaml
kubectl delete -f examples/basic/pool.yaml
```

## Notes

- Replace `us-south-1` / `us-south-2` zones with your actual VPC zones
- Replace `your-resource-group-id` with your IBM Cloud resource group ID
- Pool creation triggers a VPC file share creation (30-90 seconds)
- PVC binding is near-instant once the pool is Ready

## Next steps

- [Part 1: Pool creation](../docs/TUTORIAL-01-POOL-CREATION.md) uses a pool, PVCs and a VM step by step.
- [USER-GUIDE.md](../docs/USER-GUIDE.md) shows day-to-day use.
