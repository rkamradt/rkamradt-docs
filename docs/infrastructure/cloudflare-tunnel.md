# Cloudflare Tunnel

## How it works

Cloudflare Tunnel creates an outbound-only connection from inside the cluster to Cloudflare's edge. No inbound ports need to be opened on the router or firewall. The `cloudflared` daemon establishes the tunnel; Cloudflare proxies incoming HTTPS requests back through it to the target service.

```mermaid
flowchart LR
    Browser -->|HTTPS| CF[Cloudflare Edge]
    CF -->|Tunnel connection| cloudflared[cloudflared\nin cluster]
    cloudflared -->|ClusterIP| Service[Kubernetes Service]
```

The cluster is never directly reachable from the internet. There is no LoadBalancer, no NodePort exposed, and no ingress controller required.

## cloudflared in Kubernetes

`cloudflared` runs as a Deployment in the cluster. It authenticates to Cloudflare using a tunnel token stored as a Kubernetes Secret.

### Creating the secret

Generate a tunnel token in the Cloudflare Zero Trust dashboard (Networks → Tunnels → create tunnel → copy token), then:

```bash
kubectl create secret generic cloudflared-token \
  --from-literal=token=<your-tunnel-token> \
  --namespace=cloudflared
```

### Deployment

A minimal `cloudflared` Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudflared
  namespace: cloudflared
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cloudflared
  template:
    metadata:
      labels:
        app: cloudflared
    spec:
      containers:
        - name: cloudflared
          image: cloudflare/cloudflared:latest
          args:
            - tunnel
            - --no-autoupdate
            - run
          env:
            - name: TUNNEL_TOKEN
              valueFrom:
                secretKeyRef:
                  name: cloudflared-token
                  key: token
```

## Hostname routes

Each externally accessible service gets a hostname route configured in the Cloudflare dashboard under Networks → Tunnels → your tunnel → Public Hostnames.

| Hostname | Service (in-cluster) | Protected by Access |
|----------|----------------------|---------------------|
| `argocd.example.com` | `argocd-server.argocd:443` | Yes |
| `app.example.com` | `clodapp.clodapp:80` | No (Auth0 SPA handles auth) |

Routes map a public hostname to an internal ClusterIP service address. The format is `<service-name>.<namespace>:<port>`.

## Adding a new hostname route

1. In the Cloudflare Zero Trust dashboard: Networks → Tunnels → your tunnel → Public Hostnames → Add a public hostname
2. Set the hostname (e.g., `myservice.example.com`)
3. Set the service URL to the ClusterIP address: `http://myservice.rkamradt-platform:8080`
4. Optionally add a Cloudflare Access application to protect it (see [Cloudflare Access](../auth/cloudflare-access.md))

No Kubernetes changes are needed — the tunnel picks up the new route from Cloudflare's config automatically.

## TLS

Cloudflare terminates TLS at the edge. Traffic between Cloudflare and `cloudflared` is encrypted by the tunnel itself. Traffic from `cloudflared` to in-cluster services is plain HTTP (ClusterIP, private network).
