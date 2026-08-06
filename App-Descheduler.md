# descheduler

| | |
|---|---|
| Version | 0.36.0 (chart) |
| Namespace | `kube-system` |
| Helm repo | `https://kubernetes-sigs.github.io/descheduler/` |
| Mode | `CronJob`, every 10 minutes (chart default is every 2 minutes — too chatty for a 3-node cluster) |
| Purpose | Rebalances pods across worker nodes when scheduling drifts out of balance |

## Why it's here

Added after the 2026-08-05/06 incident: ArgoCD had packed 38 pods (90% memory requests) onto `talos-qif-ocq` while its sibling worker `talos-2q4-izc` sat at 13 pods (48%). Kubernetes never rebalances pods once they're running — the scheduler only makes a placement decision once, at creation time — so a skew like this persists indefinitely until something actively moves pods. That skew, combined with a separate [Talos VM ballooning bug](Talos-Cluster#known-gotchas), pushed the overloaded worker into real memory exhaustion and a cascading crash loop.

## Policy

- **`LowNodeUtilization`** — evicts pods from nodes above 50% cpu/memory/pod-count utilization, targeting nodes below 20%.
- **`RemovePodsHavingTooManyRestarts`** — evicts pods with >100 restarts, in case a fresh node placement clears a stuck crash loop.
- **`RemoveDuplicates`**, **`RemovePodsViolatingNodeAffinity/Taints/InterPodAntiAffinity/TopologySpreadConstraint`** — standard cleanup, chart defaults.
- **`nodeFit: true`** on the `DefaultEvictor` — refuses to evict a pod unless it can actually be rescheduled somewhere else.
- Capped at 3 evictions per node and 5 per namespace per run, to limit blast radius.

## Known Gotchas

**PVC pods are intentionally left protected**

The chart default enables the `PodsWithPVC` eviction protection, and this is kept as-is. This cluster's `local-path` PVCs are node-pinned (`WaitForFirstConsumer` + `rancher.io/local-path` host-path provisioner) — evicting a pod like `authentik-postgresql`, `prometheus`, `grafana`, `loki`, `ntfy`, `semaphore`, `uptime-kuma`, or `open-webui` would just bounce it straight back to the same node for nothing, with a pointless restart in between.

**DaemonSet pods**

Flannel, kube-proxy, and metallb-speaker are DaemonSets — descheduler can technically evict them, but the DaemonSet controller just recreates the pod on the exact same node, so it's a harmless no-op (aside from resetting the restart counter).
