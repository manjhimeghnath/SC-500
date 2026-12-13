# 🕸️ Lab 3.2 — Defender CSPM & Attack Path Analysis

> **Uncovering Multi-Hop Breach Chains, Exposed Secrets, and Toxic Security Combinations Using Microsoft Defender CSPM, Attack Path Analysis, and Cloud Security Explorer**

## 📋 Executive Summary

Isolated security recommendations tell you *what* is misconfigured on a single resource, but they rarely show *how* an external attacker can chain multiple weaknesses together—such as an internet-exposed compute workload holding a plaintext secret or privileged identity that leads to sensitive data. **Microsoft Defender Cloud Security Posture Management (Defender CSPM)** builds a unified **Cloud Security Graph** across your environment to expose **Attack Paths**, run **agentless secret scanning**, and let you query complex risk relationships interactively with **Cloud Security Explorer**.

In this hands-on lab, you will enable **Defender CSPM** (including agentless scanning capabilities) on your Azure subscription, stage a realistic multi-hop risk scenario in a dedicated lab resource group, inspect **Attack Path Analysis** and **secrets scanning** findings, run custom queries in **Cloud Security Explorer** and **Azure Resource Graph**, and break the attack path by remediating its root choke points.

### 🎯 Learning Objectives

* **Defender CSPM vs. Foundational CSPM:** Enable **Defender CSPM** on your subscription and understand the capabilities it unlocks beyond free Foundational CSPM (Attack Path Analysis, Cloud Security Explorer, agentless secret scanning, and governance rules).

* **Attack Path Analysis:** Navigate multi-step attack paths in Defender CSPM to see entry points, intermediate pivots, and high-impact target assets, then identify the single remediation that breaks the chain.

* **Secret Scanning & Graph Hunting:** Inspect exposed secrets findings and query the Cloud Security Graph in **Cloud Security Explorer** (and Azure Resource Graph) to locate risky resource combinations.

* **Choke-Point Remediation:** Remediate the underlying exposure/permission gap and verify how breaking the chain reduces risk in Defender CSPM.

## 🗺️ Cloud Security Graph & Attack Path Choke-Point Architecture

