# Part 7: Security

---

## 7.1 Security Model — Defense in Depth

```
┌─────────────────────────────────────────────────────────────────┐
│                      Supply Chain Security                       │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                    Cluster Security                        │  │
│  │  ┌─────────────────────────────────────────────────────┐  │  │
│  │  │                  Network Security                    │  │  │
│  │  │  ┌───────────────────────────────────────────────┐  │  │  │
│  │  │  │              Workload Security                 │  │  │  │
│  │  │  │  ┌─────────────────────────────────────────┐  │  │  │  │
│  │  │  │  │           Container Security             │  │  │  │  │
│  │  │  │  │  ┌───────────────────────────────────┐  │  │  │  │  │
│  │  │  │  │  │         Runtime Security           │  │  │  │  │  │
│  │  │  │  │  └───────────────────────────────────┘  │  │  │  │  │
│  │  │  │  └─────────────────────────────────────────┘  │  │  │  │
│  │  │  └───────────────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

The Kubernetes security model is layered. A breach at one layer should be contained by the layers beneath it. Every production cluster should implement controls at **every** layer — no single mechanism is sufficient.

---

## 7.2 Authentication

Authentication answers: **"Who are you?"** Kubernetes does not have a built-in user database. All identity is external.

### Identity Types

| Type | How It Works | Typical Use |
|------|-------------|-------------|
| **X.509 Client Certificates** | CN = username, O = group. Signed by cluster CA. | Admin access, kubeadm bootstrap |
| **Bearer Tokens** | Static token file or ServiceAccount tokens | Automation, CI/CD |
| **OIDC (OpenID Connect)** | Delegates to external IdP (Okta, Azure AD, Google, Keycloak) | Human users in production |
| **Webhook Token Auth** | API server calls external service to validate tokens | Custom auth systems |
| **ServiceAccount Tokens** | Projected JWT tokens, auto-mounted to pods | Pod-to-API-server communication |

### OIDC Authentication Flow

```
User → kubectl → IdP (Okta/Azure AD) → id_token (JWT)
                                              │
kubectl --token=<id_token> → API Server → validates JWT signature
                                          extracts claims:
                                            username = email claim
                                            groups = groups claim
```

```yaml
# API server flags for OIDC
--oidc-issuer-url=https://accounts.google.com
--oidc-client-id=kubernetes
--oidc-username-claim=email
--oidc-groups-claim=groups
--oidc-username-prefix="oidc:"
--oidc-groups-prefix="oidc:"
```

### ServiceAccount Tokens (Projected, K8s 1.22+)

Since Kubernetes 1.22, ServiceAccount tokens are **bound tokens** — short-lived JWTs projected into pods with audience, expiry, and bound object reference. The legacy long-lived secret-based tokens are deprecated.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app
  namespace: production
automountServiceAccountToken: false   # Opt out unless needed
```

```yaml
# Explicitly request a projected token
spec:
  containers:
    - name: app
      image: myapp:1.0.0
      volumeMounts:
        - name: token
          mountPath: /var/run/secrets/tokens
  volumes:
    - name: token
      projected:
        sources:
          - serviceAccountToken:
              path: api-token
              expirationSeconds: 3600    # 1 hour, auto-rotated
              audience: "https://my-api.example.com"
```

### Authentication Best Practices

1. **Never use static tokens or basic auth** in production.
2. **Use OIDC** for all human access with short-lived tokens.
3. **Disable automount** of ServiceAccount tokens on pods that don't call the API.
4. **Use distinct ServiceAccounts** per workload — never share the `default` SA.
5. **Rotate client certificates** and ensure CRL/OCSP validation.

---

## 7.3 Authorization — RBAC

Authorization answers: **"What are you allowed to do?"** RBAC (Role-Based Access Control) is the standard authorization mode.

### RBAC Primitives

```
                    Namespace-scoped          Cluster-scoped
                  ┌──────────────────┐    ┌──────────────────────┐
 Permission Set   │      Role        │    │     ClusterRole      │
                  └────────┬─────────┘    └──────────┬───────────┘
                           │                         │
                  ┌────────┴─────────┐    ┌──────────┴───────────┐
 Binding          │   RoleBinding    │    │  ClusterRoleBinding  │
                  └──────────────────┘    └──────────────────────┘
```

A **Role** defines what actions are allowed. A **RoleBinding** grants that Role to a user, group, or ServiceAccount. ClusterRole/ClusterRoleBinding operate cluster-wide.

