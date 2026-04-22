# App-of-Apps Pattern

## What it is

Instead of registering each Kubernetes application in ArgoCD by hand, the app-of-apps pattern uses a single parent ArgoCD Application that generates child Applications from a Helm chart. The parent watches a chart that loops over a list of services in `values.yaml` and produces one `Application` manifest per entry.

Adding a new service to the platform is a one-line change to `values.yaml`.

## Repository

`rkamradt-helm-charts` on GitHub. The parent chart lives in the `apps/` directory.

```
rkamradt-helm-charts/
└── apps/
    ├── Chart.yaml
    ├── values.yaml          ← the list of all services
    └── templates/
        └── applications.yaml  ← loops over values.apps
```

## values.yaml

```yaml
repoURL: https://github.com/rkamradt/rkamradt-helm-charts
targetRevision: main

apps:
  - name: axon-server
    path: axon-server
    namespace: axon-server
  - name: kafka
    path: kafka
    namespace: kafka
  - name: mongodb
    path: mongodb
    namespace: mongodb
  - name: postgresql
    path: postgresql
    namespace: postgresql
  - name: manufacturing-service
    path: manufacturing-service
    namespace: rkamradt-platform
  - name: vehicleupdateservice
    path: vehicleupdateservice
    namespace: rkamradt-platform
  - name: vehiclequeryservice
    path: vehiclequeryservice
    namespace: rkamradt-platform
  - name: lotupdateservice
    path: lotupdateservice
    namespace: rkamradt-platform
  - name: lotqueryservice
    path: lotqueryservice
    namespace: rkamradt-platform
  - name: clodapp
    path: clodapp
    namespace: clodapp
```

## Template

`apps/templates/applications.yaml` generates one ArgoCD `Application` per entry:

```yaml
{{- range .Values.apps }}
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: {{ .name }}
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: {{ $.Values.repoURL }}
    targetRevision: {{ $.Values.targetRevision }}
    path: {{ .path }}
    helm:
      valueFiles:
        - values.yaml
  destination:
    server: https://kubernetes.default.svc
    namespace: {{ .namespace }}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
---
{{- end }}
```

## Adding a new service

1. Create a Helm chart directory in `rkamradt-helm-charts` (e.g., `my-new-service/`)
2. Add `Chart.yaml`, `values.yaml`, and `templates/`
3. Add one line to `apps/values.yaml`:

```yaml
  - name: my-new-service
    path: my-new-service
    namespace: rkamradt-platform
```

4. Commit and push. ArgoCD detects the change to the parent `apps` Application and creates the new child Application, which then deploys the chart.

See [Adding a Service](../runbooks/adding-a-service.md) for the full runbook including tunnel and Access setup.

## Bootstrap

The parent `apps` Application itself is registered once with `kubectl apply`. See [ArgoCD — bootstrap](../infrastructure/argocd.md#app-of-apps-bootstrap).
