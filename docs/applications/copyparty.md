# Copyparty

Copyparty provides private file sharing and management. It replaced Nextcloud in this homelab.

## Configuration

| Item | Value |
|---|---|
| Port | 8085 |
| Persistent state | `/opt/docker/config/copyparty` |
| Shared storage | Explicitly mapped host directories |

Define users and shares with explicit read and write permissions. Map only directories that each share needs.

## Access

LAN and Tailscale access are configured according to the private network inventory. SMB or other protocols are enabled only when the running Copyparty deployment requires and supports them.

## Verify

Test an upload and download with an ordinary account, confirm host ownership and free space, and verify LAN or tailnet access from an authorized client.

## Backup

Back up Copyparty configuration and shared files separately. Restore configuration with restrictive permissions before exposing shares.

## Troubleshooting

- **Share missing:** verify the bind mount and share root.
- **Access denied:** compare app policy with host UID/GID and mode.
- **Unexpected write access:** remove the write policy and verify host permissions.
- **Remote access unavailable:** check Tailscale and port 8085.
