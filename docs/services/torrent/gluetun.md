# Gluetun

**Role:** VPN killswitch container for qBittorrent  
**Host:** docker-prod-01 (192.168.30.11)  
**Image:** qmcgaw/gluetun:latest  
**Compose:** `/opt/stacks/torrent/compose.yaml`  
**Appdata:** `/opt/appdata/gluetun/`  
**Last Updated:** 2026-12-12

---

## Overview

Gluetun is a VPN client container that creates a WireGuard tunnel to ProtonVPN. qBittorrent runs inside Gluetun's network namespace — meaning qBittorrent has no independent network identity and all its traffic is forced through the VPN tunnel. If the VPN drops, qBittorrent loses all connectivity entirely (killswitch by design).

Gluetun also handles ProtonVPN port forwarding — it obtains a forwarded port from ProtonVPN and runs a script to update qBittorrent's listen port automatically on every connection.

---

## Network Architecture
```
Internet
  ↑↓ (encrypted WireGuard tunnel)
ProtonVPN Chicago P2P server
  ↑↓
Gluetun container (tun0 interface)
  ↑↓ (shared network namespace)
qBittorrent (no independent network — uses Gluetun's interfaces)
```

Because qBittorrent shares Gluetun's network namespace via `network_mode: service:gluetun`:
- qBittorrent has no entry on the `proxy` Docker network
- Traefik labels for qBittorrent's WebUI live on the **Gluetun container**, not qBittorrent
- ARR instances connect to qBittorrent using hostname `gluetun` (not `qbittorrent`)
- Port 8080 (qBittorrent WebUI) is accessible through Gluetun's container IP

---

## VPN Configuration

| Setting | Value |
|---------|-------|
| Provider | ProtonVPN |
| Type | WireGuard |
| Server cities | Chicago |
| Port forward only | Enabled — only connects to P2P servers that support port forwarding |
| Port forwarding | Enabled |
| Firewall interface | eth0 |
| Timezone | America/Chicago |

Private key stored in `/opt/stacks/torrent/.env` as `WIREGUARD_PRIVATE_KEY` — never committed to git.

---

## Port Forwarding

ProtonVPN assigns a forwarded port on every VPN connection. Gluetun handles this automatically:

1. VPN tunnel establishes
2. Gluetun requests a forwarded port from ProtonVPN
3. Port is written to `/tmp/gluetun/forwarded_port`
4. `VPN_PORT_FORWARDING_UP_COMMAND` runs `/gluetun/scripts/qbit-set-port.sh {{PORT}}`
5. Script logs into qBittorrent WebUI via API and sets the listen port to match

The forwarded port may change on VPN reconnection. The up hook synchronizes it; the down hook invokes the same script with `0`. Automatic up-hook behavior was verified on December 12, 2026; the down-hook reset was not independently tested.

### Port Forward Script

Located at `/opt/appdata/gluetun/scripts/qbit-set-port.sh` — mounted read-only into the container at `/gluetun/scripts/`.

December 12 hardening retained the existing script path and hooks. It reads the existing environment credentials without printing them, validates its input, uses bounded retries and a temporary cookie, serializes invocation with BusyBox-compatible nonblocking `flock`, checks authentication by querying the version, checks the settings API response and reads back the listen port. The installed Gluetun image has `wget` and `mktemp`; `curl` and `jq` were not available. qBittorrent 5.3.1 can return an empty successful login response; version readback is used to establish authentication. Errors are sanitized and return a nonzero exit status.

Compose hooks (existing):

```yaml
VPN_PORT_FORWARDING_UP_COMMAND: '/bin/sh -c "/gluetun/scripts/qbit-set-port.sh {{PORT}}"'
VPN_PORT_FORWARDING_DOWN_COMMAND: '/bin/sh -c "/gluetun/scripts/qbit-set-port.sh 0"'
```

Pre-change backups are under `/opt/appdata/gluetun/scripts/`, including `qbit-set-port.sh.bak-20261212T183122Z` and `qbit-set-port.sh.bak-auth-20261212T183944Z`. Consult the deployed script for the exact source; no reconstructed script is supplied here.

**Verified:** Manual port synchronization succeeded; the controlled full-stack deployment later executed the automatic up hook successfully. Authenticated version and port readback succeeded and matching TCP/UDP VPN-interface listeners were observed. The most recent port observed in that test was 33866 (not a static port).

### Verifying Port Forwarding
```bash
# Check what port Gluetun forwarded
docker logs gluetun 2>&1 | grep -A6 "port forwarded"

# Verify qBittorrent is actually listening on that port
docker exec gluetun netstat -ulnp
```

The VPN interface (`10.2.0.x`) should show the forwarded port. The `0.0.0.0` entries are local peer discovery — ignore those.

---

## Traefik Routing

