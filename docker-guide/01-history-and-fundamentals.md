# Part 1: History, Evolution, and Fundamentals

---

## 1.1 The Founding Story

### The Problem

Before containers, deploying software was painful. Developers built on their laptops (Mac/Windows), deployed to staging (maybe Ubuntu), and production ran RHEL. "Works on my machine" was the industry's most common phrase. Configuration drift between environments caused outages. Virtual machines solved isolation but were heavy — each VM carried a full OS kernel, consumed GBs of RAM, and took minutes to boot.

### The Insight

**Solomon Hykes** and his team at **dotCloud** (a Platform-as-a-Service startup in Paris, France) were building an internal tool to package and ship applications reliably. They realized that Linux already had the primitives for lightweight isolation — **namespaces** (isolation) and **cgroups** (resource limits) — but nobody had packaged them into a developer-friendly tool.

The insight: **what if you could package an application and all its dependencies into a single, portable artifact that runs identically everywhere?**

### Timeline

| Year | Event |
|------|-------|
| 2008 | **LXC (Linux Containers)** released — first mainstream userspace interface for Linux container features |
| 2010 | **dotCloud** founded by Solomon Hykes, Sebastien Pahl, and Andrea Luzzardi in Paris |
| 2013 (Mar) | Docker 0.1 released as open-source at PyCon. Originally built on **LXC**. Lightning talk goes viral |
| 2013 (Oct) | dotCloud Inc. renames to **Docker Inc.** |
| 2014 (Jun) | Docker 1.0 GA released. Production-ready. Replaces LXC with **libcontainer** (Go-based) |
| 2014 | Google, Microsoft, Amazon, IBM, Red Hat all announce Docker support |
| 2015 (Jun) | **Open Container Initiative (OCI)** founded. Docker donates libcontainer as **runc** |
| 2015 (Nov) | Docker 1.9: multi-host networking, persistent volumes |
| 2016 (Jun) | Docker 1.12: **Swarm mode** built into Docker Engine |
| 2017 (Mar) | Docker donates **containerd** to CNCF. Docker Engine becomes a thin wrapper around containerd + runc |
| 2017 (Oct) | **Moby Project** announced — Docker open-source components reorganized |
| 2019 | Docker Inc. sells Docker Enterprise to **Mirantis**. Refocuses on developer tools (Docker Desktop) |
| 2020 | Kubernetes deprecates **dockershim** (Docker-specific CRI). Containers still work; just uses containerd directly |
| 2021 | Docker Desktop introduces **subscription requirement** for large enterprises (>250 employees or >$10M revenue) |
| 2022 | Docker Desktop adds Kubernetes integration, Dev Environments, Extensions |
| 2023 | Docker adds **Docker Scout** (supply chain security), **Docker Init** (project scaffolding) |
| 2024 | Docker integrates AI assistants, improves BuildKit performance, WASM support |
| 2025 | Docker continues focus on developer experience, security, AI-assisted development |

---

## 1.2 Containers vs Virtual Machines

```
┌─────────────────────────┐    ┌─────────────────────────┐
│    Virtual Machines      │    │      Containers          │
│                          │    │                          │
│ ┌─────┐ ┌─────┐ ┌─────┐│    │ ┌─────┐ ┌─────┐ ┌─────┐│
│ │App A│ │App B│ │App C││    │ │App A│ │App B│ │App C││
│ ├─────┤ ├─────┤ ├─────┤│    │ ├─────┤ ├─────┤ ├─────┤│
│ │Bins │ │Bins │ │Bins ││    │ │Bins │ │Bins │ │Bins ││
│ │Libs │ │Libs │ │Libs ││    │ │Libs │ │Libs │ │Libs ││
│ ├─────┤ ├─────┤ ├─────┤│    │ └──┬──┘ └──┬──┘ └──┬──┘│
│ │Guest│ │Guest│ │Guest││    │    └───────┼───────┘    │
│ │OS   │ │OS   │ │OS   ││    │  ┌────────┴──────────┐  │
│ └─────┘ └─────┘ └─────┘│    │  │  Container Runtime │  │
│ ┌───────────────────────┤    │  │  (containerd/runc) │  │
│ │     Hypervisor        │    │  └────────┬──────────┘  │
│ │  (VMware/KVM/Hyper-V) │    │  ┌────────┴──────────┐  │
│ └───────────┬───────────┤    │  │   Host OS Kernel   │  │
│ ┌───────────┴───────────┤    │  └────────┬──────────┘  │
│ │     Host OS           │    │  ┌────────┴──────────┐  │
│ └───────────────────────┤    │  │   Hardware         │  │
│ │     Hardware          │    │  └───────────────────┘  │
│ └───────────────────────┘    └─────────────────────────┘
     Heavy (GBs each)              Light (MBs each)
     Minutes to boot               Seconds to start
     Full OS isolation             Process-level isolation
```

| Feature | Virtual Machine | Container |
|---------|----------------|-----------|
| **Isolation** | Full (separate kernel) | Process-level (shared kernel) |
| **Boot time** | 30-120 seconds | 0.1-2 seconds |
| **Size** | GBs (full OS) | MBs (app + deps only) |
| **Overhead** | High (hypervisor, guest OS) | Minimal (shared kernel) |
| **Density** | 10-50 VMs per host | 100-1000+ containers per host |
| **Portability** | Limited (hypervisor-dependent) | High (OCI standard) |
| **Security isolation** | Strong (hardware-level) | Good (kernel-level, weaker than VM) |
| **Use case** | Full OS workloads, legacy apps, different OS kernels | Microservices, CI/CD, 12-factor apps |

---

