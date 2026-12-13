# 🛰️ Lab 2.6 — Microsoft Sentinel Ingestion & Automation

> **Building Cloud-Native SIEM Telemetry with Data Collection Rules (DCRs), KQL Threat Hunting & Analytics, and Automated Incident Triage via Automation Rules and Logic Apps**

## 📋 Executive Summary

Modern security operations teams drown in high-volume, low-context telemetry across cloud control planes, operating systems, network appliances, and identity providers. A cloud-native SIEM and SOAR platform must ingest structured logs reliably, correlate multi-source signals using expressive queries, and automate repetitive first-response actions without manual bottlenecks.

In this capstone **Phase 2 (Engineer)** hands-on lab, you will provision a **Log Analytics workspace** and onboard **Microsoft Sentinel**. You will configure **Data Collection Rules (DCRs)** and **Data Collection Endpoints (DCEs)** to ingest Azure activity/resource logs alongside **Windows / Syslog / CEF** telemetry, write **Kusto Query Language (KQL)** hunting and analytics queries to detect suspicious activity, create an **Analytics Rule** that generates incidents, and automate incident triage and enrichment using **Microsoft Sentinel Automation Rules** and an **Azure Logic App playbook**.

### 🎯 Learning Objectives

* **Sentinel & Log Analytics Foundation:** Provision a Log Analytics workspace (`law-sc500-lab26`) and enable **Microsoft Sentinel** with controlled retention settings.

* **DCR-Driven Log Ingestion:** Configure **Data Collection Rules (DCRs)** for Azure activity/diagnostic logs and **Windows Security Events / Syslog / CEF** data sources via Azure Monitor Agent (AMA).

* **KQL Threat Hunting & Analytics:** Author and run **KQL** queries to hunt anomalies (`SigninLogs`, `AzureActivity`, `SecurityEvent`, `Syslog`, `CommonSecurityLog`) and power a scheduled **Analytics Rule**.

* **Automated Incident Triage (Automation Rules + Logic Apps):** Build an **Automation Rule** to assign severity, owner, and tags to incoming incidents, and invoke an **Azure Logic App** playbook to enrich or notify on high-severity incidents.

## 🗺️ Microsoft Sentinel Ingestion, KQL Detection & SOAR Architecture

```mermaid
flowchart LR
    subgraph Sources["📡 Telemetry & Log Sources"]
        direction TB
        AZ["☁️ Azure Subscription & Entra ID<br/>(Activity Logs / Sign-in Logs)"]
        WIN["🖥️ Windows / Linux / Appliance<br/>(Security Events / Syslog / CEF)"]
    end

    subgraph AMA["⚙️ Azure Monitor & DCR Pipeline"]
        direction TB
        DCE["🌐 Data Collection Endpoint (DCE)"]
        DCR["📜 Data Collection Rule (DCR)<br/>(Streams, Filters & Transformations)"]
    end

    subgraph Sentinel["🛡️ Microsoft Sentinel (law-sc500-lab26)"]
        direction TB
        LAW["🗄️ Log Analytics Tables<br/>(AzureActivity, SecurityEvent, Syslog, CommonSecurityLog)"]
        KQL["🔍 KQL Hunting & Analytics Rule<br/>(Scheduled Detection -> Incident)"]
        AR["⚡ Automation Rule<br/>(Severity, Tagging, Assignment)"]
        LA["🔌 Azure Logic App Playbook<br/>(Enrichment, Ticket / Chat / Email Action)"]
    end

    AZ --> DCR --> LAW
    WIN --> DCE --> DCR --> LAW
    LAW --> KQL -->|Triggers Incident| AR --> LA

    style Sources fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style AMA fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style Sentinel fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style KQL fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style LA fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). | 
| **Required Permissions** | `Microsoft Sentinel Contributor` (or `Contributor` on the workspace/RG + `Log Analytics Contributor`) and `Logic App Contributor` for playbook automation. | 
| **Licensing & Free Tier Note** | Microsoft Sentinel offers a **free data ingestion allowance** (typically up to 10 GB/day for eligible first-time workspaces/subscriptions for a limited period, plus Microsoft E5/security benefits where applicable). Monitor ingestion volume carefully. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.OperationalInsights`, `Az.SecurityInsights`, `Az.Monitor`, and `Az.LogicApp` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Log Analytics Workspace & Enable Microsoft Sentinel

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. **Create Resource Group:** `rg-sc500-lab26-sentinel` in `Central India` (or your nearest region).

