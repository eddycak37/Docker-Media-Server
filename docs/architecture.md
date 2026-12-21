# Homelab Architecture

## Physical host

The Docker and media environment runs on a Lenovo ThinkPad T480 with an Intel Core i5-8350U, 16 GB of DDR4 memory, Intel UHD Graphics 620, and a 2 TB NVMe drive. Proxmox VE provides the virtualization layer.

| System | Role |
|---|---|
| Proxmox VE | Hosts the Docker LXC and supporting containers |
| CT 100 — AdGuard Home | LAN DNS filtering and local DNS administration |
| CT 101 — `docker` | Docker Engine, Compose projects, application configuration, and media container networking |
| CT 102 — LinkStack | Separately hosted web service on internal HTTP port 80 |
| Tailscale | Private remote access to approved devices |

CT 101 is a Debian 13 container with 6 CPUs, 8 GB RAM, and 512 MB swap. Its 50 GB root disk stores the operating system and Docker host data. Shared media is stored separately under `/data/media`.

## Storage

| Path | Purpose |
|---|---|
| `/opt/docker/compose/media` | Docker Compose project files |
| `/opt/docker/config` | Application databases, settings, and persistent state |
| `/data/media/downloads` | Incomplete and completed downloads |
| `/data/media/library` | Organized movies, television, and music |
| `/data/media/Immich` | Immich-related media storage |
| `/data/media/Media/Photos` | Photo library storage |
| `/data/media/backups` | Recovery archives and export files |

The Docker LXC root filesystem and `/data/media` are separate filesystems. Monitor both with `df -hT` and identify mount points with `findmnt`.

## Directory layout

```text
/opt/docker/
├── compose/media/
└── config/
    ├── jellyfin/
    ├── radarr/
    ├── sonarr/
    └── <other applications>/

/data/media/
├── backups/
├── downloads/
│   ├── movies/
│   ├── tv/
│   └── music/
├── library/
│   ├── movies/
│   ├── tv/
│   └── music/
├── Immich/
└── Media/
    └── Photos/
```

## Service flow

Read the arrows as handoffs between applications: Seerr sends a request to a media manager, the manager coordinates indexers and downloads, and then the finished file is organized for playback. The applications coordinate over their Docker network, while the actual media lives on shared storage. Keeping those two paths straight helps when a request succeeds but an import or playback does not.

```mermaid
flowchart LR
  User[Visitor or client] --> Seerr
  Seerr --> Radarr
  Seerr --> Sonarr
  Prowlarr --> Radarr
  Prowlarr --> Sonarr
  Prowlarr --> Lidarr
  FlareSolverr --> Prowlarr
  Radarr --> qBittorrent
  Radarr --> SABnzbd
  Sonarr --> qBittorrent
  Sonarr --> SABnzbd
  Lidarr --> qBittorrent
  Lidarr --> SABnzbd
  qBittorrent --> Downloads
  SABnzbd --> Downloads
  Downloads --> Libraries
  Radarr --> Libraries
  Sonarr --> Libraries
  Lidarr --> Libraries
  Libraries --> Jellyfin
  Libraries --> Navidrome
  Radarr --> Bazarr
  Sonarr --> Bazarr
  Immich --> Photos
  Copyparty --> SharedFiles
```

Prowlarr supplies indexers to the media managers. Download clients place completed files in the shared download tree. Radarr, Sonarr, and Lidarr import or organize those files into their libraries. Jellyfin and Navidrome stream the resulting media. Seerr accepts requests and forwards them to the appropriate manager.

LinkStack is intentionally not shown as a Compose service in this flow. Its public route is separate: Tailscale Funnel on CT 101 forwards HTTPS traffic to the LinkStack service on CT 102. This repository documents the Docker-side connection without presenting LinkStack as part of the media stack.

## Network access

LAN and Tailscale addresses are intentionally absent from public documentation. Proxmox uses port 8006. Docker application ports are published by the running Compose project and are intended for private LAN or tailnet access.

The Docker LXC in CT 101 also provides the Tailscale Funnel connection for LinkStack. The public HTTPS endpoint [https://docker.tailecf1e4.ts.net/](https://docker.tailecf1e4.ts.net/) on port 443 is owner-confirmed as tested and working; it forwards to the separately hosted LinkStack service in CT 102 over HTTP port 80. LinkStack is not part of the Docker Compose project.

Use [Networking and Tailscale](networking-and-tailscale.md) for the endpoint inventory and access checks.

## Operational boundaries

- Compose project declarations and private `.env` files remain on the Docker host.
- Application configuration is preserved in `/opt/docker/config`.
- Media and photos remain in `/data/media`.
- Docker container recreation does not replace persistent bind-mounted or named-volume data.
- Database-native backups are required for database applications.
- Off-host or separate-storage copies protect against failure of the Docker LXC or NVMe.
