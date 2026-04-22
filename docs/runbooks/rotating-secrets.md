# Runbook: Rotating Secrets

## MongoDB root password

The MongoDB root password lives in a Kubernetes Secret (`mongodb-secret` in the `mongodb` namespace). It is not stored in Git.

1. Generate a new password.

2. Update the Kubernetes Secret:

```bash
kubectl create secret generic mongodb-secret \
  --from-literal=mongodb-root-password=<new-password> \
  --namespace=mongodb \
  --dry-run=client -o yaml | kubectl apply -f -
```

3. Restart MongoDB so it picks up the new secret:

```bash
kubectl rollout restart deployment/mongodb -n mongodb
```

4. Update any services that connect to MongoDB with the new password. Each service reads the password from its own Secret or environment variable — update those Secrets in the relevant namespaces and restart the affected Deployments:

```bash
kubectl rollout restart deployment/vehicleupdateservice -n rkamradt-platform
kubectl rollout restart deployment/vehiclequeryservice -n rkamradt-platform
# etc.
```

!!! warning
    MongoDB 4.4 stores the hashed password in the `admin` database. Updating the Secret only changes what is passed to the container as `MONGO_INITDB_ROOT_PASSWORD` — this only takes effect for a fresh initialisation. If MongoDB's data directory already exists, you must update the password inside the running Mongo shell first:

    ```bash
    kubectl exec -it -n mongodb deployment/mongodb -- mongo -u admin -p <old-password> --authenticationDatabase admin
    > db.changeUserPassword("admin", "<new-password>")
    ```

    Then update the Secret and restart.

---

## cloudflared tunnel token

The tunnel token is stored in a Kubernetes Secret (`cloudflared-token` in the `cloudflared` namespace). Rotating it involves generating a new token in Cloudflare and replacing the Secret.

1. In the Cloudflare Zero Trust dashboard: Networks → Tunnels → your tunnel → Configure → delete the existing connector and create a new one, or use the "Rotate token" option if available.

2. Copy the new token.

3. Update the Secret:

```bash
kubectl create secret generic cloudflared-token \
  --from-literal=token=<new-token> \
  --namespace=cloudflared \
  --dry-run=client -o yaml | kubectl apply -f -
```

4. Restart cloudflared:

```bash
kubectl rollout restart deployment/cloudflared -n cloudflared
```

5. Verify the tunnel reconnects in the Cloudflare dashboard (status should return to Healthy within a minute).

---

## Auth0 client secrets

Each Auth0 application (Cloudflare OIDC connector, ArgoCD) has a client secret that may need rotation if it is compromised or as a routine security practice.

### Cloudflare Access OIDC connector

1. Auth0 dashboard → Applications → the Cloudflare connector app → Settings → scroll to Client Secret → rotate.
2. Copy the new secret.
3. Cloudflare Zero Trust dashboard → Settings → Authentication → your Auth0 OIDC provider → edit → update the Client Secret field.
4. Save. Active sessions are not immediately invalidated; new logins will use the new secret.

### ArgoCD OIDC application

1. Auth0 dashboard → Applications → the ArgoCD app → Settings → rotate the Client Secret.
2. Copy the new secret.
3. Update the ArgoCD secret in the cluster:

```bash
kubectl patch secret argocd-secret -n argocd \
  -p '{"stringData": {"oidc.auth0.clientSecret": "<new-secret>"}}'
```

4. Restart the ArgoCD server to reload the secret:

```bash
kubectl rollout restart deployment/argocd-server -n argocd
```

5. Verify login still works by opening the ArgoCD UI and authenticating.
