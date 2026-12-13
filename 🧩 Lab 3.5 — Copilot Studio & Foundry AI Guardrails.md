# 🛡️ Lab 3.5 — Copilot Studio & Foundry AI Guardrails

> **Securing AI Agents and Model Endpoints with Copilot Studio Real-Time Protection, Azure API Management AI Gateway Controls, Defender for AI Services, and Tuned Guardrails**

## 📋 Executive Summary

AI agents and generative models introduce attack surfaces that traditional perimeter or identity-only controls cannot stop on their own—including prompt injection, jailbreak evasion, secret or PII leakage through tool invocations, unauthorized external actions, and runaway token/quota consumption. Effective AI security pairs **runtime agent protection** with **centralized gateway traffic governance**, **model/content guardrails**, and **AI threat detection**.

In this hands-on lab, you will configure **real-time protection and guardrails for Microsoft Copilot Studio agents**, deploy **AI Gateway controls in Azure API Management (APIM)** for **Microsoft Foundry** model/project traffic (authentication, token/rate limiting, and policy enforcement), enable **Defender for AI Services** in Microsoft Defender for Cloud (including prompt evidence/threat detection settings), and tune agent guardrails so risky actions are blocked or contained while legitimate workflows continue cleanly.

### 🎯 Learning Objectives

* **Copilot Studio Real-Time Protection & Guardrails:** Enable agent inventory/threat protection and configure real-time blocking rules and guardrails for **Copilot Studio** agents (such as guarding against evasion, secret/data leakage, or unsafe tool/domain actions).

* **Azure API Management AI Gateway for Foundry:** Deploy or configure **Azure API Management** as an **AI Gateway** in front of **Microsoft Foundry** endpoints/projects, applying caller authentication, token/rate limits (`429` validation), and gateway telemetry.

* **Microsoft Defender for AI Services:** Enable **Defender for AI Services** on your Azure subscription, configure prompt evidence / AI security settings appropriately, and inspect AI security alerts and recommendations.

* **Guardrail Tuning & Boundary Testing:** Tune guardrail thresholds/policies and validate both allowed requests and blocked/throttled (`429` / blocked action) behaviors.

## 🗺️ Copilot Studio, APIM AI Gateway & Defender AI Guardrails Architecture

```mermaid
flowchart TB
    subgraph Users["Users & Invokers"]
        U1["Copilot Studio Agent User - M365, Web or Channel"]
        U2["API or App Consumer - Calling Foundry via APIM"]
    end

    subgraph RuntimeGuard["Agent and Gateway Guardrail Layer"]
        direction TB
        CS["Microsoft Copilot Studio Agent - Real-Time Protection, Blocking Rules and Guardrails"]
        APIM["Azure API Management AI Gateway - Caller Auth, Policy Enforcement and Rate Limits"]
    end

    subgraph AIModels["Microsoft Foundry and Model Layer"]
        FND["Microsoft Foundry Models and Projects - Content Safety, Prompt Shields and Guardrails"]
    end

    subgraph ThreatOps["Threat Detection and Governance"]
        DEF_AI["Defender for AI Services - AI Threat Alerts and Prompt Evidence"]
        LOGS["Gateway and Security Telemetry - Metrics, GatewayLogs and Alerts"]
    end

    U1 --> CS
    CS --> APIM
    U2 --> APIM
    APIM -->|Enforces Limits and Policies| FND
    CS -->|Emits Telemetry and Threat Signals| DEF_AI
    APIM -->|Emits Telemetry and Threat Signals| DEF_AI
    FND -->|Emits Telemetry and Threat Signals| DEF_AI
    APIM --> LOGS
    DEF_AI --> LOGS

    style Users fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000000
    style RuntimeGuard fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000000
    style AIModels fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000000
    style ThreatOps fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000000
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| ----- | ----- |
| **Azure & M365 Environments** | An active Azure subscription (Pay-As-You-Go or Visual Studio subscription) with access to **Microsoft Foundry** and **Azure API Management**, plus a **Microsoft Copilot Studio** / Power Platform test environment where permitted. |
| **Required Permissions** | `Owner` or (`Contributor` + `API Management Service Contributor` + `Security Admin`) on the target Azure resource group/subscription, and Power Platform / Copilot Studio / Defender admin permissions for agent protection settings. |
| **Cost Awareness (CRITICAL)** | **Azure API Management** instances and **Microsoft Foundry** token usage incur charges while provisioned/used (note that **Defender for AI Services** includes a 30-day free trial up to a 75-billion-token cap before token scanning charges apply). Delete the lab resource group immediately after testing. |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Security`, and `Az.ApiManagement` modules installed, or **Azure Cloud Shell**. |

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Configure Real-Time Protection & Guardrails for Copilot Studio Agents

