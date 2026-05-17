# Part 2: Architecture and Internals

---

## 2.1 Docker Engine Architecture

```
┌──────────────────────────────────────────────────────┐
│                    Docker CLI                         │
│              (docker build, run, pull, ...)           │
└──────────────────────┬───────────────────────────────┘
                       │ REST API (Unix socket or TCP)
                       │ /var/run/docker.sock
┌──────────────────────┴───────────────────────────────┐
│                    dockerd (Docker Daemon)             │
│  ┌─────────────────────────────────────────────────┐  │
│  │  Image Management  │  Network Management        │  │
│  │  Volume Management │  Build (BuildKit)          │  │
│  │  API Server        │  Swarm (if enabled)        │  │
│  └─────────────────────────────────────────────────┘  │
│                       │                               │
│              gRPC API │                               │
│                       ▼                               │
│  ┌─────────────────────────────────────────────────┐  │
│  │              containerd                          │  │
│  │  (Container lifecycle management, CNCF project)  │  │
│  │  - Image pull/push (distribution)                │  │
│  │  - Snapshot management (layers)                  │  │
│  │  - Container creation/start/stop                 │  │
│  │  - Task execution                                │  │
│  └──────────────────────┬──────────────────────────┘  │
│                         │ OCI Runtime Spec             │
│                         ▼                              │
│  ┌─────────────────────────────────────────────────┐  │
│  │              runc (OCI Runtime)                   │  │
│  │  - Creates namespaces                            │  │
│  │  - Sets up cgroups                               │  │
│  │  - Mounts filesystems                            │  │
│  │  - Execs the container process                   │  │
│  │  - Exits after container starts (not a daemon)   │  │
│  └─────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | PID | Responsibilities |
|-----------|-----|-----------------|
| `docker` (CLI) | Transient | Parses commands, calls dockerd REST API |
| `dockerd` | Long-running daemon | Image management, networking, volumes, API, build orchestration |
| `containerd` | Long-running daemon | Container lifecycle, image distribution, snapshots |
| `containerd-shim` | Per-container | Keeps container alive if containerd restarts; reports exit status |
| `runc` | Transient (exits after container starts) | Creates the container (namespaces, cgroups, mounts), execs entrypoint |

### Process Tree for a Running Container

```
systemd (PID 1)
├── dockerd
│   └── containerd
│       └── containerd-shim-runc-v2 (per container)
│           └── <your-container-process> (PID 1 inside container)
│               └── child processes...
```

---

## 2.2 Linux Namespaces — The Isolation Layer

Namespaces are the Linux kernel feature that provides isolation for containers. Each container gets its own isolated view of system resources.

| Namespace | Flag | What It Isolates | Effect |
|-----------|------|-----------------|--------|
| **PID** | `CLONE_NEWPID` | Process IDs | Container sees its own PID 1; can't see host processes |
| **NET** | `CLONE_NEWNET` | Network stack | Container gets its own interfaces, IP addresses, routing tables, iptables |
| **MNT** | `CLONE_NEWNS` | Mount points | Container has its own filesystem view; mounts don't affect host |
| **UTS** | `CLONE_NEWUTS` | Hostname, domain | Container can have its own hostname |
| **IPC** | `CLONE_NEWIPC` | Inter-process communication | Separate shared memory, semaphores, message queues |
| **USER** | `CLONE_NEWUSER` | User/group IDs | UID 0 inside container can map to unprivileged UID on host (rootless) |
| **CGROUP** | `CLONE_NEWCGROUP` | Cgroup hierarchy view | Container sees only its own cgroup tree |
| **TIME** | `CLONE_NEWTIME` (Linux 5.6+) | System clocks | Container can have different CLOCK_MONOTONIC/BOOTTIME |

### Viewing Namespaces

```bash
# See namespaces for a running container
docker inspect --format '{{.State.Pid}}' my_container
# Returns PID, e.g., 12345

ls -la /proc/12345/ns/
# lrwxrwxrwx 1 root root 0 ... cgroup -> cgroup:[4026532483]
# lrwxrwxrwx 1 root root 0 ... ipc -> ipc:[4026532481]
# lrwxrwxrwx 1 root root 0 ... mnt -> mnt:[4026532479]
# lrwxrwxrwx 1 root root 0 ... net -> net:[4026532484]
# lrwxrwxrwx 1 root root 0 ... pid -> pid:[4026532482]
# lrwxrwxrwx 1 root root 0 ... user -> user:[4026531837]
# lrwxrwxrwx 1 root root 0 ... uts -> uts:[4026532480]

