# Part 5: Enterprise Patterns

---

## 5.1 Pipeline Best Practices

### 20 Rules for Production Pipelines

| # | Rule | Rationale |
|---|------|-----------|
| 1 | Use Declarative over Scripted | Easier to read, validate, and Blue Ocean compatible |
| 2 | Keep Jenkinsfile under 200 lines | Extract complexity to shared libraries |
| 3 | Pin plugin versions | Prevent surprise breakages on updates |
| 4 | Never store secrets in Jenkinsfile | Use credentials binding or Vault |
| 5 | Use `timeout` on every stage | Prevent zombie builds consuming executors |
| 6 | Use `retry` only for flaky external calls | Not for masking real failures |
| 7 | Archive artifacts explicitly | Don't rely on workspace persistence |
| 8 | Use `stash`/`unstash` across nodes | Workspaces aren't shared between agents |
| 9 | Clean workspace with `cleanWs()` | Prevent cross-build contamination |
| 10 | Fail fast in parallel stages | `failFast true` to abort siblings on failure |
| 11 | Use `when` guards for conditional stages | Not `if` blocks in scripted steps |
| 12 | Parameterize environments | Don't hardcode URLs, credentials, or versions |
| 13 | Separate build, test, deploy stages | Enables partial re-runs and clear visibility |
| 14 | Use lightweight checkout | `skipDefaultCheckout()` + manual `checkout scm` |
| 15 | Set `disableConcurrentBuilds()` for deploy pipelines | Prevent race conditions |
| 16 | Use `milestone` for ordered deployments | Drop older builds when newer ones overtake |
| 17 | Implement approval gates for production | `input` step with timeout |
| 18 | Tag builds with metadata | Build number, commit SHA, branch in artifacts |
| 19 | Use `catchError` for non-critical stages | Let pipeline continue despite failures |
| 20 | Run security scans in parallel | Don't serialize SAST, DAST, dependency checks |

### Anti-Patterns

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| Groovy business logic in Jenkinsfile | Unmaintainable, untestable | Move to shared library or external script |
| `sleep` in pipelines | Wastes executor time | Use `waitUntil` or `input` |
| Shell commands for everything | Platform-dependent, no error handling | Use Jenkins steps and plugins |
| Single monolithic stage | No visibility, can't retry partial | Break into discrete stages |
| Agent `any` everywhere | Builds land on wrong nodes | Use labels matching capability |
| Storing build outputs in workspace | Lost on agent restart | Archive to artifact manager |
| Git polling for webhooks | Wastes resources, delayed triggers | Configure webhooks properly |
| Hardcoded absolute paths | Breaks across agents | Use `${WORKSPACE}` and relative paths |

---

## 5.2 Monorepo Strategies

### Path-Based Triggering

```groovy
// Shared library: vars/monorepoTrigger.groovy
def call(Map config) {
    def changedFiles = sh(
        script: "git diff --name-only HEAD~1 HEAD",
        returnStdout: true
    ).trim().split('\n')
    
    def shouldBuild = changedFiles.any { file ->
        config.paths.any { path -> file.startsWith(path) }
    }
    
    return shouldBuild
}

// Jenkinsfile
pipeline {
    agent any
    stages {
        stage('Detect Changes') {
            steps {
                script {
                    env.BUILD_API = monorepoTrigger(paths: ['services/api/', 'libs/shared/'])
                    env.BUILD_WEB = monorepoTrigger(paths: ['services/web/', 'libs/ui/'])
                    env.BUILD_WORKER = monorepoTrigger(paths: ['services/worker/', 'libs/shared/'])
                }
            }
        }
        stage('Build Services') {
            parallel {
                stage('API Service') {
                    when { expression { env.BUILD_API == 'true' } }
                    steps {
                        dir('services/api') {
                            sh 'make build test'
                        }
                    }
                }
                stage('Web Service') {
                    when { expression { env.BUILD_WEB == 'true' } }
                    steps {
                        dir('services/web') {
                            sh 'npm ci && npm run build && npm test'
                        }
                    }
                }
                stage('Worker Service') {
                    when { expression { env.BUILD_WORKER == 'true' } }
                    steps {
                        dir('services/worker') {
                            sh 'make build test'
                        }
                    }
                }
            }
        }
    }
}
```

---

## 5.3 Scaling Jenkins

### Controller Sizing

| Cluster Size | Controller CPU | Controller RAM | Executors | JENKINS_HOME Disk |
|-------------|---------------|---------------|-----------|-------------------|
| Small (< 50 jobs) | 2 cores | 4 GB | 2-4 | 50 GB SSD |
| Medium (50-200) | 4 cores | 8 GB | 0 (agents only) | 100 GB SSD |
| Large (200-1000) | 8 cores | 16 GB | 0 (agents only) | 500 GB SSD |
| Enterprise (1000+) | 16 cores | 32 GB | 0 (agents only) | 1 TB SSD |

### Kubernetes-Based Auto-Scaling

