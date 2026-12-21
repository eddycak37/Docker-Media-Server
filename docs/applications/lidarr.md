# Lidarr

## 1. Purpose and overview

Lidarr manages music artist/album monitoring, acquisition, and library organization.

## 2. Homelab role

Lidarr is listed as current. Its active music root, profiles, and import workflow are **NOT VERIFIED**.

## 3. Dependencies and integrations

Intended dependencies include a download client and Prowlarr where indexers are configured. MusicGrabber can acquire individual tracks and is not documented as a replacement for Lidarr. Active integrations are not confirmed.

## 4. Installation procedure

The checkout has no Lidarr Compose definition. Back up its persistent state and follow [official Lidarr installation guidance](https://wiki.servarr.com/lidarr/installation) if deploying anew.

## 5. Docker image and container configuration

The image/tag, service key, container name, user, restart policy, and health check are **NOT DOCUMENTED**. Follow the image publisher's instructions for the exact release.

## 6. Environment variables

Actual values and variable names are **NOT DOCUMENTED**. Do not assume the image uses a particular UID/GID variable convention.

## 7. Volume mappings

Reported music library: `/data/media/library/music`; reported music downloads: `/data/media/downloads/music`. Container paths and config mount are **NOT VERIFIED**. Ensure download paths match the download client's view.

## 8. Port mappings

Reported port: `8686`. Published mapping is **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** add the actual music root, set monitoring/profile behavior, configure and test a download client, and configure Prowlarr if used. If Navidrome or MusicGrabber reads the same library, ensure their mount is compatible and avoid competing file moves.

## 10. Verification

**VERIFICATION:** test client/indexer connectivity, import a test album or track, and confirm expected folder ownership and visibility in the music player.

## 11. Maintenance and updates

Back up Lidarr state before updating or migrating. Follow Servarr release notes and verify artist monitoring, queue, and root folder after update.

## 12. Backup and recovery

Back up Lidarr's database/config and music separately. Restore the database/config to its verified mount; do not let recovery overwrite the library.

## 13. Common troubleshooting

- **Import fails:** compare client category path and Lidarr container path.
- **Duplicate/incorrect folders:** verify root path and file naming before moving data.
- **Connection failure:** check private API credentials, network reachability, and logs.
- **Files missing in Navidrome:** confirm shared library path and read permissions.

Official docs: [Lidarr](https://wiki.servarr.com/lidarr).
