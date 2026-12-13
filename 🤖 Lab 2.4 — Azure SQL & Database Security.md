# 🛢️ Lab 2.4 — Azure SQL & Database Security

> **Securing Azure SQL Workloads with Comprehensive Auditing, Customer-Managed Transparent Data Encryption (CMK TDE), and Microsoft Defender for SQL Threat Protection**

## 📋 Executive Summary

Relational databases store an organization's highest-value structured data—customer records, financial ledgers, PII, and intellectual property—making them prime targets for SQL injection, compromised credentials, brute-force attacks, and unauthorized data exfiltration. Securing Azure SQL requires layered controls across encryption at rest, immutable audit telemetry, and real-time behavioral threat detection.

In this hands-on lab, you will provision an **Azure SQL Logical Server** and a cost-optimized **Azure SQL Database**, configure **SQL Auditing** to capture database events and queries into an **Azure Storage Account**, deploy an **Azure Key Vault** with **Purge Protection** and an **RSA 2048/3072 key** to enable **Customer-Managed Key (CMK) Transparent Data Encryption (TDE)** (including key rotation), and activate **Microsoft Defender for SQL** to monitor threat alerts and vulnerability posture.

### 🎯 Learning Objectives

* **Database Auditing & Telemetry:** Enable **SQL Auditing** at the server/database level, route audit logs to an **Azure Storage Account** (or Log Analytics), and inspect generated `.xel` audit log files.

* **Customer-Managed Key (CMK) TDE:** Provision a Purge-Protected **Azure Key Vault**, grant the SQL Server Managed Identity cryptographic key permissions (`Key Vault Crypto Service Encryption User`), and switch **Transparent Data Encryption (TDE)** from service-managed keys to a **Customer-Managed Key**.

* **Key Rotation & Cryptographic Governance:** Understand how TDE encrypts data at rest and backups transparently while separating key ownership from the database storage layer.

* **Microsoft Defender for SQL Threat Alerts:** Enable **Microsoft Defender for SQL** threat detection to surface alerts such as SQL injection patterns, anomalous queries, and brute-force sign-in attempts.

## 🗺️ Azure SQL Encryption, Auditing & Threat Detection Architecture

