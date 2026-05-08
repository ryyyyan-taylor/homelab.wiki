# LXC: Corekeeper (CT 151)

| | |
|---|---|
| CT ID | 151 |
| Hostname | `corekeeper` |
| IP | `10.0.1.151` |
| Port | TBD |
| Exposure | Internet-facing |

Corekeeper game server. Port forwarding TBD.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.151:9100` (job: `lxc-node-exporter`). Promtail ships system logs and game server logs to Loki with labels `job: game_server, host: corekeeper`.
