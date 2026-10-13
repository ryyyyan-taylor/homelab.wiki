# Platform Overview

All Kubernetes platform services are deployed via ArgoCD (app-of-apps pattern). Source of truth: `kubernetes/apps/platform/`. Sync is automated with self-heal and prune enabled.

## Cluster-wide Configuration

| Item | Detail |
|---|---|
| Ingress entrypoint | Traefik at `10.0.1.210` (MetalLB VIP) |
| TLS | Let's Encrypt prod wildcard `*.lab.ryantaylor.tech` via cert-manager + Cloudflare DNS-01 |
| DNS | Pi-hole wildcard `address=/.lab.ryantaylor.tech/10.0.1.210` → all subdomains auto-resolve |
| Secrets encryption | SOPS + age. Public key: `age1pht0t0fr9gr8tf2vqm5y4s8lrg6g2xtql5m2xgzm4lv38mhaqfsslekwsa` |
| Secret decryption in-cluster | KSOPS sidecar on ArgoCD repo-server; age private key in `argocd/ksops-age-key` Secret |
| Default StorageClass | `local-path` (local-path-provisioner) |
| IngressRoute TLS | All IngressRoutes use `tls: {}` — default TLSStore holds the wildcard cert |

## Sync Wave Order

| Wave | App | Namespace | Purpose |
|---|---|---|---|
| 0 | cert-manager | `cert-manager` | TLS certificate controller |
| 1 | cert-manager-config | `cert-manager` | ClusterIssuers + Cloudflare token |
| 2 | metallb | `metallb-system` | Layer-2 load balancer |
| 3 | metallb-config | `metallb-system` | IP pool `10.0.1.210/32` + L2Advertisement |
| 4 | traefik | `traefik` | Ingress controller |
| 5 | traefik-config | `traefik` | Wildcard cert + TLSStore + dashboard IngressRoute |
| 6 | local-path-provisioner | `local-path-storage` | Default StorageClass for PVCs |
| 7 | authentik-config | `authentik` | SOPS secrets + Authentik IngressRoute |
| 8 | authentik | `authentik` | SSO provider (Helm) |
| 9 | whoami | `whoami` | SSO smoke-test app |
| 10 | ntfy | `ntfy` | Push notifications (Alertmanager target) |
| 11 | metrics-server | `kube-system` | metrics.k8s.io API |
| 11 | monitoring-config | `monitoring` | SOPS secrets + IngressRoutes for monitoring stack |
| 12 | monitoring | `monitoring` | kube-prometheus-stack (Prometheus + Grafana + Alertmanager) |
| 13 | loki-config | `loki` | Namespace (privileged PSA) + IngressRoute |
| 14 | loki | `loki` | Loki log aggregation (single-binary mode) |
| 15 | promtail | `loki` | Promtail DaemonSet — cluster pod logs → Loki |
| 16 | uptime-kuma | `uptime-kuma` | Synthetic uptime checks |
| 17 | homepage | `homepage` | Dashboard at `lab.ryantaylor.tech` |
| 18 | dash-config | `dash` | Namespace + Proxmox API token secret |
| 19 | dash | `dash` | Custom Proxmox + k8s dashboard (Go + Svelte) |
| 29 | filebrowser | `filebrowser` | Quick file upload/download web UI, LAN-only, no auth |

## Secrets Pattern

- KSOPS runs only in Kustomize-sourced ArgoCD apps — Helm apps cannot use KSOPS directly.
- For Helm apps needing secrets: deploy the SOPS secret via a companion Kustomize app at a lower wave, then reference it with `secretKeyRef` in Helm values.
