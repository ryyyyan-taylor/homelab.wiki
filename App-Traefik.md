# Traefik

| | |
|---|---|
| Version | v34.4.0 (chart) |
| Namespace | `traefik` |
| Helm repo | `https://traefik.github.io/charts` |
| External IP | `10.0.1.210` (MetalLB VIP) |
| Dashboard | `https://traefik.lab.ryantaylor.tech` |
| Entrypoints | `web` (:80, redirects to HTTPS), `websecure` (:443) |
| TLS | Default TLSStore set to wildcard cert — all IngressRoutes use `tls: {}` |
| Cross-namespace IngressRoutes | Enabled (`allowCrossNamespace: true`) |

## TLS

The default TLSStore in the `traefik` namespace is set to the wildcard cert Secret (`traefik/wildcard-lab-ryantaylor-tech-tls`). All IngressRoutes simply specify `tls: {}` and inherit it automatically.

## Forward Auth (Authentik)

Authentik forward-auth is exposed via a Traefik Middleware (`authentik-forwardauth` in the `traefik` namespace). Services opt in by referencing this middleware in their IngressRoute. Cross-namespace references are enabled.

## Known Gotchas

**Chart v34 redirect syntax change**

Chart v34 removed `ports.web.redirectTo`. Use `ports.web.redirections.entryPoint` instead.
