# Docker Compose Management

The reported media project directory is `/opt/docker/compose/media`; application configuration is kept separately under `/opt/docker/config`. No actual Compose YAML or `.env` files were available in the checkout, so service names, image tags, environment variables, health checks, networks, restart policies, and exact bind mounts are **NOT DOCUMENTED**.

## Initial checks and project layout

**DOCKER LXC**

```bash
docker info
docker context show
docker compose version
ls -lah /opt/docker/compose/media /opt/docker/config
```

Keep deployment definitions in `/opt/docker/compose/media` and persistent application state in dedicated paths under `/opt/docker/config`. That separation lets you rebuild containers from declarations without mixing mutable databases and runtime state into the Compose project. Keep secret values in an untracked `.env` file or another protected secret store.

From the project directory, Compose automatically reads a `.env` file for interpolation unless a different project environment is specified. Environment values can appear in rendered output; protect access to `docker compose config` output and never paste secret-bearing output into issues or public logs.

Use stable container-side paths for shared downloads. If a download client sees a completed file at `/downloads/...` but a manager sees the same host data at another container path, path translation may fail and cause import/copy problems. Mount the same host source at the same container path in each related service where the application design supports it.

## Common project commands

Run these **DOCKER COMPOSE** commands from `/opt/docker/compose/media`:

| Command | Use |
|---|---|
| `docker compose config` | Parse and render the project; review carefully because interpolated secrets may be present |
| `docker compose up -d` | Create or recreate changed services and start the project in the background |
| `docker compose down` | Stop and remove project containers and networks; named volumes are retained unless `-v` is added |
| `docker compose restart` | Restart project services without pulling images or applying changed definitions |
| `docker compose pull` | Download configured images; does not by itself replace running containers |
| `docker compose ps` | Show project container state and published ports |
| `docker compose logs -f --tail=100` | Follow recent project logs; Ctrl-C stops following, not the containers |

Host-wide inspection, run in **DOCKER LXC**:

```bash
docker ps -a
docker images
docker stats
```

`docker ps -a` includes stopped containers; `docker images` lists cached images; `docker stats` streams live resource usage. Stop `docker stats` with Ctrl-C.

## One-service operations

Replace `<service>` with the exact Compose service key from the private Compose file; it may differ from the displayed container name.

**DOCKER COMPOSE**

```bash
docker compose logs -f --tail=100 <service>
docker compose restart <service>
docker compose pull <service>
docker compose up -d <service>
docker compose ps <service>
```

Review the changed service and its dependencies before `up -d`; Compose may recreate dependent services. Avoid `down` for a single-service restart.

## Compose configuration choices

- **Images:** pin deliberate versions where supported and record the selected version privately. Actual image names/tags are **NOT DOCUMENTED** here.
- **Environment:** keep secrets out of YAML and Git. Set restrictive permissions on `.env`; do not commit real `.env` files.
- **Container names:** avoid unnecessary fixed `container_name` values because they restrict project scaling and can collide.
- **Ports:** publish only the required host ports. Compose mappings and effective firewall behavior are **NOT VERIFIED**; see [networking](networking-and-tailscale.md).
- **Volumes:** use explicit host paths for durable configuration and data. Avoid anonymous volumes for data you expect to restore.
- **Restart policy:** choose a policy intentionally (commonly `unless-stopped` for a home service); the active policies are **NOT DOCUMENTED**.
- **User and groups:** match container process identity to actual directory ownership. Do not assume every image honors `PUID`/`PGID`; check that image's official documentation.
- **Health checks:** define only checks supported by the image and verify what the check means; a container marked `running` is not proof its app is healthy.
- **Networks:** use the project default network unless a verified integration requires a different arrangement. Do not expose internal databases to the LAN without need.

## Updating safely

**DOCKER COMPOSE**

```bash
docker compose config
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

Pulling downloads image layers but existing containers continue using their current image. `up -d` compares the configuration and image IDs and recreates services as needed. Back up databases and app state before major upgrades; consult each application's version-specific upgrade notes.

## Verification checklist

- [ ] `docker compose config` succeeds with the intended environment.
- [ ] No rendered secrets are being shared or committed.
- [ ] Compose binds the expected host directories and ports.
- [ ] Related apps see downloads using consistent in-container paths.
- [ ] `docker compose ps` reports expected state after a change.
- [ ] Application-level health is checked in its own UI/logs.
