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
