# Updating a Docker Container

Applies to: docker-prod-01, auth-prod-01, immich-prod-01, observer-prod-01  
Last Updated: 2026-12-20

## Overview

Docker containers in Homelab v3 are managed through Docker Compose stacks under /opt/stacks.

Updating a container generally involves:

1. Reviewing the target application's release notes.
2. Verifying configuration and backup readiness.
3. Identifying and downloading the intended Docker image.
4. Recreating the affected container.
5. Verifying the application and its dependencies.  
    Docker Compose updates can be performed through supported management interfaces or directly through the CLI.

Komodo provides centralized update visibility and stack management for its managed hosts. Dockman was retired and removed from docker-prod-01 in November 2026; use Komodo or the controlled Docker Compose CLI workflow below.

Not all services should follow the same update procedure. Applications with databases, migrations, or special dependencies may require service-specific runbooks.

Important: An image update is different from a Compose configuration change. Pulling a newer image does not require a Git commit unless a version-controlled file was modified.

A successful Docker deployment does not establish that the application is functioning correctly. Operational verification is always required.

## Update Management Strategy

### Komodo Update Monitoring

Verified configuration — 2026-11-14

Komodo is used to identify available image updates across managed Docker stacks.

The following settings were reviewed and configured:

|Setting|Configuration|
|---|---|
|Poll for Updates|Enabled on managed stacks|
|Auto Update|Disabled on stacks|
|Pre Pull Images|Enabled|
|Full Stack Auto Update|Disabled|
|Global Auto Update schedule|Daily, 03:00|

The global schedule supports Komodo's update processing, but automatic stack deployment remains disabled under the verified per-stack settings.

Operational policy:

- Use Komodo to identify available updates.
- Review release notes and compatibility before deploying.
- Verify application-specific backup requirements.
- Prefer targeted updates for services with independent dependencies.
- Use specialized procedures for Authentik, Immich, reverse proxies, and infrastructure management services.
- Do not enable automatic deployment of critical application updates without a separate risk review.  
    Important distinction: Update notifications, image pre-pulling, and container recreation are different operations.

An available or downloaded image does not mean the running container has been updated.

An image-update indicator does not establish that a newer application release exists or that a patch is missing. Pinned tags require separate upstream release and security advisory review; verify the actual running image and application version rather than treating the indicator as authoritative.

### AI-Assisted Release Review

Verified use — 2026-12-12 and 2026-12-20

The read-only Homelab Komodo integration was used to identify running Authentik versions, correlate them with upstream release information and a security advisory, and confirm the deployed versions after the operator applied a patch.

Use this approach to supplement Komodo update monitoring:

- Establish the actual running application version and configured image reference.
- Review upstream releases, security advisories, and relevant issue reports before selecting a target. An absence of identified regression reports is not a guarantee of compatibility.
- Prioritize applicable security fixes, and prefer a supported same-family patch over an unrelated release-family upgrade when it addresses the issue.
- Preserve operator approval, backup checks, controlled deployment, and functional testing. The observer remains read-only and does not automatically apply patches.  
    The December 12 Authentik and December 20 Immich and Traefik updates are verified examples of this workflow; see the Authentik example below and services/infra/authentik.md. This does not establish that continuous monitoring or automated deployment has been implemented for every service.

### Moving Image Tags

Several Homelab v3 applications use moving image tags, including latest and application-specific stable-release tags.

Examples include:

- Traefik: formerly `traefik:latest`; explicitly pinned to `traefik:v3.8.3` since December 20, 2026
- Immich: formerly `release`; explicitly pinned to `v3.4.3` since December 20, 2026
- Other applications using latest or equivalent rolling tags  
    Moving tags are intentional where appropriate, but they introduce additional maintenance considerations.

A moving tag can reference a new major version without any change to the Compose file.

Before deploying an update:

1. Identify the currently running application version.
2. Review the version represented by the target tag.
3. Read the relevant migration notes.
4. Verify backup and rollback readiness.
5. Avoid silently pulling an unreviewed image during deployment.  
    For critical services, consider preserving a locally available version-specific image or recording the previous image digest as part of the rollback plan.

## Before Updating

1. Review the Release  
    Before making changes:
    - Identify the currently deployed version or image.
    - Review the target release notes for breaking changes.
    - Check whether database migrations or configuration changes are required.
    - Identify dependencies that may be affected.
    - Review the relevant service documentation or specialized update runbook.  
        Avoid blindly updating critical services simply because a newer image is available.

Containers using the latest tag require particular care because the tag can point to a different image without a Compose file change.  
2. Verify Backups  
Confirm that the affected application's required configuration and persistent data are protected.

Depending on the service, this may include:

- Proxmox Backup Server VM backups.
- Docker appdata backups.
- Database-specific backups.
- Git-excluded .env files.
- Host-level configuration outside /opt/stacks.
- Application-generated secrets, certificates, and persistent identifiers.  
    An existing backup schedule is not proof that a usable backup exists.

For database-backed or management-critical services, verify recent successful backups before proceeding with nonurgent updates. For urgent security patches, establish recovery readiness promptly rather than bypassing backup checks.

