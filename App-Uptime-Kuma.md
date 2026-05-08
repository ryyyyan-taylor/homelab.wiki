# Uptime Kuma

| | |
|---|---|
| Version | 1.23.16 |
| Namespace | `uptime-kuma` |
| Image | `louislam/uptime-kuma:1.23.16` |
| URL | `https://uptime.lab.ryantaylor.tech` |
| Auth | Built-in (set admin account on first visit) |
| Storage | 2Gi PVC on `local-path` at `/app/data` (SQLite) |

Synthetic uptime monitoring for all homelab services. Auth is Uptime Kuma's own login — no Authentik forward-auth. Status pages are publicly accessible.