### Role and ClusterRole

```yaml
# Namespace-scoped Role
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
  - apiGroups: [""]                  # "" = core API group
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["pods/log"]          # Subresource
    verbs: ["get"]

---
# Cluster-scoped ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-reader
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["metrics.k8s.io"]
    resources: ["nodes"]
    verbs: ["get", "list"]
```

### Verbs Reference

| Verb | HTTP Method | Description |
|------|------------|-------------|
| `get` | GET (single) | Read a specific resource |
| `list` | GET (collection) | List resources |
| `watch` | GET (streaming) | Watch for changes |
| `create` | POST | Create a resource |
| `update` | PUT | Replace a resource |
| `patch` | PATCH | Partially modify a resource |
| `delete` | DELETE (single) | Delete a resource |
| `deletecollection` | DELETE (collection) | Delete multiple resources |
| `impersonate` | — | Act as another user/group |
| `bind` | — | Bind a role (for escalation prevention) |
| `escalate` | — | Modify a role beyond own permissions |

### RoleBinding and ClusterRoleBinding

```yaml
# Grant 'pod-reader' Role to user 'jane' in 'production' namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jane-pod-reader
  namespace: production
subjects:
  - kind: User
    name: jane@example.com          # From OIDC email claim
    apiGroup: rbac.authorization.k8s.io
  - kind: Group
    name: oidc:platform-team        # OIDC group with prefix
    apiGroup: rbac.authorization.k8s.io
  - kind: ServiceAccount
    name: monitoring-agent
    namespace: monitoring            # SA namespace (required)
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

---
# Grant ClusterRole 'node-reader' cluster-wide
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: oncall-node-reader
subjects:
  - kind: Group
    name: oidc:oncall-engineers
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: node-reader
  apiGroup: rbac.authorization.k8s.io
```

### Built-in ClusterRoles

| ClusterRole | Permissions | Use Case |
|------------|-------------|----------|
| `cluster-admin` | Everything (superuser) | Break-glass, initial setup only |
| `admin` | Full access within a namespace (no resource quotas) | Namespace owner |
| `edit` | Read/write most resources (no roles, no bindings) | Developer |
| `view` | Read-only (no secrets) | Read-only access, dashboards |

### Aggregated ClusterRoles

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: monitoring-endpoints
  labels:
    rbac.authorization.k8s.io/aggregate-to-view: "true"    # Auto-added to 'view'
    rbac.authorization.k8s.io/aggregate-to-edit: "true"    # Auto-added to 'edit'
    rbac.authorization.k8s.io/aggregate-to-admin: "true"   # Auto-added to 'admin'
rules:
  - apiGroups: ["monitoring.coreos.com"]
    resources: ["servicemonitors", "prometheusrules"]
    verbs: ["get", "list", "watch"]
```

### RBAC Audit — Who Can Do What?

```bash
# Check if a user can perform an action
kubectl auth can-i create deployments --namespace production --as jane@example.com
kubectl auth can-i '*' '*' --as system:serviceaccount:kube-system:default

# List all permissions for a user
kubectl auth can-i --list --as jane@example.com --namespace production

# Find all bindings for a subject
kubectl get rolebindings,clusterrolebindings --all-namespaces \
  -o json | jq '.items[] | select(.subjects[]?.name=="jane@example.com")'
