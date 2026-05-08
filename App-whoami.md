# whoami (SSO Smoke Test)

| | |
|---|---|
| Namespace | `whoami` |
| URL | `https://whoami.lab.ryantaylor.tech` |
| Image | `traefik/whoami:latest` |
| Middleware | `authentik-forwardauth` (Traefik namespace, cross-namespace reference) |

Lightweight test app that echoes HTTP request headers. Used to verify the end-to-end SSO chain:

**Traefik → Authentik forward-auth → authenticated response with `X-Authentik-*` headers**

Hitting `https://whoami.lab.ryantaylor.tech` unauthenticated should redirect to Authentik login. After login, the response should include `X-Authentik-Username` and related headers.
