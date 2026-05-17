# Part 4: Security

---

## 4.1 Mutual TLS (mTLS)

### How mTLS Works in Istio

```
┌────────────────────────────────────────────────────────────────┐
│                        istiod (Citadel)                        │
│                                                                │
│  1. Issues SPIFFE identity certificates to each workload       │
│  2. Rotates certificates automatically (24h default)           │
│  3. Pushes certs via SDS (Secret Discovery Service)            │
│                                                                │
│  Identity format: spiffe://<trust-domain>/ns/<ns>/sa/<sa>      │
│  Example: spiffe://cluster.local/ns/production/sa/api-service  │
└───────────────┬──────────────────────────┬─────────────────────┘
                │ SDS (cert push)          │ SDS (cert push)
                ▼                          ▼
┌───────────────────────┐    mTLS    ┌───────────────────────┐
│  Envoy Proxy (client) │◄──────────►│  Envoy Proxy (server) │
│                       │            │                       │
│  - Presents client    │            │  - Validates client   │
│    certificate        │            │    certificate        │
│  - Validates server   │            │  - Presents server    │
│    certificate        │            │    certificate        │
│  - TLS 1.3            │            │  - TLS 1.3            │
└───────────────────────┘            └───────────────────────┘
```

### SPIFFE Identity

Istio uses SPIFFE (Secure Production Identity Framework for Everyone) for workload identity:

| Component | Description |
|-----------|-------------|
| **Trust Domain** | Root of identity hierarchy (default: `cluster.local`) |
| **SPIFFE ID** | `spiffe://<trust-domain>/ns/<namespace>/sa/<service-account>` |
| **SVID** | X.509 certificate encoding the SPIFFE ID |
| **Certificate Lifetime** | 24 hours (default), auto-rotated |
| **Root CA** | Self-signed by istiod, or plugged into external CA |

### PeerAuthentication

Controls mTLS behavior for workloads.

```yaml
# Mesh-wide: enforce STRICT mTLS everywhere
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system           # Mesh-wide when in istio-system
spec:
  mtls:
    mode: STRICT                    # STRICT | PERMISSIVE | DISABLE | UNSET

---
# Namespace-level: STRICT for production
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT

---
# Workload-level: PERMISSIVE for a specific service (migration period)
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: legacy-service
  namespace: production
spec:
  selector:
    matchLabels:
      app: legacy-service
  mtls:
    mode: PERMISSIVE                # Accept both mTLS and plaintext

---
# Port-level: different modes per port
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: api-service
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  mtls:
    mode: STRICT
  portLevelMtls:
    8080:
      mode: STRICT
    9090:
      mode: PERMISSIVE              # Metrics port accepts plaintext
```

### mTLS Modes

| Mode | Behavior | Use Case |
|------|----------|----------|
| **STRICT** | Only accept mTLS connections | Production (after migration) |
| **PERMISSIVE** | Accept both mTLS and plaintext | Migration period, non-mesh clients |
| **DISABLE** | No mTLS (plaintext only) | Debugging, external services |
| **UNSET** | Inherit from parent (namespace → mesh) | Default behavior |

### Plugging in External CA

```yaml
# Use cert-manager as Istio CA
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  values:
    pilot:
      env:
        EXTERNAL_CA: ISTIOD_RA_KUBERNETES_API
  meshConfig:
    defaultConfig:
      proxyMetadata:
        ISTIO_META_CERT_SIGNER: istio-system

---
# Or use custom root CA
# Mount your CA cert and key into istiod
# Create secret in istio-system:
# kubectl create secret generic cacerts -n istio-system \
#   --from-file=ca-cert.pem \
#   --from-file=ca-key.pem \
#   --from-file=root-cert.pem \
#   --from-file=cert-chain.pem
```

---

## 4.2 Request Authentication (JWT)

### RequestAuthentication

Validates JWT tokens on incoming requests.

