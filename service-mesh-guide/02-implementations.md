# Part 2: Implementations and Comparison

---

## 2.1 Istio

### Architecture Summary

| Component | Technology | Role |
|-----------|-----------|------|
| **Data Plane** | Envoy (C++) or ztunnel (Rust) | L7 proxy (sidecar or ambient) |
| **Control Plane** | istiod (Go) | Config distribution, cert management, service discovery |
| **Config Model** | VirtualService, DestinationRule, AuthorizationPolicy | Kubernetes CRDs |
| **Gateway** | Envoy-based or Kubernetes Gateway API | Ingress/egress traffic |

### Strengths and Weaknesses

| Strengths | Weaknesses |
|-----------|------------|
| Most feature-rich traffic management | Highest complexity |
| Mature ecosystem, CNCF Graduated | Steep learning curve |
| Ambient mode reduces overhead | Envoy sidecar memory/CPU overhead |
| Strong multi-cluster support | Many CRDs to manage |
| Excellent RBAC and JWT integration | Debugging can be challenging |
| Industry standard, most deployed | Configuration errors not always obvious |

### When to Choose Istio

- You need advanced traffic management (canary, A/B, fault injection, mirroring)
- Multi-cluster mesh is a requirement
- Strong L7 authorization policies are needed
- You have platform engineering team to manage it
- You're in a regulated industry needing comprehensive mTLS + audit

> See the [Istio Knowledge Base](../istio-guide/00-index.md) for complete coverage.

---

## 2.2 Linkerd

### Architecture Summary

| Component | Technology | Role |
|-----------|-----------|------|
| **Data Plane** | linkerd2-proxy (Rust) | Ultra-lightweight L7 proxy |
| **Control Plane** | Go microservices | Destination, identity, proxy-injector |
| **Config Model** | ServiceProfile, TrafficSplit, Server, ServerAuthorization | |
| **Gateway** | Built-in multi-cluster gateway | Cross-cluster communication |

### Key Differentiators

| Feature | Detail |
|---------|--------|
| **Proxy** | linkerd2-proxy written in Rust — smallest memory/CPU footprint |
| **Simplicity** | Opinionated design, fewer knobs to turn |
| **Security by default** | mTLS on by default, zero-config |
| **SMI compliance** | Implements Service Mesh Interface spec |
| **No Envoy** | Purpose-built proxy, not general-purpose |

### Strengths and Weaknesses

| Strengths | Weaknesses |
|-----------|------------|
| Simplest to operate | Less traffic management features than Istio |
| Smallest resource footprint | No fault injection, no mirroring |
| mTLS by default (zero config) | Smaller ecosystem and community |
| Fast installation (< 5 min) | Limited L7 policy (improving) |
| Excellent reliability | No ambient/sidecarless mode |
| CNCF Graduated | Multi-cluster requires more setup |

### When to Choose Linkerd

- Simplicity is the primary goal
- Resource-constrained environments
- You want mTLS everywhere with minimal configuration
- Team has limited service mesh experience
- You don't need advanced traffic management features

### Installation

```bash
# Install Linkerd CLI
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
export PATH=$HOME/.linkerd2/bin:$PATH

# Validate cluster
linkerd check --pre

# Install control plane
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -

# Verify
linkerd check

# Enable for namespace
kubectl annotate namespace production linkerd.io/inject=enabled

# Restart pods to inject proxy
kubectl rollout restart deployment -n production

# Install dashboard (viz extension)
linkerd viz install | kubectl apply -f -
linkerd viz dashboard
```

### Traffic Split (SMI)

```yaml
apiVersion: split.smi-spec.io/v1alpha4
kind: TrafficSplit
metadata:
  name: api-canary
  namespace: production
spec:
  service: api-service
  backends:
    - service: api-service-v1
      weight: 900          # 90%
    - service: api-service-v2
      weight: 100          # 10%
```

---

## 2.3 Cilium Service Mesh

