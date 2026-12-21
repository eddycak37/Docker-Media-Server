# Copyparty

## 1. Purpose and overview

Copyparty provides file access and sharing over its supported interfaces.

## 2. Homelab role

Copyparty is listed as current and is reported to replace retired Nextcloud. Its active shares, users, and protocols are **NOT VERIFIED**.

## 3. Dependencies and integrations

Copyparty depends on mounted host storage and its own user/permission configuration. SMB, LAN access, and Tailscale use are conditional; no Samba service or network export is assumed.

## 4. Installation procedure

No actual Compose file or Copyparty config was found. Preserve user/share settings and data; follow [upstream Copyparty documentation](https://github.com/9001/copyparty) for the exact chosen version and supported deployment method.

## 5. Docker image and container configuration

Image/tag, service key, command-line flags/config file, user, restart policy, and health check are **NOT DOCUMENTED**. Avoid copying a full example until intended shares and authentication are confirmed.

## 6. Environment variables

Actual variables and credentials are **NOT DOCUMENTED**. Do not store user passwords or access tokens in this repository.

## 7. Volume mappings

The service is intended for file management/sharing, but actual host roots and read/write policies are **NOT VERIFIED**. Map only required directories and prefer read-only access for shares that should not allow modification.

## 8. Port mappings

Reported port: `8085`. Published mapping is **NOT VERIFIED**. No SMB port is documented; do not infer one.

## 9. Initial application configuration

**APPLICATION WEB UI:** define explicit shares, user access, and read/write policies using the selected Copyparty version's documented configuration. If SMB/network access is required, verify that it is actually configured and which component serves it before documenting or exposing it. Use Tailscale only for authorized private access.

## 10. Verification

**VERIFICATION:** test each intended share with a non-admin account, check read/write behavior, confirm file ownership on the host, and test remote access only from an authorized tailnet device.

## 11. Maintenance and updates

Back up Copyparty configuration and any app database/state; data itself is managed separately. Review upstream changes to flags/config format, then verify users and share permissions after update.

## 12. Backup and recovery

Back up configuration and shared files separately. Restore the config first with restrictive permissions, validate users/paths, then expose the shares. Do not replace the shared data tree during app recovery.

## 13. Common troubleshooting

- **Share missing:** check the actual bind mount and configured share root.
- **Access denied:** review Copyparty user policy and host filesystem permissions.
- **Unexpected write access:** disable write access at the app/config layer and verify host permissions.
- **Remote access unavailable:** check Tailscale and actual published port; do not expose the service publicly to bypass a tailnet problem.

Official project: [Copyparty on GitHub](https://github.com/9001/copyparty).
