# Promtail

Two Promtail deployments ship logs to [Loki](App-Loki): a cluster DaemonSet and per-LXC agents managed by Ansible.

## Cluster Promtail (DaemonSet)

| | |
|---|---|
| Version | 6.16.6 (chart) |
| Namespace | `loki` |
| Helm repo | `https://grafana.github.io/helm-charts` |
| Type | DaemonSet |
| Loki target | `http://loki.loki.svc.cluster.local:3100/loki/api/v1/push` |
| Scrapes | `/var/log/pods/` on each node (standard kubelet log path) |

## LXC Promtail (Ansible-managed)

| | |
|---|---|
| Version | 3.0.0 (binary) |
| Managed by | Ansible `base` role |
| Installed on | All LXCs: CT 151–153, 160–161 |
| Config | `/etc/promtail/config.yml` (template: `ansible/roles/base/templates/promtail-config.yml.j2`) |
| Loki target | `http://loki.lab.ryantaylor.tech/loki/api/v1/push` (via Traefik) |

### Labels

| Job | Applied to | Labels |
|---|---|---|
| `lxc` | All LXCs | `job: lxc`, `host: <hostname>` |
| `game_server` | Game server LXCs | `job: game_server`, `host: <hostname>` |

### Log Paths

| Scope | Paths |
|---|---|
| All LXCs | `/var/log/*.log`, `/var/log/syslog` |
| Game servers | `/home/*/log/*.log` (LGSM console logs), `/home/*/serverfiles/logs/*.log` (Minecraft game logs), `/home/*/serverfiles/factorio-current.log` (Factorio game log) |

Game server log paths are set via `group_vars/game_servers/vars.yml`.
