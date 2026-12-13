# 🗄️ Lab 1.4 — Storage Account Hardening

> **Locking Down Azure Storage with Transport Encryption, Shared Key Elimination, Bounded SAS Tokens, Network Firewalls, and Runtime Threat Detection**

## 📋 Executive Summary

Misconfigured cloud storage accounts remain one of the most frequent causes of public data exposure, unauthorized Shared Access Signature (SAS) exfiltration, and malware staging across enterprise cloud environments. Default storage deployments often allow Shared Key authorization, indefinite SAS lifetimes, and broad public network reachability.

In this hands-on lab, you will harden an **Azure Storage Account** using defense-in-depth controls aligned with the **SC-500** security baseline. You will enforce **HTTPS-only** and **TLS 1.2+**, disable anonymous blob access and legacy **Shared Key** authorization in favor of **Microsoft Entra ID** authentication, configure strict **SAS expiration policies** (`AllowedSasTypes` & maximum expiry intervals), restrict ingress via **Storage Firewall IP rules**, and enable **Microsoft Defender for Storage** (including malware scanning and sensitive data threat detection).

### 🎯 Learning Objectives

* **Transport & Protocol Hardening:** Enforce `HTTPS-only` traffic (`SupportsHttpsTrafficOnly`) and `TLS 1.2` minimum protocol version while blocking anonymous public container/blob access.
* **Shared Key Elimination & Entra Authorization:** Disable storage account access keys (`AllowSharedKeyAccess = false`) so all data-plane operations require **Entra ID RBAC** (`Storage Blob Data Contributor` / `Reader`).
* **SAS Governance & Expiration Guardrails:** Configure a **SAS expiration policy** (`KeyExpirationPeriodInDays`) and test generating short-lived, HTTPS-only **User Delegation SAS** tokens.
* **Network Perimeter Isolation:** Configure the **Azure Storage Firewall** to deny public internet access by default and permit traffic only from trusted client IPv4 ranges and trusted Azure services.
* **Runtime Threat Detection:** Activate **Microsoft Defender for Storage** with **On-Upload Malware Scanning** and **Sensitive Data Threat Detection** and validate alert telemetry.

## 🗺️ Storage Defense-in-Depth Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["🌐 External & Internal Requestors"]
        direction TB
        C1["❌ Unencrypted HTTP / Anonymous Client"]
        C2["❌ Unauthorized Internet IP"]
        C3["✅ Authorized Admin / App<br/>(Trusted IP + Entra ID Identity)"]
    end

    subgraph Perimeter["🧱 Layer 1: Network & Transport Perimeter"]
        direction TB
        FW["🔥 Storage Firewall<br/>(Default Action: Deny | Allow Trusted IP)"]
        TLS["🔒 Transport Security<br/>(HTTPS-Only = True | Min TLS 1.2)"]
    end

    subgraph AuthZ["🪪 Layer 2: Identity & Token Governance"]
        direction TB
        ENTRA["🛡️ Entra ID Data-Plane RBAC<br/>(Shared Key Access = Disabled ❌)"]
        SAS["⏳ User Delegation SAS Policy<br/>(Max Expiry: 1 Day | HTTPS-Only)"]
    end

    subgraph DataLayer["📦 Layer 3: Storage Data Plane & Defender"]
        direction TB
        BLOB["🗂️ Blob Container<br/>(confidential-docs | Public Access: Off)"]
        MDC["🦠 Microsoft Defender for Storage<br/>(On-Upload Malware Scan + Sensitive Data Alerts)"]
    end

    C1 -.->|Blocked at Transport| TLS
    C2 -.->|Blocked at Firewall| FW
    C3 -->|Allowed IP + TLS 1.2| FW --> TLS --> ENTRA
    ENTRA --> SAS --> BLOB
    BLOB <-->|Real-Time Inspection| MDC

    style Clients fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style Perimeter fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000
    style AuthZ fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style DataLayer fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style C1 fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style C2 fill:#FDE7E9,stroke:#A80000,stroke-width:1.5px,color:#000
    style C3 fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). |
