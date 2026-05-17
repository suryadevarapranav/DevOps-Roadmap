# Part 1: History and Fundamentals

## Table of Contents
1. [Historical Context](#historical-context)
2. [Core Architecture](#core-architecture)
3. [Installation and Initial Setup](#installation-and-initial-setup)
4. [JENKINS_HOME Structure](#jenkins_home-structure)
5. [Plugin Ecosystem](#plugin-ecosystem)
6. [Competitive Landscape](#competitive-landscape)

---

## Historical Context

### The Hudson Years (2004-2011)

**Origins at Sun Microsystems**:
- **2004**: Kohsuke Kawaguchi, a Sun Microsystems developer, creates Hudson to automate Java builds
- **Motivation**: Frustration with manual build processes and CruiseControl limitations
- **Initial Architecture**: Java-based, servlet container deployment (Tomcat), XML job configuration
- **Key Innovation**: Web UI for configuration (vs pure XML in competitors), plugin architecture from day one

**Technology Stack**:
- Java 5 (later Java 6)
- Stapler web framework (custom MVC framework)
- JEXL (Java Expression Language) for parameterization
- Acegi Security framework (predecessor to Spring Security)

**Growth Phase (2005-2010)**:
- Open-sourced under MIT License
- Eclipse Foundation hosting
- Rapid plugin ecosystem growth (200+ plugins by 2010)
- Enterprise adoption at financial services, telecom sectors
- Integration with Maven 2, Subversion, ClearCase

**Community Dynamics**:
- Core maintained by Sun, plugins community-driven
- Heavy contributions from CloudBees founders (Kohsuke joined CloudBees in 2010)
- Annual user conferences starting 2008

### The Fork and Jenkins Birth (2011)

**Oracle Acquisition Conflict**:
- **January 2010**: Oracle acquires Sun Microsystems
- **November 2010**: Dispute over "Hudson" trademark and project governance
- **Key Issues**:
  - Oracle claimed trademark rights to "Hudson"
  - Community wanted infrastructure independence (java.net → GitHub)
  - Governance model disagreement (Oracle control vs community control)

**The Fork Event**:
- **February 2, 2011**: Community votes to rename project to "Jenkins"
- **Rationale for Name**: Butler/servant theme (continuous integration as a service to developers)
- **Migration**: Codebase, plugins, community moved to independent infrastructure
- **Result**: Hudson became Oracle's fork (eventually deprecated ~2016), Jenkins became the community continuation

**Post-Fork Evolution**:
- **2011-2012**: Namespace changes (`hudson.*` → `jenkins.*` packages), infrastructure migration
- **Legal Resolution**: Community retained rights to continue development
- **Oracle Hudson**: Received minimal updates, deprecated by 2016

### Jenkins Maturity (2011-Present)

**Major Milestones**:

| Year | Milestone | Impact |
|------|-----------|--------|
| 2011 | Jenkins 1.400 released | First official Jenkins version |
| 2013 | 1,000 plugins milestone | Largest CI/CD plugin ecosystem |
| 2014 | Jenkins LTS program | Stable release cadence for enterprises |
| 2016 | Pipeline as Code (2.0) | Declarative syntax, Jenkinsfile in SCM |
| 2017 | Blue Ocean UI | Modern visualization layer |
| 2018 | Configuration as Code | JCasC plugin for YAML-based config |
| 2019 | Evergreen distribution | Auto-updating Jenkins (discontinued 2020) |
| 2020 | Java 11 requirement | Modernization, Java 8 dropped |
| 2022 | Java 17 support | Alignment with LTS Java releases |
| 2025 | Security hardening focus | Agent-to-controller security, credential isolation |

**CloudBees Commercial Relationship**:
- CloudBees provides Jenkins Enterprise (CloudBees CI)
- Employs core Jenkins maintainers (including Kohsuke until 2023)
- Contributes significant features back to open source
- Commercial support and proprietary plugins (Analytics, RBAC+)

**Governance**:
- Software in the Public Interest (SPI) fiscal sponsor
- Continuous Delivery Foundation (CDF) project (Linux Foundation)
- Elected governance board
- 800+ contributors worldwide

---

## Core Architecture

### Controller-Agent Model

```
┌─────────────────────────────────────────────────────────────┐
│                    JENKINS CONTROLLER                        │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Web UI (Stapler Framework)                          │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  REST API / CLI                                      │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  Job Scheduler (Queue)                               │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  Security Realm & Authorization Strategy             │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  Plugin Manager                                      │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │  Configuration Storage (JENKINS_HOME)                │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Executors: [═══ Busy ═══] [═══ Busy ═══] [   Idle   ]     │
└─────────────────────────────────────────────────────────────┘
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
    ┌─────▼──────┐   ┌─────▼──────┐   ┌─────▼──────┐
    │  Agent 1   │   │  Agent 2   │   │  Agent N   │
    │            │   │            │   │            │
    │ Executors: │   │ Executors: │   │ Executors: │
    │ [Busy][Idle│   │ [Busy][Busy│   │ [Idle][Idle│
    │  Idle]     │   │  Busy]     │   │  Idle]     │
    └────────────┘   └────────────┘   └────────────┘
     Linux Agent     Windows Agent    Docker Cloud
```

### Controller Responsibilities

**Core Functions**:
1. **Job Orchestration**: Schedule builds, manage queue, dispatch to agents
2. **Configuration Management**: Store and serve job definitions, system configuration
3. **UI/API Server**: Serve web interface, REST API, CLI endpoints
4. **Security Enforcement**: Authentication, authorization, credential storage
5. **Plugin Hosting**: Load and manage plugins, extension points
6. **Artifact Storage**: Store build logs, artifacts, test results (or coordinate with external storage)

**Resource Usage**:
- **CPU**: Moderate (UI rendering, scheduling logic, plugin processing)
- **Memory**: High (job configurations, build history, plugin classes in heap)
- **Disk I/O**: High (logs, artifacts, workspace on controller-based builds)
- **Network**: Moderate (agent communication, webhook receivers, SCM polling)

**Sizing Guidelines** (typical production controller):
- **Small** (< 50 jobs): 2 vCPU, 4GB RAM, 50GB disk
- **Medium** (50-500 jobs): 4 vCPU, 8GB RAM, 200GB disk
- **Large** (500-2000 jobs): 8 vCPU, 16GB RAM, 500GB disk
- **Enterprise** (2000+ jobs): 16+ vCPU, 32GB+ RAM, 1TB+ disk

### Agent Architecture

**Agent Types**:

1. **Permanent Agents**:
   - Static machines (physical/VM) configured in controller
   - Persistent workspace and tool installations
   - Connected via SSH or JNLP (Java Web Start)
   - Use case: Specialized hardware (iOS builds, embedded systems), licensed tools

2. **Cloud Agents (Dynamic)**:
   - Provisioned on-demand from cloud providers
   - Ephemeral (terminated after build)
   - Plugins: Kubernetes, Docker, AWS EC2, Azure VM, GCP Compute
   - Use case: Scaling, cost optimization, clean environments

3. **Docker Agents**:
   - Single-use container per build
   - Image specified in Jenkinsfile: `agent { docker 'maven:3.8-openjdk-17' }`
   - Use case: Language/tool version isolation

**Communication Protocols**:

| Protocol | Direction | Port | Security | Use Case |
|----------|-----------|------|----------|----------|
| JNLP/WebSocket | Agent → Controller | 50000 (configurable) | TLS optional | Agents behind firewall |
| SSH | Controller → Agent | 22 | SSH keys | Unix/Linux agents |
| WinRM | Controller → Agent | 5985/5986 | NTLM/Kerberos | Windows agents |
| JNLP4 | Agent → Controller | 50000 | TLS + secret | Modern default |

**Agent Configuration**:
```xml
<!-- config.xml for permanent agent -->
<slave>
  <name>linux-agent-01</name>
  <description>Ubuntu 22.04 build agent</description>
  <remoteFS>/var/jenkins</remoteFS>
  <numExecutors>4</numExecutors>
  <mode>NORMAL</mode>
  <launcher class="hudson.plugins.sshslaves.SSHLauncher">
    <host>192.168.1.100</host>
    <port>22</port>
    <credentialsId>ssh-agent-key</credentialsId>
    <javaPath>/usr/bin/java</javaPath>
  </launcher>
  <label>linux docker maven</label>
  <nodeProperties>
    <hudson.slaves.EnvironmentVariablesNodeProperty>
      <envVars>
        <env key="MAVEN_OPTS" value="-Xmx2048m"/>
      </envVars>
    </hudson.slaves.EnvironmentVariablesNodeProperty>
  </nodeProperties>
</slave>
```

### Executors and Job Queue

**Executor Concept**:
- Thread slot for running builds on controller/agent
- 1 executor = 1 concurrent build on that node
- Configurable per node (typically # of CPU cores ± 25%)

**Queue Mechanics**:
```
Build Triggered → Enter Queue → Wait for Executor → Assign to Agent → Execute
                                      ↓
                            Blocked if: no matching label,
                                       all executors busy,
                                       quieting down,
                                       resource locked
```

**Queue Priorities**:
1. Default: FIFO (first-in, first-out)
2. Priority Sorter Plugin: job weight-based
3. Throttle Concurrent Builds Plugin: category-based limits

**Troubleshooting Stuck Queue**:
```bash
# Via Jenkins Script Console (Manage Jenkins → Script Console)
println "Queue length: " + Jenkins.instance.queue.items.length
Jenkins.instance.queue.items.each { 
    println "Job: ${it.task.name}, Blocked: ${it.isBlocked()}, Reason: ${it.getCauseOfBlockage()}"
}
```

### Workspace Management

**Workspace Lifecycle**:
1. **Allocation**: Created on agent when build starts
2. **Reuse**: Subsequent builds reuse workspace (dirty state)
3. **Cleanup**: Manual (`cleanWs()`) or retention policy

**Workspace Path Structure**:
```
/var/jenkins/workspace/
├── job-name/                    # Single-branch job
├── job-name@2/                  # Concurrent build (additional workspace)
├── multibranch-job_main/        # Multi-branch: main branch
├── multibranch-job_feature-123/ # Multi-branch: feature branch
└── multibranch-job_PR-45/       # Multi-branch: pull request
```

**Disk Space Concerns**:
- Large workspaces (monorepos, build artifacts)
- Solution: Workspace cleanup plugin, `cleanWs()`, external artifact storage

---

## Installation and Initial Setup

### Installation Methods

#### 1. WAR File (Universal)

```bash
# Download Jenkins LTS WAR
wget https://get.jenkins.io/war-stable/2.440.3/jenkins.war

# Run standalone (development)
java -jar jenkins.war --httpPort=8080

# Production: Deploy to Tomcat/Jetty
cp jenkins.war /opt/tomcat/webapps/

# Systemd service
cat <<'EOF' > /etc/systemd/system/jenkins.service
[Unit]
Description=Jenkins Continuous Integration Server
After=network.target

[Service]
Type=simple
User=jenkins
Environment="JENKINS_HOME=/var/jenkins_home"
Environment="JAVA_OPTS=-Xmx2048m -Djava.awt.headless=true"
ExecStart=/usr/bin/java -jar /opt/jenkins/jenkins.war --httpPort=8080
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable jenkins
systemctl start jenkins
```

#### 2. Package Manager (Debian/Ubuntu)

```bash
# Add Jenkins repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install
sudo apt update
sudo apt install fontconfig openjdk-17-jre jenkins

# Service management
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins

# Initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

#### 3. Docker (Quickest for Testing)

```bash
# Official Jenkins image
docker run -d \
  --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk17

# With Docker-in-Docker capability
docker run -d \
  --name jenkins \
  --privileged \
  -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts-jdk17

# Custom Dockerfile for production
cat <<'EOF' > Dockerfile
FROM jenkins/jenkins:lts-jdk17

USER root

# Install Docker CLI
RUN apt-get update && \
    apt-get install -y docker.io && \
    rm -rf /var/lib/apt/lists/*

# Install additional tools
RUN apt-get update && \
    apt-get install -y \
      git \
      curl \
      unzip \
      ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# Install kubectl
RUN curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" && \
    install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

USER jenkins

# Pre-install plugins
COPY plugins.txt /usr/share/jenkins/ref/plugins.txt
RUN jenkins-plugin-cli --plugin-file /usr/share/jenkins/ref/plugins.txt

# JCasC configuration
ENV CASC_JENKINS_CONFIG=/var/jenkins_home/casc.yaml
COPY casc.yaml /var/jenkins_home/casc.yaml
EOF

# plugins.txt
cat <<'EOF' > plugins.txt
workflow-aggregator:latest
git:latest
configuration-as-code:latest
kubernetes:latest
docker-workflow:latest
EOF

docker build -t jenkins-custom .
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home jenkins-custom
```

#### 4. Kubernetes (Helm)

```bash
# Add Jenkins Helm repository
helm repo add jenkins https://charts.jenkins.io
helm repo update

# Create namespace
kubectl create namespace jenkins

# Install with custom values
cat <<'EOF' > jenkins-values.yaml
controller:
  adminPassword: "ChangeMe123!"
  installPlugins:
    - kubernetes:4189.v6277ea_838fe1
    - workflow-aggregator:596.v8c21c963d92d
    - git:5.2.1
    - configuration-as-code:1775.v810dc950b_514
  
  resources:
    requests:
      cpu: "1000m"
      memory: "2Gi"
    limits:
      cpu: "2000m"
      memory: "4Gi"
  
  JCasC:
    defaultConfig: true
    configScripts:
      welcome-message: |
        jenkins:
          systemMessage: "Jenkins on Kubernetes - Production"

persistence:
  enabled: true
  size: "50Gi"
  storageClass: "gp3"

agent:
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "1000m"
      memory: "2Gi"
EOF

helm install jenkins jenkins/jenkins -n jenkins -f jenkins-values.yaml

# Get admin password
kubectl exec -n jenkins -it svc/jenkins -c jenkins -- cat /run/secrets/additional/chart-admin-password

# Port forward for access
kubectl port-forward -n jenkins svc/jenkins 8080:8080
```

### Initial Setup Wizard

**Steps**:
1. **Unlock Jenkins**: Enter initial admin password from `/var/jenkins_home/secrets/initialAdminPassword`
2. **Customize Jenkins**: Choose "Install suggested plugins" or "Select plugins to install"
3. **Create Admin User**: Set username, password, email
4. **Instance Configuration**: Set Jenkins URL (e.g., `https://jenkins.company.com`)
5. **Start Using Jenkins**

**Suggested Plugins Installed**:
- Folders Plugin
- Build Timeout
- Credentials Binding
- Timestamper
- Workspace Cleanup
- Pipeline (all Pipeline suite plugins)
- Git, GitHub Branch Source
- SSH Slaves
- Matrix Authorization Strategy
- PAM Authentication
- Email Extension
- Mailer

**Post-Install Configuration**:
```groovy
// Disable setup wizard for automated deployments
// Add to init.groovy.d/basic-security.groovy
import jenkins.model.*
import hudson.security.*

def instance = Jenkins.getInstance()

// Skip setup wizard
if (!instance.installState.isSetupComplete()) {
  InstallState.RUNNING.initializeState()
}
```

---

## JENKINS_HOME Structure

### Directory Tree

```
/var/jenkins_home/
├── config.xml                       # Global Jenkins configuration
├── credentials.xml                  # Encrypted credentials (system-level)
├── secrets/
│   ├── master.key                   # Encryption master key
│   ├── hudson.util.Secret           # Secondary encryption key
│   └── initialAdminPassword         # First-time setup password
├── users/
│   ├── admin_123456789/             # User directory (ID-based)
│   │   └── config.xml               # User-specific config
│   └── users.xml                    # User index
├── jobs/
│   ├── job-name/
│   │   ├── config.xml               # Job configuration (XML DSL)
│   │   ├── nextBuildNumber          # Build counter
│   │   ├── builds/
│   │   │   ├── 1/
│   │   │   │   ├── build.xml        # Build metadata
│   │   │   │   ├── log              # Console output
│   │   │   │   ├── changelog.xml    # SCM changes
│   │   │   │   └── archive/         # Archived artifacts
│   │   │   ├── 2/
│   │   │   └── legacyIds            # Build ID mapping
│   │   └── workspace/               # Job workspace (if built on controller)
│   └── multibranch-job/
│       ├── config.xml               # Multi-branch configuration
│       └── jobs/
│           ├── main/                # Branch-specific job
│           │   └── config.xml
│           └── feature-xyz/
│               └── config.xml
├── plugins/
│   ├── workflow-aggregator.jpi      # Plugin file
│   ├── workflow-aggregator/         # Unpacked plugin
│   │   ├── META-INF/
│   │   └── WEB-INF/
│   └── git.jpi.pinned               # Pin file (prevents updates)
├── updates/
│   └── default.json                 # Available plugin updates
├── logs/
│   ├── tasks/                       # Background task logs
│   └── slaves/                      # Agent connection logs
├── workspace/                       # Controller workspaces
│   ├── job-name/
│   └── job-name@2/                  # Concurrent build workspace
├── fingerprints/                    # File fingerprints (artifact tracking)
│   └── ab/
│       └── cd/
│           └── abcd1234.xml         # Fingerprint record
├── nodes/
│   ├── agent-01/
│   │   └── config.xml               # Agent configuration
│   └── agent-02/
│       └── config.xml
├── userContent/                     # Static files served at /userContent
│   └── custom-logo.png
├── jenkins.yaml                     # Configuration as Code (JCasC)
├── init.groovy.d/                   # Startup Groovy scripts
│   ├── 01-security.groovy
│   └── 02-tools.groovy
└── war/                             # Exploded Jenkins WAR
    └── WEB-INF/
```

### Critical Files Explained

**config.xml** (Global Configuration):
```xml
<?xml version='1.1' encoding='UTF-8'?>
<hudson>
  <version>2.440.3</version>
  <numExecutors>2</numExecutors>
  <mode>NORMAL</mode>
  <useSecurity>true</useSecurity>
  <authorizationStrategy class="hudson.security.FullControlOnceLoggedInAuthorizationStrategy">
    <denyAnonymousReadAccess>true</denyAnonymousReadAccess>
  </authorizationStrategy>
  <securityRealm class="hudson.security.HudsonPrivateSecurityRealm">
    <disableSignup>true</disableSignup>
    <enableCaptcha>false</enableCaptcha>
  </securityRealm>
  <systemMessage>Production Jenkins Instance</systemMessage>
  <quietPeriod>5</quietPeriod>
  <scmCheckoutRetryCount>3</scmCheckoutRetryCount>
  <clouds>
    <org.csanchez.jenkins.plugins.kubernetes.KubernetesCloud>
      <name>kubernetes</name>
      <serverUrl>https://kubernetes.default</serverUrl>
      <namespace>jenkins-agents</namespace>
    </org.csanchez.jenkins.plugins.kubernetes.KubernetesCloud>
  </clouds>
</hudson>
```

**master.key & hudson.util.Secret**:
- `master.key`: AES key for encrypting `hudson.util.Secret`
- `hudson.util.Secret`: Key for encrypting credentials and other secrets
- **Security**: Protect these files (600 permissions, backup separately)
- **Rotation**: Complex, requires re-encrypting all secrets

### Backup Strategy

**Critical Data**:
1. **Must backup**: `config.xml`, `jobs/`, `credentials.xml`, `secrets/`, `users/`, `plugins/*.jpi.pinned`
2. **Optional**: `plugins/` (can reinstall), `workspace/` (transient), `logs/`
3. **Never backup**: `war/`, `cache/`, `updates/`

**Backup Script**:
```bash
#!/bin/bash
# jenkins-backup.sh

JENKINS_HOME="/var/jenkins_home"
BACKUP_DIR="/backup/jenkins"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/jenkins-${TIMESTAMP}.tar.gz"

# Stop Jenkins (optional, for consistency)
# systemctl stop jenkins

# Create backup
tar -czf "${BACKUP_FILE}" \
  --exclude='workspace' \
  --exclude='war' \
  --exclude='cache' \
  --exclude='logs' \
  --exclude='*.log' \
  -C "${JENKINS_HOME}" .

# Resume Jenkins
# systemctl start jenkins

# Retention (keep 30 days)
find "${BACKUP_DIR}" -name "jenkins-*.tar.gz" -mtime +30 -delete

echo "Backup completed: ${BACKUP_FILE}"
```

---

## Plugin Ecosystem

### Plugin Architecture

**Extension Points**:
- Jenkins core defines ~150 extension points
- Plugins implement interfaces to add functionality
- Examples: `BuildStep`, `SCM`, `Cloud`, `SecurityRealm`, `AuthorizationStrategy`

**Dependency Model**:
```
plugin-a:1.0
├── depends: workflow-step-api:2.22
│   ├── depends: workflow-api:1.43
│   │   └── depends: jenkins-core:2.400
│   └── optional: credentials:2.6
└── depends: structs:1.23
```

**Plugin Metadata** (excerpt from git.jpi):
```xml
<plugin>
  <name>Git plugin</name>
  <version>5.2.1</version>
  <jenkinsVersion>2.400</jenkinsVersion>
  <dependencies>
    <dependency>
      <groupId>org.jenkins-ci.plugins</groupId>
      <artifactId>git-client</artifactId>
      <version>4.6.0</version>
    </dependency>
    <dependency>
      <groupId>org.jenkins-ci.plugins</groupId>
      <artifactId>credentials</artifactId>
      <version>2.6.1</version>
    </dependency>
  </dependencies>
</plugin>
```

### Essential Plugins Catalog

#### Core Infrastructure

| Plugin | Purpose | Enterprise Critical |
|--------|---------|---------------------|
| **Pipeline Suite** (workflow-aggregator) | Declarative/Scripted pipelines | Yes |
| **Git Plugin** | Git SCM integration | Yes |
| **Credentials Plugin** | Secure credential storage | Yes |
| **Configuration as Code** | YAML-based configuration | Yes |
| **SSH Build Agents** | SSH agent connectivity | Yes |

#### Cloud & Containers

| Plugin | Purpose | Use When |
|--------|---------|----------|
| **Kubernetes Plugin** | Dynamic K8s pod agents | K8s infrastructure |
| **Docker Plugin** | Docker-based agents | Docker Swarm/standalone |
| **Docker Pipeline** | `docker.image().inside()` syntax | Containerized builds |
| **Amazon EC2 Plugin** | AWS EC2 fleet agents | AWS-based infrastructure |
| **Azure VM Agents** | Azure-based dynamic agents | Azure infrastructure |

#### Pipeline & Workflow

| Plugin | Purpose | Example |
|--------|---------|---------|
| **Pipeline: Multibranch** | Auto-discover branches with Jenkinsfile | GitHub Flow, GitLab Flow |
| **Pipeline: Stage View** | Visual stage progress | Pipeline visibility |
| **Pipeline Graph Analysis** | Performance metrics | Optimization |
| **Parallel Test Executor** | Distribute tests across agents | Large test suites |

#### SCM & Integration

| Plugin | Purpose | Integration |
|--------|---------|-------------|
| **GitHub Branch Source** | GitHub org/repo scanning | GitHub Enterprise |
| **GitLab Plugin** | GitLab merge request builds | GitLab CE/EE |
| **Bitbucket Branch Source** | Bitbucket Cloud/Server | Bitbucket |
| **Gerrit Trigger** | Gerrit code review events | Gerrit |

#### Security & Compliance

| Plugin | Purpose | Compliance Use Case |
|--------|---------|---------------------|
| **Matrix Authorization Strategy** | Fine-grained RBAC | Multi-tenant Jenkins |
| **LDAP Plugin** | Active Directory integration | Enterprise SSO |
| **Role-based Authorization** | Template-based permissions | Simplified RBAC |
| **Audit Trail** | Action logging | SOC 2, ISO 27001 |
| **Job Restrictions** | Limit agent/node access | Security boundaries |

#### Quality & Testing

| Plugin | Purpose | Integration |
|--------|---------|-------------|
| **SonarQube Scanner** | Code quality analysis | SonarQube |
| **JUnit Plugin** | Test result publication | JUnit XML |
| **Cobertura** | Code coverage | Java coverage |
| **HTML Publisher** | Publish HTML reports | Custom reports |

### Plugin Management

**Installation Methods**:

1. **Web UI**: Manage Jenkins → Plugins → Available
2. **CLI**:
```bash
java -jar jenkins-cli.jar -s http://localhost:8080/ install-plugin \
  -username admin -password token \
  kubernetes docker-workflow git
```

3. **Plugins.txt + Docker**:
```bash
# plugins.txt
workflow-aggregator:596.v8c21c963d92d
git:5.2.1
kubernetes:4189.v6277ea_838fe1

# Install via jenkins-plugin-cli
jenkins-plugin-cli --plugin-file /tmp/plugins.txt
```

4. **JCasC**:
```yaml
jenkins:
  installStateName: INITIAL_PLUGINS_INSTALLED
```

**Update Strategy**:
- **Conservative**: Update only on security advisories, test in staging first
- **Aggressive**: Weekly updates, automated testing
- **LTS Alignment**: Update plugins with Jenkins LTS releases

**Troubleshooting Plugin Conflicts**:
```groovy
// Script Console: Find plugin dependency conflicts
Jenkins.instance.pluginManager.plugins.each { plugin ->
    println "${plugin.shortName}:${plugin.version}"
    plugin.dependencies.each { dep ->
        def installed = Jenkins.instance.pluginManager.getPlugin(dep.shortName)
        if (installed && installed.version < dep.version) {
            println "  CONFLICT: ${dep.shortName} requires ${dep.version}, installed: ${installed.version}"
        }
    }
}
```

---

## Competitive Landscape

### Feature Comparison Matrix

| Capability | Jenkins | GitHub Actions | GitLab CI | CircleCI | Azure DevOps |
|------------|---------|----------------|-----------|----------|--------------|
| **Deployment Model** | Self-hosted (primary) | Cloud-native | Both | Both | Both |
| **Configuration Format** | Groovy/Declarative | YAML | YAML | YAML | YAML |
| **Pipeline as Code** | Yes (Jenkinsfile) | Yes (.github/workflows) | Yes (.gitlab-ci.yml) | Yes (.circleci/config.yml) | Yes (azure-pipelines.yml) |
| **Multi-branch** | Yes (plugin) | Native (events) | Native | Native | Native |
| **Matrix Builds** | Yes | Yes | Yes (parallel) | Yes | Yes |
| **Secrets Management** | Credentials plugin | GitHub Secrets | CI/CD Variables | Contexts | Variable Groups |
| **Caching** | Manual/plugin | actions/cache | cache key | save_cache | Pipeline caching |
| **Artifacts** | Archive plugin | actions/upload-artifact | artifacts | store_artifacts | Publish Artifacts |
| **Docker Support** | Plugin | Native | Native (dind) | Native | Native |
| **Kubernetes** | Plugin | Self-hosted runner | Native executor | Machine executor | Self-hosted agent |
| **Self-hosted Runners** | Yes (agents) | Yes | Yes (GitLab Runner) | Yes | Yes |
| **Approval Gates** | input step | Environments | Manual jobs | Approval jobs | Approvals |
| **Audit Logging** | Plugin | Enterprise only | Premium/Ultimate | Enterprise | Native |
| **RBAC** | Plugin-based | Org/Repo permissions | Project/Group | Context restrictions | Security groups |
| **Cost (Cloud)** | N/A (self-host) | Free (2000 min/mo) | Free (400 min/mo) | Free (6000 credits/mo) | Free (1800 min/mo) |
| **Cost (Self-hosted)** | Free (OSS) | Free runner software | Free (Runner OSS) | Enterprise only | Free agent software |
| **Enterprise Support** | CloudBees CI | GitHub Enterprise | GitLab Ultimate | CircleCI Enterprise | Microsoft Support |
| **Plugin Ecosystem** | 1800+ | Growing (Actions marketplace) | Limited | Orbs | Extensions |
| **Learning Curve** | Steep | Moderate | Moderate | Moderate | Moderate |
| **Community Size** | Very Large | Large (growing) | Large | Medium | Large |
| **Best For** | Complex workflows, customization | GitHub-centric teams | GitLab users | Simplicity, speed | Microsoft stack |

### When to Choose Jenkins

**Strengths**:
- Ultimate flexibility and customization
- Massive plugin ecosystem (1800+ plugins)
- Full control over infrastructure
- No vendor lock-in
- Complex workflow orchestration
- Multi-SCM support (Git, SVN, Perforce, etc.)
- Mature ecosystem (20+ years)

**Use Jenkins When**:
- Air-gapped or highly regulated environments (financial, government)
- Complex build requirements (specialized hardware, licensed tools)
- Multi-tenant platform serving many teams
- Existing Jenkins investment and expertise
- Cost sensitivity at scale (self-hosted cheaper than cloud CI at high volume)
- Need for custom plugins or deep integration

**Weaknesses**:
- Operational overhead (maintenance, upgrades, security patching)
- Groovy syntax learning curve
- UI/UX dated compared to modern CI tools
- Plugin version management complexity
- Less cloud-native than competitors

### When to Choose Alternatives

**GitHub Actions** - Choose if:
- Already on GitHub
- Want zero operational overhead
- Small to medium team
- Prefer YAML over Groovy
- Reusable actions model appeals

**GitLab CI** - Choose if:
- Using GitLab for SCM
- Want integrated DevSecOps platform
- Auto DevOps features desired
- Kubernetes-native workflows

**CircleCI** - Choose if:
- Developer experience priority
- Fast feedback loops critical
- Orbs (reusable config) model appeals
- Cloud-first organization

**Azure DevOps** - Choose if:
- Microsoft ecosystem (.NET, Azure)
- Want integrated ALM (boards, repos, CI/CD)
- Enterprise Microsoft support

### Migration Considerations

**From Jenkins** → Modern CI:
- **Complexity**: Translate Groovy → YAML
- **Plugins**: Many Jenkins plugins lack equivalents
- **Shared Libraries**: Rewrite as reusable actions/orbs/includes
- **Timeline**: 3-6 months for medium-sized Jenkins installation

**To Jenkins** ← Simple CI:
- **Motivation**: Outgrew simplicity, need customization
- **Challenge**: Operational expertise required
- **Timeline**: 1-3 months for initial setup + team training

---

## Summary

This foundational chapter establishes:

1. **Historical Context**: Understanding Jenkins evolution from Hudson helps contextualize design decisions and community dynamics.

2. **Architectural Model**: Controller-agent architecture is fundamental to scaling Jenkins and understanding resource allocation.

3. **Installation Patterns**: Multiple deployment models (bare metal, Docker, Kubernetes) suit different organizational needs.

4. **JENKINS_HOME**: Deep understanding of filesystem structure is critical for backup, troubleshooting, and disaster recovery.

5. **Plugin Ecosystem**: Jenkins power comes from plugins; managing them is a core operational skill.

6. **Competitive Positioning**: Jenkins remains relevant for complex, customized, and self-hosted CI/CD needs despite newer cloud-native alternatives.

**Next**: [Part 2: Pipeline as Code](./02-pipeline-as-code.md) - Deep dive into Jenkinsfile authoring, Declarative/Scripted syntax, and production pipeline patterns.
