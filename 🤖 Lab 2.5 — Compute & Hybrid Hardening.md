# 💻 Lab 2.5 — Compute & Hybrid Hardening

> **Securing Virtual Machines and Hybrid/Multicloud Servers with Disk Encryption, Azure Bastion, Just-in-Time (JIT) Access, and Microsoft Defender for Servers**

## 📋 Executive Summary

Exposing management ports (`SSH TCP 22` or `RDP TCP 3389`) directly to the public internet, leaving OS/data disks unencrypted or tied to weak key management, and operating inconsistent security controls across Azure VMs, on-premises servers, and multicloud instances create severe lateral movement risks. Modern compute security combines zero-public-IP administrative access, time-bound Just-in-Time (JIT) port control, disk encryption, and unified workload protection.

In this hands-on lab, you will harden an Azure Virtual Machine (`vm-sc500-lab25`) and explore hybrid/multicloud onboarding via **Azure Arc**. You will configure **disk encryption** (Azure Disk Encryption / Encryption at Host / CMK), deploy **Azure Bastion** for browser-based RDP/SSH without exposing public IPs, configure **Just-in-Time (JIT) VM access** in Microsoft Defender for Cloud, enable **Microsoft Defender for Servers**, and walk through **Azure Arc connected machine onboarding** for hybrid and multicloud servers.

### 🎯 Learning Objectives

* **Compute Disk Encryption:** Configure disk encryption on virtual machine OS/data disks using Azure Key Vault / Encryption at Host principles and inspect encryption status.

* **Zero-Public-IP Management with Azure Bastion:** Deploy `AzureBastionSubnet` and an Azure Bastion host to connect to VMs over TLS (`TCP 443`) from the Azure Portal without assigning public IP addresses to target VMs.

* **Just-in-Time (JIT) VM Access:** Configure a JIT VM access policy in Microsoft Defender for Cloud to lock down management ports by default and open time-bound access (`22` / `3389`) only upon approved request.

* **Microsoft Defender for Servers:** Enable Defender for Servers (Plan 1 or Plan 2) to provide endpoint threat detection, vulnerability/posture insights, and JIT integration.

* **Hybrid & Multicloud Onboarding (Azure Arc):** Generate an Azure Arc onboarding script (`azcmagent`) / service principal onboarding workflow for connecting on-premises or AWS/GCP servers into Azure governance and Defender/Sentinel monitoring.

## 🗺️ Compute & Hybrid Hardening Architecture Diagram

