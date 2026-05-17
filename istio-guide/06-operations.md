# Part 6: Operations and Advanced Patterns

---

## 6.1 Multi-Cluster Mesh

### Deployment Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **Primary-Remote** | One cluster runs istiod, others connect to it | Hub-spoke topology |
| **Multi-Primary** | Each cluster runs istiod, they sync | High availability, region isolation |
| **External Control Plane** | istiod runs outside the mesh clusters | Managed service mesh |

### Multi-Primary Setup

```
┌─────────────────────┐         ┌─────────────────────┐
│   Cluster 1 (us-east)│         │  Cluster 2 (eu-west) │
│                       │         │                       │
│  ┌─────────┐         │   xDS   │         ┌─────────┐  │
│  │ istiod  │◄────────┼─────────┼────────►│ istiod  │  │
│  └────┬────┘         │  sync   │         └────┬────┘  │
│       │              │         │              │       │
│  ┌────┴────┐         │ cross-  │         ┌────┴────┐  │
│  │workloads│◄────────┼─cluster─┼────────►│workloads│  │
│  └─────────┘         │ traffic │         └─────────┘  │
│                       │         │                       │
│  East-West Gateway   │         │   East-West Gateway   │
│  (istio-eastwestgw)  │         │   (istio-eastwestgw)  │
└─────────────────────┘         └─────────────────────┘
```

### Setup Steps

```bash
# 1. Create shared root CA (both clusters must trust each other)
# Generate root CA
mkdir -p certs
cd certs
make -f ../tools/certs/Makefile.selfsigned.mk root-ca

# Generate intermediate CAs for each cluster
make -f ../tools/certs/Makefile.selfsigned.mk cluster1-cacerts
make -f ../tools/certs/Makefile.selfsigned.mk cluster2-cacerts

# 2. Install CA secrets in each cluster
kubectl create secret generic cacerts -n istio-system \
  --from-file=cluster1/ca-cert.pem \
  --from-file=cluster1/ca-key.pem \
  --from-file=cluster1/root-cert.pem \
  --from-file=cluster1/cert-chain.pem \
  --context=cluster1

kubectl create secret generic cacerts -n istio-system \
  --from-file=cluster2/ca-cert.pem \
  --from-file=cluster2/ca-key.pem \
  --from-file=cluster2/root-cert.pem \
  --from-file=cluster2/cert-chain.pem \
  --context=cluster2

# 3. Install Istio on cluster1
cat <<EOF | istioctl install --context=cluster1 -f -
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  values:
    global:
      meshID: mesh1
      multiCluster:
        clusterName: cluster1
      network: network1
EOF

# 4. Install east-west gateway on cluster1
samples/multicluster/gen-eastwest-gateway.sh \
  --mesh mesh1 --cluster cluster1 --network network1 | \
  istioctl install --context=cluster1 -f -

# 5. Expose services via east-west gateway
kubectl apply --context=cluster1 -f \
  samples/multicluster/expose-services.yaml

# 6. Install Istio on cluster2 (same steps with cluster2 values)
# 7. Create remote secrets for cross-cluster discovery
istioctl create-remote-secret --context=cluster1 \
  --name=cluster1 | kubectl apply -f - --context=cluster2
istioctl create-remote-secret --context=cluster2 \
  --name=cluster2 | kubectl apply -f - --context=cluster1
```

### Locality Load Balancing

```yaml
# Prefer local endpoints, failover to remote
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: api-service
spec:
  host: api-service.production.svc.cluster.local
  trafficPolicy:
    connectionPool:
      http:
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 10s
      baseEjectionTime: 30s
    loadBalancer:
      localityLbSetting:
        enabled: true
        failover:
          - from: us-east-1
            to: eu-west-1
        distribute:
          - from: us-east-1/*
            to:
              "us-east-1/*": 80
              "eu-west-1/*": 20
```

---

## 6.2 Ambient Mesh Operations

### Enabling Ambient Mode

```bash
# Install with ambient profile
istioctl install --set profile=ambient -y

# Enable ambient for a namespace
kubectl label namespace production istio.io/dataplane-mode=ambient

# Verify ztunnel is running
kubectl get pods -n istio-system -l app=ztunnel

# Check ztunnel logs
kubectl logs -n istio-system -l app=ztunnel --tail=100
```

### Waypoint Proxies

```yaml
# Deploy a waypoint proxy for L7 features
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: production-waypoint
  namespace: production
  labels:
    istio.io/waypoint-for: service     # service | workload | all
spec:
  gatewayClassName: istio-waypoint
  listeners:
    - name: mesh
      port: 15008
      protocol: HBONE
```