3. **Create a Log Analytics Workspace:**

   * Search for **Log Analytics workspaces** > **Create**.

   * **Resource group:** `rg-sc500-lab26-sentinel` | **Name:** `law-sc500-lab26` | **Region:** `Central India`.

   * **Pricing tier:** `Pay-as-you-go (Per GB 2018)` | **Retention:** `30` days (minimum/low lab retention) > **Review + create** > **Create**.

4. **Onboard Microsoft Sentinel:**

   * Search for **Microsoft Sentinel** > **Create** > select `law-sc500-lab26` > **Add**.

### Phase B: Connect Azure Logs & Configure Data Collection Rules (DCRs)

1. **Connect Azure Activity Logs:**

   * Open **Microsoft Sentinel** > `law-sc500-lab26` > **Configuration** > **Data connectors**.

   * Search for **Azure Activity** > open connector page > **Open connector page** > select your subscription(s) and click **Connect** (or **Launch Azure Policy assignment wizard**).

2. **Configure Data Collection Rules (DCRs) for Windows / Syslog / CEF:**

   * Search for **Monitor** > **Data collection rules** > **Create**.

   * **Rule name:** `dcr-sc500-windows-syslog-cef` | **Resource group:** `rg-sc500-lab26-sentinel` | **Region:** `Central India`.

   * **Platform type:** `Linux` or `Windows` (or `Custom` for Syslog/CEF collectors).

   * **Resources:** Select target Azure Arc-enabled servers or Azure VMs running the **Azure Monitor Agent (AMA)** (or deploy an AMA extension on a test VM).

   * **Collect and deliver:** Add data sources:

     * For **Windows**: **Windows Security Events** (`All events` or `Common` / `Minimal`).

     * For **Linux / Appliances**: **Linux Syslog** (facilities such as `auth`, `authpriv`, `syslog`, `daemon` at `Warning`/`Error` or higher) and/or **Common Event Format (CEF)** for firewall/security appliances.

   * **Destination:** Select **Azure Monitor Logs** > destination `law-sc500-lab26` > **Review + create** > **Create**.

### Phase C: Build KQL Hunting Queries & Create a Scheduled Analytics Rule

1. **Run a KQL Hunting Query:**

   * In **Microsoft Sentinel** (`law-sc500-lab26`), go to **General** > **Logs**.

   * Run a hunting query over `AzureActivity` (and adapt similarly for `SecurityEvent`, `Syslog`, or `CommonSecurityLog` once AMA/CEF logs flow):

     ```kql
     AzureActivity
     | where TimeGenerated > ago(24h)
     | where ActivityStatusValue == "Success" or ActivityStatusValue == "Failure"
     | where OperationNameValue contains "ROLEASSIGNMENTS" or OperationNameValue contains "POLICYASSIGNMENTS" or OperationNameValue contains "FIREWALL"
     | summarize EventCount = count(), DistinctCallers = make_set(Caller, 10) by OperationNameValue, bin(TimeGenerated, 1h)
     | order by TimeGenerated desc
     ```

   * Click **Save** > **Save as hunting query** so your team can reuse it during investigations.

