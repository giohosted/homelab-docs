# Backup Schedule

**Last Updated:** 2027-01-01 (Phase 5 PBS maintenance/notifications and ZFS watchdog; Trawl backup-scope qualification and F12 retained)
**Status:** Docker PBS active; December 27 fresh archives for all seven guests, December 26/28 maintenance successful. PVE/PBS Discord target tests passed; genuine warning/error event routing remains unverified. VM 107 isolated full-VM restore and local startup passed November 14; other guest restores and production-network recovery pending. Scheduled ZFS scrub passed December 15; photos snapshots recovered after December 20 startup issue, replacement array-start hook and external freshness watchdog manually tested January 1. Reboot, first scheduled watchdog heartbeat, retention pruning and snapshot sample recovery pending. F12 Plex archives/checksums/rotation/heartbeat verified; full Plex restore pending.

Reference document for backup jobs across Homelab v3. Lists what is configured, when jobs run, where backups are stored, and how their success is verified.

**Important:** A configured or enabled backup job does not guarantee that usable recovery points exist. Backup execution, archive availability, integrity, and restoration must be verified separately.

---

## Schedule Overview

| Time | Job | Source | Destination | Host | Status |
|---|---|---|---|---|---|
| 02:00 daily | PBS — VM & CT backup | All current Proxmox VMs/LXCs (stale exclusion for removed VM 103 remains) | nas-prod-01 `/mnt/zfs-mirror/backups/pbs` (direct ZFS bind mount) | pve-prod-01, pve-prod-02, pve-prod-03 | December 27 fresh archives for all seven guests; nodes 02/03 OK, node 01 one nonfatal EFI enrollment warning (VM 106) |
| 03:00 daily | rsync — stacks + appdata | `/opt/stacks` + `/opt/appdata` | nas-prod-01 `/mnt/user/backups/` | docker-prod-01 | Documented operational; latest execution not reverified |
| 03:00 daily | rsync — stacks + appdata | `/opt/stacks` + `/opt/appdata` | nas-prod-01 `/mnt/user/backups/` | auth-prod-01 | Documented operational; latest execution not reverified after VM migration |
| 03:00 daily | rsync — stacks + appdata | `/opt/stacks` + `/opt/appdata` | nas-prod-01 `/mnt/user/backups/` | immich-prod-01 | Documented operational; latest execution not reverified |
| Every 3 days, ~04:03 | Plex built-in DB backup | Plex library and blobs databases | `/mnt/user/appdata/plex` | nas-prod-01 | Last verified 2026-10-26 |
| 00:00 daily | PBS — Prune | nas-backups datastore | — | nas-prod-01 (PBS Docker) | December 28 successful; keep last 3, daily 7, weekly 4, monthly 3 |
| 04:00 Saturday | PBS — Garbage Collection | nas-backups datastore | — | nas-prod-01 (PBS Docker) | December 26 successful; 1h 00m 37s, 29.77 GB reclaimed |
| 05:00 Saturday | PBS — Verify | nas-backups datastore | — | nas-prod-01 (PBS Docker) | December 26 successful; 37m 29s; skip verified, reverify after 30 days |
| 06:00 daily | Dedicated Plex full-appdata backup | `/mnt/user/appdata/plex` | `/mnt/zfs-mirror/backups/plex` (direct ZFS) | nas-prod-01 | Operational; December 27 archives/checksums/rotation and Healthchecks heartbeat verified; full restore pending |
| Daily (ZnapZend-managed interval) | Local ZFS snapshots | `zfs-mirror/photos` | Same dataset/pool (local snapshots, not a separate copy) | nas-prod-01 | Enabled; observed midnight snapshots December 14–20 and December 30–January 1; actual pruning and reboot startup pending |
| 01:00 daily | Photos snapshot freshness watchdog | ZnapZend daemon and latest matching photos snapshot (<25h old) | Healthchecks.io `snapshot-photos-nas-prod-01` | nas-prod-01 User Scripts | Manual success/fail/recovery verified January 1; first scheduled heartbeat pending |
| Monthly, 15th at 12:00 | Native ZFS scrub (integrity maintenance, not a backup) | `zfs-mirror` | — | nas-prod-01 | Active and persistent cron verified; initial manual scrub passed December 13; scheduled December 15 scrub passed |
| TBD — Wave 8 | Synology ABB | nas-prod-01 `backups` share | Synology NAS | Synology | Not implemented |

**AI Observer:** `observer-prod-01` (VM 107) remains included in the cluster backup job on `pve-prod-01`. Its November 14 scheduled backup succeeded with the primary and EFI disks; the selected snapshot showed PBS Verify State **OK** and was restored to isolated VM 900 on `pve-prod-02`. Ubuntu boot, console login, and local MCP container startup succeeded. External connectivity and separate observer rsync backup remain unverified.

**Authentik:** `auth-prod-01` (VM 104) now runs on `pve-prod-03`. Its November 14 scheduled backup succeeded on the former host before migration, and a fresh manual snapshot backup succeeded from node 03 at 14:09:45 CST. The first scheduled backup from its new host remains to be observed.

The dedicated Plex full-appdata backup is operational as verified December 27. Synology ABB remains planned.

---

## Ordering Rationale

Jobs are sequenced intentionally:

1. **02:00 — PBS** runs first while the homelab is at its quietest.
2. **03:00 — rsync** runs after the scheduled PBS start, reducing intended overlap.
3. **04:00–06:00 — Plex maintenance** includes the built-in database backup every three days.
4. **04:00 Saturday — PBS GC** is scheduled after the regular backup window.
5. **05:00 Saturday — PBS Verify** is scheduled after GC.
6. **06:00 daily — dedicated Plex backup** runs after the documented maintenance window; stop–backup–restart may interrupt Plex. Check for overlaps with other NAS jobs.
7. **Synology ABB (Wave 8)** — intended to run after source backups complete so it captures consistent recovery data.
8. **ZFS scrub** — 15th of each month at noon, outside the usual overnight backup window and separated from the first-of-month array parity check. ZnapZend daily photos snapshots have been observed at midnight; a separate 01:00 watchdog checks daemon and snapshot freshness. Prune is scheduled at midnight; GC and verify may overlap if GC exceeds an hour.

Scheduling alone does not guarantee that jobs finish before the next job begins.

Following failure recurrence on October 31–November 2, PBS was migrated to Docker on Unraid. The November 5 scheduled backups succeeded on the then-two-node cluster, and a separate CT 100 file-level restoration was verified.

On November 13, the three-node cluster completed scheduled backups on nodes 01 and 03, and a manual VM 105 backup succeeded on the replacement node 02.

On November 14, scheduled PBS backups completed successfully on **all three current Proxmox nodes**, including the first verified scheduled backup from the replacement `pve-prod-02`.

Later that day, Authentik VM 104 was migrated to `pve-prod-03`, and its post-migration manual snapshot backup completed successfully.

Subsequent December 27–28 PBS coverage and scheduled maintenance were verified (see P5-01 below); continue routine monitoring. A full-VM recovery test of VM 107 subsequently passed on November 14, but other guest restores and production-network recovery remain untested.

---

## PBS Backup

**Backup configuration:** Proxmox VE Datacenter → Backup  
**PBS deployment:** `proxmox-backup-server` container on `nas-prod-01` (Unraid)  
**Image:** `ayufan/proxmox-backup-server:latest` (unofficial; installed PBS UI version 4.2.0 at last verification)  
**PBS endpoint:** `192.168.30.16:8007` (Services VLAN; Host networking may also expose 8007 on the NAS management IP)  
**UI:** `https://192.168.30.16:8007`  
**Proxmox storage ID:** `pbs-prod-01` (existing ID preserved)  
**PBS datastore:** `nas-backups`  
**Container datastore path:** `/backups`  
**NAS datastore path:** `/mnt/zfs-mirror/backups/pbs`  
**Storage:** `zfs-mirror/backups` ZFS dataset, not a separate PBS-specific dataset  
**Old PBS (historical):** VM 103 previously ran on the original `pve-prod-02` at `192.168.30.12`; it was stopped during the November 3–5 migration, then **destroyed before the November 13 Proxmox host replacement**. It is no longer an available rollback artifact. Do not attempt to revive an obsolete PBS configuration against the active datastore.

