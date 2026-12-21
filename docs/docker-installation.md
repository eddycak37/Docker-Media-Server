# Docker Engine and Compose Installation

This procedure installs Docker Engine from Docker's official Debian APT repository inside the Debian 13 Docker LXC. It follows the [official Debian installation guide](https://docs.docker.com/engine/install/debian/) and installs the Compose plugin from the same repository. Review Docker's [firewall notes](https://docs.docker.com/engine/network/packet-filtering-firewalls/) before publishing ports.

> [!WARNING]
> Run this only after confirming the target is the intended LXC and reviewing existing containers and package sources. Do not purge old packages or `/var/lib/docker` as a routine preparation step; removing packages does not automatically remove Docker data, but manual cleanup can destroy it.

## Preparation

**PROXMOX HOST** — confirm and enter the intended running container:

```bash
pct status 101
pct config 101
pct enter 101
```

**DOCKER LXC** — confirm Debian release, architecture, and current packages:

```bash
cat /etc/os-release
dpkg --print-architecture
dpkg -l 'docker*' 'containerd*' 'runc' 2>/dev/null
```

The Docker repository supports Debian 13 (Trixie). Save or separately back up application data and configuration before changing an existing installation. Apply system updates during a maintenance window:

```bash
apt update
apt full-upgrade
```

If installed packages conflict with Docker's packages (`docker.io`, `docker-compose`, `docker-doc`, `docker-buildx`, `podman-docker`, `containerd`, or `runc`), identify what uses them and plan a service-safe migration using Docker's [uninstall guidance](https://docs.docker.com/engine/install/debian/#uninstall-old-versions). Do not run a blanket removal command on a live host without reviewing its effect.

## Add Docker's signed APT repository

**DOCKER LXC** — install the required download and certificate tools:

```bash
apt install ca-certificates curl
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
```

Add the official repository using the installed Debian codename and architecture rather than hard-coding a mismatched release:

```bash
cat > /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
```

**VERIFICATION**

```bash
apt-cache policy docker-ce
```

Confirm the candidate comes from `download.docker.com` and the Debian codename matches the LXC before proceeding.

## Install Engine, CLI, containerd, Buildx, and Compose

**DOCKER LXC**

```bash
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
systemctl enable --now docker
```

The packages provide the Docker daemon and CLI, containerd runtime, Buildx builder plugin, and maintained `docker compose` CLI plugin. The service is enabled at boot and started now.

## Verify the installation

**DOCKER LXC**

```bash
systemctl --no-pager --full status docker
docker version
containerd --version
docker buildx version
docker compose version
docker run --rm hello-world
```

`docker version` should show both client and server sections. The `hello-world` container downloads and exits after printing its success message.

If you administer Docker as a non-root user, membership in the `docker` group grants root-equivalent control of the host. Prefer `sudo docker ...` unless you have accepted that security trade-off. See Docker's [Linux post-install guide](https://docs.docker.com/engine/install/linux-postinstall/).

## Restart and service startup

**DOCKER LXC**

```bash
systemctl is-enabled docker
systemctl is-active docker
systemctl restart docker
systemctl --no-pager --full status docker
```

Restarting Docker affects all containers managed by that daemon. Confirm their restart policies and expected downtime first. Do not add a daemon-wide configuration file unless a specific requirement has been verified.

## Reinstall checklist

- [ ] Confirm LXC 101, Debian version, architecture, and current Docker data.
- [ ] Back up Compose files, `.env` secrets, application configs, databases, and media as appropriate.
- [ ] Configure the signed Docker repository for the actual Debian codename.
- [ ] Install the packages above and verify service, versions, and test container.
- [ ] Restore storage mounts before restoring application Compose projects.
- [ ] Deploy one application at a time and verify its data before proceeding.

Docker's package setup can change over time. Recheck the [official Debian instructions](https://docs.docker.com/engine/install/debian/) before a future clean installation.
