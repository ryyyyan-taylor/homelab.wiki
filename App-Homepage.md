# Homepage

| | |
|---|---|
| Version | v0.10.9 |
| Namespace | `homepage` |
| Image | `ghcr.io/gethomepage/homepage:v0.10.9` |
| URL | `https://lab.ryantaylor.tech` (apex) |
| Auth | None — internal-only via Tailscale |
| Config | ConfigMap `homepage-config` — settings, services, widgets, kubernetes config |

## TLS

The apex domain (`lab.ryantaylor.tech`) is not covered by the wildcard cert. A separate `Certificate` resource (`apex-lab-tls`) lives in the `homepage` namespace; the IngressRoute references it via `tls.secretName: apex-lab-tls`.

## Kubernetes Integration

ClusterRole `homepage` via in-cluster ServiceAccount — reads nodes, pods, and deployments to power the Kubernetes widget (CPU/memory display via [metrics-server](App-Metrics-Server)).

## Widgets

| Widget | Config |
|---|---|
| Minecraft | `type: minecraft, url: udp://10.0.1.152:25565` — shows server status + player count |

## Known Gotchas

**Apex cert + cert-manager Cloudflare bug**

cert-manager v1.16 Cloudflare bug prevents apex + wildcard sharing SANs. The apex cert is its own `Certificate` resource in the `homepage` namespace.
