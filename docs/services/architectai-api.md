# architectai-api

Express backend for ArchitectAI. Proxies calls to the Anthropic API, persists service ecosystems per Auth0 user in MongoDB, and proxies GitHub push/pull keeping the personal access token server-side. All routes except `/health` require a valid Auth0 JWT.

## Repository

`github.com/rkamradt/architectai-api`

## Tech stack

| Layer | Choice |
|-------|--------|
| Runtime | Node 20 |
| Framework | Express 4 |
| Auth | `express-oauth2-jwt-bearer` |
| Database | MongoDB 4.4 (shared cluster in `mongodb` namespace) |
| Container | Node 20 Alpine |

## API routes

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/health` | None | Liveness check |
| POST | `/api/messages` | JWT | Proxy to Anthropic `POST /v1/messages` |
| GET | `/api/ecosystem` | JWT | Load user's service ecosystem from MongoDB |
| PUT | `/api/ecosystem` | JWT | Save user's service ecosystem to MongoDB |
| GET | `/api/github/config` | JWT | Load GitHub config (token masked as `••••••••`) |
| PUT | `/api/github/config` | JWT | Save GitHub config (token stored server-side) |
| POST | `/api/github/pull` | JWT | Fetch `ecosystem.json` from configured GitHub repo |
| POST | `/api/github/push` | JWT | Commit files to configured GitHub repo |

## Auth flow

Every request (except `/health`) passes through `express-oauth2-jwt-bearer`, which validates the Bearer token against the Auth0 JWKS endpoint. The `sub` claim is used as the per-user key in MongoDB.

## Environment variables

Injected at runtime from the `architectai-api-secrets` Kubernetes secret:

| Variable | Value |
|----------|-------|
| `ANTHROPIC_API_KEY` | Anthropic API key (`sk-ant-...`) |
| `MONGODB_URI` | `mongodb://architectai:PASSWORD@mongodb.mongodb:27017/architectai` |
| `AUTH0_ISSUER_BASE_URL` | `https://randyk.us.auth0.com/` |
| `AUTH0_AUDIENCE` | `https://api.architect.kamradtfamily.net` |
| `FRONTEND_URL` | `https://architect.kamradtfamily.net` |

!!! note "MongoDB hostname"
    MongoDB runs in the `mongodb` namespace, so the hostname in the URI is `mongodb.mongodb`, not `mongodb.rkamradt-platform`.

For local development create `.env.local` (never commit):

```
ANTHROPIC_API_KEY=sk-ant-...
MONGODB_URI=mongodb://localhost:27017/architectai
AUTH0_ISSUER_BASE_URL=https://randyk.us.auth0.com/
AUTH0_AUDIENCE=https://api.architect.kamradtfamily.net
FRONTEND_URL=http://localhost:5173
PORT=3001
```

Run locally with:

```bash
node -r dotenv/config server.js
```

Or port-forward MongoDB from the cluster:

```bash
kubectl port-forward -n mongodb svc/mongodb 27017:27017
```

## Kubernetes secret

```bash
kubectl create secret generic architectai-api-secrets \
  --namespace=rkamradt-platform \
  --from-literal=ANTHROPIC_API_KEY=sk-ant-... \
  --from-literal=MONGODB_URI=mongodb://architectai:PASSWORD@mongodb.mongodb:27017/architectai \
  --from-literal=AUTH0_ISSUER_BASE_URL=https://randyk.us.auth0.com/ \
  --from-literal=AUTH0_AUDIENCE=https://api.architect.kamradtfamily.net \
  --from-literal=FRONTEND_URL=https://architect.kamradtfamily.net
```

## MongoDB setup

Connect to the MongoDB pod:

```bash
kubectl exec -it -n mongodb <mongo-pod> -- mongo -u admin -p <password> --authenticationDatabase admin
```

The root password is in `kubectl get secret -n mongodb mongodb-secret`.

Create the dedicated user:

```js
use architectai
db.createUser({
  user: "architectai",
  pwd: "PASSWORD",
  roles: [{ role: "readWrite", db: "architectai" }]
})
```

## Dockerfile

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY server.js .
EXPOSE 8080
CMD ["node", "server.js"]
```

## CI/CD

`publish.yml` triggers on push to `main`. Pushes to `ghcr.io/rkamradt/architectai-api:main`. ArgoCD deploys automatically via the helm chart.

## Helm chart

Chart: `architectai-api/` in `rkamradt-helm-charts`. Namespace: `rkamradt-platform`.

| Setting | Value |
|---------|-------|
| Service type | ClusterIP |
| Port | 8080 |
| Image | `ghcr.io/rkamradt/architectai-api:main` |
| Secrets | `envFrom: architectai-api-secrets` |
| Liveness probe | `GET /health` |

## Cloudflare

Tunnel hostname: `api.architect.kamradtfamily.net` → `http://architectai-api.rkamradt-platform:8080`

No Cloudflare Access policy — Auth0 JWT validation in Express handles API security.
