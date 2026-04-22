# Architecture Overview

## Platform goals

This is a personal sandbox for exploring event-driven architecture, Kubernetes operations, and GitOps patterns — not a production system. The priorities are experimentation and learning, not HA or cost optimisation.

## Full component diagram

```mermaid
flowchart TB
    subgraph Internet
        User[Browser / API client]
    end

    subgraph Cloudflare["Cloudflare (Edge)"]
        DNS[DNS]
        Access[Cloudflare Access\nZero Trust]
        Tunnel[Tunnel endpoint]
    end

    subgraph Auth["Auth0 (OIDC IdP)"]
        Auth0App1[OIDC connector\nfor Cloudflare]
        Auth0App2[OIDC app\nfor ArgoCD]
        Action[Custom Action\ngroup claims]
    end

    subgraph Cluster["Kubernetes (home cluster)"]
        cloudflared[cloudflared\nDaemonSet]

        subgraph argocd-ns["argocd namespace"]
            ArgoCD[ArgoCD]
        end

        subgraph clodapp-ns["clodapp namespace"]
            Webapp[clodapp\nReact + Auth0 SPA]
        end

        subgraph rkamradt-platform["rkamradt-platform namespace"]
            VUS[vehicleupdateservice]
            VQS[vehiclequeryservice]
            LUS[lotupdateservice]
            LQS[lotqueryservice]
            Mfg[manufacturing-service]
        end

        subgraph infra["infrastructure namespaces"]
            Kafka[Kafka + Zookeeper]
            Mongo[MongoDB 4.4]
            Postgres[PostgreSQL]
            Axon[Axon Server]
        end
    end

    subgraph GitHub
        GHCR[ghcr.io\ncontainer registry]
        HelmCharts[rkamradt-helm-charts\nGit repo]
    end

    User --> DNS --> Access --> Auth0App1 --> Action
    Access --> Tunnel --> cloudflared
    cloudflared --> ArgoCD
    cloudflared --> Webapp
    ArgoCD --> Auth0App2

    ArgoCD -->|watches| HelmCharts
    ArgoCD -->|deploys| Cluster

    VUS --> Kafka
    LUS --> Kafka
    Kafka --> VQS
    Kafka --> LQS
    Kafka --> Mfg

    VUS --> Mongo
    VQS --> Mongo
    LUS --> Mongo
    LQS --> Mongo
    Mfg --> Postgres

    GHCR --> Cluster
```

## Design decisions

### Cloudflare Tunnel instead of a public ingress

A home cluster has no static IP and no ability to open inbound ports on the router without significant risk. Cloudflare Tunnel solves this: `cloudflared` makes an outbound HTTPS connection to Cloudflare's edge. All traffic is proxied back through that connection. The cluster is never directly reachable from the internet.

### Auth0 as the OIDC provider

Auth0 has a generous free tier and supports multiple OIDC applications. Two are in use here: one for Cloudflare Access (which uses OIDC to verify users before allowing tunnel traffic through) and one for ArgoCD's own built-in OIDC login. A custom Auth0 Action injects group membership as claims so that ArgoCD can map groups to roles.

### App-of-apps pattern in ArgoCD

Rather than registering each service as a separate ArgoCD application manually, a single parent Application points at the `apps/` chart in `rkamradt-helm-charts`. That chart loops over `values.yaml` and generates one `Application` manifest per service. Adding a new service is a single-line change to `apps/values.yaml`.

### MongoDB 4.4

The home server hardware doesn't support AVX instructions. MongoDB 5.0+ requires AVX. MongoDB 4.4 is the latest version that runs without it.

### polyrepo services

Each microservice lives in its own Git repo. This keeps CI pipelines and GitHub Packages namespaces isolated. ArgoCD deploys from the central `rkamradt-helm-charts` repo rather than from each service repo directly.

## Namespaces

| Namespace | Contents |
|-----------|---------|
| `argocd` | ArgoCD itself |
| `rkamradt-platform` | vehicleevent and manufacturing microservices |
| `clodapp` | React SPA |
| `kafka` | Kafka + Zookeeper |
| `mongodb` | MongoDB |
| `postgresql` | PostgreSQL |
| `axon-server` | Axon Server |

## CI/CD flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant GA as GitHub Actions
    participant GHCR as ghcr.io
    participant Argo as ArgoCD
    participant K8S as Kubernetes

    Dev->>GH: git push
    GH->>GA: webhook trigger
    GA->>GA: build & test
    GA->>GHCR: push image
    GA->>GH: update helm chart values (image tag)
    Argo->>GH: poll for changes
    Argo->>K8S: apply manifests
```
