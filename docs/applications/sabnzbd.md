# SABnzbd

SABnzbd manages Usenet downloads and sends completed content to Radarr, Sonarr, or Lidarr.

## Configuration

| Item | Value |
|---|---|
| Port | 8082 |
| Download root | `/data/media/downloads` |
| Persistent state | `/opt/docker/config/sabnzbd` |

Configure Usenet servers privately, set completed and incomplete directories, and create categories for each media manager. Protect the SABnzbd API key and server credentials.

## Integration

Prowlarr supplies indexers where configured, SABnzbd receives jobs, and Radarr, Sonarr, or Lidarr imports completed files. The category destination must match the container-visible download path used by the manager.

## Verify

Test provider connectivity, submit a small authorized job, confirm it moves into completed storage, and test the relevant media-manager connection.

## Backup

Back up `/opt/docker/config/sabnzbd` and any queue or database state supported by the installed version. Preserve downloads only according to their rebuild or retention value.

## Troubleshooting

- **Provider fails:** check server address, port, TLS, credentials, and DNS.
- **Job cannot import:** compare completed category paths.
- **Disk fills:** inspect temporary storage, downloads, and cleanup settings.
- **API test fails:** verify the private API key and Docker network address.
