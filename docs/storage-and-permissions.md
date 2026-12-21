# Storage and Permissions

The paths below are reported for this environment; backing filesystems and mount sources were not present in the repository. Confirm those before moving data or rebuilding the LXC.

## Directory responsibilities

- `/opt/docker/compose/media` — Compose project declarations. Keep these separate from mutable app state so you can recreate containers without replacing their data.
- `/opt/docker/config` — application configuration, databases, and state. Preserve each application's own subdirectory when reinstalling.
- `/data/media/downloads` — incoming and incomplete downloads, organized by media category.
- `/data/media/library` — final organized movie, TV, and music libraries.
- `/data/media/Immich` and `/data/media/Media/Photos` — reported photo-related paths; their active roles and Compose mounts are **NOT VERIFIED**.
- `/data/media/backups` — reported backup area. A backup on the same underlying disk is not protection against disk failure.

```text
/opt/docker/
├── compose/media/
└── config/
/data/media/
├── backups/
├── downloads/{movies,tv,music}/
├── library/{movies,tv,music}/
├── Immich/
└── Media/Photos/
```

Downloads are staging/working files; libraries are organized destinations managed by the media applications. Separating them helps users distinguish incomplete content from imported libraries and lets download clients and managers apply different handling. Hardlinks/atomic moves require compatible filesystem and path layout; do not assume they are active.

## Bind mounts and consistent paths

A Docker bind mount maps a host path into a container path. For example, a mapping conceptually has the form `HOST_PATH:CONTAINER_PATH[:ro]`; this is an explanation, not a claim about a service's actual Compose configuration. Writes made inside a writable mount alter the host directory. A `:ro` mount prevents container writes through that mount and is suitable for read-only library consumers where supported.

For download workflows, configure related containers to see the same shared host directory at the same container path. Then configure download client categories and manager root folders using those container-visible paths, not the host's `/data/media/...` path unless that path is also mounted in the container. The supplied technical manual records Jellyfin mounting `/data/media` at `/data` read-only; its library paths inside Jellyfin are therefore `/data/library/movies`, `/data/library/tv`, and `/data/library/music`.

Hardlinks can avoid duplicating downloaded media only when source and destination are on the same filesystem and visible through compatible mounts in the importing container. Across filesystems, the application must copy instead. The active downloader/importer filesystem and hardlink behavior are **NOT VERIFIED**. Check `findmnt -T <path>` for both paths and compare `stat` device/inode values on a controlled test before relying on hardlinks.

## Identity and permissions

The `media` account is reported as UID 1000 and GID 1000. Confirm it:

**DOCKER LXC**

```bash
id media
getent passwd media
getent group media
ls -ln /data/media /opt/docker/config
stat -c '%A %a %u:%g %n' /data/media /opt/docker/config
```

Container UIDs/GIDs must align with host ownership or supplementary group access. An application can read a file but fail to rename/delete it if the directory's ownership or mode is insufficient. Some images use `PUID`/`PGID`, some run under a fixed user, and some support `user:`; use the relevant image's official documentation rather than assuming.

Before any ownership change, inspect the exact target and current contents. Correct only the path and identity you have verified:

```bash
chown media:media /data/media/downloads/movies
chmod 2775 /data/media/downloads/movies
```

These examples affect one directory only. The setgid bit (`2` in `2775`) can make new entries inherit the directory's group, but it does not fix existing content or override every application's umask.

> [!WARNING]
> Avoid broad `chown -R` or `chmod -R` on `/data/media`, `/opt/docker/config`, or an LXC mount. Recursive changes can alter database ownership, remove restrictive modes, traverse unexpected mounts, and break application-specific users. If a recursive correction is truly required, take a backup, test a narrow subdirectory, use `find` with a precise predicate, and verify a representative file before expanding scope.

## Inventory and capacity commands

**DOCKER LXC**

```bash
ls -lah /opt/docker /data/media
du -sh /opt/docker/config /data/media/downloads /data/media/library
df -hT
find /data/media -maxdepth 3 -type d -print
findmnt /opt/docker /data/media
id media
```

`du` measures directory usage; `df` reports the backing filesystem. Use `findmnt` to identify mount sources. Do not infer the Proxmox root-disk allocation from the size reported by `df` for `/data/media`.

## Reinstall checklist

- [ ] Record the Proxmox `rootfs` and `mp*` entries; separately identify media storage source and size.
- [ ] Recreate directory layout without overwriting existing data.
- [ ] Recreate or confirm `media` UID/GID `1000:1000`.
- [ ] Restore application configs and databases with the correct owners/modes.
- [ ] Mount the media storage before starting Compose services.
- [ ] Confirm each app's host and container mount paths.
- [ ] Test reads and writes with the actual container identity.
- [ ] Keep backup data on a separate failure domain where possible.
