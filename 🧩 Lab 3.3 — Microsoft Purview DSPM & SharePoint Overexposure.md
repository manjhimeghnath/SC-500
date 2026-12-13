# 🧩 Lab 3.3 — Microsoft Purview DSPM & SharePoint Overexposure

> **Identifying SharePoint Oversharing and Overexposure Risks and Evaluating AI/Copilot Data Security Posture Using Microsoft Purview DSPM**

## 📋 Executive Summary

Generative AI assistants and Copilots honor underlying permission boundaries rather than inventing separate access rules—meaning if a sensitive file or site in **Microsoft SharePoint** is overshared (via broad internal links, `Everyone except external users`, or over-permissive external/guest access), AI prompts can surface and summarize that sensitive data to unintended audiences. At the same time, employees can inadvertently paste sensitive information into AI prompts or use unapproved AI apps/agents if data security posture is unmonitored.

In this hands-on lab, you will use **Microsoft Purview Data Security Posture Management (DSPM)** to inspect **SharePoint oversharing/overexposure risks** through **Data risk assessments** and evaluate **AI / Copilot data security posture**. You will review posture insights and recommendations, run or inspect oversharing assessments, examine AI interaction/risk posture controls (such as auditing, sensitive data exposure in AI prompts, and Data Loss Prevention / retention / labeling alignment), and document remediation actions to shrink data exposure safely.

### 🎯 Learning Objectives

* **SharePoint Oversharing & Overexposure Discovery:** Navigate Microsoft Purview **DSPM** > **Discover** > **Data risk assessments** to inspect default and custom oversharing/overexposure insights across SharePoint sites.

* **AI & Copilot Data Security Posture Evaluation:** Evaluate AI and Copilot data security posture in Purview DSPM—including sensitive data exposure in AI prompts/interactions, audit readiness, and recommended DLP/labeling/lifecycle guardrails.

* **Prioritized Containment & Remediation:** Differentiate between immediate containment (tightening broad sharing links, restricting site access, or reviewing site permissions) and durable content protection (sensitivity labels, DLP policies, and retention).

* **Compliance & Administrative Verification:** Verify Purview auditing and DSPM policy/assessment state via both the Microsoft Purview portal and PowerShell.

## 🗺️ Purview DSPM SharePoint Oversharing & AI Posture Architecture

```mermaid
flowchart TB
    subgraph DataSources["📂 Microsoft 365 & AI Data Plane"]
        direction TB
        SP["📁 SharePoint Sites & Libraries<br/>(Broad Links / Overexposed Permissions / Sensitive Files)"]
        AI["🤖 Microsoft 365 Copilot & AI Apps / Agents<br/>(User Prompts, Grounded Responses & Interactions)"]
    end

    subgraph PurviewDSPM["🛡️ Microsoft Purview DSPM"]
        direction TB
        DRA["📊 Data Risk Assessments<br/>(Oversharing & Overexposure Insights)"]
        AIP["🧠 AI & Copilot Data Security Posture<br/>(Sensitive Data in AI, Activity & Risk Insights)"]
        AUD["📜 Microsoft Purview Audit<br/>(AI Interaction & Admin Audit Trail)"]
    end

    subgraph Controls["🔒 Enforcement & Remediation Actions"]
        direction TB
        FIX_SH["✂️ Fix Oversharing<br/>(Revoke Broad Links / Tighten Access)"]
        LBL_DLP["🏷️ Sensitivity Labels, DLP & Retention<br/>(Classify, Block Leakage & Govern Lifecycle)"]
    end

    SP -->|Scans Permissions & Sensitivity| DRA
    AI -->|Evaluates Prompts, Grounding & Risk| AIP
    SP & AI -->|Streams Events| AUD
    DRA --> FIX_SH & LBL_DLP
    AIP --> LBL_DLP

    style DataSources fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style PurviewDSPM fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style Controls fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style DRA fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style AIP fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000


```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Microsoft 365 & Entra Tenant** | A test/sandbox tenant with SharePoint Online sites and Microsoft Purview portal access (Microsoft 365 E5 / Purview trial or Copilot/DSPM-licensed test environment). | 
| **Required Permissions** | Appropriate Microsoft Purview / DSPM permissions (such as **Data Security Posture Management Admin** / **Compliance Administrator** / **Global Administrator**, plus SharePoint site/admin permissions when adjusting site sharing). | 
| **Sample Content & Sharing Scenarios** | At least one SharePoint site with sample test files (avoid real production PII; use synthetic test documents) to observe oversharing/permission and sensitivity posture. | 
| **Assessment & Scan Latency Note** | Data risk assessments, classification scans, and AI interaction/audit telemetry can take **minutes to several hours** depending on tenant size and scan schedules. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with the `ExchangeOnlineManagement` module installed (`Connect-IPPSSession` for Security & Compliance PowerShell). | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Open Microsoft Purview & Inspect Data Security Posture Management (DSPM)

