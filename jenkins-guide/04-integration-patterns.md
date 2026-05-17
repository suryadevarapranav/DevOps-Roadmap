# Part 4: Integration Patterns

## Table of Contents
1. [Source Control Integration](#source-control-integration)
2. [Container Ecosystem](#container-ecosystem)
3. [Kubernetes Orchestration](#kubernetes-orchestration)
4. [Artifact and Registry Management](#artifact-and-registry-management)
5. [Quality and Security Tools](#quality-and-security-tools)
6. [Notification Systems](#notification-systems)
7. [Infrastructure as Code](#infrastructure-as-code)

---

## Source Control Integration

### Git Fundamentals

#### Basic Git Configuration

**Jenkinsfile with Git Checkout**:
```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Implicit checkout when Jenkinsfile in repo
                checkout scm
                
                // Explicit checkout with options
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        url: 'https://github.com/company/repo.git',
                        credentialsId: 'github-credentials'
                    ]],
                    extensions: [
                        [$class: 'CloneOption', 
                         depth: 1, 
                         noTags: false, 
                         shallow: true],
                        [$class: 'CheckoutOption', 
                         timeout: 10],
                        [$class: 'CleanBeforeCheckout'],
                        [$class: 'SubmoduleOption', 
                         recursiveSubmodules: true]
                    ]
                ])
                
                // Get commit info
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    
                    env.GIT_AUTHOR = sh(
                        script: 'git log -1 --pretty=%an',
                        returnStdout: true
                    ).trim()
                    
                    env.GIT_COMMIT_MSG = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()
                }
            }
        }
    }
}
```

#### Webhook Configuration

**GitHub Webhook Setup**:
```bash
# GitHub webhook URL
https://jenkins.company.com/github-webhook/

# Payload URL: Jenkins server
# Content type: application/json
# Events: Push events, Pull request events
# Secret: (optional, for validation)
```

**GitLab Webhook Setup**:
```bash
# GitLab webhook URL
https://jenkins.company.com/project/PROJECT_NAME

# Trigger: Push events, Merge request events, Tag push events
# Secret Token: (authentication)
```

**Generic Webhook Trigger**:
```groovy
// Requires Generic Webhook Trigger Plugin
pipeline {
    agent any
    
    triggers {
        GenericTrigger(
            genericVariables: [
                [key: 'ref', value: '$.ref'],
                [key: 'repository', value: '$.repository.full_name'],
                [key: 'pusher', value: '$.pusher.name']
            ],
            
            causeString: 'Triggered by $pusher',
            
            token: 'my-webhook-token',
            
            // Filter: only trigger on main branch
            regexpFilterText: '$ref',
            regexpFilterExpression: '^refs/heads/main$',
            
            printContributedVariables: true,
            printPostContent: true
        )
    }
    
    stages {
        stage('Build') {
            steps {
                echo "Repository: ${env.repository}"
                echo "Branch: ${env.ref}"
                echo "Pusher: ${env.pusher}"
            }
        }
    }
}
```

### GitHub Integration

#### GitHub Branch Source Plugin

**Multi-Branch Pipeline Configuration**:
```groovy
// Job DSL for GitHub multi-branch pipeline
multibranchPipelineJob('company/myapp') {
    branchSources {
        github {
            id('github-source')
            repoOwner('company')
            repository('myapp')
            
            // GitHub App authentication (recommended)
            githubAppCredentialsId('github-app-credentials')
            
            // Or personal access token
            // credentialsId('github-pat')
            
            // Configure branch/PR discovery
            traits {
                gitHubBranchDiscovery {
                    strategyId(1)  // Discover all branches
                }
                
                gitHubPullRequestDiscovery {
                    strategyId(1)  // Discover PRs from origin
                }
                
                gitHubForkDiscovery {
                    strategyId(1)  // Discover forks
                    trust {
                        gitHubTrustPermissions()
                    }
                }
                
                // Filter branches
                headWildcardFilter {
                    includes('main develop feature/* release/*')
                    excludes('experimental/*')
                }
                
                // Clean before checkout
                cleanBeforeCheckoutTrait()
                
                // Shallow clone
                cloneOptionTrait {
                    extension {
                        shallow(true)
                        depth(1)
                        noTags(false)
                        timeout(10)
                    }
                }
            }
        }
    }
    
    orphanedItemStrategy {
        discardOldItems {
            numToKeep(10)
            daysToKeep(30)
        }
    }
    
    triggers {
        periodic(5)  // Scan repository every 5 minutes
    }
}
```

**JCasC GitHub Configuration**:
```yaml
unclassified:
  gitHubPluginConfig:
    configs:
      - name: "GitHub Enterprise"
        apiUrl: "https://github.company.com/api/v3"
        credentialsId: "github-app-credentials"
        manageHooks: true
  
  githubPullRequests:
    publishedURL: "https://jenkins.company.com"
```

**GitHub Status Checks in Pipeline**:
```groovy
pipeline {
    agent any
    
    options {
        // Enable GitHub status publishing
        githubProjectProperty(
            displayName: '',
            projectUrlStr: 'https://github.com/company/repo'
        )
    }
    
    stages {
        stage('Build') {
            steps {
                // Publish status to GitHub
                githubNotify(
                    context: 'Build',
                    description: 'Building application',
                    status: 'PENDING'
                )
                
                sh 'make build'
                
                githubNotify(
                    context: 'Build',
                    description: 'Build successful',
                    status: 'SUCCESS'
                )
            }
        }
        
        stage('Test') {
            steps {
                githubNotify context: 'Test', status: 'PENDING'
                sh 'make test'
                githubNotify context: 'Test', status: 'SUCCESS'
            }
        }
    }
    
    post {
        failure {
            githubNotify(
                context: 'Pipeline',
                description: 'Pipeline failed',
                status: 'FAILURE'
            )
        }
        success {
            githubNotify(
                context: 'Pipeline',
                description: 'Pipeline succeeded',
                status: 'SUCCESS'
            )
        }
    }
}
```

**GitHub App Authentication Setup**:
```yaml
# JCasC
credentials:
  system:
    domainCredentials:
      - credentials:
          - githubApp:
              appID: "123456"
              description: "GitHub App for Jenkins"
              id: "github-app-credentials"
              privateKey: "${GITHUB_APP_PRIVATE_KEY}"
              owner: "company"
```

### GitLab Integration

**GitLab Connection Configuration**:
```yaml
unclassified:
  gitLabServers:
    servers:
      - name: "GitLab"
        serverUrl: "https://gitlab.company.com"
        credentialsId: "gitlab-token"
        manageWebHooks: true
        manageSystemHooks: false
        connectionTimeout: 10
        readTimeout: 10
```

**Multi-Branch Pipeline with GitLab**:
```groovy
pipeline {
    agent any
    
    options {
        gitLabConnection('GitLab')
    }
    
    triggers {
        gitlab(
            triggerOnPush: true,
            triggerOnMergeRequest: true,
            triggerOnAcceptedMergeRequest: true,
            branchFilterType: 'All',
            addNoteOnMergeRequest: true,
            addVoteOnMergeRequest: true
        )
    }
    
    stages {
        stage('Build') {
            steps {
                // Update GitLab commit status
                updateGitlabCommitStatus name: 'Build', state: 'running'
                
                sh 'make build'
                
                updateGitlabCommitStatus name: 'Build', state: 'success'
            }
        }
        
        stage('Test') {
            steps {
                updateGitlabCommitStatus name: 'Test', state: 'running'
                sh 'make test'
                updateGitlabCommitStatus name: 'Test', state: 'success'
            }
        }
    }
    
    post {
        failure {
            updateGitlabCommitStatus name: 'jenkins', state: 'failed'
        }
        success {
            updateGitlabCommitStatus name: 'jenkins', state: 'success'
        }
    }
}
```

**GitLab Merge Request Builder**:
```groovy
properties([
    gitLabConnection('GitLab'),
    pipelineTriggers([
        gitlab(
            triggerOnPush: false,
            triggerOnMergeRequest: true,
            triggerOpenMergeRequestOnPush: 'source',
            branchFilterType: 'All',
            addNoteOnMergeRequest: true,
            addCiMessage: true,
            ciSuccessMessage: 'CI passed',
            ciFailureMessage: 'CI failed'
        )
    ])
])

pipeline {
    agent any
    
    environment {
        MR_IID = "${env.gitlabMergeRequestIid}"
        MR_TITLE = "${env.gitlabMergeRequestTitle}"
        SOURCE_BRANCH = "${env.gitlabSourceBranch}"
        TARGET_BRANCH = "${env.gitlabTargetBranch}"
    }
    
    stages {
        stage('MR Info') {
            steps {
                echo "MR: ${MR_TITLE}"
                echo "Source: ${SOURCE_BRANCH} -> Target: ${TARGET_BRANCH}"
            }
        }
        
        stage('Build & Test') {
            steps {
                sh 'make build test'
            }
        }
        
        stage('Approval') {
            when {
                expression { env.gitlabTargetBranch == 'main' }
            }
            steps {
                // Add comment to MR
                addGitLabMRComment comment: 'Build successful! Ready for review.'
            }
        }
    }
}
```

### Bitbucket Integration

**Bitbucket Branch Source**:
```yaml
# JCasC
unclassified:
  bitbucketEndpointConfiguration:
    endpoints:
      - bitbucketServerEndpoint:
          displayName: "Bitbucket Server"
          serverUrl: "https://bitbucket.company.com"
          credentialsId: "bitbucket-credentials"
          manageHooks: true
```

**Multi-Branch Configuration**:
```groovy
multibranchPipelineJob('bitbucket/myapp') {
    branchSources {
        branchSource {
            source {
                bitbucket {
                    id('bitbucket-source')
                    serverUrl('https://bitbucket.company.com')
                    credentialsId('bitbucket-credentials')
                    repoOwner('company')
                    repository('myapp')
                    
                    traits {
                        bitbucketBranchDiscovery {
                            strategyId(1)
                        }
                        bitbucketPullRequestDiscovery {
                            strategyId(1)
                        }
                    }
                }
            }
        }
    }
}
```

---

## Container Ecosystem

### Docker-in-Docker (DinD)

**Security Warning**: DinD grants privileged access; use with caution.

**Jenkinsfile with DinD**:
```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: docker
    image: docker:24-cli
    command:
    - cat
    tty: true
    env:
    - name: DOCKER_HOST
      value: tcp://localhost:2375
  - name: dind
    image: docker:24-dind
    securityContext:
      privileged: true
    env:
    - name: DOCKER_TLS_CERTDIR
      value: ""
    volumeMounts:
    - name: docker-storage
      mountPath: /var/lib/docker
  volumes:
  - name: docker-storage
    emptyDir: {}
'''
        }
    }
    
    stages {
        stage('Build Docker Image') {
            steps {
                container('docker') {
                    sh '''
                        docker build -t myapp:${BUILD_NUMBER} .
                        docker images
                    '''
                }
            }
        }
        
        stage('Scan Image') {
            steps {
                container('docker') {
                    sh '''
                        docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
                          aquasec/trivy:latest image myapp:${BUILD_NUMBER}
                    '''
                }
            }
        }
    }
}
```

### Docker-outside-Docker (DooD)

**Mount Host Docker Socket** (simpler, but shares Docker daemon):

```groovy
pipeline {
    agent {
        docker {
            image 'docker:24-cli'
            args '-v /var/run/docker.sock:/var/run/docker.sock -u root'
        }
    }
    
    stages {
        stage('Build') {
            steps {
                sh '''
                    docker build -t myapp:${BUILD_NUMBER} .
                    docker push registry.company.com/myapp:${BUILD_NUMBER}
                '''
            }
        }
    }
}
```

**Kubernetes DooD Pattern**:
```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: docker
    image: docker:24-cli
    command:
    - cat
    tty: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
      type: Socket
```

### Kaniko (Rootless Container Builds)

**Recommended for Kubernetes** - No privileged containers needed.

**Jenkinsfile with Kaniko**:
```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: kaniko
    image: gcr.io/kaniko-project/executor:v1.20.0-debug
    command:
    - /busybox/cat
    tty: true
    volumeMounts:
    - name: docker-config
      mountPath: /kaniko/.docker/
  volumes:
  - name: docker-config
    secret:
      secretName: docker-registry-config
      items:
      - key: .dockerconfigjson
        path: config.json
'''
        }
    }
    
    environment {
        REGISTRY = 'registry.company.com'
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
    }
    
    stages {
        stage('Build with Kaniko') {
            steps {
                container('kaniko') {
                    sh """
                        /kaniko/executor \
                          --context=\${WORKSPACE} \
                          --dockerfile=Dockerfile \
                          --destination=${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                          --destination=${REGISTRY}/${IMAGE_NAME}:${env.BRANCH_NAME}-latest \
                          --cache=true \
                          --cache-repo=${REGISTRY}/${IMAGE_NAME}-cache \
                          --build-arg VERSION=${IMAGE_TAG} \
                          --snapshot-mode=redo \
                          --log-format=text
                    """
                }
            }
        }
    }
}
```

**Docker Registry Secret** (for Kaniko):
```bash
# Create Docker config secret
kubectl create secret docker-registry docker-registry-config \
  --docker-server=registry.company.com \
  --docker-username=jenkins \
  --docker-password=token \
  --docker-email=jenkins@company.com \
  -n jenkins-agents
```

### Container Image Scanning

**Trivy Integration**:
```groovy
stage('Security Scan') {
    steps {
        script {
            def scanResult = sh(
                script: """
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      aquasec/trivy:latest image \
                      --format json \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      myapp:${BUILD_NUMBER}
                """,
                returnStatus: true
            )
            
            if (scanResult != 0) {
                unstable('Vulnerabilities found in image')
            }
        }
        
        // Publish Trivy report
        sh """
            docker run --rm \
              -v /var/run/docker.sock:/var/run/docker.sock \
              aquasec/trivy:latest image \
              --format template \
              --template '@contrib/html.tpl' \
              --output trivy-report.html \
              myapp:${BUILD_NUMBER}
        """
        
        publishHTML([
            reportDir: '.',
            reportFiles: 'trivy-report.html',
            reportName: 'Trivy Security Report'
        ])
    }
}
```

**Snyk Integration**:
```groovy
stage('Snyk Container Scan') {
    steps {
        snykSecurity(
            snykInstallation: 'Snyk',
            snykTokenId: 'snyk-token',
            severity: 'high',
            failOnIssues: false,
            targetFile: 'Dockerfile',
            organisation: 'company'
        )
    }
}
```

---

## Kubernetes Orchestration

### Jenkins on Kubernetes (Helm)

**values.yaml for Production**:
```yaml
controller:
  image: "jenkins/jenkins"
  tag: "lts-jdk17"
  
  adminUser: "admin"
  adminPassword: "ChangeMe123!"
  
  resources:
    requests:
      cpu: "2000m"
      memory: "4Gi"
    limits:
      cpu: "4000m"
      memory: "8Gi"
  
  javaOpts: >-
    -Xmx3072m
    -XX:+UseG1GC
    -XX:+ParallelRefProcEnabled
    -Djenkins.install.runSetupWizard=false
    -Dhudson.security.csrf.DefaultCrumbIssuer.EXCLUDE_SESSION_ID=true
  
  JCasC:
    defaultConfig: true
    configScripts:
      jenkins-config: |
        jenkins:
          systemMessage: "Production Jenkins on Kubernetes"
          numExecutors: 0
          clouds:
            - kubernetes:
                name: "kubernetes"
                serverUrl: "https://kubernetes.default"
                namespace: "jenkins-agents"
                jenkinsUrl: "http://jenkins:8080"
                connectTimeout: 300
                readTimeout: 300
  
  ingress:
    enabled: true
    annotations:
      kubernetes.io/ingress.class: nginx
      cert-manager.io/cluster-issuer: letsencrypt-prod
    hostName: jenkins.company.com
    tls:
      - secretName: jenkins-tls
        hosts:
          - jenkins.company.com

persistence:
  enabled: true
  storageClass: "gp3"
  size: "100Gi"
  accessMode: "ReadWriteOnce"

agent:
  enabled: true
  image: "jenkins/inbound-agent"
  tag: "latest-jdk17"
  workingDir: "/home/jenkins/agent"
  
  resources:
    requests:
      cpu: "500m"
      memory: "1Gi"
    limits:
      cpu: "1000m"
      memory: "2Gi"

backup:
  enabled: true
  schedule: "0 2 * * *"
  image:
    repository: "bitnami/kubectl"
    tag: "latest"

serviceAccount:
  create: true
  name: jenkins

rbac:
  create: true
```

### Dynamic Pod Agents

**Complex Pod Template**:
```groovy
pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins: agent
    app: myapp-build
spec:
  serviceAccountName: jenkins-agent
  
  # Node affinity
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: workload-type
            operator: In
            values:
            - ci
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
            - key: jenkins
              operator: In
              values:
              - agent
          topologyKey: kubernetes.io/hostname
  
  # Containers
  containers:
  - name: jnlp
    image: jenkins/inbound-agent:latest-jdk17
    resources:
      requests:
        cpu: "500m"
        memory: "1Gi"
      limits:
        cpu: "1000m"
        memory: "2Gi"
    env:
    - name: JENKINS_URL
      value: http://jenkins:8080
  
  - name: maven
    image: maven:3.9-eclipse-temurin-17
    command:
    - cat
    tty: true
    resources:
      requests:
        cpu: "1000m"
        memory: "2Gi"
      limits:
        cpu: "2000m"
        memory: "4Gi"
    volumeMounts:
    - name: maven-cache
      mountPath: /root/.m2
  
  - name: docker
    image: docker:24-cli
    command:
    - cat
    tty: true
    env:
    - name: DOCKER_HOST
      value: tcp://localhost:2375
  
  - name: dind
    image: docker:24-dind
    securityContext:
      privileged: true
    env:
    - name: DOCKER_TLS_CERTDIR
      value: ""
  
  - name: kubectl
    image: bitnami/kubectl:latest
    command:
    - cat
    tty: true
  
  # Volumes
  volumes:
  - name: maven-cache
    persistentVolumeClaim:
      claimName: maven-cache-pvc
  
  - name: docker-config
    secret:
      secretName: docker-registry-config
  
  # Security context
  securityContext:
    runAsUser: 1000
    fsGroup: 1000
"""
            defaultContainer 'maven'
        }
    }
    
    stages {
        stage('Maven Build') {
            steps {
                container('maven') {
                    sh 'mvn clean package'
                }
            }
        }
        
        stage('Docker Build') {
            steps {
                container('docker') {
                    sh '''
                        docker build -t myapp:${BUILD_NUMBER} .
                        docker push registry.company.com/myapp:${BUILD_NUMBER}
                    '''
                }
            }
        }
        
        stage('Deploy to K8s') {
            steps {
                container('kubectl') {
                    sh '''
                        kubectl set image deployment/myapp \
                          myapp=registry.company.com/myapp:${BUILD_NUMBER} \
                          -n production
                        
                        kubectl rollout status deployment/myapp -n production
                    '''
                }
            }
        }
    }
}
```

### Helm Deployment from Jenkins

**Helm Deployment Pipeline**:
```groovy
pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: helm
    image: alpine/helm:3.13.3
    command:
    - cat
    tty: true
  - name: kubectl
    image: bitnami/kubectl:latest
    command:
    - cat
    tty: true
'''
            defaultContainer 'helm'
        }
    }
    
    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'production'],
            description: 'Target environment'
        )
        string(
            name: 'IMAGE_TAG',
            defaultValue: 'latest',
            description: 'Docker image tag'
        )
    }
    
    environment {
        RELEASE_NAME = 'myapp'
        NAMESPACE = "${params.ENVIRONMENT}"
        CHART_PATH = './helm/myapp'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Helm Lint') {
            steps {
                sh "helm lint ${CHART_PATH}"
            }
        }
        
        stage('Helm Template') {
            steps {
                sh """
                    helm template ${RELEASE_NAME} ${CHART_PATH} \
                      --namespace ${NAMESPACE} \
                      --set image.tag=${params.IMAGE_TAG} \
                      --values ${CHART_PATH}/values-${params.ENVIRONMENT}.yaml \
                      --debug
                """
            }
        }
        
        stage('Helm Diff') {
            when {
                expression { params.ENVIRONMENT != 'dev' }
            }
            steps {
                sh """
                    helm diff upgrade ${RELEASE_NAME} ${CHART_PATH} \
                      --namespace ${NAMESPACE} \
                      --set image.tag=${params.IMAGE_TAG} \
                      --values ${CHART_PATH}/values-${params.ENVIRONMENT}.yaml \
                      --allow-unreleased
                """
            }
        }
        
        stage('Approval') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                input(
                    message: "Deploy to production?",
                    ok: "Deploy",
                    submitter: "ops-team"
                )
            }
        }
        
        stage('Helm Deploy') {
            steps {
                sh """
                    helm upgrade --install ${RELEASE_NAME} ${CHART_PATH} \
                      --namespace ${NAMESPACE} \
                      --create-namespace \
                      --set image.tag=${params.IMAGE_TAG} \
                      --values ${CHART_PATH}/values-${params.ENVIRONMENT}.yaml \
                      --wait \
                      --timeout 10m \
                      --atomic
                """
            }
        }
        
        stage('Verify Deployment') {
            steps {
                container('kubectl') {
                    sh """
                        kubectl get all -n ${NAMESPACE} -l app.kubernetes.io/instance=${RELEASE_NAME}
                        kubectl rollout status deployment/${RELEASE_NAME} -n ${NAMESPACE}
                    """
                }
            }
        }
        
        stage('Smoke Tests') {
            steps {
                container('kubectl') {
                    sh """
                        # Get service endpoint
                        SERVICE_IP=\$(kubectl get svc ${RELEASE_NAME} -n ${NAMESPACE} -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
                        
                        # Basic health check
                        curl -f http://\${SERVICE_IP}/health || exit 1
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo "Deployment successful to ${params.ENVIRONMENT}"
        }
        failure {
            sh "helm rollback ${RELEASE_NAME} -n ${NAMESPACE}"
        }
    }
}
```

---

## Artifact and Registry Management

### Nexus Repository Integration

**Maven Settings for Nexus**:
```xml
<!-- settings.xml -->
<settings>
  <servers>
    <server>
      <id>nexus-releases</id>
      <username>${env.NEXUS_USERNAME}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
    <server>
      <id>nexus-snapshots</id>
      <username>${env.NEXUS_USERNAME}</username>
      <password>${env.NEXUS_PASSWORD}</password>
    </server>
  </servers>
  
  <mirrors>
    <mirror>
      <id>nexus</id>
      <mirrorOf>*</mirrorOf>
      <url>https://nexus.company.com/repository/maven-public/</url>
    </mirror>
  </mirrors>
  
  <profiles>
    <profile>
      <id>nexus</id>
      <repositories>
        <repository>
          <id>central</id>
          <url>https://nexus.company.com/repository/maven-public/</url>
          <releases><enabled>true</enabled></releases>
          <snapshots><enabled>true</enabled></snapshots>
        </repository>
      </repositories>
    </profile>
  </profiles>
  
  <activeProfiles>
    <activeProfile>nexus</activeProfile>
  </activeProfiles>
</settings>
```

**Jenkinsfile with Nexus Deploy**:
```groovy
pipeline {
    agent any
    
    environment {
        NEXUS_CREDENTIALS = credentials('nexus-credentials')
        NEXUS_URL = 'https://nexus.company.com'
    }
    
    stages {
        stage('Build') {
            steps {
                configFileProvider([
                    configFile(fileId: 'maven-settings-nexus', variable: 'MAVEN_SETTINGS')
                ]) {
                    sh """
                        mvn clean package \
                          -s \${MAVEN_SETTINGS} \
                          -Drevision=${BUILD_NUMBER}
                    """
                }
            }
        }
        
        stage('Deploy to Nexus') {
            steps {
                configFileProvider([
                    configFile(fileId: 'maven-settings-nexus', variable: 'MAVEN_SETTINGS')
                ]) {
                    sh """
                        mvn deploy \
                          -s \${MAVEN_SETTINGS} \
                          -DskipTests \
                          -Drevision=${BUILD_NUMBER}
                    """
                }
            }
        }
    }
}
```

### Artifactory Integration

**Artifactory Configuration**:
```groovy
pipeline {
    agent any
    
    environment {
        ARTIFACTORY_SERVER = 'artifactory.company.com'
    }
    
    stages {
        stage('Artifactory Configuration') {
            steps {
                script {
                    def server = Artifactory.server('artifactory')
                    def buildInfo = Artifactory.newBuildInfo()
                    
                    // Maven build with Artifactory
                    def rtMaven = Artifactory.newMavenBuild()
                    rtMaven.deployer(
                        releaseRepo: 'libs-release-local',
                        snapshotRepo: 'libs-snapshot-local',
                        server: server
                    )
                    rtMaven.resolver(
                        releaseRepo: 'libs-release',
                        snapshotRepo: 'libs-snapshot',
                        server: server
                    )
                    
                    def mavenGoals = 'clean install'
                    rtMaven.run pom: 'pom.xml', goals: mavenGoals, buildInfo: buildInfo
                    
                    // Publish build info
                    server.publishBuildInfo buildInfo
                }
            }
        }
        
        stage('Promote Build') {
            steps {
                script {
                    def server = Artifactory.server('artifactory')
                    def promotionConfig = [
                        'buildName'   : env.JOB_NAME,
                        'buildNumber' : env.BUILD_NUMBER,
                        'targetRepo'  : 'libs-release-local',
                        'comment'     : 'Promoted from Jenkins',
                        'status'      : 'Released',
                        'sourceRepo'  : 'libs-snapshot-local',
                        'copy'        : true,
                        'failFast'    : true
                    ]
                    server.promote promotionConfig
                }
            }
        }
    }
}
```

### Docker Registry

**Push to Multiple Registries**:
```groovy
stage('Push to Registries') {
    parallel {
        stage('Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'dockerhub-credentials') {
                        def image = docker.build("company/myapp:${BUILD_NUMBER}")
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }
        
        stage('Private Registry') {
            steps {
                script {
                    docker.withRegistry('https://registry.company.com', 'private-registry-credentials') {
                        def image = docker.image("myapp:${BUILD_NUMBER}")
                        image.push()
                        image.push("${env.BRANCH_NAME}-latest")
                    }
                }
            }
        }
        
        stage('AWS ECR') {
            steps {
                script {
                    // Get ECR login token
                    sh '''
                        aws ecr get-login-password --region us-east-1 | \
                        docker login --username AWS --password-stdin \
                        123456789012.dkr.ecr.us-east-1.amazonaws.com
                    '''
                    
                    sh '''
                        docker tag myapp:${BUILD_NUMBER} \
                          123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:${BUILD_NUMBER}
                        
                        docker push \
                          123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:${BUILD_NUMBER}
                    '''
                }
            }
        }
    }
}
```

---

## Quality and Security Tools

### SonarQube Integration

**SonarQube Scanner Configuration**:
```yaml
# JCasC
unclassified:
  sonarGlobalConfiguration:
    installations:
      - name: "SonarQube"
        serverUrl: "https://sonarqube.company.com"
        credentialsId: "sonarqube-token"
```

**Maven with SonarQube**:
```groovy
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh """
                mvn sonar:sonar \
                  -Dsonar.projectKey=${JOB_NAME} \
                  -Dsonar.projectName="${JOB_NAME}" \
                  -Dsonar.java.binaries=target/classes \
                  -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
            """
        }
    }
}

stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}
```

**sonar-scanner (Non-Maven)**:
```groovy
stage('SonarQube Scan') {
    steps {
        withSonarQubeEnv('SonarQube') {
            sh """
                sonar-scanner \
                  -Dsonar.projectKey=myapp \
                  -Dsonar.sources=src \
                  -Dsonar.exclusions=**/*_test.go \
                  -Dsonar.tests=src \
                  -Dsonar.test.inclusions=**/*_test.go \
                  -Dsonar.go.coverage.reportPaths=coverage.out
            """
        }
    }
}
```

### OWASP Dependency-Check

```groovy
stage('Dependency Check') {
    steps {
        dependencyCheck(
            additionalArguments: '--format HTML --format JSON',
            odcInstallation: 'OWASP Dependency-Check'
        )
        
        dependencyCheckPublisher(
            pattern: '**/dependency-check-report.xml',
            failedTotalCritical: 1,
            failedTotalHigh: 5,
            unstableTotalMedium: 10
        )
    }
}
```

---

## Notification Systems

### Slack Integration

**Slack Configuration**:
```yaml
# JCasC
unclassified:
  slackNotifier:
    teamDomain: "company"
    tokenCredentialId: "slack-token"
    botUser: true
    room: "#builds"
```

**Advanced Slack Notifications**:
```groovy
def notifySlack(String status) {
    def color = 'good'
    def emoji = ':white_check_mark:'
    
    if (status == 'FAILURE') {
        color = 'danger'
        emoji = ':x:'
    } else if (status == 'UNSTABLE') {
        color = 'warning'
        emoji = ':warning:'
    }
    
    def message = """
${emoji} *${status}*: Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]'
*Branch*: ${env.BRANCH_NAME}
*Duration*: ${currentBuild.durationString.replace(' and counting', '')}
*Changes*: ${env.GIT_COMMIT_MSG}
*Build*: <${env.BUILD_URL}|View Details>
*Console*: <${env.BUILD_URL}console|Console Output>
    """.trim()
    
    slackSend(
        channel: '#builds',
        color: color,
        message: message,
        tokenCredentialId: 'slack-token'
    )
}

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
    }
    
    post {
        success {
            notifySlack('SUCCESS')
        }
        failure {
            notifySlack('FAILURE')
        }
        unstable {
            notifySlack('UNSTABLE')
        }
    }
}
```

### Microsoft Teams

**Teams Webhook Notification**:
```groovy
def notifyTeams(String status) {
    def webhookUrl = 'https://outlook.office.com/webhook/...'
    
    def color = '28a745'  // Green
    if (status == 'FAILURE') {
        color = 'dc3545'  // Red
    } else if (status == 'UNSTABLE') {
        color = 'ffc107'  // Yellow
    }
    
    def payload = """
{
  "@type": "MessageCard",
  "@context": "http://schema.org/extensions",
  "themeColor": "${color}",
  "summary": "Build ${status}",
  "sections": [{
    "activityTitle": "Jenkins Build ${status}",
    "activitySubtitle": "${env.JOB_NAME}",
    "facts": [
      {"name": "Build Number", "value": "${env.BUILD_NUMBER}"},
      {"name": "Branch", "value": "${env.BRANCH_NAME}"},
      {"name": "Status", "value": "${status}"},
      {"name": "Duration", "value": "${currentBuild.durationString}"}
    ],
    "markdown": true
  }],
  "potentialAction": [{
    "@type": "OpenUri",
    "name": "View Build",
    "targets": [{"os": "default", "uri": "${env.BUILD_URL}"}]
  }]
}
    """.trim()
    
    sh """
        curl -H 'Content-Type: application/json' \
             -d '${payload}' \
             ${webhookUrl}
    """
}
```

---

## Infrastructure as Code

### Terraform from Jenkins

**Complete Terraform Pipeline**:
```groovy
@Library('jenkins-shared-library') _

pipeline {
    agent {
        docker {
            image 'hashicorp/terraform:1.7'
            args '-v /var/jenkins_home/.terraform.d:/root/.terraform.d'
        }
    }
    
    parameters {
        choice(name: 'ACTION', choices: ['plan', 'apply', 'destroy'], description: 'Terraform action')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'], description: 'Environment')
        booleanParam(name: 'AUTO_APPROVE', defaultValue: false, description: 'Auto-approve apply/destroy')
    }
    
    environment {
        TF_IN_AUTOMATION = 'true'
        TF_CLI_ARGS = '-no-color'
        TF_VAR_environment = "${params.ENVIRONMENT}"
        AWS_CREDENTIALS = credentials('aws-credentials')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Terraform Init') {
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh '''
                        terraform init \
                          -backend-config="bucket=company-terraform-state" \
                          -backend-config="key=${ENVIRONMENT}/terraform.tfstate" \
                          -backend-config="region=us-east-1" \
                          -upgrade
                    '''
                }
            }
        }
        
        stage('Terraform Format Check') {
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh 'terraform fmt -check -recursive'
                }
            }
        }
        
        stage('Terraform Validate') {
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh 'terraform validate'
                }
            }
        }
        
        stage('Terraform Plan') {
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    script {
                        def planOutput = sh(
                            script: 'terraform plan -out=tfplan -detailed-exitcode',
                            returnStatus: true
                        )
                        
                        if (planOutput == 0) {
                            env.TF_CHANGES = 'false'
                        } else if (planOutput == 2) {
                            env.TF_CHANGES = 'true'
                        } else {
                            error 'Terraform plan failed'
                        }
                    }
                    
                    sh 'terraform show -no-color tfplan > tfplan.txt'
                    archiveArtifacts artifacts: 'tfplan.txt'
                }
            }
        }
        
        stage('Terraform Apply Approval') {
            when {
                allOf {
                    expression { params.ACTION == 'apply' }
                    expression { env.TF_CHANGES == 'true' }
                    expression { params.AUTO_APPROVE == false }
                }
            }
            steps {
                script {
                    def plan = readFile "environments/${params.ENVIRONMENT}/tfplan.txt"
                    input(
                        message: "Review and approve Terraform plan for ${params.ENVIRONMENT}",
                        ok: 'Apply',
                        parameters: [
                            text(name: 'PLAN', defaultValue: plan, description: 'Terraform Plan')
                        ]
                    )
                }
            }
        }
        
        stage('Terraform Apply') {
            when {
                allOf {
                    expression { params.ACTION == 'apply' }
                    expression { env.TF_CHANGES == 'true' }
                }
            }
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh 'terraform apply -auto-approve tfplan'
                }
            }
        }
        
        stage('Terraform Destroy Approval') {
            when {
                allOf {
                    expression { params.ACTION == 'destroy' }
                    expression { params.AUTO_APPROVE == false }
                }
            }
            steps {
                input(
                    message: "DANGER: Destroy all resources in ${params.ENVIRONMENT}?",
                    ok: 'DESTROY',
                    submitter: 'ops-lead'
                )
            }
        }
        
        stage('Terraform Destroy') {
            when {
                expression { params.ACTION == 'destroy' }
            }
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh 'terraform destroy -auto-approve'
                }
            }
        }
        
        stage('Terraform Output') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                dir("environments/${params.ENVIRONMENT}") {
                    sh 'terraform output -json > outputs.json'
                    archiveArtifacts artifacts: 'outputs.json'
                }
            }
        }
    }
    
    post {
        always {
            dir("environments/${params.ENVIRONMENT}") {
                sh 'rm -f tfplan'
            }
        }
        
        success {
            sendNotification(
                status: 'SUCCESS',
                message: "Terraform ${params.ACTION} completed for ${params.ENVIRONMENT}"
            )
        }
        
        failure {
            sendNotification(
                status: 'FAILURE',
                message: "Terraform ${params.ACTION} failed for ${params.ENVIRONMENT}"
            )
        }
    }
}
```

### Ansible from Jenkins

**Ansible Playbook Execution**:
```groovy
pipeline {
    agent any
    
    environment {
        ANSIBLE_HOST_KEY_CHECKING = 'False'
        ANSIBLE_FORCE_COLOR = 'True'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Ansible Lint') {
            steps {
                sh 'ansible-lint playbook.yml'
            }
        }
        
        stage('Ansible Syntax Check') {
            steps {
                ansiblePlaybook(
                    playbook: 'playbook.yml',
                    inventory: 'inventory/production',
                    extras: '--syntax-check'
                )
            }
        }
        
        stage('Ansible Dry Run') {
            steps {
                ansiblePlaybook(
                    playbook: 'playbook.yml',
                    inventory: 'inventory/production',
                    extras: '--check --diff',
                    credentialsId: 'ansible-ssh-key'
                )
            }
        }
        
        stage('Approval') {
            steps {
                input message: 'Proceed with deployment?', ok: 'Deploy'
            }
        }
        
        stage('Ansible Deploy') {
            steps {
                ansiblePlaybook(
                    playbook: 'playbook.yml',
                    inventory: 'inventory/production',
                    credentialsId: 'ansible-ssh-key',
                    extras: '--tags deploy',
                    colorized: true
                )
            }
        }
    }
}
```

---

## Summary

This chapter covered comprehensive integration patterns:

1. **Source Control**: GitHub, GitLab, Bitbucket with webhooks, multi-branch pipelines, PR builders, status checks

2. **Container Ecosystem**: Docker-in-Docker, Docker-outside-Docker, Kaniko rootless builds, Trivy/Snyk security scanning

3. **Kubernetes**: Jenkins on K8s via Helm, dynamic pod agents, Helm deployments, kubectl operations

4. **Artifact Management**: Nexus Repository, Artifactory integration, multi-registry Docker push (DockerHub, ECR, private)

5. **Quality Tools**: SonarQube integration with quality gates, OWASP Dependency-Check

6. **Notifications**: Slack and Microsoft Teams with rich formatting, build status, adaptive cards

7. **Infrastructure as Code**: Complete Terraform pipeline with approval gates, Ansible playbook execution

All examples are production-ready with error handling, security scanning, and approval workflows.

**Next**: [Part 5: Enterprise Patterns](./05-enterprise-patterns.md) - Best practices, monorepo strategies, GitOps, security hardening, performance tuning, migration strategies, and troubleshooting.
