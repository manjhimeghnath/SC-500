<div align="center">

# 🛡️ Lab 2.4 — Azure SQL & Database Security

### *Audit everything, encrypt with your own key, and let Defender watch the door.*

![Azure SQL](https://img.shields.io/badge/Azure_SQL-0078D4?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Defender](https://img.shields.io/badge/Defender_for_Databases-D13438?style=for-the-badge&logo=microsoftazure&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-Az_Module-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-F2C811?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-~2_hours-00B7C3?style=for-the-badge)
![Cost](https://img.shields.io/badge/Est._Cost-low_if_cleaned_up_same_day-107C10?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [📝 Executive Summary](#-executive-summary)
2. [✅ Prerequisites](#-prerequisites)
3. [🗺️ Architecture & Diagrams](#️-architecture--diagrams)
4. [🧪 Lab Walkthrough (Step-by-Step)](#-lab-walkthrough-step-by-step)
5. [⚙️ Automation — PowerShell Snippets](#️-automation--powershell-snippets)
6. [💰 Best Practices for Saving Lab Costs](#-best-practices-for-saving-lab-costs)
7. [📸 Evidence & Screenshots](#-evidence--screenshots)
8. [📚 Further Reading & Resources](#-further-reading--resources)
9. [🎯 Take-Aways](#-take-aways)

---

## 📝 Executive Summary

| | |
|---|---|
| 🎯 **Objective** | Harden an Azure SQL Database across the three classic data-security layers: **detect & record** (auditing), **protect at rest** (TDE with a customer-managed key) and **detect threats** (Microsoft Defender for Databases). |
| 🧱 **Resources** | Azure SQL logical server + Basic database · Storage account and Log Analytics workspace (audit sinks) · Key Vault (RBAC, purge-protected) · User-assigned managed identity |
| 🔍 **Auditing** | Server-level auditing to **Blob Storage** (long-term evidence) and **Log Analytics** (KQL investigation) |
| 🔑 **Encryption** | Verify default **service-managed TDE**, then rotate the TDE protector to an **RSA key in Azure Key Vault (BYOK / CMK)** using a managed identity |
| 🚨 **Threat protection** | Enable **Defender for Azure SQL Databases** (part of *Defender for Databases*) and trigger test alerts |
| 🔎 **What you prove** | (1) Logins and queries are recorded, (2) the database encryptor is your Key Vault key, (3) Defender is enabled and surfaces alerts. |

> [!IMPORTANT]
> **Why this matters:** Compliance frameworks (PCI DSS, ISO 27001, HIPAA, SOC 2, GDPR) all ask the same questions: *Who accessed the data? Is it encrypted, and who controls the key? Would you notice an attack?* This lab produces evidence for all three.

**Learning outcomes**

- 🔹 Configure server-level auditing with multiple destinations and query the results with KQL.
- 🔹 Explain the TDE key hierarchy (DEK vs TDE protector) and the trade-offs of service-managed keys vs CMK.
- 🔹 Configure CMK TDE with a user-assigned managed identity and Azure RBAC on Key Vault.
- 🔹 Enable Defender for SQL threat detection and trigger/inspect alerts safely.
- 🔹 Understand key-revocation behaviour and clean up purge-protected resources correctly.

---

## ✅ Prerequisites

| # | Requirement | Details |
|---|---|---|
| 1 | ☁️ **Azure subscription** | A **sandbox / lab** subscription. Roles: *Owner* (or Contributor + User Access Administrator) on the resource group; *Security Admin* if you enable the subscription-level Defender plan |
| 2 | 💻 **Shell** | [Azure Cloud Shell (PowerShell)](https://shell.azure.com) *(recommended)* or PowerShell 7.4+ |
| 3 | 📦 **Modules (local only)** | `Az.Accounts`, `Az.Resources`, `Az.Sql`, `Az.Storage`, `Az.KeyVault`, `Az.ManagedServiceIdentity`, `Az.OperationalInsights`, `Az.Security`, and `SqlServer` (for `Invoke-Sqlcmd`) |
| 4 | 🔑 **Resource providers** | `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.Storage`, `Microsoft.OperationalInsights`, `Microsoft.ManagedIdentity`, `Microsoft.Security`, `Microsoft.Insights` |
| 5 | 🌍 **Region** | Example uses `westeurope`. Change `$location` if SQL provisioning is restricted for your subscription |
| 6 | 🌐 **Outbound connectivity** | Your shell's public IP must be able to reach `*.database.windows.net:1433` (the lab adds a temporary SQL firewall rule for it) |
| 7 | 🧠 **Knowledge** | Basic T-SQL, Azure RBAC and Key Vault concepts |

> [!WARNING]
> **Defender for Databases is a paid plan** (billed per protected server, prorated), and **Key Vault with purge protection cannot be purged** until its retention period ends. Read the [cost section](#-best-practices-for-saving-lab-costs) before you start, and use a throw-away subscription.

---

## 🗺️ Architecture & Diagrams

### 1️⃣ Target architecture

```mermaid
flowchart LR
    ADM["👩‍💻 Admin / Cloud Shell<br/>temporary SQL firewall rule"]

    subgraph SQLSRV["🛢️ Azure SQL logical server"]
        DB[("📦 SQL Database<br/>dbo.Customers")]
        AUD["📝 Server auditing"]
        TDE["🔐 TDE protector"]
        MI["🪪 User-assigned<br/>managed identity"]
    end

    ST[("🗄️ Storage account<br/>container sqldbauditlogs")]
    LAW[("📊 Log Analytics<br/>SQLSecurityAuditEvents")]
    KV["🔑 Key Vault<br/>RSA key, purge protection ON"]
    MDC["🚨 Microsoft Defender for Cloud<br/>Defender for Databases"]

    ADM -->|T-SQL 1433| DB
    AUD --> ST
    AUD --> LAW
    TDE -->|wrap / unwrap DEK| KV
    MI -->|Crypto Service Encryption User| KV
    SQLSRV -.->|threat detection| MDC
    MDC -->|Security alerts| ADM
```

### 2️⃣ TDE key hierarchy (service-managed vs customer-managed)

```mermaid
flowchart TB
    subgraph SM["🟦 Service-managed TDE default"]
        SMK["🔒 Service-managed certificate<br/>managed by Microsoft"]
    end
    subgraph CM["🟩 Customer-managed TDE BYOK"]
        CMK["🔑 RSA key in Azure Key Vault<br/>TDE protector under your control"]
    end
    DEK["🗝️ Database Encryption Key DEK<br/>AES-256, stored in DB boot record"]
    DATA[("💾 Data files, logs,<br/>backups, tempdb")]

    SMK -->|protects| DEK
    CMK -->|protects| DEK
    DEK -->|encrypts| DATA
    style CM fill:#E6F4EA,stroke:#107C10
    style SM fill:#E7F1FB,stroke:#0078D4
```

### 3️⃣ Sequence — CMK access and key revocation

```mermaid
sequenceDiagram
    autonumber
    participant SQL as 🛢️ Azure SQL
    participant MI as 🪪 Managed identity
    participant AAD as 🔵 Microsoft Entra ID
    participant KV as 🔑 Key Vault

    SQL->>MI: Use primary user-assigned identity
    MI->>AAD: Request token for vault.azure.net
    AAD-->>MI: Access token
    SQL->>KV: wrapKey / unwrapKey (DEK) with token
    KV-->>SQL: Wrapped / unwrapped DEK
    Note over SQL,KV: Normal operation: DB online
    KV--xSQL: Key disabled, deleted or role removed
    Note over SQL: Database becomes Inaccessible after a delay
    KV-->>SQL: Key restored, DB access recovers
```

### 4️⃣ Lab execution flow

```mermaid
flowchart TD
    A["Step 0<br/>Variables"] --> B["Step 1<br/>RG, Storage, Log Analytics,<br/>managed identity"]
    B --> C["Step 2<br/>SQL server, DB,<br/>sample data"]
    C --> D["Step 3<br/>Enable auditing"]
    D --> E["Step 4<br/>Generate and query audit events"]
    E --> F["Step 5<br/>Verify service-managed TDE"]
    F --> G["Step 6<br/>Key Vault, key, RBAC"]
    G --> H["Step 7<br/>Switch to CMK TDE"]
    H --> I["Step 8<br/>Enable Defender for SQL"]
    I --> J["Step 9<br/>Simulate threats, view alerts"]
    J --> K["Step 10 optional<br/>Key revocation drill"]
    K --> L["Step 11<br/>Clean up"]
    style D fill:#0078D4,color:#fff
    style H fill:#107C10,color:#fff
    style I fill:#D13438,color:#fff
```

### 5️⃣ Service-managed key vs customer-managed key

| Aspect | 🟦 Service-managed TDE | 🟩 Customer-managed TDE (BYOK) |
|---|---|---|
| Enabled by default | ✅ Yes | ❌ You configure it |
| Who owns the protector | Microsoft | **You** (Key Vault / Managed HSM) |
| Key rotation & lifecycle | Automatic | Your responsibility (auto-rotation available) |
| Separation of duties (DBA vs key owner) | ❌ | ✅ |
| Can you revoke access to the data? | ❌ | ✅ (by disabling/removing the key) |
| Operational risk | Low | Higher: lost or deleted key = **inaccessible data** |
| Typical driver | General workloads | Regulatory / contractual key-control requirements |

---

## 🧪 Lab Walkthrough (Step-by-Step)

> [!NOTE]
> Each step lists the **portal path** and the **expected result**. The matching PowerShell for every step is in the [Automation section](#️-automation--powershell-snippets) under the same step number.

### Step 0 — Prepare the environment
1. Open **Azure Cloud Shell → PowerShell** and select the lab subscription.
2. Define naming variables (random suffix for global uniqueness) and capture the SQL admin credential.
- ✅ *Expected:* `Get-AzContext` shows the correct subscription.

### Step 1 — Foundation: resource group, audit sinks, managed identity
1. Create resource group `rg-lab24-sqlsec`.
2. Create a **Storage account** (Standard LRS) for audit logs and a **Log Analytics workspace**.
3. Create a **user-assigned managed identity** `id-sql-tde` (used later by SQL to reach Key Vault).
- ✅ *Expected:* Four resources in the resource group.

### Step 2 — Deploy Azure SQL and sample data
1. **Create → SQL Database** (server with SQL authentication, Basic tier, min TLS 1.2).
2. Under the server **Identity**, attach `id-sql-tde` as the **primary** user-assigned identity.
3. **Networking:** add a temporary firewall rule for your client IP.
4. Create `dbo.Customers` and insert a few **fictitious** rows.
> [!TIP]
> Use obviously fake data only. Never load real personal data into a lab database.
- ✅ *Expected:* `SELECT COUNT(*) FROM dbo.Customers` returns 3.

### Step 3 — Enable auditing
1. SQL server → **Security → Auditing → Enable Azure SQL Auditing**.
2. Destinations: **Storage** (retention 7 days) and **Log Analytics**.
3. Audit action groups: `BATCH_COMPLETED_GROUP`, `SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP`, `FAILED_DATABASE_AUTHENTICATION_GROUP`.
- ✅ *Expected:* Auditing state **On** at server level (inherited by all databases).

### Step 4 — Generate and review audit events
1. Run a few successful queries and **one deliberately failed login**.
2. In **Log Analytics → Logs**, query `AzureDiagnostics` for `SQLSecurityAuditEvents`; confirm the failed login and your statements appear.
3. In the storage account, confirm blobs exist in `sqldbauditlogs` (`.xel` files).
> [!NOTE]
> Audit ingestion is not instant. Allow several minutes before concluding that nothing was logged.
- ✅ *Expected:* Rows with `succeeded_s = true/false`, your client IP and the SQL statements.

### Step 5 — Verify default TDE (service-managed key)
1. Database → **Security → Data encryption** → TDE **On**, key = *Service-managed key*.
2. Confirm with T-SQL (`sys.databases.is_encrypted`, `sys.dm_database_encryption_keys`).
- ✅ *Expected:* `is_encrypted = 1`, `encryption_state = 3` (encrypted).

### Step 6 — Build the Key Vault and encryption key
1. Create a Key Vault with **Azure RBAC**, **soft delete** and **purge protection** (mandatory for CMK TDE).
2. Grant **yourself** *Key Vault Crypto Officer* and create an **RSA 2048** key.
3. Grant the managed identity `id-sql-tde` the role **Key Vault Crypto Service Encryption User** on the vault.
- ✅ *Expected:* Key visible with a version URI; role assignments listed under *Access control (IAM)*.

### Step 7 — Switch TDE to a customer-managed key
1. SQL server → **Security → Data encryption → Customer-managed key** → select the vault and key.
2. Confirm that the **identity** used is `id-sql-tde`, then **Save**.
3. Re-run the T-SQL check from Step 5.
- ✅ *Expected:* TDE protector type **AzureKeyVault**, key name shown; DEK now reports an **asymmetric key** encryptor.

### Step 8 — Enable Defender for Databases (Azure SQL)
1. SQL server → **Security → Microsoft Defender for Cloud → Enable Microsoft Defender for SQL** *(server scope)*.
2. *Alternative:* **Defender for Cloud → Environment settings → subscription → Databases → On** (subscription-wide, affects every server).
3. Configure alert e-mail recipients (optional).
- ✅ *Expected:* Defender status **Enabled** for the server.

### Step 9 — Trigger and view threat alerts
1. **Guaranteed demo:** *Defender for Cloud → Security alerts → Sample alerts* → pick the subscription and the **Databases** plan.
2. **Real detections:** run the simulated failed-login burst and error-based injection probes from the automation section against *your own* lab DB.
3. Open **Security alerts** and review severity, entity, MITRE tactic and recommended actions.
> [!NOTE]
> Defender detections are behavioural/ML-based and **may not fire for every simulation**, or may take a while. Sample alerts are the reliable way to demonstrate the experience.
- ✅ *Expected:* At least one SQL-related alert (sample or real).

### Step 10 — (Optional) Key revocation drill
1. Disable the Key Vault key and watch the database state change to **Inaccessible**.
2. Re-enable the key and confirm recovery.
> [!CAUTION]
> This makes **every database on the server** unreachable until the key is restored, and recovery time varies. Do it only in this throw-away lab.
- ✅ *Expected:* You experience first-hand why key custody equals data availability.

### Step 11 — Clean up
Disable Defender (if you enabled the subscription plan), delete the resource group and understand that the **purge-protected vault name stays reserved** until retention expires.

---

## ⚙️ Automation — PowerShell Snippets

> [!TIP]
> Run the blocks **in order** within one Cloud Shell session so the variables persist. Each block maps to the step number above.

### Step 0 — Login and variables

```powershell
# Not required in Cloud Shell
Connect-AzAccount
Set-AzContext -Subscription "<your-subscription-id-or-name>"

# Register providers (safe to re-run)
"Microsoft.Sql","Microsoft.KeyVault","Microsoft.Storage","Microsoft.OperationalInsights",
"Microsoft.ManagedIdentity","Microsoft.Security","Microsoft.Insights" |
    ForEach-Object { Register-AzResourceProvider -ProviderNamespace $_ | Out-Null }

# Variables
$suffix   = Get-Random -Minimum 1000 -Maximum 9999
$location = "westeurope"
$rg       = "rg-lab24-sqlsec"

$sqlName  = "sql-lab24-$suffix"
$dbName   = "sqldb-lab24"
$saName   = "stlab24aud$suffix"          # 3-24 chars, lowercase/numbers
$lawName  = "law-lab24-$suffix"
$uamiName = "id-sql-tde"
$kvName   = "kv-lab24-$suffix"           # 3-24 chars
$keyName  = "tde-protector"

# SQL admin credential (do NOT use names like admin, sa, root)
$cred = Get-Credential -Message "SQL admin username/password (min 12 chars, complex)"
$sqlUser = $cred.UserName
$sqlPass = $cred.GetNetworkCredential().Password

$tags = @{ lab = "2.4"; purpose = "sql-security"; owner = $env:USER }

# SqlServer module provides Invoke-Sqlcmd
if (-not (Get-Module -ListAvailable -Name SqlServer)) {
    Install-Module SqlServer -Scope CurrentUser -Force -AllowClobber
}
Import-Module SqlServer
```

### Step 1 — Resource group, audit sinks and managed identity

```powershell
New-AzResourceGroup -Name $rg -Location $location -Tag $tags | Out-Null

# Storage account for audit logs
$sa = New-AzStorageAccount -ResourceGroupName $rg -Name $saName -Location $location `
        -SkuName Standard_LRS -Kind StorageV2 -MinimumTlsVersion TLS1_2 `
        -AllowBlobPublicAccess $false -Tag $tags

# Log Analytics workspace
$law = New-AzOperationalInsightsWorkspace -ResourceGroupName $rg -Name $lawName `
        -Location $location -Sku "PerGB2018" -RetentionInDays 30 -Tag $tags

# User-assigned managed identity used by SQL to access Key Vault
$uami = New-AzUserAssignedIdentity -ResourceGroupName $rg -Name $uamiName -Location $location
```

### Step 2 — SQL server, database, firewall rule and sample data

```powershell
# Logical server with the user-assigned identity as primary identity
New-AzSqlServer -ResourceGroupName $rg -ServerName $sqlName -Location $location `
    -SqlAdministratorCredentials $cred -MinimalTlsVersion "1.2" `
    -IdentityType "UserAssigned" -UserAssignedIdentityId $uami.Id `
    -PrimaryUserAssignedIdentityId $uami.Id -Tags $tags | Out-Null

New-AzSqlDatabase -ResourceGroupName $rg -ServerName $sqlName -DatabaseName $dbName `
    -Edition "Basic" -RequestedServiceObjectiveName "Basic" | Out-Null

# Temporary firewall rule for THIS shell's public IP (Cloud Shell IP can change between sessions)
$myIp = (Invoke-RestMethod -Uri "https://api.ipify.org").Trim()
New-AzSqlServerFirewallRule -ResourceGroupName $rg -ServerName $sqlName `
    -FirewallRuleName "lab-client-ip" -StartIpAddress $myIp -EndIpAddress $myIp | Out-Null
Start-Sleep -Seconds 30   # allow the rule to propagate

$fqdn = "$sqlName.database.windows.net"

# Sample (fictitious) data
$seed = @"
IF OBJECT_ID('dbo.Customers') IS NULL
CREATE TABLE dbo.Customers (
    CustomerId INT IDENTITY(1,1) PRIMARY KEY,
    FullName   NVARCHAR(100) NOT NULL,
    Email      NVARCHAR(150) NOT NULL,
    CardLast4  CHAR(4)       NOT NULL
);
INSERT INTO dbo.Customers (FullName, Email, CardLast4) VALUES
 (N'Alex Example',  N'alex@example.com',  '1111'),
 (N'Sam Sample',    N'sam@example.com',   '2222'),
 (N'Taylor Tester', N'taylor@example.com','3333');
"@
Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass -Query $seed

Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass `
    -Query "SELECT COUNT(*) AS Customers FROM dbo.Customers"
```

### Step 3 — Enable server-level auditing

```powershell
Set-AzSqlServerAudit -ResourceGroupName $rg -ServerName $sqlName `
    -BlobStorageTargetState Enabled -StorageAccountResourceId $sa.Id `
    -StorageKeyType Primary -RetentionInDays 7 `
    -LogAnalyticsTargetState Enabled -WorkspaceResourceId $law.ResourceId `
    -AuditActionGroup "BATCH_COMPLETED_GROUP",
                      "SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP",
                      "FAILED_DATABASE_AUTHENTICATION_GROUP"

# Verify
Get-AzSqlServerAudit -ResourceGroupName $rg -ServerName $sqlName |
    Select-Object BlobStorageTargetState, LogAnalyticsTargetState, RetentionInDays, AuditActionGroup
```

### Step 4 — Generate and review audit events

```powershell
# Successful activity
Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass `
    -Query "SELECT FullName, Email FROM dbo.Customers WHERE CustomerId = 1"
Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass `
    -Query "UPDATE dbo.Customers SET Email = N'alex.new@example.com' WHERE CustomerId = 1"

# One deliberately FAILED login (wrong password) -> FAILED_DATABASE_AUTHENTICATION_GROUP
try {
    Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password "Wrong-Pass-123!" `
        -Query "SELECT 1" -ErrorAction Stop
} catch { Write-Host "Expected failed login captured: $($_.Exception.Message.Split("`n")[0])" }

# Evidence in Blob Storage (wait a few minutes first)
$saKey = (Get-AzStorageAccountKey -ResourceGroupName $rg -Name $saName)[0].Value
$ctx   = New-AzStorageContext -StorageAccountName $saName -StorageAccountKey $saKey
Get-AzStorageBlob -Container "sqldbauditlogs" -Context $ctx |
    Select-Object -First 5 Name, Length, LastModified
```

Run in **Log Analytics → Logs** (allow roughly 5-10 minutes for ingestion):

```kusto
AzureDiagnostics
| where Category == "SQLSecurityAuditEvents"
| where TimeGenerated > ago(1h)
| project TimeGenerated, action_name_s, succeeded_s, server_principal_name_s,
          client_ip_s, database_name_s, statement_s
| order by TimeGenerated desc
```

### Step 5 — Verify default TDE (service-managed)

```powershell
# Control-plane view
Get-AzSqlDatabaseTransparentDataEncryption -ResourceGroupName $rg -ServerName $sqlName -DatabaseName $dbName
Get-AzSqlServerTransparentDataEncryptionProtector -ResourceGroupName $rg -ServerName $sqlName

# Data-plane view (encryption_state 3 = encrypted)
$tdeQuery = @"
SELECT DB_NAME(database_id) AS DatabaseName, encryption_state, encryptor_type,
       key_algorithm, key_length
FROM sys.dm_database_encryption_keys;
SELECT name, is_encrypted FROM sys.databases;
"@
Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass -Query $tdeQuery
```

### Step 6 — Key Vault (RBAC + purge protection), key and role assignments

```powershell
# Key Vault: purge protection is REQUIRED for CMK TDE. 7 days = shortest soft-delete retention.
New-AzKeyVault -Name $kvName -ResourceGroupName $rg -Location $location `
    -EnableRbacAuthorization -EnablePurgeProtection -SoftDeleteRetentionInDays 7 -Tag $tags | Out-Null
$kv = Get-AzKeyVault -VaultName $kvName -ResourceGroupName $rg

# Yourself: Crypto Officer (create / manage keys)
$me = (Get-AzADUser -SignedIn).Id
New-AzRoleAssignment -ObjectId $me -RoleDefinitionName "Key Vault Crypto Officer" -Scope $kv.ResourceId | Out-Null

# Managed identity: wrap/unwrap permissions for TDE
New-AzRoleAssignment -ObjectId $uami.PrincipalId `
    -RoleDefinitionName "Key Vault Crypto Service Encryption User" -Scope $kv.ResourceId | Out-Null

Write-Host "Waiting 90s for RBAC propagation..."; Start-Sleep -Seconds 90

# RSA 2048 software-protected key (use -Destination HSM on a Premium vault if required)
$key = Add-AzKeyVaultKey -VaultName $kvName -Name $keyName -Destination Software -KeyType RSA -Size 2048
$key.Id    # full key URI including version
```

### Step 7 — Switch TDE to the customer-managed key

```powershell
# Register the Key Vault key on the SQL server
Add-AzSqlServerKeyVaultKey -ResourceGroupName $rg -ServerName $sqlName -KeyId $key.Id | Out-Null

# Make it the TDE protector (applies to all databases on the server)
Set-AzSqlServerTransparentDataEncryptionProtector -ResourceGroupName $rg -ServerName $sqlName `
    -Type AzureKeyVault -KeyId $key.Id -Force | Out-Null

# Verify: Type should be AzureKeyVault with your key name
Get-AzSqlServerTransparentDataEncryptionProtector -ResourceGroupName $rg -ServerName $sqlName |
    Select-Object Type, ServerKeyVaultKeyName, Thumbprint

Get-AzSqlDatabaseTransparentDataEncryption -ResourceGroupName $rg -ServerName $sqlName -DatabaseName $dbName

# Data-plane check (encryptor_type typically changes to ASYMMETRIC KEY once re-protected)
Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass -Query $tdeQuery
```

### Step 8 — Enable Defender for Databases (Azure SQL)

```powershell
# Option A (recommended for the lab): server-scoped Defender for SQL
Enable-AzSqlServerAdvancedThreatProtection -ResourceGroupName $rg -ServerName $sqlName
Get-AzSqlServerAdvancedThreatProtectionSetting -ResourceGroupName $rg -ServerName $sqlName

# Option B: subscription-wide Defender for Cloud plan for Azure SQL Databases
# ⚠️ Affects EVERY Azure SQL server in the subscription - use only in a sandbox.
# Set-AzSecurityPricing -Name "SqlServers" -PricingTier "Standard"
# Get-AzSecurityPricing -Name "SqlServers" | Select-Object Name, PricingTier
```

### Step 9 — Simulate threats and review alerts

> [!CAUTION]
> Run these **only** against your own lab database. They are benign probes, but they imitate attacker behaviour and will also appear in the audit log.

```powershell
# (a) Burst of failed logins from one IP (brute-force style)
1..15 | ForEach-Object {
    try {
        Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser `
            -Password "Wrong-$_-Pass!" -Query "SELECT 1" -ConnectionTimeout 15 -ErrorAction Stop
    } catch { }
}

# (b) Error-based SQL-injection style probes (invalid statements against YOUR lab DB)
$probes = @(
  "SELECT * FROM dbo.Customers WHERE Email = '' OR 1=CONVERT(int,@@version)--",
  "SELECT * FROM dbo.Customers WHERE CustomerId = 1 UNION SELECT NULL,NULL--",
  "SELECT * FROM dbo.Customers WHERE FullName = '' OR 'a'='a' AND 1=(SELECT TOP 1 name FROM sys.tables)--"
)
foreach ($p in $probes) {
    try { Invoke-Sqlcmd -ServerInstance $fqdn -Database $dbName -Username $sqlUser -Password $sqlPass `
            -Query $p -ErrorAction Stop | Out-Null }
    catch { Write-Host "Probe raised expected error: $($_.Exception.Message.Split("`n")[0])" }
}

# (c) List alerts (property names can vary slightly by Az.Security version)
Get-AzSecurityAlert |
    Where-Object { $_.CompromisedEntity -like "*$sqlName*" } |
    Format-List AlertDisplayName, ReportedSeverity, CompromisedEntity, Description
```

> [!TIP]
> For a guaranteed result use the portal: **Defender for Cloud → Security alerts → Sample alerts** → choose your subscription and the **Databases** plan → *Create sample alerts*. Sample alerts are labelled as such and do not indicate a real attack.

### Step 10 — (Optional) Key revocation drill

```powershell
# ⚠️ Makes ALL databases on this server inaccessible until the key is restored.
Update-AzKeyVaultKey -VaultName $kvName -Name $keyName -Enable $false

# Poll the status; the change can take several minutes to show
1..10 | ForEach-Object {
    (Get-AzSqlDatabase -ResourceGroupName $rg -ServerName $sqlName -DatabaseName $dbName).Status
    Start-Sleep -Seconds 60
}

# Recover
Update-AzKeyVaultKey -VaultName $kvName -Name $keyName -Enable $true
# Recovery time varies - re-check Status until it returns to "Online".
```

### Step 11 — Clean up

```powershell
# If you enabled the subscription-wide plan (Option B), switch it back
# Set-AzSecurityPricing -Name "SqlServers" -PricingTier "Free"

# Server-scoped Defender (Option A) disappears with the server, but you can disable it explicitly first
Disable-AzSqlServerAdvancedThreatProtection -ResourceGroupName $rg -ServerName $sqlName

# Delete everything in the lab
Remove-AzResourceGroup -Name $rg -Force

# NOTE: the Key Vault has purge protection, so it CANNOT be purged. It stays in the
# soft-deleted state until the 7-day retention ends (no ongoing compute cost; name stays reserved).
Get-AzKeyVault -InRemovedState | Where-Object VaultName -eq $kvName |
    Select-Object VaultName, ScheduledPurgeDate
```

---

## 💰 Best Practices for Saving Lab Costs

> [!CAUTION]
> The two items that can surprise you are **Defender for Databases** (per-server monthly price, prorated) and **Log Analytics ingestion**. Verify current prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/) and the [Defender for Cloud pricing page](https://azure.microsoft.com/pricing/details/defender-for-cloud/). A free trial period may apply to Defender plans on eligible subscriptions.

| # | 💡 Practice | Impact |
|---|---|---|
| 1 | 🛡️ Enable Defender **only for the lab window** (Steps 8-9), then disable/delete the same day. | 🔥 High |
| 2 | 🎯 Prefer **server-scoped Defender for SQL** over the subscription-wide plan to avoid billing every server in the subscription. | 🔥 High |
| 3 | 🧹 **Delete the resource group** at the end (one command, no orphans). | 🔥 High |
| 4 | 🛢️ Use **Basic (5 DTU)** or a free/serverless auto-pause offer; auditing and Defender work on small tiers. | Medium |
| 5 | 📊 Keep Log Analytics at the **lowest retention** and delete the workspace afterwards; the audit log volume of this lab is tiny. | Medium |
| 6 | 🗄️ Use **7-day audit retention** in Storage with **Standard LRS** (not GRS/ZRS). | Low |
| 7 | 🔑 Use a **software-protected key on a Standard vault** (HSM-backed keys cost more). | Low |
| 8 | 🔒 Set Key Vault **soft-delete retention to 7 days** (minimum). Purge protection means the vault cannot be purged early, so **do not reuse names** and keep the random suffix. | Governance |
| 9 | 🔔 Create an **Azure Budget + alert** (e.g. $10) on the resource group. | 🛡️ Safety net |
| 10 | 🏷️ **Tag** resources (`lab`, `owner`, `expires`) and review the subscription for leftovers weekly. | Governance |
| 11 | 🎓 Use a **sandbox / credit-based subscription**, never production. | Safety |

**Budget guardrail (Portal path):** *Cost Management + Billing → Budgets → Add → scope: resource group `rg-lab24-sqlsec` → amount: 10 → alerts at 50% / 90%.*

---

## 📸 Evidence & Screenshots

> Store images in `./images/` of your repository. Replace each placeholder with your capture and keep the file names. **Mask** subscription IDs, tenant IDs, public IPs and e-mail addresses before publishing.

| # | Evidence | Placeholder | ✔ |
|---|---|---|---|
| 1 | Resource group with all lab resources | `![RG overview](./images/01-resource-group.png)` | ☐ |
| 2 | SQL server with user-assigned identity as primary | `![Identity](./images/02-sql-identity.png)` | ☐ |
| 3 | Auditing enabled (Storage + Log Analytics targets) | `![Auditing](./images/03-auditing-enabled.png)` | ☐ |
| 4 | Audit blobs in `sqldbauditlogs` | `![Audit blobs](./images/04-audit-blobs.png)` | ☐ |
| 5 | KQL result showing failed + successful logins | `![KQL audit](./images/05-kql-audit-events.png)` | ☐ |
| 6 | TDE on — service-managed key (baseline) | `![TDE baseline](./images/06-tde-service-managed.png)` | ☐ |
| 7 | Key Vault key and IAM role assignments | `![KV IAM](./images/07-keyvault-key-iam.png)` | ☐ |
| 8 | TDE protector switched to customer-managed key | `![TDE CMK](./images/08-tde-cmk.png)` | ☐ |
| 9 | T-SQL output of `sys.dm_database_encryption_keys` | `![DEK query](./images/09-dek-query.png)` | ☐ |
| 10 | Defender for SQL enabled | `![Defender on](./images/10-defender-enabled.png)` | ☐ |
| 11 | Security alert details (sample or real) | `![Alert](./images/11-defender-alert.png)` | ☐ |
| 12 | Key revocation drill: database status *Inaccessible* (optional) | `![Revocation](./images/12-key-revocation.png)` | ☐ |
| 13 | Clean-up: RG deleted, vault in soft-deleted state | `![Cleanup](./images/13-cleanup.png)` | ☐ |

**Example embed (uncomment after adding your image):**

```markdown
<!-- ![KQL audit events](./images/05-kql-audit-events.png) -->
```

---

## 📚 Further Reading & Resources

| 🔗 Topic | Link |
|---|---|
| Auditing for Azure SQL Database | https://learn.microsoft.com/azure/azure-sql/database/auditing-overview |
| Transparent data encryption (TDE) overview | https://learn.microsoft.com/azure/azure-sql/database/transparent-data-encryption-tde-overview |
| Customer-managed TDE (BYOK) overview | https://learn.microsoft.com/azure/azure-sql/database/transparent-data-encryption-byok-overview |
| Configure customer-managed TDE | https://learn.microsoft.com/azure/azure-sql/database/transparent-data-encryption-byok-configure |
| Microsoft Defender for Databases overview | https://learn.microsoft.com/azure/defender-for-cloud/defender-for-databases-introduction |
| Defender for Azure SQL — enable and use | https://learn.microsoft.com/azure/defender-for-cloud/defender-for-sql-usage |
| Security alerts reference | https://learn.microsoft.com/azure/defender-for-cloud/alerts-reference |
| SQL vulnerability assessment | https://learn.microsoft.com/azure/defender-for-cloud/sql-azure-vulnerability-assessment-overview |
| Microsoft Entra-only authentication for Azure SQL | https://learn.microsoft.com/azure/azure-sql/database/authentication-azureadonly-overview |
| Azure Key Vault soft-delete and purge protection | https://learn.microsoft.com/azure/key-vault/general/soft-delete-overview |
| Azure RBAC built-in roles (Key Vault Crypto roles) | https://learn.microsoft.com/azure/role-based-access-control/built-in-roles |
| Az.Sql PowerShell reference | https://learn.microsoft.com/powershell/module/az.sql/ |
| `Invoke-Sqlcmd` (SqlServer module) | https://learn.microsoft.com/powershell/module/sqlserver/invoke-sqlcmd |
| Always Encrypted | https://learn.microsoft.com/sql/relational-databases/security/encryption/always-encrypted-database-engine |
| Dynamic data masking | https://learn.microsoft.com/azure/azure-sql/database/dynamic-data-masking-overview |
| Microsoft Cloud Security Benchmark — Data protection | https://learn.microsoft.com/security/benchmark/azure/mcsb-data-protection |
| Azure Well-Architected Framework — Security pillar | https://learn.microsoft.com/azure/well-architected/security/ |

---

## 🎯 Take-Aways

- ✅ **Auditing is your evidence trail.** Server-level auditing covers every database; sending it to both Storage (retention) and Log Analytics (investigation) gives you compliance proof *and* fast KQL answers.
- ✅ **TDE is on by default, but the key is Microsoft's.** Moving to a customer-managed key gives you separation of duties and the ability to revoke access, at the price of owning the key lifecycle.
- ✅ **Key custody equals data availability.** A disabled, deleted or inaccessible key makes the database inaccessible. That is why purge protection, soft delete, backups of key policy and tested recovery runbooks are mandatory.
- ✅ **Prefer managed identities + Azure RBAC** over access policies and secrets: the SQL server gets only *Key Vault Crypto Service Encryption User*, nothing more.
- ✅ **Defender adds detection, not prevention.** It surfaces anomalous logins, injection patterns and suspicious access, so pair it with network isolation (Lab 2.3), Entra-only auth and least privilege.
- ✅ **Simulations are not guarantees.** Behavioural detections may not fire on demand; use sample alerts to validate your alert-handling process.
- ✅ **Cost discipline is part of the design:** enable paid protection deliberately, scope it narrowly and clean up the same day.

**🚀 Stretch goals**

- 🔸 Switch the server to **Microsoft Entra-only authentication** and re-run the tests with token-based login.
- 🔸 Enable **SQL vulnerability assessment** and remediate the findings.
- 🔸 Turn on **key auto-rotation** by using a versionless Key Vault key URI and a rotation policy.
- 🔸 Add **Data Discovery & Classification**, **Dynamic Data Masking** or **Always Encrypted** for column-level protection.
- 🔸 Combine with **Lab 2.3**: disable public network access and reach SQL only through a Private Endpoint.
- 🔸 Enforce the baseline with **Azure Policy** (auditing enabled, TDE with CMK, Defender for SQL on) and codify the lab in **Bicep / Terraform**.

---

<div align="center">

**🏁 Lab 2.4 complete — your database is audited, encrypted with your own key and watched by Defender.**

*Made with ☁️ for hands-on Azure security learning · Contributions and issues welcome*

</div>
