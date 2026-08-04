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

**LXC console fails with "authentication request failed" after a PVE major-version upgrade**

After upgrading Proxmox to 9.x, opening any LXC's console (xterm.js, the
default) fails immediately:

```
TASK ERROR: command '/usr/bin/termproxy <port> --path /vms/<ctid> --perm VM.Console --vncticket-endpoint --verify-port --ticket-fd 6 -- /usr/bin/dtach -A /var/run/dtach/vzctlconsole<ctid> -r winch -z lxc-console -n <ctid> -e -1' failed: exit code 1
```

with `authentication request failed` in the task log (`/var/log/pve/tasks/`,
not `journalctl`). QEMU VM consoles (noVNC) are unaffected — they use a
different code path entirely. `--vncticket-endpoint --verify-port` is a new
termproxy flag pair added for LXC consoles in PVE 9; the ticket-verification
callback it makes is what's broken, not `dtach`/`lxc-console` themselves
(confirmed: running the inner `dtach ... lxc-console` command directly as
root works fine — only termproxy's own auth step fails).

Restarting `pvedaemon`/`pveproxy`/`pvestatd` and clearing browser cache do
**not** fix this — it's broken package content from the upgrade, not stale
runtime state or a client-side cache issue.

**Fix:** reinstall the packages that own the API/ticket-verification layer:

```bash
apt install --reinstall pve-manager proxmox-widget-toolkit libpve-http-server-perl
```

This briefly restarts `pveproxy`/`pvedaemon` (short web UI blip, no VM/LXC
impact). Confirmed working after the PVE 9.0.11 → 9.2.0 upgrade.

## Rules

- Never install services directly on the Proxmox host — use a dedicated LXC.
- Never SSH into LXCs to run commands. Use `pct exec <CT_ID> -- <full binary path>` on the Proxmox host.
- `pct exec` does not inherit PATH — always use full binary paths (e.g. `/usr/local/bin/pihole`).
