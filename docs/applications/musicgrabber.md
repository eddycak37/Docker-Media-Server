# MusicGrabber

MusicGrabber provides a self-hosted interface for authorized music acquisition. It complements the music library used by Lidarr and Navidrome.

## Configuration

| Item | Value |
|---|---|
| Port | 38274 |
| Music output | `/data/media/library/music` or the configured Lidarr import path |
| Persistent state | `/opt/docker/config/musicgrabber` |

Use only sources and material that you are authorized to access and retain. Configure storage and output paths through the installed application's private interface.

## Verify

Confirm the Web UI responds, start a controlled download, and verify that the output is written to the intended music path. Confirm Navidrome can scan and play a test file.

## Backup

Back up `/opt/docker/config/musicgrabber` and the music output. Preserve any application database separately using the installed version's supported method.

## Troubleshooting

- **UI unavailable:** inspect the container, published port, and logs.
- **Download fails:** verify source availability, authorization, and storage write access.
- **Output disappears:** confirm the container database and output mounts.
- **Navidrome does not show a file:** verify the shared music mount and scanner settings.
