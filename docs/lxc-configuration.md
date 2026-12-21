# Proxmox LXC 101

The Docker host runs in Proxmox container 101 with the hostname `docker`. It uses Debian 13 and is allocated 6 CPUs, 8 GB RAM, and 512 MB swap.

## Inspect the container

Run these commands on the Proxmox host:

```bash
pct status 101
pct config 101
pct enter 101
```

The complete container configuration is stored in `/etc/pve/lxc/101.conf`. Review it before changing settings:

```bash
cp -a /etc/pve/lxc/101.conf "/root/101.conf.$(date +%Y%m%d-%H%M%S).bak"
cat /etc/pve/lxc/101.conf
```

## Resources

| Setting | Current value |
|---|---|
| Container ID | 101 |
| Hostname | `docker` |
| Operating system | Debian GNU/Linux 13 |
| CPUs | 6 |
| Memory | 8 GB |
| Swap | 512 MB |
| Root disk | 50 GB |
| Docker data | `/var/lib/docker` |
| Application configuration | `/opt/docker/config` |
| Compose project | `/opt/docker/compose/media` |
| Shared media | `/data/media` |

Do not increase Docker LXC resources or change its storage mounts during normal operation. Make changes during a maintenance window and restart Docker or the container only after preserving the relevant data.

## Storage mounts

Inspect mount points from both the Proxmox host and the LXC:

```bash
# Proxmox host
pvesm status
pct config 101

# Docker LXC
findmnt /opt/docker /data/media
df -hT / /opt/docker /data/media
ls -lah /opt/docker /data/media
```

Confirm that `/data/media` is the intended shared storage source. Do not resize or format a mount until the source, target, filesystem, and recovery copies are understood.

## Docker feature requirements

Use nested container support and keyring support only when a specific Docker workload requires it. An unprivileged container provides a stronger isolation boundary than a privileged container.

- `nesting=1` enables nested namespace operations where required.
- `keyctl=1` enables keyring operations where required.
- GPU passthrough is limited to the required `/dev/dri` devices.
- Privileged mode is not used as a general Docker troubleshooting shortcut.

Apply one setting at a time, keep a copy of the original configuration, and verify Docker and all running containers after the container restarts.

## Intel GPU passthrough

Jellyfin uses the Intel UHD 620 through `/dev/dri/card1` and `/dev/dri/renderD128`. The relevant host and container groups are `video` (GID 44) and `render` (GID 992).

Check the devices on each layer:

```bash
# Proxmox host
ls -l /dev/dri
getent group video
getent group render

# Docker LXC
ls -l /dev/dri
getent group video
getent group render

# Jellyfin container
docker exec jellyfin ls -l /dev/dri
docker exec jellyfin id abc
```

The device nodes, numeric group IDs, and container user must agree. Do not pass all of `/dev` to the container or enable privileged mode when device-level access is sufficient.

## Lifecycle

Start and enter the container from Proxmox:

```bash
pct start 101
pct status 101
pct enter 101
```

Perform a graceful shutdown during maintenance:

```bash
pct shutdown 101
pct status 101
```

Use `pct stop 101` only when graceful shutdown cannot complete. After every restart, verify storage mounts, Docker, containers, GPU access, and application health.
