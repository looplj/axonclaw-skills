# Release binary deployment

Use this path for local evaluation or a directly managed VM.

## Resolve and download

1. Determine the operating system and architecture with `uname -s` and `uname -m` where available.
2. Resolve an exact stable tag from `https://github.com/looplj/axonhub/releases`.
3. Select the matching `.zip` asset. Do not construct a `.tar.gz` URL.
4. Verify the archive checksum against `checksums.txt` when it is published.
5. Extract into a new directory and run `./axonhub version` before installation.

For a temporary local run, start `./axonhub` from a writable directory. Without configuration, AxonHub listens on port `8090` and uses a SQLite database in the working directory.

## Install with bundled scripts

Linux and macOS release archives include `install.sh`, `start.sh`, `stop.sh`, `restart.sh`, and `upgrade.sh`.

- Review the scripts from the selected release before running them as root.
- Run `sudo ./install.sh <exact-tag>` to install `/usr/local/bin/axonhub` and create user-scoped configuration under `~/.config/axonhub`.
- Run `./start.sh` as the same user context used during installation.
- Read `~/.config/axonhub/axonhub.log` when startup fails.
- Use the PowerShell or batch equivalents bundled in Windows releases.

The bundled Unix start script launches the process directly and records a PID; it does not install a systemd service. If the user requires boot-time startup, integrate AxonHub with the host's service manager explicitly and preserve the intended user, working directory, configuration path, and writable data paths.

## Configure

AxonHub searches for `config.yml` in the working directory, `/etc/axonhub/`, `$HOME/.config/axonhub/`, and `./conf`. Environment variables prefixed with `AXONHUB_` override YAML values.

Before starting a long-running instance:

```bash
axonhub config validate
axonhub config preview --format yml
```

Treat preview output as sensitive because it can include database credentials.

## Verify

```bash
curl --fail --silent --show-error http://127.0.0.1:8090/health
curl --fail --silent --show-error http://127.0.0.1:8090/admin/system/status
```

Expect the second endpoint to report `isInitialized: false` on a new instance. Complete initialization through the web interface; there is no default administrator account.

## Upgrade

1. Record `axonhub version`, configuration location, PID or service state, and database location.
2. Back up the database and configuration.
3. Download and verify the exact target release.
4. Stop the old process gracefully.
5. Replace the binary while retaining the previous binary for rollback.
6. Start, check `/health`, inspect logs, and verify critical data.
7. Roll back the binary and restore data only when required by the migration behavior and with explicit authorization.
