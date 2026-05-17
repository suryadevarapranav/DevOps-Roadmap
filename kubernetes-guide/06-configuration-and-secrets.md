# Part 6: Configuration and Secrets

---

## 6.1 ConfigMaps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_HOST: "postgres.default.svc.cluster.local"
  DATABASE_PORT: "5432"
  LOG_LEVEL: "info"
  nginx.conf: |
    server {
      listen 80;
      location / {
        proxy_pass http://web:8080;
      }
    }
```

### Using ConfigMaps

```yaml
spec:
  containers:
    - name: app
      # As environment variables
      envFrom:
        - configMapRef:
            name: app-config

      # Specific keys as env vars
      env:
        - name: DB_HOST
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: DATABASE_HOST

      # As mounted files
      volumeMounts:
        - name: config
          mountPath: /etc/nginx/nginx.conf
          subPath: nginx.conf           # Mount single file, not entire dir
  volumes:
    - name: config
      configMap:
        name: app-config
        items:
          - key: nginx.conf
            path: nginx.conf
```

### Immutable ConfigMaps (K8s 1.21+)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config-v2
immutable: true        # Cannot be updated after creation — improves performance
data:
  LOG_LEVEL: "warn"
```

---

## 6.2 Secrets

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: cG9zdGdyZXM=      # base64 encoded "postgres"
  password: c3VwZXJzZWNyZXQ=  # base64 encoded "supersecret"
```

```bash
# Create secrets imperatively
kubectl create secret generic db-credentials \
  --from-literal=username=postgres \
  --from-literal=password=supersecret

kubectl create secret generic tls-cert \
  --from-file=tls.crt=./server.crt \
  --from-file=tls.key=./server.key

kubectl create secret tls app-tls \
  --cert=./tls.crt \
  --key=./tls.key
```

### Secret Types

| Type | Usage |
|------|-------|
| `Opaque` | Arbitrary key-value data (default) |
| `kubernetes.io/tls` | TLS certificate and key |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/basic-auth` | Username and password |
| `kubernetes.io/ssh-auth` | SSH private key |
| `kubernetes.io/service-account-token` | ServiceAccount token (auto-created) |

### External Secrets Management

| Tool | Description |
|------|-------------|
| **External Secrets Operator** | Syncs secrets from AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, HashiCorp Vault → K8s Secrets |
| **Sealed Secrets** | Encrypt secrets for safe Git storage; controller decrypts in-cluster |
| **Vault Secrets Operator** | HashiCorp Vault native integration |

```yaml
# External Secrets Operator example
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

---

*Next: [Part 7 — Security](07-security.md)*