```bash
# Or use istioctl
istioctl waypoint apply -n production --enroll-namespace

# List waypoints
istioctl waypoint list -n production

# Check waypoint status
kubectl get gateway -n production
```

### Ambient vs Sidecar Comparison

| Feature | Sidecar Mode | Ambient Mode |
|---------|-------------|--------------|
| **L4 mTLS** | Sidecar proxy | ztunnel (per-node) |
| **L7 Traffic Mgmt** | Sidecar proxy | Waypoint proxy (optional) |
| **Resource Overhead** | Per-pod sidecar (~128Mi each) | Shared ztunnel + optional waypoint |
| **Application Restart** | Required for injection | Not required |
| **L7 Policy** | Always available | Only with waypoint |
| **Protocol Detection** | Sidecar handles | ztunnel (L4) or waypoint (L7) |
| **Compatibility** | Mature, all features | GA in 1.24+, most features |

### Migration from Sidecar to Ambient

```bash
# Step 1: Install ambient components alongside sidecar
istioctl install --set profile=ambient -y

# Step 2: Enable ambient for namespace (removes sidecar requirement)
kubectl label namespace production istio.io/dataplane-mode=ambient
# Remove sidecar injection label
kubectl label namespace production istio-injection-

# Step 3: Restart pods to remove sidecars
kubectl rollout restart deployment -n production

# Step 4: Verify pods have no sidecars
kubectl get pods -n production -o jsonpath='{.items[*].spec.containers[*].name}'

# Step 5: Deploy waypoint if L7 features needed
istioctl waypoint apply -n production --enroll-namespace

# Step 6: Verify traffic flows correctly
istioctl x describe pod <pod-name> -n production
```

---

## 6.3 Istio Upgrades

### Canary Upgrade (Revision-Based)

```bash
# 1. Install new version alongside existing
istioctl install --set revision=1-22-0 --set tag=1.22.0

# 2. Verify both versions running
kubectl get pods -n istio-system -l app=istiod

# 3. Switch namespace to new revision
kubectl label namespace production istio-injection- \
  istio.io/rev=1-22-0

# 4. Restart workloads to pick up new sidecar
kubectl rollout restart deployment -n production

# 5. Verify new proxies
istioctl proxy-status

# 6. Remove old version after validation
istioctl uninstall --revision=1-21-0
```

### In-Place Upgrade

```bash
# Download new istioctl
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.22.0 sh -

# Pre-check
istioctl x precheck

# Upgrade
istioctl upgrade

# Restart workloads
kubectl rollout restart deployment -n production

# Verify
istioctl version
istioctl proxy-status
```

### Upgrade Checklist

| Step | Command | Verify |
|------|---------|--------|
| Pre-flight check | `istioctl x precheck` | No errors |
| Check deprecations | `istioctl analyze --all-namespaces` | No warnings |
| Backup configs | `kubectl get istio-io --all-namespaces -o yaml > backup.yaml` | File exists |
| Install new revision | `istioctl install --set revision=X` | New istiod pods running |
| Test canary namespace | Label test namespace with new revision | Traffic flows |
| Migrate namespaces | Re-label all namespaces | All namespaces migrated |
| Restart workloads | `kubectl rollout restart` | New proxy versions |
| Verify proxy status | `istioctl proxy-status` | All SYNCED |
| Remove old revision | `istioctl uninstall --revision=old` | Only new istiod |

---

## 6.4 Performance Tuning

### Sidecar Performance

```yaml
# Limit sidecar scope (most impactful optimization)
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: production
spec:
  egress:
    - hosts:
        - "./*"                        # Only same namespace
        - "istio-system/*"
        - "database-namespace/*"       # Only namespaces you need
  outboundTrafficPolicy:
    mode: REGISTRY_ONLY

---
# Tune proxy resources
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      concurrency: 2                   # Worker threads (match CPU cores)
      holdApplicationUntilProxyStarts: true
      proxyStatsMatcher:
        inclusionPrefixes: []          # Reduce stats overhead
        inclusionRegexps: []
  values:
    global:
      proxy:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1Gi
```

### Control Plane Performance

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  values:
    pilot:
      resources:
        requests:
          cpu: 500m
          memory: 2Gi
        limits:
          cpu: 2000m
          memory: 4Gi
      env:
        # Reduce push frequency
        PILOT_PUSH_THROTTLE: 100       # Max concurrent pushes
        PILOT_DEBOUNCE_AFTER: 100ms    # Wait before pushing
        PILOT_DEBOUNCE_MAX: 1s         # Max wait before pushing
        
        # Enable delta xDS (incremental updates)
        ISTIO_DELTA_XDS: "true"
        
        # Reduce memory for large meshes
        PILOT_ENABLE_EDS_DEBOUNCE: "true"
