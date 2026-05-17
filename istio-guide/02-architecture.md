# Part 2: Architecture and Installation

---

## 2.1 Envoy Proxy Deep Dive

Envoy is the data plane proxy that Istio injects as a sidecar (or runs as ztunnel/waypoint in ambient mode).

### Envoy Capabilities Used by Istio

| Feature | What Istio Uses It For |
|---------|----------------------|
| **Listeners** | Intercept inbound/outbound traffic |
| **Routes** | VirtualService rules → Envoy routes |
| **Clusters** | DestinationRule → upstream clusters |
| **Endpoints** | Service discovery → endpoint addresses |
| **Filters** | AuthZ, rate limiting, CORS, fault injection |
| **TLS** | mTLS termination and origination |
| **Access Logging** | Request logging for observability |
| **Stats** | Prometheus metrics (istio_requests_total, etc.) |
| **Tracing** | Distributed trace header propagation |
| **Health Checking** | Active health checks on upstreams |
| **Circuit Breaking** | Connection limits, outlier detection |
| **Wasm** | Custom extensions via WebAssembly |

### xDS Protocol

Istio's control plane (istiod) pushes configuration to Envoy proxies via xDS (discovery service) APIs:

| API | Full Name | Purpose |
|-----|-----------|---------|
| **LDS** | Listener Discovery | What ports to listen on |
| **RDS** | Route Discovery | How to route requests |
| **CDS** | Cluster Discovery | What upstream services exist |
| **EDS** | Endpoint Discovery | IP addresses of service instances |
| **SDS** | Secret Discovery | TLS certificates for mTLS |

### Sidecar Resource Consumption

| Setting | Default | Production Recommendation |
|---------|---------|--------------------------|
| CPU request | 10m | 100m |
| CPU limit | 2000m | 2000m |
| Memory request | 40Mi | 128Mi |
| Memory limit | 1Gi | 1Gi |
| Concurrency | 2 | Match application CPU cores |

```yaml
# Tune sidecar resources globally
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultConfig:
      concurrency: 2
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

---

## 2.2 Sidecar Injection

### Automatic Injection

```bash
# Enable for namespace
kubectl label namespace production istio-injection=enabled

# Disable for specific pod
metadata:
  annotations:
    sidecar.istio.io/inject: "false"
```

### Sidecar Resource Scoping

```yaml
# Limit what the sidecar listens to (reduces memory/CPU)
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: production
spec:
  egress:
    - hosts:
        - "./*"                    # Same namespace services
        - "istio-system/*"         # Istio system services
        - "monitoring/*"           # Monitoring namespace
  outboundTrafficPolicy:
    mode: REGISTRY_ONLY            # Only allow traffic to known services
```

---

## 2.3 Gateway Configuration

### Istio Gateway (Classic)

```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
    - port:
        number: 443
        name: https
        protocol: HTTPS
      tls:
        mode: SIMPLE
        credentialName: web-tls-cert    # Kubernetes Secret
      hosts:
        - "app.example.com"
        - "api.example.com"
    - port:
        number: 80
        name: http
        protocol: HTTP
      hosts:
        - "*.example.com"
      tls:
        httpsRedirect: true
```

### Kubernetes Gateway API (Modern — Recommended)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: web-gateway
  namespace: production
spec:
  gatewayClassName: istio
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - name: web-tls-cert
      allowedRoutes:
        namespaces:
          from: Same

---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-routes
  namespace: production
spec:
  parentRefs:
    - name: web-gateway
  hostnames:
    - "app.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api-service
          port: 8080
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web-service
          port: 80
```

---

*Next: [Part 3 — Traffic Management](03-traffic-management.md)*