| **Required Permissions** | `Owner` or (`Contributor` + `User Access Administrator`) on the target subscription/resource group to configure storage settings, Defender plans, and data-plane RBAC roles. |
| **Naming Constraints** | Azure Storage Account names must be **globally unique**, **3–24 characters** long, and contain **only lowercase letters and numbers** (e.g., `stsc500lab14001`). |
| **Client Public IPv4** | Your current workstation public IPv4 address (auto-detected in the Azure Storage Networking blade) so you do not lock yourself out when enabling the firewall. |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Storage`, and `Az.Security` modules installed, or **Azure Cloud Shell**. |

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Storage Account & Enforce Transport / Public Access Hardening

1. Sign in to the [**Azure Portal**](https://portal.azure.com).
2. Navigate to **Storage accounts** > **Create**.
3. On the **Basics** tab, configure:
   * **Subscription:** Select your active lab subscription.
   * **Resource group:** Create new `rg-sc500-lab14-storage`.
   * **Storage account name:** Enter a globally unique lowercase alphanumeric name, e.g., `stsc500lab14<random4digits>`.
   * **Region:** `Central India` (or your nearest region).
   * **Performance:** `Standard` | **Redundancy:** `Locally-redundant storage (LRS)` *(lowest cost for labs)*.
4. Select **Next: Advanced** and verify/configure these core security defaults:
   * **Require secure transfer for REST API operations:** Checked (`Enabled`) — enforces **HTTPS-only**.
   * **Allow enabling anonymous access on individual containers:** **Unchecked** (`Disabled`).
   * **Enable storage account key access:** **Unchecked** (`Disabled`) — forces Microsoft Entra ID authorization and prevents Shared Key / Account SAS abuse.
   * **Minimum TLS version:** `Version 1.2`.
   * **Permitted scope for copy operations:** `From any storage account` (or `From storage accounts in the same Microsoft Entra tenant` for stricter exfiltration prevention).
5. Select **Review + create** > **Create**, and wait for deployment to finish.
6. **Assign Yourself Data-Plane Blob RBAC Access:**
   * Because **Shared Key access** is disabled, even a subscription `Owner` must hold a data-plane RBAC role to upload or view blobs.
   * Open your Storage Account > **Access control (IAM)** > **Add** > **Add role assignment**.
   * Assign **`Storage Blob Data Contributor`** to your user account > **Review + assign**.

### Phase B: Configure SAS Expiration Policy & Test User Delegation SAS

When Shared Key access is disabled, **Account SAS** and **Service SAS** (signed with storage keys) are automatically blocked. Only **User Delegation SAS** (signed with Entra ID credentials) can be issued, and we can enforce strict upper bounds on its lifetime.

1. In your Storage Account left menu, go to **Settings** > **Configuration**.
2. Locate **Allowed SAS types** (if visible in your tenant preview) and **SAS expiration policy**:
   * Set **Enable SAS expiration policy** to **Enabled**.
   * Set **Recommended upper limit for the SAS expiry interval** to **`1` Days** (`24 hours`).
   * Click **Save** at the top of the blade.
3. **Create a Private Container & Upload a Sample File:**
   * Go to **Data storage** > **Containers** > **+ Container**.
   * **Name:** `confidential-docs` | **Anonymous access level:** `Private (no anonymous access)` > **Create**.
   * Open `confidential-docs` > **Upload** a small harmless `.txt` file (e.g., `architecture-notes.txt`).
4. **Generate & Validate a User Delegation SAS:**
   * Click the `...` menu next to `architecture-notes.txt` > **Generate SAS**.
   * Notice **Signing method** is locked to **`User delegation key`** (Account key is unavailable).
   * Set **Permissions:** `Read` | **Expiry:** 2 hours from now | **Allowed protocols:** `HTTPS only`.
   * Click **Generate SAS token and URL**, copy the **Blob SAS URL**, and open it in a browser:
     * **HTTPS Test:** Succeeds and displays the text file.
     * **HTTP Downgrade Test:** Replace `https://` with `http://` in the address bar — Azure immediately rejects the request (`400 AccountRequiresHttps`).

