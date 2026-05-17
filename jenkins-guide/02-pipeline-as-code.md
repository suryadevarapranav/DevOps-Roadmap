# Part 2: Pipeline as Code

## Table of Contents
1. [Declarative Pipeline](#declarative-pipeline)
2. [Scripted Pipeline](#scripted-pipeline)
3. [Shared Libraries](#shared-libraries)
4. [Advanced Patterns](#advanced-patterns)
5. [Production Examples](#production-examples)

---

## Declarative Pipeline

### Complete Syntax Reference

Declarative Pipeline uses a structured, opinionated DSL for defining CI/CD pipelines. Introduced in Pipeline plugin 2.5 (2016), it provides validation, better error messages, and Blue Ocean integration.

**Top-Level Structure**:
```groovy
pipeline {
    agent <agent-directive>
    environment { }
    options { }
    parameters { }
    triggers { }
    tools { }
    stages {
        stage('name') {
            <stage-directives>
        }
    }
    post { }
}
```

### Agent Directive

Specifies where pipeline or stage executes.

```groovy
pipeline {
    // Run on any available agent
    agent any
    
    // Run on specific label
    agent { label 'linux && docker' }
    
    // Run in Docker container
    agent {
        docker {
            image 'maven:3.8-openjdk-17'
            label 'docker-host'
            args '-v /tmp:/tmp -u root'
            registryUrl 'https://registry.company.com'
            registryCredentialsId 'docker-registry-creds'
            reuseNode true  // Reuse workspace instead of new one
        }
    }
    
    // Run in Dockerfile-built container
    agent {
        dockerfile {
            filename 'Dockerfile.build'
            dir 'docker'
            label 'docker-host'
            additionalBuildArgs '--build-arg VERSION=1.0'
        }
    }
    
    // Run in Kubernetes pod
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.8-openjdk-17
    command:
    - cat
    tty: true
    resources:
      requests:
        memory: "2Gi"
        cpu: "1000m"
      limits:
        memory: "4Gi"
        cpu: "2000m"
  - name: docker
    image: docker:24-dind
    securityContext:
      privileged: true
'''
            defaultContainer 'maven'
        }
    }
    
    // No agent at pipeline level, define per-stage
    agent none
    
    stages {
        stage('Build') {
            agent { label 'linux' }
            steps {
                sh 'make build'
            }
        }
    }
}
```

### Environment Directive

Define environment variables.

```groovy
pipeline {
    agent any
    
    environment {
        // Simple string
        APP_NAME = 'my-application'
        
        // Credentials binding
        AWS_CREDENTIALS = credentials('aws-credentials-id')
        // Creates: AWS_CREDENTIALS, AWS_CREDENTIALS_USR, AWS_CREDENTIALS_PSW
        
        // Secret text
        API_TOKEN = credentials('api-token')
        
        // SSH key
        SSH_KEY = credentials('ssh-deploy-key')
        
        // Certificate
        KEYSTORE = credentials('java-keystore')
        // Creates: KEYSTORE, KEYSTORE_PSW
        
        // Computed values
        BUILD_VERSION = "${env.BUILD_NUMBER}-${env.GIT_COMMIT[0..7]}"
        
        // Conditional
        DEPLOY_ENV = "${env.BRANCH_NAME == 'main' ? 'production' : 'staging'}"
        
        // From shell command (Scripted only workaround)
        // Use script block in Declarative
    }
    
    stages {
        stage('Example') {
            environment {
                // Stage-specific variable
                STAGE_VAR = 'value'
            }
            steps {
                echo "App: ${APP_NAME}, Version: ${BUILD_VERSION}"
                sh 'echo $AWS_CREDENTIALS_USR'  // Username from credential
            }
        }
    }
}
```

### Parameters Directive

Build parameterization.

```groovy
pipeline {
    agent any
    
    parameters {
        // String parameter
        string(
            name: 'VERSION',
            defaultValue: '1.0.0',
            description: 'Application version to deploy'
        )
        
        // Text (multiline)
        text(
            name: 'CHANGELOG',
            defaultValue: '',
            description: 'Release notes'
        )
        
        // Boolean
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run test suite'
        )
        
        // Choice (dropdown)
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'production'],
            description: 'Target environment'
        )
        
        // Password
        password(
            name: 'SECRET',
            defaultValue: '',
            description: 'Secret value (masked in logs)'
        )
        
        // File (user uploads file)
        file(
            name: 'CONFIG_FILE',
            description: 'Upload configuration file'
        )
    }
    
    stages {
        stage('Deploy') {
            when {
                expression { params.ENVIRONMENT == 'production' }
            }
            steps {
                echo "Deploying version ${params.VERSION} to ${params.ENVIRONMENT}"
                script {
                    if (params.RUN_TESTS) {
                        echo "Running tests..."
                    }
                }
            }
        }
    }
}
```

### Triggers Directive

Automated build triggers.

```groovy
pipeline {
    agent any
    
    triggers {
        // Poll SCM (avoid, use webhooks instead)
        pollSCM('H/15 * * * *')  // Every 15 minutes
        
        // Cron trigger
        cron('H 2 * * 1-5')  // Weekdays at 2 AM (H = hash for distribution)
        
        // Upstream job trigger
        upstream(
            upstreamProjects: 'parent-job',
            threshold: hudson.model.Result.SUCCESS
        )
        
        // GitHub push (requires GitHub plugin configuration)
        githubPush()
        
        // Generic webhook (requires Generic Webhook Trigger plugin)
        GenericTrigger(
            genericVariables: [
                [key: 'ref', value: '$.ref']
            ],
            causeString: 'Triggered by webhook',
            token: 'secret-token',
            regexpFilterText: '$ref',
            regexpFilterExpression: '^refs/heads/main$'
        )
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Triggered build'
            }
        }
    }
}
```

### Options Directive

Pipeline-level behavior.

```groovy
pipeline {
    agent any
    
    options {
        // Build timeout
        timeout(time: 1, unit: 'HOURS')
        
        // Retry entire pipeline
        retry(3)
        
        // Timestamps in console log
        timestamps()
        
        // Disable concurrent builds
        disableConcurrentBuilds()
        
        // Build discarder (log rotation)
        buildDiscarder(logRotator(
            numToKeepStr: '10',           // Keep last 10 builds
            artifactNumToKeepStr: '5',    // Keep artifacts for 5 builds
            daysToKeepStr: '30',          // Keep builds for 30 days
            artifactDaysToKeepStr: '15'   // Keep artifacts for 15 days
        ))
        
        // Skip default checkout
        skipDefaultCheckout()
        
        // Skip stages after failure
        skipStagesAfterUnstable()
        
        // Preserve stashes (for workspace restoration)
        preserveStashes(buildCount: 5)
        
        // Quiet period (seconds before build starts)
        quietPeriod(30)
        
        // Checkouts to subdirectory
        checkoutToSubdirectory('src')
        
        // Colorize output (requires AnsiColor plugin)
        ansiColor('xterm')
        
        // Lock resource (requires Lockable Resources plugin)
        lock(resource: 'deployment-lock', skipIfLocked: false)
    }
    
    stages {
        stage('Build') {
            options {
                // Stage-specific timeout
                timeout(time: 30, unit: 'MINUTES')
                
                // Retry stage
                retry(2)
            }
            steps {
                echo 'Building...'
            }
        }
    }
}
```

### Tools Directive

Auto-install and configure tools.

```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.8'       // Name from Global Tool Configuration
        jdk 'OpenJDK-17'
        gradle 'Gradle-8.0'
        nodejs 'NodeJS-18'
        dockerTool 'Docker-24'
    }
    
    stages {
        stage('Build') {
            steps {
                // Tools are automatically added to PATH
                sh 'mvn --version'
                sh 'java -version'
            }
        }
    }
}
```

### Stages and Steps

Core pipeline structure.

```groovy
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Git checkout (implicit if Jenkinsfile in SCM)
                checkout scm
                
                // Explicit Git checkout
                git branch: 'main',
                    credentialsId: 'git-credentials',
                    url: 'https://github.com/company/repo.git'
            }
        }
        
        stage('Build') {
            steps {
                // Shell command (Unix)
                sh 'make build'
                
                // Batch command (Windows)
                bat 'build.bat'
                
                // PowerShell
                powershell 'Write-Host "Building..."'
                
                // Echo
                echo 'Starting build...'
                
                // Error (fail build)
                error 'Build failed for some reason'
                
                // Retry step
                retry(3) {
                    sh 'flaky-command'
                }
                
                // Timeout for step
                timeout(time: 10, unit: 'MINUTES') {
                    sh 'long-running-command'
                }
                
                // Run in directory
                dir('subproject') {
                    sh 'make'
                }
                
                // Write file
                writeFile file: 'version.txt', text: "${BUILD_NUMBER}"
                
                // Read file
                script {
                    def version = readFile('version.txt').trim()
                    echo "Version: ${version}"
                }
                
                // Archive artifacts
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true,
                                 allowEmptyArchive: false
                
                // Stash files for later stages
                stash name: 'build-artifacts',
                      includes: 'target/**',
                      excludes: 'target/**/*.tmp'
            }
        }
        
        stage('Test') {
            steps {
                // Unstash from previous stage
                unstash 'build-artifacts'
                
                sh 'make test'
                
                // Publish test results
                junit testResults: 'target/surefire-reports/*.xml',
                      allowEmptyResults: false
                
                // Publish coverage (requires Cobertura plugin)
                cobertura coberturaReportFile: 'target/site/cobertura/coverage.xml'
            }
        }
        
        stage('Deploy') {
            steps {
                // Load external Groovy script
                load 'deploy.groovy'
                
                // Execute step from plugin
                deployToKubernetes(
                    namespace: 'production',
                    manifest: 'k8s/deployment.yaml'
                )
            }
        }
    }
}
```

### When Directive

Conditional stage execution.

```groovy
pipeline {
    agent any
    
    stages {
        stage('Deploy to Prod') {
            when {
                // Single condition
                branch 'main'
            }
            steps {
                echo 'Deploying to production'
            }
        }
        
        stage('Example: Multiple Conditions') {
            when {
                // All conditions must be true
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                echo 'All conditions met'
            }
        }
        
        stage('Example: Any Condition') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                echo 'Either main or develop'
            }
        }
        
        stage('Example: Not Condition') {
            when {
                not {
                    branch 'main'
                }
            }
            steps {
                echo 'Not on main branch'
            }
        }
        
        stage('Example: Expression') {
            when {
                expression {
                    return env.BUILD_NUMBER.toInteger() > 100
                }
            }
            steps {
                echo 'Build number > 100'
            }
        }
        
        stage('Example: Multiple Conditions') {
            when {
                branch 'release/*'
                environment name: 'ENVIRONMENT', value: 'production'
                expression { params.DEPLOY == true }
                tag 'v*'
            }
            steps {
                echo 'Complex condition met'
            }
        }
        
        stage('Example: Changelog') {
            when {
                changelog '.*\\[deploy\\].*'  // Commit message contains [deploy]
            }
            steps {
                echo 'Deploy keyword found in changelog'
            }
        }
        
        stage('Example: Changeset') {
            when {
                changeset 'src/**/*.java'  // Java files changed
            }
            steps {
                echo 'Java source files changed'
            }
        }
        
        stage('Example: Tag') {
            when {
                tag pattern: 'v\\d+\\.\\d+\\.\\d+', comparator: 'REGEXP'
            }
            steps {
                echo 'Semantic version tag'
            }
        }
        
        stage('Example: beforeAgent') {
            when {
                beforeAgent true  // Evaluate before allocating agent
                branch 'main'
            }
            agent { label 'expensive-agent' }
            steps {
                echo 'Save resources by checking conditions first'
            }
        }
        
        stage('Example: beforeInput') {
            when {
                beforeInput true
                branch 'main'
            }
            input {
                message 'Deploy to production?'
            }
            steps {
                echo 'Input only prompted if on main'
            }
        }
    }
}
```

### Input Directive

Manual approval gates.

```groovy
pipeline {
    agent any
    
    stages {
        stage('Deploy to Production') {
            input {
                message 'Deploy to production?'
                ok 'Deploy'
                submitter 'admin,release-manager'  // Authorized users
                submitterParameter 'APPROVER'       // Capture who approved
                parameters {
                    choice(
                        name: 'DEPLOYMENT_TYPE',
                        choices: ['blue-green', 'rolling', 'canary'],
                        description: 'Deployment strategy'
                    )
                }
            }
            steps {
                echo "Deploying with ${DEPLOYMENT_TYPE} strategy"
                echo "Approved by: ${APPROVER}"
            }
        }
        
        stage('Complex Approval') {
            steps {
                script {
                    // Inline input (more flexible, Scripted syntax)
                    def userInput = input(
                        id: 'UserInput',
                        message: 'Proceed with deployment?',
                        parameters: [
                            string(name: 'VERSION', defaultValue: '1.0.0'),
                            booleanParam(name: 'RUN_SMOKE_TESTS', defaultValue: true)
                        ]
                    )
                    
                    echo "Version: ${userInput.VERSION}"
                    if (userInput.RUN_SMOKE_TESTS) {
                        echo 'Running smoke tests...'
                    }
                }
            }
        }
    }
}
```

### Post Directive

Post-build actions.

```groovy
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
        // Always run
        always {
            echo 'Pipeline completed'
            
            // Cleanup workspace
            cleanWs()
            
            // Publish reports
            publishHTML([
                reportDir: 'reports',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
        }
        
        // Run on success
        success {
            echo 'Build successful!'
            
            // Slack notification
            slackSend(
                color: 'good',
                message: "Build ${env.BUILD_NUMBER} succeeded: ${env.BUILD_URL}"
            )
        }
        
        // Run on failure
        failure {
            echo 'Build failed!'
            
            slackSend(
                color: 'danger',
                message: "Build ${env.BUILD_NUMBER} failed: ${env.BUILD_URL}"
            )
            
            // Email notification
            emailext(
                subject: "Build Failed: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Check console output at ${env.BUILD_URL}",
                to: 'team@company.com',
                attachLog: true
            )
        }
        
        // Run if status is unstable (tests failed but build succeeded)
        unstable {
            echo 'Build unstable (test failures)'
        }
        
        // Run if status changed from previous build
        changed {
            echo 'Build status changed'
        }
        
        // Run if status is fixed (was failing, now success)
        fixed {
            echo 'Build fixed!'
            slackSend(color: 'good', message: 'Build is fixed!')
        }
        
        // Run if status is regression (was success, now failure)
        regression {
            echo 'Build regression!'
        }
        
        // Run if aborted
        aborted {
            echo 'Build aborted'
        }
        
        // Run on cleanup (final step, even if others fail)
        cleanup {
            echo 'Final cleanup'
        }
    }
}
```

---

## Scripted Pipeline

Groovy-based imperative pipeline syntax. More flexible than Declarative, but requires Groovy knowledge.

### Basic Structure

```groovy
// Node allocation
node('linux') {
    // Stage definition
    stage('Checkout') {
        // Git checkout
        checkout scm
    }
    
    stage('Build') {
        // Shell command
        sh 'make build'
    }
}
```

### Advanced Scripted Examples

```groovy
// Complex control flow
node {
    def buildNumber = env.BUILD_NUMBER.toInteger()
    
    stage('Checkout') {
        checkout scm
    }
    
    stage('Build') {
        try {
            sh 'make build'
        } catch (Exception e) {
            echo "Build failed: ${e.message}"
            currentBuild.result = 'FAILURE'
            throw e
        }
    }
    
    stage('Test') {
        parallel(
            'unit': {
                sh 'make test-unit'
            },
            'integration': {
                sh 'make test-integration'
            }
        )
    }
    
    // Conditional logic
    if (env.BRANCH_NAME == 'main') {
        stage('Deploy') {
            echo 'Deploying to production'
        }
    } else {
        stage('Deploy to Staging') {
            echo 'Deploying to staging'
        }
    }
}

// Dynamic stage generation
def stages = ['dev', 'staging', 'production']
stages.each { environment ->
    node {
        stage("Deploy to ${environment}") {
            echo "Deploying to ${environment}"
        }
    }
}

// Functions
def deployApp(String env, String version) {
    echo "Deploying ${version} to ${env}"
    sh "kubectl set image deployment/app app=${version} -n ${env}"
}

node {
    stage('Deploy') {
        deployApp('production', '1.0.0')
    }
}

// Timeout
node {
    timeout(time: 30, unit: 'MINUTES') {
        stage('Long Running Task') {
            sh 'long-command'
        }
    }
}

// Retry
node {
    retry(3) {
        sh 'flaky-command'
    }
}

// Credentials
node {
    stage('Deploy') {
        withCredentials([
            usernamePassword(
                credentialsId: 'aws-credentials',
                usernameVariable: 'AWS_ACCESS_KEY_ID',
                passwordVariable: 'AWS_SECRET_ACCESS_KEY'
            )
        ]) {
            sh 'aws s3 cp file.txt s3://bucket/'
        }
    }
}
```

### Declarative vs Scripted Comparison

| Aspect | Declarative | Scripted |
|--------|-------------|----------|
| **Syntax** | Structured DSL | Groovy code |
| **Learning Curve** | Easier | Steeper (requires Groovy) |
| **Validation** | Pre-execution | Runtime |
| **Error Messages** | Better | Less clear |
| **Flexibility** | Limited | Full Groovy power |
| **Blue Ocean** | Full support | Limited |
| **Use Case** | Standard pipelines | Complex logic, dynamic stages |
| **script { }** | For Groovy code | Native |

**When to Use Scripted**:
- Complex conditional logic
- Dynamic stage generation
- Need full Groovy capabilities
- Migrating from older pipelines

**When to Use Declarative**:
- Standard CI/CD workflows
- Team consistency
- Better error messages
- Blue Ocean visualization

---

## Shared Libraries

Reusable pipeline code across multiple projects.

### Library Structure

```
jenkins-shared-library/
├── vars/                        # Global variables (pipeline steps)
│   ├── buildJava.groovy
│   ├── buildNodejs.groovy
│   ├── deployToKubernetes.groovy
│   └── sendNotification.groovy
├── src/
│   └── com/
│       └── company/
│           └── jenkins/
│               ├── Docker.groovy      # Classes
│               ├── Git.groovy
│               └── Slack.groovy
└── resources/                   # Non-Groovy resources
    ├── templates/
    │   └── Dockerfile.template
    └── scripts/
        └── deploy.sh
```

### Shared Library Configuration

**Global Configuration** (Jenkins → Manage Jenkins → Configure System → Global Pipeline Libraries):

```groovy
// In JCasC
unclassified:
  globalLibraries:
    libraries:
      - name: 'my-shared-library'
        retriever:
          modernSCM:
            scm:
              git:
                remote: 'https://github.com/company/jenkins-shared-library.git'
                credentialsId: 'github-credentials'
        defaultVersion: 'main'
        implicit: false  # Don't load automatically
        allowVersionOverride: true
```

**Using Library in Jenkinsfile**:

```groovy
// Load entire library
@Library('my-shared-library') _

// Load specific version
@Library('my-shared-library@v1.0.0') _

// Load multiple libraries
@Library(['lib1', 'lib2']) _

// Load with import
@Library('my-shared-library') import com.company.jenkins.Docker

pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                // Use var from library
                buildJava version: '17', goals: 'clean package'
            }
        }
    }
}
```

### vars/ Examples

**vars/buildJava.groovy**:
```groovy
// Simple variable (call method)
def call(Map config = [:]) {
    def javaVersion = config.version ?: '11'
    def mavenGoals = config.goals ?: 'clean install'
    
    pipeline {
        agent {
            docker {
                image "maven:3.8-openjdk-${javaVersion}"
            }
        }
        stages {
            stage('Build') {
                steps {
                    sh "mvn ${mavenGoals}"
                }
            }
            stage('Test') {
                steps {
                    sh 'mvn test'
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
```

**vars/deployToKubernetes.groovy**:
```groovy
def call(Map config) {
    def namespace = config.namespace
    def manifest = config.manifest
    def credentialsId = config.credentialsId ?: 'kubeconfig'
    
    withCredentials([file(credentialsId: credentialsId, variable: 'KUBECONFIG')]) {
        sh """
            kubectl apply -f ${manifest} -n ${namespace}
            kubectl rollout status deployment/\$(yq e '.metadata.name' ${manifest}) -n ${namespace}
        """
    }
}

// Usage in Jenkinsfile:
// deployToKubernetes namespace: 'production', manifest: 'k8s/deployment.yaml'
```

**vars/sendNotification.groovy**:
```groovy
def call(Map config) {
    def status = config.status ?: currentBuild.currentResult
    def channel = config.channel ?: '#builds'
    
    def color = 'good'
    if (status == 'FAILURE') {
        color = 'danger'
    } else if (status == 'UNSTABLE') {
        color = 'warning'
    }
    
    slackSend(
        channel: channel,
        color: color,
        message: """
Build ${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER}
Branch: ${env.BRANCH_NAME}
URL: ${env.BUILD_URL}
        """.trim()
    )
}
```

### src/ Classes

**src/com/company/jenkins/Docker.groovy**:
```groovy
package com.company.jenkins

class Docker implements Serializable {
    def script
    
    Docker(script) {
        this.script = script
    }
    
    def build(String imageName, String tag, String dockerfile = 'Dockerfile') {
        script.sh "docker build -t ${imageName}:${tag} -f ${dockerfile} ."
    }
    
    def push(String imageName, String tag, String registry = '') {
        def fullImage = registry ? "${registry}/${imageName}:${tag}" : "${imageName}:${tag}"
        script.sh "docker tag ${imageName}:${tag} ${fullImage}"
        script.sh "docker push ${fullImage}"
    }
    
    def scan(String imageName, String tag) {
        script.sh "trivy image ${imageName}:${tag}"
    }
}

// Usage in Jenkinsfile:
// @Library('my-shared-library') import com.company.jenkins.Docker
//
// node {
//     def docker = new Docker(this)
//     docker.build('myapp', '1.0.0')
//     docker.scan('myapp', '1.0.0')
//     docker.push('myapp', '1.0.0', 'registry.company.com')
// }
```

**src/com/company/jenkins/Git.groovy**:
```groovy
package com.company.jenkins

class Git implements Serializable {
    def script
    
    Git(script) {
        this.script = script
    }
    
    def getCommitSha() {
        return script.sh(
            script: 'git rev-parse HEAD',
            returnStdout: true
        ).trim()
    }
    
    def getShortCommitSha() {
        return script.sh(
            script: 'git rev-parse --short HEAD',
            returnStdout: true
        ).trim()
    }
    
    def getCommitMessage() {
        return script.sh(
            script: 'git log -1 --pretty=%B',
            returnStdout: true
        ).trim()
    }
    
    def getAuthor() {
        return script.sh(
            script: 'git log -1 --pretty=%an',
            returnStdout: true
        ).trim()
    }
    
    def hasChanges(String path) {
        def exitCode = script.sh(
            script: "git diff --quiet HEAD~1 HEAD -- ${path}",
            returnStatus: true
        )
        return exitCode != 0
    }
}
```

### resources/ Usage

**resources/templates/Dockerfile.template**:
```dockerfile
FROM ${BASE_IMAGE}

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE ${PORT}

ENTRYPOINT ["java", "-jar", "app.jar"]
```

**vars/buildDockerFromTemplate.groovy**:
```groovy
def call(Map config) {
    def template = libraryResource 'templates/Dockerfile.template'
    
    def dockerfile = template
        .replace('${BASE_IMAGE}', config.baseImage)
        .replace('${PORT}', config.port ?: '8080')
    
    writeFile file: 'Dockerfile', text: dockerfile
    
    sh "docker build -t ${config.imageName} ."
}
```

---

## Advanced Patterns

### Parallel Stages

```groovy
pipeline {
    agent any
    
    stages {
        stage('Parallel Tests') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'make test-unit'
                    }
                }
                stage('Integration Tests') {
                    agent { label 'integration-test-node' }
                    steps {
                        sh 'make test-integration'
                    }
                }
                stage('E2E Tests') {
                    steps {
                        sh 'make test-e2e'
                    }
                }
            }
        }
        
        stage('Parallel Deployments') {
            parallel {
                stage('Deploy Region US') {
                    steps {
                        deployToRegion('us-east-1')
                    }
                }
                stage('Deploy Region EU') {
                    steps {
                        deployToRegion('eu-west-1')
                    }
                }
                stage('Deploy Region APAC') {
                    steps {
                        deployToRegion('ap-southeast-1')
                    }
                }
            }
        }
    }
}

// With failFast
pipeline {
    agent any
    stages {
        stage('Tests') {
            failFast true  // Stop all parallel stages on first failure
            parallel {
                stage('Test 1') { steps { sh 'test1' } }
                stage('Test 2') { steps { sh 'test2' } }
                stage('Test 3') { steps { sh 'test3' } }
            }
        }
    }
}
```

### Matrix Builds

```groovy
pipeline {
    agent none
    
    stages {
        stage('Build Matrix') {
            matrix {
                agent any
                
                axes {
                    axis {
                        name 'JAVA_VERSION'
                        values '11', '17', '21'
                    }
                    axis {
                        name 'OS'
                        values 'linux', 'windows'
                    }
                }
                
                excludes {
                    exclude {
                        axis {
                            name 'JAVA_VERSION'
                            values '21'
                        }
                        axis {
                            name 'OS'
                            values 'windows'
                        }
                    }
                }
                
                stages {
                    stage('Build') {
                        steps {
                            echo "Building on ${OS} with Java ${JAVA_VERSION}"
                            sh "java -version"
                            sh "mvn clean package -Djava.version=${JAVA_VERSION}"
                        }
                    }
                    
                    stage('Test') {
                        steps {
                            sh "mvn test"
                        }
                    }
                }
            }
        }
    }
}
```

### Dynamic Stages

```groovy
def environments = ['dev', 'staging', 'production']

pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
        
        stage('Deploy All') {
            steps {
                script {
                    def parallelStages = environments.collectEntries { env ->
                        ["Deploy to ${env}": {
                            stage("Deploy ${env}") {
                                echo "Deploying to ${env}"
                                sh "kubectl apply -f k8s/${env}/"
                            }
                        }]
                    }
                    parallel parallelStages
                }
            }
        }
    }
}
```

---

## Production Examples

### Example 1: Java Maven Multi-Module Build

```groovy
@Library('jenkins-shared-library') _

pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.9-eclipse-temurin-17
    command:
    - cat
    tty: true
    resources:
      requests:
        memory: "3Gi"
        cpu: "2000m"
      limits:
        memory: "6Gi"
        cpu: "4000m"
    volumeMounts:
    - name: maven-cache
      mountPath: /root/.m2
  - name: sonar
    image: sonarsource/sonar-scanner-cli:latest
    command:
    - cat
    tty: true
  volumes:
  - name: maven-cache
    persistentVolumeClaim:
      claimName: maven-cache-pvc
'''
            defaultContainer 'maven'
        }
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 1, unit: 'HOURS')
        timestamps()
        ansiColor('xterm')
    }
    
    environment {
        MAVEN_OPTS = '-Xmx3072m -XX:MaxPermSize=512m'
        SONAR_HOST_URL = 'https://sonarqube.company.com'
        SONAR_TOKEN = credentials('sonarqube-token')
        NEXUS_CREDENTIALS = credentials('nexus-deploy')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.GIT_BRANCH_NAME = env.BRANCH_NAME ?: 'unknown'
                }
            }
        }
        
        stage('Build') {
            steps {
                sh '''
                    mvn clean compile \
                      -T 4C \
                      -DskipTests \
                      -Drevision=${BUILD_NUMBER} \
                      -Dsha1=${GIT_COMMIT_SHORT}
                '''
            }
        }
        
        stage('Parallel Quality Checks') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh '''
                            mvn test \
                              -Dmaven.test.failure.ignore=true \
                              -Drevision=${BUILD_NUMBER}
                        '''
                        junit testResults: '**/target/surefire-reports/*.xml',
                              allowEmptyResults: false
                    }
                }
                
                stage('Integration Tests') {
                    steps {
                        sh '''
                            mvn verify \
                              -Pintegration-tests \
                              -DskipUnitTests \
                              -Dmaven.test.failure.ignore=true
                        '''
                        junit testResults: '**/target/failsafe-reports/*.xml',
                              allowEmptyResults: true
                    }
                }
                
                stage('Code Coverage') {
                    steps {
                        sh 'mvn jacoco:report'
                        jacoco execPattern: '**/target/jacoco.exec',
                               classPattern: '**/target/classes',
                               sourcePattern: '**/src/main/java'
                    }
                }
            }
        }
        
        stage('SonarQube Analysis') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    changeRequest()
                }
            }
            steps {
                container('sonar') {
                    script {
                        def sonarArgs = "-Dsonar.projectKey=${env.JOB_NAME.replaceAll('/', ':')}"
                        
                        if (env.CHANGE_ID) {
                            // Pull request analysis
                            sonarArgs += " -Dsonar.pullrequest.key=${env.CHANGE_ID}"
                            sonarArgs += " -Dsonar.pullrequest.branch=${env.CHANGE_BRANCH}"
                            sonarArgs += " -Dsonar.pullrequest.base=${env.CHANGE_TARGET}"
                        } else {
                            // Branch analysis
                            sonarArgs += " -Dsonar.branch.name=${env.BRANCH_NAME}"
                        }
                        
                        sh """
                            sonar-scanner \
                              -Dsonar.host.url=${SONAR_HOST_URL} \
                              -Dsonar.login=${SONAR_TOKEN} \
                              ${sonarArgs} \
                              -Dsonar.java.binaries=**/target/classes \
                              -Dsonar.coverage.jacoco.xmlReportPaths=**/target/site/jacoco/jacoco.xml
                        """
                    }
                }
                
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        
        stage('Package') {
            steps {
                sh '''
                    mvn package \
                      -DskipTests \
                      -Drevision=${BUILD_NUMBER} \
                      -Dsha1=${GIT_COMMIT_SHORT}
                '''
                
                archiveArtifacts artifacts: '**/target/*.jar',
                                 fingerprint: true
            }
        }
        
        stage('Publish to Nexus') {
            when {
                anyOf {
                    branch 'main'
                    branch 'release/*'
                }
            }
            steps {
                configFileProvider([configFile(fileId: 'maven-settings-nexus', variable: 'MAVEN_SETTINGS')]) {
                    sh '''
                        mvn deploy \
                          -s ${MAVEN_SETTINGS} \
                          -DskipTests \
                          -Drevision=${BUILD_NUMBER}
                    '''
                }
            }
        }
        
        stage('Build Docker Image') {
            when {
                branch pattern: 'main|release/.*|hotfix/.*', comparator: 'REGEXP'
            }
            steps {
                script {
                    def imageName = 'company/myapp'
                    def imageTag = "${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                    
                    sh """
                        docker build \
                          -t ${imageName}:${imageTag} \
                          -t ${imageName}:latest \
                          --build-arg JAR_FILE=target/*.jar \
                          .
                    """
                    
                    // Security scan
                    sh "trivy image --severity HIGH,CRITICAL ${imageName}:${imageTag}"
                    
                    // Push to registry
                    docker.withRegistry('https://registry.company.com', 'docker-registry-credentials') {
                        sh "docker push ${imageName}:${imageTag}"
                        sh "docker push ${imageName}:latest"
                    }
                }
            }
        }
    }
    
    post {
        always {
            cleanWs()
        }
        
        success {
            sendNotification status: 'SUCCESS', channel: '#builds'
        }
        
        failure {
            sendNotification status: 'FAILURE', channel: '#builds'
            
            emailext(
                subject: "Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: """
Build: ${env.BUILD_URL}
Branch: ${env.BRANCH_NAME}
Commit: ${env.GIT_COMMIT_SHORT}

Console: ${env.BUILD_URL}console
                """,
                to: '${DEFAULT_RECIPIENTS}',
                recipientProviders: [developers(), requestor()]
            )
        }
        
        unstable {
            sendNotification status: 'UNSTABLE', channel: '#builds'
        }
    }
}
```

### Example 2: Node.js Application with NPM Workspaces

```groovy
pipeline {
    agent {
        docker {
            image 'node:20-alpine'
            args '-v npm-cache:/root/.npm'
        }
    }
    
    options {
        buildDiscarder(logRotator(daysToKeepStr: '30', numToKeepStr: '50'))
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }
    
    environment {
        NPM_CONFIG_CACHE = '/root/.npm'
        NODE_ENV = 'production'
        CODECOV_TOKEN = credentials('codecov-token')
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm ci --workspaces'
            }
        }
        
        stage('Lint') {
            steps {
                sh 'npm run lint --workspaces'
            }
        }
        
        stage('Build') {
            steps {
                sh 'npm run build --workspaces'
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm run test:unit --workspaces -- --coverage'
                        publishHTML([
                            reportDir: 'coverage',
                            reportFiles: 'index.html',
                            reportName: 'Coverage Report'
                        ])
                    }
                }
                
                stage('E2E Tests') {
                    agent {
                        docker {
                            image 'mcr.microsoft.com/playwright:v1.40.0'
                        }
                    }
                    steps {
                        sh 'npm run test:e2e'
                        publishHTML([
                            reportDir: 'playwright-report',
                            reportFiles: 'index.html',
                            reportName: 'Playwright Report'
                        ])
                    }
                }
            }
        }
        
        stage('Package') {
            steps {
                sh '''
                    tar -czf app-${BUILD_NUMBER}.tar.gz \
                      --exclude=node_modules \
                      --exclude=.git \
                      .
                '''
                archiveArtifacts artifacts: 'app-*.tar.gz', fingerprint: true
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                sh '''
                    npm run deploy -- --env=staging
                '''
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            input {
                message 'Deploy to production?'
                ok 'Deploy'
                submitter 'ops-team'
            }
            steps {
                sh 'npm run deploy -- --env=production'
            }
        }
    }
    
    post {
        always {
            junit testResults: '**/junit.xml', allowEmptyResults: true
            cleanWs()
        }
    }
}
```

### Example 3: Docker Build with Multi-Stage and Security Scanning

```groovy
pipeline {
    agent any
    
    environment {
        IMAGE_NAME = 'company/webapp'
        REGISTRY = 'registry.company.com'
        REGISTRY_CREDENTIALS = credentials('docker-registry')
        TRIVY_CACHE_DIR = '/var/jenkins_home/.trivy'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.IMAGE_TAG = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}-${env.GIT_COMMIT_SHORT}"
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                script {
                    sh """
                        docker build \
                          -t ${IMAGE_NAME}:${IMAGE_TAG} \
                          -t ${IMAGE_NAME}:${BRANCH_NAME}-latest \
                          --cache-from ${IMAGE_NAME}:${BRANCH_NAME}-latest \
                          --build-arg BUILDKIT_INLINE_CACHE=1 \
                          .
                    """
                }
            }
        }
        
        stage('Security Scanning') {
            parallel {
                stage('Trivy Vulnerability Scan') {
                    steps {
                        sh """
                            docker run --rm \
                              -v /var/run/docker.sock:/var/run/docker.sock \
                              -v ${TRIVY_CACHE_DIR}:/root/.cache/ \
                              aquasec/trivy:latest image \
                              --severity HIGH,CRITICAL \
                              --exit-code 1 \
                              --no-progress \
                              ${IMAGE_NAME}:${IMAGE_TAG}
                        """
                    }
                }
                
                stage('Hadolint Dockerfile Linting') {
                    steps {
                        sh '''
                            docker run --rm -i hadolint/hadolint < Dockerfile
                        '''
                    }
                }
                
                stage('Dockle Image Linting') {
                    steps {
                        sh """
                            docker run --rm \
                              -v /var/run/docker.sock:/var/run/docker.sock \
                              goodwithtech/dockle:latest \
                              --exit-code 1 \
                              --exit-level warn \
                              ${IMAGE_NAME}:${IMAGE_TAG}
                        """
                    }
                }
            }
        }
        
        stage('Push to Registry') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                sh """
                    echo ${REGISTRY_CREDENTIALS_PSW} | docker login ${REGISTRY} -u ${REGISTRY_CREDENTIALS_USR} --password-stdin
                    
                    docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY}/${IMAGE_NAME}:${BRANCH_NAME}-latest
                    
                    docker push ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker push ${REGISTRY}/${IMAGE_NAME}:${BRANCH_NAME}-latest
                """
            }
        }
        
        stage('Update Kubernetes Manifests') {
            when {
                branch 'main'
            }
            steps {
                dir('k8s-manifests-repo') {
                    git branch: 'main',
                        credentialsId: 'github-credentials',
                        url: 'https://github.com/company/k8s-manifests.git'
                    
                    sh """
                        yq eval -i '.spec.template.spec.containers[0].image = \"${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}\"' \
                          overlays/production/deployment.yaml
                        
                        git config user.email 'jenkins@company.com'
                        git config user.name 'Jenkins'
                        git add overlays/production/deployment.yaml
                        git commit -m 'Update webapp image to ${IMAGE_TAG}'
                        git push origin main
                    """
                }
            }
        }
    }
    
    post {
        always {
            sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG} || true"
            sh "docker rmi ${IMAGE_NAME}:${BRANCH_NAME}-latest || true"
        }
        
        success {
            slackSend(
                color: 'good',
                message: "Docker image built and pushed: ${REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}"
            )
        }
        
        failure {
            slackSend(
                color: 'danger',
                message: "Docker build failed: ${env.BUILD_URL}"
            )
        }
    }
}
```

### Example 4: Terraform Infrastructure Pipeline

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
        choice(
            name: 'ACTION',
            choices: ['plan', 'apply', 'destroy'],
            description: 'Terraform action'
        )
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'production'],
            description: 'Target environment'
        )
    }
    
    environment {
        AWS_CREDENTIALS = credentials('aws-credentials')
        TF_VAR_environment = "${params.ENVIRONMENT}"
        TF_IN_AUTOMATION = 'true'
        TF_CLI_ARGS = '-no-color'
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
                          -backend-config="region=us-east-1"
                    '''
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
                        def planExitCode = sh(
                            script: 'terraform plan -detailed-exitcode -out=tfplan',
                            returnStatus: true
                        )
                        
                        // Exit code 0 = no changes, 1 = error, 2 = changes present
                        if (planExitCode == 0) {
                            echo 'No infrastructure changes detected'
                            env.TF_CHANGES = 'false'
                        } else if (planExitCode == 2) {
                            echo 'Infrastructure changes detected'
                            env.TF_CHANGES = 'true'
                        } else {
                            error 'Terraform plan failed'
                        }
                        
                        sh 'terraform show -no-color tfplan > tfplan.txt'
                        archiveArtifacts artifacts: 'tfplan.txt'
                    }
                }
            }
        }
        
        stage('Terraform Apply Approval') {
            when {
                allOf {
                    expression { params.ACTION == 'apply' }
                    expression { env.TF_CHANGES == 'true' }
                }
            }
            steps {
                script {
                    def plan = readFile "environments/${params.ENVIRONMENT}/tfplan.txt"
                    
                    input(
                        message: "Review Terraform plan for ${params.ENVIRONMENT}",
                        ok: 'Apply Changes',
                        parameters: [
                            text(
                                name: 'PLAN_REVIEW',
                                defaultValue: plan,
                                description: 'Terraform Plan Output'
                            )
                        ],
                        submitter: 'ops-team,platform-team'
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
                expression { params.ACTION == 'destroy' }
            }
            steps {
                input(
                    message: "DANGER: Destroy ${params.ENVIRONMENT} infrastructure?",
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
                sh 'rm -f tfplan tfplan.txt'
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

### Example 5: Multi-Branch Pipeline with Environment Promotion

```groovy
// Jenkinsfile
@Library('jenkins-shared-library') _

def deploymentStages = [
    'feature/*': ['dev'],
    'develop': ['dev', 'int'],
    'release/*': ['dev', 'int', 'uat'],
    'main': ['dev', 'int', 'uat', 'production']
]

def getEnvironmentsForBranch(String branch) {
    for (pattern in deploymentStages.keySet()) {
        if (branch.matches(pattern)) {
            return deploymentStages[pattern]
        }
    }
    return ['dev']
}

pipeline {
    agent {
        kubernetes {
            yaml libraryResource('podtemplates/build-pod.yaml')
        }
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 2, unit: 'HOURS')
        disableConcurrentBuilds()
    }
    
    environment {
        APP_NAME = 'myapp'
        IMAGE_REGISTRY = 'registry.company.com'
        GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
        IMAGE_TAG = "${env.BRANCH_NAME.replaceAll('/', '-')}-${env.BUILD_NUMBER}-${GIT_COMMIT_SHORT}"
    }
    
    stages {
        stage('Build & Test') {
            stages {
                stage('Build') {
                    steps {
                        container('maven') {
                            sh 'mvn clean package -DskipTests'
                        }
                    }
                }
                
                stage('Test') {
                    parallel {
                        stage('Unit') {
                            steps {
                                container('maven') {
                                    sh 'mvn test'
                                    junit 'target/surefire-reports/*.xml'
                                }
                            }
                        }
                        stage('Integration') {
                            steps {
                                container('maven') {
                                    sh 'mvn verify -Pintegration-tests'
                                }
                            }
                        }
                    }
                }
                
                stage('Docker Build') {
                    steps {
                        container('kaniko') {
                            sh """
                                /kaniko/executor \
                                  --context=\${WORKSPACE} \
                                  --dockerfile=Dockerfile \
                                  --destination=${IMAGE_REGISTRY}/${APP_NAME}:${IMAGE_TAG} \
                                  --destination=${IMAGE_REGISTRY}/${APP_NAME}:${BRANCH_NAME}-latest \
                                  --cache=true \
                                  --cache-repo=${IMAGE_REGISTRY}/${APP_NAME}-cache
                            """
                        }
                    }
                }
            }
        }
        
        stage('Deploy') {
            steps {
                script {
                    def environments = getEnvironmentsForBranch(env.BRANCH_NAME)
                    
                    for (int i = 0; i < environments.size(); i++) {
                        def env_name = environments[i]
                        
                        stage("Deploy to ${env_name}") {
                            deployToEnvironment(
                                environment: env_name,
                                imageTag: env.IMAGE_TAG,
                                requireApproval: (env_name in ['uat', 'production'])
                            )
                            
                            if (env_name in ['uat', 'production']) {
                                stage("Smoke Tests ${env_name}") {
                                    runSmokeTests(environment: env_name)
                                }
                            }
                        }
                    }
                }
            }
        }
    }
    
    post {
        success {
            sendNotification status: 'SUCCESS'
        }
        failure {
            sendNotification status: 'FAILURE'
        }
        always {
            cleanWs()
        }
    }
}
```

---

## Summary

This chapter covered:

1. **Declarative Pipeline**: Complete syntax reference with all directives (agent, environment, parameters, triggers, options, tools, when, input, post)

2. **Scripted Pipeline**: Groovy-based imperative syntax for complex workflows

3. **Shared Libraries**: Reusable code organization (vars/, src/, resources/) for enterprise pipeline standardization

4. **Advanced Patterns**: Parallel stages, matrix builds, dynamic stage generation

5. **Production Examples**: Five complete, battle-tested Jenkinsfiles:
   - Java Maven multi-module with SonarQube
   - Node.js with NPM workspaces
   - Docker build with security scanning
   - Terraform infrastructure pipeline
   - Multi-branch with environment promotion

**Key Takeaways**:
- Declarative syntax for standard workflows, Scripted for complex logic
- Shared libraries reduce duplication across teams
- Parallel execution speeds up pipelines significantly
- Production pipelines require robust error handling, notifications, and approval gates

**Next**: [Part 3: Administration](./03-administration.md) - Enterprise security, distributed builds, high availability, and Configuration as Code.
