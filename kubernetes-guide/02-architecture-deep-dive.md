# Part 2: Architecture Deep Dive

---

## 2.1 Cluster Architecture

```
┌────────────────────── Control Plane ──────────────────────┐
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │  kube-apiserver│  │  etcd        │  │ kube-scheduler │  │
│  │  (REST API)   │  │  (key-value  │  │ (pod placement)│  │
│  │               │◄─┤   store)     │  │               │  │
│  └──────┬───────┘  └──────────────┘  └────────────────┘  │
│         │                                                  │
│  ┌──────┴───────────────────┐  ┌───────────────────────┐  │
│  │  kube-controller-manager │  │ cloud-controller-mgr  │  │
│  │  (reconciliation loops)  │  │ (cloud provider APIs) │  │
│  └──────────────────────────┘  └───────────────────────┘  │
└────────────────────────┬──────────────────────────────────┘
                         │ HTTPS (port 6443)
         ┌───────────────┼───────────────┐
         │               │               │
┌────────┴────┐  ┌───────┴─────┐  ┌─────┴───────┐
│   Node 1    │  │   Node 2    │  │   Node 3    │
│ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │
│ │ kubelet │ │  │ │ kubelet │ │  │ │ kubelet │ │
│ ├─────────┤ │  │ ├─────────┤ │  │ ├─────────┤ │
│ │kube-proxy│ │  │ │kube-proxy│ │  │ │kube-proxy│ │
│ ├─────────┤ │  │ ├─────────┤ │  │ ├─────────┤ │
│ │containerd│ │  │ │containerd│ │  │ │containerd│ │
│ ├─────────┤ │  │ ├─────────┤ │  │ ├─────────┤ │
│ │ Pod Pod │ │  │ │ Pod Pod │ │  │ │ Pod Pod │ │
│ │ Pod Pod │ │  │ │ Pod     │ │  │ │ Pod Pod │ │
│ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

## 2.2 Control Plane Components

### kube-apiserver

The front door for all cluster operations. Every kubectl command, every controller action, every kubelet heartbeat goes through the API server.

- **Stateless**: Can be horizontally scaled (multiple replicas behind a load balancer).
- **RESTful**: All resources are CRUD-accessible via HTTP (GET, POST, PUT, DELETE, PATCH, WATCH).
- **Authentication**: Client certificates, bearer tokens, OIDC, webhook.
- **Authorization**: RBAC (primary), ABAC, webhook.
- **Admission Control**: Mutating and validating admission webhooks, Pod Security Admission.
- **Port**: 6443 (HTTPS).

### etcd

Distributed key-value store that holds **all cluster state**. The single source of truth.

- **Consensus**: Raft protocol (requires majority quorum: 2/3, 3/5, etc.).
- **Recommended size**: 3 or 5 nodes (always odd for quorum).
- **Storage**: Flat key-value space. Keys are hierarchical paths like `/registry/pods/default/nginx-abc123`.
- **Watch**: Clients (controllers) can watch for changes to specific keys/prefixes.
- **Performance**: Handles up to ~10,000 writes/sec. Sensitive to disk latency — use SSDs.
- **Size limit**: Default max object size is 1.5MB. Total DB size should stay under 8GB.

### kube-scheduler

Decides which node a pod runs on. A two-phase process:

1. **Filtering**: Eliminate nodes that can't run the pod (insufficient resources, taints, affinity rules).
2. **Scoring**: Rank remaining nodes by preference (resource balance, locality, etc.).

### kube-controller-manager

Runs built-in controller loops:

| Controller | What It Reconciles |
|-----------|-------------------|
| **Deployment** | Ensures desired ReplicaSets exist, handles rolling updates |
| **ReplicaSet** | Ensures desired pod count |
| **StatefulSet** | Ordered pod creation, stable identity |
| **DaemonSet** | One pod per node |
| **Job** | Run-to-completion workloads |
| **Node** | Monitors node health, marks unhealthy |
| **Service Account** | Creates default ServiceAccounts for namespaces |
| **Endpoint/EndpointSlice** | Maps Services to pod IPs |
| **Namespace** | Finalizers, cleanup on deletion |
| **PV / PVC** | Storage binding and provisioning |
| **Garbage Collector** | Cascading deletion of owned resources |

### cloud-controller-manager

Integrates with cloud provider APIs for:
- **Node**: Registers nodes with cloud metadata (instance type, zone).
- **Route**: Configures cloud routes for pod networking.
- **Service**: Creates cloud load balancers for `type: LoadBalancer` services.

---

## 2.3 Node Components

### kubelet

Agent running on every node. Responsible for:
- Receiving pod specs from the API server.
- Calling the container runtime (via CRI) to start/stop containers.
- Reporting pod and node status back to the API server.
- Running liveness, readiness, and startup probes.
- Managing volumes and secrets mounting.

### kube-proxy

Maintains network rules for Service abstraction:
- **iptables mode** (default): Programs iptables rules for service IP → pod IP translation.
- **IPVS mode**: Uses Linux IPVS for better performance at scale (10,000+ services).
- **nftables mode** (new): Uses nftables for modern kernel support.
- **eBPF mode** (Cilium): Replaces kube-proxy entirely with eBPF programs.

### Container Runtime (CRI)

| Runtime | Description |
|---------|-------------|
| **containerd** | Default for most distributions. CNCF graduated. |
| **CRI-O** | Kubernetes-native runtime by Red Hat. Used in OpenShift. |

---

## 2.4 Plugin Interfaces

| Interface | Full Name | Purpose | Examples |
|-----------|-----------|---------|---------|
| **CRI** | Container Runtime Interface | Run containers | containerd, CRI-O |
| **CNI** | Container Network Interface | Pod networking | Calico, Cilium, Flannel, Weave |
| **CSI** | Container Storage Interface | Persistent storage | EBS CSI, EFS CSI, Ceph CSI, Longhorn |

---

## 2.5 API Resource Model

```
/api/v1/namespaces/default/pods/nginx-abc123
  │       │            │         │      │
  │       │            │         │      └── Resource name
  │       │            │         └── Resource type
  │       │            └── Namespace
  │       └── API version
  └── API group (core group = /api, others = /apis)
