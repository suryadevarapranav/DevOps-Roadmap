# Part 3: Administration

## Table of Contents
1. [Security](#security)
2. [Distributed Builds](#distributed-builds)
3. [Backup and Restore](#backup-and-restore)
4. [High Availability](#high-availability)
5. [Configuration as Code](#configuration-as-code)
6. [Plugin Management](#plugin-management)
7. [Folder and RBAC Organization](#folder-and-rbac-organization)

---

## Security

### Authentication

#### 1. LDAP / Active Directory

**Configuration via Web UI**: Manage Jenkins → Configure Global Security → Security Realm → LDAP

**JCasC Configuration**:
```yaml
jenkins:
  securityRealm:
    ldap:
      configurations:
        - server: "ldap://ldap.company.com:389"
          rootDN: "dc=company,dc=com"
          userSearchBase: "ou=users"
          userSearch: "uid={0}"
          groupSearchBase: "ou=groups"
          groupSearchFilter: "member={0}"
          groupMembershipStrategy:
            fromGroupSearch:
              filter: "member={0}"
          managerDN: "cn=jenkins,ou=service-accounts,dc=company,dc=com"
          managerPasswordSecret: "${LDAP_MANAGER_PASSWORD}"
          displayNameAttributeName: "displayName"
          mailAddressAttributeName: "mail"
      cache:
        size: 100
        ttl: 300
      userIdStrategy: CaseInsensitive
      groupIdStrategy: CaseInsensitive
```

**Active Directory Configuration**:
```yaml
jenkins:
  securityRealm:
    ldap:
      configurations:
        - server: "ad.company.com:389"
          rootDN: "DC=company,DC=com"
          userSearchBase: "CN=Users"
          userSearch: "sAMAccountName={0}"
          groupSearchBase: "CN=Users"
          groupSearchFilter: "(&(objectClass=group)(member:1.2.840.113556.1.4.1941:={0}))"
          managerDN: "CN=Jenkins Service,CN=Users,DC=company,DC=com"
          managerPasswordSecret: "${AD_PASSWORD}"
      disableMailAddressResolver: false
      disableRolePrefixing: true
```

**Testing LDAP Connection**:
```bash
# From Jenkins server
ldapsearch -x \
  -H ldap://ldap.company.com:389 \
  -D "cn=jenkins,ou=service-accounts,dc=company,dc=com" \
  -w "password" \
  -b "ou=users,dc=company,dc=com" \
  "uid=testuser"
```

**LDAPS (Secure LDAP)**:
```yaml
jenkins:
  securityRealm:
    ldap:
      configurations:
        - server: "ldaps://ldap.company.com:636"
          rootDN: "dc=company,dc=com"
          # ... rest of config
      disableMailAddressResolver: false
```

**Certificate Trust** (for LDAPS):
```bash
# Import LDAP server certificate into Jenkins Java truststore
keytool -import \
  -trustcacerts \
  -alias ldap-server \
  -file ldap-cert.pem \
  -keystore /usr/lib/jvm/java-17-openjdk/lib/security/cacerts \
  -storepass changeit
```

#### 2. SAML 2.0

**Prerequisites**: SAML Plugin installed

**JCasC Configuration** (Okta Example):
```yaml
jenkins:
  securityRealm:
    saml:
      idpMetadataConfiguration:
        url: "https://company.okta.com/app/exk123abc/sso/saml/metadata"
        period: 1440  # Refresh interval in minutes
      
      displayNameAttributeName: "displayName"
      emailAttributeName: "email"
      groupsAttributeName: "groups"
      usernameAttributeName: "uid"
      
      maximumAuthenticationLifetime: 86400  # 24 hours
      
      usernameCaseConversion: "none"
      
      binding: "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
      
      encryptionData:
        keystorePath: "/var/jenkins_home/saml-keystore.jks"
        keystorePassword: "${SAML_KEYSTORE_PASSWORD}"
        privateKeyPassword: "${SAML_PRIVATE_KEY_PASSWORD}"
        privateKeyAlias: "saml-key"
```

**Azure AD SAML Configuration**:
```yaml
jenkins:
  securityRealm:
    saml:
      idpMetadataConfiguration:
        xml: |
          <?xml version="1.0" encoding="UTF-8"?>
          <EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata" 
                            entityID="https://sts.windows.net/tenant-id/">
            <!-- Azure AD metadata XML -->
          </EntityDescriptor>
      
      displayNameAttributeName: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name"
      emailAttributeName: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress"
      groupsAttributeName: "http://schemas.microsoft.com/ws/2008/06/identity/claims/groups"
      usernameAttributeName: "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier"
      
      advancedConfiguration:
        forceAuthn: false
        authnContextClassRef: "urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport"
        spEntityId: "https://jenkins.company.com/securityRealm/finishLogin"
```

**Generate SAML Keystore**:
```bash
# Generate key pair for SAML encryption
keytool -genkeypair \
  -alias saml-key \
  -keyalg RSA \
  -keysize 2048 \
  -keystore saml-keystore.jks \
  -storepass changeit \
  -keypass changeit \
  -dname "CN=jenkins.company.com, OU=IT, O=Company, L=City, ST=State, C=US" \
  -validity 3650

# Export certificate for IdP configuration
keytool -export \
  -alias saml-key \
  -keystore saml-keystore.jks \
  -storepass changeit \
  -file jenkins-saml.cer
```

#### 3. OIDC (OpenID Connect)

**Prerequisites**: OpenID Connect Authentication Plugin

**JCasC Configuration** (Okta Example):
```yaml
jenkins:
  securityRealm:
    oic:
      clientId: "0oa123abc456"
      clientSecret: "${OIDC_CLIENT_SECRET}"
      wellKnownOpenIDConfigurationUrl: "https://company.okta.com/.well-known/openid-configuration"
      
      tokenServerUrl: "https://company.okta.com/oauth2/v1/token"
      authorizationServerUrl: "https://company.okta.com/oauth2/v1/authorize"
      userInfoServerUrl: "https://company.okta.com/oauth2/v1/userinfo"
      
      userNameField: "email"
      fullNameFieldName: "name"
      emailFieldName: "email"
      groupsFieldName: "groups"
      
      scopes: "openid profile email groups"
      
      disableSslVerification: false
      logoutFromOpenidProvider: true
      
      postLogoutRedirectUrl: "https://jenkins.company.com"
```

**Azure AD OIDC Configuration**:
```yaml
jenkins:
  securityRealm:
    oic:
      clientId: "${AZURE_CLIENT_ID}"
      clientSecret: "${AZURE_CLIENT_SECRET}"
      wellKnownOpenIDConfigurationUrl: "https://login.microsoftonline.com/${AZURE_TENANT_ID}/v2.0/.well-known/openid-configuration"
      
      userNameField: "email"
      fullNameFieldName: "name"
      emailFieldName: "email"
      groupsFieldName: "groups"
      
      scopes: "openid profile email"
```

### Authorization

#### 1. Matrix-Based Security

**Project-Based Matrix Authorization**:
```yaml
jenkins:
  authorizationStrategy:
    projectMatrix:
      permissions:
        # Anonymous read access (optional)
        - "Overall/Read:anonymous"
        
        # Administrators (full access)
        - "Overall/Administer:admin"
        - "Overall/Administer:jenkins-admins"
        
        # Developers (standard access)
        - "Overall/Read:authenticated"
        - "Job/Build:developers"
        - "Job/Cancel:developers"
        - "Job/Read:developers"
        - "Job/Workspace:developers"
        - "Run/Replay:developers"
        - "Run/Update:developers"
        - "View/Read:developers"
        
        # Operations team (deployment)
        - "Overall/Read:ops-team"
        - "Job/Build:ops-team"
        - "Job/Cancel:ops-team"
        - "Job/Configure:ops-team"
        - "Job/Read:ops-team"
        - "Credentials/View:ops-team"
        
        # QA team (view only)
        - "Overall/Read:qa-team"
        - "Job/Read:qa-team"
        - "View/Read:qa-team"
```

**Granular Permissions Matrix**:

| Permission Category | Permission | Description |
|---------------------|------------|-------------|
| **Overall** | Administer | Full Jenkins administration |
| | Read | View Jenkins homepage |
| | RunScripts | Execute Groovy scripts |
| | Manage | Configure Jenkins settings |
| **Credentials** | Create | Create credentials |
| | Delete | Delete credentials |
| | Update | Update credentials |
| | View | View credential IDs |
| **Job** | Build | Trigger builds |
| | Cancel | Cancel running builds |
| | Configure | Edit job configuration |
| | Create | Create new jobs |
| | Delete | Delete jobs |
| | Discover | Discover job existence |
| | Read | View job details |
| | Workspace | Access job workspace |
| **Run** | Delete | Delete build history |
| | Replay | Replay pipeline |
| | Update | Edit build description |
| **View** | Configure | Edit view configuration |
| | Create | Create views |
| | Delete | Delete views |
| | Read | View contents |
| **Agent** | Build | Use agent for builds |
| | Configure | Configure agent |
| | Connect | Connect/disconnect agent |
| | Create | Create new agents |
| | Delete | Delete agents |

#### 2. Role-Based Authorization Strategy

**Prerequisites**: Role-based Authorization Strategy Plugin

**JCasC Configuration**:
```yaml
jenkins:
  authorizationStrategy:
    roleBased:
      roles:
        global:
          - name: "admin"
            description: "Jenkins administrators"
            permissions:
              - "Overall/Administer"
            assignments:
              - "admin"
              - "jenkins-admins"
          
          - name: "developer"
            description: "Standard developers"
            permissions:
              - "Overall/Read"
              - "Job/Build"
              - "Job/Cancel"
              - "Job/Read"
              - "Job/Workspace"
              - "View/Read"
            assignments:
              - "developers"
          
          - name: "viewer"
            description: "Read-only access"
            permissions:
              - "Overall/Read"
              - "Job/Read"
              - "View/Read"
            assignments:
              - "qa-team"
              - "managers"
        
        items:
          - name: "production-deployer"
            description: "Production deployment access"
            pattern: "production/.*"
            permissions:
              - "Job/Build"
              - "Job/Cancel"
              - "Job/Configure"
              - "Job/Read"
            assignments:
              - "ops-team"
          
          - name: "feature-developer"
            description: "Feature branch access"
            pattern: "feature/.*"
            permissions:
              - "Job/Build"
              - "Job/Cancel"
              - "Job/Read"
            assignments:
              - "developers"
```

#### 3. Folder-Level Security

**Prerequisites**: Folders Plugin with Authorization

**JCasC Configuration**:
```yaml
jenkins:
  authorizationStrategy:
    globalMatrix:
      permissions:
        - "Overall/Administer:admin"
        - "Overall/Read:authenticated"

unclassified:
  cloudBeesFolder:
    # Folder-level properties defined in folder config
```

**Folder Configuration XML** (example: `jobs/team-a/config.xml`):
```xml
<com.cloudbees.hudson.plugins.folder.Folder>
  <properties>
    <com.cloudbees.hudson.plugins.folder.properties.AuthorizationMatrixProperty>
      <inheritanceStrategy class="org.jenkinsci.plugins.matrixauth.inheritance.InheritParentStrategy"/>
      <permission>hudson.model.Item.Build:team-a-developers</permission>
      <permission>hudson.model.Item.Cancel:team-a-developers</permission>
      <permission>hudson.model.Item.Configure:team-a-leads</permission>
      <permission>hudson.model.Item.Read:team-a-developers</permission>
      <permission>hudson.model.Item.Read:team-a-leads</permission>
    </com.cloudbees.hudson.plugins.folder.properties.AuthorizationMatrixProperty>
  </properties>
</com.cloudbees.hudson.plugins.folder.Folder>
```

### Credentials Management

#### Credential Types and Scopes

**Credential Types**:
1. **Username with password**: Basic authentication
2. **SSH Username with private key**: Git, SSH agents
3. **Secret text**: API tokens, passwords
4. **Secret file**: Kubeconfig, keystore files
5. **Certificate**: TLS client certificates
6. **Docker certificates**: Docker registry auth

**Credential Scopes**:
- **System**: Available only to Jenkins system operations (not in jobs)
- **Global**: Available to all jobs and agents
- **Folder**: Scoped to specific folder and descendants

**JCasC Credentials Configuration**:
```yaml
credentials:
  system:
    domainCredentials:
      - credentials:
          # Username/Password
          - usernamePassword:
              id: "github-credentials"
              username: "jenkins-bot"
              password: "${GITHUB_TOKEN}"
              scope: GLOBAL
              description: "GitHub API token"
          
          # SSH Private Key
          - basicSSHUserPrivateKey:
              id: "ssh-deploy-key"
              username: "git"
              privateKeySource:
                directEntry:
                  privateKey: "${SSH_PRIVATE_KEY}"
              scope: GLOBAL
              description: "Deployment SSH key"
          
          # Secret Text
          - string:
              id: "api-token"
              secret: "${API_TOKEN}"
              scope: GLOBAL
              description: "External API token"
          
          # Secret File
          - file:
              id: "kubeconfig"
              fileName: "kubeconfig.yaml"
              secretBytes: "${base64:${KUBECONFIG_CONTENT}}"
              scope: GLOBAL
              description: "Kubernetes config"
          
          # AWS Credentials (plugin-specific)
          - aws:
              id: "aws-credentials"
              accessKey: "${AWS_ACCESS_KEY_ID}"
              secretKey: "${AWS_SECRET_ACCESS_KEY}"
              scope: GLOBAL
              description: "AWS credentials"
          
          # Certificate
          - certificate:
              id: "client-cert"
              password: "${CERT_PASSWORD}"
              keyStoreSource:
                fileOnMaster:
                  keyStoreFile: "/var/jenkins_home/certs/client.p12"
              scope: SYSTEM
              description: "TLS client certificate"
```

**Using Credentials in Pipelines**:
```groovy
pipeline {
    agent any
    
    stages {
        stage('Example') {
            steps {
                // Username/Password binding
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-credentials',
                        usernameVariable: 'GH_USER',
                        passwordVariable: 'GH_TOKEN'
                    )
                ]) {
                    sh 'curl -u $GH_USER:$GH_TOKEN https://api.github.com/user'
                }
                
                // SSH key
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'ssh-deploy-key',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh 'ssh -i $SSH_KEY $SSH_USER@server.com "deploy.sh"'
                }
                
                // Secret text
                withCredentials([
                    string(credentialsId: 'api-token', variable: 'API_TOKEN')
                ]) {
                    sh 'curl -H "Authorization: Bearer $API_TOKEN" https://api.company.com'
                }
                
                // Secret file
                withCredentials([
                    file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')
                ]) {
                    sh 'kubectl --kubeconfig=$KUBECONFIG get pods'
                }
            }
        }
    }
}
```

#### Credential Security Best Practices

1. **Scope Appropriately**: Use System scope for Jenkins-only operations, Global for jobs
2. **Folder-Level Credentials**: Isolate team credentials in folders
3. **External Secret Management**: Integrate with HashiCorp Vault, AWS Secrets Manager
4. **Credential Rotation**: Automate rotation via API/CLI
5. **Audit Logging**: Enable credential usage logging (Audit Trail plugin)
6. **Mask Secrets**: Jenkins automatically masks credential values in logs

**HashiCorp Vault Integration**:
```yaml
jenkins:
  securityRealm:
    # ... auth config

unclassified:
  hashicorpVault:
    vaultUrl: "https://vault.company.com"
    vaultCredentialId: "vault-approle"
    skipSslVerification: false
    timeout: 60
    engineVersion: 2

credentials:
  system:
    domainCredentials:
      - credentials:
          - vaultAppRole:
              id: "vault-approle"
              path: "approle"
              roleId: "${VAULT_ROLE_ID}"
              secretId: "${VAULT_SECRET_ID}"
              scope: SYSTEM
```

**AWS Secrets Manager Integration**:
```yaml
credentials:
  system:
    domainCredentials:
      - credentials:
          # Reference secret from AWS Secrets Manager
          - awsSecretsManager:
              id: "database-password"
              secretId: "prod/database/password"
              region: "us-east-1"
              credentialsId: "aws-credentials"
```

### CSRF Protection

**Enable CSRF Protection** (default in modern Jenkins):
```yaml
jenkins:
  crumbIssuer:
    standard:
      excludeClientIPFromCrumb: false
```

**API Token Usage** (when CSRF is enabled):
```bash
# Get crumb
CRUMB=$(curl -s -u admin:token 'http://jenkins.company.com/crumbIssuer/api/xml?xpath=concat(//crumbRequestField,":",//crumb)')

# Use crumb in API call
curl -X POST \
  -H "$CRUMB" \
  -u admin:token \
  http://jenkins.company.com/job/myjob/build
```

### Script Approval

**Script Security Plugin**: Sandboxes Groovy scripts in pipelines

**Manual Approval Required For**:
- New Groovy methods not in whitelist
- Shared library code changes
- Inline scripts with sensitive operations

**Script Approval UI**: Manage Jenkins → In-process Script Approval

**Pre-Approve Scripts** (JCasC):
```yaml
security:
  scriptApproval:
    approvedSignatures:
      - "method groovy.lang.GroovyObject invokeMethod java.lang.String java.lang.Object"
      - "new java.util.HashMap"
      - "staticMethod java.lang.System getenv java.lang.String"
```

### Agent-to-Controller Security

**Agent-to-Controller Security Subsystem**: Prevents agents from accessing controller resources

**Enabled by Default** (Jenkins 2.204+)

**File Access Rules**: Control which files agents can access on controller

**JCasC Configuration**:
```yaml
jenkins:
  remotingSecurity:
    enabled: true
```

**Customize Rules** (via Script Console):
```groovy
import jenkins.security.s2m.AdminWhitelistRule

def rule = new AdminWhitelistRule()
rule.setMasterKillSwitch(false)

// Allow specific paths
rule.add("hudson.FilePath read /var/jenkins_home/userContent/.*")
rule.add("hudson.FilePath write /var/jenkins_home/userContent/uploads/.*")

jenkins.model.Jenkins.instance.getInjector()
    .getInstance(jenkins.security.s2m.AdminWhitelistRule.class)
    .setMasterKillSwitch(false)
```

---

## Distributed Builds

### Permanent Agents

#### SSH Agent Configuration

**JCasC Configuration**:
```yaml
jenkins:
  nodes:
    - permanent:
        name: "linux-agent-01"
        remoteFS: "/var/jenkins"
        numExecutors: 4
        mode: NORMAL
        labelString: "linux docker maven"
        launcher:
          ssh:
            host: "192.168.1.100"
            port: 22
            credentialsId: "ssh-agent-key"
            javaPath: "/usr/bin/java"
            jvmOptions: "-Xmx1024m"
            maxNumRetries: 3
            retryWaitTime: 15
            sshHostKeyVerificationStrategy:
              manuallyTrustedKeyVerificationStrategy:
                requireInitialManualTrust: false
        nodeProperties:
          - envVars:
              env:
                - key: "MAVEN_OPTS"
                  value: "-Xmx2048m"
                - key: "NODE_ENV"
                  value: "production"
        retentionStrategy:
          demand:
            inDemandDelay: 1
            idleDelay: 10
```

**Agent Setup Script** (on agent machine):
```bash
#!/bin/bash
# setup-jenkins-agent.sh

# Install Java
apt-get update
apt-get install -y openjdk-17-jre-headless

# Create Jenkins user
useradd -m -s /bin/bash jenkins

# Create workspace directory
mkdir -p /var/jenkins
chown jenkins:jenkins /var/jenkins

# Add Jenkins controller SSH public key
mkdir -p /home/jenkins/.ssh
cat >> /home/jenkins/.ssh/authorized_keys <<'EOF'
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDExamplePublicKey jenkins@controller
EOF

chmod 700 /home/jenkins/.ssh
chmod 600 /home/jenkins/.ssh/authorized_keys
chown -R jenkins:jenkins /home/jenkins/.ssh

# Install build tools
apt-get install -y \
  git \
  maven \
  docker.io \
  build-essential

# Add jenkins user to docker group
usermod -aG docker jenkins

echo "Agent setup complete"
```

#### JNLP Agent Configuration

**JCasC Configuration**:
```yaml
jenkins:
  nodes:
    - permanent:
        name: "windows-agent-01"
        remoteFS: "C:\\Jenkins"
        numExecutors: 2
        mode: EXCLUSIVE
        labelString: "windows dotnet"
        launcher:
          jnlp:
            workDirSettings:
              disabled: false
              internalDir: "remoting"
              failIfWorkDirIsMissing: false
            webSocket: true
            tunnel: "jenkins.company.com:50000"
        retentionStrategy:
          always:
```

**Windows Agent Service Setup**:
```powershell
# Download agent.jar from Jenkins UI
Invoke-WebRequest -Uri "http://jenkins.company.com/jnlpJars/agent.jar" -OutFile "C:\Jenkins\agent.jar"

# Get secret from Jenkins UI (Manage Jenkins → Nodes → <node> → Secret)
$secret = "abc123def456"
$jenkinsUrl = "http://jenkins.company.com"
$agentName = "windows-agent-01"

# Create service wrapper
$wrapperXml = @"
<service>
  <id>jenkins-agent</id>
  <name>Jenkins Agent</name>
  <description>Jenkins Agent Service</description>
  <executable>C:\Program Files\Java\jdk-17\bin\java.exe</executable>
  <arguments>-Xmx1024m -jar "C:\Jenkins\agent.jar" -jnlpUrl ${jenkinsUrl}/computer/${agentName}/slave-agent.jnlp -secret ${secret} -workDir "C:\Jenkins"</arguments>
  <logmode>rotate</logmode>
</service>
"@

$wrapperXml | Out-File -FilePath "C:\Jenkins\jenkins-agent.xml" -Encoding UTF8

# Install as Windows service using winsw
# Download winsw from https://github.com/winsw/winsw
C:\Jenkins\winsw.exe install C:\Jenkins\jenkins-agent.xml
Start-Service jenkins-agent
```

### Cloud Agents

#### Kubernetes Plugin

**Complete JCasC Configuration**:
```yaml
jenkins:
  clouds:
    - kubernetes:
        name: "kubernetes"
        serverUrl: "https://kubernetes.default"
        namespace: "jenkins-agents"
        jenkinsUrl: "http://jenkins.jenkins.svc.cluster.local:8080"
        jenkinsTunnel: "jenkins-agent.jenkins.svc.cluster.local:50000"
        credentialsId: "kubernetes-service-account"
        connectTimeout: 300
        readTimeout: 300
        maxRequestsPerHost: 32
        retentionTimeout: 5
        
        templates:
          # Maven build pod
          - name: "maven-agent"
            label: "maven"
            namespace: "jenkins-agents"
            nodeUsageMode: NORMAL
            idleMinutes: 5
            
            containers:
              - name: "maven"
                image: "maven:3.9-eclipse-temurin-17"
                alwaysPullImage: false
                workingDir: "/home/jenkins/agent"
                command: "/bin/sh -c"
                args: "cat"
                ttyEnabled: true
                resourceRequestCpu: "1000m"
                resourceRequestMemory: "2Gi"
                resourceLimitCpu: "2000m"
                resourceLimitMemory: "4Gi"
            
            volumes:
              - persistentVolumeClaim:
                  claimName: "maven-cache"
                  mountPath: "/root/.m2"
                  readOnly: false
            
            yaml: |
              spec:
                securityContext:
                  runAsUser: 1000
                  fsGroup: 1000
                affinity:
                  nodeAffinity:
                    requiredDuringSchedulingIgnoredDuringExecution:
                      nodeSelectorTerms:
                      - matchExpressions:
                        - key: workload-type
                          operator: In
                          values:
                          - ci
          
          # Docker build pod (with DinD sidecar)
          - name: "docker-agent"
            label: "docker"
            namespace: "jenkins-agents"
            idleMinutes: 5
            
            containers:
              - name: "docker"
                image: "docker:24-cli"
                command: "/bin/sh -c"
                args: "cat"
                ttyEnabled: true
                envVars:
                  - envVar:
                      key: "DOCKER_HOST"
                      value: "tcp://localhost:2375"
              
              - name: "dind"
                image: "docker:24-dind"
                privileged: true
                envVars:
                  - envVar:
                      key: "DOCKER_TLS_CERTDIR"
                      value: ""
            
            volumes:
              - emptyDirVolume:
                  mountPath: "/var/lib/docker"
                  memory: false
          
          # Node.js build pod
          - name: "nodejs-agent"
            label: "nodejs"
            namespace: "jenkins-agents"
            idleMinutes: 5
            
            containers:
              - name: "nodejs"
                image: "node:20-alpine"
                command: "/bin/sh -c"
                args: "cat"
                ttyEnabled: true
                resourceRequestCpu: "500m"
                resourceRequestMemory: "1Gi"
                resourceLimitCpu: "1000m"
                resourceLimitMemory: "2Gi"
            
            volumes:
              - persistentVolumeClaim:
                  claimName: "npm-cache"
                  mountPath: "/root/.npm"
                  readOnly: false
```

**PersistentVolumeClaim for Caching** (Maven/NPM):
```yaml
# maven-cache-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: maven-cache
  namespace: jenkins-agents
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs
  resources:
    requests:
      storage: 50Gi

---
# npm-cache-pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: npm-cache
  namespace: jenkins-agents
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs
  resources:
    requests:
      storage: 20Gi
```

**Service Account for Jenkins Controller**:
```yaml
# jenkins-agent-sa.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins-agent
  namespace: jenkins

---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: jenkins-agent-role
  namespace: jenkins-agents
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/exec", "pods/log"]
    verbs: ["get", "list", "watch", "create", "delete", "update", "patch"]
  - apiGroups: [""]
    resources: ["secrets", "configmaps"]
    verbs: ["get", "list"]
  - apiGroups: [""]
    resources: ["persistentvolumeclaims"]
    verbs: ["get", "list"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: jenkins-agent-rolebinding
  namespace: jenkins-agents
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: jenkins-agent-role
subjects:
  - kind: ServiceAccount
    name: jenkins-agent
    namespace: jenkins
```

#### Docker Plugin

**JCasC Configuration**:
```yaml
jenkins:
  clouds:
    - docker:
        name: "docker"
        dockerApi:
          dockerHost:
            uri: "unix:///var/run/docker.sock"
        
        templates:
          - labelString: "docker-maven"
            dockerTemplateBase:
              image: "maven:3.9-eclipse-temurin-17"
              volumes:
                - "/var/jenkins_home/.m2:/root/.m2"
              environmentsString: |
                MAVEN_OPTS=-Xmx2048m
            remoteFs: "/home/jenkins"
            connector:
              attach:
                user: "jenkins"
            instanceCapStr: "10"
            retentionStrategy:
              idleMinutes: 10
```

#### AWS EC2 Plugin

**JCasC Configuration**:
```yaml
jenkins:
  clouds:
    - amazonEC2:
        name: "aws-ec2"
        region: "us-east-1"
        credentialsId: "aws-credentials"
        privateKey: "${EC2_SSH_PRIVATE_KEY}"
        instanceCapStr: "10"
        
        templates:
          - ami: "ami-0c55b159cbfafe1f0"  # Amazon Linux 2 AMI
            labels: "aws linux"
            description: "AWS EC2 Linux Agent"
            remoteFS: "/home/ec2-user/jenkins"
            type: T3Micro
            securityGroups: "jenkins-agent-sg"
            subnetId: "subnet-12345"
            tags:
              - name: "Name"
                value: "jenkins-agent"
              - name: "Environment"
                value: "production"
            connectionStrategy: PRIVATE_IP
            associatePublicIp: false
            iamInstanceProfile: "jenkins-agent-profile"
            stopOnTerminate: false
            idleTerminationMinutes: "30"
            minimumNumberOfInstances: 0
            minimumNumberOfSpareInstances: 0
            initScript: |
              #!/bin/bash
              sudo yum update -y
              sudo amazon-linux-extras install java-openjdk17 -y
              sudo yum install git docker -y
              sudo systemctl start docker
              sudo usermod -aG docker ec2-user
```

---

## Backup and Restore

### Backup Strategies

#### 1. Filesystem Backup

**Backup Script with Rsync**:
```bash
#!/bin/bash
# jenkins-backup-rsync.sh

JENKINS_HOME="/var/jenkins_home"
BACKUP_BASE="/backup/jenkins"
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
BACKUP_DIR="${BACKUP_BASE}/${TIMESTAMP}"

# Create backup directory
mkdir -p "${BACKUP_DIR}"

# Rsync with exclusions
rsync -av \
  --exclude='workspace' \
  --exclude='war' \
  --exclude='cache' \
  --exclude='logs' \
  --exclude='*.log' \
  --exclude='.git' \
  "${JENKINS_HOME}/" \
  "${BACKUP_DIR}/"

# Create tarball
cd "${BACKUP_BASE}"
tar -czf "jenkins-${TIMESTAMP}.tar.gz" "${TIMESTAMP}"
rm -rf "${TIMESTAMP}"

# Retention (keep 30 days)
find "${BACKUP_BASE}" -name "jenkins-*.tar.gz" -mtime +30 -delete

# Upload to S3 (optional)
aws s3 cp "jenkins-${TIMESTAMP}.tar.gz" "s3://company-backups/jenkins/"

echo "Backup completed: jenkins-${TIMESTAMP}.tar.gz"
```

#### 2. ThinBackup Plugin

**Installation**: Install "ThinBackup" plugin

**JCasC Configuration**:
```yaml
unclassified:
  thinBackup:
    backupPath: "/var/backups/jenkins"
    fullBackupSchedule: "H 2 * * 0"  # Weekly full backup
    diffBackupSchedule: "H 2 * * 1-6"  # Daily differential
    maxNumberOfBackups: 10
    excludedFilesRegex: ".*\\.log$|.*\\.tmp$"
    backupBuildResults: true
    backupBuildArchive: false
    backupUserContents: true
    backupNextBuildNumber: true
    backupBuildsToKeepOnly: true
    cleanupDiff: true
    moveOldBackupsToZipFile: true
    backupAdditionalFiles: false
```

#### 3. Kubernetes Volume Snapshots

**VolumeSnapshot Resource**:
```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: jenkins-snapshot-20260513
  namespace: jenkins
spec:
  volumeSnapshotClassName: csi-aws-vsc
  source:
    persistentVolumeClaimName: jenkins-pvc
```

**Automated Snapshot CronJob**:
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: jenkins-backup
  namespace: jenkins
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: jenkins-backup-sa
          containers:
            - name: snapshot
              image: bitnami/kubectl:latest
              command:
                - /bin/bash
                - -c
                - |
                  TIMESTAMP=$(date +%Y%m%d-%H%M%S)
                  kubectl create -f - <<EOF
                  apiVersion: snapshot.storage.k8s.io/v1
                  kind: VolumeSnapshot
                  metadata:
                    name: jenkins-snapshot-${TIMESTAMP}
                    namespace: jenkins
                  spec:
                    volumeSnapshotClassName: csi-aws-vsc
                    source:
                      persistentVolumeClaimName: jenkins-pvc
                  EOF
                  
                  # Cleanup old snapshots (keep 30 days)
                  kubectl get volumesnapshot -n jenkins \
                    -o json | jq -r '.items[] | select(.metadata.creationTimestamp < (now - 2592000 | strftime("%Y-%m-%dT%H:%M:%SZ"))) | .metadata.name' | \
                    xargs -I {} kubectl delete volumesnapshot {} -n jenkins
          restartPolicy: OnFailure
```

### Restore Procedures

#### Filesystem Restore

```bash
#!/bin/bash
# jenkins-restore.sh

BACKUP_FILE="$1"
JENKINS_HOME="/var/jenkins_home"

if [ -z "$BACKUP_FILE" ]; then
  echo "Usage: $0 <backup-file.tar.gz>"
  exit 1
fi

# Stop Jenkins
systemctl stop jenkins

# Backup current state (safety)
mv "${JENKINS_HOME}" "${JENKINS_HOME}.before-restore.$(date +%Y%m%d-%H%M%S)"

# Extract backup
mkdir -p "${JENKINS_HOME}"
tar -xzf "${BACKUP_FILE}" -C "${JENKINS_HOME}"

# Fix permissions
chown -R jenkins:jenkins "${JENKINS_HOME}"

# Start Jenkins
systemctl start jenkins

echo "Restore completed from ${BACKUP_FILE}"
```

#### Kubernetes PVC Restore from Snapshot

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: jenkins-pvc-restored
  namespace: jenkins
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 100Gi
  dataSource:
    name: jenkins-snapshot-20260513
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
```

---

## High Availability

### Active-Passive Configuration

**Architecture**:
```
                ┌─────────────────┐
                │  Load Balancer  │
                │   (HAProxy)     │
                └────────┬────────┘
                         │
         ┌───────────────┴───────────────┐
         │                               │
┌────────▼────────┐            ┌────────▼────────┐
│ Jenkins Active  │            │ Jenkins Standby │
│   (Primary)     │            │   (Passive)     │
└────────┬────────┘            └────────┬────────┘
         │                               │
         └───────────────┬───────────────┘
                         │
                ┌────────▼────────┐
                │  Shared Storage │
                │  (NFS/EFS/AFS)  │
                └─────────────────┘
```

**HAProxy Configuration**:
```
# /etc/haproxy/haproxy.cfg

global
    log /dev/log local0
    maxconn 4096

defaults
    log global
    mode http
    option httplog
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend jenkins_frontend
    bind *:80
    default_backend jenkins_backend

backend jenkins_backend
    balance roundrobin
    option httpchk HEAD /login HTTP/1.1\r\nHost:\ jenkins.company.com
    http-check expect status 200
    
    server jenkins-primary 192.168.1.10:8080 check inter 5000 rise 2 fall 3
    server jenkins-standby 192.168.1.11:8080 check inter 5000 rise 2 fall 3 backup
```

**Shared JENKINS_HOME Considerations**:
- **NFS**: Simplest, but performance concerns (file locking)
- **EFS** (AWS): Managed NFS, good performance
- **Azure Files**: Managed SMB, suitable for Windows agents
- **GlusterFS**: Distributed, better performance than NFS

**Keepalived for IP Failover** (alternative to HAProxy):
```
# /etc/keepalived/keepalived.conf (Primary)

vrrp_instance VI_1 {
    state MASTER
    interface eth0
    virtual_router_id 51
    priority 101
    advert_int 1
    
    authentication {
        auth_type PASS
        auth_pass secret123
    }
    
    virtual_ipaddress {
        192.168.1.100/24 dev eth0
    }
    
    track_script {
        check_jenkins
    }
}

vrrp_script check_jenkins {
    script "/usr/local/bin/check_jenkins.sh"
    interval 5
    fall 2
    rise 2
}
```

**Health Check Script**:
```bash
#!/bin/bash
# /usr/local/bin/check_jenkins.sh

HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/login)

if [ "$HTTP_CODE" = "200" ]; then
    exit 0
else
    exit 1
fi
```

### Kubernetes High Availability

**StatefulSet for Jenkins Controller**:
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: jenkins
  namespace: jenkins
spec:
  serviceName: jenkins
  replicas: 1  # Single active controller
  selector:
    matchLabels:
      app: jenkins
  template:
    metadata:
      labels:
        app: jenkins
    spec:
      serviceAccountName: jenkins
      securityContext:
        fsGroup: 1000
      
      initContainers:
        - name: volume-permissions
          image: busybox:latest
          command: ["sh", "-c", "chown -R 1000:1000 /var/jenkins_home"]
          volumeMounts:
            - name: jenkins-home
              mountPath: /var/jenkins_home
      
      containers:
        - name: jenkins
          image: jenkins/jenkins:lts-jdk17
          imagePullPolicy: IfNotPresent
          
          ports:
            - containerPort: 8080
              name: http
            - containerPort: 50000
              name: agent
          
          env:
            - name: JAVA_OPTS
              value: "-Xmx4096m -Djenkins.install.runSetupWizard=false"
            - name: CASC_JENKINS_CONFIG
              value: "/var/jenkins_config/jenkins.yaml"
          
          resources:
            requests:
              cpu: "2000m"
              memory: "4Gi"
            limits:
              cpu: "4000m"
              memory: "8Gi"
          
          volumeMounts:
            - name: jenkins-home
              mountPath: /var/jenkins_home
            - name: jenkins-config
              mountPath: /var/jenkins_config
          
          livenessProbe:
            httpGet:
              path: /login
              port: 8080
            initialDelaySeconds: 90
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
          
          readinessProbe:
            httpGet:
              path: /login
              port: 8080
            initialDelaySeconds: 60
            periodSeconds: 10
            timeoutSeconds: 5
            failureThreshold: 3
      
      volumes:
        - name: jenkins-config
          configMap:
            name: jenkins-config
  
  volumeClaimTemplates:
    - metadata:
        name: jenkins-home
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: gp3
        resources:
          requests:
            storage: 100Gi
```

---

## Configuration as Code

### Complete JCasC Example

```yaml
# jenkins.yaml

jenkins:
  systemMessage: "Production Jenkins - Managed by Configuration as Code"
  numExecutors: 0  # No builds on controller
  scmCheckoutRetryCount: 3
  mode: NORMAL
  
  quietPeriod: 5
  disableRememberMe: false
  
  # Security
  securityRealm:
    ldap:
      configurations:
        - server: "ldap://ldap.company.com:389"
          rootDN: "dc=company,dc=com"
          userSearchBase: "ou=users"
          userSearch: "uid={0}"
          groupSearchBase: "ou=groups"
          managerDN: "cn=jenkins,ou=service,dc=company,dc=com"
          managerPasswordSecret: "${LDAP_PASSWORD}"
          displayNameAttributeName: "displayName"
          mailAddressAttributeName: "mail"
      cache:
        size: 100
        ttl: 300
  
  authorizationStrategy:
    projectMatrix:
      permissions:
        - "Overall/Administer:jenkins-admins"
        - "Overall/Read:authenticated"
        - "Job/Build:developers"
        - "Job/Cancel:developers"
        - "Job/Read:developers"
        - "Job/Workspace:developers"
        - "View/Read:authenticated"
  
  # Disable CLI remoting
  remotingSecurity:
    enabled: true
  
  # Agent protocols
  agentProtocols:
    - "JNLP4-connect"
    - "Ping"
  
  # Clouds
  clouds:
    - kubernetes:
        name: "kubernetes"
        serverUrl: "https://kubernetes.default"
        namespace: "jenkins-agents"
        jenkinsUrl: "http://jenkins:8080"
        jenkinsTunnel: "jenkins-agent:50000"
        connectTimeout: 300
        readTimeout: 300
        templates:
          - name: "maven"
            label: "maven"
            containers:
              - name: "maven"
                image: "maven:3.9-eclipse-temurin-17"
                command: "/bin/sh -c"
                args: "cat"
                ttyEnabled: true
                resourceRequestCpu: "1000m"
                resourceRequestMemory: "2Gi"
                resourceLimitCpu: "2000m"
                resourceLimitMemory: "4Gi"
  
  # Node monitors
  nodeMonitors:
    - "architecture"
    - "clock"
    - diskSpace:
        freeSpaceThreshold: "10GB"
    - "swapSpace"
    - "temporarySpace"
    - "responseTime"

# Credentials
credentials:
  system:
    domainCredentials:
      - credentials:
          - usernamePassword:
              id: "github-credentials"
              username: "jenkins-bot"
              password: "${GITHUB_TOKEN}"
              scope: GLOBAL
          - string:
              id: "sonarqube-token"
              secret: "${SONARQUBE_TOKEN}"
              scope: GLOBAL
          - file:
              id: "kubeconfig"
              fileName: "kubeconfig.yaml"
              secretBytes: "${base64:${KUBECONFIG}}"
              scope: GLOBAL

# Unclassified (plugin configurations)
unclassified:
  location:
    url: "https://jenkins.company.com"
    adminAddress: "jenkins@company.com"
  
  globalLibraries:
    libraries:
      - name: "shared-library"
        retriever:
          modernSCM:
            scm:
              git:
                remote: "https://github.com/company/jenkins-shared-library.git"
                credentialsId: "github-credentials"
        defaultVersion: "main"
        implicit: false
        allowVersionOverride: true
  
  gitLabServers:
    servers:
      - name: "GitLab"
        serverUrl: "https://gitlab.company.com"
        credentialsId: "gitlab-token"
        manageWebHooks: true
        manageSystemHooks: false
  
  sonarGlobalConfiguration:
    installations:
      - name: "SonarQube"
        serverUrl: "https://sonarqube.company.com"
        credentialsId: "sonarqube-token"
  
  slackNotifier:
    teamDomain: "company"
    tokenCredentialId: "slack-token"
    botUser: true
  
  mailer:
    smtpHost: "smtp.company.com"
    smtpPort: "587"
    useSsl: false
    useTls: true
    charset: "UTF-8"
    authentication:
      username: "jenkins@company.com"
      password: "${SMTP_PASSWORD}"
    defaultSuffix: "@company.com"
  
  timestamper:
    allPipelines: true

# Tool installations
tool:
  git:
    installations:
      - name: "Default"
        home: "/usr/bin/git"
  
  maven:
    installations:
      - name: "Maven-3.9"
        properties:
          - installSource:
              installers:
                - maven:
                    id: "3.9.6"
  
  jdk:
    installations:
      - name: "OpenJDK-17"
        properties:
          - installSource:
              installers:
                - adoptOpenJdkInstaller:
                    id: "jdk-17.0.10+7"
  
  dockerTool:
    installations:
      - name: "Docker-24"
        properties:
          - installSource:
              installers:
                - fromDocker:
                    version: "24.0.7"
```

### JCasC with Secrets from External Sources

#### Kubernetes Secrets

**Secret Resource**:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: jenkins-secrets
  namespace: jenkins
type: Opaque
stringData:
  ldap-password: "secret123"
  github-token: "ghp_abc123"
  sonarqube-token: "sqa_def456"
  smtp-password: "mail789"
```

**Mount in StatefulSet**:
```yaml
spec:
  template:
    spec:
      containers:
        - name: jenkins
          env:
            - name: LDAP_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: jenkins-secrets
                  key: ldap-password
            - name: GITHUB_TOKEN
              valueFrom:
                secretKeyRef:
                  name: jenkins-secrets
                  key: github-token
```

#### AWS Secrets Manager

**Fetch Secrets at Startup** (init container):
```yaml
initContainers:
  - name: fetch-secrets
    image: amazon/aws-cli:latest
    command:
      - /bin/bash
      - -c
      - |
        aws secretsmanager get-secret-value \
          --secret-id jenkins/production \
          --query SecretString \
          --output text > /secrets/env.sh
    env:
      - name: AWS_REGION
        value: "us-east-1"
    volumeMounts:
      - name: secrets
        mountPath: /secrets
```

---

## Plugin Management

### Plugin Update Strategy

**Conservative (Recommended for Production)**:
1. Test updates in staging Jenkins instance
2. Update only LTS-compatible versions
3. Monitor security advisories
4. Schedule maintenance windows

**Update via CLI**:
```bash
# List installed plugins
java -jar jenkins-cli.jar -s http://jenkins.company.com/ \
  -auth admin:token \
  list-plugins

# Install/update plugin
java -jar jenkins-cli.jar -s http://jenkins.company.com/ \
  -auth admin:token \
  install-plugin workflow-aggregator -restart

# Safe restart (wait for jobs to finish)
java -jar jenkins-cli.jar -s http://jenkins.company.com/ \
  -auth admin:token \
  safe-restart
```

### Plugin Dependency Resolution

**Check Dependencies**:
```groovy
// Script Console
Jenkins.instance.pluginManager.plugins.each { plugin ->
    println "${plugin.shortName}:${plugin.version}"
    plugin.dependencies.each { dep ->
        def installed = Jenkins.instance.pluginManager.getPlugin(dep.shortName)
        if (installed) {
            def versionMatch = installed.version >= dep.version
            println "  ${dep.shortName}: requires ${dep.version}, installed ${installed.version} [${versionMatch ? 'OK' : 'CONFLICT'}]"
        } else {
            println "  ${dep.shortName}: requires ${dep.version}, NOT INSTALLED"
        }
    }
}
```

---

## Folder and RBAC Organization

### Folder Structure

**Organizational Hierarchy**:
```
Jenkins (root)
├── Team-A/
│   ├── team-a-backend/
│   ├── team-a-frontend/
│   └── team-a-infrastructure/
├── Team-B/
│   ├── team-b-api/
│   └── team-b-worker/
├── Shared/
│   ├── shared-library-build/
│   └── common-infrastructure/
└── Operations/
    ├── jenkins-backup/
    └── monitoring/
```

**Folder-Level Configuration**:
```groovy
// Create folder via Groovy
import com.cloudbees.hudson.plugins.folder.Folder

def folderName = "Team-A"
def folder = Jenkins.instance.createProject(Folder.class, folderName)
folder.setDescription("Team A projects")
folder.save()

// Set folder-level credentials domain
import com.cloudbees.plugins.credentials.domains.Domain

def domain = new Domain(
    "team-a-credentials",
    "Credentials for Team A",
    []
)
folder.addProperty(new com.cloudbees.plugins.credentials.CredentialsProvider.FolderCredentialsProperty([domain]))
```

**Folder-Level RBAC** (via XML):
```xml
<com.cloudbees.hudson.plugins.folder.Folder>
  <properties>
    <com.cloudbees.hudson.plugins.folder.properties.AuthorizationMatrixProperty>
      <permission>hudson.model.Item.Build:team-a-developers</permission>
      <permission>hudson.model.Item.Cancel:team-a-developers</permission>
      <permission>hudson.model.Item.Read:team-a-developers</permission>
      <permission>hudson.model.Item.Configure:team-a-leads</permission>
      <permission>hudson.model.Item.Delete:team-a-leads</permission>
    </com.cloudbees.hudson.plugins.folder.properties.AuthorizationMatrixProperty>
  </properties>
</com.cloudbees.hudson.plugins.folder.Folder>
```

---

## Summary

This chapter covered:

1. **Security**: LDAP/AD, SAML, OIDC authentication; Matrix/Role-based authorization; Credential management with external secret stores

2. **Distributed Builds**: Permanent agents (SSH/JNLP), Cloud agents (Kubernetes, Docker, AWS EC2) with detailed configurations

3. **Backup/Restore**: Filesystem backups, ThinBackup plugin, Kubernetes volume snapshots, restore procedures

4. **High Availability**: Active-passive architecture with HAProxy/Keepalived, Kubernetes StatefulSet patterns

5. **Configuration as Code**: Complete JCasC examples with secrets management, external secret integration (Kubernetes, AWS)

6. **Plugin Management**: Update strategies, dependency resolution, CLI management

7. **Folder Organization**: Multi-tenant RBAC with folder-level permissions and credentials

**Next**: [Part 4: Integration Patterns](./04-integration-patterns.md) - Git, Docker, Kubernetes, artifact management, SonarQube, notifications, and IaC tool integrations.
