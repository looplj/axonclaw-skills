# Deployment options

Choose the smallest topology that meets the user's persistence, availability, and operational requirements.

| Scenario | Recommended path | Database | Notes |
| --- | --- | --- | --- |
| Local evaluation or development | Release binary | SQLite | Fastest start; keep the database file if state matters |
| Personal always-on host | Release binary or Compose | SQLite or PostgreSQL | Prefer Compose when container operations are already established |
| Single production server | Docker Compose | PostgreSQL | Bind to loopback and place a TLS reverse proxy in front |
| Existing Kubernetes platform | Helm | External PostgreSQL | Prefer managed database, explicit values, and pinned chart version |
| High availability | Kubernetes or an existing scheduler | External PostgreSQL and optional Redis | Validate application and storage behavior before scaling |

## Selection rules

- Use SQLite only for a single AxonHub process. Do not place a SQLite database on an unsafe shared filesystem or run multiple replicas against it.
- Use PostgreSQL for multi-instance or production deployments unless the user has an established supported MySQL or TiDB platform.
- Prefer an external database when database backup, failover, patching, and monitoring are already managed elsewhere.
- Do not move a working deployment to Kubernetes merely because a Helm chart exists. Include cluster operations and database ownership in the decision.
- Separate application reachability from public exposure. Verify locally first, then add DNS, proxy, ingress, and TLS.

## Minimum information to obtain

Before execution, determine:

- Exact target version or permission to choose the latest stable release
- Host architecture or Kubernetes version and namespace
- Desired public hostname, if any
- Database location and credential source
- Persistent data and backup destination
- Existing version and acceptable downtime for upgrades

If the request is only for a plan, state reasonable assumptions and leave all systems unchanged.
