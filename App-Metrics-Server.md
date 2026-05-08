# metrics-server

| | |
|---|---|
| Version | 3.12.2 (chart) |
| Namespace | `kube-system` |
| Helm repo | `https://kubernetes-sigs.github.io/metrics-server/` |
| Purpose | Serves `metrics.k8s.io/v1beta1` — enables `kubectl top nodes/pods` and Homepage kubernetes widget |

## Known Gotchas

**Talos kubelet TLS**

Talos kubelet TLS certs are signed by the Talos CA. metrics-server must use `--kubelet-insecure-tls` to skip cert verification when scraping kubelet.
