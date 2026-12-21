# Troubleshooting

Begin with read-only diagnostics. Preserve logs and application data before stopping containers, changing permissions, or editing LXC settings.

## Docker service unavailable

```bash
systemctl --no-pager --full status docker
journalctl -u docker --since=-30min --no-pager
docker info
df -hT
```

Review the first daemon error, recent package changes, storage capacity, and LXC restrictions. Restore only the last known Docker configuration or LXC setting that changed.

## Container restarting

```bash
docker compose ps
docker compose logs --tail=200 <service>
docker inspect <container> --format '{{.State.ExitCode}} {{.State.Error}}'
```

Check mount availability, environment values, database migration errors, and image compatibility. Preserve the container's configuration directory before recreating or rolling back.

## Service port inaccessible

```bash
docker compose ps
docker ps --format 'table {{.Names}}\t{{.Ports}}'
ss -lntup
```

Confirm the container is listening on the expected port, Docker publishes the expected host mapping, and the LXC/firewall permits access. Test LAN access before tailnet access. Do not open a public port to diagnose private routing.

## Missing or empty media

```bash
findmnt /data/media
ls -lah /data/media/library
docker inspect <container>
docker exec <container> ls -lah <container-media-path>
```

Confirm the LXC mount, host directory, Compose bind mount, container-visible path, and read permissions. The host path and container path are intentionally different in the Jellyfin mount.

## Permission denied

```bash
id media
stat -c '%A %a %u:%g %n' <host-path>
docker exec <container> id
docker exec <container> stat -c '%A %a %u:%g %n' <container-path>
```

Compare the container process UID/GID with directory owner, group, and mode. Correct only the failing directory after a backup. Avoid recursive permission changes unless the entire intended directory tree is known to require the change.

## Download cannot import

1. Inspect the download client's category and completed-folder settings.
2. Inspect Radarr, Sonarr, or Lidarr's root folder and download-client settings.
3. Confirm both containers can see the same host directory.
4. List the file inside each container.
5. Test the manager's download-client connection.

Do not move or delete completed downloads while diagnosing path differences.

## Database corruption

Stop only the affected application and preserve the full data directory. Review logs and the application's official integrity or restore process. Restore a known-good application-consistent backup rather than attempting repairs against the only copy.

Jellyfin's 2026-12-20 SQLite incident and recovery copies are documented in [Backup and Recovery](backup-and-recovery.md#jellyfin-recovery-record-2026-12-20).

## Jellyfin hardware transcoding unavailable

```bash
ls -l /dev/dri
getent group video
getent group render
docker exec jellyfin id abc
docker exec jellyfin ls -l /dev/dri
docker compose logs --tail=100 jellyfin
```

Verify device passthrough in Proxmox, the LXC, Compose, and the Jellyfin container. Confirm GIDs 44 and 992. Force a supported transcode and inspect Jellyfin logs. Do not enable AV1 hardware acceleration for the UHD 620.

## Disk exhaustion

```bash
df -hT
du -xhd1 /var/lib/docker /opt/docker /data/media 2>/dev/null
docker system df
findmnt /data/media
```

Confirm `/data/media` is mounted before starting media applications. Do not prune Docker volumes as a first response. Stop runaway writers, rotate logs, or remove only disposable data identified as safe.

## Tailscale access failure

```bash
tailscale status
tailscale ip -4
```

From an authorized tailnet client, verify device authorization, ACLs, DNS, and the service's private tailnet address. Confirm the container is listening and published. Do not expose an application publicly to resolve an ACL or tailnet routing problem.

## DNS failure

```bash
getent hosts <private-name>
cat /etc/resolv.conf
ip route
```

Confirm the device resolver, AdGuard Home settings, Tailscale DNS, and private name record. Test the resolved address before changing a firewall or published port.

## Compose configuration failure

```bash
docker compose config
docker compose config --services
docker compose ps
```

Review environment interpolation, YAML indentation, mount syntax, service names, and private values. Restore the last known Compose file if a recent edit introduced the failure. Start one affected service and inspect its logs.
