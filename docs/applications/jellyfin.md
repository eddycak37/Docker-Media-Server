# Jellyfin

Jellyfin streams the organized movie, television, and music libraries to local and Tailscale clients.

## Purpose

Jellyfin provides web, mobile, television, and desktop playback. It reads media from `/data/media` and uses the container configuration at `/opt/docker/config/jellyfin`.

## Container

The service uses `lscr.io/linuxserver/jellyfin:latest`, the container name `jellyfin`, and the restart policy `unless-stopped`. The service exposes 8096 TCP and 7359 UDP for application access and local discovery.

```text
/opt/docker/config/jellyfin              /config
/data/media                              /data:ro
/opt/docker/config/jellyfin/custom-cont-init.d
                                         /custom-cont-init.d:ro
```

Jellyfin uses PUID 1000, PGID 1000, and timezone `America/Montreal`. It also uses Intel Quick Sync through the `/dev/dri` devices and GIDs 44 and 992. See [Hardware Acceleration](../hardware-acceleration.md).

## Libraries

| Library | Container path |
|---|---|
| Movies | `/data/library/movies` |
| Television | `/data/library/tv` |
| Music | `/data/library/music` |

The media mount is read-only. Add each library once and select the library type that matches the content.

## Apple clients

Streamyfin on the iPad Air (5th generation) and iPhone connects to the same Jellyfin server; these are two clients, not separate servers or libraries.

| Device | Client | Server address | Libraries |
|---|---|---|---|
| iPad Air (5th generation) | Streamyfin | `http://100.115.208.74:8096` | Movies, television, and music |
| iPhone | Streamyfin | `http://100.115.208.74:8096` | Movies, television, and music |

This Tailscale address is reachable when the device is connected to and authorized on the tailnet. For local-network-only access, use the private Docker LXC address with port 8096, for example `http://<Docker-LXC-LAN-IP>:8096`; the LAN address is intentionally not published here. The iPhone also uses Finamp for music through Navidrome; see the [Navidrome guide](navidrome.md).

## Verify

1. Open the private Jellyfin address on port 8096.
2. Sign in to the administrator account.
3. Confirm every library is visible and all items scan.
4. Play a known movie or episode.
5. Force a hardware transcode and inspect the Activity or Playback dashboard.
6. Review `docker compose logs --tail=100 jellyfin`.

## Maintain

Back up `/opt/docker/config/jellyfin` and the database before image or migration changes. Pin a deliberate image version or digest for repeatable recovery. Review release notes, recreate the Jellyfin service, and verify libraries and playback.

## Recovery

The configuration was rebuilt after a SQLite database corruption incident on 2026-12-20. Keep the corrupt copy and original archive until a replacement backup has been restored successfully:

```text
/opt/docker/config/jellyfin-corrupt-20261220
/root/jellyfin-config-backup-2026-12-20-1352.tar.gz
```

Stop Jellyfin before preserving or replacing the configuration. Restore database state using a consistent copy and never repair the only remaining database. Follow [Backup and Recovery](../backup-and-recovery.md).

## Troubleshooting

- **Library empty:** confirm `/data/media` is mounted and `/data/library/*` is visible inside the container.
- **Playback fails:** inspect Jellyfin logs and determine whether the client used direct play or transcoding.
- **Hardware transcode unavailable:** verify `/dev/dri`, GIDs 44 and 992, the container user, and the Jellyfin transcoding mode.
- **Database error:** preserve the whole configuration directory and restore a compatible backup.
