# Bazarr

Bazarr searches for and downloads subtitles for movies and television series managed by Radarr and Sonarr.

## Role

Bazarr reads the media paths shared with Radarr and Sonarr, retrieves subtitles from configured providers, and stores them alongside the matching media.

## Configuration

| Item | Value |
|---|---|
| Port | 6767 |
| Persistent state | `/opt/docker/config/bazarr` |
| Radarr integration | Private Radarr address and API key |
| Sonarr integration | Private Sonarr address and API key |

Configure preferred languages and subtitle providers in the Web UI. Enable provider accounts only for sources and terms that are authorized.

## Verify

Test the Radarr and Sonarr connections. Search subtitles for a known title, confirm download activity, and verify the subtitle file is in the correct media directory and readable by Jellyfin.

## Backup

Back up `/opt/docker/config/bazarr`. Preserve subtitle provider preferences and language settings outside provider credentials.

## Troubleshooting

- **Manager connection fails:** test its service address, port, API key, and Docker network reachability.
- **No subtitle found:** inspect language settings, provider quota, and provider authentication.
- **Subtitle missing beside media:** compare Bazarr and manager container paths and write permissions.