# Enter a container's namespaces
nsenter --target 12345 --mount --uts --ipc --net --pid -- /bin/bash
```

---

## 2.3 cgroups — The Resource Limit Layer

Control Groups (cgroups) limit and account for resource usage per container.

### cgroups v1 vs v2

| Feature | cgroups v1 | cgroups v2 |
|---------|-----------|-----------|
| **Hierarchy** | Multiple independent hierarchies | Single unified hierarchy |
| **Controllers** | Each controller has its own tree | All controllers in one tree |
| **Thread support** | Limited | Full thread-level control |
| **Pressure Stall Information (PSI)** | No | Yes |
| **Adoption** | Legacy, still default on older distros | Default on Ubuntu 22+, Fedora 31+, RHEL 9+ |

### Resource Controllers

| Controller | What It Controls | Docker Flag |
|-----------|-----------------|-------------|
| **cpu** | CPU time allocation | `--cpus`, `--cpu-shares`, `--cpu-period`, `--cpu-quota` |
| **cpuset** | CPU core pinning | `--cpuset-cpus`, `--cpuset-mems` |
| **memory** | Memory limits, swap | `--memory`, `--memory-swap`, `--memory-reservation` |
| **blkio** / **io** | Block I/O bandwidth | `--blkio-weight`, `--device-read-bps`, `--device-write-bps` |
| **pids** | Maximum number of processes | `--pids-limit` |
| **devices** | Device access control | `--device`, `--device-cgroup-rule` |

### Resource Limit Examples

```bash
# Limit to 2 CPUs and 1GB memory
docker run --cpus=2 --memory=1g --memory-swap=2g nginx

# CPU shares (relative weight, default 1024)
docker run --cpu-shares=512 nginx    # Half the default weight

# Pin to specific cores
docker run --cpuset-cpus="0,1" nginx  # Only cores 0 and 1

# Memory reservation (soft limit) vs limit (hard limit)
docker run --memory=1g --memory-reservation=512m nginx

# Limit PID count (prevent fork bombs)
docker run --pids-limit=100 nginx

# Block I/O limits
docker run --device-read-bps /dev/sda:10mb --device-write-bps /dev/sda:10mb nginx
```

### Viewing cgroup Usage

```bash
# cgroups v2 path
cat /sys/fs/cgroup/system.slice/docker-<container_id>.scope/memory.current
cat /sys/fs/cgroup/system.slice/docker-<container_id>.scope/cpu.stat

# Via Docker
docker stats my_container
# CONTAINER    CPU %    MEM USAGE/LIMIT    NET I/O      BLOCK I/O
# abc123       2.5%     256MiB / 1GiB      1.2MB/500KB  10MB/5MB
```

---

## 2.4 Union Filesystems and Image Layers

### How Images Are Built from Layers

A Docker image is a **stack of read-only filesystem layers**. Each Dockerfile instruction creates a new layer.

```
Dockerfile:                    Layers (bottom to top):
FROM ubuntu:22.04         →   Layer 1: Ubuntu base filesystem (~75MB)
RUN apt-get update &&     →   Layer 2: Updated apt cache + nginx (~30MB)
    apt-get install nginx
COPY app/ /var/www/       →   Layer 3: Application files (~5MB)
CMD ["nginx", "-g",      →   (metadata only, no filesystem change)
     "daemon off;"]
