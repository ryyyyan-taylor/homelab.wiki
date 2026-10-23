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
- **Svelte 5 frontend** — five-tab UI with configurable auto-refresh (15s / 30s / 60s / 5m)

## Tabs

**Proxmox** — host CPU / RAM / disk gauges, VM table, LXC container table. Each running VM/LXC shows per-item CPU % and RAM usage via the Proxmox REST API.

**Kubernetes** — node health cards (CPU/RAM via metrics-server), deployment table showing ready/total replicas across all namespaces.

**Semaphore** — task template cards from project ID 1 (`homelab`). Each card shows the template name, last-run status badge, and last-run timestamp. Clicking **▶ Run** triggers the task immediately, shows a live log panel that polls for output every 2 s, and updates the status badge when the task completes.

**Network** — loss-event table built from smokeping data over 6h / 24h / 3d / 7d. Mixed resolution: the last 2h comes from the 10s RRA for 10s event precision, older data from the 2 min RRA since the 10s tier only holds ~2.8h; the Go backend stitches the two and merges events across the boundary, and events from coarse buckets show a "±2m" marker. Events are lossy buckets (>= 2% loss) merged across targets, with start/end/duration, severity (by worst round: minor < 20%, degraded >= 20%, outage >= 50% — the level that drops a Discord call), peak average loss, worst-round loss (the worst single 10s round in any bucket, from the MAX RRA — 100% means a full 10s drop, a low value means scattered loss), peak RTT, and scope: "LAN" if the router target is affected, otherwise "Upstream / ISP". Loads on tab open, on range change, and every 60 s.

**Mobile layout** — responsive below 768px. The header wraps with a horizontally scrollable tab nav; the Proxmox, Kubernetes and Network tables become stacked cards; Kubernetes, Semaphore and Shell stack their list and output panes vertically (list capped at 30dvh, output/terminal at 50–55dvh so the terminal still gets a real pty size); the terminal font drops to 12px. Desktop layout is unchanged.

**Shell** — split-pane terminal/console view. Left sidebar lists the Proxmox host, all LXC containers, and all QEMU VMs with per-item CPU/RAM bars. Stopped containers and VMs are grayed out. Clicking a running host or LXC opens an SSH terminal in the right panel (xterm.js). Clicking a running QEMU VM opens a noVNC graphical console. SSH sessions dial the LAN IP directly; VNC is proxied through the Go backend via Proxmox's `vncwebsocket` WebSocket endpoint.

## API Routes

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/proxmox` | Proxmox node / VM / LXC summary |
| `GET` | `/api/k8s` | Kubernetes node + workload summary |
| `GET` | `/api/smokeping?hours=24&min_loss=2` | Loss events grouped from the smokeping `rrd-api` sidecar |
| `GET` | `/api/semaphore` | Template list with last-task status |
| `POST` | `/api/semaphore/run/{templateID}` | Trigger a task; returns `{"task_id": N}` |
| `GET` | `/api/semaphore/tasks/{taskID}` | Poll task status |
| `GET` | `/api/semaphore/tasks/{taskID}/output` | Fetch task log lines |
| `GET` (WS) | `/api/shell/ws` | SSH terminal WebSocket (`type`, `node`, `vmid`, `cols`, `rows` query params) |
| `GET` | `/api/shell/vncproxy` | Calls Proxmox vncproxy; returns `{ticket, port}` |
| `GET` (WS) | `/api/shell/vnc` | Transparent WS proxy to Proxmox vncwebsocket; `binary` subprotocol |

## Secrets

| Secret | Namespace | SOPS source | Content |
|---|---|---|---|
| `dash-proxmox` | `dash` | `dash-config/proxmox-secret.sops.yaml` | Proxmox API token (`root@pam!terraform`) |
| `dash-semaphore` | `dash` | `dash-config/semaphore-secret.sops.yaml` | Semaphore Bearer API token |
| `dash-ssh` | `dash` | not in repo — create manually | SSH private key for terminal connections (optional) |

Both secrets are deployed by the `dash-config` ArgoCD app (wave 18) via KSOPS, before the `dash` app (wave 19) starts.

## Env Vars (Deployment)

| Variable | Source | Default |
|---|---|---|
| `PROXMOX_URL` | hardcoded | `https://10.0.1.135:8006` |
| `PROXMOX_TOKEN` | `dash-proxmox` secret | — |
| `SMOKEPING_URL` | default | `http://smokeping.smokeping.svc.cluster.local:8081` |
| `SEMAPHORE_URL` | hardcoded | `http://semaphore.semaphore.svc.cluster.local:3000` |
| `SEMAPHORE_TOKEN` | `dash-semaphore` secret | — |
| `SEMAPHORE_PROJECT_ID` | hardcoded | `1` |
| `SHELL_SSH_KEY` | `dash-ssh` secret (`optional: true`) | — |

## CI/CD

GitHub Actions (`.github/workflows/dash.yaml`) builds and pushes the image to `ghcr.io/ryyyyan-taylor/homelab-dash:latest` on every push to `apps/dash/**`. ArgoCD Image Updater watches the `:latest` tag's digest and commits the pinned digest to `kubernetes/apps/platform/dash/.argocd-source-dash.yaml`, triggering an automatic rollout — see [[Inventory#argocd-image-updater]] for the full mechanism.

## RBAC

ClusterRole `dash` grants read access to: `nodes`, `pods`, `deployments`, `nodes.metrics.k8s.io`.

## Known Gotchas

**Image rollout** — the Deployment uses a pinned SHA tag (written back by ArgoCD Image Updater; see [[Inventory#argocd-image-updater]] for the `ImageUpdater` CR it requires). A manual `kubectl rollout restart deployment/dash -n dash` is needed if the write-back hasn't landed yet.

**Memory display on Proxmox tab** — Proxmox reports VM memory from the hypervisor's perspective, which includes Linux page cache. Figures will read higher than actual pod/process usage shown in the Kubernetes tab.

**Semaphore token** — the token in `dash-semaphore` is a Semaphore API Bearer token (not a username/password). Generate one in the Semaphore UI under **Profile → API Tokens**. If the `dash-semaphore` secret is missing, the Semaphore tab returns HTTP 503 and the backend logs `warning: SEMAPHORE_TOKEN not set`.

**Shell SSH key** — `SHELL_SSH_KEY` must be a private key (ed25519 recommended) whose public half is in `authorized_keys` on the Proxmox host and all LXCs. The Ansible `base` role handles this for LXCs. If the secret is missing the pod still starts; the Shell tab shows `[error: SHELL_SSH_KEY is not configured]` in the terminal area instead. Create with: `kubectl create secret generic dash-ssh -n dash --from-file=private_key=$HOME/.ssh/id_ed25519`

**LXC SSH address** — the backend fetches the LXC's IP from Proxmox config API at connection time (not at poll time), parsing the `net0` field. LXCs configured with DHCP will fail with a clear error in the terminal. Only LXCs with a static IP in the `net0` config are supported.

**VNC auth header** — Proxmox's `vncwebsocket` WebSocket endpoint requires `Authorization: PVEAPIToken=...` in the HTTP upgrade headers, same as all other Proxmox API calls. Omitting it causes `websocket: bad handshake`. The port returned by vncproxy is a JSON string (e.g. `"5900"`), not a number.
