# Operations

## Health and initialization

Verify the application directly before testing proxies or ingress:

```bash
curl --fail --silent --show-error http://127.0.0.1:8090/health
curl --fail --silent --show-error http://127.0.0.1:8090/admin/system/status
```

A new deployment reports `isInitialized: false`. Open the web interface and create the owner account through the initialization flow. Do not search for or advertise default credentials.

After initialization, verify:

- Owner login
- Expected projects and configuration
- Channel connectivity
- API-key creation and a small model request
- Persistence after a controlled restart when required

## Backup inventory

Before an upgrade or migration, record:

- AxonHub version and artifact or image reference
- Effective configuration source and protected copy
- Database backend, host, database name, and backup identifier
- Compose volumes or Kubernetes PVCs
- Reverse proxy, ingress, DNS, and TLS configuration
- A tested rollback procedure and acceptable downtime

For SQLite, stop writes and copy the database consistently, including WAL state. Prefer SQLite's backup facilities rather than copying an active file blindly.

For PostgreSQL, use the platform's managed snapshot or `pg_dump`/`pg_restore` workflow. Never place database passwords directly in a command that will be preserved in shell history.

## Upgrade sequence

1. Read release notes between the current and target versions.
2. Confirm the target artifact and database compatibility.
3. Create and identify a restorable backup.
4. Record the current artifact and configuration.
5. Apply the deployment-specific upgrade.
6. Verify health, version, logs, initialization, representative data, and a small API request.
7. Monitor after the change before removing the rollback artifact.

## Troubleshooting order

Diagnose from the bottom up:

1. Process, container, pod, or rollout state
2. Recent AxonHub logs
3. Database readiness and credentials
4. Writable data paths and volume ownership
5. Effective configuration and required environment variables
6. Local `/health` response
7. Reverse proxy or service routing
8. Ingress, DNS, and TLS
9. Outbound access to configured model providers

Collect only the smallest useful log window and redact credentials, authorization headers, request bodies, and provider keys.

## Rollback decision

- Roll back the application artifact first when the database remains compatible.
- Do not restore data merely because the new process failed to start; diagnose configuration and runtime errors first.
- Restore a database only when required, after stopping conflicting writers and confirming the exact backup and destination.
- Keep the failed version's logs and deployment metadata for diagnosis without retaining secrets.