AI Observer: VM 107 was included in the configured Proxmox backup-job selection, but no archive was visible during the October 30, 2026 UTC verification. Its recoverable backup status must be checked again before a routine update. This historical finding does not establish its present backup status.

See runbooks/backup-schedule.md.  
3. Review the Git Working Tree  
On hosts using homelab-infra:  
cd /opt/stacks

git status -sb  
git status --short --untracked-files=all  
Before synchronizing, fetch and inspect the remote state:  
git fetch origin

git status -sb

git log --oneline --left-right origin/main...HEAD

git diff --name-only HEAD..origin/main  
If the working tree is clean and the branch can fast-forward:  
git merge --ff-only origin/main  
git status -sb  
Alternatively, git pull --ff-only performs the fetch and fast-forward together. Verify that synchronization completed; fetching alone does not update the local branch or working files.

On observer-prod-01, authenticated Git operations use the credential-helper-disabled procedure described in runbooks/git-workflow.md.

If local changes are present, review and reconcile them before pulling.

Do not reset or discard changes merely to make an update proceed.

### Git Synchronization and Runtime Data

Operational finding — 2026-11-14

During synchronization of the four Docker hosts, the repository was discovered tracking:

beszel-agent/beszel_agent_data/fingerprint

The fingerprint belongs to host-specific Beszel agent runtime state and should not be distributed between hosts through Git.

The shared repository was corrected to ignore:  
/beszel-agent/beszel_agent_data/  
The previously tracked fingerprint was removed from Git's index without intentionally deleting the original file on the source host.

Important: Removing a tracked runtime file from Git can still cause Git to delete that file during a subsequent fast-forward on another host.

On immich-prod-01, the incoming change also removed the now-empty runtime directory. The original fingerprint was recovered from a verified backup, but the running Docker container retained a stale bind mount to the former directory.

The agent was recovered by recreating only the Beszel container and verifying that:

- The host and container bind-mounted directories had matching device and inode identities.
- The container could read the original fingerprint.
- The container was running without restart loops.
- The Beszel dashboard displayed current metrics.  
    Prevention:
- Do not commit generated runtime data or host-specific identifiers.
- Inspect incoming Git deletions before synchronizing production hosts.
- Preserve affected runtime files before an incoming deletion.
- Verify Docker bind mounts after changes that remove or recreate host directories.
- Do not assume a running container is healthy merely because its process remains active.  
    See runbooks/git-workflow.md and services/monitoring/beszel.md.

4. Check the Current Deployment  
    From the target stack directory:  
    docker compose ps

docker compose images

docker compose config --quiet  
Use sudo docker where Docker access requires elevated privileges.

docker compose config --quiet validates the Compose configuration without printing its resolved environment values.

If the current configuration is invalid or the service is already unhealthy, investigate before updating.

For critical infrastructure services, also record the running application version and image reference:  
docker inspect  
--format '{{.Name}} => {{.Config.Image}}'  
<container-name>  
Where necessary, record the image ID or digest separately.

Important: docker compose config --quiet validates Docker Compose syntax and structure. It does not guarantee that the application inside the image accepts every configuration option.

Application-specific configuration should be validated independently when possible.

## Method 1 — Komodo (UI)

Supported scope: Docker hosts and Compose stacks registered with Komodo (including docker-prod-01, auth-prod-01, and immich-prod-01). Verify the current registration and permissions before taking action. observer-prod-01 continues to use its documented CLI and systemd procedures for the MCP/tunnel services.

Komodo provides the centralized UI for update visibility and managed Compose stacks. Automatic stack deployment remains disabled under the documented November 14 configuration; image update detection and pre-pull do not mean an update has been deployed.

### Procedure

1. Open the existing internal Komodo instance and select the correct server and Compose stack.
2. Review the current container status, image references and whether an update is available.
3. Read release notes and verify backups, dependencies, persistent data, and the repository working tree.
4. Review exactly which services the proposed operation would recreate; use the CLI method when precise single-service scope or rollback control is needed.
5. Perform only the reviewed, operator-approved update.
6. Verify container health and application functionality, including dependent services, then inspect logs.
7. If any Compose files changed, review and commit those changes through runbooks/git-workflow.md.  
    Do not assume that every Komodo update action affects only the selected container. A Compose-stack operation can recreate multiple services depending on its settings and dependencies. Current UI labels/actions should be checked before use.

### Torrent Stack — Coordinated Deployment (December 12, 2026)

The torrent stack on docker-prod-01 contains Gluetun, qBittorrent and qBitrr. qBittorrent uses network_mode: service:gluetun. An independent Gluetun recreation on December 9 left qBittorrent referencing the removed container ID; restarting alone could not repair the namespace.

Use a reviewed full-stack Deploy action for routine torrent-stack image changes, especially Gluetun. Do not use a selective Gluetun update when qBittorrent depends on its namespace. In Komodo select docker-prod-01 → torrent, confirm files on server /opt/stacks/torrent/compose.yaml, and verify the stack settings:

- Poll Updates: on; Auto Update: off; full-stack automatic deployment: off.
- Pre Pull Images: on; Pre Build: off; Destroy Before Deploy: off.
- Extra Args: --force-recreate.
- Post Deploy: path ., shell mode enabled, readiness check and invocation of the existing port synchronization script.

Configured Post Deploy script:

