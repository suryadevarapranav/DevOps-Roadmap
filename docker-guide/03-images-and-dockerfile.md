# Part 3: Images and Dockerfile Deep Dive

---

## 3.1 Dockerfile Reference — Every Instruction

### FROM — Base Image

```dockerfile
# Standard
FROM ubuntu:22.04

# Multi-stage (named)
FROM golang:1.22-alpine AS builder
FROM node:20-slim AS frontend

# Scratch (empty base — for static binaries)
FROM scratch

# Platform-specific
FROM --platform=linux/amd64 python:3.12-slim
```

### RUN — Execute Commands

```dockerfile
# Shell form (runs in /bin/sh -c)
RUN apt-get update && apt-get install -y curl

# Exec form (no shell interpolation)
RUN ["apt-get", "update"]

# Best practice: chain commands to minimize layers
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        curl \
        ca-certificates \
        gnupg && \
    rm -rf /var/lib/apt/lists/*

# Mount cache (BuildKit) — dramatically speeds up rebuilds
RUN --mount=type=cache,target=/var/cache/apt \
    --mount=type=cache,target=/var/lib/apt \
    apt-get update && apt-get install -y curl

# Mount secret (BuildKit) — use secrets without baking into image
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm install
```

### COPY and ADD

```dockerfile
# COPY — preferred for most cases
COPY package.json package-lock.json ./
COPY src/ ./src/
COPY --chown=appuser:appgroup app/ /opt/app/

# COPY from another build stage
COPY --from=builder /app/binary /usr/local/bin/app
COPY --from=0 /app/dist ./static/

# ADD — has extra features (rarely needed)
ADD https://example.com/file.tar.gz /tmp/   # Download URL (avoid — use curl in RUN)
ADD archive.tar.gz /opt/                      # Auto-extracts archives
```

### WORKDIR, ENV, ARG

```dockerfile
# WORKDIR — set working directory (creates if not exists)
WORKDIR /app

# ENV — set environment variable (persists in running container)
ENV NODE_ENV=production
ENV APP_HOME=/opt/app \
    APP_PORT=8080

# ARG — build-time variable (not available in running container)
ARG VERSION=1.0.0
ARG BASE_IMAGE=node:20-slim
FROM ${BASE_IMAGE}
RUN echo "Building version ${VERSION}"
```

### EXPOSE, CMD, ENTRYPOINT

```dockerfile
# EXPOSE — document which ports the container listens on (does NOT publish them)
EXPOSE 8080
EXPOSE 8080/tcp 8443/tcp 9090/udp

# CMD — default command (can be overridden at runtime)
CMD ["node", "server.js"]                    # Exec form (preferred)
CMD node server.js                           # Shell form

# ENTRYPOINT — main executable (harder to override)
ENTRYPOINT ["python", "app.py"]

# ENTRYPOINT + CMD pattern (ENTRYPOINT is the command, CMD provides default arguments)
ENTRYPOINT ["java", "-jar", "app.jar"]
CMD ["--server.port=8080"]
# Can be overridden: docker run myapp --server.port=9090
```

### ENTRYPOINT vs CMD — The Definitive Comparison

| Scenario | ENTRYPOINT | CMD | `docker run myimage foo` executes |
|----------|-----------|-----|----------------------------------|
| CMD only | (none) | `["nginx"]` | `foo` (CMD replaced) |
| ENTRYPOINT only | `["nginx"]` | (none) | `nginx foo` (foo appended) |
| Both | `["nginx"]` | `["-g", "daemon off;"]` | `nginx foo` (CMD replaced with foo) |

### USER, VOLUME, HEALTHCHECK, LABEL

```dockerfile
# USER — run as non-root (security best practice)
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser:appgroup

# VOLUME — declare mount point (anonymous volume created if not mapped)
VOLUME /data
VOLUME ["/data", "/logs"]

# HEALTHCHECK — container health monitoring
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=10s \
    CMD curl -f http://localhost:8080/health || exit 1

# LABEL — metadata
LABEL maintainer="team@example.com"
LABEL version="1.0.0"
LABEL org.opencontainers.image.source="https://github.com/org/repo"
```

### STOPSIGNAL, SHELL, ONBUILD

```dockerfile
# STOPSIGNAL — signal sent on docker stop (default: SIGTERM)
STOPSIGNAL SIGQUIT

# SHELL — change default shell for RUN commands
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN curl -fsSL https://example.com/setup.sh | bash

# ONBUILD — trigger instruction when image is used as base (rare, avoid)
ONBUILD COPY . /app
ONBUILD RUN npm install
```

---

## 3.2 Multi-Stage Builds

Multi-stage builds are the **single most important optimization** for production Docker images.

