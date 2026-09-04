# Docker Compose deployment

Use the Compose file from the same AxonHub release being deployed. Do not recreate it from memory.

## Prepare

1. Check out an exact release tag of `https://github.com/looplj/axonhub`.
2. Copy `config.example.yml` to `config.yml`; the repository Compose file mounts `./config.yml` read-only.
3. Create `.env` with permissions limited to the owner.
4. Set the required values:
   - `DB_PASSWORD`: long, unique PostgreSQL password
   - `AXONHUB_IMAGE`: image for the exact AxonHub release
   - `POSTGRES_IMAGE`: pinned PostgreSQL image
5. Keep the default loopback binding unless external exposure is explicitly required.

Example shape; replace every placeholder and prefer verified image digests for production:

```dotenv
DB_PASSWORD=replace-with-a-long-random-secret
AXONHUB_IMAGE=looplj/axonhub:vX.Y.Z
POSTGRES_IMAGE=postgres:16-alpine
AXONHUB_BIND_ADDRESS=127.0.0.1
AXONHUB_HOST_PORT=8090
```

Do not commit `.env`. Do not paste its contents into logs or chat.

## Validate and start

Use Compose v2:

```bash
docker compose --env-file .env config --quiet
docker compose --env-file .env pull
docker compose --env-file .env up -d
docker compose --env-file .env ps
```

The repository topology keeps PostgreSQL on an internal network and joins AxonHub to a separate egress network so it can reach model providers. AxonHub binds to `127.0.0.1:8090` by default.

Verify without exposing secrets:

```bash
curl --fail --silent --show-error http://127.0.0.1:8090/health
docker compose --env-file .env logs --tail=100 axonhub
```

## Public access

- Keep `AXONHUB_BIND_ADDRESS=127.0.0.1` when a reverse proxy runs on the same host.
- Terminate TLS at a maintained reverse proxy and forward to `127.0.0.1:8090`.
- Set the public URL and trusted proxy or access-control settings as required by the environment.
- Do not publish the PostgreSQL port.

## Upgrade

1. Record the current image references and `docker compose ps` output.
2. Back up PostgreSQL and preserve `.env` and `config.yml` securely.
3. Update `AXONHUB_IMAGE` to an exact target release.
4. Run `docker compose --env-file .env config --quiet`.
5. Pull and recreate only the required services with `docker compose --env-file .env up -d`.
6. Verify `/health`, logs, version, and representative data.
7. Restore the previous image reference if rollback is necessary. Restore the database only after confirming a schema/data incompatibility and obtaining authorization.

## Diagnose

```bash
docker compose --env-file .env ps
docker compose --env-file .env logs --tail=200 axonhub
docker compose --env-file .env logs --tail=200 postgres
docker compose --env-file .env exec postgres pg_isready -U axonhub -d axonhub
```

Check missing required variables, `config.yml` existence, host port conflicts, volume ownership, database health, and outbound connectivity before editing application settings.
