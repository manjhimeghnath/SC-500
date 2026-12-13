# 🎤 Lab E1: Live Attack-to-Defense Demo Environment
> *Building a deterministic, resettable speaker and consultant sandbox that simulates an identity, workload, or AI agent risk, triggers Defender, Sentinel, and XDR telemetry, and demonstrates automated containment—complete with a talk track and fallback screenshots/recordings.*

---

## 📋 Executive Summary

Live technical demos in front of executives, customers, or conference audiences fail when environments drift, cloud quotas throttle, or alerts arrive late. In **Lab E1**, you will build a **Public Speaker & Consultant-Grade Attack-to-Defense Demo Environment** designed for **determinism**, **fast reset**, **clear telemetry correlation**, and **stage resilience** (talk track + offline/recorded fallbacks).

You will implement:
* **Deterministic Risk Simulation:** A controlled, safe simulation of an identity anomaly, suspicious workload behavior, or risky AI agent action in an isolated lab scope—never against production tenants or third-party assets.
* **End-to-End Detection & Telemetry Chain:** Signal generation flowing into **Microsoft Defender**, **Microsoft Sentinel**, and **XDR** workflows so audiences see both *what happened* and *why it matters*.
* **Automated & Governed Containment:** A repeatable containment action (such as isolating a test host/identity/session or revoking/throttling a test agent/credential via playbook/policy) with visible state change during the demo.
* **Speaker Talk Track & Fallback Kit:** Time-boxed narration cues, key architectural callouts for CISO/architect/engineering audiences, and pre-captured screenshots/video clips if live network or latency hiccups occur on stage.

---

## ✅ Prerequisites

Before building or presenting the demo, ensure you have the following in place:

1. **Dedicated Demo Tenant & Subscription Scope:**
   * Isolated Azure subscription and/or Microsoft Entra ID demo tenant (never a production customer or enterprise environment).
   * Required administrative permissions (**Owner** or **Contributor + Security Admin + Sentinel Responder/Contributor** on the demo resource group/scope).
2. **Workstation & Tooling:**
   * **Azure PowerShell (`Az` module)** (`Az.Accounts`, `Az.Resources`, `Az.OperationalInsights`, `Az.SecurityInsights`) and **Microsoft Graph PowerShell (`Microsoft.Graph`)** (if automating identity/app test objects).
   * Screen recording / screenshot capture tool and a local fallback folder (`./fallback-media/`) for stage safety.
3. **Pre-Flight Demo Hygiene:**
   * Clean baseline state before every session (no lingering open incidents or blocked test accounts from prior rehearsals).
   * Tested internet connectivity, pre-authenticated browser sessions, and backup screenshots/videos ready offline.
4. **Audience & Timebox Plan:**
   * Target demo slot (e.g., **7–10 minutes** live walkthrough) tailored to your audience (executive risk/ROI vs. practitioner telemetry/automation).

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence to build, rehearse, and package the repeatable demo (using the Automation section below to provision the base demo resource group and Log Analytics / Sentinel workspace).

### Step 1: Provision an Isolated Demo Workspace & Tagging Boundary
1. Create a dedicated demo resource group (`rg-labe1-demo-sandbox`) with clear tags (`Demo=LabE1`, `Environment=Sandbox`, `AutoReset=True`) so you can spot and reset demo artifacts immediately.
2. Provision a **Log Analytics Workspace** (`law-labe1-<suffix>`) and onboard **Microsoft Sentinel** as the central timeline/incident view for your live narrative.

### Step 2: Configure a Deterministic Attack / Risk Simulation Scenario
1. Pick **one** clear, repeatable risk scenario suitable for your talk track:
   * **Identity / Privilege Risk:** A test demo account or service principal exhibiting anomalous access or a risky role/action request.
   * **Workload / AI Agent Risk:** A test workload or AI agent workflow attempting a restricted action, anomalous API/data call, or policy-violating prompt/tool invocation.
2. Make the trigger **scripted and deterministic** (one command or button click that produces predictable events within a known window, avoiding flaky random timing).

### Step 3: Wire Defender, Sentinel & XDR Telemetry Visibility
1. Connect relevant security alerts/logs (Defender alerts, activity/audit logs, XDR/Sentinel signals) into your demo workspace and verify an **Analytics Rule** or detection correlation fires cleanly during rehearsal.
2. Pin or bookmark the exact views you will show on stage so you do not hunt through menus under time pressure:
   * **View 1 (Before):** Healthy baseline / normal operation.
   * **View 2 (Trigger):** Risky action / simulated attack execution.
   * **View 3 (Detect & Respond):** Alert/incident timeline + automated containment outcome.

