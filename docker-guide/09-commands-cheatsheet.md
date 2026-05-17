# Part 9: Docker Commands Cheatsheet

---

## Container Lifecycle

```bash
# Create and start
docker run -d --name web -p 8080:80 nginx                    # Detached
docker run -it --rm ubuntu:22.04 bash                         # Interactive, auto-remove
docker run -d --restart unless-stopped --name db postgres:16  # Auto-restart

# Start / Stop / Restart
docker start web
docker stop web                        # SIGTERM → 10s → SIGKILL
docker stop -t 30 web                  # Wait 30s before SIGKILL
docker restart web
docker kill web                        # Immediate SIGKILL
docker kill --signal SIGUSR1 web       # Custom signal

# Pause / Unpause (freezes processes via SIGSTOP)
docker pause web
docker unpause web

# Remove
docker rm web                          # Remove stopped container
docker rm -f web                       # Force remove running container
docker rm $(docker ps -aq)             # Remove all stopped containers

# Rename
docker rename old_name new_name

# Wait for container to exit
docker wait web                        # Blocks until exit, returns exit code

# View changes to container filesystem
docker diff web                        # A=added, C=changed, D=deleted
```

## Information and Inspection

```bash
# List containers
docker ps                              # Running
docker ps -a                           # All (including stopped)
docker ps -q                           # IDs only
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Inspect (full JSON metadata)
docker inspect web
docker inspect -f '{{.State.Pid}}' web                         # Specific field
docker inspect -f '{{.NetworkSettings.IPAddress}}' web          # IP address
docker inspect -f '{{json .Config.Env}}' web | jq              # Environment vars
docker inspect -f '{{.HostConfig.Memory}}' web                 # Memory limit

# Logs
docker logs web                        # All logs
docker logs -f web                     # Follow (tail -f)
docker logs --tail 100 web             # Last 100 lines
docker logs --since 2h web             # Last 2 hours
docker logs --until 2024-05-10T10:00 web
docker logs -f --since 5m web          # Follow last 5 minutes

# Resource usage
docker stats                           # Live stats for all containers
docker stats web db redis              # Specific containers
docker stats --no-stream               # Snapshot (not live)

# Processes inside container
docker top web                         # ps-style process list

# Port mappings
docker port web                        # All port mappings
docker port web 80                     # Specific container port
```

## Executing Commands

```bash
# Interactive shell
docker exec -it web bash
docker exec -it web sh                 # For alpine/minimal images

# Run a command
docker exec web cat /etc/hosts
docker exec -e MY_VAR=hello web env    # With environment variable
docker exec -u root web apt-get update # As specific user
docker exec -w /tmp web ls             # With working directory

# Copy files
docker cp web:/var/log/nginx/access.log ./access.log  # Container → Host
docker cp ./config.json web:/app/config.json           # Host → Container
docker cp web:/app/data/. ./backup/                    # Copy directory contents
```

## Images

```bash
# Pull
docker pull nginx                      # Latest
docker pull nginx:1.25-alpine          # Specific tag
docker pull --platform linux/arm64 nginx  # Specific platform

# List
docker images                          # All local images
docker images --filter "dangling=true" # Untagged images
docker images --format "{{.Repository}}:{{.Tag}}\t{{.Size}}"

# Build
docker build -t myapp:1.0.0 .                           # Basic build
docker build -t myapp:1.0.0 -f Dockerfile.prod .        # Specific Dockerfile
docker build --build-arg VERSION=1.0.0 -t myapp .       # Build argument
docker build --no-cache -t myapp .                       # No cache
docker build --target builder -t myapp-builder .         # Specific stage
docker build --secret id=mysecret,src=secret.txt -t myapp .  # Build secret

# BuildKit (recommended)
DOCKER_BUILDKIT=1 docker build -t myapp .

# Buildx (multi-platform)
docker buildx build --platform linux/amd64,linux/arm64 -t myapp --push .

# Tag
docker tag myapp:latest myregistry.com/myapp:1.0.0
docker tag myapp:latest myregistry.com/myapp:latest

# Push
docker push myregistry.com/myapp:1.0.0
docker push myregistry.com/myapp:latest

# Remove
docker rmi myapp:1.0.0                # Remove specific image
docker rmi $(docker images -q -f "dangling=true")  # Remove dangling
docker image prune -a                  # Remove all unused images

# Save / Load (offline transfer)
docker save myapp:1.0.0 | gzip > myapp.tar.gz     # Export to file
docker load < myapp.tar.gz                          # Import from file

# History (see layers)
docker history myapp:1.0.0
docker history --no-trunc myapp:1.0.0  # Full commands
```

## Volumes

```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
docker volume prune                    # Remove all unused
```

## Networks

```bash
docker network create mynet
docker network create --subnet 172.20.0.0/16 mynet
docker network ls
docker network inspect mynet
docker network connect mynet web       # Attach running container
docker network disconnect mynet web    # Detach running container
docker network rm mynet
docker network prune
```

## System

```bash
docker system df                       # Disk usage summary
docker system df -v                    # Detailed breakdown
docker system prune                    # Clean unused data
docker system prune -a --volumes       # Aggressive cleanup
docker system info                     # Docker daemon info
docker system events                   # Real-time event stream
docker version                         # Client + server versions
```

## Registry / Login

```bash
docker login                                          # Docker Hub
docker login myregistry.com                           # Private registry
docker login ghcr.io -u USERNAME --password-stdin     # GitHub CR
docker logout
docker search nginx                                    # Search Docker Hub
```

---

## Troubleshooting Runbook

```bash
# Container won't start
docker logs my_container                    # Check logs
docker inspect my_container | jq '.[0].State'  # Check state/exit code

# Container exits immediately
docker run -it myimage sh                   # Interactive debug
docker inspect --format='{{.Config.Cmd}}' myimage  # Check CMD
docker inspect --format='{{.Config.Entrypoint}}' myimage  # Check ENTRYPOINT

# High memory usage
docker stats --no-stream
docker inspect -f '{{.HostConfig.Memory}}' my_container  # Check limit

# Networking issues
docker exec my_container ping other_container
docker exec my_container nslookup other_container
docker network inspect bridge
docker exec my_container cat /etc/resolv.conf

# Disk space issues
docker system df
docker system prune -a
du -sh /var/lib/docker/

# Permission denied
docker exec my_container id               # Check running user
docker exec my_container ls -la /app      # Check file permissions
```

---

*End of Docker Knowledge Base. Return to [Index](00-index.md).*
