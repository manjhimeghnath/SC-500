# 🔑 Lab A3: End-to-End Data & Cryptographic Key Architecture
> *Architecting customer-managed encryption keys (CMK), cross-region and cross-subscription Azure Key Vault backup/restore constraints, Shared Access Signature (SAS) vs. Managed Identity controls, and Azure SQL / Microsoft Purview data protection.*

---

## 📋 Executive Summary

Protecting sensitive enterprise data requires more than default encryption at rest—it demands strong key lifecycle governance, controlled cross-boundary key portability, elimination of long-lived or overly permissive SAS tokens, and consistent data classification and protection across databases and data estates. In **Lab A3**, you will design and implement an **End-to-End Data & Cryptographic Key Architecture** across Azure Storage, Azure Key Vault, Azure SQL, and Microsoft Purview.

You will implement:
* **Customer-Managed Keys (CMK):** Key Vault keys (RSA/RSA-HSM) with rotation policies, soft-delete, and purge protection used to encrypt Azure Storage accounts and Azure SQL databases (Transparent Data Encryption with CMK).
* **Key Vault Backup & Restore Constraints:** Key Vault backup/restore mechanics, including same-subscription / same-geo or same-account/same-AAD-tenant constraints, HSM vs. software key rules, and key material generation or BYOK/HSM considerations when moving keys across regions or subscriptions.
* **SAS vs. Managed Identity Governance:** Replacing high-risk Shared Access Signatures (SAS) with **Microsoft Entra ID / Managed Identity** authentication, short-lived User Delegation SAS where external sharing is unavoidable, and disabling shared key / SAS access where policy requires.
* **SQL & Microsoft Purview Data Protection:** Combining Azure SQL security controls (TDE with CMK, Dynamic Data Masking, auditing/threat protection) with **Microsoft Purview** data discovery, sensitivity labels, and classification policies.

---

## ✅ Prerequisites

Before starting the lab, ensure you have the following in place:

1. **Azure Subscription & Permissions:**
   * Active Azure subscription with **Owner** or **User Access Administrator + Key Vault Administrator + Storage Account Contributor + SQL DB Contributor** roles on the lab resource group.
   * Resource providers registered: `Microsoft.KeyVault`, `Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.Purview`.
2. **Workstation & Tooling:**
   * **Azure PowerShell (`Az` module)** installed (`Az.Accounts`, `Az.Resources`, `Az.KeyVault`, `Az.Storage`, `Az.Sql`).
   * **Git** for committing the lab guide and evidence to your repository.
3. **Microsoft Purview & Licensing Notes:**
   * Access to a **Microsoft Purview** account (or Purview compliance/sensitivity label capabilities aligned with your tenant licensing) to map data classification and sensitivity labeling onto storage/SQL assets.
4. **Naming & Region Plan:**
   * Dedicated prefix (for example, `lba3`), primary region (e.g., `centralindia` or `northeurope`), and secondary/comparison region for testing key vault and regional constraints.
   * Globally unique lowercase names for the **Azure Key Vault** (`kv-lba3-...`), **Storage Account** (`stlba3...`), and **Azure SQL Logical Server** (`sql-lba3-...`).

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence via the **Azure Portal** (using the Automation section below for scripted provisioning).

### Step 1: Create Resource Group & Customer-Managed Key Vault
1. Create a resource group (for example, `rg-laba3-dataprot`) in your primary Azure region.
2. Create an **Azure Key Vault** (`kv-lba3-<suffix>`) with:
   * **Soft-delete** enabled and **Purge protection** enabled (required for CMK scenarios so keys cannot be accidentally purged before data is decrypted or re-keyed).
   * **RBAC authorization** enabled (`EnableRbacAuthorization`) rather than legacy access policies where feasible.
3. Assign yourself **Key Vault Administrator** (or **Key Vault Crypto Officer** for key creation/rotation) at the Key Vault scope.
4. Generate an **RSA** encryption key (`cmk-storage-sql-key`, e.g., RSA `3072`) and configure a **Key rotation policy** (for example, automatic rotation reminder or rotation interval).