2. **Create a Scheduled Analytics Rule:**

   * In **Microsoft Sentinel**, go to **Configuration** > **Analytics** > **Create** > **Scheduled query rule**.

   * **Rule logic:** Paste a detection query (for example, monitoring administrative or policy/role changes in `AzureActivity` or failed authentication spikes in `SecurityEvent` / `Syslog`):

     ```kql
     AzureActivity
     | where TimeGenerated > ago(15m)
     | where OperationNameValue has_any ("MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE", "MICROSOFT.AUTHORIZATION/POLICYASSIGNMENTS/WRITE")
     | summarize Count = count(), Resources = make_set(_ResourceId, 10) by Caller, CallerIpAddress, OperationNameValue, bin(TimeGenerated, 5m)
     | where Count >= 1
     ```

   * **Alert enhancement:** Map **Entities** (`Account` $\rightarrow$ `Caller`, `IP` $\rightarrow$ `CallerIpAddress`) so Sentinel creates rich incident entities.

   * **Query scheduling:** Run every `5` minutes, look back at data from the last `15` minutes, trigger alert when number of alerts `is greater than` `0`.

   * **Incident settings:** Ensure **Create incidents from alerts triggered by this analytics rule** is **Enabled** > **Review and create** > **Create**.

### Phase D: Automate Incident Triage with Automation Rules & Logic Apps

1. **Create an Azure Logic App Playbook:**

   * Search for **Logic apps** > **Create** > **Consumption** plan in `rg-sc500-lab26-sentinel` / `Central India`, named `la-sc500-sentinel-triage`.

   * Open the Logic App Designer > select the **Microsoft Sentinel incident** trigger (**When a Microsoft Sentinel incident is created**).

   * Add an action (for example, **Send an email (V2)**, post to **Teams/Slack**, or update an incident comment/tag via the **Microsoft Sentinel** connector) referencing dynamic incident fields (`Title`, `Severity`, `IncidentArmId`).

   * Save the Logic App and grant it permissions on the Sentinel workspace/resource group if your workflow updates Sentinel entities.

2. **Create a Sentinel Automation Rule:**

   * In **Microsoft Sentinel**, go to **Configuration** > **Automation** > **Create** > **Automation rule**.

   * **Name:** `ar-sc500-auto-triage-high-priv`

   * **Trigger:** `When incident is created`

   * **Conditions:** Filter where **Incident provider** is `Scheduled alert` (or **Title** contains `ROLEASSIGNMENTS` / `POLICYASSIGNMENTS`).

   * **Actions:**

     1. **Change severity** $\rightarrow$ `High` (or `Medium`)

     2. **Change status** $\rightarrow$ `Active`

     3. **Add tag** $\rightarrow$ `SC500-Lab26-AutoTriaged`

     4. **Run playbook** $\rightarrow$ Select `la-sc500-sentinel-triage`

   * **Rule order:** Set priority `1` > click **Apply**.

3. **Verify End-to-End Flow:**

   * Perform a benign test change (such as creating/updating a tag or role assignment in a lab resource group) or run your query logic, then open **Microsoft Sentinel** > **General** > **Incidents** to confirm the incident was created, tagged with `SC500-Lab26-AutoTriaged`, and triggered `la-sc500-sentinel-triage`.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.OperationalInsights`, `Az.SecurityInsights`, `Az.Monitor`, `Az.Resources`) scripts to deploy the Log Analytics workspace, enable Microsoft Sentinel, create a Data Collection Rule (DCR), create a scheduled Analytics Rule and Automation Rule, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.OperationalInsights, Az.SecurityInsights, Az.Monitor -Scope CurrentUser -Force

Connect-AzAccount

$RgName        = "rg-sc500-lab26-sentinel"
$Location      = "centralindia"
$WorkspaceName = "law-sc500-lab26"
$DcrName       = "dcr-sc500-syslog-cef"
$RuleName      = "SC500-Lab26-Privileged-Activity-Detection"
$AutoRuleName  = "ar-sc500-auto-triage-high-priv"

Write-Host "Lab 2.6 Targets -> RG: $RgName | Workspace: $WorkspaceName | DCR: $DcrName" -ForegroundColor Cyan

```

### 2️⃣ Deploy Log Analytics Workspace & Onboard Microsoft Sentinel

