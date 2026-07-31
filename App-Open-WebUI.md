# Open WebUI

| | |
|---|---|
| Namespace | `open-webui` |
| URL | `https://chat.lab.ryantaylor.tech` |
| Image | `ghcr.io/open-webui/open-webui:0.11.0` |
| Backend | [Ollama](LXC-Ollama) on CT 170 (`OLLAMA_BASE_URL=http://10.0.1.170:11434`) |
| Storage | 5Gi PVC on `local-path` at `/app/backend/data` |
| Resources | req `cpu 200m / mem 1Gi`, lim `cpu 2 / mem 2Gi` |
| Secrets | `WEBUI_SECRET_KEY` via KSOPS |

Chat UI for the local LLM running on CT 170. Part of the Local LLM project —
see `PLAN.md` in the main repo for the full design.

## Auth

`authentik-forwardauth` middleware gates the route at the Traefik layer, same
as [whoami](App-whoami). On top of that, Open WebUI itself is configured with
`WEBUI_AUTH_TRUSTED_EMAIL_HEADER=X-authentik-email` and
`WEBUI_AUTH_TRUSTED_NAME_HEADER=X-authentik-name` so it auto-provisions/logs
in from Authentik's forwarded headers, instead of showing its own separate
login screen on top of the SSO gate.

## Known gotcha: resource limits had to be revised up

The original resource plan (`100m/512Mi` request, `1/1Gi` limit) OOMKilled
(exit 137) on first boot, partway through downloading and loading the
default embedding model (`sentence-transformers/all-MiniLM-L6-v2`, backed by
PyTorch — real baseline memory footprint beyond what a pre-implementation
guess accounted for). Revised to `200m/1Gi` request, `2/2Gi` limit.

The retry succeeded because the partially-downloaded model files were
already cached on the PVC from the crashed attempt — the second boot didn't
need to re-download anything.

This surfaced alongside an unrelated but more serious issue:
[local-path-provisioner](App-Local-Path-Provisioner) was chronically
OOMKilling on its own too-tight memory limit, which blocked the PVC from
binding at all until that was fixed first.