### Step 2: Configure CMK Encryption on Azure Storage & Azure SQL
1. Create an **Azure Storage Account** (`stlba3<suffix>`, StorageV2, LRS/ZRS) with a **System-assigned Managed Identity** enabled.
2. Grant the Storage Account's Managed Identity **Key Vault Crypto Service Encryption User** on the Key Vault, then configure **Encryption -> Customer-managed key (CMK)** pointing to `cmk-storage-sql-key`.
3. Provision an **Azure SQL Logical Server** (`sql-lba3-<suffix>`) and a sample database (`sqldb-lba3-app`), assign a **System-assigned Managed Identity** to the SQL Server, and grant it **Key Vault Crypto Service Encryption User** (plus **Key Vault Crypto Officer** if Key Vault manages TDE key rotation).
4. Configure **Transparent Data Encryption (TDE)** on the Azure SQL Server/database to use the **Customer-managed key** (`cmk-storage-sql-key`) instead of the service-managed key.

### Step 3: Validate Key Vault Backup, Restore & Cross-Boundary Constraints
1. Export a backup blob of `cmk-storage-sql-key` from the Key Vault (`Backup-AzKeyVaultKey`).
2. Test restoring the key within the **same Key Vault** (or verify restore constraints):
   * Note that Key Vault key/secret/certificate backups can only be restored into a Key Vault within the **same Microsoft Entra tenant** and **same Azure geography / subscription boundaries** supported by the service—you cannot arbitrarily restore a backup from one Azure geography into a completely different geography or across unrelated tenants.
   * Also verify key type compatibility (for example, Premium HSM keys require a Premium/Managed HSM vault target, and rotation/versioning behavior affects how existing encrypted resources reference key versions).
3. Document what succeeds, what is blocked by boundary/SKU rules, and how cross-region or multi-subscription architectures should provision separate vaults/keys or governed replication instead of relying on ad-hoc backup/restore across incompatible boundaries.

### Step 4: Enforce Managed Identity Over SAS Tokens on Storage
1. Compare **Shared Access Signatures (SAS)** (account SAS or service SAS signed with storage account keys) against **Microsoft Entra ID / Managed Identity** and **User Delegation SAS**:
   * Standard account/service SAS tokens tied to account keys carry broad scope, lack granular Entra conditional access/identity auditing, and remain valid until expiration unless keys are regenerated (which breaks other consumers).
   * **Managed Identity** provides identity-based RBAC (such as *Storage Blob Data Reader* / *Storage Blob Data Contributor*), automatic credential rotation, and full Entra sign-in/audit logs.
   * When external/time-bound sharing is required, prefer **User Delegation SAS** issued via Entra ID credentials rather than account-key SAS.
2. Disable **Allow shared key access** (`AllowSharedKeyAccess = $false`) on your test storage account (where workloads support Entra auth) to block account-key and key-based SAS access, and test access using Entra RBAC / Managed Identity.

### Step 5: Integrate SQL Data Protection & Microsoft Purview Governance
1. On your Azure SQL database (`sqldb-lba3-app`), configure:
   * **Dynamic Data Masking** on sensitive columns (such as email or national/financial identifiers) to mask output for non-privileged readers.
   * **Microsoft Defender for SQL / Auditing** to log queries and access patterns.
2. In **Microsoft Purview** (Microsoft Purview portal / governance portal):
   * Register and scan your Azure SQL and/or Azure Storage data sources to map sensitive assets and built-in/custom **classifications**.
   * Align **sensitivity labels** (e.g., *Confidential*, *Highly Confidential*) with data protection policies so sensitive data discovery and labeling stay consistent across storage, SQL, and collaboration/office workloads.

