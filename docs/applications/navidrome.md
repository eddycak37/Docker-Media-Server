# Navidrome

Navidrome is the self-hosted music streaming service for the organized music library.

## Configuration

| Item | Value |
|---|---|
| Port | 4533 |
| Music library | `/data/media/library/music` |
| Persistent state | `/opt/docker/config/navidrome` |

Navidrome scans music metadata and serves it to Subsonic-compatible clients such as Amperfy. Use private accounts and restrict public access.

## Library

Point Navidrome at the container-visible music library. Lidarr and MusicGrabber output music into the shared tree, so each writer must use compatible UID/GID ownership.

## Verify

1. Open the Navidrome Web UI on port 4533.
2. Confirm the library scan completes.
3. Sign in to an authorized music client.
4. Play a known track.
5. Inspect logs for unreadable files or metadata errors.

## Backup

Back up `/opt/docker/config/navidrome` and the music library separately. The music files do not preserve Navidrome users, playlists, ratings, or play history.

## Troubleshooting

- **Library empty:** verify the bind mount and scanner path.
- **Track cannot play:** inspect container read permissions and file format.
- **Client cannot authenticate:** confirm account settings and private network reachability.
- **Metadata missing:** review tags and rescan after correcting them.