```

flowchart TB
    subgraph Admin["👤 Administrator - Azure Portal / Entra ID"]
        U["🛡️ Security / Infra Admin<br/>MFA + RBAC verified"]
    end

    subgraph VNet["🔷 Virtual Network vnet-sc500-lab25 - 10.25.0.0/16"]
        subgraph BastionSub["🏰 AzureBastionSubnet - 10.25.1.0/26"]
            BASTION["🔐 Azure Bastion host<br/>TLS 443 from browser"]
        end
        subgraph WorkloadSub["📦 snet-compute - 10.25.2.0/24"]
            NSG["🧱 NSG<br/>22 / 3389 allowed from Bastion subnet<br/>or opened on request by JIT"]
            VM["💻 Azure VM vm-sc500-lab25<br/>• No public IP ❌<br/>• Managed disks encrypted 🔒<br/>• Defender for Servers agent"]
        end
    end

    subgraph ControlPlane["☁️ Azure Control Plane and Defender"]
        MDC["🛡️ Microsoft Defender for Cloud<br/>• Defender for Servers<br/>• JIT VM access policy<br/>• Alerts and recommendations"]
        KV["🔑 Azure Key Vault<br/>customer-managed key"]
        DES["🗝️ Disk Encryption Set"]
        ARCSVC["🔗 Azure Arc service"]
    end

    subgraph Hybrid["🌐 Hybrid and multicloud servers - on-prem / AWS / GCP"]
        ARC["🔗 Azure Arc Connected Machine agent<br/>azcmagent"]
    end

    U -->|"HTTPS 443 browser session"| BASTION
    BASTION -->|"Private IP - SSH 22 or RDP 3389"| NSG
    NSG --> VM
    MDC -->|"JIT creates temporary NSG allow rules"| NSG
    VM -->|"Agent telemetry"| MDC
    KV -.->|"Key for disk encryption"| DES
    DES -.->|"Encrypts managed disks"| VM
    ARC -->|"Outbound HTTPS 443"| ARCSVC
    ARCSVC -->|"Onboards to Defender for Servers"| MDC

    style Admin fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style VNet fill:#F8F9FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style BastionSub fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style WorkloadSub fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000
    style ControlPlane fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style Hybrid fill:#EDE3FA,stroke:#5C2D91,stroke-width:2px,color:#000


```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Pay-As-You-Go or Visual Studio subscription) with quota for a `Standard_B1s` or `Standard_B2s` VM and Azure Bastion. | 
| **Required Permissions** | `Owner` or (`Virtual Machine Contributor` + `Network Contributor` + `Key Vault Administrator` + `Security Admin`) on the target subscription/resource group. | 
| **Cost Awareness (CRITICAL)** | **Azure Bastion** and **Microsoft Defender for Servers** incur hourly/monthly prorated charges while active. Plan to run this lab in a single focused session and run the teardown script immediately afterward. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Compute`, `Az.Network`, `Az.KeyVault`, and `Az.Security` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Virtual Network, Azure Bastion & Hardened VM (No Public IP)

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. **Create Resource Group:** `rg-sc500-lab25-compute` in `Central India` (or your nearest region).

3. **Create Virtual Network (`vnet-sc500-lab25`):**

   * Address space: `10.25.0.0/16`

   * Subnets:

     * **`AzureBastionSubnet`**: `10.25.1.0/26` *(exact name required; minimum `/26`)*

     * **`snet-compute`**: `10.25.2.0/24`

4. **Deploy Virtual Machine (`vm-sc500-lab25`):**

   * Create a Linux VM (`Ubuntu Server 22.04 LTS - x64 Gen2`, size `Standard_B1s` or `Standard_B2s`) in `rg-sc500-lab25-compute` / `Central India`.

   * On **Networking**: select `vnet-sc500-lab25`, subnet `snet-compute`, and **Public IP: `None`** (no public IP address on the VM).

   * Enable **System assigned managed identity** under **Management** (useful for Defender/Arc/Key Vault workflows).

5. **Deploy Azure Bastion (`bas-sc500-lab25`):**

   * Search for **Bastions** > **Create**.

   * **Resource group:** `rg-sc500-lab25-compute` | **Name:** `bas-sc500-lab25` | **Region:** `Central India`.

   * **Tier:** `Basic` (or `Developer` if available in your region/subscription for lower lab cost) | **Virtual network:** `vnet-sc500-lab25` | **Subnet:** `AzureBastionSubnet` (auto-selected).

   * Create a new Standard Public IP for Bastion (`pip-bastion-sc500`) > **Review + create** > **Create**.

6. **Connect via Azure Bastion:**

   * Once Bastion finishes provisioning, open `vm-sc500-lab25` > **Connect** > **Bastion**, enter your VM username/password or SSH private key, and click **Connect** to open an encrypted browser session over TLS `443` without a public IP on the VM.

### Phase B: Configure Disk Encryption

1. **Key Vault & Disk Encryption Setup:**

   * Create a **Standard** Key Vault (`kv-sc500-lab25-<random4digits>`) in `rg-sc500-lab25-compute` with **Soft-delete** (`7` days) and **Purge protection** enabled.

   * For **Azure Disk Encryption (ADE)** on Linux/Windows VMs, enable disk encryption support on the Key Vault (`EnabledForDiskEncryption = true`) or use **Encryption at Host** / **Customer-Managed Keys (CMK)** on Disk Encryption Sets depending on your VM SKU and disk type.

2. **Verify Disk Encryption Status:**

   * Open `vm-sc500-lab25` > **Settings** > **Disks** and review OS/data disk encryption settings (`SSE with platform-managed key` or `Encryption at host` / `Disk encryption set`).

### Phase C: Enable Microsoft Defender for Servers & Configure Just-in-Time (JIT) VM Access

1. **Enable Defender for Servers:**

   * Search for **Microsoft Defender for Cloud** > **Management** > **Environment settings** > select your subscription.

   * Turn **Servers** **On** (Plan 1 or Plan 2) > click **Save**.

2. **Configure Just-in-Time (JIT) VM Access:**

   * In **Microsoft Defender for Cloud**, go to **General** > **Workload protections** (or search **Just-in-time VM access**).

   * Under **Not configured**, select `vm-sc500-lab25` and click **Enable JIT on VM**.

   * Configure port `22` (`SSH`, protocol `TCP`, allowed source IP `*` or your specific IP/CIDR, **Max request time:** `3` hours) > click **Save**.

   * Verify `vm-sc500-lab25` moves under **Configured**; when requested in **Request access**, Defender temporarily creates a high-priority NSG allow rule for the approved duration and removes it automatically upon expiration.

### Phase D: Hybrid & Multicloud Server Onboarding (Azure Arc)

1. Navigate to **Azure Arc** > **Infrastructure** > **Machines** > **Add** > **Add a machine**.

2. Select **Add single server** or **Add multiple servers** > click **Generate script**.

3. Choose:

   * **Region:** `Central India` (or your target Arc region)

   * **Operating system:** `Linux` or `Windows`

   * **Connectivity method:** `Public endpoint` (or `Private link scope` / `Proxy server` for locked-down hybrid networks)

4. Review the generated `azcmagent connect` script parameters (`--resource-group`, `--tenant-id`, `--location`, `--subscription-id`, `--cloud AzureCloud`, and service principal / interactive auth) that you would run on an on-premises server, AWS EC2 instance, or GCP Compute Engine VM to bring it under Azure RBAC, Azure Policy, Defender for Servers, and Microsoft Sentinel.

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Compute`, `Az.Network`, `Az.KeyVault`, `Az.Security`, `Az.Resources`) scripts to provision the VNet, Azure Bastion, VM (without public IP), Key Vault with disk encryption enabled, Defender for Servers, JIT VM access policy, and clean up post-lab.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Compute, Az.Network, Az.KeyVault, Az.Security -Scope CurrentUser -Force

