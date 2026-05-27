# Semaphore

| | |
|---|---|
| Version | 16.2.2 (chart) / v2.18.3 (app) |
| Namespace | `semaphore` |
| Helm repo | `https://semaphoreui.github.io/charts` |
| URL | `https://semaphore.lab.ryantaylor.tech` |
| Database | SQLite at `/var/lib/semaphore/database.sqlite` (2Gi PVC `semaphore-data`) |
| Working dirs | 5Gi PVC on `local-path` (Helm-managed, task clone dirs at `/tmp/semaphore/`) |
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

SQLite is stored on a dedicated 2Gi PVC (`semaphore-data`) mounted at `/var/lib/semaphore/`. The chart's built-in persistence PVC (`workdir`) handles task clone directories at `/tmp/semaphore/`.

## Authentication

Login is via Authentik OIDC. The `semaphore-admin` local account exists as a break-glass fallback — it is not used for day-to-day access.

The `SEMAPHORE_OIDC_PROVIDERS` environment variable is injected from the `oidc-providers` key of `semaphore-secrets` and contains a JSON object pointing to the Authentik OIDC provider at `https://authentik.lab.ryantaylor.tech/application/o/semaphore/`.

**Authentik setup required:**
- Provider: OAuth2/OpenID Connect, confidential client
- Application slug: `semaphore`
- Redirect URI: `https://semaphore.lab.ryantaylor.tech/api/auth/oidc/authentik/redirect`
- Scopes: `openid`, `profile`, `email`

## Semaphore Project Configuration

The `homelab` project (ID 1) is configured via the Semaphore API. Settings that live in the running SQLite DB (not in Git):

| Resource | Name | Notes |
|---|---|---|
| Project | `homelab` | Sources `https://github.com/ryyyyan-taylor/homelab.git`, branch `main` |
| Environment | `homelab` | `env` field: `SOPS_AGE_KEY`, `TF_VAR_proxmox_api_token`, `TF_VAR_proxmox_endpoint`, `ANSIBLE_HOST_KEY_CHECKING` |
| Inventory | `proxmox-lxcs` | File-based, path `ansible/inventory/`, SSH key = `ansible-ssh-key` |
| Key | `ansible-ssh-key` | SSH type, login `root`, private key = `~/.ssh/id_ed25519` |
| Key | `sops-age-key` | None type (unused; age key is in env var `SOPS_AGE_KEY` instead) |
| Template | Update all LXCs | Bash, `scripts/semaphore/update-all-lxcs.sh` |
| Template | Update game servers | Bash, `scripts/semaphore/update-game-servers.sh` |
| Template | Configure Proxmox host | Bash, `scripts/semaphore/configure-pve-host.sh` |

## Wrapper Scripts

Task templates use bash wrapper scripts in `scripts/semaphore/` instead of direct Ansible templates. Reasons:
1. `sops` binary is not in the Semaphore container image — `setup-sops.sh` downloads it to the persistent PVC (`/var/lib/semaphore/bin/`) on first run.
2. `community.proxmox.proxmox` dynamic inventory requires `proxmoxer` (not in Semaphore venv) — static inventory in `ansible/inventory/static.yml` is used instead.
3. Exit code mapping: ansible-playbook exits 4 when some hosts are unreachable. `update-all-lxcs.sh` maps this to 0 since game servers are expected to be stopped.

## Known Quirks

### CLI vs Server DB path mismatch

The Semaphore CLI (`semaphore user add`) ignores environment variables for the DB path when a config file exists at `/etc/semaphore/config.json`. It defaults to `$HOME/<interface>` (e.g. `/home/semaphore/0.0.0.0`) while the server uses `SEMAPHORE_DB=/var/lib/semaphore/database.sqlite`.

**If the break-glass `semaphore-admin` user is lost** (e.g. after PVC deletion), re-add it directly via Python:
```bash
kubectl exec -n semaphore <pod> -- python3 -c "
import sqlite3, bcrypt
pw = bcrypt.hashpw(b'YourPassword1!', bcrypt.gensalt()).decode()
conn = sqlite3.connect('/var/lib/semaphore/database.sqlite')
conn.execute('''INSERT INTO user (created, username, name, email, password, alert, external, admin)
               VALUES (datetime(\"now\"), \"semaphore-admin\", \"Semaphore Admin\",
                       \"your@email.com\", ?, 0, 0, 1)''', (pw,))
conn.commit(); conn.close()
"
```

Or: just use Authentik SSO to log in (OIDC creates the user automatically on first login).

### `skipSchemaValidation: true` required

The Semaphore Helm chart schema only allows `bolt`, `mysql`, and `postgres` as database types. SQLite requires `skipSchemaValidation: true` in the ArgoCD Application source. Without it, ArgoCD rejects the `type: sqlite` value.

## Dashboard Integration

The homelab dash (`dash.lab.ryantaylor.tech`) has a **Semaphore tab** that talks to Semaphore's REST API via the dash backend. The dash backend holds the Semaphore Bearer token in the `dash-semaphore` Secret (deployed by `dash-config`, wave 18).

**What the tab shows:**
- All task templates in project 1, with name, last-run status badge, and last-run timestamp
- **▶ Run** button per template — triggers the task immediately, polls `/api/semaphore/tasks/{id}` every 2 s, streams log output in a collapsible panel

**API token** — generate in Semaphore UI under **Profile → API Tokens**. Store in `dash-config/semaphore-secret.sops.yaml` (key `token`) and update KSOPS if adding for the first time. See [App-Dash](App-Dash.md) for full details.