```
# Create Resource Group
New-AzResourceGroup -Name $RgName -Location $Location | Out-Null

# Create Log Analytics Workspace (30-day retention)
$Workspace = New-AzOperationalInsightsWorkspace -ResourceGroupName $RgName `
    -Name $WorkspaceName -Location $Location -RetentionInDays 30

# Enable Microsoft Sentinel on the Workspace
New-AzSentinelOnboardingState -ResourceGroupName $RgName `
    -WorkspaceName $WorkspaceName -Name "default" | Out-Null

Write-Host "Log Analytics Workspace ($WorkspaceName) onboarded to Microsoft Sentinel." -ForegroundColor Green

```

### 3️⃣ Create a Data Collection Rule (DCR) for Syslog & CEF Streams

```
$DcrBody = @{
    location   = $Location
    properties = @{
        dataSources = @{
            syslog = @(
                @{
                    name           = "sysLogsDataSource"
                    streams        = @("Microsoft-Syslog")
                    facilityNames  = @("auth", "authpriv", "syslog", "daemon")
                    logLevels      = @("Warning", "Error", "Critical", "Alert", "Emergency")
                }
            )
        }
        destinations = @{
            logAnalytics = @(
                @{
                    workspaceResourceId = $Workspace.ResourceId
                    name                = "centralLawDestination"
                }
            )
        }
        dataFlows = @(
            @{
                streams      = @("Microsoft-Syslog")
                destinations = @("centralLawDestination")
            }
        )
    }
} | ConvertTo-Json -Depth 10

$DcrUri = "https://management.azure.com/subscriptions/$((Get-AzContext).Subscription.Id)/resourceGroups/$RgName/providers/Microsoft.Insights/dataCollectionRules/${DcrName}?api-version=2022-06-01"
Invoke-AzRestMethod -Method Put -Uri $DcrUri -Payload $DcrBody | Out-Null

Write-Host "Created Data Collection Rule: $DcrName" -ForegroundColor Cyan

```

### 4️⃣ Create Scheduled Analytics Rule & Sentinel Automation Rule

```
# 1. Create Scheduled Analytics Rule
$KqlQuery = @'
AzureActivity
| where TimeGenerated > ago(15m)
| where OperationNameValue has_any ("MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE", "MICROSOFT.AUTHORIZATION/POLICYASSIGNMENTS/WRITE")
| summarize Count = count(), Resources = make_set(_ResourceId, 10) by Caller, CallerIpAddress, OperationNameValue, bin(TimeGenerated, 5m)
| where Count >= 1
'@

$AlertRuleId = [guid]::NewGuid().ToString()
New-AzSentinelAlertRule -ResourceGroupName $RgName `
    -WorkspaceName $WorkspaceName `
    -RuleId $AlertRuleId `
    -Scheduled `
    -DisplayName $RuleName `
    -Description "Detects role or policy assignment write operations in AzureActivity" `
    -Severity "Medium" `
    -Enabled `
    -Query $KqlQuery `
    -QueryFrequency (New-TimeSpan -Minutes 5) `
    -QueryPeriod (New-TimeSpan -Minutes 15) `
    -TriggerOperator "GreaterThan" `
    -TriggerThreshold 0 `
    -SuppressionDuration (New-TimeSpan -Minutes 15) `
    -SuppressionEnabled:$false | Out-Null

# 2. Create Automation Rule to Tag and Escalate Matching Incidents
$AutoRuleId = [guid]::NewGuid().ToString()
$AutoRuleUri = "https://management.azure.com/subscriptions/$((Get-AzContext).Subscription.Id)/resourceGroups/$RgName/providers/Microsoft.OperationalInsights/workspaces/$WorkspaceName/providers/Microsoft.SecurityInsights/automationRules/${AutoRuleId}?api-version=2023-02-01"

$AutoRulePayload = @{
    properties = @{
        displayName = $AutoRuleName
        order       = 1
        triggeringLogic = @{
            triggersOn = "Incidents"
            triggersWhen = "Created"
            conditions = @(
                @{
                    conditionType = "Property"
                    conditionProperties = @{
                        propertyName = "IncidentTitle"
                        operator     = "Contains"
                        propertyValues = @("Privileged-Activity")
                    }
                }
            )
        }
        actions = @(
            @{
                order = 1
                actionType = "ModifyProperties"
                actionConfiguration = @{
                    severity = "High"
                    status   = "Active"
                    labels   = @(
                        @{ labelName = "SC500-Lab26-AutoTriaged" }
                    )
                }
            }
        )
    }
} | ConvertTo-Json -Depth 10

Invoke-AzRestMethod -Method Put -Uri $AutoRuleUri -Payload $AutoRulePayload | Out-Null
Write-Host "Created Analytics Rule ($RuleName) and Automation Rule ($AutoRuleName)." -ForegroundColor Green

```

