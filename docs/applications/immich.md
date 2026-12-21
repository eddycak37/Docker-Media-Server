# Immich

## 1. Purpose and overview

Immich manages and serves personal photo and video libraries, uploads, and background processing.

## 2. Homelab role

Immich is listed as current. Its active upload path, external libraries, storage mount, and database health are **NOT VERIFIED**.

## 3. Dependencies and integrations

The deployment uses a PostgreSQL database according to the supplied requirements. The actual database service/version, cache/worker services, and dependency graph are **NOT DOCUMENTED**. Follow the version-matched official stack.

## 4. Installation procedure

No Immich Compose file is available. Use the current [official Immich installation guide](https://immich.app/docs/install/requirements/) and its versioned Compose file only after reviewing paths and environment values. Back up uploads and database before upgrades; follow [Immich backup guidance](https://immich.app/docs/administration/backup-and-restore/).

## 5. Docker image and container configuration

Image tags, service names, DB image/version, health checks, and restart policies are **NOT DOCUMENTED**. Do not combine arbitrary Immich and PostgreSQL versions. Use the official release-specific deployment instructions.

## 6. Environment variables

Actual Immich and database variables/credentials are **NOT DOCUMENTED**. Keep the `.env` file private; never paste credentials into Git or support logs.

## 7. Volume mappings

`/data/media/Immich` and `/data/media/Media/Photos` are reported photo-related paths, but their roles and container mappings are **NOT VERIFIED**. Immich upload storage, PostgreSQL data, and external-library sources are distinct concerns. Confirm the actual mapping before scanning, moving, or restoring files.

## 8. Port mappings

Reported port: `2283`. Published protocol and mapping are **NOT VERIFIED**.

## 9. Initial application configuration

**APPLICATION WEB UI:** create accounts and configure upload storage, library/external-library paths, and background jobs using the version's official docs. If adding an external library, verify it is mounted read-only unless a documented operation requires writes. Ensure scheduled scans do not create duplicate imports.

## 10. Verification

**VERIFICATION:** complete a small test upload, confirm thumbnails/background jobs finish, run an external-library scan only after confirming mount paths, and verify PostgreSQL health. Test a database-and-file restore rather than relying on a successful container start.

## 11. Maintenance and updates

Immich upgrades may require ordered migrations and compatible database versions. Back up database and uploaded data, read release-specific notes, update the official stack coherently, and verify jobs and library access.

## 12. Backup and recovery

Back up PostgreSQL with a database-native method and back up uploads/external source data separately. Preserve database and file backups from the same recovery point. A file copy without the database, or vice versa, is incomplete. Current official Immich documentation describes database dumps under `UPLOAD_LOCATION/backups`; these dumps contain metadata, not photo/video files, so they must be paired with the corresponding upload data. Schedule and retention settings vary by Immich version/configuration; confirm them in the [official backup and restore guide](https://immich.app/docs/administration/backup-and-restore/).

## 13. Common troubleshooting

- **Upload fails:** check actual upload path, disk capacity, and container write access.
- **External library empty:** verify read-only mount path and trigger a scan after confirmation.
- **Background jobs stuck:** inspect worker/app logs and database health.
- **Database fails to start:** preserve database files, inspect version compatibility and logs, and restore only from a verified native backup.
- **Photos missing after recovery:** confirm both database and original file paths correspond to the same backup point.

Official docs: [Immich](https://immich.app/docs/).