### Step 4: Configure Automated Containment & Verify Reversible Reset
1. Attach an **Automation Rule / Logic App playbook** or containment action that executes cleanly during the demo (for example, disabling/quarantining a simulated test target, revoking/flagging a test session/token, or applying a containment tag/policy) and records an audit trail.
2. Build a **Reset / Clean-State** routine that restores the test identity, workload, or agent back to its clean "Before" state between demo runs.

### Step 5: Write the Speaker Talk Track & Prepare Fallback Assets
1. Draft a concise **minute-by-minute talk track** mapping each technical step to a business/architectural takeaway:
   * **0:00–1:30 (Context):** State the threat/risk in plain language and show the clean baseline.
   * **1:30–4:00 (Attack / Risk Simulation):** Trigger the simulated risk and explain what an attacker or misconfigured agent actually tries to achieve.
   * **4:00–7:00 (Detection & Correlation):** Walk through Defender/Sentinel/XDR telemetry—show how signal correlation cuts through noise.
   * **7:00–9:00 (Automated Containment & Reset):** Show containment in action, explain human-in-the-loop guardrails for high-impact actions, and summarize how to adopt it safely.
2. Capture **high-resolution fallback screenshots and a short screen recording** of the full end-to-end run in case conference Wi-Fi drops, a portal UI changes, or an alert takes longer than your speaking slot.

### Step 6: Rehearse Under Time Constraints & Run Pre-Stage Checklist
1. Rehearse end-to-end at least twice with a timer; verify that every step completes smoothly without awkward pauses.
2. Run your **Reset** script after rehearsal so the sandbox starts fresh for the live audience.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script provisions the isolated demo sandbox foundation (Resource Group, Log Analytics Workspace, and Microsoft Sentinel onboarding) and includes a reset helper structure using the `Az` module. Adjust parameters before running.

```powershell
#Requires -Modules Az.Accounts, Az.Resources, Az.OperationalInsights, Az.SecurityInsights

[CmdletBinding()]
param (
    [string]$Location = "westeurope",
    [string]$ResourceGroupName = "rg-labe1-demo-sandbox",
    [string]$Prefix = "labe1",
    [int]$RetentionInDays = 30
)

$ErrorActionPreference = "Stop"
$suffix = Get-Random -Minimum 1000 -Maximum 9999
$lawName = "law-$Prefix-$suffix"
$tags = @{
    Lab         = "LabE1"
    Purpose     = "AttackToDefenseDemo"
    ResetPolicy = "DeterministicSandbox"
}

# --- Step 1: Provision Isolated Demo Resource Group & Workspace ---
Write-Host "[1/3] Creating demo Resource Group ($ResourceGroupName) and Log Analytics Workspace ($lawName)..." -ForegroundColor Cyan
$rg = New-AzResourceGroup -Name $ResourceGroupName -Location $Location -Tag $tags -Force

$law = New-AzOperationalInsightsWorkspace `
    -ResourceGroupName $ResourceGroupName `
    -Name $lawName `
    -Location $Location `
    -Sku "PerGB2018" `
    -RetentionInDays $RetentionInDays `
    -Tag $tags

# --- Step 2: Onboard Microsoft Sentinel for Demo Timeline ---
Write-Host "[2/3] Onboarding Microsoft Sentinel to workspace ($lawName)..." -ForegroundColor Cyan
New-AzSentinelOnboardingState `
    -ResourceGroupName $ResourceGroupName `
    -WorkspaceName $lawName `
    -Name "default" | Out-Null

# --- Step 3: Output Demo Sandbox Summary ---
Write-Host "[3/3] Lab E1 demo sandbox foundation ready." -ForegroundColor Green
Write-Host "  Resource Group      : $ResourceGroupName" -ForegroundColor Yellow
Write-Host "  Workspace Name      : $lawName" -ForegroundColor Yellow
Write-Host "  Workspace ResourceId: $($law.ResourceId)" -ForegroundColor Yellow

# --- Deterministic Reset Helper (Customize per simulated scenario) ---
# function Invoke-DemoSandboxReset {
#     param([string]$TargetGroup =$ResourceGroupName)
#     Write-Host "Resetting Lab E1 demo state in $TargetGroup..." -ForegroundColor Cyan
#     # Restore test identity/agent/workload state and clear transient demo test artifacts here
# }
```

---

## 💰 Best Practices for Saving Lab Costs

* **Tear Down Between Events / Sprints:** Demo sandboxes left running 24/7 between talks waste budget; delete `rg-labe1-demo-sandbox` after a demo series and re-deploy via script when needed.
* **Keep Simulated Footprints Minimal:** Use small, low-cost test resources and short log retention (`30` days) rather than heavy compute clusters or high-volume log collectors.
* **Rely on Fallback Screenshots/Video for Routine Re-Plays:** Once you have a crisp recording and screenshot sequence, you don't need live cloud compute running just to review or share the demo walkthrough.
* **Set a Low Budget Alert:** Put a strict budget alert (e.g., `$5` USD) on your demo subscription so surprise spend never catches you off guard.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-baseline-state.png`). Use these same assets as your stage fallback deck if live connectivity or timing falters.

