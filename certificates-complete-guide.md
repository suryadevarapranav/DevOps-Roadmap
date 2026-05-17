# Complete Certificate & PKI Knowledge Base — SME Reference

---

## Table of Contents

1. [History & Foundations](#part-1-history--foundations)
2. [How Certificates Work — The Crypto](#part-2-how-certificates-work--the-crypto)
3. [Certificate Types — Complete Classification](#part-3-certificate-types--complete-classification)
4. [Certificate Formats — PFX, PEM, DER, JKS](#part-4-certificate-formats)
5. [Certificate Fields — What's Inside](#part-5-certificate-fields--anatomy)
6. [Chain of Trust — Root, Intermediate, Leaf](#part-6-chain-of-trust)
7. [Certificate Authorities (CAs)](#part-7-certificate-authorities)
8. [Revocation — CRL, OCSP, Stapling](#part-8-revocation)
9. [Certificate Lifecycle](#part-9-certificate-lifecycle)
10. [Fiserv-Specific: API, DT, CW, WS, SAN](#part-10-fiserv-specific-cert-types)
11. [Deployment Targets](#part-11-deployment-targets)
12. [Mutual TLS (mTLS)](#part-12-mutual-tls)
13. [Certificate Pinning & Transparency](#part-13-pinning--transparency)
14. [Cryptographic Algorithms](#part-14-cryptographic-algorithms)
15. [Post-Quantum Cryptography](#part-15-post-quantum-cryptography)
16. [Attacks on Certificates & PKI](#part-16-attacks-on-certificates)
17. [Industry Standards & Compliance](#part-17-industry-standards--compliance)
18. [Venafi & Certificate Management Platforms](#part-18-venafi--certificate-management)
19. [Automation — Scripts & Tools](#part-19-automation)
20. [Troubleshooting](#part-20-troubleshooting)
21. [Best Practices & Architecture Decisions](#part-21-best-practices)
22. [Knowledge Transfer Structure](#part-22-knowledge-transfer-structure)

---

## Part 1: History & Foundations

### The Problem Certificates Solve

In the early internet (1990s), there was no way to verify you were talking to the real server. Anyone could intercept traffic (man-in-the-middle). Certificates were invented to solve three problems:

1. **Authentication** — Prove "I am who I say I am"
2. **Encryption** — Scramble data so eavesdroppers can't read it
3. **Integrity** — Detect if data was tampered with in transit

### Timeline of PKI & TLS

| Year | Event |
|------|-------|
| 1976 | Diffie-Hellman key exchange invented (foundation of public-key crypto) |
| 1977 | RSA algorithm invented |
| 1988 | X.509 standard published (defines certificate format — still used today) |
| 1994 | Netscape creates SSL 1.0 (never released publicly) |
| 1995 | SSL 2.0 released, then SSL 3.0 |
| 1996 | VeriSign becomes dominant Certificate Authority |
| 1999 | TLS 1.0 replaces SSL (SSL is technically dead but the name stuck) |
| 2006 | TLS 1.1 |
| 2008 | TLS 1.2 (still widely used today) |
| 2011 | DigiNotar CA compromised — fake Google certs issued — watershed moment for CT |
| 2012+ | Venafi, certificate automation platforms emerge as cert volumes explode |
| 2015 | Let's Encrypt launches (free, automated DV certs) |
| 2017 | SHA-1 collision demonstrated (SHAttered) — SHA-1 officially dead |
| 2018 | TLS 1.3 (current standard — faster, more secure) |
| 2018 | Chrome requires Certificate Transparency for all public certs |
| 2020 | Max cert lifetime reduced to 398 days |
| 2024 | NIST finalizes post-quantum cryptography standards |
| 2025 | CA/Browser Forum votes to reduce max cert lifetime to 47 days by 2029 |

### Key Terminology

| Term | Definition |
|------|-----------|
| PKI | Public Key Infrastructure — the entire system of CAs, certs, policies, and procedures |
| X.509 | The standard format for digital certificates (version 3 is current) |
| CSR | Certificate Signing Request — what you send to a CA to get a cert |
| CN | Common Name — the primary identity in a cert (legacy, SANs are authoritative now) |
| SAN | Subject Alternative Name — the actual hostnames/IPs a cert covers |
| EKU | Extended Key Usage — what the cert is allowed to be used for |
| CRL | Certificate Revocation List — list of revoked cert serial numbers |
| OCSP | Online Certificate Status Protocol — real-time revocation checking |
| HSM | Hardware Security Module — tamper-proof hardware for key storage |
| PEM | Privacy Enhanced Mail — base64 text encoding for certs/keys |
| DER | Distinguished Encoding Rules — binary encoding for certs |
| PKCS#12/PFX | Format bundling private key + cert + chain (password-protected) |
| TLS | Transport Layer Security — the protocol that uses certificates |
| mTLS | Mutual TLS — both client and server present certificates |

---

## Part 2: How Certificates Work — The Crypto

### Public Key Infrastructure (PKI) — The Big Picture

```
                    Root CA (offline, in a vault)
                        |
                 Intermediate CA(s)
                   /          \
          Your Cert A       Your Cert B
```

**Key concepts:**

- **Private Key** — A secret you never share. Used to decrypt and sign.
- **Public Key** — Freely shared. Used to encrypt and verify signatures.
- **Certificate** — A public key + identity info (domain, org name) + a CA's signature proving it's legit.
- **Certificate Authority (CA)** — A trusted entity that signs certificates.
- **Chain of Trust** — Your cert is signed by an intermediate CA, which is signed by a root CA. Browsers/OS trust root CAs (pre-installed in trust stores).

### The TLS Handshake (TLS 1.3 — Current Standard)

```
CLIENT                                              SERVER
  |                                                    |
  |---- ClientHello ---------------------------------->|
  |     • TLS version: 1.3                             |
  |     • Random bytes (32 bytes)                      |
  |     • Supported cipher suites                      |
  |     • Key share (x25519 or P-256 public key)       |
  |     • SNI: api.fiserv.com (plaintext!)             |
  |                                                    |
  |<--- ServerHello -----------------------------------|
  |     • Selected cipher suite                        |
  |     • Server's key share                           |
  |                                                    |
  |<--- {EncryptedExtensions} -------------------------|
  |     (from here on, everything is encrypted)        |
  |                                                    |
  |<--- {Certificate} --------------------------------|
  |     • Server's leaf certificate                    |
  |     • Intermediate CA certificate(s)               |
  |     • (THIS IS YOUR .PFX's public cert)           |
  |                                                    |
  |<--- {CertificateVerify} --------------------------|
  |     • Server proves it owns the private key        |
  |     • Signs the handshake transcript               |
  |     • (THIS USES THE PRIVATE KEY FROM YOUR .PFX)  |
  |                                                    |
  |<--- {Finished} -----------------------------------|
  |                                                    |
  |  CLIENT VERIFICATION:                              |
  |  1. Is cert expired? NO ✓                          |
  |  2. Is cert revoked? NO ✓ (OCSP check)            |
  |  3. Does SAN contain hostname? YES ✓              |
  |  4. Is chain valid to a trusted root? YES ✓        |
  |  5. Is CertificateVerify signature valid? YES ✓    |
  |                                                    |
  |---- {Finished} ---------------------------------->|
  |                                                    |
  |==== APPLICATION DATA (encrypted) =================|
```

### TLS 1.2 vs TLS 1.3 Differences

| Aspect | TLS 1.2 | TLS 1.3 |
|--------|---------|---------|
| Handshake round trips | 2 | 1 (faster) |
| 0-RTT resumption | No | Yes (optional, with replay risk) |
| Key exchange | RSA or ECDHE | ECDHE only (forward secrecy mandatory) |
| Cipher suites | Many (including weak ones) | Only 5 strong AEAD ciphers |
| Handshake encryption | Partial (cert sent in clear) | Full (cert is encrypted) |
| Removed algorithms | Still allows CBC, SHA-1 | No CBC, no SHA-1, no RSA key exchange |
| Status | Still widely used | Current standard |

---

## Part 3: Certificate Types — Complete Classification

### By Entity (Who Holds It)

#### 1. Server Certificates

**Purpose:** Prove a server's identity to clients.

**Private key held by:** The server (IIS, Nginx, Tomcat, F5, etc.)

**EKU:** `Server Authentication (1.3.6.1.5.5.7.3.1)`

**Examples:**
- All WS, CW, DT, API certs at Fiserv
- Any HTTPS website
- Database server TLS cert
- SFTP/FTPS server cert

**What happens:** Client connects → server presents cert → client verifies.

---

#### 2. Client Certificates (User Certificates)

**Purpose:** Prove a client's identity TO a server (reverse direction).

**Private key held by:** The client (user's machine, browser, or application)

**EKU:** `Client Authentication (1.3.6.1.5.5.7.3.2)`

**Sub-types:**

**a) User/Person Certificates:**
- Issued TO a person (CN=John Smith, E=john.smith@fiserv.com)
- Stored in user's cert store or smart card
- Used for: VPN auth, smart card login, email signing, WiFi 802.1X
- Example: Employee's machine presents cert to VPN gateway

**b) Machine/Service Client Certificates:**
- Issued TO a machine or service (CN=apigee-proxy-01.fiserv.com)
- Used when SERVICE authenticates to ANOTHER service (mTLS)
- Example: Apigee presenting its identity to backend

---

#### 3. CA Certificates

**Purpose:** Sign other certificates. Establish chain of trust.

**Private key held by:** The CA (HSM, offline vault for root CAs)

**Basic Constraints:** `CA:TRUE`

**Key Usage:** `Certificate Sign, CRL Sign`

| Type | Location | Validity | Role |
|------|----------|----------|------|
| Root CA | Offline HSM in vault | 20-30 years | Trust anchor. Signs intermediates only. |
| Intermediate CA | Online HSM | 5-10 years | Signs end-entity certs daily |
| Policy CA | Varies | 10-15 years | Enforces specific policies |
| Cross-signing CA | Either | Varies | Bridges trust between PKI hierarchies |

---

#### 4. Code Signing Certificates

**Purpose:** Sign software to prove publisher identity and integrity.

**EKU:** `Code Signing (1.3.6.1.5.5.7.3.3)`

**Private key held by:** Software publisher (build system, HSM)

**What gets signed:** .exe, .dll, .msi, .jar, .apk, .ps1, NuGet packages, Docker images

**Example at Fiserv:**
```
Fiserv builds Clover POS software
Build system signs .exe with Fiserv's code signing cert
Merchant installs → Windows verifies → "Publisher: Fiserv, Inc." → trusted
If attacker modifies binary → signature invalid → blocked
```

**Sub-type: EV Code Signing:**
- Requires hardware token (USB HSM)
- Immediate SmartScreen reputation
- Required for Windows kernel-mode drivers
- More expensive ($400-700/year)

---

#### 5. Email/S-MIME Certificates

**Purpose:** Sign and/or encrypt emails.

**EKU:** `Email Protection (1.3.6.1.5.5.7.3.4)`

**Two functions:**
- **Signing:** Sender signs with private key → recipient verifies with public cert → proves authenticity and integrity
- **Encryption:** Sender encrypts with recipient's public cert → only recipient's private key can decrypt

**At Fiserv:** Executive communications, legal documents, sensitive financial data over email.

---

#### 6. Document Signing Certificates

**Purpose:** Digitally sign PDFs, Office documents.

**EKU:** `Document Signing` or custom OIDs

**Example:** Fiserv signs service agreements → Adobe shows "Signed by Fiserv, Inc. — Valid" → non-repudiation.

---

#### 7. Device / IoT Certificates

**Purpose:** Authenticate hardware devices.

**EKU:** `Client Authentication`

**Private key stored in:** TPM (Trusted Platform Module) or Secure Element on device

**Example at Fiserv:**
- Every Clover POS device has unique cert provisioned at factory
- Device connects to Fiserv backend → presents device cert
- Backend verifies legitimacy
- If device stolen → revoke that one cert → all others unaffected
- Scale: millions of devices = millions of certs

---

#### 8. Timestamping Certificates

**Purpose:** Prove a digital signature existed at a specific time.

**EKU:** `Time Stamping (1.3.6.1.5.5.7.3.8)`

**Why it matters:**
```
Your code signing cert expires Dec 31, 2026.
You signed software on June 1, 2026.

Without timestamp: After Dec 31, signature appears invalid
With timestamp: Proves "signed on June 1 when cert was valid" → valid forever
```

---

#### 9. OCSP Responder Certificates

**Purpose:** Sign OCSP responses (revocation status).

**EKU:** `OCSP Signing (1.3.6.1.5.5.7.3.9)`

---

#### 10. VPN Certificates (IPSec)

**Purpose:** Authenticate VPN endpoints for site-to-site or remote access VPN.

**Used in:** IKEv2 authentication, IPSec tunnel establishment.

**Example:** Fiserv data center ↔ partner bank data center site-to-site VPN, authenticated via certificates instead of pre-shared keys.

---

#### 11. WiFi / 802.1X Certificates

**Purpose:** Authenticate devices/users to the network.

**How it works:**
```
Device connects to corporate WiFi
→ RADIUS server requests client certificate
→ Device presents cert (from TPM or user store)
→ RADIUS verifies against internal CA
→ Network access granted (placed in correct VLAN)
```

---

#### 12. Smart Card / PIV Certificates

**Purpose:** Physical authentication token.

**Private key stored on:** Physical smart card or USB token.

**Used for:** Government/military/financial login, physical access control.

---

### By Validation Level (Public CAs Only)

| Level | Verified | Issuance Time | Cost | Use Case |
|-------|----------|---------------|------|----------|
| **DV** (Domain Validation) | Domain ownership only | Minutes | $0-50 | Dev/test, blogs, small sites |
| **OV** (Organization Validation) | Domain + org identity | 1-3 days | $50-200 | Business APIs, corporate sites |
| **EV** (Extended Validation) | Domain + extensive vetting | 1-2 weeks | $200-600 | Banking, finance (Fiserv), e-commerce |

**OV Verification Process:**
1. CA checks domain control (DNS TXT record or HTTP file)
2. CA verifies organization exists (D&B, government registries)
3. CA verifies requestor is authorized by the org (phone call to registered number)

**EV Verification Process:**
1. All OV checks PLUS:
2. Legal existence confirmed via government-issued documents
3. Physical address verified
4. Operational existence confirmed (3+ years or bank reference)
5. Phone verification to registered business number
6. Named individual confirmed as authorized signer

---

### By Scope / Coverage

| Type | Covers | Example | Limitation |
|------|--------|---------|-----------|
| **Single domain** | One exact hostname | `api.fiserv.com` | Only that name |
| **Wildcard** | All subdomains (one level) | `*.fiserv.com` | Not `sub.sub.fiserv.com`, not bare `fiserv.com` |
| **SAN / Multi-domain** | Multiple specific hostnames | `api.fiserv.com` + `portal.fiserv.com` | Only listed names, up to 100-250 SANs |
| **Wildcard SAN** | Combination wildcards + specific | `*.fiserv.com` + `*.api.fiserv.com` + `fiserv.com` | Most flexible, most expensive |

---

### By Issuer

| Issuer | Trust | Cost | Use at Fiserv |
|--------|-------|------|---------------|
| **Public CA** (DigiCert, Entrust, Let's Encrypt) | Globally trusted | $0-600/yr | External: API, partner-facing DT, public CW |
| **Internal CA** (Microsoft ADCS, Vault PKI) | Only machines you configure | Free | Internal: WS service-to-service, internal CW, DB |
| **Self-signed** | Nobody unless manually added | Free | Dev/test ONLY. Never production. |

---

### Summary Table — All Types

| Certificate Type | EKU | Private Key Holder | Purpose |
|-----------------|-----|-------------------|---------|
| Server | Server Authentication | Server | Prove server identity |
| Client (User) | Client Authentication | User/machine | Prove user identity |
| Client (Machine) | Client Authentication | Service/device | mTLS, service identity |
| Root CA | (CA:TRUE) | Root CA HSM | Trust anchor |
| Intermediate CA | (CA:TRUE) | Issuing CA HSM | Signs end-entity certs |
| Code Signing | Code Signing | Developer/build | Sign software |
| EV Code Signing | Code Signing | USB token/HSM | Sign drivers, high-trust |
| S/MIME | Email Protection | Email user | Sign/encrypt email |
| Document Signing | Document Signing | Signer | Sign PDFs/docs |
| Device/IoT | Client Authentication | Device TPM/SE | Authenticate hardware |
| Timestamping | Time Stamping | TSA service | Prove when signed |
| OCSP Responder | OCSP Signing | CA infra | Sign revocation status |
| VPN (IPSec) | (varies) | VPN endpoint | Tunnel authentication |
| WiFi (802.1X) | Client Authentication | Device/user | Network access |
| Smart Card/PIV | Client Auth + Logon | Physical card | Physical auth |

---

## Part 4: Certificate Formats

### Format Overview

| Format | Extension(s) | Contains | Encoding | Use Case |
|--------|-------------|----------|----------|----------|
| **PEM** | `.pem`, `.crt`, `.cer` | Public cert (optionally chain) | Base64 text | Linux, Apache, Nginx, Apigee truststores |
| **DER** | `.der`, `.cer` | Same as PEM but binary | Binary | Windows, Java sometimes |
| **PFX/PKCS#12** | `.pfx`, `.p12` | Private key + cert + chain (bundled) | Binary, password-protected | Windows/IIS, full identity deployment |
| **JKS** | `.jks` | Java-specific keystore | Binary | Java/Tomcat applications |
| **PKCS#7** | `.p7b`, `.p7c` | Cert chain only (no private key) | Base64 or binary | Distributing chains |
| **PKCS#8** | `.key` | Private key only | PEM or DER | Standalone key files |

### PFX File — What's Inside (Critical for Your Work)

```
┌─────────────────────────────────────────────────────┐
│                    .PFX FILE                          │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │ PRIVATE KEY                                    │ │
│  │ • The secret half of the key pair              │ │
│  │ • Used to decrypt and create signatures        │ │
│  │ • NEVER leaves the server it's installed on    │ │
│  │ • Proves ownership during TLS handshake        │ │
│  │ • Encrypted with the PFX password              │ │
│  └───────────────────────────────────────────────┘ │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │ PUBLIC CERTIFICATE (leaf/end-entity)           │ │
│  │ • Contains the public key + identity info      │ │
│  │ • Contains the CA's signature                  │ │
│  │ • Sent to clients during TLS handshake         │ │
│  │ • Safe to share with anyone                    │ │
│  └───────────────────────────────────────────────┘ │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │ INTERMEDIATE CA CERTIFICATE(S)                 │ │
│  │ • The cert(s) that signed YOUR cert            │ │
│  │ • Needed to build chain to root                │ │
│  │ • May be 1, 2, or 3 intermediates              │ │
│  └───────────────────────────────────────────────┘ │
│                                                     │
│  PASSWORD PROTECTION:                               │
│  • Entire PFX encrypted with a password            │
│  • Needed to import anywhere                       │
│  • Store in secrets vault (CyberArk, etc.)         │
└─────────────────────────────────────────────────────┘
```

### .CRT File — What's Inside

```
┌─────────────────────────────────────────────────────┐
│                    .CRT FILE                          │
│                                                     │
│  Contains ONLY:                                     │
│  • The public certificate (no private key!)         │
│  • Possibly the intermediate CA cert(s)             │
│                                                     │
│  Purpose in a TRUSTSTORE:                           │
│  • Tells a system "trust certificates signed by     │
│    this CA" or "trust this specific server"         │
│                                                     │
│  SAFE TO SHARE — no secret material                 │
└─────────────────────────────────────────────────────┘
```

### The Key Insight

```
.pfx = "I AM this entity" (identity — has private key — KEEP SECRET)
.crt = "I TRUST this entity" (trust — public only — safe to share)

KEYSTORE   = where you put YOUR .pfx (your identity)
TRUSTSTORE = where you put OTHERS' .crt (who you trust)
```

### Complete Conversion Commands

```bash
# ---- PEM/CRT <-> DER ----
openssl x509 -in cert.pem -outform DER -out cert.der
openssl x509 -in cert.der -inform DER -outform PEM -out cert.pem

# ---- PEM -> PFX (PKCS#12) ----
openssl pkcs12 -export -out cert.pfx \
  -inkey private.key -in cert.crt -certfile chain.crt \
  -password pass:YourPassword

# ---- PFX -> separate files ----
# Private key only:
openssl pkcs12 -in cert.pfx -nocerts -out key.pem -nodes -passin pass:PfxPass
# Public cert only:
openssl pkcs12 -in cert.pfx -clcerts -nokeys -out cert.crt -passin pass:PfxPass
# CA chain only:
openssl pkcs12 -in cert.pfx -cacerts -nokeys -out chain.crt -passin pass:PfxPass
# Everything (key + cert + chain):
openssl pkcs12 -in cert.pfx -out all.pem -nodes -passin pass:PfxPass

# ---- PEM -> PKCS#7 ----
openssl crl2pkcs7 -nocrl -certfile cert.crt -certfile chain.crt -out cert.p7b

# ---- PKCS#7 -> PEM ----
openssl pkcs7 -in cert.p7b -print_certs -out certs.pem

# ---- PEM -> JKS (Java KeyStore) ----
# Step 1: Create PFX
openssl pkcs12 -export -in cert.crt -inkey key.pem -certfile chain.crt -out temp.pfx
# Step 2: Import into JKS
keytool -importkeystore -srckeystore temp.pfx -srcstoretype PKCS12 \
  -destkeystore keystore.jks -deststoretype JKS

# ---- JKS -> PFX ----
keytool -importkeystore -srckeystore keystore.jks -srcstoretype JKS \
  -destkeystore cert.pfx -deststoretype PKCS12

# ---- Verify key matches cert ----
openssl x509 -noout -modulus -in cert.crt | openssl md5
openssl rsa -noout -modulus -in key.pem | openssl md5
# Both hashes MUST be identical

# ---- Legacy PFX (for old systems) ----
openssl pkcs12 -export -legacy -descert -in cert.crt -inkey key.pem -out legacy.pfx
```

---

## Part 5: Certificate Fields — Anatomy

### Complete X.509v3 Certificate Structure

```
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 0a:01:41:42:00:00:01:53:85:73:6a:0b
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C=US, O=DigiCert Inc, CN=DigiCert SHA2 Extended Validation Server CA
        Validity:
            Not Before: Nov 28 00:00:00 2025 GMT
            Not After : Nov 27 23:59:59 2026 GMT
        Subject: businessCategory=Private, serialNumber=1234567,
                 C=US, ST=Wisconsin, L=Brookfield,
                 O=Fiserv Inc, CN=api.fiserv.com
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                RSA Public-Key: (2048 bit)
                Modulus: 00:b5:7a:...
                Exponent: 65537 (0x10001)
        X509v3 extensions:
            X509v3 Subject Alternative Name:
                DNS:api.fiserv.com
                DNS:api-dr.fiserv.com
            X509v3 Key Usage: critical
                Digital Signature, Key Encipherment
            X509v3 Extended Key Usage:
                TLS Web Server Authentication, TLS Web Client Authentication
            X509v3 Basic Constraints: critical
                CA:FALSE
            X509v3 CRL Distribution Points:
                URI:http://crl3.digicert.com/sha2-ev-server-g2.crl
            Authority Information Access:
                OCSP - URI:http://ocsp.digicert.com
                CA Issuers - URI:http://cacerts.digicert.com/DigiCertSHA2...
            X509v3 Certificate Policies:
                Policy: 2.16.840.1.114412.2.1 (EV policy OID)
            X509v3 Subject Key Identifier:
                A1:2B:3C:...
            X509v3 Authority Key Identifier:
                keyid:3D:D3:50:...
    Signature Algorithm: sha256WithRSAEncryption
         45:e5:6a:...
```

### Every Field Explained

| Field | Meaning | Why It Matters |
|-------|---------|----------------|
| **Version** | Always v3 for modern | v1/v2 lack extensions — reject |
| **Serial Number** | Unique ID from CA | Used for revocation lookups |
| **Signature Algorithm** | How CA signed it | `sha256WithRSA` = good; `sha1` = DEAD |
| **Issuer** | Who signed this cert | Must chain to trusted root |
| **Not Before / Not After** | Validity window | Clock skew causes "expired" errors |
| **Subject** | Cert holder identity | `CN` is legacy; SANs are what clients check |
| **Public Key** | RSA/ECDSA public key | 2048-bit RSA minimum; ECDSA P-256 preferred |
| **SAN** | Actual hostnames/IPs | **What browsers/clients check**. Can include wildcards. |
| **Key Usage** | Allowed operations | `Digital Signature` for TLS, `Key Encipherment` for RSA |
| **Extended Key Usage** | Purpose of cert | `serverAuth`, `clientAuth`, `codeSigning` |
| **Basic Constraints** | CA or end-entity? | `CA:TRUE` = can sign other certs. Leaf = `CA:FALSE` |
| **CRL Distribution Points** | Where to check revocation | URL for Certificate Revocation List |
| **OCSP** | Real-time revocation | More efficient than CRL |
| **Authority Key Identifier** | Links to issuer's key | Helps build chain |
| **Subject Key Identifier** | This cert's key fingerprint | Referenced by child certs |

### How to Identify Certificate Type from Fields

```bash
# Check Extended Key Usage (tells you the type)
openssl x509 -in cert.crt -noout -text | grep -A3 "Extended Key Usage"

# Server cert:     "TLS Web Server Authentication"
# Client cert:     "TLS Web Client Authentication"
# Both (mTLS):     "TLS Web Server Authentication, TLS Web Client Authentication"
# Code signing:    "Code Signing"
# Email:           "E-mail Protection"
# Timestamping:    "Time Stamping"

# Check if it's a CA cert
openssl x509 -in cert.crt -noout -text | grep -A1 "Basic Constraints"
# CA:TRUE = CA certificate
# CA:FALSE = end-entity certificate
```

---

## Part 6: Chain of Trust

### The Three Tiers

```
┌─────────────────────────────────────────────────────────┐
│                      ROOT CA                             │
│  • Self-signed (signs its own certificate)              │
│  • Private key stored OFFLINE in HSMs in vaults         │
│  • Validity: 20-30 years                                │
│  • Only signs intermediate CA certs                     │
│  • If compromised → entire PKI collapses                │
└──────────────────────┬──────────────────────────────────┘
                       | signs
┌──────────────────────▼──────────────────────────────────┐
│                 INTERMEDIATE CA                           │
│  • Signed by Root CA                                    │
│  • Private key online but in HSMs                       │
│  • Validity: 5-10 years                                 │
│  • Does day-to-day signing of end-entity certs          │
│  • Can be revoked without destroying entire PKI         │
└──────────────────────┬──────────────────────────────────┘
                       | signs
┌──────────────────────▼──────────────────────────────────┐
│               END-ENTITY CERTIFICATE (leaf)              │
│  • YOUR certificate (api.fiserv.com)                    │
│  • Cannot sign other certificates                       │
│  • Validity: 90 days to 398 days (shrinking)            │
│  • This is what your server presents to clients         │
└─────────────────────────────────────────────────────────┘
```

### Chain Validation Process

```
Step 1: Client receives server's leaf cert
Step 2: Client checks — who signed this leaf? → Intermediate CA
Step 3: Client finds Intermediate CA cert (server SHOULD send it)
Step 4: Client checks — who signed the intermediate? → Root CA
Step 5: Client checks — is Root CA in my trust store? → YES
Step 6: Chain is valid ✓
```

### What Can Go Wrong

| Problem | Symptom | Fix |
|---------|---------|-----|
| Incomplete chain | "Unable to verify" | Configure server to send full chain |
| Wrong intermediate | Trust fails on some clients | Match intermediate to signing CA |
| Expired intermediate | Sudden failures | Get renewed intermediate from CA |
| Root not trusted | Works in Chrome, fails in Java | Add root to client's trust store |
| Self-signed in chain | Some clients reject | Remove self-signed; use proper CA |
| Chain too long | Performance issues | Use shortest valid chain path |

### Server Chain Configuration Rules

- **Always send leaf first** — everything expects this
- **Send intermediates in order** — leaf → intermediate1 → intermediate2
- **Do NOT send the root** — clients already have it (wastes bandwidth)

### Cross-Signing

When a new CA's root isn't in all trust stores, an established root cross-signs it:

```
Old Trusted Root ---signs---> New CA's Intermediate <---signs--- New CA's Root
                                     |
                                   signs end-entity certs

Old clients: trust via Old Root path
New clients: trust via New Root path
```

Real example: Let's Encrypt's ISRG Root X1 was cross-signed by IdenTrust's DST Root CA X3 until it gained wide trust store inclusion.

---

## Part 7: Certificate Authorities

### How Trust Works

Trust in CAs is **configured, not inherent**. Your OS/browser ships with ~150 trusted root CAs, curated by:

- **Microsoft** — Windows trust store (Microsoft Trusted Root Program)
- **Apple** — macOS/iOS trust store
- **Mozilla** — Firefox NSS trust store (independent)
- **Google** — Chrome Root Store (relatively new, separate from OS)
- **Oracle/OpenJDK** — Java cacerts keystore

A CA trusted by Windows may not be trusted by Firefox. This matters for troubleshooting.

### Major Public CAs

| CA | Market Share | Strengths | Common at Fiserv? |
|----|-------------|-----------|-------------------|
| DigiCert | ~25% | Enterprise standard, fast issuance, great support | Very likely |
| Entrust | ~10% | Strong government/financial focus | Very likely |
| Sectigo (Comodo) | ~15% | Price leader, high volume | Possible |
| GlobalSign | ~8% | European presence, IoT focus | Possible |
| Let's Encrypt | ~30%+ (by volume) | Free, automated, DV only | Internal/dev only |
| GoDaddy | ~5% | Small business | Unlikely |

### Internal CAs

| Platform | Type | Use at Fiserv |
|----------|------|---------------|
| Microsoft ADCS | On-prem, Windows-integrated | Internal server certs, user certs, WiFi |
| HashiCorp Vault PKI | Cloud-native, dynamic short-lived | Kubernetes, microservices |
| EJBCA | Open source, full CA | Alternative to ADCS |
| Smallstep | Modern, lightweight | Developer-friendly internal CA |
| AWS Private CA | AWS-native | Cloud workloads |

### CAA Records (DNS-based CA Authorization)

```dns
; Only allow DigiCert and Entrust to issue certs for fiserv.com
fiserv.com.  IN  CAA  0 issue "digicert.com"
fiserv.com.  IN  CAA  0 issue "entrust.net"
fiserv.com.  IN  CAA  0 iodef "mailto:security@fiserv.com"

; Only DigiCert can issue wildcards
fiserv.com.  IN  CAA  0 issuewild "digicert.com"
```

CAs are **required** to check CAA before issuance. Every domain should have CAA records.

---

## Part 8: Revocation

### Three Mechanisms

**1. CRL (Certificate Revocation List)**
```
CA publishes full list of revoked serial numbers at a URL.
Client downloads entire list and checks.

Problems:
- Lists get huge (millions of entries)
- Cached for hours/days → stale
- If CRL server is down → most clients SKIP the check (fail-open!)
```

**2. OCSP (Online Certificate Status Protocol)**
```
Client sends cert serial to OCSP responder.
Responder replies: GOOD / REVOKED / UNKNOWN

Better: single cert lookup, real-time.
Problems:
- Privacy leak (CA sees every site you visit)
- Extra round-trip latency
- If responder is down → fail-open
```

**3. OCSP Stapling (best current solution)**
```
SERVER fetches its own OCSP response from CA periodically.
Server "staples" signed response to TLS handshake.

Benefits:
- No privacy leak
- No extra latency
- Signed by CA (server can't forge it)
Limitation:
- Server must support and configure it
- Short-lived stapled response needs refresh
```

**4. The Future: Short-Lived Certificates**

Industry moving toward certs so short-lived (hours/days) that revocation is unnecessary. If compromised, cert expires before meaningful attack.

### What Architects Must Know

> Revocation is PKI's biggest weakness. Chrome disabled CRL/OCSP checks entirely (uses CRLSets instead). Firefox still checks OCSP for EV. A revoked cert may still be accepted by many clients. The only reliable mitigation is short lifetimes + fast rotation.

---

## Part 9: Certificate Lifecycle

```
 Request → Approval → Issuance → Installation → Monitoring → Renewal/Revocation
    |          |           |            |             |              |
    v          v           v            v             v              v
 CSR       Policy      CA signs     Deploy to     Track         Before expiry:
 generated  check      the cert    servers/      expiry         repeat process
                                   gateways      dates
```

### Stage 1: Request

**Information needed:**
- Common Name (CN): api.fiserv.com
- SANs: api.fiserv.com, api-dr.fiserv.com
- Organization: Fiserv, Inc.
- Key Algorithm: RSA 2048 or ECDSA P-256
- Certificate Type: API / DT / CW / WS
- Environment: Production / Non-Production
- Business Owner + Technical Contact

### Stage 2: Approval

Policy validation in Venafi:
- Is the domain allowed?
- Is the key size acceptable?
- Is the CA approved for this folder?
- Does the requestor have permission?

### Stage 3: Issuance

1. Venafi generates CSR (key pair + identity info)
2. Private key stored encrypted in Venafi's HSM-backed database
3. CSR submitted to configured CA
4. CA validates (DV/OV/EV)
5. CA signs and returns certificate
6. Venafi stores complete cert alongside private key

### Stage 4: Deployment

Depends on cert type (see Part 10 for Fiserv-specific details).

### Stage 5: Monitoring

- Alert at 60, 30, 14, 7, 3, 1 days before expiry
- Monitor full chain (not just leaf)
- CT log monitoring for unauthorized issuance

### Stage 6: Renewal

**Renewal vs Re-Key vs Re-Issue:**

| Operation | New Keys? | Purpose |
|-----------|-----------|---------|
| Renewal | No (same keys) | Extend validity. Less secure. Some CAs don't support. |
| Re-Key | Yes (new keys) | **Best practice.** New keys + new cert. |
| Re-Issue | No | Fix details (add SAN, fix typo) without new keys |

**Best practice: Always re-key during renewal.**

---

## Part 10: Fiserv-Specific Cert Types

### Naming Convention Summary

| Suffix | Meaning | Format Needed | Destination |
|--------|---------|---------------|-------------|
| **API** | Application Programming Interface | `.pfx` + `.crt` | Backend server + Apigee gateway |
| **DT** | Data Transfer | `.pfx` only | MFT/SFTP/MQ server |
| **CW** | Corporate Web / Client Web | `.pfx` only | Web server (IIS/Tomcat/Nginx) |
| **WS** | Web Service | `.pfx` only | App server (IIS/WCF/REST) |
| **SAN** | Subject Alternative Name | depends | Multi-hostname cert (structure, not use case) |

### API Certificates — Detailed

**What they protect:** Services exposed through an API gateway (Apigee).

**Why two formats:**
```
┌──────────────┐        ┌─────────────────────┐        ┌─────────────────┐
│   API        │  TLS   │     API Gateway      │  TLS   │  Backend API    │
│   Consumer   │───────>│     (Apigee)         │───────>│  Server         │
└──────────────┘        └─────────────────────┘        └─────────────────┘
                              |         |
                         Keystore   Truststore
                         (.pfx)     (.crt)
```

- **.pfx** → Apigee keystore (Apigee's identity when presenting to consumers) AND/OR backend server
- **.crt** → Apigee truststore (so Apigee can verify the backend's cert)

**Fiserv examples:**
- `api-payments.fiserv.com` — Card payment processing APIs
- `api-accounts.fiserv.com` — Account management APIs
- `api-transfers.fiserv.com` — Money transfer APIs

**Impact if expired:**
- All external API calls fail
- Every fintech partner, bank digital channel affected
- Millions of end users impacted
- Financial: millions/hour in lost fees + SLA penalties

---

### DT Certificates — Detailed

**What they protect:** Batch file transfers — ACH, settlement, check images, regulatory filings.

**Common systems:** SFTP servers, IBM Sterling, GoAnywhere, Connect:Direct, MQ.

**Why only .pfx:** No gateway in between. Server terminates TLS directly.

**Fiserv examples:**
- `sftp-ach.fiserv.com` — ACH batch file intake
- `mft-settlement.fiserv.com` — Card settlement with Visa/MC
- `dt-fedline.fiserv.com` — Federal Reserve connection

**Impact if expired:**
- ACH files don't process → payroll fails for thousands
- Card settlement delayed → merchants don't get paid
- Fed connections fail → wire transfers stop
- Regulatory filings miss deadlines → compliance violations

---

### CW Certificates — Detailed

**What they protect:** Web portals — client-facing dashboards, internal tools, admin consoles.

**Why only .pfx:** Direct web server access, no gateway intermediary.

**Fiserv examples:**
- `portal.fiserv.com` — Client bank admin portal
- `merchants.fiserv.com` / `dashboard.clover.com` — Merchant portal
- `grafana.internal.fiserv.com` — Internal monitoring (internal CA)

**Impact if expired:**
- Bank employees can't access systems → operations halt
- Merchants can't view transactions or respond to chargebacks
- Internal staff can't monitor systems → blind during incidents

---

### WS Certificates — Detailed

**What they protect:** Backend web services — SOAP/WCF/REST services doing actual transaction processing.

**Why only .pfx:** Direct service-to-service communication, no gateway.

**Fiserv examples:**
- `auth-ws.fiserv.com` — Card authorization (approve/decline)
- `core-ws.fiserv.com` — Core banking operations
- `fraud-scoring.internal.fiserv.com` — Real-time fraud detection

**Impact if expired:**
- Card authorization service down → ALL card transactions fail nationwide
- Core banking down → banks can't process anything
- Fraud service down → either block all transactions OR allow fraud through

**Critical note for WS certs:** Many SOAP/WCF clients hardcode the cert thumbprint. When you renew (new thumbprint), all clients must update config. This requires coordinated change management.

---

### SAN Certificates — Detailed

**What it means:** A cert covering multiple hostnames (structure, not use case).

```
X509v3 Subject Alternative Name:
    DNS:api.fiserv.com
    DNS:api-dr.fiserv.com
    DNS:api-staging.fiserv.com
    IP Address:10.0.1.50
```

**SAN vs Wildcard:**

| | SAN | Wildcard |
|---|---|---|
| Covers | Only explicitly listed names | Any subdomain at one level |
| Cross-domain | Yes (fiserv.com + fiserv.co.uk) | No (one base domain) |
| Security | Smaller blast radius | One compromised key = all subdomains |
| Add names | Requires re-issuance | N/A (covers all) |
| Best for | Specific known hostnames | Dynamic/many subdomains |

---

## Part 11: Deployment Targets

### Windows Server (IIS) — WS/CW Certs

```powershell
# Import PFX
$password = ConvertTo-SecureString "P@ssw0rd!" -AsPlainText -Force
$cert = Import-PfxCertificate -FilePath "C:\certs\ws-server.pfx" `
  -CertStoreLocation Cert:\LocalMachine\My -Password $password

# Bind to IIS site
New-WebBinding -Name "PaymentService" -Protocol "https" -Port 443 -HostHeader "ws.fiserv.com" -SslFlags 1
$binding = Get-WebBinding -Name "PaymentService" -Protocol "https"
$binding.AddSslCertificate($cert.Thumbprint, "My")
```

### Apigee — API Certs

```bash
# Create keystore and upload PFX
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores" -d '{"name":"api-ks-2026"}'
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores/api-ks-2026/aliases?alias=api-cert&format=pkcs12&password=Pass" \
  -F "file=@api.pfx"

# Upload CRT to truststore
curl -X POST "$APIGEE/v1/o/$ORG/e/$ENV/keystores/api-ts-2026/certs?alias=backend-ca" \
  -H "Content-Type: application/x-pem-file" --data-binary @backend-ca.crt
```

### F5 BIG-IP — Any Cert Type

```bash
# Import PFX
tmsh install sys crypto pkcs12 api-cert-2026 from-local-file /var/tmp/api.pfx passphrase "Pass"

# Create SSL profile
tmsh create ltm profile client-ssl api-ssl cert api-cert-2026.crt key api-cert-2026.key \
  chain digicert-intermediate.crt ciphers 'ECDHE+AESGCM'

# Associate with virtual server
tmsh modify ltm virtual VS_API profiles add { api-ssl { context clientside } }
```

### Linux (Nginx/Apache) — Extract from PFX First

```bash
# Extract from PFX
openssl pkcs12 -in server.pfx -nocerts -out /etc/ssl/private/server.key -nodes
openssl pkcs12 -in server.pfx -clcerts -nokeys -out /etc/ssl/certs/server.crt
openssl pkcs12 -in server.pfx -cacerts -nokeys -out /etc/ssl/certs/chain.crt
cat /etc/ssl/certs/server.crt /etc/ssl/certs/chain.crt > /etc/ssl/certs/fullchain.crt

# Nginx config
# ssl_certificate /etc/ssl/certs/fullchain.crt;
# ssl_certificate_key /etc/ssl/private/server.key;
```

---

## Part 12: Mutual TLS (mTLS)

### Standard TLS vs mTLS

```
Standard TLS (one-way):
  Client <---- Server presents cert
  Client verifies server. Server does NOT verify client.

Mutual TLS (two-way):
  Client <---- Server presents cert
  Client ----> Client presents cert
  BOTH sides verify each other. No passwords/tokens needed.
```

### Where mTLS Is Used at Fiserv

| Use Case | Why mTLS |
|----------|----------|
| Apigee → backend services | Verify Apigee is the real caller |
| Service-to-service (microservices) | Zero-trust internal communication |
| Partner bank connections | Strong mutual authentication |
| Card network connections (Visa/MC) | Regulatory requirement |
| FedNow / Federal Reserve | Federal mandate |

### How mTLS Works with Your Certs

```
Apigee Keystore:   .pfx (Apigee's CLIENT identity when connecting to backend)
Apigee Truststore: .crt (CA certs to verify backend's SERVER cert)
Backend Keystore:  .pfx (backend's SERVER identity)
Backend Truststore: CA cert to verify Apigee's CLIENT cert
```

---

## Part 13: Pinning & Transparency

### Certificate Transparency (CT)

**Problem solved:** Before CT, a rogue CA could issue a fake cert for google.com and nobody would know.

**How it works:**
1. CA submits cert to public, append-only CT log servers before issuance
2. Log returns SCT (Signed Certificate Timestamp) — proof it was logged
3. Chrome requires SCTs for all publicly trusted certs (since 2018)
4. Anyone can monitor CT logs for unauthorized certs for their domain

**Monitoring tools:** crt.sh, Facebook CT Monitor, Certspotter

**Action for Fiserv:** Monitor CT logs for `*.fiserv.com` — if unknown cert appears, investigate immediately.

### Certificate Pinning

**What it is:** Hardcoding which specific cert/key a client should accept.

**Status:**
- HPKP (HTTP header pinning): **DEPRECATED** — Chrome removed 2018
- App-level pinning: Still used in mobile banking apps
- DANE/TLSA (DNS pinning): Rarely used (requires DNSSEC)

**When pinning still makes sense:**
- Mobile apps connecting to your own API
- IoT devices connecting to specific backend
- High-security internal services

---

## Part 14: Cryptographic Algorithms

### Key Algorithms

| Algorithm | Key Size | Security | Speed | Status |
|-----------|----------|----------|-------|--------|
| RSA 1024 | 1024 bit | ~80 bit | Fast | **BROKEN — never use** |
| RSA 2048 | 2048 bit | ~112 bit | Medium | Minimum acceptable |
| RSA 3072 | 3072 bit | ~128 bit | Slower | NIST recommends 2031+ |
| RSA 4096 | 4096 bit | ~140 bit | Slow | Some compliance requires |
| ECDSA P-256 | 256 bit | ~128 bit | Fast | **Recommended.** Same security as RSA 3072 at fraction of size |
| ECDSA P-384 | 384 bit | ~192 bit | Fast | Government/high-security |
| Ed25519 | 256 bit | ~128 bit | Fastest | SSH keys. Not yet common in TLS certs |

### Signature Algorithms

| Algorithm | Status |
|-----------|--------|
| MD5 | **BROKEN since 2008. Reject.** |
| SHA-1 | **BROKEN since 2017. Browsers reject.** |
| SHA-256 (SHA-2) | **Current standard. Use this.** |
| SHA-384 | Used with ECDSA P-384 |
| SHA-512 | Available but SHA-256 is sufficient |

### Cipher Suites (TLS 1.3)

Only 5 cipher suites exist in TLS 1.3 (all strong):
- `TLS_AES_256_GCM_SHA384`
- `TLS_AES_128_GCM_SHA256`
- `TLS_CHACHA20_POLY1305_SHA256`
- `TLS_AES_128_CCM_SHA256`
- `TLS_AES_128_CCM_8_SHA256`

### Recommended TLS 1.2 Cipher Suite Order

```
ECDHE-ECDSA-AES256-GCM-SHA384
ECDHE-RSA-AES256-GCM-SHA384
ECDHE-ECDSA-AES128-GCM-SHA256
ECDHE-RSA-AES128-GCM-SHA256
ECDHE-ECDSA-CHACHA20-POLY1305
ECDHE-RSA-CHACHA20-POLY1305
```

Requirements: ECDHE (forward secrecy) + AEAD (GCM or ChaCha20). No CBC, no RC4, no 3DES.

---

## Part 15: Post-Quantum Cryptography

### The Threat

Quantum computers running Shor's algorithm can break RSA and ECDSA. Timeline: potentially 2030-2040.

**Current concern:** "Harvest now, decrypt later" — adversaries record encrypted traffic today to decrypt later.

### NIST Post-Quantum Standards (Finalized 2024)

| Standard | Replaces | Use |
|----------|----------|-----|
| ML-KEM (CRYSTALS-Kyber) | ECDHE key exchange | Key encapsulation in TLS |
| ML-DSA (CRYSTALS-Dilithium) | RSA/ECDSA signatures | Signing certificates |
| SLH-DSA (SPHINCS+) | (backup) | Stateless hash-based signatures |

### What to Do Now

1. Inventory all algorithms in use
2. Ensure nothing uses RSA < 2048 or SHA-1
3. Track your CA's post-quantum roadmap
4. Plan for crypto agility (ability to swap algorithms)
5. Chrome/Firefox already support hybrid key exchange (X25519Kyber768)

---

## Part 16: Attacks on Certificates

| Attack | Impact | Defense |
|--------|--------|---------|
| **Private key compromise** | Attacker impersonates server | HSMs, strict permissions, short lifetimes |
| **CA compromise** | Attacker issues certs for ANY domain | CT logs, CAA records, monitoring |
| **MitM with rogue cert** | Intercept all traffic | HSTS, CT, DNSSEC, cert pinning (mobile) |
| **Weak algorithm exploitation** | Forge certificates | SHA-256+ only, RSA 2048+ / ECDSA |
| **Expired cert exploitation** | Users trained to ignore warnings | Auto-renewal, monitoring, NEVER click through |
| **Wildcard over-scoping** | One server compromised = all subdomains | Limit wildcard use, separate certs per env |
| **SSL stripping** | Downgrade HTTPS to HTTP | HSTS + preload list |
| **BGP hijack + cert issuance** | Get legitimate DV cert for your domain | CAA records, multi-perspective validation |
| **Compromised intermediate** | Mint arbitrary trusted certs | HSMs, name constraints, CT, audits |
| **Time-based attacks** | Accept expired/not-yet-valid certs | NTP authentication, clock monitoring |
| **Thumbprint pinning exploit** | Denial of service after cert rotation | Trust by CA, not by thumbprint |

---

## Part 17: Industry Standards & Compliance

### PCI DSS v4.0

- **Req 4.2.1:** Strong crypto and TLS 1.2+ for PAN in transit
- **Req 4.2.1.1:** Certificates confirmed valid and not expired/revoked
- **Penalty:** $5,000-$100,000/month, loss of processing rights

### CA/Browser Forum Lifetime Reduction

| Date | Max Lifetime | Max DCV Reuse |
|------|-------------|---------------|
| Before March 2026 | 398 days | 398 days |
| March 2026 | 200 days | 200 days |
| March 2027 | 100 days | 100 days |
| March 2029 | 47 days | 10 days |

**This is the strongest argument for automation.**

### Other Regulations

| Standard | Certificate Requirement |
|----------|----------------------|
| FFIEC | Encryption in transit, cert management processes, monitoring |
| GLBA | "Appropriate technical measures" — TLS is baseline |
| SOC 2 | CC6.1 (access), CC6.6 (encryption), CC7.2 (monitoring) |
| NACHA | Commercially reasonable security for ACH |
| Card Networks | Encryption for all cardholder data, specific CA requirements |

---

## Part 18: Venafi & Certificate Management

### Venafi TPP Architecture

```
Policy Tree:
\VED\Policy\
    ├── Production\
    │   ├── API\           ← API certs
    │   ├── WebServers\    ← WS certs
    │   ├── DataTransfer\  ← DT certs
    │   └── CorporateWeb\  ← CW certs
    └── Non-Production\
```

Each folder enforces: allowed CAs, key sizes, domains, approvers, auto-renewal.

### Key Venafi Operations

| Operation | Description |
|-----------|-------------|
| Enrollment | Request new cert (CSR → CA → store) |
| Renewal | Re-issue before expiry (re-key recommended) |
| Revocation | Invalidate compromised cert |
| Provisioning | Push cert to target systems |
| Retrieval | Download in desired format (PFX, PEM, JKS) |
| Discovery | Scan network for unknown certs |

### Alternative Platforms

| Platform | Strengths |
|----------|-----------|
| Venafi TPP / TLS Protect Cloud | Most mature, deep enterprise integration |
| Keyfactor | Strong Microsoft CA integration |
| AppViewX | Good multi-CA support |
| DigiCert CertCentral | Integrated issuance + management |
| HashiCorp Vault PKI | Dynamic short-lived certs, open source |
| cert-manager (K8s) | Kubernetes-native lifecycle |
| Let's Encrypt + certbot | Free automated DV certs |

---

## Part 19: Automation

### Essential OpenSSL Commands

```bash
# View cert details
openssl x509 -in cert.crt -text -noout

# Check expiry
openssl x509 -in cert.crt -noout -enddate

# View what a server presents
openssl s_client -connect host:443 -servername host -showcerts

# Check chain validity
openssl verify -CAfile chain.pem -untrusted intermediate.pem server.crt

# Check OCSP status
openssl ocsp -issuer intermediate.crt -cert server.crt -url http://ocsp.digicert.com

# Test specific TLS version
openssl s_client -connect host:443 -tls1_2
openssl s_client -connect host:443 -tls1_3

# Compare key and cert (must match)
openssl x509 -noout -modulus -in cert.crt | openssl md5
openssl rsa -noout -modulus -in key.pem | openssl md5
```

### Windows PowerShell Commands

```powershell
# List expiring certs
Get-ChildItem Cert:\LocalMachine\My |
  Where-Object { $_.NotAfter -lt (Get-Date).AddDays(30) } |
  Select-Object Subject, Thumbprint, NotAfter

# Import PFX
Import-PfxCertificate -FilePath "cert.pfx" -CertStoreLocation Cert:\LocalMachine\My `
  -Password (ConvertTo-SecureString "pass" -AsPlainText -Force)

# Check IIS bindings
Get-WebBinding -Protocol https

# Remote cert check
$req = [Net.HttpWebRequest]::Create("https://api.fiserv.com")
$req.GetResponse() | Out-Null
$req.ServicePoint.Certificate.GetExpirationDateString()
```

---

## Part 20: Troubleshooting

### Quick Decision Tree

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| "Certificate expired" | Leaf or intermediate expired | Renew and deploy |
| "Certificate not yet valid" | Server clock ahead, or cert deployed too early | Fix NTP or wait |
| "Unable to verify" | Missing intermediate in chain | Add intermediate to server config |
| "Unknown CA" | Root CA not in client trust store | Add CA to trust store or use trusted CA |
| "Hostname mismatch" | Hostname not in SAN | Re-issue with correct SANs |
| "Handshake failure" | TLS version or cipher mismatch | Align TLS/cipher config |
| "Certificate revoked" | CA revoked it | Issue new cert |
| "Key doesn't match" | Wrong key paired with cert | Find matching key or re-issue |
| "PFX import fails" | Wrong password or incompatible format | Check password or re-export with -legacy |

### Key Diagnostic Commands

```bash
# What cert is the server showing?
openssl s_client -connect host:443 -servername host 2>/dev/null | \
  openssl x509 -noout -subject -issuer -dates -fingerprint

# Is the chain complete?
openssl s_client -connect host:443 -showcerts 2>/dev/null | grep -E "s:|i:|depth"

# What TLS version/cipher was negotiated?
openssl s_client -connect host:443 2>/dev/null | grep -E "Protocol|Cipher"

# Batch check multiple servers
for host in api.fiserv.com portal.fiserv.com sftp.fiserv.com; do
  expiry=$(echo | openssl s_client -connect ${host}:443 -servername ${host} 2>/dev/null | \
    openssl x509 -noout -enddate 2>/dev/null | cut -d= -f2)
  echo "${host}: ${expiry:-FAILED}"
done
```

---

## Part 21: Best Practices

### Key Management
- All CA keys in FIPS 140-2 Level 3+ HSMs
- End-entity keys generated on target, never transported
- PFX passwords in secrets vault (never email/chat/tickets)
- Private keys never transmitted insecurely

### Lifecycle
- Auto-renewal at T-60 days minimum
- Alert at 60, 30, 14, 7, 3, 1 days
- No lifetime exceeds 398 days (prep for 47-day)
- Always re-key during renewal

### Configuration
- RSA 2048+ or ECDSA P-256+ only
- SHA-256+ signatures only
- TLS 1.2+ only (disable 1.0/1.1)
- AEAD ciphers (GCM, ChaCha20) with PFS (ECDHE)
- HSTS enabled

### DNS & Network
- CAA records for all domains
- CT log monitoring active
- DNSSEC where feasible

### Operational
- Centralized inventory (Venafi)
- Ownership assigned per cert
- Runbook for emergency rotation
- DR plan tested (certs deployed to DR too!)
- Annual PKI review

---

## Part 22: Knowledge Transfer Structure

### Session 1: Foundations (1 hour)
- What is PKI, why it exists
- Certificate anatomy, fields
- Formats (PEM, PFX, JKS)
- Demo: Inspect a cert with OpenSSL

### Session 2: Lifecycle & Venafi (1 hour)
- CSR → Issuance → Deployment → Renewal → Revocation
- Venafi policy tree, enrollment, retrieval
- Org naming convention (API, DT, CW, WS)
- Demo: Request and retrieve a cert

### Session 3: Architecture & Security (1 hour)
- Chain of trust, intermediates
- mTLS patterns
- Apigee keystore/truststore
- Attack vectors and defenses
- Demo: Verify chain, troubleshoot

### Session 4: Operations (1 hour)
- Common outage scenarios
- Troubleshooting flowchart
- Monitoring and alerting
- Emergency rotation runbook
- Hands-on: Convert formats, deploy cert

---

## Part 23: Advanced Automation — Full Scripts

### Venafi TPP REST API — Complete Integration (PowerShell)

```powershell
# ============================================================
# Venafi TPP API Integration — Full Certificate Lifecycle
# ============================================================

# --- Authentication ---
function Get-VenafiToken {
    param([string]$Server, [PSCredential]$Credential)
    $body = @{
        Username = $Credential.UserName
        Password = $Credential.GetNetworkCredential().Password
        grant_type = "password"
        scope = "certificate:manage"
        client_id = "cert-automation"
    }
    $response = Invoke-RestMethod -Uri "https://$Server/vedauth/authorize/oauth" `
        -Method POST -Body ($body | ConvertTo-Json) -ContentType "application/json"
    return $response.access_token
}

# --- Request New Certificate ---
function Request-VenafiCertificate {
    param(
        [string]$Token, [string]$Server, [string]$PolicyDN,
        [string]$CommonName, [string[]]$SANs, [string]$CertType
    )
    $headers = @{ Authorization = "Bearer $Token" }
    
    # Map cert type to policy folder
    $folderMap = @{
        "API" = "\\VED\\Policy\\Production\\API"
        "WS"  = "\\VED\\Policy\\Production\\WebServices"
        "DT"  = "\\VED\\Policy\\Production\\DataTransfer"
        "CW"  = "\\VED\\Policy\\Production\\CorporateWeb"
    }
    $policyFolder = $folderMap[$CertType]
    
    $body = @{
        PolicyDN = $policyFolder
        CADN = "\\VED\\Policy\\CA Templates\\DigiCert-OV"
        ObjectName = "$CommonName-$(Get-Date -Format 'yyyyMMdd')"
        Subject = "CN=$CommonName,O=Fiserv Inc,L=Brookfield,ST=Wisconsin,C=US"
        SubjectAltNames = @($SANs | ForEach-Object { @{ TypeName = "DNS"; Name = $_ } })
        KeyBitSize = 2048
        ManagementType = "Enrollment"
        Contacts = @("\\VED\\Identity\\AD+Security:cert-team@fiserv.com")
    }
    
    $response = Invoke-RestMethod -Uri "https://$Server/vedsdk/certificates/request" `
        -Method POST -Headers $headers -Body ($body | ConvertTo-Json -Depth 5) `
        -ContentType "application/json"
    
    return $response.CertificateDN
}

# --- Wait for Issuance and Retrieve ---
function Get-VenafiCertificate {
    param(
        [string]$Token, [string]$Server, [string]$CertDN,
        [string]$Format, [string]$Password, [string]$OutputPath
    )
    $headers = @{ Authorization = "Bearer $Token" }
    
    # Wait for processing
    $maxWait = 300; $waited = 0
    do {
        Start-Sleep -Seconds 10; $waited += 10
        $status = Invoke-RestMethod -Uri "https://$Server/vedsdk/certificates/$([uri]::EscapeDataString($CertDN))" `
            -Headers $headers
    } while ($status.ProcessingDetails.Status -ne "Success" -and $waited -lt $maxWait)
    
    if ($status.ProcessingDetails.Status -ne "Success") {
        throw "Certificate not ready after ${maxWait}s. Status: $($status.ProcessingDetails.Status)"
    }
    
    # Retrieve in requested format
    $retrieveBody = @{
        CertificateDN = $CertDN
        Format = $Format         # "PKCS12" for .pfx, "Base64" for .crt/.pem
        IncludeChain = $true
        FriendlyName = (Split-Path $CertDN -Leaf)
    }
    if ($Format -eq "PKCS12") { $retrieveBody.Password = $Password }
    
    $cert = Invoke-RestMethod -Uri "https://$Server/vedsdk/certificates/retrieve" `
        -Method POST -Headers $headers -Body ($retrieveBody | ConvertTo-Json) `
        -ContentType "application/json"
    
    [IO.File]::WriteAllBytes($OutputPath, [Convert]::FromBase64String($cert.CertificateData))
    Write-Host "Certificate saved to: $OutputPath"
}

# --- Bulk Expiry Report ---
function Get-VenafiExpiryReport {
    param([string]$Token, [string]$Server, [int]$DaysThreshold = 60)
    $headers = @{ Authorization = "Bearer $Token" }
    
    $body = @{
        Expression = @{
            Operator = "AND"
            Operands = @(
                @{ Field = "X509.ValidTo"; Operator = "Less"; Value = (Get-Date).AddDays($DaysThreshold).ToString("yyyy-MM-dd") }
                @{ Field = "X509.ValidTo"; Operator = "Greater"; Value = (Get-Date).ToString("yyyy-MM-dd") }
            )
        }
        Limit = 1000
    }
    
    $results = Invoke-RestMethod -Uri "https://$Server/vedsdk/certificates" `
        -Method POST -Headers $headers -Body ($body | ConvertTo-Json -Depth 10) `
        -ContentType "application/json"
    
    $results.Certificates | ForEach-Object {
        [PSCustomObject]@{
            Name = $_.Name
            DN = $_.DN
            ValidTo = $_.X509.ValidTo
            DaysLeft = ((Get-Date $_.X509.ValidTo) - (Get-Date)).Days
            SANs = $_.X509.SANS -join ", "
        }
    } | Sort-Object DaysLeft | Format-Table -AutoSize
}

# --- Full Workflow Example ---
# $cred = Get-Credential
# $token = Get-VenafiToken -Server "venafi.fiserv.com" -Credential $cred
# $certDN = Request-VenafiCertificate -Token $token -Server "venafi.fiserv.com" `
#     -CommonName "api-payments.fiserv.com" -SANs @("api-payments.fiserv.com","api-payments-dr.fiserv.com") `
#     -CertType "API"
# Get-VenafiCertificate -Token $token -Server "venafi.fiserv.com" -CertDN $certDN `
#     -Format "PKCS12" -Password "SecurePass123!" -OutputPath "C:\certs\api-payments.pfx"
# Get-VenafiCertificate -Token $token -Server "venafi.fiserv.com" -CertDN $certDN `
#     -Format "Base64" -OutputPath "C:\certs\api-payments.crt"
```

### Bulk Certificate Health Check (PowerShell)

```powershell
# ============================================================
# Multi-Server Certificate Health Monitor
# Checks all critical endpoints and generates report
# ============================================================

$endpoints = @(
    @{ Host = "api-payments.fiserv.com"; Port = 443; Type = "API"; Critical = $true }
    @{ Host = "api-accounts.fiserv.com"; Port = 443; Type = "API"; Critical = $true }
    @{ Host = "sftp-ach.fiserv.com"; Port = 990; Type = "DT"; Critical = $true }
    @{ Host = "portal.fiserv.com"; Port = 443; Type = "CW"; Critical = $false }
    @{ Host = "auth-ws.internal.fiserv.com"; Port = 443; Type = "WS"; Critical = $true }
)

function Test-CertificateHealth {
    param([string]$Hostname, [int]$Port = 443)
    try {
        $tcpClient = New-Object System.Net.Sockets.TcpClient
        $tcpClient.Connect($Hostname, $Port)
        $sslStream = New-Object System.Net.Security.SslStream($tcpClient.GetStream(), $false,
            { param($s,$c,$ch,$e) return $true })   # Accept all for inspection
        $sslStream.AuthenticateAsClient($Hostname)
        $cert = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2(
            $sslStream.RemoteCertificate)
        
        $chain = New-Object System.Security.Cryptography.X509Certificates.X509Chain
        $chain.Build($cert) | Out-Null
        
        [PSCustomObject]@{
            Host = $Hostname
            Subject = $cert.Subject
            Issuer = $cert.Issuer
            NotAfter = $cert.NotAfter
            DaysLeft = [math]::Floor(($cert.NotAfter - (Get-Date)).TotalDays)
            Thumbprint = $cert.Thumbprint
            KeySize = $cert.PublicKey.Key.KeySize
            SignAlg = $cert.SignatureAlgorithm.FriendlyName
            SANs = ($cert.Extensions | Where-Object { $_.Oid.Value -eq "2.5.29.17" }).Format(1)
            ChainValid = $chain.ChainStatus.Count -eq 0
            ChainErrors = ($chain.ChainStatus | ForEach-Object { $_.StatusInformation }) -join "; "
            Status = if (($cert.NotAfter - (Get-Date)).TotalDays -lt 0) { "EXPIRED" }
                     elseif (($cert.NotAfter - (Get-Date)).TotalDays -lt 14) { "CRITICAL" }
                     elseif (($cert.NotAfter - (Get-Date)).TotalDays -lt 30) { "WARNING" }
                     else { "OK" }
        }
    } catch {
        [PSCustomObject]@{
            Host = $Hostname; Status = "CONNECTION_FAILED"; Error = $_.Exception.Message
            DaysLeft = -1; Subject = "N/A"; NotAfter = "N/A"
        }
    } finally {
        if ($sslStream) { $sslStream.Close() }
        if ($tcpClient) { $tcpClient.Close() }
    }
}

# Run health check
$report = $endpoints | ForEach-Object { 
    $result = Test-CertificateHealth -Hostname $_.Host -Port $_.Port
    $result | Add-Member -NotePropertyName "CertType" -NotePropertyValue $_.Type
    $result | Add-Member -NotePropertyName "Critical" -NotePropertyValue $_.Critical
    $result
}

# Display results
$report | Sort-Object DaysLeft | Format-Table Host, CertType, Status, DaysLeft, NotAfter, ChainValid -AutoSize

# Alert on critical issues
$alerts = $report | Where-Object { ($_.Status -ne "OK") -and $_.Critical }
if ($alerts) {
    Write-Host "`n⚠ CRITICAL ALERTS:" -ForegroundColor Red
    $alerts | ForEach-Object {
        Write-Host "  $($_.Host) — $($_.Status) — Days Left: $($_.DaysLeft)" -ForegroundColor Red
    }
    # Integrate with PagerDuty/ServiceNow/Teams webhook here
}

# Export to CSV for reporting
$report | Export-Csv "C:\reports\cert-health-$(Get-Date -Format 'yyyyMMdd').csv" -NoTypeInformation
```

### Prometheus Certificate Monitoring

```yaml
# prometheus-cert-monitoring.yml
# Blackbox exporter config — probe TLS endpoints

modules:
  tls_connect:
    prober: tcp
    timeout: 10s
    tcp:
      tls: true
      tls_config:
        insecure_skip_verify: false  # verify chain validity

# Prometheus scrape config
scrape_configs:
  - job_name: 'cert_expiry'
    metrics_path: /probe
    params:
      module: [tls_connect]
    static_configs:
      - targets:
        - api-payments.fiserv.com:443
        - api-accounts.fiserv.com:443
        - portal.fiserv.com:443
        - sftp-ach.fiserv.com:990
        - auth-ws.internal.fiserv.com:443
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

```yaml
# Grafana alert rules
groups:
  - name: certificate_alerts
    rules:
      - alert: CertExpiringSoon
        expr: probe_ssl_earliest_cert_expiry - time() < 86400 * 30
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Certificate expiring within 30 days"
          description: "{{ $labels.instance }} cert expires in {{ $value | humanizeDuration }}"

      - alert: CertExpiryCritical
        expr: probe_ssl_earliest_cert_expiry - time() < 86400 * 7
        for: 15m
        labels:
          severity: critical
          pagerduty: true
        annotations:
          summary: "CRITICAL: Certificate expiring within 7 days"
          description: "{{ $labels.instance }} — IMMEDIATE ACTION REQUIRED"

      - alert: CertAlreadyExpired
        expr: probe_ssl_earliest_cert_expiry - time() < 0
        for: 0m
        labels:
          severity: page
        annotations:
          summary: "OUTAGE: Certificate is EXPIRED"
          description: "{{ $labels.instance }} certificate has expired — services down"

      - alert: CertChainInvalid
        expr: probe_ssl_last_chain_info{verified="false"} == 1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "TLS chain verification failing"
          description: "{{ $labels.instance }} chain is invalid — clients will reject"
```

---

## Part 24: Emergency Rotation Runbook

### Scenario: Certificate Has Expired in Production

**Detection:**
- PagerDuty alert: "CertAlreadyExpired"
- Customer reports: "Cannot connect"
- Monitoring: TLS handshake failures spiking

**Severity Classification:**

| Cert Type | Severity | Response Time | Escalation |
|-----------|----------|---------------|------------|
| API (payments) | SEV-1 | Immediate | VP Engineering + CISO |
| WS (card auth) | SEV-1 | Immediate | VP Engineering + Card Networks |
| DT (ACH/settlement) | SEV-1/2 | < 30 min | Operations Director |
| CW (portal) | SEV-2/3 | < 2 hours | Team Lead |

### Step-by-Step Emergency Rotation

```
┌──────────────────────────────────────────────────────────────────┐
│ STEP 1: CONFIRM THE PROBLEM (< 2 minutes)                        │
│                                                                  │
│ openssl s_client -connect HOSTNAME:443 -servername HOSTNAME \    │
│   2>/dev/null | openssl x509 -noout -dates -subject              │
│                                                                  │
│ Confirm: Is it actually expired? Which cert? What host?          │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
┌──────────────────────────────────▼───────────────────────────────┐
│ STEP 2: CHECK FOR PRE-STAGED CERT (< 3 minutes)                  │
│                                                                  │
│ Is there a renewed cert already in Venafi or cert vault?         │
│ Check: Venafi → find cert by CN → is there a newer one?          │
│ Check: CyberArk/vault → is new PFX already stored?              │
│                                                                  │
│ IF YES → skip to STEP 4 (deploy)                                │
│ IF NO → continue to STEP 3                                      │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
┌──────────────────────────────────▼───────────────────────────────┐
│ STEP 3: EMERGENCY ISSUANCE (< 15 minutes)                        │
│                                                                  │
│ Option A: Venafi (preferred)                                     │
│   - Find existing cert → right-click → Renew Now                │
│   - Or API: POST /vedsdk/certificates/renew                     │
│                                                                  │
│ Option B: Direct from CA (if Venafi is down)                     │
│   - Generate CSR: openssl req -new -newkey rsa:2048 ...          │
│   - Submit to DigiCert/Entrust emergency portal                  │
│   - OV/EV reissuance is pre-approved for existing domains        │
│                                                                  │
│ Option C: Use DR/standby cert (if SAN covers both)               │
│   - Copy cert from DR → deploy to primary                        │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
┌──────────────────────────────────▼───────────────────────────────┐
│ STEP 4: DEPLOY NEW CERT (per platform)                           │
│                                                                  │
│ F5 BIG-IP (zero-downtime):                                       │
│   tmsh modify ltm profile client-ssl PROFILE_NAME \              │
│     cert NEW_CERT.crt key NEW_CERT.key                           │
│   tmsh save sys config                                           │
│   # NO restart needed — instant                                  │
│                                                                  │
│ Apigee (zero-downtime via reference):                            │
│   1. Create new keystore with new cert                           │
│   2. Update reference to point to new keystore                   │
│   # Instant — existing connections unaffected                    │
│                                                                  │
│ IIS/Windows:                                                     │
│   Import-PfxCertificate → Update-WebBinding → iisreset           │
│   # Brief interruption during iisreset                           │
│                                                                  │
│ Linux/Nginx:                                                     │
│   cp new cert to /etc/ssl/ → nginx -s reload                    │
│   # Graceful — no dropped connections                            │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
┌──────────────────────────────────▼───────────────────────────────┐
│ STEP 5: VERIFY (< 5 minutes)                                     │
│                                                                  │
│ openssl s_client -connect HOST:443 -servername HOST \            │
│   2>/dev/null | openssl x509 -noout -dates -fingerprint          │
│                                                                  │
│ Check: new expiry date? new thumbprint? chain valid?             │
│ curl -v https://HOST/health → 200 OK?                           │
│ Check monitoring dashboards → error rate dropping?               │
└──────────────────────────────────┬───────────────────────────────┘
                                   │
┌──────────────────────────────────▼───────────────────────────────┐
│ STEP 6: POST-INCIDENT                                            │
│                                                                  │
│ □ Sync to HA/DR (F5: tmsh run cm config-sync to-group ...)       │
│ □ Update Venafi inventory with new cert details                  │
│ □ Update CyberArk with new PFX password                         │
│ □ If API cert: update Apigee truststore on consuming side        │
│ □ Write incident report (RCA: why did monitoring not catch it?)  │
│ □ Schedule postmortem                                            │
│ □ Set up proper auto-renewal to prevent recurrence               │
└──────────────────────────────────────────────────────────────────┘
```

### Emergency Contacts Template

| Role | Who | When to Contact |
|------|-----|----------------|
| Certificate Team Lead | [Name] | Any cert incident |
| Venafi Admin | [Name] | Venafi access issues |
| F5 Network Team | [Name/Group] | F5 cert deployment |
| Apigee Platform Team | [Name/Group] | API gateway certs |
| CA Account Manager | DigiCert/Entrust rep | Emergency issuance |
| Security/CISO Office | [Name] | Key compromise |
| Change Advisory Board | [Distribution list] | Emergency change approval |

### Common Pitfalls During Emergency Rotation

| Pitfall | What Goes Wrong | Prevention |
|---------|----------------|------------|
| Forgot HA sync | Primary fixed, failover still has expired cert, next failover event = outage again | Always sync immediately after deploy |
| Forgot truststore update | Renewed cert has new intermediate → downstream systems reject it | Check if intermediate changed |
| Wrong SNI/hostname | Deployed cert to wrong virtual server | Verify with openssl s_client -servername |
| PFX password unknown | Can't import because nobody recorded the password | Store in CyberArk/Vault at issuance time |
| Cert pinned by partner | Partner app hardcoded old thumbprint → still fails after renewal | Maintain partner cert pin registry |
| Intermediate CA changed | CA rotated intermediate → clients don't have it cached | Always include full chain |

---

## Part 25: Python Venafi Integration (for DevOps/CI-CD)

```python
"""
Venafi TPP Python Integration — use in CI/CD pipelines
pip install requests
"""
import requests
import base64
import time
from datetime import datetime, timedelta

class VenafiClient:
    def __init__(self, server: str, username: str, password: str):
        self.base_url = f"https://{server}"
        self.session = requests.Session()
        self.session.verify = True
        self._authenticate(username, password)
    
    def _authenticate(self, username, password):
        resp = self.session.post(f"{self.base_url}/vedauth/authorize/oauth", json={
            "Username": username, "Password": password,
            "grant_type": "password", "scope": "certificate:manage",
            "client_id": "cicd-automation"
        })
        resp.raise_for_status()
        token = resp.json()["access_token"]
        self.session.headers["Authorization"] = f"Bearer {token}"
    
    def request_certificate(self, common_name: str, sans: list, cert_type: str,
                            key_size: int = 2048) -> str:
        """Request a new certificate. Returns the certificate DN."""
        folders = {
            "API": r"\\VED\\Policy\\Production\\API",
            "WS": r"\\VED\\Policy\\Production\\WebServices",
            "DT": r"\\VED\\Policy\\Production\\DataTransfer",
            "CW": r"\\VED\\Policy\\Production\\CorporateWeb",
        }
        body = {
            "PolicyDN": folders[cert_type],
            "ObjectName": f"{common_name}-{datetime.now():%Y%m%d}",
            "Subject": f"CN={common_name},O=Fiserv Inc,ST=Wisconsin,C=US",
            "SubjectAltNames": [{"TypeName": "DNS", "Name": s} for s in sans],
            "KeyBitSize": key_size,
            "ManagementType": "Enrollment"
        }
        resp = self.session.post(f"{self.base_url}/vedsdk/certificates/request", json=body)
        resp.raise_for_status()
        return resp.json()["CertificateDN"]
    
    def retrieve_certificate(self, cert_dn: str, fmt: str = "PKCS12",
                             password: str = None, timeout: int = 300) -> bytes:
        """Wait for issuance and retrieve cert bytes."""
        waited = 0
        while waited < timeout:
            time.sleep(10); waited += 10
            resp = self.session.get(
                f"{self.base_url}/vedsdk/certificates/{requests.utils.quote(cert_dn, safe='')}")
            if resp.json().get("ProcessingDetails", {}).get("Status") == "Success":
                break
        else:
            raise TimeoutError(f"Certificate not ready after {timeout}s")
        
        body = {"CertificateDN": cert_dn, "Format": fmt, "IncludeChain": True}
        if password: body["Password"] = password
        
        resp = self.session.post(f"{self.base_url}/vedsdk/certificates/retrieve", json=body)
        resp.raise_for_status()
        return base64.b64decode(resp.json()["CertificateData"])
    
    def get_expiring_certs(self, days: int = 60) -> list:
        """Find all certs expiring within N days."""
        cutoff = (datetime.now() + timedelta(days=days)).strftime("%Y-%m-%d")
        body = {
            "Expression": {
                "Operator": "AND",
                "Operands": [
                    {"Field": "X509.ValidTo", "Operator": "Less", "Value": cutoff},
                    {"Field": "X509.ValidTo", "Operator": "Greater",
                     "Value": datetime.now().strftime("%Y-%m-%d")}
                ]
            }, "Limit": 1000
        }
        resp = self.session.post(f"{self.base_url}/vedsdk/certificates", json=body)
        resp.raise_for_status()
        return resp.json().get("Certificates", [])
    
    def renew_certificate(self, cert_dn: str) -> dict:
        """Trigger renewal (re-key) for existing cert."""
        resp = self.session.post(f"{self.base_url}/vedsdk/certificates/renew",
                                 json={"CertificateDN": cert_dn})
        resp.raise_for_status()
        return resp.json()


# Usage example:
# client = VenafiClient("venafi.fiserv.com", "svc-cicd", "password")
# dn = client.request_certificate("api-new.fiserv.com", ["api-new.fiserv.com"], "API")
# pfx_bytes = client.retrieve_certificate(dn, "PKCS12", "MyPass123!")
# with open("api-new.pfx", "wb") as f: f.write(pfx_bytes)
```

---

## Part 26: Coordinated Renewal for WS Certs (SOAP/WCF)

WS certificates in SOAP/WCF environments often have clients that pin to a specific thumbprint. Renewal requires coordination:

### The Thumbprint Problem

```
Old cert thumbprint: A1B2C3D4...
Partner has in config: <clientCertificate findValue="A1B2C3D4..." />

You renew → New thumbprint: E5F6G7H8...
Partner's client still expects A1B2C3D4... → REJECTION → OUTAGE
```

### Coordinated Renewal Process

```
Week 1: Issue new cert, deploy alongside old (dual-cert window)
         Notify all consuming partners of new thumbprint
Week 2-3: Partners update their truststore/config
Week 4: Confirm all partners have switched
Week 5: Remove old cert, only new cert active
```

### PowerShell: Dual-Cert on IIS (Serve Both Old and New)

```powershell
# During transition: both old and new cert bound
$oldCert = Get-ChildItem Cert:\LocalMachine\My | Where { $_.Thumbprint -eq "A1B2C3..." }
$newCert = Import-PfxCertificate -FilePath "new-ws.pfx" -CertStoreLocation Cert:\LocalMachine\My `
    -Password (ConvertTo-SecureString "pass" -AsPlainText -Force)

# SNI binding — both respond on same hostname, different IP or secondary binding
# Primary binding switches to new:
netsh http update sslcert hostnameport="ws-auth.fiserv.com:443" `
    certhash=$($newCert.Thumbprint) certstorename=MY appid="{APP-GUID}"

# Communicate to partners:
Write-Host "NEW Thumbprint: $($newCert.Thumbprint)"
Write-Host "Valid until: $($newCert.NotAfter)"
Write-Host "Old cert remains valid until: $($oldCert.NotAfter)"
```

---

## Part 27: Real-World Incident Scenarios

### Scenario 1: Midnight API Outage — Expired Cert on Apigee

```
23:45 — PagerDuty fires: "api-payments.fiserv.com TLS handshake failure"
23:46 — On-call verifies: cert expired 45 minutes ago
23:48 — Checks Venafi: renewed cert exists (auto-renewed 30 days ago but never deployed)
23:50 — Downloads PFX from Venafi, extracts .crt
23:52 — Creates new keystore in Apigee, uploads PFX
23:55 — Updates keystore reference → traffic immediately resumes
23:58 — Verifies: openssl shows new expiry 1 year out
00:05 — Updates truststore on 3 consuming partners (intermediate changed)
00:15 — All green. Incident closed.

RCA: Auto-renewal worked, but provisioning (deployment) was not automated.
Action: Implement Venafi provisioning to Apigee via API.
```

### Scenario 2: Chain Failure After CA Intermediate Rotation

```
DigiCert rotates their intermediate CA (planned, communicated 90 days prior).
New cert issued with new intermediate.
Java 8 clients cache old intermediate → chain validation fails.
Android 7 clients (old trust store) don't have new intermediate.

Fix: Server MUST send full chain (leaf + new intermediate).
Fix: Notify partners to update their truststores.
Prevention: Always test with multiple client types after cert rotation.
```

### Scenario 3: Wildcard Cert Compromise

```
*.fiserv.com wildcard cert's private key found in a GitHub commit (dev error).
Impact: Attacker could impersonate ANY fiserv.com subdomain.
Response:
  1. Immediately revoke the wildcard cert via Venafi/CA
  2. Issue new cert with NEW key pair
  3. Deploy to all 47 servers using that wildcard
  4. Verify all CRL/OCSP reflect revocation
  5. Monitor CT logs for any fraudulent use
  6. Rotate to per-service SANs (reduce blast radius)
  7. Git secret scanning + pre-commit hooks to prevent recurrence
```
