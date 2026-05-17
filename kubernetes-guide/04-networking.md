# Part 4: Networking

---

## 4.1 Kubernetes Networking Model

**Four fundamental requirements** (every CNI plugin must satisfy):

1. Every Pod gets its own IP address.
2. Pods on any node can communicate with all pods on any other node **without NAT**.
3. Agents on a node can communicate with all pods on that node.
4. Pods in the host network can communicate with all pods on any node without NAT.

---

## 4.2 Services

### Service Types

| Type | Description | External Access |
|------|-------------|-----------------|
| **ClusterIP** | Internal only. Default. | No (cluster internal) |
| **NodePort** | Exposes on every node's IP at a static port (30000-32767) | Yes (node IP:port) |
| **LoadBalancer** | Provisions a cloud load balancer | Yes (external IP) |
| **ExternalName** | DNS CNAME alias to external service | N/A (DNS redirect) |
| **Headless** | No ClusterIP; returns pod IPs directly in DNS | For StatefulSets |

```yaml
# ClusterIP (default)
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80           # Service port
      targetPort: 8080   # Container port
      protocol: TCP

---
# LoadBalancer
apiVersion: v1
kind: Service
metadata:
  name: web-public
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 443
      targetPort: 8080

---
# Headless (for StatefulSets)
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  clusterIP: None       # Headless
  selector:
    app: postgres
  ports:
    - port: 5432
# DNS returns individual pod IPs:
# postgres-0.postgres.default.svc.cluster.local
# postgres-1.postgres.default.svc.cluster.local
```

### DNS Resolution

```
<service-name>.<namespace>.svc.cluster.local

Examples:
  web.default.svc.cluster.local        → ClusterIP of 'web' service
  web.production.svc.cluster.local     → ClusterIP in 'production' namespace
  postgres-0.postgres.default.svc.cluster.local  → StatefulSet pod IP
```

---

## 4.3 Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 8080
```

### Ingress Controllers

| Controller | Maintained By | Notes |
|-----------|--------------|-------|
| **NGINX Ingress** | Kubernetes community | Most popular, feature-rich |
| **AWS ALB Ingress** | AWS | Native ALB integration |
| **Traefik** | Traefik Labs | Auto-discovery, Let's Encrypt built-in |
| **HAProxy** | HAProxy | High performance |
| **Istio Gateway** | Istio | Service mesh integration |
| **Cilium** | Isovalent/Cisco | eBPF-based, high performance |

---

## 4.4 Gateway API (Successor to Ingress)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
spec:
  gatewayClassName: istio
  listeners:
    - name: https
      port: 443
      protocol: HTTPS
      tls:
        certificateRefs:
          - name: app-tls
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
    - name: my-gateway
  hostnames:
    - "app.example.com"
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api
          port: 8080
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: web
          port: 80
```

---

## 4.5 NetworkPolicies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: web
        - namespaceSelector:
            matchLabels:
              env: production
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres
      ports:
        - protocol: TCP
          port: 5432
    - to:                    # Allow DNS
        - namespaceSelector: {}
      ports:
        - protocol: UDP
          port: 53
```

### Default Deny All

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}        # All pods
  policyTypes:
    - Ingress
    - Egress
```

---

## 4.6 CNI Plugins Comparison

| Plugin | Data Plane | NetworkPolicy | Encryption | Best For |
|--------|-----------|---------------|------------|----------|
| **Calico** | iptables/eBPF | Yes (rich) | WireGuard | General purpose, policy-heavy |
| **Cilium** | eBPF | Yes (L3-L7) | WireGuard/IPsec | Performance, observability, security |
| **Flannel** | VXLAN/host-gw | No | No | Simple clusters, learning |
| **Weave** | VXLAN | Yes | IPsec | Simple setup, multi-cloud |
| **AWS VPC CNI** | Native VPC | Via Calico addon | N/A | EKS (pods get VPC IPs) |
| **Azure CNI** | Native VNet | Via Calico addon | N/A | AKS |

---

*Next: [Part 5 — Storage](05-storage.md)*
