# Kubernetes

## Cluster

Single-node home cluster. No managed provider — just a bare machine running containerd and kubeadm (or equivalent). The cluster is not highly available by design; this is a learning environment.

## Namespaces

```
argocd              — ArgoCD continuous delivery
rkamradt-platform   — vehicleevent + manufacturing microservices
clodapp             — React SPA
kafka               — Kafka + Zookeeper
mongodb             — MongoDB
postgresql          — PostgreSQL
axon-server         — Axon Server
```

ArgoCD creates namespaces automatically via `syncOptions: CreateNamespace=true` in each Application manifest.

## Image pull secret

Services that pull from `ghcr.io` need a pull secret. Create it once per namespace:

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat> \
  --namespace=<namespace>
```

Reference it in `values.yaml`:

```yaml
imagePullSecrets:
  - name: ghcr-secret
```

## Storage

The cluster uses the default storage class for persistent volumes. MongoDB gets a 5Gi PVC; PostgreSQL manages its own storage via its StatefulSet.

## Resource limits

All charts define both `requests` and `limits`. Example from the MongoDB chart:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

## Useful commands

```bash
# See all workloads across platform namespaces
kubectl get pods -n rkamradt-platform
kubectl get pods -n kafka
kubectl get pods -n mongodb

# Follow logs for a service
kubectl logs -n rkamradt-platform deployment/vehicleupdateservice -f

# Check ArgoCD sync status
kubectl get applications -n argocd
```
