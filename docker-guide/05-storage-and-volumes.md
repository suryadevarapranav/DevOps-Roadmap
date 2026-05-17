# Part 5: Storage and Volumes

---

## 5.1 Storage Types Comparison

| Type | Managed By | Persists After Container Removal | Shared Between Containers | Performance | Use Case |
|------|-----------|--------------------------------|--------------------------|-------------|----------|
| **Named Volume** | Docker | Yes | Yes | Native filesystem speed | Database data, persistent state |
| **Anonymous Volume** | Docker | Only if `--rm` not used | No | Same | Temporary persistent data |
| **Bind Mount** | Host | Yes (host filesystem) | Yes | Native | Development (live code reload), host configs |
| **tmpfs Mount** | Memory | No (in-memory only) | No | Fastest (RAM) | Secrets, temporary data, caches |

```
┌─────────────────────────────────────────────────┐
│                  Container                       │
│                                                  │
│  /app           ← Image layer (read-only)        │
│  /app/data      ← Named Volume (persistent)      │
│  /app/src       ← Bind Mount (from host)          │
│  /tmp/secrets   ← tmpfs (in-memory, never on disk)│
│  /var/log       ← Container writable layer (lost) │
└─────────────────────────────────────────────────┘
```

---

## 5.2 Named Volumes

```bash
# Create a volume
docker volume create mydata

# Run with named volume
docker run -d --name db \
  -v mydata:/var/lib/postgresql/data \
  postgres:16

# Same volume, another container (shared data)
docker run -d --name db-backup \
  -v mydata:/backup-source:ro \
  busybox

# Modern --mount syntax (more explicit, recommended)
docker run -d --name db \
  --mount type=volume,source=mydata,target=/var/lib/postgresql/data \
  postgres:16

# Read-only mount
docker run -d \
  --mount type=volume,source=mydata,target=/data,readonly \
  myapp

# Volume with specific driver options
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=10.0.1.50,rw \
  --opt device=:/exports/data \
  nfs-data
```

### Volume Management

```bash
docker volume ls                              # List all volumes
docker volume inspect mydata                  # Detailed info (mountpoint, driver, etc.)
docker volume rm mydata                       # Remove a volume
docker volume prune                           # Remove all unused volumes
docker volume prune --filter "label!=keep"    # Prune with filter
```

### Where Volumes Live on Host

```bash
# Default location
/var/lib/docker/volumes/<volume_name>/_data/

# Inspect to find exact path
docker volume inspect mydata --format '{{.Mountpoint}}'
```

---

## 5.3 Bind Mounts

```bash
# Bind mount host directory into container
docker run -d \
  -v /host/path/data:/container/path/data \
  myapp

# Modern --mount syntax
docker run -d \
  --mount type=bind,source=/host/path/data,target=/container/path/data \
  myapp

# Read-only bind mount
docker run -d \
  --mount type=bind,source=/host/configs,target=/etc/myapp,readonly \
  myapp

# Development pattern: mount source code for live reloading
docker run -d \
  -v $(pwd)/src:/app/src \
  -v $(pwd)/package.json:/app/package.json \
  -v /app/node_modules \
  node:20-alpine npm run dev
# Note: /app/node_modules is an anonymous volume to prevent host overwrite
```

### Bind Mount vs Volume — When to Use Which

| Scenario | Use Volume | Use Bind Mount |
|----------|-----------|---------------|
| Database persistent storage | Yes | No |
| Configuration files from host | No | Yes |
| Development live reload | No | Yes |
| Sharing data between containers | Yes | Either |
| CI/CD build artifacts | Either | Yes |
| Production deployments | Yes | Rarely |
| Backing up data | Yes (with volume driver) | Either |

---

## 5.4 tmpfs Mounts

```bash
# tmpfs mount — data stored in memory, never written to disk
docker run -d \
  --mount type=tmpfs,target=/tmp/secrets,tmpfs-size=64m,tmpfs-mode=1777 \
  myapp

# Short syntax
docker run -d --tmpfs /tmp:rw,noexec,nosuid,size=100m myapp
```

**Use cases**: Secrets that should never touch disk, temporary caches, scratch space for processing.

---

## 5.5 Backup and Restore Patterns

```bash
# Backup a volume to a tar file
docker run --rm \
  -v mydata:/source:ro \
  -v $(pwd):/backup \
  busybox tar czf /backup/mydata-backup.tar.gz -C /source .

# Restore a volume from tar
docker run --rm \
  -v mydata:/target \
  -v $(pwd):/backup \
  busybox tar xzf /backup/mydata-backup.tar.gz -C /target

# Copy files from a volume to host
docker cp my_container:/var/lib/postgresql/data ./backup/

# Copy files from host to a volume
docker cp ./data/. my_container:/var/lib/postgresql/data/
```

---

*Next: [Part 6 — Security](06-security.md)*
