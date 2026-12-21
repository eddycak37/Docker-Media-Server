# Intel Quick Sync Hardware Acceleration

Jellyfin uses the Intel UHD 620 in the T480 for supported Quick Sync and VAAPI transcoding. The GPU is exposed through `/dev/dri/card1` and `/dev/dri/renderD128`.

## Hardware and group mapping

| Component | Value |
|---|---|
| CPU | Intel Core i5-8350U |
| GPU | Intel UHD Graphics 620 |
| DRI card | `/dev/dri/card1` |
| Render node | `/dev/dri/renderD128` |
| Video group | GID 44 |
| Render group | GID 992 |
| Container user | LinuxServer `abc` |

The UHD 620 supports H.264 and HEVC hardware transcoding workflows. Do not enable AV1 hardware decode or encode for this GPU.

## Jellyfin Compose mapping

The Jellyfin service uses the LinuxServer image and maps the following devices:

```yaml
image: lscr.io/linuxserver/jellyfin:latest
container_name: jellyfin
environment:
  PUID: 1000
  PGID: 1000
  TZ: America/Montreal
volumes:
  - /opt/docker/config/jellyfin:/config
  - /data/media:/data:ro
  - /opt/docker/config/jellyfin/custom-cont-init.d:/custom-cont-init.d:ro
devices:
  - /dev/dri/renderD128:/dev/dri/renderD128
  - /dev/dri/card1:/dev/dri/card1
group_add:
  - "44"
  - "992"
ports:
  - "8096:8096"
  - "7359:7359/udp"
restart: unless-stopped
```

Keep the snippet in the media Compose project. The `PUID`, `PGID`, and timezone values match the homelab's LinuxServer setup. Pin a deliberate image version or digest when reproducing the environment.

Jellyfin sees the host media tree at `/data`:

```text
/data/library/movies
/data/library/tv
/data/library/music
```

The media mount is read-only, so Jellyfin does not modify source libraries.

## Container initialization

The custom initialization script adds the LinuxServer `abc` user to the required numeric groups:

```bash
#!/bin/bash
groupadd -f -g 992 render
usermod -aG video,render abc
```

Place the script under `/opt/docker/config/jellyfin/custom-cont-init.d`, make it executable on the host, and mount it read-only. Confirm that GID 992 belongs to the intended render group and that the installed LinuxServer image uses the `abc` user.

## Verify every layer

1. Confirm the devices on Proxmox.

   ```bash
   ls -l /dev/dri
   stat -c '%n %a %U:%G %t:%T' /dev/dri/card* /dev/dri/render*
   getent group video
   getent group render
   ```

2. Confirm the devices inside the Docker LXC.

   ```bash
   ls -l /dev/dri
   getent group video
   getent group render
   ```

3. Confirm the Compose devices and supplementary groups.

   ```bash
   docker inspect jellyfin --format '{{json .HostConfig.Devices}} {{json .HostConfig.GroupAdd}}'
   ```

4. Confirm the container user and devices.

   ```bash
   docker exec jellyfin id abc
   docker exec jellyfin ls -l /dev/dri
   ```

5. In Jellyfin, open the transcoding settings and select the supported QSV or VAAPI mode for the media and codec.
6. Force a transcode from the Dashboard or play a title that cannot direct-play with hardware transcoding enabled.
7. Review the Jellyfin playback dashboard and FFmpeg log for `h264_qsv`, VAAPI, `scale_qsv`, or overlay activity.

Direct play and remux do not exercise the hardware encoder.

## Troubleshooting

- **Device missing on Proxmox:** inspect GPU drivers and hardware before changing LXC device rules.
- **Device missing in the LXC:** review the container's `/dev/dri` mappings and restart only after preserving the configuration.
- **Device missing in Docker:** verify Jellyfin's `devices:` mapping and recreate the container.
- **Permission denied in Jellyfin:** compare host device mode and ownership with GIDs 44 and 992 and the container user's supplementary groups.
- **Software encoding:** confirm that the selected codec/profile is supported and that the client or media does not allow direct play.

Do not use `privileged: true` as a general fix. Grant only the GPU device nodes and required supplementary groups.
