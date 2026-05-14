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

## Known Issues

**Kernel slab memory leak under Kubernetes load**

The host kernel accumulates unreclaimable `kmalloc-rnd-10-*` slab memory (`SUnreclaim`) over time when the Kubernetes cluster is under heavy networking churn (Flannel/kube-proxy restarts, mass pod scheduling, iptables cycling). This is a kernel-level behaviour, not a Proxmox or VM configuration issue.

- `SUnreclaim` is not freed by `drop_caches` or any userspace knob
- Once swap saturates the kernel OOM killer fires on KVM processes, taking down VMs
- The `kvm` process RSS in `ps` will appear low — the leak is in kernel space, invisible to process accounting
- A Prometheus alert (`ProxmoxHostSlabLeakWarning` / `ProxmoxHostSlabLeakCritical`) fires at 4 GB / 10 GB SUnreclaim via the host node-exporter at `:9100`

**Quick diagnosis:**
```bash
free -h                                  # look for MemAvailable near zero
grep -E "^Slab|SUnreclaim" /proc/meminfo # SUnreclaim > few GB = leak
slabtop -sc -o | head -15               # kmalloc-rnd-10-* dominating = confirmed
```

**Recovery:** shut down VMs cleanly, reboot host, verify slab returns to <500 MB before restarting VMs.

## Rules

- Never install services directly on the Proxmox host — use a dedicated LXC.
- Never SSH into LXCs to run commands. Use `pct exec <CT_ID> -- <full binary path>` on the Proxmox host.
- `pct exec` does not inherit PATH — always use full binary paths (e.g. `/usr/local/bin/pihole`).
