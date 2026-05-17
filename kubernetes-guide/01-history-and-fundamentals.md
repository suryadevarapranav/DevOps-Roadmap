# Part 1: History, Evolution, and Fundamentals

---

## 1.1 The Founding Story

### Google's Borg and Omega

Google had been running containers in production since **2003** using an internal system called **Borg**. By 2014, Borg was managing billions of containers per week across Google's global infrastructure. Every Google service — Search, Gmail, YouTube, Maps — ran on Borg.

Borg's successor, **Omega**, introduced a shared-state architecture with optimistic concurrency. Lessons from both systems were distilled into Kubernetes.

### Birth of Kubernetes

In 2014, Google engineers **Joe Beda**, **Brendan Burns**, and **Craig McLuckie** proposed open-sourcing an opinionated container orchestration system based on Borg/Omega principles. The project was internally codenamed **"Project 7"** (after the Star Trek Borg character Seven of Nine) — hence **K8s** (K + 8 letters + s).

### Timeline

| Year | Event |
|------|-------|
| 2003 | Google's Borg system operational |
| 2013 | Google's Omega paper published |
| 2014 (Jun) | Kubernetes announced at DockerCon by Google |
| 2014 (Jul) | First commit to GitHub. Written in Go |
| 2015 (Jul) | **Kubernetes 1.0** released. Google donates to newly formed **CNCF** (Cloud Native Computing Foundation) |
| 2015 | CNCF founded as part of Linux Foundation. Kubernetes is the seed project |
| 2016 | Kubernetes 1.3: PetSets (later StatefulSets), cluster federation, RBAC alpha |
| 2017 | All major clouds adopt: GKE (Google), EKS announced (AWS), AKS (Azure) |
| 2017 | Kubernetes wins the orchestration war. Docker Swarm and Mesos decline |
| 2018 | Kubernetes 1.10: CSI (Container Storage Interface), Pod priority/preemption |
| 2019 | Kubernetes 1.14: Windows container support GA |
| 2020 | Kubernetes 1.20: Dockershim deprecated. CRI (containerd/CRI-O) preferred |
| 2021 | Kubernetes 1.21: CronJobs GA, Immutable Secrets/ConfigMaps |
| 2022 | Kubernetes 1.24: Dockershim removed. Pod Security Admission GA. Gateway API beta |
| 2023 | Kubernetes 1.27-1.28: In-place pod resize, sidecar containers, CEL validation |
| 2024 | Kubernetes 1.29-1.30: Gateway API v1 GA, sidecar containers GA, contextual logging |
| 2025 | Kubernetes 1.31+: Continued focus on security, multi-cluster, WASM |

---

## 1.2 Core Concepts

### The Kubernetes Model

```
Desired State (YAML manifests)
        │
        ▼
┌──────────────────┐
│   API Server     │ ← Stores desired state in etcd
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Controllers    │ ← Continuously reconcile: actual → desired
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│   Actual State   │ ← Pods running on nodes
└──────────────────┘
```

**Declarative model**: You tell Kubernetes **what** you want (desired state), not **how** to achieve it. Controllers continuously reconcile actual state toward desired state.

### Key Abstractions

| Concept | What It Is |
|---------|-----------|
| **Pod** | Smallest deployable unit. One or more containers sharing network/storage. |
| **ReplicaSet** | Ensures N pod replicas are running. Managed by Deployments. |
| **Deployment** | Declarative updates for Pods. Manages ReplicaSets, rolling updates, rollbacks. |
| **Service** | Stable network endpoint for a set of Pods (load balancing, discovery). |
| **Namespace** | Virtual cluster within a cluster (isolation boundary). |
| **Node** | A machine (physical or VM) in the cluster running kubelet. |
| **ConfigMap** | Non-confidential key-value configuration. |
| **Secret** | Confidential data (base64-encoded by default). |
| **PersistentVolume (PV)** | A piece of storage provisioned in the cluster. |
| **PersistentVolumeClaim (PVC)** | A request for storage by a user/pod. |
| **Ingress** | HTTP/HTTPS routing from outside the cluster to Services. |
| **NetworkPolicy** | Firewall rules for pod-to-pod traffic. |

---

## 1.3 Kubernetes Distributions and Managed Services

### Managed Kubernetes (Cloud Providers)

| Service | Provider | Control Plane | Notes |
|---------|----------|--------------|-------|
| **GKE** | Google Cloud | Fully managed | Most mature, Autopilot mode, fastest upstream adoption |
| **EKS** | AWS | Managed (you manage nodes or use Fargate) | Largest market share, deep AWS integration |
| **AKS** | Azure | Managed | Good Azure AD integration, free control plane |
| **OKE** | Oracle Cloud | Managed | Competitive pricing |
| **IKS** | IBM Cloud | Managed | Satellite for hybrid |
| **DOKS** | DigitalOcean | Managed | Simple, affordable |
| **LKE** | Linode/Akamai | Managed | Budget-friendly |

### Self-Managed / On-Premises

| Distribution | Vendor | Best For |
|-------------|--------|----------|
| **OpenShift** | Red Hat/IBM | Enterprise on-prem, built-in CI/CD, strong security defaults |
| **Rancher (RKE2/K3s)** | SUSE | Multi-cluster management, edge computing (K3s) |
| **Tanzu** | VMware/Broadcom | VMware infrastructure integration |
| **Charmed Kubernetes** | Canonical | Ubuntu environments |
| **kubeadm** | Kubernetes project | DIY clusters, learning, air-gapped |
| **K3s** | SUSE/Rancher | Edge, IoT, single-node, resource-constrained |
| **MicroK8s** | Canonical | Developer workstations, IoT, snap-based |
| **kind** | Kubernetes SIGs | Local development, CI testing (K8s in Docker) |
| **minikube** | Kubernetes project | Local development, single-node |

---

## 1.4 The CNCF Landscape

The Cloud Native Computing Foundation (CNCF) hosts Kubernetes and 170+ related projects organized into categories:

| Category | Key Projects |
|----------|-------------|
| **Orchestration** | Kubernetes |
| **Runtime** | containerd, CRI-O, gVisor, Kata Containers |
| **Networking** | Cilium, Calico, Flannel, Istio, Envoy, CoreDNS |
| **Storage** | Rook (Ceph), Longhorn, OpenEBS |
| **Observability** | Prometheus, Grafana, Jaeger, OpenTelemetry, Fluentd, Thanos, Loki |
| **Security** | Falco, OPA/Gatekeeper, cert-manager, SPIFFE/SPIRE |
| **CI/CD** | Argo, Flux, Tekton |
| **Service Mesh** | Istio, Linkerd, Cilium Service Mesh |
| **Package Management** | Helm, Kustomize |

### CNCF Project Maturity Levels

| Level | Meaning | Examples |
|-------|---------|---------|
| **Graduated** | Production-proven, strong governance | Kubernetes, Prometheus, Envoy, containerd, Helm, Argo, Cilium |
| **Incubating** | Growing adoption, maturing | Longhorn, OpenTelemetry, Backstage |
| **Sandbox** | Early stage, experimental | Various |

---

*Next: [Part 2 — Architecture Deep Dive](02-architecture-deep-dive.md)*