### Phase C: Configure Storage Account Firewall Rules

1. In the Storage Account left menu, navigate to **Security + networking** > **Networking**.
2. Under **Public network access**, switch from `Enabled from all networks` to **`Enabled from selected virtual networks and IP addresses`**.
3. Under **Firewall** > **Address range**:
   * Check the box **Add your client IP address (`<your.public.ip>`)** so your browser session retains data-plane access.
4. Under **Exceptions**:
   * Check **Allow Azure services on the trusted services list to access this storage account** (required so Microsoft Defender for Storage, Azure Backup, and Azure Monitor can inspect storage telemetry).
5. Click **Save** at the top of the blade.
6. **Validation Check:**
   * Test accessing your Blob SAS URL from a mobile network (cellular hotspot) or an external IP not listed in the firewall — Azure returns **`403 AuthorizationFailure` (`This request is not authorized to perform this operation`)**.

### Phase D: Enable Microsoft Defender for Storage & Test Threat Protection

1. In the Storage Account left menu, navigate to **Security + networking** > **Microsoft Defender for Cloud**.
2. Click **Enable Microsoft Defender for Storage**.
3. Verify the sub-plan capabilities:
   * **Activity monitoring & threat detection:** Automatically enabled (detects anomalous access patterns, Tor exit nodes, suspicious SAS usage, and data exfiltration).
   * **Malware Scanning (On-upload):** Toggle **On** *(scans every uploaded blob in real time using Microsoft Defender Antivirus without requiring an agent)*.
   * **Sensitive Data Threat Detection:** Toggle **On** *(discovers exposed PII/credentials/secrets inside containers and enriches security alerts)*.
   * Click **Save**.
4. **Simulate a Safe Malware Detection (EICAR Test):**
   * On your local workstation, create a text file named `eicar-test.txt` containing the standard industry-safe **EICAR anti-malware test string**:
     ```text
     X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*
     ```
   * Upload `eicar-test.txt` to your `confidential-docs` container.
   * Within 1–2 minutes, inspect the blob's **Index tags** (`Malware Scanning scan result = Malicious`) and open **Microsoft Defender for Cloud** > **Security alerts** to observe the triggered **`Malicious file uploaded to storage account`** alert.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Storage`, `Az.Security`, `Az.Resources`) scripts to deploy the hardened storage account, enforce SAS expiration and firewall rules, activate Defender for Storage, and tear down resources cleanly.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Storage, Az.Security -Scope CurrentUser -Force

Connect-AzAccount

$RgName        = "rg-sc500-lab14-storage"
$Location      = "centralindia"
$RandomSuffix  = Get-Random -Minimum 10000 -Maximum 99999
$StgName       = "stsc500lab14$RandomSuffix"
$ContainerName = "confidential-docs"
$CurrentUserId = (Get-AzADUser -SignedIn).Id

# Auto-detect your current public IPv4 address for the Storage Firewall
$MyPublicIp    = (Invoke-RestMethod -Uri "https://api.ipify.org?format=json").ip

Write-Host "Storage Account: $StgName | Client IP: $MyPublicIp" -ForegroundColor Cyan
```

### 2️⃣ Deploy Hardened Storage Account & Assign Entra Data-Plane RBAC

```powershell
# Create Resource Group
$RG = New-AzResourceGroup -Name $RgName -Location $Location

# Deploy Hardened Storage Account:
# - HTTPS-Only (-EnableHttpsTrafficOnly $true)
# - Minimum TLS 1.2 (-MinimumTlsVersion TLS1_2)
# - Anonymous Blob Access Disabled (-AllowBlobPublicAccess $false)
# - Shared Key Access Disabled (-AllowSharedKeyAccess $false)
# - SAS Expiration Policy set to 1 day (-SasExpirationPeriod "01.00:00:00")
$StorageAccount = New-AzStorageAccount -ResourceGroupName $RgName `
    -Name $StgName `
    -Location $Location `
    -SkuName "Standard_LRS" `
    -Kind "StorageV2" `
    -EnableHttpsTrafficOnly $true `
    -MinimumTlsVersion "TLS1_2" `
    -AllowBlobPublicAccess $false `
    -AllowSharedKeyAccess $false `
    -SasExpirationPeriod "01.00:00:00" `
    -SasExpirationAction "Log"

