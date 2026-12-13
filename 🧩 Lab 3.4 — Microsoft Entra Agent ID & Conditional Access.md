# 🕵️ Lab 3.4 — Microsoft Entra Agent ID & Conditional Access

> **Governing Autonomous AI Agent Identities with Microsoft Entra Agent ID, Agent-Targeted Conditional Access, and Blast-Radius Investigation in Microsoft Defender XDR**

## 📋 Executive Summary

As organizations deploy autonomous AI agents across Copilot Studio, Azure AI Foundry, Microsoft 365, and external agent runtimes, treating agents like unowned service principals or relying solely on a human user's session posture creates major governance gaps. An AI agent can be tricked via prompt injection, over-permissioned on downstream APIs/data stores, or invoked from risky contexts—expanding its blast radius rapidly if its identity and access are not governed as first-class objects.

In this hands-on lab, you will explore and govern AI agent identities under **Microsoft Entra Agent ID** (including agent identity blueprints, agent identities, owners/sponsors, and least-privilege permissions), apply **Conditional Access** policies specifically tailored to agent identities and risk signals (starting safely in `Report-only` mode and validating with `What If`), and trace agent identity incidents and **blast radius** across entities, invoking users, and downstream resources in **Microsoft Defender XDR** (and **Microsoft Sentinel**).

### 🎯 Learning Objectives

* **Agent Identity & Blueprint Governance:** Register or inspect AI agent identities and agent identity blueprints in **Microsoft Entra Agent ID**, verify clear **Sponsor** and **Owner** accountability, and enforce least-privilege permissions.

* **Agent-Specific Conditional Access:** Design Conditional Access policies targeting agent identities (using identity filters/attributes, risk signals, and safe exclusions/report-only validation) without breaking non-interactive agent flows with human-only interactive prompts.

* **Blast-Radius Analysis in Defender XDR:** Investigate an incident involving an AI agent identity in **Microsoft Defender XDR** to trace the agent entity, invoking users, touched resources/data, and downstream impact.

* **SIEM / SOAR Correlation:** Understand how Defender XDR incidents with Agent ID entities flow into **Microsoft Sentinel** for automated investigation and response.

## 🗺️ Entra Agent ID, Conditional Access & Defender XDR Blast-Radius Architecture

