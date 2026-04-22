# MongoDB Helm Chart

## Why MongoDB 4.4

The home server hardware does not support AVX (Advanced Vector Extensions) instructions. MongoDB 5.0 and later require AVX at the CPU level and will crash immediately at startup on hardware without it. MongoDB 4.4 is the latest release that does not require AVX, so it is pinned at `mongo:4.4`.

## Chart location

`rkamradt-helm-charts/mongodb/`

## Configuration

`values.yaml`:

```yaml
replicaCount: 1

image:
  repository: mongo
  tag: "4.4"
  pullPolicy: IfNotPresent

auth:
  rootUsername: admin
  existingSecret: mongodb-secret
  existingSecretKey: mongodb-root-password

storage:
  size: 5Gi
  storageClassName: ""  # uses cluster default

service:
  type: ClusterIP
  port: 27017

resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

## Pre-created secret

The root password is not stored in `values.yaml`. Instead the chart references a pre-existing Kubernetes Secret that must be created before ArgoCD deploys the chart:

```bash
kubectl create secret generic mongodb-secret \
  --from-literal=mongodb-root-password=<your-password> \
  --namespace=mongodb
```

The deployment reads it via `secretKeyRef`:

```yaml
env:
  - name: MONGO_INITDB_ROOT_USERNAME
    value: admin
  - name: MONGO_INITDB_ROOT_PASSWORD
    valueFrom:
      secretKeyRef:
        name: mongodb-secret
        key: mongodb-root-password
```

This keeps the password out of Git entirely.

## Internal connection string

Services inside the cluster connect to MongoDB at:

```
mongodb://admin:<password>@mongodb.mongodb.svc.cluster.local:27017
```

The hostname format is `<service-name>.<namespace>.svc.cluster.local`. Because MongoDB runs in the `mongodb` namespace and the Kubernetes Service is named `mongodb`, the hostname is `mongodb.mongodb.svc.cluster.local`.

## Storage

MongoDB data is persisted on a PersistentVolumeClaim:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mongodb-pvc
  namespace: mongodb
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

The cluster default StorageClass is used (leave `storageClassName` empty).

## Health probes

The chart uses `mongo --eval "db.adminCommand('ping')"` for both liveness and readiness probes, with a 30-second initial delay to allow MongoDB to start.