Traefik labels for qBittorrent's WebUI live on Gluetun since qBittorrent has no independent network presence:
```yaml
labels:
  - "traefik.enable=true"
  - "traefik.http.routers.qbittorrent.rule=Host(`qbittorrent.giohosted.com`)"
  - "traefik.http.routers.qbittorrent.entrypoints=websecure"
  - "traefik.http.routers.qbittorrent.tls=true"
  - "traefik.http.routers.qbittorrent.middlewares=local-only@docker"
  - "traefik.http.services.qbittorrent.loadbalancer.server.port=8080"
```

---

## Directory Structure
```
/opt/stacks/torrent/
  compose.yaml                        ← in git (shared with qBittorrent and qBitrr)
  .env                                ← gitignored (WIREGUARD_PRIVATE_KEY, QBIT_USER, QBIT_PASS)

/opt/appdata/gluetun/
  servers.json                        ← auto-generated server list, do not edit
  scripts/
    qbit-set-port.sh                  ← port forward script, mounted read-only
```

---

## Environment Variables

| Variable | Source | Notes |
|----------|--------|-------|
| `WIREGUARD_PRIVATE_KEY` | `.env` | ProtonVPN WireGuard private key — never commit |
| `QBIT_USER` | `.env` | qBittorrent WebUI username — used by port script |
| `QBIT_PASS` | `.env` | qBittorrent WebUI password — used by port script |

---

## Troubleshooting

### VPN not connecting
Check Gluetun logs: `docker logs gluetun`. Look for WireGuard connection errors or DNS failures. ProtonVPN Chicago servers are P2P-capable — if no servers are available Gluetun will retry automatically.

### Port not updating in qBittorrent

Check Gluetun health and the current forwarded-port file first. If healthy, reapply the current forwarded port with the installed script:

```bash
docker exec gluetun /bin/sh -c '/gluetun/scripts/qbit-set-port.sh "$(cat /tmp/gluetun/forwarded_port)"'
```

Verify the returned success/readback and TCP/UDP listeners. If qBittorrent fails to start, compare the shared namespace ID before attempting a full restart.

### Stale qBittorrent Network Namespace

On December 9, 2026, an independent Gluetun recreation left qBittorrent referencing the removed container ID. The error was `joining network namespace of container: No such container`. See `qbittorrent.md` for scoped recovery. For routine updates, deploy the entire `torrent` Compose stack through Komodo with Force Recreate and the configured Post Deploy readiness check. See `runbooks/updating-containers.md`. A successful controlled deployment and automatic up hook were observed December 12; the corrected Komodo Post Deploy hook is configured but has not yet been observed executing.

### Verifying VPN is active
```bash
# Should show ProtonVPN Chicago IP, not your home IP
docker logs gluetun 2>&1 | grep "Public IP"
```

### qBittorrent WebUI not reachable
Since the WebUI port is exposed through Gluetun, if Gluetun is unhealthy the WebUI goes down too. Check Gluetun health first:
```bash
docker inspect gluetun | grep -i "Status"
```

---

## Host-side Registration Service — Operational Inventory

An existing host-side registration service was retained at the operator's direction. It is separate from the VPN killswitch, port-forwarding script and Docker Compose project. The following records its local deployment and recovery dependencies, not approval of its use with any external service.

| Component | Local location |
|-----------|----------------|
| Executable | `/usr/local/bin/mam-ip-register.py` |
| systemd service | `mam-ip-register.service` (runs as `gio:gio`) |
| systemd timer | `mam-ip-register.timer` (approximately five-minute interval) |
| State directory | `/opt/appdata/gluetun/mam/` |
| State files | `mam.cookies`, `registered-ip`, `registration.lock` |

December 12 changes improved error handling, state preservation and temporary-file cleanup. A digest-pinned curl helper is used by the deployed service. The helper image was missing after a deployment; pulling the existing pinned image restored availability. The local script was subsequently changed to pull missing images, with Python compilation and an unchanged-state service run verified. Automatic missing-image recovery has not yet been observed in a subsequent natural event. Eight offline mocked cases had passed before the pull-policy change. The external-service authorization/approval status is not established. No credentials, external API payloads, or operational tracker instructions are included here.

Local script backups: `.bak-20261212T024616Z` and `.bak-pull-20261212T190733Z` appended to the executable path. The script and systemd units are outside `/opt/stacks` and `/opt/appdata`; see `runbooks/backup-schedule.md` and `runbooks/backup-restore.md` for the unverified file-level recovery coverage.

### Credential-handling limitation

A December Komodo deployment log exposed a qBittorrent credential. The operator elected to defer remediation pending an upstream fix. No credential rotation or environment-file restructuring was implemented. Avoid copying raw deployment logs or secrets into documentation; whether other credentials were exposed was not established.

## Notes

- Gluetun is marked `healthy` in Docker when the VPN tunnel is up and health targets (cloudflare.com, github.com) are reachable
- `HEALTH_RESTART_VPN=on` — Gluetun automatically restarts the VPN connection if health checks fail
- Do not expose port 8080 directly on the host — all access goes through Traefik via the proxy network
- The `servers.json` file is auto-generated by Gluetun on first run — do not manually edit or delete it