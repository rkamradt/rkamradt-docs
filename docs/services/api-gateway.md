# api-gateway

A lightweight Go reverse proxy that validates Auth0 JWTs and forwards authenticated requests to upstream services. It is the single entry point for all API calls from clodapp; the SPA sends its access token in the `Authorization: Bearer` header and the gateway decides whether to forward or reject.

## Repository

`github.com/rkamradt/api-gateway`

## How it works

```mermaid
flowchart LR
    SPA[clodapp\nReact SPA] -->|Bearer token| GW[api-gateway\n:8080]
    GW -->|fetch JWKS| Auth0[Auth0\n/.well-known/jwks.json]
    GW -->|validate token| GW
    GW -->|X-User-ID header| VUS[vehicleupdateservice]
    GW -->|X-User-ID header| LUS[lotupdateservice]
    GW -->|etc.| Other[other upstreams]
```

On every request (except `/healthz`):

1. Extract the `Authorization: Bearer <token>` header
2. Validate the JWT signature against Auth0's JWKS (cached, refreshed automatically)
3. Verify issuer and audience claims
4. Forward the request to the matching upstream route with `X-User-ID` set to the JWT subject (`sub`)
5. Return `401 Unauthorized` if validation fails

## Configuration

The gateway is configured entirely through environment variables and a routes file mounted from a ConfigMap.

### Environment variables

| Variable | Required | Default | Purpose |
|----------|----------|---------|---------|
| `AUTH0_DOMAIN` | Yes | — | Auth0 tenant domain (e.g. `randyk.us.auth0.com`) |
| `AUTH0_AUDIENCE` | Yes | — | Expected audience claim (e.g. `https://api.kamradtfamily.net`) |
| `CORS_ORIGINS` | No | (none) | Comma-separated allowed origins for CORS |
| `PORT` | No | `8080` | Listen port |
| `ROUTES_FILE` | No | `/config/routes.yaml` | Path to the routes config file |

### Routes file

Routes are loaded from a YAML file mounted as a ConfigMap. Each route maps a URL prefix to an upstream ClusterIP service:

```yaml
routes:
  - prefix: /vehicles
    upstream: http://vehicleupdateservice.rkamradt-platform.svc.cluster.local:8080
    stripPrefix: false
  - prefix: /lots
    upstream: http://lotupdateservice.rkamradt-platform.svc.cluster.local:8080
    stripPrefix: false
```

`stripPrefix: true` removes the matched prefix before forwarding (useful when the upstream doesn't share the same path structure). Routes are evaluated in order; the first prefix match wins.

The ConfigMap is annotated with a `checksum/config` annotation so that Kubernetes rolls the Deployment whenever the routes change.

## Helm chart

Chart location: `rkamradt-helm-charts/api-gateway/`

Key `values.yaml` settings:

```yaml
image:
  repository: ghcr.io/rkamradt/api-gateway
  tag: "latest"

auth0:
  domain: randyk.us.auth0.com
  audience: https://api.kamradtfamily.net

corsOrigins: "https://clodapp.kamradtfamily.net"

routes: |
  routes: []
```

The `routes` value is the raw YAML string rendered into the ConfigMap. Edit `values.yaml` to add routes; ArgoCD will roll the Deployment automatically via the checksum annotation.

## JWT validation

The gateway uses [`lestrrat-go/jwx`](https://github.com/lestrrat-go/jwx) for JWT parsing and validation. On startup it fetches the JWKS from `https://<AUTH0_DOMAIN>/.well-known/jwks.json` and keeps it in a cache that refreshes automatically. Validation checks:

- Signature against the cached key set
- `iss` claim matches `https://<AUTH0_DOMAIN>/`
- `aud` claim matches `AUTH0_AUDIENCE`
- Token is not expired

## CORS

The gateway handles CORS preflight (`OPTIONS`) requests itself. It sets `Access-Control-Allow-Origin` to the request `Origin` if it appears in `CORS_ORIGINS`. Currently only `https://clodapp.kamradtfamily.net` is permitted. Credentials are allowed (`Access-Control-Allow-Credentials: true`).

## Health check

`GET /healthz` returns `200 OK` immediately with no auth required. Used by Kubernetes liveness and readiness probes.

## CI/CD

`build.yml` triggers on push to `main`:

1. Build and push `ghcr.io/rkamradt/api-gateway:sha-<7-char-sha>`
2. Clone `rkamradt-helm-charts` using `HELM_CHARTS_PAT`
3. Write `api-gateway/version-values.yaml`:

```yaml
image:
  tag: "sha-a1b2c3d"
```

ArgoCD merges this with `values.yaml` and rolls the Deployment.

## Adding a new upstream route

1. Edit `rkamradt-helm-charts/api-gateway/values.yaml` — add an entry under `routes`:

```yaml
routes: |
  routes:
    - prefix: /vehicles
      upstream: http://vehicleupdateservice.rkamradt-platform.svc.cluster.local:8080
      stripPrefix: false
    - prefix: /my-new-path
      upstream: http://my-new-service.rkamradt-platform.svc.cluster.local:8080
      stripPrefix: false
```

2. Commit and push. ArgoCD detects the ConfigMap checksum change and restarts the gateway pod within minutes.
