# LXC: Factorio (CT 154)

| | |
|---|---|
| CT ID | 154 |
| Hostname | `factorio` |
| IP | `10.0.1.154` |
| Port | UDP 34197 (RCON 34198) |
| Exposure | Internet-facing |
| Resources | 2 cores / 4 GB RAM / 16 GB on `ssd-1` |
| Expansion | Space Age (`space-age`, `quality`, `elevated-rails`) |

Factorio server, run via [LinuxGSM](https://linuxgsm.com/servers/fctrserver/)
(`fctrserver`). Port 34197 is forwarded from the router to this LXC — note it is
**UDP**, unlike the Minecraft and Terraria forwards.

`start_on_boot = false`, as with the other game servers: host RAM is reserved for
the Talos VMs, so the container is started on demand.

## Layout

| | |
|---|---|
| LGSM user | `fctrserver` (`/home/fctrserver`) |
| Instance config | `/home/fctrserver/lgsm/config-lgsm/fctrserver/fctrserver.cfg` |
| Server settings | `/home/fctrserver/serverfiles/data/fctrserver.json` |
| Mod list | `/home/fctrserver/serverfiles/mods/mod-list.json` |
| Save | `/home/fctrserver/serverfiles/save1.zip` (the `10-2026_start` world) |
| Logs | `/home/fctrserver/log/`, `/home/fctrserver/serverfiles/factorio-current.log` |

Managed by the `factorio` Ansible role. Unlike the Minecraft, Terraria, and
Corekeeper roles — which only template config and assume LinuxGSM was
bootstrapped by hand — this role installs LinuxGSM itself and is idempotent.

## Running it

```bash
su - fctrserver -c './fctrserver start'
su - fctrserver -c './fctrserver details'
su - fctrserver -c './fctrserver stop'
```

There is no systemd unit and no cron. Passwords (game + RCON) live in
`ansible/inventory/group_vars/game_servers/secrets.sops.yaml`.

Re-apply config with:

```bash
ansible-playbook -i ansible/inventory/static.yml ansible/playbooks/adopt-lxcs.yml \
  --limit factorio -e base_manage_rt_user=false
```

Config changes land on disk but do **not** restart a running server — stop and
start it to pick them up, same as the other game-server roles.

## Swapping in a new world

LGSM's `startparameters` hardcodes `--start-server ${serverfiles}/save1.zip`, so
the running world is always that filename regardless of what it was called
locally. To replace it:

```bash
su - fctrserver -c './fctrserver stop'
cp /home/fctrserver/serverfiles/save1.zip /home/fctrserver/serverfiles/save1.zip.bak
scp ~/.factorio/saves/<world>.zip root@10.0.1.154:/home/fctrserver/serverfiles/save1.zip
ssh root@10.0.1.154 'chown fctrserver:fctrserver /home/fctrserver/serverfiles/save1.zip && chmod 664 /home/fctrserver/serverfiles/save1.zip'
su - fctrserver -c './fctrserver start'
```

Check compatibility **before** starting — a mismatch fails at load:

- **Version**: the save's format version must not be newer than the server's. Read
  it with `python3 -c "import struct;print(struct.unpack('<4H', open('level-init.dat','rb').read(8)))"`
  on the unzipped save, and compare against `bin/x64/factorio --version`.
- **Mods**: a vanilla save on this server (or vice versa) will not load cleanly.
  Confirm after starting with
  `grep -E "Loading map|Map version|Loading mod" serverfiles/factorio-current.log`.

Because the filename is fixed, record which world is actually live in
`docs/inventory.md` — it cannot be inferred from the server.

## Gotchas

- **`servercfg="${selfname}.json"`.** LinuxGSM passes
  `--server-settings ${serverfiles}/data/${selfname}.json`, so settings must live
  in `data/fctrserver.json`. Editing the shipped `server-settings.json` has **no
  effect**.
- **`fctrserver auto-install` *does* create the map**, contrary to what
  LinuxGSM's `_default.cfg` implies. LGSM v26.2.0 runs
  `factorio --create ${serverfiles}/save1` during install, so `save1.zip` exists
  before Ansible gets there. The role still carries a `creates`-guarded
  create-map task as insurance against a future LGSM version dropping this; on a
  normal build it is always skipped.
- **The Space Age mods ship in `serverfiles/data/`, not `serverfiles/mods/`.**
  `data/` holds `base`, `core`, `space-age`, `quality`, and `elevated-rails` as
  part of the headless tarball, and they are enabled by default — the binary
  identifies itself as `2.0.77 (build 84539, linux64, headless, space-age)`.
  `mods/` starts empty and is only for third-party mods. This is why the
  install-time save is a full Space Age world even though Ansible templates
  `mod-list.json` afterwards. Verify with
  `grep "Loading mod" serverfiles/factorio-current.log` — a correct world loads
  `elevated-rails`, `quality`, and `space-age`.
- **`jq` and `bc` are hard requirements.** LGSM parses `fctrserver.json` with
  `jq` to resolve the server name and ports; without it `./fctrserver details`
  reports every field as `NOT SET` and the server starts unnamed. Neither ships
  in the Debian 13 standard template, so the role installs both explicitly.
- **LGSM reports `lib32gcc-s1`, `lib32stdc++6`, and `netcat-openbsd` as missing
  dependencies on every start — this is cosmetic.** The lib32 packages are for
  32-bit steamcmd titles and irrelevant to Factorio's native 64-bit headless
  build; installing them would enable i386 multiarch for nothing.
  `netcat-openbsd` is a false positive — it *is* installed (`nc` resolves), LGSM's
  dep check just misreads it on trixie.
- **Space Age ownership is checked per-player on join.** Everyone connecting must
  own the DLC. `require_user_verification: true` is what lets Factorio's auth
  service perform that check. The server is unlisted (`visibility.public: false`),
  but **"unlisted" does not mean "no internet dependency"** — friends connect by
  IP and still authenticate against factorio.com.
- **No LinuxGSM backup job.** LinuxGSM's `stoponbackup` defaults to `on`, so a
  backup cron would stop the running server mid-game. Factorio's own autosaves
  (every 5 min, 10 slots) cover in-session loss. There are **no backups of the
  world at any layer** — no `vzdump`, no PBS job. World data lives only on the LXC
  rootfs.
- **`-e base_manage_rt_user=false` is required on _every_ run, not just the
  first.** The `base` role runs before `sssd` and its "Ensure rt home directory
  exists" task fails with `chown failed: failed to look up user rt`. There is no
  local `rt` user on CT 154 and the Authentik LDAP outpost that would supply one
  is broken, so the task fails on every pass and the `factorio` play is never
- **`fctrserver update` leaves stale files in `data/`.** It extracts the new
  tarball over the old tree. Updating 2.0.77 to 2.1.23 (2026-10-24) failed to
  start with `Failed to load mod "quality": ... default_icon_size (a nil
  value)` because 2.0 `quality` files survived while 2.1 moved recycling into
  the new `recycler` mod. Fix: replace `base core elevated-rails quality
  recycler space-age` under `serverfiles/data/` with fresh copies from the
  tarball, keeping `fctrserver.json`. Save first with RCON `/server-save`.
  reached. Confirmed 2026-09-30.

## Monitoring

Node-exporter scraped by Prometheus at `10.0.1.154:9100` (job:
`lxc-node-exporter`, labels `hostname: factorio`, `lxc_active: "false"` — so
`LxcNodeExporterDown` does not fire while the container is intentionally
stopped). Promtail ships system logs and both game logs to Loki with labels
`job: game_server, host: factorio`. Panels live on the `game-servers-homelab`
Grafana dashboard.