```yaml
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  jwtRules:
    # Auth0
    - issuer: "https://myapp.auth0.com/"
      jwksUri: "https://myapp.auth0.com/.well-known/jwks.json"
      audiences:
        - "https://api.myapp.com"
      forwardOriginalToken: true
      outputPayloadToHeader: x-jwt-payload
    
    # Azure AD
    - issuer: "https://login.microsoftonline.com/<tenant-id>/v2.0"
      jwksUri: "https://login.microsoftonline.com/<tenant-id>/discovery/v2.0/keys"
      audiences:
        - "<client-id>"
    
    # Google
    - issuer: "https://accounts.google.com"
      jwksUri: "https://www.googleapis.com/oauth2/v3/certs"

    # Custom issuer with token location
    - issuer: "https://auth.internal.com"
      jwksUri: "https://auth.internal.com/.well-known/jwks.json"
      fromHeaders:
        - name: x-custom-auth
          prefix: "Bearer "
      fromParams:
        - "access_token"
      fromCookies:
        - "session_token"
      outputClaimToHeaders:
        - header: x-user-id
          claim: sub
        - header: x-user-email
          claim: email
        - header: x-user-role
          claim: role
```

### JWT Validation Flow

```
Client Request
    │
    │  Authorization: Bearer <JWT>
    ▼
┌──────────────────────────┐
│     Envoy Sidecar        │
│                          │
│  1. Extract JWT from     │
│     header/param/cookie  │
│                          │
│  2. Validate signature   │
│     using JWKS           │
│                          │
│  3. Check issuer,        │
│     audience, expiry     │
│                          │
│  4. Extract claims →     │
│     request.auth.*       │
│                          │
│  5. Forward to AuthZ     │
│     policy evaluation    │
└──────────┬───────────────┘
           │
           ▼
    AuthorizationPolicy
    (uses claims for decisions)
```

---

## 4.3 Authorization Policy

### AuthorizationPolicy

Fine-grained access control based on workload identity, JWT claims, HTTP attributes, and more.

```yaml
# DENY-first: deny all traffic to production namespace
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  {}                                # Empty spec = deny all

---
# ALLOW specific traffic
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: api-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  action: ALLOW
  rules:
    # Rule 1: Allow frontend service to call GET/POST
    - from:
        - source:
            principals:
              - "cluster.local/ns/production/sa/frontend"
            namespaces:
              - "production"
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/*", "/api/v2/*"]
            ports: ["8080"]
      when:
        - key: request.headers[x-request-id]
          notValues: [""]
    
    # Rule 2: Allow authenticated users with admin role
    - from:
        - source:
            requestPrincipals:
              - "https://auth.example.com/*"
      to:
        - operation:
            methods: ["GET", "POST", "PUT", "DELETE"]
            paths: ["/api/admin/*"]
      when:
        - key: request.auth.claims[role]
          values: ["admin"]
    
    # Rule 3: Allow health checks from any source
    - to:
        - operation:
            methods: ["GET"]
            paths: ["/health", "/ready"]

---
# DENY specific patterns
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-external-admin
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  action: DENY
  rules:
    # Deny admin access from outside the mesh
    - from:
        - source:
            notNamespaces:
              - "production"
              - "staging"
      to:
        - operation:
            paths: ["/admin/*", "/internal/*"]

---
# CUSTOM action (delegate to external authz)
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ext-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  action: CUSTOM
  provider:
    name: opa-authz                 # Defined in meshConfig
  rules:
    - to:
        - operation:
            paths: ["/api/*"]
```

### Authorization Policy Evaluation Order

```
Request arrives
    │
    ▼
┌──────────────────────┐
│  1. CUSTOM policies   │──── If matched → delegate to external provider
│     (evaluated first) │     External returns ALLOW → continue
│                       │     External returns DENY → reject (403)
└──────────┬───────────┘
           │ (no CUSTOM match, or CUSTOM allows)
           ▼
┌──────────────────────┐
│  2. DENY policies     │──── If ANY rule matches → reject (403)
│     (evaluated next)  │
└──────────┬───────────┘
           │ (no DENY match)
           ▼
┌──────────────────────┐
│  3. ALLOW policies    │──── If ALLOW policies exist:
│     (evaluated last)  │       - Rule matches → allow
│                       │       - No match → reject (403)
│                       │     If NO ALLOW policies exist:
│                       │       - Allow (implicit allow)
└──────────────────────┘
```

