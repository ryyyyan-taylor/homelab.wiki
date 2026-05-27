# Semaphore

| | |
|---|---|
| Version | 16.2.2 (chart) |
| Namespace | `semaphore` |
| Helm repo | `https://semaphoreui.github.io/charts` |
| URL | `https://semaphore.lab.ryantaylor.tech` |
| Database | BoltDB (embedded), 5Gi PVC on `local-path` |
| Persistence | 5Gi PVC on `local-path` (task working directories) |
| Auth | Authentik OIDC (primary) + local `semaphore-admin` break-glass account |
| OIDC provider | `authentik` — discovery via `https://authentik.lab.ryantaylor.tech/application/o/semaphore/` |
| OIDC redirect | `https://semaphore.lab.ryantaylor.tech/api/auth/oidc/authentik/redirect` |
| Secrets | `semaphore/semaphore-secrets` (SOPS: `semaphore-config/semaphore-secrets.sops.yaml`) |
| Secret keys | `admin-username`, `admin-password`, `admin-email`, `admin-fullname`, `oidc-providers` |
| IngressRoute | `semaphore-config/ingressroute.yaml` — deployed at wave 21 before Helm pods start |
| Sync waves | `semaphore-config` wave 21, `semaphore` wave 22 |

## Architecture

Semaphore is deployed as a Helm chart with two companion ArgoCD apps:

- **`semaphore-config`** (wave 21, Kustomize): deploys the `semaphore-secrets` Secret via KSOPS and the Traefik IngressRoute.
- **`semaphore`** (wave 22, Helm): deploys the Semaphore chart, which reads `semaphore-secrets` for admin bootstrap and OIDC config.

The Helm chart uses `strategy: Recreate` since both PVCs are `ReadWriteOnce`.

## Authentication

Login is via Authentik OIDC. The `semaphore-admin` local account exists as a break-glass fallback — it is not used for day-to-day access.

The `SEMAPHORE_OIDC_PROVIDERS` environment variable is injected from the `oidc-providers` key of `semaphore-secrets` and contains a JSON object pointing to the Authentik OIDC provider at `https://authentik.lab.ryantaylor.tech/application/o/semaphore/`.

**Authentik setup required:**
- Provider: OAuth2/OpenID Connect, confidential client
- Application slug: `semaphore`
- Redirect URI: `https://semaphore.lab.ryantaylor.tech/api/auth/oidc/authentik/redirect`
- Scopes: `openid`, `profile`, `email`
