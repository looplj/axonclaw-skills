# Configuration and security

Use the configuration shipped with the exact AxonHub release. Configuration evolves independently of this skill.

## Resolution and priority

AxonHub reads `config.yml` from these locations in order of discovery:

1. Current working directory
2. `/etc/axonhub/`
3. `$HOME/.config/axonhub/`
4. `./conf`

Environment variables use the `AXONHUB_` prefix and replace dots with underscores. For example, `db.dsn` becomes `AXONHUB_DB_DSN`. Environment values override YAML; built-in defaults fill missing values.

Use these commands with the target binary:

```bash
axonhub config validate
axonhub config preview --format yml
axonhub config get server.port
```

Protect preview output because resolved secrets may appear in it. The valid subcommand is `validate`, not `check`.

## Minimal defaults

Without configuration, AxonHub:

- Listens on `0.0.0.0:8090`
- Uses SQLite with `file:axonhub.db?cache=shared&_fk=1&_pragma=journal_mode(WAL)`
- Uses in-memory cache
- Writes JSON logs to standard I/O
- Requires API authentication

Defaults are suitable for evaluation, not an internet-facing production service.

## Database guidance

- Keep SQLite's database and related WAL files on persistent local storage with one application process.
- Use `postgres`, `mysql`, or `tidb` only with a DSN verified for the selected backend.
- Use TLS for external database connections.
- Size connection pools against the database's limits and the number of AxonHub replicas.
- Test backups by restoring into an isolated destination.
- Treat automatic migration as part of the upgrade risk assessment; back up first.

## Exposure checklist

Before public exposure:

- Terminate TLS and redirect plaintext HTTP.
- Keep the application behind a reverse proxy, load balancer, or ingress.
- Configure the public URL, proxy trust, CORS, and IP access control for the actual topology.
- Restrict administrative access at the network layer when possible.
- Keep `server.api.auth.allow_no_auth` disabled.
- Do not set `server.disable_ssl_verify` except for a narrowly scoped diagnostic, and revert it immediately.
- Rotate provider and database credentials after accidental disclosure.

## Configuration changes

- Preserve a copy of the last known-good configuration with secrets protected.
- Validate changes before restarting.
- Prefer a controlled restart for general configuration changes.
- On Unix, SIGHUP reload currently applies to IP access-control configuration when a configuration file was loaded and a PID file is configured; do not assume all settings hot-reload.