```mermaid
flowchart TB
    subgraph Agents["🤖 AI Agents & Blueprints"]
        direction TB
        BP["📐 Agent Identity Blueprint<br/>(Shared Template, Credentials & Fleet Policy)"]
        AG1["🪪 Agent Identity: ag-ops-triage-01<br/>• Sponsor (Business Accountability)<br/>• Owner (Technical Admin)<br/>• Least-Privilege Permissions"]
    end

    subgraph PolicyGate["🛡️ Entra ID & Conditional Access Gate"]
        direction TB
        CA_AG["⚖️ Agent-Targeted Conditional Access<br/>• Block High-Risk Agent / Unapproved Context<br/>• Report-Only First -> What If Validation"]
        LOGS["📜 Agent Sign-In & Audit Logs"]
    end

    subgraph BlastRadius["💥 Defender XDR & Sentinel Blast Radius"]
        direction TB
        XDR["🛡️ Microsoft Defender XDR Incident Graph<br/>• Agent ID Entity<br/>• Invoking Users & Devices<br/>• Touched Data / Downstream Impact"]
        SENT["🛰️ Microsoft Sentinel<br/>(Incident Correlation & SOAR Playbooks)"]
    end

    BP -->|Instantiates & Governs| AG1
    AG1 -->|Requests Token / Access| CA_AG
    CA_AG -->|Allowed / Blocked| LOGS
    LOGS & AG1 -->|Telemetry & Alerts| XDR --> SENT

    style Agents fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style PolicyGate fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style BlastRadius fill:#FDE7E9,stroke:#A80000,stroke-width:2px,color:#000
    style CA_AG fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style XDR fill:#F4FBF4,stroke:#107C10,stroke-width:1.5px,color:#000


```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Microsoft Entra Tenant** | A dedicated sandbox/test tenant with Microsoft Entra ID access (Entra ID P1/P2 recommended for Conditional Access and Identity Protection risk features; verify agent/governance licensing availability in your tenant). | 
| **Required Permissions** | `Agent ID Administrator` / `Application Administrator` / `Privileged Role Administrator` / `Global Administrator` in Entra ID, `Conditional Access Administrator` for CA policies, and Security Reader / Security Admin in **Microsoft Defender XDR**. | 
| **Accountability Roles** | At least two test users (such as `Priya Sharma` and `Rohan Verma` from Lab 1.1) so you can distinguish **Sponsor** (business accountability) from **Owner** (technical administration). | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Microsoft.Graph` (`Users`, `Groups`, `Applications`, `Identity.SignIns`) modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Discover & Govern AI Agent Identities in Microsoft Entra Agent ID

1. Sign in to the [**Microsoft Entra Admin Center**](https://entra.microsoft.com).

2. In the left navigation menu, go to **Identity** > **Applications** (or **AI / Agents** / **Agent ID** depending on your tenant navigation layout).

3. **Inventory & Create / Inspect an Agent Identity or Blueprint:**

   * Review existing **Agent identities** and **Agent identity blueprints** in your tenant to see which agents are already registered and which lack clear ownership.

   * If creating or configuring a test agent identity / blueprint in the portal:

     * Assign a distinct **Sponsor** (business owner accountable for why the agent exists and when it should be retired) and **Owner** (technical administrator managing configuration).

     * Review **Permissions / API access** and ensure only least-privilege scopes required for the agent's task are granted (prefer delegated/on-behalf-of or narrowly scoped permissions over broad directory-wide privileges).

     * Check **Custom security attributes** (if configured in your tenant, such as `Environment = Lab` or `DataSensitivity = Internal`) so policies can target specific agent cohorts.

### Phase B: Apply Conditional Access Policies to Agent Access

> ⚠️ **Design Rule for Agents:** Do not assume autonomous agents can complete human-interactive MFA prompts in the same way a signed-in user does. Target agent-specific Conditional Access policies using agent identity selections/filters and risk signals, start in **Report-only** mode, and verify existing broad user policies don't accidentally break intended agent flows.

1. In the Microsoft Entra Admin Center, navigate to **Protection** > **Conditional Access** > **Policies** > **New policy**.

2. **Name:** `CA304-Agents-BlockHighRisk-ReportOnly`

3. **Assignments:**

   * Under **Users** (or identity target selector), select the target agent identity / agent blueprint / filter corresponding to your lab agent (or use **What If** to test policy evaluation against your target identity).

   * Exclude emergency break-glass accounts/groups if using broad identity filters.

   * Under **Target resources**, select **All cloud apps** (or a specific target API/resource).

4. **Conditions:**

   * Configure **Agent risk** / **Sign-in risk** (where available in your tenant's Conditional Access conditions, e.g., **High** risk) so compromised or anomalous agent sessions are blocked.

5. **Access controls:**

   * Under **Grant**, select **Block access** > **Select**.

6. **Enable policy:** Select **Report-only** > **Create**.

7. **Validate with "What If":**

   * Click **What If** in the Conditional Access policy toolbar, select your test agent identity and target cloud app/condition, and verify whether `CA304-Agents-BlockHighRisk-ReportOnly` evaluates as expected.

### Phase C: Analyze Blast Radius in Microsoft Defender XDR

When an agent identity is involved in anomalous activity, suspicious token usage, or a security incident, **Microsoft Defender XDR** helps scope the blast radius before containment.

1. Open the [**Microsoft Defender Portal**](https://security.microsoft.com).

2. Navigate to **Incidents & alerts** > **Incidents** (and review **Hunting** / **Advanced hunting** if running telemetry queries).

3. Select an incident involving an AI agent / application / identity (or inspect an existing incident and examine linked entities).

4. **Trace Blast Radius Across the Incident Graph & Entities:**

   * **Agent Identity Node:** Identify the exact **Agent ID** / service principal involved, its sponsors/owners, and its assigned permissions/roles.

   * **Invoking Users & Devices:** Check which human users invoked the agent (for on-behalf-of / user-triggered flows) and which devices or IP addresses were involved.

   * **Touched Data & Downstream Impact:** Inspect linked mailboxes, SharePoint/OneDrive files, cloud resources, or downstream APIs/actions the agent accessed or modified to determine the full blast radius.

5. **Containment & Correlation Check:**

   * Note how containment actions (such as disabling the agent identity, revoking sessions/credentials, or tightening permissions/Conditional Access) stop further lateral or data impact, and how Defender XDR incidents can forward into **Microsoft Sentinel** for automated playbooks.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Microsoft Graph PowerShell** (`Microsoft.Graph`) snippets to inspect directory principals/role assignments, audit Conditional Access policies (`Report-only` vs. `Enabled`), and clean up lab Conditional Access policies.

### 1️⃣ Connect & Initialize Variables

```
# Install required Microsoft Graph modules if not already installed
# Install-Module Microsoft.Graph.Users, Microsoft.Graph.Applications, Microsoft.Graph.Identity.SignIns -Scope CurrentUser -Force

Connect-MgGraph -Scopes @(
    "Application.Read.All",
    "Directory.Read.All",
    "Policy.Read.All",
    "Policy.ReadWrite.ConditionalAccess"
)

$CaPolicyName = "CA304-Agents-BlockHighRisk-ReportOnly"
Write-Host "Connected to Microsoft Graph for Lab 3.4 governance checks." -ForegroundColor Cyan


