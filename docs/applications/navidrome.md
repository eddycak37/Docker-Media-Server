# Navidrome

## 1. Purpose and overview

Navidrome is a self-hosted music streaming server compatible with clients that implement supported Subsonic APIs.

## 2. Homelab role

Navidrome is listed as current and is intended to serve the music library. Its live status and library path are **NOT VERIFIED**.

## 3. Dependencies and integrations

It reads the organized music library and can be accessed by compatible clients such as Amperfy. MusicGrabber may use Navidrome library information if that integration is configured; active linkage is **NOT DOCUMENTED**.

## 4. Installation procedure

No actual Compose file is included. Back up the library/config and follow [Navidrome's official getting-started documentation](https://www.navidrome.org/docs/installation/). Restore only verified persistent paths.

## 5. Docker image and container configuration

Exact image/tag, container name, service key, process user, health check, and restart policy are **NOT DOCUMENTED**. Use the current upstream container documentation.

## 6. Environment variables

Actual variables and user settings are **NOT DOCUMENTED**. Store administrator credentials privately and avoid exposing them in command output.

## 7. Volume mappings

Reported music host path is `/data/media/library/music`. Navidrome's container path, config/database mount, and read-only status are **NOT VERIFIED**. The media library is normally read-only for a streaming service unless a chosen feature requires writes; confirm the selected deployment documentation.

## 8. Port mappings

Reported port: `4533`. Published mapping is **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** create private user accounts, point the scanner at the mounted music directory, select scan behavior, and use the generated/selected account in Amperfy or another compatible client. Do not enable public access without an explicit secure access design.

## 10. Verification

**VERIFICATION:** confirm the library scan completes, sign in from an authorized client, play a known track, and check logs for read/metadata errors.

## 11. Maintenance and updates

Back up Navidrome config/database and review release notes before updates. Re-scan only as needed and verify user access and playback after recreation.

## 12. Backup and recovery

Back up Navidrome state and music files separately. The music copy alone may not preserve user accounts, playlists, or play history.

## 13. Common troubleshooting

- **Library is empty:** verify the bind mount, container path, read permissions, and scanner status.
- **Client cannot connect:** confirm service address, reported port mapping, and private network reachability.
- **Track missing/art incorrect:** inspect tags and scan logs before changing the source files.
- **User cannot sign in:** review account settings privately; do not reset or expose credentials in logs.

Official docs: [Navidrome](https://www.navidrome.org/docs/).