```
set -eu
echo "Waiting for Gluetun health and VPN port forwarding..."
for i in $(seq 1 60); do
    health=$(docker inspect --format '{{.State.Health.Status}}' gluetun 2>/dev/null || true)
    port=$(docker exec gluetun cat /tmp/gluetun/forwarded_port 2>/dev/null || true)
    if [ "$health" = "healthy" ] && [ -n "$port" ] && [ "$port" != "0" ]; then
        echo "Gluetun ready. Forwarded port: $port"
        docker exec gluetun /gluetun/scripts/qbit-set-port.sh "$port"
        exit 0
    fi
    sleep 2
done
echo "ERROR: Gluetun port forwarding readiness timed out." >&2
exit 1
```

Validate Compose and review all images and active work before deployment. Record rollback image IDs/digests and preserve known-good images before pulling; the suggested rollback tags for the December deployment were not confirmed. Do not print resolved Compose configuration containing credentials.

After deployment verify:

- All three containers running, Gluetun healthy and qBittorrent WebUI responding.
- `docker inspect gluetun --format '{{.Id}}'` matches the ID in `docker inspect qbittorrent --format '{{.HostConfig.NetworkMode}}'`.
- Forwarded port matches qBittorrent listen port/readback, with TCP/UDP sockets on the VPN interface.
- qBitrr workers initialized and existing library/download state remains accessible.
- Post Deploy actually ran in the correct stack; check its result separately from Gluetun's automatic hook.

December 12 controlled full-stack deployment succeeded and the automatic Gluetun hook applied the new forwarded port. The Post Deploy hook was initially saved under the wrong Komodo stack, so it did not execute in that test. The operator subsequently reported correcting the torrent-stack configuration; execution on the next routine deployment and removal of the accidentally configured hook from the Komodo stack have not been separately verified. Do not force another outage solely to test the hook.

The December log exposed a qBittorrent credential; the operator deferred remediation. Do not share raw deployment logs or assume credential exposure was fully assessed. Consult services/torrent/gluetun.md and services/torrent/qbittorrent.md for recovery. Targeted service recreation remains appropriate for independent services, including Shelfmark's read-only library mount change, after validating dependencies and Compose.

### Updating Individual Services

For independent Compose services, prefer a targeted, reviewed operation instead of needlessly restarting a full stack. Where the UI cannot clearly guarantee the intended scope, use Method 2 — CLI with explicit service names and dependencies.

Applications requiring coordinated migrations (notably Authentik and Immich) must follow their service-specific runbooks regardless of UI availability.

## Method 2 — CLI

CLI updates are supported on all Docker Compose hosts.

They are the preferred method for:

- observer-prod-01
- Services requiring precise dependency control
- Troubleshooting failed updates
- Service-specific maintenance procedures
- Critical infrastructure services requiring controlled image and configuration verification

### Standard Stack Update

SSH into the host running the container.

# Navigate to the stack directory

cd /opt/stacks/<stack-name>

# Review the current deployment

docker compose ps  
docker compose images

# Validate configuration

docker compose config --quiet

# Pull the images referenced by the stack

docker compose pull

# Recreate services whose image or configuration changed

docker compose up -d

# Verify container status

docker compose ps

# Inspect recent logs

docker compose logs --tail 50  
Use sudo docker if required by the host's permissions.

This is a general procedure. Critical or migration-sensitive applications may require additional checks or a different update sequence.

### Updating One Compose Service

When a stack contains multiple services and only one needs updating:  
cd /opt/stacks/<stack-name>

# Pull the selected service image

docker compose pull <service-name>

# Recreate only the selected service

docker compose up -d --no-deps <service-name>

# Verify

docker compose ps  
docker compose logs --tail 50 <service-name>  
--no-deps prevents Docker Compose from starting or updating the service's dependencies as part of this command.

Use this only when dependencies do not require coordinated updates.

For example, an application version requiring a database migration may need its own documented update sequence.

### Deploying an Already-Reviewed Image

For a critical service using a moving image tag, the new image can be downloaded and inspected before deploying it.

Example:  
docker pull <image>:<tag>  
Where supported, use the application image to inspect the downloaded version without replacing the production container.

After verification:  
docker compose up -d  
--no-deps  
--pull never  
<service-name>  
--pull never instructs Docker Compose not to download another image during that deployment operation.

This is useful when a moving tag might change between image review and deployment.

It does not guarantee rollback availability unless the previous image is retained separately.

### Important Compose Behavior

- docker compose pull downloads images but does not recreate running containers.
- docker compose up -d reconciles the stack against its Compose configuration and available images.
- Containers with changed images or configuration may be recreated.
- Unchanged containers are generally left running.
- docker compose up -d --no-deps <service-name> restricts the operation to the specified service.
- docker compose up -d --pull never avoids pulling a new image during deployment.
- A recreated container may be running before its application is actually ready.  
    Container status alone is not sufficient verification.

Git synchronization and Docker deployment are separate operations.

Pulling a changed Compose file does not automatically apply those changes to existing containers.

## Example — Updating the Media Stack on docker-prod-01

Host: docker-prod-01  
IP: 192.168.30.11

First identify the appropriate Compose stack and service.

