# Troubleshooting

Start with read-only diagnostics. Record current state and make a backup before changing service definitions, permissions, LXC settings, or database files. Do not delete containers, volumes, or application data as a first response.

## Docker service will not start

- **Symptoms:** `docker` commands report that the daemon is unavailable.
- **Diagnostics — DOCKER LXC:**

  ```bash
  systemctl --no-pager --full status docker
  journalctl -u docker --since=-30min --no-pager
  df -hT
  ```

- **Likely cause:** invalid daemon config, unavailable storage, package/runtime problem, or host LXC restriction.
- **Safe correction:** read the first service error; validate recent configuration edits and free space without deleting data. If a daemon configuration was changed, save a copy and revert only that change. Review LXC constraints with the Proxmox admin.
- **Verify:** `systemctl is-active docker`; then `docker info` and `docker compose ps`.

## Container repeatedly restarts

- **Symptoms:** status changes to restarting/exited.
- **Diagnostics — DOCKER COMPOSE:** `docker compose ps`; `docker compose logs --tail=200 <service>`; `docker inspect <container> --format '{{.State.ExitCode}} {{.State.Error}}'`.
- **Likely cause:** invalid settings, inaccessible mount, failed dependency, migration error, or incompatible update.
- **Safe correction:** read the app-specific error, verify the expected mount and environment values privately, and consult the image release notes. Do not delete its config volume.
- **Verify:** service remains running and the application UI reports readiness.

## Port conflict or inaccessible service

- **Symptoms:** bind error, connection refused, or service reachable only from some clients.
- **Diagnostics:** `docker compose ps`; `ss -lntup`; inspect the container logs and effective port mapping.
- **Likely cause:** another listener, incorrect host/container port mapping, app bound to loopback, or firewall/Tailscale policy.
- **Safe correction:** identify the owner of the listening port; change only the conflicting service mapping after checking clients and firewall rules. Do not open ports broadly.
- **Verify:** check local access first, then the intended tailnet path; confirm the actual mapping in `docker compose ps`.

## Incorrect volume mapping or missing media

- **Symptoms:** app sees an empty directory or cannot find files.
- **Diagnostics:** `findmnt /data/media`; `ls -lah` on host path; `docker inspect <container>` for mounts; `docker compose exec <service> ls -lah <container-path>`.
- **Likely cause:** wrong host source, missing LXC mount, typo in container path, or path differs between download client and manager.
- **Safe correction:** compare the exact host and container paths. Back up Compose YAML before correcting one mapping. Keep shared download paths consistent across related apps.
- **Verify:** read a known file from inside each relevant container and confirm the UI shows the expected folder.

## Permission denied

- **Symptoms:** application can list but cannot create, rename, or delete files.
- **Diagnostics:** `id media`; `stat -c '%A %a %u:%g %n' <path>`; `docker compose exec <service> id`; inspect file owner and device group.
- **Likely cause:** mismatched numeric UID/GID, mode/umask, read-only mapping, or container user mismatch.
- **Safe correction:** identify the process identity and exact failing directory first. Adjust only that directory after a backup; avoid broad recursive `chown`/`chmod`.
- **Verify:** perform the intended operation as the container process and inspect resulting ownership.

## Download path mismatch

- **Symptoms:** download client reports completion but manager cannot import, or path does not exist.
- **Diagnostics:** inspect download category paths in both UIs; compare mount destinations with `docker inspect`; list the same path from each container.
- **Likely cause:** containers map the same host directory to different in-container paths or use inconsistent category destinations.
- **Safe correction:** align container-visible paths and app root/category settings. Do not delete or move completed downloads during diagnosis.
- **Verify:** test with a small known file and confirm the manager imports it without changing unrelated data.

## Database corruption

- **Symptoms:** database errors, failed startup, missing records, or integrity-check messages.
- **Diagnostics:** application logs and its official database recovery documentation; identify the DB engine and exact data path before action.
- **Likely cause:** interrupted writes, storage exhaustion, incompatible rollback, or filesystem issue.
- **Safe correction:** stop only the affected app, preserve a copy of the complete current data directory, and restore a known-good application-consistent backup. Never run cleanup or repair commands against the only copy.
- **Verify:** start the app, check logs and records, then take and test a fresh backup.

