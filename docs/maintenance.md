# Maintenance

Perform Docker and application maintenance during a window in which service interruptions are acceptable. Update one service at a time and verify its integrations before updating the next.

## Daily checks

```bash
systemctl is-active docker
docker ps -a
docker compose -f /opt/docker/compose/media/compose.yaml ps
df -hT
```

Check application UIs and logs as well as container state. A running container does not prove that the application can read media, reach a database, or complete background tasks.

## Weekly checks

- Review container logs for restart loops and database errors.
- Check `/` and `/data/media` free space separately.
- Confirm that Jellyfin, request, download, and media-import workflows operate normally.
- Confirm off-host or separate-storage backups exist.
- Review Tailscale and LAN access for unauthorized published services.
- Inspect Docker disk usage:

  ```bash
  docker system df
  du -sh /opt/docker/config /var/lib/docker
  du -sh /data/media/*
  ```

## Update an application

1. Read the application's release and migration notes.
2. Confirm the backup procedure.
3. Back up configuration and database data.
4. Update only the affected Compose service.

   ```bash
   cd /opt/docker/compose/media
   docker compose config
   docker compose pull <service>
   docker compose up -d <service>
   docker compose ps <service>
   docker compose logs --tail=100 <service>
   ```

5. Verify login, library mounts, database health, integrations, and a representative operation.

Keep the previous image and application backup until the upgrade is stable.

## Update Docker itself

Back up CT 101 and application state. Update Debian packages during a maintenance window:

```bash
apt update
apt upgrade
systemctl restart docker
docker info
docker compose version
docker compose ps
```

Restarting Docker affects every container on the daemon. Review container restart policies and allow application databases to start in a healthy order.

## Cleanup

Review Docker disk usage before removing anything:

```bash
docker system df
docker ps -a
docker images
```

Remove only images identified as unused and no longer needed for rollback:

```bash
docker image prune
```

Do not use `docker system prune --volumes` or `docker volume prune` until every named volume and backup has been reviewed. Preserve Jellyfin and other application recovery directories.

## Maintenance checklist

- [ ] Docker daemon is active.
- [ ] Containers are running and healthy.
- [ ] Application logs show no repeated startup or database errors.
- [ ] LXC root and `/data/media` both have adequate free space.
- [ ] Off-host backups exist.
- [ ] Recent backup exports can be read and restore-tested.
- [ ] Ports remain restricted to the intended networks.
- [ ] Updates use a known image version and preserve persistent state.
