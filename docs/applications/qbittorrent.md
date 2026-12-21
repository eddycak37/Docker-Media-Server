# qBittorrent

qBittorrent is the BitTorrent download client used by the media management stack.

## Configuration

| Item | Value |
|---|---|
| Web UI port | 8081 |
| Transfer port | 6881 TCP/UDP |
| Download root | `/data/media/downloads` |
| Persistent state | `/opt/docker/config/qbittorrent` |

Create a strong private Web UI credential. Configure download and incomplete directories, listening port, and categories for Radarr, Sonarr, and Lidarr.

## Integration

Radarr, Sonarr, and Lidarr connect to qBittorrent using its private address, Web UI port, username, and password. The download client's category paths must match the container-visible paths used by each media manager.

## Verify

Open the Web UI privately, confirm transfer-listening status, and test a file creation in the mapped download directory. Run the download-client connection test in Radarr, Sonarr, or Lidarr and confirm the result.

## Backup

Back up `/opt/docker/config/qbittorrent` separately. Decide whether incomplete downloads are retained; preserve only useful and recoverable transfer state.

## Troubleshooting

- **Manager connection fails:** verify Web UI address, credentials, category, and Docker network reachability.
- **Import path missing:** compare category output with the manager's container-visible path.
- **Permission denied:** inspect the container user and host download-directory owner.
- **Transfer blocked:** verify listener port and firewall policy.