```
flowchart TB
    subgraph Clients["👤 Database Access & Threats"]
        direction TB
        LEG["✅ Authorized App / Entra Admin<br/>(Entra ID Auth + TLS 1.2+)"]
        ATK["⚠️ Suspicious / Malicious Activity<br/>(SQL Injection / Anomalous Query / Brute Force)"]
    end

    subgraph SQLPlane["🛢️ Azure SQL Logical Server & Database"]
        direction TB
        DB["🗄️ sqldb-sc500-lab24<br/>• TDE Enabled (Customer-Managed Key)<br/>• SQL Auditing Active"]
        DEF["🛡️ Microsoft Defender for SQL<br/>• Threat Detection Alerts<br/>• Vulnerability Assessment"]
    end

    subgraph KeyVaultPlane["🔑 Azure Key Vault (CMK Store)"]
        direction TB
        CMK["🗝️ RSA Key: key-sql-tde-cmk<br/>• Soft-Delete + Purge Protection Enabled<br/>• Accessed via SQL Managed Identity"]
    end

    subgraph AuditPlane["📦 Audit & Security Telemetry"]
        direction TB
        STG["🗄️ Audit Storage Account<br/>(sqldbauditlog Container - .xel Logs)"]
        ALERTS["🚨 Security Alerts & SIEM<br/>(Defender for Cloud / Sentinel)"]
    end

    LEG -->|Authenticated Queries| DB
    ATK -->|Anomalous / Injection Queries| DB
    DB -->|Audit Stream| STG
    DB <-->|Wrap / Unwrap DEK via Managed Identity| CMK
    DB -->|Behavioral & Query Telemetry| DEF --> ALERTS

    style Clients fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style SQLPlane fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style KeyVaultPlane fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style AuditPlane fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000
    style ATK fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style CMK fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000

```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). | 
| **Required Permissions** | `Owner` or (`SQL DB Contributor` + `Key Vault Administrator` + `Storage Account Contributor` + `Security Admin`) on the target subscription/resource group. | 
| **Naming Constraints** | Azure SQL Server names must be **globally unique**, **lowercase alphanumeric + hyphens**, and **not end with a hyphen** (e.g., `sql-sc500-lab24-<unique>`). Key Vault names must be **3–24 chars** (`kv-sc500-lab24-<unique>`), and Storage names **3–24 lowercase alphanumeric** (`staudit24<unique>`). | 
| **Cost Awareness** | An active Azure SQL Database incurs hourly compute charges while online; use a **Basic (5 DTU)** or **Serverless** database and delete the resource group immediately after completing the lab. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Sql`, `Az.KeyVault`, `Az.Storage`, and `Az.Security` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Azure SQL Server, Database & Audit Storage Account

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. **Create Resource Group:** `rg-sc500-lab24-sql` in `Central India` (or your nearest region).

3. **Create an Audit Storage Account:**

   * Create a Storage Account named `staudit24<random6digits>` in `rg-sc500-lab24-sql` (`Standard_LRS`, `StorageV2`).

   * Ensure **Require secure transfer** (`HTTPS-only`) is enabled and **Anonymous blob access** is disabled.

4. **Create an Azure SQL Logical Server & Database:**

   * Search for **SQL databases** > **Create**.

   * **Resource group:** `rg-sc500-lab24-sql` | **Database name:** `sqldb-sc500-lab24`.

   * **Server:** Click **Create new**:

     * **Server name:** `sql-sc500-lab24-<random4digits>` | **Location:** `Central India`.

     * **Authentication method:** Select **Use Microsoft Entra-only authentication** (set yourself as **Microsoft Entra admin**), or **Use both SQL and Microsoft Entra authentication** if you need a fallback SQL admin login for quick testing.

   * **Compute + storage:** Click **Configure database** > select **Basic** (5 DTU, lowest fixed lab cost) or **General Purpose - Serverless** (auto-pause enabled) > **Apply**.

   * On the **Networking** tab, set **Connectivity method** to **Public endpoint** (or **Private endpoint** if testing inside your Lab 2.3 VNet) and add your client IP to **Firewall rules** if running T-SQL queries from your workstation.

   * Click **Review + create** > **Create**.

### Phase B: Enable SQL Auditing & Verify Log Generation

1. Open your **Azure SQL Server** (`sql-sc500-lab24-...`) in the Azure Portal.

2. In the left navigation under **Security**, select **Auditing**.

3. Toggle **Auditing** to **On**.

4. Configure storage logging:

   * Check **Storage** > select your audit storage account `staudit24<random6digits>`.

   * **Retention (days):** Set to `7` (or `30`).

   * Under **Audit log events**, ensure `BATCH_COMPLETED_GROUP`, `SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP`, and `FAILED_DATABASE_AUTHENTICATION_GROUP` are selected (default core groups).

5. Click **Save** at the top of the blade.

6. **Generate & Inspect Audit Logs:**

   * Open your SQL Database (`sqldb-sc500-lab24`) > **Query editor (preview)** (sign in with Microsoft Entra or SQL credentials) and run a simple query, such as `SELECT @@VERSION AS SqlVersion;`.

   * Open your Audit Storage Account (`staudit24...`) > **Data storage** > **Containers** > open **`sqldbauditlog`** and drill down through the server/database/date folder hierarchy to see generated `.xel` extended event audit files.

### Phase C: Configure Customer-Managed Key (CMK) Transparent Data Encryption (TDE)

Azure SQL TDE uses a two-tier key hierarchy: a **Database Encryption Key (DEK)** (symmetric AES key stored in the database boot record) encrypted by a **TDE Protector** (either a Microsoft-managed key or a **Customer-Managed Key** stored in Azure Key Vault).

1. **Create a Purge-Protected Key Vault & RSA Key:**

   * Create a **Standard** Key Vault named `kv-sc500-lab24-<random4digits>` in `rg-sc500-lab24-sql`.

   * Under **Basics**, set **Soft-delete retention** to `7` days and **Enable purge protection** to **Checked** *(required by Azure SQL for Customer-Managed Key TDE)*.

   * Under **Access configuration**, select **Azure role-based access control (recommended)**.

   * Create the vault, assign yourself **`Key Vault Administrator`** (or **`Key Vault Crypto Officer`**) via **Access control (IAM)**, wait ~20 seconds, and create a key under **Objects** > **Keys** > **Generate/Import**:

     * **Name:** `key-sql-tde-cmk` | **Key type:** `RSA` | **RSA key size:** `2048` (or `3072`) > **Create**.

2. **Grant SQL Server Managed Identity Access to the Key:**

   * Open your **Azure SQL Server** (`sql-sc500-lab24-...`) > **Security** > **Identity** > ensure **System assigned managed identity** is **On** (`Status: On`).

   * Open your Key Vault (`kv-sc500-lab24-...`) > **Access control (IAM)** > **Add** > **Add role assignment**:

     * **Role:** **`Key Vault Crypto Service Encryption User`** *(grants wrap/unwrap permissions for TDE CMK)*.

     * **Assign access to:** `Managed identity` > **Virtual machine** or **SQL Server** > select your SQL Server `sql-sc500-lab24-...` > **Review + assign**.

3. **Enable Customer-Managed Key TDE on Azure SQL Server:**

   * Return to your **Azure SQL Server** > **Security** > **Transparent data encryption**.

   * Under **Encryption key source**, select **Customer-managed key** > click **Select a key**.

   * Select your Key Vault (`kv-sc500-lab24-...`) and key (`key-sql-tde-cmk`), then click **Select** and **Save**.

   * Verify that the database `sqldb-sc500-lab24` displays **Transparent data encryption: Encrypted** using your Customer-Managed Key.

### Phase D: Enable Microsoft Defender for SQL & Review Threat Alerts

1. In your **Azure SQL Server**, navigate to **Security** > **Microsoft Defender for Cloud**.

2. Click **Enable Microsoft Defender for SQL** (if not already enabled at the subscription/server level).

3. Review the threat detection and posture capabilities:

   * **Threat detection types:** Monitors for anomalous database access, SQL injection patterns, SQL injection vulnerabilities, data exfiltration anomalies, and brute-force attempts.

   * **Vulnerability assessment:** Scans database configuration and permission baselines.

4. **Review Security Alerts & Posture:**

   * Open **Microsoft Defender for Cloud** > **General** > **Security alerts** (filter by resource group `rg-sc500-lab24-sql`) to inspect any active or sample threat alerts, and check **Recommendations** for SQL hardening items (such as auditing, TDE, and firewall/endpoint controls).

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Sql`, `Az.KeyVault`, `Az.Storage`, `Az.Security`, `Az.Resources`) scripts to deploy the SQL Server and Basic database, configure Storage Auditing, set up Purge-Protected CMK TDE, enable Defender for SQL, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Sql, Az.KeyVault, Az.Storage, Az.Security -Scope CurrentUser -Force

