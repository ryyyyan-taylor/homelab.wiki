# Loki

| | |
|---|---|
| Version | 6.29.0 (chart), Loki 3.x |
| Namespace | `loki` |
| Helm repo | `https://grafana.github.io/helm-charts` |
| URL | `https://loki.lab.ryantaylor.tech` |
| Mode | Single-binary (1 replica) |
| Storage | Filesystem, 10Gi PVC on `local-path` at `/var/loki` |
| Auth | Disabled (`auth_enabled: false`) — internal-only |
| Schema | v13 (tsdb + filesystem, from 2024-04-01) |

## Integration Points

| | |
|---|---|
| Grafana datasource | `http://loki.loki.svc.cluster.local:3100` — added via `additionalDataSources` in kube-prometheus-stack values |
| Push endpoint (cluster Promtail) | `http://loki.loki.svc.cluster.local:3100/loki/api/v1/push` |
| Push endpoint (LXC Promtail) | `http://loki.lab.ryantaylor.tech/loki/api/v1/push` (via Traefik) |

## Known Gotchas

**Loki 6.x StatefulSet OutOfSync**

Loki 6.x chart omits `spec.updateStrategy.type` and `spec.persistentVolumeClaimRetentionPolicy` in the rendered StatefulSet; k8s 1.36 defaults both, causing a permanent OutOfSync.

Fix: add to `resource.customizations.ignoreDifferences.apps_StatefulSet` in `argocd-cm` (bootstrap). App-level `ignoreDifferences.jqPathExpressions` alone is insufficient when global argocd-cm customizations are not set.
