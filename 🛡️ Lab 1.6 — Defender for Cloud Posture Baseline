# 🛡️ Lab 1.6 — Defender for Cloud Posture Baseline

> **Establishing Continuous Cloud Security Posture Management (CSPM), Evaluating Secure Score Controls, and Remediating High-Severity Configuration Gaps**

## 📋 Executive Summary

Without continuous visibility into cloud resource configurations, misconfigurations such as unencrypted endpoints, public storage exposure, missing purge protection, and disabled audit logs accumulate silently across subscriptions. **Microsoft Defender for Cloud** provides foundational **Cloud Security Posture Management (Foundational CSPM)** out of the box—continuously assessing Azure resources against the **Microsoft Cloud Security Benchmark (MCSB)** and quantifying posture via **Secure Score**.

In this capstone Phase 1 lab, you will onboard an Azure subscription into **Microsoft Defender for Cloud**, intentionally deploy a non-compliant test environment containing high-severity configuration gaps, inspect **Secure Score** security controls and healthy/unhealthy resource ratios, remediate high-severity findings using both **Quick Fix** remediation and manual hardening, and verify measurable **Secure Score** improvement.

### 🎯 Learning Objectives

* **Foundational CSPM Onboarding:** Enable Microsoft Defender for Cloud on an Azure subscription using the free **Foundational CSPM** tier and configure security contact notifications.
* **Non-Compliant Baseline Simulation:** Deploy intentionally misconfigured resources (a Storage Account allowing HTTP/public blob access and a Key Vault missing Purge Protection) to observe real-time posture assessment.
* **Secure Score & MCSB Control Analysis:** Navigate **Secure Score** security controls (`Enable encryption at rest`, `Implement security best practices`, `Restrict unauthorized network access`) and prioritize high-impact recommendations.
* **Guided & Quick-Fix Remediation:** Remediate high-severity recommendations via Azure Portal **Fix** actions and PowerShell automation, then validate compliance state transitions from `Unhealthy` to `Healthy`.

## 🗺️ Defender for Cloud Posture Assessment & Remediation Workflow

```mermaid
flowchart TB
    subgraph Sub["☁️ Azure Subscription (Monitored Scope)"]
        direction TB
        STG["🗄️ Non-Compliant Storage<br/>• HTTP Allowed ❌<br/>• Public Blob Access Enabled ❌"]
        KV["🔑 Non-Compliant Key Vault<br/>• Purge Protection Disabled ❌"]
    end

    subgraph MCSB["📐 Microsoft Cloud Security Benchmark (MCSB)"]
        direction TB
        POL["📜 Azure Policy Assessment Engine<br/>(Continuous Configuration Evaluation)"]
    end

    subgraph MDC["🛡️ Microsoft Defender for Cloud (Foundational CSPM)"]
        direction TB
        SS1["📉 Initial Secure Score<br/>(Unhealthy Resources Flagged)"]
        REC["🚨 High-Severity Recommendations<br/>• Secure transfer to storage accounts<br/>• Storage public access disallowed<br/>• Key vaults should have purge protection"]
        FIX["🔧 Remediation Engine<br/>(One-Click Quick Fix / Hardening Script)"]
        SS2["📈 Improved Secure Score<br/>(Resources Transition to Healthy ✅)"]
    end

    STG & KV -->|Metadata & Config Telemetry| POL
    POL --> SS1 --> REC --> FIX --> SS2
    FIX -.->|Enforces Hardened Config| STG & KV

    style Sub fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000
    style MCSB fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style MDC fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style STG fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style KV fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style SS2 fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). |
| **Required Permissions** | `Security Admin` + `Contributor` (or `Owner`) on the target subscription so you can onboard Defender for Cloud, view recommendations, and apply remediation fixes. |
| **Assessment Latency Note** | Newly deployed Azure resources typically take **5 to 15 minutes** to appear in Defender for Cloud Secure Score blades after Azure Policy evaluation completes. |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Security`, `Az.Storage`, and `Az.KeyVault` modules installed, or **Azure Cloud Shell**. |

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Enable Microsoft Defender for Cloud (Foundational CSPM)

