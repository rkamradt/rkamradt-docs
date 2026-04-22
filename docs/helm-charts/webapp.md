# Webapp Helm Chart (clodapp)

## Overview

`clodapp` is a React single-page application that authenticates users directly via Auth0 using the Auth0 SPA SDK. It is served as static assets from an Nginx container.

## Repository

`rkamradt-webapp` on GitHub. The container image is published to `ghcr.io/rkamradt/clodapp`.

## Chart location

`rkamradt-helm-charts/clodapp/`

## Configuration

`values.yaml`:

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

## Build pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (rkamradt-webapp)
    participant GA as GitHub Actions
    participant GHCR as ghcr.io/rkamradt/clodapp
    participant Argo as ArgoCD

    Dev->>GH: git push to main
    GH->>GA: trigger CI workflow
    GA->>GA: npm install && npm run build
    GA->>GHCR: docker build + push :latest
    Argo->>GHCR: pull on next sync
    Argo->>K8S: rolling update
```

`pullPolicy: Always` ensures each ArgoCD sync pulls the latest image even when the tag doesn't change.

## Auth0 SPA application config

A separate Auth0 application of type **Single Page Application** is configured for clodapp.

| Setting | Value |
|---------|-------|
| Allowed Callback URLs | `https://app.example.com` |
| Allowed Logout URLs | `https://app.example.com` |
| Allowed Web Origins | `https://app.example.com` |
| Token Endpoint Auth Method | None (PKCE) |

The Auth0 domain and client ID are baked into the React build as environment variables at build time.

## Why no Cloudflare Access

The webapp is a public-facing application. Cloudflare Access would intercept the user before they reach the app and force an Auth0 login at the edge — but then the app would immediately redirect them to Auth0 again for its own SPA authentication. The double-login would be confusing and unnecessary.

Instead, the app handles auth entirely in the browser using the Auth0 SPA SDK. Unauthenticated users can reach the app but see only a login button; the application enforces auth on any route that requires it.

## ghcr-secret in the clodapp namespace

The `ghcr-secret` pull secret must exist in the `clodapp` namespace before ArgoCD can deploy:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  --namespace=clodapp
```
