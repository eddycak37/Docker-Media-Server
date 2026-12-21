# Seerr

Seerr provides a request interface for movies and television.

## Configuration

| Item | Value |
|---|---|
| Port | 5055 |
| Persistent state | `/opt/docker/config/seerr` |
| Movie manager | Radarr |
| TV manager | Sonarr |

Configure private authentication, then connect Radarr and Sonarr using their Docker network addresses or private service addresses and API keys.

## Request workflow

A Seerr user submits a request. Seerr validates the target manager and sends the request to Radarr for movies or Sonarr for television. The manager uses Prowlarr and its download client to acquire the content.

## Verify

Test both Radarr and Sonarr connections in Seerr. Submit a harmless test request and confirm it appears in the target manager's queue or history.

## Backup

Back up `/opt/docker/config/seerr` before upgrades or database changes. Restoring Seerr does not restore Radarr or Sonarr state.

## Troubleshooting

- **Manager connection fails:** test service address, port, API key, and Docker network.
- **Request not processed:** inspect Seerr logs and the target manager queue.
- **Login configuration lost:** confirm the persistent config mount exists.
