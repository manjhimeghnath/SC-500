# 🔑 Lab 1.3 — Azure Key Vault Basics.

> **Centralizing Cryptographic Keys, Application Secrets, and TLS Certificates with Strict Control-Plane vs. Data-Plane Access Separation**

---

## 📋 Executive Summary

Hardcoding connection strings, API keys, passwords, or private signing certificates in application source code or configuration files exposes sensitive credentials to source-control leaks and lateral movement. **Azure Key Vault** provides a centralized, FIPS 140-validated cloud store for safeguarding cryptographic keys, secrets, and X.509 certificates, backed by **Soft-Delete** and **Purge Protection** resilience controls.

In this hands-on lab, you will deploy an **Azure Key Vault** configured with modern **Azure RBAC** data-plane authorization, populate it with a cryptographic **Key**, an application **Secret**, and a self-signed **Certificate**, and perform live access validation tests comparing **Azure RBAC data-plane permissions** (`Key Vault Secrets User`, `Key Vault Crypto Officer`, `Key Vault Certificates Officer`) against legacy **Vault Access Policies**—proving why management-plane `Contributor` access does *not* automatically grant data-plane secret retrieval.

### 🎯 Learning Objectives

* **Hardened Key Vault Deployment:** Provision a Standard-tier Azure Key Vault with **Soft-Delete**, **Purge Protection**, and **Azure RBAC** permission mode enabled.
* **Cryptographic Object Lifecycle:** Create and manage all three core Key Vault object types: **Keys** (RSA 2048/3072), **Secrets** (versioned key-value strings), and **Certificates** (self-signed X.509 certificates).
* **Control-Plane vs. Data-Plane Separation:** Demonstrate that Azure `Contributor` (control plane) can modify vault settings without reading secrets, while `Key Vault Secrets User` (data plane) can read secrets without modifying vault infrastructure.
* **RBAC vs. Vault Access Policy Comparison:** Compare granular scope-based **Azure RBAC** assignments (down to an individual secret) against legacy vault-wide **Vault Access Policies**.

---

## 🗺️ Key Vault Access Separation & Object Architecture

```mermaid
flowchart TB
    subgraph Identities["👤 Identities & Roles"]
        direction TB
        U1["🧑‍💻 Control-Plane Admin<br/>(Azure Contributor on RG)"]
        U2["🤖 App / Data-Plane Reader<br/>(Key Vault Secrets User)"]
        U3["🔐 Crypto / Cert Operator<br/>(Key Vault Crypto & Cert Officer)"]
    end

    subgraph ControlPlane["⚙️ Azure Management Plane (ARM)"]
        direction TB
        ARM["Vault Configuration & Networking<br/>(SKU, Soft-Delete, Purge Protection, Firewall)"]
    end

    subgraph DataPlane["🛡️ Azure Key Vault Data Plane (Azure RBAC)"]
        direction TB
        SEC["🤫 Secrets<br/>(sec-db-connection-string)"]
        KEY["🗝️ Cryptographic Keys<br/>(key-cmk-storage-rsa)"]
        CERT["📜 X.509 Certificates<br/>(cert-webapp-tls)"]
    end

    U1 -->|Allowed ✅| ARM
    U1 -.->|Denied ❌ No Data-Plane Role| SEC
    U2 -->|Read Secret Allowed ✅| SEC
    U2 -.->|Denied ❌ Cannot Modify Vault| ARM
    U3 -->|Manage Keys & Certs ✅| KEY & CERT

    style Identities fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style ControlPlane fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000
    style DataPlane fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style SEC fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000
    style KEY fill:#EDE3FA,stroke:#5C2D91,stroke-width:1.5px,color:#000
    style CERT fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000
```

---

## ✅ Prerequisites

