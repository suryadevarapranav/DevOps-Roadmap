# Part 8: Enterprise Patterns

---

## 8.1 CI/CD Integration

### GitHub Actions

```yaml
name: Build and Push
on:
  push:
    branches: [main]
    tags: ['v*']

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          platforms: linux/amd64,linux/arm64
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

## 8.2 Multi-Architecture Builds

```bash
# Create a multi-arch builder
docker buildx create --name multiarch --driver docker-container --use

# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64,linux/arm/v7 \
  --tag myregistry.com/myapp:1.0.0 \
  --push .

# Inspect manifest
docker manifest inspect myregistry.com/myapp:1.0.0
```

---

## 8.3 Logging

### Log Drivers

| Driver | Description |
|--------|-------------|
| `json-file` | Default. JSON logs on host filesystem |
| `local` | Optimized local logging with compression |
| `syslog` | Send to syslog daemon |
| `journald` | Send to systemd journal |
| `fluentd` | Send to Fluentd |
| `splunk` | Send to Splunk HEC |
| `awslogs` | Send to AWS CloudWatch |
| `gcplogs` | Send to Google Cloud Logging |
| `gelf` | Send to Graylog (GELF format) |

```bash
# Configure log driver per container
docker run -d \
  --log-driver=json-file \
  --log-opt max-size=10m \
  --log-opt max-file=5 \
  myapp

# Fluentd logging
docker run -d \
  --log-driver=fluentd \
  --log-opt fluentd-address=fluentd.example.com:24224 \
  --log-opt tag="docker.{{.Name}}" \
  myapp

# Splunk logging
docker run -d \
  --log-driver=splunk \
  --log-opt splunk-token=<HEC_TOKEN> \
  --log-opt splunk-url=https://splunk-hec:8088 \
  --log-opt splunk-sourcetype=docker \
  myapp
```

### Default Daemon-Level Logging

```json
// /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

---

## 8.4 Resource Governance

### daemon.json — Global Docker Configuration

```json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "default-ulimits": {
    "nofile": { "Name": "nofile", "Hard": 65536, "Soft": 65536 }
  },
  "default-address-pools": [
    { "base": "172.20.0.0/16", "size": 24 }
  ],
  "insecure-registries": [],
  "registry-mirrors": ["https://mirror.gcr.io"],
  "live-restore": true,
  "userland-proxy": false,
  "experimental": false,
  "features": { "buildkit": true }
}
```

---

## 8.5 Disk Cleanup

```bash
# Remove everything unused (containers, images, networks, build cache)
docker system prune -a --volumes

# Targeted cleanup
docker container prune     # Remove stopped containers
docker image prune -a      # Remove unused images
docker volume prune        # Remove unused volumes
docker network prune       # Remove unused networks
docker builder prune       # Remove build cache

# View disk usage
docker system df
docker system df -v        # Verbose — per image/container/volume
```

---

## 8.6 Monitoring

```bash
# Real-time resource usage
docker stats
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}"

# Events stream
docker events
docker events --filter type=container --filter event=start

# Prometheus metrics (enable in daemon.json)
# { "metrics-addr": "0.0.0.0:9323", "experimental": true }
# Scrape http://docker-host:9323/metrics
```

---

*Next: [Part 9 — Commands Cheatsheet](09-commands-cheatsheet.md)*
