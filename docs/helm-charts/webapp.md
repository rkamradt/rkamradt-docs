# Webapp Helm Chart (clodapp)

## Overview

`clodapp` is a React 18 + Vite 5 single-page application that authenticates users via Auth0 and calls the api-gateway with the resulting access token. It is served as static assets from an nginx container.

See [clodapp service page](../services/clodapp.md) for full application details.

## Repository

`github.com/rkamradt/clodapp`. The container image is published to `ghcr.io/rkamradt/clodapp`.

## Chart location

`rkamradt-helm-charts/clodapp/`

## Configuration

`values.yaml` (base defaults):

```yaml
replicaCount: 1

image:
  repository: ghcr.io/rkamradt/clodapp
  tag: "latest"
  pullPolicy: Always

imagePullSecrets:
  - name: ghcr-secret

service:
  type: ClusterIP
  port: 80
  targetPort: 80

resources:
  requests:
    memory: 64Mi
    cpu: 50m
  limits:
    memory: 128Mi
    cpu: 200m
```

The `tag` in `values.yaml` is a fallback. The CI pipeline overwrites it by committing a `version-values.yaml` file alongside `values.yaml`:

```yaml
# clodapp/version-values.yaml — written by GitHub Actions on each build
image:
  tag: "sha-a1b2c3d"
```

ArgoCD merges both files (via `helm.valueFiles`) so the sha tag always takes precedence.

## Build and deploy pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (clodapp)
    participant GA as GitHub Actions
    participant GHCR as ghcr.io/rkamradt/clodapp
    participant HC as rkamradt-helm-charts
    participant Argo as ArgoCD

    Dev->>GH: git push to main
    GH->>GA: trigger build.yml
    GA->>GA: docker build (with Auth0 build args)
    GA->>GHCR: push :sha-<7chars>
    GA->>HC: write clodapp/version-values.yaml
    Argo->>HC: detect changed values
    Argo->>GHCR: pull new image
    Argo->>K8S: rolling update
```

Auth0 secrets (`VITE_AUTH0_DOMAIN`, `VITE_AUTH0_CLIENT_ID`, `VITE_AUTH0_AUDIENCE`) are passed as Docker build args from GitHub repository secrets and baked into the Vite bundle at build time.

## Why no Cloudflare Access

The webapp is publicly accessible. Cloudflare Access would force an Auth0 login at the edge before the user reaches the app — then the app would immediately redirect them to Auth0 again for its own PKCE flow. Instead, the app handles auth in the browser. Unauthenticated users see only a login button.

## ghcr-secret in the clodapp namespace

The pull secret must exist before ArgoCD can deploy:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  --namespace=clodapp
```