Before starting this lab, ensure the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). |
| **Required Permissions** | `Owner` or (`Contributor` + `User Access Administrator`) on the target subscription or resource group so you can create the vault and assign data-plane RBAC roles. |
| **Test Identities** | Two test users from your Entra ID tenant (e.g., `rohan.verma@<yourdomain>.onmicrosoft.com` and `priya.sharma@<yourdomain>.onmicrosoft.com` from Lab 1.1). |
| **Naming Constraints** | Azure Key Vault names must be **globally unique**, **3–24 characters** long, and contain only **alphanumeric characters and hyphens** (e.g., `kv-sc500-lab13-<unique>`). |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, and `Az.KeyVault` modules installed, or **Azure Cloud Shell**. |

---

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy an RBAC-Enabled Azure Key Vault

1. Sign in to the [**Azure Portal**](https://portal.azure.com).
2. Navigate to **Key vaults** > **Create**.
3. On the **Basics** tab, configure:
   * **Subscription:** Select your active lab subscription.
   * **Resource group:** Create new `rg-sc500-lab13-kv`.
   * **Key vault name:** Enter a globally unique name, such as `kv-sc500-lab13-001` (append random digits if taken).
   * **Region:** `Central India` (or your nearest region).
   * **Pricing tier:** `Standard` *(HSM-backed keys require Premium; Standard is ideal for this lab)*.
   * **Days to retain deleted vaults:** `7` (minimum allowed).
   * **Purge protection:** Select **Enable purge protection** *(Note: Once enabled, purge protection cannot be disabled; vaults cannot be permanently purged until the retention period expires)*.
4. Select **Next: Access configuration**:
   * **Permission model:** Select **Azure role-based access control (recommended)**.
   * *(Note how the legacy "Vault access policy" option explicitly warns that Azure RBAC is the modern Microsoft recommendation).*
5. Select **Review + create** > **Create**, and wait for deployment to complete.
6. **Grant Yourself Initial Data-Plane Operator Access:**
   * Open your newly created Key Vault > **Access control (IAM)** > **Add** > **Add role assignment**.
   * Assign yourself **`Key Vault Administrator`** at the Key Vault scope so you can populate initial objects. *(Remember: Subscription `Owner` grants control-plane management, NOT automatic data-plane secret read/write in RBAC mode!)*

---

### Phase B: Store Keys, Secrets, and Certificates

Wait ~30 seconds for RBAC data-plane propagation, then create all three object types inside your Key Vault:

1. **Create a Secret:**
   * In the Key Vault left menu, go to **Objects** > **Secrets** > **Generate/Import**.
   * **Upload options:** `Manual`
   * **Name:** `sec-db-connection-string`
   * **Secret value:** `Server=tcp:sql-sc500.database.windows.net;Database=AppDB;Authentication=Active Directory Managed Identity;`
   * **Set expiration date:** Check and set to 90 days from today > **Create**.
2. **Create a Cryptographic Key:**
   * Go to **Objects** > **Keys** > **Generate/Import**.
   * **Options:** `Generate`
   * **Name:** `key-cmk-storage-rsa`
   * **Key type:** `RSA` | **RSA key size:** `2048`
   * **Enabled:** `Yes` > **Create**.
3. **Generate a Self-Signed Certificate:**
   * Go to **Objects** > **Certificates** > **Generate/Import**.
   * **Method of Certificate Creation:** `Generate`
   * **Certificate Name:** `cert-webapp-tls`
   * **Type of Certificate Authority (CA):** `Self-signed certificate`
   * **Subject:** `CN=portal.sc500lab.local`
   * **DNS Names:** `portal.sc500lab.local`
   * **Validity Period (in months):** `12`
   * **Content Type:** `PKCS #12` > **Create**.

---

### Phase C: Test Control-Plane vs. Data-Plane Access Separation (Azure RBAC)

Let's prove that control-plane privileges do not leak data-plane secrets, and test granular object-level RBAC scoping.

1. **Assign Control-Plane Only (`Contributor`) to `Rohan Verma`:**
   * Open `rg-sc500-lab13-kv` > **Access control (IAM)** > **Add role assignment**.
   * Assign **`Contributor`** to `Rohan Verma` at the Resource Group scope.
2. **Test Control-Plane Isolation:**
   * Open an InPrivate/Incognito browser window and sign in to `https://portal.azure.com` as `Rohan Verma`.
   * Navigate to your Key Vault > **Objects** > **Secrets**.
   * **Expected Result:** Rohan can view the Key Vault resource properties and tags (control plane), but clicking **Secrets** displays: *"The operation is not allowed by RBAC"* (data plane denied).
3. **Assign Granular Single-Secret RBAC (`Key Vault Secrets User`) to `Priya Sharma`:**
   * Back in your primary admin browser session, open the Key Vault > **Objects** > **Secrets** > click **`sec-db-connection-string`**.
   * In the left blade *inside the specific secret*, select **Access control (IAM)** > **Add role assignment**.
   * Assign **`Key Vault Secrets User`** to `Priya Sharma` at the **individual secret scope** (not the whole Key Vault).
4. **Test Single-Secret Isolation:**
   * Sign in to an InPrivate window as `Priya Sharma` > open the Key Vault > **Secrets** > `sec-db-connection-string` > click the current version > **Show Secret Value**.
   * **Expected Result:** Priya can read `sec-db-connection-string`, cannot modify or delete it, and cannot read **Keys** (`key-cmk-storage-rsa`) or **Certificates** (`cert-webapp-tls`).

---

### Phase D: Compare Legacy Vault Access Policies vs. Azure RBAC

To understand legacy environments and SC-500 migration scenarios, test how **Vault Access Policies** behave differently:

1. In your Key Vault, navigate to **Settings** > **Access configuration**.
2. Switch **Permission model** from `Azure role-based access control` to **`Vault access policy`** > click **Apply**.
3. Notice the immediate difference:
   * **No Object-Level Scoping:** Under **Access policies** > **Create**, permissions (`Get`, `List`, `Set`, `Delete`, `Purge`) apply to **all Secrets, Keys, or Certificates in the entire vault**—you cannot restrict a user to a single secret.
   * **No PIM / Condition Support:** Vault access policies cannot natively use Azure RBAC ABAC conditions or standard Azure IAM role assignment blades.
   * **2-Step Selection Trap:** In Vault Access Policy mode, a user who only has `Get` without `List` cannot browse secrets in the Azure Portal UI (though they can fetch by exact URI via SDK/CLI).
4. **Restore Recommended Posture:**
   * Return to **Settings** > **Access configuration**, switch back to **`Azure role-based access control (recommended)`**, and click **Apply**.

---

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.KeyVault`, `Az.Resources`) scripts to deploy the hardened Key Vault, create keys/secrets/certificates, configure granular RBAC separation, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.KeyVault -Scope CurrentUser -Force

Connect-AzAccount

$RgName        = "rg-sc500-lab13-kv"
$Location      = "centralindia"
$RandomSuffix  = Get-Random -Minimum 1000 -Maximum 9999
$KvName        = "kv-sc500-lab13-$RandomSuffix"
$CurrentUserId = (Get-AzADUser -SignedIn).Id

Write-Host "Deploying Key Vault: $KvName in $RgName" -ForegroundColor Cyan
```

### 2️⃣ Deploy RBAC-Enabled Key Vault with Soft-Delete & Purge Protection

```powershell
# Create Resource Group
$RG = New-AzResourceGroup -Name $RgName -Location $Location

# Deploy Standard Key Vault with Azure RBAC Authorization & Purge Protection
$KV = New-AzKeyVault -VaultName $KvName `
    -ResourceGroupName $RgName `
    -Location $Location `
    -Sku "Standard" `
    -EnableRbacAuthorization `
    -SoftDeleteRetentionInDays 7 `
    -EnablePurgeProtection

# Assign 'Key Vault Administrator' to current operator for initial object seeding
New-AzRoleAssignment -ObjectId $CurrentUserId `
    -RoleDefinitionName "Key Vault Administrator" `
    -Scope $KV.ResourceId

Write-Host "Waiting 20 seconds for RBAC data-plane propagation..." -ForegroundColor Yellow
Start-Sleep -Seconds 20
```

### 3️⃣ Create Secret, Cryptographic Key, and Self-Signed Certificate

```powershell
# 1. Create Secret
$SecretPlain = "Server=tcp:sql-sc500.database.windows.net;Database=AppDB;Authentication=Active Directory Managed Identity;"
$SecretSecure = ConvertTo-SecureString -String $SecretPlain -AsPlainText -Force
$Expires = (Get-Date).AddDays(90)

$Secret = Set-AzKeyVaultSecret -VaultName $KvName `
    -Name "sec-db-connection-string" `
    -SecretValue $SecretSecure `
    -Expires $Expires

# 2. Create RSA 2048 Cryptographic Key
$Key = Add-AzKeyVaultKey -VaultName $KvName `
    -Name "key-cmk-storage-rsa" `
    -Destination "Software" `
    -KeyType "RSA" `
    -Size 2048

# 3. Generate Self-Signed X.509 Certificate
$CertPolicy = New-AzKeyVaultCertificatePolicy -SecretContentType "application/x-pkcs12" `
    -SubjectName "CN=portal.sc500lab.local" `
    -DnsNames "portal.sc500lab.local" `
    -IssuerName "Self" `
    -ValidityInMonths 12 `
    -RenewAtNumberOfDaysBeforeExpiry 30

Add-AzKeyVaultCertificate -VaultName $KvName `
    -Name "cert-webapp-tls" `
    -CertificatePolicy $CertPolicy

Write-Host "Successfully created Secret, Key, and Certificate in $KvName." -ForegroundColor Green
```

### 4️⃣ Configure & Audit Control-Plane vs. Data-Plane RBAC Separation

```powershell
# Retrieve test users (from Lab 1.1)
$Domain = (Get-AzTenant).DefaultDomain
$Rohan  = Get-AzADUser -UserPrincipalName "rohan.verma@$Domain" -ErrorAction SilentlyContinue
$Priya  = Get-AzADUser -UserPrincipalName "priya.sharma@$Domain" -ErrorAction SilentlyContinue

if ($Rohan) {
    # Grant Control-Plane ONLY (Contributor on Resource Group)
    New-AzRoleAssignment -ObjectId $Rohan.Id `
        -RoleDefinitionName "Contributor" `
        -Scope $RG.ResourceId
    Write-Host "Assigned RG Contributor (Control Plane only) to Rohan Verma." -ForegroundColor Cyan
}

if ($Priya) {
    # Grant Data-Plane ONLY scoped to a SINGLE Secret
    $SingleSecretScope = "$($KV.ResourceId)/secrets/sec-db-connection-string"
    New-AzRoleAssignment -ObjectId $Priya.Id `
        -RoleDefinitionName "Key Vault Secrets User" `
        -Scope $SingleSecretScope
    Write-Host "Assigned Key Vault Secrets User (Single-Secret Scope) to Priya Sharma." -ForegroundColor Cyan
}

# Audit all RBAC assignments on the Key Vault and its child objects
Get-AzRoleAssignment -Scope $KV.ResourceId |
    Select-Object DisplayName, SignInName, RoleDefinitionName, Scope |
    Format-Table -AutoSize
```

### 5️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Delete Resource Group (Key Vault enters Soft-Deleted state for 7 days)
Remove-AzResourceGroup -Name $RgName -Force

# Inspect Soft-Deleted Key Vaults
Get-AzKeyVault -InRemovedState | Select-Object VaultName, Location, DeletionDate, ScheduledPurgeDate

# Note: Because Purge Protection is enabled, Remove-AzKeyVault -InRemovedState -Purge
# will intentionally fail until the 7-day retention period elapses.
```

---

## 💰 Cost-Saving Best Practices

1. **Choose `Standard` SKU Over `Premium`:** `Standard` tier Key Vaults store software-protected keys and cost **\$0.03 per 10,000 transactions** (virtually **\$0.00** for a lab with ~20 operations). Only select `Premium` when explicitly testing HSM-backed keys (`RSA-HSM` / `EC-HSM`), which incur ~\$1.00/key/month.
2. **Avoid Accidental HSM Key Creation:** Even on a `Premium` vault, charges only accrue per active HSM key version. Always use `-Destination "Software"` in lab scripts unless testing HSM compliance.
3. **Understand Purge Protection Retention Behavior:** When you enable **Purge Protection** with a `7`-day retention period, the soft-deleted vault remains reserved in Azure for 7 days after `Remove-AzResourceGroup`, incurring **\$0.00** storage/transaction cost during retention, though that exact vault name cannot be reused until purged.
4. **Reuse a Single Vault Across Labs:** Keep `kv-sc500-lab13-<id>` intact if you plan to immediately execute **Lab 2.2 (Managed Identities)** and **Lab 2.3 (Private Endpoints)**, avoiding repeated provisioning overhead.

---

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **Key Vault Access Configuration** showing `Azure role-based access control (recommended)` and `Purge protection: Enabled`. | `![KV Access Configuration](./screenshots/01-kv-rbac-purge-protection.png)` |
| **2** | **Key Vault Objects Inventory** showing `sec-db-connection-string`, `key-cmk-storage-rsa`, and `cert-webapp-tls` enabled. | `![KV Objects Inventory](./screenshots/02-kv-keys-secrets-certs.png)` |
| **3** | **Control-Plane Isolation Proof** showing `Rohan Verma` (`Contributor`) receiving *RBAC authorization denied* on the Secrets blade. | `![Control Plane Isolation](./screenshots/03-kv-contributor-denied-secrets.png)` |
| **4** | **Single-Secret Data-Plane Access** showing `Priya Sharma` (`Key Vault Secrets User` scoped to one secret) viewing the secret value. | `![Single Secret RBAC](./screenshots/04-kv-single-secret-rbac-success.png)` |

---

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Azure Key Vault basic concepts](https://learn.microsoft.com/en-us/azure/key-vault/general/basic-concepts)
* 📖 [Microsoft Learn: Provide access to Key Vault keys, certificates, and secrets with an Azure role-based access control](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
* 📖 [Microsoft Learn: Migrate from vault access policies to an Azure role-based access control permission model](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration)
* 📖 [Microsoft Learn: Azure Key Vault soft-delete and purge protection overview](https://learn.microsoft.com/en-us/azure/key-vault/general/soft-delete-overview)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

---

## 🎓 Key Takeaways from the Lab

* **Control Plane vs. Data Plane Separation:** Built-in Azure management roles (`Owner`, `Contributor`, `Reader`) govern the **Key Vault resource itself** (networking, tags, SKU, deletion) and **never** grant permission to read secrets, unwrap keys, or export certificates when Azure RBAC mode is enabled.
* **Azure RBAC Outperforms Vault Access Policies:** Azure RBAC enables **granular object-level scoping** (e.g., granting an app read access to *one* secret rather than every secret in the vault), supports **Privileged Identity Management (PIM)** just-in-time elevation, and audits cleanly through unified Azure IAM blades.
* **Purge Protection Prevents Insider / Ransomware Destruction:** Soft-delete alone allows a compromised administrator to immediately purge deleted keys/secrets. Enabling **Purge Protection** guarantees an immutable recovery window (`7` to `90` days) during which cryptographic material cannot be permanently destroyed.
* **RBAC Propagation Latency:** Newly assigned Azure Key Vault data-plane RBAC roles can take **15–60 seconds** to propagate across edge tokens—always factor a brief retry/wait into automated CI/CD or PowerShell deployment scripts.
