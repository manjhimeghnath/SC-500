# 🔐 Lab 1.2 — Conditional Access & MFA

> **Enforcing Zero Trust Adaptive Access, Phishing-Resistant MFA, and Risk-Based Sign-In Blocks in Microsoft Entra ID**

[![Exam](https://img.shields.io/badge/Exam-SC--500-0078D4?style=for-the-badge&logo=microsoft)](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)
[![Phase](https://img.shields.io/badge/Phase_1-Administrator_Lab-107C10?style=for-the-badge)](#)
[![Pillar](https://img.shields.io/badge/Zero_Trust-Identity_&_Access-5C2D91?style=for-the-badge)](#)
[![Automation](https://img.shields.io/badge/PowerShell-Microsoft.Graph-012456?style=for-the-badge&logo=powershell)](#)

---

## 📋 Executive Summary

Static perimeter defenses cannot protect cloud identities against credential stuffing, password spray, legacy protocol bypasses, and token replay attacks. **Microsoft Entra Conditional Access** acts as the real-time Zero Trust policy engine that evaluates user, device, location, client application, and real-time risk signals before issuing an access token.

In this hands-on lab, you will transition a tenant from permissive defaults to a hardened **Zero Trust Conditional Access posture**. You will establish emergency break-glass exclusions, block legacy authentication protocols (`Exchange ActiveSync` and `Other clients`), enforce **Multifactor Authentication (MFA)** for all users and administrative portals, deploy **Microsoft Entra ID Protection** sign-in risk policies, and validate your rules safely using **Report-only mode** and the **What If** evaluation tool.

### 🎯 Learning Objectives

* **Break-Glass Safety Design:** Configure emergency access exclusions so a misconfigured Conditional Access policy never locks administrators out of the tenant.
* **Legacy Authentication Elimination:** Block non-MFA-capable legacy protocols (`IMAP`, `POP3`, `SMTP`, `Exchange ActiveSync`) that bypass modern authentication checks.
* **Universal & Privileged MFA Enforcement:** Enforce MFA across all cloud apps and require phishing-resistant authentication strengths for privileged roles.
* **Risk-Based Adaptive Access:** Configure **Sign-in Risk** policies (Entra ID Protection) to challenge medium-risk sessions with MFA and block high-risk sign-ins automatically.
* **Safe Rollout & Telemetry Validation:** Test policies using **Report-only** mode, **What If** simulation, and **Entra Sign-in Logs** before switching to `On`.

---

## 🗺️ Conditional Access Evaluation & Architecture Diagram

```mermaid
flowchart LR
    subgraph Signals["📡 Real-Time Sign-In Signals"]
        direction TB
        S1["👤 User / Group<br/>(All Users vs. Break-Glass)"]
        S2["📱 Client App<br/>(Browser, Mobile vs. Legacy)"]
        S3["⚠️ Entra ID Protection<br/>(Low / Medium / High Sign-In Risk)"]
        S4["🎯 Target Resource<br/>(All Cloud Apps / Admin Portals)"]
    end

    subgraph PolicyEngine["🛡️ Conditional Access Policy Engine"]
        direction TB
        P1["CA001: Block Legacy Auth<br/>(Exchange ActiveSync & Other Clients)"]
        P2["CA002: Require MFA for All Users<br/>(Phishing-Resistant for Admins)"]
        P3["CA003: Sign-In Risk Remediation<br/>(Medium -> MFA | High -> Block)"]
        P4["CA004: Block Risky / Unsupported<br/>Sign-In Patterns"]
    end

    subgraph Decisions["⚖️ Access Enforcement"]
        direction TB
        D1["✅ Grant Access<br/>(MFA / Auth Strength Satisfied)"]
        D2["🚫 Block Access<br/>(Legacy Client or High Risk)"]
        D3["📊 Report-Only Telemetry<br/>(Safe Audit Before Enforcement)"]
    end

    S1 & S2 & S3 & S4 --> PolicyEngine
    P1 -->|Legacy Protocol Detected| D2
    P2 -->|Modern Client + MFA Passed| D1
    P3 -->|High Sign-In Risk| D2
    P3 -->|Medium Sign-In Risk| D1
    PolicyEngine -.->|Pre-Production Validation| D3

    style Signals fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style PolicyEngine fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style Decisions fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style D2 fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style D1 fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000
```

---

## ✅ Prerequisites

Before starting this lab, ensure the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Microsoft Entra Tenant** | A dedicated sandbox/test tenant (Microsoft 365 Developer, Azure Free Trial, or Pay-As-You-Go tenant). |
| **Licensing** | **Microsoft Entra ID P1** (required for Conditional Access) and **Microsoft Entra ID P2** (required for **Sign-in Risk** policies in Entra ID Protection). *A free 30-day Entra ID P2 trial can be activated in the portal.* |
| **Required Permissions** | `Conditional Access Administrator` or `Global Administrator` in Microsoft Entra ID. |
| **Security Defaults Status** | **Security Defaults** must be **Disabled** (`Identity` > `Overview` > `Properties` > `Manage security defaults`), as Security Defaults cannot coexist with custom Conditional Access policies. |
| **Test Identities** | At least one standard test user (`rohan.verma@<yourdomain>.onmicrosoft.com` from Lab 1.1) and one dedicated **Break-Glass Exclusion Group** (`SG-CA-BreakGlass-Exclusions`). |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Microsoft.Graph.Identity.SignIns`, `Microsoft.Graph.Users`, and `Microsoft.Graph.Groups` modules installed, or **Azure Cloud Shell**. |

---

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Prepare Break-Glass Exclusions & Disable Security Defaults

> ⚠️ **Critical Golden Rule:** Every Conditional Access policy that targets **All users** MUST exclude your emergency break-glass accounts/group to prevent permanent tenant lockout.

1. Sign in to the [**Microsoft Entra Admin Center**](https://entra.microsoft.com).
2. **Disable Security Defaults (if enabled):**
   * Navigate to **Identity** > **Overview** > **Properties** > **Manage security defaults**.
   * Set **Security defaults** to **Disabled** (reason: *My organization is using Conditional Access*) > **Save**.
3. **Create Emergency Break-Glass Exclusion Group:**
   * Navigate to **Identity** > **Groups** > **All groups** > **New group**.
   * **Group type:** `Security` | **Group name:** `SG-CA-BreakGlass-Exclusions`
   * **Description:** `Emergency access accounts excluded from Conditional Access policies`
   * **Members:** Add your primary emergency break-glass account (e.g., `breakglass.admin@<yourdomain>.onmicrosoft.com`) > **Create**.

### Phase B: Block Legacy Authentication Protocols (`CA001`)

Legacy protocols (`IMAP`, `POP3`, `SMTP AUTH`, `Exchange ActiveSync`) cannot enforce MFA challenges and are the primary vector for automated password-spray attacks.

1. Navigate to **Protection** > **Conditional Access** > **Policies** > **New policy**.
2. **Name:** `CA001-Global-BlockLegacyAuth-AllUsers`
3. **Assignments:**
   * **Users:** Select **All users** > **Exclude** > **Users and groups** > select `SG-CA-BreakGlass-Exclusions`.
   * **Target resources:** Select **All cloud apps**.
4. **Conditions:**
   * Open **Client apps** > set **Configure** to `Yes`.
   * Check **only**:
     * `Exchange ActiveSync clients`
     * `Other clients`
   * Uncheck `Browser` and `Mobile apps and desktop clients` > **Done**.
5. **Access controls:**
   * **Grant:** Select **Block access** > **Select**.
6. **Enable policy:** Select **Report-only** (we will validate via **What If** before turning `On`).
7. Select **Create**.

### Phase C: Enforce Universal & Phishing-Resistant MFA (`CA002` & `CA002B`)

1. **Create Universal MFA Policy (`CA002`):**
   * Go to **Conditional Access** > **Policies** > **New policy**.
   * **Name:** `CA002-Global-RequireMFA-AllUsers`
   * **Users:** **All users** | **Exclude:** `SG-CA-BreakGlass-Exclusions`.
   * **Target resources:** **All cloud apps**.
   * **Conditions:** **Client apps** > `Yes` > check `Browser` and `Mobile apps and desktop clients`.
   * **Grant:** **Grant access** > check **Require multifactor authentication** > **Select**.
   * **Enable policy:** `Report-only` > **Create**.
2. **Create Privileged Admin Phishing-Resistant MFA Policy (`CA002B`):**
   * Create a second policy named `CA002B-Admins-PhishingResistantMFA`.
   * **Users:** Select **Directory roles** > choose `Global Administrator`, `Privileged Role Administrator`, `Security Administrator`, `Conditional Access Administrator`, `User Administrator` | **Exclude:** `SG-CA-BreakGlass-Exclusions`.
   * **Target resources:** **All cloud apps**.
   * **Grant:** **Grant access** > check **Require authentication strength** > select **Phishing-resistant MFA** (FIDO2 / Windows Hello for Business / Certificate-Based Auth) > **Select**.
   * **Enable policy:** `Report-only` > **Create**.

### Phase D: Configure Sign-In Risk Policies (`CA003` & `CA004`)

Using **Microsoft Entra ID Protection**, dynamically challenge or block anomalous sign-ins (e.g., anonymous IP addresses, impossible travel, leaked credentials, unfamiliar sign-in properties).

1. **Challenge Medium Sign-In Risk with MFA (`CA003`):**
   * Go to **Conditional Access** > **Policies** > **New policy**.
   * **Name:** `CA003-Risk-MediumSignInRisk-RequireMFA`
   * **Users:** **All users** | **Exclude:** `SG-CA-BreakGlass-Exclusions`.
   * **Target resources:** **All cloud apps**.
   * **Conditions:** Open **Sign-in risk** > set **Configure** to `Yes` > check **Medium** > **Done**.
   * **Grant:** **Grant access** > check **Require multifactor authentication** > **Select**.
   * **Session:** Open **Sign-in frequency** > set to `Every time` (forces fresh re-authentication during suspicious sessions) > **Select**.
   * **Enable policy:** `Report-only` > **Create**.
2. **Block High Sign-In Risk Automatically (`CA004`):**
   * Create a new policy named `CA004-Risk-HighSignInRisk-Block`.
   * **Users:** **All users** | **Exclude:** `SG-CA-BreakGlass-Exclusions`.
   * **Target resources:** **All cloud apps**.
   * **Conditions:** Open **Sign-in risk** > set **Configure** to `Yes` > check **High** > **Done**.
   * **Grant:** Select **Block access** > **Select**.
   * **Enable policy:** `Report-only` > **Create**.

### Phase E: Validate with "What If", Switch to `On`, and Verify Logs

1. **Run Conditional Access "What If" Simulation:**
   * Go to **Conditional Access** > **Policies** > **What If** (top toolbar).
   * **Test Case 1 (Legacy Client):** Select user `Rohan Verma` > **Cloud apps:** `Office 365` > **Client app:** `Other clients` > click **What If**. Verify `CA001-Global-BlockLegacyAuth-AllUsers` appears under **Policies that will apply** with **Block access**.
   * **Test Case 2 (High Sign-In Risk):** Keep `Rohan Verma` > **Client app:** `Browser` > **Sign-in risk:** `High` > click **What If**. Verify `CA004-Risk-HighSignInRisk-Block` triggers **Block access**.
   * **Test Case 3 (Break-Glass Safety):** Select your break-glass user > click **What If**. Verify **0 policies** block or challenge the account.
2. **Promote Policies to Enforcement (`On`):**
   * Open `CA001`, `CA002`, `CA003`, and `CA004` individually, switch **Enable policy** from `Report-only` to **On**, and click **Save**. *(Keep `CA002B` in `Report-only` unless you have registered a FIDO2 key or Windows Hello for Business on your admin account!)*
3. **Inspect Sign-In Logs:**
   * Sign in to `https://myapps.microsoft.com` in an InPrivate/Incognito browser as `Rohan Verma` to complete MFA registration and verification.
   * Navigate to **Entra Admin Center** > **Identity** > **Monitoring & health** > **Sign-in logs** > select the sign-in event > inspect the **Conditional Access** and **Report-only** tabs.

---

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Microsoft Graph PowerShell** scripts (`Microsoft.Graph.Identity.SignIns`) to provision your exclusion group, deploy all Conditional Access policies programmatically in `Report-only` mode, audit policy states, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required Microsoft Graph modules if not already installed
# Install-Module Microsoft.Graph.Identity.SignIns, Microsoft.Graph.Groups, Microsoft.Graph.Users -Scope CurrentUser -Force

# Connect with Conditional Access & Group management permissions
Connect-MgGraph -Scopes @(
    "Policy.Read.All",
    "Policy.ReadWrite.ConditionalAccess",
    "Group.ReadWrite.All",
    "User.Read.All",
    "Directory.Read.All"
)

# Retrieve Default Tenant Domain
$Domain = (Get-MgDomain | Where-Object { $_.IsDefault -eq $true }).Id
```

### 2️⃣ Create Emergency Break-Glass Exclusion Group

```powershell
# Create Security Group for Break-Glass Exclusions
$BreakGlassGroup = New-MgGroup -DisplayName "SG-CA-BreakGlass-Exclusions" `
    -Description "Emergency access accounts excluded from Conditional Access policies" `
    -MailEnabled:$false -MailNickname "sgcabreakglass" `
    -SecurityEnabled:$true

Write-Host "Created Break-Glass Group ID: $($BreakGlassGroup.Id)" -ForegroundColor Cyan

# Optional: Add an existing break-glass user to the exclusion group
# $BgUser = Get-MgUser -UserId "breakglass.admin@$Domain"
# New-MgGroupMember -GroupId $BreakGlassGroup.Id -DirectoryObjectId $BgUser.Id
```

### 3️⃣ Deploy CA001 — Block Legacy Authentication (`Report-only`)

```powershell
$CA001Params = @{
    DisplayName = "CA001-Global-BlockLegacyAuth-AllUsers"
    State       = "enabledForReportingButNotEnforced" # Report-only mode
    Conditions  = @{
        Users = @{
            IncludeUsers  = @("All")
            ExcludeGroups = @($BreakGlassGroup.Id)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
        ClientAppTypes = @(
            "exchangeActiveSync",
            "other"
        )
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("block")
    }
}

$CA001 = New-MgIdentityConditionalAccessPolicy -BodyParameter $CA001Params
Write-Host "Deployed $($CA001.DisplayName) in Report-Only mode." -ForegroundColor Green
```

### 4️⃣ Deploy CA002 — Require MFA for All Users (`Report-only`)

```powershell
$CA002Params = @{
    DisplayName = "CA002-Global-RequireMFA-AllUsers"
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users = @{
            IncludeUsers  = @("All")
            ExcludeGroups = @($BreakGlassGroup.Id)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
        ClientAppTypes = @(
            "browser",
            "mobileAppsAndDesktopClients"
        )
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("mfa")
    }
}

$CA002 = New-MgIdentityConditionalAccessPolicy -BodyParameter $CA002Params
Write-Host "Deployed $($CA002.DisplayName) in Report-Only mode." -ForegroundColor Green
```

### 5️⃣ Deploy CA003 & CA004 — Sign-In Risk Policies (`Medium` = MFA, `High` = Block)

```powershell
# CA003: Medium Sign-In Risk -> Require MFA + Every Time Sign-In Frequency
$CA003Params = @{
    DisplayName = "CA003-Risk-MediumSignInRisk-RequireMFA"
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users = @{
            IncludeUsers  = @("All")
            ExcludeGroups = @($BreakGlassGroup.Id)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
        SignInRiskLevels = @("medium")
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("mfa")
    }
    SessionControls = @{
        SignInFrequency = @{
            IsEnabled         = $true
            Value             = 1
            Type              = "hours"
            FrequencyInterval = "everyTime"
        }
    }
}

$CA003 = New-MgIdentityConditionalAccessPolicy -BodyParameter $CA003Params
Write-Host "Deployed $($CA003.DisplayName) in Report-Only mode." -ForegroundColor Green

# CA004: High Sign-In Risk -> Block Access
$CA004Params = @{
    DisplayName = "CA004-Risk-HighSignInRisk-Block"
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users = @{
            IncludeUsers  = @("All")
            ExcludeGroups = @($BreakGlassGroup.Id)
        }
        Applications = @{
            IncludeApplications = @("All")
        }
        SignInRiskLevels = @("high")
    }
    GrantControls = @{
        Operator        = "OR"
        BuiltInControls = @("block")
    }
}

$CA004 = New-MgIdentityConditionalAccessPolicy -BodyParameter $CA004Params
Write-Host "Deployed $($CA004.DisplayName) in Report-Only mode." -ForegroundColor Green
```

### 6️⃣ Audit Policies & Promote to Enforcement (`enabled`)

```powershell
# Audit All Lab Conditional Access Policies
Get-MgIdentityConditionalAccessPolicy | Where-Object { $_.DisplayName -like "CA00*" } |
    Select-Object DisplayName, State, Id | Format-Table -AutoSize

# Promote CA001, CA002, CA003, CA004 from Report-Only to Enabled (On)
$LabPolicies = Get-MgIdentityConditionalAccessPolicy | Where-Object {
    $_.DisplayName -in @(
        "CA001-Global-BlockLegacyAuth-AllUsers",
        "CA002-Global-RequireMFA-AllUsers",
        "CA003-Risk-MediumSignInRisk-RequireMFA",
        "CA004-Risk-HighSignInRisk-Block"
    )
}

foreach ($Policy in $LabPolicies) {
    Update-MgIdentityConditionalAccessPolicy -ConditionalAccessPolicyId $Policy.Id -State "enabled"
    Write-Host "Enforced policy: $($Policy.DisplayName)" -ForegroundColor Yellow
}
```

### 7️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Remove all Lab Conditional Access Policies
Get-MgIdentityConditionalAccessPolicy | Where-Object { $_.DisplayName -like "CA00*" } | ForEach-Object {
    Remove-MgIdentityConditionalAccessPolicy -ConditionalAccessPolicyId $_.Id
    Write-Host "Removed policy: $($_.DisplayName)" -ForegroundColor Gray
}

# Remove Break-Glass Exclusion Group
Remove-MgGroup -GroupId $BreakGlassGroup.Id
Write-Host "Removed Break-Glass Exclusion Group." -ForegroundColor Gray
```

---

## 💰 Cost-Saving Best Practices

1. **Maximize Your Entra ID P2 30-Day Trial Window:** Conditional Access requires **Entra ID P1**, and Sign-In Risk policies require **Entra ID P2**. Activate the free **Entra ID P2 Trial** (25–100 licenses) inside the Entra Admin Center and complete Labs 1.2, 2.1 (PIM), and 3.4 within the same 30-day window at **\$0.00** cost.
2. **Use the Free Microsoft Authenticator App:** Register standard software OTP / push notifications in **Microsoft Authenticator** for test users rather than purchasing physical FIDO2 hardware keys during initial lab testing.
3. **Zero Azure Compute Consumption:** All Conditional Access evaluations, What If simulations, and Sign-in Log inspections run entirely inside the Entra ID control plane without deploying billable Azure VMs or virtual networks.
4. **Reset or Clean Up Policies After Testing:** If you share your test tenant with automated scripts or other labs, run the cleanup script or switch policies back to `Report-only` when finished so non-interactive service accounts are not unexpectedly blocked.

---

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and store them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Conditional Access Policy Blade** showing `CA001`, `CA002`, `CA002B`, `CA003`, and `CA004` configured with Break-Glass exclusions. | `![CA Policy Overview](./screenshots/01-ca-policies-overview.png)` |
| **2** | **What If Simulation — Legacy Auth Block** confirming `CA001` blocks `Other clients` / `Exchange ActiveSync`. | `![What If Legacy Auth Block](./screenshots/02-whatif-legacy-auth-block.png)` |
| **3** | **What If Simulation — High Sign-In Risk** confirming `CA004` blocks sign-ins flagged with `High` risk. | `![What If High Risk Block](./screenshots/03-whatif-high-risk-block.png)` |
| **4** | **Entra Sign-In Logs — Conditional Access Tab** showing `Success` / `Report-only: Success` evaluation details for a test user MFA prompt. | `![Sign-In Logs CA Tab](./screenshots/04-signin-logs-ca-evaluation.png)` |

---

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Plan a Microsoft Entra Conditional Access deployment](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access)
* 📖 [Microsoft Learn: Manage emergency access accounts in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access)
* 📖 [Microsoft Learn: Block legacy authentication to Microsoft Entra ID with Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/block-legacy-authentication)
* 📖 [Microsoft Learn: Risk-based Conditional Access policies (Entra ID Protection)](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
* 📖 [Microsoft Learn: Use the What If tool to troubleshoot Conditional Access policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

---

## 🎓 Key Takeaways from the Lab

* **All Policies Evaluate Together (Most Restrictive Wins):** Conditional Access policies are evaluated simultaneously, not sequentially. If *any* matching policy evaluates to **Block**, access is denied regardless of other **Grant** policies.
* **Break-Glass Exclusions Are Non-Negotiable:** Always exclude at least two cloud-only emergency access accounts (using `.onmicrosoft.com` UPNs, excluded from all CA policies) to prevent permanent administrative lockout.
* **Legacy Authentication Bypass Prevention:** Enforcing MFA alone does not stop legacy protocols (`POP3`, `IMAP`, `SMTP`); you must explicitly deploy a **Block access** policy targeting `Exchange ActiveSync clients` and `Other clients`.
* **Phishing-Resistant MFA for Privileged Identities:** Standard SMS/voice or push MFA can be defeated by Adversary-in-the-Middle (AiTM) proxies. Require **Authentication Strengths (Phishing-resistant MFA)** for high-privilege Entra roles.
* **Report-Only + What If De-Risks Production Rollouts:** Always deploy new Conditional Access policies in `Report-only` mode first and validate impact using the **What If** engine and **Sign-in logs** before switching to `On`.
