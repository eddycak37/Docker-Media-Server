# Radarr

Radarr monitors, searches, downloads, and organizes movies.

## Role

Radarr uses Prowlarr indexers and qBittorrent or SABnzbd download clients. Seerr sends it approved movie requests. Radarr writes organized media to `/data/media/library/movies`.

## Configuration

| Item | Value |
|---|---|
| Port | 7878 |
| Host library | `/data/media/library/movies` |
| Download area | `/data/media/downloads/movies` |
| Persistent state | `/opt/docker/config/radarr` |

Configure the movie root folder, quality profiles, release profiles, download client categories, and Prowlarr application sync in the Radarr Web UI.

## Download workflow

1. Prowlarr sends the configured indexers to Radarr.
2. Radarr sends a search to an available download client.
3. The client completes the file in the shared downloads area.
4. Radarr imports or moves the file into `/data/media/library/movies`.
5. Jellyfin discovers the organized movie.

Both the download client and Radarr must see completed files at consistent container paths.

## Verify

Test Prowlarr, qBittorrent or SABnzbd, and the Radarr API connection. Trigger a harmless search or add a test list item, then confirm history, queue, and import behavior. Verify the final file is readable by Jellyfin and has expected ownership.

## Backup

Back up `/opt/docker/config/radarr` and the movie library separately. For database changes or major upgrades, stop Radarr cleanly or use its supported backup process before copying state.

## Troubleshooting

- **Import failed:** compare the download path reported in history with the container-visible path.
- **Root folder unavailable:** verify `/data/media` and the Radarr library mount.
- **Prowlarr sync failed:** test the Radarr API URL and private API key.
- **Permission denied:** compare the container UID/GID with host directory ownership.