1. **Enable Copilot Studio AI Agent Visibility & Protection:**

   * Sign in to the [**Microsoft Defender Portal**](https://security.microsoft.com) (with appropriate permissions) and check **Settings** > **Cloud apps** (or **Security for AI / AI agents** sections) to ensure **Copilot Studio AI agents** visibility/connectors are enabled so agent security alerts surface centrally.

   * Open the [**Power Platform Admin Center**](https://admin.powerplatform.microsoft.com) > **Security** > **Threat protection** (or **AI agents** security settings) and verify that **Microsoft Defender – Copilot Studio AI agents** threat protection is enabled.

2. **Configure Real-Time Protection & Blocking Rules:**

   * Review and configure real-time protection / blocking rules for your Copilot Studio agents so risky runtime behaviors—such as **guardrail evasion/jailbreak attempts**, **secret/credential or sensitive data leakage via tools**, or **unapproved external actions/domains**—are actively blocked at runtime rather than merely logged in audit mode.

   * Open your test agent in [**Microsoft Copilot Studio**](https://copilotstudio.microsoft.com) > **Settings** > **Generative AI** / **Content moderation & guardrails**:

     * Set content moderation / guardrail strictness appropriately for your test scenario (e.g., `Medium` or `High` depending on false-positive tolerance).

     * Review knowledge sources and agent tool/action permissions so the agent only invokes approved connectors/actions.

3. **Test Guardrail & Runtime Protection Behavior:**

   * Send a benign query in the Copilot Studio test pane and verify a normal grounded response.

   * Test a simulated prompt/instruction attempt designed to trigger your guardrail or real-time protection rule (using safe synthetic lab prompts—never real secrets or sensitive company data) and verify that the request is blocked or filtered cleanly.

### Phase B: Deploy AI Gateway Controls in Azure API Management for Foundry

1. **Create a Dedicated Lab Resource Group & API Management Instance:**

   * Sign in to the [**Azure Portal**](https://portal.azure.com) and create resource group `rg-sc500-lab35-aiguard` in `Central India` (or your nearest region).

   * Search for **API Management services** > **Create**:

     * **Resource group:** `rg-sc500-lab35-aiguard` | **Name:** `apim-sc500-lab35-<random4digits>` | **Region:** `Central India`.

     * **Pricing tier:** Select **`Basic v2`** (or `Consumption` / `Standard v2` depending on your feature/SLA needs—`Basic v2` is lightweight for lab testing).

     * Enter **Organization name** and **Administrator email** > **Review + create** > **Create**.

2. **Associate / Configure AI Gateway with Microsoft Foundry:**

   * Open your **Microsoft Foundry** resource/hub in the Azure Portal > navigate to **Operate** / **Admin console** > **AI Gateway** (or configure AI APIs directly in **API Management** > **APIs** > **Create** > **Azure OpenAI / AI model API**).

   * Associate your APIM instance (`apim-sc500-lab35-...`) and enable gateway access for your target Foundry project/deployment.

3. **Apply Rate / Token Limits & Caller Policies:**

   * In **API Management**, open your AI API / operation > **Policies** (Inbound processing) and configure rate/token limit policies (such as `rate-limit-by-key` or `llm-token-limit`) so a single consumer cannot exhaust shared model quota.

   * Test the **allowed path** (valid request succeeds) and the **throttled/denied path** (exceeding a low test limit returns `429 Too Many Requests`), and verify metrics/logs in APIM (`GatewayLogs` / request metrics).

### Phase C: Enable Defender for AI Services & Tune Guardrails

1. **Enable Defender for AI Services:**

   * In the Azure Portal, search for **Microsoft Defender for Cloud** > **Management** > **Environment settings** > select your **Azure Subscription**.

   * Toggle **AI services** to **On** > click **Save**.

2. **Configure AI Services Settings (Prompt Evidence & Security Options):**

   * On the subscription's **Defender plans** page, locate **AI services** and click **Settings** (or **Configure**).

   * Review **Enable user prompt evidence** (when enabled, shows prompt/response text in alerts to aid triage; when disabled, threat detection still runs while masking prompt content in alerts) and any available **AI model security** / **Purview data security** integration options > click **Save**.

3. **Tune Guardrails & Review Alerts / Recommendations:**

   * Review **Microsoft Defender for Cloud** > **Recommendations** and **Security alerts** (filtered to `rg-sc500-lab35-aiguard`) to check posture items and any AI threat alerts.

   * Adjust Copilot Studio moderation strictness, APIM token/rate limits, or Foundry content/guardrail settings based on your test results, ensuring a clean balance between blocking risky prompts/abusive traffic and avoiding unnecessary blocks on legitimate queries.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Security`, `Az.ApiManagement`, `Az.Resources`) scripts to enable **Defender for AI Services**, provision an **Azure API Management (`Basic v2`)** AI Gateway resource, verify configuration, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Security, Az.ApiManagement -Scope CurrentUser -Force

Connect-AzAccount

$RgName       = "rg-sc500-lab35-aiguard"
$Location     = "centralindia"
$RandomSuffix = Get-Random -Minimum 1000 -Maximum 9999
$ApimName     = "apim-sc500-lab35-$RandomSuffix"
$OrgName      = "SC500-AI-Security-Lab"
$AdminEmail   = "secops-lab@yourdomain.com" # Replace with your email

Write-Host "Lab 3.5 Targets -> RG: $RgName | APIM Gateway: $ApimName" -ForegroundColor Cyan
```

### 2️⃣ Enable Defender for AI Services on Subscription

```powershell
# Enable Microsoft Defender for AI Services (AI threat protection)
Set-AzSecurityPricing -Name "AIServices" -PricingTier "Standard"

Get-AzSecurityPricing -Name "AIServices" |
    Select-Object Name, PricingTier, FreeTrialRemainingTime | Format-Table -AutoSize
```

### 3️⃣ Deploy Azure API Management (`Basic v2`) Instance for AI Gateway

```powershell
# Create Resource Group
New-AzResourceGroup -Name $RgName -Location $Location -Force | Out-Null

# Deploy API Management (Basic v2) instance for AI Gateway scenarios
Write-Host "Deploying API Management instance ($ApimName)..." -ForegroundColor Yellow
$Apim = New-AzApiManagement -ResourceGroupName $RgName `
    -Location $Location `
    -Name $ApimName `
    -Organization $OrgName `
    -AdminEmail $AdminEmail `
    -Sku "BasicV2" `
    -SkuCount 1

Write-Host "Deployed APIM instance: $($Apim.Name) (Gateway URL: $($Apim.GatewayUrl))" -ForegroundColor Green
```

### 4️⃣ Audit Defender AI Pricing & APIM Gateway Status

```powershell
# Verify Defender AI Services & APIM Gateway properties
Get-AzSecurityPricing -Name "AIServices" | Select-Object Name, PricingTier
Get-AzApiManagement -ResourceGroupName $RgName -Name $ApimName |
    Select-Object Name, Sku, ProvisioningState, GatewayUrl
```

### 5️⃣ Cleanup Script (Post-Lab Teardown — Run Immediately to Stop APIM Billing)

```powershell
# Delete Resource Group immediately to stop hourly API Management charges
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 3.5 Resource Group deleted cleanly." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Delete API Management Immediately After Testing:** API Management instances (`Basic v2`, `Standard v2`, `Premium`) bill per hour while provisioned. Run `Remove-AzResourceGroup` right after capturing screenshots so lab charges stay minimal.

2. **Watch Defender for AI Services Trial & Token Caps:** Defender for AI Services includes a 30-day free trial up to a 75-billion-token scan cap—keep lab test prompts lightweight and avoid leaving automated high-volume test scripts running continuously.

3. **Keep Foundry Model Deployments Small & Delete Unused Resources:** Use small lab model deployments/quotas when testing gateway routing and `429` throttling, and remove test deployments when finished.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| ----- | ----- | ----- |
| **1** | **Copilot Studio Real-Time Protection & Guardrails** showing protection/blocking rules and guardrail configuration. | `![Copilot Studio Guardrails](./screenshots/01-copilot-studio-guardrails.png)` |
| **2** | **APIM AI Gateway & Foundry Association** showing the APIM gateway configured for Foundry project/model traffic and rate/token policies. | `![APIM AI Gateway](./screenshots/02-apim-ai-gateway-foundry.png)` |
| **3** | **Allowed vs. Throttled (`429`) / Blocked Validation** showing both normal allowed requests and blocked/rate-limited responses. | `![Gateway and Guardrail Test](./screenshots/03-guardrail-allowed-blocked-test.png)` |
| **4** | **Defender for AI Services Blade** showing `AI services` enabled and prompt evidence / threat protection settings. | `![Defender for AI Services](./screenshots/04-defender-for-ai-services-enabled.png)` |

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: AI threat protection in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-threat-protection)

* 📖 [Microsoft Learn: Enable threat protection for AI services in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/ai-onboarding)

* 📖 [Microsoft Learn: AI Gateway capabilities in Azure API Management](https://learn.microsoft.com/en-us/azure/api-management/ai-gateway-capabilities)

* 📖 [Microsoft Learn: Configure AI Gateway in your Foundry resources](https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-ai-gateway)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Layered AI Defense Beats Single-Point Controls:** Combining **Copilot Studio real-time protection & guardrails**, **APIM AI Gateway** policy/quota enforcement, **Foundry safety controls**, and **Defender for AI Services** threat detection protects agents and models across entry, execution, and tool/model boundaries.

* **Verify Both Allow and Deny Paths:** A guardrail or token/rate policy is only proven when you test both a normal allowed request and a boundary/throttled/blocked request (such as a `429` limit breach or blocked unsafe action).

* **Separate Gateway Traffic Governance from Model Quotas:** Use **APIM AI Gateway** for centralized consumer authentication, cross-project/consumer rate and token limits, and gateway telemetry, while keeping model deployment capacity and content safety policies well-aligned.
