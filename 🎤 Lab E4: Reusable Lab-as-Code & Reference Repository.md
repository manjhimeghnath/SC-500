# 📦 Lab E4: Reusable Lab-as-Code & Reference Repository
> *Packaging deployment scripts and templates, KQL hunting queries, architecture diagrams, and step-by-step verification checklists into a clean, reproducible GitHub reference repository for peers, workshop attendees, and consulting clients.*

---

## 📋 Executive Summary

A lab that only works on your laptop—or relies on tribal knowledge and half-remembered portal clicks—breaks down the moment a workshop attendee, peer engineer, or client architect tries to reproduce it. In **Lab E4**, you will standardize and package your labs into a **Reusable Lab-as-Code & Reference Repository** designed for clean reproduction, clear troubleshooting, and consultant-grade credibility.

You will implement:
* **Standardized Repository Structure:** Predictable folder layout separating lab README guides, PowerShell/IaC scripts, KQL queries, Mermaid/diagram assets, and screenshot evidence.
* **Parameterized, Idempotent-Friendly Scripts:** Clean PowerShell scripts with explicit parameters, clear error handling, non-conflicting naming/prefixes, and safe teardown routines.
* **Curated KQL Hunting Queries:** Ready-to-run Kusto queries with clear comments, time filters, and expected outputs to validate telemetry and hunt anomalies.
* **Verification Checklists & Guardrails:** Step-by-step pass/fail checks so learners and peers can confirm each lab stage worked before moving forward or tearing down resources.

---

## ✅ Prerequisites

Before structuring and publishing your reference repository, ensure you have the following in place:

1. **GitHub Repository & Local Tooling:**
   * A **Git** client and access to a target **GitHub repository** (public reference repo or internal/workshop org repo).
   * **PowerShell (`pwsh` / Windows PowerShell)** with the required `Az` / `Microsoft.Graph` modules used by your lab scripts.
2. **Azure / Lab Scope for Validation:**
   * Access to an Azure subscription or lab scope where you can test your packaged scripts and KQL queries from a **fresh/clean state** (ideally testing against a brand-new parameter prefix rather than an already-configured environment).
3. **Repository Hygiene Standards:**
   * A `.gitignore` file excluding local credentials, `.env` files, temporary backup/export files, and OS/editor clutter.
   * Zero hardcoded secrets, subscription IDs (unless clearly marked as placeholders), tenant IDs, or personal/customer data in committed scripts or screenshots.

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence to organize, validate, and publish your Lab-as-Code reference repository (using the Automation section below to scaffold the folder structure, generate a verification checklist template, and validate script syntax/structure via PowerShell).

### Step 1: Design a Consistent Repository & Lab Folder Layout
Organize each lab under a clear, repeatable directory convention so anyone opening the repo immediately finds what they need:
```text
lab-e4-reference-repo/
├── README.md
├── .gitignore
├── scripts/
│   └── deploy-lab-e4-kit.ps1
├── kql/
│   └── baseline-activity-and-alerts.kql
├── diagrams/
│   └── repository-workflow.mmd
└── screenshots/
    └── .gitkeep
```
Ensure every lab module follows the same section rhythm, naming conventions (`<prefix>` parameter), and cost/cleanup notes.

### Step 2: Harden PowerShell Scripts & Templates for Reproducibility
1. Parameterize environment-specific values (`-Location`, `-ResourceGroupName`, `-Prefix`, and mandatory credentials/secrets instead of plaintext literals).
2. Add `#Requires` module declarations, `$ErrorActionPreference = "Stop"`, and clear status messages so attendees immediately see which step succeeded or failed.
3. Include or pair with a **cleanup / teardown** step or script so attendees don't leave paid cloud resources running after a workshop.

### Step 3: Package & Document KQL Hunting Queries
1. Store KQL queries as standalone `.kql` files (or clearly labeled blocks) with a header comment explaining:
   * What table(s) the query targets,
   * What security/operational question it answers, and
   * Any required parameters or time-window assumptions (`ago(24h)`, `ago(7d)`).
2. Test every query against a real Log Analytics / Sentinel workspace before publishing so there are no typos or missing column projections.

### Step 4: Build Step-by-Step Verification Checklists
Create a concrete pass/fail checklist for each lab so workshop participants or peers can self-verify:
* **Environment & RBAC:** Resource group, workspace/resources, and required permissions exist.
* **Configuration & Policy:** Key settings, routes, rules, or guardrails are active and not in a failed state.
* **Telemetry & Validation:** Expected logs, KQL query results, or test outcomes appear.
* **Cleanup:** Test resources are removed or accounted for when finished.