```

### RBAC Best Practices

1. **Principle of least privilege**: Start with zero permissions, add only what's needed.
2. **Bind to groups, not users**: Manage access via IdP group membership.
3. **Never grant `cluster-admin`** to applications or CI/CD. Scope narrowly.
4. **Use namespace-scoped Roles** wherever possible over ClusterRoles.
5. **Audit regularly**: Use `kubectl auth can-i --list` and tools like `rbac-lookup`, `rakkess`.
6. **Prevent privilege escalation**: Users cannot grant permissions they don't already have (built-in).

---

## 7.4 Admission Control

Admission controllers intercept requests **after** authentication and authorization but **before** persistence to etcd. Two phases:

```
Request → AuthN → AuthZ → Mutating Admission → Validating Admission → etcd
```

### Built-in Admission Controllers

| Controller | Type | What It Does |
|-----------|------|-------------|
| `NamespaceLifecycle` | Validating | Prevents operations in terminating/non-existent namespaces |
| `LimitRanger` | Mutating + Validating | Applies default resource limits from LimitRange |
| `ResourceQuota` | Validating | Enforces namespace resource quotas |
| `ServiceAccount` | Mutating | Auto-mounts SA tokens, creates default SA |
| `PodSecurity` | Validating | Enforces Pod Security Standards (replaced PodSecurityPolicy) |
| `MutatingAdmissionWebhook` | Mutating | Calls external webhooks to modify resources |
| `ValidatingAdmissionWebhook` | Validating | Calls external webhooks to validate resources |
| `ValidatingAdmissionPolicy` | Validating | In-process CEL-based validation (K8s 1.30+ GA) |

### Dynamic Admission Webhooks

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingWebhookConfiguration
metadata:
  name: image-policy
webhooks:
  - name: validate-image.example.com
    admissionReviewVersions: ["v1"]
    sideEffects: None
    failurePolicy: Fail              # Fail or Ignore if webhook is down
    matchPolicy: Equivalent
    timeoutSeconds: 5
    rules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["pods"]
    clientConfig:
      service:
        name: image-policy-webhook
        namespace: security
        path: "/validate"
      caBundle: <base64-encoded-CA>
    namespaceSelector:
      matchExpressions:
        - key: environment
          operator: In
          values: ["production", "staging"]
```

### ValidatingAdmissionPolicy (CEL-based, K8s 1.30+)

No webhook server needed — validation logic runs in-process using CEL (Common Expression Language).

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-resource-limits
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: >
        object.spec.template.spec.containers.all(c,
          has(c.resources) && has(c.resources.limits) &&
          has(c.resources.limits.memory) && has(c.resources.limits.cpu)
        )
      message: "All containers must have CPU and memory limits set"
      reason: Invalid

---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-resource-limits-binding
spec:
  policyName: require-resource-limits
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        enforce-limits: "true"
```

---

## 7.5 Pod Security Standards (PSS) and Pod Security Admission (PSA)

Pod Security Standards replaced the deprecated PodSecurityPolicy (removed in K8s 1.25). They define three security profiles enforced by the built-in Pod Security Admission controller.

### Security Profiles

| Profile | Description | Restrictions |
|---------|-------------|-------------|
| **Privileged** | No restrictions at all | None — unrestricted |
| **Baseline** | Prevents known privilege escalations | No hostNetwork, hostPID, hostIPC; no privileged containers; restricted volume types; no hostPath |
| **Restricted** | Heavily restricted, hardened | Everything in Baseline + must run as non-root, drop ALL capabilities, seccomp required, read-only root filesystem recommended |

### Enforcement Modes

| Mode | Behavior |
|------|----------|
| `enforce` | Reject pods that violate the policy |
| `audit` | Allow but log violations to audit log |
| `warn` | Allow but return warnings to kubectl user |

### Applying Pod Security Standards

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/audit-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/warn-version: latest
```

### Restricted-Compliant Pod Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-app
spec:
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      image: myapp:1.0.0
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        capabilities:
          drop: ["ALL"]
        seccompProfile:
          type: RuntimeDefault
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

### Migration from PodSecurityPolicy

```bash
# Step 1: Audit current state (dry-run)
kubectl label --dry-run=server --overwrite ns production \
  pod-security.kubernetes.io/enforce=restricted

# Step 2: Apply audit + warn first (non-blocking)
kubectl label ns production \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted

# Step 3: Monitor audit logs for violations, fix workloads

# Step 4: Enforce
kubectl label ns production \
  pod-security.kubernetes.io/enforce=restricted
```

---

## 7.6 OPA Gatekeeper and Kyverno

For policies beyond what Pod Security Standards cover, use a policy engine.

### OPA Gatekeeper

```yaml
# ConstraintTemplate — defines the policy logic (Rego)
apiVersion: templates.gatekeeper.sh/v1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        openAPIV3Schema:
          type: object
          properties:
            labels:
              type: array
              items:
                type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        violation[{"msg": msg}] {
          provided := {label | input.review.object.metadata.labels[label]}
          required := {label | label := input.parameters.labels[_]}
          missing := required - provided
          count(missing) > 0
          msg := sprintf("Missing required labels: %v", [missing])
        }

---
# Constraint — applies the template
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: require-team-label
spec:
  enforcementAction: deny         # deny | dryrun | warn
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
    namespaces: ["production"]
  parameters:
    labels: ["team", "cost-center"]
```

