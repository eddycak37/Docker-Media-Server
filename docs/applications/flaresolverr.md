# FlareSolverr

FlareSolverr provides challenge-solving support for compatible Prowlarr indexers.

## Configuration

| Item | Value |
|---|---|
| Port | 8191 |
| Persistent state | Internal service configuration |
| Consumer | Prowlarr |

Keep FlareSolverr on the private Docker network. Configure it in Prowlarr only for an indexer that supports the helper.

## Verify

Check the service health or API response, then run an indexer test in Prowlarr. A running container does not prove that a specific indexer challenge is supported.

## Backup

Back up Prowlarr and any FlareSolverr configuration persisted by the installed version. Retain the Prowlarr integration settings separately.

## Troubleshooting

- **Prowlarr cannot connect:** verify Docker service name, port 8191, and logs.
- **Challenge fails:** confirm provider compatibility and supported challenge type.
- **Unexpected exposure:** remove public host mappings and keep the service internal.
