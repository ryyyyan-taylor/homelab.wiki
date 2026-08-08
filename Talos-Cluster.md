# Talos Cluster

## VMs

| VM ID | Hostname | IP | Role | vCPU | RAM | Disk |
|---|---|---|---|---|---|---|
| 200 | `talos-cp-200` | `10.0.1.200` | control-plane | 2 | 6 GB | 40 GB on `ssd` |
| 201 | `talos-wk-201` | `10.0.1.201` | worker | 4 | 6 GB | 60 GB on `ssd`; plus whole-disk passthrough of the 1TB Immich photos drive (`/var/mnt/photos`) — see [Immich](App-Immich) |
| 202 | `talos-wk-202` | `10.0.1.202` | worker | 4 | 6 GB | 60 GB on `ssd` |

## Versions

| | |
|---|---|
| Talos | v1.13.0 |
| Kubernetes | v1.36.0 |
| NIC | `ens18` |

## Secrets

Talos cluster secrets are age-encrypted at `kubernetes/talos/secrets.sops.yaml`.

## Known Gotchas

**Static hostnames in Talos v1.13**

`talosctl gen config` produces multi-document YAML. The second document is `kind: HostnameConfig` with `auto: stable`. To set a static hostname:
- Change that document to `hostname: <name>`
- Do NOT use `machine.network.hostname` in the main document — it conflicts and causes `"static hostname is already set in v1alpha1 config"`
- JSON6902 patches are unsupported on multi-document configs; use strategic-merge patches for the main doc and edit `HostnameConfig` directly
- After applying, a reboot is required for kubelet to re-register under the new name
- Delete the old stale node with `kubectl delete node <old-name>` after it rejoins

**No VM should use memory ballooning**

Talos doesn't run a Proxmox guest agent, so ballooned memory never actually reports real usage back to the host — it just sits pinned at the `dedicated` floor and the `floating` ceiling is never reached. Control plane hit this first: ballooned to its 2 GB floor under kube-prometheus-stack load, kube-apiserver OOMed in a Go runtime crash loop. Fixed by dropping `floating` and setting `dedicated = 4096` (later raised to 6144).

Both workers hit the identical failure 2026-08-05/06 — pinned at their 4 GB floor with under 150 MB free inside the guest, causing cascading pod OOMs (`cannot start a stopped process` / `procReady not received` containerd errors) that took down nearly every pod on whichever worker got the load spike first. All 3 VMs now run with a fixed `dedicated` memory value and no `floating` block in Terraform.

**Worker unreachable taints after restart**

After a host reboot or network disruption, workers may keep `node.kubernetes.io/unreachable` taints (`NoSchedule` + `NoExecute`) even once they're back to `Ready`. Pod scheduling is blocked until these are cleared. They *should* auto-clear once the kubelet is stable, but can be removed manually if you don't want to wait:

```bash
kubectl taint node talos-wk-201 node.kubernetes.io/unreachable:NoSchedule- node.kubernetes.io/unreachable:NoExecute-
kubectl taint node talos-wk-202 node.kubernetes.io/unreachable:NoSchedule- node.kubernetes.io/unreachable:NoExecute-
```

Check for taints with: `kubectl get nodes -o json | jq '.items[] | {name: .metadata.name, taints: .spec.taints}'`

**Proxmox host kernel slab leak (OOM kill risk)**

`SUnreclaim` on the Proxmox host kernel grows linearly at ~270–400 MB/h. It is **unreclaimable** and will not shrink while the host is running. Once swap saturates the kernel OOM killer fires on KVM processes, shutting down VMs.

Root cause (confirmed 2026-08-07): the kernel io_uring iovec cleanup leak, [CVE-2026-23259](https://nvd.nist.gov/vuln/detail/cve-2026-23259) — `io_req_rw_cleanup()` can exit with an allocated iovec that fails insertion into `rw_cache` and is never freed. It is fired by QEMU's `aio=io_uring` on the Talos VM disks; each leak is a 16 KB allocation via `iovec_from_user` → `__io_import_iovec` → `io_submit_sqes`.

**Fix: `aio = "threads"` on all VM disks** (set in `terraform/talos-vms.tf`). `aio=native` is not usable because the disks run `cache=writeback`, which needs O_DIRECT. The change only takes effect on VM **stop/start**, not a guest-level reboot. The upstream kernel fix landed ~6.18, but this host is pinned to `6.14.11-9-pve` for the NVIDIA driver, so the kernel cannot simply be upgraded.

> An earlier (2026-05) diagnosis blamed Flannel/kube-proxy restart churn. That was **not** the driver — the leak grows at a constant rate with zero pod restarts.

Diagnosis: `free -h` shows near-zero available memory; `grep SUnreclaim /proc/meminfo` shows GBs consumed; `ps -eo rss,comm --sort=-rss | head -10` shows KVM processes with low RSS (the memory is in kernel slab, not process RSS).

Note the leak is **invisible in `/proc/slabinfo`** — only ~1.2 GB of 8.5 GB was accounted there, because allocations >8 KB bypass slab caches via `__kmalloc_large_node` and go to the page allocator while still being charged to `SUnreclaim`. To identify such a leaker, use ftrace: enable `events/kmem/kmalloc` with filter `bytes_req > 8192` and `options/stacktrace`, then match allocated pointers against `kfree` over a window to separate leaked from in-flight allocations.

Recovery: cleanly shut down all VMs (`qm shutdown 200 201 202 --timeout 60`), reboot the host, verify slab is sane (`grep -E "^Slab|SUnreclaim" /proc/meminfo` should be <500 MB), then bring VMs back up.

Detection: a PrometheusRule (`proxmox-host-alerts.yaml` in `monitoring-config/`) fires at 4 GB SUnreclaim (warning) and 10 GB (critical). Prometheus scrapes the host node-exporter at `10.0.1.135:9100`.

**Namespace pod security**

Talos enforces pod security. Several namespaces require `pod-security.kubernetes.io/enforce: privileged`:
- `metallb-system` — speaker pod
- `local-path-storage` — helper pod (hostPath volumes)
- `monitoring` — node-exporter (hostNetwork / hostPID / hostPath)
