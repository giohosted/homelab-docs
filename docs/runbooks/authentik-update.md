Authentik Update Procedure
Applies to: auth-prod-01 (192.168.30.13)
Compose: /opt/stacks/authentik/compose.yaml
Last Updated: 2026-12-12
Critical: Sequential Upgrade Requirement
Authentik requires sequential major-version upgrades. Do not skip directly from an old version family to the latest — attempting to do so risks failed database migrations with no clean rollback path other than restoring from backup.

Upgrades must go through every intermediate major version (each YYYY.MM family), landing on the latest applicable patch within a family before moving to the next:

Example: 2025.12.3 → latest 2025.12.x → latest 2026.2.x → latest 2026.5.x

A patch upgrade within the same release family (for example, 2026.8.5 → 2026.8.7) does not require stepping through every intervening patch, unless upstream instructions specifically require it.

Check the current version gap before starting:
- Current version: Admin UI → Dashboards → Overview/System, or the running server and worker image references and application startup logs.
- Latest available: https://github.com/goauthentik/authentik/releases
- Upstream release notes: https://docs.goauthentik.io/releases/
- Security advisories: https://github.com/goauthentik/authentik/security/advisories
- Determine every intermediate family between current and target — do not skip any. Review version-specific Compose, database, and outpost requirements before proceeding.
Authentik does not support downgrading. A pre-upgrade database backup and compatible configuration/persistent data are required for recovery if a migration goes wrong. Do not simply start an older image against a database that may have been migrated by a newer release.
Procedure (per hop)
Repeat for each required version-family hop or independently planned patch deployment. Use the Docker CLI for precise service scope. Run commands as the normal gio operator; use sudo for Docker only if required by the host. Never print the entire credential-bearing .env file.
1. Verify backup readiness and establish a baseline
Confirm a recent successful PBS recovery point for VM 104 on pve-prod-03. If the read-only integration cannot enumerate its archives, verify through the Proxmox/PBS UI or authorized shell. Create a fresh VM backup when required for recovery readiness. Backup-job configuration alone is not proof of an available archive.
ssh gio@192.168.30.13
cd /opt/stacks/authentik

grep '^AUTHENTIK_TAG=' .env
docker compose config --quiet
docker compose config --images
docker compose ps
df -h /opt
Confirm both application containers are running the expected current version, the database is healthy, and sufficient disk space exists for the dump and new image. Establish that Authentik is responding before starting maintenance. Ensure local emergency access to critical SSO-dependent services remains available.
2. Inspect and synchronize Git
Follow runbooks/git-workflow.md:
cd /opt/stacks
git status -sb
git status --short --untracked-files=all
git fetch origin
git log --oneline --left-right origin/main...HEAD
git diff --name-status HEAD..origin/main
Only after reviewing local changes, incoming deletions, and untracked-file collisions, fast-forward if safe:
git merge --ff-only origin/main
git status -sb
Verify the synchronization actually completed before making changes. Do not stage host-local komodo-periphery/ or secrets merely because they appear in the working tree.
3. Back up the database and configuration
Use PostgreSQL's custom archive format. Keep backups outside /opt/stacks, protect the configuration archive because it contains .env, and ensure PBS or another appropriate recovery mechanism covers the relevant persistent application data.
(
set -e
umask 077
cd /opt/stacks/authentik
BACKUP_DIR="$HOME/backups/authentik/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"
chmod 700 "$BACKUP_DIR"

tar -czf "$BACKUP_DIR/config.tar.gz" compose.yaml .env

docker compose exec -T postgresql \
  pg_dump -U authentik -d authentik -Fc \
  > "$BACKUP_DIR/postgresql.dump"

test -s "$BACKUP_DIR/postgresql.dump"

docker compose exec -T postgresql \
  pg_restore --list \
  < "$BACKUP_DIR/postgresql.dump" \
  > "$BACKUP_DIR/postgresql-contents.txt"

docker compose exec -T postgresql \
  pg_restore --file=/dev/null \
  < "$BACKUP_DIR/postgresql.dump"

tar -tzf "$BACKUP_DIR/config.tar.gz"
ls -lh "$BACKUP_DIR"
echo "Backup completed successfully: $BACKUP_DIR"
)
Confirm successful completion, non-trivial archive size, and the expected configuration entries before proceeding. Archive readability checks do not prove that a complete restoration will succeed. A local backup is not an independent off-host recovery point.

The older plain SQL dump procedure remains a valid alternative when appropriate, but it must likewise be protected and verified. Never upload database dumps or secret-bearing archives to Git.
4. Update the version tag
The runtime tag is provided by .env, which overrides the default in compose.yaml:
cd /opt/stacks/authentik
nano .env
Set AUTHENTIK_TAG= to the reviewed target version, preserving all other values. Do not change PG_PASS or AUTHENTIK_SECRET_KEY during a routine update.

