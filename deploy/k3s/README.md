# TREK k3s + Argo CD Deployment

Self-contained Kubernetes manifests for deploying [TREK](https://github.com/liketrek/TREK) (`mauriceboe/trek:5.3.1`) on k3s with Traefik, cert-manager, SOPS/KSOPS, and Argo CD, following `/code/k3s-ops` conventions.

## What This Bundle Deploys

All namespaced resources target `namespace: default`:

| File | Resources |
| --- | --- |
| `kustomization.yaml` | Kustomize entry point referencing `trek.yaml`, `ingress.yaml`, and `ksops-generator.yaml`. |
| `trek.yaml` | `PersistentVolumeClaim` (`trek-data` 5Gi, `trek-uploads` 10Gi), `Deployment` (`trek`, 1 replica, `Recreate`), `Service` (`trek`, `ClusterIP:3000`). |
| `ingress.yaml` | Traefik HTTP redirect Ingress (`trek-http`, `web` + `kube-system-redirect-https@kubernetescrd`), Traefik HTTPS Ingress (`trek-https`, `websecure` + TLS), cert-manager `Certificate` (`trek-bizoft-id-cert`, `letsencrypt-prod`). |
| `ksops-generator.yaml` | KSOPS generator plugin (`viaduct.ai/v1`, `kind: ksops`) decrypting `./secrets.sops.yaml`. |
| `secrets.sops.yaml` | SOPS-encrypted `Secret` (`trek-secret`) containing `ENCRYPTION_KEY`. Encrypted with the `k3s-ops` age recipient and `encrypted_regex: ^(data|stringData)$`. |
| `argocd-application.yaml` | Standalone example Argo CD `Application` (not included in `kustomization.yaml`). |

## Configuration Reference

- **Image & version:** `mauriceboe/trek:5.3.1` in `trek.yaml` (`spec.template.spec.containers[0].image`).
- **Hostname / public URL:** default `trek.bizoft.id`. To change it, update:
  - `trek.yaml`: `APP_URL` and `ALLOWED_ORIGINS` (`https://<hostname>`)
  - `ingress.yaml`: `rules[].host`, `tls[].hosts[]`, `tls[].secretName`, `Certificate.metadata.name`, `Certificate.spec.commonName`, `Certificate.spec.dnsNames[]`, and `Certificate.spec.secretName`
- **PVC sizes & storage class:** `trek-data` (`5Gi`) mounted at `/app/data` and `trek-uploads` (`10Gi`) mounted at `/app/uploads`, both `ReadWriteOnce` using `storageClassName: ssd-local-path` with `argocd.argoproj.io/sync-options: Delete=false,Prune=false`.
  - `ssd-local-path` and `hdd-local-path` are the storage classes defined in `k3s-ops`; switch to `hdd-local-path` there if you prefer spinning disks.
  - If you need to pin scheduling to a specific node (for example `node-biz` as in other `k3s-ops` apps), add `spec.template.spec.affinity.nodeAffinity` to the Deployment in `trek.yaml`.
- **Resources:** requests `100m` CPU / `256Mi` memory; limits `500m` CPU / `512Mi` memory (matching the upstream Helm chart defaults).
- **Runtime environment:** `NODE_ENV=production`, `PORT=3000`, `APP_URL=https://trek.bizoft.id`, `ALLOWED_ORIGINS=https://trek.bizoft.id`, `TRUST_PROXY=1`, `FORCE_HTTPS=true`.
  - Optional: add `TZ` (for example `Asia/Jakarta`) to `env:` in `trek.yaml` for logs, reminders, and scheduled jobs.
- **Health probes:**
  - `startupProbe`: `GET /api/health` every `10s`, `failureThreshold: 60` (up to 10 minutes for first boot, migrations, or restores)
  - `livenessProbe`: `GET /api/health` every `30s` (process responsiveness only)
  - `readinessProbe`: `GET /api/health/ready` every `10s` (checks database connectivity and drain state)
- **Security context:** `podSecurityContext` sets `fsGroup: 1000` and `fsGroupChangePolicy: OnRootMismatch` so the container's `node` user (UID/GID 1000) has group access to `/app/data` and `/app/uploads` without recursively re-walking large volumes on every restart.

## Prerequisites

1. **DNS:** Create an `A`/`CNAME` record for `trek.bizoft.id` pointing to your k3s cluster's Traefik ingress IP before expecting cert-manager to issue the TLS certificate.
2. **Cluster components:** Traefik with the `kube-system-redirect-https@kubernetescrd` Middleware, cert-manager with the `letsencrypt-prod` `ClusterIssuer`, and Argo CD configured with KSOPS (`--enable-alpha-plugins --enable-exec` and the age private key).
3. **Argo CD sync from private/fork repo:** Ensure Argo CD has access to `https://github.com/andribiz/TREK.git` if deploying directly from this repository.

## Deploying With Argo CD

### Option 1: Copy into `k3s-ops` (auto-discovered by `apps` ApplicationSet)

```sh
cp -r deploy/k3s /code/k3s-ops/apps/trek
```

Remove `/code/k3s-ops/apps/trek/argocd-application.yaml` if desired (it is already excluded from `kustomization.yaml`, so the `apps` ApplicationSet will ignore it). Commit and push to `k3s-ops` `main`; the `apps` ApplicationSet deploys it into `namespace: default` with `prune: true`, `selfHeal: true`, and `ServerSideApply=true`.

### Option 2: Direct Argo CD Application

Apply the standalone example manifest (do not add it to `kustomization.yaml`):

```sh
kubectl apply -f deploy/k3s/argocd-application.yaml
```

This points Argo CD directly at `https://github.com/andribiz/TREK.git`, `targetRevision: main`, `path: deploy/k3s`.

## Managing Secrets With SOPS

`secrets.sops.yaml` is encrypted with the `k3s-ops` age recipient:

```
age1660vjygrsdnqdn88nzafjhlh2dmfqyj2fnen4kshyjw4ynw6u3eqnac356
```

It contains a generated 32-byte hex `ENCRYPTION_KEY` (base64-encoded under `data:`) so encrypted settings (API keys, MFA, SMTP, OIDC) survive pod and volume recreation. Do not rotate or replace `ENCRYPTION_KEY` on an existing installation without following TREK's encryption key rotation procedure (`wiki/Encryption-Key-Rotation.md`).

### Editing or Adding Optional Secret Keys

Edit `secrets.sops.yaml` in place with SOPS (using the `k3s-ops` `.sops.yaml` config or passing `--age` and `--encrypted-regex`):

```sh
sops --age age1660vjygrsdnqdn88nzafjhlh2dmfqyj2fnen4kshyjw4ynw6u3eqnac356 \
  --encrypted-regex '^(data|stringData)$' \
  deploy/k3s/secrets.sops.yaml
```

Because `data:` expects base64-encoded values, encode each new value before pasting:

```sh
printf '%s' 'your-value' | base64 -w0
```

`trek.yaml` already wires the following optional keys from `trek-secret` with `optional: true`, so adding any of them to `secrets.sops.yaml` takes effect on the next pod restart (no `trek.yaml` edit needed):

- `ADMIN_EMAIL` and `ADMIN_PASSWORD` (first boot only; both must be set together)
- `OIDC_CLIENT_SECRET` (pair with `OIDC_ISSUER` / `OIDC_CLIENT_ID` in `env:`)
- `UNSPLASH_ACCESS_KEY` (recommended on datacenter/VPS IPs where unauthenticated Unsplash is blocked)
- `PLACES_API_KEY` (Google Maps API key with Places API (New) enabled)
- `TREK_SERVICES_KEY`
- `AMAP_API_KEY` and `AMAP_API_SECRET`
- `VAPID_PRIVATE_KEY` (pair with `VAPID_PUBLIC_KEY` in `env:`)
- `SMTP_PASS`
- `MAPBOX_ACCESS_TOKEN`
- `CARTO_API_KEY`

Keep `ENCRYPTION_KEY` present and never commit plaintext secrets.

## First Login / Admin Account

`ADMIN_EMAIL` and `ADMIN_PASSWORD` are intentionally omitted from `secrets.sops.yaml`. On first boot with an empty database, TREK creates an initial admin user (`admin@trek.local`) with a randomly generated password printed to the pod logs:

```sh
kubectl logs -n default deploy/trek | grep -i password
```

Sign in and change the password immediately (or create your own admin account and disable/update the default).

## Storage and Backups

- `/app/data` (`trek-data` PVC) stores the SQLite database (`travel.db`), `JWT_SECRET` (`.jwt_secret`), installed plugins, pre-migration copies (`pre-migrate-*.db`), and TREK backups (`backups/`).
- `/app/uploads` (`trek-uploads` PVC) stores uploaded trip photos, covers, attachments, and videos.
- Both PVCs carry `argocd.argoproj.io/sync-options: Delete=false,Prune=false` so Argo CD pruning never deletes user data.
- Enable **Auto-Backup** in **Admin Panel > Backup** and copy archives from `/app/data/backups/` rather than copying the live `travel.db` mid-write. Treat backups with the same confidentiality as `/app/data` because archives may include sensitive metadata and secrets.
- For large backup restores or video uploads over Traefik, confirm your Traefik entrypoint/transport settings allow large bodies (500 MB+) and long-lived WebSocket connections on `/ws` and SSE streams on `/mcp`.

## Known Constraints

- **Single replica (`replicas: 1`):** TREK keeps rate limits, pending verification codes, permission cache, and WebSocket connections in process memory. Do not scale above 1 replica.
- **`Recreate` update strategy:** Required so the old pod stops before the new pod mounts the `ReadWriteOnce` PVCs and runs database migrations. Do not switch to `RollingUpdate`.
- **SQLite vs PostgreSQL:** SQLite on `trek-data` is the default and simplest setup for single-instance deployment. If you later move to PostgreSQL (for example CloudNativePG in `k3s-ops`), add `TREK_DB_URL` to `secrets.sops.yaml` and wire it as a required `secretKeyRef` in `trek.yaml` (see `wiki/Database-Postgres.md`). Even on PostgreSQL, keep `replicas: 1` and `strategy: Recreate`.

## Local Validation

```sh
kustomize build --enable-alpha-plugins --enable-exec deploy/k3s > /tmp/trek-rendered.yaml
kubeconform -strict -ignore-missing-schemas -summary /tmp/trek-rendered.yaml
sops -d deploy/k3s/secrets.sops.yaml > /dev/null
rm -f /tmp/trek-rendered.yaml
```
