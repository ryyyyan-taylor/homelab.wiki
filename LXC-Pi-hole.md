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
| Query DB retention | `database.maxDBdays = 7` (was 91 — see gotcha below) |
| Rate limiting | Disabled (`dns.rateLimit.count = 0`) — originally because the old Velop router proxied all LAN DNS as `10.0.1.1`, so a per-client limit throttled the whole house during its IQUERY floods. Since the 2026-11-28 router swap clients query Pi-hole directly, so a per-client limit could be re-enabled |

## Wildcard DNS

All `*.lab.ryantaylor.tech` subdomains resolve to the Traefik VIP (`10.0.1.210`) via Pi-hole.

Pi-hole v6 uses FTL CLI — `/etc/dnsmasq.d/` is ignored. Use:

```bash
# Run on the Proxmox host
pct exec 160 -- /usr/bin/pihole-FTL --config misc.dnsmasq_lines '["address=/.lab.ryantaylor.tech/10.0.1.210"]'
pct exec 160 -- /usr/local/bin/pihole reloaddns
```

**Known gotcha — per-minute DNS stall (fixed 2026-11-10):** with 91-day retention `pihole-FTL.db` grew to ~930 MB. On this 512 MB / 1-core LXC it couldn't stay in page cache, so FTL's once-a-minute DB job re-read it from disk (~35–40 MB/s, 100% CPU) and stopped answering DNS for ~7s at :01–:08 every minute — sites were slow on first load network-wide. Fixed by cutting retention to 7 days and recreating the DB. If it recurs, check `ls -la /etc/pihole/pihole-FTL.db` size first.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.160:9100` (job: `lxc-node-exporter`). Promtail ships system logs to Loki.