Connect-AzAccount

$RgName       = "rg-sc500-lab25-compute"
$Location     = "centralindia"
$RandomSuffix = Get-Random -Minimum 1000 -Maximum 9999
$VNetName     = "vnet-sc500-lab25"
$VmName       = "vm-sc500-lab25"
$BastionName  = "bas-sc500-lab25"
$KvName       = "kv-sc500-lab25-$RandomSuffix"

$AdminUser    = "sc500admin"
$AdminPass    = ConvertTo-SecureString "P@ssw0rd!SC500Lab#2026" -AsPlainText -Force
$Cred         = New-Object System.Management.Automation.PSCredential ($AdminUser, $AdminPass)

Write-Host "Lab 2.5 Targets -> VNet: $VNetName | VM: $VmName | Bastion: $BastionName | KV: $KvName" -ForegroundColor Cyan
```

### 2️⃣ Deploy VNet, Azure Bastion & VM Without Public IP

```powershell
New-AzResourceGroup -Name $RgName -Location $Location | Out-Null

# 1. Create VNet with AzureBastionSubnet (/26) and snet-compute (/24)
$BastionSubnet = New-AzVirtualNetworkSubnetConfig -Name "AzureBastionSubnet" -AddressPrefix "10.25.1.0/26"
$ComputeSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-compute" -AddressPrefix "10.25.2.0/24"
$VNet = New-AzVirtualNetwork -Name $VNetName -ResourceGroupName $RgName -Location $Location `
    -AddressPrefix "10.25.0.0/16" -Subnet $BastionSubnet, $ComputeSubnet

# 2. Create NIC in snet-compute with NO Public IP
$SubCompObj = ($VNet.Subnets | Where-Object { $_.Name -eq "snet-compute" })
$Nic = New-AzNetworkInterface -Name "nic-$VmName" -ResourceGroupName $RgName -Location $Location `
    -SubnetId $SubCompObj.Id

# 3. Deploy Linux VM with System-Assigned Managed Identity
$VmConfig = New-AzVMConfig -VMName $VmName -VMSize "Standard_B1s" |
    Set-AzVMOperatingSystem -Linux -ComputerName $VmName -Credential $Cred |
    Set-AzVMSourceImage -PublisherName "Canonical" -Offer "0001-com-ubuntu-server-jammy" -Skus "22_04-lts-gen2" -Version "latest" |
    Add-AzVMNetworkInterface -Id $Nic.Id |
    Set-AzVMIdentity -SystemAssigned

New-AzVM -ResourceGroupName $RgName -Location $Location -VM $VmConfig | Out-Null

# 4. Deploy Azure Bastion Host (Basic SKU)
$BastionPip = New-AzPublicIpAddress -Name "pip-bastion-sc500" -ResourceGroupName $RgName `
    -Location $Location -AllocationMethod "Static" -Sku "Standard"

Write-Host "Deploying Azure Bastion ($BastionName)..." -ForegroundColor Yellow
New-AzBastion -ResourceGroupName $RgName -Name $BastionName `
    -PublicIpAddress $BastionPip -VirtualNetwork $VNet -Sku "Basic" | Out-Null

Write-Host "Deployed VNet, VM (no public IP), and Azure Bastion." -ForegroundColor Green
```

### 3️⃣ Configure Key Vault for Disk Encryption & Enable Defender for Servers

```powershell
# 1. Create Key Vault enabled for Disk Encryption with Soft-Delete & Purge Protection
$KV = New-AzKeyVault -VaultName $KvName -ResourceGroupName $RgName -Location $Location `
    -Sku "Standard" -EnabledForDiskEncryption -EnableRbacAuthorization `
    -SoftDeleteRetentionInDays 7 -EnablePurgeProtection