# Assign 'Storage Blob Data Contributor' to current user (required since Shared Keys are disabled)
New-AzRoleAssignment -ObjectId $CurrentUserId `
    -RoleDefinitionName "Storage Blob Data Contributor" `
    -Scope $StorageAccount.Id

Write-Host "Waiting 20 seconds for Blob Data-Plane RBAC propagation..." -ForegroundColor Yellow
Start-Sleep -Seconds 20
```

### 3️⃣ Create Private Container, Upload Blob & Generate User Delegation SAS

```powershell
# Create Entra-authenticated Storage Context (-UseConnectedAccount)
$Ctx = New-AzStorageContext -StorageAccountName $StgName -UseConnectedAccount

# Create Private Container
New-AzStorageContainer -Name $ContainerName -Context $Ctx -Permission Off

# Create & Upload Sample File
$TempFile = Join-Path $env:TEMP "architecture-notes.txt"
"SC-500 Lab 1.4 Confidential Architecture Notes" | Out-File -FilePath $TempFile -Encoding utf8

Set-AzStorageBlobContent -File $TempFile `
    -Container $ContainerName `
    -Blob "architecture-notes.txt" `
    -Context $Ctx `
    -Force

# Generate a 2-Hour HTTPS-Only User Delegation SAS Token
$StartTime  = (Get-Date).AddMinutes(-5)
$ExpiryTime = (Get-Date).AddHours(2)

$UserDelegationSasUri = New-AzStorageBlobSASToken -Container $ContainerName `
    -Blob "architecture-notes.txt" `
    -Permission "r" `
    -Protocol "HttpsOnly" `
    -StartTime $StartTime `
    -ExpiryTime $ExpiryTime `
    -Context $Ctx `
    -FullUri

Write-Host "Generated HTTPS-Only User Delegation SAS URI:" -ForegroundColor Green
Write-Host $UserDelegationSasUri
```

### 4️⃣ Configure Storage Firewall (Deny Default + Allow Client IP & Trusted Services)

```powershell
# Update Network Rule Set to DefaultAction = Deny, Bypass = AzureServices
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName $RgName `
    -Name $StgName `
    -DefaultAction "Deny" `
    -Bypass "AzureServices"

# Add Current Workstation Public IPv4 to Firewall Allow List
Add-AzStorageAccountNetworkRule -ResourceGroupName $RgName `
    -Name $StgName `
    -IPAddressOrRange $MyPublicIp

# Verify Network Rule Configuration
Get-AzStorageAccountNetworkRuleSet -ResourceGroupName $RgName -Name $StgName |
    Select-Object DefaultAction, Bypass, IpRules
```

### 5️⃣ Enable Microsoft Defender for Storage & Audit Hardening Posture

```powershell
# Enable Microsoft Defender for Storage (Per-Storage-Account Defender Plan)
Set-AzSecurityPricing -Name "StorageAccounts" -PricingTier "Standard"

# Verify Hardening Posture Across All Controls
$Audit = Get-AzStorageAccount -ResourceGroupName $RgName -Name $StgName
[PSCustomObject]@{
    StorageAccountName      = $Audit.StorageAccountName
    HttpsOnlyEnabled        = $Audit.EnableHttpsTrafficOnly
    MinimumTlsVersion       = $Audit.MinimumTlsVersion
    AllowBlobPublicAccess   = $Audit.AllowBlobPublicAccess
    AllowSharedKeyAccess    = $Audit.AllowSharedKeyAccess
    SasExpirationPeriod     = $Audit.SasPolicy.SasExpirationPeriod
    NetworkDefaultAction    = $Audit.NetworkRuleSet.DefaultAction
    NetworkBypass           = $Audit.NetworkRuleSet.Bypass
} | Format-List
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Delete Resource Group and all Lab Storage Resources
Remove-AzResourceGroup -Name $RgName -Force