## 1.3 The Container Ecosystem — Key Players

### OCI (Open Container Initiative)

Founded in 2015 by Docker, CoreOS, Google, and others under the Linux Foundation. Defines two specifications:

1. **OCI Image Spec**: How container images are built and distributed (layers, manifests, configs).
2. **OCI Runtime Spec**: How containers are executed (filesystem, namespaces, cgroups configuration).

This ensures portability: an image built by Docker can be run by Podman, containerd, CRI-O, or any OCI-compliant runtime.

### Runtime Landscape

```
High-Level Runtimes (Container Managers)
├── Docker Engine (dockerd → containerd → runc)
├── Podman (daemonless, rootless, drop-in Docker replacement)
├── containerd (CNCF project, used by Docker and Kubernetes)
└── CRI-O (Kubernetes-only, OCI-native)

Low-Level Runtimes (OCI Runtimes)
├── runc (reference OCI runtime, written in Go)
├── crun (C-based, faster startup than runc)
├── youki (Rust-based OCI runtime)
├── gVisor (runsc — sandboxed runtime by Google)
├── Kata Containers (VM-based isolation with container UX)
└── WasmEdge / Spin (WebAssembly runtimes, emerging)
```

### Docker vs Podman vs containerd

| Feature | Docker | Podman | containerd |
|---------|--------|--------|-----------|
| **Architecture** | Client-server (daemon) | Daemonless | Daemon (system service) |
| **Root required** | Default yes (rootless available) | Rootless by default | Depends on config |
| **CLI compatibility** | Native | Docker-compatible (`alias docker=podman`) | ctr / nerdctl |
| **Compose support** | Docker Compose v2 | podman-compose or podman with --compose | nerdctl compose |
| **Kubernetes CRI** | Via containerd (not directly) | Via CRI-O or Podman | Native CRI support |
| **Build** | BuildKit | Buildah (separate tool) | BuildKit (via nerdctl) |
| **Swarm support** | Yes | No | No |
| **Best for** | Developer experience, broad ecosystem | Security-focused, RHEL/Fedora, rootless | Kubernetes nodes, minimal runtime |

---

## 1.4 The 12-Factor App and Container Philosophy

Containers embody the [12-Factor App](https://12factor.net/) methodology:

| Factor | Container Practice |
|--------|-------------------|
| **I. Codebase** | One repo → one image |
| **II. Dependencies** | All deps in the image (Dockerfile) |
| **III. Config** | Environment variables, not baked-in files |
| **IV. Backing Services** | Attach via network (other containers, cloud services) |
| **V. Build, Release, Run** | Build image → tag/push → run container |
| **VI. Processes** | Stateless containers; state in external stores |
| **VII. Port Binding** | Container exposes port; host maps it |
| **VIII. Concurrency** | Scale by running more containers |
| **IX. Disposability** | Fast startup, graceful shutdown (SIGTERM handling) |
| **X. Dev/Prod Parity** | Same image in dev, staging, and prod |
| **XI. Logs** | Write to stdout/stderr; let platform collect |
| **XII. Admin Processes** | Run as one-off containers (`docker exec`, init containers) |

---

## 1.5 Docker Licensing and Editions

| Product | Cost | Use Case |
|---------|------|----------|
| **Docker Engine (CE)** | Free, open-source (Apache 2.0) | Server-side container runtime |
| **Docker CLI** | Free, open-source | Command-line interface |
| **Docker Desktop — Personal** | Free | Individual developers, education, open-source |
| **Docker Desktop — Pro** | $5/user/month | Professional developers, small teams |
| **Docker Desktop — Team** | $9/user/month | Collaboration, centralized management |
| **Docker Desktop — Business** | $24/user/month | Enterprise features: SSO, SCIM, image access management |
| **Docker Hub — Free** | Free | 1 private repo, rate-limited pulls (100/6h anonymous, 200/6h authenticated) |
| **Docker Hub — Pro** | $5/month | Unlimited private repos, 5000 pulls/day |
| **Docker Hub — Team** | $9/user/month | Team collaboration, audit logs |
| **Docker Hub — Business** | $24/user/month | SSO, SCIM, audit, compliance |
| **Docker Scout** | Free tier + paid | Supply chain security, CVE scanning |

**Important for enterprises**: Docker Desktop requires a **paid subscription** for companies with more than 250 employees OR more than $10 million annual revenue. Docker Engine (CLI, daemon) on Linux servers remains free.

---

## 1.6 Competitive Landscape

| Tool | Strengths | When to Use |
|------|-----------|-------------|
| **Docker** | Best developer UX, largest ecosystem, Docker Hub | Default choice for most teams |
| **Podman** | Rootless, daemonless, RHEL-native, Docker-compatible | Security-sensitive environments, Red Hat shops |
| **containerd + nerdctl** | Lightweight, Kubernetes-native | Minimal container runtime on K8s nodes |
| **CRI-O** | Purpose-built for Kubernetes, minimal | Kubernetes-only, OpenShift |
| **LXC/LXD** | System containers (full OS), long-lived | VM replacement for system workloads |
| **Buildah** | Image building without daemon | CI/CD pipelines, rootless builds |
| **Kaniko** | Build images in Kubernetes (no Docker daemon) | CI/CD in Kubernetes clusters |
| **Kata Containers** | VM-level isolation with container UX | Multi-tenant, untrusted workloads |
| **gVisor** | Sandboxed runtime, limited syscall surface | Security-critical workloads |
| **Firecracker** | microVM (AWS Lambda/Fargate uses it) | Serverless, multi-tenant isolation |

---

*Next: [Part 2 — Architecture and Internals](02-architecture-and-internals.md)*
