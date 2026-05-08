# Talos Cluster

## VMs

| VM ID | Hostname | IP | Role | vCPU | RAM | Disk |
|---|---|---|---|---|---|---|
| 200 | `talos-cp-200` | `10.0.1.200` | control-plane | 2 | 4 GB | 40 GB on `hdd` |
| 201 | `talos-wk-201` | `10.0.1.201` | worker | 4 | 6 GB | 60 GB on `hdd` |
| 202 | `talos-wk-202` | `10.0.1.202` | worker | 4 | 6 GB | 60 GB on `hdd` |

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

**Control plane memory**

Do not use memory ballooning on the control-plane VM. When ballooned to the floor (2 GB) under kube-prometheus-stack load, kube-apiserver OOMs in a Go runtime crash loop. Set `dedicated = 4096` (no `floating`) in Terraform.

**Namespace pod security**

Talos enforces pod security. Several namespaces require `pod-security.kubernetes.io/enforce: privileged`:
- `metallb-system` — speaker pod
- `local-path-storage` — helper pod (hostPath volumes)
- `monitoring` — node-exporter (hostNetwork / hostPID / hostPath)