```mermaid
flowchart LR
    subgraph Entry["🌐 1. Initial Exposure / Entry Point"]
        EXP["⚠️ Exposed Workload / Public Ingress<br/>(Public IP / Open Management / Misconfig)"]
    end

    subgraph Pivot["🔗 2. Lateral / Privilege / Secret Pivot"]
        SEC["🗝️ Discovered Secret / Overprivileged Identity<br/>(Agentless Secret Scan / High Privilege)"]
    end

    subgraph Target["💎 3. High-Impact Target Asset"]
        DATA["🗄️ Sensitive Data / Key Vault / Control Plane<br/>(Critical Asset / Confidential Data)"]
    end

    subgraph CSPM["🛡️ Microsoft Defender CSPM Engine"]
        CSG["🕸️ Cloud Security Graph"]
        APA["🧭 Attack Path Analysis<br/>(Prioritized Exploit Chains)"]
        CSE["🔎 Cloud Security Explorer<br/>(Interactive Graph Queries)"]
    end

    EXP -->|Step 1: Gain Foothold| SEC -->|Step 2: Escalate / Pivot| DATA
    EXP & SEC & DATA -->|Ingests Posture & Relationships| CSG
    CSG --> APA & CSE
    APA -.->|Break Chain at Choke Point ❌| Pivot

    style Entry fill:#FDE7E9,stroke:#A80000,stroke-width:2px,color:#000
    style Pivot fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000
    style Target fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style CSPM fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style APA fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000


```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Pay-As-You-Go or Visual Studio subscription) with permissions to configure Defender for Cloud plans. | 
| **Required Permissions** | `Security Admin` + `Contributor` (or `Owner`) on the target subscription/resource group. | 
| **Licensing & Cost Note (CRITICAL)** | **Defender CSPM** is a paid plan billed per billable resource (such as VMs, storage accounts, and SQL servers, prorated hourly). Enable it only for your testing window and turn it **Off** or delete the lab resource group immediately after completing the lab. | 
| **Evaluation Latency Note** | Cloud Security Graph generation, Attack Path Analysis, and agentless secret scanning can take **15 to 60 minutes** after enabling Defender CSPM and provisioning resources. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Security`, and `Az.ResourceGraph` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Enable Defender CSPM & Agentless Scanning

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. Navigate to **Microsoft Defender for Cloud** > **Management** > **Environment settings** > select your **Azure Subscription**.

3. On the **Defender plans** blade:

   * Toggle **Defender CSPM** to **On**.

   * Click **Settings** next to **Defender CSPM** (or **Configure** / **Edit settings**) and verify that **Agentless scanning for virtual machines** (and secret scanning / sensitive data discovery options shown for your plan) are enabled > **Save**.

4. Click **Save** at the bottom of the **Defender plans** blade if changes were made.

### Phase B: Stage a Lab Workload & Observe Posture / Graph Ingestion

1. **Create a Dedicated Lab Resource Group:** `rg-sc500-lab32-cspm` in `Central India` (or your nearest region).

2. **Deploy a Test Workload & Storage/Vault Assets:**

   * Deploy a small test VM (`vm-sc500-lab32`, `Standard_B1s`, Ubuntu 22.04 LTS) and a test Storage Account (`stsc500lab32<random5digits>`, `Standard_LRS`) inside `rg-sc500-lab32-cspm`.

   * *(Optional Safe Simulation)*: Avoid storing real production secrets anywhere; if testing secret scanning concepts, review built-in secret scanning recommendations, **Cloud Security Explorer** templates, and **Inventory** secret tabs across your connected environment.

3. **Allow Graph & Assessment Processing:**

   * Give Defender CSPM 15–30 minutes to refresh the Cloud Security Graph across your subscription.

### Phase C: Explore Attack Path Analysis, Secret Scanning & Cloud Security Explorer

1. **Inspect Attack Path Analysis:**

   * In **Microsoft Defender for Cloud**, navigate to **Cloud Security** > **Attack path analysis** (or **Recommendations** > **Attack path**).

   * Filter or inspect available attack paths in your subscription.

   * Click an attack path to open the visual graph: examine the **entry node**, **intermediate relationships/permissions**, **target asset**, and the **Remediation steps** panel showing which recommendation breaks the chain.

2. **Review Secret Scanning Findings:**

   * Navigate to **Microsoft Defender for Cloud** > **Cloud Security** > **Recommendations** and search for `secret` (under **Remediate vulnerabilities** or secrets recommendations), or inspect **Inventory** > select a resource and check available security/secrets tabs.

   * Review how Defender CSPM classifies findings (such as exposed credentials, cloud deployment secrets, or machine secrets) and maps affected resources.

3. **Query the Cloud Security Graph with Cloud Security Explorer:**

   * Navigate to **Microsoft Defender for Cloud** > **Cloud Security** > **Cloud Security Explorer**.

   * Select a built-in query template (for example, queries related to internet exposure, secrets, or identity/storage risk) or construct a custom graph query connecting resource nodes and security posture filters, then click **Search**.

   * Export or note the matching resources for remediation tracking.

### Phase D: Remediate Choke Points & Validate Risk Reduction

1. Open the **Remediation steps** tab on a high-priority attack path or recommendation affecting `rg-sc500-lab32-cspm`.

2. Apply the recommended fix (for example, tightening network exposure/NSG rules, removing unnecessary permissions, or disabling public access on non-public storage/vault resources).

3. Re-run your **Cloud Security Explorer** query and monitor **Attack path analysis** after the next graph evaluation cycle to verify the remediated path/node is resolved.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Security`, `Az.ResourceGraph`, `Az.Resources`) scripts to enable **Defender CSPM**, query attack paths and security assessments, run an Azure Resource Graph inventory check, and clean up lab resources.

### 1️⃣ Connect & Initialize Variables

```
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Security, Az.ResourceGraph -Scope CurrentUser -Force

Connect-AzAccount

$RgName   = "rg-sc500-lab32-cspm"
$Location = "centralindia"
$SubId    = (Get-AzContext).Subscription.Id

Write-Host "Lab 3.2 Subscription: $SubId | RG: $RgName" -ForegroundColor Cyan

```

### 2️⃣ Enable Defender CSPM Plan on Subscription

```
# Enable Defender CSPM (Cloud Security Posture Management)
Set-AzSecurityPricing -Name "CloudPosture" -PricingTier "Standard"

# Verify pricing tier for CloudPosture (Defender CSPM)
Get-AzSecurityPricing -Name "CloudPosture" |
    Select-Object Name, PricingTier, SubPlan | Format-Table -AutoSize

```

### 3️⃣ Create Dedicated Lab Resource Group & Baseline Storage Account

