# Lidarr

Lidarr monitors artists and albums, searches for music releases, and organizes the music library.

## Role

Lidarr uses Prowlarr indexers and an authorized download client to acquire music. It also keeps metadata and album structure aligned for Navidrome and Jellyfin playback.

## Configuration

| Item | Value |
|---|---|
| Port | 8686 |
| Host library | `/data/media/library/music` |
| Download area | `/data/media/downloads/music` |
| Persistent state | `/opt/docker/config/lidarr` |

Configure the music root folder, metadata and quality profiles, download-client category, and Prowlarr application sync.

## Verify

Test Prowlarr and the download client. Add or monitor a controlled artist or album, inspect queue and history, confirm import into the music library, and verify that Navidrome can scan the resulting files.

## Backup

Back up `/opt/docker/config/lidarr` and the music library separately. Keep Lidarr offline during a filesystem-level database backup or use a supported export.

## Troubleshooting

- **Album cannot import:** compare Lidarr's root folder with the container-visible download path.
- **Download client unavailable:** test its Web UI address, credentials, and Docker network reachability.
- **Missing in Navidrome:** verify the shared music mount and trigger a library scan.
- **Incorrect folders:** review Lidarr metadata and naming settings before moving existing files.