### Policy Source Fields

| Field | Matches On | Example |
|-------|-----------|---------|
| `principals` | mTLS identity (SPIFFE ID) | `cluster.local/ns/prod/sa/frontend` |
| `notPrincipals` | Negated identity | `cluster.local/ns/*/sa/untrusted` |
| `requestPrincipals` | JWT `iss/sub` | `https://accounts.google.com/12345` |
| `namespaces` | Source namespace | `production`, `staging` |
| `ipBlocks` | Source IP CIDR | `10.0.0.0/8` |
| `remoteIpBlocks` | Original client IP (via XFF) | `203.0.113.0/24` |

### Policy Operation Fields

| Field | Matches On | Example |
|-------|-----------|---------|
| `methods` | HTTP method | `GET`, `POST`, `DELETE` |
| `paths` | URL path (supports wildcard) | `/api/*`, `/health` |
| `ports` | Destination port | `8080`, `443` |
| `hosts` | Host header | `api.example.com` |
| `notPaths` | Negated path | `/public/*` |

### Policy Condition Fields (when)

| Key | Description | Example Values |
|-----|-------------|---------------|
| `request.headers[name]` | HTTP header value | `["Bearer *"]` |
| `request.auth.claims[name]` | JWT claim value | `["admin"]` |
| `request.auth.audiences` | JWT audience | `["api.example.com"]` |
| `source.ip` | Source IP | `["10.0.0.0/8"]` |
| `source.namespace` | Source namespace | `["production"]` |
| `source.principal` | Source identity | `["cluster.local/ns/prod/sa/api"]` |
| `destination.port` | Destination port | `["8080"]` |
| `connection.sni` | TLS SNI | `["api.example.com"]` |

---

## 4.4 External Authorization

### Configuring External Authz Provider

```yaml
# meshConfig extensionProviders
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    extensionProviders:
      # OPA (Open Policy Agent)
      - name: opa-authz
        envoyExtAuthzGrpc:
          service: opa.opa-system.svc.cluster.local
          port: 9191
          includeRequestBodyInCheck:
            maxRequestBytes: 4096
            allowPartialMessage: true
          timeout: 2s
      
      # Custom HTTP authz service
      - name: custom-authz
        envoyExtAuthzHttp:
          service: authz-service.auth.svc.cluster.local
          port: 8080
          includeRequestHeadersInCheck:
            - authorization
            - x-forwarded-for
            - x-request-id
          headersToUpstreamOnAllow:
            - x-user-id
            - x-user-role
          headersToDownstreamOnDeny:
            - www-authenticate
          pathPrefix: /check
          timeout: 3s
```

### OPA Policy Example (Rego)

```rego
# policy.rego — deployed to OPA service
package istio.authz

import future.keywords.if
import future.keywords.in

default allow := false

# Allow health checks
allow if {
    input.attributes.request.http.method == "GET"
    input.attributes.request.http.path == "/health"
}

# Allow admin users to any endpoint
allow if {
    claims := decode_jwt(input.attributes.request.http.headers.authorization)
    "admin" in claims.roles
}

# Allow users to their own resources
allow if {
    claims := decode_jwt(input.attributes.request.http.headers.authorization)
    glob.match("/api/v1/users/{id}/*", ["/"], input.attributes.request.http.path)
    path_user_id := split(input.attributes.request.http.path, "/")[5]
    path_user_id == claims.sub
}

# Rate limit: deny if too many requests (using external data)
deny if {
    rate_data := http.send({
        "url": "http://rate-limiter:8080/check",
        "method": "POST",
        "body": {"client": input.attributes.source.principal},
    })
    rate_data.body.exceeded == true
}
```

---

## 4.5 Certificate Management

### Certificate Rotation

