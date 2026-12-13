# 🔐 Lab A2: Zero Trust Identity, PIM & Governance Blueprint
> *Architecting a zero-trust identity and governance model across multi-domain and cross-tenant boundaries with Microsoft Entra ID, Privileged Identity Management (PIM), Conditional Access, Enterprise App governance, and break-glass / subscription recovery playbooks.*

---

## 📋 Executive Summary

Static standing privileges, overly broad session policies, and unmanaged service principals or cross-tenant external identities are primary attack vectors in modern cloud environments. In **Lab A2**, you will design and operationalize a **Zero Trust Identity & Governance Blueprint** anchored on **Microsoft Entra ID**.

You will implement:
* **Multi-Domain & Cross-Tenant Identity Model:** Custom/verified domains, external collaboration (B2B) and cross-tenant access settings, and least-privilege role scoping across directories and Azure subscriptions.
* **Privileged Identity Management (PIM):** Just-in-time (JIT) activation for directory and Azure RBAC roles, approval workflows, MFA/justification enforcement, and access reviews.
* **Conditional Access Enforcement:** Risk- and posture-aware sign-in policies requiring phishing-resistant/strong MFA, compliant/hybrid-joined devices, and trusted locations while excluding emergency break-glass accounts cleanly.
* **Enterprise Application & Service Principal Governance:** Ownership assignment, credential/secret expiration hygiene, consent controls, and lifecycle governance for enterprise apps.
* **Break-Glass & Subscription Ownership Recovery:** Dedicated cloud-only emergency access accounts, alerting on break-glass sign-ins, and structured recovery procedures when subscription or tenant administrative ownership is contested or lost.

---

## ✅ Prerequisites

Before starting the lab, ensure you have the following in place:

1. **Tenant & Subscription Licensing:**
   * Microsoft Entra ID tenant with **Microsoft Entra ID P2** (or Entra Suite) on accounts/roles using **PIM** and **Identity Protection / risk-based Conditional Access** features, plus **Microsoft Entra ID P1** minimum for standard **Conditional Access** policies.
   * Active Azure subscription(s) with **Owner** or **User Access Administrator** privileges during initial lab setup.
2. **Workstation & Tooling:**
   * **Microsoft Graph PowerShell SDK** (`Install-Module Microsoft.Graph -Scope CurrentUser`) and **Azure PowerShell (`Az` module)** (`Az.Accounts`, `Az.Resources`).
   * **Git** for committing the lab guide and evidence to your repository.
3. **Lab Naming & Account Plan:**
   * Dedicated lab prefix (for example, `lba2`), a test non-privileged user (`user-lba2-std`), a PIM-eligible admin user (`admin-lba2-pim`), and two break-glass cloud-only emergency accounts (`bg-lba2-primary`, `bg-lba2-secondary`) excluded from Conditional Access blocks.
   * Custom or secondary domain verified in Entra ID (optional if testing with `.onmicrosoft.com` plus multi-user/guest scenarios, though a custom domain strengthens multi-domain validation).

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence via the **Microsoft Entra admin center** and **Azure Portal** (using the Automation section below for scripted setup where applicable).

### Step 1: Establish Multi-Domain & Cross-Tenant Identity Boundaries
1. In the **Microsoft Entra admin center**, review **Custom domain names** and verify your target domain(s) so user principal names (UPNs) reflect your intended multi-domain structure.
2. Under **External identities -> Cross-tenant access settings**, review default inbound/outbound access for B2B collaboration and cross-tenant synchronization:
   * Apply least-privilege defaults rather than unrestricted open federation.
   * Configure whether to trust MFA/device compliance claims from external Entra tenants where appropriate.
3. Create a test standard user (`user-lba2-std`) and a designated PIM candidate account (`admin-lba2-pim`) with a strong initial password and mandatory password reset / MFA registration.

### Step 2: Configure Privileged Identity Management (PIM) for Entra & Azure Roles
1. In **Microsoft Entra ID -> Roles and administrators**, locate high-impact roles (such as **Privileged Role Administrator**, **Security Administrator**, **Conditional Access Administrator**, or **Application Administrator**).
2. Assign `admin-lba2-pim` as **Eligible** (never permanently **Active** for routine administrative work) with a bounded eligibility window.
3. Configure **Role settings** for the eligible role:
   * Require **Azure MFA** on activation.
   * Require **Justification** (and ticket/change reference if desired).
   * Configure **Approver(s)** for high-privilege tiers and set maximum active duration (e.g., 4–8 hours).
