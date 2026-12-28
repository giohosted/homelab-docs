# Plex Media Server

**Host:** nas-prod-01  
**Container name:** plex  
**Status:** Running  
**Last Updated:** 2026-12-27 (F12 backup validation)

---

## Deployment

- **Image:** `lscr.io/linuxserver/plex` (linuxserver.io)
    
- **Managed via:** Unraid Docker UI — not part of any compose stack
    
- **Network:** custom `eth1` (X710 Port 2, VLAN 30 data interface)
    
- **Container IP:** 192.168.30.2
    
- **Web UI:** `http://192.168.30.2:32400/web`
    

Plex runs directly on Unraid, not on docker-prod-01. This keeps media access local — no NFS hop for transcoding. QuickSync iGPU is on the same host as the media files.

---

## Container Variables

|Variable|Value|
|---|---|
|`PUID`|2000|
|`PGID`|2000|
|`VERSION`|docker|

---

## Paths

|Container Path|Host Path|Purpose|
|---|---|---|
|`/data`|`/mnt/user/data`|Full data share access — media and downloads|
|`/config`|`/mnt/user/appdata/plex`|Plex database and config|

---

## Hardware Transcoding

- **iGPU:** Intel UHD 730 (i5-13400, Intel Raptor Lake-S)
    
- **Method:** QuickSync
    
- **Device passthrough:** `/dev/dri` mapped into container
    
- **Plex transcoder settings:** Hardware acceleration enabled, hardware-accelerated encoding enabled, device set to Intel Raptor Lake-S UHD Graphics
    
- **HEVC encoding:** HEVC sources only
    

---

## Libraries

|Library|Path|
|---|---|
|Movies (1080p)|`/data/media/movies/1080p`|
|Movies (4K)|`/data/media/movies/4k`|
|TV|`/data/media/tv`|
|Anime|`/data/media/anime`|
|Audiobooks|`/data/media/books/audiobooks`|

Libraries were configured in Phase 4 after media migration from TrueNAS completed. DB restored from `/mnt/user/backups/plex/db/plex-db-2026-03-10.tar.gz`.

---

## Scheduled Tasks

Configured in Settings → Scheduled Tasks.

|Setting|Value|Notes|
|---|---|---|
|Tasks start time|4:00 AM|After rsync (03:00) and PBS (02:00) windows|
|Tasks stop time|6:00 AM||
|Backup database every three days|✅ Enabled|Verified operational 2026-10-26|
|Optimize database every week|✅ Enabled||
|Remove old bundles every week|✅ Enabled||
|Remove old cache files every week|✅ Enabled||
|Upgrade media analysis during maintenance|✅ Enabled||
|Perform extensive media analysis during maintenance|✅ Enabled||
|Update all libraries during maintenance|❌ Disabled|ARR stack triggers Plex scans via API — redundant|
|Refresh local metadata every three days|❌ Disabled|Unnecessary churn|
|Refresh library metadata periodically|❌ Disabled|Unnecessary churn|

Plex's built-in database backup runs every three days during the maintenance window. Backups are stored in the default database directory under `/mnt/user/appdata/plex`.

This mechanism is separate from the operational dedicated full-appdata backup described below.

---

## Transcoder Settings

|Setting|Value|Notes|
|---|---|---|
|Transcoder quality|Automatic||
|Transcoder temp directory|Default|RAM transcoding not configured — direct play is the norm, transcoding is rare|
|Hardware-accelerated transcoding|Enabled|QuickSync via `/dev/dri`|

---

## Thumbnail Settings

|Setting|Value|Notes|
|---|---|---|
|Generate video preview thumbnails|Never|Storage and CPU intensive — not worth it for a personal library|
|Generate chapter image thumbnails|As scheduled task + when media added|Small and useful for movies|

---

## External Access

- Port 32400 forwarded on UDM-SE → `192.168.30.2:32400`
    
- Plex handles its own TLS and relay
    
- Not behind Traefik — direct port forward is intentional
    
- Not exposed via Cloudflare Tunnel — Cloudflare ToS prohibits video streaming through their tunnel
    

---

## Backup

### Built-in Plex Database Backups — Operational ✅

Plex's built-in database backup is enabled under Settings → Scheduled Tasks.

- **Schedule:** Every three days during the 04:00–06:00 maintenance window
    
- **Storage:** `/mnt/user/appdata/plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases/`
    
- **Contents:** Plex library database and associated blobs database
    
- **Mechanism:** Plex's native database backup functionality
    
- **Status:** Verified operational on 2026-10-26
    

Verified backup sets:

|Date|Library DB|Blobs DB|
|---|---|---|
|2026-10-16|✅|✅|
|2026-10-19|✅|✅|
|2026-10-22|✅|✅|
|2026-10-25|✅|✅|

Backup filenames follow these patterns:

- `com.plexapp.plugins.library.db-YYYY-MM-DD`
    
- `com.plexapp.plugins.library.blobs.db-YYYY-MM-DD`
    

The observed backups were created at approximately 04:03–04:04.

**Limitation:** These backups are stored alongside the live Plex application data. They provide database recovery points but do not constitute independent full-appdata backups or protection against loss of the underlying appdata storage.

