---
name: deploy-axonhub
description: Deploy, upgrade, verify, back up, restore, and troubleshoot AxonHub with release binaries, Docker Compose, or the official Helm chart. Use when installing or operating AxonHub locally, on a VM, with containers, or on Kubernetes; choosing a deployment topology or database; or diagnosing startup, health-check, persistence, ingress, configuration, and upgrade problems.
---

# Deploy AxonHub

Deploy AxonHub from verified release artifacts while preserving data, secrets, and a rollback path.

## Workflow

1. Establish the deployment context before changing anything:
   - New deployment, upgrade, migration, recovery, or diagnosis
   - Target OS or Kubernetes cluster and CPU architecture
   - AxonHub version; resolve an exact stable release when unspecified
   - Local-only or externally accessible service
   - SQLite, bundled PostgreSQL, or external database
   - Persistence, backup, TLS, availability, and downtime requirements
2. Inspect existing state with read-only commands. Locate the current version, process or workload, configuration source, database, volumes, health state, and available backups.
3. Select the deployment path with [deployment-options.md](references/deployment-options.md).
4. Read only the applicable procedure:
   - Release binary or VM: [binary.md](references/binary.md)
   - Docker Compose: [docker-compose.md](references/docker-compose.md)
   - Kubernetes and Helm: [kubernetes-helm.md](references/kubernetes-helm.md)
5. Read [configuration.md](references/configuration.md) when creating or changing configuration, networking, databases, or secrets.
6. Read [operations.md](references/operations.md) for verification, initialization, upgrades, backups, rollback, or troubleshooting.
7. Present the plan and request authorization before creating external resources, exposing a service, replacing a running instance, restoring data, or performing another material state change.
8. Execute the smallest safe change. Verify health, version, initialization state, persistence, and external access before declaring success.
9. Report the deployed version, endpoint, configuration and data locations, backup or rollback point, and any remaining production risks. Never print credentials.

## Source-of-truth rules

- Prefer an exact checked-out release over the default branch for version-specific deployments.
- Treat release metadata, `.goreleaser.yml`, `docker-compose.yml`, `config.example.yml`, `conf/conf.go`, and `deploy/helm/` as authoritative when the AxonHub repository is available.
- Inspect published release assets or chart values when the repository is unavailable. Do not invent artifact names, chart keys, or defaults.
- Use `.zip` for release archives. AxonHub's release configuration publishes ZIP archives.
- Use `docker compose`, not the legacy `docker-compose` command.
- Do not assume a default administrator account. A new instance requires first-run initialization.
- Pin AxonHub to an explicit release for persistent deployments. Avoid mutable `latest` tags in production.

## Safety gates

- Back up the active database and record the previous version before every upgrade or migration.
- Keep database DSNs, passwords, API keys, and TLS private keys out of repositories, shell history, logs, and final responses.
- Bind single-host deployments to loopback unless the user explicitly chooses direct network exposure. Prefer a TLS reverse proxy for public access.
- Do not delete volumes, uninstall a release, overwrite configuration, or restore a backup without resolving the exact target and obtaining authorization.
- Do not treat a successful process start as a successful deployment. Require a healthy `/health` response and verify logs after the change.
- Surface limitations instead of silently weakening security. The current Helm chart renders environment values literally and does not provide native external-secret wiring.
