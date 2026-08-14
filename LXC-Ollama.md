# LXC: Ollama (CT 170)

| | |
|---|---|
| CT ID | 170 |
| Hostname | `ollama` |
| IP | `10.0.1.170` |
| Type | Unprivileged LXC |
| GPU | NVIDIA GeForce GTX 1650 (4GB), bind-mounted from the Proxmox host |
| Auto-start | Disabled (`start_on_boot = false`) — protects RAM reserved for Talos |

**Status: Ollama running, GPU-accelerated, chat UI live.** See
[Open WebUI](App-Open-WebUI) and `PLAN.md` in the main repo, Local LLM
section.

| | |
|---|---|
| Ollama version | 0.32.5 |
| API | `http://10.0.1.170:11434` — unauthenticated at the app layer, restricted at the network layer via `nftables` inside the container to the k8s pod CIDR, Talos node IPs, and Tailscale |
| Models | `qwen2.5:3b`, `llama3.2:3b`, `nomic-embed-text`, `qwen2.5-coder:3b` |
| Verified | `nvidia-smi` shows `llama-server` using 2134MiB/4096MiB VRAM during generation — confirmed GPU-resident, not CPU fallback |

## Architecture

Ollama runs in this LXC; [Open WebUI](App-Open-WebUI) will run in the
Kubernetes cluster behind Authentik at `chat.lab.ryantaylor.tech`, calling
Ollama's API at `10.0.1.170:11434`. GPU work stays in an LXC (direct host
driver access, no VM passthrough complexity); the user-facing UI stays in K8s
with the standard TLS + SSO treatment.

## GPU passthrough

Unprivileged LXC + host NVIDIA driver bind-mount — **not** Talos VM PCI
passthrough (rejected: would need IOMMU, `vfio-pci`, and Talos's Nvidia system
extension for one worker to get exclusive GPU access; higher effort, no
benefit here).

CT 161 (Tailscale) proved unprivileged LXCs can do raw device passthrough via
`cgroup2.devices.allow` + `lxc.mount.entry` — the same mechanism works for the
GPU. Device nodes are mode `666` on the host, so container UID mapping doesn't
block access.

**Host side** (Proxmox VE, not tracked by Ansible or Terraform):
- Driver: `nvidia-open-kernel-dkms` 550.163.01 (Debian `contrib` + `non-free`
  components — trixie has no plain `nvidia-driver` package)
- **Host is pinned to kernel `6.14.11-9-pve`** — the driver doesn't build
  (DKMS) against newer Proxmox kernels yet. Boot pin uses
  `GRUB_DEFAULT=saved` + `grub-set-default` (a static `GRUB_DEFAULT="<title>"`
  silently failed to take effect — suspected GRUB/LVM `grubenv` reliability
  issue). Kernel packages held via `apt-mark hold`.
- `nvidia-persistenced` keeps the base GPU device initialized (needed
  `/etc/ld.so.conf.d/nvidia.conf` added by hand — the `glx-alternative-nvidia`
  trigger didn't create it, so `libnvidia-cfg.so.1` wasn't found despite
  existing on disk)
- Custom `nvidia-uvm-init.service` (oneshot) creates `/dev/nvidia-uvm` +
  `/dev/nvidia-uvm-tools` at boot — no udev rule does this automatically on
  this system, and those devices are required for CUDA compute (not created
  just by `nvidia-smi`/display use)

**CT 170 side** (`/etc/pve/lxc/170.conf`, **outside Terraform state** — must be
re-added by hand if the container is ever recreated):