The user-reported Jellyfin incident and retained copies are recorded in [backup and recovery](backup-and-recovery.md#jellyfin-recovery-incident-2026-12-20). Preserve both until a replacement backup has been restored and verified.

## Jellyfin hardware acceleration or Intel GPU permissions

- **Symptoms:** transcode falls back to software or Jellyfin reports device access errors.
- **Diagnostics:** inspect `/dev/dri` on Proxmox, LXC, and Jellyfin container; check `getent group video render`, `id abc`, and Jellyfin transcode logs.
- **Likely cause:** device passthrough absent at one layer, changed device numbering, wrong numeric groups, driver/API mismatch, or unsupported codec.
- **Safe correction:** verify each layer and grant only necessary device/group access. Do not use privileged mode as a shortcut. UHD 620 has no AV1 hardware decode/encode.
- **Verify:** run a supported H.264 QSV/VAAPI test and confirm hardware activity in Jellyfin. HDR tone mapping and all codecs remain unverified.

## Application integration failure

- **Symptoms:** service connection test fails or requests do not reach the manager.
- **Diagnostics:** confirm both containers are up; verify the service URL from the caller's network namespace, application API settings, credentials, and logs.
- **Likely cause:** wrong hostname/port, different Docker networks, invalid key, DNS issue, or integration not enabled.
- **Safe correction:** use the correct service name on the shared Docker network where applicable; update credentials privately. Do not publish API keys in logs or Git.
- **Verify:** rerun the built-in connection test and observe a harmless test action.

## DNS resolution failure

- **Symptoms:** a configured hostname does not resolve.
- **Diagnostics:** `getent hosts <name>`; `cat /etc/resolv.conf`; `ip route`; `tailscale status`.
- **Likely cause:** incorrect DNS resolver, stale record, disconnected Tailscale client, or search-domain mismatch.
- **Safe correction:** compare client DNS with the intended AdGuard/Tailscale settings. Do not change router-wide DNS until you have a rollback path.
- **Verify:** resolve the intended hostname and confirm its returned address before testing a service port.

## Tailscale access failure

- **Symptoms:** LAN access works but remote tailnet access fails.
- **Diagnostics:** `tailscale status` and `tailscale ip -4` on the relevant Tailscale device; check ACLs and host firewall policy.
- **Likely cause:** device offline/unauthorized, wrong tailnet IP, ACL denial, or service bound only to loopback.
- **Safe correction:** restore the intended private routing/authorization; do not make the service publicly accessible to bypass a tailnet issue.
- **Verify:** access only from an authorized tailnet client and confirm the service's actual published port.

## Disk space exhaustion

- **Symptoms:** containers fail to write, databases become unhealthy, or updates fail.
- **Diagnostics:** `df -hT`; `du -xhd1 /var/lib/docker /opt/docker /data/media 2>/dev/null`; `docker system df`.
- **Likely cause:** logs, images, database growth, downloads, or an unexpectedly absent media mount causing writes to the LXC root disk.
- **Safe correction:** confirm the relevant filesystem and mount before deleting anything. Stop runaway writers; rotate logs or remove only data identified as disposable. Never prune volumes blindly.
- **Verify:** check free space on the affected filesystem and ensure `/data/media` is mounted before restarting affected apps.

## Compose configuration error

- **Symptoms:** YAML parse error, missing variable warning, or service fails to create.
- **Diagnostics — DOCKER COMPOSE:** `docker compose config` and `docker compose config --services` (treat rendered output as sensitive).
- **Likely cause:** indentation/type error, absent `.env` value, invalid port/mount syntax, or unsupported option.
- **Safe correction:** compare against a private backup and validate the offending service. Do not replace the full project with an unverified example.
- **Verify:** `docker compose config` succeeds, then start only the intended service and inspect its logs.