### Kyverno (YAML-native, no Rego)

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-labels
spec:
  validationFailureAction: Enforce     # Enforce | Audit
  background: true
  rules:
    - name: require-team-label
      match:
        any:
          - resources:
              kinds: ["Deployment"]
              namespaces: ["production"]
      validate:
        message: "label 'team' is required"
        pattern:
          metadata:
            labels:
              team: "?*"

    - name: add-default-network-policy
      match:
        any:
          - resources:
              kinds: ["Namespace"]
      generate:
        apiVersion: networking.k8s.io/v1
        kind: NetworkPolicy
        name: default-deny
        namespace: "{{request.object.metadata.name}}"
        data:
          spec:
            podSelector: {}
            policyTypes:
              - Ingress
              - Egress
```

### Gatekeeper vs Kyverno

| Feature | Gatekeeper | Kyverno |
|---------|-----------|---------|
| Policy Language | Rego (learning curve) | YAML (native K8s) |
| Mutation | Yes (assign/modify) | Yes (mutate rules) |
| Generation | No | Yes (auto-create resources) |
| Image Verification | Via external data | Built-in (cosign, Notary) |
| Audit | Yes (constraint status) | Yes (policy reports) |
| Maturity | CNCF Graduated | CNCF Incubating |
| Best For | Complex logic, existing OPA investment | Simplicity, teams that prefer YAML |

---

## 7.7 Network Security

### NetworkPolicy (L3/L4)

Covered in [Part 4 — Networking](04-networking.md). Key recap:

```yaml
# Default deny all — apply to every production namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Then explicitly allow only required communication paths.

### Cilium Network Policies (L7)

Cilium extends NetworkPolicy with L7 (application-layer) filtering.

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: api-l7-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: web
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "GET"
                path: "/api/v1/.*"
              - method: "POST"
                path: "/api/v1/orders"
                headers:
                  - 'Content-Type: application/json'
```

### Service Mesh mTLS

For workload-to-workload encryption (mutual TLS), deploy a service mesh:

| Mesh | mTLS | Approach |
|------|------|----------|
| **Istio** | Automatic | Envoy sidecar proxy |
| **Linkerd** | Automatic | Rust micro-proxy |
| **Cilium Service Mesh** | Automatic | eBPF (no sidecar) |

```yaml
# Istio PeerAuthentication — enforce mTLS cluster-wide
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system       # Mesh-wide when in istio-system
spec:
  mtls:
    mode: STRICT                # STRICT | PERMISSIVE | DISABLE
```

---

## 7.8 Secrets Management

### Built-in Secrets Limitations

Kubernetes Secrets are base64-encoded, **not encrypted**. By default they are stored in plaintext in etcd. This is not acceptable for production.

### Encryption at Rest

```yaml
# /etc/kubernetes/encryption-config.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <base64-encoded-32-byte-key>
      - identity: {}             # Fallback for reading unencrypted secrets
```

```bash
# API server flag
--encryption-provider-config=/etc/kubernetes/encryption-config.yaml
```

### KMS Provider (Production)

Delegate encryption to a cloud KMS — the encryption key never leaves the KMS boundary.

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - kms:
          apiVersion: v2
          name: aws-kms
          endpoint: unix:///var/run/kmsplugin/socket.sock
      - identity: {}
```

### External Secrets Operator (Detailed)

Syncs secrets from external stores into Kubernetes Secrets.

```yaml
# ClusterSecretStore — connection to external provider
apiVersion: external-secrets.io/v1beta1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets-sa
            namespace: external-secrets

---
# ExternalSecret — what to sync
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  refreshInterval: 15m
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
    template:
      type: Opaque
      data:
        DATABASE_URL: "postgresql://{{ .username }}:{{ .password }}@postgres:5432/mydb"
  data:
    - secretKey: username
      remoteRef:
        key: production/database
        property: username
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

### Sealed Secrets (GitOps-friendly)

Encrypt secrets so they can be safely committed to Git. The Sealed Secrets controller in the cluster has the private key to decrypt.

```bash
# Encrypt a secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml

# The sealed secret is safe to commit to Git
```

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  encryptedData:
    username: AgBy3i4OJSWK+PiTySYZZA9rO43cGDEq...
    password: AgBu7krC7YJu2tVTHdkR1rHJH+PEyxR0...
```

### Secrets Best Practices

