# ArgoCD

## Overview

ArgoCD is the GitOps engine for the platform. It watches `rkamradt-helm-charts` on GitHub and continuously reconciles the cluster state to match what is declared in Git. Auto-sync and self-heal are enabled for all applications, so any drift is corrected automatically.

## App-of-apps bootstrap

The platform uses the [app-of-apps pattern](../helm-charts/app-of-apps.md). All services are declared in a single parent Application that generates child Applications from `apps/values.yaml`.

### One-time bootstrap

This is the only manual `kubectl` command needed after installing ArgoCD:

```bash
kubectl apply -n argocd -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: apps
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/rkamradt/rkamradt-helm-charts
    targetRevision: main
    path: apps
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
EOF
```

After this, ArgoCD takes over. Every application listed in `apps/values.yaml` is created automatically.

## How auto-sync works

Each generated Application has:

```yaml
syncPolicy:
  automated:
    prune: true      # resources removed from Git are deleted from the cluster
    selfHeal: true   # manual cluster edits are reverted to match Git
  syncOptions:
    - CreateNamespace=true
```

ArgoCD polls the Git repo every 3 minutes by default. When a change is detected (e.g., a new image tag in `values.yaml`) it applies the updated manifests immediately.

## Adding a new service

1. Add a Helm chart directory to `rkamradt-helm-charts`
2. Add an entry to `apps/values.yaml`:

```yaml
apps:
  - name: my-new-service
    path: my-new-service
    namespace: rkamradt-platform
```

3. Commit and push. ArgoCD picks up the change within minutes and deploys the new service.

See [Adding a Service](../runbooks/adding-a-service.md) for the full runbook.

## Auth0 OIDC login

ArgoCD is configured with Auth0 as its OIDC provider. Users log in with their Auth0 account; group membership (injected by the Auth0 custom Action) maps to ArgoCD roles.

See [Auth0](../auth/auth0.md) for the Auth0 application setup.

## Accessing the UI

ArgoCD is exposed externally via Cloudflare Tunnel, protected by Cloudflare Access. Navigate to the ArgoCD hostname configured in your tunnel. You will be challenged by Cloudflare Access first, then redirected to Auth0 for login.

## Useful CLI commands

```bash
# Install argocd CLI
brew install argocd

# List all applications
argocd app list

# Check sync status of a specific app
argocd app get vehicleupdateservice

# Force a sync
argocd app sync vehicleupdateservice

# View recent events
argocd app history vehicleupdateservice

# Rollback to a previous version
argocd app rollback vehicleupdateservice 3
```
