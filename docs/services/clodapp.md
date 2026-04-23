# clodapp

A React 18 + Vite 5 single-page application that serves as the platform's frontend. It authenticates users directly with Auth0 via the Auth0 React SDK, then uses the resulting access token to call the api-gateway on behalf of the user. The UI has a cyberpunk aesthetic — dark background, cyan accent, scanline overlay — matching the platform's visual identity.

## Repository

`github.com/rkamradt/clodapp`

## Tech stack

| Layer | Choice |
|-------|--------|
| Framework | React 18 |
| Build tool | Vite 5 |
| Auth | `@auth0/auth0-react` |
| Styles | Inline CSS template literal in `App.jsx` (no separate stylesheet) |
| Container | Node 20 Alpine (build) → nginx Alpine (serve) |

## Auth flow

```mermaid
sequenceDiagram
    participant User as Browser
    participant App as clodapp (React)
    participant Auth0
    participant GW as api-gateway

    User->>App: open app
    App->>App: Auth0Provider initialises
    App->>User: show UNAUTHENTICATED + login button
    User->>App: click "authenticate"
    App->>Auth0: loginWithRedirect()
    Auth0->>App: redirect back with code
    App->>Auth0: exchange code for tokens
    Auth0->>App: ID token + access token
    App->>User: show AUTHENTICATED, user info, token claims
    App->>GW: API call with Bearer <access token>
```

`main.jsx` wraps the app in `Auth0Provider` using `VITE_AUTH0_DOMAIN` and `VITE_AUTH0_CLIENT_ID`. `App.jsx` calls `getAccessTokenSilently()` after login to retrieve the access token for the api-gateway audience (`VITE_AUTH0_AUDIENCE`). The token payload (aud, exp, scope) is decoded and displayed in the UI.

## Environment variables

All three are baked in at build time by Vite (`import.meta.env`):

| Variable | Purpose |
|----------|---------|
| `VITE_AUTH0_DOMAIN` | Auth0 tenant domain (e.g. `randyk.us.auth0.com`) |
| `VITE_AUTH0_CLIENT_ID` | Auth0 SPA application client ID |
| `VITE_AUTH0_AUDIENCE` | API audience identifier (e.g. `https://api.kamradtfamily.net`) |

For local development create a `.env` file at the repo root:

```
VITE_AUTH0_DOMAIN=your-tenant.auth0.com
VITE_AUTH0_CLIENT_ID=your-client-id
VITE_AUTH0_AUDIENCE=https://api.kamradtfamily.net
```

## Dockerfile

Two-stage build:

```dockerfile
# Stage 1: build
FROM node:20-alpine AS builder
WORKDIR /app
ARG VITE_AUTH0_DOMAIN
ARG VITE_AUTH0_CLIENT_ID
ARG VITE_AUTH0_AUDIENCE
COPY package.json .
RUN npm install
COPY . .
RUN npm run build

# Stage 2: serve
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

The Auth0 build args are passed in from GitHub Actions secrets so they are never stored in the image layers.

## CI/CD

`build.yml` triggers on push to `main`:

1. Build and push image to `ghcr.io/rkamradt/clodapp:sha-<7-char-sha>` with Auth0 secrets as build args
2. Clone `rkamradt-helm-charts` using `HELM_CHARTS_PAT`
3. Write `clodapp/version-values.yaml` with the new tag:

```yaml
image:
  tag: "sha-a1b2c3d"
```

ArgoCD picks up the change and rolls out the new image automatically.

## Local development

```bash
npm install
# create .env with Auth0 credentials
npm run dev        # Vite dev server with HMR at http://localhost:5173
npm run build      # production build to dist/
npm run preview    # preview the production build
```

There is no test framework configured.

## Auth0 application settings

| Setting | Value |
|---------|-------|
| Application type | Single Page Application |
| Allowed Callback URLs | `https://clodapp.kamradtfamily.net` |
| Allowed Logout URLs | `https://clodapp.kamradtfamily.net` |
| Allowed Web Origins | `https://clodapp.kamradtfamily.net` |
| Token Endpoint Auth Method | None (PKCE) |

The audience (`https://api.kamradtfamily.net`) must be defined as an Auth0 API under Applications → APIs so that Auth0 issues a valid access token for the api-gateway.