For the existing media stack:  
ssh [gio@192.168.30.11](mailto:gio@192.168.30.11)

cd /opt/stacks/media

docker compose ps  
docker compose images  
For an approved full-stack update:  
docker compose config --quiet

docker compose pull

docker compose up -d

docker compose ps

docker compose logs --tail 50  
Afterward, verify the affected applications through their normal interfaces.

When updating only one service, use the targeted Compose procedure if compatible with that application's dependencies.

Avoid unnecessary restarts of unrelated services.

## Example — Updating Traefik on docker-prod-01

Host: docker-prod-01  
IP: 192.168.30.11  
Stack: /opt/stacks/traefik  
Image: `traefik:v3.8.3` (verified 2026-12-20)

Traefik provides reverse-proxy and TLS services for multiple Homelab applications. Its updates should be deliberate because recreating the container temporarily interrupts HTTP and HTTPS routing.

Historical implementation: On 2026-11-14, Traefik was upgraded from v3.6.25 to v3.7.19.

The image tag was changed from traefik:v3.6 to traefik:latest.

The upgrade was followed by additional HTTP header-alias and encoded-character security hardening.

See services/infra/traefik.md for the complete deployed configuration and implementation record.

### Step 1 — Review the Target Release

Identify the current running version:  
sudo docker exec traefik traefik version  
Read the target release notes and migration documentation.

Select an explicit reviewed target version; do not switch back to `latest`. Monitor upstream releases and advisories separately from Komodo polling.

### Step 2 — Verify Persistent Data and Backups

Identify the critical configuration:

|Path|Purpose|
|---|---|
|/opt/stacks/traefik/compose.yaml|Compose configuration|
|/opt/stacks/traefik/.env|Cloudflare API token|
|/opt/appdata/traefik/acme.json|TLS certificate state and private keys|
|/opt/appdata/traefik/config/|Dynamic routing configuration|

Verify that suitable backups are available.

The November 14 and December 20 upgrades used root-protected archives containing these files. Verify archive integrity and contents; preserve the running image under a version-specific rollback tag before pulling.

Backup contents containing .env and certificate private keys must not be committed to Git or stored in an unprotected location.

### Step 3 — Establish a Routing Baseline

Before changing Traefik, verify important application routes and TLS behavior.

Example:

```
for host in auth.giohosted.com photos.giohosted.com komodo.giohosted.com; do
  echo "===== $host ====="
  curl --noproxy '*' -sS --connect-timeout 5 --max-time 15 \
    --resolve "$host:443:127.0.0.1" -o /dev/null \
    -w 'HTTP=%{http_code} TLS=%{ssl_verify_result}\n' "https://$host/"
done
```

The November 14 baseline was:

- Authentik: HTTP 302
- Immich: HTTP 200
- TLS verification: 0 for both  
    These values are historical expected responses, not a guarantee that future application versions will return identical status codes.

Also verify any other services relevant to the planned maintenance.

### Step 4 — Download and Inspect the Target Image

```
cd /opt/stacks/traefik
OLD_IMAGE_ID=$(sudo docker inspect traefik --format '{{.Image}}')
sudo docker tag "$OLD_IMAGE_ID" traefik:rollback-<previous-version>
sudo docker image inspect traefik:rollback-<previous-version> --format '{{.Id}}'
sudo docker pull traefik:<approved-version>
sudo docker run --rm --network none --entrypoint traefik traefik:<approved-version> version
sudo docker image inspect traefik:<approved-version> --format '{{.Id}}'
```

Replace both placeholders with actual reviewed version tags before running. Confirm the rollback tag points to the original running image and the downloaded binary reports the intended target version. On November 14 the inspected moving tag resolved to v3.7.19; on December 20 the explicit target was v3.8.3.

### Step 5 — Validate Configuration Changes

Change the Compose image pin to the approved target version, then validate the configuration and inspect the resolved image with `sudo docker compose config --images`.  
sudo docker compose config --quiet

git -C /opt/stacks diff -- traefik/compose.yaml  
For newly introduced static Traefik options, use a safe application-level validation method where practical.

Compose validation alone does not establish that the target Traefik binary recognizes every command-line flag.

After successful functional verification, commit and push only the reviewed Compose change. Preserve unrelated working-tree changes.

Never stage .env, certificate storage, or other secrets.

### Step 6 — Deploy Traefik

Once the image and configuration have been reviewed:

```
sudo docker compose up -d --no-deps --pull never traefik
```

This recreates only the Traefik Compose service.

Expect a brief interruption to reverse-proxy access.

### Step 7 — Verify the Deployment

sudo docker compose ps traefik

sudo docker exec traefik traefik version

sudo docker logs --tail 100 traefik  
Verify:

- The expected version is running.
- The container is not restarting repeatedly.
- Docker and file providers initialize correctly.
- ACME configuration loads without errors.
- TLS certificates validate.
- Previously working routes continue functioning.
- Relevant applications work through their normal browser interfaces.  
    After the November 14 upgrade and hardening:
- Authentik continued returning HTTP 302.
- Immich continued returning HTTP 200.
- Both applications worked normally in a browser.
- Encoded null characters (%00) and backslashes (%5C) returned HTTP 400.
- The relevant security startup warnings were no longer present.

### Verified Security Upgrade — 2026-12-20