### Step 5: Sanitize Evidence, Diagrams & Secrets Before Publishing
1. Inspect every file, screenshot, and script for accidentally exposed secrets, tokens, internal hostnames, or sensitive identifiers.
2. Verify Mermaid diagrams render cleanly in GitHub and match the exact names/flows in your lab guide.

### Step 6: Run a "Cold-Start" Reproduction Test
1. Clone or check out the repository into a fresh folder and run the deployment/validation workflow from scratch following only your written instructions.
2. Fix any ambiguous wording, missing prerequisite, or script assumption you discover during the cold-start test.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script scaffolds the Lab E4 reference repository structure, generates a starter KQL hunting query file and verification checklist, and runs basic PowerShell script syntax (`AST` parse) validation on scripts in the repo. Adjust `-RepoRoot` as needed.

```powershell
#Requires -Version 5.1

[CmdletBinding()]
param (
    [string]$RepoRoot = "./lab-e4-reference-kit",
    [string]$LabPrefix = "lbe4"
)

$ErrorActionPreference = "Stop"

# --- Step 1: Scaffold Standard Repository Directories ---
Write-Host "[1/4] Creating repository directory structure under '$RepoRoot'..." -ForegroundColor Cyan
$dirs = @(
    $RepoRoot,
    (Join-Path $RepoRoot "scripts"),
    (Join-Path $RepoRoot "kql"),
    (Join-Path $RepoRoot "diagrams"),
    (Join-Path $RepoRoot "screenshots")
)

foreach ($dir in $dirs) {
    if (-not (Test-Path -Path $dir)) {
        New-Item -ItemType Directory -Path $dir -Force | Out-Null
    }
}

# --- Step 2: Create Sample Parameterized PowerShell Script & .gitignore ---
Write-Host "[2/4] Writing sample parameterized script and .gitignore..." -ForegroundColor Cyan
$sampleScriptPath = Join-Path $RepoRoot "scripts/Invoke-$LabPrefix-Check.ps1"
$sampleScriptContent = @'
#Requires -Modules Az.Accounts, Az.Resources

[CmdletBinding()]
param (
    [Parameter(Mandatory = $true)]
    [string]$ResourceGroupName
)

$ErrorActionPreference = "Stop"
Get-AzResourceGroup -Name $ResourceGroupName | Select-Object ResourceGroupName, Location, ProvisioningState
'@
Set-Content -Path $sampleScriptPath -Value $sampleScriptContent -Encoding UTF8

$gitignorePath = Join-Path $RepoRoot ".gitignore"
$gitignoreContent = @"
*.env
*.key
*.pfx
*.blob
.DS_Store
Thumbs.db
"@
Set-Content -Path $gitignorePath -Value $gitignoreContent -Encoding UTF8

# --- Step 3: Create Sample KQL Hunting Query & Verification Checklist ---
Write-Host "[3/4] Writing sample KQL query and verification checklist..." -ForegroundColor Cyan
$kqlPath = Join-Path $RepoRoot "kql/hunt-failed-controlplane-ops.kql"
$kqlContent = @"
// Query: Hunt failed Azure control-plane operations in the last 24 hours
// Tables: AzureActivity
AzureActivity
| where TimeGenerated > ago(24h)
| where ActivityStatusValue == "Failed"
| summarize FailureCount = count(), DistinctCallers = dcount(Caller) by OperationNameValue, ResourceGroup
| order by FailureCount desc
"@
Set-Content -Path $kqlPath -Value $kqlContent -Encoding UTF8

$checklistPath = Join-Path $RepoRoot "VERIFICATION-CHECKLIST.md"
$checklistContent = @"
# Verification Checklist ($LabPrefix)

- [ ] Prerequisites and required PowerShell modules verified
- [ ] Parameterized deployment script executed cleanly with zero errors
- [ ] KQL query executed and returned expected schema/results
- [ ] Screenshots saved under ./screenshots/ with no sensitive data exposed
- [ ] Lab resources torn down or cost guardrails verified after testing
"@
Set-Content -Path $checklistPath -Value $checklistContent -Encoding UTF8

# --- Step 4: Validate PowerShell Syntax via AST Parser ---
Write-Host "[4/4] Validating PowerShell script syntax..." -ForegroundColor Cyan
$psFiles = Get-ChildItem -Path (Join-Path $RepoRoot "scripts") -Filter "*.ps1" -File
foreach ($file in $psFiles) {
    $tokens = $null
    $errors = $null
    [System.Management.Automation.Language.Parser]::ParseFile($file.FullName, [ref]$tokens, [ref]$errors) | Out-Null
    if ($errors.Count -gt 0) {
        throw "Syntax errors found in $($file.Name): $($errors -join '; ')"
    }
    Write-Host "  Syntax OK: $($file.Name)" -ForegroundColor Green
}

Write-Host "Lab E4 repository scaffold and syntax checks complete." -ForegroundColor Green
```

