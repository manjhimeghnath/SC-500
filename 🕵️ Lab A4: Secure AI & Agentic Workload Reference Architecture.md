# 🤖 Lab A4: Secure AI & Agentic Workload Reference Architecture
> *Architecting a zero-trust enterprise AI landing zone combining Azure API Management as an AI Gateway, Azure AI Foundry guardrails, Microsoft Entra Agent ID, Microsoft Copilot Studio protections, Microsoft Defender for Cloud / AI, and Microsoft Purview Data Security Posture Management (DSPM) for multi-agent workflows.*

---

## 📋 Executive Summary

Enterprise AI adoption shifts from isolated chat prompts to autonomous or semi-autonomous **multi-agent workflows** that invoke tools, query internal data sources, and execute actions across APIs. Without layered governance, these workloads introduce prompt injection, excessive agent privileges, sensitive data leakage, and unmonitored model spending. In **Lab A4**, you will design and stand up a **Secure AI & Agentic Workload Reference Architecture** across Azure networking, identity, model gateways, runtime guardrails, threat detection, and data security posture management.

You will implement:
* **AI Gateway via Azure API Management (APIM):** Centralized routing, rate/token throttling, authentication/subscription controls, and observability for foundation model and tool endpoints.
* **Model & Agent Guardrails:** Content safety filtering, groundedness/jailbreak protections, and strict tool/action scoping for agentic workflows.
* **Microsoft Entra Agent ID & Identity Boundaries:** Distinct identity governance, least-privilege scopes, and controlled permissions for autonomous/semi-autonomous agents and service principals acting on behalf of users or systems.
* **Microsoft Copilot Studio Protections:** Governance over agent knowledge sources, authentication mode, external actions/connectors, and data loss boundaries for Copilot Studio agents.
* **Defender for AI & Runtime Threat Protection:** Threat detection and posture monitoring for AI workloads, prompt/agent anomalies, and underlying cloud infrastructure.
* **Microsoft Purview DSPM for AI:** Visibility into sensitive prompts/responses, data risk assessment across AI interactions, and sensitivity/retention governance for multi-agent data flows.

---

## ✅ Prerequisites

Before starting the lab, ensure you have the following in place:

1. **Azure Subscription & Permissions:**
   * Active Azure subscription with **Owner** or **User Access Administrator + API Management Service Contributor + Cognitive Services / AI Contributor + Security Admin** permissions in your target resource group.
   * Resource providers registered: `Microsoft.ApiManagement`, `Microsoft.CognitiveServices`, `Microsoft.MachineLearningServices`, `Microsoft.Security`, `Microsoft.Purview`.
2. **Workstation & Tooling:**
   * **Azure PowerShell (`Az` module)** installed (`Az.Accounts`, `Az.Resources`, `Az.ApiManagement`, `Az.CognitiveServices`).
   * **Git** for committing the lab guide, diagrams, and screenshot evidence to your repository.
3. **Entra ID, Copilot Studio & Purview Readiness:**
   * Microsoft Entra ID access to inspect/create agent or application identities and assign least-privilege roles/scopes.
   * Access to **Microsoft Copilot Studio** (where licensed/enabled in your tenant) to review agent governance and connector/knowledge boundaries.
   * Access to **Microsoft Purview** (DSPM for AI / data security posture capabilities) to review AI data governance and sensitivity controls.
4. **Naming & Region Plan:**
   * Dedicated lab prefix (for example, `lba4`), target Azure region supporting your chosen AI models and APIM tier, and a dedicated resource group (`rg-laba4-ailz`).

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence via the **Azure Portal**, **Microsoft Entra admin center**, **Microsoft Copilot Studio**, and **Microsoft Purview** (using the Automation section below to provision core Azure resources).

### Step 1: Create Resource Group & Foundational AI / Content Safety Resources
1. Create a resource group (`rg-laba4-ailz`) in your selected Azure region.
2. Provision an **Azure AI Services / Azure OpenAI** account (`ai-lba4-<suffix>`) and deploy a chat/reasoning model deployment (for testing gateway routing and safety guardrails).
3. Configure **Content Safety / Guardrail settings** (harmful content categories such as hate, self-harm, sexual, violence, and prompt injection / jailbreak shields where available on your deployment).

