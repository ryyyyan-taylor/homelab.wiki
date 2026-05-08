# Homelab Dash

Custom Proxmox + Kubernetes dashboard built with Go and Svelte. Replaces the need to log into the Proxmox UI just to check utilization.

| | |
|---|---|
| Namespace | `dash` |
| URL | `https://dash.lab.ryantaylor.tech` |
| Image | `ghcr.io/ryyyyan-taylor/homelab-dash` |
| Source | `apps/dash/` in this repo |
| Auth | Authentik forward-auth |

## Architecture

- **Go backend** — proxies the Proxmox REST API (holds the API token server-side), proxies the Kubernetes API via in-cluster service account, serves the compiled Svelte frontend as embedded static files
- **Svelte frontend** — two-tab UI with configurable auto-refresh (15s / 30s / 60s / 5m)

## Tabs

**Proxmox** — host CPU / RAM / disk gauges, VM table, LXC container table. Each running VM/LXC shows per-item CPU % and RAM usage via the Proxmox REST API.

**Kubernetes** — node health cards (CPU/RAM via metrics-server), deployment table showing ready/total replicas across all namespaces.

## Secrets

Proxmox API token stored in `dash/dash-proxmox` Secret (SOPS: `dash-config/proxmox-secret.sops.yaml`). Token name in Proxmox: `terraform` (`root@pam!terraform`).

## CI/CD

GitHub Actions (`.github/workflows/dash.yaml`) builds and pushes the image to ghcr.io on every push to `apps/dash/**`. ArgoCD Image Updater watches the registry and commits the new image SHA back to the repo, triggering an automatic rollout.

## RBAC

ClusterRole `dash` grants read access to: `nodes`, `pods`, `deployments`, `nodes.metrics.k8s.io`.

## Known Gotchas

**Image rollout** — the Deployment uses a pinned SHA tag (written back by ArgoCD Image Updater). A manual `kubectl rollout restart deployment/dash -n dash` is needed if Image Updater is not yet running.

**Memory display on Proxmox tab** — Proxmox reports VM memory from the hypervisor's perspective, which includes Linux page cache. Figures will read higher than actual pod/process usage shown in the Kubernetes tab.
