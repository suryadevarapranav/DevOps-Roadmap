# Part 4: Networking Deep Dive

---

## 4.1 Network Drivers

| Driver | Scope | Use Case | Container-to-Container | External Access |
|--------|-------|----------|----------------------|-----------------|
| **bridge** | Single host | Default; isolated containers on same host | Via bridge network | Port mapping (`-p`) |
| **host** | Single host | No network isolation; use host's network stack | N/A (same as host) | Direct (no mapping needed) |
| **overlay** | Multi-host (Swarm) | Cross-host communication | Via VXLAN tunnel | Ingress routing |
| **macvlan** | Single host | Container gets a real MAC address on physical network | Via physical network | Direct (like a real machine) |
| **ipvlan** | Single host | Like macvlan but shares parent MAC | Via physical network | Direct |
| **none** | Single host | No networking at all | None | None |

---

## 4.2 Bridge Networking (Default)

```
┌──────────────────── Host ─────────────────────┐
│                                                │
│  ┌─────────────────────────────────────────┐   │
│  │         docker0 (bridge)                │   │
│  │         172.17.0.1/16                   │   │
│  │                                         │   │
│  │  ┌───────┐  ┌───────┐  ┌───────┐      │   │
│  │  │veth   │  │veth   │  │veth   │      │   │
│  │  │pair   │  │pair   │  │pair   │      │   │
│  │  └───┬───┘  └───┬───┘  └───┬───┘      │   │
│  └──────┼──────────┼──────────┼───────────┘   │
│         │          │          │                │
│    ┌────┴────┐ ┌───┴────┐ ┌──┴─────┐         │
│    │Container│ │Container│ │Container│         │
│    │   A     │ │   B    │ │   C    │         │
│    │172.17.  │ │172.17. │ │172.17. │         │
│    │0.2      │ │0.3     │ │0.4     │         │
│    └─────────┘ └────────┘ └────────┘         │
│                                                │
│  ┌────────────────────────────────────────┐   │
│  │  eth0 (host NIC) — e.g., 10.0.1.5     │   │
│  │  iptables NAT: 10.0.1.5:8080 → 172.17.│   │
│  │  0.2:80                                │   │
│  └────────────────────────────────────────┘   │
└────────────────────────────────────────────────┘
```

### Default Bridge vs User-Defined Bridge

| Feature | Default bridge (`docker0`) | User-defined bridge |
|---------|---------------------------|-------------------|
| DNS resolution | No (use `--link`, deprecated) | Yes (container name → IP) |
| Isolation | All containers on same bridge | Only containers on same network |
| Hot connect/disconnect | No (must recreate container) | Yes (`docker network connect/disconnect`) |
| Configuration | Limited | Customizable (subnet, gateway, etc.) |

```bash
# Create user-defined bridge
docker network create --driver bridge \
  --subnet 172.20.0.0/16 \
  --gateway 172.20.0.1 \
  --opt com.docker.network.bridge.name=br-myapp \
  myapp-network

# Run containers on the network
docker run -d --name web --network myapp-network nginx
docker run -d --name api --network myapp-network myapi:latest

# 'api' can reach 'web' by name: curl http://web:80
```

---

## 4.3 Host Networking

```bash
# Container shares host's network namespace — no isolation
docker run -d --network host nginx
# nginx listens on host's port 80 directly — no -p needed
```

**When to use**: Maximum network performance (no NAT overhead), or when the container needs to access host network services directly. Common for monitoring agents, network tools.

**Caveat**: Port conflicts with host services; no network isolation.

---

## 4.4 Overlay Networking (Multi-Host)

Used by Docker Swarm for cross-host container communication via VXLAN tunnels.

```bash
# Create overlay network (requires Swarm mode)
docker network create --driver overlay --attachable my-overlay

# VXLAN encapsulates L2 frames in UDP packets
# Default VXLAN port: 4789/udp
```

---

## 4.5 Macvlan Networking

Gives each container its own MAC address and IP on the physical network.

```bash
docker network create -d macvlan \
  --subnet=10.0.1.0/24 \
  --gateway=10.0.1.1 \
  -o parent=eth0 \
  macvlan-net

docker run -d --network macvlan-net --ip 10.0.1.100 --name db postgres
# Container appears as a real machine on the LAN at 10.0.1.100
```

---

## 4.6 Port Mapping

```bash
# Map host port 8080 to container port 80
docker run -d -p 8080:80 nginx

# Map all interfaces
docker run -d -p 0.0.0.0:8080:80 nginx

# Map to specific interface
docker run -d -p 127.0.0.1:8080:80 nginx

# Map to random host port
docker run -d -p 80 nginx
docker port <container>   # Shows the assigned port

# Map UDP port
docker run -d -p 5514:514/udp syslog-receiver

# Map multiple ports
docker run -d -p 80:80 -p 443:443 nginx

# Map a range
docker run -d -p 8000-8010:8000-8010 myapp
```

### How Port Mapping Works (iptables)

```bash
# Docker creates iptables rules:
iptables -t nat -L DOCKER -n
# Chain DOCKER (1 references)
# target     prot opt source    destination
# DNAT       tcp  --  0.0.0.0/0 0.0.0.0/0  tcp dpt:8080 to:172.17.0.2:80
```

---

## 4.7 DNS and Service Discovery

### User-Defined Bridge Networks

Docker runs an embedded DNS server at `127.0.0.11` for user-defined networks:

```bash
# Container A on 'mynet' can reach Container B by name
docker network create mynet
docker run -d --name redis --network mynet redis:7
docker run -it --network mynet alpine sh
# Inside alpine: ping redis → resolves to redis container's IP
# Inside alpine: nslookup redis → 172.20.0.2
```

### DNS Configuration

```bash
# Custom DNS servers
docker run --dns 8.8.8.8 --dns 8.8.4.4 myapp

# Custom DNS search domain
docker run --dns-search example.com myapp

# Custom hostname
docker run --hostname myapp.local myapp

# Extra hosts (/etc/hosts entries)
docker run --add-host db.local:10.0.1.50 myapp
```

---

## 4.8 Network Troubleshooting

```bash
# Inspect network
docker network inspect bridge
docker network inspect myapp-network

# See container's IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' my_container

# See all networks a container is connected to
docker inspect -f '{{json .NetworkSettings.Networks}}' my_container | jq

# Test connectivity from inside a container
docker exec -it my_container ping other_container
docker exec -it my_container curl http://other_container:8080/health

# Run a debug container on the same network
docker run -it --rm --network myapp-network nicolaka/netshoot
# netshoot has: tcpdump, nmap, dig, curl, iperf, etc.

# Check iptables rules created by Docker
iptables -t nat -L -n | grep DOCKER
iptables -L DOCKER-USER -n

# Check listening ports in container
docker exec my_container ss -tlnp
docker exec my_container netstat -tlnp
```

---

*Next: [Part 5 — Storage and Volumes](05-storage-and-volumes.md)*
