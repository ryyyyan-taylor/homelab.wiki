# LXC: Tailscale Subnet Router (CT 161)

| | |
|---|---|
| CT ID | 161 |
| Hostname | `network` |
| IP | `10.0.1.161` |
| Type | Privileged LXC |
| Advertises | `10.0.1.0/24` |

Provides remote access to the entire homelab subnet via Tailscale. Must be a privileged LXC to access the TUN device required by Tailscale.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.161:9100` (job: `lxc-node-exporter`). Promtail ships system logs to Loki.
