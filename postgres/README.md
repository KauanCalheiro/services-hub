# PostgreSQL (service-hub)

This folder provides a ready-to-copy PostgreSQL setup for local development.

## Usage

1. Copy the example environment file:

```bash
cp .env.example .env
```

2. Start the database:

```bash
docker compose up -d
```

## Notes

- Data is persisted in ./data (mounted at /var/lib/postgresql).
- The optional init script lives at ./init.sql and runs only on first initialization.
- Postgres 18+ expects the versioned data directory layout under /var/lib/postgresql.
- The health check uses pg_isready.
- Defaults are defined in docker-compose.yml. Override them in .env if needed.