---

## 💰 Best Practices for Saving Lab Costs

* **Include Teardown / Cleanup in Every Lab:** Workshop attendees and peers often forget to delete test resource groups—make cleanup steps and scripts obvious and easy to run.
* **Default Lab Scripts to Low-Cost / Ephemeral Tiers:** Use modest SKUs, short retention windows (`30` days), and parameter defaults suitable for short lab sessions rather than expensive always-on tiers.
* **Keep Large Binary / Video Files Out of Git History:** Store heavy video recordings externally or keep screenshots lightweight and well-organized rather than bloating the Git repository.
* **Set Budget Alerts Before Workshops:** Remind attendees and co-hosts to set a subscription budget alert (`$5`–`$10` USD) before running lab scripts.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-repo-folder-structure.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1–2** | Clean GitHub repository structure and parameterized `.ps1` script + `.gitignore` | `![Repository Structure and Scripts](./screenshots/01-repo-structure.png)` |
| **Step 3** | Saved `.kql` hunting query and live query execution output in Log Analytics / Sentinel | `![KQL Query and Results](./screenshots/02-kql-hunting-query.png)` |
| **Step 4** | Completed verification checklist and pass/fail validation checks | `![Verification Checklist](./screenshots/03-verification-checklist.png)` |
| **Step 5–6** | Cold-start reproduction run output and clean Git diff with no exposed secrets | `![Cold-Start Reproduction](./screenshots/04-cold-start-validation.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Reusable Lab-as-Code Repository Architecture

```mermaid
flowchart TB
    subgraph AUTHOR [Author and Maintainer Workflow]
        LAB_GUIDE["Lab README Guide - Steps, Cost, Diagrams, Takeaways"]
        PS_SCRIPTS["PowerShell Scripts - Parameterized and Validated"]
        KQL_PACK["KQL Queries - Hunting and Verification"]
        VERIFY_CHK["Verification Checklists and Screenshots"]
    end

    subgraph REPO [GitHub Reference Repository]
        GIT["Versioned Repo - Clean Structure and .gitignore"]
    end

    subgraph CONSUMERS [Peers, Attendees and Clients]
        COLD_RUN["Cold-Start Reproduction and Validation"]
        CLEANUP["Teardown and Cost Hygiene"]
    end

    LAB_GUIDE --> GIT
    PS_SCRIPTS --> GIT
    KQL_PACK --> GIT
    VERIFY_CHK --> GIT

    GIT -->|"Clone and run parameters"| COLD_RUN
    COLD_RUN -->|"Verify pass/fail criteria"| VERIFY_CHK
    COLD_RUN -->|"Finish lab cleanly"| CLEANUP
```

### 2. Cold-Start Reproduction & Release Sequence

```mermaid
sequenceDiagram
    participant Auth as Author / Maintainer
    participant Repo as GitHub Repository
    participant Peer as Peer / Workshop Attendee
    participant Env as Fresh Lab Environment

    Auth->>Repo: Commit README, PowerShell scripts, KQL & checklist
    Peer->>Repo: Clone repository & read prerequisites
    Peer->>Env: Run parameterized script & KQL checks
    Env-->>Peer: Return telemetry & verification results
    Peer->>Env: Run teardown / cleanup after validation
    Auth->>Repo: Refine docs/scripts based on attendee feedback
```

---

## 🔗 Reference Links & Further Reading

* **GitHub Markdown & Mermaid Diagrams:** [GitHub Docs — Writing on GitHub (Diagrams)](https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
* **PowerShell Script Best Practices & `CmdletBinding`:** [Microsoft Learn — about_Functions_CmdletBindingAttribute](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_functions_cmdletbindingattribute)
* **Kusto Query Language (KQL) Best Practices:** [Microsoft Learn — KQL best practices](https://learn.microsoft.com/kusto/query/best-practices)
* **Azure Well-Architected — Operational Excellence:** [Microsoft Learn — Operational Excellence pillar](https://learn.microsoft.com/azure/well-architected/operational-excellence/)

---

## 🎯 Takeaways from the Lab

1. **A Lab Isn't Done Until Someone Else Reproduces It:** Clear prerequisites, explicit parameters, and a cold-start check catch hidden assumptions before a workshop or peer review.
2. **Separate Prose, Scripts, KQL, and Verification:** Keeping guides, scripts, queries, and checklists cleanly organized makes labs easier to maintain, update, and reuse across engagements.
3. **Bake Cost Hygiene and Teardown into the Template:** Making cleanup effortless protects attendees' budgets and reinforces disciplined cloud operations from day one.
4. **Treat Your Lab Repo as Living Consulting IP:** Well-structured labs double as teaching material, workshop kits, and concrete proof of architecture depth for peers, clients, and hiring teams.
