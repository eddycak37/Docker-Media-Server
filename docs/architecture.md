# Homelab Architecture

## Evidence and limits

The checkout and public `Docker-Media-Server` repository contain only a short README. The public `Proxmox-VE` README records the T480's original 256 GB SSD. The supplied technical manual clarifies that the current drive is a 2 TB NVMe upgrade. It also records CT 101's root disk as 50 GB. These current values are based on the supplied manual, not a live `pct config` or hardware inspection. No live host, LXC configuration, media storage inventory, or Compose files were available for verification.

**NOT VERIFIED:** physical drive identity/capacity from the live host; Proxmox storage layout; CT 101 root disk against `pct config 101`; source and mount options/capacity for `/data/media`; LXC feature flags; live service state and published ports.

## Reported physical and virtual hosts

| Component | Reported configuration | Verification |
|---|---|---|
| Physical host | Lenovo ThinkPad T480; Intel Core i5-8350U; 16 GB DDR4-2400; Intel UHD Graphics 620; 2 TB NVMe (recorded upgrade from original 256 GB SSD); Proxmox VE | Supplied manual; verify physical device on host |
| Proxmox node | Hostname `daddyeddyhomelab`; LAN/Tailscale addresses intentionally hidden | Supplied manual; addresses omitted |
| AdGuard Home CT 100 | 2 CPUs; 1.75 GB RAM; 512 MB swap; 5.82 GB boot disk | Supplied manual; verify in Proxmox |
| Docker LXC 101 | Hostname `docker`; Debian GNU/Linux 13; 6 CPUs; 8 GB RAM; 512 MB swap; 50 GB root disk; LAN/Tailscale addresses intentionally hidden | Supplied manual; verify `pct config 101` |
| LinkStack CT 102 | Current; resources and address not recorded | Supplied manual |
| Compose CLI | Previously reported `v5.8.1` | Historical report; run `docker compose version` |

The Docker LXC root filesystem and `/data/media` are distinct storage concepts. The 50 GB root-disk size is recorded in the supplied manual but remains unverified against the live Proxmox configuration. The Proxmox media mount source and size are not recorded. Do not infer either from the 2 TB physical drive.

## Reported directories

```text
/opt/docker/
├── compose/
│   └── media/                 # Compose project files
└── config/                    # Persistent application configuration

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

These are user-supplied paths. Confirm they exist and identify the backing filesystems before reinstalling:

**DOCKER LXC**

```bash
findmnt /opt/docker /data/media
df -hT / /opt/docker /data/media
ls -lah /opt/docker /data/media
```

## Intended service flow

The diagram summarizes the intended relationships recorded for this homelab. Dashed connectors mean the current live integration has not been verified.

```mermaid
flowchart LR
  Seerr -.-> Radarr
  Seerr -.-> Sonarr
  Prowlarr -. indexers .-> Radarr
  Prowlarr -. indexers .-> Sonarr
  Prowlarr -. indexers .-> Lidarr
  FlareSolverr -. compatible requests .-> Prowlarr
  Radarr -.-> qBittorrent
  Radarr -.-> SABnzbd
  Sonarr -.-> qBittorrent
  Sonarr -.-> SABnzbd
  Lidarr -.-> qBittorrent
  Lidarr -.-> SABnzbd
  qBittorrent -.-> Downloads
  SABnzbd -.-> Downloads
  Downloads -.-> MovieLibrary
  Downloads -.-> TVLibrary
  Downloads -.-> MusicLibrary
  MovieLibrary -.-> Jellyfin
  TVLibrary -.-> Jellyfin
  MusicLibrary -.-> Jellyfin
  MusicLibrary -.-> Navidrome
  Radarr -. subtitles .-> Bazarr
  Sonarr -. subtitles .-> Bazarr
  Immich -.-> Photos
  Copyparty -.-> SharedFiles
```

## Existing repository evidence

- `eddycak37/Docker-Media-Server`: README only; no Compose or host configuration.
- `eddycak37/Proxmox-VE`: README and an image; README describes the T480 and a 256 GB SSD.
- `eddycak37/Homelab-Journey`: historical HP ProDesk setup and narrative about moving toward a ThinkPad-based homelab.

Treat these repositories as context, not as evidence for current Docker configuration.
