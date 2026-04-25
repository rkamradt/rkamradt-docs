# architectai

A React + Vite single-page application that serves as an AI-powered microservice architect. Users describe a system in natural language; ArchitectAI — backed by Claude — decomposes it into bounded-context services with API surfaces, event contracts, and dependency graphs. The result can be pushed as `ecosystem.json` + `spec.md` to a GitHub repo for downstream Claude Code workflows.

## Repository

`github.com/rkamradt/architectai`

## Tech stack

| Layer | Choice |
|-------|--------|
| Framework | React 18 |
| Build tool | Vite |
| Auth | `@auth0/auth0-react` |
| Container | Node 20 Alpine (build) → nginx Alpine (serve) |
| Backend | `architectai-api` (see separate service doc) |

## Auth flow

```mermaid
sequenceDiagram
    participant User as Browser
    participant App as architectai (React)
    participant Auth0
    participant API as architectai-api

    User->>App: open app
    App->>App: Auth0Provider initialises
    App->>User: show SIGN IN screen
    User->>App: click "SIGN IN"
    App->>Auth0: loginWithRedirect()
    Auth0->>App: redirect back with code
    App->>Auth0: exchange code for tokens
    Auth0->>App: access token
    App->>API: all calls with Bearer <access token>
    API->>Auth0: validate JWT
    Auth0->>API: ok
    API->>App: data
```

`main.jsx` wraps the app in `Auth0Provider`. `App.jsx` calls `getAccessTokenSilently()` and passes the token on every request to `architectai-api` via the `api()` helper.

## Environment variables

Baked in at build time via Docker `ARG` → Vite `import.meta.env`:

| Variable | Value |
|----------|-------|
| `VITE_AUTH0_DOMAIN` | `randyk.us.auth0.com` |
| `VITE_AUTH0_CLIENT_ID` | `ZfrHoOchU1H96Iryj5a8DpnUBJOBanjO` |
| `VITE_AUTH0_AUDIENCE` | `https://api.architect.kamradtfamily.net` |
| `VITE_API_BASE_URL` | `https://api.architect.kamradtfamily.net` |

For local development create `.env.local` at the repo root (never commit):

```
VITE_AUTH0_DOMAIN=randyk.us.auth0.com
VITE_AUTH0_CLIENT_ID=ZfrHoOchU1H96Iryj5a8DpnUBJOBanjO
VITE_AUTH0_AUDIENCE=https://api.architect.kamradtfamily.net
VITE_API_BASE_URL=http://localhost:3001
```

## Dockerfile

Two-stage build (`Dockerfile.frontend` → `Dockerfile` in repo):

```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
ARG VITE_AUTH0_DOMAIN
ARG VITE_AUTH0_CLIENT_ID
ARG VITE_AUTH0_AUDIENCE
ARG VITE_API_BASE_URL
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

## CI/CD

`publish.yml` triggers on push to `main`. Builds image with Auth0 env vars as `build-args` and pushes to `ghcr.io/rkamradt/architectai:main`. ArgoCD deploys automatically via the helm chart.

## Auth0 application settings

| Setting | Value |
|---------|-------|
| Application type | Single Page Application |
| Allowed Callback URLs | `https://architect.kamradtfamily.net, http://localhost:5173` |
| Allowed Logout URLs | `https://architect.kamradtfamily.net, http://localhost:5173` |
| Allowed Web Origins | `https://architect.kamradtfamily.net, http://localhost:5173` |
| Token Endpoint Auth Method | None (PKCE) |

The audience `https://api.architect.kamradtfamily.net` must exist as an Auth0 API under Applications → APIs.

## Helm chart

Chart: `architectai/` in `rkamradt-helm-charts`. Namespace: `rkamradt-platform`.

| Setting | Value |
|---------|-------|
| Service type | ClusterIP |
| Port | 80 |
| Image | `ghcr.io/rkamradt/architectai:main` |

## Cloudflare

Tunnel hostname: `architect.kamradtfamily.net` → `http://architectai.rkamradt-platform:80`

No Cloudflare Access policy — the app's own Auth0 login gate handles authentication.

## Local development

```bash
# Terminal 1 — backend
cd architectai-api
node -r dotenv/config server.js

# Terminal 2 — frontend
cd architectai
npm run dev
# http://localhost:5173
```
