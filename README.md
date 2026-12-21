# Docker Media Server

This repository documents the Docker-based media and file services running in my Proxmox homelab. It is written for a visitor who wants to understand the environment, operate its services safely, and recover them after a failure.

The Docker host is a Debian 13 LXC inside Proxmox. Application configuration is kept outside this repository in `/opt/docker/config`, Compose definitions are kept in `/opt/docker/compose/media`, and shared media and photo storage are kept under `/data/media`.

## Start here

| I want to... | Read |
|---|---|
| Understand the hardware, network, storage, and service relationships | [Architecture](docs/architecture.md) |
| Open or update the running containers | [Compose management](docs/compose-management.md) |
| Reinstall Docker Engine and Compose | [Docker installation](docs/docker-installation.md) |
| Configure or repair the Docker LXC | [LXC configuration](docs/lxc-configuration.md) |
| Diagnose ownership or mount problems | [Storage and permissions](docs/storage-and-permissions.md) |
| Check ports and private remote access | [Networking and Tailscale](docs/networking-and-tailscale.md) |
| Configure Jellyfin GPU transcoding | [Hardware acceleration](docs/hardware-acceleration.md) |
| Perform routine maintenance | [Maintenance](docs/maintenance.md) |
| Diagnose an outage or failed container | [Troubleshooting](docs/troubleshooting.md) |
| Create and restore backups | [Backup and recovery](docs/backup-and-recovery.md) |

## How to read this repository

Start with the architecture to see where services and data live, then use a service page to understand its role and connections. The operating guides explain what to check before making a change. Commands identify whether they run on Proxmox or inside the Docker LXC; values in angle brackets are placeholders, not literal settings.

This repository is a guide, not a copy of the live deployment. The Compose files, `.env`, credentials, and exact private addresses stay on the host. Check the private deployment before running an example, especially when it concerns paths, ports, or recovery.

## Running services

### Media playback

- [Jellyfin](docs/applications/jellyfin.md) — movies, television, and music streaming
- [Navidrome](docs/applications/navidrome.md) — self-hosted music streaming

### Requests and media management

- [Seerr](docs/applications/seerr.md) — user media requests
- [Radarr](docs/applications/radarr.md) — movies
- [Sonarr](docs/applications/sonarr.md) — television
- [Lidarr](docs/applications/lidarr.md) — music
- [Bazarr](docs/applications/bazarr.md) — subtitles

### Indexers and downloads

- [Prowlarr](docs/applications/prowlarr.md) — indexer configuration and synchronization
- [qBittorrent](docs/applications/qbittorrent.md) — BitTorrent downloads
- [SABnzbd](docs/applications/sabnzbd.md) — Usenet downloads
- [FlareSolverr](docs/applications/flaresolverr.md) — challenge handling for compatible indexers

### Photos and files

- [Immich](docs/applications/immich.md) — photo and video library
- [Copyparty](docs/applications/copyparty.md) — shared file access
- [MusicGrabber](docs/applications/musicgrabber.md) — authorized music acquisition

## Homelab layout

| Component | Configuration |
|---|---|
| Physical host | Lenovo ThinkPad T480 |
| CPU | Intel Core i5-8350U |
| Memory | 16 GB DDR4 |
| Graphics | Intel UHD Graphics 620 |
| Primary storage | 2 TB NVMe |
| Hypervisor | Proxmox VE |
| AdGuard Home | CT 100 |
| Docker host | Debian 13 LXC 101 |
| Docker LXC allocation | 6 CPUs, 8 GB RAM, 512 MB swap |
| Docker root disk | 50 GB |
| Shared media storage | `/data/media` |
| Application state | `/opt/docker/config` |
| Compose project | `/opt/docker/compose/media` |

The Docker LXC and shared media storage are separate resources. Never assume that available space on `/data/media` is also available on the 50 GB LXC root disk.

## Lessons from running this homelab

I keep Compose definitions, application state, and media in separate locations. That makes it easier to understand which files a container uses, but it also means a backup of the LXC alone does not necessarily protect the media library. Check both the LXC root disk and `/data/media`, and keep recovery copies outside the same failure point.

I also had to rebuild Jellyfin after its SQLite database reported corruption on 2026-12-20. I preserved the damaged configuration and the original archive rather than treating either as a known-good restore. The [recovery notes](docs/backup-and-recovery.md#jellyfin-recovery-record-2026-12-20) explain what was kept and why restore testing matters.

LinkStack is a separate service, not part of this Compose stack. The Docker LXC provides its Tailscale Funnel connection to LinkStack in CT 102; the [architecture guide](docs/architecture.md#network-access) describes that boundary and the public endpoint.

## How the data is organized

```text
/opt/docker/
├── compose/media/       # Compose project and private environment files
└── config/              # Persistent application state

/data/media/
├── backups/             # Protected recovery copies
├── downloads/
│   ├── movies/
│   ├── tv/
│   └── music/
├── library/
│   ├── movies/
│   ├── tv/
│   └── music/
├── Immich/
└── Media/Photos/
```

## Operating principles

1. Start from a private inventory of IP addresses, credentials, and storage IDs.
2. Back up application state before upgrades or database changes.
3. Keep service data on persistent bind mounts or named volumes.
4. Use consistent container-visible paths for download clients and media managers.
5. Publish only the ports that need to be reachable.
6. Protect Tailscale and LAN access with authorization and firewall rules.
7. Test restores; an archive that has never been restored is not a recovery plan.

## Security

Private LAN addresses, client-device IP addresses, Tailscale ACL details, API keys, provider credentials, database passwords, authentication secrets, and private keys are intentionally excluded from this public repository. The shared Docker-host Tailscale address is a specific exception: it appears only in the Jellyfin and Navidrome client endpoints requested by the owner.

Do not commit real `.env` files, secrets, databases, media, logs, or backups. Keep private deployment values in the Docker host and back them up in an encrypted, access-controlled location.

## Separate and historical systems

- **Nextcloud** was replaced by Copyparty.
- **Mealie** is now installed and documented in its [dedicated repository](https://github.com/eddycak37/Mealie); its configuration is maintained there rather than duplicated here.
- **TrueNAS** is retained as historical homelab context only.
