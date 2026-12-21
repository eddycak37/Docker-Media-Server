# Maintenance and Updates

Schedule changes so that you can observe service behavior and recover if an application migration fails.

## Routine status checks

**DOCKER LXC**

```bash
systemctl is-active docker
docker ps -a
docker stats --no-stream
df -hT
```

**DOCKER COMPOSE** (from `/opt/docker/compose/media`)

```bash
docker compose ps
docker compose logs --since=24h
```

Check the app's own UI/health indicator as well as container state. A running process does not guarantee the application is ready or its data is sound.

## Update one application

**BACKUP REQUIRED** before database/schema migrations or major version jumps.

**DOCKER COMPOSE**

```bash
docker compose config
docker compose pull <service>
docker compose up -d <service>
docker compose ps <service>
docker compose logs --tail=100 <service>
```

Replace `<service>` with the exact Compose service key. Read release notes and backup instructions for that application first. Check dependent services and shared paths after recreation.

## Update the full Compose project

From `/opt/docker/compose/media`:

```bash
docker compose config
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

Review the rendered configuration securely; it may contain interpolated secrets. If an update causes a regression, do not delete the old image or application data. Use the documented application rollback path and restore a verified compatible backup if needed.

## Image update versus container recreation

`docker compose pull` downloads the image referenced by the project but leaves current containers running. `docker compose up -d` creates or recreates containers when the selected image or service definition differs. Persistent bind mounts and named volumes typically outlive container recreation, but only if the paths/volumes are configured correctly. No current image tags, mutable-tag policy, or volume definitions are documented for this stack.

## Cleanup and capacity

Review usage before removing anything:

```bash
docker system df
df -hT
du -sh /opt/docker/config /data/media/*
```

`docker image prune` removes dangling images; inspect the prompt and result. Avoid `docker system prune --volumes` and `docker volume prune` unless you have identified every affected volume and verified backups. Do not delete the Jellyfin recovery copies documented in [backup and recovery](backup-and-recovery.md).

## Maintenance checklist

- [ ] Check Docker service, container health, and recent application logs.
- [ ] Review disk use for the LXC root filesystem and `/data/media` separately.
- [ ] Confirm recent off-host backups and periodically test a restore.
- [ ] Review application release notes and planned migrations.
- [ ] Back up affected app/database state before an update.
- [ ] Update one critical service at a time and verify integrations.
- [ ] Review exposed ports and Tailscale reachability.
- [ ] Clean unused images only after confirming rollback and volume safety.
