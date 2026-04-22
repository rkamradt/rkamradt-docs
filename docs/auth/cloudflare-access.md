# Cloudflare Access

## Overview

Cloudflare Access sits in front of selected services as a Zero Trust authentication layer. Before any request reaches the cluster, Cloudflare validates that the user has authenticated via Auth0 and meets the configured policy. Users who aren't authenticated are shown a login prompt at the Cloudflare edge — the cluster never sees unauthenticated traffic.

## How it works

```mermaid
sequenceDiagram
    participant User as Browser
    participant CF as Cloudflare Access
    participant Auth0
    participant Tunnel as cloudflared
    participant Svc as Kubernetes Service

    User->>CF: GET https://argocd.example.com
    CF->>CF: check Access JWT cookie
    CF->>Auth0: redirect to OIDC login
    Auth0->>CF: ID token
    CF->>CF: evaluate policy
    CF->>Tunnel: forward request + Cf-Access-Jwt-Assertion header
    Tunnel->>Svc: forward to ClusterIP
    Svc->>User: response
```

## Protected services

| Hostname | Access Application | Policy |
|----------|--------------------|--------|
| `argocd.example.com` | ArgoCD Access App | Allow group: admin |

The webapp (`clodapp`) is not behind Cloudflare Access. It is a public-facing React SPA that handles its own authentication via Auth0 directly in the browser.

## Policy setup

In the Cloudflare Zero Trust dashboard: Access → Applications → Add an application → Self-hosted.

- **Application domain**: the public hostname (e.g., `argocd.example.com`)
- **Session duration**: 24h (adjust to taste)
- **Identity provider**: the Auth0 OIDC connector configured under Settings → Authentication
- **Policy**: Allow — Email ends in `@yourdomain.com` (or use group membership if the IdP passes groups)

## OIDC callback workaround

ArgoCD has its own OIDC login flow (redirecting to Auth0) that runs after Cloudflare Access has already authenticated the user. This creates a double-redirect situation: Cloudflare Access completes its OIDC exchange and sets a cookie, then ArgoCD initiates its own separate OIDC exchange with Auth0.

During the ArgoCD OIDC callback, Cloudflare Access intercepts the redirect back from Auth0 to ArgoCD and treats it as a new unauthenticated request (because the callback URL path doesn't have the Access JWT cookie yet). This breaks the flow silently.

**Workaround**: After Cloudflare Access shows its login page and you authenticate, you are redirected to ArgoCD. If ArgoCD then redirects you to Auth0 and Auth0 sends you back, the Access login page may appear again. Click the "Login with Auth0" button a second time — this reuses the existing Auth0 session without prompting for credentials again and completes the ArgoCD OIDC handshake.

This is a known limitation of layering two OIDC flows on the same hostname. A proper fix would be to configure ArgoCD to accept the Cloudflare Access JWT directly instead of running its own OIDC flow, but that requires custom ArgoCD configuration.

## Bypassing Access for health checks

If a liveness or readiness probe needs to reach a protected service from outside the cluster, it will be blocked by Access. The solution is to keep probes internal (in-cluster ClusterIP) and only expose external hostnames via the tunnel — probes never go through the tunnel.
