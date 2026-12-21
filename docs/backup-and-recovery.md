# Backup and Recovery

Backups should be restorable, application-consistent, and stored outside the failure domain of the data they protect. A directory named `backups` on the same disk is not a second copy.

## What to back up

| Data | Recovery importance | Notes |
|---|---|---|
| `/opt/docker/compose/media` | High | Save Compose definitions and sanitized documentation; protect private files |
| `.env` files and secrets | High | Encrypt and store separately; never commit them |
| `/opt/docker/config/<app>` | High | Back up app state; databases may require a consistent database-native dump |
| Immich PostgreSQL database | Critical | Take a database-native backup using the actual DB service/version and documented credentials |
| Immich upload/library data | Critical | Back up files and database together; path roles are not verified |
| `/data/media/library` and important user data | High | Prioritize irreplaceable files and verify restore samples |
| `/data/media/downloads` | Lower/rebuildable | Decide whether partial downloads need preservation |
| Jellyfin configuration | High | Include active config and retain recovery materials noted below |
| Proxmox LXC configuration and backup | High | Protect `/etc/pve/lxc/101.conf` and create a Proxmox vzdump backup |

Do not copy a live database directory and assume it is consistent. Use the application's documented backup/export process or stop the service cleanly before filesystem-level backup.

## Example file backup

This is an example command, not a configured backup job. Run on the **DOCKER LXC**, use a protected destination with sufficient free space, and exclude data you do not intend to archive:

```bash
tar --numeric-owner -czf /path/on/backup-storage/docker-config-$(date +%F).tar.gz \
  /opt/docker/compose/media \
  /opt/docker/config
```

This archive can contain credentials and databases. Restrict its permissions, encrypt it at rest, and do not place it in this Git repository. If `.env` files are included, handle the archive as secret material.

For an Immich PostgreSQL dump, use the actual Compose service name, DB user, and database name from the private deployment config; none are documented here:

```bash
docker compose exec -T <postgres-service> pg_dump -U <database-user> <database-name> \
  > /path/on/backup-storage/immich-$(date +%F).sql
```

The placeholders are not literal values. Validate the matching Immich/ PostgreSQL version's backup and restore instructions before relying on this dump.

## Proxmox protection

**PROXMOX HOST** — inspect the LXC config and available Proxmox storage before making a backup:

```bash
pct config 101
pvesm status
```

Use the Proxmox UI or the site's documented `vzdump` workflow to back up CT 101 to a suitable storage target. The target storage ID, schedule, retention, and current backup status are **NOT DOCUMENTED**. A CT backup does not replace a separately mounted media-storage backup unless that mount is explicitly included and supported by the chosen backup method.

## Restore one service without disturbing others

1. Identify the service's data, Compose service key, image/version, mounts, and dependencies.
2. Back up the current state before replacing it.
3. Stop only the affected service:

   ```bash
   docker compose stop <service>
   ```

4. Restore the service's data into its verified host path with correct ownership. For databases, use the application's restore procedure rather than copying files over a running database.
5. Validate the Compose project, then start only the required service:

   ```bash
   docker compose config
   docker compose up -d <service>
   docker compose logs --tail=100 <service>
   ```

6. Verify the app in its UI and test the recovered data before deleting or rotating any old copy.

## Jellyfin recovery incident 2026-12-20

The supplied technical manual records this incident; this checkout cannot verify current file existence, sizes, ownership, or archive integrity:

- Jellyfin database corruption was reported on December 20, 2026.
- SQLite reported `database disk image is malformed`; the affected database filename and root cause are **NOT DOCUMENTED**.
- The previous configuration was preserved at `/opt/docker/config/jellyfin-corrupt-20261220` (recorded size about 1.5 GB).
- A full archive was created at `/root/jellyfin-config-backup-2026-12-20-1352.tar.gz` (recorded size about 1.2 GB).
- The active configuration was rebuilt at `/opt/docker/config/jellyfin`, recorded as owned by `media:media` with mode `775`.

The manual reports that Jellyfin started successfully after rebuilding and database optimization. Exact migration/optimization commands and a restore-test result for the original archive were not documented.

**BACKUP REQUIRED:** retain the preserved configuration and original archive until a replacement backup has been created, its archive can be listed/read, and a restore has been tested. Do not delete either recovery source as part of routine cleanup. This incident demonstrates why app state and databases need independent, tested backups.

### Safe recovery sequence

Use the existing Compose project and verify every path before running recovery work:

1. Inspect logs, free space, and the relevant directories. Confirm the backup destination has enough space and is not the same unprotected filesystem as the data.
2. Test the original archive without extracting it:

   ```bash
   gzip -t /root/jellyfin-config-backup-2026-12-20-1352.tar.gz
   tar -tzf /root/jellyfin-config-backup-2026-12-20-1352.tar.gz > /dev/null
   ```

3. During a maintenance window, stop only Jellyfin so the active SQLite database and any WAL/SHM sidecars are not changing while captured. Preserve the active directory before replacing anything; never rename or overwrite a path until confirming it is not a mount point.
4. Create and verify a separate archive of the current active configuration. Keep the corrupt directory and original archive untouched. Use a known-good compatible backup or rebuild the app config; do not copy a damaged database into the new active directory.
5. If checking SQLite integrity, run `PRAGMA integrity_check` against an offline, consistent copy with required sidecar state—not against a live database or the only original.
6. Validate the existing Compose project, start only Jellyfin with the known local image if appropriate, inspect logs, verify login/libraries/playback, and force a hardware transcode.
7. Create a new independent backup, verify its archive/checksum, and test a restore before considering cleanup.

Do not apply `chmod -R` or `chown -R` to the configuration. The recorded `media:media` ownership and `775` mode describe the directory in the manual, not a verified requirement for every file inside it.

## Recovery checklist

- [ ] Confirm the target LXC and storage mounts before restoring.
- [ ] Preserve the current failed or partial state for diagnosis.
- [ ] Select the correct, verified backup and record its date/version.
- [ ] Restore one app at a time; do not overwrite unrelated service directories.
- [ ] Restore database-native data with compatible versions.
- [ ] Set ownership and permissions only after inspecting the restored paths.
- [ ] Start the service and verify logs, health, and representative data.
- [ ] Create and verify a new backup before retiring old copies.
