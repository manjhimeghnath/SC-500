# ⏱️ Lab 2.1 — Privileged Identity Management (PIM)

> **Eliminating Standing Administrative Privileges with Just-in-Time (JIT) Activation, Approval Workflows, and Automated Access Reviews**

## 📋 Executive Summary

Standing privileged access—where administrators hold `Global Administrator`, `Security Administrator`, or `Owner` roles 24/7—creates a massive attack surface. If an administrator's session token or workstation is compromised while they are idle, attackers immediately inherit full directory or subscription control without additional barriers.

In this first **Phase 2 (Engineer)** hands-on lab, you will implement **Zero Standing Privilege (ZSP)** using **Microsoft Entra Privileged Identity Management (PIM)**. You will convert permanent active assignments into **time-bound Eligible assignments**, enforce strict **activation settings** (maximum 2-hour duration, MFA enforcement, business justification, and ticket number requirements), configure an **Approval Workflow** requiring a peer approver before elevation succeeds, simulate an end-to-end **JIT activation + approval flow**, and schedule a recurring **Access Review** to automatically prune stale privileged access.

### 🎯 Learning Objectives

* **Eligible vs. Active Assignments:** Transition high-impact Entra ID roles (`Security Administrator`) and Azure RBAC roles (`Contributor`) from permanent `Active` standing access to `Eligible` assignments.
* **Activation Guardrail Engineering:** Configure role settings to enforce a **2-hour maximum activation duration**, **Azure MFA**, **business justification**, and **incident/change ticket tracking**.
* **Peer Approval Workflows:** Configure multi-stage governance where privilege elevation remains `Pending approval` until a designated approver (`Priya Sharma`) reviews and approves the request.
* **Just-in-Time (JIT) Elevation & Auditing:** Execute a live elevation request as `Rohan Verma`, approve it as `Priya Sharma`, and inspect the immutable **PIM Audit History**.
* **Automated Access Reviews:** Create a recurring PIM **Access Review** for privileged role holders with auto-apply remediation for unreviewed or denied assignments.

---

## 🗺️ PIM Just-in-Time Elevation & Governance Workflow Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Engineer as 🧑‍💻 Rohan Verma<br/>(Eligible Security Admin)
    participant PIM as 🛡️ Microsoft Entra PIM<br/>(Policy & Activation Engine)
    participant MFA as 🔐 Entra MFA / Auth Strength
    actor Approver as 👩‍💼 Priya Sharma<br/>(Designated Approver)
    participant Audit as 📜 PIM Audit Logs & Access Review

    Note over Engineer,PIM: Baseline State: Zero Standing Privilege (Role = Eligible, Not Active)
    Engineer->>PIM: Request JIT Activation (Security Administrator, 2 Hours, Justification + Ticket)
    PIM->>MFA: Challenge Activation Context (Require MFA)
    MFA-->>PIM: MFA Verified ✅
    PIM->>Approver: Send Approval Notification (Status: Pending Approval)
    Approver->>PIM: Review Justification & Approve Request ✅
    PIM-->>Engineer: Grant Time-Bound Active Role (Expires Automatically in 2 Hours ⏳)
    PIM->>Audit: Log Activation, Approver Identity & Justification
    Note over Audit,Engineer: Periodic Access Review evaluates ongoing eligibility & revokes stale access
```

---

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Microsoft Entra Tenant** | A dedicated sandbox/test tenant (Microsoft 365 Developer, Azure Free Trial, or Pay-As-You-Go tenant). |
| **Licensing (CRITICAL)** | **Microsoft Entra ID P2** (or Entra ID Governance) is **mandatory** for PIM role eligibility, approval workflows, and Access Reviews. *(Activate the free 30-day Entra ID P2 trial in the Entra Admin Center if not already active).* |
| **Required Permissions** | `Privileged Role Administrator` or `Global Administrator` in Entra ID, plus `Owner` or `User Access Administrator` on the target Azure subscription. |
| **Test Identities** | Two test users from Lab 1.1 (`rohan.verma@<yourdomain>.onmicrosoft.com` as the **Eligible Engineer** and `priya.sharma@<yourdomain>.onmicrosoft.com` as the **Approver**), both with MFA registered. |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Microsoft.Graph.Identity.Governance`, `Microsoft.Graph.Users`, and `Az.Resources` modules installed, or **Azure Cloud Shell**. |

