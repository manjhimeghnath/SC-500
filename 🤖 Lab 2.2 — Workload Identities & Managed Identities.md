# 🤖 Lab 2.2 — Workload Identities & Managed Identities

> **Eliminating Hardcoded Credentials by Authenticating Compute Workloads to Azure Key Vault and Blob Storage via Entra Managed Identities**

## 📋 Executive Summary

Static application secrets—such as service principal client secrets, storage account keys, and database passwords—introduce severe operational and security risks: they leak into source repositories, expire unexpectedly, and require complex rotation pipelines. **Microsoft Entra Managed Identities** solve the "secret zero" bootstrap problem by providing Azure resources with an automatically managed identity in Microsoft Entra ID, enabling workloads to request short-lived OAuth 2.0 tokens directly from the **Azure Instance Metadata Service (IMDS)** without storing a single credential in code or configuration.

In this hands-on lab, you will configure both **System-Assigned Managed Identities** (1:1 lifecycle bound to a specific resource) and **User-Assigned Managed Identities** (standalone Azure resources shared across multiple compute nodes). You will grant least-privilege data-plane RBAC permissions on **Azure Key Vault** and **Azure Storage** (with Shared Key access disabled), and execute live token-acquisition and data-plane retrieval tests directly from inside an Azure Virtual Machine without secrets.

### 🎯 Learning Objectives

* **System-Assigned vs. User-Assigned Identities:** Deploy a standalone **User-Assigned Managed Identity** (`uami-sc500-shared-app`) and enable a **System-Assigned Managed Identity** on an Azure Virtual Machine (`vm-sc500-lab22`).
* **Zero-Secret Data-Plane Authorization:** Grant `Key Vault Secrets User` (scoped to a single secret) and `Storage Blob Data Reader` (on a Shared-Key-disabled Storage Account) to your managed identities.
* **IMDS Token Acquisition & Verification:** Query the local **Azure Instance Metadata Service (`169.254.169.254`)** from inside the VM to mint Entra access tokens for both identities and fetch protected secrets and blobs via REST/CLI without credentials.
* **Lifecycle & Blast-Radius Comparison:** Validate how deleting a VM automatically purges its System-Assigned identity while leaving a User-Assigned identity intact for rapid failover or scale-set reuse.

## 🗺️ Managed Identity Token Flow & Access Architecture Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Admin as 🧑‍💻 Security Engineer
    participant Entra as 🪪 Microsoft Entra ID<br/>(Service Principals)
    participant VM as 💻 Azure VM (vm-sc500-lab22)<br/>[SAMI + UAMI Attached]
    participant IMDS as 🔌 Azure IMDS Endpoint<br/>(169.254.169.254)
    participant KV as 🔑 Azure Key Vault<br/>(RBAC Mode)
    participant STG as 🗄️ Azure Storage<br/>(Shared Key Disabled)

    Admin->>Entra: Enable System-Assigned MI & Create User-Assigned MI
    Admin->>KV: Assign 'Key Vault Secrets User' to SAMI (Single Secret)
    Admin->>STG: Assign 'Storage Blob Data Reader' to UAMI (Container)
    
    Note over VM,IMDS: Zero Secrets Stored on Disk or Environment Variables
    VM->>IMDS: GET /metadata/identity/oauth2/token (resource=vault.azure.net)
    IMDS->>Entra: Validate VM Identity & Request Token
    Entra-->>IMDS: Short-Lived JWT Access Token (SAMI)
    IMDS-->>VM: Return Access Token
    VM->>KV: HTTPS GET Secret (Authorization: Bearer <SAMI_Token>)
    KV-->>VM: Return Secret Value ✅

    VM->>IMDS: GET /metadata/identity/oauth2/token (resource=storage.azure.com, client_id=<UAMI>)
    IMDS-->>VM: Return Access Token (UAMI)
    VM->>STG: HTTPS GET Blob (Authorization: Bearer <UAMI_Token>)
    STG-->>VM: Return Blob Content ✅
```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). |
| **Required Permissions** | `Contributor` + `User Access Administrator` (or `Owner`) on the target subscription/resource group so you can create VMs, Managed Identities, Key Vaults, Storage Accounts, and RBAC assignments. |
| **Network Connectivity** | Outbound HTTPS (`TCP 443`) from the lab VM to Azure Key Vault and Azure Storage (plus SSH `TCP 22` from your workstation IP or **Azure Bastion / Serial Console / Run Command**). |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.ManagedServiceIdentity`, `Az.Compute`, `Az.KeyVault`, and `Az.Storage` modules installed, or **Azure Cloud Shell**. |

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Foundation Targets (Key Vault & Storage Without Shared Keys)

