# local-path-provisioner

| | |
|---|---|
| Version | v0.0.35 |
| Namespace | `local-path-storage` |
| Source | `https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.35/deploy/local-path-storage.yaml` |
| StorageClass | `local-path` (default) |
| Storage path | `/opt/local-path-provisioner` on each node |

Provides the default StorageClass for all PVCs in the cluster. Storage is local to each node — no replication.

Patched via Kustomize to set `storageclass.kubernetes.io/is-default-class: "true"`.

## Known Gotchas

**Talos pod security**

Talos requires `pod-security.kubernetes.io/enforce: privileged` on the `local-path-storage` namespace — the helper pod uses hostPath volumes which the `baseline` policy forbids.

**subPath + fsGroup chown**

kubelet's fsGroup chown does NOT propagate through `subPath` bind mounts. Init containers must mount with the same `subPath` and `mountPath` as the main container, then chown there.

**Memory limit was too tight (fixed 2026-07-31)**

The deployment's memory limit was originally `32Mi` — too small for reality. The pod OOMKilled (exit 137) roughly every 16 minutes, 2436 restarts over its 64-day life, and silently blocked **every** new PVC across the cluster from binding (surfaced as `TLS handshake timeout` errors in its own logs trying to watch PVC/PV/StorageClass — it never held a connection long enough to stabilize). Raised to `64Mi` limit / `32Mi` request (CPU `10m`/`200m`, was sitting right at that ceiling too).
