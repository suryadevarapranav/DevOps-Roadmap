# Web Requests, Networking & Infrastructure — SME Reference

---

## Table of Contents

1. [OSI Model — The Foundation](#part-1-osi-model)
2. [Layer 4 vs Layer 7 — The Critical Distinction](#part-2-layer-4-vs-layer-7)
3. [Protocols — HTTP, HTTPS, gRPC, WebSocket, SSE](#part-3-protocols)
4. [The Complete Web Request — End to End](#part-4-complete-web-request)
5. [DMZ — Network Architecture](#part-5-dmz-architecture)
6. [Firewalls — Types & Operations](#part-6-firewalls)
7. [Web Application Firewalls (WAF)](#part-7-waf)
8. [Load Balancers — Deep Dive](#part-8-load-balancers)
9. [F5 BIG-IP — Complete Guide](#part-9-f5-big-ip)
10. [API Gateways — Apigee & Others](#part-10-api-gateways)
11. [Service Mesh & Zero Trust](#part-11-service-mesh)
12. [DNS & CDN](#part-12-dns--cdn)
13. [Architecture Patterns](#part-13-architecture-patterns)
14. [How Certificates Fit In Each Component](#part-14-certificates-in-context)
15. [Fiserv-Specific Architecture](#part-15-fiserv-architecture)
16. [Troubleshooting Web Requests](#part-16-troubleshooting)
17. [Complete Product & Technology Map](#part-17-technology-map)

---

## Part 1: OSI Model

### The 7 Layers

| Layer | Name | What Lives Here | Devices/Tools |
|-------|------|----------------|---------------|
| 7 | Application | HTTP, HTTPS, gRPC, SOAP, DNS, FTP | WAFs, API gateways, Apigee |
| 6 | Presentation | TLS/SSL encryption, data serialization (JSON, XML, Protobuf) | **Certificates live here** |
| 5 | Session | Connection management, TLS session resumption | Session tickets, keep-alive |
| 4 | Transport | TCP, UDP, port numbers, reliability | L4 load balancers, NLB |
| 3 | Network | IP addresses, routing, packets | Routers, L3 firewalls |
| 2 | Data Link | MAC addresses, Ethernet, VLANs | Switches |
| 1 | Physical | Cables, fiber, radio, electrical signals | NICs, cables, WiFi |

### How a Request Traverses All Layers

```
User types: https://api.fiserv.com/payments/v1/charge

SENDING (top to bottom):
────────────────────────
Layer 7: HTTP request formed (POST /payments/v1/charge, headers, body)
Layer 6: TLS encrypts entire HTTP request → ciphertext
Layer 5: TLS session assigned (session ID/ticket)
Layer 4: TCP segment (src port 52847, dst port 443, seq numbers)
Layer 3: IP packet (src IP 10.5.20.100, dst IP 198.51.100.50)
Layer 2: Ethernet frame (src MAC, dst MAC, VLAN tag)
Layer 1: Electrical signals on wire / light on fiber / radio waves

RECEIVING (bottom to top):
────────────────────────
Each layer strips its header and passes up.
At server: Physical → Data Link → Network → Transport → Session →
           Presentation (TLS decrypts) → Application (HTTP visible)
```

---

## Part 2: Layer 4 vs Layer 7

### Layer 4 (Transport)

**What it can see:**
- Source IP, Destination IP
- Source Port, Destination Port
- Protocol (TCP/UDP)

**What it CANNOT see:**
- HTTP method, URL path, headers, body, cookies
- Everything is encrypted — L4 just sees opaque bytes

**What it can do:**
- Route by IP:port
- Basic load balancing (round-robin, least connections)
- Rate limit by source IP
- Block/allow by IP or port

**Certificate implication:** L4 devices do NOT terminate TLS. Cert stays on backend server.

**Examples:** AWS NLB, F5 in L4 mode, HAProxy TCP mode.

---

### Layer 7 (Application)

**What it can see (after decrypting TLS):**
- Everything L4 sees PLUS:
- HTTP method, URL path, headers, cookies, body
- User-Agent, Authorization header, Content-Type
- Client certificate (if mTLS)

**What it can do:**
- Content-based routing (/v1 → old, /v2 → new)
- Modify requests/responses
- WAF inspection (detect SQL injection, XSS)
- Cookie-based sticky sessions
- API management (rate limit per user, not just IP)
- Caching, compression, authentication

**Certificate implication:** L7 MUST terminate TLS (decrypt traffic). **Certificate lives on the L7 device.**

**Examples:** AWS ALB, F5 in L7 mode, Nginx, Apigee, Envoy.

---

### Decision Matrix

| Criteria | Layer 4 | Layer 7 |
|----------|---------|---------|
| Performance | Fastest (just routes) | Processing overhead |
| Intelligence | IP/port only | Full content visibility |
| Security inspection | Can't see payload | Full WAF capability |
| Where cert lives | Backend server | On the LB/gateway |
| TLS termination | No (passthrough) | Yes |
| Can modify requests | No | Yes |
| Content routing | No | Yes |
| Use when | Pure TCP, extreme perf, end-to-end encryption | HTTP services, need inspection/routing |

---

## Part 3: Protocols

### HTTP (HyperText Transfer Protocol)

**Port:** 80 | **Layer:** 7 | **Cert needed:** No | **Security:** NONE

```
REQUEST:
POST /api/v1/payments HTTP/1.1
Host: api.fiserv.com
Content-Type: application/json
Authorization: Bearer eyJhbG...

{"amount": 50.00, "card": "4111..."}

RESPONSE:
HTTP/1.1 200 OK
Content-Type: application/json

{"status": "approved", "auth_code": "A12345"}
```

**Versions:**
| Version | Key Feature | Status |
|---------|------------|--------|
| HTTP/1.0 | One request per connection | Obsolete |
| HTTP/1.1 | Persistent connections, pipelining | Still common |
| HTTP/2 | Multiplexing, binary framing, header compression | Widely adopted |
| HTTP/3 | QUIC (UDP-based), faster | Emerging |

**Never acceptable at Fiserv without TLS** — all content visible to any network device.

---

### HTTPS (HTTP + TLS)

**Port:** 443 | **Layer:** 7 wrapped in 6 | **Cert needed:** YES | **Security:** Full

Everything HTTP provides, encrypted via TLS. The certificate proves server identity and enables encryption.

**SNI (Server Name Indication):** Client sends hostname in plaintext during TLS ClientHello so server knows which cert to present. This is how one IP hosts multiple HTTPS sites.

---

### gRPC (Google Remote Procedure Call)

**Port:** 443 or custom | **Layer:** 7 (built on HTTP/2) | **Cert needed:** YES (same TLS)

| Aspect | REST/JSON | gRPC |
|--------|-----------|------|
| Format | Text (JSON) | Binary (protobuf) |
| Speed | Slower serialization | 10-100x faster |
| Transport | HTTP/1.1 or HTTP/2 | HTTP/2 only |
| Message size | ~500 bytes (small msg) | ~100 bytes same msg |
| Streaming | Unary only | Unary, server/client/bidirectional streaming |
| Schema | Flexible | Strict (.proto files) |
| Best for | External APIs | Internal microservices |

**Certificate handling:** Identical to HTTPS (it IS HTTP/2 with TLS underneath).

**Where used at Fiserv:** Internal microservices, real-time fraud scoring, high-volume service-to-service.

---

### WebSocket (WS / WSS)

**Port:** 80 (ws://) or 443 (wss://) | **Layer:** 7 | **Cert needed:** YES for WSS

**What it is:**
- Full-duplex bidirectional communication
- Server can push to client without request
- Persistent connection (minutes/hours)
- Starts as HTTP, then upgrades

```
Client: GET /notifications HTTP/1.1
        Upgrade: websocket
        Connection: Upgrade

Server: HTTP/1.1 101 Switching Protocols
        Upgrade: websocket

(Connection is now bidirectional WebSocket)
```

**Certificate:** Same TLS as HTTPS. Same cert serves both.

**Load balancer considerations:**
- Connection timeout must be long (hours)
- Sticky sessions mandatory (long-lived connection)
- L4 handles naturally; L7 must understand Upgrade header

**Where used at Fiserv:** Real-time transaction notifications, live dashboards, fraud alerts.

---

### Server-Sent Events (SSE)

**Port:** 443 | **Layer:** 7 | **Cert needed:** YES (regular HTTPS)

Simpler than WebSocket — server pushes events to client (one-way only). Regular HTTP GET that stays open.

```
Content-Type: text/event-stream

data: {"event": "transaction", "amount": 45.00}
data: {"event": "balance_update", "available": 1478.47}
```

---

### Other Protocols at Fiserv

| Protocol | Port | TLS Variant | Where Used |
|----------|------|-------------|------------|
| SFTP | 22 | SSH (not TLS/X.509) | Partner file transfer (DT) |
| FTPS | 990 | TLS (X.509 certs) | Legacy file transfer (DT) |
| SMTP/TLS | 587 | STARTTLS | Email relay |
| LDAPS | 636 | TLS | Active Directory |
| Kafka TLS | 9093 | TLS | Event streaming |
| SQL TLS | 1433 | TLS | Database connections |
| Connect:Direct | 1364 | TLS | IBM Sterling B2B |
| AS2 | 443 | TLS + S/MIME | EDI partner exchange |
| IPSec | 500 | IKEv2 (certs) | Site-to-site VPN |

---

## Part 4: Complete Web Request — End to End

### A Payment Transaction Through Every Component

```
[CUSTOMER'S PHONE] → Clover app taps card
    |
    v
[DNS RESOLUTION]
    api.clover.com → CNAME → apigee edge → IP 35.186.x.x
    |
    v
[CDN / EDGE / DDoS PROTECTION] ← Cloudflare/Akamai/Cloud Armor
    • L3/4 DDoS mitigation
    • IP reputation check
    • Geographic blocking
    • May terminate TLS here (CERT #1)
    |
    v
[EXTERNAL FIREWALL] ← Palo Alto / Checkpoint
    • Stateful packet inspection
    • Allow port 443, block everything else
    • IPS/IDS signatures
    • CERT: none (passes encrypted traffic) OR SSL inspection cert
    |
    v
[WAF] ← F5 ASM / Imperva
    • *** TLS TERMINATION *** (CERT #2 — API cert)
    • Decrypts, inspects HTTP content
    • OWASP Top 10 checks (SQLi, XSS, command injection)
    • Bot detection
    • Request size limits
    • Re-encrypts for next hop
    |
    v
[API GATEWAY] ← Apigee
    • *** TLS TERMINATION *** (CERT #3 — API cert in keystore)
    • Authentication (OAuth2 token validation)
    • Authorization (does client have access?)
    • Rate limiting (1000 req/min per client)
    • Request transformation
    • Routing to correct backend
    • Analytics logging
    • *** TRUSTSTORE *** (.crt to verify backend)
    |
    v
[INTERNAL LOAD BALANCER] ← F5 BIG-IP
    • Routes to healthy backend (health checks)
    • Load balancing (least connections)
    • Session persistence
    • May terminate TLS (CERT #4 — WS cert) or passthrough
    |
    v
[APPLICATION SERVER] ← IIS / Tomcat / .NET
    • *** TLS TERMINATION *** (CERT #5 — WS cert)
    • Business logic
    • Calls fraud service (CERT #6)
    • Calls database (CERT #7)
    • Calls card network (CERT #8)
    |
    v
[DATABASE] ← SQL Server
    • *** TLS *** (CERT #9 — DB cert)
    • Stores/retrieves data
    |
    v
Response flows back through all layers (encrypted at each hop)
```

**Certificate count in ONE transaction: 7-9+ certificates**

Any one expiring = transaction fails. This is why automation is mandatory.

---

## Part 5: DMZ Architecture

### What a DMZ Is

A network segment between untrusted internet and trusted internal network. Buffer zone for internet-accessible systems.

```
                        INTERNET
                            |
                 ┌──────────┴──────────┐
                 │  EXTERNAL FIREWALL   │ ← Only allow 443/80
                 └──────────┬──────────┘
                            |
           ┌────────────────┴────────────────┐
           │            DMZ                    │
           │   • WAF (F5 ASM)                 │
           │   • API Gateway (Apigee)         │  ← API/DT certs here
           │   • SFTP Server                  │
           │   • Reverse Proxy                │
           └────────────────┬────────────────┘
                            |
                 ┌──────────┴──────────┐
                 │  INTERNAL FIREWALL   │ ← More restrictive
                 └──────────┬──────────┘
                            |
           ┌────────────────┴────────────────┐
           │       INTERNAL NETWORK           │
           │   • App Servers (WS certs)       │
           │   • Web Portals (CW certs)       │
           │   • Internal Tools               │
           └────────────────┬────────────────┘
                            |
                 ┌──────────┴──────────┐
                 │  DATABASE FIREWALL   │ ← Most restrictive
                 └──────────┬──────────┘
                            |
           ┌────────────────┴────────────────┐
           │       DATABASE ZONE              │
           │   • SQL Server (DB certs)        │
           │   • Oracle                       │
           └─────────────────────────────────┘
```

### Certificate Rules by Zone

1. **DMZ systems** → Public CA certs (external clients must trust them)
2. **Internal systems** → Internal CA certs (cheaper, internal trust only)
3. **Database zone** → Internal CA certs (only app servers connect)
4. **Never let internal private keys exist in DMZ** — if DMZ breached, internal keys safe

### Multi-DMZ (Common at Large Fintechs)

- **DMZ 1: Client-Facing** — Apigee, web portals, CDN origins
- **DMZ 2: Partner-Facing** — SFTP, Connect:Direct, B2B gateways
- **DMZ 3: Management** — VPN, jump boxes, admin access only

---

## Part 6: Firewalls

### Types of Firewalls

| Type | Layer | What It Does | Example |
|------|-------|-------------|---------|
| Packet filter | 3-4 | Allow/deny by IP, port, protocol | iptables, ACLs |
| Stateful | 3-4 | Track connection state (new/established/related) | Cisco ASA (older) |
| Next-Gen (NGFW) | 3-7 | Deep packet inspection, app awareness, IPS | Palo Alto, Checkpoint |
| WAF | 7 | HTTP-specific attack detection | F5 ASM, Imperva |
| Cloud-native | 3-4 | Virtual firewall rules | AWS SG, Azure NSG |

### Next-Gen Firewall Capabilities

- Application identification (not just port — identify the actual app)
- User identification (via AD integration — rules per user/group)
- Intrusion Prevention System (IPS) — detect known attack signatures
- URL filtering — block categories of websites
- **SSL/TLS inspection** — decrypt, inspect, re-encrypt (see below)
- Threat intelligence feeds — block known-bad IPs/domains
- Sandboxing — detonate suspicious files in isolation

### SSL Inspection on Firewalls

```
How it works (sanctioned man-in-the-middle):

Client ──TLS──> Firewall ──TLS──> Real Server
        (sees forged cert     (sees real cert)
         signed by FW's CA)

1. Firewall intercepts connection
2. Presents a FORGED cert for the destination (signed by firewall's internal CA)
3. Client trusts it because FW's CA is pushed to all corp machines via GPO
4. Firewall decrypts, inspects, re-encrypts to real server
5. Sees ALL plaintext content (security benefit but privacy concern)
```

**Complications:**
- Certificate-pinned apps break (need bypass rules)
- PCI scoping: FW that decrypts card data is IN SCOPE
- Performance impact (decryption is CPU-heavy)

---

## Part 7: WAF (Web Application Firewall)

### What WAF Does That Regular Firewalls Can't

```
Regular firewall: "Is this packet going to port 443? Allow."
WAF: "This POST to /login contains ' OR 1=1-- in username. SQL injection. BLOCK."
```

### WAF Requires TLS Termination

A WAF **must** decrypt traffic to inspect HTTP content. This means:
- The WAF needs the certificate (.pfx) to terminate TLS
- The WAF sees ALL plaintext — security responsibility
- Must re-encrypt when forwarding to backend

### What WAF Inspects

**OWASP Top 10:**
- SQL Injection (`' OR 1=1--`, `UNION SELECT`)
- XSS (`<script>`, event handlers)
- Command Injection (`; rm -rf`, `| cat /etc/passwd`)
- Path Traversal (`../../etc/passwd`)
- Request smuggling, header injection
- XML/JSON bombs (oversized payloads)

**Custom rules for fintech:**
- Card number in URL query string → BLOCK (PCI violation)
- Too many 401s from same IP → BLOCK (brute force)
- Known-bad user agents → BLOCK
- Request to admin paths from external → BLOCK

### WAF Products

| Product | Deployment | Strengths |
|---------|-----------|-----------|
| F5 Advanced WAF (ASM) | On-prem HW/VE | Deep F5 LTM integration |
| Imperva | On-prem/Cloud | Strong DDoS + WAF |
| Akamai Kona | CDN/Cloud | Massive edge network |
| Cloudflare WAF | CDN/Cloud | Easy setup, good value |
| AWS WAF | AWS native | ALB/CloudFront integration |
| Azure WAF | Azure native | App Gateway integration |
| ModSecurity + OWASP CRS | Open source | Free, Apache/Nginx plugin |

---

## Part 8: Load Balancers

### Core Concepts

**Virtual IP (VIP):** The IP address clients connect to (not a real server).
**Pool:** Group of backend servers.
**Member:** Individual server in the pool.
**Monitor/Health Check:** Verifies backend is alive.
**Persistence:** Sticky sessions (same client → same server).

### Load Balancing Algorithms

| Algorithm | How It Works | Best For |
|-----------|-------------|----------|
| Round Robin | 1→2→3→4→1→2... | Equal-capacity servers |
| Weighted Round Robin | Server with weight 3 gets 3x traffic | Mixed-capacity servers |
| Least Connections | Send to server with fewest active connections | Variable request duration |
| IP Hash | Hash client IP → consistent server | Session affinity without cookies |
| Least Response Time | Send to fastest-responding server | Latency-sensitive |
| Random | Random selection | Simple, avoids hot spots |

### Health Checks

| Type | Layer | What It Checks | Limitation |
|------|-------|---------------|-----------|
| TCP | 4 | Port is open (SYN → SYN-ACK) | App might be crashed but port open |
| HTTP | 7 | GET /health → 200 OK | Knows app is running |
| HTTPS | 7 | Same but verifies TLS too | Catches expired backend certs |
| Custom | 7 | Check specific content in response | Most thorough |

**Certificate implication:** If health check uses HTTPS and backend cert expires → health check fails → LB marks server DOWN → all traffic stops → outage.

### SNI (Server Name Indication)

How one IP hosts multiple certs:
```
Client sends hostname in TLS ClientHello (plaintext)
LB reads hostname → presents matching cert

VIP 10.0.1.100:443 hosts:
  api-payments.fiserv.com → cert A
  api-accounts.fiserv.com → cert B
  api-cards.fiserv.com    → cert C
```

### Connection Draining (Graceful Cert Rotation)

```
WRONG: Replace cert → restart → active transactions killed
RIGHT:
  1. Remove server from LB pool (stop NEW connections)
  2. Wait for existing connections to finish (drain)
  3. Replace cert on drained server
  4. Restart service
  5. Re-add to pool
  Zero dropped transactions.
```

### Load Balancer Products

| Product | Type | Where Used | Cert Handling |
|---------|------|-----------|---------------|
| F5 BIG-IP | HW/VE | Enterprise on-prem | PFX/PEM import |
| Citrix ADC (NetScaler) | HW/VE | Enterprise | PFX/PEM, NITRO API |
| AWS ALB | Cloud (L7) | AWS | ACM (auto-renewal!) |
| AWS NLB | Cloud (L4) | AWS | L4 passthrough or ACM |
| Azure App Gateway | Cloud (L7+WAF) | Azure | Key Vault integration |
| GCP Load Balancer | Cloud | GCP | Google-managed or self |
| Nginx | Software | Everywhere | PEM files |
| HAProxy | Software | High-perf | PEM (concat cert+key) |
| Envoy | Software | Service mesh | Dynamic via SDS |
| Traefik | Software | K8s/Docker | Let's Encrypt auto |

---

## Part 9: F5 BIG-IP — Complete Guide

### What F5 Is

- Application Delivery Controller (ADC) — far more than a load balancer
- Hardware appliance or virtual edition
- Dominant in enterprise/financial services
- Dedicated SSL acceleration hardware
- Cost: $50K-$500K+ (hardware), $10K+ (VE)

### F5 Modules

| Module | Function |
|--------|----------|
| **LTM** (Local Traffic Manager) | Load balancing, SSL offload, iRules — the core |
| **ASM** (Application Security Manager) | WAF — OWASP protection, bot detection |
| **APM** (Access Policy Manager) | VPN, SSO, MFA, client cert auth |
| **DNS** (formerly GTM) | Global traffic management, DNS-based failover |
| **AFM** (Advanced Firewall Manager) | Network firewall on F5 |

### F5 Object Model

```
VIRTUAL SERVER (10.0.1.100:443) — the VIP
    |
    ├── CLIENT-SSL PROFILE (terminates TLS from clients)
    │   ├── Certificate + Key + Chain
    │   ├── Cipher suites
    │   ├── TLS versions
    │   ├── Client cert settings (for mTLS)
    │   └── SNI extensions (multiple certs)
    │
    ├── SERVER-SSL PROFILE (TLS to backend)
    │   ├── CA bundle (trust backend's cert)
    │   ├── Client cert (if backend requires mTLS)
    │   └── Server name (SNI to backend)
    │
    ├── HTTP PROFILE (L7 processing)
    │   └── X-Forwarded-For, chunking, timeouts
    │
    ├── POOL (backend servers)
    │   ├── Members (10.0.2.10:8443, 10.0.2.11:8443, ...)
    │   ├── Load balancing method
    │   └── Health monitor
    │
    ├── PERSISTENCE (sticky sessions)
    │   └── Cookie / source IP / hash
    │
    ├── iRULES (custom Tcl logic)
    │
    └── ASM POLICY (WAF rules)
```

### F5 Certificate Commands (tmsh)

```bash
# Import PFX
tmsh install sys crypto pkcs12 api-cert-2026 \
  from-local-file /var/tmp/api.pfx passphrase "Password!"

# Create client-SSL profile
tmsh create ltm profile client-ssl api-clientssl \
  cert api-cert-2026.crt key api-cert-2026.key \
  chain digicert-intermediate.crt \
  ciphers 'ECDHE+AESGCM:ECDHE+CHACHA20' \
  options '{no-tlsv1 no-tlsv1.1}'

# Enable mTLS
tmsh modify ltm profile client-ssl api-clientssl \
  client-cert require ca-file partner-ca-bundle.crt

# Create server-SSL profile (to backend)
tmsh create ltm profile server-ssl backend-serverssl \
  ca-file internal-ca-bundle.crt peer-cert-mode require

# Zero-downtime cert rotation (just update the profile)
tmsh modify ltm profile client-ssl api-clientssl \
  cert new-api-cert-2027.crt key new-api-cert-2027.key
# Instant — no restart, existing connections unaffected

# Check cert expiry
tmsh show sys crypto cert | grep -E "Name|Expiration"

# Sync to HA standby
tmsh run cm config-sync to-group device-group-failover
```

### F5 iRules Examples

```tcl
# Route based on client certificate
when CLIENTSSL_CLIENTCERT {
    set client_org [X509::subject [SSL::cert 0] O]
}
when HTTP_REQUEST {
    switch -glob $client_org {
        "First National Bank*" { pool Pool_FNB }
        "Chase Bank*"          { pool Pool_Chase }
        default                { pool Pool_Default }
    }
}

# Reject weak TLS
when CLIENTSSL_HANDSHAKE {
    if { [SSL::cipher version] eq "TLSv1" } {
        reject
    }
}

# Add cert expiry warning header
when HTTP_RESPONSE {
    if { $days_to_expiry < 30 } {
        HTTP::header insert X-Cert-Expiry-Warning "$days_to_expiry days"
    }
}
```

---

## Part 10: API Gateways

### What an API Gateway Does

| Category | Functions |
|----------|----------|
| **Security** | TLS termination, OAuth/JWT validation, API keys, mTLS, IP filtering |
| **Traffic** | Rate limiting, quotas, spike arrest, circuit breaking |
| **Mediation** | Protocol translation (SOAP↔REST), request/response transform |
| **Routing** | Version routing (/v1→old, /v2→new), backend selection |
| **Observability** | Logging, metrics, analytics, developer portal |

### API Gateway Products

| Product | Deployment | Strengths | Used By |
|---------|-----------|-----------|---------|
| **Apigee** (Google) | Cloud/Hybrid | Full lifecycle, best analytics | Fiserv, banks, enterprise |
| **MuleSoft** (Salesforce) | Cloud/On-prem | Integration-first, SOAP support | Heavy integration orgs |
| **Kong** | Cloud/K8s | Open source, lightweight, fast | Tech companies |
| **AWS API Gateway** | AWS only | Serverless, Lambda integration | AWS-native |
| **Azure APIM** | Azure | Microsoft ecosystem | .NET shops |
| **IBM API Connect** | Cloud/On-prem | Strong governance | Traditional enterprise |
| **Nginx Plus** | On-prem/Cloud | Extremely fast | High-performance |
| **Tyk** | On-prem/Cloud | Open source, GraphQL | Mid-size orgs |

### Apigee Architecture

```
ROUTER (Nginx-based):
  • Accepts incoming TLS (API cert .pfx in virtual host keystore)
  • SNI routing to correct virtual host
  • Forwards to Message Processor

MESSAGE PROCESSOR (Java):
  • Executes API proxy policies (auth, rate limit, transform)
  • Connects to backend (truststore .crt verifies backend)
  • If mTLS: presents client cert from keystore to backend
```

### Apigee Certificate Operations

```bash
# Create keystore, upload PFX
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores" -d '{"name":"ks-2026"}'
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores/ks-2026/aliases?alias=cert&format=pkcs12&password=Pass" \
  -F "file=@cert.pfx"

# Upload CRT to truststore
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores/ts-2026/certs?alias=ca" \
  -H "Content-Type: application/x-pem-file" --data-binary @ca.crt

# Create reference (for zero-downtime rotation)
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/references" \
  -d '{"name":"ks-ref","refers":"ks-2026","resourceType":"KeyStore"}'

# Rotate: update reference to new keystore (instant, no restart)
curl -X PUT "$APIGEE/v1/o/$ORG/e/$ENV/references/ks-ref" \
  -d '{"name":"ks-ref","refers":"ks-2027","resourceType":"KeyStore"}'
```

---

## Part 11: Service Mesh & Zero Trust

### Traditional vs Zero Trust

```
Traditional (castle-and-moat):
  "Inside the network = trusted" → HTTP internally
  If perimeter breached → everything exposed

Zero Trust:
  "Never trust, always verify — even internally"
  EVERY connection uses mTLS, EVERY request authenticated
  No difference between internal and external
```

### Service Mesh (Istio, Linkerd)

```
┌───────────────────────────────────────────────┐
│  Every pod gets a sidecar proxy               │
│  Each sidecar has its own short-lived cert    │
│                                               │
│  App ←plain→ Sidecar ←mTLS→ Sidecar ←plain→ App │
│                                               │
│  Certs rotate every few hours                 │
│  Apps don't know about TLS at all             │
└───────────────────────────────────────────────┘
```

**Service mesh products:**
- **Istio** — Most popular, Envoy-based, auto mTLS
- **Linkerd** — Lightweight, Rust-based
- **Consul Connect** (HashiCorp) — Service mesh + discovery
- **AWS App Mesh** — AWS-native

---

## Part 12: DNS & CDN

### DNS's Role in Web Requests

Every request starts with DNS resolution:
```
api.fiserv.com
  → CNAME → api-fiserv.apigee.net
  → A record → 35.186.x.x (Apigee's IP)
```

### GSLB (Global Server Load Balancing)

DNS-based routing to nearest/healthiest data center:
```
Client in New York? → Return US East IP
Client in London?   → Return Europe IP
US East DC down?    → Return US West (DR) IP
```

**Certificate implication:** Same cert must be deployed to ALL data centers. If DR site has expired cert → failover fails → catastrophic.

### CDN (Content Delivery Network)

| CDN | Strengths |
|-----|-----------|
| Akamai | Largest network, enterprise standard |
| Cloudflare | Easy setup, integrated security |
| AWS CloudFront | AWS-native, ACM integration |
| Fastly | Real-time config, edge compute |

CDN and certs:
- CDN edge terminates TLS (needs your cert or issues its own)
- CDN → origin uses separate TLS connection (re-encryption)
- Some CDNs offer free managed certs (Cloudflare, CloudFront+ACM)

---

## Part 13: Architecture Patterns

### Pattern 1: TLS Termination at LB

```
Internet ──HTTPS──> LB (cert here) ──HTTP──> Servers (no cert)
Pros: Simple, one cert to manage
Cons: Internal traffic unencrypted (not acceptable for zero-trust/PCI)
```

### Pattern 2: TLS Termination + Re-encryption

```
Internet ──HTTPS──> LB (cert A) ──HTTPS──> Servers (cert B)
Pros: End-to-end encryption, LB can inspect
Cons: Two certs, more CPU. MOST COMMON ENTERPRISE PATTERN.
```

### Pattern 3: TLS Passthrough

```
Internet ──HTTPS──> LB (no cert) ──HTTPS──> Servers (cert here)
Pros: True end-to-end, LB never sees plaintext
Cons: LB can't do content routing, cert management on every server
```

### Pattern 4: API Gateway Pattern (Fiserv's Pattern)

```
External ──HTTPS──> Apigee (keystore .pfx) ──HTTPS──> Backend (WS .pfx)
                         |
                    Truststore (.crt)
```

### Pattern 5: Service Mesh

```
Every pod has sidecar with short-lived cert. Auto-rotated. App unaware of TLS.
```

---

## Part 14: Certificates in Context

### Where Certs Live in Each Component

| Component | Has Cert? | Type | Purpose |
|-----------|-----------|------|---------|
| CDN edge | Yes | Server cert (or managed) | Terminate external TLS |
| External firewall | Usually no | (pass-through) | Or: SSL inspection cert |
| WAF | Yes | API/WS cert (.pfx) | Terminate TLS to inspect |
| API Gateway (Apigee) | Yes - keystore | API cert (.pfx) | Present to consumers |
| API Gateway (Apigee) | Yes - truststore | Backend CA (.crt) | Verify backend |
| Internal LB (F5) | Maybe | WS cert (.pfx) | Terminate if L7 mode |
| App server | Yes | WS cert (.pfx) | Terminate TLS |
| Database | Yes | DB cert (internal CA) | Encrypt DB connections |
| Service mesh sidecar | Yes | Auto-generated | mTLS between services |
| VPN gateway | Yes | VPN cert | Tunnel authentication |
| SFTP server | SSH host key (not X.509) | DT "cert" (SSH-based) | Verify server identity |
| FTPS server | Yes | DT cert (.pfx) | TLS for file transfer |

---

## Part 15: Fiserv Architecture

### Fiserv Product → Infrastructure Mapping

| Fiserv Product | Components Used | Cert Types |
|---------------|----------------|------------|
| Clover (POS/merchant) | API Gateway, Web Portal | API, CW |
| DNA/Precision/Premier (core banking) | WS backend, Admin portal, MFT | WS, CW, DT |
| Carat (commerce) | API Gateway | API |
| Digital One (digital banking) | API Gateway, Web Portal | API, CW |
| Zelle integration | WS backend, Settlement files | WS, DT |
| Card Services | API Gateway, Card networks, Settlement | API, WS, DT |
| ACH/Wire processing | WS backend, Fed connection, MFT | WS, DT |
| Fraud detection | Internal WS | WS |

### Impact Matrix

| Cert Type | If Expired | Who Affected | Financial Impact |
|-----------|-----------|--------------|-----------------|
| API | All external API calls fail | All partners, all banks, millions of users | Millions/hour |
| WS (card auth) | Card transactions fail | Nationwide consumers/merchants | Catastrophic |
| DT (ACH) | Files don't transfer | Payroll, settlements | Tens of millions in float |
| CW | Portals inaccessible | Bank employees, merchants | Moderate (operational) |

---

## Part 16: Troubleshooting Web Requests

### Layer-by-Layer Diagnosis

```
Can't connect at all?
├── DNS issue: nslookup host (does it resolve?)
├── Network issue: telnet host 443 (can TCP connect?)
├── Firewall blocking: tracert/traceroute (where does it stop?)
└── Service down: is the service running on the server?

TCP connects but TLS fails?
├── Cert expired: openssl s_client ... | openssl x509 -noout -dates
├── Chain incomplete: openssl s_client -showcerts (check chain)
├── Hostname mismatch: check SANs vs URL
├── Protocol mismatch: try -tls1_2, -tls1_3
├── Cipher mismatch: openssl s_client -cipher 'ECDHE+AESGCM'
└── Client cert required: add -cert and -key flags

TLS works but HTTP fails?
├── 401/403: auth token issue (not cert)
├── 404: wrong path or routing
├── 500: backend application error
├── 502: LB can't reach backend (backend down or backend cert issue)
├── 503: backend overloaded or in maintenance
└── 504: backend timeout (too slow to respond)
```

### Key Commands

```bash
# Full connection test
curl -v https://api.fiserv.com/health 2>&1 | grep -E "SSL|subject|issuer|HTTP/"

# Check what cert is served
openssl s_client -connect host:443 -servername host 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates

# Check full chain
openssl s_client -connect host:443 -showcerts 2>/dev/null | grep -E "s:|i:"

# Test specific TLS version
openssl s_client -connect host:443 -tls1_2
openssl s_client -connect host:443 -tls1_3

# Check if OCSP stapling is working
openssl s_client -connect host:443 -status 2>/dev/null | grep -A5 "OCSP"

# TCP connectivity test
# PowerShell:
Test-NetConnection -ComputerName host -Port 443
```

---

## Part 17: Technology Map

### Complete Enterprise Infrastructure Landscape

**CDN / Edge:**
- Akamai, Cloudflare, AWS CloudFront, Fastly

**DNS:**
- Route 53, Cloudflare DNS, Infoblox, F5 DNS/GTM

**Firewalls:**
- Palo Alto, Checkpoint, Fortinet (FortiGate), Cisco Firepower
- Cloud: AWS Security Groups, Azure NSG

**Load Balancers:**
- F5 BIG-IP, Citrix ADC, AWS ALB/NLB, Azure App GW, Nginx, HAProxy, Envoy

**WAF:**
- F5 ASM, Imperva, Akamai Kona, Cloudflare WAF, AWS WAF, ModSecurity

**API Gateways:**
- Apigee, MuleSoft, Kong, AWS API Gateway, Azure APIM, IBM API Connect

**Service Mesh:**
- Istio, Linkerd, Consul Connect, AWS App Mesh

**Certificate Management:**
- Venafi, Keyfactor, AppViewX, DigiCert CertCentral, HashiCorp Vault, cert-manager

**Secrets Management:**
- CyberArk, HashiCorp Vault, AWS Secrets Manager, Azure Key Vault

**HSM:**
- Thales Luna, Entrust nShield, AWS CloudHSM, Azure Dedicated HSM

**Identity / SSO:**
- Okta, Azure AD/Entra ID, Ping Identity, Active Directory + ADFS

**Monitoring:**
- Splunk, Datadog, Dynatrace, Grafana + Prometheus, ELK Stack

**File Transfer:**
- IBM Sterling, GoAnywhere MFT, Axway, WS_FTP, OpenSSH (SFTP)

**Containerization & Orchestration:**
- Docker, Kubernetes (EKS, AKS, GKE), OpenShift, Rancher

---

## Part 18: Apigee Deep Dive — XML Proxy Configuration

### Apigee Proxy Structure

```
apiproxy/
├── proxies/
│   └── default.xml          ← ProxyEndpoint (client-facing)
├── targets/
│   └── default.xml          ← TargetEndpoint (backend connection)
├── policies/
│   ├── AM-SetHeaders.xml
│   ├── FC-RateLimit.xml
│   ├── OA-VerifyToken.xml
│   └── RF-Fault.xml
└── apiproxy.xml             ← Manifest
```

### ProxyEndpoint — Client-Facing TLS Configuration

```xml
<!-- proxies/default.xml -->
<ProxyEndpoint name="default">
    <Description>Payment API - Client-facing endpoint</Description>
    
    <!-- Virtual host determines which cert is presented to clients -->
    <HTTPProxyConnection>
        <BasePath>/payments/v1</BasePath>
        <VirtualHost>secure-api</VirtualHost>  <!-- References keystore with API .pfx -->
    </HTTPProxyConnection>

    <PreFlow>
        <Request>
            <!-- Policies execute in order -->
            <Step><Name>OA-VerifyAccessToken</Name></Step>
            <Step><Name>QU-RateLimit</Name></Step>
            <Step><Name>AM-RemoveSensitiveHeaders</Name></Step>
        </Request>
    </PreFlow>

    <Flows>
        <Flow name="Charge">
            <Condition>(proxy.pathsuffix MatchesPath "/charge") and (request.verb = "POST")</Condition>
            <Request>
                <Step><Name>JV-ValidatePayload</Name></Step>
                <Step><Name>AM-AddCorrelationId</Name></Step>
            </Request>
        </Flow>
        <Flow name="Refund">
            <Condition>(proxy.pathsuffix MatchesPath "/refund") and (request.verb = "POST")</Condition>
            <Request>
                <Step><Name>JV-ValidateRefund</Name></Step>
            </Request>
        </Flow>
    </Flows>

    <PostFlow>
        <Response>
            <Step><Name>AM-SetCORSHeaders</Name></Step>
            <Step><Name>ML-LogTransaction</Name></Step>
        </Response>
    </PostFlow>

    <FaultRules>
        <FaultRule name="AuthFailure">
            <Condition>(fault.name = "InvalidAccessToken")</Condition>
            <Step><Name>RF-401Response</Name></Step>
        </FaultRule>
    </FaultRules>

    <RouteRule name="default">
        <TargetEndpoint>default</TargetEndpoint>
    </RouteRule>
</ProxyEndpoint>
```

### TargetEndpoint — Backend TLS/mTLS Configuration

```xml
<!-- targets/default.xml -->
<TargetEndpoint name="default">
    <Description>Backend payment service</Description>
    
    <HTTPTargetConnection>
        <URL>https://auth-ws.internal.fiserv.com:8443/api/payment</URL>
        
        <!-- TLS configuration for connecting TO backend -->
        <SSLInfo>
            <Enabled>true</Enabled>
            
            <!-- TRUSTSTORE: .crt uploaded here — verifies backend's cert -->
            <TrustStore>ref://ts-backend-2026</TrustStore>
            
            <!-- KEYSTORE: .pfx uploaded here — Apigee's client identity for mTLS -->
            <KeyStore>ref://ks-apigee-client-2026</KeyStore>
            <KeyAlias>apigee-client-cert</KeyAlias>
            
            <!-- Enforce cert validation -->
            <ClientAuthEnabled>true</ClientAuthEnabled>   <!-- Enable mTLS -->
            <IgnoreValidationErrors>false</IgnoreValidationErrors>
            
            <!-- TLS protocol settings -->
            <Protocols>
                <Protocol>TLSv1.2</Protocol>
                <Protocol>TLSv1.3</Protocol>
            </Protocols>
            <Ciphers>
                <Cipher>TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384</Cipher>
                <Cipher>TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256</Cipher>
            </Ciphers>
        </SSLInfo>

        <!-- Connection settings -->
        <Properties>
            <Property name="connect.timeout.millis">5000</Property>
            <Property name="io.timeout.millis">30000</Property>
            <Property name="keepalive.timeout.millis">60000</Property>
        </Properties>
    </HTTPTargetConnection>

    <PreFlow>
        <Request>
            <Step><Name>AM-AddBackendAuth</Name></Step>
        </Request>
    </PreFlow>
</TargetEndpoint>
```

### Apigee Virtual Host Configuration (Keystore Binding)

```xml
<!-- Virtual host defines which cert Apigee presents to external clients -->
<VirtualHost name="secure-api">
    <HostAliases>
        <HostAlias>api-payments.fiserv.com</HostAlias>
        <HostAlias>api-payments-dr.fiserv.com</HostAlias>
    </HostAliases>
    <Port>443</Port>
    <SSLInfo>
        <Enabled>true</Enabled>
        <!-- KeyStore reference (allows zero-downtime rotation) -->
        <KeyStore>ref://ks-api-payments-2026</KeyStore>
        <KeyAlias>api-payments-cert</KeyAlias>
        <Protocols>
            <Protocol>TLSv1.2</Protocol>
            <Protocol>TLSv1.3</Protocol>
        </Protocols>
    </SSLInfo>
    
    <!-- Optional: require client cert (mTLS from consumer) -->
    <!-- <SSLInfo>
        <ClientAuthEnabled>true</ClientAuthEnabled>
        <TrustStore>ref://ts-partner-cas</TrustStore>
    </SSLInfo> -->
</VirtualHost>
```

### Apigee Policies — Security Examples

```xml
<!-- OA-VerifyAccessToken.xml — OAuth2 validation -->
<OAuthV2 name="OA-VerifyAccessToken">
    <Operation>VerifyAccessToken</Operation>
    <ExternalAuthorization>false</ExternalAuthorization>
    <GenerateResponse enabled="true"/>
</OAuthV2>

<!-- QU-RateLimit.xml — Quota enforcement -->
<Quota name="QU-RateLimit">
    <Identifier ref="client_id"/>
    <Allow count="1000" countRef="verifyapikey.QU-RateLimit.apiproduct.developer.quota.limit"/>
    <Interval ref="verifyapikey.QU-RateLimit.apiproduct.developer.quota.interval">1</Interval>
    <TimeUnit ref="verifyapikey.QU-RateLimit.apiproduct.developer.quota.timeunit">minute</TimeUnit>
    <Distributed>true</Distributed>
    <Synchronous>true</Synchronous>
</Quota>

<!-- SA-SpikeArrest.xml — Prevent sudden traffic spikes -->
<SpikeArrest name="SA-SpikeArrest">
    <Rate>100ps</Rate>  <!-- 100 per second -->
    <Identifier ref="request.header.X-Forwarded-For"/>
</SpikeArrest>
```

### Apigee Certificate Management API — Complete Operations

```bash
# ================================================================
# APIGEE CERTIFICATE MANAGEMENT — COMPLETE OPERATIONS
# ================================================================

ORG="fiserv-prod"
ENV="prod"
BASE="https://api.enterprise.apigee.com/v1/o/${ORG}/e/${ENV}"
AUTH="-u username:password"   # or -H "Authorization: Bearer $TOKEN"

# --- LIST all keystores ---
curl -s ${AUTH} "${BASE}/keystores" | jq .
# Returns: ["ks-api-2025", "ks-api-2026", "ts-backend-2026"]

# --- CREATE new keystore ---
curl -X POST ${AUTH} "${BASE}/keystores" \
  -H "Content-Type: application/json" \
  -d '{"name": "ks-api-payments-2027"}'

# --- UPLOAD PFX to keystore ---
curl -X POST ${AUTH} \
  "${BASE}/keystores/ks-api-payments-2027/aliases?alias=api-cert&format=pkcs12&password=CertPass123" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@/path/to/api-payments.pfx"

# --- UPLOAD CRT to truststore ---
curl -X POST ${AUTH} \
  "${BASE}/keystores/ts-backend-2027/certs?alias=digicert-intermediate" \
  -H "Content-Type: application/x-pem-file" \
  --data-binary @digicert-sha2-intermediate.crt

# --- CREATE reference (for zero-downtime rotation) ---
curl -X POST ${AUTH} \
  "https://api.enterprise.apigee.com/v1/o/${ORG}/e/${ENV}/references" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ks-ref-api-payments",
    "refers": "ks-api-payments-2027",
    "resourceType": "KeyStore"
  }'

# --- ROTATE: update reference to new keystore (ZERO DOWNTIME) ---
curl -X PUT ${AUTH} \
  "https://api.enterprise.apigee.com/v1/o/${ORG}/e/${ENV}/references/ks-ref-api-payments" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ks-ref-api-payments",
    "refers": "ks-api-payments-2027",
    "resourceType": "KeyStore"
  }'
# This is INSTANT — no restart, no downtime, existing connections unaffected

# --- CHECK cert details in keystore ---
curl -s ${AUTH} "${BASE}/keystores/ks-api-payments-2027/aliases/api-cert" | jq .
# Returns: subject, issuer, validity, SANs, serial, algorithm

# --- LIST certs in truststore ---
curl -s ${AUTH} "${BASE}/keystores/ts-backend-2027/certs" | jq .

# --- DELETE old keystore (after rotation confirmed) ---
curl -X DELETE ${AUTH} "${BASE}/keystores/ks-api-payments-2025"
```

---

## Part 19: F5 iRules — Advanced Examples

### Complete iRule: Certificate-Based Routing + Validation

```tcl
# iRule: Route traffic based on client certificate attributes
# Applied to virtual server with client-ssl profile requiring client cert

when CLIENTSSL_CLIENTCERT {
    # Extract cert fields
    set cert_subject [X509::subject [SSL::cert 0]]
    set cert_issuer [X509::issuer [SSL::cert 0]]
    set cert_org [X509::subject [SSL::cert 0] O]
    set cert_cn [X509::subject [SSL::cert 0] CN]
    set cert_serial [X509::serial_number [SSL::cert 0]]
    
    # Check expiry
    set cert_notafter [X509::not_valid_after [SSL::cert 0]]
    set now [clock seconds]
    set expiry [clock scan $cert_notafter]
    set days_left [expr {($expiry - $now) / 86400}]
    
    # Log for audit
    log local0. "mTLS client: CN=$cert_cn O=$cert_org Serial=$cert_serial DaysLeft=$days_left"
    
    # Reject if cert expiring within 7 days (warn partner)
    if { $days_left < 7 } {
        log local0.warning "CLIENT CERT EXPIRING SOON: $cert_cn ($days_left days)"
    }
}

when HTTP_REQUEST {
    # Route based on client organization
    switch -glob $cert_org {
        "Chase*"              { pool Pool_Chase_Backend }
        "Wells Fargo*"        { pool Pool_WF_Backend }
        "First National*"     { pool Pool_FNB_Backend }
        "Fiserv*"            { pool Pool_Internal }
        default {
            log local0.error "Unknown client org: $cert_org (CN=$cert_cn)"
            HTTP::respond 403 content "Unauthorized client certificate"
            return
        }
    }
    
    # Add cert info as headers (backend can use for authorization)
    HTTP::header insert X-Client-Cert-CN $cert_cn
    HTTP::header insert X-Client-Cert-Org $cert_org
    HTTP::header insert X-Client-Cert-Serial $cert_serial
}
```

### iRule: Advanced Header Manipulation & Security

```tcl
# Security hardening iRule
when HTTP_REQUEST {
    # Remove potentially dangerous headers from client
    HTTP::header remove X-Forwarded-For
    HTTP::header remove X-Real-IP
    HTTP::header remove X-Client-Cert-CN
    
    # Add real client IP (trusted, set by F5)
    HTTP::header insert X-Forwarded-For [IP::client_addr]
    HTTP::header insert X-Request-ID [CRYPTO::hash alg sha1 data "[IP::client_addr][clock clicks][TCP::local_port]"]
    
    # Block requests with body > 10MB
    if { [HTTP::header Content-Length] > 10485760 } {
        HTTP::respond 413 content "Request too large"
        return
    }
    
    # Force HTTPS (redirect HTTP to HTTPS)
    if { [TCP::local_port] == 80 } {
        HTTP::redirect "https://[HTTP::host][HTTP::uri]"
        return
    }
}

when HTTP_RESPONSE {
    # Security headers
    HTTP::header insert Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
    HTTP::header insert X-Content-Type-Options "nosniff"
    HTTP::header insert X-Frame-Options "DENY"
    HTTP::header insert X-XSS-Protection "1; mode=block"
    HTTP::header insert Content-Security-Policy "default-src 'self'"
    HTTP::header remove Server
    HTTP::header remove X-Powered-By
    HTTP::header remove X-AspNet-Version
}
```

### iRule: API Versioning & Canary Deployment

```tcl
# Route by API version header or path
when HTTP_REQUEST {
    set uri [HTTP::uri]
    set version [HTTP::header value "X-API-Version"]
    
    # Path-based versioning
    if { $uri starts_with "/v2/" } {
        pool Pool_API_V2
    } elseif { $uri starts_with "/v1/" } {
        pool Pool_API_V1
    } elseif { $version eq "2.0" } {
        # Header-based versioning
        pool Pool_API_V2
    } else {
        pool Pool_API_V1
    }
    
    # Canary: send 5% of traffic to new version
    if { [pool Pool_API_V3] != "" } {
        if { rand(100) < 5 } {
            pool Pool_API_V3
            HTTP::header insert X-Canary "true"
        }
    }
}
```

### iRule: Connection Draining for Cert Rotation

```tcl
# Graceful drain — stop new connections, finish existing
# Set data group "drain_servers" with servers being rotated

when CLIENT_ACCEPTED {
    if { [class match [IP::server_addr] equals drain_servers] } {
        # Server is draining — redirect to another pool member
        pool Pool_API_Active
    }
}

when HTTP_RESPONSE {
    # Add header showing which server handled request (debugging)
    HTTP::header insert X-Backend-Server [IP::server_addr]
    
    # If backend returned 503 (maintenance), try next server
    if { [HTTP::status] == 503 } {
        pool Pool_API_Active member [LB::select]
        retry
    }
}
```

---

## Part 20: Complete Request Trace — Packet Level Detail

### What Actually Happens at Each Hop (Payment Transaction)

```
═══════════════════════════════════════════════════════════════════
PHASE 1: DNS RESOLUTION (50-200ms, cached: 0ms)
═══════════════════════════════════════════════════════════════════

Mobile app calls: POST https://api-payments.fiserv.com/v1/charge

1. Check local DNS cache → miss
2. Query recursive DNS resolver (ISP or corporate)
3. Resolver → root DNS → .com TLD → fiserv.com authoritative NS
4. fiserv.com NS returns:
   api-payments.fiserv.com CNAME api-payments-fiserv.apigee.net
   api-payments-fiserv.apigee.net A 35.186.238.101
5. Response cached per TTL (usually 300s)

═══════════════════════════════════════════════════════════════════
PHASE 2: TCP HANDSHAKE (1 RTT, ~20-100ms)
═══════════════════════════════════════════════════════════════════

Client → SYN (seq=1000, dst_port=443)
Server → SYN-ACK (seq=5000, ack=1001)
Client → ACK (ack=5001)
Connection established. Ready for TLS.

═══════════════════════════════════════════════════════════════════
PHASE 3: TLS 1.3 HANDSHAKE (1 RTT, ~50-150ms)
═══════════════════════════════════════════════════════════════════

Client → ClientHello:
  • TLS version: 1.3
  • Random: 32 bytes (replay protection)
  • Session ID: (for 0-RTT resumption)
  • Cipher suites: [TLS_AES_256_GCM_SHA384, TLS_CHACHA20_POLY1305...]
  • Key share: X25519 public key (ephemeral)
  • SNI: api-payments.fiserv.com (PLAINTEXT — visible to network!)
  • ALPN: [h2, http/1.1] (protocol negotiation)

Server → ServerHello + EncryptedExtensions + Certificate + Finished:
  • Selected cipher: TLS_AES_256_GCM_SHA384
  • Server key share: X25519 public key
  • Certificate: api-payments.fiserv.com (leaf + intermediate chain)
  • CertificateVerify: RSA-PSS signature over handshake transcript
  • Finished: HMAC over entire handshake

Client verifies:
  1. Chain: leaf → DigiCert Intermediate → DigiCert Root ✓
  2. Root in trust store? ✓
  3. Not expired? ✓ (checked NotBefore and NotAfter)
  4. SAN contains api-payments.fiserv.com? ✓
  5. CertificateVerify signature valid? ✓ (proves server has private key)
  6. OCSP/CRL: not revoked? ✓

Client → Finished
Both sides now have shared secret → all data encrypted.

═══════════════════════════════════════════════════════════════════
PHASE 4: HTTP/2 REQUEST (encrypted inside TLS)
═══════════════════════════════════════════════════════════════════

Stream 1, HEADERS frame (HPACK compressed):
  :method = POST
  :path = /v1/charge
  :authority = api-payments.fiserv.com
  content-type = application/json
  authorization = Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
  x-request-id = 7f3d2e1a-4b5c-6d7e-8f9a-0b1c2d3e4f5a
  
Stream 1, DATA frame:
  {"amount": 42.50, "currency": "USD", "card_token": "tok_4xJ2..."}

═══════════════════════════════════════════════════════════════════
PHASE 5: PROCESSING AT EACH COMPONENT
═══════════════════════════════════════════════════════════════════

CDN/DDoS (Cloudflare/Akamai):
  → IP reputation: clean ✓
  → Rate limit: under threshold ✓
  → Geographic: US origin, allowed ✓
  → Passes through (or terminates TLS here — depends on config)

External Firewall (Palo Alto):
  → Stateful inspection: established TCP ✓
  → IPS signatures: no match ✓
  → Passes to DMZ

WAF (F5 ASM):
  → Terminates TLS (needs API cert .pfx)
  → Decrypts HTTP payload
  → SQL injection check: clean ✓
  → XSS check: clean ✓
  → Payload size: 95 bytes (under 10MB limit) ✓
  → Bot detection: human/legitimate client ✓
  → Re-encrypts, forwards

API Gateway (Apigee):
  → Terminates TLS (keystore has API cert .pfx)
  → OAuth token validation: valid, not expired ✓
  → Rate limit check: 847/1000 requests this minute ✓
  → Routing: /v1/charge → target endpoint "payment-service"
  → Request transformation: add correlation ID, strip sensitive headers
  → Initiates NEW TLS to backend (truststore verifies backend cert)
  → If mTLS: presents Apigee's client cert from keystore

Internal Load Balancer (F5 LTM):
  → Receives from Apigee
  → Health check: 3/4 pool members healthy
  → Algorithm: least connections → server 10.0.2.11 has 42 active (lowest)
  → Forwards to 10.0.2.11:8443

Application Server (IIS/.NET):
  → Terminates TLS (WS cert .pfx)
  → Deserializes JSON
  → Business logic: validate amount, check limits
  → Calls fraud service (another TLS connection, another cert)
  → Calls card network (Visa/MC — mTLS required, yet another cert)
  → Processes charge
  → Returns response

═══════════════════════════════════════════════════════════════════
PHASE 6: RESPONSE FLOWS BACK
═══════════════════════════════════════════════════════════════════

200 OK → App server → F5 LTM → Apigee → WAF → Firewall → Client
Each hop re-encrypts for the next.
Total time: 200-800ms for the full round trip.
```

---

## Part 21: Network Troubleshooting Toolkit

### Complete Diagnostic Commands by Layer

```bash
# ================================================================
# LAYER 1-3: NETWORK CONNECTIVITY
# ================================================================

# DNS resolution
nslookup api-payments.fiserv.com
dig api-payments.fiserv.com +trace     # Full resolution path
dig api-payments.fiserv.com CAA        # Check CA Authorization records

# TCP connectivity
telnet api-payments.fiserv.com 443     # Basic TCP test
nc -zv api-payments.fiserv.com 443     # Quick port check

# PowerShell equivalent:
# Test-NetConnection -ComputerName api-payments.fiserv.com -Port 443

# Trace route (find where packets stop)
traceroute api-payments.fiserv.com     # Linux
# tracert api-payments.fiserv.com      # Windows

# MTU issues (packets too large, fragmentation)
ping -s 1472 -D api-payments.fiserv.com  # Find MTU

# ================================================================
# LAYER 4-5: TLS/SSL DIAGNOSTICS
# ================================================================

# Basic TLS connection test
openssl s_client -connect api-payments.fiserv.com:443 \
  -servername api-payments.fiserv.com

# Check specific TLS version support
openssl s_client -connect host:443 -tls1_2   # Test TLS 1.2
openssl s_client -connect host:443 -tls1_3   # Test TLS 1.3

# Check supported cipher suites
nmap --script ssl-enum-ciphers -p 443 api-payments.fiserv.com

# Full chain display
openssl s_client -connect host:443 -showcerts 2>/dev/null | \
  grep -E "^(Certificate chain| [0-9]|  s:|  i:)"

# Check cert details
openssl s_client -connect host:443 -servername host 2>/dev/null | \
  openssl x509 -noout -text | \
  grep -E "(Subject:|Issuer:|Not Before|Not After|DNS:)"

# OCSP stapling check
openssl s_client -connect host:443 -status 2>/dev/null | \
  grep -A 10 "OCSP Response"

# Client certificate (mTLS) test
openssl s_client -connect host:443 \
  -cert client.crt -key client.key -CAfile ca-bundle.crt

# ================================================================
# LAYER 7: HTTP/APPLICATION DIAGNOSTICS
# ================================================================

# Full verbose HTTP request
curl -v https://api-payments.fiserv.com/health 2>&1

# Show only TLS and HTTP info
curl -v https://host/path 2>&1 | grep -E "^\*|^[<>]"

# Test with specific TLS version
curl --tlsv1.2 --tls-max 1.2 https://host/path     # Force TLS 1.2 only
curl --tlsv1.3 https://host/path                     # Force TLS 1.3

# Ignore cert errors (debugging ONLY — never in scripts)
curl -k https://host/path

# Check response headers
curl -I https://host/path

# Timing breakdown
curl -o /dev/null -w "DNS: %{time_namelookup}s\nTCP: %{time_connect}s\nTLS: %{time_appconnect}s\nTotal: %{time_total}s\n" https://host/path

# HTTP/2 test
curl --http2 -v https://host/path 2>&1 | grep "ALPN"

# ================================================================
# COMBINED TROUBLESHOOTING FLOW
# ================================================================

# Quick health check script
check_endpoint() {
    local host=$1
    echo "=== $host ==="
    echo -n "DNS: "; dig +short $host
    echo -n "TCP: "; timeout 3 bash -c "echo > /dev/tcp/$host/443" 2>/dev/null && echo "OK" || echo "FAIL"
    echo -n "TLS: "; echo | openssl s_client -connect $host:443 -servername $host 2>/dev/null | grep "Verify return code"
    echo -n "Exp: "; echo | openssl s_client -connect $host:443 -servername $host 2>/dev/null | openssl x509 -noout -enddate 2>/dev/null
    echo -n "HTTP: "; curl -so /dev/null -w "%{http_code}" https://$host/health 2>/dev/null
    echo ""
}
```

### PowerShell Comprehensive Test

```powershell
function Test-WebEndpoint {
    param([string]$Url)
    
    $uri = [System.Uri]$Url
    $result = [ordered]@{ Url = $Url; Timestamp = Get-Date }
    
    # DNS
    try {
        $dns = Resolve-DnsName $uri.Host -ErrorAction Stop
        $result.DNS = $dns[0].IPAddress
    } catch { $result.DNS = "FAILED: $_" }
    
    # TCP
    $tcp = Test-NetConnection -ComputerName $uri.Host -Port $uri.Port -WarningAction SilentlyContinue
    $result.TCP = $tcp.TcpTestSucceeded
    $result.Latency = "$($tcp.PingReplyDetails.RoundtripTime)ms"
    
    # TLS + HTTP
    try {
        $req = [System.Net.HttpWebRequest]::Create($Url)
        $req.Timeout = 10000
        $resp = $req.GetResponse()
        $result.HTTP = [int]$resp.StatusCode
        $cert = $req.ServicePoint.Certificate
        $result.CertSubject = $cert.Subject
        $result.CertExpiry = $cert.GetExpirationDateString()
        $result.CertDaysLeft = [math]::Floor(
            ([datetime]$cert.GetExpirationDateString() - (Get-Date)).TotalDays)
        $result.CertIssuer = $cert.Issuer
        $resp.Close()
    } catch {
        $result.HTTP = "FAILED"
        $result.Error = $_.Exception.InnerException.Message
    }
    
    [PSCustomObject]$result
}

# Test all critical endpoints
@(
    "https://api-payments.fiserv.com/health",
    "https://api-accounts.fiserv.com/health",
    "https://portal.fiserv.com",
    "https://auth-ws.internal.fiserv.com/status"
) | ForEach-Object { Test-WebEndpoint $_ } | Format-Table -AutoSize
```

---

## Part 22: HTTP Status Codes — Complete Reference for Troubleshooting

| Code | Meaning | Likely Infrastructure Cause |
|------|---------|---------------------------|
| 200 | OK | All good |
| 301/302 | Redirect | HTTP→HTTPS redirect, path routing |
| 400 | Bad Request | Malformed request, WAF stripped required header |
| 401 | Unauthorized | OAuth token expired/invalid, API key wrong |
| 403 | Forbidden | IP blocked by WAF, rate limit exceeded, geo-block |
| 404 | Not Found | Wrong path, API proxy not deployed, routing misconfigured |
| 408 | Request Timeout | Client too slow sending body |
| 413 | Payload Too Large | WAF/gateway body size limit |
| 429 | Too Many Requests | Rate limit hit (Apigee quota) |
| 500 | Internal Server Error | App server crash/exception |
| 502 | Bad Gateway | LB can't reach backend, backend TLS failure, cert mismatch |
| 503 | Service Unavailable | All pool members down, maintenance mode |
| 504 | Gateway Timeout | Backend too slow, F5 timeout, Apigee io.timeout |
| 520-530 | Cloudflare-specific | CDN→origin issues |

### 502 Deep Dive (Most Common Cert-Related Error)

```
502 usually means: the component IN FRONT can't establish connection to component BEHIND it.

Apigee returns 502 → Apigee can't reach backend
  Possible causes:
  1. Backend cert expired → Apigee truststore rejects it
  2. Backend down → TCP connection refused
  3. Backend cert changed CA → Apigee truststore doesn't have new CA
  4. Firewall rule changed → packets blocked
  5. DNS change → Apigee resolving to wrong IP
  6. mTLS: Apigee's client cert expired → backend rejects it

F5 returns 502 → F5 can't reach pool member
  Possible causes:
  1. All pool members marked DOWN (health check failing)
  2. Pool member cert expired (if server-ssl profile validates)
  3. Pool member crashed

Debugging:
  curl -v → see which component returns 502 (check Server header)
  Check F5: tmsh show ltm pool POOL_NAME members
  Check Apigee: Management API → check target server health
  Check backend: is it running? is cert valid?
```

---

## Part 23: Performance Optimization

### TLS Performance

| Optimization | Impact | How |
|-------------|--------|-----|
| TLS 1.3 (1-RTT) | -100ms per new connection | Enable on all endpoints |
| 0-RTT resumption | -200ms for returning clients | Enable (with replay protection) |
| ECDSA over RSA | 5-10x faster signing | Use P-256 certs where possible |
| Session tickets | Avoid full handshake | Enable (rotate ticket keys daily) |
| OCSP stapling | -100ms (no separate OCSP fetch) | Enable on all servers |
| HTTP/2 multiplexing | Avoid multiple TCP/TLS handshakes | Enable on gateway + backend |
| Connection pooling | Reuse existing TLS connections | F5/Apigee connection reuse settings |
| Hardware acceleration | Dedicated TLS offload | F5 hardware, AWS Nitro, AES-NI |

### Connection Reuse Settings

```bash
# F5: Connection reuse (OneConnect)
tmsh create ltm profile one-connect oneconnect-api \
  max-size 10000 max-age 600 max-reuse 1000

# Nginx: keepalive to upstream
upstream backend {
    server 10.0.2.10:8443;
    server 10.0.2.11:8443;
    keepalive 64;            # Reuse connections to backend
    keepalive_timeout 60s;
}

# Apigee: Target server connection settings
# <Properties>
#   <Property name="keepalive.timeout.millis">60000</Property>
#   <Property name="max.connections">200</Property>
# </Properties>
```
