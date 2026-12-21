# Sonarr

Sonarr monitors television series, searches for episodes, imports completed downloads, and organizes the TV library.

## Role

Sonarr uses Prowlarr indexers and qBittorrent or SABnzbd download clients. Seerr sends approved TV requests, while Bazarr adds subtitles after media is imported.

## Configuration

| Item | Value |
|---|---|
| Port | 8989 |
| Host library | `/data/media/library/tv` |
| Download area | `/data/media/downloads/tv` |
| Persistent state | `/opt/docker/config/sonarr` |

Configure the television root folder, series monitoring, quality profiles, release profiles, download clients, and Prowlarr sync in the Web UI.

## Download workflow

Prowlarr supplies indexers, Sonarr selects and adds an episode to a download client, the client completes the download, and Sonarr imports it into the TV library. Jellyfin and Bazarr use the final organized paths.

Use consistent container-visible download paths in Sonarr and the download client.

## Verify

Test each download client and Prowlarr connection. Add or monitor a controlled series, inspect the queue and history, confirm the import, and verify that Jellyfin and Bazarr see the resulting path.

## Backup

Back up `/opt/docker/config/sonarr` and the television library separately. Create a clean application backup before major upgrades or database migrations.

## Troubleshooting

- **Episode remains queued:** inspect history for indexer, download-client, or import errors.
- **Import failed:** compare category and completed-folder paths.
- **Root folder unavailable:** verify the `/data/media` mount and container path.
- **No subtitles:** verify the Sonarr and Bazarr integration and library mount.
