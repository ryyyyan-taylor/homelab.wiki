# Smokeping

| | |
|---|---|
| Version | 2.9.0-r0-ls186 |
| Namespace | `smokeping` |
| Image | `lscr.io/linuxserver/smokeping:2.9.0-r0-ls186` |
| URL | `https://smokeping.lab.ryantaylor.tech` |
| Auth | Authentik forward-auth (app has no built-in login) |
| Storage | 256Mi PVC at `/config` (config files), 1Gi PVC at `/data` (RRD + graphs) |

Continuous, fine-grained latency/loss monitor — built to catch short, frequent
network drops (e.g. ~10s dropouts during Discord calls) that Uptime Kuma's
per-minute polling can miss entirely, since a brief outage can fall between
two checks.

Runs the FPing probe at `step = 10`s / `pings = 10` with `hostinterval = 0.5`,
i.e. 2 pings per second per target, each round finishing in ~5s of the 10s window — trivial load, but fine
enough resolution that a ~10s drop shows up as a clear loss spike in that
window's bucket instead of being averaged away.

**Targets** (configured in the `smokeping-config` ConfigMap, subPath-mounted
over `/config/Targets` and `/config/Probes`):
- Router / gateway `10.0.1.1` — local network hop
- ISP hop `96.216.99.221` — first ISP hop that answers ping (hop 3; hop 2
  `10.27.22.34` ignores echo); separates modem/router WAN loss from ISP loss
- Cloudflare `1.1.1.1` and Google `8.8.8.8` — external anchors

Comparing loss on the gateway target against loss on the external targets
localizes a drop: gateway-only loss points at the LAN/WiFi side, while loss
on all targets simultaneously points upstream (ISP/WAN).

**rrd-api sidecar** — a second container in the pod (same image, small perl
server on `:8081`, `/data` mounted read-only, exposed on the `smokeping`
Service as `rrd-api`). `GET /?hours=N` returns `rrdtool xport --json` for
every target RRD with loss converted to percent and RTT to ms. The
[Dash](App-Dash) Network tab consumes it. Script is in the `smokeping-rrd-api`
ConfigMap.

**Changing step/pings:** Smokeping refuses to start if existing RRDs have a
different `step` or `pings`, so back up and delete the RRDs first. The raw
`loss` value is packets lost per round (max = `pings`), not a percentage.

Not yet built: alerting (e.g. ntfy on sustained loss) — currently graph/log
only via the web UI.
