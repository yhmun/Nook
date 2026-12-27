# Nook

> Personal server configuration managed with Docker Compose.

## Overview

Nook manages services running on a personal server. The intended server OS is Amazon Linux 2023.

## Requirements

- Docker Engine
- Docker Compose v2

## Documentation

- [Amazon Linux 2023 setup](docs/ec2-setup.md)

## Getting started

1. Add services to `compose.yaml`.
2. Add required environment variable names and safe defaults to `.env.example`. Keep secrets in a local `.env` file.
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
