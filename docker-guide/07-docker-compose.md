# Part 7: Docker Compose

---

## 7.1 Overview

Docker Compose defines and runs multi-container applications using a YAML file. Compose V2 is a Docker CLI plugin (`docker compose`) replacing the legacy V1 Python tool (`docker-compose`).

---

## 7.2 Complete Compose File Reference

```yaml
# docker-compose.yml
name: myapp  # Project name (optional, defaults to directory name)

services:
  # ─── Web Application ───
  web:
    build:
      context: ./web
      dockerfile: Dockerfile
      args:
        NODE_ENV: production
        VERSION: "1.2.3"
      target: production          # Multi-stage build target
      cache_from:
        - myregistry.com/web:latest
    image: myregistry.com/web:1.2.3   # Tag the built image
    container_name: myapp-web          # Explicit container name
    hostname: web
    restart: unless-stopped            # always | on-failure | unless-stopped | no
    ports:
      - "8080:3000"                    # host:container
      - "127.0.0.1:9229:9229"         # Bind to localhost only (debug)
    expose:
      - "3000"                         # Expose to other services (no host mapping)
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://db:5432/myapp
      - REDIS_URL=redis://redis:6379
    env_file:
      - .env
      - .env.production
    volumes:
      - ./web/src:/app/src:ro          # Bind mount (read-only)
      - web-node-modules:/app/node_modules  # Named volume
      - type: tmpfs                    # tmpfs for secrets
        target: /tmp/secrets
        tmpfs:
          size: 64m
    depends_on:
      db:
        condition: service_healthy     # Wait for DB health check
      redis:
        condition: service_started
    networks:
      - frontend
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s
    deploy:
      resources:
        limits:
          cpus: "2.0"
          memory: 1G
        reservations:
          cpus: "0.5"
          memory: 256M
      replicas: 2
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
    labels:
      com.example.description: "Web frontend"
      com.example.team: "platform"

  # ─── PostgreSQL Database ───
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: myapp
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - db-data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    ports:
      - "5432:5432"
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myapp -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5
    secrets:
      - db_password
    shm_size: 256m

  # ─── Redis Cache ───
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --appendonly yes --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

  # ─── Nginx Reverse Proxy ───
  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      web:
        condition: service_healthy
    networks:
      - frontend

# ─── Networks ───
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # No external access — only inter-service

# ─── Volumes ───
volumes:
  db-data:
    driver: local
  redis-data:
    driver: local
  web-node-modules:

# ─── Secrets ───
secrets:
  db_password:
    file: ./secrets/db_password.txt
```

---

## 7.3 Compose Commands

```bash
# Start services (build if needed)
docker compose up -d

# Start with build
docker compose up -d --build

# Stop and remove containers, networks
docker compose down

# Stop and remove including volumes (DATA LOSS)
docker compose down -v

# View logs
docker compose logs -f
docker compose logs -f web db

# Scale a service
docker compose up -d --scale web=3

# Execute command in running service
docker compose exec web sh
docker compose exec db psql -U myapp

# Run one-off command
docker compose run --rm web npm test

# View status
docker compose ps
docker compose top

# Validate and view resolved config
docker compose config

# Pull latest images
docker compose pull

# Restart a single service
docker compose restart web

# View resource usage
docker compose stats
```

---

## 7.4 Overrides and Profiles

### Override Files

```bash
# Docker Compose automatically merges:
# 1. docker-compose.yml (base)
# 2. docker-compose.override.yml (local overrides, auto-loaded)

# Explicit override files
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

```yaml
# docker-compose.override.yml (development)
services:
  web:
    build:
      target: development
    volumes:
      - ./src:/app/src          # Live reload
    environment:
      - DEBUG=true
    ports:
      - "9229:9229"            # Debugger port
```

### Profiles

```yaml
services:
  web:
    image: myapp:latest
    # No profile — always starts

  debug-tools:
    image: nicolaka/netshoot
    profiles: ["debug"]         # Only starts when debug profile is active

  monitoring:
    image: prometheus:latest
    profiles: ["monitoring"]

  seed-db:
    image: myapp:latest
    command: npm run seed
    profiles: ["setup"]
```

```bash
docker compose --profile debug up -d          # Start default + debug
docker compose --profile monitoring up -d     # Start default + monitoring
docker compose --profile debug --profile monitoring up -d  # Both
```

---

## 7.5 Production Compose Patterns

### Environment Variable Precedence (Highest to Lowest)

1. `docker compose run -e VAR=value`
2. Shell environment (`export VAR=value`)
3. `.env` file (in project directory)
4. `env_file` in compose YAML
5. Dockerfile `ENV`

### Healthcheck-Based Dependency Ordering

```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy    # Wait for DB to be ready
      redis:
        condition: service_healthy
      migrations:
        condition: service_completed_successfully  # Wait for one-off task

  migrations:
    image: myapp:latest
    command: npm run migrate
    depends_on:
      db:
        condition: service_healthy
```

---

*Next: [Part 8 — Enterprise Patterns](08-enterprise-patterns.md)*
