# Intel Quick Sync and Jellyfin Hardware Acceleration

The supplied technical manual records a working Jellyfin GPU setup and specific test results. The checkout still has no Compose or Proxmox LXC configuration to independently verify the live passthrough path.

## Reported hardware and device access

- CPU: Intel Core i5-8350U
- GPU: Intel UHD Graphics 620
- Reported Proxmox/LXC device nodes: `/dev/dri/card1` and `/dev/dri/renderD128`
- Reported groups: `video` GID 44 and `render` GID 992
- Reported container: LinuxServer Jellyfin; its `abc` user is reported to belong to the required groups
- Manual-reported tests: VAAPI decode; Quick Sync processing, hardware scaling, and overlay; H.264 encoding via `h264_qsv`

The manual says H.264 and HEVC are suitable targets, but not every profile, resolution, or workload was tested. Device numbering and group IDs should be checked against the live host and LXC before changes. HDR tone mapping and every codec are **NOT VERIFIED**.

## Intel media APIs

Quick Sync Video (QSV) uses Intel media hardware for supported decode/encode operations. VAAPI is a Linux interface to hardware video acceleration. Jellyfin's available modes depend on the driver, device access, container image, application version, and selected codecs. A device visible in the LXC is not sufficient by itself; the Docker container's process must also have permission to use it.

The UHD 620 does **not** provide AV1 hardware decoding or encoding. Do not enable AV1 hardware acceleration for this GPU. Do not infer HDR tone-mapping support from successful H.264 QSV or VAAPI tests.

## Reported Compose device mapping

The following is the Jellyfin portion recorded in the supplied technical manual, not a complete Compose project. It uses the recorded `latest` tag; that tag is mutable, so capture the resolved image digest/version and back up configuration before an update. This configuration has not been compared with live files:

```yaml
image: lscr.io/linuxserver/jellyfin:latest
container_name: jellyfin
environment:
  PUID: ${PUID}
  PGID: ${PGID}
  TZ: ${TZ}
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

The supplied manual records `.env` values `PUID=1000`, `PGID=1000`, and `TZ=America/Montreal`; these are non-secret settings but should still be confirmed before reuse. No passwords or tokens are included. Place this service under `services:` in the existing Compose project; it is not a standalone Compose file.

The manual records the library paths inside Jellyfin as `/data/library/movies`, `/data/library/tv`, and `/data/library/music`. The host media tree is mounted at `/data` read-only, so Jellyfin can scan and stream those files without modifying the source library.

Do not paste this configuration unchanged if host device names, GIDs, or paths differ. Avoid adding `privileged: true` as a shortcut.

## Container initialization and group access

The supplied manual records this initialization script in `/opt/docker/config/jellyfin/custom-cont-init.d` and reports that Jellyfin's `abc` user belongs to the required groups:

```bash
#!/bin/bash
groupadd -f -g 992 render
usermod -aG video,render abc
```

The script is mounted read-only into `/custom-cont-init.d`; ensure the host-side script is executable. Before reuse, confirm GID 992 is the intended `render` group and that the image still uses `abc`. `group_add` supplies numeric supplementary groups to the container; it does not provide LXC device passthrough or repair host device permissions. Do not add `privileged: true`.

## Verification path

1. **PROXMOX HOST:** inspect `/dev/dri`, device ownership, and the `video`/`render` groups. See [LXC configuration](lxc-configuration.md#intel-graphics-device-passthrough).
2. **DOCKER LXC:** confirm both paths exist and are accessible. Check `ls -l /dev/dri` and `getent group video render`.
3. **DOCKER COMPOSE:** check the running Jellyfin service and its effective device/group mappings without publishing secret-bearing Compose output.
4. **DOCKER LXC → DOCKER CONTAINER:** the manual records the container name `jellyfin`; confirm it before using:

   ```bash
   docker exec jellyfin id abc
   docker exec jellyfin ls -l /dev/dri
   ```

   The manual reports group membership including video GID 44 and render GID 992. Confirm the live output, since image or host changes can alter it.
5. **APPLICATION WEB UI:** select the supported hardware acceleration mode and codecs according to the current Jellyfin documentation; run a short, known-supported transcode.
6. **VERIFICATION:** inspect the playback/transcoding dashboard and logs for hardware use, and confirm the client stream is actually transcoding rather than direct-playing.

Use [Jellyfin's hardware acceleration documentation](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) and [LinuxServer Jellyfin documentation](https://docs.linuxserver.io/images/docker-jellyfin/) for version-appropriate setup.

## Permission troubleshooting

- If `/dev/dri` is absent on Proxmox, first identify the graphics device and driver; do not invent a device path.
- If present on Proxmox but absent in the LXC, review the actual LXC device passthrough rules and container restart history.
- If present in the LXC but absent in Jellyfin, inspect the service's Compose `devices` and supplementary groups.
- If present but access is denied, compare numeric device ownership/mode with the Jellyfin process's numeric groups; restore only the needed group access.
- After any LXC or Compose change, restart only in a maintenance window and verify the devices again.

## Limitations

The supplied manual reports VAAPI decoding, QSV processing/scaling/overlay, and H.264 `h264_qsv` encoding. The detailed FFmpeg log and test media are not included here, and current behavior has not been independently retested. No evidence is available for HDR tone mapping, AV1, every codec/profile, or behavior after a future upgrade.