Proxmox guests back up to the existing `pbs-prod-01` storage definition on all **three** cluster nodes.

The cluster-wide storage definition points to the Docker-based PBS endpoint, uses a dedicated API token, and still targets `nas-backups`.

The datastore is bind-mounted from the physical ZFS path; PBS no longer reads its datastore through the old VM's NFSv3 → Unraid `shfs`/FUSE path. The NAS's other NFS exports and share configuration were not changed.

### Container Configuration and Safeguards

- **Docker image:** `ayufan/proxmox-backup-server:latest` (unofficial third-party build, described by its maintainer as unmaintained; do not assume it follows official Proxmox releases).
- **Networking:** Host; PBS accessed by the PVE nodes at `192.168.30.16:8007`. Confirm intended access restrictions because the process may also bind to `192.168.10.10:8007`.
- **Privileges:** Unraid Docker template `Privileged` disabled.
- **Persistent mappings:** `/mnt/user/appdata/pbs/etc` → `/etc/proxmox-backup`, `/mnt/user/appdata/pbs/logs` → `/var/log/proxmox-backup`, `/mnt/user/appdata/pbs/lib` → `/var/lib/proxmox-backup`.
- **Datastore mapping:** `/mnt/zfs-mirror/backups/pbs` → `/backups` (read/write); `pbs` root owned by `34:34` with mode `755`, `.chunks` owned by `34:34` with mode `750` following the reuse permission check.
- **Timezone:** `America/Chicago`.
- **Extra Docker parameters:** `--restart unless-stopped --memory=2g --mount type=tmpfs,destination=/run --stop-signal=SIGHUP`.
- **Auto-start:** Enabled; actual start-after-ZFS-mount ordering has not been independently validated.
- **Backup data:** Existing groups/snapshots reused; 7 groups / 91 snapshots visible immediately after registration (point-in-time migration observation, not a current count).
- **Update management:** Via Unraid's container image update/recreation workflow, not an in-container `apt upgrade`. The November 5 live integration reported no image update available, but the latest image was older than official PBS 4.2.8 documentation. Monitor image maintenance and security fixes.
- **Subscription:** No subscription is required for core PBS features. The GUI no-subscription warning is expected; do not modify distributed application code merely to remove it.

### Authentication

- Local emergency administrator: `admin@pbs`, default password changed and stored privately.
- Human SSO administrator: `gio@authentik`, Admin permission on `/`. The existing `OIDC - Proxmox` Authentik provider was reused for PBS; its redirect URI was updated to `https://192.168.30.16:8007`. The shared OIDC client secret was rotated, and fresh interactive SSO logins passed on PBS and both then-existing PVE nodes on November 5.
- A fresh Authentik SSO functional test also passed following the November 14 VM migration. The individual Proxmox endpoints tested were not itemized in that confirmation; current OIDC redirect configuration for node 03 has not been independently read back.
- Scheduled PVE backups: `pve-backup@pbs!pve-cluster` API token. Parent `pve-backup@pbs` and token both have `DatastoreBackup` permission for `/datastore/nas-backups`; all seven existing backup groups were reassigned to the token identity.
- Secrets, webhook URLs, password values, and OIDC client secret are intentionally excluded from documentation; store them in Bitwarden or the appropriate protected configuration.

### Maintenance and Alerts

- **Prune:** daily; keep-last 3, keep-daily 7, keep-weekly 4, keep-monthly 3; hourly/yearly unset.
- **Garbage collection:** Saturday `04:00`.
- **Verification:** Saturday `05:00`, skip previously verified snapshots unless older than 30 days; UI showed 1 read thread and 4 verification threads.
- **Discord:** `Discord` webhook target test delivered to `#homelab-alerts` on November 5; `default-matcher` was edited to select warning/error severities. The matcher was not independently read back via CLI after that edit, and a real failure-event delivery test was not performed.
- **Capacity planning:** Operator preference ~500 GB soft PBS budget, not a quota. Avoid equating total ZFS dataset usage with PBS-exclusive storage.

**November 14 observation:** Successful scheduled tasks on nodes 02 and 03, and the manual Authentik backup, reported `notification was not matched by any matcher`. This is not a backup failure; it reflects the configured notification matching behavior for those events. It does not verify that actual warning/error notifications will be delivered.

### Verified Backup Job Configuration

The job settings were verified through live Proxmox inspection during the October incident, retained through the November 5 PBS migration, and re-read November 14 after the three-node architecture and guest migrations.

The job remains enabled and selects all existing cluster guests.

| Setting | Value |
|---|---|
| Job ID | `backup-54015f90-26e5` |
| Enabled | Yes |
| Schedule | 02:00 daily |
| Backup mode | Snapshot |
| Target storage | `pbs-prod-01` |
| Guest selection | All guests |
| Excluded guest | VM 103 (removed guest; stale exclusion retained, harmless) |
| Notification mode | Proxmox notification system |
| Notes template | `{{guestname}}` |

The job is cluster-wide and runs on each applicable Proxmox node. Current nodes are `pve-prod-01`, `pve-prod-02`, and `pve-prod-03`.

**November 14 verification:**

- Job enabled.
- Three-node cluster online and quorate.
- Backup target available on all three nodes.
- Job selection includes all seven existing Proxmox guests.
- Guest disk selection includes the relevant VM system disks and EFI disks, and both LXC root filesystems.
- Successful scheduled executions observed on all three nodes.

**VM 103 exclusion:** VM 103 was destroyed before the November 13 physical node replacement. The backup job still explicitly excludes ID 103, but **there is no existing VM 103 to back up**.

This stale setting is not blocking current guests. Consider removing it during a separate validated backup-job housekeeping review.

The Unraid Docker PBS configuration and the NAS datastore itself are **not protected by this PVE VM backup job**.

### Verified Guest Selection

**Current guest placement — November 14, 2026, after Authentik migration:**

| VMID | Guest | Current Proxmox node | Included in job |
|---|---|---|---|
| 100 | dns-prod-01 | pve-prod-01 | Yes |
| 101 | docker-prod-01 | pve-prod-01 | Yes |
| 102 | dns-prod-02 | **pve-prod-03** | Yes |
| 104 | auth-prod-01 | **pve-prod-03** | Yes |
| 105 | immich-prod-01 | **pve-prod-02** (replacement Dell) | Yes |
| 106 | dragonwilds-server | pve-prod-01 (stopped) | Yes; stopped VM was backed up November 14 |
| 107 | observer-prod-01 | pve-prod-01 | Yes |

**Retired ID 103 is absent from the live guest inventory.** It remains only as an outdated exclusion in the job definition.

**Current disk coverage:**

| VMID | Guest | Included backup volumes |
|---|---|---|
| 100 | dns-prod-01 | `rootfs` |
| 101 | docker-prod-01 | `scsi0`, `efidisk0` |
| 102 | dns-prod-02 | `rootfs` |
| 104 | auth-prod-01 | `scsi0`, `efidisk0` |
| 105 | immich-prod-01 | `scsi0`, `efidisk0` |
| 106 | dragonwilds-server | `scsi0`, `efidisk0` |
| 107 | observer-prod-01 | `scsi0`, `efidisk0` |

These volumes were confirmed through the live Proxmox backup-job inspection on November 14.

**Important external-data limitation:** Immich's photo library resides on an NFS mount from Unraid. That external NAS photo storage is not included merely because VM 105's virtual disks are backed up. Its protection must be provided separately.

**Historical November 5:** The 02:00 job on `pve-prod-01` completed `OK` at 02:05:50 CST (347 seconds); the original `pve-prod-02` job completed `OK` at 02:04:30 CST (265 seconds). Those results predate the node replacement.

**Historical November 13:** The scheduled job on node 03 captured CT 102 and VM 105 before VM 105 was moved to the replacement node 02. A separate manual backup of VM 105 then succeeded from the new Dell at 17:16 CST.

**November 14:** The first scheduled run on replacement node 02 succeeded. Node 03 successfully backed up CT 102 at 02:00 and VM 104 manually at 14:09 after its migration.