```yaml
# Kubernetes plugin pod template — high-performance builder
apiVersion: v1
kind: ConfigMap
metadata:
  name: jenkins-agent-templates
data:
  maven-builder.yaml: |
    apiVersion: v1
    kind: Pod
    metadata:
      labels:
        jenkins-agent: maven
    spec:
      serviceAccountName: jenkins-agent
      containers:
        - name: jnlp
          image: jenkins/inbound-agent:latest
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              cpu: 2000m
              memory: 2Gi
        - name: maven
          image: maven:3.9-eclipse-temurin-21
          command: ['sleep', 'infinity']
          resources:
            requests:
              cpu: 1000m
              memory: 2Gi
            limits:
              cpu: 4000m
              memory: 8Gi
          volumeMounts:
            - name: maven-cache
              mountPath: /root/.m2/repository
        - name: docker
          image: docker:24-dind
          securityContext:
            privileged: true
          volumeMounts:
            - name: docker-graph
              mountPath: /var/lib/docker
      volumes:
        - name: maven-cache
          persistentVolumeClaim:
            claimName: maven-cache-pvc
        - name: docker-graph
          emptyDir: {}
      nodeSelector:
        workload-type: ci-builder
      tolerations:
        - key: "ci-workload"
          operator: "Exists"
          effect: "NoSchedule"
```

### Build Queue Optimization

```groovy
// JCasC — queue management
jenkins:
  numExecutors: 0                    # No builds on controller
  quietPeriod: 5
  scmCheckoutRetryCount: 3
  
  clouds:
    - kubernetes:
        name: "k8s"
        serverUrl: "https://kubernetes.default.svc"
        namespace: "jenkins-agents"
        containerCapStr: "50"        # Max concurrent pods
        retentionTimeout: 5          # Minutes to keep idle agent
        connectTimeout: 300
        readTimeout: 300
        maxRequestsPerHostStr: "32"  # Parallel API requests
        
        templates:
          - name: "default"
            label: "k8s-agent"
            idleMinutes: 10          # Keep warm for 10 min
            instanceCap: 20
            
          - name: "heavy"
            label: "k8s-heavy"
            idleMinutes: 5
            instanceCap: 10
            yaml: |
              spec:
                containers:
                  - name: jnlp
                    resources:
                      requests:
                        cpu: 2
                        memory: 4Gi
```

---

## 5.4 High Availability

### Active-Passive Architecture

```
                    ┌─────────────┐
                    │   Load      │
                    │  Balancer   │
                    └──────┬──────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
    ┌─────────▼──┐   ┌────▼───────┐   │
    │  Primary   │   │  Standby   │   │
    │ Controller │   │ Controller │   │
    │  (active)  │   │ (passive)  │   │
    └─────┬──────┘   └─────┬──────┘   │
          │                │           │
          └───────┬────────┘           │
                  │                    │
         ┌────────▼────────┐          │
         │  Shared Storage  │          │
         │  (EFS/NFS/Azure  │          │
         │   Files/GlusterFS)│         │
         └─────────────────┘          │
                                       │
         ┌─────────────────┐          │
         │  External DB     │──────────┘
         │  (PostgreSQL)    │
         └─────────────────┘
```

```groovy
// JCasC — external database for HA
unclassified:
  databaseConfiguration:
    database:
      postgresql:
        hostname: "jenkins-db.internal"
        port: "5432"
        database: "jenkins"
        credentialsId: "jenkins-db-creds"
        properties: "ssl=true&sslmode=verify-full"
```

### Backup Strategy

```bash
#!/bin/bash
# jenkins-backup.sh — production backup script
JENKINS_HOME="/var/jenkins_home"
BACKUP_DIR="/backups/jenkins"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="${BACKUP_DIR}/jenkins_${DATE}.tar.gz"

# Critical directories to back up
tar czf "${BACKUP_FILE}" \
  -C "${JENKINS_HOME}" \
  config.xml \
  credentials.xml \
  secrets/ \
  users/ \
  jobs/*/config.xml \
  nodes/ \
  plugins/*.jpi \
  *.xml \
  jenkins.yaml \
  --exclude='jobs/*/builds' \
  --exclude='jobs/*/lastSuccessful' \
  --exclude='jobs/*/lastStable' \
  --exclude='workspace' \
  --exclude='caches' \
  --exclude='logs'

# Retain 30 days
find "${BACKUP_DIR}" -name "jenkins_*.tar.gz" -mtime +30 -delete

# Upload to object storage
aws s3 cp "${BACKUP_FILE}" "s3://jenkins-backups/daily/${DATE}/"
```

---

## 5.5 Migration Strategies

### Jenkins to GitHub Actions / GitLab CI

| Jenkins Concept | GitHub Actions Equivalent | GitLab CI Equivalent |
|----------------|--------------------------|---------------------|
| Jenkinsfile | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| Pipeline stage | Job | Stage + Job |
| Agent/node | `runs-on` | `tags` |
| Shared library | Composite action / reusable workflow | CI/CD components |
| Credentials | Secrets / OIDC | Variables / Vault |
| `input` step | Environment protection rules | Manual job |
| Plugin | Action from marketplace | Integration or script |
| MultiBranch Pipeline | Automatic per-branch workflows | Automatic per-branch pipelines |
| Build parameter | `workflow_dispatch` inputs | Pipeline trigger variables |

