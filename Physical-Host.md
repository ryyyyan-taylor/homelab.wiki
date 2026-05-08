# Physical Host

| | |
|---|---|
| Hostname | `rt` |
| CPU | Intel i7-4790 (4c / 8t) |
| RAM | 24 GB |
| GPU | GTX 1650 (not in use) |
| OS | Proxmox VE 9.x |
| IP | `10.0.1.135` |

## Node Exporter

The Proxmox host runs a bare-metal node-exporter scraped by Prometheus at `10.0.1.135:9100` (job: `proxmox-host-node-exporter`). Metrics appear in the Node Exporter Full Grafana dashboard alongside the LXCs.

## Rules

- Never install services directly on the Proxmox host — use a dedicated LXC.
- Never SSH into LXCs to run commands. Use `pct exec <CT_ID> -- <full binary path>` on the Proxmox host.
- `pct exec` does not inherit PATH — always use full binary paths (e.g. `/usr/local/bin/pihole`).