Backup execution does not, by itself, verify full guest restoration.

### Scheduled Backup Execution — November 14, 2026

The latest scheduled backup cycle was inspected through Proxmox task history and task logs.

| Node | Start (CST) | End (CST) | Guests processed | Result |
|---|---|---|---|---|
| pve-prod-01 | 02:00:03 | 02:03:45 | 100, 101, 104, 106, 107 | `TASK OK` |
| pve-prod-02 | 02:00:00 | 02:01:14 | 105 | `TASK OK` |
| pve-prod-03 | 02:00:02 | 02:00:20 | 102 | `TASK OK` |

All three scheduled executions were successful.

**Node 01:**

- CT 100 (`dns-prod-01`) backed up successfully.
- VM 101 (`docker-prod-01`) backed up successfully.
- VM 104 (`auth-prod-01`) backed up successfully while still hosted on node 01.
- VM 106 (`dragonwilds-server`) was stopped, but its virtual disks were backed up successfully using stop mode.
- VM 107 (`observer-prod-01`) backed up successfully.
- Overall job returned `TASK OK`.

**Node 02:**

- VM 105 (`immich-prod-01`) backed up successfully.
- Its 32 GiB system disk and EFI disk were included.
- The task reported incremental reuse of 25.81 GiB (80%).
- Overall job returned `TASK OK`.
- This was the **first independently verified scheduled backup on the replacement Dell OptiPlex 5000 SFF**.

**Node 03:**

- CT 102 (`dns-prod-02`) backed up successfully.
- Its root filesystem was included.
- The backup completed in approximately nine seconds.
- Overall job returned `TASK OK`.

**Timing clarification:** The November 14 scheduled backups ran before the Authentik migration. Therefore, VM 104 appeared in node 01's scheduled log, not node 03's. A fresh backup from node 03 was performed separately later that day.

### Authentik Post-Migration Backup — November 14, 2026

**Status:** Completed successfully.

After moving VM 104 (`auth-prod-01`) from `pve-prod-01` to `pve-prod-03`, the operator executed:

```bash
vzdump 104 --storage pbs-prod-01 --mode snapshot
```

**Source:** `pve-prod-03`  
**Target:** `pbs-prod-01` (`nas-backups`)  
**Backup mode:** Snapshot  
**Started:** November 14, 2026, 14:09:01 CST  
**Completed:** November 14, 2026, 14:09:45 CST  
**Result:** `TASK OK`

| Metric | Observed result |
|---|---|
| Guest | VM 104 — auth-prod-01 |
| Source node | pve-prod-03 |
| Primary virtual disk | 32 GiB, included |
| EFI disk | Included |
| Sparse zero data | 11.59 GiB (36%) |
| Reused backup data | 30.52 GiB (95%) |
| Virtual disk size processed | 32.00 GiB |
| Reported transfer throughput | 744.7 MiB/s |
| Job duration | Approximately 44 seconds |
| Job result | Backup job finished successfully |

The task log confirmed that the primary VM disk and EFI disk were included.

The backup ran with the guest active and used the QEMU guest agent's filesystem freeze/thaw operations.

The successful backup demonstrates that VM 104 can execute a PBS backup from its new Proxmox host.

**Validation boundaries:**

- The new backup is not equivalent to an isolated full-VM restore.
- Individual archive integrity verification remains separate from successful backup execution.
- The first scheduled 02:00 backup of VM 104 from `pve-prod-03` has not yet been observed.
- Future backup-job history should show VM 104 under node 03.

See `services/infra/authentik.md` and `architecture/compute/pve-prod-03.md` for the migration and application validation history.

### Isolated AI Observer Full-VM Restore — November 14, 2026

**PASSED (isolated recovery scope):** A PBS-verified VM 107 backup (`vm/107/2026-11-14T08:03:37Z`; Verify State **OK**) was restored to temporary VM 900 on `pve-prod-02` using separate `local-zfs` disks. Unique identity was enabled; Start after restore was disabled. While stopped, the restored VM's `net0` adapter was removed and Start at boot was disabled before first boot.

VM 900 booted Ubuntu 26.04.1 LTS, allowed console login, mounted its root and EFI filesystems, and started the four AI Observer MCP containers (three healthy, one running). The operator reported the tunnel units looked good. No production NIC or external connectivity was enabled for the test VM. VM 900 was shut down and deleted; final Proxmox checks showed VM 900 absent and production VM 107 running.

**Scope boundary:** This verifies restore, local boot, and local service startup—not production-network failover, recovered external MCP/tunnel connectivity, or every credential. A separate operator-confirmed Secure Boot maintenance restart of production VM 107 occurred the same evening and was not part of the restore test. The tested snapshot predates that later maintenance. Other guests and PBS recovery still require separate validation.

The authoritative step-by-step test record and safety checks are maintained in `runbooks/ai-observer-operations.md` under **Isolated AI Observer Full-VM Restore — November 14, 2026**.

### Retention

**Configured and visually verified on the new PBS Docker instance, November 5:** daily prune with keep-last `3`, keep-daily `7`, keep-weekly `4`, keep-monthly `3`; keep-hourly and keep-yearly unset.

The PVE storage definition retains `prune-backups keep-all=1` so PBS owns datastore retention.

Successful scheduled prune/GC/verify executions were later confirmed December 26–28; see P5-01 below.

The ~500 GB desired PBS storage budget is a soft planning threshold rather than an enforced quota.

### Monitoring

**PVE notification system:** Enabled for the scheduled job.

On PBS, the new `Discord` webhook target delivered an explicit test notification into `#homelab-alerts`; its default matcher was manually configured for `warning` and `error` notifications.

Actual warning/error job-event delivery remains untested, as does the exact saved matcher configuration via CLI.

**Healthchecks.io:** A dedicated PBS heartbeat has not been independently confirmed as configured.

The November 14 successful operations are historical execution evidence. December 27–28 verification is recorded below; real warning/error routing and comprehensive restoration remain distinct.

---

### P5-01 — PBS operational verification (December 27–28, 2026)

Direct PBS UI (version 4.2.0), datastore `nas-backups`, root namespace, showed fresh December 27 02:00 backups for all seven current guests:

| Group | Guest | Snapshots | Verify OK |
|---|---|---:|---:|
| ct/100 | dns-prod-01 | 18 | 17 |
| ct/102 | dns-prod-02 | 18 | 17 |
| vm/101 | docker-prod-01 | 18 | 17 |
| vm/104 | auth-prod-01 | 18 | 17 |
| vm/105 | immich-prod-01 | 18 | 17 |
| vm/106 | dragonwilds-server | 16 | 15 |
| vm/107 | observer-prod-01 | 16 | 15 |
| **Total** | | **122** | **115** |

These are point-in-time counts. Seven entries were not marked OK in the group summary (consistent with recently created snapshots); the summary showed no verification failures but does not establish individual verification of all seven latest snapshots. Use PBS Content and individual Verify State for recovery-point selection.

Maintenance jobs were read back in PBS:

| Job | Schedule (local) | Verified result |
|---|---|---|
| Prune | Daily 00:00; keep last 3, daily 7, weekly 4, monthly 3 | December 28 successful |
| Garbage collection | Saturday 04:00 | December 26 successful; 1h 00m 37s; 29.77 GB reclaimed, 0 B pending |
| Verify | Saturday 05:00; skip already verified; reverify after 30 days | December 26 successful; 37m 29s |

GC exceeded its nominal one-hour window by 37 seconds; actual overlap with verification was not established. Both completed successfully. Retain current schedules and monitor duration rather than changing healthy jobs without evidence.

The cluster-wide daily 02:00 snapshot job still includes all seven current guests, with a stale exclusion for deleted VM 103. December 27 task review: nodes 02 and 03 completed OK; node 01 had one recurring warning (also seen December 24–26). All four node 01 guest backups completed; the warning was associated with the EFI certificate enrollment configuration of stopped VM 106 (missing `ms-cert=2023k`). The overall backup job log reported success. The operator indicated the unused game server may be retired; no VM deletion, EFI changes, or backup-job changes were performed. Review any remaining warning if the VM is retained.

