# Jellyfin

## 1. Purpose and overview

Jellyfin provides self-hosted media streaming. This homelab uses it for the reported movie, TV, and music libraries.

## 2. Homelab role

The active configuration was reportedly rebuilt after a database incident on 2026-12-20. Its current library paths and service status are **NOT VERIFIED**. See [the recovery record](../backup-and-recovery.md#jellyfin-recovery-incident-2026-12-20).

## 3. Dependencies and integrations

Jellyfin reads organized media libraries and may use Intel Quick Sync for supported transcoding. Direct integrations with download managers are not documented. No external reverse proxy is assumed.

## 4. Installation procedure

No Compose service definition is available here. For a reinstall, preserve the current config and any prior recovery copies, mount the media storage, then follow the [official Jellyfin installation documentation](https://jellyfin.org/docs/general/installation/). Restore application state only from a verified backup. Validate the Compose project before starting it; do not replace the service with a guessed definition.

## 5. Docker image and container configuration

The supplied technical manual records `lscr.io/linuxserver/jellyfin:latest`, container name `jellyfin`, and restart policy `unless-stopped`. The recorded service configuration, including devices, groups, ports, and mounts, is in [hardware acceleration](../hardware-acceleration.md#reported-compose-device-mapping). The tag is mutable; pin or record the resolved image digest for reproducible recovery. No health check was recorded. See [LinuxServer's image documentation](https://docs.linuxserver.io/images/docker-jellyfin/).

## 6. Environment variables

The manual records `PUID=${PUID}`, `PGID=${PGID}`, and `TZ=${TZ}`, with non-secret `.env` values `PUID=1000`, `PGID=1000`, and `TZ=America/Montreal`. Confirm these against the live deployment. Do not publish secret-bearing `.env` values or rendered Compose output. See the [recorded service snippet](../hardware-acceleration.md#reported-compose-device-mapping).

## 7. Volume mappings

The supplied manual records the following mounts: `/opt/docker/config/jellyfin:/config`, `/data/media:/data:ro`, and `/opt/docker/config/jellyfin/custom-cont-init.d:/custom-cont-init.d:ro`. Jellyfin sees the library at `/data/library/movies`, `/data/library/tv`, and `/data/library/music`. This makes the media library read-only to Jellyfin while its config is writable. Verify these against the live Compose project before restoring or updating.

## 8. Port mappings

The manual records `8096:8096` and `7359:7359/udp` mappings. Confirm the live project and firewall before access; see the [networking port reference](../networking-and-tailscale.md#port-reference).

## 9. Initial application configuration

**APPLICATION WEB UI:** create the administrator account privately, add the actual mounted library paths, select library types, and choose metadata/language preferences. In transcoding settings, select only a mode and codecs supported by the UHD 620 and installed driver; see [hardware acceleration](../hardware-acceleration.md). Do not enable AV1 hardware acceleration.

## 10. Verification

**VERIFICATION:** check the UI, library scan, playback, and logs. The supplied manual reports VAAPI decoding, QSV processing/scaling/overlay, and H.264 `h264_qsv` encoding. Re-test on the current deployment: force a video transcode and confirm the dashboard and FFmpeg log show hardware use; direct play/remux does not test the encoder. See [hardware acceleration](../hardware-acceleration.md).

## 11. Maintenance and updates

Back up config/database first, review Jellyfin and LinuxServer release notes, update only the verified service, then verify libraries and playback. Use the shared [Compose update process](../compose-management.md).

## 12. Backup and recovery

The supplied manual records the active config as `/opt/docker/config/jellyfin` (owner `media:media`, mode `775`), the preserved corrupt config as `/opt/docker/config/jellyfin-corrupt-20261220` (about 1.5 GB), and the original archive as `/root/jellyfin-config-backup-2026-12-20-1352.tar.gz` (about 1.2 GB). These sizes and metadata have not been independently checked. The incident involved SQLite reporting `database disk image is malformed`; the affected DB filename and root cause were not recorded. Keep the preserved directory and original archive until a new independent backup has been restore-tested. See the [recovery procedure](../backup-and-recovery.md#jellyfin-recovery-incident-2026-12-20).

## 13. Common troubleshooting

- **Library empty:** verify storage mount and the container-visible path, then check read permissions.
- **Playback failure:** inspect server logs, client codec support, and whether playback is direct or transcoded.
- **QSV/VAAPI denied:** follow the three-layer device/group checks in [hardware acceleration](../hardware-acceleration.md).
- **Database errors:** preserve the complete current config before recovery; follow the incident guidance above, not a destructive reset.

Official docs: [Jellyfin](https://jellyfin.org/docs/) · [LinuxServer image](https://docs.linuxserver.io/images/docker-jellyfin/).
