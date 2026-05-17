# Istio Knowledge Base — Index

> A comprehensive reference for Istio — the most feature-rich service mesh for Kubernetes.

---

## Table of Contents

1. [History and Fundamentals](01-history-and-fundamentals.md) — Origins (Google/Lyft/IBM), architecture evolution (from microservices to ambient mesh), Envoy proxy, Istio vs alternatives
2. [Architecture and Installation](02-architecture.md) — Control plane (istiod), data plane (sidecar vs ambient), Envoy proxy deep dive, installation methods, profiles, resource requirements
3. [Traffic Management](03-traffic-management.md) — VirtualService, DestinationRule, Gateway, ServiceEntry, traffic splitting, canary deployments, circuit breaking, retries, timeouts, fault injection, mirroring
4. [Security](04-security.md) — mTLS (PeerAuthentication), RequestAuthentication (JWT), AuthorizationPolicy (L7 RBAC), certificate management, external authorization
5. [Observability](05-observability.md) — Metrics (Prometheus integration), distributed tracing (Jaeger/Zipkin/Tempo), access logging, Kiali service mesh visualization, Grafana dashboards
6. [Operations and Advanced Patterns](06-operations.md) — Multi-cluster mesh, mesh expansion (VMs), Istio upgrades (canary/revision-based), performance tuning, debugging, Wasm extensions, ambient mesh
