# Network

Single flat bridge — no VLANs.

| | |
|---|---|
| Bridge | `vmbr0` |
| Subnet | `10.0.1.0/24` |
| Gateway | `10.0.1.1` |
| Router | TP-Link Archer BE400 (replaced Linksys Velop 2026-11-28); WAN DNS uses ISP, not Pi-hole |

## IP Ranges

| Range | Managed by |
|---|---|
| `10.0.1.2 – 10.0.1.140` | Router DHCP (120 min leases; clients get Pi-hole `10.0.1.160` as DNS) |
| `10.0.1.135`, `10.0.1.150+` | Static assignments (Proxmox host, LXCs, VMs); `.135` sits inside the DHCP pool and is reserved on the router for the host MAC `d8:cb:8a:6f:da:b7` (a Hue bridge grabbed it before the reservation existed) |

**Convention:** LXC containers use `10.0.1.<CT ID>` (e.g. CT 152 → `10.0.1.152`).

## Static Assignments

| IP | Host | Role |
|---|---|---|
| `10.0.1.135` | `rt` | Proxmox host |
| `10.0.1.151` | `corekeeper` | LXC — Corekeeper game server |
| `10.0.1.152` | `minecraft` | LXC — Minecraft server |
| `10.0.1.153` | `terraria` | LXC — Terraria server |
| `10.0.1.160` | `pi-hole` | LXC — DNS + ad-blocking |
| `10.0.1.161` | `network` | LXC — Tailscale subnet router |
| `10.0.1.200` | `talos-cp-200` | VM — Talos control-plane |
| `10.0.1.201` | `talos-wk-201` | VM — Talos worker |
| `10.0.1.202` | `talos-wk-202` | VM — Talos worker |
| `10.0.1.210` | MetalLB VIP | Traefik ingress entrypoint |

## DNS

Pi-hole (CT 160) handles all DNS for `*.lab.ryantaylor.tech` via a wildcard dnsmasq entry:

```
address=/.lab.ryantaylor.tech/10.0.1.210
```

All subdomains resolve automatically to the Traefik VIP — no manual DNS entries needed for new services.

### DNS Resolution Layers

| Component | Primary | Secondary | Notes |
|---|---|---|---|
| Talos nodes | Cloudflare 1.1.1.1 | Pi-hole 10.0.1.160 | Cloudflare primary prevents Pi-hole overload from affecting cluster startup |
| CoreDNS | Cloudflare 1.1.1.1 | — | Forwards external queries direct to Cloudflare; cluster.local resolved locally |
| Pi-hole | — | — | `*.lab.ryantaylor.tech` wildcard → `10.0.1.210` |

CoreDNS runs **3 replicas** with `topologySpreadConstraints` (1 pod per node). This ensures every node has a local DNS pod during cold-start — avoids the cascade where a worker starting up with only 1 remote CoreDNS pod overwhelms DNS and triggers kubelet health check failures.
