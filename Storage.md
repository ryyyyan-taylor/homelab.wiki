# Storage

## Proxmox Storage Pools

| Pool | Type | Used by | Notes |
|---|---|---|---|
| `data` | LVM-thin (`pve` VG) | All LXCs | ~58 GB |
| `ssd-1` | LVM-thin | Talos VM disks | Intel 2500 Pro SSD; ~219 GB |
| `ssd-2` | LVM-thin (not yet provisioned) | Future backups / redundancy | Intel 2500 Pro SSD; LVM VG must be created before adding as Proxmox storage |
| `old-hdd` | Directory | — | Filesystem mount only; not a Proxmox storage pool |
| photos drive (decommissioned) | Not a Proxmox storage pool | Formerly Immich photo library | WD1003FZEX 1TB HDD. Detached from `talos-worker-1` (`scsi1`) 2026-09-09 after Immich was decommissioned — see [Immich](App-Immich). XFS partition left intact, free for reassignment. |

## Kubernetes Storage

The default StorageClass in the cluster is `local-path`, provided by
[local-path-provisioner](App-Local-Path-Provisioner). PVCs are provisioned
from a path on whichever worker node the consuming pod lands on, backed by
`ssd-1`.

| StorageClass | Provisioner | Default |
|---|---|---|
| `local-path` | `rancher.io/local-path` | Yes |

A second StorageClass, `local-photos`, existed solely for the Immich photo
library (a single, hand-created `local` PV pinned to `talos-2q4-izc`) — see
[Immich](App-Immich). Removed along with Immich's decommissioning, 2026-09-09.
