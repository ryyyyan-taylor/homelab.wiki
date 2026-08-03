# Secrets & Keys

All secrets are SOPS-encrypted with age. Never commit plaintext secrets.

## Key Locations

| Secret | Location | Notes |
|---|---|---|
| Age private key (local) | `~/.config/sops/age/keys.txt` | Used to encrypt/decrypt all SOPS files |
| Age public key | `age1pht0t0fr9gr8tf2vqm5y4s8lrg6g2xtql5m2xgzm4lv38mhaqfsslekwsa` | Recorded in `.sops.yaml` |
| Age private key (in-cluster) | `argocd/ksops-age-key` Secret | Mounted into ArgoCD repo-server KSOPS sidecar |
| Cloudflare API token | `cert-manager-config/cloudflare-token.sops.yaml` | DNS-01 challenge for cert-manager |
| Talos secrets | `kubernetes/talos/secrets.sops.yaml` | Cluster bootstrap secrets |
| Authentik secrets | `authentik-config/authentik-secrets.sops.yaml` | `secret-key` + postgres passwords |
| Grafana/Prometheus secrets | `monitoring-config/monitoring-secrets.sops.yaml` | Grafana admin password |
| Alertmanager config | `monitoring-config/alertmanager-config.sops.yaml` | ntfy token + routing |
| Dash SSH key | `dash/dash-ssh` Secret (not in repo — create manually) | SSH private key for Shell tab terminal connections; optional — pod starts without it |
| Music bot secrets | `music-bot-config/music-bot-secret.sops.yaml` | Lavalink password, Spotify Client ID/Secret + refresh token, Discord bot token/guild ID |

## SOPS Pattern

`.sops.yaml` at the repo root configures automatic encryption. All files matching `**/*.sops.yaml` are encrypted with the age public key above.

## KSOPS (In-Cluster Decryption)

KSOPS runs as a sidecar on the ArgoCD repo-server. It decrypts SOPS secrets during Kustomize builds using the age private key from `argocd/ksops-age-key`.

KSOPS only works in Kustomize-sourced apps. For Helm apps, deploy a companion Kustomize app at a lower sync-wave to create the Secret, then reference it via `secretKeyRef` in Helm values.
