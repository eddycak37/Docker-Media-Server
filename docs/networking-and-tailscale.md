# Networking and Tailscale

The homelab uses private LAN access and Tailscale for authorized remote access. Public IP addresses, private Tailscale addresses, ACL details, authentication keys, and private DNS names are kept outside this repository.

## Hosts

| Host | Private access |
|---|---|
| Proxmox | LAN address and port 8006 |
| AdGuard Home — CT 100 | LAN DNS and administrative interface |
| Docker LXC — CT 101 | Private Docker service ports and Tailscale Funnel |
| LinkStack — CT 102 | Internal HTTP service on port 80 |
| Tailscale device | Private tailnet address |

No MagicDNS name is configured. Add private endpoints to an authorized local inventory rather than publishing them in Git.

## Service ports

| Application | Port |
|---|---|
| Jellyfin | 8096 TCP |
| Jellyfin discovery | 7359 UDP |
| Immich | 2283 |
| Copyparty | 8085 |
| Seerr | 5055 |
| Radarr | 7878 |
| Sonarr | 8989 |
| Prowlarr | 9696 |
| Lidarr | 8686 |
| Bazarr | 6767 |
| qBittorrent Web UI | 8081 |
| qBittorrent transfers | 6881 TCP/UDP |
| SABnzbd | 8082 |
| Navidrome | 4533 |
| MusicGrabber | 38274 |
| FlareSolverr | 8191 |

Use the private Docker LXC address with the application port:

```text
http://<docker-lxc-lan-address>:8096
http://<docker-lxc-tailscale-address>:8096
```

Only publish the host port if the service is intentionally reachable. Keep database ports, Prowlarr, FlareSolverr, and download-client administration endpoints on private networks.

## Docker networking

Inspect published ports from the Docker host:

```bash
docker compose ps
docker ps --format 'table {{.Names}}\t{{.Ports}}\t{{.Status}}'
ss -lntup
```

Containers on the same Compose network can reach each other using the Compose service name and the container's internal port. An application should not use a host LAN address or published host port when it can use a private Docker network name.

## Tailscale checks

Run checks on the device where Tailscale is installed:

```bash
tailscale status
tailscale ip -4
```

Test private access from an authorized tailnet device, not from a public network. Tailscale ACLs, DNS settings, and authorized devices control whether remote clients can reach the Docker LXC.

## Public Funnel endpoint

The Docker LXC (CT 101) provides the Tailscale Funnel connection for LinkStack. Funnel listens on HTTPS port 443 and forwards incoming requests to the LinkStack service hosted separately in CT 102 over HTTP port 80:

[https://docker.tailecf1e4.ts.net/](https://docker.tailecf1e4.ts.net/)

LinkStack is not a Docker container or an application in this repository's Docker Compose project. The owner confirmed that this public endpoint is tested and working; the agent did not independently test external access.

## Firewall rules

Before opening or changing a port:

1. Confirm that the service is bound to the intended interface.
2. Confirm the Docker Compose published mapping.
3. Confirm the LXC firewall and host firewall policy.
4. Confirm Tailscale ACL authorization.
5. Test access from LAN and an authorized tailnet client.

Docker's network and firewall behavior can interact with host firewall tooling. Use Docker's packet-filtering documentation to understand forwarding and published-port behavior before relying on an application-rule alone.