Connect-AzAccount

$RgName       = "rg-sc500-lab24-sql"
$Location     = "centralindia"
$RandomSuffix = Get-Random -Minimum 10000 -Maximum 99999
$ShortSuffix  = $RandomSuffix.ToString().Substring(0,4)

$SqlServerName = "sql-sc500-lab24-$ShortSuffix"
$SqlDbName     = "sqldb-sc500-lab24"
$AuditStgName  = "staudit24$RandomSuffix"
$KvName        = "kv-sc500-lab24-$ShortSuffix"
$KeyName       = "key-sql-tde-cmk"

$CurrentUser   = Get-AzADUser -SignedIn
$SqlAdminPass  = ConvertTo-SecureString "P@ssw0rd!SC500Sql#2026" -AsPlainText -Force
$SqlCred       = New-Object System.Management.Automation.PSCredential ("sqladmin", $SqlAdminPass)

Write-Host "Lab 2.4 Targets -> SQL Server: $SqlServerName | KV: $KvName | Audit Storage: $AuditStgName" -ForegroundColor Cyan
```

### 2️⃣ Deploy Audit Storage Account, SQL Server & Basic Database

```
# Create Resource Group
New-AzResourceGroup -Name $RgName -Location $Location | Out-Null

# 1. Create Hardened Storage Account for SQL Audit Logs
$AuditStg = New-AzStorageAccount -ResourceGroupName $RgName -Name $AuditStgName `
    -Location $Location -SkuName "Standard_LRS" -Kind "StorageV2" `
    -EnableHttpsTrafficOnly $true -MinimumTlsVersion "TLS1_2" -AllowBlobPublicAccess $false

