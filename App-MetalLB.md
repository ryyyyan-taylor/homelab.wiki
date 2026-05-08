# MetalLB

| | |
|---|---|
| Version | v0.14.8 |
| Namespace | `metallb-system` |
| Helm repo | `https://metallb.github.io/metallb` |
| Mode | L2 |
| VIP | `10.0.1.210/32` |

Provides the single LoadBalancer IP used by Traefik as its ingress entrypoint.

## Known Gotchas

**Talos pod security**

Talos requires `pod-security.kubernetes.io/enforce: privileged` on the `metallb-system` namespace for the speaker pod to run.
