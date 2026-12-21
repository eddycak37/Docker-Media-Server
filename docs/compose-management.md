# Docker Compose Management

The media stack is managed from `/opt/docker/compose/media`. Persistent application state is stored separately in `/opt/docker/config`, and shared media is stored in `/data/media`.

Think of the Compose project as the recipe for creating and connecting containers, not as the place where their long-lived data lives. Running a command from the project directory also helps Compose find the right project files and private `.env`. Before changing anything, identify the service and confirm its actual mounts in the private deployment.

## Before changing the stack

Enter the Docker LXC and move into the project:

```bash
cd /opt/docker/compose/media
docker compose version
docker compose ps
docker compose config
```

Review rendered output carefully. `docker compose config` can expand private `.env` values, so do not paste the result into public logs or this repository.

Keep the private environment file as `/opt/docker/compose/media/.env`, with restrictive permissions:

```bash
chmod 600 /opt/docker/compose/media/.env
```

The `.env` file supplies values such as PUID, PGID, timezone, credentials, and API keys. A real `.env` is never committed.

## Common commands

Run all project commands from `/opt/docker/compose/media`:

| Command | Effect |
|---|---|
| `docker compose config` | Validates and renders the Compose project |
| `docker compose pull` | Downloads configured image versions |
| `docker compose up -d` | Creates or recreates changed containers and starts the project |
| `docker compose ps` | Lists container state and published ports |
| `docker compose logs --tail=100` | Shows recent project logs |
| `docker compose logs -f --tail=100 <service>` | Follows one service's logs |
| `docker compose restart <service>` | Restarts one service |
| `docker compose stop <service>` | Stops one service |
| `docker compose down` | Stops and removes project containers and networks |

`docker compose down` does not delete bind-mounted or named-volume data unless volumes are explicitly removed. Use `docker compose stop` or `restart` for routine, single-service recovery.

## Update one service

Back up the service and any database it uses before a version change:

```bash
docker compose config
docker compose pull <service>
docker compose up -d <service>
docker compose ps <service>
docker compose logs --tail=100 <service>
```

Replace `<service>` with the exact Compose service key. Review release notes for databases and major migrations before recreating the container.

## Update the full project

```bash
docker compose config
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

Update one service at a time when the applications have databases or shared storage dependencies. Verify requests, downloads, imports, streaming, and photo jobs after the project changes.

## Mount and path rules

- Mount `/opt/docker/config/<application>:/config` or its equivalent for persistent application state.
- Mount `/data/media` consistently for services that share the download and library tree.
- Use one container-visible path for completed downloads across clients and managers.
- Keep media mounts read-only for services that only read libraries.
- Do not use anonymous volumes for application databases or irreplaceable files.
- Use a stable, deliberate image version and record resolved versions privately.

Example format:

```yaml
volumes:
  - /opt/docker/config/app:/config
  - /data/media:/data
```

The exact host and container paths must be checked against the private running Compose project.

## Inspect running containers

```bash
docker ps -a
docker stats --no-stream
docker inspect <container>
docker compose ps
```

Use `docker inspect` to confirm mounts, device mappings, restart policy, networks, and published ports. Inspect only private output because environment and mount details can reveal configuration.