# 2. Create Azure SQL Logical Server (Entra Admin + SQL Admin for Lab Flexibility)
$SqlServer = New-AzSqlServer -ResourceGroupName $RgName -ServerName $SqlServerName `
    -Location $Location -SqlAdministratorCredentials $SqlCred `
    -EnableActiveDirectoryOnlyAuthentication:$false `
    -ExternalAdminName $CurrentUser.UserPrincipalName `
    -ExternalAdminSID $CurrentUser.Id `
    -MinimalTlsVersion "1.2"

# 3. Create Low-Cost Basic (5 DTU) Azure SQL Database
$SqlDb = New-AzSqlDatabase -ResourceGroupName $RgName -ServerName $SqlServerName `
    -DatabaseName $SqlDbName -Edition "Basic" -RequestedServiceObjectiveName "Basic"

Write-Host "Deployed SQL Server ($SqlServerName), Basic DB ($SqlDbName), and Audit Storage ($AuditStgName)." -ForegroundColor Green
```

### 3️⃣ Enable SQL Auditing to Azure Storage

```
# Enable Server Blob Auditing writing to the Audit Storage Account (7-day retention)
Set-AzSqlServerAudit -ResourceGroupName $RgName `
    -ServerName $SqlServerName `
    -State "Enabled" `
    -StorageAccountName $AuditStgName `
    -RetentionInDays 7

Get-AzSqlServerAudit -ResourceGroupName $RgName -ServerName $SqlServerName |
    Select-Object AuditState, StorageAccountResourceId, RetentionInDays | Format-List
```

### 4️⃣ Configure Customer-Managed Key (CMK) Transparent Data Encryption (TDE)

```
# 1. Create Purge-Protected Key Vault with RBAC Authorization
$KV = New-AzKeyVault -VaultName $KvName -ResourceGroupName $RgName `
    -Location $Location -Sku "Standard" -EnableRbacAuthorization `
    -SoftDeleteRetentionInDays 7 -EnablePurgeProtection

# Grant current operator Key Vault Crypto Officer to create the RSA key
New-AzRoleAssignment -ObjectId $CurrentUser.Id `
    -RoleDefinitionName "Key Vault Crypto Officer" `
    -Scope $KV.ResourceId | Out-Null

# 2. Retrieve SQL Server System-Assigned Managed Identity Principal ID
$SqlServerObj = Get-AzSqlServer -ResourceGroupName $RgName -ServerName $SqlServerName
$SqlIdentityId = $SqlServerObj.Identity.PrincipalId

# Grant SQL Server Managed Identity 'Key Vault Crypto Service Encryption User'
New-AzRoleAssignment -ObjectId $SqlIdentityId `
    -RoleDefinitionName "Key Vault Crypto Service Encryption User" `
    -Scope $KV.ResourceId | Out-Null

Write-Host "Waiting 25 seconds for RBAC propagation before creating TDE CMK..." -ForegroundColor Yellow
Start-Sleep -Seconds 25

# 3. Create RSA 2048 Key in Key Vault
$TdeKey = Add-AzKeyVaultKey -VaultName $KvName -Name $KeyName `
    -Destination "Software" -KeyType "RSA" -Size 2048

# 4. Set Customer-Managed Key as TDE Protector on the SQL Server
Set-AzSqlServerTransparentDataEncryptionProtector -ResourceGroupName $RgName `
    -ServerName $SqlServerName `
    -Type "CustomerManagedKey" `
    -KeyId $TdeKey.Id

