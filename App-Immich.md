# Immich (Photos) — Decommissioned 2026-09-09

Torn down due to lack of use; the dedicated 1TB drive backing its library
was detached and freed for other purposes. Left as a historical record of
how it was built — everything below (namespace, ArgoCD apps, Postgres,
secrets, IngressRoute) has been removed from the cluster, and the Talos
`UserVolumeConfig` + drive passthrough described in this page no longer
exist. See [Storage](Storage) for the drive's current (detached) state.

| | |
|---|---|
| Namespace | `photos` (deleted) |
| URL | `https://photos.lab.ryantaylor.tech` |
| Chart | `immich-charts` 0.12.0 (`https://immich-app.github.io/immich-charts`), app `v2.6.3` |
| Components | `immich-server`, `immich-machine-learning`, `immich-valkey` — separate Deployments, release name `immich` |
| Postgres | Self-managed StatefulSet (`immich-postgres`), not part of the chart — image `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0`, needed for CLIP search's vector extension. 10Gi on `local-path`. |
| Photo library storage | `immich-library` PVC → static `local` PV → `/var/mnt/photos` on the dedicated 1TB drive on `talos-worker-1` — see [Storage](Storage) and [Talos Cluster](Talos-Cluster) |
| ML model cache | `local-path` PVC, 10Gi — avoids re-downloading CLIP/facial-recognition models on every restart |
| Secrets | `photos-secrets` via KSOPS — `db-username`, `db-password` only. No JWT/app secret needed (auth is Immich's own first-run admin setup) |
| Resources | server `500m/1Gi` → `2/2Gi`; ML `500m/1Gi` → `2/3Gi`; postgres `250m/512Mi` → `1/1Gi`; valkey `25m/32Mi` → `250m/128Mi` — all provisional |

Self-hosted photo library — Phase A (backend) and Phase B (storage cutover)
of the Photo Management Pipeline, see `PLAN.md` in the main repo for the
full design (custom bracket-detection ingest pipeline and public portfolio
site are later phases, not started).

## Auth

`authentik-forwardauth` middleware gates the route at the Traefik layer,
same as [whoami](App-whoami). Unlike [Open WebUI](App-Open-WebUI), Immich
has no trusted-header auto-login — its own login screen still shows past
the SSO gate. That's intentional here: it's a personal photo library that
may end up shared with people who aren't Authentik users.

## The photos drive

A dedicated 1TB WD1003FZEX HDD, passed through whole-disk (`scsi1`) to
`talos-worker-1` (VM 201) — not a Proxmox storage pool at all. Formatted
XFS and mounted at `/var/mnt/photos` via Talos `UserVolumeConfig`, then
exposed to k8s as a plain `local` PV with `nodeAffinity` (`local-photos`
StorageClass, `kubernetes.io/no-provisioner`) rather than a second
`local-path-provisioner` instance — one disk, one claim, hard-pinned to one
node anyway (the drive is physically single-host), so a full second
dynamic-provisioning controller would have been overkill. The scheduler
places `immich-server` on that node automatically via the bound PV's
`nodeAffinity` — no explicit `nodeSelector` needed on the pod spec.

Separate from `ssd-2` (see [Storage](Storage)) — that stays earmarked for
backups/redundancy, not photos.

## Gotcha: drive has no forwarded ATA serial

QEMU's raw block-device passthrough (`qm set ... -scsi1 /dev/disk/by-id/...`)
doesn't forward the underlying ATA serial — Talos sees it as a generic
"QEMU HARDDISK". The `UserVolumeConfig` disk selector matches by size
instead (`disk.size > 900u * 1024u * 1024u * 1024u`), since the only other
disk on that node is the 64GB Talos install disk.

## Gotcha: `talosctl apply-config` vs. `talosctl patch machineconfig`

Adding a standalone document like `UserVolumeConfig` on its own (not a full
`v1alpha1 Config`) fails against this Talos version with `apply-config`://
`the applied machine configuration doesn't contain v1alpha1 config`. Use
`talosctl patch machineconfig --patch-file ...` instead — it merges the new
document into the node's existing config store without needing the full
config resent, and (for `UserVolumeConfig` specifically, once the disk is
already visible to the kernel) without a reboot.

## Verified locally before ever committing

No `helm` CLI installed by default in this environment — downloaded a
scratch static binary and ran `helm template` against the exact values
block that ended up in the ArgoCD Application, to confirm the resulting
Service/Deployment names (`immich-server`/`immich-machine-learning`/
`immich-valkey`) and env wiring (`DB_HOSTNAME`, `IMMICH_MACHINE_LEARNING_URL`,
`REDIS_HOSTNAME` auto-templated by the chart) before ArgoCD ever touched the
cluster. First sync came up clean on the first try.
