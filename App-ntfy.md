# ntfy

| | |
|---|---|
| Version | v2.11.0 |
| Namespace | `ntfy` |
| Image | `binwiederhier/ntfy:v2.11.0` |
| URL | `https://ntfy.lab.ryantaylor.tech` |
| Auth | ntfy built-in (`auth-default-access: deny-all`) |
| Storage | 2Gi PVC on `local-path` at `/var/lib/ntfy` |

Push notification broker. Receives alerts from Alertmanager and forwards them to the phone app.

Intentionally NOT behind Authentik forward-auth — Alertmanager and the phone app use ntfy tokens directly.

## Post-Deploy Setup (run once)

```bash
# Create admin user (for web UI)
kubectl exec -n ntfy deploy/ntfy -- ntfy user add --role=admin <username>

# Create publisher token for Alertmanager
kubectl exec -n ntfy deploy/ntfy -- ntfy token add <username>

# Grant subscriber access (phone app)
kubectl exec -n ntfy deploy/ntfy -- ntfy access <username> homelab-alerts read-write
```

## Alertmanager Integration

Alertmanager sends to `http://ntfy.ntfy.svc.cluster.local/homelab-alerts` (topic `homelab-alerts`).
