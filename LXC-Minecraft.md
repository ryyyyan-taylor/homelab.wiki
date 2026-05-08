# LXC: Minecraft (CT 152)

| | |
|---|---|
| CT ID | 152 |
| Hostname | `minecraft` |
| IP | `10.0.1.152` |
| Port | TCP 25565 |
| Exposure | Internet-facing |

Minecraft Java Edition server. Port 25565 is forwarded from the router to this LXC.

The [Homepage](App-Homepage) dashboard includes a Minecraft widget (`type: minecraft, url: udp://10.0.1.152:25565`) that shows server status and player count when the container is running.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.152:9100` (job: `lxc-node-exporter`). Promtail ships both system logs and Minecraft game logs (`/home/*/serverfiles/logs/*.log`) to Loki with labels `job: game_server, host: minecraft`.
