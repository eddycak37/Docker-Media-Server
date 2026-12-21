# Immich

Immich provides private photo and video upload, organization, search, and backup workflows.

## Configuration

| Item | Value |
|---|---|
| Port | 2283 |
| Upload storage | `/data/media/Immich` or the configured Immich upload location |
| Photo storage | `/data/media/Media/Photos` |
| Persistent state | `/opt/docker/config/immich` |
| Database | PostgreSQL |

Use a release-matched Immich Compose stack and PostgreSQL version. Keep database credentials and `.env` values private.

## Storage

Immich data has multiple layers:

- PostgreSQL contains metadata and application records.
- Upload storage contains original and derived assets.
- External library storage contains source files that Immich indexes.

Back up the PostgreSQL database and file storage together. A file copy alone or a database dump alone cannot restore the complete library.

## Verify

Upload a test image or video, wait for thumbnails and metadata processing, and confirm the asset appears in the Web or mobile interface. Test an external-library scan only after confirming its mount and account permissions.

## Backup

Create a PostgreSQL-native dump and back up upload storage. Preserve both exports from the same recovery point. Keep a separate copy outside the Docker LXC and primary NVMe. Restore and verify the database and file paths as a pair.

## Troubleshooting

- **Upload fails:** inspect upload mount, free space, and container write permission.
- **External library empty:** verify mount path and library scan settings.
- **Jobs remain pending:** inspect worker logs and PostgreSQL health.
- **Database unavailable:** preserve PostgreSQL files and compare the configured database version before restoring.
