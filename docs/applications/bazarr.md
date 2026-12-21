# Bazarr

## 1. Purpose and overview

Bazarr manages subtitle searches and downloads for supported media managers.

## 2. Homelab role

Bazarr is listed as current. Its subtitle language choices and provider setup are **NOT VERIFIED**.

## 3. Dependencies and integrations

The intended integrations are Radarr and Sonarr. Subtitle providers may require accounts or API keys; none are documented here. Do not publish provider credentials.

## 4. Installation procedure

No actual Compose service is available. Back up configuration, then follow the [official Bazarr documentation](https://wiki.servarr.com/bazarr) for a new deployment or restore procedure.

## 5. Docker image and container configuration

Image/tag, exact service key, restart policy, health check, and process user are **NOT DOCUMENTED**. Follow the chosen image's current documentation.

## 6. Environment variables

Actual environment values are **NOT DOCUMENTED**. Keep provider/API credentials private.

## 7. Volume mappings

The media mounts used by Bazarr must match the paths used inside Radarr and Sonarr so downloaded subtitles land beside the correct media. Actual host/container paths and config mount are **NOT VERIFIED**.

## 8. Port mappings

Reported port: `6767`. Published mapping is **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** connect Radarr and Sonarr using their actual reachable addresses and private API keys, configure languages and subtitle providers, and test each connection. Check that the selected media root is writable if Bazarr writes subtitle files.

## 10. Verification

**VERIFICATION:** confirm both manager tests succeed, then run a search for a known media item and verify the subtitle appears in the correct directory with expected ownership.

## 11. Maintenance and updates

Back up Bazarr config and review its release notes before updates. Recheck integrations and provider authentication after upgrades.

## 12. Backup and recovery

Back up Bazarr's persistent config and any provider preferences. Subtitle files are stored alongside media only if the active configuration does so; verify before relying on library backup.

## 13. Common troubleshooting

- **Manager connection fails:** verify address, port, API key, and network path.
- **No subtitles found:** check language/provider configuration, provider quota/auth, and application logs.
- **Subtitle not beside media:** compare Bazarr and manager container-visible mount paths and write permissions.

Official docs: [Bazarr](https://wiki.servarr.com/bazarr).
