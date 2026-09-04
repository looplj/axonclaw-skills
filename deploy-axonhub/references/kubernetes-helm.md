# Kubernetes deployment with Helm

Use the official OCI chart only on an existing, operated Kubernetes platform.

## Inspect the published chart

The release workflow publishes the chart to:

```text
oci://ghcr.io/looplj/charts/axonhub
```

Resolve an exact chart version and inspect it before installation:

```bash
helm show chart oci://ghcr.io/looplj/charts/axonhub --version X.Y.Z
helm show values oci://ghcr.io/looplj/charts/axonhub --version X.Y.Z
```

Chart versions omit the leading `v`; application image tags normally retain it. Never rely on the source tree's placeholder `appVersion: latest` for production.

## Create explicit values

Start from `helm show values` for the exact chart version. Explicitly set:

- `axonhub.image.tag`
- `axonhub.replicaCount`
- `axonhub.env.AXONHUB_DB_DIALECT`
- `axonhub.env.AXONHUB_DB_DSN`
- Resource requests and limits
- Ingress enablement, class, hosts, and TLS
- AxonHub persistence when local file-backed data is used
- PostgreSQL enablement and persistence when using the bundled database

Prefer external PostgreSQL for production. When using bundled PostgreSQL, ensure the password embedded in `AXONHUB_DB_DSN` exactly matches `postgresql.auth.password`.

Do not use `axonhub.dbPassword`; it is not a current chart value. Inspect the chart instead of assuming defaults such as `ingress.enabled`.

## Handle secrets deliberately

The current chart renders `axonhub.env` and bundled PostgreSQL credentials as literal values. It does not expose native `valueFrom` or external-secret settings.

- Do not commit a values file containing a DSN or password.
- Restrict temporary values-file permissions and remove it according to the user's secret-handling policy.
- Remember that Helm stores release values in the cluster.
- For production secret integration, render and patch the manifests or extend the chart to consume Kubernetes Secrets or an approved external-secret system. Explain this limitation before deployment.

## Install or upgrade

Use a dedicated namespace and exact version:

```bash
helm upgrade --install axonhub oci://ghcr.io/looplj/charts/axonhub \
  --version X.Y.Z \
  --namespace axonhub \
  --create-namespace \
  --values /secure/path/values.yaml \
  --wait \
  --timeout 10m
```

Before upgrading, back up the database and record:

```bash
helm list --namespace axonhub
helm history axonhub --namespace axonhub
kubectl get pods,svc,ingress,pvc --namespace axonhub
```

## Verify

```bash
kubectl rollout status deployment/axonhub --namespace axonhub --timeout=5m
kubectl get pods,svc,ingress,pvc --namespace axonhub
kubectl logs deployment/axonhub --namespace axonhub --tail=100
kubectl port-forward service/axonhub 8090:8090 --namespace axonhub
```

Then verify `http://127.0.0.1:8090/health` and the initialization status. Validate ingress and TLS separately from in-cluster health.

## Roll back

- Use `helm history` to resolve the exact previous revision.
- Use `helm rollback axonhub <revision> --namespace axonhub --wait` only after assessing database compatibility.
- Do not uninstall the release or delete PVCs as a rollback mechanism.
- Restore a database backup only with explicit authorization and a verified target.
