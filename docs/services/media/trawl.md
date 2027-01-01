# Trawl

**Host:** docker-prod-01 (192.168.30.11)  
**Container name:** trawl  
**Status:** Running — deployment validated and final configuration manually accepted by operator  
**Last Updated:** 2027-01-01

---

## Deployment

- **Image:** `ghcr.io/germondai/trawl:2.1.0`
- **Compose:** `/opt/stacks/trawl/compose.yaml`
- **Deployment method:** Operator-managed Docker Compose CLI.
- **Persistent data:** Docker named volume `trawl_trawl_metrics` mounted at `/data/metrics`.
- **Network:** `trawl` (external Docker bridge).
- **API port:** Container TCP 8191; no host port published.
- **Traefik exposure:** Disabled; no public URL or reverse-proxy route configured.
- **Restart policy:** `unless-stopped`.

The release was pinned for the evaluation; it will not automatically follow newer release tags. The separate stack permits independent recreation and rollback. Live Komodo inventory detects the running container, but the Komodo managed stack list did not include a Trawl stack on January 1. Do not assume Komodo-managed deployment or release tracking is configured. Review the official release history before changing the pin.

## Overview

Trawl is a self-hosted web automation and scraping service with a FlareSolverr-compatible API. This deployment was initially evaluated alongside the existing FlareSolverr service; the operator subsequently confirmed the completed configuration was working. FlareSolverr remains deployed; a complete replacement or retirement has not been verified. Integrations are limited to authorized uses.

Trawl has optional MCP, proxy and dashboard features. Only the dashboard metrics component was enabled for this evaluation. The existing AI Observer integrations and the ARR application's network architecture were otherwise preserved.

## Container Configuration

| Setting | Value |
|---------|-------|
| TZ | America/Chicago |
| SESSION_CACHE_DRIVER | memory |
| BROWSER_POOL_SIZE | 1 |
| LOG_LEVEL | info |
| METRICS_DASHBOARD_ENABLED | true |
| MCP_ENABLED | false |
| MITM_ENABLED | false |
| TELEMETRY_ENABLED | false |
| HISTORY_CAPTURE_MODE | none |
| Shared memory (shm_size) | 1 GiB |
| Traefik label | `traefik.enable=false` |

The health check uses the container-local `http://localhost:8191/health` endpoint, with a 30-second interval, 10-second timeout, 3 retries and 90-second startup period. An in-memory cache avoids a separate Redis dependency. Cache data does not survive a container restart. No distinct Docker memory-limit setting was configured in the deployed Compose file; shared memory size is not a total process-memory cap.

## Network Architecture

| Property | Verified value |
|----------|----------------|
| Network name | trawl |
| Driver / scope | bridge / local |
| Network lifecycle | External to both Compose stacks; created by operator |
| Internal | false |
| Allocated subnet | 172.22.0.0/16 |
| Gateway | 172.22.0.1 |
| Trawl membership | trawl only |
| Prowlarr membership | proxy and trawl |
| FlareSolverr membership | proxy (documented; unchanged, not independently inspected) |

Trawl and Prowlarr are in separate Compose stacks. Only Prowlarr was added to the new network; existing Sonarr, Radarr, Traefik and FlareSolverr configurations were left intact. A dedicated bridge limits direct Docker-network membership but is not a complete firewall or an internet egress restriction.

The existing Traefik Docker provider explicitly selects `proxy` (confirmed in the running command arguments), so Prowlarr's original reverse-proxy access remains on that network. There is no direct Traefik route for Trawl. Both proxy services can listen on container port 8191 without a host-port conflict.

## Prowlarr Registration

A separately named Trawl entry was saved in Prowlarr using its FlareSolverr-compatible API. The saved entry uses container DNS on the dedicated network and the distinct `trawl` tag. The existing FlareSolverr registration and container remain in place.

See `services/media/prowlarr.md` for the Prowlarr-side configuration. Do not change unrelated proxy assignments or assume a test of one authorized integration verifies all others.

## Initial Validation — January 1, 2027

