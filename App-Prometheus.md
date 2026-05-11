# kube-prometheus-stack

| | |
|---|---|
| Version | 84.5.0 (chart) |
| Namespace | `monitoring` |
| Helm repo | `https://prometheus-community.github.io/helm-charts` |
| Grafana URL | `https://grafana.lab.ryantaylor.tech` |
| Prometheus URL | `https://prometheus.lab.ryantaylor.tech` |
| Alertmanager URL | `https://alertmanager.lab.ryantaylor.tech` |

## Grafana

| | |
|---|---|
| Auth | Authentik forward-auth + Grafana auth.proxy (auto-login via `X-Authentik-Username` header) |
| Admin password | `monitoring/monitoring-secrets` Secret, key `grafana-admin-password` (SOPS: `monitoring-config/monitoring-secrets.sops.yaml`) |
| Dashboards | Node Exporter Full (ID 1860) auto-provisioned — CPU/RAM/disk/network for all nodes + LXCs |

## Prometheus

| | |
|---|---|
| Retention | 30d |
| PVC | 20Gi on `local-path` |
| Scrape: Proxmox host | `10.0.1.135:9100` — job `proxmox-host-node-exporter` |
| Scrape: LXCs | `10.0.1.151–153, 160–161:9100` — job `lxc-node-exporter` |
| Disabled monitors | kubeScheduler, kubeControllerManager, kubeEtcd, kubeProxy (Talos doesn't expose these) |

## Alertmanager

| | |
|---|---|
| Config | `monitoring/alertmanager-config` Secret (SOPS: `monitoring-config/alertmanager-config.sops.yaml`) |
| Destination | ntfy at `http://ntfy.ntfy.svc.cluster.local/homelab-alerts`, topic `homelab-alerts` |

## LXC Alert Rules

Defined in `monitoring-config/lxc-alerts.yaml`. Fires on:
- node_exporter unreachable > 5m
- Disk usage > 90%
- Memory usage > 90%

## Known Gotchas

**ServerSideApply required**

`ServerSideApply=true` is required — the chart installs many CRDs that conflict with ArgoCD's default 3-way merge.

**Namespace pod security**

`monitoring` namespace must have `pod-security.kubernetes.io/enforce: privileged` for node-exporter (hostNetwork / hostPID / hostPath).

**subPath PVC + fsGroup**

local-path PVCs + subPath bind mounts: kubelet's fsGroup chown does NOT propagate through subPath. Init containers must mount with the same `subPath` and `mountPath`, then chown there.

**Grafana DAC_OVERRIDE**

Grafana init-chown-data drops all caps except CHOWN. After Grafana writes 0700 dirs to the PVC, rolling updates fail traversing them. Fix: add `DAC_OVERRIDE` via `grafana.initChownData.securityContext.capabilities.add`.

**prometheusAdapter incompatibility**

`prometheusAdapter.enabled: true` does not render resources when `fullnameOverride: monitoring` is set. Use standalone [metrics-server](App-Metrics-Server) instead.

**Grafana 13 SQLite BUSY on resource-db**

Grafana 13's App Platform (grafana-apiserver) uses a separate `resource-db` SQLite file for unified storage. Three concurrent job drivers contend on the `resource_version` table at startup, producing `SQLITE_BUSY` errors. Fix: set `database.wal: true` in grafana.ini values to enable WAL mode.

**Grafana 13 slow startup / liveness probe**

Grafana 13 loads 5 plugins (exploretraces, lokiexplore, metricsdrilldown, pyroscope, elasticsearch) from grafana.com at startup — each can take up to 10s to time out, putting total startup at ~3.5 minutes. The default liveness probe (60s delay × 10 failures × 10s) kills Grafana before port 3000 opens. Set `livenessProbe.initialDelaySeconds: 180` and `failureThreshold: 10` (280s total tolerance).

**Grafana sidecar missing resource limits**

`grafana-sc-dashboard` and `grafana-sc-datasources` sidecars have no default resource limits. Under memory pressure the node OOM killer targets them. Set `sidecar.resources.limits.memory: 128Mi` (and `cpu: 100m`) explicitly in the Helm values.
