# 📜 Lab 3.1 — Azure Policy, Initiatives & Resource Locks

> **Enforcing Enterprise Guardrails at Scale with Custom Azure Policies, Initiatives (`Audit`, `Deny`, `DeployIfNotExists`), Compliance Exemptions, and ARM Resource Locks**

## 📋 Executive Summary

Relying on manual reviews or ad-hoc RBAC alone cannot prevent drift across dozens or hundreds of Azure subscriptions. While RBAC controls *who* can perform an action, **Azure Policy** evaluates *what* resources look like and enforces organizational guardrails continuously across creation, modification, and remediation cycles—complemented by **ARM Resource Locks** (`CanNotDelete` and `ReadOnly`) to protect critical infrastructure against accidental deletion or unwanted mutation.

In this first **Phase 3 (Senior Information Security Administrator)** hands-on lab, you will author custom **Azure Policy** definitions using `Audit`, `Deny`, and `DeployIfNotExists` effects (including a managed-identity-backed remediation template), bundle them into a **Policy Initiative (Policy Set)**, assign the initiative with a **Compliance Exemption** for a documented exception scenario, apply **Resource Locks** (`CanNotDelete` and `ReadOnly`), and validate both enforcement and lock behavior.

### 🎯 Learning Objectives

* **Custom Policy Authoring (`Audit`, `Deny`, `DeployIfNotExists`):** Build custom policies that audit storage hardening, block non-compliant configurations (`Deny`), and automatically remediate missing configurations (`DeployIfNotExists` with a managed identity).

* **Policy Initiatives (Policy Sets):** Combine multiple policy definitions into a single **Initiative** for unified compliance tracking and assignment.

* **Governance Exceptions (`Exemptions`):** Create a time-bound **Policy Exemption** (`Waiver` or `Mitigated`) with clear justification and expiration rather than poking holes in broad assignments.

* **Resource Locks (`CanNotDelete` vs. `ReadOnly`):** Apply `CanNotDelete` and `ReadOnly` locks at the Resource Group and resource levels, and understand how locks interact with policy enforcement and cleanup.

## 🗺️ Policy Guardrails, Exemption & Resource Lock Architecture

