# Prowlarr

Prowlarr manages indexers and synchronizes supported definitions to Radarr, Sonarr, and Lidarr.

## Configuration

| Item | Value |
|---|---|
| Port | 9696 |
| Persistent state | `/opt/docker/config/prowlarr` |
| Media applications | Radarr, Sonarr, Lidarr |
| Challenge helper | FlareSolverr, when required by a compatible indexer |

Configure indexers privately, use API credentials when required, and add each media application by its Docker network address or private service address.

## Indexer workflow

Prowlarr tests indexers and sends synchronized definitions to the connected managers. Configure FlareSolverr only for a compatible indexer that requires challenge handling.

## Verify

Run an indexer test, test each Radarr/Sonarr/Lidarr application connection, and review sync status. Confirm that each target receives only the intended indexers.

## Backup

Back up `/opt/docker/config/prowlarr` before upgrades. Restore Prowlarr state first, then re-test application connections and synchronization.

## Troubleshooting

- **Indexer test fails:** inspect provider URL, credentials, DNS, and Prowlarr logs.
- **Application sync fails:** test the target API URL and private API key.
- **Challenge remains unresolved:** confirm that the indexer supports FlareSolverr and that Prowlarr can reach it.