1. **Enable encryption at rest** — either `aescbc` or KMS provider.
2. **Use External Secrets Operator** or **Sealed Secrets** for GitOps workflows.
3. **Restrict RBAC** on secrets — `get` on secrets is equivalent to having the secret value.
4. **Avoid environment variables** for sensitive data when possible — prefer mounted files (env vars can leak in logs, process listings).
5. **Rotate secrets** regularly and use tools that support automatic rotation.
6. **Never commit** plaintext secrets to Git.
7. **Audit secret access** via API server audit logs.

---

## 7.9 Container Security

### Security Context

```yaml
spec:
  securityContext:                      # Pod-level
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 2000                      # Group for mounted volumes
    fsGroupChangePolicy: OnRootMismatch # Faster than Always for large volumes
    supplementalGroups: [3000]
    seccompProfile:
      type: RuntimeDefault
    sysctls:
      - name: net.core.somaxconn
        value: "1024"

  containers:
    - name: app
      securityContext:                  # Container-level (overrides pod-level)
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        runAsNonRoot: true
        runAsUser: 1000
        capabilities:
          drop: ["ALL"]
          add: ["NET_BIND_SERVICE"]     # Only if binding to ports < 1024
        seccompProfile:
          type: RuntimeDefault
```

### Linux Capabilities

By default, containers get a subset of Linux capabilities. Best practice: drop all, add back only what's needed.

| Capability | What It Allows | Keep? |
|-----------|---------------|-------|
| `NET_BIND_SERVICE` | Bind to ports < 1024 | Only if needed |
| `NET_RAW` | Raw sockets (ping, etc.) | Rarely needed |
| `SYS_PTRACE` | Process tracing | Debugging only |
| `SYS_ADMIN` | Broad sysadmin operations | **NEVER** in production |
| `SYS_TIME` | Modify system clock | **NEVER** |
| `DAC_OVERRIDE` | Bypass file permission checks | **NEVER** |

### Seccomp Profiles

Seccomp (Secure Computing) restricts which system calls a container can make.

```yaml
# Use the runtime default profile (recommended baseline)
securityContext:
  seccompProfile:
    type: RuntimeDefault

# Or a custom profile
securityContext:
  seccompProfile:
    type: Localhost
    localhostProfile: profiles/my-app.json    # Relative to kubelet seccomp dir
```

### AppArmor (K8s 1.30+ GA)

```yaml
spec:
  containers:
    - name: app
      securityContext:
        appArmorProfile:
          type: RuntimeDefault        # RuntimeDefault | Localhost | Unconfined
          # localhostProfile: "my-custom-profile"  # For type: Localhost
```

---

## 7.10 Supply Chain Security

### Image Security

```bash
# Scan images for vulnerabilities
trivy image myapp:1.0.0
grype myapp:1.0.0

# Sign images with cosign (Sigstore)
cosign sign --key cosign.key myregistry.com/myapp:1.0.0

# Verify image signatures
cosign verify --key cosign.pub myregistry.com/myapp:1.0.0
```

### Enforce Image Policies

```yaml
# Kyverno — require signed images
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  validationFailureAction: Enforce
  rules:
    - name: verify-cosign-signature
      match:
        any:
          - resources:
              kinds: ["Pod"]
      verifyImages:
        - imageReferences: ["myregistry.com/*"]
          attestors:
            - entries:
                - keys:
                    publicKeys: |
                      -----BEGIN PUBLIC KEY-----
                      MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...
                      -----END PUBLIC KEY-----
```

### Restrict Image Registries

```yaml
# Kyverno — allow only approved registries
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: restrict-image-registries
spec:
  validationFailureAction: Enforce
  rules:
    - name: validate-registries
      match:
        any:
          - resources:
              kinds: ["Pod"]
      validate:
        message: "Images must come from approved registries"
        pattern:
          spec:
            containers:
              - image: "myregistry.com/* | gcr.io/my-project/*"
            initContainers:
              - image: "myregistry.com/* | gcr.io/my-project/*"
```

### SBOM (Software Bill of Materials)

```bash
# Generate SBOM
syft myapp:1.0.0 -o spdx-json > sbom.spdx.json

# Attach SBOM to image
cosign attach sbom --sbom sbom.spdx.json myregistry.com/myapp:1.0.0
```

---

## 7.11 Audit Logging

```yaml
# Audit policy
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Log all secret access at RequestResponse level
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["secrets"]
    omitStages: ["RequestReceived"]

  # Log all changes to RBAC at Metadata level
  - level: Metadata
    resources:
      - group: "rbac.authorization.k8s.io"
        resources: ["roles", "rolebindings", "clusterroles", "clusterrolebindings"]

  # Log pod exec and port-forward
  - level: RequestResponse
    resources:
      - group: ""
        resources: ["pods/exec", "pods/portforward"]

  # Log all requests at Metadata level (catch-all)
  - level: Metadata
    omitStages: ["RequestReceived"]
```

