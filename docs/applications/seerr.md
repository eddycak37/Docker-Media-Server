# Seerr

## 1. Purpose and overview

Seerr provides a media request interface for users to request movies and TV shows.

## 2. Homelab role

Seerr is listed as a current service in the supplied inventory. Its live status and settings are **NOT VERIFIED**.

## 3. Dependencies and integrations

The intended integrations are Radarr for movies and Sonarr for TV. Whether either connection is active is **NOT DOCUMENTED**.

## 4. Installation procedure

No Compose file is available. Preserve existing config, then follow the [official Seerr documentation](https://docs.seerr.dev/) for the selected edition and deployment. Use the existing service definition if restoring; do not overwrite its data with a generic example.

## 5. Docker image and container configuration

Exact image, tag, container name, service key, restart policy, and health check are **NOT DOCUMENTED**. Follow the official deployment instructions for the chosen Seerr release.

## 6. Environment variables

Actual variables and secret values are **NOT DOCUMENTED**. Keep API keys and session secrets in a protected, untracked configuration.

## 7. Volume mappings

The persistent config host path and container path are **NOT DOCUMENTED**. Retain the existing path under `/opt/docker/config` only after confirming it in the Compose file and backup.

## 8. Port mappings

Reported port: `5055`. Published protocol and host mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** configure authentication and connect the actual Radarr and Sonarr instances using their reachable service names/addresses, ports, and privately stored API keys. Select the intended default quality profiles and root folders after confirming they exist in those applications.

## 10. Verification

**VERIFICATION:** use each built-in connection test, submit a harmless test request, and confirm the expected manager receives it. Do not assume a successful UI login proves manager connectivity.

## 11. Maintenance and updates

Back up Seerr config before updates, review its migration notes, update only the known service, and verify authentication and manager connections. Follow [Compose management](../compose-management.md).

## 12. Backup and recovery

Back up persistent configuration and any database according to Seerr's current instructions. Restore only Seerr's confirmed data directory; do not replace Radarr/Sonarr state.

## 13. Common troubleshooting

- **Manager connection fails:** verify service DNS/network, actual published/internal port, and API key.
- **Request is not processed:** check Seerr logs and the target manager's queue/history.
- **Login/config lost:** confirm the persistent config mount is present before recreating the container.

Official docs: [Seerr documentation](https://docs.seerr.dev/).
