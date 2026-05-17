# Part 6: Security

---

## 6.1 Container Security Model

```
┌─────────────────── Threat Surface ────────────────────┐
│                                                        │
│  Image Supply Chain    Runtime Security    Host Security│
│  ├─ Base image vulns   ├─ Root in container ├─ Kernel │
│  ├─ Dependency CVEs    ├─ Capability abuse  ├─ Docker │
│  ├─ Malicious layers   ├─ Container escape  │  daemon │
│  ├─ Secrets in image   ├─ Resource abuse    ├─ Socket │
│  └─ Unsigned images    └─ Network attacks   │  access │
│                                              └─ Host  │
│                                                mounts │
└────────────────────────────────────────────────────────┘
```

---

## 6.2 Running as Non-Root

**The single most important container security practice.**

```dockerfile
# In Dockerfile — create and switch to non-root user
FROM node:20-alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
WORKDIR /app
COPY --chown=appuser:appgroup . .
RUN npm ci --production
USER appuser
CMD ["node", "server.js"]
```

```bash
# At runtime — override user
docker run --user 1000:1000 myapp

# Verify running user
docker exec my_container whoami
docker exec my_container id
```

### Rootless Docker

Run the entire Docker daemon as a non-root user:

```bash
# Install rootless Docker
dockerd-rootless-setuptool.sh install

# Uses user namespaces — UID 0 in container maps to unprivileged UID on host
# Storage in ~/.local/share/docker/
# Socket at /run/user/$(id -u)/docker.sock
```

---

## 6.3 Linux Capabilities

Instead of full root privileges, containers get a subset of Linux capabilities:

```bash
# Drop all capabilities, add only what's needed
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE myapp

# View default capabilities
docker inspect --format '{{.HostConfig.CapAdd}} {{.HostConfig.CapDrop}}' my_container
```

### Default Capabilities (Docker grants these by default)

| Capability | Purpose |
|-----------|---------|
| `CHOWN` | Change file ownership |
| `DAC_OVERRIDE` | Bypass file permission checks |
| `FSETID` | Don't clear setuid/setgid bits on file modification |
| `FOWNER` | Bypass permission checks on file owner |
| `MKNOD` | Create special files |
| `NET_RAW` | Use raw sockets (ping) |
| `SETGID` | Change process GID |
| `SETUID` | Change process UID |
| `SETFCAP` | Set file capabilities |
| `SETPCAP` | Modify process capabilities |
| `NET_BIND_SERVICE` | Bind to ports < 1024 |
| `SYS_CHROOT` | Use chroot |
| `KILL` | Send signals to any process |
| `AUDIT_WRITE` | Write to kernel audit log |

### Capabilities to NEVER Add (Unless Absolutely Necessary)

| Capability | Risk |
|-----------|------|
| `SYS_ADMIN` | Near-root; can mount filesystems, modify namespaces — container escape risk |
| `SYS_PTRACE` | Debug/trace any process — can extract secrets from memory |
| `NET_ADMIN` | Modify network config — can sniff traffic, modify routing |
| `SYS_MODULE` | Load kernel modules — full kernel access |

---

## 6.4 Seccomp, AppArmor, SELinux

### Seccomp (Secure Computing Mode)

Filters which system calls a container can make.

```bash
# Docker's default seccomp profile blocks ~44 dangerous syscalls
# (e.g., reboot, mount, kexec_load, init_module)

# Run with custom seccomp profile
docker run --security-opt seccomp=/path/to/profile.json myapp

# Disable seccomp (dangerous — for debugging only)
docker run --security-opt seccomp=unconfined myapp
```

### AppArmor

```bash
# Run with specific AppArmor profile
docker run --security-opt apparmor=my-profile myapp

# Docker's default: docker-default profile
```

### Read-Only Root Filesystem

```bash
# Prevent writes to container filesystem (defense in depth)
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /var/run \
  myapp
```

---

## 6.5 Image Security

### Image Scanning

```bash
# Docker Scout (built into Docker Desktop)
docker scout cves myimage:latest
docker scout quickview myimage:latest

# Trivy (open-source, by Aqua Security)
trivy image myimage:latest
trivy image --severity HIGH,CRITICAL myimage:latest

# Grype (open-source, by Anchore)
grype myimage:latest
```

### Content Trust (Image Signing)

```bash
# Enable Docker Content Trust
export DOCKER_CONTENT_TRUST=1

# Now docker push signs images, docker pull verifies signatures
docker push myregistry.com/myapp:1.0.0    # Signs automatically
docker pull myregistry.com/myapp:1.0.0    # Verifies signature

# Cosign (sigstore — modern alternative, works with OCI registries)
cosign sign myregistry.com/myapp:1.0.0
cosign verify myregistry.com/myapp:1.0.0
```

### Secrets Management

```bash
# NEVER do this:
# ENV DB_PASSWORD=supersecret                # Visible in docker inspect
# COPY credentials.json /app/               # Baked into image layer

# DO: Use build secrets (BuildKit)
RUN --mount=type=secret,id=db_password \
    cat /run/secrets/db_password | setup_db

docker build --secret id=db_password,src=./db_password.txt .

# DO: Use runtime secrets
docker run -e DB_PASSWORD_FILE=/run/secrets/db_password \
  --mount type=bind,source=./secrets/db_password,target=/run/secrets/db_password,readonly \
  myapp

# DO: Docker Swarm secrets
echo "supersecret" | docker secret create db_password -
docker service create --secret db_password myapp
# Available at /run/secrets/db_password inside the container
```

---

## 6.6 Security Best Practices Checklist

```
Image Build:
□ Use minimal base images (alpine, distroless, scratch)
□ Multi-stage builds — no build tools in production image
□ Pin base image versions (no :latest)
□ Scan images for CVEs in CI/CD pipeline
□ No secrets in images (use build secrets or runtime injection)
□ Run as non-root user (USER instruction)
□ Use .dockerignore to exclude sensitive files
□ Sign images (Docker Content Trust or Cosign)

Runtime:
□ Drop all capabilities, add only needed ones (--cap-drop=ALL --cap-add=...)
□ Read-only root filesystem (--read-only)
□ No --privileged flag (ever, in production)
□ Resource limits (--memory, --cpus, --pids-limit)
□ Don't mount Docker socket into containers
□ Use user-defined networks (not default bridge)
□ Enable seccomp and AppArmor profiles
□ Health checks defined

Host:
□ Keep Docker Engine updated
□ Enable audit logging
□ Restrict access to Docker socket (root-only or rootless mode)
□ Use TLS for remote Docker API access
□ Regular OS patching
```

---

*Next: [Part 7 — Docker Compose](07-docker-compose.md)*