**MCP visibility boundary:** The Proxmox observer's backup and storage-content listings returned zero entries despite the PBS UI showing current archives. A storage query also returned HTTP 403 mentioning `Datastore.Allocate`. Neither is evidence of missing backups. Prefer PBS UI and task logs for archive availability and verify state; retain the read-only privilege boundary. No additional privileges were granted.

### P5-02 — PVE and PBS notification routing (December 28, 2026)

PVE and PBS have independent notification systems. The PVE backup job uses the notification-system mode. UI inspection showed Discord webhook targets enabled, mail-to-root disabled, and the default matchers routing warning/error events. The PBS target test had succeeded November 5; the operator confirmed a fresh PVE Discord target test succeeded. The PVE matcher comment was corrected to `Route all warning and error notifications to Discord.` No matcher logic or backup schedule was changed.

The node 01 task log contained `INFO: Backup job finished successfully`, `INFO: notification was not matched by any matcher`, and `TASK WARNINGS: 1`. The task's aggregate warning status and notification severity are separate; the successful job may have generated an informational notification excluded by the warning/error matcher. Its precise event severity was not independently established. This is not evidence of a failed backup or a broken webhook.

**Verification boundary:** Target delivery and saved UI routing were checked. A genuine production warning/error notification traversing the matcher was not independently observed; do not intentionally cause a backup failure to test it. Monitor the next genuine event.

---

## PBS Docker Migration — November 3–5, 2026

**Status:** Migration implemented; initial backup, integrity, and file-level restore validation passed. Full-guest restore and longer-term reliability remain unverified.

After the October 30 temporary proxy restart, scheduled backups failed again on October 31, November 1, and November 2 on both PVE nodes.

The same PBS proxy process held a stale NFS `.lock` descriptor (`ESTALE`), proving recurrence of the immediate failure mechanism; the original invalidation trigger was not isolated.

With the user's explicit decision to forgo a new protective ZFS snapshot and accept potential loss of historical archives, VM 103 was gracefully stopped on **the then-current OptiPlex 3070 Micro pve-prod-02**.

The PBS server was freshly configured using the Unraid Community Apps template with image `ayufan/proxmox-backup-server:latest`.

**At the November 5 verification, the old VM was still stopped; it was subsequently destroyed before the November 13 host replacement.**

The existing ZFS datastore was registered with **Reuse existing datastore**; its root directory mode was changed from `700` to `755` after PBS rejected the ownership/permission check.

No recursive ownership change or datastore wipe was performed.

The original `pbs-prod-01` PVE storage definition was preserved; the endpoint changed from `192.168.30.12` to `192.168.30.16`, and authentication changed from `root@pam` to the least-privilege token `pve-backup@pbs!pve-cluster`.

Its TLS fingerprint was replaced with the new PBS certificate fingerprint; the token secret and certificate private material are not documented here.

Proxmox's `server` field is fixed in the `pvesm set` API and was updated by editing the corresponding `server` line in cluster-wide `/etc/pve/storage.cfg`.

Password/identity/fingerprint were updated through `pvesm set`. No duplicate storage ID was created.

**Verified November 5:**

- Manual CT 100 (`dns-prod-01`) snapshot at 00:36 CST: `TASK OK`, completed in approximately four seconds, reused approximately 79.7% of its file data against the previous manifest.
- PBS integrity verification of the new CT 100 snapshot: passed (user-confirmed).
- PVE 02:00 scheduled jobs: `OK` on both then-existing nodes, independently checked via live Proxmox task history.
- File-level recovery: `/etc/hostname` downloaded from CT 100 backup and contents checked by the operator. **No full VM/CT recovery test was performed.**
- Authentik SSO: fresh logins succeeded on Docker PBS and both PVE nodes after the shared provider secret was rotated.
- Discord webhook target: explicit test delivered; matcher setup was reported complete.
- Docker container remained `RUNNING` with auto-start enabled in subsequent live Unraid inspection.

**Subsequent verification:**

- November 13: Three-node cluster backup operation was validated.
- November 14: All three current Proxmox nodes completed successful scheduled backups.
- November 14: A separate manual VM 104 backup succeeded from `pve-prod-03` after migration.

**Remaining operational checks:** Monitor later scheduled backups, verify that prune/GC/weekly verify jobs run normally, consider an isolated full guest restore, examine host-networking exposure on port `8007`, and plan secure backup/recovery of the new PBS appdata plus datastore.

The third-party container image's maintenance lag relative to official PBS should be reviewed periodically.

---

## PBS Backup Incident — October 2026 (Historical)

**Status as of October 30:** Immediate operational failure cleared temporarily; the same stale-handle problem recurred October 31–November 2 and the PBS deployment was replaced November 3–5.  
**Identified:** 2026-10-29 local / 2026-10-30 UTC  
**Last confirmed successful execution at time of this incident record:** October 30, 2026 at 02:00 CDT, on both PVE nodes  
**Affected systems:** pve-prod-01, the **original OptiPlex 3070 Micro** pve-prod-02 (not the November 13 replacement), pbs-prod-01, and the Unraid NFS datastore

### Failure History and Recovery-Point Exposure

- The October 29 02:00 backup job failed for CT 100, VMs 101/104/106/107 on pve-prod-01 and CT 102/VM 105 on pve-prod-02. The clients reported `connection reset` and `HTTP/2.0 connection failed`.
- The latest 30 daily tasks queried on pve-prod-01 (September 30–October 29) showed `job errors`; recent tasks on pve-prod-02 also failed. These results do not establish the exact first failure date.
- Inspection of the PBS datastore through its web UI and direct ZFS path showed older snapshots, including August 12 backups with existing manifests and previously reported `Verify OK` status. October 29 failed attempts left empty snapshot directories without `index.json.blob`.
- Prior to the successful October 30 run, no complete snapshot manifest was found for VM 106 or VM 107. The read-only Homelab Proxmox integration returned zero archives for some guests even when older archives were visible through PBS; treat that as an API/visibility limitation, not proof of absent backups.

### Confirmed Immediate Failure Mechanism

PBS's own `proxmox-backup-proxy` logs recorded `TASK ERROR: unable to get shared lock - ESTALE: Stale file handle` at the same moment backups failed.

This was reproduced during a manual CT 100 backup at **2026-10-30 00:31:10 CDT**.

The proxy was PID `594`, started on August 11, and held file descriptor `21` for `/mnt/backups/pbs/.lock`.

`readlink /proc/594/fd/21` showed `.lock (deleted)` and `stat -L /proc/594/fd/21` returned `Stale file handle`.

Meanwhile, opening the current `.lock` pathname and acquiring new `flock` and POSIX `fcntl` shared locks succeeded.

The old and new references reported the same inode number; the old descriptor itself was invalid.

This establishes a **stale, long-lived NFS file reference in the running PBS proxy** as the immediate mechanism behind the failed lock acquisition.

It does **not** establish which upstream event invalidated that reference.

### NAS/NFS Evidence and Unresolved Trigger

*This section records the former VM-based PBS access path. It is not the current Docker deployment.*

- Unraid pool `zfs-mirror` was `ONLINE`, with zero reported READ, WRITE, or CKSUM errors and no known data errors.
- PBS mounted `192.168.30.16:/mnt/user/backups` at `/mnt/backups` using **NFSv3** and systemd automount. `/mnt/user` uses Unraid `fuse.shfs`; `/mnt/zfs-mirror/backups` is the direct ZFS dataset.
- Unraid's share configuration placed `backups` only on `zfs-mirror`; the `backups`, `photos`, and `system` directories were found only under `/mnt/zfs-mirror`. `fuse_remember="330"` and **Permit exclusive shares = No** were confirmed.
- The underlying ZFS `.lock` file's timestamps dated to March 18, 2026; the `shfs` process had run since July 28. The original file-handle invalidation event was not proven. FUSE/NFS handle management remains a leading hypothesis, not a confirmed originating root cause.
- The PBS NFS client at that time used a `soft` mount and the Unraid NFS export had `async` enabled. These durability choices warranted review; neither was changed during the incident.

### Corrective Action Completed — October 30

Following a check that PBS reported no active tasks, the operator manually executed:

```bash
systemctl restart proxmox-backup-proxy
```

