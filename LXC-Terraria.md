# LXC: Terraria (CT 153)

| | |
|---|---|
| CT ID | 153 |
| Hostname | `terraria` |
| IP | `10.0.1.153` |
| Port | TCP 7777 |
| Exposure | Internet-facing |

Terraria server. Port 7777 is forwarded from the router to this LXC.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.153:9100` (job: `lxc-node-exporter`). Promtail ships system logs and game server logs to Loki with labels `job: game_server, host: terraria`.
