# Homelab Dash

Custom Proxmox + Kubernetes + Semaphore dashboard built with Go and Svelte. Single pane of glass for infrastructure status and task execution.

| | |
|---|---|
| Namespace | `dash` |
| URL | `https://dash.lab.ryantaylor.tech` |
| Image | `ghcr.io/ryyyyan-taylor/homelab-dash` |
| Source | `apps/dash/` in this repo |
| Auth | None — internal only via Tailscale |

## Architecture

- **Go backend** — proxies the Proxmox REST API, Kubernetes API (in-cluster service account), and Semaphore REST API. Holds all credentials server-side; browser only hits `/api/*` endpoints. Serves the compiled Svelte frontend as embedded static files.
- **Svelte 5 frontend** — three-tab UI with configurable auto-refresh (15s / 30s / 60s / 5m)

## Tabs

**Proxmox** — host CPU / RAM / disk gauges, VM table, LXC container table. Each running VM/LXC shows per-item CPU % and RAM usage via the Proxmox REST API.

**Kubernetes** — node health cards (CPU/RAM via metrics-server), deployment table showing ready/total replicas across all namespaces.

**Semaphore** — task template cards from project ID 1 (`homelab`). Each card shows the template name, last-run status badge, and last-run timestamp. Clicking **▶ Run** triggers the task immediately, shows a live log panel that polls for output every 2 s, and updates the status badge when the task completes.

## API Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/proxmox` | Proxmox node / VM / LXC summary |
| `GET` | `/api/k8s` | Kubernetes node + workload summary |
| `GET` | `/api/semaphore` | Template list with last-task status |
| `POST` | `/api/semaphore/run/{templateID}` | Trigger a task; returns `{"task_id": N}` |
| `GET` | `/api/semaphore/tasks/{taskID}` | Poll task status |
| `GET` | `/api/semaphore/tasks/{taskID}/output` | Fetch task log lines |

## Secrets

| Secret | Namespace | SOPS source | Content |
|---|---|---|---|
| `dash-proxmox` | `dash` | `dash-config/proxmox-secret.sops.yaml` | Proxmox API token (`root@pam!terraform`) |
| `dash-semaphore` | `dash` | `dash-config/semaphore-secret.sops.yaml` | Semaphore Bearer API token |

Both secrets are deployed by the `dash-config` ArgoCD app (wave 18) via KSOPS, before the `dash` app (wave 19) starts.

## Env Vars (Deployment)

| Variable | Source | Default |
|---|---|---|
| `PROXMOX_URL` | hardcoded | `https://10.0.1.135:8006` |
| `PROXMOX_TOKEN` | `dash-proxmox` secret | — |
| `SEMAPHORE_URL` | hardcoded | `http://semaphore.semaphore.svc.cluster.local:3000` |
| `SEMAPHORE_TOKEN` | `dash-semaphore` secret | — |
| `SEMAPHORE_PROJECT_ID` | hardcoded | `1` |

## CI/CD

GitHub Actions (`.github/workflows/dash.yaml`) builds and pushes the image to `ghcr.io/ryyyyan-taylor/homelab-dash:latest` on every push to `apps/dash/**`. ArgoCD Image Updater watches the registry and commits the new image SHA back to the repo, triggering an automatic rollout.

## RBAC

ClusterRole `dash` grants read access to: `nodes`, `pods`, `deployments`, `nodes.metrics.k8s.io`.

## Known Gotchas

**Image rollout** — the Deployment uses a pinned SHA tag (written back by ArgoCD Image Updater). A manual `kubectl rollout restart deployment/dash -n dash` is needed if Image Updater is not yet running.

**Memory display on Proxmox tab** — Proxmox reports VM memory from the hypervisor's perspective, which includes Linux page cache. Figures will read higher than actual pod/process usage shown in the Kubernetes tab.

**Semaphore token** — the token in `dash-semaphore` is a Semaphore API Bearer token (not a username/password). Generate one in the Semaphore UI under **Profile → API Tokens**. If the `dash-semaphore` secret is missing, the Semaphore tab returns HTTP 503 and the backend logs `warning: SEMAPHORE_TOKEN not set`.