Traefik was upgraded from v3.8.1 to v3.8.3 on docker-prod-01 to address upstream security fixes. The Compose image was explicitly pinned to `traefik:v3.8.3` rather than continuing to use `latest`.

- Release: [v3.8.3](https://github.com/traefik/traefik/releases/tag/v3.8.3); upstream advisories: GHSA-7vpc-68c2-vjw4, GHSA-h7j7-gm2j-mq6j, GHSA-jh7r-pf92-7jp8.
- Protected local backup: `/opt/appdata/traefik/backups/traefik-pre-upgrade-v3.8.1-20261220-200856.tar.gz` (12,706 bytes, root:root, mode 600). Gzip integrity and archive listing passed; includes Compose, `.env`, `acme.json`, dynamic routes and disabled Beszel route. No full restore test performed.
- Previous running image retained as `traefik:rollback-v3.8.1`; verified version and image ID `sha256:e7db1d52872c35deece0a5094549bd49ff8f63f940b88b92b9fc6a48a80c729a`.
- Target image downloaded and inspected before deployment; running image ID `sha256:1b619d8d1a5b81c0669c88bb131d09e8fbf578f5105e6d4bc516121ef7db0a09` matched the reviewed image.
- Only Traefik was recreated using `sudo docker compose up -d --no-deps --pull never traefik`. Version 3.8.3, running status and zero restarts verified; Docker, file and ACME providers initialized, with no error/fatal log entries in the post-deployment check.
- Git commit `386403c` (Pin Traefik to v3.8.3 for security fixes) pushed to `homelab-infra`; docker-prod-01 HEAD and origin/main matched. Unrelated books Compose modification and untracked torrent file were preserved. Other host checkouts were not reverified.

|Check|Before|After|
|---|---|---|
|Authentik HTTPS|302 / TLS 0|302 / TLS 0|
|Immich HTTPS|200 / TLS 0|200 / TLS 0|
|Komodo HTTPS (loopback)|403 / TLS 0|403 / TLS 0|
|HTTP redirect|—|301 to HTTPS|
|Encoded null and backslash|—|400 for each|

The Komodo loopback 403 matched the baseline; authorized browser access was confirmed by the operator. Browser functional checks passed, and live Komodo inventory confirmed the Traefik stack running on the pinned image and all 24 containers on docker-prod-01 running. Header-alias deletion, encoded-character restrictions and both 600-second responding timeouts remained configured.

**Deferred:** Startup emitted warnings that default TLS options and internal server transport permit non-post-quantum key exchanges. No TLS policy change was made. Review client and backend compatibility before considering TLS 1.3-only or post-quantum-only settings. These warnings are not evidence of a routing failure. Full rollback, certificate renewal and every router workflow were not tested.

**Ongoing:** Review upstream releases and advisories separately from Komodo polling; a pinned version tag will not automatically track new release tags. Retain the rollback image and protected backup until recovery requirements are satisfied; neither is proof of a tested restore.

### Rollback

If Traefik fails after upgrading:

1. Stop further changes.
2. Inspect container startup errors.
3. Confirm the previous image is still available.
4. Review the previous Compose configuration.
5. Determine whether certificate or persistent configuration recovery is necessary.
6. Restore a compatible known-good configuration or image.
7. Recreate only Traefik.
8. Repeat TLS, routing, and application verification.  
    Do not blindly overwrite acme.json when recovering an unrelated configuration problem.

Important: Preserving the previous image and backup provides a possible rollback path. It does not establish that a complete rollback was tested.

## Example — Updating Authentik on auth-prod-01

Host: auth-prod-01  
IP: 192.168.30.13

Do not use the generic Docker update procedure for Authentik.

Authentik uses database migrations and may require intermediate version upgrades.

The supported operational workflow is documented in:

runbooks/authentik-update.md

Before updating:

1. Read the specialized runbook.
2. Identify the currently deployed version.
3. Determine the required upgrade path.
4. Verify the database and configuration backups, including recovery readiness for persistent application data.
5. Follow the documented upgrade sequence.
6. Verify application health and OIDC authentication after each upgrade step.  
    Do not bypass the required checks by simply pulling latest or blindly recreating the stack.

Verified deployment — 2026-11-14 (historical):

Authentik was upgraded through the required intermediate versions to 2026.8.5.

The final deployment was verified using:

- Docker Compose's resolved image configuration.
- Running server and worker image references.
- Authentik's administrative interface.
- A functional Immich SSO sign-in test.  
    The runtime version was explicitly provided through the Git-excluded .env file using AUTHENTIK_TAG.

The shared Compose fallback was also updated to 2026.8.5.

Verified security patch — 2026-12-12:

Authentik was upgraded from 2026.8.5 to 2026.8.7 after the AI-assisted release review identified an applicable critical security advisory ([https://github.com/goauthentik/authentik/security/advisories/GHSA-hp5v-fgcf-jhrh](https://github.com/goauthentik/authentik/security/advisories/GHSA-hp5v-fgcf-jhrh)). The patch stayed within the existing 2026.8 release family rather than combining security maintenance with an upgrade to 2026.11.0.

The operator confirmed PBS backup readiness and completion of a protected PostgreSQL custom-format dump and configuration backup step before deployment. No full restore test was performed, and backup archive enumeration through the read-only Proxmox integration was inconclusive.

Both the Git-excluded .env runtime tag and the two Git-tracked Compose fallback tags were changed to 2026.8.7. After validating the resolved image references, the following targeted deployment was performed:  
cd /opt/stacks/authentik

docker compose pull server worker  
docker compose up -d --no-deps --pull never server worker  
Only the Authentik server and worker were recreated. PostgreSQL and Redis continued running on their existing images. This targeted method is appropriate for reviewed application-only patches, not for upgrades that explicitly require dependency changes.

The version-history migration completed, no Django migrations were required, and the database lock was released. Temporary readiness failures during startup resolved after Gunicorn started. Both application containers became healthy, local readiness returned HTTP 200, and the HTTPS endpoint returned HTTP 302 with TLS verification result 0. The admin dashboard confirmed 2026.8.7 and system OK; Immich SSO passed. Live Komodo inventory independently confirmed both patched image references and six running containers on the host.

The Compose fallback change was pushed successfully to homelab-infra in commit 3e6a24e after safely rebasing onto two unrelated upstream commits. The .env file remained outside Git. The old application image was retained locally at verification time.

Do not commit the Authentik .env file or assume changing a fallback tag automatically upgrades the running application. Always verify the running version and functional SSO separately.

See services/infra/authentik.md for the complete execution record and runbooks/authentik-update.md for the reusable maintenance procedure.

## Example — Updating Immich on immich-prod-01

Host: immich-prod-01  
IP: 192.168.30.14

Immich updates require special attention to release compatibility and database migrations.

Before updating:

- Read the official release notes.
- Confirm the current and target versions.
- Review changes to the supported Compose configuration.
- Verify the required database and application backups.
- Confirm that persistent photo storage is available.  
    The Compose stack is located at:

/opt/stacks/immich

Follow the version-appropriate Immich upgrade instructions rather than assuming a generic image pull is sufficient.

Verify the application UI, database connectivity, and photo access after updating.

Additional reverse-proxy consideration: Immich uses Traefik for HTTPS routing. When changing reverse-proxy timeouts, URL handling, request headers, or other shared entrypoint behavior, verify Immich functionality separately from container health.

### Controlled application-only patch procedure

Use this procedure only after confirming the target release does not require coordinated dependency changes. For major releases, review the upstream migration instructions instead.

1. Synchronize Git safely and inspect the running version, container image IDs, Compose configuration and NFS mount. Verify backup readiness and create a fresh protected database backup; check its integrity and preserve the previous application images locally.
2. Set `IMMICH_VERSION` in the Git-excluded `.env` to the approved version. Update both Git-tracked Compose fallbacks to the same version. Do not print the full `.env` or resolved configuration.
3. Validate Compose and inspect only the resolved image references. For an application-only patch, pull and recreate the two application services explicitly:

```
cd /opt/stacks/immich
sudo docker compose config --quiet
sudo docker compose config --images
sudo docker compose pull immich-server immich-machine-learning
sudo docker compose up -d --no-deps --pull never immich-server immich-machine-learning
```

4. Verify the application API version, container health, startup logs, NFS mount, and unchanged database/cache container identities. Verify normal HTTPS access, authentication, photo browsing and upload functionality as applicable.

```
sudo docker compose ps
curl -fsS http://localhost:2283/api/server/version
sudo docker compose logs --tail 100 immich-server immich-machine-learning
findmnt -T /data/photos
```

5. Confirm the deployed image references in Komodo. Review, commit and push only the intended Compose change. Keep `.env` and backup files outside Git. Retain rollback images until recovery requirements are satisfied.

### Verified Security Patch — December 20, 2026

Immich was upgraded from v3.4.2 to v3.4.3 to address a critical upload-related remote code execution vulnerability. The moving `release` tag had advanced to v4.0.0; the major-version upgrade and PostgreSQL 19 migration were deliberately deferred.

- Verified the running version, NFS photos mount, existing database backups and Compose configuration before deployment.
- Created a fresh pre-upgrade database backup and checked its integrity. A full restore test was not performed.
- Retained the original v3.4.2 application images locally for potential rollback.
- Set `IMMICH_VERSION=v3.4.3` in the Git-excluded `.env` and changed both tracked Compose image fallbacks to `${IMMICH_VERSION:-v3.4.3}`.
- Pulled and recreated only the application server and machine-learning services. PostgreSQL 14 and Valkey 9 were unchanged.
- Verified the application version, container health, functional application checks and live Komodo inventory after deployment.
- Committed and pushed the Compose change to `homelab-infra` in commit `7bbb0bf`. The `.env` remains outside Git.

Upstream release: [https://github.com/immich-app/immich/releases/tag/v3.4.3](https://github.com/immich-app/immich/releases/tag/v3.4.3)

Keep the application images pinned to the same reviewed version. Komodo image polling alone cannot discover newer version tags reliably; review upstream releases and security advisories separately. Do not revert to `release` or combine this patch with a database or major-version upgrade. Retained images and a checked backup provide recovery options, not proof that a downgrade or full restore will succeed.

## Method 3 — Proxmox MCP on observer-prod-01

Host: observer-prod-01  
IP: 192.168.30.17  
Container: proxmox-mcp  
Compose: /opt/stacks/proxmox-mcp/compose.yaml  
Image: ghcr.io/mattoddie/proxmox-mcp:latest

The Proxmox MCP service runs as a dedicated Docker Compose stack on the AI Observer VM.

It is managed through SSH and the CLI.

The observer MCP container is managed through SSH and the Docker Compose CLI, not through the retired Dockman service.

### Update Requirements

Before updating Proxmox MCP:

1. Review the upstream project's release notes and changes.
2. Verify that the target version remains compatible with the current MCP transport and tool configuration.
3. Verify that a usable recovery point exists for observer-prod-01 or establish an approved recovery procedure.
4. Check that the existing MCP and tunnel services are healthy.
5. Record the currently deployed image version or image ID.
6. Preserve the existing read-only configuration and credentials.  
    The current documented deployment uses the latest image tag.

Because latest is mutable, record the existing image ID before pulling a replacement. A prior Compose file alone may not identify the previously deployed image.

### Step 1 — Connect to the Observer

ssh [gio@192.168.30.17](mailto:gio@192.168.30.17)  
Navigate to the MCP stack:  
cd /opt/stacks/proxmox-mcp

### Step 2 — Inspect the Existing Deployment

# Check the current container

sudo docker compose ps

# Show the currently referenced image

sudo docker compose images

# Record the current image ID

sudo docker image inspect  
ghcr.io/mattoddie/proxmox-mcp:latest  
--format '{{.Id}}'

# Validate the Compose configuration

sudo docker compose config --quiet  
Record the image ID in the maintenance notes before proceeding.

Do not display or share the full contents of the credential-bearing .env file.

### Step 3 — Verify MCP Health

curl -fsS [http://127.0.0.1:8080/health](http://127.0.0.1:8080/health)  
Expected response:  
{"status":"ok"}  
Check the tunnel service:  
sudo systemctl status tunnel-client --no-pager  
Check tunnel readiness:  
curl -fsS [http://127.0.0.1:8081/readyz](http://127.0.0.1:8081/readyz)  
Expected response:  
ready  
If either component is unhealthy before the update, investigate the cause first.

### Step 4 — Pull the Updated MCP Image

After reviewing the release and confirming backup readiness:  
cd /opt/stacks/proxmox-mcp

sudo docker compose pull proxmox-mcp  
This downloads the image referenced by the existing Compose configuration.

It does not restart the running container.

### Step 5 — Recreate the MCP Container

sudo docker compose up -d --no-deps proxmox-mcp  
The service name is proxmox-mcp.

This updates the MCP container without deliberately restarting the separate OpenAI tunnel systemd service.

There may still be a brief interruption to MCP requests while the container is recreated.

### Step 6 — Verify the Updated Container

sudo docker compose ps

sudo docker compose logs --tail 100 proxmox-mcp

curl -fsS [http://127.0.0.1:8080/health](http://127.0.0.1:8080/health)  
Confirm:

- The container is running.
- The expected image is deployed.
- No startup or configuration errors are present.
- The health endpoint responds successfully.

### Step 7 — Verify Tunnel Connectivity

sudo systemctl status tunnel-client --no-pager

curl -fsS [http://127.0.0.1:8081/readyz](http://127.0.0.1:8081/readyz)  
Review tunnel logs if necessary:  
sudo journalctl -u tunnel-client -n 100 --no-pager  
The tunnel should remain active and able to reach the local MCP endpoint.

### Step 8 — Verify End-to-End MCP Functionality

From ChatGPT, request a live Proxmox query through the Homelab Proxmox plugin.

Example:  
Check the live Proxmox cluster status using the Homelab Proxmox integration.

Confirm that the tool successfully returns current cluster information.

This is the final functional verification after an update.

If the upstream release changes tool definitions or MCP discovery behavior, the ChatGPT plugin configuration may need to be reviewed.

Do not mark the update successful based solely on Docker container status or the local health endpoint.

### Step 9 — Verify Security Settings

Confirm that the deployed configuration continues to enforce:

- PROXMOX_ALLOW_WRITES=false
- PROXMOX_ALLOW_DELETES=false
- PROXMOX_ALLOW_EXEC=false
- Proxmox API access through the dedicated audit-only identity.
- MCP HTTP binding to 127.0.0.1:8080.
- No new external listeners or unnecessary Docker privileges.  
    Do not enable additional permissions as part of a routine update.

## Updating the OpenAI Tunnel Client

The tunnel client is not a Docker container.

It runs as a native Linux systemd service:

tunnel-client.service

Its binary is installed at:

/opt/tunnel-client/tunnel-client

Do not use Docker Compose commands to update the tunnel client.

Tunnel-client upgrades require a separate procedure covering:

- Review of the official OpenAI tunnel-client release.
- Verification of the downloaded artifact and checksum.
- Preservation of /etc/tunnel-client configuration and protected credentials.
- Compatible binary installation.
- Controlled systemd restart.
- Readiness verification.
- End-to-end ChatGPT MCP testing.  
    The detailed procedure belongs in runbooks/ai-observer-operations.md.

Do not update the MCP container and tunnel-client binary simultaneously during routine maintenance.

Update and verify one component at a time to simplify troubleshooting and rollback.

## Retired Management Tool — Dockman (Historical)

Dockman was decommissioned from docker-prod-01 in November 2026. Its container, Komodo stack registration, /opt/stacks/dockman/ Compose directory and /opt/appdata/dockman/ state were removed. Its former self-update procedure is no longer applicable and has been removed from this active runbook.

The former deployment and update incident remain recorded in services/infra/dockman.md for historical reference. For current Docker management use Method 1 — Komodo (UI) or Method 2 — CLI as appropriate.

## Cleaning Up Old Images

After updating a container, unused images may remain on disk.

Inspect image usage:  
docker images  
When cleanup is appropriate:  
docker image prune -f  
This removes dangling images that are not associated with a running or stopped container.

Important: Do not automatically prune images immediately after an update.

Older images may be needed for troubleshooting or rollback, especially when a service uses a mutable tag such as latest.

Wait until the new version has been verified and the relevant rollback and backup requirements are satisfied.

Avoid broad image cleanup commands unless their effect is understood.

## Rollback Considerations

A Docker image rollback is not always equivalent to a complete application rollback.

For services without database migrations, restoring an earlier known-good image and configuration may be sufficient.

For services with database or schema changes, downgrading the image may fail or corrupt application state.

## Before Updating

Where practical:

- Record the existing image tag and image ID.
- Preserve the previous Compose configuration.
- Verify application backups.
- Review the upstream rollback guidance.
- Keep required older images until the new deployment has been verified.

### If an Update Fails

1. Stop further update attempts.
2. Check container status and logs.
3. Identify whether the failure is related to the image, configuration, network, or persistent application state.
4. Review whether a supported rollback path exists.
5. Restore the prior image or configuration only when compatible with the current persistent data.
6. Verify the service after recovery.  
    For Authentik, Immich, and other database-backed services, consult the appropriate service-specific documentation.

For AI Observer, preserve the separation between the Proxmox MCP container and the OpenAI tunnel client while investigating.

Do not assume that rolling back the MCP container will resolve a problem caused by tunnel authentication or network connectivity.

## Stack Locations by Host

|Host|IP|Stacks Path|Management|
|---|---|---|---|
|docker-prod-01|192.168.30.11|/opt/stacks|Komodo and CLI|
|auth-prod-01|192.168.30.13|/opt/stacks|Komodo and CLI|
|immich-prod-01|192.168.30.14|/opt/stacks|Komodo and CLI|
|observer-prod-01|192.168.30.17|/opt/stacks|CLI; Komodo integration where configured|

Management interface availability and permissions should be confirmed before using a UI for a consequential operation.

## Observer-Specific Services

|Component|Deployment|Management|
|---|---|---|
|proxmox-mcp|Docker Compose|sudo docker compose|
|OpenAI tunnel-client|Native systemd|sudo systemctl|
|Tunnel configuration|Protected local files|SSH and CLI|

Dockman has been retired; manage the observer through its documented CLI and systemd procedures.

## Notes

- Inspect the Git working tree before pulling configuration changes.
- Use fast-forward-only Git synchronization when the branch history permits it.
- Review incoming deletions that could affect persistent runtime data or Docker bind mounts.
- On observer-prod-01, follow the credential-handling procedure in runbooks/git-workflow.md.
- Komodo update polling does not replace release-note review, backup validation, or post-deployment testing.
- A routine image pull does not require a Git commit.
- Commit only intentional version-controlled configuration changes.
- Do not commit .env files, certificates, credentials, or generated runtime state.
- docker compose up -d generally recreates only services whose image or configuration changed.
- Use --no-deps for targeted updates only when dependencies do not require coordinated changes.
- Use --pull never when deploying an image that was deliberately downloaded and reviewed in advance.
- Verify applications after updates, not just their container processes.
- Authentik updates must follow runbooks/authentik-update.md.
- Immich updates may require version-specific migration and backup procedures.
- Traefik updates require routing, TLS, and application verification.
- Dockman has been decommissioned; do not use legacy Dockman update procedures.
- Proxmox MCP updates must preserve read-only permissions and localhost binding.
- OpenAI tunnel-client updates are separate from Docker Compose.
- Do not mark an update successful until its functional checks pass.
- Never assume that Git alone provides complete service recovery.

## Related Documentation

- runbooks/git-workflow.md — Version control, multi-host synchronization, and secure GitHub credentials.
- runbooks/new-stack-checklist.md — Creating and configuring Docker stacks on docker-prod-01.
- runbooks/authentik-update.md — Authentik sequential upgrade and migration procedure.
- runbooks/backup-schedule.md — Backup schedules and verification requirements.
- runbooks/ai-observer-operations.md — AI Observer maintenance, troubleshooting, and recovery.
- services/infra/traefik.md — Reverse-proxy configuration, verified upgrade, security hardening, and rollback.
- services/monitoring/beszel.md — Beszel hub, agents, and persistent runtime state.
- services/infra/dockman.md — Retired Dockman deployment and decommission record (historical).
- services/infra/ai-observer.md — Proxmox MCP and OpenAI Secure MCP Tunnel architecture.
- services/infra/authentik.md — Identity provider configuration and verified maintenance history.