```

### Performance Benchmarks

| Metric | Sidecar | Ambient (ztunnel) | Direct (no mesh) |
|--------|---------|-------------------|-------------------|
| Latency overhead (P50) | ~1ms | ~0.5ms | 0ms |
| Latency overhead (P99) | ~5ms | ~2ms | 0ms |
| CPU per 1K RPS | ~50m | ~20m (shared) | 0m |
| Memory per sidecar | ~50-100Mi | N/A (shared ztunnel) | 0Mi |
| Max RPS per sidecar | ~30K | N/A | N/A |

---

## 6.5 Debugging and Troubleshooting

### istioctl Diagnostic Commands

```bash
# Overall mesh analysis
istioctl analyze --all-namespaces

# Proxy sync status
istioctl proxy-status
# SYNCED = up to date, STALE = not receiving updates, NOT SENT = never pushed

# Proxy configuration dump
istioctl proxy-config all <pod-name> -n <namespace>

# Specific proxy configs
istioctl proxy-config listeners <pod-name> -n <namespace>
istioctl proxy-config routes <pod-name> -n <namespace>
istioctl proxy-config clusters <pod-name> -n <namespace>
istioctl proxy-config endpoints <pod-name> -n <namespace>
istioctl proxy-config secret <pod-name> -n <namespace>

# Check what policies apply to a pod
istioctl x describe pod <pod-name> -n <namespace>

# Check AuthorizationPolicy for a pod
istioctl x authz check <pod-name> -n <namespace>

# Envoy admin interface (for detailed proxy debugging)
kubectl port-forward <pod-name> 15000:15000 -n <namespace>
# Then access http://localhost:15000 for:
#   /config_dump — full Envoy configuration
#   /stats — all proxy statistics
#   /clusters — upstream cluster info
#   /listeners — active listeners
#   /logging?level=debug — change log level
```

### Common Issues and Resolutions

| Issue | Symptoms | Diagnosis | Resolution |
|-------|----------|-----------|------------|
| **503 No Healthy Upstream** | 503 errors, UH flag | `istioctl pc endpoints` shows no healthy endpoints | Check pod health, DestinationRule subsets match labels |
| **Connection Refused** | Connection reset | `istioctl pc listeners` missing listener | Check Service port names follow Istio convention |
| **mTLS Handshake Failure** | TLS error in logs | `istioctl x describe pod` shows mTLS mismatch | Align PeerAuthentication + DestinationRule TLS modes |
| **Sidecar Not Injected** | No istio-proxy container | Check namespace labels | `kubectl label ns <ns> istio-injection=enabled` + restart |
| **Stale Configuration** | Old routes applied | `istioctl proxy-status` shows STALE | Check istiod logs, restart istiod if needed |
| **High Latency** | P99 spike | Check `istio_request_duration_milliseconds` | Tune connection pool, check circuit breaker |
| **Circuit Breaker Tripping** | UO response flag | `istio_requests_total{response_flags="UO"}` | Increase connectionPool limits in DestinationRule |
| **JWT Validation Failure** | 401 errors | Check `istioctl x authz check` | Verify jwksUri, issuer, audience in RequestAuthentication |

### Port Naming Convention

Istio requires specific port naming for protocol detection:

| Port Name Prefix | Protocol | Example |
|-----------------|----------|---------|
| `http-*` or `http2-*` | HTTP/HTTP2 | `http-web`, `http2-grpc` |
| `grpc-*` | gRPC | `grpc-api` |
| `tcp-*` | TCP (opaque) | `tcp-db` |
| `tls-*` | TLS (SNI-based) | `tls-secure` |
| `https-*` | HTTPS (TLS origination) | `https-external` |
| `mongo-*` | MongoDB | `mongo-db` |
| `mysql-*` | MySQL | `mysql-db` |
| `redis-*` | Redis | `redis-cache` |

```yaml
# Correct port naming
apiVersion: v1
kind: Service
metadata:
  name: api-service
spec:
  ports:
    - name: http-api          # "http-" prefix → HTTP protocol detection
      port: 8080
      targetPort: 8080
    - name: grpc-internal     # "grpc-" prefix → gRPC protocol detection
      port: 9090
      targetPort: 9090
    - name: tcp-metrics       # "tcp-" prefix → TCP passthrough
      port: 9091
      targetPort: 9091