### Step 6: Verify End-to-End Encryption, Auth & Governance Controls
1. Confirm Storage encryption shows **Customer-managed key** and SQL TDE shows **Customer-managed key** status.
2. Confirm key-based SAS / shared key requests fail when `AllowSharedKeyAccess` is disabled, while authenticated Entra/Managed Identity requests succeed.
3. Verify Purview scan/classification results and SQL masking behavior against test queries.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script provisions the core Key Vault, CMK-enabled Storage Account, Azure SQL server/database with CMK TDE, and key backup workflow using the `Az` module. Adjust parameters before running.

```powershell
#Requires -Modules Az.Accounts, Az.Resources, Az.KeyVault, Az.Storage, Az.Sql

[CmdletBinding()]
param (
    [string]$Location = "centralindia",
    [string]$ResourceGroupName = "rg-laba3-dataprot",
    [string]$Prefix = "lba3",
    [Parameter(Mandatory = $true)]
    [string]$SqlAdminUser,
    [Parameter(Mandatory = $true)]
    [SecureString]$SqlAdminPassword
)

$ErrorActionPreference = "Stop"
$suffix = Get-Random -Minimum 1000 -Maximum 9999
$kvName = "kv-$Prefix-$suffix"
$stName = "st$Prefix$suffix"
$sqlServerName = "sql-$Prefix-$suffix"
$sqlDbName = "sqldb-$Prefix-app"
$keyName = "cmk-storage-sql-key"

# --- Step 1: Resource Group & Key Vault with Soft-Delete + Purge Protection ---
Write-Host "[1/5] Creating Resource Group and Key Vault ($kvName)..." -ForegroundColor Cyan
$rg = New-AzResourceGroup -Name $ResourceGroupName -Location $Location -Force

$kv = New-AzKeyVault `
    -Name $kvName `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -Sku Standard `
    -EnableRbacAuthorization `
    -EnableSoftDelete `
    -SoftDeleteRetentionInDays 90 `
    -EnablePurgeProtection

$currentUser = Get-AzContext
if ($currentUser.Account.Id) {
    $signedInUser = Get-AzADUser -UserPrincipalName $currentUser.Account.Id -ErrorAction SilentlyContinue
    if ($signedInUser) {
        New-AzRoleAssignment `
            -ObjectId $signedInUser.Id `
            -RoleDefinitionName "Key Vault Crypto Officer" `
            -Scope $kv.ResourceId -ErrorAction SilentlyContinue | Out-Null
    }
}

Start-Sleep -Seconds 15
$key = Add-AzKeyVaultKey -VaultName $kvName -Name$keyName -Destination Software -KeyType RSA -KeySize 3072

# --- Step 2: Storage Account with System-Assigned Managed Identity & CMK ---
Write-Host "[2/5] Creating Storage Account ($stName) with Managed Identity and CMK..." -ForegroundColor Cyan
$st = New-AzStorageAccount `
    -ResourceGroupName $ResourceGroupName `
    -Name $stName `
    -Location $Location `
    -SkuName Standard_LRS `
    -Kind StorageV2 `
    -IdentityType SystemAssigned `
    -MinimumTlsVersion TLS1_2

$stPrincipalId = $st.Identity.PrincipalId
New-AzRoleAssignment `
    -ObjectId $stPrincipalId `
    -RoleDefinitionName "Key Vault Crypto Service Encryption User" `
    -Scope $kv.ResourceId | Out-Null

Start-Sleep -Seconds 15
Set-AzStorageAccount `
    -ResourceGroupName $ResourceGroupName `
    -Name $stName `
    -KeyVaultName $kvName `
    -KeyName $keyName `
    -KeyVersion $key.Version | Out-Null

# --- Step 3: Key Vault Key Backup Constraint Demonstration ---
Write-Host "[3/5] Backing up Key Vault key to local file..." -ForegroundColor Cyan
$backupPath = Join-Path -Path $env:TEMP -ChildPath "$keyName-backup.blob"
Backup-AzKeyVaultKey -VaultName $kvName -Name $keyName -OutputFile $backupPath | Out-Null
Write-Host "Key backup saved to: $backupPath (Note: Restore is restricted to compatible tenant/geography/SKU boundaries)" -ForegroundColor Yellow

# --- Step 4: Enforce Entra / Managed Identity Over Shared Key Access ---
Write-Host "[4/5] Disabling Shared Key access on Storage Account to enforce Entra/MI auth..." -ForegroundColor Cyan
Set-AzStorageAccount `
    -ResourceGroupName $ResourceGroupName `
    -Name $stName `
    -AllowSharedKeyAccess $false | Out-Null

