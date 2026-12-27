# Contributing

## Changes

- Keep changes focused and document new services and operating steps in the README.
- Do not commit credentials, `.env` files, or runtime data. Update `.env.example` with required variable names and safe placeholder values.
- For new services, document their persistent data and backup requirements.

## Validation

Before submitting a change, validate the Compose configuration:

```sh
docker compose -f compose.yaml config --quiet
```

## Pull requests

Describe what changed and note any operational impact, including backup or migration steps when applicable.