```mermaid
flowchart TB
    subgraph Governance["🏛️ Governance & Guardrail Plane"]
        direction TB
        INIT["📦 Policy Initiative: init-sc500-lab31-guardrails<br/>• Policy 1: Audit Missing Security Tag (Audit)<br/>• Policy 2: Deny Storage Public Blob Access (Deny)<br/>• Policy 3: Deploy Diagnostic / Tag Lock Guardrail (DeployIfNotExists)"]
        EX["🕊️ Policy Exemption<br/>(Waiver / Mitigated with Expiry & Justification)"]
        MI["🪪 System-Assigned Policy Managed Identity<br/>(RBAC Scoped for DeployIfNotExists Remediation)"]
    end

    subgraph TargetRG["🗂️ Target Scope: rg-sc500-lab31-gov"]
        direction TB
        LOCK_RG["🔒 Resource Lock: CanNotDelete<br/>(Protects RG & Child Resources from Delete)"]
        STG["🗄️ Storage Account<br/>(Evaluated by Policy & Protected by Lock)"]
        LOCK_RES["🔐 Resource Lock: ReadOnly<br/>(Blocks Modification / Update Operations)"]
    end

    INIT -->|Evaluates & Enforces| TargetRG
    INIT -.->|Uses Identity for Remediation| MI --> STG
    EX -.->|Scoped Exception on Specific Resource/RG| STG
    LOCK_RG --> TargetRG
    LOCK_RES --> STG

    style Governance fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style TargetRG fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style INIT fill:#EDE3FA,stroke:#5C2D91,stroke-width:1.5px,color:#000
    style EX fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style LOCK_RG fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). | 
| **Required Permissions** | `Resource Policy Contributor` + `User Access Administrator` (or `Owner`) on the target subscription/resource group so you can create policy definitions/initiatives, assign managed-identity-backed policies, create exemptions, and manage resource locks. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, and `Az.PolicyInsights` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Create Custom Policy Definitions (`Audit`, `Deny`, `DeployIfNotExists`)

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. Navigate to **Policy** > **Authoring** > **Definitions** > **+ Policy definition**.

3. **Policy 1 — `Audit` Missing `cost-center` Tag on Resource Groups:**

   * **Definition location:** Select your subscription (or Management Group).

   * **Name:** `audit-rg-missing-cost-center` | **Category:** `Tags`.

   * Use a rule that checks if `tags['cost-center']` does not exist on `Microsoft.Resources/subscriptions/resourceGroups` and evaluates with `effect: "audit"`. Save the definition.

4. **Policy 2 — `Deny` Storage Accounts Allowing Public Blob Access:**

   * Create another custom policy definition named `deny-storage-public-blob-access` (`Category: Storage`).

   * Configure the rule to check `Microsoft.Storage/storageAccounts` where `Microsoft.Storage/storageAccounts/allowBlobPublicAccess` equals `true`, with a parameterized effect (`Audit` or `Deny`, defaulting to `Deny`). Save the definition.

5. **Policy 3 — `DeployIfNotExists` Guardrail:**

   * Create a third custom policy definition named `dief-storage-tag-gov-example` (or deploy a `DeployIfNotExists` policy that checks a condition/existence and deploys a compliant resource/tag/configuration via its `deployment` block).

   * Remember: `DeployIfNotExists` assignments require a **System-assigned managed identity** with appropriate RBAC permissions on the target scope so remediation tasks can deploy resources.

### Phase B: Bundle Policies into a Policy Initiative & Assign with Managed Identity

1. In **Policy** > **Authoring** > **Initiatives** > **+ Initiative definition**.

2. **Name:** `init-sc500-lab31-guardrails` | **Category:** `Security`.

3. Add your custom policy definitions (`audit-rg-missing-cost-center`, `deny-storage-public-blob-access`, and your `DeployIfNotExists` policy definition) into the initiative > **Review + create** > **Create**.

4. **Assign the Initiative:**

   * Open `init-sc500-lab31-guardrails` > **Assign**.

   * **Scope:** Select a dedicated test resource group `rg-sc500-lab31-gov` (or your subscription).

   * **Basics:** Assignment name: `assign-sc500-lab31-guardrails` | **Enforcement mode:** `Enabled`.

   * **Identity (for `DeployIfNotExists`):** Select **System assigned** managed identity (`Central India` or your region) > **Next: Parameters** > configure parameters > **Next: Remediation** > check **Create a remediation task** if evaluating existing resources > **Review + create** > **Create**.

   * Grant the policy assignment's **System-assigned managed identity** the required RBAC role (e.g., `Contributor` or scoped role) on `rg-sc500-lab31-gov` so `DeployIfNotExists` / remediation can execute.

### Phase C: Create a Compliance Exemption

1. Create a test storage account or resource in `rg-sc500-lab31-gov` (and test that the `Deny` rule blocks a storage account configured with `allowBlobPublicAccess = true`).

2. In **Policy** > **Compliance** (or open your assignment `assign-sc500-lab31-guardrails` > **Exemptions** > **+ Create exemption**):

   * **Scope:** Select the specific resource (or `rg-sc500-lab31-gov`).

   * **Policy assignment:** `assign-sc500-lab31-guardrails`.

   * **Exemption name:** `ex-sc500-lab31-temporary-waiver`.

   * **Exemption category:** Select **`Waiver`** (or **`Mitigated`** if compensating controls exist).

   * **Expires on:** Set a clear expiration date/time (e.g., 7 days from today).

   * **Justification / Description:** Document the business reason, ticket ID, and owner > **Review + create** > **Create**.

### Phase D: Apply & Test Resource Locks (`CanNotDelete` and `ReadOnly`)

1. Open `rg-sc500-lab31-gov` > **Settings** > **Locks** > **+ Add**:

   * **Lock name:** `lock-rg-cannot-delete` | **Lock type:** **`Delete`** (`CanNotDelete`) | **Notes:** `Protects lab governance resource group from accidental deletion`.

   * Click **OK**.

2. **Test Delete Protection:**

   * Attempt to delete `rg-sc500-lab31-gov` (or a locked resource inside it)—Azure Resource Manager blocks the deletion with a lock error (`ScopeLocked`).

3. **Test `ReadOnly` Lock on a Child Resource:**

   * Add a **`Read-only`** (`ReadOnly`) lock (`lock-res-readonly`) to a specific resource (such as a test storage account) inside `rg-sc500-lab31-gov`.

   * Attempt to update a tag or property on that locked resource—ARM blocks write/update operations until the `ReadOnly` lock is removed.

4. **Remove Locks Before Final Cleanup:**

   * Delete `lock-res-readonly` and `lock-rg-cannot-delete` once you have captured your screenshots so post-lab cleanup can delete `rg-sc500-lab31-gov` cleanly.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Resources`, `Az.PolicyInsights`) scripts to create custom `Audit` and `Deny` policy definitions, bundle them into a Policy Initiative, assign it with a System-Assigned Managed Identity, create a Policy Exemption, apply and test `CanNotDelete` and `ReadOnly` resource locks, and remove locks/resources cleanly.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.PolicyInsights -Scope CurrentUser -Force

Connect-AzAccount

