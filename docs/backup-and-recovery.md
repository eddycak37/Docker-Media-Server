# Backup and Recovery

A reliable backup is application-consistent, protected from the same disk failure, and restore-tested. A copy inside `/data/media/backups` does not protect against NVMe failure.

## Backup inventory

| Data | Priority | Method |
|---|---|---|
| `/opt/docker/compose/media` | Critical | Archive and retain private copies of sanitized YAML and environment inventory |
| `/opt/docker/config` | Critical | Per-application stop-or-dump plus filesystem copy |
| Docker databases | Critical | Use database-native dumps or application backup tools |
| Proxmox CT 101 | Critical | `vzdump` or Proxmox backup storage |
| `/data/media/library` | Critical | Separate media backup or snapshot |
| `/data/media/Immich` | Critical | Backup uploads with the database |
| `/data/media/Media/Photos` | Critical | Separate file backup |
| `/data/media/downloads` | Lower | Preserve only incomplete or uniquely valuable downloads |
| Jellyfin recovery copies | Critical | Preserve until a restore is tested |

## Archive application configuration

Run a protected host-side archive when application databases have been handled consistently:

```bash
tar --numeric-owner -czf \
  /path/on/separate-backup/docker-config-$(date +%F).tar.gz \
  /opt/docker/compose/media \
  /opt/docker/config
```

Restrict permissions and encrypt the archive if it includes credentials or databases.

## Back up a database application

Stop or export the affected database using the application's supported backup process. Do not copy a live SQLite or PostgreSQL directory while it is writing.

For a database with a Compose PostgreSQL service:

```bash
docker compose exec -T <postgres-service> \
  pg_dump -U <database-user> <database-name> \
  > /path/on/separate-backup/database-$(date +%F).sql
```

Verify the user, database name, and PostgreSQL version from the private deployment. Compare the database export with a separate file backup from the same recovery point.

## Protect CT 101

On the Proxmox host:

```bash
pvesm status
pct config 101
```

Create a `vzdump` backup or use the Proxmox backup UI. Store it on backup storage that is not the Docker LXC root filesystem. Confirm backup schedules and retention in the private operational inventory.

The Proxmox container backup protects CT 101 and included storage. Separate media storage requires its own backup or snapshot method.

## Restore one service

1. Stop the affected service.

   ```bash
   docker compose stop <service>
   ```

2. Preserve the current application directory.
3. Restore the verified configuration or database backup to the expected host path.
4. Restore ownership and modes based on the private configuration.
5. Validate the Compose project.
6. Start one service.

   ```bash
   docker compose config
   docker compose up -d <service>
   docker compose logs --tail=100 <service>
   ```

7. Verify the UI, logs, database records, mounts, and a representative file.
8. Create a fresh independent backup after the service is healthy.

## Jellyfin recovery record — 2026-12-20

I rebuilt Jellyfin after its SQLite database reported `database disk image is malformed`. I preserved the previous configuration and original archive instead of overwriting them or assuming they were clean restore points:

```text
/opt/docker/config/jellyfin-corrupt-20261220
/root/jellyfin-config-backup-2026-12-20-1352.tar.gz
```

The active configuration is `/opt/docker/config/jellyfin`, owned by `media:media` with mode `775`. Preserve both copies until they are no longer needed for diagnosis and a replacement restore has been tested. Keeping an archive is not the same as proving it can restore a working service.

## Recover Jellyfin safely

1. Stop only Jellyfin.

   ```bash
   docker compose stop jellyfin
   ```

2. Preserve the complete active configuration before replacing or renaming it.
3. Verify the archive:

   ```bash
   gzip -t /root/jellyfin-config-backup-2026-12-20-1352.tar.gz
   tar -tzf /root/jellyfin-config-backup-2026-12-20-1352.tar.gz >/dev/null
   ```

4. Restore into a separate directory first when possible.
5. Run SQLite integrity checks only against a consistent offline copy.
6. Restore configuration, start Jellyfin, and verify login, library scans, playback, logs, and hardware transcoding.
7. Create a new independent backup and test a restore before removing old recovery copies.

Do not use a broad recursive ownership or permission change. Repair only the directory or file that the running Jellyfin process cannot access.

## Recovery checklist

- [ ] Confirm CT 101 and `/data/media` are mounted.
- [ ] Preserve the failed state.
- [ ] Select the correct backup and recovery point.
- [ ] Restore database data using the supported database procedure.
- [ ] Restore application files with correct ownership.
- [ ] Start only the affected service.
- [ ] Verify application logs and representative records.
- [ ] Verify playback or file access.
- [ ] Create a fresh backup and test its restore.
