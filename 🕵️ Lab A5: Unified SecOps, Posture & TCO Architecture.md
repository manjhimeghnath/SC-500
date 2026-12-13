# 🛡️ Lab A5: Unified SecOps, Posture & TCO Architecture
> *Architecting a unified security operations and posture model combining Microsoft Defender CSPM, Defender workload plans, Microsoft Sentinel, and Microsoft Security Copilot across Azure, hybrid, and multicloud (AWS/GCP) environments—mapped directly to tier/plan selection, cost, and operational SLAs.*

---

## 📋 Executive Summary

Fragmented security tooling across Azure, hybrid servers, and multicloud platforms (AWS and GCP) creates blind spots, alert fatigue, and unpredictable ingestion/licensing costs. In **Lab A5**, you will design and validate a **Unified SecOps, Posture & TCO Architecture** bringing together **Microsoft Defender for Cloud (CSPM + workload protections)**, **Microsoft Sentinel**, and **Microsoft Security Copilot**.

You will implement:
* **Defender CSPM & Workload Plans:** Cloud Security Posture Management (attack path analysis, regulatory compliance, posture governance) paired with workload protections (such as Servers, Storage, Containers, Databases, or AI/Key Vault plans where applicable) across Azure, hybrid (Azure Arc), and multicloud (AWS/GCP connectors).
* **Microsoft Sentinel SIEM/SOAR:** Centralized log ingestion, threat detection analytics rules, incident triage, and automation playbooks backed by a Log Analytics workspace.
* **Microsoft Security Copilot Integration:** AI-assisted incident summarization, KQL/hunting acceleration, and guided response workflows integrated with Sentinel and Defender telemetry.
* **Tier, Plan & TCO SLA Mapping:** Deliberate selection of Defender plans, Log Analytics commitment tiers/tables, ingestion filtering, and retention windows aligned to target **Mean Time to Detect (MTTD)** and **Mean Time to Respond (MTTR)** SLAs without runaway spend.

---

## ✅ Prerequisites

Before starting the lab, ensure you have the following in place:

1. **Azure Subscription & Permissions:**
   * Active Azure subscription with **Owner** or **Security Admin + Log Analytics Contributor + Sentinel Contributor** rights on the target resource group/subscription.
   * Resource providers registered: `Microsoft.Security`, `Microsoft.OperationalInsights`, `Microsoft.SecurityInsights`, `Microsoft.HybridCompute`.
2. **Workstation & Tooling:**
   * **Azure PowerShell (`Az` module)** installed (`Az.Accounts`, `Az.Resources`, `Az.OperationalInsights`, `Az.SecurityInsights`).
   * **Git** for committing the lab guide, diagrams, and evidence to your repository.
3. **Hybrid, Multicloud & Security Copilot Readiness:**
   * Optional test VMs or hybrid/multicloud context (AWS/GCP account connectors or architectural design notes) if testing cross-cloud posture and ingestion connectors.
   * Access to **Microsoft Security Copilot** (where provisioned/licensed in your tenant) to validate AI-assisted investigation and SOC workflows.
4. **Naming & TCO Plan:**
   * Dedicated lab prefix (for example, `lba5`), resource group (`rg-laba5-secops`), Log Analytics workspace (`law-lba5-<suffix>`), and Sentinel workspace onboarding.
   * Defined target SLAs (for example, Tier-1 critical alerts triaged in less than 15 minutes; interactive query retention of 31–90 days with archive tier for longer audit needs).

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence via the **Azure Portal**, **Microsoft Defender portal**, and **Microsoft Sentinel** (using the Automation section below to provision core workspace and security resources).

### Step 1: Create Resource Group & Log Analytics Workspace
1. Create a resource group (`rg-laba5-secops`) in your selected Azure region.
2. Create a **Log Analytics Workspace** (`law-lba5-<suffix>`) with an appropriate data retention setting (for example, `30` days for short lab runs, or aligned to compliance/SLA requirements).
3. Review workspace pricing/commitment tier options and note how daily GB ingestion and data tiers (Analytics vs. Basic/Auxiliary logs) affect monthly TCO.

### Step 2: Onboard Microsoft Sentinel & Configure Data Connectors
1. Onboard **Microsoft Sentinel** onto your Log Analytics workspace (`law-lba5-<suffix>`).
2. Enable foundational data connectors (such as Azure Activity, Defender for Cloud alerts, Entra ID/sign-in/audit logs where available, or syslog/CEF collectors for hybrid/multicloud sources).
3. Filter noisy/low-value log streams at collection or ingestion time so high-signal security telemetry stays cost-effective.

