# Part 3: Identity and Security

## Table of Contents
1. [Microsoft Entra ID (Azure AD)](#microsoft-entra-id)
2. [Authentication and Authorization](#authentication-and-authorization)
3. [Managed Identities](#managed-identities)
4. [Role-Based Access Control (RBAC)](#rbac)
5. [Azure Key Vault](#azure-key-vault)
6. [Azure Policy](#azure-policy)
7. [Microsoft Defender for Cloud](#defender-for-cloud)
8. [Microsoft Sentinel](#microsoft-sentinel)
9. [Zero Trust Architecture](#zero-trust)

---

## Microsoft Entra ID

Microsoft Entra ID (formerly Azure Active Directory) is Azure's identity and access management service.

### Entra ID vs Active Directory

| Feature | Entra ID (Azure AD) | Active Directory (AD DS) |
|---------|---------------------|--------------------------|
| **Architecture** | Cloud-based, multi-tenant | On-premises, forest/domain |
| **Protocol** | OAuth 2.0, OIDC, SAML | Kerberos, NTLM, LDAP |
| **Primary Use** | Cloud apps, SaaS | Windows domain, Group Policy |
| **Objects** | Users, Groups, Apps | Users, Computers, OUs, GPOs |
| **Authentication** | Modern auth (token-based) | Password, Kerberos tickets |
| **Directory Structure** | Flat | Hierarchical (OUs, trees) |
| **Management** | Azure Portal, Graph API | AD Users & Computers, PowerShell |

### Entra ID Tiers

| Feature | Free | Premium P1 | Premium P2 |
|---------|------|------------|------------|
| **Price** | Included with Azure | $6/user/month | $9/user/month |
| **Users/Groups** | Unlimited | Unlimited | Unlimited |
| **SSO Apps** | 10 per user | Unlimited | Unlimited |
| **MFA** | Security defaults | Full MFA | Full MFA |
| **Conditional Access** | No | Yes | Yes |
| **Dynamic Groups** | No | Yes | Yes |
| **Self-Service Password** | Cloud only | Cloud + on-prem | Cloud + on-prem |
| **PIM** | No | No | Yes |
| **Identity Protection** | No | No | Yes |
| **Access Reviews** | No | Yes | Yes |

### Creating and Managing Users

```bash
# Create user
az ad user create \
  --display-name "Jane Doe" \
  --user-principal-name "jane.doe@contoso.com" \
  --password "TempPassword123!" \
  --force-change-password-next-sign-in true

# Create group
az ad group create \
  --display-name "Engineering Team" \
  --mail-nickname "engineering"

# Add user to group
az ad group member add \
  --group "Engineering Team" \
  --member-id $(az ad user show --id jane.doe@contoso.com --query id -o tsv)

# List users
az ad user list --output table

# Get user details
az ad user show --id "jane.doe@contoso.com"

# Delete user
az ad user delete --id "jane.doe@contoso.com"
```

**PowerShell:**
```powershell
# Connect to Azure AD
Connect-AzureAD

# Create user
New-AzureADUser -DisplayName "Jane Doe" `
  -UserPrincipalName "jane.doe@contoso.com" `
  -PasswordProfile (New-Object -TypeName Microsoft.Open.AzureAD.Model.PasswordProfile -Property @{
    Password = "TempPassword123!"
    ForceChangePasswordNextLogin = $true
  }) `
  -AccountEnabled $true

# Create group
New-AzureADGroup -DisplayName "Engineering Team" `
  -MailEnabled $false `
  -SecurityEnabled $true `
  -MailNickname "engineering"

# Add member to group
Add-AzureADGroupMember -ObjectId $groupId -RefObjectId $userId
```

### Hybrid Identity with Azure AD Connect

**Architecture:**
```
On-Premises                          Azure
┌─────────────────┐                 ┌─────────────────┐
│ Active Directory│                 │  Entra ID       │
│   (AD DS)       │                 │  (Azure AD)     │
│                 │                 │                 │
│ OU=Users        │                 │ Users           │
│ OU=Groups       │◄────Sync────────│ Groups          │
│ OU=Computers    │  Azure AD       │ Devices         │
│                 │   Connect       │                 │
└─────────────────┘                 └─────────────────┘
        │                                    │
        │                                    │
   Kerberos/NTLM                      OAuth 2.0/OIDC
        │                                    │
        ▼                                    ▼
┌─────────────────┐                 ┌─────────────────┐
│  On-Prem Apps   │                 │   Cloud Apps    │
│  (SharePoint,   │                 │   (Office 365,  │
│   Exchange)     │                 │    Azure)       │
└─────────────────┘                 └─────────────────┘
```

**Authentication Methods:**

| Method | Description | Use Case |
|--------|-------------|----------|
| **Password Hash Sync (PHS)** | Syncs password hashes to cloud | Simplest, most common |
| **Pass-Through Auth (PTA)** | Validates passwords on-premises | Keep passwords on-prem |
| **Federated (AD FS)** | Federation with AD FS | Complex, legacy requirement |

---

## Authentication and Authorization

### OAuth 2.0 Flow

**Authorization Code Flow (most common for web apps):**

```
User                    App                    Entra ID               Resource API
 │                      │                         │                        │
 │──Login Request───────►│                         │                        │
 │                      │                         │                        │
 │                      │──Redirect to Login──────►│                        │
 │                      │                         │                        │
 │◄─────────────────────────Login Page────────────│                        │
 │                      │                         │                        │
 │──Credentials─────────────────────────────────► │                        │
 │                      │                         │                        │
 │◄─────────────────────Authorization Code────────│                        │
 │                      │                         │                        │
 │──Auth Code───────────►│                         │                        │
 │                      │                         │                        │
 │                      │──Exchange Code for Token─►                        │
 │                      │                         │                        │
 │                      │◄──Access Token──────────│                        │
 │                      │                         │                        │
 │                      │──API Request (+ Token)──────────────────────────►│
 │                      │                         │                        │
 │                      │◄────────API Response────────────────────────────│
 │                      │                         │                        │
 │◄────Response─────────│                         │                        │
```

### OpenID Connect (OIDC)

OAuth 2.0 + Identity layer = OIDC

**ID Token (JWT) Structure:**
```json
{
  "header": {
    "typ": "JWT",
    "alg": "RS256",
    "kid": "xyz123"
  },
  "payload": {
    "iss": "https://login.microsoftonline.com/{tenant}/v2.0",
    "sub": "AAAAAAAAAAAAAAAAAAAAAIkzqFVrSaSaFHy782bbtaQ",
    "aud": "6cb04018-a3f5-46a7-b995-940c78f5aef3",
    "exp": 1536361411,
    "iat": 1536274711,
    "nbf": 1536274711,
    "name": "Jane Doe",
    "preferred_username": "jane.doe@contoso.com",
    "oid": "00000000-0000-0000-66f3-3332eca7ea81",
    "tid": "9188040d-6c67-4c5b-b112-36a304b66dad",
    "upn": "jane.doe@contoso.com",
    "email": "jane.doe@contoso.com"
  },
  "signature": "..."
}
```

### Conditional Access

Policy-based access control (requires Premium P1).

**Conditional Access Components:**

```
If [Assignments] Then [Access Controls]

Assignments:
├── Users and Groups (who)
├── Cloud Apps (what)
└── Conditions (when/where/how)
    ├── Sign-in risk
    ├── Device platform
    ├── Location
    ├── Client apps
    └── Device state

Access Controls:
├── Grant (Allow/Block)
│   ├── Require MFA
│   ├── Require compliant device
│   ├── Require hybrid Azure AD joined device
│   ├── Require approved client app
│   └── Require app protection policy
└── Session
    ├── Use app enforced restrictions
    ├── Use Conditional Access App Control
    └── Sign-in frequency
```

**Example Policies:**

```bash
# Require MFA for all users accessing Azure Management
az ad sp list --filter "displayName eq 'Azure Management'" --query [0].appId -o tsv
# App ID: 797f4846-ba00-4fd7-ba43-dac1f8f63013

# Create Conditional Access policy (via Azure Portal or Graph API)
# Policy: MFA for Azure Management
{
  "displayName": "Require MFA for Azure Management",
  "state": "enabled",
  "conditions": {
    "applications": {
      "includeApplications": ["797f4846-ba00-4fd7-ba43-dac1f8f63013"]
    },
    "users": {
      "includeUsers": ["All"]
    }
  },
  "grantControls": {
    "operator": "OR",
    "builtInControls": ["mfa"]
  }
}
```

**Common Conditional Access Policies:**

| Policy | Assignment | Control |
|--------|------------|---------|
| **MFA for Admins** | All admin roles | Require MFA |
| **MFA for Risky Sign-ins** | All users, high risk | Require MFA |
| **Block Legacy Auth** | All users, legacy clients | Block access |
| **Require Compliant Device** | All users, Office 365 | Require compliant device |
| **Block Untrusted Locations** | All users, non-trusted IPs | Block access |

---

## Managed Identities

Managed Identities eliminate the need for credentials in code.

### System-Assigned vs User-Assigned

| Feature | System-Assigned | User-Assigned |
|---------|-----------------|---------------|
| **Lifecycle** | Tied to resource | Independent |
| **Sharing** | No (1:1 with resource) | Yes (N:1 with resources) |
| **Use Case** | Single resource | Multiple resources |
| **Creation** | With resource | Separate resource |

**System-Assigned Identity Architecture:**
```
┌──────────────────┐
│   Azure VM       │
│                  │
│ System-Assigned  │──────► Entra ID (automatic)
│   Identity       │        │
│   (Principal ID) │        │ RBAC Assignment
└──────────────────┘        │
         │                  ▼
         │         ┌──────────────────┐
         │         │  Key Vault       │
         └────────►│  (Get Secrets)   │
                   └──────────────────┘
```

### Enable Managed Identity

**System-Assigned:**
```bash
# Enable on VM
az vm identity assign \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod"

# Get principal ID
PRINCIPAL_ID=$(az vm show \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod" \
  --query identity.principalId -o tsv)

# Grant access to Key Vault
az keyvault set-policy \
  --name "kv-webapp-prod" \
  --object-id $PRINCIPAL_ID \
  --secret-permissions get list

# Enable on App Service
az webapp identity assign \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001"

# Enable on Function App
az functionapp identity assign \
  --resource-group $RESOURCE_GROUP \
  --name "func-orders-prod-001"
```

**User-Assigned:**
```bash
# Create user-assigned identity
az identity create \
  --resource-group $RESOURCE_GROUP \
  --name "id-webapp-prod-001"

# Get identity details
IDENTITY_ID=$(az identity show \
  --resource-group $RESOURCE_GROUP \
  --name "id-webapp-prod-001" \
  --query id -o tsv)

PRINCIPAL_ID=$(az identity show \
  --resource-group $RESOURCE_GROUP \
  --name "id-webapp-prod-001" \
  --query principalId -o tsv)

# Assign to VM
az vm identity assign \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp01-prod" \
  --identities $IDENTITY_ID

# Assign to multiple VMs
az vm identity assign \
  --resource-group $RESOURCE_GROUP \
  --name "vm-webapp02-prod" \
  --identities $IDENTITY_ID
```

### Using Managed Identity in Code

**C# (.NET):**
```csharp
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

// Using DefaultAzureCredential (tries managed identity first)
var client = new SecretClient(
    new Uri("https://kv-webapp-prod.vault.azure.net/"),
    new DefaultAzureCredential()
);

KeyVaultSecret secret = await client.GetSecretAsync("DatabasePassword");
string password = secret.Value;
```

**Python:**
```python
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

# Using managed identity
credential = DefaultAzureCredential()
client = SecretClient(
    vault_url="https://kv-webapp-prod.vault.azure.net/",
    credential=credential
)

secret = client.get_secret("DatabasePassword")
password = secret.value
```

**Node.js:**
```javascript
const { DefaultAzureCredential } = require("@azure/identity");
const { SecretClient } = require("@azure/keyvault-secrets");

// Using managed identity
const credential = new DefaultAzureCredential();
const client = new SecretClient(
  "https://kv-webapp-prod.vault.azure.net/",
  credential
);

const secret = await client.getSecret("DatabasePassword");
const password = secret.value;
```

---

## RBAC

Role-Based Access Control (RBAC) is Azure's authorization system.

### RBAC Concepts

```
Who (Security Principal)
├── User
├── Group
├── Service Principal
└── Managed Identity

Can do What (Role Definition)
├── Actions (what can be done)
├── NotActions (exceptions)
├── DataActions (data plane operations)
└── NotDataActions (exceptions)

On Which Resources (Scope)
├── Management Group
├── Subscription
├── Resource Group
└── Resource
```

### Built-In Roles

| Role | Description | Use Case |
|------|-------------|----------|
| **Owner** | Full access + RBAC management | Subscription/RG admin |
| **Contributor** | Full access, no RBAC management | Dev/Ops teams |
| **Reader** | Read-only access | Auditors, monitoring |
| **User Access Administrator** | Manage RBAC only | Security team |
| **Virtual Machine Contributor** | Manage VMs (not network/storage) | VM admins |
| **Network Contributor** | Manage networks | Network team |
| **Storage Account Contributor** | Manage storage accounts | Storage admins |
| **SQL DB Contributor** | Manage SQL databases | Database admins |
| **Key Vault Administrator** | Full Key Vault access | Security admins |

### RBAC Assignment

```bash
# Grant Reader role at subscription level
az role assignment create \
  --assignee "jane.doe@contoso.com" \
  --role "Reader" \
  --scope "/subscriptions/$(az account show --query id -o tsv)"

# Grant Contributor role at resource group level
az role assignment create \
  --assignee "john.smith@contoso.com" \
  --role "Contributor" \
  --resource-group "rg-webapp-prod-eastus2-001"

# Grant specific role to managed identity
az role assignment create \
  --assignee $PRINCIPAL_ID \
  --role "Storage Blob Data Contributor" \
  --scope "/subscriptions/$(az account show --query id -o tsv)/resourceGroups/$RESOURCE_GROUP/providers/Microsoft.Storage/storageAccounts/stwebappprod"

# List role assignments
az role assignment list \
  --assignee "jane.doe@contoso.com" \
  --output table

# List role assignments at scope
az role assignment list \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --output table

# Delete role assignment
az role assignment delete \
  --assignee "jane.doe@contoso.com" \
  --role "Reader" \
  --resource-group "rg-webapp-prod-eastus2-001"
```

### Custom RBAC Roles

When built-in roles don't fit, create custom roles.

**Custom Role JSON:**
```json
{
  "Name": "Virtual Machine Operator",
  "IsCustom": true,
  "Description": "Can start, stop, and restart virtual machines",
  "Actions": [
    "Microsoft.Compute/virtualMachines/read",
    "Microsoft.Compute/virtualMachines/start/action",
    "Microsoft.Compute/virtualMachines/restart/action",
    "Microsoft.Compute/virtualMachines/deallocate/action"
  ],
  "NotActions": [],
  "DataActions": [],
  "NotDataActions": [],
  "AssignableScopes": [
    "/subscriptions/{subscription-id}"
  ]
}
```

**Create Custom Role:**
```bash
# Create from JSON file
az role definition create \
  --role-definition @vm-operator-role.json

# Update custom role
az role definition update \
  --role-definition @vm-operator-role.json

# Delete custom role
az role definition delete \
  --name "Virtual Machine Operator"

# List custom roles
az role definition list \
  --custom-role-only true \
  --output table
```

### Privileged Identity Management (PIM)

Just-in-time access for privileged roles (requires Premium P2).

**PIM Benefits:**
1. **Time-bound access**: Roles activated for limited duration
2. **Approval workflow**: Require approval for activation
3. **MFA enforcement**: Require MFA to activate
4. **Audit trail**: Track who activated what, when

**Activate PIM Role (PowerShell):**
```powershell
# Install module
Install-Module -Name Microsoft.Graph.Identity.Governance

# Connect
Connect-MgGraph -Scopes "RoleManagement.ReadWrite.Directory"

# Request role activation
New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest -BodyParameter @{
    Action = "selfActivate"
    PrincipalId = $userId
    RoleDefinitionId = $roleId
    DirectoryScopeId = "/"
    Justification = "Need to troubleshoot production issue"
    ScheduleInfo = @{
        StartDateTime = Get-Date
        Expiration = @{
            Type = "AfterDuration"
            Duration = "PT8H"  # 8 hours
        }
    }
}
```

---

## Azure Key Vault

Centralized secrets management.

### Key Vault Object Types

| Type | Description | Example |
|------|-------------|---------|
| **Secrets** | Any secret value | Passwords, connection strings, API keys |
| **Keys** | Cryptographic keys | RSA, EC keys for encryption |
| **Certificates** | X.509 certificates | SSL/TLS certificates |

### Create Key Vault

```bash
# Create Key Vault
az keyvault create \
  --resource-group $RESOURCE_GROUP \
  --name "kv-webapp-prod-eus2" \
  --location $LOCATION \
  --sku standard \
  --enabled-for-deployment true \
  --enabled-for-disk-encryption true \
  --enabled-for-template-deployment true

# Create Key Vault with soft delete and purge protection
az keyvault create \
  --resource-group $RESOURCE_GROUP \
  --name "kv-webapp-prod-eus2" \
  --location $LOCATION \
  --enable-soft-delete true \
  --soft-delete-retention-days 90 \
  --enable-purge-protection true
```

### Manage Secrets

```bash
# Set secret
az keyvault secret set \
  --vault-name "kv-webapp-prod-eus2" \
  --name "DatabasePassword" \
  --value "SuperSecretPassword123!"

# Get secret
az keyvault secret show \
  --vault-name "kv-webapp-prod-eus2" \
  --name "DatabasePassword"

# Get secret value only
az keyvault secret show \
  --vault-name "kv-webapp-prod-eus2" \
  --name "DatabasePassword" \
  --query value -o tsv

# List secrets
az keyvault secret list \
  --vault-name "kv-webapp-prod-eus2" \
  --output table

# Set secret with expiration
az keyvault secret set \
  --vault-name "kv-webapp-prod-eus2" \
  --name "ApiKey" \
  --value "abc123" \
  --expires "2025-12-31T23:59:59Z"

# Delete secret (soft delete)
az keyvault secret delete \
  --vault-name "kv-webapp-prod-eus2" \
  --name "OldApiKey"

# Recover deleted secret
az keyvault secret recover \
  --vault-name "kv-webapp-prod-eus2" \
  --name "OldApiKey"

# Purge deleted secret (permanent)
az keyvault secret purge \
  --vault-name "kv-webapp-prod-eus2" \
  --name "OldApiKey"
```

### Access Policies vs RBAC

**Access Policies (Legacy):**
```bash
# Grant secret permissions to user
az keyvault set-policy \
  --name "kv-webapp-prod-eus2" \
  --upn "jane.doe@contoso.com" \
  --secret-permissions get list set delete

# Grant secret permissions to managed identity
az keyvault set-policy \
  --name "kv-webapp-prod-eus2" \
  --object-id $PRINCIPAL_ID \
  --secret-permissions get list

# Remove access policy
az keyvault delete-policy \
  --name "kv-webapp-prod-eus2" \
  --upn "jane.doe@contoso.com"
```

**RBAC (Recommended):**
```bash
# Enable RBAC authorization on Key Vault
az keyvault update \
  --name "kv-webapp-prod-eus2" \
  --enable-rbac-authorization true

# Grant Key Vault Secrets Officer role
az role assignment create \
  --assignee "jane.doe@contoso.com" \
  --role "Key Vault Secrets Officer" \
  --scope $(az keyvault show --name "kv-webapp-prod-eus2" --query id -o tsv)

# Grant Key Vault Secrets User role (read-only)
az role assignment create \
  --assignee $PRINCIPAL_ID \
  --role "Key Vault Secrets User" \
  --scope $(az keyvault show --name "kv-webapp-prod-eus2" --query id -o tsv)
```

### Key Vault References in App Service

```bash
# Set app setting with Key Vault reference
az webapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --settings \
    "DatabasePassword=@Microsoft.KeyVault(VaultName=kv-webapp-prod-eus2;SecretName=DatabasePassword)"

# Or with full URI
az webapp config appsettings set \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --settings \
    "DatabasePassword=@Microsoft.KeyVault(SecretUri=https://kv-webapp-prod-eus2.vault.azure.net/secrets/DatabasePassword/)"
```

---

## Azure Policy

Policy-driven governance and compliance.

### Policy Components

```
Initiative (Policy Set)
├── Policy Definition 1
│   ├── If (condition)
│   └── Then (effect)
├── Policy Definition 2
└── Policy Definition 3

Assignment
├── Scope (where it applies)
├── Parameters (configuration)
└── Exemptions (exceptions)
```

### Policy Effects

| Effect | Description | Use Case |
|--------|-------------|----------|
| **Deny** | Block resource creation/update | Prevent non-compliant resources |
| **Audit** | Log non-compliance | Reporting, awareness |
| **Append** | Add properties to resource | Auto-tag resources |
| **Modify** | Change resource properties | Fix non-compliant resources |
| **DeployIfNotExists** | Deploy related resource | Auto-deploy monitoring agent |
| **AuditIfNotExists** | Audit related resource | Check for backup configuration |
| **Disabled** | Don't evaluate policy | Testing, troubleshooting |

### Common Built-In Policies

```bash
# List built-in policies
az policy definition list --query "[?policyType=='BuiltIn'].{Name:displayName, ID:name}" --output table

# Popular policies:
# - Allowed locations
# - Allowed resource types
# - Not allowed resource types
# - Require tag and its value
# - Inherit tag from resource group
# - Require secure transfer for storage accounts
# - Require SQL Server 12.0
# - Audit VMs that do not use managed disks
```

### Assign Policy

**Enforce Allowed Locations:**
```bash
# Get policy definition ID
POLICY_ID=$(az policy definition list \
  --query "[?displayName=='Allowed locations'].id" -o tsv)

# Assign policy to subscription
az policy assignment create \
  --name "allowed-locations" \
  --display-name "Allowed Locations (East US 2, Central US)" \
  --policy $POLICY_ID \
  --params '{
    "listOfAllowedLocations": {
      "value": ["eastus2", "centralus"]
    }
  }' \
  --scope "/subscriptions/$(az account show --query id -o tsv)"

# Assign to resource group
az policy assignment create \
  --name "allowed-locations-rg" \
  --policy $POLICY_ID \
  --params @allowed-locations-params.json \
  --resource-group "rg-webapp-prod-eastus2-001"
```

**Require Tags:**
```bash
# Require "CostCenter" tag
POLICY_ID=$(az policy definition list \
  --query "[?displayName=='Require a tag and its value on resources'].id" -o tsv)

az policy assignment create \
  --name "require-costcenter-tag" \
  --display-name "Require CostCenter Tag" \
  --policy $POLICY_ID \
  --params '{
    "tagName": {"value": "CostCenter"},
    "tagValue": {"value": "12345"}
  }' \
  --scope "/subscriptions/$(az account show --query id -o tsv)"
```

### Custom Policy Definition

**Example: Deny public IP creation:**
```json
{
  "mode": "All",
  "policyRule": {
    "if": {
      "field": "type",
      "equals": "Microsoft.Network/publicIPAddresses"
    },
    "then": {
      "effect": "deny"
    }
  },
  "parameters": {}
}
```

**Create Custom Policy:**
```bash
# Create policy definition
az policy definition create \
  --name "deny-public-ip" \
  --display-name "Deny Public IP Creation" \
  --description "Prevents creation of public IP addresses" \
  --rules @deny-public-ip-rule.json \
  --mode All

# Assign custom policy
az policy assignment create \
  --name "no-public-ips" \
  --policy "deny-public-ip" \
  --resource-group "rg-webapp-prod-eastus2-001"
```

### Policy Compliance

```bash
# Check compliance state
az policy state list \
  --resource-group "rg-webapp-prod-eastus2-001" \
  --query "[].{Resource:resourceId, Compliant:complianceState}" \
  --output table

# Get compliance summary
az policy state summarize \
  --resource-group "rg-webapp-prod-eastus2-001"

# Trigger compliance scan
az policy state trigger-scan \
  --resource-group "rg-webapp-prod-eastus2-001"
```

---

## Defender for Cloud

Unified security management and threat protection.

### Defender for Cloud Plans

| Plan | Coverage | Cost |
|------|----------|------|
| **Free** | Security posture, recommendations | Included |
| **Defender for Servers** | VM threat detection, vulnerability assessment | ~$15/server/month |
| **Defender for App Service** | App Service threat detection | ~$15/App Service Plan/month |
| **Defender for Storage** | Storage threat detection | ~$10/storage account/month |
| **Defender for SQL** | SQL threat detection | ~$15/server/month |
| **Defender for Kubernetes** | AKS threat detection | ~$7/vCore/month |
| **Defender for Container Registries** | Image scanning | ~$0.29/image |

### Enable Defender for Cloud

```bash
# Enable Defender for Servers
az security pricing create \
  --name "VirtualMachines" \
  --tier "Standard"

# Enable Defender for App Service
az security pricing create \
  --name "AppServices" \
  --tier "Standard"

# Enable Defender for Storage
az security pricing create \
  --name "StorageAccounts" \
  --tier "Standard"

# Enable Defender for SQL
az security pricing create \
  --name "SqlServers" \
  --tier "Standard"

# Enable Defender for Kubernetes
az security pricing create \
  --name "KubernetesService" \
  --tier "Standard"

# View pricing tiers
az security pricing list --output table
```

### Secure Score

Defender for Cloud calculates a Secure Score (0-100%) based on security recommendations.

**Score Calculation:**
```
Secure Score = (Healthy Resources / Total Resources) × 100
```

**View Secure Score:**
```bash
# Get secure score
az security secure-scores list --output table

# Get recommendations
az security assessment list --output table

# Get specific assessment
az security assessment show \
  --name "4fb6c0a0-1137-42c7-a1c7-4bd37c91de8d" \
  --output json
```

### Security Recommendations

Common recommendations:
1. Enable MFA for accounts with owner permissions
2. Install endpoint protection
3. Apply system updates
4. Enable disk encryption
5. Restrict access to management ports
6. Apply network security groups
7. Enable auditing on SQL servers
8. Remove deprecated accounts with owner permissions

---

## Microsoft Sentinel

Cloud-native SIEM (Security Information and Event Management).

### Sentinel Architecture

```
Data Sources                 Sentinel Workspace           Response
────────────                 ──────────────────           ────────
Azure Activity Logs    ──►                          ──► Logic Apps
Azure AD Sign-ins      ──►   Analytics Rules       ──► Azure Functions
Security Logs          ──►   ├── Scheduled         ──► ServiceNow
Office 365 Logs        ──►   ├── Microsoft         ──► PagerDuty
Firewall Logs          ──►   ├── Fusion            ──► Email
Syslog                 ──►   └── ML Behavior       ──► Teams
CEF                    ──►                          ──►
Custom Sources         ──►   Workbooks (Dashboards)
                             
                             Hunting Queries (KQL)
                             
                             Notebooks (Jupyter)
```

### Deploy Sentinel

```bash
# Create Log Analytics workspace
az monitor log-analytics workspace create \
  --resource-group $RESOURCE_GROUP \
  --workspace-name "log-sentinel-prod-eus2-001" \
  --location $LOCATION

# Enable Sentinel (via Azure Portal or API)
# Azure Portal: Sentinel → Add → Select workspace

# Connect data sources via Data Connectors
# - Azure Active Directory
# - Azure Activity
# - Security Center
# - Office 365
# - AWS CloudTrail
# - Palo Alto, Check Point, etc.
```

### Sentinel Analytics Rules

**Example KQL Rule (Detect Multiple Failed Logins):**
```kql
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType != "0"  // Failed sign-ins
| summarize FailedAttempts = count() by UserPrincipalName, IPAddress
| where FailedAttempts > 5
| project UserPrincipalName, IPAddress, FailedAttempts
```

**Example KQL Rule (Unusual Resource Creation):**
```kql
AzureActivity
| where OperationNameValue endswith "/write"
| where ActivityStatusValue == "Success"
| where TimeGenerated > ago(1h)
| summarize Count = count() by Caller, ResourceProviderValue
| where Count > 50
| project Caller, ResourceProviderValue, Count
```

---

## Zero Trust

"Never trust, always verify" security model.

### Zero Trust Principles

1. **Verify Explicitly**: Always authenticate and authorize
2. **Least Privilege Access**: Just-in-time, just-enough access
3. **Assume Breach**: Minimize blast radius, segment access

### Zero Trust Architecture in Azure

```
Identity Layer (Entra ID)
├── Conditional Access
├── MFA
├── PIM (Just-in-Time)
└── Identity Protection

Endpoint Layer
├── Intune (Device Management)
├── Defender for Endpoint
└── Compliance Policies

Network Layer
├── Azure Firewall
├── Network Security Groups
├── Private Endpoints
└── DDoS Protection

Application Layer
├── App Service Authentication
├── API Management
├── Application Gateway WAF
└── Defender for App Service

Data Layer
├── Azure Information Protection
├── Storage Encryption
├── SQL TDE
└── Key Vault
```

### Implementing Zero Trust

**1. Identity:**
```bash
# Enable Conditional Access
# Require MFA for all users
# Block legacy authentication
# Require compliant devices
```

**2. Devices:**
```bash
# Enroll devices in Intune
# Require encryption
# Require up-to-date OS
# Implement device-based Conditional Access
```

**3. Network:**
```bash
# Implement Private Endpoints
az network private-endpoint create \
  --resource-group $RESOURCE_GROUP \
  --name "pe-sql-prod-001" \
  --vnet-name "vnet-prod-eastus2-001" \
  --subnet "snet-data-tier" \
  --private-connection-resource-id $SQL_SERVER_ID \
  --group-ids sqlServer \
  --connection-name "sql-connection"

# Disable public access
az sql server update \
  --resource-group $RESOURCE_GROUP \
  --name "sql-webapp-prod-eus2" \
  --enable-public-network false
```

**4. Applications:**
```bash
# Enable App Service authentication
az webapp auth update \
  --resource-group $RESOURCE_GROUP \
  --name "webapp-contoso-prod-001" \
  --enabled true \
  --action LoginWithAzureActiveDirectory \
  --aad-client-id $APP_ID \
  --aad-token-issuer-url "https://sts.windows.net/$TENANT_ID/"
```

**5. Data:**
```bash
# Enable encryption at rest
az storage account update \
  --resource-group $RESOURCE_GROUP \
  --name "stwebappprodeus2001" \
  --encryption-services blob file

# Enable SQL TDE
az sql db tde set \
  --resource-group $RESOURCE_GROUP \
  --server "sql-webapp-prod-eus2" \
  --database "db-webapp-prod" \
  --status Enabled
```

---

## Security Best Practices Summary

| Area | Best Practice |
|------|---------------|
| **Identity** | Use Entra ID for all authentication, enable MFA, implement Conditional Access |
| **Access** | Use RBAC everywhere, implement least privilege, use PIM for admin access |
| **Secrets** | Store in Key Vault, use managed identities, never hardcode credentials |
| **Network** | Use NSGs, implement Private Endpoints, disable public access where possible |
| **Monitoring** | Enable Defender for Cloud, use Sentinel for SIEM, review Secure Score weekly |
| **Compliance** | Use Azure Policy, implement governance, regular audits |
| **Data** | Encrypt at rest and in transit, use TDE for databases, classify data |

---

**Next:** [Part 4 - Database and Data Services](04-data-services.md)
