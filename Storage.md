# Storage

## Proxmox Storage Pools

| Pool | Type | Used by | Notes |
|---|---|---|---|
| `data` | LVM-thin (`pve` VG) | All LXCs | ~58 GB |
| `ssd-1` | LVM-thin | Talos VM disks | Intel 2500 Pro SSD; ~219 GB |
| `ssd-2` | LVM-thin (not yet provisioned) | Future backups / redundancy | Intel 2500 Pro SSD; LVM VG must be created before adding as Proxmox storage |
| `old-hdd` | Directory | — | Filesystem mount only; not a Proxmox storage pool |
| photos drive | Not a Proxmox storage pool | Immich photo library | WD1003FZEX 1TB HDD, passed through whole-disk (`scsi1`) to `talos-worker-1` — see [Immich](App-Immich) |

## Kubernetes Storage

The default StorageClass in the cluster is `local-path`, provided by
[local-path-provisioner](App-Local-Path-Provisioner). PVCs are provisioned
from a path on whichever worker node the consuming pod lands on, backed by
`ssd-1`.

A second StorageClass, `local-photos`, exists solely for the Immich photo
library — a single, hand-created `local` PV with `nodeAffinity` pinning it
to `talos-2q4-izc` and the photos drive above, not a dynamically-provisioned
class. See [Immich](App-Immich) for why (one physically single-host disk,
one claim — a second `local-path-provisioner` instance would have been
overkill).

| StorageClass | Provisioner | Default |
|---|---|---|
| `local-path` | `rancher.io/local-path` | Yes |
| `local-photos` | `kubernetes.io/no-provisioner` (static) | No |
