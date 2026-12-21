# Networking and Tailscale

**Privacy:** LAN and Tailscale IPs are intentionally omitted from this public documentation. No MagicDNS name is configured. Use your private inventory to fill in the endpoint placeholders below. No tokens, keys, or credentials belong in this document.

| Component | LAN endpoint | Tailscale endpoint |
|---|---|---|
| Proxmox | HIDDEN | HIDDEN |
| AdGuard Home | HIDDEN | NOT DOCUMENTED |
| Docker LXC | HIDDEN | HIDDEN |

The Proxmox UI uses port `8006`; its address is intentionally hidden.

## Local and remote access

Examples for a service whose port is actually published and permitted by the relevant firewall:

- Local: `http://<docker-lxc-lan-ip>:PORT`
- Remote through the tailnet: `http://<docker-lxc-tailscale-ip>:PORT`

Replace `PORT` only with a documented application port. These examples do not establish that the service listens on that port or is reachable. No public internet exposure is asserted.

## DNS and Tailscale

AdGuard Home is reported as a separate Proxmox guest; its address is hidden and its current DHCP, upstream, and client DNS settings are **NOT DOCUMENTED**. Tailscale address assignment, ACLs, device authorization, subnet routes, and DNS settings are also **NOT VERIFIED**. Keep DNS and Tailscale credentials private; do not include auth keys in shell history or Compose files committed to Git.

Check connectivity without modifying configuration:

**DOCKER LXC**

```bash
ip address
ip route
tailscale status
tailscale ip -4
```

If `tailscale` is not installed in the LXC, run equivalent checks from the device where it is installed; its deployment location is **NOT DOCUMENTED**.

## Port reference

Ports are supplied as a reference and are **NOT VERIFIED** against live Compose mappings or firewall rules. A port number alone does not guarantee local or remote access.

| Application | Reported port/protocol |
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

## Troubleshooting checks

1. Confirm the LXC is running and inspect its address privately: **PROXMOX HOST** `pct status 101`; **DOCKER LXC** `ip address`.
2. Resolve a DNS name using `getent hosts <name>` and compare the result with your private inventory.
3. Check Compose published ports using `docker compose ps` and `docker ps --format 'table {{.Names}}\t{{.Ports}}'`.
4. From a client on the same network or tailnet, test only the expected service endpoint. Do not open firewall ports broadly as a diagnostic shortcut.
5. Check Tailscale state and device authorization with `tailscale status` on a device where Tailscale is installed.
6. If local access works but remote access does not, review tailnet ACLs, client connectivity, host firewall rules, and port binding. Do not expose the port publicly to bypass a private-routing issue.

Docker's published ports can interact with firewall rules in ways that bypass common host firewall expectations. Review Docker's [packet filtering and firewall documentation](https://docs.docker.com/engine/network/packet-filtering-firewalls/) before relying on `ufw` alone.