| Check | Result |
|-------|--------|
| Pinned image pull and Compose startup | Passed |
| Docker container health check | Healthy |
| Browser pool / cache | One worker ready; in-memory cache connected |
| Network creation and membership | Confirmed by operator's Docker inspect output |
| Health API from Prowlarr container | HTTP success; status ok |
| Demonstration endpoint API test | Status ok; API version 2.0.0; HTTP 200 |
| Prowlarr proxy registration and connection test | Passed and saved, per operator |
| Initial application test | Successful point-in-time test reported by operator, supported by WebUI status and service logs |
| Operator final configuration confirmation | Passed, operator-reported; January 1 final WebUI screenshot showed eight enabled indexers with green status indicators |
| Independent extended stability assessment | Not performed; January 2 one-time follow-up canceled at operator request |
| Full recovery / named-volume restore | Not tested |

The operator's Docker stats snapshot showed Trawl at approximately **702.3 MiB** memory and **0.05%** CPU; FlareSolverr showed 116.2 MiB and 0.01% CPU in the same snapshot. This is not a controlled utilization benchmark. Different uptimes and traffic prevent direct comparison of cumulative network and block I/O counters.

A later read-only Komodo inventory on January 1 confirmed Trawl, Prowlarr and FlareSolverr running. The available Trawl log sample showed six recorded request successes and no matching error-level, failure, panic or out-of-memory log indicators in that sample. This does not establish complete log coverage or sustained reliability. Komodo denied independent Docker network inspection because the upstream connection lacks the required Inspect permission; network membership and IPAM details instead rely on the operator's live command output.

The operator manually finished the Prowlarr configuration and confirmed the setup was working on January 1. The planned January 2 automated follow-up was disabled before it ran; no further one-time stability check is scheduled. A subsequent live Komodo container inventory still showed Trawl v2.1.0, Prowlarr and FlareSolverr running. This establishes the accepted deployment checkpoint, not sustained performance under load or complete per-indexer routing verification. See `services/media/prowlarr.md` for the operator-selected inventory and sync profile.
  
## Backups and Recovery

- Compose files under `/opt/stacks` fall within the documented rsync source paths; the next backup's file presence and restore have not been verified.
- The named metrics volume is not a documented `/opt/appdata` bind mount. Verify its actual location, backup coverage and recovery needs if the service is retained.
- On a host rebuild the external `trawl` network must exist before deploying either dependent service. Review subnet overlap and validate memberships before restoring application connectivity.
- Prowlarr state is still stored under `/opt/appdata/prowlarr`. Its separate deployment configuration and existing `proxy` network remain recovery dependencies.
- No new backup job or full restore test was performed during this pilot.

See `runbooks/backup-schedule.md` and `runbooks/backup-restore.md`.

## Operations and Outstanding Work

- Initial validation is complete and accepted by the operator. The January 2, 2027 one-time follow-up was canceled at the operator's request; no independent extended stability evaluation was completed. Use normal operational monitoring as needed.
- Review whether the Trawl stack needs to be registered with Komodo and how pinned-image release monitoring should be handled; no registration or update automation change has been made.
- Do not expose the dashboard, MCP or optional forward proxy without a separate access and security review.
- Do not retire FlareSolverr until remaining dependencies, observed stability and rollback options have been reviewed. It remains operational.
- Decide whether metrics history warrants backup coverage or migration to the established appdata layout.
- Do not store API keys, cookies, target URLs containing private queries, or raw sensitive logs in documentation.

## References

- [Trawl v2.1.0 release](https://github.com/germondai/trawl/releases/tag/v2.1.0)
- [Trawl v2.1.0 minimal Compose example](https://github.com/germondai/trawl/blob/v2.1.0/docker-compose.minimal.yml)
- [Trawl v2.1.0 Prowlarr documentation source](https://github.com/germondai/trawl/blob/v2.1.0/apps/docs/integrations/prowlarr.md)
- [Docker Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- `services/media/prowlarr.md`
- `services/media/flaresolverr.md`