```dockerfile
# Stage 1: Build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server ./cmd/server

# Stage 2: Production (minimal image)
FROM alpine:3.19
RUN apk --no-cache add ca-certificates tzdata
COPY --from=builder /app/server /usr/local/bin/server
EXPOSE 8080
USER nobody:nobody
ENTRYPOINT ["server"]
```

**Result**: Build image is ~800MB (Go toolchain + source). Production image is ~15MB (Alpine + static binary).

### Java Multi-Stage Example

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY gradlew build.gradle settings.gradle ./
COPY gradle/ gradle/
RUN ./gradlew dependencies --no-daemon
COPY src/ src/
RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
USER 1000:1000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Node.js Multi-Stage Example

```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --production

FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

---

## 3.3 Layer Caching Optimization

Docker caches each layer. If a layer hasn't changed, it reuses the cached version. **Order matters**.

```dockerfile
# BAD — COPY . invalidates cache for every code change, re-running npm install
FROM node:20-alpine
WORKDIR /app
COPY . .                         # Invalidates on ANY file change
RUN npm install                  # Runs every time
CMD ["node", "server.js"]

# GOOD — separate dependency install from code copy
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json ./    # Only invalidates when deps change
RUN npm ci                                 # Cached when deps unchanged
COPY . .                                   # Only code changes invalidate this layer
CMD ["node", "server.js"]
```

### Cache Rules

1. Each instruction is checked against the cache.
2. If the instruction and its context (files for COPY/ADD) haven't changed, use cache.
3. Once a cache miss occurs, **all subsequent layers are rebuilt** (cache is invalidated downstream).
4. Put **frequently changing instructions last** (code copy) and **rarely changing instructions first** (dependency install).

---

## 3.4 Image Optimization — Reducing Image Size

| Technique | Savings | Effort |
|-----------|---------|--------|
| Use slim/alpine base images | 50-90% | Low |
| Multi-stage builds | 80-95% | Medium |
| Minimize layers (chain RUN commands) | 5-15% | Low |
| Remove package caches (`rm -rf /var/lib/apt/lists/*`) | 10-30% | Low |
| Use `--no-install-recommends` | 10-30% | Low |
| Use `.dockerignore` | Variable | Low |
| Use `scratch` for static binaries | Maximum | Medium |
| Use `distroless` images | 70-90% | Low |

### Base Image Size Comparison

| Base Image | Size | Use Case |
|-----------|------|----------|
| `ubuntu:22.04` | ~75 MB | Full-featured, familiar |
| `debian:bookworm-slim` | ~75 MB | Debian without extras |
| `alpine:3.19` | ~7 MB | Minimal, musl libc (not glibc) |
| `gcr.io/distroless/base-debian12` | ~20 MB | Google distroless — no shell, no package manager |
| `gcr.io/distroless/static-debian12` | ~2 MB | Static binaries only |
| `scratch` | 0 MB | Empty — for fully static binaries |

### .dockerignore

```
# .dockerignore
.git
.gitignore
node_modules
npm-debug.log
Dockerfile
docker-compose.yml
.dockerignore
.env
.env.*
*.md
LICENSE
.idea
.vscode
__pycache__
*.pyc
.pytest_cache
coverage/
dist/
build/
```

---

## 3.5 Registry and Tagging Strategies

### Tagging Best Practices

```bash
# Immutable tags (recommended for production)
myregistry.com/myapp:1.2.3
myregistry.com/myapp:1.2.3-alpine
myregistry.com/myapp:sha-a1b2c3d

# Mutable tags (for convenience, never for production pinning)
myregistry.com/myapp:latest
myregistry.com/myapp:main
myregistry.com/myapp:dev

# Multi-arch tags
myregistry.com/myapp:1.2.3         # Fat manifest pointing to arch-specific images
myregistry.com/myapp:1.2.3-amd64   # Architecture-specific
myregistry.com/myapp:1.2.3-arm64
```

**Golden rule**: Never deploy `:latest` in production. Always use immutable tags (semantic version or Git SHA).

### Registry Options

| Registry | Type | Best For |
|----------|------|----------|
| **Docker Hub** | Public/private cloud | Open source, public images |
| **Amazon ECR** | AWS-managed | AWS workloads |
| **Google Artifact Registry** | GCP-managed | GCP workloads |
| **Azure Container Registry** | Azure-managed | Azure workloads |
| **GitHub Container Registry (ghcr.io)** | GitHub-managed | GitHub-integrated projects |
| **Harbor** | Self-hosted (CNCF) | Enterprise on-prem, policy enforcement |
| **JFrog Artifactory** | Self-hosted/cloud | Multi-format artifact management |
| **GitLab Container Registry** | GitLab-integrated | GitLab CI/CD projects |

---

*Next: [Part 4 — Networking Deep Dive](04-networking-deep-dive.md)*
