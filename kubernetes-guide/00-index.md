# Kubernetes — The Definitive Architect's Knowledge Base

> **Purpose**: A comprehensive reference for senior/staff architects covering Kubernetes history, architecture, workloads, networking, storage, security, observability, operations, and real-world patterns.

---

## Document Index

| Part | File | Topics Covered |
|------|------|---------------|
| 1 | [01-history-and-fundamentals.md](01-history-and-fundamentals.md) | History, Borg heritage, CNCF, distributions, managed services, competitive landscape |
| 2 | [02-architecture-deep-dive.md](02-architecture-deep-dive.md) | Control plane, etcd, API server, scheduler, controller manager, kubelet, kube-proxy, CRI/CNI/CSI |
| 3 | [03-workloads-and-scheduling.md](03-workloads-and-scheduling.md) | Pods, Deployments, StatefulSets, DaemonSets, Jobs, CronJobs, init/sidecar containers, scheduling |
| 4 | [04-networking.md](04-networking.md) | Services, Ingress, Gateway API, NetworkPolicies, DNS, CNI plugins, service mesh |
| 5 | [05-storage.md](05-storage.md) | PV, PVC, StorageClasses, CSI drivers, StatefulSet storage, backup patterns |
| 6 | [06-configuration-and-secrets.md](06-configuration-and-secrets.md) | ConfigMaps, Secrets, environment variables, external secrets operators |
| 7 | [07-security.md](07-security.md) | RBAC, ServiceAccounts, Pod Security Standards, NetworkPolicies, OPA/Gatekeeper, supply chain |
| 8 | [08-observability.md](08-observability.md) | Metrics (Prometheus), logging (Loki/EFK), tracing, dashboards, alerting |
| 9 | [09-operations-and-troubleshooting.md](09-operations-and-troubleshooting.md) | Cluster upgrades, etcd operations, disaster recovery, debugging, kubectl mastery |
| 10 | [10-advanced-patterns.md](10-advanced-patterns.md) | Operators, CRDs, Helm, GitOps, multi-cluster, autoscaling, cost optimization |
| 11 | [11-kubectl-cheatsheet.md](11-kubectl-cheatsheet.md) | Every kubectl command organized by task, with examples |

---

*Generated: 2026-05-13 | Covers Kubernetes 1.30+, Helm 3, Gateway API v1, Prometheus stack*