```
New-AzResourceGroup -Name $RgName -Location $Location -Force | Out-Null

$RandomSuffix = Get-Random -Minimum 10000 -Maximum 99999
$StgName      = "stsc500lab32$RandomSuffix"

New-AzStorageAccount -ResourceGroupName $RgName -Name $StgName `
    -Location $Location -SkuName "Standard_LRS" -Kind "StorageV2" `
    -EnableHttpsTrafficOnly $true -AllowBlobPublicAccess $false | Out-Null

Write-Host "Provisioned lab resource group ($RgName) and storage account ($StgName)." -ForegroundColor Green

```

### 4️⃣ Query Defender Attack Paths & Resource Graph Posture

```
# 1. Query Defender Attack Paths via REST API
$AttackPathUri = "https://management.azure.com/subscriptions/$SubId/providers/Microsoft.Security/attackPaths?api-version=2023-11-01-preview"
try {
    $AttackPaths = Invoke-AzRestMethod -Method Get -Uri $AttackPathUri -ErrorAction Stop
    $PathContent = ($AttackPaths.Content | ConvertFrom-Json).value
    Write-Host "=== Defender Attack Paths Found: $($PathContent.Count) ===" -ForegroundColor Cyan
    $PathContent | Select-Object name, @{N="Title";E={$_.properties.displayName}}, @{N="Severity";E={$_.properties.riskLevel}} |
        Format-Table -AutoSize
}
catch {
    Write-Warning "Attack Paths API preview/query returned: $($_.Exception.Message). Inspect via Defender for Cloud portal blade."
}

# 2. Query Lab Resources via Azure Resource Graph
Search-AzGraph -Query @"
Resources
| where resourceGroup =~ '$RgName'
| project name, type, location, subscriptionId
"@ | Format-Table -AutoSize

```

### 5️⃣ Cleanup Script (Post-Lab Teardown & Optional Plan Reset)

```
# 1. Delete Lab Resource Group
Remove-AzResourceGroup -Name $RgName -Force

# 2. Optional: Revert CloudPosture back to Free tier if not continuing other paid CSPM labs
# Set-AzSecurityPricing -Name "CloudPosture" -PricingTier "Free"

Write-Host "Lab 3.2 resource group cleaned up." -ForegroundColor Gray

```

## 💰 Cost-Saving Best Practices

1. **Defender CSPM Is Billed Per Resource & Prorated Hourly:** Unlike free Foundational CSPM, **Defender CSPM** charges per billable resource (such as VMs, storage accounts, and SQL servers). Keep your lab resource group small and delete it immediately after capturing evidence.

2. **Set Up a Budget Alert Before Enabling Paid Plans:** Ensure an Azure budget alert is active on your subscription so unexpected multi-resource scans never surprise you.

3. **Combine CSPM Labs in One Window:** If you plan to run additional posture/graph checks across other labs, execute them within the same testing window before reverting `CloudPosture` to `Free` (if desired).

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Defender CSPM Plan Enabled** showing `Defender CSPM` toggled `On` with agentless scanning settings configured. | `![Defender CSPM Enabled](./screenshots/01-defender-cspm-plan-enabled.png)` | 
| **2** | **Attack Path Analysis Graph** showing an attack path chain, affected nodes, and remediation choke points. | `![Attack Path Analysis](./screenshots/02-defender-attack-path-graph.png)` | 
| **3** | **Secret Scanning / Recommendations** showing secrets-related posture findings or asset inventory details. | `![Secret Scanning Findings](./screenshots/03-defender-secrets-scanning.png)` | 
| **4** | **Cloud Security Explorer Query Results** showing a graph query and matching resources in the results pane. | `![Cloud Security Explorer](./screenshots/04-cloud-security-explorer-query.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Security explorer and attack paths in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path)

* 📖 [Microsoft Learn: Protecting secrets in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/secrets-scanning)

* 📖 [Microsoft Learn: Proactively hunt for security risks with Cloud Security Explorer](https://learn.microsoft.com/en-us/azure/defender-for-cloud/how-to-use-cloud-security-explorer)

* 📖 [Microsoft Learn: Foundational CSPM vs. Defender CSPM plans](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Attack Paths Prioritize Chain-Breaking Fixes:** An attack path connects multiple conditions (exposure + privilege/secret + high-value asset). Fixing the choke point that breaks the chain eliminates the entire simulated exploit path rather than treating isolated warnings equally.

* **Cloud Security Graph Powers Proactive Hunting:** **Cloud Security Explorer** lets security teams query relationships across assets, identities, exposures, and secrets—turning reactive alert triage into proactive risk hunting.

* **Agentless Scanning Reduces Operational Overhead:** Agentless posture, vulnerability, and secret scanning evaluate VMs and cloud deployments without requiring in-guest agents on every machine, though always verify plan scope and cost implications before enabling across production subscriptions.
