# qBittorrent

## 1. Purpose and overview

qBittorrent is a BitTorrent download client for configured media workflows.

## 2. Homelab role

qBittorrent is listed as current. Categories, active paths, and listening settings are **NOT VERIFIED**.

## 3. Dependencies and integrations

The intended clients are Radarr, Sonarr, and Lidarr where configured. The download client and each manager must see completed downloads at consistent container paths.

## 4. Installation procedure

No Compose definition is present. Preserve the existing config and downloads, then consult [qBittorrent's official site/documentation](https://www.qbittorrent.org/) and the selected container image's deployment documentation. Do not overwrite the current Web UI configuration.

## 5. Docker image and container configuration

The image publisher/tag, service key, user, network mode, restart policy, and health check are **NOT DOCUMENTED**. Do not copy a third-party image definition without validating the publisher and exact version.

## 6. Environment variables

Actual values are **NOT DOCUMENTED**. Keep Web UI credentials and any image-specific settings private.

## 7. Volume mappings

Reported downloads root: `/data/media/downloads`, with `movies`, `tv`, and `music` subdirectories. Incomplete path, container-visible paths, and config mount are **NOT VERIFIED**. Create/retain categories only after confirming the corresponding mapped directories.

## 8. Port mappings

Reported Web UI port: `8081`; reported transfer ports: `6881/TCP` and `6881/UDP`. Actual host mappings and firewall policy are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** set a strong private Web UI credential; confirm listening ports; choose download and incomplete directories that exist inside the container; create categories for the intended managers only after matching their path mappings. Do not assume a specific incomplete-directory setting is enabled.

## 10. Verification

**VERIFICATION:** test Web UI from an authorized client, verify the client can create a file in its mapped download directory, and use each manager's built-in client test. Confirm permissions on a completed test download.

## 11. Maintenance and updates

Back up qBittorrent configuration and protect active downloads before updating. Check image release notes and confirm client settings, categories, and port binding after recreation.

## 12. Backup and recovery

Back up configuration separately from downloads. Decide whether incomplete downloads are worth preserving; avoid restoring stale session state over a newer active config.

## 13. Common troubleshooting

- **Manager cannot connect:** verify Web UI host/port, auth, Docker networking, and client settings.
- **Download path missing:** compare category output path to the exact shared container mount.
- **Permission denied:** inspect directory ownership and process identity; avoid recursive permission changes.
- **Transfers blocked:** confirm listener and firewall rules without exposing the Web UI publicly.

Official project: [qBittorrent](https://www.qbittorrent.org/).