# Verify TDE Status on the Database
Get-AzSqlDatabaseTransparentDataEncryption -ResourceGroupName $RgName `
    -ServerName $SqlServerName -DatabaseName $SqlDbName |
    Select-Object DatabaseName, State
```

### 5️⃣ Enable Microsoft Defender for SQL

```
# Enable Microsoft Defender for SQL on the subscription/server
Set-AzSecurityPricing -Name "SqlServers" -PricingTier "Standard"
Set-AzSecurityPricing -Name "SqlServerVirtualMachines" -PricingTier "Standard"

Get-AzSecurityPricing -Name "SqlServers" | Select-Object Name, PricingTier | Format-Table -AutoSize
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```
# Delete Resource Group immediately to stop SQL Basic DTU & Defender for SQL hourly billing
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 2.4 Resource Group deleted cleanly." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Use the `Basic` (5 DTU) Tier for Lab Databases:** A `Basic` Azure SQL Database costs roughly **\$5/month (~$0.007/hour)**—dramatically cheaper than General Purpose provisioned vCores while supporting TDE, auditing, and threat alerts.

2. **Delete the Resource Group Immediately After Capturing Evidence:** Both SQL database compute and **Microsoft Defender for SQL** (~$15/SQL server/month prorated hourly) run continuously while active. Running `Remove-AzResourceGroup` right after completing the lab keeps spend minimal.

3. **Keep Audit Retention Short (`7` Days):** Use `7` days retention for lab storage logs and keep test queries small so `.xel` log volume stays negligible.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **SQL Auditing Configuration** showing `Auditing: On` and pointing to your audit storage account with retention configured. | `![SQL Auditing Enabled](./screenshots/01-sql-auditing-enabled.png)` | 
| **2** | **Key Vault TDE Key & RBAC** showing `key-sql-tde-cmk` in a purge-protected vault and the SQL Server identity holding `Key Vault Crypto Service Encryption User`. | `![SQL TDE CMK Key](./screenshots/02-sql-tde-cmk-key-rbac.png)` | 
| **3** | **Transparent Data Encryption Blade** showing `Customer-managed key` selected and the database state `Encrypted`. | `![SQL TDE Encrypted](./screenshots/03-sql-tde-customer-managed-key.png)` | 
| **4** | **Defender for SQL Blade** showing threat protection active and security recommendations/alerts visible. | `![Defender for SQL](./screenshots/04-defender-for-sql-threat-protection.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Auditing for Azure SQL Database and Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/azure-sql/database/auditing-overview)

* 📖 [Microsoft Learn: Transparent data encryption (TDE) with customer-managed key for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-byok-overview)

* 📖 [Microsoft Learn: Microsoft Defender for SQL overview](https://learn.microsoft.com/en-us/azure/azure-sql/database/threat-detection-overview)

* 📖 [Microsoft Learn: Vulnerability assessment for Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-vulnerability-assessment)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Purge Protection Is Mandatory for SQL CMK TDE:** If a customer-managed key in Azure Key Vault is accidentally deleted or purged without purge protection enabled, Azure SQL can lose access to the TDE protector key and render encrypted databases unreadable.

* **Audit Storage vs. Log Analytics Choice:** Writing SQL audit logs to **Azure Storage** (`sqldbauditlog`) is cost-effective for archival and compliance retention, whereas sending audit logs to **Log Analytics / Microsoft Sentinel** enables interactive KQL querying, correlation rules, and cross-service threat hunting.

* **TDE Protects Data at Rest, Not In Transit or In Memory:** Transparent Data Encryption encrypts data files and automated backups at rest; pair TDE with **TLS 1.2+** (`MinimalTlsVersion = 1.2`), **Microsoft Entra authentication**, and **Microsoft Defender for SQL** for end-to-end database defense.
