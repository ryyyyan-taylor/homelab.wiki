# ArgoCD

| | |
|---|---|
| Namespace | `argocd` |
| URL | `https://argocd.lab.ryantaylor.tech` |
| Bootstrap | `kubectl apply -f kubernetes/bootstrap/` |
| App config | `kubernetes/apps/` (app-of-apps via `root-app.yaml`) |

## Architecture

App-of-apps pattern: `root-app.yaml` points ArgoCD at `kubernetes/apps/platform/`, which contains one Application per service. Each Application carries an `argocd.argoproj.io/sync-wave` annotation controlling rollout order (see [Platform Overview](Platform-Overview)).

## KSOPS

The ArgoCD repo-server runs a KSOPS sidecar that decrypts SOPS-encrypted secrets during Kustomize builds. The age private key is mounted from the `argocd/ksops-age-key` Secret.

## Known Gotchas

**ArgoCD v2.14.x + Kubernetes 1.36**

ArgoCD v2.14.x schema doesn't include `terminatingReplicas` (added in k8s 1.36). Add `ignoreDifferences` with `jqPathExpressions: [.status.terminatingReplicas]` on Deployment and StatefulSet resources to prevent permanent OutOfSync.

**Global ignoreDifferences for StatefulSets**

App-level `ignoreDifferences.jqPathExpressions` is insufficient when global argocd-cm customizations are not set. For cluster-wide fixes (e.g. Loki StatefulSet fields), add to `resource.customizations.ignoreDifferences.apps_StatefulSet` in `argocd-cm` (bootstrap).