# --- Step 5: Azure SQL Server & Database with CMK TDE ---
Write-Host "[5/5] Creating Azure SQL Server ($sqlServerName) and Database ($sqlDbName) with CMK TDE..." -ForegroundColor Cyan
$sqlServer = New-AzSqlServer `
    -ResourceGroupName $ResourceGroupName `
    -ServerName $sqlServerName `
    -Location $Location `
    -SqlAdministratorCredentials (New-Object System.Management.Automation.PSCredential ($SqlAdminUser,$SqlAdminPassword)) `
    -AssignIdentity

New-AzRoleAssignment `
    -ObjectId $sqlServer.Identity.PrincipalId `
    -RoleDefinitionName "Key Vault Crypto Service Encryption User" `
    -Scope $kv.ResourceId | Out-Null

Start-Sleep -Seconds 15
Add-AzSqlServerKeyVaultKey -ResourceGroupName $ResourceGroupName -ServerName $sqlServerName -KeyId$key.Id | Out-Null
Set-AzSqlServerTransparentDataEncryptionProtector `
    -ResourceGroupName $ResourceGroupName `
    -ServerName $sqlServerName `
    -Type CustomerManagedKey `
    -KeyId $key.Id | Out-Null

New-AzSqlDatabase `
    -ResourceGroupName $ResourceGroupName `
    -ServerName $sqlServerName `
    -DatabaseName $sqlDbName `
    -Edition GeneralPurpose `
    -ComputeModel Serverless `
    -Family Gen5 `
    -Capacity 2 `
    -AutoPauseDelayInMinutes 60 | Out-Null