1. Sign in to the [**Microsoft Purview Portal**](https://purview.microsoft.com) using an account with Purview DSPM / compliance permissions.

2. In the left navigation pane, select **Data Security Posture Management** (or **Solutions** > **Data Security Posture Management**).

3. Review the **Overview / Posture** view to see top data security objectives, such as:

   * **Prevent oversharing of sensitive data**

   * **Prevent data exposure in AI / Microsoft 365 Copilot interactions**

   * Recommended actions (such as enabling auditing, applying sensitivity labels, configuring DLP policies, or setting retention policies).

### Phase B: Inspect SharePoint Oversharing & Overexposure Risks

1. In **Data Security Posture Management**, navigate to **Discover** > **Data risk assessments** (or open the oversharing risk card under data security posture).

2. **Review Default & Custom Assessments:**

   * Check **Default data risk assessments** (for example, Microsoft 365 / SharePoint oversharing insights) to identify sites or locations exhibiting broad sharing or sensitive content exposure.

   * If creating a **Custom data risk assessment** (supported for specific SharePoint sites up to portal limits):

     * Select **Create assessment** > name it (e.g., `dra-sc500-sharepoint-oversharing`).

     * Choose target SharePoint site(s) and sensitive information types / risk criteria, then start the assessment.

3. **Examine Overexposure Details & Remediation Paths:**

   * Drill into findings to see **which sites or items** have broad access (such as organization-wide links, `Everyone except external users`, or broad group/guest access) alongside sensitive data matches.

   * Note the two-pronged remediation model:

     * **Immediate access tightening:** Remove overly broad sharing links or narrow site/item permissions where access exceeds business need.

     * **Long-term content protection:** Apply **sensitivity labels**, **DLP policies**, or **retention/lifecycle policies** so protection travels with sensitive files even if sharing settings change.

### Phase C: Evaluate AI & Copilot Data Security Posture

1. Within **Data Security Posture Management**, inspect the **AI / Copilot** posture area (such as **AI interactions / Activity explorer / AI posture & recommendations** in DSPM).

2. **Audit Readiness & AI Activity Visibility:**

   * Verify whether **Microsoft Purview Audit** is active so Copilot / AI prompt and response events or compliance activities are recorded.

   * Inspect available AI posture metrics and recommendations—such as prompts/interactions involving sensitive information types, risky AI usage, or shadow/unapproved AI apps and agents.

3. **Review Recommended AI Guardrails:**

   * Check recommended policies linked from DSPM, including:

     * **Data Loss Prevention (DLP)** policies covering AI/Copilot prompts or sensitive data locations.

     * **Sensitivity labels** (including default sharing link and access controls on sensitive SharePoint/M365 content).

     * **Data lifecycle / retention policies** to reduce stale, high-risk data that AI can retrieve.

### Phase D: Document Containment & Remediation Decisions

1. Pick one sample SharePoint site or test document identified during your review and document:

   * **Exposure type:** Broad link, over-permissive group/guest access, or unlabeled sensitive content.

   * **Copilot / AI impact:** Why broad access increases accidental surfacing in AI responses.

   * **Remediation action taken:** Tightened sharing link/permission or applied a test sensitivity label / DLP rule in simulation/audit mode.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Security & Compliance PowerShell** (`ExchangeOnlineManagement` -> `Connect-IPPSSession`) snippets to verify Purview audit configuration, inspect DLP policies/rules, and query unified audit records for SharePoint / AI activities.

### 1️⃣ Connect to Security & Compliance PowerShell

```
# Install ExchangeOnlineManagement module if not already installed
# Install-Module ExchangeOnlineManagement -Scope CurrentUser -Force

# Connect to Microsoft Purview Security & Compliance PowerShell
Connect-IPPSSession

Write-Host "Connected to Security & Compliance PowerShell." -ForegroundColor Cyan


```

### 2️⃣ Verify Purview Audit Configuration & DLP Policy Posture

```
# 1. Check Unified Audit Log Configuration
Get-AdminAuditLogConfig |
    Select-Object UnifiedAuditLogIngestionEnabled, AdminAuditLogEnabled, CustomerKeyEnabled |
    Format-List

# 2. List Existing DLP Compliance Policies (e.g., for M365 / Copilot / SharePoint)
Get-DlpCompliancePolicy |
    Select-Object Name, Mode, Enabled, SharePointLocation, OneDriveLocation, ExchangeLocation |
    Format-Table -AutoSize


```

### 3️⃣ Search Unified Audit Log for SharePoint Sharing & Copilot / AI Events

```
# Search recent audit activity (adjust StartDate/EndDate as needed)
$StartDate = (Get-Date).AddDays(-7)
$EndDate   = Get-Date

# Example: Query SharingSet / CompanyLinkCreated or CopilotInteraction events if present in tenant
Search-UnifiedAuditLog -StartDate $StartDate -EndDate $EndDate `
    -RecordType SharePointSharingOperation, CopilotInteraction `
    -ResultSize 25 |
    Select-Object CreationDate, UserIds, RecordType, Operations |
    Format-Table -AutoSize


```

### 4️⃣ Disconnect Session (Cleanup)

```
Disconnect-ExchangeOnline -Confirm:$false
Write-Host "Disconnected from Security & Compliance PowerShell." -ForegroundColor Gray


```

## 💰 Cost-Saving Best Practices

1. **Use Trial / Sandbox M365 & Purview Licenses for Lab Testing:** DSPM assessments, AI posture insights, sensitivity labeling, and DLP capabilities depend on Microsoft 365 / Purview licensing tiers—use a dedicated lab or trial tenant rather than running heavy scans across an entire production estate during study sessions.

2. **Scope Custom Data Risk Assessments Narrowly:** When running custom DSPM data risk assessments in a lab, target a small set of dedicated test SharePoint sites rather than broad multi-site sweeps so scans finish faster and remain easy to audit.

3. **Start DLP & Governance Policies in Audit / Simulation Mode:** Test new DLP or sensitivity label rules in **Test with policy tips / Audit / Simulation** mode first in lab environments to observe impact without disrupting user workflows.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Purview DSPM Overview** showing data security posture objectives (oversharing and AI/Copilot data security). | `![Purview DSPM Overview](./screenshots/01-purview-dspm-overview.png)` | 
| **2** | **Data Risk Assessments (SharePoint Oversharing)** showing default or custom assessment results and overexposure details. | `![SharePoint Oversharing Assessment](./screenshots/02-purview-sharepoint-oversharing.png)` | 
| **3** | **AI / Copilot Posture & Activity Insights** showing AI data security recommendations, audit status, or interaction/activity telemetry. | `![AI Copilot Posture](./screenshots/03-purview-ai-copilot-posture.png)` | 
| **4** | **Remediation / Policy Verification** showing tightened sharing/access or DLP/label/audit configuration in Purview or PowerShell. | `![DSPM Remediation Verification](./screenshots/04-purview-dspm-remediation.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Prevent oversharing with data risk assessments from Data Security Posture Management](https://learn.microsoft.com/en-us/purview/data-security-posture-management-oversharing)

* 📖 [Microsoft Learn: Configure Data Security Posture Management (DSPM) for AI](https://learn.microsoft.com/en-us/purview/developer/configurepurview)

* 📖 [Microsoft Learn: Use Microsoft Security Copilot with Data Security Posture Management](https://learn.microsoft.com/en-us/purview/data-security-posture-management-copilot)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **AI Amplifies Existing SharePoint Oversharing:** Copilots and AI assistants respect existing user permissions—if a file is broadly shared across the organization or overexposed via wide links, AI can surface and summarize it even if users didn't previously browse to it manually.

* **Fix Permissions at the Source & Protect the Content:** Combine site/link access cleanup and ongoing access reviews with **sensitivity labels**, **DLP**, and **retention/lifecycle policies** so data stays protected across sharing and AI workflows.

* **Audit & Posture Telemetry Drive Continuous Governance:** Enabling Purview auditing and regularly reviewing DSPM assessments turns ad-hoc AI readiness checks into repeatable, measurable data security posture management.
