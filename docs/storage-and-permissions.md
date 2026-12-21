# Storage and Permissions

Persistent Docker data is divided into application state, shared media, and protected backups.

| Path | Use |
|---|---|
| `/opt/docker/compose/media` | Compose project files |
| `/opt/docker/config/<app>` | Application settings and databases |
| `/data/media/downloads` | Download staging |
| `/data/media/library` | Organized movies, television, and music |
| `/data/media/Immich` | Immich storage |
| `/data/media/Media/Photos` | Photo storage |
| `/data/media/backups` | Recovery exports |

## Inspect storage

Run these checks in the Docker LXC:

```bash
findmnt /opt/docker /data/media
df -hT / /opt/docker /data/media
du -sh /opt/docker/config /data/media/* 2>/dev/null
ls -lah /opt/docker /data/media
id media
getent passwd media
getent group media
```

Use `findmnt -T /data/media/library/movies` to confirm the backing filesystem for a specific directory. A bind mount can make `/data/media` appear as local LXC storage, so verify the actual source through Proxmox and `findmnt`.

## Shared download and library paths

Keep one container-visible directory layout for each connected workflow:

```text
/data/media/downloads/movies
/data/media/downloads/tv
/data/media/downloads/music
/data/media/library/movies
/data/media/library/tv
/data/media/library/music
```

A download client and media manager must see the same completed file at the same logical container path. For example, if qBittorrent sees a movie at `/data/downloads/movies`, Radarr must also see that file through the same `/data/downloads/movies` mount.

Hard links are possible only when source and destination are on the same filesystem and the container paths expose the same underlying mount. If the source and destination are on different filesystems, the manager copies or moves the file instead. Confirm the behavior with a controlled test file.

## Ownership and modes

The `media` account uses UID 1000 and GID 1000.

Inspect a path before changing it:

```bash
stat -c '%A %a %u:%g %n' /data/media
stat -c '%A %a %u:%g %n' /data/media/library/movies
ls -ln /data/media/library/movies
```

Container users can have numeric IDs that differ from the host names. Compare numeric UID and GID values, not only names.

For a narrow directory correction:

```bash
chown media:media /data/media/library/movies
chmod 2775 /data/media/library/movies
```

The setgid mode makes the directory inherit the `media` group for newly created entries. It does not repair existing files or override a container's umask.

> [!WARNING]
> Avoid broad recursive `chown` or `chmod` operations on `/data/media` or `/opt/docker/config`. Back up the data, correct one failing directory, and verify reads and writes from the actual container process.

## Container permission checks

```bash
docker exec <container> id
docker exec <container> stat -c '%A %a %u:%g %n' <container-path>
docker exec <container> touch <container-path>/.permission-test
docker exec <container> rm <container-path>/.permission-test
```

Replace `<container>` and `<container-path>` with the actual service. A successful create-and-remove test confirms the container can write the intended directory.

## Recovery storage rules

- Back up configuration separately from media.
- Never copy a live database directory and assume it is consistent.
- Preserve media ownership and extended ACLs when restoring.
- Keep at least one backup outside the LXC root disk and primary NVMe failure domain.
- Test a restore before retiring the previous copy.
