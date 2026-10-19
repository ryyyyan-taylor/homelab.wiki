# Homelab Wiki

Single-node Proxmox host running a Talos Kubernetes cluster and several LXC containers. All Kubernetes workloads are managed via GitOps (ArgoCD).

## Infrastructure

| Page | Summary |
|---|---|
| [Physical Host](Physical-Host) | Proxmox host specs (rt) |
| [Network](Network) | Flat bridge, IP ranges, subnet |
| [Storage](Storage) | Proxmox storage pools |
| [Talos Cluster](Talos-Cluster) | VMs, Kubernetes version, gotchas |

## LXC Containers

| Page | CT ID | IP | Purpose |
|---|---|---|---|
| [Pi-hole](LXC-Pi-hole) | 160 | `10.0.1.160` | DNS + ad-blocking |
| [Tailscale Router](LXC-Tailscale) | 161 | `10.0.1.161` | Subnet router |
| [Minecraft](LXC-Minecraft) | 152 | `10.0.1.152` | Game server |
| [Terraria](LXC-Terraria) | 153 | `10.0.1.153` | Game server |
| [Corekeeper](LXC-Corekeeper) | 151 | `10.0.1.151` | Game server |
| [Factorio](LXC-Factorio) | 154 | `10.0.1.154` | Game server |

## Kubernetes Platform Apps

| Page | Namespace | URL |
|---|---|---|
| [Platform Overview](Platform-Overview) | — | Sync wave order + cluster-wide config |
| [ArgoCD](App-ArgoCD) | `argocd` | `https://argocd.lab.ryantaylor.tech` |
| [cert-manager](App-Cert-Manager) | `cert-manager` | — |
| [MetalLB](App-MetalLB) | `metallb-system` | — |
| [Traefik](App-Traefik) | `traefik` | `https://traefik.lab.ryantaylor.tech` |
| [local-path-provisioner](App-Local-Path-Provisioner) | `local-path-storage` | — |
| [Authentik](App-Authentik) | `authentik` | `https://authentik.lab.ryantaylor.tech` |
| [kube-prometheus-stack](App-Prometheus) | `monitoring` | Grafana / Prometheus / Alertmanager |
| [metrics-server](App-Metrics-Server) | `kube-system` | — |
| [Loki](App-Loki) | `loki` | `https://loki.lab.ryantaylor.tech` |
| [Promtail](App-Promtail) | `loki` | DaemonSet + LXC agent |
| [ntfy](App-ntfy) | `ntfy` | `https://ntfy.lab.ryantaylor.tech` |
| [Homepage](App-Homepage) | `homepage` | `https://lab.ryantaylor.tech` |
| [Uptime Kuma](App-Uptime-Kuma) | `uptime-kuma` | `https://uptime.lab.ryantaylor.tech` |
| [Smokeping](App-Smokeping) | `smokeping` | `https://smokeping.lab.ryantaylor.tech` |
| [whoami](App-whoami) | `whoami` | `https://whoami.lab.ryantaylor.tech` |
| [Homelab Dash](App-Dash) | `dash` | `https://dash.lab.ryantaylor.tech` |
| [Discord Music Bot](App-Music-Bot) | `music-bot` | — (Discord bot, no web URL) |
| [Spotify Tool](App-Spotify-Tool) | `spotify-tool` | `https://spotify.lab.ryantaylor.tech` |
| [Filebrowser](App-Filebrowser) | `filebrowser` | `https://files.lab.ryantaylor.tech` |

## Reference

| Page | Summary |
|---|---|
| [Secrets & Keys](Secrets) | SOPS age keys, secret locations |
| [Rebuild Guide](Rebuild-Guide) | Steps to rebuild from scratch |
