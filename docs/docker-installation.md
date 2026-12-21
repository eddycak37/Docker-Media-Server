# Docker Engine and Compose Installation

Docker Engine and Docker Compose run inside Debian 13 LXC 101. The Docker LXC starts the Docker service automatically and keeps the media application project under `/opt/docker/compose/media`.

## Prepare the LXC

Enter the container from the Proxmox host:

```bash
pct enter 101
```

Confirm the operating system and architecture:

```bash
cat /etc/os-release
dpkg --print-architecture
systemctl is-active docker
```

Back up `/opt/docker`, `/data/media`, and the Proxmox container before changing Docker packages.

## Install from Docker's Debian repository

Install the required repository tools:

```bash
apt update
apt install -y ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
```

Create the Docker APT source using the LXC's actual Debian codename:

```bash
. /etc/os-release
cat > /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $VERSION_CODENAME
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
```

Install Docker Engine, containerd, Buildx, and the Compose plugin:

```bash
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

## Verify Docker

```bash
docker version
docker compose version
docker info
docker run --rm hello-world
```

The Docker client and server should both appear in `docker version`. The hello-world container should download and exit after confirming daemon connectivity.

Membership in the `docker` group grants effective host-root control. Run Docker through `sudo` or limit group membership to administrators who understand that security boundary.

## Reinstall checklist

- [ ] Confirm CT 101 and Debian 13.
- [ ] Preserve `/opt/docker`, `/data/media`, and `/var/lib/docker`.
- [ ] Back up the Proxmox container and media mount.
- [ ] Add Docker's signed Debian repository.
- [ ] Install Engine, containerd, Buildx, and Compose.
- [ ] Verify Docker, Compose, container startup, mounts, and network access.
