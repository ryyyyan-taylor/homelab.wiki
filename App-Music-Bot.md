# Discord Music Bot

Self-hosted Discord bot: paste a Spotify link, it plays the tracklist in a voice channel via Deezer audio (YouTube as fallback). Replaces the free rate-limited/feature-gated bots the friend group used before.

| | |
|---|---|
| Namespace | `music-bot` |
| Discord server | Testing server (swap `discord-guild-id` to the real server before launch) |
| Bot source | `apps/music-bot/` (discord.py + Wavelink) |
| Bot image | `ghcr.io/ryyyyan-taylor/homelab-music-bot` |
| Lavalink image | `ghcr.io/lavalink-devs/lavalink:4` |

## Architecture

```
Discord Gateway (websocket)
      │
      ▼
Bot pod (discord.py + Wavelink)  ──ws (Lavalink protocol)──►  Lavalink pod
  slash commands:                                              (LavaSrc: spotify + deezer + ytdlp)
  /play /skip /pause /resume /queue /leave                          │
      │                                    ┌─────────────────────────┼───────────────────────┐
      ▼                                    ▼                         ▼                        ▼
Spotify Web API (bot's own      Spotify Web API (LavaSrc,     Deezer (LavaSrc,          YouTube (yt-dlp,
OAuth client, playlist/         client-credentials,           dzisrc/dzsearch —         fallback only,
album track listing)            single-track links only)      real audio, primary)      when Deezer has no match)
```

Both pods run in-cluster behind a ClusterIP `Service` (`lavalink.music-bot.svc.cluster.local:2333`) — no IngressRoute, never reachable outside the cluster.

## Why two different Spotify auth paths

Spotify blocked `GET /playlists/{id}/tracks` for client-credentials (app-only) tokens in late 2024. Making the bot use a proper user-authorized OAuth token (Authorization Code flow) didn't fix it either — **new** Spotify apps get a stricter Development Mode that 403s on this endpoint even with a correctly-scoped user token. Extended Quota Mode (which lifts this) is org-only with a 250k+ MAU requirement as of May 2025 — never obtainable for a hobby project.

