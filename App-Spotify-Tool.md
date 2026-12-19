# Spotify Tool

Custom Spotify library manager: artist-playlist ↔ liked-songs two-way sync, a combined-playlist builder, library browsing, and MP3 playlist downloads (320kbps, via yt-dlp). Moved in from a standalone `~/Code/spotify-tool` repo, which previously ran by hand on a single LXC.

| | |
|---|---|
| Namespace | `spotify-tool` |
| URL | `https://spotify.lab.ryantaylor.tech` |
| Source | `apps/spotify-tool/` (`web/` — Node/Express + React; `downloader/` — Python/FastAPI, ytmusicapi + yt-dlp + ffmpeg) |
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
   └── internal HTTP ──► downloader pod (FastAPI + ytmusicapi + yt-dlp + ffmpeg)
                             no IngressRoute, ClusterIP only
                             jobs + zips: 15Gi local-path PVC at /downloads
```

Same split as [[App-Music-Bot]]'s bot+Lavalink: the always-on `web` image stays small (plain Node), while the Python/ffmpeg/yt-dlp dependency chain — only exercised when someone downloads a playlist — lives in its own image and Deployment. `web` proxies `/api/downloads/*` requests to `downloader` over cluster-internal DNS (`downloader.spotify-tool.svc.cluster.local:8000`) and streams the resulting zip straight back to the browser.

## Downloads

The downloader never talks to Spotify. Since the Feb 2026 Web API changes, app-only (client-credentials) tokens can't read playlist contents and spotdl's shared client is permanently rate-limited, so spotdl was dropped. Instead:

1. `web` fetches the playlist's tracks with the logged-in user's token and POSTs `{title, artists, album, durationMs}[]` to the downloader as a job.
2. The downloader runs one job at a time, 4 tracks in parallel within it (`TRACK_CONCURRENCY`; a track takes ~10s to download and ~10s to encode, so serial was ~23s/track). yt-dlp spawns a ~300MB Deno process per video to solve YouTube's JS challenges, so URL extraction is capped at 2 (`EXTRACT_CONCURRENCY`): 4 at once OOMKilled the pod at 1Gi. Don't cap Deno with `--max-old-space-size`; the solver crashes and YouTube returns 403. Per track: YouTube Music search per track (`ytmusicapi`, top 5 song results, then top 5 videos; a result must match one of the Spotify artists and be within ±10s of the Spotify duration, otherwise the track is reported as missed), `yt-dlp` download (Deno is copied into the image as yt-dlp's JS runtime), ffmpeg → 320k MP3, ID3v2.3 + ID3v1 tags via `mutagen`: title, artist, album, album artist, release date, track number (album position, `n/total`), disc, ISRC, and the 640px Spotify album cover. `web` sends these with each track, and the downloader fetches the cover from `i.scdn.co`. The source is YouTube's best non-Premium stream, usually ~125kbps Opus, so 320k adds no fidelity. Loud masters decode to peaks above 0dBFS (Numb: +1.8dB, ~43k samples over) that YouTube's own player hides by lowering volume but other players clip. Each track is measured with `astats` and turned down just enough to peak at -1dBFS before encoding.
3. Zipped with `ZIP_STORED` (MP3 is already compressed), deleting each MP3 as it's added so disk use never doubles. Unmatched tracks are listed in `failed.txt` inside the zip.

The UI has a downloads menu next to the user avatar: per-job progress bar, current track, missed-track count, and a **Save zip** link once finished. Jobs are scoped per Spotify user.

**Storage.** Jobs live on the 15Gi `spotify-tool-downloads` PVC at `/downloads`, one directory per job with a `job.json`, so state survives pod restarts (jobs that were mid-flight become errors). local-path doesn't enforce PVC sizes and shares the node's disk, so the downloader enforces limits itself: a new job is refused if current usage plus ~10MB/track would exceed `MAX_STORAGE_GB` (15), or would leave less than `MIN_FREE_GB` (5) free on the node. Finished and failed jobs are deleted after `RETENTION_DAYS` (3), checked hourly.

## Paste tracks

**Paste tracks** on a playlist takes `Title - Artist, Artist` lines, the same format **Copy track list** produces, and matches each one to an exact Spotify track. `POST /api/search/match` handles up to 25 lines per request, 3 searches at a time, retrying when Spotify returns 429 with `Retry-After`. The modal sends 10 lines per request so rows fill in as they're matched.

How a line is matched (`backend/src/services/trackMatcher.ts`):
- The line splits on its **last** ` - `, so `Old Town Road - Remix - Lil Nas X` keeps the `- Remix`.
- It searches `track:"<base title>" artist:"<first artist>"`. A field search containing ` - ` returns nothing, so the base title is the part before the first ` - `. If there's no exact hit, it falls back to a plain-text search.
- A candidate is kept only if one of its artists appears in the line. It's **matched** if the normalized titles are equal (case, punctuation, accents and `feat.` credits ignored) *and* its version tags (remix, live, acoustic, remaster, sped up, karaoke, …, from the track or album name) agree with the line's tags in both directions. Anything else is **check** (highlighted, with a dropdown of up to 5 alternatives), and no artist match means **not found**.
- Ties go to Spotify's own result order. Popularity was removed from the API in Feb 2026, and Spotify's ordering still reflects it. When an explicit and a clean version share a title and album, the explicit one wins.
- A bare title matches the version with exactly that name. For example, `Hey Jude - The Beatles` picks the *Love* version, because Spotify names the original `Hey Jude - Remastered 2015`. Exported lists carry the full name, so they round-trip exactly.

Tracks already in the playlist, and duplicates within the paste, are skipped. No LLM is involved.

## Why one container for `web`

The original app ran the Vite dev server and the Express API as two separate processes on one LXC. In the container build, the frontend is compiled to static assets and the Express backend serves them directly (`express.static` + an SPA-fallback route for client-side routing), so `web` is a single image/pod instead of two.

## Secrets

| Secret | Namespace | SOPS source | Content |
|---|---|---|---|
| `spotify-tool-secret` | `spotify-tool` | `spotify-tool-config/spotify-tool-secret.sops.yaml` | `spotify-client-id`, `spotify-client-secret`, `session-secret` |

`spotify-tool-config` (namespace + secret) deploys at sync-wave 27, `spotify-tool` (web + downloader Deployments/Services, IngressRoute) at wave 28.

### Spotify app

Uses its own Spotify app, **not** [[App-Music-Bot]]'s grandfathered one, so it's subject to the Feb 2026 Web API changes (playlist `tracks`→`items`, `/playlists/{id}/items`, `/me/library` for save/remove/contains, search `limit` ≤ 10). `SpotifyService` normalizes responses back to the old shapes so routes and the frontend didn't need to change. Redirect URI `https://spotify.lab.ryantaylor.tech/api/auth/callback` is registered on it in the Developer Dashboard.

## CI/CD

`.github/workflows/spotify-tool.yaml` uses `dorny/paths-filter` so `build-web` only runs for `apps/spotify-tool/web/**` and `build-downloader` only for `apps/spotify-tool/downloader/**` (both on workflow changes). Before 2026-12-17 both jobs ran on every push, and since the downloader build isn't reproducible, a web-only change rolled the downloader pod and killed running downloads. Each job pushes `:latest` and `:<sha>` tags to GHCR. ArgoCD Image Updater watches both tags' digests (`spotify-tool`'s `application.yaml` lists both images under `argocd-image-updater.argoproj.io/image-list`). The app must also be listed in the `ImageUpdater` CR (`argocd-image-updater-config/image-updater.yaml`); it was missing until 2026-12-17, so the annotations did nothing and new images needed a manual `rollout restart`.

## Known Gotchas

**Downloader needs a writable `$HOME`.** yt-dlp and ytmusicapi cache under `~`. The container runs as `nobody`, whose home (`/nonexistent`) isn't writable, so the Dockerfile sets `ENV HOME=/tmp`. That space is covered by a 1Gi `ephemeral-storage` limit.

**Secret shipped with `REPLACE_ME` placeholders (fixed 2026-12-17).** The initial deploy committed placeholder client credentials, so login redirected to Spotify with `client_id=REPLACE_ME` and got a 400 response.

**Pre-existing strict-mode TypeScript errors surfaced by containerizing** — the original repo only ever ran `tsx watch` (esbuild-based, doesn't type-check) or Vite's dev server, never `tsc`/`vite build` for real. Once the Docker build started running actual production builds, two backend implicit-`any` errors (`artists.ts`, `combined.ts`) and two frontend unused-import errors (`Login.tsx`, `services/api.ts`) failed the build. Fixed inline — small, pre-existing issues, unrelated to the migration itself.

**better-sqlite3 on Alpine** — needs `python3 make g++` present during `npm ci` to compile its native addon (no musl-linked prebuild for this version). The final image installs those build tools rather than deleting them afterward — `apk del g++` also pulls `libstdc++`, which the compiled `.node` addon needs at runtime.

## Out of Scope (v1)

- MP3 downloads are not authenticated by the `downloader` service itself — it's ClusterIP-only and trusts `web` (which does hold the session auth) as its only caller.
- No horizontal scaling — both `web`'s SQLite/PVC and `downloader`'s RWO PVC and in-process job queue assume a single replica, same assumption the original single-host app made.