### Coexistence Pattern

```groovy
// Jenkinsfile that delegates to GitHub Actions during migration
pipeline {
    agent any
    stages {
        stage('Trigger GH Actions') {
            steps {
                script {
                    def response = httpRequest(
                        url: "https://api.github.com/repos/${REPO}/actions/workflows/build.yml/dispatches",
                        httpMode: 'POST',
                        customHeaders: [[name: 'Authorization', value: "Bearer ${GH_TOKEN}"]],
                        requestBody: """{"ref": "${BRANCH}", "inputs": {"version": "${VERSION}"}}"""
                    )
                }
            }
        }
    }
}
```

---

## 5.6 Jenkins Security Hardening

### Production Security Checklist

| Category | Control | Priority |
|----------|---------|----------|
| **Authentication** | SAML/OIDC SSO (no local accounts) | Critical |
| **Authorization** | Project-based matrix or Role-Based strategy | Critical |
| **CSRF** | Enable CSRF protection (crumb issuer) | Critical |
| **Agent protocol** | Disable JNLP, use WebSocket agents | High |
| **Script approval** | Review and minimize script approvals | High |
| **Controller isolation** | Zero executors on controller | High |
| **TLS** | HTTPS only, HSTS enabled | High |
| **Audit** | Audit Trail plugin for all actions | High |
| **Secrets** | External secret manager (Vault, AWS SM) | High |
| **Plugins** | Minimal plugins, auto-update security fixes | Medium |
| **Network** | Controller behind firewall, agent-initiated only | Medium |
| **JENKINS_HOME** | Encrypted filesystem, restricted permissions | Medium |

```groovy
// JCasC — security hardening
jenkins:
  securityRealm:
    saml:
      idpMetadataConfiguration:
        url: "https://idp.example.com/metadata"
      displayNameAttributeName: "displayName"
      groupsAttributeName: "groups"
      emailAttributeName: "email"
  
  authorizationStrategy:
    roleBased:
      roles:
        global:
          - name: "admin"
            permissions:
              - "Overall/Administer"
            entries:
              - group: "jenkins-admins"
          - name: "readonly"
            permissions:
              - "Overall/Read"
              - "Job/Read"
            entries:
              - group: "jenkins-viewers"
        items:
          - name: "developer"
            pattern: ".*"
            permissions:
              - "Job/Build"
              - "Job/Read"
              - "Job/Cancel"
              - "Job/Workspace"
            entries:
              - group: "developers"

  remotingSecurity:
    enabled: true
  
security:
  scriptApproval:
    approvedSignatures: []           # Start empty, approve explicitly
  globalJobDslSecurityConfiguration:
    useScriptSecurity: true
  csrf:
    defaultCrumbIssuer:
      excludeClientIPFromCrumb: false

unclassified:
  audit-trail:
    logBuildCause: true
    pattern: ".*/(?:configSubmit|doDelete|postBuildResult|enable|disable|cancelQueue|stop|toggleLogKeep|doWipeOutWorkspace|createItem|createView|toggleOffline|cancelQuietDown|quietDown|restart|exit|safeExit).*"
```

---

## 5.7 Monitoring Jenkins

### Key Metrics to Monitor

| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| Build queue length | Prometheus plugin | `> 10 for 10m` |
| Executor utilization | Prometheus plugin | `> 90% for 30m` |
| Build duration trend | Prometheus plugin | `> 2x baseline` |
| Failed builds rate | Prometheus plugin | `> 30% in 1h` |
| Controller heap usage | JVM metrics | `> 80%` |
| Controller CPU | System metrics | `> 80% sustained` |
| Disk usage (JENKINS_HOME) | System metrics | `> 80%` |
| Plugin security warnings | Security plugin | `> 0` |
| Offline agents | Node monitor | `> 0 for 5m` |

### Prometheus Integration

```groovy
// JCasC — Prometheus metrics
unclassified:
  prometheusConfiguration:
    collectDiskUsage: true
    countAbortedBuilds: true
    countFailedBuilds: true
    countNotBuiltBuilds: true
    countSuccessfulBuilds: true
    countUnstableBuilds: true
    defaultNamespace: "jenkins"
    fetchTestResults: true
    jobAttributeName: "jenkins_job"
    path: "prometheus"
    processingDisabledBuilds: false
    appendParamLabel: false
    appendStatusLabel: true
    perBuildMetrics: false
```

### Grafana Dashboard Queries

```promql
# Build queue depth
jenkins_queue_size_value

# Executor utilization
jenkins_executor_in_use_value / jenkins_executor_count_value * 100

# Build success rate (last hour)
sum(jenkins_builds_success_build_count_total) /
sum(jenkins_builds_last_build_start_time_milliseconds > (time() - 3600))

# Average build duration by job
jenkins_builds_last_build_duration_milliseconds / 1000

# Controller JVM heap usage
jenkins_vm_memory_heap_usage * 100
```

---

*This completes the Jenkins Knowledge Base.*

*Return to [Index](00-index.md)*