The fix: reuse an existing, **pre-2024 Spotify app** (grandfathered with full access, confirmed working live against the same account/endpoint that 403'd on a new app). That app's credentials now back both:
- **Lavalink's LavaSrc plugin** — client-credentials flow, used only for single-track Spotify links (still works fine, was never blocked).
- **The bot's own `SpotifyClient`** — Authorization Code flow (refresh token), used for playlist/album track listing.

## Optimistic playlist loading

`/play` on a playlist/album link:
1. Bot's `SpotifyClient` fetches the full track list fast (official API, paginated, no per-track calls — this is fast specifically because it bypasses LavaSrc's Spotify integration, whose only playlist workaround, `preferPartnerApi`, has an [unfixed upstream bug](https://github.com/topi314/LavaSrc/issues/342) doing one extra HTTP call *per track* for ISRC lookup).
2. Responds immediately with the track count.
3. Resolves each track to actual YouTube audio (`ytsearch:` query) lazily, keeping only `LOOKAHEAD` (5) tracks resolved ahead of the current one. The rest sit as cheap `(title, artist)` metadata in `player.pending` until they enter the window.

Single-track Spotify links skip all of this and go straight through Wavelink/LavaSrc as before.

## Slash Commands

| Command | Description |
|---|---|
| `/play <url>` | Spotify track, album, or playlist link |
| `/skip` | Skip current track |
| `/pause` / `/resume` | Toggle playback |
| `/queue` | Show now-playing + upcoming (resolved + pending count) |
| `/leave` | Disconnect |

Guild-scoped registration (instant), not global — global registration takes up to ~1hr to propagate.

## Secrets

| Secret | Namespace | SOPS source | Content |
|---|---|---|---|
| `music-bot-secret` | `music-bot` | `music-bot-config/music-bot-secret.sops.yaml` | `lavalink-password`, `spotify-client-id`, `spotify-client-secret`, `spotify-refresh-token`, `discord-bot-token`, `discord-guild-id`, `deezer-arl`, `deezer-master-decryption-key` |

`music-bot-config` (namespace + secrets) deploys at sync-wave 24, `music-bot` (Lavalink + bot Deployments/Service) at wave 25.

### Deezer setup (one-time, and periodically)

Both `deezer-arl` and `deezer-master-decryption-key` are reverse-engineered values — neither Deezer nor LavaSrc publishes or distributes them, so they can't be auto-filled here. Get them yourself and set them with `sops edit kubernetes/apps/platform/music-bot-config/music-bot-secret.sops.yaml`:

- **`arl`** — a Deezer account's session cookie. **Use a burner account, not a personal one.** This is a real login session doing automated, bot-driven streaming, which is exactly the pattern Deezer's abuse detection looks for — there's no way to make this fully safe, only lower the cost when the account eventually gets flagged. A free account is enough (see `formats` below); no need to risk a Premium one.
- **`masterDecryptionKey`** — the AES key LavaSrc needs to decrypt Deezer's stream chunks. Deliberately not documented by the LavaSrc project itself; search their issues/community for it.

`formats` in the Lavalink ConfigMap is capped at `[MP3_128, MP3_64]` (free-tier quality) on purpose — FLAC/320/256/AAC_64 require a Premium account on the `arl`, and there's no reason to tie a paid subscription to an account that might get banned.

`arl` cookies expire (observed ~90 days) — if Deezer tracks stop resolving and fall through to the `ytsearch` fallback, generate a fresh one.

### Spotify OAuth setup (one-time)

Run `scripts/spotify-oauth-setup.py` locally (not in-cluster) against the grandfathered app's Client ID/Secret — opens a browser login, catches the redirect, prints a refresh token. Needs redirect URI `http://127.0.0.1:8888/callback` registered on the Spotify app. Only needs to be re-run if the refresh token is revoked.

## CI/CD

`.github/workflows/music-bot.yaml` builds and pushes `ghcr.io/ryyyyan-taylor/homelab-music-bot:latest` on every push to `apps/music-bot/**`. ArgoCD Image Updater watches the `:latest` tag's digest and commits the pinned digest to `kubernetes/apps/platform/music-bot/.argocd-source-music-bot.yaml` (same pattern as `dash`) — see [[Inventory#argocd-image-updater]] for the full mechanism.

## Known Gotchas

**Lavalink `/version` requires auth** — Lavalink 4.2.x's `/version` endpoint needs the `Authorization` header even though older LavaSrc docs assumed it was open. Kubernetes probe `httpHeaders` can't source a secret, so liveness/readiness use `tcpSocket` instead of `httpGet`.

**YouTube bot-check** — if playback fails with "Sign in to confirm you're not a bot", set `oauth.enabled: true` under `plugins.youtube` in the Lavalink ConfigMap; the plugin logs a device-code URL to pod logs to link an account.

**Autoplay must be `partial`** — without `player.autoplay = wavelink.AutoPlayMode.partial`, Wavelink won't advance to the next queued track when one ends. `enabled` mode would also fetch unwanted YouTube "recommended" tracks once the queue empties.

**Uncaught `LavalinkLoadException` hangs Discord interactions** — if `wavelink.Playable.search()` raises (e.g. a bad link), an unhandled exception leaves a deferred interaction stuck on "thinking..." until Discord's token expires. Always catch it and send a followup message.

**No queue persistence (by design)** — in-memory per-guild queue resets on pod restart. Confirmed: restarting mid-queue reconnects cleanly with an empty queue, no crash loop.

**Plugin jars are cached, not re-downloaded** — `/opt/Lavalink/plugins` is a `local-path` PVC seeded by a `fetch-plugins` initContainer from the plugins' GitHub release assets (idempotent — skips files already present). This replaced downloading from `maven.lavalink.dev` via Lavalink's built-in `lavalink.plugins` downloader on every pod restart, which crash-looped the pod during a 2026-08-08 outage of that host (the liveness probe kept killing the pod mid-download before it could bind port 2333). Liveness `initialDelaySeconds`/`failureThreshold` were also relaxed to tolerate a slow cold boot.

## Out of Scope (v1)

- Queue persistence, multi-server support.
- Web UI for queue control — stretch goal, not built.