### Step 3: Configure Defender CSPM & Workload Plans Across Azure, Hybrid & Multicloud
1. Open **Microsoft Defender for Cloud -> Environment settings** and select your subscription (and AWS/GCP connectors or Azure Arc hybrid scope where applicable).
2. Enable **Defender CSPM** (attack path analysis, cloud security explorer, governance rules) and selectively enable **Defender workload plans** (such as Defender for Servers, Storage, Key Vault, or Containers) on in-scope workloads rather than blindly turning on every plan across non-production environments.
3. Map each plan to the risk profile and SLA of the protected assets (for example, internet-facing or crown-jewel workloads get full workload protection; low-risk dev sandboxes get CSPM baseline).

### Step 4: Build Detection Rules, Automation & Security Copilot Workflows
1. In **Microsoft Sentinel**, review/enable high-fidelity **Analytics rules** (scheduled or NRT rules) mapped to MITRE ATT&CK tactics and severity levels tied to your SOC SLAs.
2. Configure **Automation rules / Logic App playbooks** for enrichment, assignment, or containment on high-severity incidents.
3. In **Microsoft Security Copilot** (and integrated Sentinel/Defender experiences), practice using AI prompts/plugins to summarize incidents, explain alerts, draft KQL hunting queries, and guide response steps while keeping human-in-the-loop approval for actions.

### Step 5: Model TCO & Operational SLAs Across Tiers
1. Document a **Tier & SLA Matrix** comparing:
   * **Full protection + real-time/high-priority alerting** (for Tier-1 production workloads requiring tight MTTD/MTTR SLAs), versus
   * **CSPM posture + selective/basic logging** (for lower-tier or non-production environments).
2. Estimate monthly cost drivers: Defender plan per-resource/per-vCPU/per-GB pricing, Log Analytics ingestion GB/day, retention/archive tiers, and Security Copilot capacity units (SCUs).

### Step 6: Validate Posture, Incident Triage & End-to-End Telemetry
1. Check **Defender for Cloud** recommendations and attack paths to verify posture visibility.
2. Confirm a test alert or event flows into **Microsoft Sentinel** and generates or updates an incident.
3. Validate that incident severity, routing, and investigation notes align with your target response SLA.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script provisions the resource group, Log Analytics workspace, and Microsoft Sentinel onboarding using the `Az` module. Adjust parameters before running.

```powershell
#Requires -Modules Az.Accounts, Az.Resources, Az.OperationalInsights, Az.SecurityInsights

[CmdletBinding()]
param (
    [string]$Location = "westeurope",
    [string]$ResourceGroupName = "rg-laba5-secops",
    [string]$Prefix = "lba5",
    [int]$RetentionInDays = 30
)

$ErrorActionPreference = "Stop"
$suffix = Get-Random -Minimum 1000 -Maximum 9999$lawName = "law-$Prefix-$suffix"

# --- Step 1: Resource Group & Log Analytics Workspace ---
Write-Host "[1/3] Creating Resource Group and Log Analytics Workspace ($lawName)..." -ForegroundColor Cyan
$rg = New-AzResourceGroup -Name $ResourceGroupName -Location$Location -Force

$law = New-AzOperationalInsightsWorkspace `
    -ResourceGroupName $ResourceGroupName `
    -Name $lawName `
    -Location $Location `
    -Sku "PerGB2018" `
    -RetentionInDays $RetentionInDays

# --- Step 2: Onboard Microsoft Sentinel ---
Write-Host "[2/3] Onboarding Microsoft Sentinel to workspace ($lawName)..." -ForegroundColor Cyan
New-AzSentinelOnboardingState `
    -ResourceGroupName $ResourceGroupName `
    -WorkspaceName $lawName `
    -Name "default" | Out-Null

# --- Step 3: Output Workspace & Sentinel Details ---
Write-Host "[3/3] Lab A5 SecOps foundation ready." -ForegroundColor Green
Write-Host "  Resource Group       : $ResourceGroupName" -ForegroundColor Yellow
Write-Host "  Log Analytics Name   : $lawName" -ForegroundColor Yellow
Write-Host "  Workspace Resource ID : $($law.ResourceId)" -ForegroundColor Yellow
```

---

## 💰 Best Practices for Saving Lab Costs

