# rkamradt platform

A home Kubernetes platform built for experimenting with event-driven microservices, GitOps workflows, and Zero Trust networking. Everything runs on a home cluster — no managed cloud provider.

## Architecture at a glance

```mermaid
flowchart LR
    Internet -->|HTTPS| CF[Cloudflare Edge]
    CF -->|Zero Trust Access| CFA[Cloudflare Access\nOIDC via Auth0]
    CFA -->|Tunnel| CFT[cloudflared\nin-cluster]
    CFT --> K8S[Kubernetes Services]
    K8S --> ArgoCD
    K8S --> Webapp[clodapp\nReact SPA]
    Webapp -->|Bearer token| GW[api-gateway\nJWT validation]
    GW --> VehicleAPI[vehicleevent\nservices]
    GW --> Mfg[manufacturing\nservice]
```

Traffic never reaches the cluster over an open inbound port. The `cloudflared` daemon inside the cluster opens an outbound tunnel to Cloudflare, and all external traffic flows back through that tunnel. Cloudflare Access sits in front of selected services to enforce authentication before any request arrives at the cluster.

## Key components

| Component | Purpose |
|-----------|---------|
| Kubernetes | Home cluster, single node |
| ArgoCD | GitOps continuous delivery |
| Cloudflare Tunnel | Secure external access, no open ports |
| Cloudflare Access | Zero Trust auth layer |
| Auth0 | OIDC identity provider |
| MongoDB 4.4 | Document store (AVX-constrained) |
| GitHub Actions | CI/CD pipelines |
| ghcr.io | Container image registry |

## Quick links

- [Architecture overview](architecture/overview.md) — how all the pieces connect
- [ArgoCD setup](infrastructure/argocd.md) — GitOps and the app-of-apps bootstrap
- [Cloudflare Tunnel](infrastructure/cloudflare-tunnel.md) — how the tunnel works
- [Auth0 configuration](auth/auth0.md) — OIDC apps and group claims
- [Adding a service](runbooks/adding-a-service.md) — step-by-step runbook