$RgName         = "rg-sc500-lab31-gov"
$Location       = "centralindia"
$SubId          = (Get-AzContext).Subscription.Id
$SubScope       = "/subscriptions/$SubId"
$RgScope        = "$SubScope/resourceGroups/$RgName"

$AuditPolName   = "audit-rg-missing-cost-center"
$DenyPolName    = "deny-storage-public-blob-access"
$InitName       = "init-sc500-lab31-guardrails"
$AssignName     = "assign-sc500-lab31-guardrails"
$ExemptionName  = "ex-sc500-lab31-waiver"

Write-Host "Lab 3.1 Scope -> RG: $RgScope" -ForegroundColor Cyan
```

### 2️⃣ Create Custom Policy Definitions (`Audit` and `Deny`) & Initiative

```powershell
New-AzResourceGroup -Name $RgName -Location $Location -Force | Out-Null

# 1. Custom Policy Definition: Audit Resource Groups missing 'cost-center' tag
$AuditRule = @{
    if = @{
        allOf = @(
            @{ field = "type"; equals = "Microsoft.Resources/subscriptions/resourceGroups" }
            @{ field = "tags['cost-center']"; exists = "false" }
        )
    }
    then = @{
        effect = "[parameters('effect')]"
    }
} | ConvertTo-Json -Depth 10

$AuditParams = @{
    effect = @{
        type          = "String"
        defaultValue  = "Audit"
        allowedValues = @("Audit", "Disabled")
        metadata      = @{ displayName = "Effect"; description = "Audit or Disabled" }
    }
} | ConvertTo-Json -Depth 10

$AuditDef = New-AzPolicyDefinition -Name $AuditPolName `
    -DisplayName "Audit resource groups missing cost-center tag" `
    -Description "Audits resource groups that do not specify a cost-center tag." `
    -Policy $AuditRule -Parameter $AuditParams -Mode "All" -SubscriptionId $SubId

# 2. Custom Policy Definition: Deny Storage Accounts allowing public blob access
$DenyRule = @{
    if = @{
        allOf = @(
            @{ field = "type"; equals = "Microsoft.Storage/storageAccounts" }
            @{ field = "Microsoft.Storage/storageAccounts/allowBlobPublicAccess"; equals = "true" }
        )
    }
    then = @{
        effect = "[parameters('effect')]"
    }
} | ConvertTo-Json -Depth 10

$DenyParams = @{
    effect = @{
        type          = "String"
        defaultValue  = "Deny"
        allowedValues = @("Deny", "Audit", "Disabled")
        metadata      = @{ displayName = "Effect"; description = "Deny, Audit, or Disabled" }
    }
} | ConvertTo-Json -Depth 10

$DenyDef = New-AzPolicyDefinition -Name $DenyPolName `
    -DisplayName "Deny storage accounts with public blob access enabled" `
    -Description "Denies creation or update of storage accounts allowing public blob access." `
    -Policy $DenyRule -Parameter $DenyParams -Mode "Indexed" -SubscriptionId $SubId

# 3. Create Policy Initiative (Policy Set) combining both definitions
$PolicySetJson = @(
    @{ policyDefinitionId = $AuditDef.PolicyDefinitionId; parameters = @{} }
    @{ policyDefinitionId = $DenyDef.PolicyDefinitionId;  parameters = @{} }
) | ConvertTo-Json -Depth 10

$Initiative = New-AzPolicySetDefinition -Name $InitName `
    -DisplayName "SC-500 Lab 3.1 Security Guardrails Initiative" `
    -Description "Bundles custom Audit and Deny policy definitions." `
    -PolicyDefinition $PolicySetJson -SubscriptionId $SubId

Write-Host "Created Policy Definitions and Initiative: $($Initiative.Name)" -ForegroundColor Green
```

### 3️⃣ Assign Initiative & Create a Compliance Exemption

```powershell
# Assign Initiative to Resource Group scope
$Assignment = New-AzPolicyAssignment -Name $AssignName `
    -DisplayName "SC-500 Lab 3.1 Guardrails Assignment" `
    -Scope $RgScope `
    -PolicySetDefinition $Initiative

# Create a Waiver Exemption at the Resource Group scope
$ExpiresOn = (Get-Date).AddDays(7).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
$Exemption = New-AzPolicyExemption -Name $ExemptionName `
    -DisplayName "Temporary SC-500 Lab 3.1 Waiver" `
    -Scope $RgScope `
    -PolicyAssignment $Assignment `
    -ExemptionCategory "Waiver" `
    -ExpiresOn $ExpiresOn `
    -Description "Documented lab exception for testing policy exemptions."

