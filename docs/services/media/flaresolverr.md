# FlareSolverr
  
**Host:** docker-prod-01 (192.168.30.11)  
**Container name:** flaresolverr  
**Status:** Running — retained alongside Trawl  
**Last Updated:** 2027-01-01
  
---
  
## Deployment
  
- **Image:** ghcr.io/flaresolverr/flaresolverr:latest
- **Compose:** `/opt/stacks/arr/compose.yaml`
- **Appdata:** None — stateless, no persistent data
- **Network:** proxy
- **Config source:** Restored from v2 backup
  
## Container Variables
  
| Variable | Value |
|----------|-------|
| LOG_LEVEL | info |
| TZ | America/Chicago |
  
---
  
## Overview
  
FlareSolverr is a proxy server that bypasses Cloudflare and DDoS-Guard protection on torrent indexer sites. Prowlarr sends requests through FlareSolverr when an indexer requires JavaScript challenge solving.
  
FlareSolverr has no WebUI and is not exposed via Traefik — it is internal only, accessed by Prowlarr via container name.
  
---
  
## Prowlarr Configuration
  
In Prowlarr → Settings → Indexers → Add Proxy:
  
| Field | Value |
|-------|-------|
| Name | FlareSolverr |
| Type | FlareSolverr |
| Host | `http://flaresolverr:8191` |
| Tag | `flaresolverr` |
  
Indexers that require FlareSolverr are tagged with `flaresolverr` in Prowlarr. Only tagged indexers route through it.
  
---
  
## Trawl Deployment — January 1, 2027
  
A separate Trawl v2.1.0 service has been deployed on `docker-prod-01` and registered as a second proxy in Prowlarr. The existing FlareSolverr container, network membership, proxy entry and port remain in place. No host ports were added. Trawl joins the dedicated external `trawl` network; FlareSolverr remains on `proxy`. Prowlarr joins both networks.
  
Initial Trawl health and application connectivity checks passed. The initial evaluation included successful point-in-time application tests, and the operator subsequently confirmed the final Prowlarr configuration was working. At the operator's request, the one-time January 2 stability check was disabled before execution; no independent extended stability assessment was completed. FlareSolverr remains deployed and retirement has not been implemented. A subsequent January 1 Komodo inventory confirmed both services still running. Do not assume that every former FlareSolverr dependency has been migrated; review remaining dependent configurations and rollback considerations before any retirement.
  
The January 1 Komodo container inventory confirmed both services running. The sampled FlareSolverr logs earlier in the investigation included challenge timeouts and locally returned HTTP 500 responses; the sample did not establish an upstream rate limit or an IP ban. The initial resource snapshot showed approximately 116.2 MiB of memory for FlareSolverr and 702.3 MiB for Trawl; these are point-in-time values, not a controlled benchmark.
  
See `services/media/trawl.md` and `services/media/prowlarr.md`.
  
## Notes
  
- No authentication — internal only, not reachable outside the proxy network
- Stateless — no appdata directory needed, no backup required
- If FlareSolverr goes down, only Cloudflare-protected indexers are affected — unprotected indexers continue working normally