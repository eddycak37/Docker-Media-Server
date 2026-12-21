# Proxmox LXC Configuration

Docker is reported to run in Proxmox LXC 101, hostname `docker`. Its actual configuration was not present in this repository. Do not treat examples of LXC options below as confirmed settings for this container.

## Inspect the current container

**PROXMOX HOST**

```bash
pct config 101
pct status 101
pct enter 101
```

The corresponding Proxmox configuration file is `/etc/pve/lxc/101.conf`. Prefer `pct config 101` for inspection. If you need to inspect the file directly:

```bash
cat /etc/pve/lxc/101.conf
```

The file may contain host paths, mount definitions, or network details. Do not publish it without reviewing and redacting sensitive data.

## Reported resource allocation

| Setting | Reported value | Verify |
|---|---|---|
| Container ID / hostname | `101` / `docker` | `pct config 101` |
| OS | Debian GNU/Linux 13 | `pct enter 101`; then `cat /etc/os-release` |
| CPUs | 6 | `pct config 101` |
| Memory | 8 GB | `pct config 101` |
| Swap | 512 MB | `pct config 101` |
| Root disk size and storage | 50 GB root disk recorded in supplied manual | Confirm `rootfs` in `pct config 101` and Proxmox storage |
| Media mount source/size | **NOT DOCUMENTED** | Inspect `mp*` entries and `findmnt` inside LXC |

The root filesystem allocation is not the same as the separately mounted `/data/media` storage. Do not resize either until you identify its source, target, filesystem, and backup.

## Docker-related LXC features

Docker inside an LXC may need specific kernel features. Commonly discussed options include `nesting=1` and `keyctl=1`, especially with an unprivileged container. **Whether this LXC currently uses them is NOT VERIFIED.** Consult the current [Proxmox LXC documentation](https://pve.proxmox.com/pve-docs/) and compare Docker's requirements with the actual container before changing configuration.

- **Nesting** permits nested namespace operations needed by some container workloads. It weakens isolation relative to a container that cannot create nested environments.
- **Keyctl** permits keyring operations that some software expects. Enabling it expands available kernel interfaces; enable it only if required.
- **Privileged LXC** maps container root more directly to host root and increases impact if the container is compromised. Do not convert to privileged as a generic Docker fix.
- **Device passthrough** exposes selected host devices to the LXC. Grant only the device nodes and group access required; do not make all of `/dev` available.

Back up the current configuration before changing it:

**PROXMOX HOST**

```bash
cp -a /etc/pve/lxc/101.conf "/root/101.conf.$(date +%Y%m%d-%H%M%S).bak"
```

Apply one reviewed change at a time, then restart the LXC only during a maintenance window. Restarting interrupts every service inside it.

## Intel graphics device passthrough

The supplied Jellyfin configuration reports these device paths and numeric group IDs:

```text
/dev/dri/card1
/dev/dri/renderD128
video: 44
render: 992
```

These values should be verified on both Proxmox and inside the LXC; device numbering can change. Determine actual ownership, group IDs, and device major/minor values before editing any LXC device rules:

**PROXMOX HOST**

```bash
ls -l /dev/dri
stat -c '%n %a %U:%G %t:%T' /dev/dri/card* /dev/dri/render*
getent group video
getent group render
```

**DOCKER LXC**

```bash
ls -l /dev/dri
getent group video
getent group render
```

Do not paste guessed `lxc.cgroup2.devices.allow` or `lxc.mount.entry` lines into production configuration. Use the actual host device and Proxmox version, preserve existing mount rules, and verify device access after a controlled restart. See [Jellyfin hardware acceleration](hardware-acceleration.md).

## Start, stop, and verify

**PROXMOX HOST**

```bash
pct start 101
pct status 101
pct enter 101
```

To shut down gracefully:

```bash
pct shutdown 101
pct status 101
```

Use `pct stop 101` only as a last resort when graceful shutdown fails; it is equivalent to abruptly removing power from the guest. After startup, verify mounts, Docker service, containers, and GPU devices before considering recovery complete.

## Safe configuration review

- [ ] Save a private backup of `/etc/pve/lxc/101.conf`.
- [ ] Confirm `rootfs`, CPU, memory, swap, network, and all `mp*` mounts.
- [ ] Confirm unprivileged/privileged status and current feature flags.
- [ ] Confirm `/data/media` is mounted from the intended storage.
- [ ] Confirm any GPU rules match actual `/dev/dri` nodes and GIDs.
- [ ] Change only settings that are required and understood.
- [ ] Restart in a maintenance window and verify workloads.