Check .env ownership and mode. The established operator is gio; preserve restrictive permissions and correct ownership if an elevated editor changed them. The historical ownership correction was sudo chown gio:gio .env and mode 660; prefer 600 where no group access is required and confirm operational access before changing existing permissions.

Update the Git-tracked Compose fallback for both server and worker to the same target. Both reference the same image expression:
image: ${AUTHENTIK_IMAGE:-ghcr.io/goauthentik/server}:${AUTHENTIK_TAG:-2026.8.7}
The tag shown is the December 12 verified baseline, not an instruction to deploy this version indefinitely. Review current upstream versions for future maintenance.
grep '^AUTHENTIK_TAG=' .env
grep 'AUTHENTIK_TAG' compose.yaml
docker compose config --quiet
docker compose config --images
git diff -- compose.yaml
Verify the resolved server and worker images match the intended target and the tracked diff contains only reviewed changes. A fallback change by itself does not override an explicit .env tag.
5. Pull and recreate the reviewed services
For a same-family application-only patch that does not require dependency changes:
docker compose pull server worker
docker compose up -d --no-deps --pull never server worker
Both application services must be updated together. This avoids unnecessarily pulling or recreating PostgreSQL and Redis and prevents a second image pull during deployment. Do not separately upgrade a database or other dependency merely because a newer image is available.

For a release-family upgrade requiring Compose or database changes, follow the applicable upstream procedure and explicitly review all affected services. The generic full-stack commands docker compose pull and docker compose up -d are not a substitute for that review.

Expect a brief interruption to new SSO requests during application recreation and startup.
6. Verify migrations and readiness
docker compose ps

docker compose logs --no-color server 2>&1 | \
  grep -Ei 'migration|database lock|traceback|error|critical' | tail -40

docker compose logs --tail 40 worker

curl -fsS -o /dev/null -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:9000/-/health/ready/

curl -sS -o /dev/null \
  -w 'HTTP %{http_code} | TLS verification: %{ssl_verify_result}\n' \
  https://auth.giohosted.com/
Review actual migration results (OK for applied Django migrations or No migrations to apply when none are needed), successful database-lock release, server startup, and worker health. Investigate persistent errors or tracebacks. Logs can contain sensitive information; redact before sharing.

Expected results:
- Both application containers running the target version and healthy.
- PostgreSQL healthy; dependencies unchanged for application-only patches.
- Local readiness HTTP 200.
- Authentik HTTPS URL HTTP 302 or 200 as appropriate, with TLS verification result 0.
An HTTP 503 or Unix-socket connection warning immediately after recreation may be transient while migrations and Gunicorn startup complete. Recheck readiness and logs before treating it as a failure. Do not ignore persistent 503 responses, restart loops, or failed migrations.
7. Verify end-to-end, not just container health
- Log into https://auth.giohosted.com using a fresh browser session; confirm the admin dashboard reports the target version, system OK, and expected worker/outpost status.
- Test at least one OIDC-integrated application (Immich or Audiobookshelf) with a fresh login to confirm the SSO round-trip.
- Test additional critical clients where appropriate, such as Proxmox/PBS. Do not claim untested clients passed.
- Only after verification, move to the next required hop.
8. Commit the verified Compose changes
cd /opt/stacks
git diff -- authentik/compose.yaml
git add -- authentik/compose.yaml
git diff --cached --check
git diff --cached
git commit -m "Update Authentik to <target-version>"
git push origin main
git status -sb
Replace <target-version> with the actual reviewed version. Never stage .env or unrelated host-local files. If the push is rejected because the branch diverged, fetch and inspect both sides; reconcile or rebase the local commit only after confirming it is safe. Never force-push to bypass divergence. Verify the pushed commit and synchronized local/remote branch state.
After All Hops Complete
Record the verified version, backup readiness, migration and SSO results, and infrastructure commit in services/infra/authentik.md. Update related runbook references where necessary.

Review old images only after functional verification and recovery readiness are established:
docker images | grep authentik
# Optional, only after confirming the older image is no longer needed:
# docker rmi ghcr.io/goauthentik/server:<old-tag>
Don't clean up mid-upgrade. Retaining old images helps recovery but does not make an unsupported application/database downgrade safe. Restore the compatible pre-upgrade database and configuration (or the verified VM recovery point) under a deliberate recovery plan if necessary.
Notes
- authentik-server and authentik-worker share the same image/tag and must be kept on the same version.
- Check the current upstream support policy and security advisories rather than assuming the historical two-release-family support window is permanent.
- Authentik provides SSO for many homelab services — treat every hop with the same caution as the first, even if prior hops went smoothly.
- Komodo can identify image updates but is not the authoritative verification of the actual application version or successful SSO. Use the Docker CLI and the application UI.
- A security patch may be preferable to a release-family upgrade when the current family still provides a fixed version; review release notes and compatibility separately before advancing families.
- Last verified execution: December 12, 2026, 2026.8.5 → 2026.8.7. The version-history migration completed, no Django migrations were needed, and Authentik and Immich SSO passed. See the service document for the detailed execution record and limitations.