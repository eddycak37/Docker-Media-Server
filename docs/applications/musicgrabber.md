# MusicGrabber

## 1. Purpose and overview

MusicGrabber is described upstream as a self-hosted music acquisition service for searching and downloading tracks. It is not a music streaming server or a replacement for Lidarr/Navidrome.

## 2. Homelab role

MusicGrabber is listed as current in the supplied inventory. Its installed version, selected upstream/fork, config, and live status are **NOT VERIFIED**. The supplied port is 38274.

## 3. Dependencies and integrations

The intended workflow is music acquisition into the organized music area, with playback by Navidrome and/or management by Lidarr if configured. Whether either integration is active is **NOT DOCUMENTED**. The exact upstream project is not known from the local deployment files; [dbv111m/musicgrabber](https://github.com/dbv111m/musicgrabber) is a possible upstream reference, not proof this is the deployed build.

## 4. Installation procedure

No Compose file or app-specific config was found. Before reinstalling, identify the installed project/version from the running container image and preserved config. Follow that version's upstream deployment and upgrade instructions; do not assume a fork is interchangeable.

## 5. Docker image and container configuration

Image, version/tag, service key, runtime user, database engine, health check, and restart policy are **NOT DOCUMENTED**. Validate the trusted upstream and image publisher before deploying.

## 6. Environment variables

Actual variables and secrets are **NOT DOCUMENTED**. Do not invent variable names or use values from a different fork/version.

## 7. Volume mappings

The music output location and database/config mount are **NOT VERIFIED**. Confirm whether the app stores its database separately from downloaded audio, and preserve both. Do not write into the library until its output and import behavior are understood.

## 8. Port mappings

Reported port: `38274`. Protocol and published host/container mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** configure storage/output, user access, and any supported library integration based on the installed version's documentation. Review the legal rights and terms for every acquisition source; only access and retain material you are authorized to obtain.

## 10. Verification

**VERIFICATION:** confirm the UI responds on the configured endpoint, a test operation writes to the intended path, the database persists after container recreation, and Navidrome/Lidarr can see files only if an integration is intentionally configured.

## 11. Maintenance and updates

Identify the upstream and version before updating. Back up the app database and audio output, read migration notes, and verify the database and library after upgrade.

## 12. Backup and recovery

Back up database/configuration independently from music output. Use the selected project's supported database dump/restore process; the database engine and exact command are **NOT DOCUMENTED**.

## 13. Common troubleshooting

- **UI unavailable:** verify actual mapping, service logs, and container state.
- **Downloads fail:** check app logs, storage write access, source availability, and authorized access.
- **Data disappears after recreation:** confirm persistent database and output mounts.
- **Navidrome does not show new files:** verify the actual shared library path and scanner settings.

Upstream reference: [dbv111m/musicgrabber](https://github.com/dbv111m/musicgrabber). Verify that this is the project and version used before applying its instructions.
