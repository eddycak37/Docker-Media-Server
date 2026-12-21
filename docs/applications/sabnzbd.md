# SABnzbd

## 1. Purpose and overview

SABnzbd manages Usenet downloads and reports completed jobs to supported media managers.

## 2. Homelab role

SABnzbd is listed as current. Provider configuration, categories, and paths are **NOT VERIFIED**.

## 3. Dependencies and integrations

Intended integrations include Prowlarr and Radarr/Sonarr/Lidarr where configured. Provider accounts and credentials are private and are not documented here.

## 4. Installation procedure

No actual Compose service exists in the checkout. Preserve configuration and queue state; use the [official SABnzbd documentation](https://sabnzbd.org/wiki/) and selected image documentation to install or restore.

## 5. Docker image and container configuration

Image/tag, service key, container name, process user, health check, and restart policy are **NOT DOCUMENTED**.

## 6. Environment variables

Actual variables and provider credentials are **NOT DOCUMENTED**. Do not commit provider server credentials or API keys.

## 7. Volume mappings

Reported downloads root is `/data/media/downloads`; temporary/incomplete and completed directories and container paths are **NOT VERIFIED**. Keep category destinations consistent with manager mounts.

## 8. Port mappings

Reported port: `8082`. Published protocol and mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** configure provider/server details privately, select temporary and completed directories inside the mapped storage, create categories for each intended media manager, and configure notification/API integration where used. Use only provider details for services you control or are authorized to access.

## 10. Verification

**VERIFICATION:** test provider connectivity, run a small authorized job, confirm it moves from temporary to completed storage, and test the relevant manager integration.

## 11. Maintenance and updates

Back up config and queue state before upgrades. Review SABnzbd and image release notes; verify provider authentication, categories, and completed-folder permissions afterward.

## 12. Backup and recovery

Back up configuration and any database/state documented by the installed version. Downloads are a separate retention decision. Do not restore an old queue over current completed data without review.

## 13. Common troubleshooting

- **Provider connection fails:** check DNS, server details, TLS/time, and credentials privately.
- **Job completes but manager cannot import:** compare completed category path and container mount.
- **Temporary folder fills disk:** inspect filesystem capacity and configured cleanup policy before removing files.
- **Manager test fails:** check service address, API credentials, and network reachability.

Official docs: [SABnzbd Wiki](https://sabnzbd.org/wiki/).
