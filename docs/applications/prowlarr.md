# Prowlarr

## 1. Purpose and overview

Prowlarr centralizes indexer configuration and can synchronize supported indexers to connected media managers.

## 2. Homelab role

Prowlarr is listed as current. Configured indexers and synchronization state are **NOT VERIFIED**.

## 3. Dependencies and integrations

Intended app connections are Radarr, Sonarr, and Lidarr. FlareSolverr may be used for compatible indexer requests. These connections are not asserted as active.

## 4. Installation procedure

No Compose service file is available. Back up Prowlarr config and follow [official Prowlarr installation documentation](https://wiki.servarr.com/prowlarr/installation) for deployment/restore.

## 5. Docker image and container configuration

Image/tag, service name/key, network, restart policy, and health check are **NOT DOCUMENTED**. Follow the selected image documentation and keep the service on a network that can reach only its required peers.

## 6. Environment variables

Actual environment configuration is **NOT DOCUMENTED**. API keys and indexer credentials must remain private.

## 7. Volume mappings

Persistent Prowlarr configuration path and container mount are **NOT VERIFIED**. Indexer data generally belongs in Prowlarr's app state; do not bind media directories writable without a need.

## 8. Port mappings

Reported port: `9696`. Published mapping is **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** add supported indexers, enter credentials privately when required, configure FlareSolverr only for compatible indexers, add the actual Radarr/Sonarr/Lidarr applications, and test each. Choose sync behavior intentionally to avoid unexpectedly overwriting indexer settings in the target apps.

## 10. Verification

**VERIFICATION:** run indexer tests, confirm app connection tests, and check synchronization status/logs. Confirm target apps receive only the expected indexer definitions.

## 11. Maintenance and updates

Back up Prowlarr config before upgrades. Review Servarr release notes; after update, re-test indexers, application connections, and sync.

## 12. Backup and recovery

Back up Prowlarr's config/database and protect any stored indexer credentials. Restore only Prowlarr state; re-test integrations without overwriting target app configurations.

## 13. Common troubleshooting

- **Indexer test fails:** inspect provider status, URL, credentials, DNS, and logs.
- **Application sync fails:** validate target URL/API key and network reachability.
- **FlareSolverr unavailable:** confirm compatible indexer selection, service reachability, and logs; it does not support every indexer.

Official docs: [Prowlarr](https://wiki.servarr.com/prowlarr).