```

### API Groups

| Group | Path | Resources |
|-------|------|-----------|
| Core (legacy) | `/api/v1` | pods, services, configmaps, secrets, namespaces, nodes, PVs, PVCs |
| apps | `/apis/apps/v1` | deployments, statefulsets, daemonsets, replicasets |
| batch | `/apis/batch/v1` | jobs, cronjobs |
| networking.k8s.io | `/apis/networking.k8s.io/v1` | ingresses, networkpolicies |
| rbac.authorization.k8s.io | `/apis/rbac.authorization.k8s.io/v1` | roles, clusterroles, bindings |
| storage.k8s.io | `/apis/storage.k8s.io/v1` | storageclasses, csinodes, csidrivers |
| gateway.networking.k8s.io | `/apis/gateway.networking.k8s.io/v1` | gateways, httproutes |
| autoscaling | `/apis/autoscaling/v2` | horizontalpodautoscalers |
| policy | `/apis/policy/v1` | poddisruptionbudgets |

### Object Structure (Every K8s Object)

```yaml
apiVersion: apps/v1          # API group + version
kind: Deployment              # Resource type
metadata:
  name: my-app               # Object name (unique within namespace)
  namespace: default          # Namespace
  labels:                     # Key-value pairs for selection/organization
    app: my-app
    version: v1
  annotations:                # Non-identifying metadata
    description: "My application"
  ownerReferences: [...]      # Garbage collection chain
spec:                         # Desired state (you define this)
  ...
status:                       # Actual state (controllers update this)
  ...
```

---

*Next: [Part 3 — Workloads and Scheduling](03-workloads-and-scheduling.md)*