### Step 2: Deploy Azure API Management (APIM) as an AI Gateway
1. Create an **Azure API Management** instance (`apim-lba4-<suffix>`) in `rg-laba4-ailz` (select a consumption/developer/standard tier appropriate for a short lab and cost control).
2. Configure a backend pointing to your AI model endpoint and create an API / AI Gateway route so callers hit **APIM** rather than calling model endpoints directly.
3. Apply gateway policies for:
   * **Authentication & authorization** (subscription keys / Microsoft Entra ID / Managed Identity).
   * **Rate limiting / token-per-minute controls** to prevent runaway multi-agent loops from exhausting quota or budget.
   * **Request/response logging / diagnostics** for auditability.

### Step 3: Configure Microsoft Entra Agent ID & Least-Privilege Agent Scopes
1. In the **Microsoft Entra admin center**, review how agent identities / service principals / applications are registered and governed in your tenant:
   * Avoid giving agents broad directory or tenant-wide write roles.
   * Scope agent permissions strictly to required APIs, data sources, or downstream tools (preferring narrow delegated/app permissions and short-lived credentials or Managed Identities).
2. Document the trust boundary between:
   * **End user** (initiating intent),
   * **Orchestrator / multi-agent coordinator**, and
   * **Worker / tool agent** (executing narrow downstream actions).

### Step 4: Harden Microsoft Copilot Studio Agent Protections
1. Open **Microsoft Copilot Studio** and select or create a test agent aligned with your lab scenario.
2. Review and harden key governance controls:
   * **Authentication:** Enforce authenticated user context where internal data is accessed rather than unauthenticated broad access.
   * **Knowledge Sources:** Restrict knowledge indexing/retrieval to approved, access-controlled repositories; avoid exposing unrestricted public or unreviewed internal shares.
   * **Actions & Connectors:** Limit custom connectors/tools to approved endpoints routed through governed gateways/APIs, and require human confirmation for high-impact or write actions.

### Step 5: Enable Defender for AI & Purview DSPM for Multi-Agent Workflows
1. In **Microsoft Defender for Cloud**, verify **Defender for AI** / relevant workload security protections are enabled for your subscription/AI resources and review posture recommendations and threat alerts.
2. In **Microsoft Purview**, open **Data Security Posture Management (DSPM) for AI** (and related data governance/compliance policies):
   * Inspect AI interaction visibility, sensitive data exposure risks, and policy alignment across prompts, responses, and grounded data stores.
   * Verify sensitivity labels and retention/data-loss rules apply consistently when multi-agent workflows read from or write to enterprise repositories.

### Step 6: Validate Multi-Agent Guardrails, Routing & Threat Telemetry
1. Send a normal test prompt through **APIM** to your AI deployment and verify expected response and telemetry logging.
2. Test a simulated prompt-injection or policy-restricted request and verify guardrail/safety filtering behavior.
3. Confirm that direct bypass of APIM (if locked down via network/auth rules) is blocked and that agent permissions remain least-privilege.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script provisions the resource group, Azure AI / OpenAI resource, and Azure API Management (APIM) gateway foundation using the `Az` module. Adjust parameters before running.

```powershell
#Requires -Modules Az.Accounts, Az.Resources, Az.CognitiveServices, Az.ApiManagement

[CmdletBinding()]
param (
    [string]$Location = "swedencentral",
    [string]$ResourceGroupName = "rg-laba4-ailz",
    [string]$Prefix = "lba4",
    [Parameter(Mandatory = $true)]
    [string]$PublisherEmail,
    [string]$PublisherName = "Lab A4 AI Architecture"
)

$ErrorActionPreference = "Stop"
$suffix = Get-Random -Minimum 1000 -Maximum 9999
$aiAccountName = "ai-$Prefix-$suffix"
$apimName = "apim-$Prefix-$suffix"

# --- Step 1: Resource Group & Azure AI / OpenAI Account ---
Write-Host "[1/3] Creating Resource Group and AI Services account ($aiAccountName)..." -ForegroundColor Cyan
$rg = New-AzResourceGroup -Name $ResourceGroupName -Location $Location -Force

$aiAccount = New-AzCognitiveServicesAccount `
    -ResourceGroupName $ResourceGroupName `
    -Name $aiAccountName `
    -Location $Location `
    -Type "OpenAI" `
    -SkuName "S0" `
    -CustomSubdomainName $aiAccountName `
    -IdentityType "SystemAssigned"

