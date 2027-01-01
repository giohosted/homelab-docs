# Prowlarr
  
**Host:** docker-prod-01 (192.168.30.11)  
**Container name:** prowlarr  
**Status:** Running  
**Last Updated:** 2027-01-01
  
---
  
## Deployment
  
- **Image:** lscr.io/linuxserver/prowlarr:latest
- **Compose:** `/opt/stacks/arr/compose.yaml`
- **Appdata:** `/opt/appdata/prowlarr/`
- **URL:** `https://prowlarr.giohosted.com`
- **Networks:** `proxy`, `trawl`
- **Config source:** Restored from v2 backup
  
## Container Variables
  
| Variable | Value |
|----------|-------|
| PUID | 2000 |
| PGID | 2000 |
| TZ | America/Chicago |
  
---
  
## Overview
  
Prowlarr is the indexer manager for the ARR stack. It manages all torrent indexers in one place and syncs them to all connected ARR instances automatically. Adding or updating an indexer in Prowlarr propagates to all instances — no need to configure indexers in each ARR instance individually.
  
---
  
## Paths
  
| Container Path | Host Path | Purpose |
|----------------|-----------|---------|
| `/config` | `/opt/appdata/prowlarr` | Config and database |
  
---
  
## Connected Applications
  
| App | URL |
|-----|-----|
| Sonarr TV | `http://sonarr-tv:8989` |
| Sonarr Anime | `http://sonarr-anime:8989` |
| Radarr 1080p | `http://radarr-1080p:7878` |
| Radarr 4K | `http://radarr-4k:7878` |
  
---
  
## Shelfmark Integration — December 2026
  
Shelfmark uses `http://prowlarr:9696/` over the shared `proxy` network with its configured API key. The December 12 connection test succeeded against Prowlarr **3.1.0.5799**. Shelfmark is an API consumer, not an additional ARR application synchronized by Prowlarr. Shelfmark's source-specific seed preferences are disabled; qBitrr remains the designated completed-torrent policy manager.
  
The December 8–9 incident included failed Shelfmark searches through Prowlarr. The operator updated the affected indexer credential separately; the subsequent Shelfmark connection test verifies the Prowlarr API, not every indexer's health. Prowlarr is on ordinary Docker networking, outside Gluetun's shared VPN namespace. Do not assume that credentials for separate service purposes are interchangeable. Do not record API keys, session credentials or raw sensitive logs. See `services/books/shelfmark.md` for the audit and remaining verification.
  
## Indexer Proxy Configuration
  
### FlareSolverr — Retained During Evaluation
  
FlareSolverr remains deployed and registered in Prowlarr. Its existing configuration has been retained:
  
| Field | Value |
|-------|-------|
| Name | FlareSolverr |
| Type | FlareSolverr |
| Host | `http://flaresolverr:8191` |
| Tag | `flaresolverr` |
  
Requests associated with the existing `flaresolverr` proxy tag use that proxy where applicable. The service has not been stopped, replaced, or removed. See `services/media/flaresolverr.md`.
  
### Trawl — January 2027 Pilot
  
Trawl v2.1.0 was deployed separately on `docker-prod-01` for evaluation. Prowlarr remains attached to the existing `proxy` network and additionally joins the externally managed `trawl` bridge network. Trawl itself joins only `trawl`. The ARR applications and Traefik were not modified.
  
| Field | Value |
|-------|-------|
| Name | Trawl |
| Type | FlareSolverr-compatible API |
| Host | `http://trawl:8191` |
| Tag | `trawl` |
  
The operator added and saved a separate proxy entry; Prowlarr's connection test passed. Internal `/health` returned `ok`; a basic API request to a demonstration endpoint returned HTTP 200 and API version `2.0.0`. The operator also reported a successful initial application-level test with one pilot indexer. A single test does not establish sustained reliability, response latency under load, or compatibility across all indexers. No broader migration or FlareSolverr retirement was verified.
  
### Networking and Rollback
  
- ARR Compose file: `/opt/stacks/arr/compose.yaml`.
- Only the `prowlarr` service was attached to the additional external `trawl` network while preserving `proxy` membership. The targeted Compose recreation succeeded. Prowlarr WebUI access was subsequently demonstrated by the operator's screenshot.
- Traefik already runs with `--providers.docker.network=proxy`, verified from its live command arguments. No Traefik setting or per-service network override was required.
- The operator was instructed to create a protected, timestamped pre-change Compose copy under `/root`; the backup file itself was not independently verified. Do not assume an unverified file exists. Retain the original proxy entry for rollback and review dependencies before removing any network or service.
- Do not apply both proxy tags to the same indexer. Keep changes scoped to authorized integrations and do not infer health of other sources from the pilot.
  
See `services/media/trawl.md` for the deployment, validation evidence, metrics storage, and outstanding monitoring.
  
---
  
## Notes
  
- Indexers are managed here only — do not add indexers directly in individual ARR instances
- Not exposed externally — internal only via `local-only@docker` Traefik middleware
- If an indexer shows as failing, check its own error and relevant proxy assignment; a Prowlarr connection test alone does not establish indexer health.