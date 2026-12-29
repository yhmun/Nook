# Nook

> Personal server configuration managed with Docker Compose.

## Overview

Nook manages services running on a personal server. The intended server OS is Amazon Linux 2023.

## Requirements

- Docker Engine
- Docker Compose v2

## Documentation

- [Amazon Linux 2023 setup](docs/ec2-setup.md)
- [Persistent data and backups](docs/persistent-data.md)
- [Frontend development](docs/frontend-development.md)

## Getting started

1. Copy `.env.example` to `.env` and set a strong `POSTGRES_PASSWORD` in `.env`.
   Keep this file private and do not commit it.
2. Create the external volumes as described in the
   [persistent data guide](docs/persistent-data.md).
3. Validate the Compose configuration:

```sh
docker compose -f compose.yaml config --quiet
```

Once services are configured, start them with:

```sh
docker compose up -d
```

## License

See [LICENSE](LICENSE).