### 5️⃣ Cleanup Script (Post-Lab Teardown)

```
# Delete Resource Group and all Lab 2.6 Sentinel, Workspace, DCR & Logic App resources
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 2.6 Resource Group deleted cleanly." -ForegroundColor Gray

```

## 💰 Cost-Saving Best Practices

1. **Keep Data Retention Minimal (`30` Days) & Avoid Chatty Log Streams:** Log Analytics ingestion and retention scale with data volume (GB). During labs, avoid ingesting high-volume verbose debug logs or leaving noisy VMs/agents streaming continuously overnight.

2. **Use Consumption Logic Apps for Playbooks:** Consumption-tier Logic Apps bill per action execution (fractions of a cent for lab testing) with zero idle base fee—ideal for lab playbooks.

3. **Delete the Resource Group Immediately After Capturing Evidence:** Removing `rg-sc500-lab26-sentinel` cleans up the workspace, DCRs, analytics rules, and any test playbooks in one step.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Microsoft Sentinel Workspace & Data Connectors** showing `law-sc500-lab26` active and Azure Activity / DCR ingestion configured. | `![Sentinel Workspace DCR](./screenshots/01-sentinel-workspace-dcr.png)` | 
| **2** | **KQL Logs & Hunting Query** showing query results and a saved hunting query in `law-sc500-lab26`. | `![Sentinel KQL Query](./screenshots/02-sentinel-kql-hunting-query.png)` | 
| **3** | **Scheduled Analytics Rule** showing `SC500-Lab26-Privileged-Activity-Detection` enabled and generating incidents. | `![Sentinel Analytics Rule](./screenshots/03-sentinel-analytics-rule.png)` | 
| **4** | **Automation Rule & Logic App Playbook** showing `ar-sc500-auto-triage-high-priv` applying tags/severity and invoking `la-sc500-sentinel-triage`. | `![Sentinel Automation Playbook](./screenshots/04-sentinel-automation-logic-app.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is Microsoft Sentinel?](https://learn.microsoft.com/en-us/azure/sentinel/overview)

* 📖 [Microsoft Learn: Data collection rules (DCRs) in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/data-collection-rule-overview)

* 📖 [Microsoft Learn: Kusto Query Language (KQL) overview](https://learn.microsoft.com/en-us/kusto/query/)

* 📖 [Microsoft Learn: Automate threat response with playbooks in Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/automate-responses-with-playbooks)

* 📖 [Microsoft Learn: Create and use automation rules in Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/create-automation-rules)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **DCRs Centralize & Transform Ingestion:** **Data Collection Rules** decouple log collection from destinations, allowing you to filter noisy events, select specific Windows/Syslog/CEF streams, and transform data before it lands in Log Analytics—reducing ingestion cost and noise.

* **Entity Mapping Powers Incident Correlation:** Mapping fields (`Account`, `IP`, `Host`) inside a scheduled **Analytics Rule** turns raw KQL rows into structured Sentinel entities that analysts and playbooks can pivot across seamlessly.

* **Automation Rules First, Playbooks Second:** Use **Automation Rules** for fast, native incident metadata updates (severity, status, owner, tags) and conditional routing, and invoke **Logic App playbooks** for external API enrichment, ticketing, notifications, or containment actions.