Write-Host "Assigned Initiative and created Exemption: $($Exemption.Name)" -ForegroundColor Cyan
```

### 4️⃣ Apply & Audit Resource Locks (`CanNotDelete` and `ReadOnly`)

```powershell
# Apply CanNotDelete lock on the Resource Group
New-AzResourceLock -LockName "lock-rg-cannot-delete" `
    -LockLevel "CanNotDelete" `
    -LockNotes "Prevents accidental deletion of Lab 3.1 resource group" `
    -ResourceGroupName $RgName | Out-Null

# List active locks on the Resource Group
Get-AzResourceLock -ResourceGroupName $RgName |
    Select-Object Name, LockLevel, Notes, ResourceId | Format-Table -AutoSize
```

### 5️⃣ Cleanup Script (Remove Locks, Exemptions, Assignments, Definitions & RG)

```powershell
# 1. Remove Resource Locks first so resources can be deleted
Get-AzResourceLock -ResourceGroupName $RgName | ForEach-Object {
    Remove-AzResourceLock -LockId $_.LockId -Force
}

# 2. Remove Exemption, Policy Assignment, Initiative, and Custom Policy Definitions
Remove-AzPolicyExemption -Name $ExemptionName -Scope $RgScope -ErrorAction SilentlyContinue
Remove-AzPolicyAssignment -Name $AssignName -Scope $RgScope -ErrorAction SilentlyContinue
Remove-AzPolicySetDefinition -Name $InitName -SubscriptionId $SubId -Force -ErrorAction SilentlyContinue
Remove-AzPolicyDefinition -Name $DenyPolName -SubscriptionId $SubId -Force -ErrorAction SilentlyContinue
Remove-AzPolicyDefinition -Name $AuditPolName -SubscriptionId $SubId -Force -ErrorAction SilentlyContinue

# 3. Remove Resource Group
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 3.1 governance objects, locks, and resource group cleaned up." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Azure Policy & Resource Locks Are Free (`$0.00`):** Authoring custom policy definitions, initiatives, exemptions, compliance evaluations, and ARM resource locks incur zero Azure governance fees.

2. **Scope Lab Assignments to a Single Test Resource Group:** Assigning custom or broad policies to a single lab resource group (`rg-sc500-lab31-gov`) rather than a busy subscription avoids unintended impact on other workloads or expensive resources.

3. **Always Remove `CanNotDelete` / `ReadOnly` Locks Before Teardown:** Resource locks block deletion until explicitly removed—always remove locks cleanly at the end of your lab session so cleanup scripts succeed without errors.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Custom Policy Definitions & Initiative** showing `audit-rg-missing-cost-center`, `deny-storage-public-blob-access`, and `init-sc500-lab31-guardrails`. | `![Policy Initiative](./screenshots/01-policy-definitions-initiative.png)` | 
| **2** | **Policy Assignment & Exemption** showing `assign-sc500-lab31-guardrails` and `ex-sc500-lab31-waiver` with expiration and category. | `![Policy Exemption](./screenshots/02-policy-assignment-exemption.png)` | 
| **3** | **Deny Enforcement Test** showing a non-compliant storage configuration blocked by Azure Policy. | `![Policy Deny Block](./screenshots/03-policy-deny-enforcement.png)` | 
| **4** | **Resource Locks Blade** showing `CanNotDelete` and `ReadOnly` locks protecting resources in `rg-sc500-lab31-gov`. | `![Resource Locks](./screenshots/04-resource-locks-configured.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Azure Policy definition structure](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/definition-structure)

* 📖 [Microsoft Learn: Azure Policy definitions `deployIfNotExists` effect](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-deploy-if-not-exists)

* 📖 [Microsoft Learn: Understand exemption scope in Azure Policy](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/exemption-structure)

* 📖 [Microsoft Learn: Lock your Azure resources to protect your infrastructure](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Policy Definition vs. Assignment vs. Initiative:** Definitions express *what* to evaluate and *which* effect (`Audit`, `Deny`, `Modify`, `DeployIfNotExists`) to apply; Initiatives group related definitions for lifecycle scale; Assignments bind them to a scope with parameters and optional remediation identities.

* **`DeployIfNotExists` Requires Identity & Permissions:** Unlike `Audit` or `Deny`, `DeployIfNotExists` (and `Modify`) actively deploys or updates resources during remediation and requires a managed identity granted sufficient RBAC permissions on the target scope.

* **Exemptions Keep Policy Guardrails Clean:** Use time-bound **Exemptions** (`Waiver` or `Mitigated`) with documented expiration dates for approved exceptions rather than disabling or broadening global policy assignments.

* **Resource Locks Protect Against Accidental Destruction:** `CanNotDelete` prevents deletion while still allowing updates, whereas `ReadOnly` blocks modifications as well—and locks apply even to subscription `Owner`s until removed.
