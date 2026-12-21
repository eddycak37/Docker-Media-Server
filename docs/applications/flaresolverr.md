# FlareSolverr

## 1. Purpose and overview

FlareSolverr is a helper service that can solve certain browser challenges for compatible indexer workflows. It is not a general-purpose web proxy and does not work with every site.

## 2. Homelab role

FlareSolverr is listed as current. Its actual use and connection status are **NOT VERIFIED**.

## 3. Dependencies and integrations

The intended integration is Prowlarr for compatible indexers. Configure only when the indexer and Prowlarr version support it.

## 4. Installation procedure

No Compose definition is present. Follow the [official FlareSolverr project documentation](https://github.com/FlareSolverr/FlareSolverr) for the selected release and review its operational/security limitations.

## 5. Docker image and container configuration

Image/tag, service key, runtime options, health check, and restart policy are **NOT DOCUMENTED**. Use an official/trusted release and keep it on an internal network with only necessary connectivity.

## 6. Environment variables

Actual environment values are **NOT DOCUMENTED**. Do not add undocumented settings from unrelated guides.

## 7. Volume mappings

Persistent volume requirements are **NOT DOCUMENTED**. Do not add writable media mounts unless upstream documentation and a verified requirement call for them.

## 8. Port mappings

Reported port: `8191`. Published mapping is **NOT VERIFIED**. Keep the service internal unless a specific authorized client needs access.

## 9. Initial application configuration

**APPLICATION WEB UI:** FlareSolverr may expose an API rather than a user-facing configuration UI. Configure its actual service URL in Prowlarr only for a compatible indexer, using the deployed network/service name and port.

## 10. Verification

**VERIFICATION:** check the service logs and its documented health/API response, then test the compatible indexer through Prowlarr. A running FlareSolverr container does not establish that an indexer works.

## 11. Maintenance and updates

Review upstream compatibility notes and update alongside any dependent Prowlarr/indexer changes. Verify the supported workflow after an update; do not use untrusted images.

## 12. Backup and recovery

Persistent state/backup needs are **NOT DOCUMENTED** for the deployed version. Back up its configuration only if one is actually persisted, and retain Prowlarr's integration settings separately.

## 13. Common troubleshooting

- **Prowlarr cannot connect:** check service DNS/network, reported port mapping, and logs.
- **Challenge still fails:** confirm the indexer is compatible and supported; FlareSolverr cannot solve every challenge.
- **Service unavailable after update:** compare compatible release versions and roll back only using a known-good image/config.
- **Unexpected exposure:** remove unnecessary published access and keep it internal.

Official project: [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr).