# 2. Enable Microsoft Defender for Servers
Set-AzSecurityPricing -Name "VirtualMachines" -PricingTier "Standard"

Get-AzSecurityPricing -Name "VirtualMachines" | Select-Object Name, PricingTier | Format-Table -AutoSize
```

### 4️⃣ Configure Just-in-Time (JIT) VM Access Policy

```powershell
$VM = Get-AzVM -ResourceGroupName $RgName -Name $VmName

$JitPolicy = @(
    @{
        Number                     = 22
        Protocol                   = "*"
        AllowedSourceAddressPrefix = @("*")
        MaxRequestAccessDuration   = "PT3H"
    }
)

$JitVmConfig = @(
    @{
        Id    = $VM.Id
        Ports = $JitPolicy
    }
)

Set-AzJitNetworkAccessPolicy -Kind "Basic" -Location $Location `
    -Name "default" -ResourceGroupName $RgName -VirtualMachines $JitVmConfig

Get-AzJitNetworkAccessPolicy -ResourceGroupName $RgName |
    Select-Object Name, ProvisioningState, @{N="VirtualMachines";E={$_.VirtualMachines.Id}} | Format-Table -AutoSize
```

### 5️⃣ Cleanup Script (Post-Lab Teardown — Run Immediately After Validation)

```powershell
# Delete Resource Group immediately to stop Azure Bastion, Defender for Servers & VM billing
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 2.5 Resource Group deleted cleanly." -ForegroundColor Gray
```

## 💰 Cost-Saving Best Practices

1. **Delete Immediately After Capturing Screenshots:** **Azure Bastion** (\~\$0.19/hr for Basic) and **Defender for Servers** bill continuously while active. Run `Remove-AzResourceGroup` right after finishing your checks so a 1-hour lab stays minimal.

2. **Keep Target VMs Without Public IPs:** Omitting public IP addresses on workload VMs eliminates public IP charges and shrinks external attack surface while still allowing secure Bastion access and `Invoke-AzVMRunCommand` automation.

3. **Use `Standard_B1s` for Lab Compute:** Choose burstable `Standard_B1s` instances for non-production labs and avoid leaving idle VMs running overnight.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **VM Networking & Bastion Session** showing `vm-sc500-lab25` with no public IP and an active Bastion connection. | `![Azure Bastion VM](./screenshots/01-azure-bastion-vm-connection.png)` | 
| **2** | **Disk Encryption & Key Vault** showing disk encryption settings and `kv-sc500-lab25-...` enabled for disk encryption. | `![Disk Encryption](./screenshots/02-vm-disk-encryption-kv.png)` | 
| **3** | **JIT VM Access Policy** showing `vm-sc500-lab25` configured under Just-in-Time VM access for port `22`. | `![JIT VM Access](./screenshots/03-jit-vm-access-policy.png)` | 
| **4** | **Defender for Servers & Azure Arc Onboarding** showing Defender for Servers enabled and Arc machine onboarding script/blade. | `![Defender and Arc](./screenshots/04-defender-servers-arc-onboarding.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is Azure Bastion?](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview)

* 📖 [Microsoft Learn: Just-in-time (JIT) VM access overview](https://learn.microsoft.com/en-us/defender-for-cloud/just-in-time-access-overview)

* 📖 [Microsoft Learn: Azure Disk Encryption for Linux VMs / Windows VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption-overview)

* 📖 [Microsoft Learn: What is Microsoft Defender for Servers?](https://learn.microsoft.com/en-us/defender-for-cloud/defender-for-servers-introduction)

* 📖 [Microsoft Learn: Connect hybrid machines to Azure with Azure Arc-enabled servers](https://learn.microsoft.com/en-us/azure/azure-arc/servers/overview)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Bastion + No Public IP Eliminates Direct Internet Exposure:** Placing management access behind **Azure Bastion** over TLS (`443`) lets you keep workload VMs free of public IP addresses while still providing browser-based SSH/RDP.

* **JIT Access Enforces Time-Bound Port Control:** Just-in-Time VM access keeps sensitive management ports closed by default and opens NSG rules only for a bounded window (`PT3H` or less) when authorized.

* **Azure Arc Unifies Hybrid & Multicloud Governance:** Onboarding servers outside Azure via **Azure Arc** brings on-premises and AWS/GCP machines under consistent Azure RBAC, Azure Policy, Defender for Servers, and Microsoft Sentinel controls.
