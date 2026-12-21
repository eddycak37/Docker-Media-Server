# Radarr

## 1. Purpose and overview

Radarr manages movie acquisition, import, and library organization.

## 2. Homelab role

Radarr is listed as current. Its active profiles, root folders, and download clients are **NOT VERIFIED**.

## 3. Dependencies and integrations

Intended connections include Prowlarr for indexer synchronization and qBittorrent and/or SABnzbd for downloads. Seerr may send movie requests. These links are not confirmed active.

## 4. Installation procedure

No actual Compose definition is available. Back up Radarr state and follow the [official Radarr installation guide](https://wiki.servarr.com/radarr/installation) if creating a new deployment. Restore the existing config only to its verified mount.

## 5. Docker image and container configuration

Image/tag, container/service name, health check, and restart policy are **NOT DOCUMENTED**. Use the official image/deployment guidance for the chosen release; do not assume PUID/PGID variables.

## 6. Environment variables

Actual environment settings and secrets are **NOT DOCUMENTED**. Inspect privately and preserve them outside Git.

## 7. Volume mappings

The reported movie library host directory is `/data/media/library/movies`; download staging is under `/data/media/downloads/movies`. Exact container paths and config mount are **NOT VERIFIED**. Keep download paths consistent with the clients.

## 8. Port mappings

Reported port: `7878`. Published protocol and mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** configure a movie root folder that exists in the container; connect a verified download client and test it; connect Prowlarr using its application integration/API settings; select profiles and quality settings intentionally. Ensure category/path settings point to paths visible to both applications.

## 10. Verification

**VERIFICATION:** test Prowlarr sync and download-client connectivity, then perform a harmless search/test or import. Check the movie appears in the intended library and that Radarr can access it.

## 11. Maintenance and updates

Back up Radarr's database/config before a major upgrade. Check Servarr migration notes and verify the library root, queue, and integrations after updating.

## 12. Backup and recovery

Back up Radarr config/database and preserve the movie library separately. Restore Radarr only after confirming config path and compatible database version; do not move/delete media during app recovery.

## 13. Common troubleshooting

- **Import path missing:** compare download-client path with Radarr's container-visible mount.
- **Permission denied:** compare process UID/GID and directory ownership before changing modes.
- **Prowlarr sync fails:** verify base URL, API credential, and application test.
- **Root folder unavailable:** check media mount and in-container path.

Official docs: [Radarr](https://wiki.servarr.com/radarr).