```

```
┌─────────────────────────────┐
│  Container Layer (R/W)       │ ← Thin writable layer per container
├─────────────────────────────┤
│  Layer 3: COPY app/         │ ← Read-only
├─────────────────────────────┤
│  Layer 2: RUN apt-get ...   │ ← Read-only
├─────────────────────────────┤
│  Layer 1: Ubuntu 22.04 base │ ← Read-only
└─────────────────────────────┘
```

### Copy-on-Write (CoW)

When a container modifies a file that exists in a lower (read-only) layer:

1. The file is **copied up** to the container's writable layer.
2. The modification is applied to the copy.
3. The original in the lower layer is unchanged.
4. Other containers sharing the same image layers are unaffected.

### Storage Drivers

| Driver | Mechanism | Default On | Performance | Notes |
|--------|-----------|-----------|-------------|-------|
| **overlay2** | OverlayFS (union mount) | Most modern Linux | Excellent | Recommended for all use cases |
| **fuse-overlayfs** | FUSE-based OverlayFS | Rootless mode | Good | Required for rootless on older kernels |
| **btrfs** | Btrfs subvolumes/snapshots | Btrfs filesystems | Good | Native snapshots, built-in compression |
| **zfs** | ZFS clones/snapshots | ZFS filesystems | Excellent | Advanced features, higher memory usage |
| **devicemapper** | Thin provisioning | Older RHEL/CentOS | Fair (loop), Good (direct-lvm) | Deprecated; migrate to overlay2 |
| **vfs** | Full copy per layer | Fallback only | Poor | No CoW; for testing only |

### overlay2 Internals

```
Union Mount View (what the container sees):
/merged/
├── bin/
├── etc/
├── usr/
├── var/
└── app/

Actual Filesystem:
/var/lib/docker/overlay2/
├── <layer1-id>/       (lowerdir)
│   └── diff/
│       ├── bin/
│       ├── etc/
│       └── usr/
├── <layer2-id>/       (lowerdir)
│   └── diff/
│       └── var/
├── <layer3-id>/       (lowerdir)
│   └── diff/
│       └── app/
└── <container-id>/    (upperdir + merged)
    ├── diff/          (writable layer — CoW copies go here)
    ├── merged/        (union view — what the container sees)
    ├── work/          (OverlayFS internal working directory)
    └── lower          (file listing lower layers)
```

---

## 2.5 Image Manifest and Distribution

### Image Structure (OCI)

```
Image Index (fat manifest — multi-arch)
├── Manifest (linux/amd64)
│   ├── Config (JSON: env, cmd, entrypoint, layers)
│   └── Layers[]
│       ├── Layer 1 (tar.gz — base OS)
│       ├── Layer 2 (tar.gz — app deps)
│       └── Layer 3 (tar.gz — app code)
├── Manifest (linux/arm64)
│   ├── Config
│   └── Layers[]
└── Manifest (linux/arm/v7)
    ├── Config
    └── Layers[]
```

### Content-Addressable Storage

Every layer, config, and manifest is identified by its **SHA256 digest**:

```bash
# Image ID is the digest of the config JSON
docker inspect nginx:latest --format '{{.Id}}'
# sha256:a8c20f7a8b...

# Layer digests
docker inspect nginx:latest --format '{{json .RootFS.Layers}}'
# ["sha256:abc...","sha256:def...","sha256:ghi..."]
```

This means:
- **Identical layers are stored once** (content-addressable deduplication).
- **Images sharing base layers share storage** (e.g., 100 images based on `ubuntu:22.04` store the base layer only once).
- **Pull optimization**: Docker only downloads layers it doesn't already have.

---

## 2.6 Container Lifecycle

```
Created → Running → Paused → Running → Stopped → Removed
  │          │         │                    │          │
  │          │         │                    │          └── docker rm
  │          │         └── docker unpause   │
  │          │                              └── docker stop (SIGTERM → SIGKILL)
  │          └── docker pause (SIGSTOP)
  └── docker create (or docker run)
```

### What Happens on `docker run`

1. **Image pull**: If not local, pull from registry.
2. **Create container**: containerd creates a new container with snapshot (CoW layer).
3. **Configure namespaces**: PID, NET, MNT, UTS, IPC, USER.
4. **Configure cgroups**: Apply CPU, memory, I/O limits.
5. **Set up networking**: Create veth pair, attach to bridge, assign IP, configure iptables.
6. **Mount volumes**: Bind mounts, named volumes, tmpfs.
7. **Start container**: runc creates the sandboxed environment and execs the entrypoint.
8. **containerd-shim**: Remains as the parent of the container process; reports exit status.

### Signals and Graceful Shutdown

```bash
# docker stop sends SIGTERM, waits 10s (default), then SIGKILL
docker stop --time 30 my_container   # Wait 30 seconds for graceful shutdown

# docker kill sends SIGKILL immediately (or specified signal)
docker kill my_container
docker kill --signal SIGUSR1 my_container
```

**Best practice**: Your application should handle SIGTERM for graceful shutdown (close connections, flush buffers, deregister from service discovery).

---

*Next: [Part 3 — Images and Dockerfile](03-images-and-dockerfile.md)*