# --- Step 2: Deploy Azure API Management (AI Gateway) ---
Write-Host "[2/3] Deploying Azure API Management instance ($apimName)..." -ForegroundColor Cyan
$apim = New-AzApiManagement `
    -ResourceGroupName $ResourceGroupName `
    -Name $apimName `
    -Location $Location `
    -Organization $PublisherName `
    -AdminEmail $PublisherEmail `
    -Sku "Consumption"

# --- Step 3: Output Endpoints & Next Configuration Steps ---
Write-Host "[3/3] Lab A4 core resources provisioned." -ForegroundColor Green
Write-Host "  AI Account Endpoint : $($aiAccount.Endpoint)" -ForegroundColor Yellow
Write-Host "  AI Principal ID   : $($aiAccount.Identity.PrincipalId)" -ForegroundColor Yellow
Write-Host "  APIM Gateway URL  : $($apim.GatewayUrl)" -ForegroundColor Yellow
```

---

## 💰 Best Practices for Saving Lab Costs

* **Delete `rg-laba4-ailz` Immediately After Testing:** AI token usage, APIM instances, and security/monitoring features can incur charges while active; tear down the resource group as soon as you capture screenshots.
* **Choose Cost-Conscious SKUs for Lab Testing:** Use consumption/entry tiers where suitable for short APIM tests and avoid leaving dedicated high-throughput clusters or unnecessary extra model deployments running idle.
* **Cap Token & Rate Limits in APIM:** Configure strict rate/quota limits in APIM policies during testing so accidental loops or repeated test scripts do not run up unexpected token consumption.
* **Disable Optional Trial/Preview Features After Capture:** Turn off temporary lab diagnostics or trial toggles once validated, and keep a budget alert (`$5` USD) active on your subscription.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-apim-ai-gateway.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1** | Azure AI / OpenAI resource, model deployment, and guardrail/content safety configuration | `![AI Resource and Guardrails](./screenshots/01-ai-guardrails.png)` |
| **Step 2** | APIM gateway API/backend setup and rate/token/auth policy configuration | `![APIM AI Gateway Policies](./screenshots/02-apim-ai-gateway.png)` |
| **Step 3** | Entra Agent ID / service principal identity and least-privilege role/scope assignment | `![Entra Agent Identity](./screenshots/03-entra-agent-id.png)` |
| **Step 4** | Copilot Studio agent authentication, knowledge source restrictions, and action/connector controls | `![Copilot Studio Protections](./screenshots/04-copilot-studio-controls.png)` |
| **Step 5–6** | Defender for AI posture/alerts and Purview DSPM for AI data risk / sensitivity visibility | `![Defender for AI and Purview DSPM](./screenshots/05-defender-purview-dspm.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Enterprise AI & Multi-Agent Landing Zone Architecture

```mermaid
flowchart TB
    subgraph CALLERS [Users and Agent Entry Points]
        USER["Enterprise User"]
        COPILOT["Copilot Studio Agent - Auth, Knowledge, Action Controls"]
        ORCH["Orchestrator / Multi-Agent Workflow"]
    end

    subgraph IDENTITY_GOV [Identity, Threat and Data Governance]
        ENTRA_AID["Entra Agent ID and Scoped Permissions"]
        DEF_AI["Defender for AI - Posture and Threat Detection"]
        PURVIEW_DSPM["Purview DSPM for AI - Data Risk and Sensitivity"]
    end

    subgraph GATEWAY_RUNTIME [Gateway and Guardrail Layer]
        APIM["APIM AI Gateway - Auth, Rate/Token Limits, Telemetry"]
        GUARD["AI Foundry Guardrails - Safety and Prompt Shields"]
    end

    subgraph BACKENDS [Models and Grounded Data]
        MODELS["Foundation Models and Tool APIs"]
        DATA["Enterprise Knowledge and Data Stores"]
    end

    USER --> COPILOT
    USER --> ORCH
    COPILOT --> APIM
    ORCH --> APIM

    ENTRA_AID -.->|"Scopes agent identity"| ORCH
    ENTRA_AID -.->|"Scopes agent identity"| COPILOT

    APIM --> GUARD
    GUARD --> MODELS
    MODELS -.->|"Grounded retrieval / tool calls"| DATA

    APIM -.->|"Telemetry"| DEF_AI
    GUARD -.->|"Safety signals"| DEF_AI
    DATA -.->|"Data classification and sensitivity"| PURVIEW_DSPM
    COPILOT -.->|"AI interaction governance"| PURVIEW_DSPM
```

### 2. Multi-Agent Request, Guardrail & Governance Flow

```mermaid
sequenceDiagram
    participant Agent as Multi-Agent Workflow / Copilot
    participant Entra as Entra Agent ID / Auth
    participant APIM as APIM AI Gateway
    participant Guard as AI Guardrails & Model
    participant Gov as Defender for AI & Purview DSPM

    Agent->>Entra: Acquire scoped agent/user token
    Entra-->>Agent: Return least-privilege token
    Agent->>APIM: Send prompt / tool request via gateway
    APIM->>APIM: Enforce auth, rate/token limits, log metadata
    APIM->>Guard: Forward to guardrail-protected model endpoint
    Guard-->>APIM: Return safe response (or block policy violation)
    APIM-->>Agent: Deliver response to multi-agent workflow
    Guard-->>Gov: Emit security / safety telemetry
    Agent-->>Gov: Log AI interaction / data governance posture
```

---

## 🔗 Reference Links & Further Reading

* **Azure API Management as an AI Gateway:** [Microsoft Learn — Azure API Management as an AI gateway](https://learn.microsoft.com/azure/api-management/genai-gateway-capabilities)
* **Azure AI Content Safety & Guardrails:** [Microsoft Learn — What is Azure AI Content Safety?](https://learn.microsoft.com/azure/ai-services/content-safety/overview)
* **Microsoft Entra Agent ID & Agent Governance:** [Microsoft Learn — Microsoft Entra Agent ID overview](https://learn.microsoft.com/entra/agent-id/identity-professional/overview-what-is-agent-id)
* **Microsoft Copilot Studio Security & Governance:** [Microsoft Learn — Security and governance in Microsoft Copilot Studio](https://learn.microsoft.com/microsoft-copilot-studio/security-and-governance)
* **Microsoft Defender for Cloud — Defender for AI:** [Microsoft Learn — What is Microsoft Defender for AI?](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-ai-introduction)
* **Microsoft Purview Data Security Posture Management (DSPM) for AI:** [Microsoft Learn — Learn about Data Security Posture Management (DSPM) for AI](https://learn.microsoft.com/purview/dspm-for-ai)

---

## 🎯 Takeaways from the Lab

1. **Never Let Agents Bypass the Gateway:** Routing model and tool calls through **APIM** centralizes authentication, token/rate throttling, and auditability so multi-agent chains cannot create uncontrolled cost or policy blind spots.
2. **Treat Agents as First-Class Least-Privilege Identities:** Using **Entra Agent ID** and scoped permissions prevents an over-privileged agent or prompt-injected tool from laterally accessing sensitive systems.
3. **Combine Runtime Guardrails with Data Governance:** Model safety filters catch harmful or adversarial prompts at runtime, while **Purview DSPM for AI** and **Defender for AI** protect sensitive enterprise data and detect anomalous behavior across the lifecycle.
4. **Govern Copilot Studio & Multi-Agent Tools Deliberately:** Restricting knowledge sources, enforcing authenticated context, and gating high-impact actions keep autonomous workflows safe in production.
