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
| Cluster RBAC | `open-webui-cluster-reader` ServiceAccount, read-only |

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

## Read-only Kubernetes tool

A dedicated `open-webui-cluster-reader` ServiceAccount + ClusterRole
(`rbac.yaml`) is bound to this Deployment — `get`/`list`/`watch` only, on
`pods`, `pods/log`, `events`, `nodes`, `namespaces`, `services`,
`deployments`, `replicasets`, `statefulsets`, `daemonsets`. No `secrets`
(read exposes decoded values, not just metadata), no write/exec/port-forward
verbs anywhere. Verified directly with `kubectl auth can-i --as=...` before
trusting it: allowed calls all returned yes, `get secrets`/`delete
pods`/`create pods/exec` all returned no.

An Open WebUI "Tool" (`kubernetes/apps/platform/open-webui/tools/
k8s-readonly.py` in the main repo — kept there for version control even
though deployment itself is a manual paste into Workspace → Tools, since
Open WebUI stores Tools in its own DB, not a k8s manifest) exposes
`list_pods`, `get_pod_logs`, `list_events`, `get_workload_status` to the
model, backed by the `kubernetes` Python client using in-cluster auth.
Output is hard-capped (log tail ≤500 lines/≤8000 chars, item lists ≤100) so
one tool call can't flood a small model's context.

### Gotcha: `qwen2.5-coder:3b` doesn't reliably do native tool calls

First attempt just displayed the model's intended call as a formatted JSON
code block in the chat instead of actually invoking the tool — right
function name, right arguments, never executed. Diagnosed by calling
Ollama's `/api/chat` directly with a `tools` payload for both candidate
models:

- `qwen2.5-coder:3b` → response has **no `tool_calls` field at all**, just
  `content` shaped like the expected JSON (wrapped in a markdown fence).
  `ollama show qwen2.5-coder:3b` lists "tools" as a capability, but the
  model doesn't reliably honor Ollama's structured tool-call protocol in
  practice — it pattern-matches what tool-call output *looks like* without
  actually triggering Ollama's parser.
- `qwen2.5:3b` (general-purpose, not the coder variant) → genuine
  `tool_calls` array, empty `content`, correct function name and arguments.

**Fix:** use `qwen2.5:3b`, not `qwen2.5-coder:3b`, as the base model for
any Open WebUI "Model" preset that needs real tool-calling (e.g.
`k8s-assistant`, wrapping this tool). Makes sense in hindsight — this needs
instruction-following/tool-use, not code generation. Keep the coder variant
for [Aider](LXC-Ollama#aider--local-coding-assistant), which doesn't depend
on this protocol at all.
