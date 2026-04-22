# Auth0

## Overview

Auth0 is the OIDC identity provider for the platform. Two Auth0 applications are configured: one for Cloudflare Access and one for ArgoCD. A custom Auth0 Action injects group membership as JWT claims so that downstream systems can use groups for role-based access.

## Applications

### 1. Cloudflare Access OIDC connector

Cloudflare Access uses this application to verify user identity before allowing traffic through the tunnel.

| Setting | Value |
|---------|-------|
| Type | Regular Web Application |
| Allowed Callback URLs | The Cloudflare Access OIDC callback URL (found in Zero Trust dashboard → Settings → Authentication) |
| Allowed Logout URLs | `https://your-team.cloudflareaccess.com/cdn-cgi/access/logout` |

In the Cloudflare Zero Trust dashboard, configure the OIDC provider under Settings → Authentication → Add new → OpenID Connect, and supply the Auth0 domain, client ID, and client secret.

### 2. ArgoCD OIDC application

ArgoCD uses this application for its own login screen. Users are redirected to Auth0, authenticate, and are returned to ArgoCD with an ID token.

| Setting | Value |
|---------|-------|
| Type | Regular Web Application |
| Allowed Callback URLs | `https://argocd.example.com/auth/callback` |
| Allowed Logout URLs | `https://argocd.example.com` |

ArgoCD `argocd-cm` ConfigMap excerpt:

```yaml
oidc.config: |
  name: Auth0
  issuer: https://<your-auth0-domain>/
  clientID: <argocd-app-client-id>
  clientSecret: $oidc.auth0.clientSecret
  requestedScopes:
    - openid
    - profile
    - email
    - groups
  requestedIDTokenClaims:
    groups:
      essential: true
```

The `$oidc.auth0.clientSecret` reference pulls the value from the `argocd-secret` Kubernetes Secret.

## Custom Action: inject group claims

Auth0 does not include group memberships in tokens by default. A custom Action in the Login flow adds them.

In Auth0: Actions → Library → Build Custom → Login / Post Login:

```javascript
exports.onExecutePostLogin = async (event, api) => {
  const namespace = 'https://your-domain/';
  if (event.authorization) {
    api.idToken.setCustomClaim(`${namespace}groups`, event.authorization.roles);
    api.accessToken.setCustomClaim(`${namespace}groups`, event.authorization.roles);
  }
};
```

Assign roles to users in Auth0 → User Management → Users → select user → Roles tab.

ArgoCD RBAC maps the group claim to ArgoCD roles in `argocd-rbac-cm`:

```yaml
policy.csv: |
  g, admin, role:admin
  g, viewer, role:readonly
scopes: '[groups]'
```

## Adding a new user

1. Auth0 dashboard → User Management → Users → Create User
2. Enter email and a temporary password
3. After creation, go to the user's Roles tab and assign the appropriate role (`admin` or `viewer`)
4. The user can log in via any protected service; Auth0 will prompt them to change their password on first login

## Rotating client secrets

See [Rotating Secrets](../runbooks/rotating-secrets.md).
