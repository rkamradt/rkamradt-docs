# Runbook: Adding a Service

This runbook covers the end-to-end process of adding a new microservice to the platform so that it is deployed via ArgoCD and optionally accessible externally via Cloudflare Tunnel.

---

## Step 1: Create the service repo

Create a new GitHub repository for the service (e.g., `my-new-service`).

Include a `Dockerfile` and a GitHub Actions workflow that builds and pushes the image to `ghcr.io`:

```yaml
# .github/workflows/publish.yml
name: Publish

on:
  push:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  publish:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

---

## Step 2: Create the Helm chart in rkamradt-helm-charts

Clone `rkamradt-helm-charts` and create a chart directory:

```
rkamradt-helm-charts/
└── my-new-service/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── deployment.yaml
        └── service.yaml
```

`Chart.yaml`:

```yaml
apiVersion: v2
name: my-new-service
description: My new microservice
type: application
version: 0.1.0
appVersion: "1.0.0"
```

`values.yaml`:

```yaml
replicaCount: 1

image:
  repository: ghcr.io/rkamradt/my-new-service
  tag: "main"
  pullPolicy: Always

imagePullSecrets:
  - name: ghcr-secret

service:
  type: ClusterIP
  port: 8080

resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

---

## Step 3: Add the entry to apps/values.yaml

In `rkamradt-helm-charts/apps/values.yaml`, add:

```yaml
apps:
  # ... existing entries ...
  - name: my-new-service
    path: my-new-service
    namespace: rkamradt-platform
```

Commit and push. ArgoCD detects the change, creates the new child Application, and deploys the chart. Watch the ArgoCD UI or run:

```bash
argocd app get my-new-service
```

---

## Step 4: Create the ghcr-secret in the target namespace

If the namespace is new or if this is the first ghcr.io image in that namespace:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  --namespace=rkamradt-platform
```

ArgoCD creates the namespace automatically (via `CreateNamespace=true`), but the pull secret must exist before the pod can pull the image.

---

## Step 5: Add a Cloudflare Tunnel hostname route (optional)

If the service needs to be externally accessible:

1. Cloudflare Zero Trust dashboard → Networks → Tunnels → your tunnel → Public Hostnames → Add a public hostname
2. Hostname: `myservice.example.com`
3. Service URL: `http://my-new-service.rkamradt-platform:8080`
4. Save

No Kubernetes changes needed.

---

## Step 6: Add a Cloudflare Access application (optional)

If the service should require authentication before being accessible externally:

1. Cloudflare Zero Trust dashboard → Access → Applications → Add an application → Self-hosted
2. Application name: `My New Service`
3. Application domain: `myservice.example.com`
4. Session duration: `24h`
5. Identity provider: the Auth0 OIDC connector
6. Policy: Allow — Email ends in `@yourdomain.com` (or group-based)
7. Save

From this point, any browser hitting `myservice.example.com` must authenticate via Auth0 through Cloudflare Access before the request reaches the cluster.