Backup file creation has been verified. Database integrity testing and an actual restore test have not yet been performed. The configured backup retention policy has not been independently verified.

### Dedicated Full-Appdata Backup — Operational ✅

| Setting | Current configuration |
|---|---|
| Host / container | `nas-prod-01` / `plex` |
| Persistent script | `/boot/config/custom/backup-plex.sh` |
| Source | `/mnt/user/appdata/plex` (persistent appdata, not media library) |
| Destination | `/mnt/zfs-mirror/backups/plex` (direct ZFS path) |
| Schedule | Daily at 06:00 local time (`0 6 * * *`) |
| Persistent cron file | `/boot/config/plugins/dynamix/plex-backup.cron` |
| Archive format | `plex-<UTC timestamp>-<PID>.tar.zst` plus `.sha256` sidecar |
| Retention | Approximately 14 days, daily rotation |
| Backup log | `/mnt/zfs-mirror/backups/plex/backup.log` |
| Cron output | `/var/log/plex-backup-cron.log` |
| External monitoring | Healthchecks.io `backup-plex-nas-prod-01`; daily at 06:00, 1-hour grace |

The custom job uses the stop–backup–restart approach to protect application consistency. The exact failure trap was not re-read in this validation. Keep Healthchecks ping URLs private.

December 27 F12 readback verified the persistent daily cron, six consecutive successful runs (December 22–27), approximately 6.0–6.1 GiB archives with SHA-256 sidecars, successful checksum checks and rotation of archives 14 days old. The latest job ran 06:00:01–06:11:43 CST; Healthchecks.io `backup-plex-nas-prod-01` was green with duration 11m 41s, daily 06:00 schedule and one-hour grace. The plugin directory search did not identify Appdata.Backup. This verifies backup execution, archive checks, retention behavior and the latest heartbeat, not full Plex restoration or failure-path behavior.

**F12 decision (2026-12-27):** Retain the existing custom Plex backup script instead of installing or migrating to Appdata.Backup. The existing job meets the current scheduling, retention, integrity and external monitoring needs. Revisit the plugin if the number of NAS-hosted containers or recovery requirements materially increases. No infrastructure changes were made for F12.

### Historical pre-implementation investigation — October 26, 2026

**Investigation completed 2026-10-26:**

- The documented `/mnt/user/backups/plex/db/` directory does not exist.
    
- No Plex-specific entries were found in the root crontab.
    
- The Unraid User Scripts directory `/boot/config/plugins/user.scripts/scripts` was absent.
    
- A filename search in `/boot/config`, `/usr/local/bin`, and `/usr/local/sbin` did not locate a dedicated Plex backup script.
    
- Before the October 26 container update, Plex had been running continuously since 2026-09-05. This is inconsistent with regular execution of the originally documented stop–backup–restart workflow.
    

These findings, together with the unfinished Phase 5 Wave 8 plan, indicate that the dedicated backup was not implemented as previously described. Other unexamined scheduling locations cannot be categorically ruled out.

**Capacity check (2026-10-26):**

|Item|Result|
|---|---|
|Plex appdata size|6.8G|
|ZFS mirror total capacity|3.62T|
|ZFS mirror available space|3.41T|
|ZFS mirror health|ONLINE|

Available ZFS capacity is sufficient to consider a dedicated backup solution, subject to the retention policy selected during implementation.

These findings describe the October state and are superseded by the December 27 readback. The original `/mnt/user/backups/plex/db/` destination is not the current archive destination.

### Recovery and monitoring

On `nas-prod-01`, inspect backups and scheduling without launching another job:

```bash
ls -lht /mnt/zfs-mirror/backups/plex | head -20
tail -50 /mnt/zfs-mirror/backups/plex/backup.log
cat /boot/config/plugins/dynamix/plex-backup.cron
```

To verify a selected archive, use its companion checksum from the backup directory (substitute the intended recovery point when the example has rotated out):

```bash
cd /mnt/zfs-mirror/backups/plex
sha256sum -c plex-20261227T120001Z-2201209.tar.zst.sha256
```

Correlate the `backup-plex-nas-prod-01` Healthchecks heartbeat with the host log. This is an archive-integrity check, not a full application recovery test.

Full application recovery and failure-path testing remain outstanding. This copy is stored on the same NAS, not an independent off-NAS backup. See `runbooks/backup-schedule.md`, `runbooks/backup-restore.md`, and `phases/phase-5-hardening.md`.

---

## Issues Encountered

|Issue|Resolution|
|---|---|
|DB restore permissions error|Extracted files owned by root — Plex runs as 2000:2000. Fixed with `chown -R 2000:2000` on restored files|
|Plex container media path after NFS restructure|Path updated from `/mnt/user` to `/mnt/user/data` after single `data` share was created in Wave 2|
|Dedicated Plex backup incorrectly documented as implemented|Investigation on 2026-10-26 found no configured script or expected destination. Corrected historical documentation; superseded by verified operational custom backup on 2026-12-27 (F12)|

---

## Notes

- Plex is not managed by Dockman — it lives on Unraid and is managed via the Unraid Docker UI
    
- The 4K library migration (existing 4K movies into Radarr 4K instance) is handled via Radarr's Movie Editor — see `services/media/radarr-4k.md`
    
- Future: 4K library expansion via Radarr 4K automated downloads