```bash
# API server flags
--audit-policy-file=/etc/kubernetes/audit-policy.yaml
--audit-log-path=/var/log/kubernetes/audit.log
--audit-log-maxage=30
--audit-log-maxbackup=10
--audit-log-maxsize=100

# Or send to a webhook (for SIEM integration)
--audit-webhook-config-file=/etc/kubernetes/audit-webhook.yaml
```

### What to Alert On

| Event | Why |
|-------|-----|
| `kubectl exec` into production pods | Potential unauthorized access |
| Secret reads by unexpected ServiceAccounts | Possible credential theft |
| ClusterRoleBinding to `cluster-admin` | Privilege escalation |
| Pod creation with `privileged: true` | Container escape risk |
| API access from unexpected source IPs | Compromised credentials |
| Failed authentication attempts (high rate) | Brute force attack |
| Namespace deletion | Potential sabotage |

---

## 7.12 Runtime Security

### Falco (Runtime Threat Detection)

```yaml
# Falco rule — detect shell in container
- rule: Terminal shell in container
  desc: A shell was used as the entrypoint/exec point into a container
  condition: >
    spawned_process and
    container and
    shell_procs and
    proc.tty != 0 and
    container_entrypoint
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name shell=%proc.name
     parent=%proc.pname cmdline=%proc.cmdline image=%container.image.repository)
  priority: WARNING
  tags: [container, shell, mitre_execution]

- rule: Sensitive file read in container
  desc: Detect reading of sensitive files inside containers
  condition: >
    open_read and container and
    (fd.name startswith /etc/shadow or
     fd.name startswith /etc/passwd or
     fd.name contains /credentials or
     fd.name contains /.aws/)
  output: >
    Sensitive file read (user=%user.name container=%container.name
     file=%fd.name image=%container.image.repository)
  priority: WARNING
```

### Runtime Security Tools

| Tool | Approach | Best For |
|------|----------|----------|
| **Falco** | System call monitoring | Real-time threat detection |
| **KubeArmor** | LSM + eBPF enforcement | Runtime policy enforcement |
| **Tetragon** | eBPF observability + enforcement | Deep kernel visibility |
| **Sysdig Secure** | Falco-based + commercial features | Enterprise runtime security |

---

## 7.13 Security Checklist — Production Hardening

### Cluster Level
- [ ] Enable RBAC authorization mode (default since K8s 1.8)
- [ ] Disable anonymous authentication (`--anonymous-auth=false`)
- [ ] Enable audit logging with alerts for sensitive events
- [ ] Encrypt etcd data at rest (KMS provider preferred)
- [ ] Encrypt etcd peer and client communication with TLS
- [ ] Restrict etcd access to API server only
- [ ] Use private API server endpoint (no public internet access)
- [ ] Rotate certificates annually (or more frequently)
- [ ] Run CIS Kubernetes Benchmark (`kube-bench`)
- [ ] Enable admission controllers (PodSecurity, webhooks)

### Namespace Level
- [ ] Apply Pod Security Standards (`restricted` for production)
- [ ] Apply NetworkPolicies (default deny + explicit allow)
- [ ] Set ResourceQuotas and LimitRanges
- [ ] Use dedicated ServiceAccounts per workload
- [ ] Deploy policy engine (Gatekeeper or Kyverno) for custom policies
- [ ] Restrict image registries to approved sources

### Workload Level
- [ ] Run as non-root (`runAsNonRoot: true`)
- [ ] Read-only root filesystem (`readOnlyRootFilesystem: true`)
- [ ] Drop all capabilities, add back only needed (`drop: ["ALL"]`)
- [ ] Set `allowPrivilegeEscalation: false`
- [ ] Apply seccomp profile (`RuntimeDefault` minimum)
- [ ] Disable service account token automounting where not needed
- [ ] Scan images for vulnerabilities in CI/CD pipeline
- [ ] Use image digests (not just tags) in production
- [ ] Sign images and verify signatures at admission

### CIS Benchmark

```bash
# Run kube-bench (CIS Kubernetes Benchmark)
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml
kubectl logs job/kube-bench
```

---

*Next: [Part 8 — Observability](08-observability.md)*
