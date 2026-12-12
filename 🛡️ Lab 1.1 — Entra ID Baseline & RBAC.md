# 🛡️ Lab 1.1 — Entra ID Baseline & RBAC
> **Enforcing Least Privilege & Scoped Administrative Boundaries Across Microsoft Entra ID and Azure Subscriptions**

![Exam](https://img.shields.io/badge/Certification-SC--500-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Track](https://img.shields.io/badge/Phase%201-Administrator%20Level-107C10?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Identity%20%26%20Access%20Governance-5C2D91?style=for-the-badge)
![Automation](https://img.shields.io/badge/PowerShell-Graph%20%26%20Az-005A9E?style=for-the-badge&logo=powershell&logoColor=white)

---

## 📋 Executive Summary

Identity is the primary control plane in modern cloud security. Overprivileged directory and subscription assignments are among the leading causes of lateral movement and blast-radius expansion in cloud breaches. 

In this hands-on lab, you will build a clean **Microsoft Entra ID** and **Azure RBAC** governance baseline from scratch. You will provision test identities, organize them into security groups, partition administrative delegation using **Administrative Units (AUs)**, assign scoped built-in **Entra ID** and **Azure RBAC** roles, and execute an access audit to identify and remediate overprivileged (`Owner` / `Global Administrator`) assignments.

### 🎯 Learning Objectives
* **Identity & Group Provisioning:** Create cloud-native users and role-assignable security groups following least-privilege naming conventions.
* **Scoped Delegation:** Restrict directory administration to specific business units using Microsoft Entra **Administrative Units**.
* **Dual-Plane RBAC:** Differentiate between **Entra ID Roles** (tenant/directory control plane) and **Azure RBAC Roles** (subscription/resource group control plane).
* **Privilege Auditing & Remediation:** Detect excessive standing permissions and downgrade overprivileged principals to scoped, job-appropriate built-in roles.

---

## 🗺️ Architecture & Privilege Flow Diagram

```mermaid
flowchart TB
    subgraph Tenant["🏢 Microsoft Entra ID Tenant (Control Plane)"]
        direction TB
        AU["📦 Administrative Unit<br/>(AU-Regional-IT-IN)"]
        U1["👤 User: Priya Sharma<br/>(Regional Helpdesk)"]
        U2["👤 User: Rohan Verma<br/>(Cloud Ops Engineer)"]
        U3["👤 User: Vikram Rao<br/>(Overprivileged Audit Target)"]
        G1["👥 Security Group<br/>(SG-CloudOps-Contributors)"]
        
        U1 -->|Member of| AU
        U2 -->|Member of| G1
        U1 -.->|Scoped Role: User Administrator| AU
        U3 -.->|Excessive Standing Role:<br/>Global Administrator ❌| Tenant
    end

    subgraph Azure["☁️ Azure Subscription (Resource Plane)"]
        direction TB
        RG["🗂️ Resource Group<br/>(rg-sc500-lab11-prod)"]
        G1 -->|Assigned: Contributor ✅| RG
        U3 -.->|Excessive Standing Role:<br/>Owner ❌| Azure
    end

    style Tenant fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style Azure fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style AU fill:#EDE3FA,stroke:#5C2D91,stroke-width:1.5px,color:#000
    style G1 fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000
    style U3 fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
```

---

## ✅ Prerequisites

Before starting this lab, verify that you have the following environment readiness:

| Requirement | Specification / Details |
| :--- | :--- |
| **Microsoft Entra Tenant** | A dedicated test/sandbox tenant (Microsoft 365 Developer, Azure Free Trial, or Pay-As-You-Go tenant). **Never run destructive privilege labs in production.** |
| **Azure Subscription** | At least one active Azure subscription linked to your Entra tenant. |
| **Required Permissions** | `Global Administrator` or (`Privileged Role Administrator` + `User Administrator`) in Entra ID, and `Owner` or `User Access Administrator` on the target Azure subscription. |
| **Licensing** | Microsoft Entra ID Free supports basic users, groups, and built-in RBAC. **Microsoft Entra ID P1 or P2** is recommended for full Administrative Unit management features. |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Microsoft.Graph` (`Users`, `Groups`, `Identity.DirectoryManagement`, `Identity.Governance`) and `Az.Accounts` / `Az.Resources` modules installed, or **Azure Cloud Shell**. |

---

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Provision Users & Security Groups
1. Sign in to the **[Microsoft Entra Admin Center](https://entra.microsoft.com)** using your administrative account.
2. Navigate to **Identity** > **Users** > **All users** > **New user** > **Create new user**.
3. Create three test users (note your tenant's verified `.onmicrosoft.com` domain):
   * **User 1 (Scoped Admin):** Display name: `Priya Sharma` | UPN: `priya.sharma@<yourdomain>.onmicrosoft.com` | Department: `Regional-IT`
   * **User 2 (Cloud Engineer):** Display name: `Rohan Verma` | UPN: `rohan.verma@<yourdomain>.onmicrosoft.com` | Department: `Cloud-Ops`
   * **User 3 (Audit Simulation):** Display name: `Vikram Rao` | UPN: `vikram.rao@<yourdomain>.onmicrosoft.com` | Department: `Operations`
4. Navigate to **Identity** > **Groups** > **All groups** > **New group**:
   * **Group type:** `Security`
   * **Group name:** `SG-CloudOps-Contributors`
   * **Group description:** `Role-assignable group for Azure workload contributors`
   * **Microsoft Entra roles can be assigned to the group:** `Yes` *(Note: This setting cannot be changed after creation)*
   * **Members:** Add `Rohan Verma`.
   * Select **Create**.

### Phase B: Create an Administrative Unit & Scope Entra ID Roles
1. In the Microsoft Entra Admin Center, go to **Identity** > **Roles & admins** > **Administrative units** > **Add**.
2. Configure the Administrative Unit:
   * **Name:** `AU-Regional-IT-IN`
   * **Description:** `Administrative boundary for India Regional IT staff`
   * **Restricted management administrative unit:** `No` (leave default for standard delegation).
   * Select **Next: Assign roles** > **Review + create** > **Create**.
3. Open **AU-Regional-IT-IN**:
   * Go to **Users** > **Add member** > select `Priya Sharma` and `Vikram Rao` > **Select**.
   * Go to **Roles and administrators** > select **User Administrator** > **Add assignments** > select `Priya Sharma` > **Add**.
4. **Validation Check:**
   * Notice that `Priya Sharma` now holds `User Administrator` **scoped exclusively** to `AU-Regional-IT-IN` rather than the entire directory. She can reset passwords for `Vikram Rao`, but cannot modify `Rohan Verma` (who is outside the AU).

### Phase C: Assign Built-In Azure RBAC Roles
1. Sign in to the **[Azure Portal](https://portal.azure.com)**.
2. Navigate to **Resource groups** > **Create**:
   * **Resource group name:** `rg-sc500-lab11-prod`
   * **Region:** `Central India` (or your nearest region)
   * Select **Review + create** > **Create**.
3. Open `rg-sc500-lab11-prod` > **Access control (IAM)** > **Add** > **Add role assignment**:
   * **Role (Job function roles):** Select `Contributor` > **Next**.
   * **Assign access to:** `User, group, or service principal` > **Select members** > choose `SG-CloudOps-Contributors` > **Select**.
   * Select **Review + assign** twice.

### Phase D: Simulate, Audit & Remediate Overprivileged Assignments
To practice privilege auditing, we will temporarily assign excessive privileges to `Vikram Rao`, audit both planes, and remediate them.

1. **Simulate Overprivilege:**
   * In **Entra Admin Center** > **Roles & admins** > **All roles** > **Global Administrator** > **Add assignments** > assign `Vikram Rao` as `Active`.
   * In **Azure Portal** > **Subscriptions** > select your subscription > **Access control (IAM)** > **Add role assignment** > **Privileged administrator roles** > assign `Owner` to `Vikram Rao`.
2. **Audit Entra ID Directory Roles:**
   * Go to **Entra Admin Center** > **Roles & admins** > **All roles**.
   * Filter or inspect high-impact roles (`Global Administrator`, `Privileged Role Administrator`, `Security Administrator`).
   * Export or review active assignments to spot `Vikram Rao` holding standing `Global Administrator` access.
3. **Audit Azure Subscription RBAC:**
   * Go to **Azure Portal** > **Subscriptions** > your subscription > **Access control (IAM)** > **Role assignments**.
   * Filter by **Role:** `Owner` and `User Access Administrator`. Identify `Vikram Rao` at the subscription root scope.
4. **Remediate Overprivileged Assignments:**
   * **Entra ID:** Open `Global Administrator` > select `Vikram Rao` > **Remove assignment** > confirm.
   * **Azure Subscription:** Open **Access control (IAM)** > **Role assignments** > check the box next to `Vikram Rao` (`Owner` at Subscription scope) > **Remove** > confirm.
   * **Right-Size Access:** Assign `Vikram Rao` the `Reader` role scoped strictly to `rg-sc500-lab11-prod`.

---

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified PowerShell scripts (`Microsoft.Graph` + `Az`) to automate provisioning, scoping, auditing, and remediation end-to-end.

### 1️⃣ Connect & Initialize Variables
```powershell
# Install required modules if not already installed
# Install-Module Microsoft.Graph, Az -Scope CurrentUser -Force

# Connect to Microsoft Graph with required directory & RBAC scopes
Connect-MgGraph -Scopes @(
    "User.ReadWrite.All",
    "Group.ReadWrite.All",
    "AdministrativeUnit.ReadWrite.All",
    "RoleManagement.ReadWrite.Directory"
)

# Connect to Azure Resource Manager
Connect-AzAccount

# Define Lab Variables
$Domain         = (Get-MgDomain | Where-Object { $_.IsDefault -eq $true }).Id
$PasswordProfile = @{
    Password                      = "P@ssw0rd!SC500Lab#2026"
    ForceChangePasswordNextSignIn = $true
}
$RgName         = "rg-sc500-lab11-prod"
$Location       = "centralindia"
```

### 2️⃣ Provision Users & Role-Assignable Security Group
```powershell
# Create Test Users
$Priya = New-MgUser -DisplayName "Priya Sharma" -UserPrincipalName "priya.sharma@$Domain" `
    -MailNickname "priya.sharma" -AccountEnabled:$true -Department "Regional-IT" `
    -PasswordProfile $PasswordProfile

$Rohan = New-MgUser -DisplayName "Rohan Verma" -UserPrincipalName "rohan.verma@$Domain" `
    -MailNickname "rohan.verma" -AccountEnabled:$true -Department "Cloud-Ops" `
    -PasswordProfile $PasswordProfile

$Vikram = New-MgUser -DisplayName "Vikram Rao" -UserPrincipalName "vikram.rao@$Domain" `
    -MailNickname "vikram.rao" -AccountEnabled:$true -Department "Operations" `
    -PasswordProfile $PasswordProfile

# Create Role-Assignable Security Group
$CloudOpsGroup = New-MgGroup -DisplayName "SG-CloudOps-Contributors" `
    -Description "Role-assignable group for Azure workload contributors" `
    -MailEnabled:$false -MailNickname "sgcloudopscontrib" `
    -SecurityEnabled:$true -IsAssignableToRole:$true

# Add Rohan Verma to SG-CloudOps-Contributors
New-MgGroupMember -GroupId $CloudOpsGroup.Id -DirectoryObjectId $Rohan.Id
```

### 3️⃣ Create Administrative Unit & Assign Scoped Entra Role
```powershell
# Create Administrative Unit
$AU = New-MgDirectoryAdministrativeUnit -DisplayName "AU-Regional-IT-IN" `
    -Description "Administrative boundary for India Regional IT staff"

# Add Priya and Vikram as members of the Administrative Unit
New-MgDirectoryAdministrativeUnitMember -AdministrativeUnitId $AU.Id `
    -DirectoryObjectId $Priya.Id
New-MgDirectoryAdministrativeUnitMember -AdministrativeUnitId $AU.Id `
    -DirectoryObjectId $Vikram.Id

# Retrieve User Administrator Role Definition ID
$UserAdminRole = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'User Administrator'"

# Assign User Administrator scoped ONLY to the Administrative Unit
$ScopedParams = @{
    PrincipalId      = $Priya.Id
    RoleDefinitionId = $UserAdminRole.Id
    DirectoryScopeId = "/administrativeUnits/$($AU.Id)"
}
New-MgRoleManagementDirectoryRoleAssignment -BodyParameter $ScopedParams
```

### 4️⃣ Create Resource Group & Assign Azure RBAC
```powershell
# Create Target Resource Group
$RG = New-AzResourceGroup -Name $RgName -Location $Location

# Assign Contributor Role to SG-CloudOps-Contributors at Resource Group Scope
New-AzRoleAssignment -ObjectId $CloudOpsGroup.Id `
    -RoleDefinitionName "Contributor" `
    -Scope $RG.ResourceId
```

### 5️⃣ Audit & Remediate Overprivileged Role Assignments
```powershell
# --- AUDIT ENTRA ID GLOBAL ADMINISTRATORS ---
$GlobalAdminRole = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'Global Administrator'"
$GlobalAdmins = Get-MgRoleManagementDirectoryRoleAssignment -Filter "roleDefinitionId eq '$($GlobalAdminRole.Id)'"

Write-Host "=== Entra ID Global Administrators Audit ===" -ForegroundColor Cyan
foreach ($Assignment in $GlobalAdmins) {
    $Principal = Get-MgDirectoryObject -DirectoryObjectId $Assignment.PrincipalId
    [PSCustomObject]@{
        DisplayName      = $Principal.AdditionalProperties["displayName"]
        UPN              = $Principal.AdditionalProperties["userPrincipalName"]
        DirectoryScopeId = $Assignment.DirectoryScopeId
        AssignmentId     = $Assignment.Id
    }
}

# --- AUDIT AZURE SUBSCRIPTION OWNERS ---
$SubId = (Get-AzContext).Subscription.Id
$SubScope = "/subscriptions/$SubId"

Write-Host "`n=== Azure Subscription Owner Audit ===" -ForegroundColor Cyan
Get-AzRoleAssignment -Scope $SubScope | Where-Object {
    $_.RoleDefinitionName -in @("Owner", "User Access Administrator")
} | Select-Object DisplayName, SignInName, RoleDefinitionName, Scope

# --- REMEDIATE EXCESSIVE PRIVILEGES FOR VIKRAM RAO ---
# 1. Remove Vikram from Entra Global Administrator (if assigned)
$VikramEntraOverpriv = $GlobalAdmins | Where-Object { $_.PrincipalId -eq $Vikram.Id }
if ($VikramEntraOverpriv) {
    Remove-MgRoleManagementDirectoryRoleAssignment -UnifiedRoleAssignmentId $VikramEntraOverpriv.Id
    Write-Host "Removed Global Administrator from Vikram Rao." -ForegroundColor Green
}

# 2. Remove Vikram from Subscription Owner (if assigned)
$VikramAzOwner = Get-AzRoleAssignment -ObjectId $Vikram.Id -RoleDefinitionName "Owner" -Scope $SubScope -ErrorAction SilentlyContinue
if ($VikramAzOwner) {
    Remove-AzRoleAssignment -ObjectId $Vikram.Id -RoleDefinitionName "Owner" -Scope $SubScope
    Write-Host "Removed Subscription Owner from Vikram Rao." -ForegroundColor Green
}

# 3. Re-assign Least Privilege (Reader at Resource Group Scope)
New-AzRoleAssignment -ObjectId $Vikram.Id -RoleDefinitionName "Reader" -Scope $RG.ResourceId
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)
```powershell
# Remove Azure Resource Group
Remove-AzResourceGroup -Name $RgName -Force

# Remove Entra ID Lab Objects
Remove-MgDirectoryAdministrativeUnit -AdministrativeUnitId $AU.Id
Remove-MgGroup -GroupId $CloudOpsGroup.Id
Remove-MgUser -UserId $Priya.Id
Remove-MgUser -UserId $Rohan.Id
Remove-MgUser -UserId $Vikram.Id
```

---

## 💰 Cost-Saving Best Practices

Even though identity governance labs have minimal compute overhead, following strict FinOps hygiene is essential across all SC-500 lab phases:

1. **Zero-Compute Identity Testing:** Creating users, security groups, Administrative Units, and RBAC assignments incurs **$0.00** in Azure consumption charges. Do not deploy virtual machines simply to test RBAC permissions—use empty Resource Groups or lightweight free-tier resources.
2. **Leverage Entra ID Trial Licenses Wisely:** If you activate a 30-day **Microsoft Entra ID P2** trial for Administrative Units and Privileged Identity Management (PIM), schedule Phases 1 through 3 within the same 30-day window to maximize free trial coverage.
3. **Always Run the Teardown Script:** Execute the cleanup script immediately after capturing your lab screenshots so stale test identities and resource groups do not pollute subsequent labs.
4. **Configure Azure Cost Alerts:** Set a **$5 / ₹400** monthly budget alert on your lab subscription under **Cost Management + Billing** > **Budgets**.

---

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside a `./screenshots/` folder in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Entra Users & Role-Assignable Group** showing `Priya`, `Rohan`, `Vikram`, and `SG-CloudOps-Contributors` (`IsAssignableToRole = Yes`). | `![Entra Users and Group](./screenshots/01-entra-users-group.png)` |
| **2** | **Administrative Unit Scoped Role** showing `Priya Sharma` assigned `User Administrator` scoped to `AU-Regional-IT-IN`. | `![AU Scoped Role](./screenshots/02-au-scoped-user-admin.png)` |
| **3** | **Azure Resource Group IAM** showing `SG-CloudOps-Contributors` assigned `Contributor` on `rg-sc500-lab11-prod`. | `![Azure RG IAM](./screenshots/03-azure-rg-contributor.png)` |
| **4** | **Before & After Privilege Audit** showing `Vikram Rao` removed from `Global Administrator` and `Subscription Owner`, and scoped to `Reader`. | `![Privilege Audit Remediation](./screenshots/04-rbac-audit-remediation.png)` |

---

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Administrative units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
* 📖 [Microsoft Learn: Create a role-assignable group in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-create-eligible)
* 📖 [Microsoft Learn: Best practices for Azure RBAC](https://learn.microsoft.com/en-us/azure/role-based-access-control/best-practices)
* 📖 [Microsoft Learn: Understand the difference between Azure roles and Microsoft Entra roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/rbac-and-directory-admin-roles)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

---

## 🎓 Key Takeaways from the Lab

* **Two Distinct Control Planes:** **Entra ID Roles** govern directory objects (users, groups, applications, domains), whereas **Azure RBAC** governs Azure resources (subscriptions, resource groups, VMs, storage). Always audit both planes independently.
* **Scope is Everything:** Assigning a built-in role at the **Tenant Root** or **Subscription Root** grants inherited access downward. Use **Administrative Units** in Entra ID and **Resource Groups** in Azure to contain blast radius.
* **Group-Based Assignment:** Assign Azure RBAC roles to **Security Groups** (`SG-CloudOps-Contributors`) rather than individual users so onboarding and offboarding happen cleanly through group membership.
* **Immutable Role-Assignable Flag:** In Entra ID, a security group can only be assigned directory roles if `isAssignableToRole` is set to `true` at creation time.