| Demo Beat | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Beat 1 — Baseline** | Clean sandbox resource group, workspace, and normal baseline state | `![Demo Baseline State](./screenshots/01-baseline-state.png)` |
| **Beat 2 — Attack / Risk Trigger** | Execution of deterministic identity, workload, or AI agent risk simulation | `![Simulated Risk Trigger](./screenshots/02-risk-simulation-trigger.png)` |
| **Beat 3 — Detection & XDR/Sentinel** | Alert/incident generation, timeline correlation, and investigation details | `![Detection and Incident Timeline](./screenshots/03-detection-incident-view.png)` |
| **Beat 4 — Automated Containment** | Playbook/automation execution and contained/quarantined target state | `![Automated Containment Action](./screenshots/04-automated-containment.png)` |
| **Beat 5 — Reset & Verification** | Post-reset clean state confirming sandbox readiness for next run | `![Sandbox Reset Confirmation](./screenshots/05-sandbox-reset-clean.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Deterministic Attack-to-Defense Demo Architecture

```mermaid
flowchart TB
    subgraph STAGE [Speaker and Fallback Kit]
        SPEAKER["Speaker Talk Track - Timeboxed Narrative"]
        FALLBACK["Fallback Screenshots and Video Recording"]
    end

    subgraph SIM [Deterministic Simulation Layer]
        TRIGGER["Controlled Risk Trigger - Identity, Workload or AI Agent"]
        RESET["One-Click Reset Routine - Clean Baseline State"]
    end

    subgraph TELEMETRY_SOAR [Detection and Automated Response]
        DETECTION["Defender, Sentinel and XDR - Alert and Incident Correlation"]
        CONTAIN["Automated Containment - Playbook or Policy Enforcement"]
    end

    SPEAKER -->|"Guides live steps"| TRIGGER
    SPEAKER -.->|"Seamless backup if needed"| FALLBACK
    TRIGGER -->|"Generates predictable signals"| DETECTION
    DETECTION -->|"Triggers automated response"| CONTAIN
    CONTAIN -.->|"Verified via reset script"| RESET
    RESET -.->|"Restores clean state"| TRIGGER
```

### 2. Live Demo Execution & Stage Fallback Sequence

```mermaid
sequenceDiagram
    participant Host as Speaker / Consultant
    participant Sim as Deterministic Risk Trigger
    participant Sec as Defender / Sentinel / XDR
    participant Auto as Automated Containment

    Host->>Host: Show clean baseline & set audience context
    Host->>Sim: Execute controlled risk / agent simulation
    Sim-->>Sec: Emit simulated security / agent events
    Sec-->>Host: Surface correlated alert / incident
    Host->>Auto: Trigger / observe automated containment action
    Auto-->>Host: Confirm contained state & explain guardrails
    Note over Host: If live latency/network occurs, switch to fallback screenshots/recording
    Host->>Sim: Run reset routine after session ends
```

---

## 🔗 Reference Links & Further Reading

* **Microsoft Sentinel Automation Rules & Playbooks:** [Microsoft Learn — Automate threat response with Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/automate-responses-with-playbooks)
* **Microsoft Defender for Cloud Alerts & Workflow Automation:** [Microsoft Learn — Automate responses to Microsoft Defender for Cloud alerts](https://learn.microsoft.com/azure/defender-for-cloud/workflow-automation)
* **Microsoft Defender XDR Incident Response:** [Microsoft Learn — Microsoft Defender XDR overview](https://learn.microsoft.com/defender-xdr/microsoft-defender-xdr-overview)
* **Designing Effective Technical Demos:** [Microsoft Architecture Center — Azure Well-Architected Framework](https://learn.microsoft.com/azure/well-architected/)

---

## 🎯 Takeaways from the Lab

1. **Determinism Beats Complexity on Stage:** A focused, repeatable simulation that fires reliably in a 7–10 minute slot teaches far more than an elaborate multi-system demo that stalls mid-talk.
2. **Automate the Reset as Much as the Attack:** If resetting your demo takes 30 minutes of manual cleanup, you won't practice it enough—make returning to a clean baseline fast and scripted.
3. **Always Carry a Fallback Kit:** Pre-captured screenshots and a recorded run turn potential Wi-Fi, quota, or UI surprises into a non-event while keeping the audience focused on your story.
4. **Connect Technical Mechanics to Business Decisions:** Every alert and automated containment step lands best when you explain *why* the guardrail exists, where human approval belongs, and how teams adopt it incrementally.