1. Sign in to the [**Azure Portal**](https://portal.azure.com).
2. Search for **Microsoft Defender for Cloud** and open the service dashboard.
3. Navigate to **Management** > **Environment settings** > expand your **Tenant Root Group** and click your **Azure Subscription**.
4. **Configure Foundational CSPM (Free Tier):**
   * On the **Defender plans** blade, ensure **Foundational CSPM** is set to **On** (`$0/month` — automatically enables the **Microsoft Cloud Security Benchmark** policy initiative on your subscription).
   * Keep paid workload plans (Servers, SQL, Storage, Containers, Defender CSPM) **Off** during this baseline lab to keep costs at `$0.00`.
   * Click **Save** if any changes were made.
5. **Configure Security Contacts & Email Notifications:**
   * In the left blade of your subscription environment settings, select **Email notifications**.
   * Enter your lab notification email address under **Additional email addresses**.
   * Under **Notification types**, select **Notify about alerts with the following severity (or higher):** `High`.
   * Click **Save**.

### Phase B: Deploy Non-Compliant Resources to Generate Posture Findings

To observe Defender for Cloud detecting and scoring real configuration gaps, deploy two deliberately misconfigured PaaS resources:

1. **Create Resource Group:** `rg-sc500-lab16-cspm` in `Central India` (or your nearest region).
2. **Deploy a Non-Compliant Storage Account:**
   * Create a Storage Account named `stsc500lab16<random5digits>` in `rg-sc500-lab16-cspm` (`Standard_LRS`).
   * On the **Advanced** tab, deliberately **uncheck** *Require secure transfer for REST API operations* (`HTTPS-only = Disabled`) and **check** *Allow enabling anonymous access on individual containers*.
   * Complete creation.
3. **Deploy a Non-Compliant Key Vault:**
   * Create a Key Vault named `kv-sc500-lab16-<random4digits>` in `rg-sc500-lab16-cspm` (`Standard` tier).
   * Leave **Purge protection** set to **Disable purge protection** and select **Vault access policy** under **Access configuration**.
   * Complete creation.
4. **Wait for Policy Evaluation (~10 Minutes):**
   * Allow Azure Policy and Defender for Cloud 10–15 minutes to scan the newly created resources.

### Phase C: Review Secure Score & High-Severity Recommendations

1. In **Microsoft Defender for Cloud**, navigate to **General** > **Overview** and review your current **Secure Score** percentage and **Regulatory compliance** tile (`Microsoft Cloud Security Benchmark`).
2. Navigate to **Cloud Security** > **Secure score** > click your **Subscription** name.
3. Expand the **Security controls** list (e.g., *Enable encryption at rest*, *Implement security best practices*, *Restrict unauthorized network access*) and sort by **Potential score increase** or **Severity (High)**.
4. Navigate to **Cloud Security** > **Recommendations** > filter by **Resource group:** `rg-sc500-lab16-cspm` and **Severity:** `High` / `Medium`.
5. Locate the triggered recommendations on your lab resources:
   * **`Secure transfer to storage accounts should be enabled`** (`High` severity — affects `stsc500lab16...`)
   * **`Storage account public access should be disallowed`** (`High` severity — affects `stsc500lab16...`)
   * **`Key vaults should have purge protection enabled`** (`Medium/High` severity — affects `kv-sc500-lab16-...`)
   * **`Azure Key Vault should use RBAC permission model`** (`Medium` severity — affects `kv-sc500-lab16-...`)

### Phase D: Remediate High-Severity Gaps & Verify Secure Score Improvement

1. **Remediate Using Defender for Cloud "Quick Fix":**
   * Click on **`Secure transfer to storage accounts should be enabled`**.
   * Inspect the **Description**, **Remediation steps**, and **Unhealthy resources** tab.
   * Select your storage account `stsc500lab16...` and click the **Fix** button (lightning bolt icon) at the top of the unhealthy resources list.
   * Review the remediation parameters (`supportsHttpsTrafficOnly = true`) and click **Fix 1 resource**.
2. **Remediate Remaining Storage & Key Vault Gaps:**
   * Open **`Storage account public access should be disallowed`**, select `stsc500lab16...`, and click **Fix** (or disable anonymous access in the Storage Account **Configuration** blade).
   * Open your Key Vault `kv-sc500-lab16-...` > **Properties** > enable **Purge protection** > **Save**.
   * Open **Access configuration** > switch to **Azure role-based access control (recommended)** > **Apply**.
3. **Trigger On-Demand Compliance Scan & Verify Healthy State:**
   * Wait ~5–10 minutes (or run `Start-AzPolicyComplianceScan` via PowerShell) and refresh **Defender for Cloud** > **Recommendations**.
   * Confirm that your storage account and Key Vault move from **Unhealthy resources** to **Healthy resources**, and observe the corresponding uptick in your **Secure Score** control points.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Security`, `Az.Storage`, `Az.KeyVault`, `Az.PolicyInsights`) scripts to configure Defender security contacts, deploy the non-compliant baseline, query Defender recommendations programmatically, remediate the gaps, and trigger an on-demand compliance scan.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Security, Az.Storage, Az.KeyVault, Az.PolicyInsights -Scope CurrentUser -Force

Connect-AzAccount

$RgName       = "rg-sc500-lab16-cspm"
$Location     = "centralindia"
$RandomSuffix = Get-Random -Minimum 10000 -Maximum 99999
$StgName      = "stsc500lab16$RandomSuffix"
$KvName       = "kv-sc500-lab16-$($RandomSuffix.ToString().Substring(0,4))"
$AdminEmail   = "secops-lab@yourdomain.com" # Replace with your notification email

Write-Host "Lab 1.6 Targets -> Storage: $StgName | Key Vault: $KvName" -ForegroundColor Cyan
```

### 2️⃣ Configure Defender Security Contact & Verify Benchmark Assignment

```powershell
# Configure Security Contact Email & High-Severity Alert Notifications
Set-AzSecurityContact -Name "default" `
    -Email $AdminEmail `
    -AlertAdmin `
    -NotifyOnAlert

# Verify Microsoft Cloud Security Benchmark (MCSB) Policy Assignment on Subscription
$SubId = (Get-AzContext).Subscription.Id
Get-AzPolicyAssignment -Scope "/subscriptions/$SubId" |
    Where-Object { $_.Properties.DisplayName -like "*Microsoft cloud security benchmark*" } |
    Select-Object Name, @{N="DisplayName";E={$_.Properties.DisplayName}}, @{N="EnforcementMode";E={$_.Properties.EnforcementMode}}
```

### 3️⃣ Deploy Non-Compliant Storage Account & Key Vault (Posture Test)

```powershell
# Create Resource Group
New-AzResourceGroup -Name $RgName -Location $Location

# 1. Deploy Intentionally Non-Compliant Storage Account (HTTP allowed, Public Blob Access enabled)
$NonCompliantStg = New-AzStorageAccount -ResourceGroupName $RgName `
    -Name $StgName `
    -Location $Location `
    -SkuName "Standard_LRS" `
    -Kind "StorageV2" `
    -EnableHttpsTrafficOnly $false `
    -AllowBlobPublicAccess $true

# 2. Deploy Intentionally Non-Compliant Key Vault (Purge Protection omitted, Legacy Access Policy mode)
$NonCompliantKv = New-AzKeyVault -VaultName $KvName `
    -ResourceGroupName $RgName `
    -Location $Location `
    -Sku "Standard" `
    -SoftDeleteRetentionInDays 7

Write-Host "Deployed non-compliant resources. Triggering initial policy evaluation..." -ForegroundColor Yellow
Start-AzPolicyComplianceScan -ResourceGroupName $RgName -AsJob | Out-Null
```

### 4️⃣ Query Current Secure Score & Unhealthy Defender Recommendations

```powershell
# Query Subscription Secure Score
Write-Host "=== Current Subscription Secure Score ===" -ForegroundColor Cyan
Get-AzSecuritySecureScore | Select-Object Name, DisplayName, CurrentScore, MaxScore, Percentage, Weight

# Query Unhealthy Security Assessments (Recommendations) in the Lab Resource Group
Write-Host "`n=== Unhealthy Defender Recommendations (Lab RG) ===" -ForegroundColor Cyan
Get-AzSecurityAssessment | Where-Object {
    $_.Id -like "*$RgName*" -and $_.Status.Code -eq "Unhealthy"
} | Select-Object DisplayName, @{N="Status";E={$_.Status.Code}}, @{N="ResourceId";E={$_.ResourceDetails.Id}} |
    Format-Table -AutoSize
```

### 5️⃣ Remediate High-Severity Configuration Gaps via PowerShell

```powershell
# 1. Remediate Storage Account: Enforce HTTPS-Only, TLS 1.2, and Disallow Public Blob Access
Set-AzStorageAccount -ResourceGroupName $RgName `
    -Name $StgName `
    -EnableHttpsTrafficOnly $true `
    -MinimumTlsVersion "TLS1_2" `
    -AllowBlobPublicAccess $false

Write-Host "Remediated Storage Account ($StgName): HTTPS-Only + TLS 1.2 + Public Access Disabled." -ForegroundColor Green

# 2. Remediate Key Vault: Enable Purge Protection & Switch to Azure RBAC Mode
Update-AzKeyVault -ResourceGroupName $RgName `
    -VaultName $KvName `
    -EnablePurgeProtection `
    -EnableRbacAuthorization $true

Write-Host "Remediated Key Vault ($KvName): Purge Protection + Azure RBAC Enabled." -ForegroundColor Green

# 3. Trigger On-Demand Azure Policy Compliance Scan to Update Secure Score
Write-Host "Starting on-demand policy compliance scan (takes ~3-5 minutes)..." -ForegroundColor Yellow
Start-AzPolicyComplianceScan -ResourceGroupName $RgName
Write-Host "Compliance scan completed. Refresh Defender for Cloud Secure Score." -ForegroundColor Cyan
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Delete Resource Group and all Lab 1.6 Resources
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 1.6 Resource Group deleted cleanly." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Use Free Foundational CSPM (`$0.00`):** Foundational CSPM in Microsoft Defender for Cloud is **completely free** on all Azure subscriptions and includes continuous MCSB policy evaluation, Secure Score calculation, and Quick-Fix remediation. Keep paid Defender plans (`Defender CSPM`, `Defender for Servers`, etc.) turned **Off** until you reach Phase 2/3 labs that specifically test them.
2. **Avoid Deploying Expensive Compute for Posture Testing:** PaaS resources like an empty `Standard_LRS` Storage Account and `Standard` Key Vault cost **$0.00** (or fractions of a penny) while generating rich Secure Score recommendations immediately.
3. **Use `Start-AzPolicyComplianceScan` Instead of Leaving Resources Running Overnight:** Triggering an on-demand compliance scan updates Azure Policy and Defender assessments within minutes so you can verify your remediation and delete the resource group in the same session.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Defender for Cloud Environment Settings** showing `Foundational CSPM` enabled (`On`) and Security Contact email configured. | `![Defender Foundational CSPM](./screenshots/01-defender-foundational-cspm.png)` |
| **2** | **Unhealthy Recommendations Before Remediation** showing `Secure transfer to storage accounts should be enabled` and `Storage account public access should be disallowed` flagging `stsc500lab16...`. | `![Unhealthy Recommendations](./screenshots/02-defender-unhealthy-recommendations.png)` |
| **3** | **Quick Fix Remediation Confirmation** showing the Defender **Fix** blade enforcing `supportsHttpsTrafficOnly = true`. | `![Quick Fix Remediation](./screenshots/03-defender-quick-fix.png)` |
| **4** | **Healthy Compliance & Secure Score Gain** showing the lab storage account and Key Vault transitioned to **Healthy resources** with updated Secure Score points. | `![Healthy Secure Score](./screenshots/04-defender-healthy-secure-score.png)` |

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
* 📖 [Microsoft Learn: Foundational Cloud Security Posture Management (CSPM)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management)
* 📖 [Microsoft Learn: Improve your Secure Score in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secure-score-security-controls)
* 📖 [Microsoft Learn: Remediate recommendations in Microsoft Defender for Cloud (Quick Fix)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/remediate-recommendations)
* 📖 [Microsoft Learn: Introduction to the Microsoft Cloud Security Benchmark (MCSB)](https://learn.microsoft.com/en-us/security/benchmark/azure/introduction)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Foundational CSPM Is Free & Policy-Driven:** Defender for Cloud's posture engine is powered under the hood by **Azure Policy** evaluating the **Microsoft Cloud Security Benchmark (MCSB)**. Every recommendation maps directly to an underlying Azure Policy definition.
* **Prioritize by Security Control Weight, Not Just Recommendation Count:** Secure Score groups recommendations into **Security Controls** (e.g., *Enable encryption at rest*, *Manage access and permissions*). You earn full points for a control only when **all** recommendations within that control are remediated across **all** resources—making high-weight controls with few unhealthy resources your fastest Secure Score wins.
* **Quick Fix Automates Standardized Remediation:** Recommendations marked with the **Fix** icon execute built-in ARM/Policy remediation tasks directly from the Defender portal without requiring custom scripts, accelerating mean-time-to-remediate (MTTR) across multi-resource environments.
* **Foundational CSPM vs. Defender CSPM (Paid):** Free Foundational CSPM provides continuous posture assessment and Secure Score; upgrading to paid **Defender CSPM** (covered in **Lab 3.2**) adds **Attack Path Analysis**, **Cloud Security Explorer (graph queries)**, **agentless secret scanning**, and **governance rules with SLAs**.