1. Sign in to the [**Azure Portal**](https://portal.azure.com).
2. **Create Resource Group:** `rg-sc500-lab22-mi` in `Central India` (or your nearest region).
3. **Deploy an RBAC-Enabled Key Vault:**
   * Create a Standard Key Vault named `kv-sc500-lab22-<random4digits>` in `rg-sc500-lab22-mi`.
   * Under **Access configuration**, ensure **Azure role-based access control (recommended)** is selected.
   * Assign yourself **`Key Vault Administrator`** under **Access control (IAM)**, wait 30 seconds, and create a secret under **Objects** > **Secrets**:
     * **Name:** `sec-api-gateway-token`
     * **Value:** `Bearer-ZeroTrust-ManagedIdentity-Verified-2026`
4. **Deploy a Hardened Storage Account (Shared Key Disabled):**
   * Create a Storage Account named `stsc500lab22<random5digits>` (`Standard_LRS`) in `rg-sc500-lab22-mi`.
   * On the **Advanced** tab, **uncheck** *Enable storage account key access* (`AllowSharedKeyAccess = false`) and **uncheck** *Allow enabling anonymous access on individual containers*.
   * Assign yourself **`Storage Blob Data Contributor`** under **Access control (IAM)**, create a private container named `app-config`, and upload a small text file named `runtime-settings.json` containing:
     ```json
     {"environment": "production", "authMode": "UserAssignedManagedIdentity"}
     ```

### Phase B: Provision User-Assigned Managed Identity & Compute Workload

1. **Create a User-Assigned Managed Identity (UAMI):**
   * Search for **Managed Identities** > **Create**.
   * **Subscription:** Your lab subscription | **Resource group:** `rg-sc500-lab22-mi` | **Region:** `Central India`.
   * **Name:** `uami-sc500-shared-app` > **Review + create** > **Create**.
   * Once created, open `uami-sc500-shared-app` > **Overview** and copy its **Client ID** (GUID) and **Object (principal) ID**.
2. **Deploy a Lightweight Linux Compute Workload (`vm-sc500-lab22`):**
   * Navigate to **Virtual machines** > **Create** > **Azure virtual machine**.
   * **Resource group:** `rg-sc500-lab22-mi` | **Virtual machine name:** `vm-sc500-lab22` | **Region:** `Central India`.
   * **Image:** `Ubuntu Server 22.04 LTS - x64 Gen2` | **Size:** `Standard_B1s`.
   * **Inbound port rules:** Select `None` *(we will use **Azure VM Run Command** from the portal—zero public IP required!)*.
   * On the **Management** tab, under **Identity**:
     * Check **Enable system assigned managed identity** (`On`).
     * Under **User assigned**, click **+ Add** > select **`uami-sc500-shared-app`** > **Add**.
   * Select **Review + create** > **Create**.

### Phase C: Assign Least-Privilege Data-Plane RBAC to Both Managed Identities

1. **Grant System-Assigned Identity Access to Key Vault Secret:**
   * Open your Key Vault (`kv-sc500-lab22-...`) > **Objects** > **Secrets** > click **`sec-api-gateway-token`**.
   * Select **Access control (IAM)** > **Add** > **Add role assignment**.
   * **Role:** **`Key Vault Secrets User`** > **Next**.
   * **Assign access to:** Select **`Managed identity`** > **+ Select members** > **Managed identity:** `Virtual machine` > select **`vm-sc500-lab22`** > **Select**.
   * Click **Review + assign** twice.
2. **Grant User-Assigned Identity Access to Blob Container:**
   * Open your Storage Account (`stsc500lab22...`) > **Data storage** > **Containers** > click **`app-config`**.
   * Select **Access control (IAM)** > **Add** > **Add role assignment**.
   * **Role:** **`Storage Blob Data Reader`** > **Next**.
   * **Assign access to:** Select **`Managed identity`** > **+ Select members** > **Managed identity:** `User-assigned managed identity` > select **`uami-sc500-shared-app`** > **Select**.
   * Click **Review + assign** twice.

### Phase D: Validate Secretless Authentication via IMDS Inside the VM

Instead of exposing SSH to the internet, use **Azure VM Run Command** to execute bash commands directly inside `vm-sc500-lab22` over the Azure control plane.

1. Open `vm-sc500-lab22` in the Azure Portal > **Operations** > **Run command** > **RunShellScript**.
2. **Test 1 — Fetch Key Vault Secret Using System-Assigned Managed Identity (SAMI):**
   * Paste the script below (replacing `<your-kv-name>`) and click **Run**:
     ```bash
     # 1. Request Entra ID OAuth2 token for Key Vault from local IMDS using System-Assigned MI
     KV_TOKEN=$(curl -s -H "Metadata:true" \
       "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net" \
       | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

     # 2. Call Key Vault Data-Plane REST API using Bearer Token (No Secrets!)
     curl -s -H "Authorization: Bearer $KV_TOKEN" \
       "https://<your-kv-name>.vault.azure.net/secrets/sec-api-gateway-token?api-version=7.4"
     ```
   * **Expected Output:** JSON response containing `"value": "Bearer-ZeroTrust-ManagedIdentity-Verified-2026"`.
3. **Test 2 — Fetch Storage Blob Using User-Assigned Managed Identity (UAMI):**
   * Paste the script below (replacing `<your-stg-name>` and `<uami-client-id>`) and click **Run**:
     ```bash
     # 1. Request Entra ID OAuth2 token for Azure Storage specifying the UAMI client_id
     STG_TOKEN=$(curl -s -H "Metadata:true" \
       "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F&client_id=<uami-client-id>" \
       | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

     # 2. Download Blob from Shared-Key-Disabled Storage Account
     curl -s -H "Authorization: Bearer $STG_TOKEN" \
       -H "x-ms-version: 2021-08-06" \
       "https://<your-stg-name>.blob.core.windows.net/app-config/runtime-settings.json"
     ```
   * **Expected Output:** `{"environment": "production", "authMode": "UserAssignedManagedIdentity"}`.
4. **Negative Boundary Check:**
   * Try requesting `runtime-settings.json` using `$KV_TOKEN` or without passing `client_id=<uami-client-id>` (which defaults to the System-Assigned MI)—Azure Storage immediately returns **`403 AuthorizationPermissionMismatch`**, proving strict isolation between SAMI and UAMI permissions.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.ManagedServiceIdentity`, `Az.Compute`, `Az.KeyVault`, `Az.Storage`) scripts to deploy the entire secretless workload architecture, assign RBAC roles, execute remote IMDS verification via `Invoke-AzVMRunCommand`, and clean up cleanly.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.ManagedServiceIdentity, Az.Compute, Az.KeyVault, Az.Storage -Scope CurrentUser -Force

Connect-AzAccount

$RgName        = "rg-sc500-lab22-mi"
$Location      = "centralindia"
$RandomSuffix  = Get-Random -Minimum 10000 -Maximum 99999
$KvName        = "kv-sc500-lab22-$($RandomSuffix.ToString().Substring(0,4))"
$StgName       = "stsc500lab22$RandomSuffix"
$UamiName      = "uami-sc500-shared-app"
$VmName        = "vm-sc500-lab22"
$CurrentUserId = (Get-AzADUser -SignedIn).Id

$AdminUser     = "sc500admin"
$AdminPass     = ConvertTo-SecureString "P@ssw0rd!SC500MI#2026" -AsPlainText -Force
$Cred          = New-Object System.Management.Automation.PSCredential ($AdminUser, $AdminPass)

Write-Host "Lab 2.2 Targets -> KV: $KvName | Storage: $StgName | VM: $VmName" -ForegroundColor Cyan
```

### 2️⃣ Deploy Key Vault, Hardened Storage, and User-Assigned Managed Identity

```powershell
# Create Resource Group
$RG = New-AzResourceGroup -Name $RgName -Location $Location

# 1. Create RBAC-Enabled Key Vault & Seed Secret
$KV = New-AzKeyVault -VaultName $KvName -ResourceGroupName $RgName -Location $Location -Sku "Standard" -EnableRbacAuthorization
New-AzRoleAssignment -ObjectId $CurrentUserId -RoleDefinitionName "Key Vault Administrator" -Scope $KV.ResourceId | Out-Null

# 2. Create Storage Account with Shared Key Access Disabled
$Stg = New-AzStorageAccount -ResourceGroupName $RgName -Name $StgName -Location $Location `
    -SkuName "Standard_LRS" -Kind "StorageV2" -EnableHttpsTrafficOnly $true `
    -AllowBlobPublicAccess $false -AllowSharedKeyAccess $false
New-AzRoleAssignment -ObjectId $CurrentUserId -RoleDefinitionName "Storage Blob Data Contributor" -Scope $Stg.Id | Out-Null

# 3. Create User-Assigned Managed Identity (UAMI)
$UAMI = New-AzUserAssignedIdentity -ResourceGroupName $RgName -Name $UamiName -Location $Location

Write-Host "Waiting 20 seconds for operator RBAC propagation..." -ForegroundColor Yellow
Start-Sleep -Seconds 20

# Seed Key Vault Secret
$SecretVal = ConvertTo-SecureString "Bearer-ZeroTrust-ManagedIdentity-Verified-2026" -AsPlainText -Force
Set-AzKeyVaultSecret -VaultName $KvName -Name "sec-api-gateway-token" -SecretValue $SecretVal | Out-Null

# Seed Private Blob Container & JSON File
$Ctx = New-AzStorageContext -StorageAccountName $StgName -UseConnectedAccount
New-AzStorageContainer -Name "app-config" -Context $Ctx -Permission Off | Out-Null
$JsonFile = Join-Path $env:TEMP "runtime-settings.json"
'{"environment": "production", "authMode": "UserAssignedManagedIdentity"}' | Out-File -FilePath $JsonFile -Encoding utf8
Set-AzStorageBlobContent -File $JsonFile -Container "app-config" -Blob "runtime-settings.json" -Context $Ctx -Force | Out-Null
```

### 3️⃣ Deploy Virtual Machine with Both System-Assigned & User-Assigned Identities

```powershell
# Create Private Virtual Network & NIC (No Public IP needed when using Invoke-AzVMRunCommand)
$Subnet = New-AzVirtualNetworkSubnetConfig -Name "snet-app" -AddressPrefix "10.22.1.0/24"
$VNet   = New-AzVirtualNetwork -Name "vnet-sc500-lab22" -ResourceGroupName $RgName -Location $Location -AddressPrefix "10.22.0.0/16" -Subnet $Subnet
$Nic    = New-AzNetworkInterface -Name "nic-$VmName" -ResourceGroupName $RgName -Location $Location -SubnetId $VNet.Subnets[0].Id

# Configure VM with BOTH SystemAssigned AND UserAssigned Managed Identities
$VmConfig = New-AzVMConfig -VMName $VmName -VMSize "Standard_B1s" |
    Set-AzVMOperatingSystem -Linux -ComputerName $VmName -Credential $Cred |
    Set-AzVMSourceImage -PublisherName "Canonical" -Offer "0001-com-ubuntu-server-jammy" -Skus "22_04-lts-gen2" -Version "latest" |
    Add-AzVMNetworkInterface -Id $Nic.Id

$VmConfig = Set-AzVMIdentity -VM $VmConfig -SystemAssignedUserAssigned -IdentityID $UAMI.Id

Write-Host "Deploying $VmName with SAMI + UAMI..." -ForegroundColor Yellow
$VM = New-AzVM -ResourceGroupName $RgName -Location $Location -VM $VmConfig

# Refresh VM object to retrieve the auto-generated System-Assigned PrincipalId
$VmIdentityInfo = Get-AzVM -ResourceGroupName $RgName -Name $VmName
$SamiPrincipalId = $VmIdentityInfo.Identity.PrincipalId
Write-Host "SAMI Principal ID: $SamiPrincipalId | UAMI Client ID: $($UAMI.ClientId)" -ForegroundColor Green
```

### 4️⃣ Assign Scoped Data-Plane RBAC to SAMI and UAMI

```powershell
# 1. Assign 'Key Vault Secrets User' to System-Assigned MI (Single-Secret Scope)
New-AzRoleAssignment -ObjectId $SamiPrincipalId `
    -RoleDefinitionName "Key Vault Secrets User" `
    -Scope "$($KV.ResourceId)/secrets/sec-api-gateway-token"

# 2. Assign 'Storage Blob Data Reader' to User-Assigned MI (Container Scope)
New-AzRoleAssignment -ObjectId $UAMI.PrincipalId `
    -RoleDefinitionName "Storage Blob Data Reader" `
    -Scope "$($Stg.Id)/blobServices/default/containers/app-config"

Write-Host "Waiting 25 seconds for Managed Identity RBAC propagation..." -ForegroundColor Yellow
Start-Sleep -Seconds 25
```

### 5️⃣ Execute Remote IMDS Secretless Validation via `Invoke-AzVMRunCommand`

```powershell
$BashScript = @"
echo "=== 1. Fetching Key Vault Secret via System-Assigned Managed Identity ==="
KV_TOKEN=`$(curl -s -H "Metadata:true" "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fvault.azure.net" | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")
curl -s -H "Authorization: Bearer `$KV_TOKEN" "https://$KvName.vault.azure.net/secrets/sec-api-gateway-token?api-version=7.4"

echo -e "\n\n=== 2. Fetching Storage Blob via User-Assigned Managed Identity ==="
STG_TOKEN=`$(curl -s -H "Metadata:true" "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https%3A%2F%2Fstorage.azure.com%2F&client_id=$($UAMI.ClientId)" | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")
curl -s -H "Authorization: Bearer `$STG_TOKEN" -H "x-ms-version: 2021-08-06" "https://$StgName.blob.core.windows.net/app-config/runtime-settings.json"
"@

$Result = Invoke-AzVMRunCommand -ResourceGroupName $RgName -VMName $VmName -CommandId "RunShellScript" -ScriptString $BashScript
Write-Host $Result.Value[0].Message -ForegroundColor Green
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Deleting the Resource Group deletes the VM (and automatically purges its System-Assigned MI),
# while User-Assigned MIs are deleted alongside the Resource Group.
Remove-AzResourceGroup -Name $RgName -Force
Remove-Item -Path $JsonFile -ErrorAction SilentlyContinue
Write-Host "Lab 2.2 resources cleaned up cleanly." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Managed Identities Are 100% Free (`$0.00`):** Both **System-Assigned** and **User-Assigned** Managed Identities incur zero Entra ID or Azure consumption fees.
2. **Use `Invoke-AzVMRunCommand` Instead of Azure Bastion or Public IPs:** Running validation commands via **VM Run Command** eliminates the cost of an **Azure Bastion** host (~\$0.19/hr) and avoids **Public IPv4** charges while keeping your VM completely isolated from the public internet.
3. **Run `Standard_B1s` and Delete Immediately Post-Validation:** A `Standard_B1s` Linux VM costs **~\$0.01/hour**. Deleting `rg-sc500-lab22-mi` right after capturing your output keeps total lab spend under **\$0.02**.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **VM Identity Blade (`vm-sc500-lab22`)** showing both **System assigned (`On`)** with Object ID and **User assigned (`uami-sc500-shared-app`)** attached. | `![VM Managed Identities](./screenshots/01-vm-system-user-assigned-mi.png)` |
| **2** | **Key Vault Secret IAM** showing `vm-sc500-lab22` assigned `Key Vault Secrets User` scoped strictly to `sec-api-gateway-token`. | `![KV SAMI RBAC](./screenshots/02-kv-secret-sami-rbac.png)` |
| **3** | **Storage Container IAM** showing `uami-sc500-shared-app` assigned `Storage Blob Data Reader` on `app-config` (with Shared Key disabled). | `![Storage UAMI RBAC](./screenshots/03-storage-container-uami-rbac.png)` |
| **4** | **VM Run Command / PowerShell Output** proving live IMDS token retrieval and successful secret + blob fetch without credentials. | `![IMDS Secretless Output](./screenshots/04-imds-secretless-fetch-output.png)` |

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Managed identities for Azure resources overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
* 📖 [Microsoft Learn: How to use managed identities for Azure resources on an Azure VM to acquire an access token (IMDS)](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)
* 📖 [Microsoft Learn: Best practice recommendations for managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations)
* 📖 [Microsoft Learn: Authorize access to blobs using Microsoft Entra ID](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **System-Assigned vs. User-Assigned Selection Criteria:**
  * Choose **System-Assigned MI** for single-instance workloads where the identity lifecycle should match the resource (when the VM or App Service is deleted, its Entra service principal is automatically deleted).
  * Choose **User-Assigned MI** when multiple compute nodes (e.g., VM Scale Sets, AKS node pools, multi-region web apps) share the same downstream permissions, or when you must pre-assign RBAC permissions *before* provisioning the compute resource.
* **Explicit `client_id` Disambiguation:** When a compute resource has *multiple* User-Assigned Managed Identities (or both SAMI and UAMI), calling the IMDS endpoint without `client_id` defaults to the **System-Assigned Managed Identity**. Always pass `client_id=<UAMI_Client_ID>` (or `DefaultAzureCredential(managed_identity_client_id=...)` in Azure SDKs) when authenticating as a UAMI.
* **IMDS Is Link-Local & Non-Routable:** The metadata endpoint (`169.254.169.254`) is accessible *only* from inside the Azure compute instance itself and requires the `Metadata: true` HTTP header to mitigate Server-Side Request Forgery (SSRF) attacks.