4. In **Azure -> Subscriptions -> Access control (IAM) -> PIM**, assign `admin-lba2-pim` as **Eligible** for a scoped Azure RBAC role (such as **Reader** or **Contributor** at the resource group/subscription level) with JIT activation rules.
5. Schedule a recurring **Access Review** for privileged role assignments to verify ongoing necessity.

### Step 3: Build & Validate Conditional Access Policies
1. In **Microsoft Entra ID -> Protection -> Conditional Access**, create a baseline **Require MFA for Admins / Sensitive Cloud Apps** policy in **Report-only** mode first, then switch to **On** after verifying exclusions:
   * **Users:** Target `admin-lba2-pim` / privileged admin group; **Exclude** the two break-glass accounts (`bg-lba2-primary`, `bg-lba2-secondary`).
   * **Target resources:** Select **All cloud apps** (or Microsoft Admin Portals / Azure Management).
   * **Grant controls:** Require **Multifactor authentication** (and **Require compliant device** or **Require Microsoft Entra hybrid joined device** where lab devices support it).
2. Create a **Block Legacy Authentication** policy targeting all cloud apps and all users (excluding break-glass accounts only if strictly required for emergency fallback testing, keeping legacy auth blocked by default).
3. Test sign-in behavior and review **Entra ID -> Sign-in logs -> Conditional Access** tab to verify policy evaluation (`Applied`, `Not applied`, or `Report-only`).

### Step 4: Govern Enterprise Applications & Service Principals
1. In **Microsoft Entra ID -> Enterprise applications**, inspect existing applications and service principals:
   * Verify **Owners** are assigned to every critical enterprise app (avoiding orphaned apps).
   * Check **Permissions** and **User consent settings** under **Enterprise applications -> Consent and permissions** to prevent risky end-user consent to high-privilege Microsoft Graph scopes.
2. Audit **App registrations** and **Service principals** for expiring or long-lived client secrets and certificates so credentials rotate before expiry.
3. Configure **Access reviews** for enterprise app assignments or group-based app provisioning so access follows role changes automatically.