---

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Configure PIM Role Activation Settings & Approval Workflow

Before assigning a user as `Eligible`, configure the security guardrails that govern *how* the `Security Administrator` role can be activated.

1. Sign in to the [**Microsoft Entra Admin Center**](https://entra.microsoft.com).
2. Navigate to **Identity governance** > **Privileged Identity Management** > **Microsoft Entra roles** > **Settings** (under *Manage*).
3. Search for and select **`Security Administrator`** > click **Edit**.
4. Configure the **Activation** tab:
   * **Activation maximum duration (hours):** Set to **`2`** hours *(prevents all-day standing sessions)*.
   * **On activation, require:** Select **`Azure MFA`** *(or `Authentication context` if enforcing phishing-resistant strength)*.
   * **Require justification on activation:** **Checked**.
   * **Require ticket information on activation:** **Checked**.
   * **Require approval to activate:** **Checked**.
   * **Select approver(s):** Click **Select approvers** > search and select **`Priya Sharma`** > **Select**.
5. Select **Next: Assignment**:
   * **Allow permanent eligible assignment:** **Checked** (or uncheck and set to `180 days` for maximum governance).
   * **Allow permanent active assignment:** **Unchecked** (enforces a maximum active window of `15 days` even if an admin bypasses JIT).
6. Select **Next: Notification**:
   * Review the default email notification matrix (Admin alert on eligible assignment, Approver alert on activation request, Security alert on active assignment).
7. Click **Update** to save the role policy.

### Phase B: Create Eligible Role Assignments (Entra ID & Azure RBAC)

1. **Assign Eligible Entra ID Role (`Security Administrator`):**
   * In **Privileged Identity Management** > **Microsoft Entra roles** > **Roles** > select **`Security Administrator`** > **Add assignments**.
   * **Select member(s):** Choose **`Rohan Verma`** > **Next**.
   * **Assignment type:** Select **`Eligible`** *(never Active!)*.
   * **Permanently eligible:** Checked (or set a 30-day start/end window) > **Assign**.
2. **Assign Eligible Azure RBAC Role (`Contributor` on Resource Group):**
   * In **Privileged Identity Management** > **Azure resources** > select your subscription (or Resource Group `rg-sc500-lab11-prod` from Lab 1.1; click **Discover resources** if your subscription is not listed yet).
   * Navigate to **Roles** > select **`Contributor`** > **Add assignments**.
   * **Select member(s):** Choose **`Rohan Verma`** > **Next**.
   * **Assignment type:** Select **`Eligible`** > **Assign**.

### Phase C: Simulate Just-in-Time (JIT) Elevation & Peer Approval

1. **Request Elevation as `Rohan Verma`:**
   * Open an InPrivate/Incognito browser window and sign in to `https://entra.microsoft.com` as **`Rohan Verma`**.
   * Navigate to **Identity governance** > **Privileged Identity Management** > **My roles** > **Microsoft Entra roles**.
   * Under **Eligible assignments**, locate **`Security Administrator`** and click **Activate**.
   * Complete the activation form:
     * **Duration:** `2` hours
     * **Ticket system:** `ServiceNow` | **Ticket number:** `CHG-2026-4091`
     * **Reason:** `Investigating conditional access sign-in anomaly per incident CHG-2026-4091`
   * Click **Activate**. Notice the status transitions to **`Pending approval`** (Rohan does *not* yet have Security Administrator permissions).
2. **Approve the Request as `Priya Sharma`:**
   * Open a second InPrivate browser profile and sign in to `https://entra.microsoft.com` as **`Priya Sharma`**.
   * Navigate to **Privileged Identity Management** > **Approve requests** > **Microsoft Entra roles**.
   * Check the box next to Rohan Verma's pending `Security Administrator` request > click **Approve**.
   * Enter **Justification:** `Verified change ticket CHG-2026-4091 and scope` > click **Confirm**.
3. **Verify Active Time-Bound Role & Audit Trail:**
   * Switch back to Rohan Verma's browser session, refresh **My roles** > **Active assignments**—`Security Administrator` is now **Active** with an exact expiration timestamp 2 hours ahead.
   * In your primary admin session, open **Privileged Identity Management** > **Microsoft Entra roles** > **Audit history** to verify that the eligible assignment, activation request, justification, ticket number, and peer approval are permanently recorded.

### Phase D: Configure an Automated Access Review for Privileged Roles

Even `Eligible` assignments accumulate over time as engineers change teams. Configure a recurring **Access Review** to force periodic re-certification.

1. In **Privileged Identity Management** > **Microsoft Entra roles** > **Access reviews** (under *Manage*) > **+ New**.
2. **Basics:**
   * **Review name:** `AR-Quarterly-SecurityAdministrators`
   * **Description:** `Quarterly recertification of Eligible and Active Security Administrators`
   * **Start date:** Today | **Frequency:** `Quarterly` | **Duration (in days):** `7` | **End:** `Never`
3. **Scope:**
   * **Review role membership:** Select **`Security Administrator`**.
   * **Assignment type:** `All assignments (Eligible and Active)`.
4. **Reviewers:**
   * **Select reviewers:** Choose **`Selected users or groups`** and pick **`Priya Sharma`** (or choose **`Members (self)`** if requiring engineers to self-justify ongoing need).
5. **Upon completion settings:**
   * **Auto apply results to resource:** **`Enable`** *(automatically revokes eligibility if a reviewer selects "Deny")*.
   * **If reviewers don't respond:** **`Remove access`** *(enforces fail-closed governance)*.
   * **Action to apply on denied guest users:** `Remove user's membership from the resource`.
6. Click **Create**.

---

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Microsoft Graph PowerShell** (`Microsoft.Graph.Identity.Governance`) scripts to create eligible assignments, inspect active vs. eligible schedules, trigger a programmatic PIM activation request, and create a PIM Access Review.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required Microsoft Graph Governance module if not already installed
# Install-Module Microsoft.Graph.Identity.Governance, Microsoft.Graph.Users -Scope CurrentUser -Force

Connect-MgGraph -Scopes @(
    "RoleManagement.ReadWrite.Directory",
    "RoleAssignmentSchedule.ReadWrite.Directory",
    "RoleEligibilitySchedule.ReadWrite.Directory",
    "AccessReview.ReadWrite.All",
    "User.Read.All"
)

# Retrieve Tenant Domain, Test Users, and Security Administrator Role Definition ID
$Domain       = (Get-MgDomain | Where-Object { $_.IsDefault -eq $true }).Id
$Rohan        = Get-MgUser -UserId "rohan.verma@$Domain"
$Priya        = Get-MgUser -UserId "priya.sharma@$Domain"
$SecAdminRole = Get-MgRoleManagementDirectoryRoleDefinition -Filter "displayName eq 'Security Administrator'"

Write-Host "Target Role: $($SecAdminRole.DisplayName) ($($SecAdminRole.Id))" -ForegroundColor Cyan
```

### 2️⃣ Create Time-Bound Eligible Role Assignment via Graph API

```powershell
# Schedule a 90-day Eligible Assignment for Rohan Verma on Security Administrator
$StartTime = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
$EndTime   = (Get-Date).AddDays(90).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

$EligibleParams = @{
    Action           = "AdminAssign"
    Justification    = "SC-500 Lab 2.1 Zero Standing Privilege baseline assignment"
    RoleDefinitionId = $SecAdminRole.Id
    DirectoryScopeId = "/"
    PrincipalId      = $Rohan.Id
    ScheduleInfo     = @{
        StartDateTime = $StartTime
        Expiration    = @{
            Type        = "AfterDateTime"
            EndDateTime = $EndTime
        }
    }
}

$EligibilityRequest = New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -BodyParameter $EligibleParams
Write-Host "Created Eligible Assignment Request ID: $($EligibilityRequest.Id) | Status: $($EligibilityRequest.Status)" -ForegroundColor Green
```

### 3️⃣ Audit Standing Active vs. Eligible Privileged Assignments

```powershell
# 1. List All Eligible Assignments
Write-Host "=== PIM Eligible Entra Role Assignments ===" -ForegroundColor Cyan
Get-MgRoleManagementDirectoryRoleEligibilityScheduleInstance |
    Select-Object PrincipalId, RoleDefinitionId, DirectoryScopeId, StartDateTime, EndDateTime |
    Format-Table -AutoSize

# 2. List All Currently Active Assignments (Standing vs. Activated JIT)
Write-Host "=== PIM Active Entra Role Assignments ===" -ForegroundColor Cyan
Get-MgRoleManagementDirectoryRoleAssignmentScheduleInstance |
    Select-Object PrincipalId, RoleDefinitionId, AssignmentType, DirectoryScopeId, StartDateTime, EndDateTime |
    Format-Table -AutoSize
```

### 4️⃣ Programmatic Self-Activation Request (When Executed as Eligible User)

```powershell
# Note: Run this snippet while authenticated to Connect-MgGraph as the Eligible User (Rohan Verma)
$SelfActivateParams = @{
    Action           = "SelfActivate"
    PrincipalId      = $Rohan.Id
    RoleDefinitionId = $SecAdminRole.Id
    DirectoryScopeId = "/"
    Justification    = "Investigating conditional access sign-in anomaly per CHG-2026-4091"
    TicketInfo       = @{
        TicketNumber = "CHG-2026-4091"
        TicketSystem = "ServiceNow"
    }
    ScheduleInfo     = @{
        StartDateTime = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")
        Expiration    = @{
            Type     = "AfterDuration"
            Duration = "PT2H" # ISO 8601 duration: 2 Hours
        }
    }
}

$Activation = New-MgRoleManagementDirectoryRoleAssignmentScheduleRequest -BodyParameter $SelfActivateParams
Write-Host "Activation Submitted! Status: $($Activation.Status)" -ForegroundColor Yellow
```

### 5️⃣ Create an Automated PIM Access Review via Graph PowerShell

```powershell
$ReviewStart = (Get-Date).ToUniversalTime().ToString("yyyy-MM-ddTHH:mm:ssZ")

$AccessReviewParams = @{
    DisplayName = "AR-Quarterly-SecurityAdministrators"
    DescriptionForAdmins    = "Quarterly recertification of Security Administrator assignments"
    DescriptionForReviewers = "Please verify whether this user still requires Security Administrator eligibility."
    Scope = @{
        "@odata.type"    = "#microsoft.graph.accessReviewQueryScope"
        Query            = "/v1.0/roleManagement/directory/roleEligibilityScheduleInstances?`$filter=roleDefinitionId eq '$($SecAdminRole.Id)'"
        QueryType        = "MicrosoftGraph"
    }
    Reviewers = @(
        @{
            Query     = "/v1.0/users/$($Priya.Id)"
            QueryType = "MicrosoftGraph"
        }
    )
    Settings = @{
        MailNotificationsEnabled        = $true
        ReminderNotificationsEnabled    = $true
        JustificationRequiredOnApproval = $true
        DefaultDecisionEnabled          = $true
        DefaultDecision                 = "Deny"
        InstanceDurationInDays          = 7
        AutoApplyDecisionsEnabled       = $true
        Recurrence = @{
            Pattern = @{
                Type     = "absoluteMonthly"
                Interval = 3
            }
            Range = @{
                Type      = "noEnd"
                StartDate = (Get-Date).ToString("yyyy-MM-dd")
            }
        }
    }
}

$Review = New-MgIdentityGovernanceAccessReviewDefinition -BodyParameter $AccessReviewParams
Write-Host "Created Access Review Definition: $($Review.DisplayName) ($($Review.Id))" -ForegroundColor Green
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Remove Access Review Definition
if ($Review) {
    Remove-MgIdentityGovernanceAccessReviewDefinition -AccessReviewScheduleDefinitionId $Review.Id
}

# Revoke Eligible Assignment for Rohan Verma
$RemoveEligibleParams = @{
    Action           = "AdminRemove"
    RoleDefinitionId = $SecAdminRole.Id
    DirectoryScopeId = "/"
    PrincipalId      = $Rohan.Id
    Justification    = "SC-500 Lab 2.1 post-lab cleanup"
}
New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -BodyParameter $RemoveEligibleParams | Out-Null

Write-Host "Lab 2.1 PIM assignments and Access Reviews cleaned up." -ForegroundColor Gray
```

---

## 💰 Cost-Saving Best Practices

1. **Assign Entra ID P2 Licenses Only to Privileged & Reviewed Identities:** Microsoft Entra ID P2 licenses are required for users who hold `Eligible` PIM roles, approve PIM requests, or participate in Access Reviews. You do **not** need to assign P2 licenses to standard non-privileged test users—saving scarce trial or paid seats.
2. **Zero Azure Compute Consumption:** All PIM role settings, JIT activations, approval workflows, and Access Reviews operate entirely in the Entra ID governance control plane at **\$0.00** Azure resource consumption cost.
3. **Complete All P2 Labs Within Your 30-Day Trial Window:** Group **Lab 1.2 (Conditional Access Risk Policies)**, **Lab 2.1 (PIM)**, and **Lab 3.4 (Entra Agent ID Governance)** within the same 30-day Entra ID P2 trial period so you never pay out-of-pocket licensing fees during exam preparation.

---

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Security Administrator Role Settings** showing `2 hours` max duration, `Azure MFA`, `Justification`, `Ticket info`, and `Priya Sharma` as Approver. | `![PIM Role Settings](./screenshots/01-pim-role-settings-approval.png)` |
| **2** | **Pending Approval State (`Rohan Verma`)** showing the JIT activation request queued in `Pending approval` status. | `![PIM Pending Approval](./screenshots/02-pim-pending-approval-request.png)` |
| **3** | **Approver Queue (`Priya Sharma`) & Active Assignment** showing approval confirmation and Rohan's time-bound `Active` expiration timestamp. | `![PIM Approved Active Role](./screenshots/03-pim-approved-active-role.png)` |
| **4** | **PIM Audit History & Access Review** showing the complete audit trail (`CHG-2026-4091`) and `AR-Quarterly-SecurityAdministrators` configured with auto-apply. | `![PIM Audit and Access Review](./screenshots/04-pim-audit-access-review.png)` |

---

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is Microsoft Entra Privileged Identity Management?](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
* 📖 [Microsoft Learn: Configure Microsoft Entra role settings in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
* 📖 [Microsoft Learn: Require approval to activate Microsoft Entra roles in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-require-approval-to-activate)
* 📖 [Microsoft Learn: Create an access review of Microsoft Entra roles in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-create-roles-and-resource-roles-review)
* 📖 [Microsoft Learn: PIM for Groups (Just-in-Time Group Membership)](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-for-groups)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

---

## 🎓 Key Takeaways from the Lab

* **Zero Standing Privilege (ZSP) Shrinks the Attack Window:** Converting standing `Active` assignments to `Eligible` ensures that even if an engineer's credentials are stolen while idle, the attacker cannot immediately exercise directory or subscription privileges without passing MFA, justification, and peer approval.
* **Never Convert Break-Glass Accounts to PIM Eligible:** Keep your two emergency break-glass accounts (`Lab 1.2`) as **permanent Active** `Global Administrators` excluded from PIM and Conditional Access—if PIM or MFA experiences an outage, emergency accounts must work immediately without elevation dependencies.
* **PIM for Groups Scales Multi-Role Elevation:** When an engineer needs simultaneous JIT access to multiple Entra roles and Azure RBAC roles (e.g., `Security Administrator` + `Key Vault Administrator` + `Contributor`), assign those roles to a **role-assignable security group** onboarded into **PIM for Groups** so one activation elevates the entire bundle cleanly.
* **Fail-Closed Access Reviews Prevent Privilege Creep:** Always enable **Auto apply results to resource** and set **If reviewers don't respond $\rightarrow$ Remove access** on privileged Access Reviews so uncertified permissions are automatically revoked rather than grandfathered in indefinitely.