The proxy restarted at **00:55:42 CDT** with new PID `1372698`; the former proxy and its stale file descriptor were closed.

No PBS VM reboot, Unraid restart, NFS remount, export change, datastore move, or backup deletion was performed.

**Verification evidence:**

| Test | Observed result |
|---|---|
| Manual CT 100 backup, 00:57 CDT | `TASK OK`; new snapshot `ct/100/2026-10-30T05:57:23Z` visible in PBS |
| CT 100 integrity verification, 01:02 CDT | `TASK OK`; root archive and catalog checked with **0 errors** |
| Scheduled pve-prod-01 job, 02:00–02:22 CDT | `TASK OK`; CT 100 and VMs 101, 104, 106, 107 completed |
| Scheduled pve-prod-02 job, 02:00–02:05 CDT | `TASK OK`; CT 102 and VM 105 completed |

The two scheduled task results and guest completion messages were independently confirmed through the live Homelab Proxmox integration on October 30.

The new backup snapshots for all guests have **not** all undergone separate integrity verification or restoration testing.

### Operational Decision and Remaining Work (as of October 30; Superseded)

*The monitoring-only decision below predates the November Docker migration. It is preserved for incident history.*

The operator chose to retain the existing NAS storage architecture and monitor the configured Discord backup alerts rather than introduce immediate NFS/FUSE changes.

**Permit exclusive shares remains disabled**; no dedicated direct-ZFS NFS export was implemented.

A FUSE-free PBS-specific export was an **unimplemented option for evaluation only**, not the current configuration or a guaranteed cure for NFS handle failures.

At the time, the outstanding work was:

1. Monitor subsequent scheduled runs on both PVE nodes and confirm Discord failure-alert delivery.
2. Verify the new PBS snapshots for remaining guests, especially VM 106 and VM 107, and confirm usable recovery points.
3. Plan and perform an isolated, non-destructive restoration test; protect production IPs, secrets, and tunnel identities.
4. Revisit NFS/FUSE and mount durability if the stale-handle problem recurs, without assuming FUSE caused the original invalidation.
5. Reconfirm current retention/prune behavior before relying on older recovery windows; avoid manual prune, GC, or datastore-file deletion as troubleshooting shortcuts.
6. Establish an independent recovery strategy for then-excluded PBS VM 103.

**Incident classification at the time:** Backup execution operationally recovered, but not considered permanently resolved or end-to-end recovery-tested.

**Subsequent disposition:** The NFS-based PBS VM architecture was replaced by Docker PBS with direct-ZFS datastore access in November 2026. VM 103 was subsequently destroyed.

---

## AI Observer — Backup and Recovery

**Host:** observer-prod-01  
**IP:** 192.168.30.17  
**Proxmox VMID:** 107  
**Proxmox node:** pve-prod-01  
**Status:** November 14 VM 107 snapshot showed PBS Verify State **OK** and passed isolated restoration as VM 900, including OS boot and local MCP container startup; external connectivity untested.

AI Observer hosts the read-only Proxmox, Unraid, Komodo, and UniFi MCP integrations with their OpenAI Secure MCP Tunnel clients.

Although the VM is included in the nightly PBS job, its full recoverability has not been established.

### Backup Coverage

The Proxmox backup-job inspection confirmed that VM 107's virtual disks are included:

- `scsi0` — primary 20 GiB virtual disk.
- `efidisk0` — EFI disk.

When a complete VM-level backup succeeds, data stored on included VM disks is normally captured as part of that backup.

This means the Git-excluded application configuration and systemd files located on the primary VM disk are not inherently excluded just because they live outside `/opt/stacks`.

However, that protection exists only when a usable VM backup has been created.

**Historical finding:** VM 107's October 29 scheduled backup failed, but its October 30 scheduled backup completed successfully (`TASK OK`) on pve-prod-01.

**Current finding (November 14):** The scheduled VM 107 backup again completed successfully. Its 20 GiB system disk and EFI disk were included. The task log reported approximately 98% data reuse.

Subsequently on November 14, the chosen VM 107 snapshot showed PBS Verify State **OK** and passed isolated VM restoration to VM 900 with local boot and Docker startup checks. Other snapshots and production-connected recovery remain untested.

### Configuration and Credentials Requiring Recovery

| Path | Purpose | Recovery consideration |
|---|---|---|
| `/opt/stacks/proxmox-mcp/compose.yaml` | Proxmox MCP Docker Compose configuration | Version-controlled in `homelab-infra` |
| `/opt/stacks/proxmox-mcp/.env` | Proxmox API connection, MCP authentication, and settings | Git-excluded secret configuration |
| `/etc/tunnel-client/config.yaml` | Proxmox tunnel identity, MCP routing, credential-file references | Host-level configuration, not in Git |
| `/etc/tunnel-client/openai-runtime.key` | OpenAI runtime API key | Protected secret |
| `/etc/tunnel-client/mcp-authorization` | MCP bearer authorization header | Protected secret |
| `/etc/systemd/system/tunnel-client.service` | Proxmox tunnel systemd service | Host-level service unit |
| `/opt/tunnel-client/` | Tunnel-client binaries and supporting files | Installed binaries; reproducible from verified official releases |

The table retains the original Proxmox integration recovery paths.

**Subsequent architecture change:** AI Observer now runs four MCP integrations and four independently configured OpenAI Secure MCP Tunnels. Recovery must also account for the Unraid, Komodo, and UniFi MCP deployments, their separate tunnel configuration directories, systemd service units, runtime identities, and protected credentials.

The authoritative complete inventory belongs in `services/infra/ai-observer.md` and `runbooks/ai-observer-operations.md`. Do not assume restoration of the original Proxmox tunnel alone constitutes full AI Observer recovery.

### Current Protection

- MCP Compose configuration exists in the private `homelab-infra` repository.
- Sensitive credentials were retained separately through the established Bitwarden workflow.
- The scheduled PBS job includes VM 107.
- VM 107 completed a scheduled PBS backup on November 14; the selected snapshot showed PBS Verify State **OK** and successfully restored as isolated VM 900, booting Ubuntu with the four MCP containers running.
- No independent observer file-level backup job has been verified.
- **Completed November 14:** Isolated VM 107 restoration to temporary VM 900, OS boot, and local service startup. External MCP/tunnel functionality remains untested in the restored guest.

Existing rsync jobs on docker-prod-01, auth-prod-01, and immich-prod-01 do not automatically protect observer-prod-01.

### Recovery Design Requirements

The preferred recovery design is:

1. **VM-level recovery:** Maintain successful PBS backups of observer-prod-01.
2. **Source-controlled configuration:** Recover committed MCP Compose configuration from `homelab-infra`.
3. **Credential recovery:** Preserve required credentials in Bitwarden or another approved secure recovery location.
4. **Host-level configuration recovery:** Ensure all tunnel configurations, systemd units, and permissions can be restored.
5. **Verified restoration:** Test the recovery procedure without unexpectedly overwriting the production observer VM.

A successful full-VM restoration should preserve the included virtual-disk contents, including protected configuration files, assuming the backup was complete and the data was present when the backup was taken.

A fresh installation using Git alone will not restore the complete observer environment.

### Additional Backup Decision

A separate encrypted configuration backup may be considered for the observer if VM-level backups and Bitwarden recovery are insufficient for the desired recovery objectives.

This would need to account for:

- Encryption at rest and during transfer.
- Secure key storage and recovery.
- Restricted access to API tokens and bearer credentials.
- Backup scheduling and retention.
- Restore testing.
- Avoiding accidental inclusion of secrets in Git.

**Status:** Not implemented. Do not assume a separate observer configuration archive currently exists.

### Verification Required

Before marking AI Observer backups complete:

- **Confirmed:** VM 107 scheduled backup completed successfully November 14.
- Confirm a recent VM 107 archive is visible in PBS.
- Independently verify snapshot integrity.
- Establish and test a safe recovery procedure.
- Confirm that Bitwarden contains the credentials necessary to rebuild all four integrations.
- Confirm restored tunnel and MCP services can perform expected read-only checks.

See `services/infra/ai-observer.md`.

The detailed recovery procedure belongs in `runbooks/ai-observer-operations.md`.