Write-Host "Lab A3 infrastructure provisioning complete." -ForegroundColor Green
```

---

## 💰 Best Practices for Saving Lab Costs

* **Delete the Resource Group Immediately After Testing:** Azure SQL databases (even serverless) and Key Vaults/storage can accumulate charges if left idle; delete `rg-laba3-dataprot` once evidence is captured.
* **Use Serverless / Low-Tier Compute for Azure SQL Labs:** Choose a small serverless or Basic/S0 test database with auto-pause enabled for short lab runs, and pause/delete promptly after validation.
* **Avoid Unnecessary HSM / Multi-Region Replicas in Labs:** Standard Key Vault keys and `LRS` storage satisfy CMK and TDE lab mechanics at a fraction of Premium HSM or geo-redundant costs.
* **Clean Up Local Key Backup Files:** Remove temporary `.blob` key backup files from your workstation (`$env:TEMP`) after completing the backup/restore test.
* **Configure Cost Alerts:** Set a subscription or resource group budget alert (e.g., `$5` USD) before provisioning resources.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-keyvault-cmk.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1** | Key Vault with Soft-Delete, Purge Protection, RBAC enabled, and RSA CMK key | `![Key Vault CMK Settings](./screenshots/01-keyvault-cmk.png)` |
| **Step 2** | Storage Account CMK encryption status and Azure SQL TDE protector set to Customer-managed key | `![Storage CMK and SQL TDE](./screenshots/02-storage-sql-cmk.png)` |
| **Step 3** | Key backup command output and documentation of Key Vault restore/boundary constraints | `![Key Vault Backup Constraints](./screenshots/03-kv-backup-constraints.png)` |
| **Step 4** | Storage Account with Shared Key access disabled and Entra RBAC / Managed Identity verification | `![Managed Identity vs SAS](./screenshots/04-mi-over-sas.png)` |
| **Step 5–6** | SQL dynamic data masking / auditing and Microsoft Purview data asset / sensitivity label view | `![SQL Protection and Purview](./screenshots/05-sql-purview-governance.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. CMK, Storage, SQL & Microsoft Purview Architecture

```mermaid
flowchart TB
    subgraph KEY_MGMT [Key Management and Governance]
        KV["Azure Key Vault - Soft-Delete, Purge Protection, RBAC"]
        CMK["CMK RSA Key and Rotation Policy"]
        PURVIEW["Microsoft Purview - Discovery, Classification, Sensitivity Labels"]
    end

    subgraph DATA_TIER [Protected Data Stores]
        STG["Azure Storage - CMK Encrypted, Shared Key Disabled"]
        SQL["Azure SQL Database - TDE with CMK, Masking, Auditing"]
    end

    subgraph ACCESS [Identity and Access Path]
        MI["Managed Identities and Entra RBAC"]
        SAS_RISK["Legacy Account SAS - Avoid / Replace with MI or User Delegation"]
    end

    KV --> CMK
    CMK -.->|"Encrypts blobs / CMK"| STG
    CMK -.->|"TDE protector key"| SQL
    MI -->|"Authenticates with Entra ID"| STG
    MI -->|"Authenticates with Entra ID"| SQL
    SAS_RISK -.->|"Blocked when Shared Key disabled"| STG
    PURVIEW -.->|"Scans and classifies assets"| STG
    PURVIEW -.->|"Scans and classifies assets"| SQL
```

### 2. Data Access & Key Authorization Flow

```mermaid
sequenceDiagram
    participant App as Workload with Managed Identity
    participant Entra as Microsoft Entra ID
    participant Data as Azure Storage or Azure SQL
    participant KV as Azure Key Vault

    App->>Entra: Request Entra token for Storage or SQL resource
    Entra-->>App: Issue scoped access token
    App->>Data: Connect using Entra token (no account key / static SAS)
    Data->>KV: Resolve / use CMK via Managed Identity + RBAC
    KV-->>Data: Authorize cryptographic operation
    Data-->>App: Return authorized / masked data response
```

---

## 🔗 Reference Links & Further Reading

* **Azure Storage Encryption with Customer-Managed Keys:** [Microsoft Learn — Customer-managed keys for Azure Storage encryption](https://learn.microsoft.com/azure/storage/common/customer-managed-keys-overview)
* **Azure Key Vault Backup and Restore:** [Microsoft Learn — Backup and restore an Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/backup-restore)
* **Azure SQL Transparent Data Encryption (TDE) with CMK:** [Microsoft Learn — Transparent data encryption with customer-managed key](https://learn.microsoft.com/azure/sql-database/transparent-data-encryption-byok-overview)
* **Authorize Access to Blobs with Microsoft Entra ID:** [Microsoft Learn — Authorize access to blobs using Microsoft Entra ID](https://learn.microsoft.com/azure/storage/blobs/authorize-access-azure-active-directory)
* **Microsoft Purview Data Governance & Classification:** [Microsoft Learn — What is Microsoft Purview?](https://learn.microsoft.com/purview/purview-overview)

---

## 🎯 Takeaways from the Lab

1. **CMK Gives You Control, Not a Free Pass on Lifecycle Hygiene:** Customer-managed keys let you govern key rotation and revoke access via RBAC/purge protection, but losing keys or misconfiguring permissions can lock out data—always plan key lifecycles and recovery carefully.
2. **Understand Backup/Restore & Cross-Boundary Limits Early:** Key Vault backups are bound by tenant, geography, and SKU/HSM rules; design multi-region and multi-subscription key strategies intentionally rather than assuming unrestricted cross-boundary restores.
3. **Prefer Managed Identity Over SAS Tokens:** Identity-based access with Entra ID and Managed Identities provides stronger auditing, centralized policy enforcement, and lower credential sprawl than shared-key SAS tokens.
4. **Pair Encryption with Data Classification:** Encryption protects storage and files at rest, while **SQL masking/auditing** and **Microsoft Purview** help you know *where* sensitive data lives and enforce consistent governance across the estate.
