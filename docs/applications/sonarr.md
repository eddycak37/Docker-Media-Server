# Sonarr

## 1. Purpose and overview

Sonarr manages TV series monitoring, episode acquisition, import, and organization.

## 2. Homelab role

Sonarr is listed as current. Its active series root, profiles, and download client settings are **NOT VERIFIED**.

## 3. Dependencies and integrations

Intended integrations are Prowlarr for indexers, qBittorrent and/or SABnzbd for downloads, Seerr for requests, and Bazarr for subtitles. Active connections are not confirmed.

## 4. Installation procedure

No actual Compose service definition is present. Back up Sonarr state and use the [official Sonarr installation guide](https://wiki.servarr.com/sonarr/installation) for a new deployment. Do not replace the persistent config with an unverified example.

## 5. Docker image and container configuration

Image/tag, service key, container name, restart policy, health check, and runtime user are **NOT DOCUMENTED**. Follow the chosen image's official instructions.

## 6. Environment variables

Actual variables are **NOT DOCUMENTED**. Keep credentials and keys in a protected, untracked environment file.

## 7. Volume mappings

Reported TV library host directory: `/data/media/library/tv`; reported TV downloads: `/data/media/downloads/tv`. Container mount paths and config directory are **NOT VERIFIED**. Use consistent container-visible download paths across Sonarr and clients.

## 8. Port mappings

Reported port: `8989`. Published protocol and mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** add the verified TV root folder, configure series monitoring/profile choices, connect each intended download client and test, then configure Prowlarr and Bazarr integrations with their private API credentials. Ensure completed download paths are visible in Sonarr.

## 10. Verification

**VERIFICATION:** test the client and Prowlarr connections; confirm a test series root is writable/readable as intended; check episode imports and subtitles without moving unrelated files.

## 11. Maintenance and updates

Back up Sonarr database/config before major upgrades, read Servarr release notes, then verify series, queue, root folders, and integrations.

## 12. Backup and recovery

Back up Sonarr configuration/database separately from the TV library. Restore only to the verified config path and avoid overwriting the media directory.

## 13. Common troubleshooting

- **Episode not imported:** inspect queue history, category, and path consistency.
- **Root folder inaccessible:** verify `/data/media` mount and container path.
- **Connection test fails:** confirm service address/network and API key privately.
- **Permission error:** inspect numeric ownership before changing permissions.

Official docs: [Sonarr](https://wiki.servarr.com/sonarr).
