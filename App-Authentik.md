# Authentik

| | |
|---|---|
| Version | 2026.2.2 (chart + app) |
| Namespace | `authentik` |
| Helm repo | `https://charts.goauthentik.io` |
| URL | `https://authentik.lab.ryantaylor.tech` |
| Database | Bundled PostgreSQL (bitnami subchart), 8 Gi PVC on `local-path` |
| Cache | Bundled Redis (no persistence) |
| Secrets | `authentik/authentik-secrets` (SOPS: `authentik-config/authentik-secrets.sops.yaml`) |
| Secret keys | `secret-key`, `postgresql-password`, `postgresql-postgres-password` |
| Secret injection | `global.env` with `valueFrom.secretKeyRef`; postgres subchart uses `postgresql.auth.existingSecret` |
| IngressRoute | `authentik-config/ingressroute.yaml` — deployed at wave 7 before Helm pods start |

## Forward Auth

Authentik's embedded outpost (Go router on port 9000 inside the server pod) handles forward-auth for Traefik. The middleware is defined in the `traefik` namespace and referenced cross-namespace.

Forward-auth URL format: `.../outpost.goauthentik.io/auth/traefik`

## Known Gotchas

**Forward-auth path change (2026.x)**

Authentik 2026.x changed the Traefik forward-auth path from `/auth/tr` → `/auth/traefik`. The middleware address must end in `/outpost.goauthentik.io/auth/traefik`.

**ArgoCD ignoreDifferences (k8s 1.36)**

ArgoCD v2.14.x schema doesn't include `terminatingReplicas` (added in k8s 1.36). Add `ignoreDifferences` with `jqPathExpressions: [.status.terminatingReplicas]` on Deployment and StatefulSet to prevent permanent OutOfSync.
