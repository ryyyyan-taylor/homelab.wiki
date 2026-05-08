# Storage

## Proxmox Storage Pools

| Pool | VG | Total | Used by |
|---|---|---|---|
| `data` | `pve` | ~58 GB | All LXC containers |
| `hdd` | `hdd` | ~980 GB | Talos VMs |
| `old-hdd` | — | — | Filesystem mount only; not a Proxmox storage pool |

## Kubernetes Storage

The default StorageClass in the cluster is `local-path` provided by [local-path-provisioner](App-Local-Path-Provisioner). PVCs are provisioned from `/opt/local-path-provisioner` on each node, backed by the `hdd` pool on the worker VMs.

| StorageClass | Provisioner | Default |
|---|---|---|
| `local-path` | rancher/local-path-provisioner | Yes |