---

## rsync — Stacks & Appdata

**Script location:** `/usr/local/bin/backup-appdata.sh` on each participating Docker host  
**Log location:** `/var/log/backup-appdata.log`  
**SSH key:** `/root/.ssh/backup_rsa`  
**Scheduled via:** Root crontab  
**Run manually:** `sudo /usr/local/bin/backup-appdata.sh`  
**Transport:** SSH and rsync to nas-prod-01 at `192.168.30.16`

### Participating Hosts

- docker-prod-01
- auth-prod-01
- immich-prod-01

observer-prod-01 is **not** included in the currently documented rsync backup deployment.

**November 14 Authentik migration:** The existing `auth-prod-01` guest was moved to a different Proxmox node. Its guest filesystem, hostname, and IP address were preserved.

The migration does not itself establish whether the root cron job executed successfully after relocation. The next execution of its rsync backup should be checked in the guest log and Healthchecks.io.

### What Is Backed Up

- `/opt/stacks` — Compose configuration and Git-excluded `.env` files.
- `/opt/appdata` — Container configuration and persistent application data stored under that path.

This is a separate file-level backup system from PBS.

**Important distinction:** PBS VM backups can capture files inside included virtual disks. The rsync jobs provide separate file-level recovery copies and operational flexibility rather than compensating for an inherent inability of PBS to capture guest files.

### Torrent Stack Host-local Recovery Dependencies — December 12, 2026

The torrent stack Compose and persistent appdata live within the documented rsync scope, including the hardened port-forwarding script and Shelfmark configuration. The host-local registration executable `/usr/local/bin/mam-ip-register.py` and its systemd service/timer are outside those two paths; the Komodo stack settings and its Post Deploy hook are not part of the torrent Compose file. A complete recovery must account for these dependencies and any separately managed credentials. PBS may capture guest-disk files if the relevant disk is included; current recovery-point coverage and Komodo configuration backup were not checked during this audit. No new backup job has been implemented. See `services/torrent/gluetun.md`, `runbooks/updating-containers.md` and `runbooks/backup-restore.md`.

### Trawl Pilot — Backup Scope (January 1, 2027)

Trawl's Compose configuration is stored in `/opt/stacks/trawl/compose.yaml`, within the documented `docker-prod-01` rsync source path. Its dashboard metrics use the Docker named volume `trawl_trawl_metrics` (mounted at `/data/metrics`), not a documented bind mount under `/opt/appdata`. The volume's host location, actual coverage by rsync or PBS, and recoverability have not been verified. In-memory cache contents are not persistent recovery data. The externally managed `trawl` bridge network is an additional reconstruction dependency, not created automatically by the Compose files. No new backup job or restore test was performed as part of this pilot. See `services/media/trawl.md` and `runbooks/backup-restore.md` before treating dashboard history as protected.

### Behavior

The documented rsync implementation is a rolling mirror using `--delete`.

The destination is synchronized with the source.

This does not provide independent historical file versions.

If a file was deleted or corrupted before the latest successful rsync operation, the backup mirror may reflect that state.

Versioned recovery through Synology ABB remains planned for Phase 5 Wave 8.

### Healthchecks.io

The existing backup monitoring uses Healthchecks.io.

| Host | Check |
|---|---|
| docker-prod-01 | `backup-appdata-docker-prod-01` |
| auth-prod-01 | `backup-appdata-auth-prod-01` |
| immich-prod-01 | `backup-appdata-immich-prod-01` |

The raw Healthchecks ping URLs are not reproduced here because they contain credential-like identifiers that can be used to send heartbeat signals.

Retain those URLs securely in the service configuration and a suitable credential manager rather than embedding them in general documentation.

**Verification (December 27, F12):** All three documented rsync checks were green with last ping approximately 15 hours earlier. Their underlying logs and recovery contents were not independently rechecked. The dedicated Plex check was also green.

The existing URLs should be reviewed and rotated if their exposure in earlier documentation is considered inappropriate.

---

## Plex — Built-in Database Backup

**Host:** nas-prod-01  
**Managed by:** Plex Media Server → Settings → Scheduled Tasks  
**Schedule:** Every three days during the 04:00–06:00 maintenance window  
**Status:** Last verified operational on 2026-10-26

### Source and Backup Location

`/mnt/user/appdata/plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases/`

### What Is Backed Up

- Plex library database.
- Plex library blobs database.

### Verified Backup Dates

- 2026-10-16
- 2026-10-19
- 2026-10-22
- 2026-10-25

Both databases had dated backup copies for all four dates, created around 04:03–04:04.

### Verification Command

```bash
find "/mnt/user/appdata/plex/Library/Application Support/Plex Media Server/Plug-in Support/Databases" \
  -maxdepth 1 -type f \
  -printf '%TY-%Tm-%Td %TH:%TM | %s bytes | %f\n' \
  | sort -r | head -30
```

Look for recent date-suffixed copies of:

- `com.plexapp.plugins.library.db`
- `com.plexapp.plugins.library.blobs.db`

### Limitations

- Backups are stored within the same Plex appdata directory as the live databases.
- They do not provide an independent complete copy of Plex application data.
- Backup file creation was verified; integrity testing and restoration remain unverified.
- Retention settings were not independently verified.
- The latest backup dates have not been rechecked since October 26.

---

## Plex — Dedicated Full-Appdata Backup — Operational (F12)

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

**Historical context:** October 26 investigation found no dedicated cron or script in searched locations and no original `/mnt/user/backups/plex/db/` directory. The December 27 evidence supersedes this historical state. Docker-host rsync does not cover Plex directly on Unraid.

**F12 decision (2026-12-27):** Retain the existing custom Plex backup script instead of installing or migrating to Appdata.Backup. The existing job meets the current scheduling, retention, integrity and external monitoring needs. Revisit the plugin if the number of NAS-hosted containers or recovery requirements materially increases. No infrastructure changes were made for F12.

### Verification procedure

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

Full restoration remains unverified. The `backups` dataset ZnapZend policy was intentionally disabled December 13; Plex and PBS archive retention remain independent of local photos snapshots. Synology ABB remains pending. See `services/media/plex.md` and `phases/phase-5-hardening.md`.

---

## NAS ZFS Maintenance and Local Photos Snapshots (F06 — December 13, 2026)

| Job | Configuration | Verified evidence | Outstanding |
|---|---|---|---|
| ZFS scrub | `0 12 15 * *` (local time), native Unraid Dynamix scheduler | Active `/etc/cron.d/root` and persistent `/boot/config/plugins/dynamix/scrub_zfs-mirror.cron` agree; manual scrub completed 16:44:44 CST, 1:00:19, repaired 0 B, 0 errors | December 15 scheduled scrub passed; continue monthly checks |
| Photos snapshots | ZnapZend 0.21.2, `7days=>1day,30days=>1week`, local/non-recursive | December 13 manual snapshot plus December 14–20 and December 30–January 1 automatic snapshots; replacement User Scripts startup manually tested | Observe retention/pruning, startup after next reboot, sample recovery |
| Backups snapshots | Existing ZnapZend plan disabled December 13 | `znapzendzetup list` confirmed `enabled=off` | Reconsider only if a deliberate PBS/backup recovery requirement justifies extra retention |

On `nas-prod-01`, inspect with:

```bash
zpool status -v zfs-mirror
znapzendzetup list
ps -ef | grep -i '[z]napzend'
zfs list -t snapshot -r -o name,creation,used,refer -s creation zfs-mirror/photos
tail -30 /var/log/znapzend.log
```

A scrub verifies allocated blocks against ZFS checksums and repairs them when a good redundant copy exists; it does not create a recovery point. Photos snapshots provide local point-in-time recovery for the NFS library and Immich database-dump files stored within it, not for the live Postgres database on VM 105's local disk. Snapshots do not constitute an independent off-pool backup. Keep monitoring snapshot-exclusive space (`zfs get usedbysnapshots zfs-mirror/photos`) and maintain a separate recovery plan for complete NAS loss. See `architecture/storage/nas-prod-01.md` for the authoritative configuration and `runbooks/backup-restore.md` for recovery safety.

---

