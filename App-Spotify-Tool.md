# Spotify Tool

Custom Spotify library manager: artist-playlist ↔ liked-songs two-way sync, a combined-playlist builder, library browsing, and MP3 playlist downloads (320kbps, via spotdl). Moved in from a standalone `~/Code/spotify-tool` repo, which previously ran by hand on a single LXC.

| | |
|---|---|
| Namespace | `spotify-tool` |
| URL | `https://spotify.lab.ryantaylor.tech` |
| Source | `apps/spotify-tool/` (`web/` — Node/Express + React; `downloader/` — Python/spotdl/ffmpeg) |
| `web` image | `ghcr.io/ryyyyan-taylor/homelab-spotify-tool-web` |
| `downloader` image | `ghcr.io/ryyyyan-taylor/homelab-spotify-tool-downloader` |

## Architecture

```
Browser
   │  HTTPS
   ▼
web pod (Express API + built React SPA, one container)
   │  session/token storage: SQLite on a 512Mi local-path PVC
   │
   ├── Spotify Web API (user OAuth — library/playlist read+write)
   │
   └── internal HTTP ──► downloader pod (FastAPI + spotdl + ffmpeg)
                             no IngressRoute, ClusterIP only
                             scratch space: pod's ephemeral /tmp
```

Same split as [[App-Music-Bot]]'s bot+Lavalink: the always-on `web` image stays small (plain Node), while the Python/ffmpeg/spotdl dependency chain — only exercised when someone downloads a playlist — lives in its own image and Deployment. `web` proxies `/api/downloads/*` requests to `downloader` over cluster-internal DNS (`downloader.spotify-tool.svc.cluster.local:8000`) and streams the resulting zip straight back to the browser.

## Why one container for `web`

The original app ran the Vite dev server and the Express API as two separate processes on one LXC. In the container build, the frontend is compiled to static assets and the Express backend serves them directly (`express.static` + an SPA-fallback route for client-side routing), so `web` is a single image/pod instead of two.

## Secrets

| Secret | Namespace | SOPS source | Content |
|---|---|---|---|
| `spotify-tool-secret` | `spotify-tool` | `spotify-tool-config/spotify-tool-secret.sops.yaml` | `spotify-client-id`, `spotify-client-secret`, `session-secret` |

`spotify-tool-config` (namespace + secret) deploys at sync-wave 27, `spotify-tool` (web + downloader Deployments/Services, IngressRoute) at wave 28.

### Spotify app (reused, not new)

Reuses the same grandfathered pre-2024 Spotify app as [[App-Music-Bot]] — see that page's "Why two different Spotify auth paths" section for why a new app doesn't work (newer apps' Development Mode 403s on playlist/library endpoints even with a valid user token).

One manual, one-time step: add `https://spotify.lab.ryantaylor.tech/api/auth/callback` as a redirect URI on that app in the Spotify Developer Dashboard. `spotify-client-id`/`spotify-client-secret` are the same values already in `music-bot-secret` — set them here too with `sops edit kubernetes/apps/platform/spotify-tool-config/spotify-tool-secret.sops.yaml` (`session-secret` is pre-filled with a random value; no need to touch it).

## CI/CD

`.github/workflows/spotify-tool.yaml` has two jobs, each triggered by its own subtree — `build-web` on `apps/spotify-tool/web/**`, `build-downloader` on `apps/spotify-tool/downloader/**` — pushing `:latest` and `:<sha>` tags for both images to GHCR. ArgoCD Image Updater watches both tags' digests (`spotify-tool`'s `application.yaml` lists both images under `argocd-image-updater.argoproj.io/image-list`).

## Known Gotchas

**`spotdl` needs a writable `$HOME`** — it caches config/auth state at `~/.spotdl`. The `downloader` container runs as `nobody`, whose default home (`/nonexistent`) isn't writable, which broke every `spotdl` invocation including `spotdl --version`. Fixed by setting `ENV HOME=/tmp` in `downloader/Dockerfile` — `/tmp` is already this service's scratch space and is writable by any user.

**Pre-existing strict-mode TypeScript errors surfaced by containerizing** — the original repo only ever ran `tsx watch` (esbuild-based, doesn't type-check) or Vite's dev server, never `tsc`/`vite build` for real. Once the Docker build started running actual production builds, two backend implicit-`any` errors (`artists.ts`, `combined.ts`) and two frontend unused-import errors (`Login.tsx`, `services/api.ts`) failed the build. Fixed inline — small, pre-existing issues, unrelated to the migration itself.

**better-sqlite3 on Alpine** — needs `python3 make g++` present during `npm ci` to compile its native addon (no musl-linked prebuild for this version). The final image installs those build tools rather than deleting them afterward — `apk del g++` also pulls `libstdc++`, which the compiled `.node` addon needs at runtime.

## Out of Scope (v1)

- MP3 downloads are not authenticated by the `downloader` service itself — it's ClusterIP-only and trusts `web` (which does hold the session auth) as its only caller.
- No horizontal scaling — both `web`'s SQLite/PVC and `downloader`'s in-memory download-progress map assume a single replica, same assumption the original single-host app made.
