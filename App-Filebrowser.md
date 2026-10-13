# Filebrowser

| | |
|---|---|
| Namespace | `filebrowser` |
| Image | `ghcr.io/gtsteffaniak/filebrowser:2.0.0-stable` (FileBrowser Quantum — maintained fork of the original `filebrowser/filebrowser`, which was archived 2026-09-01) |
| URL | `https://files.lab.ryantaylor.tech` |
| Auth | `noauth` mode — no login, LAN/Tailscale-only, no Authentik forward-auth |
| Storage | 5Gi PVC on `local-path`, mounted at `/home/filebrowser/data` |

Quick drag-and-drop web file manager — upload from one device, download from another (phone, tablet, laptop) on the home network. Supports folders. Files persist on the PVC across pod restarts.

Config lives in the `filebrowser-config` ConfigMap; an initContainer copies it into the PVC and creates the `files`/`tmp` subdirectories on each pod start, since Quantum expects its config at a fixed path inside the data volume and requires the configured source path to already exist.

**Gotcha:** the configured source is named `home`, not `files` — naming it `files` collides with the app's fixed `/files` route prefix and breaks uploads ("no source provided") because the single-source auto-redirect becomes a no-op navigation. Also, a ConfigMap-only edit doesn't change the Deployment's pod template, so restart the pod manually (`kubectl delete pod -n filebrowser -l app=filebrowser`) after changing `config.yaml` for it to take effect.

Intentionally no authentication — this app is not exposed outside the LAN/Tailscale network, so network isolation is the access control instead of a login.