```

---

## 6.6 Wasm Extensions

### Writing a Custom Wasm Plugin

```yaml
# Deploy a Wasm plugin
apiVersion: extensions.istio.io/v1alpha1
kind: WasmPlugin
metadata:
  name: custom-auth-header
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  url: oci://registry.example.com/wasm-plugins/custom-auth:v1.0
  phase: AUTHN                         # AUTHN | AUTHZ | STATS
  priority: 10
  pluginConfig:
    header_name: "x-custom-auth"
    required: true
  vmConfig:
    env:
      - name: AUTH_SERVICE_URL
        value: "http://auth-service:8080"

---
# Local file-based Wasm plugin (for development)
apiVersion: extensions.istio.io/v1alpha1
kind: WasmPlugin
metadata:
  name: dev-plugin
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-service
  url: file:///etc/istio/extensions/plugin.wasm
  phase: STATS
  pluginConfig:
    debug: true
```

### Wasm Plugin Phases

| Phase | When | Use Case |
|-------|------|----------|
| `AUTHN` | Before authentication | Custom token validation, header extraction |
| `AUTHZ` | After authentication, before routing | Custom authorization logic |
| `STATS` | After response | Custom metrics, logging, tracing |
| `UNSPECIFIED` | Default position | General-purpose |

---

## 6.7 Operational Best Practices

### Production Readiness Checklist

| Category | Item | Status |
|----------|------|--------|
| **mTLS** | STRICT mode mesh-wide | Required |
| **mTLS** | Custom CA for certificate signing | Recommended |
| **AuthZ** | Default deny-all in sensitive namespaces | Required |
| **AuthZ** | Explicit ALLOW policies for each service pair | Required |
| **Traffic** | Timeout and retry policies for all services | Required |
| **Traffic** | Circuit breaker (outlier detection) configured | Required |
| **Traffic** | Sidecar resource scoped per namespace | Recommended |
| **Observability** | Prometheus scraping Istio metrics | Required |
| **Observability** | Grafana dashboards (mesh + service + workload) | Required |
| **Observability** | Distributed tracing with proper sampling | Required |
| **Observability** | Kiali for visualization | Recommended |
| **Operations** | `istioctl analyze` in CI pipeline | Required |
| **Operations** | Canary upgrade strategy (revision-based) | Required |
| **Operations** | Control plane HA (multiple istiod replicas) | Required |
| **Operations** | Regular `istioctl proxy-status` monitoring | Required |
| **Performance** | Sidecar resources tuned (not defaults) | Required |
| **Performance** | Connection pool limits set | Recommended |
| **Performance** | Delta xDS enabled | Recommended |

### istiod High Availability

```yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  components:
    pilot:
      k8s:
        replicaCount: 3
        hpaSpec:
          minReplicas: 2
          maxReplicas: 5
          metrics:
            - type: Resource
              resource:
                name: cpu
                target:
                  type: Utilization
                  averageUtilization: 80
        affinity:
          podAntiAffinity:
            preferredDuringSchedulingIgnoredDuringExecution:
              - weight: 100
                podAffinityTerm:
                  labelSelector:
                    matchExpressions:
                      - key: app
                        operator: In
                        values:
                          - istiod
                  topologyKey: kubernetes.io/hostname
        resources:
          requests:
            cpu: 500m
            memory: 2Gi
          limits:
            cpu: 2000m
            memory: 4Gi
```

### Istio CLI Quick Reference

| Command | Purpose |
|---------|---------|
| `istioctl install` | Install/upgrade Istio |
| `istioctl verify-install` | Verify installation |
| `istioctl analyze` | Analyze mesh configuration |
| `istioctl proxy-status` | Check proxy sync status |
| `istioctl proxy-config` | Inspect proxy configuration |
| `istioctl x describe pod` | Describe mesh config for a pod |
| `istioctl x authz check` | Check authorization policies |
| `istioctl dashboard kiali` | Open Kiali dashboard |
| `istioctl dashboard grafana` | Open Grafana dashboard |
| `istioctl dashboard jaeger` | Open Jaeger dashboard |
| `istioctl dashboard envoy` | Open Envoy admin for a pod |
| `istioctl waypoint apply` | Deploy waypoint proxy (ambient) |
| `istioctl create-remote-secret` | Multi-cluster secret setup |
| `istioctl bug-report` | Generate debug info bundle |

---

*This completes the Istio Knowledge Base.*

*Return to [Index](00-index.md)*