### Architecture Summary

| Component | Technology | Role |
|-----------|-----------|------|
| **Data Plane** | eBPF programs in Linux kernel | L3/L4 processing without proxy |
| **L7 Proxy** | Envoy (optional, per-node) | L7 features when needed |
| **Control Plane** | Cilium agent (per-node) | CNI + mesh + security |
| **Config Model** | CiliumNetworkPolicy, CiliumEnvoyConfig | |

### Key Differentiators

| Feature | Detail |
|---------|--------|
| **eBPF-native** | Processes packets in kernel, bypasses TCP/IP stack overhead |
| **CNI + Mesh** | Single tool for networking, security, and mesh |
| **No sidecar** | L4 mesh without any proxy (kernel-level) |
| **Optional L7** | Envoy per-node for L7 features (not per-pod) |
| **Network Policy** | Most powerful network policy engine in K8s |

### Strengths and Weaknesses

| Strengths | Weaknesses |
|-----------|------------|
| Lowest latency overhead (eBPF) | Requires modern kernel (5.4+) |
| No sidecar resource cost at L4 | L7 features less mature than Istio |
| Combined CNI + mesh (one tool) | Smaller mesh-specific community |
| Excellent network observability (Hubble) | Limited traffic management compared to Istio |
| Native Kubernetes Network Policy++ | eBPF debugging is harder |
| Transparent encryption (WireGuard/IPsec) | Vendor lock-in to Cilium ecosystem |

### When to Choose Cilium

- Performance is critical (microsecond latency budgets)
- You need powerful L3/L4 network policies
- You want CNI and service mesh in one tool
- L7 traffic management needs are basic
- You're running on modern kernels and can adopt Cilium as CNI

### Network Policy Example

```yaml
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: api-service-policy
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: api-service
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: frontend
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
  egress:
    - toEndpoints:
        - matchLabels:
            app: database
      toPorts:
        - ports:
            - port: "5432"
              protocol: TCP
    - toFQDNs:
        - matchName: "api.external-service.com"
      toPorts:
        - ports:
            - port: "443"
```

---

## 2.4 Consul Connect (HashiCorp)

### Architecture Summary

| Component | Technology | Role |
|-----------|-----------|------|
| **Data Plane** | Envoy or built-in Go proxy | Sidecar proxy |
| **Control Plane** | Consul server cluster | Service discovery + mesh config |
| **Config Model** | Service intentions, config entries | HCL or JSON |
| **Service Discovery** | Native (Consul catalog) | Health checking, DNS, HTTP API |

### When to Choose Consul

- Already using HashiCorp ecosystem (Vault, Nomad, Terraform)
- Need service mesh for non-Kubernetes workloads (VMs, bare metal)
- Multi-datacenter/WAN federation is a requirement
- Service discovery is a primary need

---

## 2.5 Comprehensive Comparison Matrix

| Feature | Istio | Linkerd | Cilium | Consul Connect |
|---------|-------|---------|--------|---------------|
| **Proxy** | Envoy (C++) / ztunnel | linkerd2-proxy (Rust) | eBPF + Envoy | Envoy / built-in |
| **Sidecar required** | Optional (ambient mode) | Yes | No (eBPF) | Yes |
| **mTLS** | Automatic | Automatic (default) | WireGuard/IPsec | Automatic |
| **Traffic splitting** | VirtualService (rich) | TrafficSplit (SMI) | Limited | Service router |
| **Circuit breaking** | Yes (outlier detection) | No | No | No |
| **Fault injection** | Yes | No | No | No |
| **Mirroring** | Yes | No | No | No |
| **Retries** | Yes (configurable) | Yes (automatic) | Via Envoy | Yes |
| **L7 AuthZ** | AuthorizationPolicy (rich) | Server/ServerAuthZ | CiliumNetworkPolicy | Intentions |
| **JWT validation** | RequestAuthentication | No | No | No (use external) |
| **Multi-cluster** | Yes (primary-remote, multi-primary) | Yes (multi-cluster) | Yes (Cluster Mesh) | Yes (WAN federation) |
| **Non-K8s support** | Limited (mesh expansion) | No | No | Yes (VMs, Nomad) |
| **Gateway API** | Yes (GA) | Yes | Yes | No |
| **CNCF Status** | Graduated | Graduated | Graduated (Cilium) | N/A (HashiCorp) |
| **Resource overhead** | Medium (sidecar) / Low (ambient) | Low | Very Low (eBPF) | Medium |
| **Complexity** | High | Low | Medium | Medium |
| **Learning curve** | Steep | Gentle | Moderate | Moderate |
| **Community size** | Largest | Medium | Growing fast | Medium |