```
lxc.cgroup2.devices.allow: c 195:0 rwm      # nvidia0
lxc.cgroup2.devices.allow: c 195:255 rwm    # nvidiactl
lxc.cgroup2.devices.allow: c 235:0 rwm      # nvidia-uvm
lxc.cgroup2.devices.allow: c 235:1 rwm      # nvidia-uvm-tools
lxc.mount.entry: /dev/nvidia0 dev/nvidia0 none bind,optional,create=file
lxc.mount.entry: /dev/nvidiactl dev/nvidiactl none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm dev/nvidia-uvm none bind,optional,create=file
lxc.mount.entry: /dev/nvidia-uvm-tools dev/nvidia-uvm-tools none bind,optional,create=file
```

Verify from the host: `pct exec 170 -- nvidia-smi` (once the matching NVIDIA
userspace driver is installed inside the container — driver **version must
match the host exactly**, Phase C).

## API network restriction

Ollama's API has no authentication, so port 11434 is restricted at the
network layer via `nftables` running *inside* CT170 (installed/configured by
the `ollama` Ansible role) — not Proxmox's LXC firewall. Proxmox's firewall
subsystem is currently a global no-op on this host, and all 3 Talos VMs also
have `firewall=true` set on their NICs; turning on the cluster-wide switch to
restrict just this one container would have made the entire Kubernetes
cluster's networking subject to firewall evaluation too. The in-container
ruleset achieves the same restriction with zero blast radius elsewhere:
allows tcp/11434 from the k8s pod CIDR, the 3 Talos node IPs, the Tailscale
CGNAT range, and (as of the Aider setup) `ryan-desktop`'s direct LAN IP;
rejects everything else on that port only. SSH and everything else is
untouched.

Reaching this from `ryan-desktop` was originally meant to go through
Tailscale (already allow-listed) rather than needing a dedicated LAN-IP
entry — see [Aider](#aider--local-coding-assistant) below for why that
didn't work and what's actually in place instead.

**Gotcha (fixed):** the original ruleset had no explicit rule for loopback,
so `ollama run`/`ollama list` (the CLI itself talks to `127.0.0.1:11434`)
got silently rejected by the same reject rule meant for external traffic —
breaking local troubleshooting and Ansible's own health check. Fixed with
`iifname "lo" accept` before the port restriction.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.170:9100` (job:
`lxc-node-exporter`) once online. Promtail ships system logs to Loki.

## Aider — local coding assistant

[Aider](https://aider.chat) runs on `ryan-desktop` (not in the cluster),
pointed at `qwen2.5-coder:3b` on this LXC. Local-only config
(`.env`/`.aider.conf.yml` in the main repo root, gitignored — personal
dev-tool preference, not shared infra).

**Getting `ryan-desktop` to reach the API** turned out not to be simple.
Tailscale seemed like the obvious answer (its CGNAT range is already
allow-listed on the firewall above), but `ryan-desktop` is *also already on
the same physical LAN* as this LXC. Enabling `--accept-routes` made it
prefer the tailscale-advertised route over its own direct LAN interface for
*all* of `10.0.1.0/24`, not just this one destination — and CT 161's subnet
router doesn't NAT what it forwards, so return traffic from non-tailnet LAN
devices (like this LXC) has nowhere to go. Broke `ryan-desktop`'s SSH access
to the Proxmox host itself as a side effect. Reverted immediately. Full
writeup: `docs/known-issues.md` in the main repo, "CT161 subnet router
doesn't NAT forwarded traffic."

**What's actually in place:** `ryan-desktop`'s LAN IP allow-listed directly
in the firewall ruleset above. Simpler, works immediately, only real
downside is it's DHCP-dynamic (needs updating if the router ever reassigns
it).

## Known issue: LDAP/`rt` user access broken

The original password mismatch is fixed (the `ldap-bind` service account
didn't exist in Authentik post-rebuild at all — recreated it, updated the
secret, verified via direct `ldapsearch`). A **second, deeper** problem
remains open: `sssd` still can't resolve LDAP users even with the correct
credential — a rootDSE incompatibility between `sssd` and Authentik's
LDAP outpost. Full diagnosis in `docs/known-issues.md` in the main repo.
Root SSH access works fine in the meantime.