```yaml
# Customize certificate lifetime and rotation
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      proxyMetadata:
        SECRET_TTL: 12h              # Certificate lifetime (default: 24h)
        SECRET_GRACE_PERIOD_RATIO: "0.5"  # Rotate at 50% of lifetime
        SECRET_ROTATION_CHECK_INTERVAL: 10m
  values:
    pilot:
      env:
        CITADEL_SELF_SIGNED_CA_CERT_TTL: 87600h    # Root CA: 10 years
        WORKLOAD_CERT_TTL: 24h                      # Workload cert: 24h
        MAX_WORKLOAD_CERT_TTL: 720h                 # Max allowed: 30 days
```

### Verifying mTLS Status

```bash
# Check if mTLS is enabled between services
istioctl x describe pod <pod-name> -n <namespace>

# Check proxy certificates
istioctl proxy-config secret <pod-name> -n <namespace>

# View certificate details
istioctl proxy-config secret <pod-name> -n <namespace> -o json | \
  jq '.dynamicActiveSecrets[0].secret.tlsCertificate.certificateChain.inlineBytes' | \
  tr -d '"' | base64 -d | openssl x509 -text -noout

# Check PeerAuthentication policies
kubectl get peerauthentication --all-namespaces

# Verify AuthorizationPolicy
kubectl get authorizationpolicy --all-namespaces

# Test mTLS enforcement
# From a pod WITHOUT sidecar → should fail if STRICT
kubectl exec -it <non-mesh-pod> -- curl http://api-service.production:8080/health
# Expected: connection refused or reset

# From a pod WITH sidecar → should succeed
kubectl exec -it <mesh-pod> -c istio-proxy -- \
  curl http://api-service.production:8080/health
```

---

## 4.6 Security Best Practices

### Defense in Depth Strategy

```
Layer 1: Network Policy (L3/L4)
  └── Kubernetes NetworkPolicy or Calico/Cilium policies
  └── Block traffic at IP/port level

Layer 2: mTLS (L4)
  └── PeerAuthentication STRICT mode
  └── Only mesh workloads can communicate

Layer 3: Authorization Policy (L7)
  └── Fine-grained HTTP-level access control
  └── Path, method, header, JWT claim matching

Layer 4: Request Authentication (L7)
  └── JWT validation at the mesh edge
  └── Token-based identity verification

Layer 5: External Authorization (L7)
  └── OPA or custom policy engine
  └── Complex business logic, rate limiting
```

### Production Security Checklist

```yaml
# 1. Enforce STRICT mTLS mesh-wide
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT

---
# 2. Default deny-all in sensitive namespaces
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: production
spec:
  {}

---
# 3. Explicitly allow only required paths
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-frontend-to-api
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/production/sa/frontend"
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/*"]

---
# 4. Restrict egress to known services only
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: production
spec:
  outboundTrafficPolicy:
    mode: REGISTRY_ONLY

---
# 5. Require JWT for external-facing services
apiVersion: security.istio.io/v1
kind: RequestAuthentication
metadata:
  name: require-jwt
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-gateway
  jwtRules:
    - issuer: "https://auth.example.com"
      jwksUri: "https://auth.example.com/.well-known/jwks.json"
      audiences: ["https://api.example.com"]

---
# 6. Deny requests without valid JWT
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-gateway
  action: DENY
  rules:
    - from:
        - source:
            notRequestPrincipals: ["*"]
      to:
        - operation:
            paths: ["/api/*"]
            notPaths: ["/api/public/*", "/health", "/ready"]
```

### Common Security Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| PERMISSIVE mTLS left in production | Plaintext traffic accepted | Switch to STRICT after migration |
| No default deny policy | Any mesh service can call any other | Add deny-all per namespace |
| JWT validation without AuthZ | Valid tokens accepted regardless of claims | Combine RequestAuthentication + AuthorizationPolicy |
| Wildcard principal in ALLOW | Over-permissive access | Use specific SPIFFE IDs |
| Not scoping Sidecar egress | Services can reach any external endpoint | Use REGISTRY_ONLY + ServiceEntry |
| Using `ipBlocks` in cloud | IPs change with pod restarts | Use `principals` (identity-based) |
| Forgetting port-level mTLS | Metrics/health ports block non-mesh scrapers | Set PERMISSIVE for metrics ports |

---

*Next: [Part 5 — Observability](05-observability.md)*
