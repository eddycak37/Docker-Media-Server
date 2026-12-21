# Navidrome

Navidrome is the self-hosted music streaming service for the organized music library.

## Configuration

| Item | Value |
|---|---|
| Port | 4533 |
| Music library | `/data/media/library/music` |
| Persistent state | `/opt/docker/config/navidrome` |

Navidrome scans music metadata and serves it to Subsonic-compatible clients. I use Finamp on my iPhone to listen to this library, so my music client connects to the library I host rather than a separate music service.

## iPhone with Finamp

Configure Finamp to connect to the Navidrome server at `http://100.115.208.74:4533`. This is the Docker LXC's Tailscale address and Navidrome's service port; connect the iPhone to Tailscale and authorize it on the tailnet before using this endpoint remotely.

For local-network-only access, use the private Docker LXC address with port 4533, for example `http://<Docker-LXC-LAN-IP>:4533`. The LAN address is intentionally left as a placeholder rather than published in this repository. Use the account configured in Navidrome; do not put credentials in the client endpoint or in this documentation.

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
