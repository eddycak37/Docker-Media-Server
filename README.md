# Docker Homelab

Welcome! This repository documents the Docker services in my Proxmox homelab and the steps I use to install, configure, maintain, and recover them.

The guides describe my recorded environment; they are not ready-to-run Compose files. Anything marked **NOT VERIFIED** should be checked against the live system before you rely on it.

## Contents

- [Homelab at a glance](#homelab-at-a-glance)
- [Services](#services)
- [Guides](#guides)
- [Architecture](#architecture)
- [Project status](#project-status)
- [Security and privacy](#security-and-privacy)
- [Credits](#credits)

## Homelab at a glance

| Component | Recorded setup |
|---|---|
| Hardware | Lenovo ThinkPad T480 · Intel Core i5-8350U · 16 GB RAM · Intel UHD Graphics 620 · 2 TB NVMe |
| Hypervisor | Proxmox VE |
| Docker host | Debian 13 in LXC 101 · 6 CPUs · 8 GB RAM · 512 MB swap |
| Docker storage | 50 GB LXC root disk; media is stored separately |
| Main directories | `/opt/docker/compose/media`, `/opt/docker/config`, `/data/media` |

These details come from my technical manual and have not been independently checked against the live host. See the [architecture guide](docs/architecture.md) for what is verified and what still needs confirmation.

## Services

| Area | Applications |
|---|---|
| Media | [Jellyfin](docs/applications/jellyfin.md) · [Seerr](docs/applications/seerr.md) |
| Media management | [Radarr](docs/applications/radarr.md) · [Sonarr](docs/applications/sonarr.md) · [Lidarr](docs/applications/lidarr.md) · [Bazarr](docs/applications/bazarr.md) · [Prowlarr](docs/applications/prowlarr.md) |
| Downloads | [qBittorrent](docs/applications/qbittorrent.md) · [SABnzbd](docs/applications/sabnzbd.md) |
| Music | [Navidrome](docs/applications/navidrome.md) · [MusicGrabber](docs/applications/musicgrabber.md) |
| Photos and files | [Immich](docs/applications/immich.md) · [Copyparty](docs/applications/copyparty.md) |
| Networking support | [FlareSolverr](docs/applications/flaresolverr.md) |

Each application guide summarizes its purpose, recorded setup, integrations, verification, maintenance, backup, and common troubleshooting. Unknown configuration values are called out instead of guessed.

## Guides

| Topic | Guide |
|---|---|
| System overview | [Architecture and service flow](docs/architecture.md) |
| Proxmox | [LXC configuration](docs/lxc-configuration.md) |
| Docker | [Engine and Compose installation](docs/docker-installation.md) · [Compose management](docs/compose-management.md) |
| Files and storage | [Storage and permissions](docs/storage-and-permissions.md) |
| Remote access | [Networking and Tailscale](docs/networking-and-tailscale.md) |
| Jellyfin GPU | [Intel Quick Sync](docs/hardware-acceleration.md) |
| Recovery | [Backups and recovery](docs/backup-and-recovery.md) |
| Upkeep | [Maintenance](docs/maintenance.md) · [Troubleshooting](docs/troubleshooting.md) |

## Architecture

See the [service-flow diagram](docs/architecture.md#intended-service-flow) for the intended relationships between request management, indexers, download clients, media libraries, streaming, photos, and file sharing. Connections are marked unverified unless confirmed in the live applications.

## Project status

**Current, according to my inventory:** Docker Engine and Compose, plus the applications listed above. Live installation status is not independently verified here.

**Historical or retired:** Nextcloud was replaced by Copyparty; Mealie was removed and may be redeployed later; TrueNAS belongs to an earlier homelab generation.

## Security and privacy

LAN and Tailscale IP addresses are intentionally omitted, and MagicDNS is not configured. Do not commit credentials, private keys, real `.env` files, databases, or backups. The included [.gitignore](.gitignore) helps exclude sensitive/runtime files, but check changes before publishing.

## Credits

I independently installed and configured Proxmox VE, AdGuard Home, and LinkStack. Docker Engine, Docker Compose, the Docker LXC, and additional application configurations were developed with assistance from ChatGPT. I maintain and operate the infrastructure.
