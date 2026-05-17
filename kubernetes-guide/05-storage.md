# Part 5: Storage

---

## 5.1 Storage Model

```
StorageClass → PersistentVolume (PV) → PersistentVolumeClaim (PVC) → Pod
(provisioner)   (actual storage)       (request for storage)          (mount)
```

### PersistentVolume and PersistentVolumeClaim

```yaml
# StorageClass (defines HOW storage is provisioned)
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "5000"
  throughput: "250"
reclaimPolicy: Delete       # Delete | Retain
volumeBindingMode: WaitForFirstConsumer  # Bind when pod is scheduled
allowVolumeExpansion: true

---
# PVC (request for storage)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes:
    - ReadWriteOnce          # RWO: single node read-write
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 100Gi

---
# Pod using PVC
apiVersion: v1
kind: Pod
metadata:
  name: db
spec:
  containers:
    - name: postgres
      image: postgres:16
      volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: db-data
```

### Access Modes

| Mode | Abbreviation | Description |
|------|-------------|-------------|
| ReadWriteOnce | RWO | Single node read-write |
| ReadOnlyMany | ROX | Multiple nodes read-only |
| ReadWriteMany | RWX | Multiple nodes read-write |
| ReadWriteOncePod | RWOP | Single pod read-write (K8s 1.27+) |

### Reclaim Policies

| Policy | Behavior |
|--------|----------|
| **Delete** | PV and underlying storage are deleted when PVC is deleted |
| **Retain** | PV and storage are kept; manual cleanup required |

---

## 5.2 Volume Types

| Type | Use Case | Persistent? |
|------|----------|------------|
| `emptyDir` | Scratch space, shared between containers in a pod | No (pod lifetime) |
| `hostPath` | Access host filesystem (monitoring, logging agents) | Yes (node-specific) |
| `configMap` | Mount ConfigMap as files | No |
| `secret` | Mount Secrets as files | No |
| `projected` | Combine multiple volume sources into one mount | No |
| `persistentVolumeClaim` | Persistent block/file storage | Yes |
| `csi` | Any CSI-compatible storage | Yes |

```yaml
# emptyDir — shared scratch space
volumes:
  - name: cache
    emptyDir:
      sizeLimit: 1Gi
  - name: ramdisk
    emptyDir:
      medium: Memory      # tmpfs — RAM-backed

# projected — combine multiple sources
volumes:
  - name: config
    projected:
      sources:
        - configMap:
            name: app-config
        - secret:
            name: app-secrets
        - downwardAPI:
            items:
              - path: "labels"
                fieldRef:
                  fieldPath: metadata.labels
```

---

## 5.3 CSI Drivers

| Provider | CSI Driver | Storage Type |
|----------|-----------|-------------|
| AWS EBS | `ebs.csi.aws.com` | Block |
| AWS EFS | `efs.csi.aws.com` | File (NFS) |
| GCP PD | `pd.csi.storage.gke.io` | Block |
| Azure Disk | `disk.csi.azure.com` | Block |
| Azure Files | `file.csi.azure.com` | File (SMB/NFS) |
| Ceph (Rook) | `rook-ceph.rbd.csi.ceph.com` | Block/File |
| Longhorn | `driver.longhorn.io` | Block (distributed) |
| NFS | `nfs.csi.k8s.io` | File |

---

## 5.4 Backup Strategies

| Tool | Description |
|------|-------------|
| **Velero** | Backup/restore K8s resources + PV snapshots. CSI snapshot support. |
| **Kasten K10** | Enterprise backup by Veeam. Application-aware. |
| **Stash** | Backup using restic. Supports PVC, databases. |
| **VolumeSnapshots** | Native K8s API for CSI driver snapshots |

```yaml
# VolumeSnapshot (native K8s)
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: db-snapshot
spec:
  volumeSnapshotClassName: csi-aws-snapclass
  source:
    persistentVolumeClaimName: db-data
```

---

*Next: [Part 6 — Configuration and Secrets](06-configuration-and-secrets.md)*