### P5-03 — Snapshot watchdog and boot fix (January 1, 2027)

Following the December 20 boot-time daemon failure, photos snapshots were recovered December 28. The original plugin autostart marker has been removed; a persistent User Scripts hook (`znapzend-startup`, At Startup of Array) waits for `zfs-mirror/photos`, avoids duplicate processes and launches the daemon. Manual stopped-daemon restart and already-running path passed. The first real reboot/array-start invocation remains pending.

| Monitor | Configuration |
|---|---|
| User Scripts | `znapzend-healthcheck`, Custom cron `0 1 * * *` |
| Healthchecks.io | `snapshot-photos-nas-prod-01`; daily 01:00 local, one-hour grace, Discord |
| Freshness | Running daemon; latest matching photos snapshot age >= 0 and < 25 hours |
| Secret | `/boot/config/custom/secrets/znapzend-healthchecks.url` (do not disclose) |
| Verification | Manual success, temporary stale threshold simulation (/fail, exit 1, Discord received), original script recovery (exit 0, green). First scheduled execution pending. |

Authoritative script definitions and startup incident evidence: `architecture/storage/nas-prod-01.md`. Snapshot pruning and staged file recovery remain open; independent copies are still required.

---

## NAS Backup Share Structure

Documented share structure with dedicated Plex backups now present; Synology ABB remains pending. PBS and Plex use direct ZFS paths rather than the share alias.

```text
/mnt/user/backups/
├── pbs/                    ← PBS datastore (uid 34 owned — do not modify manually)
├── plex/                   ← .tar.zst archives, SHA-256 sidecars, backup.log
├── appdata/                ← rsync appdata backups
│   ├── docker-prod-01/
│   ├── auth-prod-01/
│   └── immich-prod-01/
└── stacks/                 ← rsync stacks backups
    ├── docker-prod-01/
    ├── auth-prod-01/
    └── immich-prod-01/
```

The overall appdata/stacks share contents were not independently rechecked during this update.

The PBS datastore directory, including `.chunks`, `.lock`, `vm`, and `ct`, was inspected during the October 2026 incident.

No observer-prod-01 rsync directories are shown because a separate observer rsync job has not been verified.

### PBS Datastore Safety

The active Docker bind mount is `/mnt/zfs-mirror/backups/pbs` → `/backups`; the `/mnt/user/backups/pbs` alias is not used by the PBS container.

The PBS datastore must remain isolated within its dedicated `pbs/` subdirectory.

Do not manually place unrelated files inside the PBS datastore.

Incorrect ownership or permissions within the datastore can interfere with backup operations, verification, or garbage collection.

PBS datastore content should be managed through supported PBS operations.

---

## Backup Health Verification

A backup is considered healthy only when the relevant execution and recovery evidence has been checked.

### Proxmox Backup Jobs

From Proxmox:

1. Open `https://192.168.10.11:8006`.
2. Navigate to **Datacenter → Backup**.
3. Confirm the expected job is enabled.
4. Review the most recent task history on **all three** nodes (`pve-prod-01`, `pve-prod-02`, `pve-prod-03`).
5. Inspect failed tasks and their logs.
6. Confirm that the expected guests were processed.

**Latest verified state (November 14):**

- The 02:00 scheduled job completed successfully on all three nodes.
- On node 01, it processed CT 100 and VMs 101, 104, 106, and 107.
- On the replacement node 02, it processed VM 105.
- On node 03, it processed CT 102.
- VM 104 was subsequently migrated to node 03.
- A fresh manual VM 104 backup on node 03 succeeded at 14:09:45 CST.
- The first scheduled 02:00 execution for VM 104 from node 03 has not yet occurred.

Earlier targeted CT 100 integrity verification and file-level retrieval passed. Subsequently on November 14, the VM 107 isolated full-VM restore also passed.

### PBS Archives

From PBS:

1. Open `https://192.168.30.16:8007`.
2. Navigate to **Datastore → nas-backups → Content**.
3. Confirm that expected VM and CT archives exist.
4. Check archive timestamps.
5. Review verification status where available.

A backup archive's presence is necessary but not sufficient proof of recoverability.

Perform an appropriate safe restore test to verify recovery.

### rsync Logs

On each participating Docker host:

```bash
sudo tail -n 50 /var/log/backup-appdata.log
```

Look for the most recent successful completion marker.

If a failure is recorded, inspect the related exit status and error messages.

**Additional November 14 consideration:** Check the next `auth-prod-01` rsync run following the migration to pve-prod-03. The guest's IP and backup script path remain unchanged, but actual cron execution and remote NAS transfer should still be confirmed.

### Healthchecks.io

Review the four documented checks:

- `backup-appdata-docker-prod-01`
- `backup-appdata-auth-prod-01`
- `backup-appdata-immich-prod-01`
- `backup-plex-nas-prod-01`

Confirm that each has received a recent successful heartbeat.

A green heartbeat should be correlated with the host backup log rather than used as the only evidence of backup integrity.

### Plex Database Backups

Use the documented verification command to confirm recent dated database copies.

This confirms file creation and schedule consistency, not database integrity or recoverability.

### AI Observer

Verify:

1. VM 107 remains included in the backup selection.
2. Its scheduled backup task completes successfully.
3. A recent archive exists in PBS.
4. Its backup is verified or safely restored during a controlled test.
5. Required credentials are recoverable from approved secure storage.
6. The restored integration can successfully perform a read-only Proxmox query.

The isolated VM restore and local startup checks passed on November 14. Complete, network-connected observer disaster recovery and credential recovery remain unverified.

---

## Pending

### High Priority — PBS Reliability and Recovery Validation

- **Completed:** Diagnose the former PBS VM's stale NFS `.lock` descriptor and observe recurrence October 31–November 2 after a temporary October 30 proxy restart.
- **Completed:** Migrate to Docker PBS with a direct-ZFS bind mount, register the existing datastore, and reconnect PVE without changing its storage ID. The former VM 103 was subsequently destroyed.
- **Completed:** CT 100 backup and integrity verification; November 5 02:00 scheduled backup jobs on both then-existing Proxmox hosts; file-level recovery of `/etc/hostname`.
- **Completed:** Test shared Authentik SSO after provider-secret rotation on PBS and both then-existing PVE hosts; test Discord webhook target delivery.
- **Completed:** November 14 scheduled PBS backups on all three current Proxmox nodes.
- **Completed:** November 14 post-migration manual snapshot backup of Authentik VM 104 from pve-prod-03.
- **Completed:** December 27 VM 104 recent scheduled archive visible in PBS; continue monitoring.
- **Open:** Verify recent successful rsync execution and heartbeat delivery on auth-prod-01 after its migration.
- **Completed:** December 26 GC/verify and December 28 prune executed successfully; continue monitoring durations.
- **Completed for AI Observer VM 107:** Isolated full-VM restore, OS boot, and local MCP startup on November 14. **Open:** Equivalent safe restore tests for other important guests, including Authentik, and network-connected recovery when explicitly approved.
- **Open:** Verify Docker Host-network port 8007 access policy and PBS start-after-ZFS-mount ordering. Review update strategy for the unofficial image.
- **Open:** Define the desired independent protection/recovery approach for the PBS container's persisted config and ZFS datastore; the operator intentionally declined a migration-time snapshot and accepts rebuilding a datastore if necessary. The backups dataset ZnapZend plan is disabled by decision on December 13 to avoid holding deleted PBS chunks and expired archives.
- **Housekeeping:** Remove the obsolete VM 103 exclusion only after confirming guest coverage and reviewing the backup-job configuration.

---

### AI Observer Recovery

- **Completed:** VM 107 snapshot visible in PBS with Verify State **OK**; isolated full-VM restore and local container startup passed November 14.
- **Open:** Test network-connected recovery/credential validity only through an explicitly authorized, production-safe exercise.
- Verify secure recovery of Git-excluded configuration and tunnel credentials.
- Decide whether a separate encrypted observer configuration backup is necessary.
- Document the completed process in `runbooks/ai-observer-operations.md`.

### NAS ZFS Maintenance (F06)