```

### 2️⃣ Audit Service Principals, App Role Assignments & Conditional Access Policies

```
# 1. Inspect Service Principals & Role Assignments in the Directory
Write-Host "=== Service Principals Sample (Top 15) ===" -ForegroundColor Cyan
Get-MgServicePrincipal -Top 15 |
    Select-Object DisplayName, Id, AppId, ServicePrincipalType, AccountEnabled |
    Format-Table -AutoSize

# 2. List Existing Conditional Access Policies & Their Enforcement States
Write-Host "`n=== Conditional Access Policies State Audit ===" -ForegroundColor Cyan
Get-MgIdentityConditionalAccessPolicy |
    Select-Object DisplayName, State, Id |
    Format-Table -AutoSize


```

### 3️⃣ Create a Baseline Conditional Access Policy in `Report-only` Mode

```
# Deploy a Conditional Access policy in Report-only mode for safe validation
$PolicyParams = @{
    DisplayName = $CaPolicyName
    State       = "enabledForReportingButNotEnforced"
    Conditions  = @{
        Users = @{
            IncludeUsers = @("None") # Update target users/identities or test via What-If / portal assignment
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

$CreatedPolicy = New-MgIdentityConditionalAccessPolicy -BodyParameter $PolicyParams
Write-Host "Created Conditional Access policy '$($CreatedPolicy.DisplayName)' in Report-only mode (ID: $($CreatedPolicy.Id))." -ForegroundColor Green


```

### 4️⃣ Cleanup Script (Post-Lab Teardown)

```
# Remove the Lab 3.4 Conditional Access Policy if created
$TargetPolicy = Get-MgIdentityConditionalAccessPolicy -Filter "displayName eq '$CaPolicyName'" -ErrorAction SilentlyContinue
if ($TargetPolicy) {
    Remove-MgIdentityConditionalAccessPolicy -ConditionalAccessPolicyId $TargetPolicy.Id
    Write-Host "Removed Conditional Access policy: $CaPolicyName" -ForegroundColor Gray
}
else {
    Write-Host "Policy $CaPolicyName not found or already removed." -ForegroundColor Gray
}


```

## 💰 Cost-Saving Best Practices

1. **Start Conditional Access Policies in `Report-only` Mode:** Testing policies in `Report-only` mode lets you inspect evaluation behavior without accidentally blocking legitimate workflows or requiring rework during lab exercises.

2. **Use Dedicated Lab Identities & Small Test Scope:** Avoid modifying production agent identities, live enterprise apps, or broad tenant-wide policies inside a shared/production directory.

3. **Clean Up Temporary Lab Policies After Testing:** Remove experimental Conditional Access policies (`CA304-...`) once screenshots and notes are captured so your test tenant stays clean for subsequent labs.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Entra Agent ID / Identity Governance** showing an agent identity or blueprint with clear owner/sponsor and least-privilege permissions. | `![Entra Agent ID Governance](./screenshots/01-entra-agent-id-governance.png)` | 
| **2** | **Agent Conditional Access Policy (`Report-only`)** showing the policy configuration and `What If` simulation output. | `![Agent Conditional Access](./screenshots/02-agent-conditional-access-whatif.png)` | 
| **3** | **Defender XDR Incident & Entities** showing an incident view with linked identity/agent, user, or resource entities. | `![Defender XDR Incident Entities](./screenshots/03-defender-xdr-incident-entities.png)` | 
| **4** | **Blast-Radius & Downstream Impact Analysis** showing connected users, data/resources, or remediation actions in Defender XDR. | `![Defender XDR Blast Radius](./screenshots/04-defender-xdr-blast-radius.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Microsoft Entra Agent ID documentation](https://learn.microsoft.com/en-us/entra/agent-id/)

* 📖 [Microsoft Learn: Overview of agent identities in Microsoft Entra](https://learn.microsoft.com/en-us/entra/agent-id/agent-identities)

* 📖 [Microsoft Learn: Best practices for Microsoft Entra Agent ID](https://learn.microsoft.com/en-us/entra/agent-id/best-practices-agent-id)

* 📖 [Microsoft Learn: Microsoft Defender XDR overview](https://learn.microsoft.com/en-us/defender-xdr/microsoft-defender-xdr-overview)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Agents Need Dedicated Identity & Accountability:** Registering agents under **Microsoft Entra Agent ID** (with blueprints for consistent fleet policy plus explicit **Sponsor** and **Owner** roles) closes the visibility and accountability gap left by unowned or over-broad non-human credentials.

* **Agent Access Requires Tailored Conditional Access:** Combine least-privilege permissions with agent-specific Conditional Access policies (using risk signals, identity filters/attributes, and `Report-only` / `What If` validation) rather than assuming human-centric policies cover autonomous agent flows.

* **Blast-Radius Analysis Connects Identity to Data:** In **Microsoft Defender XDR**, tracing an agent identity across invoking users, devices, permissions, and touched resources is essential to contain compromises quickly and prevent silent data or action impact.