# Remove temporary local file
Remove-Item -Path $TempFile -ErrorAction SilentlyContinue

Write-Host "Lab 1.4 resources cleaned up successfully." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Use `Standard_LRS` Redundancy:** Always select **Locally-redundant storage (LRS)** over GRS or ZRS for non-production labs—it reduces base storage costs by ~50% while supporting all security features.
2. **Understand Defender for Storage Pricing (Per-Account + GB Scanned):**
   * **Defender for Storage (per-account plan)** charges a flat base fee per storage account per month (prorated hourly, ~\$10/month full-month rate, or **< \$0.02/hour** during a 1-hour lab) plus per-GB charges for **On-Upload Malware Scanning** (\~\$0.15/GB).
   * **Golden Cost Rule:** Test malware scanning using tiny text files (< 1 KB EICAR file) and **delete the Resource Group immediately** after capturing your screenshots so hourly prorated Defender charges stop immediately.
3. **Avoid Large Blob Uploads or High Transaction Loops:** Keep lab test files under a few kilobytes to stay well within pennies for read/write operations.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Storage Configuration Blade** showing `Secure transfer: Enabled`, `Minimum TLS: 1.2`, `Allow anonymous access: Disabled`, `Shared key access: Disabled`, and `SAS expiration: 1 day`. | `![Storage Hardening Config](./screenshots/01-storage-hardening-config.png)` |
| **2** | **User Delegation SAS & HTTPS Enforcement** showing successful `HTTPS` download and `HTTP` rejection (`AccountRequiresHttps`). | `![User Delegation SAS HTTPS](./screenshots/02-user-delegation-sas-https.png)` |
| **3** | **Storage Firewall Rules** showing `Enabled from selected virtual networks and IP addresses` with your client IP and `Trusted Azure services` bypass. | `![Storage Firewall Rules](./screenshots/03-storage-firewall-rules.png)` |
| **4** | **Defender for Storage Security Alert** showing `Malicious file uploaded to storage account` triggered by the EICAR test blob. | `![Defender Malware Alert](./screenshots/04-defender-storage-malware-alert.png)` |

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Security recommendations for Blob storage](https://learn.microsoft.com/en-us/azure/storage/blobs/security-recommendations)
* 📖 [Microsoft Learn: Prevent Shared Key authorization for an Azure Storage account](https://learn.microsoft.com/en-us/azure/storage/common/shared-key-authorization-prevent)
* 📖 [Microsoft Learn: Configure an expiration policy for shared access signatures](https://learn.microsoft.com/en-us/azure/storage/common/sas-expiration-policy)
* 📖 [Microsoft Learn: Configure Azure Storage firewalls and virtual networks](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security)
* 📖 [Microsoft Learn: Overview of Microsoft Defender for Storage](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-storage-introduction)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Disabling Shared Key Eliminates Account SAS Risk:** Storage account access keys (`key1` / `key2`) grant unrestricted root-level access to every container, file share, queue, and table without audit attribution. Disabling `AllowSharedKeyAccess` forces every client to authenticate via **Microsoft Entra ID** or **User Delegation SAS**.
* **User Delegation SAS Binds Tokens to Entra Identities:** Unlike legacy Service/Account SAS tokens signed by static storage keys, a **User Delegation SAS** is signed with Entra ID credentials—meaning if the user's Entra account is disabled or their RBAC role is revoked, the SAS token immediately becomes invalid.
* **Defense-in-Depth Across Layers:** Network firewalls (`DefaultAction = Deny`) block unauthorized IP traffic before authentication even occurs, `HTTPS-only` prevents credential sniffing in transit, Entra RBAC governs authorization, and **Defender for Storage** catches malicious payloads that bypass perimeter controls.
* **Trusted Services Bypass Is Required for Platform Telemetry:** When locking down a storage account firewall to `Selected networks`, always enable the **Trusted Microsoft Services** exception if you rely on Defender for Storage malware scanning, Azure Monitor diagnostics, or Azure Backup.
