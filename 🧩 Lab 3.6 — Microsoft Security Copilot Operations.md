# 🧠 Lab 3.6 — Microsoft Security Copilot Operations

> **Operating Microsoft Security Copilot with Scoped Workspaces, Least-Privilege RBAC, Plugin Governance, Autonomous/Scheduled Microsoft & Security Store Agents, and SCU Consumption Monitoring**

## 📋 Executive Summary

Security operations teams face alert fatigue, multi-tool context switching, and slow incident triage across identity, endpoint, cloud posture, SIEM, and compliance systems. **Microsoft Security Copilot** brings generative AI assistance and autonomous/scheduled security agents into defensive workflows—while respecting underlying identity permissions and **Security Compute Unit (SCU)** capacity guardrails.

In this capstone **Phase 3 (Senior Information Security Administrator)** hands-on lab, you will configure and govern a **Microsoft Security Copilot workspace** (geography/data residency, SCU capacity, and workspace settings), assign **Security Copilot RBAC roles** (`Owner` and `Contributor`) alongside underlying service permissions, manage **plugins** (Microsoft-built, partner/Security Store, or custom plugins), configure **autonomous and scheduled Microsoft or Security Store agents** (triggers, permissions, action rights, and feedback/memory), and monitor **SCU consumption** (provisioned vs. overage) and agent/prompt outputs.

### 🎯 Learning Objectives

* **Workspace Architecture & Capacity Planning:** Configure a Security Copilot workspace with appropriate geography/data location, provisioned **Security Compute Units (SCUs)**, and overage/data-sharing settings.

* **Workspace & Underlying RBAC Alignment:** Assign **Security Copilot Owner** and **Contributor** roles cleanly (preferring groups over individual users where appropriate) while understanding that Security Copilot enforces underlying service permissions—it never escalates a user's raw data access.

* **Plugin Governance:** Enable and scope workspace plugins (such as Defender XDR, Microsoft Sentinel, Microsoft Entra, or Microsoft Security Store/custom plugins) and restrict plugin management to authorized owners.

* **Autonomous & Scheduled Agents (`Microsoft` & `Security Store`):** Configure an autonomous or scheduled agent (e.g., scheduled briefing, phishing/alert triage, or posture/policy agent), define its triggers and action permissions, inspect outputs/activity, and monitor **SCU consumption**.

## 🗺️ Microsoft Security Copilot Operations & Agent Execution Architecture

```mermaid
flowchart TB
    subgraph Governance["🏛️ Workspace & Access Governance"]
        direction TB
        WS["🏢 Security Copilot Workspace<br/>• Data Location & Settings<br/>• Provisioned SCUs + Overage Cap"]
        RBAC["🪪 RBAC & Role Alignment<br/>• Security Copilot Owner / Contributor<br/>• Enforces Underlying Entra / XDR / Sentinel / Purview Roles"]
    end

    subgraph Extensions["🔌 Plugins & Agentic Layer"]
        direction TB
        PLG["🧩 Plugins<br/>(Microsoft, Security Store & Custom APIs)"]
        AGT["🤖 Autonomous / Scheduled Agents<br/>(Microsoft Agents & Security Store Agents)<br/>• Schedule / Trigger • Access & Action Rights • Feedback"]
    end

    subgraph OpsTelemetry["📊 Consumption, Outputs & Security Stack"]
        direction TB
        SRC["🛡️ Security Data Sources<br/>(Entra, Defender XDR, Sentinel, Purview, Defender Cloud)"]
        MON["📈 Usage & Consumption Monitor<br/>(Provisioned vs. Overage SCUs per Hour)"]
        OUT["📄 Outputs, Promptbooks & Audit<br/>(Summaries, Actions & Activity Logs)"]
    end

    WS & RBAC --> PLG & AGT
    PLG -->|Grounding & Tool Calls| SRC
    AGT -->|Scheduled / Triggered Runs| SRC
    AGT & PLG -->|Consumes SCUs| MON
    AGT & PLG -->|Produces Results| OUT

    style Governance fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style Extensions fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style OpsTelemetry fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style MON fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style OUT fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000


```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Security Copilot Capacity & Licensing** | Provisioned **Security Compute Units (SCUs)** in Azure (or eligible Microsoft 365 E5 / E7 default capacity where available) and a test/lab tenant with Security Copilot access. | 
| **Required Permissions** | Security Copilot **Owner** (plus Azure subscription permissions to manage SCU capacity if provisioning/scaling SCUs in Azure) and appropriate underlying security roles (`Security Reader` / `Security Administrator` / `Sentinel Reader` as needed for data sources). | 
| **Test Identities** | Two test users or groups (such as `Priya Sharma` and `Rohan Verma` from Lab 1.1) to validate `Owner` vs. `Contributor` capabilities and role-aware data boundaries. | 
| **Cost Awareness (CRITICAL)** | Security Copilot capacity is measured in **SCUs** (provisioned hourly—minimum 1 SCU—plus optional overage SCUs). Unused provisioned SCUs do **not** roll over across clock hours, so scale SCUs down or remove lab capacity when finished testing. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, and `Microsoft.Graph` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Configure Security Copilot Workspace & SCU Capacity