- **Completed:** Native pool health readback, monthly scrub scheduling and initial manual scrub with zero errors.
- **Completed:** December 15 scheduled scrub; automatic photos snapshots observed; replacement array-start hook and 01:00 external healthcheck manually tested January 1.
- **Open:** First scheduled watchdog heartbeat, next planned NAS reboot hook invocation, daily/weekly retention pruning and safe sample recovery.
- **Open:** Independent/off-pool recovery protection for irreplaceable photos and backup data.

### Existing Planned Work

- PBS Healthchecks.io heartbeat — not yet verified as configured.
- Plex full-appdata restoration procedure and controlled recovery test — archive execution, retention, integrity checks and heartbeat verified December 27.
- Synology ABB — Phase 5 Wave 8, versioned backup of the `backups` share.

---

## Related Documentation

- `runbooks/backup-restore.md` — VM, LXC, Docker, and Plex restoration procedures.
- `runbooks/ai-observer-operations.md` — AI Observer troubleshooting and recovery.
- `services/infra/ai-observer.md` — Observer architecture, credentials, and backup requirements.
- `services/infra/authentik.md` — Authentik service and November 14 VM migration.
- `architecture/compute/pve-prod-01.md` — Primary Proxmox node and observer VM.
- `architecture/compute/pve-prod-02.md` — Replacement Dell Proxmox node; VM 105, ZFS mirror, retired VM 103 history.
- `architecture/compute/pve-prod-03.md` — Lenovo third voting node; secondary AdGuard CT 102 and Authentik VM 104.
- `architecture/hardware/inventory.md` — Current host inventory and guest placement.
- `architecture/network/ip-addresses.md` — Network addressing and current VM locations.
- `runbooks/git-workflow.md` — Version-controlled infrastructure configuration.
- `services/media/plex.md` — Plex deployment and backup requirements.
- `phases/phase-5-hardening.md` — Planned operational hardening work.

---

## Verification Summary — 2026-10-30 (Historical)

| Item | Result |
|---|---|
| PBS scheduled job configured and enabled | Verified |
| VM 107 included with primary/EFI disks | Verified |
| October 29 backup on pve-prod-01 and pve-prod-02 | Failed |
| Immediate failure mechanism | Stale PBS proxy NFS `.lock` descriptor; `ESTALE` reproduced |
| Upstream trigger for stale handle | Not established; Unraid FUSE/NFS interaction suspected |
| PBS proxy restart, October 30 00:55 CDT | Successful; new process verified |
| CT 100 manual backup, October 30 00:57 CDT | Successful, visible in PBS |
| CT 100 integrity verification, October 30 01:02 CDT | Passed; 0 errors |
| October 30 scheduled pve-prod-01 job | `TASK OK` for guests 100, 101, 104, 106, 107 |
| October 30 scheduled pve-prod-02 job | `TASK OK` for guests 102, 105 |
| Integrity verification for all other October 30 snapshots | Not completed/independently confirmed |
| Safe restoration test | Not performed |
| Discord notification configuration | User reports configured; actual failure-event delivery not independently verified |
| Unraid exclusive shares / direct-ZFS export | Not enabled/implemented; existing architecture unchanged at the time |
| Existing Docker rsync latest executions | Not reverified |
| Plex built-in database backups | Last verified 2026-10-26 |
| Dedicated Plex full-appdata backup / Synology ABB | Pending |

**Historical note:** This October 30 assessment was superseded after failure recurrence and the November Docker migration. See the new migration section above.

### Verification Summary — 2026-11-05

| Item | Result |
|---|---|
| New PBS Docker container | Running on nas-prod-01; image `ayufan/proxmox-backup-server:latest`, PBS UI 4.2.0 |
| Old PBS VM 103 | Stopped; retained temporarily, not to run concurrently |
| Datastore reuse | Existing 7 groups/91 snapshots visible immediately after registration |
| Proxmox PBS storage | `pbs-prod-01` preserved and available from both then-existing nodes at `192.168.30.16` |
| Manual CT 100 backup and targeted integrity check | Successful |
| November 5 02:00 scheduled jobs on both nodes | `OK` |
| CT 100 `/etc/hostname` file-level restore | Successful, contents inspected |
| Full-guest isolated restore | Not performed |
| Authentik OIDC secret rotation and SSO | Fresh PBS and both PVE logins successful |
| Discord target | Test message delivered; actual warning/error routing not failure-tested |
| New PBS prune, GC, and scheduled verify execution | Configured; first executions not yet confirmed |
| NFS/FUSE stale-handle recurrence under Docker | Not observed in initial backup run; continued monitoring needed |

**Historical note:** VM 103 was still stopped and retained on November 5. It was subsequently deleted before the November 13 replacement of the original pve-prod-02.

### Verification Summary — 2026-11-13

| Item | Result |
|---|---|
| Cluster | Three voting nodes: pve-prod-01, replacement pve-prod-02, pve-prod-03; quorum healthy |
| Backup job `backup-54015f90-26e5` | Enabled, daily 02:00, `pbs-prod-01`, snapshot, all existing guests |
| Removed VM 103 | Not present; its job exclusion remains as harmless stale configuration |
| November 13 02:00 on pve-prod-01 | `TASK OK` (live-verified) |
| November 13 02:00 on pve-prod-03 | `TASK OK`; included CT 102 and then-resident VM 105 |
| November 13 17:16 on new pve-prod-02 | Manual `vzdump 105 --mode snapshot --storage pbs-prod-01` completed `TASK OK` in approximately 20 seconds |
| VM 105 disk coverage | 32 GiB system disk and EFI disk included; photos NFS mount is **not** included in that VM disk backup |
| First scheduled backup on replacement pve-prod-02 | Not yet separately observed on November 13 |
| NAS photo-library protection | Separate Unraid/ZFS and Immich database backup procedures; VM backup alone is not sufficient |
| Isolated full guest restore | VM 107 passed November 14; other guests not yet restore-tested |
| PBS prune, GC, and scheduled verify execution after Docker migration | Not rechecked during this verification |

**Historical follow-up:** The first scheduled backup on the replacement pve-prod-02 was subsequently confirmed successful on November 14.

### Verification Summary — 2026-11-14 (Current)

| Item | Result |
|---|---|
| Cluster | `homelab-v3`, three voting nodes online and quorate |
| Proxmox HA | Disabled |
| PBS storage | `pbs-prod-01` available from all three nodes |
| Scheduled backup job | Enabled, daily 02:00, snapshot mode, all guests except nonexistent VM 103 |
| Guest coverage | All seven existing guests included |
| November 14 02:00 — pve-prod-01 | `TASK OK`; CT 100 and VMs 101, 104, 106, 107 |
| November 14 02:00 — pve-prod-02 | `TASK OK`; VM 105 |
| November 14 02:00 — pve-prod-03 | `TASK OK`; CT 102 |
| First scheduled backup on replacement node 02 | **Verified successful** |
| VM 104 host migration | Completed; now on pve-prod-03 |
| VM 104 post-migration backup | Manual snapshot `TASK OK`, November 14 at 14:09:45 CST |
| VM 104 backup volumes | 32 GiB system disk and EFI disk included |
| VM 104 post-migration SSO | Functional test passed |
| VM 107 scheduled backup | `TASK OK`; system and EFI disks included |
| Current guest placement | CT 100/VM 101/VM 106/VM 107 on node 01; VM 105 on node 02; CT 102/VM 104 on node 03 |
| First scheduled backup of VM 104 from node 03 | Pending |
| Recent Authentik rsync run after migration | Not reverified |
| Isolated full guest restore | VM 107 passed November 14; other guests not yet restore-tested |
| PBS prune, GC, and scheduled verify execution | Configured; successful execution not reverified |
| PBS warning/error notification delivery | Not independently failure-tested |
| Unraid-hosted PBS config/datastore recovery | Not end-to-end tested |

**Current assessment:** The new three-node architecture has successfully executed scheduled backups on all three nodes. The migrated Authentik VM has also passed a fresh manual PBS backup from its destination host.

The November 14 AI Observer restoration established recovery of one complete VM to another host, including local boot and container startup. Further work includes other guest restore tests, full network/application cutover, backup-maintenance monitoring, and notification validation.

Do not equate successful backup execution with complete disaster-recovery readiness.
