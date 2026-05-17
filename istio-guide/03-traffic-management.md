# Part 3: Traffic Management

---

## 3.1 VirtualService

Controls how requests are routed to services.

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api
  namespace: production
spec:
  hosts:
    - api                              # Short name (same namespace)
    - api.production.svc.cluster.local # FQDN
  http:
    # Route based on headers (canary by header)
    - match:
        - headers:
            x-canary:
              exact: "true"
      route:
        - destination:
            host: api
            subset: v2
      
    # Traffic splitting (canary by weight)
    - route:
        - destination:
            host: api
            subset: v1
          weight: 90
        - destination:
            host: api
            subset: v2
          weight: 10
      
      # Timeouts and retries
      timeout: 10s
      retries:
        attempts: 3
        perTryTimeout: 3s
        retryOn: 5xx,reset,connect-failure,retriable-4xx
        retryRemoteLocalities: true
      
      # Fault injection (chaos testing)
      fault:
        delay:
          percentage:
            value: 5            # 5% of requests
          fixedDelay: 3s
        abort:
          percentage:
            value: 1            # 1% of requests
          httpStatus: 500
      
      # Request mirroring (shadow traffic)
      mirror:
        host: api
        subset: v2
      mirrorPercentage:
        value: 10              # Mirror 10% of traffic

    # URL rewrite
    - match:
        - uri:
            prefix: /v1/legacy
      rewrite:
        uri: /v2/current
      route:
        - destination:
            host: api
            subset: v2

    # Header manipulation
    - match:
        - uri:
            prefix: /api
      headers:
        request:
          add:
            x-forwarded-by: istio-gateway
          remove:
            - x-internal-debug
        response:
          add:
            x-served-by: "%UPSTREAM_HOST%"
      route:
        - destination:
            host: api
```

---

## 3.2 DestinationRule

Defines policies applied to traffic after routing (load balancing, connection pools, outlier detection, TLS settings).

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: api
  namespace: production
spec:
  host: api
  
  trafficPolicy:
    # Load balancing
    loadBalancer:
      simple: LEAST_REQUEST         # ROUND_ROBIN | LEAST_REQUEST | RANDOM | PASSTHROUGH
      # OR consistent hashing:
      # consistentHash:
      #   httpHeaderName: x-user-id
      #   minimumRingSize: 1024
    
    # Connection pool
    connectionPool:
      tcp:
        maxConnections: 100
        connectTimeout: 5s
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 100
        http2MaxRequests: 1000
        maxRequestsPerConnection: 10
        maxRetries: 3
    
    # Circuit breaker (outlier detection)
    outlierDetection:
      consecutive5xxErrors: 5        # Eject after 5 consecutive 5xx
      interval: 10s                  # Check every 10s
      baseEjectionTime: 30s          # Eject for at least 30s
      maxEjectionPercent: 50         # Max 50% of hosts ejected
      minHealthPercent: 30           # Below 30% healthy → disable outlier detection
  
  # Subsets (map to pod labels)
  subsets:
    - name: v1
      labels:
        version: v1
      trafficPolicy:
        connectionPool:
          http:
            http2MaxRequests: 500
    - name: v2
      labels:
        version: v2
```

---

## 3.3 ServiceEntry (External Services)

```yaml
# Allow mesh services to call external APIs
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: external-api
  namespace: production
spec:
  hosts:
    - api.external-service.com
  location: MESH_EXTERNAL
  ports:
    - number: 443
      name: https
      protocol: TLS
  resolution: DNS

---
# Apply Istio policies to external traffic
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: external-api
spec:
  host: api.external-service.com
  trafficPolicy:
    tls:
      mode: SIMPLE                   # Originate TLS
    connectionPool:
      tcp:
        maxConnections: 50
    outlierDetection:
      consecutive5xxErrors: 3
      interval: 30s
      baseEjectionTime: 60s
```

---

## 3.4 Traffic Management Patterns

### Blue-Green Deployment

```yaml
# Switch all traffic from v1 to v2
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api
spec:
  hosts: [api]
  http:
    - route:
        - destination:
            host: api
            subset: v2          # 100% to v2
          weight: 100
```

### A/B Testing (Header-Based)

```yaml
- match:
    - headers:
        cookie:
          regex: ".*beta_user=true.*"
  route:
    - destination:
        host: api
        subset: v2
- route:
    - destination:
        host: api
        subset: v1
```

### Dark Launch (Mirroring)

```yaml
- route:
    - destination:
        host: api
        subset: v1
  mirror:
    host: api
    subset: v2
  mirrorPercentage:
    value: 100       # Mirror all traffic to v2 (fire-and-forget)
```

---

*Next: [Part 4 — Security](04-security.md)*
