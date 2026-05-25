# LXC: Pi-hole (CT 160)

| | |
|---|---|
| CT ID | 160 |
| Hostname | `pi-hole` |
| IP | `10.0.1.160` |
| Version | v6 |
| DNS port | :53 (host networking) |
| Web UI | `https://pihole.lab.ryantaylor.tech/admin` |
| Auth | Authentik forward-auth (`pihole-proxy` app) — built-in admin password disabled |

## Wildcard DNS

All `*.lab.ryantaylor.tech` subdomains resolve to the Traefik VIP (`10.0.1.210`) via Pi-hole.

Pi-hole v6 uses FTL CLI — `/etc/dnsmasq.d/` is ignored. Use:

```bash
# Run on the Proxmox host
pct exec 160 -- /usr/local/bin/pihole-FTL --config misc.dnsmasq_lines '["address=/.lab.ryantaylor.tech/10.0.1.210"]'
pct exec 160 -- /usr/local/bin/pihole reloaddns
```

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.160:9100` (job: `lxc-node-exporter`). Promtail ships system logs to Loki.