* **Tear Down `rg-laba5-secops` Promptly:** Log Analytics workspaces, Sentinel onboarding, and Defender workload plans can incur charges while active; delete the resource group as soon as you capture screenshots.
* **Keep Retention Short & Scope Workload Plans Tightly:** Use minimal retention (such as `30` days) for short labs and avoid enabling every Defender workload plan across idle resources if you only need to demonstrate plan selection and CSPM.
* **Use `PerGB2018` Pay-As-You-Go for Small Labs:** Commitment tiers only save money above specific daily ingestion thresholds—for small lab test volumes, pay-as-you-go avoids over-committing.
* **Set Budget & Ingestion Alerts:** Configure a subscription/resource group budget alert (e.g., `$5` USD) and monitor daily ingestion volume during testing.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-defender-cspm.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1–2** | Log Analytics workspace and Microsoft Sentinel overview / connected data sources | `![Sentinel Workspace and Connectors](./screenshots/01-sentinel-connectors.png)` |
| **Step 3** | Defender for Cloud environment settings showing CSPM and selected workload plans | `![Defender CSPM and Workload Plans](./screenshots/02-defender-cspm-plans.png)` |
| **Step 4** | Sentinel analytics rule / automation rule and Security Copilot incident workflow | `![Sentinel Rules and Security Copilot](./screenshots/03-sentinel-copilot-workflow.png)` |
| **Step 5–6** | TCO / SLA tier mapping summary and live Sentinel incident / posture verification | `![TCO SLA Mapping and Incident](./screenshots/04-tco-sla-incident.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Unified SecOps, Posture & TCO Architecture

```mermaid
flowchart TB
    subgraph SOURCES [Azure, Hybrid and Multicloud Sources]
        AZ_RES["Azure Subscriptions and Workloads"]
        HYB_ARC["Hybrid Servers via Azure Arc"]
        MULTI_CLD["AWS and GCP Environments"]
    end

    subgraph POSTURE_SOC [Defender for Cloud, Sentinel and Security Copilot]
        MDC["Defender for Cloud - CSPM and Workload Plans"]
        SENTINEL["Microsoft Sentinel - SIEM, SOAR and Analytics"]
        COPILOT["Microsoft Security Copilot - AI Triage and KQL"]
    end

    subgraph FINOPS_SLA [TCO and SLA Governance]
        TCO["Plan and Tier Sizing - Ingestion, Retention, SCUs"]
        SLA["SOC SLAs - MTTD and MTTR by Asset Tier"]
    end

    AZ_RES --> MDC
    HYB_ARC --> MDC
    MULTI_CLD --> MDC

    MDC -->|"Alerts and posture signals"| SENTINEL
    AZ_RES -->|"Activity and resource logs"| SENTINEL
    HYB_ARC -->|"Security and syslog events"| SENTINEL
    MULTI_CLD -->|"Cloud audit / connector logs"| SENTINEL

    SENTINEL <-->|"Incident context and queries"| COPILOT
    TCO -.->|"Governs plan scope and retention"| MDC
    TCO -.->|"Governs log tiers and capacity"| SENTINEL
    SLA -.->|"Drives severity and response targets"| SENTINEL
```

### 2. Alert Triage & SLA Escalation Flow

```mermaid
sequenceDiagram
    participant Env as Azure / Hybrid / Multicloud Asset
    participant MDC as Defender CSPM / Workload Plan
    participant Sen as Microsoft Sentinel
    participant Cop as Security Copilot & SOC Analyst

    Env->>MDC: Emit posture finding or workload security event
    MDC->>Sen: Forward alert / telemetry to Sentinel
    Sen->>Sen: Correlate via Analytics Rule & trigger Automation
    Sen->>Cop: Summarize incident, context & suggested KQL/steps
    Cop-->>Sen: Provide triage summary for analyst review
    Sen-->>Cop: Analyst executes containment within SLA target
```

---

## 🔗 Reference Links & Further Reading

* **Microsoft Defender for Cloud Overview:** [Microsoft Learn — What is Microsoft Defender for Cloud?](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
* **Defender CSPM Capabilities:** [Microsoft Learn — Cloud security posture management (CSPM)](https://learn.microsoft.com/azure/defender-for-cloud/concept-cloud-security-posture-management)
* **Microsoft Sentinel Documentation:** [Microsoft Learn — What is Microsoft Sentinel?](https://learn.microsoft.com/azure/sentinel/overview)
* **Microsoft Sentinel Pricing & Cost Optimization:** [Microsoft Learn — Microsoft Sentinel pricing and billing](https://learn.microsoft.com/azure/sentinel/billing-model)
* **Microsoft Security Copilot in Sentinel & Defender:** [Microsoft Learn — Microsoft Security Copilot in Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/copilot-overview)

---

## 🎯 Takeaways from the Lab

1. **Right-Size Controls to Risk and SLA:** Not every workload needs maximum telemetry or every Defender plan—aligning posture depth and log tiers with asset criticality and MTTD/MTTR SLAs keeps TCO sustainable.
2. **Unify Posture and SIEM Telemetry:** Pairing **Defender CSPM/workloads** with **Microsoft Sentinel** connects misconfigurations and attack paths to live runtime detections and automated response.
3. **Use AI to Accelerate, Not Replace, Governance:** **Security Copilot** speeds up incident synthesis, hunting, and runbook execution, while deterministic rules, RBAC, and human approval keep actions safe.
4. **Control Ingestion and Retention Deliberately:** Filtering noise, choosing sensible retention/archive tiers, and monitoring spend prevent log volume surprises as hybrid and multicloud footprint grows.
