# Persistent Data and Docker Volumes

Use Docker named volumes for data that must survive container replacement.
Create them outside Compose and declare them as external so
`docker compose down -v` does not remove them. This protects against accidental
Compose cleanup, not manual deletion or loss of the EC2 instance or its disks.

## What needs a volume

| Service or data | Storage | Notes |
| --- | --- | --- |
| Caddy | `caddy_data` mounted at `/data` | Required for certificates, private keys, and other Caddy state. |
| Caddy | `caddy_config` mounted at `/config` | Optional, but keeps Caddy's autosaved configuration. |
| PostgreSQL | `postgres_data` mounted at `/var/lib/postgresql/data` for PostgreSQL 17 | Required to retain database files. Use the mount path documented for the selected image and do not share a data volume between database instances. |
| Static site and WASM files | Usually no named volume | They are deployable build artifacts. Include them in an image or mount a host directory read-only into the web server. |

A static portfolio does not require PostgreSQL by itself. Add PostgreSQL only
when an application needs a database, such as for user accounts or editable
content.

## Create the named volumes

Run these commands once on the EC2 host:

```sh
docker volume create caddy_data
docker volume create caddy_config
docker volume create postgres_data
```

The volumes are stored in Docker's data directory, which is normally on the
instance's EBS-backed root disk. Verify they exist with:

```sh
docker volume ls
```

## Reference them from Compose

Declare each pre-created volume as external. The service volume mounts below
are an excerpt; add them to the corresponding service definitions in
`compose.yaml`.

```yaml
services:
  caddy:
    volumes:
      - caddy_data:/data
      - caddy_config:/config
      # If Caddy serves the built site directly:
      - type: bind
        source: /srv/nook/site
        target: /srv
        read_only: true
        bind:
          create_host_path: false

  postgres:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  caddy_data:
    external: true
    name: caddy_data
  caddy_config:
    external: true
    name: caddy_config
  postgres_data:
    external: true
    name: postgres_data
```

The `/srv/nook/site` bind mount is not a Docker named volume. It lets the web
server read the built static files from the host without allowing it to modify
them. Create the host directory as described in the
[frontend development guide](frontend-development.md) before starting Compose.

## PostgreSQL initialization

Copy `.env.example` to `.env` in the repository root and set a strong, unique
`POSTGRES_PASSWORD`. The `.env` file is ignored by Git; keep it private and do
not commit it. Single-quote the value in `.env` to prevent Compose from
interpolating dollar signs. The password must be set even when validating the
Compose configuration or starting only Caddy. The default initial database and
superuser are both named `postgres`. PostgreSQL has no published host port;
other Compose services can connect to `postgres:5432` on the Compose network.

The image uses these initialization settings only when the data volume is
empty. Changing the password in `.env` later does not change the password in
an existing database; change it in PostgreSQL as well when rotating it.

## Backups

External volumes still can be removed with direct Docker commands, and they
are not a backup. Back up PostgreSQL regularly with a database-aware method
such as `pg_dump`, and keep backups off the instance. For protection from
instance or disk loss, configure and test EBS snapshot backups as well. Treat
Caddy's `/data` contents as sensitive because they include private keys.