---

## 2.6 Decision Framework

### Selection Decision Tree

```
Start
  │
  ├── Need advanced L7 traffic management
  │   (canary, fault injection, mirroring, complex routing)?
  │   │
  │   ├── YES → Istio
  │   └── NO
  │       │
  │       ├── Performance critical? Microsecond latency budgets?
  │       │   │
  │       │   ├── YES → Cilium Service Mesh
  │       │   └── NO
  │       │       │
  │       │       ├── Need simplicity above all? Small team?
  │       │       │   │
  │       │       │   ├── YES → Linkerd
  │       │       │   └── NO
  │       │       │       │
  │       │       │       ├── Non-K8s workloads (VMs, Nomad)?
  │       │       │       │   │
  │       │       │       │   ├── YES → Consul Connect
  │       │       │       │   └── NO
  │       │       │       │       │
  │       │       │       │       └── Already using Cilium as CNI?
  │       │       │       │           ├── YES → Cilium Service Mesh
  │       │       │       │           └── NO → Linkerd or Istio (ambient)
```

### Migration Strategies

| From | To | Approach |
|------|----|----------|
| **No mesh** | Linkerd | Namespace-by-namespace, inject sidecars |
| **No mesh** | Istio | Start with ambient (no restart), add waypoints as needed |
| **No mesh** | Cilium | Replace CNI first, then enable mesh features |
| **Linkerd** | Istio | Parallel install, migrate namespace labels, remove Linkerd |
| **Istio (sidecar)** | Istio (ambient) | Enable ambient per namespace, remove sidecars |
| **Library mesh** | Any sidecar mesh | Remove library code, inject sidecars, verify behavior |

---

## 2.7 Production Adoption Guide

### Phase 1: Foundation (Week 1-2)

| Task | Details |
|------|---------|
| Choose mesh | Based on decision framework above |
| Install in staging | Non-production cluster first |
| Enable for test namespace | Single non-critical service |
| Validate mTLS | Verify encryption between services |
| Validate observability | Metrics, traces, access logs working |

### Phase 2: Expansion (Week 3-6)

| Task | Details |
|------|---------|
| Enable for all staging | All namespaces in staging |
| Add traffic policies | Timeouts, retries, circuit breaking |
| Add authorization policies | Default deny + explicit allow |
| Performance test | Measure latency/throughput impact |
| Tune resources | Right-size proxy resources |

### Phase 3: Production (Week 7-12)

| Task | Details |
|------|---------|
| Enable in production | Start with non-critical services |
| Progressive rollout | Namespace by namespace |
| Monitoring | Dashboard for mesh health |
| Alerting | Alert on proxy errors, cert expiry, config sync |
| Team training | Troubleshooting, common operations |

### Phase 4: Advanced (Ongoing)

| Task | Details |
|------|---------|
| Multi-cluster | Connect clusters if needed |
| Progressive delivery | Canary deployments via mesh |
| External authorization | OPA or custom authz |
| Wasm extensions | Custom logic at proxy level |
| Chaos engineering | Fault injection in production |

---

*This completes the Service Mesh Knowledge Base.*

*Return to [Index](00-index.md)*