1. Sign in to the [**Microsoft Security Copilot Portal**](https://securitycopilot.microsoft.com) (or access Security Copilot via the **Azure Portal** capacity blade / embedded experiences).

2. **Provision or Select Capacity (SCUs):**

   * If provisioning Azure-billed capacity, create a dedicated resource group (`rg-sc500-lab36-copilot`) in Azure and provision **Security Compute Units (SCUs)**—start small (e.g., `1` provisioned SCU) and set an explicit **overage limit** (or keep overage capped) so test runs cannot incur unexpected spend.

3. **Configure Workspace & Settings:**

   * Open the menu (`≡`) > **Settings** (or **Owner settings**).

   * Review **Workspace** / **Data location** (note that data storage location is set at creation and determines data residency), **Data sharing** / **Microsoft 365 data access** settings, and **Owner settings**.

### Phase B: Configure Security Copilot RBAC Roles

1. In **Security Copilot** > **Settings** > **Role assignments** (or **Access control**):

   * Assign **`Security Copilot Owner`** to your governance/admin principal (or a dedicated admin security group) responsible for workspace settings, SCUs, plugins, and agent configuration.

   * Assign **`Security Copilot Contributor`** to an analyst/engineer test user or group (such as `Rohan Verma`) who should run prompts, use promptbooks/agents, and view outputs without altering workspace-wide admin settings.

2. **Verify Role-Aware Data Enforcement:**

   * Test prompting as a user who holds `Security Copilot Contributor` but has **no** underlying read permission on a specific security service (such as Defender XDR or Microsoft Sentinel)—confirm that Security Copilot does not bypass underlying RBAC to expose unauthorized records.

### Phase C: Manage Plugins (Microsoft, Security Store & Custom)

1. In **Security Copilot** > click **Sources** (in the prompt bar) or open **Settings** > **Plugins**.

2. **Enable & Scope Plugins:**

   * Toggle on relevant Microsoft plugins (such as **Microsoft Entra ID**, **Microsoft Defender for Cloud**, **Microsoft Defender XDR**, or **Microsoft Sentinel** where connected).

   * Browse the **Microsoft Security Store** to inspect partner/third-party plugins and **Security Store agents**, and review custom plugin / OpenAPI governance so only vetted plugins are enabled for appropriate users.

3. **Test Grounded Prompting:**

   * Run a grounded prompt referencing your enabled sources (for example, summarizing recent posture recommendations, identity sign-in/role governance, or incident/activity context) and inspect the cited sources in the response.

### Phase D: Configure Autonomous / Scheduled Agents & Monitor Consumption and Outputs

1. **Explore & Configure a Microsoft or Security Store Agent:**

   * In **Security Copilot**, navigate to **Agents** (or **Build** / **Agents** catalog) and browse **Microsoft agents** (such as scheduled briefing, phishing/alert triage, or posture/identity agents) or **Security Store agents**.

   * Select an available agent (or inspect its configuration):

     * Review **Triggers / Schedule** (manual on-demand vs. scheduled interval, such as daily/weekly).

     * Review **Access permissions & Action rights** (whether it reads telemetry/generates recommendations vs. takes automated actions, and whether human approval is required).

     * Configure the assigned **workspace** and run or schedule the agent.

2. **Inspect Agent Outputs & Provide Feedback:**

   * Open the agent's **Activity / Runs / Outputs** view to examine generated findings, summaries, or recommendations, and test submitting positive/negative feedback where supported to see how feedback/memory refines future runs.

3. **Monitor SCU Consumption:**

   * Open **Settings** > **Usage monitoring** (or check your Azure Security Copilot capacity resource metrics/usage blade).

   * Review **Provisioned usage**, **Overage usage**, hourly consumption trends, and which users/agents/features consumed SCUs during your lab session.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Resources`, `Az.Accounts`) and **Microsoft Graph PowerShell** (`Microsoft.Graph`) snippets to inspect Azure Security Copilot capacity resources, query consumption metrics, audit directory group/role assignments for SOC users, and clean up lab resources.

### 1️⃣ Connect & Initialize Variables

```
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Microsoft.Graph -Scope CurrentUser -Force

Connect-AzAccount
Connect-MgGraph -Scopes @("User.Read.All", "Group.Read.All", "Directory.Read.All") -NoWelcome

$RgName   = "rg-sc500-lab36-copilot"
$Location = "centralindia"
$SubId    = (Get-AzContext).Subscription.Id

Write-Host "Lab 3.6 Subscription: $SubId | RG: $RgName" -ForegroundColor Cyan


```

### 2️⃣ Discover Security Copilot Capacity Resources & Monitor Usage Metrics

```
# List any Security Copilot capacity resources in the subscription
$CopilotCapacities = Get-AzResource -ResourceType "Microsoft.SecurityCopilot/capacities" -ErrorAction SilentlyContinue

if ($CopilotCapacities) {
    Write-Host "=== Security Copilot Capacity Resources ===" -ForegroundColor Cyan
    $CopilotCapacities | Select-Object Name, ResourceGroupName, Location, ResourceId | Format-Table -AutoSize

    foreach ($Cap in $CopilotCapacities) {
        Write-Host "`n--- Metric Definitions for $($Cap.Name) ---" -ForegroundColor Yellow
        Get-AzMetricDefinition -ResourceId $Cap.ResourceId -ErrorAction SilentlyContinue |
            Select-Object @{N="MetricName";E={$_.Name.Value}}, PrimaryAggregationType, Unit |
            Format-Table -AutoSize
    }
}
else {
    Write-Host "No Microsoft.SecurityCopilot/capacities ARM resources found in current subscription (check M365 default capacity or portal)." -ForegroundColor Yellow
}


```

### 3️⃣ Audit SOC Analyst / Admin Identities & Group Memberships via Microsoft Graph

```
# Audit users and security groups used for Security Copilot RBAC governance
Write-Host "=== Entra ID Users (Sample) ===" -ForegroundColor Cyan
Get-MgUser -Top 20 -Property DisplayName, UserPrincipalName, AccountEnabled, Department |
    Select-Object DisplayName, UserPrincipalName, AccountEnabled, Department |
    Format-Table -AutoSize

Write-Host "`n=== Entra ID Security Groups ===" -ForegroundColor Cyan
Get-MgGroup -Filter "securityEnabled eq true" -Property Id, DisplayName, IsAssignableToRole |
    Select-Object DisplayName, Id, IsAssignableToRole |
    Format-Table -AutoSize


```

### 4️⃣ Cleanup Script (Post-Lab Teardown)

```
# Remove dedicated Lab 3.6 Azure Resource Group if created
if (Get-AzResourceGroup -Name $RgName -ErrorAction SilentlyContinue) {
    Remove-AzResourceGroup -Name $RgName -Force
    Write-Host "Removed Azure Resource Group: $RgName" -ForegroundColor Gray
}

# Disconnect Microsoft Graph session
Disconnect-MgGraph -ErrorAction SilentlyContinue | Out-Null
Write-Host "Lab 3.6 session cleanup complete." -ForegroundColor Gray


```

## 💰 Cost-Saving Best Practices

1. **Right-Size Provisioned SCUs & Cap Overages:** Start labs with minimal provisioned SCUs (`1` SCU) and set an explicit overage cap so experimental prompts, promptbooks, or scheduled agents do not consume excessive overage SCUs.

2. **Remember Hourly Clock Refresh & Non-Rollover:** Provisioned SCU capacity refreshes each full billing hour and **unused SCUs do not roll over** to the next hour. Scale down or remove lab SCU capacity when you finish your testing window rather than leaving idle capacity allocated across days.

3. **Avoid Running Frequent Scheduled Agents in Lab Workspaces:** If you enable a scheduled Microsoft or Security Store agent for testing, pause or disable its schedule after capturing your output screenshots so background runs do not keep consuming SCUs.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Workspace & Capacity / Settings** showing workspace configuration, SCU capacity, and RBAC role assignments (`Owner` / `Contributor`). | `![Copilot Workspace and RBAC](./screenshots/01-security-copilot-workspace-rbac.png)` | 
| **2** | **Enabled Plugins & Grounded Prompt** showing active plugins (e.g., Defender / Entra / Sentinel / Store) and a prompt response with source citations. | `![Copilot Plugins and Prompt](./screenshots/02-security-copilot-plugins-prompt.png)` | 
| **3** | **Autonomous / Scheduled Agent & Outputs** showing a Microsoft or Security Store agent configuration, run trigger/schedule, and generated output. | `![Copilot Agent Outputs](./screenshots/03-security-copilot-agent-outputs.png)` | 
| **4** | **SCU Usage Monitoring** showing capacity consumption (provisioned vs. overage / usage trends) in the monitoring view. | `![Copilot SCU Usage](./screenshots/04-security-copilot-scu-consumption.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is Microsoft Security Copilot?](https://learn.microsoft.com/en-us/copilot/security/microsoft-security-copilot)

* 📖 [Microsoft Learn: Security Compute Units (SCUs) and capacity](https://learn.microsoft.com/en-us/copilot/security/security-compute-units-capacity)

* 📖 [Microsoft Learn: Manage roles and permissions in Microsoft Security Copilot](https://learn.microsoft.com/en-us/copilot/security/security-copilot-roles)

* 📖 [Microsoft Learn: Plugins in Microsoft Security Copilot](https://learn.microsoft.com/en-us/copilot/security/plugins-security-copilot)

* 📖 [Microsoft Learn: Application card for Microsoft Security Copilot agents](https://learn.microsoft.com/en-us/copilot/security/security-copilot-application-card-agents)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Security Copilot Respects Underlying RBAC:** Assigning `Security Copilot Contributor` grants workspace participation, not a skeleton key into every security tool—users still need appropriate underlying permissions on data sources (Entra, Defender XDR, Sentinel, Purview) to retrieve underlying records.

* **Workspaces Provide Segmentation & SCU Isolation:** SCUs are tied to workspaces and do not pool across separate workspaces; plan workspace count, data location, and SCU sizing around compliance, geography, and workload boundaries.

* **Govern Agents by Triggers, Permissions & Action Rights:** Autonomous and scheduled Microsoft or Security Store agents should follow least privilege, clear schedules/triggers, human oversight where appropriate, and active SCU consumption monitoring.