### Step 5: Implement Break-Glass Accounts & Subscription Ownership Recovery Playbook
1. Create two cloud-only emergency accounts (`bg-lba2-primary` and `bg-lba2-secondary`) using `<prefix>-bg1@<tenant>.onmicrosoft.com` and `<prefix>-bg2@<tenant>.onmicrosoft.com`:
   * Assign **Global Administrator** (eligible or carefully governed per your org's policy; document the exact design rationale).
   * Use long, randomly generated passwords stored in an offline/out-of-band physical or air-gapped vault, with distinct MFA methods (such as FIDO2 hardware keys) registered on each account.
   * **Exclude** both accounts from Conditional Access policies that could lock out emergency access (such as device compliance or location blocks) and configure high-priority **alerts** whenever either account signs in.
2. Document and rehearse the **Subscription Ownership Recovery Procedure**:
   * **Scenario A (Active Global Admin / Elevated Access in Entra):** Use **Access management for Azure resources** (in Entra ID Properties) to elevate a Global Administrator with the **User Access Administrator** role at the `/` root management scope, then grant **Owner** on the affected Azure subscription(s).
   * **Scenario B (Lost Global Admin / Locked-Out Subscription Owner):** Follow Microsoft's official account/subscription recovery verification process with billing/account ownership proof, Global Admin account recovery steps, and Azure support escalation to restore administrative control cleanly.

### Step 6: Run End-to-End Verification & Audit Checks
1. Attempt a privileged action using `admin-lba2-pim` **before** JIT activation and confirm access is denied or requires elevation.
2. Activate the PIM role with a justification and verify the activation event in **PIM -> Audit history**.
3. Confirm sign-in logs show Conditional Access evaluation and verify no break-glass account is left with stale active sessions unmonitored.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script automates core identity, group, enterprise app audit, and Azure RBAC/PIM-ready lab setup using **Microsoft Graph (`Microsoft.Graph`)** and **Azure PowerShell (`Az`)**. Adjust variables in the parameter block before running.

```powershell
#Requires -Modules Microsoft.Graph.Authentication, Microsoft.Graph.Users, Microsoft.Graph.Groups, Microsoft.Graph.Applications, Az.Accounts, Az.Resources

[CmdletBinding()]
param (
    [Parameter(Mandatory = $true)]
    [string]$InitialDomain, # e.g., "contoso.onmicrosoft.com"

    [string]$Prefix = "lba2",
    [string]$SubscriptionId
)

$ErrorActionPreference = "Stop"

# --- Step 1: Connect to Microsoft Graph & Azure ---
Write-Host "[1/5] Connecting to Microsoft Graph and Azure..." -ForegroundColor Cyan
Connect-MgGraph -Scopes "User.ReadWrite.All", "Group.ReadWrite.All", "Application.Read.All", "RoleManagement.ReadWrite.Directory", "Policy.Read.All"

if ($SubscriptionId) {
    Connect-AzAccount -SubscriptionId $SubscriptionId | Out-Null
}
else {
    Connect-AzAccount | Out-Null
    $SubscriptionId = (Get-AzContext).Subscription.Id
}

# --- Step 2: Create Lab Users & Break-Glass Exclusion Group ---
Write-Host "[2/5] Creating lab users and Conditional Access exclusion group..." -ForegroundColor Cyan
$bgGroup = New-MgGroup `
    -DisplayName "grp-$Prefix-ca-exclusions-breakglass" `
    -MailEnabled:$false `
    -MailNickname "grp-$Prefix-bg-excl" `
    -SecurityEnabled:$true `
    -Description "Break-glass emergency accounts excluded from Conditional Access restrictions"

$pimAdminGroup = New-MgGroup `
    -DisplayName "grp-$Prefix-pim-admins" `
    -MailEnabled:$false `
    -MailNickname "grp-$Prefix-pim-adm" `
    -SecurityEnabled:$true `
    -Description "Lab PIM-governed administrative candidates"

$bg1Password = -join ((65..90) + (97..122) + (48..57) + (33,35,36,37,42,43,63,64) | Get-Random -Count 24 | ForEach-Object {[char]$_})
$bg2Password = -join ((65..90) + (97..122) + (48..57) + (33,35,36,37,42,43,63,64) | Get-Random -Count 24 | ForEach-Object {[char]$_})
$stdPassword = -join ((65..90) + (97..122) + (48..57) + (33,35,36,37,42,43,63,64) | Get-Random -Count 20 | ForEach-Object {[char]$_})

$bg1User = New-MgUser `
    -AccountEnabled:$true `
    -DisplayName "BreakGlass Primary ($Prefix)" `
    -MailNickname "bg-$Prefix-primary" `
    -UserPrincipalName "bg-$Prefix-primary@$InitialDomain" `
    -PasswordProfile @{ Password = $bg1Password; ForceChangePasswordNextSignIn =$false }

$bg2User = New-MgUser `
    -AccountEnabled:$true `
    -DisplayName "BreakGlass Secondary ($Prefix)" `
    -MailNickname "bg-$Prefix-secondary" `
    -UserPrincipalName "bg-$Prefix-secondary@$InitialDomain" `
    -PasswordProfile @{ Password = $bg2Password; ForceChangePasswordNextSignIn = $false }

$pimUser = New-MgUser `
    -AccountEnabled:$true `
    -DisplayName "PIM Admin Candidate ($Prefix)" `
    -MailNickname "admin-$Prefix-pim" `
    -UserPrincipalName "admin-$Prefix-pim@$InitialDomain" `
    -PasswordProfile @{ Password = $stdPassword; ForceChangePasswordNextSignIn =$true }

New-MgGroupMember -GroupId $bgGroup.Id -DirectoryObjectId$bg1User.Id
New-MgGroupMember -GroupId $bgGroup.Id -DirectoryObjectId$bg2User.Id
New-MgGroupMember -GroupId $pimAdminGroup.Id -DirectoryObjectId$pimUser.Id

Write-Warning "Store generated emergency credentials securely out-of-band:"
Write-Host "  BG1 UPN: $($bg1User.UserPrincipalName) \vert{} Temp/Initial Secret:$bg1Password" -ForegroundColor Yellow
Write-Host "  BG2 UPN: $($bg2User.UserPrincipalName) \vert{} Temp/Initial Secret:$bg2Password" -ForegroundColor Yellow
Write-Host "  PIM Candidate UPN: $($pimUser.UserPrincipalName) \vert{} Temp Password:$stdPassword" -ForegroundColor Yellow

# --- Step 3: Assign Eligible Entra Directory Role (PIM) via Microsoft Graph ---
Write-Host "[3/5] Creating PIM eligible role assignment for Security Reader..." -ForegroundColor Cyan
$secReaderRole = Get-MgRoleManagementDirectoryRoleDefinition -Filter "DisplayName eq 'Security Reader'"

$scheduleInfo = @{
    StartDateTime = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
    Expiration    = @{
        Type        = "afterDuration"
        Duration    = "P30D"
    }
}

New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest `
    -Action "AdminAssign" `
    -Justification "Lab A2 JIT eligible role assignment for testing PIM" `
    -RoleDefinitionId $secReaderRole.Id `
    -DirectoryScopeId "/" `
    -PrincipalId $pimUser.Id `
    -ScheduleInfo $scheduleInfo | Out-Null

# --- Step 4: Audit Service Principals & Enterprise Apps ---
Write-Host "[4/5] Auditing Service Principals for credential hygiene..." -ForegroundColor Cyan
$servicePrincipals = Get-MgServicePrincipal -All -Property "Id,DisplayName,AppId,AccountEnabled,PasswordCredentials,KeyCredentials"
$spAudit = foreach ($sp in$servicePrincipals) {
    $soonExpiring = @($sp.PasswordCredentials | Where-Object { $_.EndDateTime -and$_.EndDateTime -lt (Get-Date).AddDays(30) })
    [PSCustomObject]@{
        DisplayName         = $sp.DisplayName
        AppId               = $sp.AppId
        Enabled             = $sp.AccountEnabled
        PasswordCredCount   = @($sp.PasswordCredentials).Count
        KeyCredCount        = @($sp.KeyCredentials).Count
        ExpiringWithin30d   = $soonExpiring.Count
    }
}
$spAudit | Format-Table -AutoSize

# --- Step 5: Verify Azure Subscription RBAC Scope ---
Write-Host "[5/5] Checking Azure subscription role assignments for lab scope..." -ForegroundColor Cyan
Get-AzRoleAssignment -Scope "/subscriptions/$SubscriptionId" |
    Select-Object RoleDefinitionName, SignInName, ObjectType, Scope |
    Format-Table -AutoSize

Write-Host "Lab A2 identity and governance automation complete." -ForegroundColor Green
```

---

## 💰 Best Practices for Saving Lab Costs

* **Use Free / Trial / Existing Entra Lab Licenses Where Possible:** Avoid purchasing full production enterprise seat counts for temporary testing; scope licenses only to the specific test accounts exercising PIM or Conditional Access features.
* **Avoid Provisioning Paid Compute or VMs Unless Needed:** Identity, PIM, Conditional Access, and Enterprise App governance labs require minimal or zero billable VMs—skip extra VMs or NAT gateways not required by your test case.
* **Clean Up Test Users, Groups & Assignments After Capture:** Remove test users (`admin-lba2-pim`, `bg-lba2-*`), test groups, and lab role assignments once you finish taking screenshots and validating logs.
* **Watch Cross-Tenant / External Billing & Alerts:** Keep a monthly budget alert on your Azure subscription (for example, `$5` USD) and verify no extra Azure resources were left running in the subscription.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-pim-eligible-role.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1** | Custom domains and Cross-tenant access settings summary | `![Multi-Domain and Cross-Tenant Settings](./screenshots/01-domains-cross-tenant.png)` |
| **Step 2** | Entra / Azure PIM eligible role assignment and activation settings | `![PIM Eligible Role Configuration](./screenshots/02-pim-eligible-role.png)` |
| **Step 3** | Conditional Access policy with break-glass exclusion group and Sign-in log evaluation | `![Conditional Access Evaluation](./screenshots/03-conditional-access-logs.png)` |
| **Step 4** | Enterprise Application owners, consent settings, and credential audit output | `![Enterprise App Governance](./screenshots/04-enterprise-app-governance.png)` |
| **Step 5–6** | Break-glass account configuration/alerting and PIM activation audit history | `![Break-Glass and PIM Audit](./screenshots/05-breakglass-pim-audit.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Zero Trust Identity, PIM & Governance Architecture

```mermaid
flowchart TB
    subgraph IDENTITIES [Identities and External Boundaries]
        STD["Standard User - user-lba2-std"]
        PIM_U["PIM Candidate - admin-lba2-pim"]
        EXT["Cross-Tenant / B2B Partner Identity"]
        BG["Break-Glass Cloud Accounts - Primary and Secondary"]
    end

    subgraph GOVERNANCE [Entra ID Governance and Policy]
        CA["Conditional Access - MFA, Device Posture, Legacy Auth Block"]
        PIM["Privileged Identity Management - JIT, Approval, Access Reviews"]
        APPGOV["Enterprise App Governance - Owners, Consent, Secret Hygiene"]
    end

    subgraph TARGETS [Protected Resources]
        ENTRA_DIR["Entra Directory and Admin Roles"]
        APPS["Enterprise Applications and Service Principals"]
        AZ_SUB["Azure Subscriptions and RBAC Scopes"]
    end

    STD --> CA
    PIM_U --> PIM
    EXT --> CA
    BG -.->|"Excluded from restrictive CA + High-Priority Alert"| ENTRA_DIR

    CA -->|"Evaluates sign-in posture"| APPS
    CA -->|"Evaluates admin access"| ENTRA_DIR
    PIM -->|"Grants time-bound elevation"| ENTRA_DIR
    PIM -->|"Grants time-bound RBAC"| AZ_SUB
    APPGOV -->|"Audits consent and credentials"| APPS
```

### 2. JIT Elevation & Subscription Recovery Flow

```mermaid
sequenceDiagram
    participant Admin as PIM Admin Candidate
    participant PIM as Entra / Azure PIM
    participant CA as Conditional Access
    participant Res as Entra Role or Azure Subscription

    Admin->>PIM: Request JIT role activation + justification
    PIM->>CA: Verify MFA / compliant device / sign-in risk
    CA-->>PIM: Policy satisfied (or block if non-compliant)
    PIM->>PIM: Run approval workflow (if configured)
    PIM-->>Admin: Activate time-bound role assignment
    Admin->>Res: Perform scoped administrative action
    PIM-->>Res: Auto-expire elevation when duration ends
```

---

## 🔗 Reference Links & Further Reading

* **Microsoft Entra ID Zero Trust Identity:** [Microsoft Learn — Secure identity and access with Microsoft Entra](https://learn.microsoft.com/entra/identity/)
* **Privileged Identity Management (PIM):** [Microsoft Learn — What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-configure)
* **Conditional Access Overview:** [Microsoft Learn — What is Conditional Access in Microsoft Entra?](https://learn.microsoft.com/entra/identity/conditional-access/overview)
* **Cross-Tenant Access Settings:** [Microsoft Learn — Cross-tenant access overview](https://learn.microsoft.com/entra/external-id/cross-tenant-access-overview)
* **Enterprise App Governance & Consent:** [Microsoft Learn — Manage consent to applications and evaluate risky consent requests](https://learn.microsoft.com/entra/identity/enterprise-apps/manage-application-consent-policies)
* **Emergency Access (Break-Glass) Accounts:** [Microsoft Learn — Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/entra/identity/role-based-access-control/security-emergency-access)
* **Elevate Access to Manage All Azure Subscriptions:** [Microsoft Learn — Elevate access for a Global Administrator](https://learn.microsoft.com/azure/role-based-access-control/elevate-access-global-admin)

---

## 🎯 Takeaways from the Lab

1. **Standing Privileges Are Technical Debt:** Converting permanent admin rights into time-bounded **PIM** eligible assignments with justifications and reviews shrinks the blast radius of compromised credentials.
2. **Conditional Access Needs Deliberate Exclusions & Testing:** Always validate policies against sign-in logs and protect out-of-band **break-glass** accounts so policy misconfigurations or identity outages never lock out administrators.
3. **App Governance Completes the Identity Loop:** Human user controls fail if service principals, OAuth consents, or expiring secrets go unmonitored—govern apps and identities together.
4. **Rehearse Recovery Before an Incident:** Documenting break-glass handling and subscription ownership elevation ahead of time turns high-stress outages into repeatable runbooks.
