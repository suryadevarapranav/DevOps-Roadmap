# Docker — The Definitive Architect's Knowledge Base

> **Purpose**: A comprehensive reference for senior/staff architects covering Docker's history, internals, image building, networking, storage, security, orchestration, enterprise patterns, and real-world operational expertise.

---

## Document Index

| Part | File | Topics Covered |
|------|------|---------------|
| 1 | [01-history-and-fundamentals.md](01-history-and-fundamentals.md) | History, founding, containerization vs VMs, OCI standards, Docker vs containerd vs CRI-O, competitive landscape |
| 2 | [02-architecture-and-internals.md](02-architecture-and-internals.md) | Docker Engine architecture, containerd, runc, namespaces, cgroups, union filesystems, image layers, copy-on-write |
| 3 | [03-images-and-dockerfile.md](03-images-and-dockerfile.md) | Dockerfile deep dive, multi-stage builds, layer caching, image optimization, registries, tagging strategies |
| 4 | [04-networking-deep-dive.md](04-networking-deep-dive.md) | Bridge, host, overlay, macvlan, none networks, DNS, service discovery, port mapping, iptables, network troubleshooting |
| 5 | [05-storage-and-volumes.md](05-storage-and-volumes.md) | Volumes, bind mounts, tmpfs, storage drivers, volume plugins, data persistence patterns, backup strategies |
| 6 | [06-security.md](06-security.md) | Root vs rootless, capabilities, seccomp, AppArmor, SELinux, image scanning, secrets, supply chain security, CIS benchmarks |
| 7 | [07-docker-compose.md](07-docker-compose.md) | Compose file reference, services, networks, volumes, profiles, extends, overrides, production patterns |
| 8 | [08-enterprise-patterns.md](08-enterprise-patterns.md) | CI/CD integration, registry management, multi-arch builds, logging, monitoring, resource limits, governance |
| 9 | [09-commands-cheatsheet.md](09-commands-cheatsheet.md) | Every Docker CLI command with examples, organized by category, troubleshooting runbooks |

---

*Generated: 2026-05-13 | Covers Docker Engine 27.x, Docker Compose v2, BuildKit, containerd 1.7+*
