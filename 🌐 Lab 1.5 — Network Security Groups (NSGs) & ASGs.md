# 🌐 Lab 1.5 — Network Security Groups (NSGs) & ASGs

> **Implementing Identity-Centric Micro-Segmentation with Application Security Groups, Stateful NSG Rules, and Azure Network Watcher Verification**

## 📋 Executive Summary

Relying on hardcoded IP addresses and CIDR ranges inside firewall rules creates brittle network configurations that break whenever virtual machines scale, redeploy, or change private IPs. **Application Security Groups (ASGs)** decouple network security policy from explicit IP addressing by allowing you to group network interfaces logically by workload tier (`Web`, `App`, `Database`) and reference those ASGs directly inside **Network Security Group (NSG)** rules.

In this hands-on lab, you will build a segmented two-tier virtual network (`snet-web` and `snet-db`), group workload network interfaces using **Application Security Groups** (`asg-web-tier` and `asg-db-tier`), author least-privilege **NSG rules** (including a custom `DenyAllIntraVNet` rule that overrides Azure's permissive `AllowVnetInBound` default rule), and validate runtime traffic decisions and **Effective Security Rules** using **Azure Network Watcher** (`IP Flow Verify` and `Effective Security Rules`).

### 🎯 Learning Objectives

* **Logical Workload Grouping (ASGs):** Create `asg-web-tier` and `asg-db-tier` Application Security Groups and associate them with workload Network Interface Cards (NICs) inside the same Virtual Network.
* **Micro-Segmented NSG Rule Authoring:** Override Azure's default `AllowVnetInBound` rule (`Priority 65000`) with an explicit `Deny-All-IntraVNet-Inbound` rule (`Priority 4000`) and allow only explicit ASG-to-ASG traffic (`asg-web-tier` $\rightarrow$ `asg-db-tier` on TCP `1433`).
* **Dual-Layer Evaluation Understanding:** Observe how Subnet-level NSGs and NIC-level NSGs evaluate sequentially (inbound: Subnet $\rightarrow$ NIC; outbound: NIC $\rightarrow$ Subnet).
* **Network Watcher Diagnostics:** Inspect **Effective Security Rules** on target NICs and run **IP Flow Verify** to prove `Allowed` vs. `Denied` packet flows without guessing.

---

## 🗺️ NSG + ASG Micro-Segmentation & Evaluation Architecture

```mermaid
flowchart LR
    subgraph Internet["🌍 External Client"]
        ADMIN["🧑‍💻 Admin Workstation<br/>(Trusted Public IPv4)"]
    end

    subgraph VNet["🔷 Virtual Network: vnet-sc500-lab15 (10.10.0.0/16)"]
        direction TB
        subgraph SubWeb["📦 Subnet: snet-web (10.10.1.0/24)"]
            NSG_WEB["🛡️ nsg-snet-web<br/>• P100: Allow HTTPS (443) from Trusted IP<br/>• P4000: Deny All VNet Inbound"]
            NIC_WEB["🔌 nic-vm-web-01 (10.10.1.4)<br/>🏷️ ASG: asg-web-tier"]
            VM_WEB["💻 vm-web-01"]
        end

        subgraph SubDB["📦 Subnet: snet-db (10.10.2.0/24)"]
            NSG_DB["🛡️ nsg-snet-db<br/>• P100: Allow TCP 1433 from asg-web-tier -> asg-db-tier ✅<br/>• P4000: Deny All VNet Inbound ❌"]
            NIC_DB["🔌 nic-vm-db-01 (10.10.2.4)<br/>🏷️ ASG: asg-db-tier"]
            VM_DB["🗄️ vm-db-01"]
        end
    end

    subgraph Watcher["🔭 Azure Network Watcher"]
        NW["📊 Effective Security Rules & IP Flow Verify<br/>• TCP 1433 (10.10.1.4 -> 10.10.2.4) = ALLOWED ✅<br/>• TCP 22 / 3389 (10.10.1.4 -> 10.10.2.4) = DENIED ❌"]
    end

    ADMIN -->|HTTPS 443| NSG_WEB --> NIC_WEB --- VM_WEB
    NIC_WEB -->|TCP 1433 Allowed via ASG| NSG_DB --> NIC_DB --- VM_DB
    NIC_DB -.->|Diagnostics & Packet Sim| NW

    style Internet fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000
    style VNet fill:#F8F9FA,stroke:#5C2D91,stroke-width:2px,color:#000
    style SubWeb fill:#E6F2FF,stroke:#005A9E,stroke-width:1.5px,color:#000
    style SubDB fill:#FFF8E6,stroke:#D83B01,stroke-width:1.5px,color:#000
    style Watcher fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000
    style NSG_DB fill:#DFF6DD,stroke:#107C10,stroke-width:1.5px,color:#000
```

---

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details |
| :--- | :--- |
| **Azure Subscription** | An active Azure subscription (Free Trial, Pay-As-You-Go, or Visual Studio subscription). |
| **Required Permissions** | `Network Contributor` + `Virtual Machine Contributor` (or `Contributor`) on the target resource group. |
| **Azure Network Watcher** | Enabled automatically in your deployment region (`Central India` or your chosen region) when a Virtual Network is created. |
| **ASG Architectural Constraint** | All Network Interfaces (NICs) assigned to an ASG must reside within the **same Virtual Network** (`vnet-sc500-lab15`). |
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Network`, and `Az.Compute` modules installed, or **Azure Cloud Shell**. |

---

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Segmented Virtual Network & Application Security Groups

1. Sign in to the [**Azure Portal**](https://portal.azure.com).
2. **Create Resource Group & Virtual Network:**
   * Navigate to **Virtual networks** > **Create**.
   * **Resource group:** Create new `rg-sc500-lab15-net`.
   * **Virtual network name:** `vnet-sc500-lab15` | **Region:** `Central India`.
   * On the **IP addresses** tab, set IPv4 address space to `10.10.0.0/16` and create two subnets:
     * `snet-web`: `10.10.1.0/24`
     * `snet-db`: `10.10.2.0/24`
   * Select **Review + create** > **Create**.
3. **Create Two Application Security Groups (ASGs):**
   * Search for **Application security groups** > **Create**.
   * **ASG 1:** Resource group `rg-sc500-lab15-net` | Name: `asg-web-tier` | Region: `Central India` > **Review + create** > **Create**.
   * **ASG 2:** Resource group `rg-sc500-lab15-net` | Name: `asg-db-tier` | Region: `Central India` > **Review + create** > **Create**.

### Phase B: Create Authoritative NSGs with ASG-Based Rules

By default, every Azure NSG includes built-in rule **`AllowVnetInBound` (Priority 65000)**, which permits *all* traffic between subnets inside a Virtual Network. To enforce Zero Trust micro-segmentation, we will add an explicit **`Deny-All-IntraVNet-Inbound` (Priority 4000)** rule and punch surgical ASG-based allow holes above it.

1. **Create & Configure `nsg-snet-db` (Database Tier Protection):**
   * Search for **Network security groups** > **Create** > Name: `nsg-snet-db` | Resource group: `rg-sc500-lab15-net` | Region: `Central India` > **Create**.
   * Open `nsg-snet-db` > **Settings** > **Inbound security rules** > **+ Add**:
     * **Rule 1 (Allow Web ASG to DB ASG on SQL TCP 1433):**
       * **Source:** `Application security group` | **Source ASG:** `asg-web-tier`
       * **Source port ranges:** `*`
       * **Destination:** `Application security group` | **Destination ASG:** `asg-db-tier`
       * **Service:** `MS SQL` (or `Custom` TCP port `1433`)
       * **Protocol:** `TCP` | **Action:** `Allow` | **Priority:** `100`
       * **Name:** `Allow-WebASG-To-DbASG-SQL-1433` > **Add**.
     * **Rule 2 (Block All Other Lateral VNet Traffic):**
       * **Source:** `Service Tag` | **Source service tag:** `VirtualNetwork`
       * **Source port ranges:** `*`
       * **Destination:** `Service Tag` | **Destination service tag:** `VirtualNetwork`
       * **Destination port ranges:** `*`
       * **Protocol:** `Any` | **Action:** `Deny` | **Priority:** `4000`
       * **Name:** `Deny-All-IntraVNet-Inbound` > **Add**.
2. **Create & Configure `nsg-snet-web` (Web Tier Protection):**
   * Create a second NSG named `nsg-snet-web` in `rg-sc500-lab15-net`.
   * Add an inbound rule allowing `HTTPS (TCP 443)` from your public IP (or `Internet` for lab simulation) to destination ASG `asg-web-tier` at **Priority `100`** (`Allow-HTTPS-To-WebASG`).
3. **Associate NSGs with Subnets:**
   * Open `vnet-sc500-lab15` > **Settings** > **Subnets**:
     * Select `snet-web` > set **Network security group** to `nsg-snet-web` > **Save**.
     * Select `snet-db` > set **Network security group** to `nsg-snet-db` > **Save**.

### Phase C: Deploy Lightweight Tier VMs & Attach ASGs to NICs

To inspect **Effective Security Rules** and run **IP Flow Verify**, Azure Network Watcher requires an active Network Interface attached to a running VM.

1. Deploy two ultra-low-cost Linux VMs (`Standard_B1s`, Ubuntu 22.04 LTS, **no Public IP** needed):
   * **`vm-web-01`:** Subnet `snet-web` (`10.10.1.4`) | NIC network security group: `None` (managed at subnet level).
   * **`vm-db-01`:** Subnet `snet-db` (`10.10.2.4`) | NIC network security group: `None` (managed at subnet level).
2. **Associate NICs with Application Security Groups:**
   * Open `vm-web-01` > **Networking** > **Application security groups** > **Configure the application security groups** > select `asg-web-tier` > **Save**.
   * Open `vm-db-01` > **Networking** > **Application security groups** > **Configure the application security groups** > select `asg-db-tier` > **Save**.

### Phase D: Validate Effective Security Rules & Packet Flows with Network Watcher

1. **Inspect Effective Security Rules:**
   * Navigate to **Network Watcher** > **Network diagnostic tools** > **Effective security rules** (or open `vm-db-01` > **Networking** > **Effective security rules**).
   * Select Subscription `rg-sc500-lab15-net`, Virtual Machine `vm-db-01`, and its Network Interface.
   * Expand the rules table and observe:
     * **`Allow-WebASG-To-DbASG-SQL-1433` (Priority 100):** Expanded automatically to the resolved private IP of `vm-web-01` (`10.10.1.4/32`) $\rightarrow$ `vm-db-01` (`10.10.2.4/32`).
     * **`Deny-All-IntraVNet-Inbound` (Priority 4000):** Overrides default `AllowVnetInBound` (`Priority 65000`).
2. **Run IP Flow Verify (Allowed vs. Denied Simulations):**
   * In **Network Watcher**, go to **Network diagnostic tools** > **IP flow verify**.
   * **Test Case 1 — Authorized SQL Traffic (Expected: `Access allowed`):**
     * **Target VM:** `vm-db-01` | **Direction:** `Inbound` | **Protocol:** `TCP`
     * **Local IP address:** `10.10.2.4` | **Local port:** `1433`
     * **Remote IP address:** `10.10.1.4` (`vm-web-01`) | **Remote port:** `50000`
     * Click **Check** $\rightarrow$ Returns **`Access allowed`** by security rule **`Allow-WebASG-To-DbASG-SQL-1433`**.
   * **Test Case 2 — Unauthorized SSH Lateral Movement (Expected: `Access denied`):**
     * Change **Local port** to `22` (keeping Remote IP `10.10.1.4`).
     * Click **Check** $\rightarrow$ Returns **`Access denied`** by security rule **`Deny-All-IntraVNet-Inbound`**.
   * **Test Case 3 — Rogue Subnet Source on Port 1433 (Expected: `Access denied`):**
     * Change **Local port** back to `1433`, and change **Remote IP address** to `10.10.1.99` (an IP inside `snet-web` that is *not* a member of `asg-web-tier`).
     * Click **Check** $\rightarrow$ Returns **`Access denied`** by **`Deny-All-IntraVNet-Inbound`**, proving ASG membership—not subnet CIDR—controls access!

---

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Network`, `Az.Compute`, `Az.Resources`) scripts to deploy the VNet, ASGs, NSGs, VMs, run programmatic **IP Flow Verify** checks, and tear down resources cleanly.

### 1️⃣ Connect & Initialize Variables

```powershell
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Network, Az.Compute -Scope CurrentUser -Force

Connect-AzAccount

$RgName   = "rg-sc500-lab15-net"
$Location = "centralindia"
$VNetName = "vnet-sc500-lab15"

# Secure credential for lightweight lab VMs (SSH/Password)
$AdminUser = "sc500admin"
$AdminPass = ConvertTo-SecureString "P@ssw0rd!SC500Net#2026" -AsPlainText -Force
$Cred      = New-Object System.Management.Automation.PSCredential ($AdminUser, $AdminPass)
```

### 2️⃣ Deploy Virtual Network, Subnets, and Application Security Groups

```powershell
# Create Resource Group
New-AzResourceGroup -Name $RgName -Location $Location

# Create Subnets & Virtual Network
$WebSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-web" -AddressPrefix "10.10.1.0/24"
$DbSubnet  = New-AzVirtualNetworkSubnetConfig -Name "snet-db"  -AddressPrefix "10.10.2.0/24"

$VNet = New-AzVirtualNetwork -Name $VNetName `
    -ResourceGroupName $RgName `
    -Location $Location `
    -AddressPrefix "10.10.0.0/16" `
    -Subnet $WebSubnet, $DbSubnet

# Create Application Security Groups (ASGs)
$AsgWeb = New-AzApplicationSecurityGroup -ResourceGroupName $RgName -Name "asg-web-tier" -Location $Location
$AsgDb  = New-AzApplicationSecurityGroup -ResourceGroupName $RgName -Name "asg-db-tier"  -Location $Location

Write-Host "Created VNet and ASGs (asg-web-tier, asg-db-tier)." -ForegroundColor Cyan
```

### 3️⃣ Create NSGs with ASG Rules & Associate to Subnets

```powershell
# --- DB Tier NSG Rules ---
$RuleAllowSql = New-AzNetworkSecurityRuleConfig -Name "Allow-WebASG-To-DbASG-SQL-1433" `
    -Description "Allow SQL 1433 strictly from Web ASG to DB ASG" `
    -Access "Allow" -Protocol "Tcp" -Direction "Inbound" -Priority 100 `
    -SourceApplicationSecurityGroup $AsgWeb `
    -SourcePortRange "*" `
    -DestinationApplicationSecurityGroup $AsgDb `
    -DestinationPortRange "1433"

$RuleDenyVNetDb = New-AzNetworkSecurityRuleConfig -Name "Deny-All-IntraVNet-Inbound" `
    -Description "Override default AllowVnetInBound (65000)" `
    -Access "Deny" -Protocol "*" -Direction "Inbound" -Priority 4000 `
    -SourceAddressPrefix "VirtualNetwork" -SourcePortRange "*" `
    -DestinationAddressPrefix "VirtualNetwork" -DestinationPortRange "*"

$NsgDb = New-AzNetworkSecurityGroup -Name "nsg-snet-db" `
    -ResourceGroupName $RgName -Location $Location `
    -SecurityRules $RuleAllowSql, $RuleDenyVNetDb

# --- Web Tier NSG Rules ---
$RuleAllowHttps = New-AzNetworkSecurityRuleConfig -Name "Allow-HTTPS-To-WebASG" `
    -Description "Allow HTTPS 443 to Web ASG" `
    -Access "Allow" -Protocol "Tcp" -Direction "Inbound" -Priority 100 `
    -SourceAddressPrefix "Internet" -SourcePortRange "*" `
    -DestinationApplicationSecurityGroup $AsgWeb `
    -DestinationPortRange "443"

$NsgWeb = New-AzNetworkSecurityGroup -Name "nsg-snet-web" `
    -ResourceGroupName $RgName -Location $Location `
    -SecurityRules $RuleAllowHttps

# Associate NSGs to Subnets
Set-AzVirtualNetworkSubnetConfig -Name "snet-web" -VirtualNetwork $VNet -AddressPrefix "10.10.1.0/24" -NetworkSecurityGroup $NsgWeb | Out-Null
Set-AzVirtualNetworkSubnetConfig -Name "snet-db"  -VirtualNetwork $VNet -AddressPrefix "10.10.2.0/24" -NetworkSecurityGroup $NsgDb  | Out-Null
$VNet | Set-AzVirtualNetwork | Out-Null

Write-Host "Associated NSGs to snet-web and snet-db." -ForegroundColor Green
```

### 4️⃣ Deploy Lightweight B1s VMs & Bind NICs to ASGs

```powershell
$VNet = Get-AzVirtualNetwork -Name $VNetName -ResourceGroupName $RgName
$SubWebObj = $VNet.Subnets | Where-Object { $_.Name -eq "snet-web" }
$SubDbObj  = $VNet.Subnets | Where-Object { $_.Name -eq "snet-db" }

# Create NICs bound to respective ASGs (No Public IPs)
$NicWeb = New-AzNetworkInterface -Name "nic-vm-web-01" -ResourceGroupName $RgName -Location $Location `
    -SubnetId $SubWebObj.Id -ApplicationSecurityGroup $AsgWeb

$NicDb = New-AzNetworkInterface -Name "nic-vm-db-01" -ResourceGroupName $RgName -Location $Location `
    -SubnetId $SubDbObj.Id -ApplicationSecurityGroup $AsgDb

# Helper function to deploy Standard_B1s Ubuntu VM
function New-LabVm {
    param([string]$VmName, [string]$NicId)
    $VmConfig = New-AzVMConfig -VMName $VmName -VMSize "Standard_B1s" |
        Set-AzVMOperatingSystem -Linux -ComputerName $VmName -Credential $Cred |
        Set-AzVMSourceImage -PublisherName "Canonical" -Offer "0001-com-ubuntu-server-jammy" -Skus "22_04-lts-gen2" -Version "latest" |
        Add-AzVMNetworkInterface -Id $NicId
    New-AzVM -ResourceGroupName $RgName -Location $Location -VM $VmConfig -AsJob
}

$Job1 = New-LabVm -VmName "vm-web-01" -NicId $NicWeb.Id
$Job2 = New-LabVm -VmName "vm-db-01"  -NicId $NicDb.Id

Write-Host "Deploying vm-web-01 and vm-db-01 in parallel..." -ForegroundColor Yellow
Wait-Job -Job $Job1, $Job2 | Receive-Job | Out-Null
Write-Host "Both VMs deployed and bound to ASGs." -ForegroundColor Green
```

### 5️⃣ Validate Effective Security Rules & Run Network Watcher IP Flow Verify

```powershell
# Retrieve Effective Security Rules on nic-vm-db-01
Write-Host "=== Effective Security Rules on nic-vm-db-01 ===" -ForegroundColor Cyan
Get-AzEffectiveNetworkSecurityGroup -NetworkInterfaceName "nic-vm-db-01" -ResourceGroupName $RgName |
    Select-Object -ExpandProperty EffectiveSecurityRules |
    Select-Object Name, Priority, Direction, Access, Protocol, SourceAddressPrefix, DestinationPortRange |
    Format-Table -AutoSize

# Run Network Watcher IP Flow Verify
$NW    = Get-AzNetworkWatcher -Location $Location
$VmDb  = Get-AzVM -ResourceGroupName $RgName -Name "vm-db-01"
$WebIp = (Get-AzNetworkInterface -Name "nic-vm-web-01" -ResourceGroupName $RgName).IpConfigurations[0].PrivateIpAddress
$DbIp  = (Get-AzNetworkInterface -Name "nic-vm-db-01"  -ResourceGroupName $RgName).IpConfigurations[0].PrivateIpAddress

Write-Host "`n=== Test 1: Allowed SQL 1433 ($WebIp -> $DbIp) ===" -ForegroundColor Cyan
Test-AzNetworkWatcherIPFlow -NetworkWatcher $NW -TargetVirtualMachineId $VmDb.Id `
    -Direction "Inbound" -Protocol "TCP" `
    -LocalIPAddress $DbIp -LocalPort "1433" `
    -RemoteIPAddress $WebIp -RemotePort "50000"

Write-Host "`n=== Test 2: Denied SSH 22 ($WebIp -> $DbIp) ===" -ForegroundColor Cyan
Test-AzNetworkWatcherIPFlow -NetworkWatcher $NW -TargetVirtualMachineId $VmDb.Id `
    -Direction "Inbound" -Protocol "TCP" `
    -LocalIPAddress $DbIp -LocalPort "22" `
    -RemoteIPAddress $WebIp -RemotePort "50000"
```

### 6️⃣ Cleanup Script (Post-Lab Teardown)

```powershell
# Delete Resource Group to immediately stop VM compute billing
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 1.5 Resource Group deleted cleanly." -ForegroundColor Gray
```

---

## 💰 Cost-Saving Best Practices

1. **Zero Public IP Addresses:** Never attach Public IPs to test tier VMs when validating internal VNet/ASG segmentation—Standard Public IPs incur hourly charges (\~\$0.005/hr each), whereas private NICs and ASGs are **\$0.00**.
2. **Use `Standard_B1s` Burstable VMs & Immediate Teardown:** `Standard_B1s` Linux VMs cost **\~\$0.01/hour** each. Run the `Remove-AzResourceGroup` script immediately after capturing your Network Watcher screenshots so a 1-hour lab costs **less than \$0.03 total**.
3. **Avoid Enabling NSG Flow Logs + Traffic Analytics Unless Needed:** NSG rules and Network Watcher `IP Flow Verify` / `Effective Security Rules` are **free**, whereas storing NSG Flow Logs in Storage + Log Analytics incurs ingestion charges.

---

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder |
| :--- | :--- | :--- |
| **1** | **NSG Inbound Rules (`nsg-snet-db`)** showing `Allow-WebASG-To-DbASG-SQL-1433` (`Priority 100`) and `Deny-All-IntraVNet-Inbound` (`Priority 4000`). | `![NSG ASG Rules](./screenshots/01-nsg-asg-rules.png)` |
| **2** | **Effective Security Rules (`nic-vm-db-01`)** showing ASGs dynamically expanded to resolved private IPv4 addresses. | `![Effective Security Rules](./screenshots/02-effective-security-rules.png)` |
| **3** | **IP Flow Verify — Allowed (`TCP 1433`)** confirming `Access allowed` from `vm-web-01` (`asg-web-tier`) to `vm-db-01` (`asg-db-tier`). | `![IP Flow Allowed](./screenshots/03-ip-flow-verify-allowed.png)` |
| **4** | **IP Flow Verify — Denied (`TCP 22` / Non-ASG IP)** confirming `Access denied` by `Deny-All-IntraVNet-Inbound`. | `![IP Flow Denied](./screenshots/04-ip-flow-verify-denied.png)` |

---

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: Application security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)
* 📖 [Microsoft Learn: Network security groups overview & default security rules](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
* 📖 [Microsoft Learn: Diagnose a virtual machine network traffic filter problem (IP Flow Verify)](https://learn.microsoft.com/en-us/azure/network-watcher/diagnose-vm-network-traffic-filtering-problem)
* 📖 [Microsoft Learn: View effective security rules for a network interface](https://learn.microsoft.com/en-us/azure/network-watcher/view-effective-security-rules)
* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

---

## 🎓 Key Takeaways from the Lab

* **Override Default `AllowVnetInBound` (`Priority 65000`):** Azure Virtual Networks allow full east-west communication between all subnets by default. True Zero Trust segmentation requires an explicit high-number `Deny` rule (`Priority 4000`) paired with narrow `Allow` rules (`Priority 100–3999`).
* **ASGs Eliminate Brittle CIDR Maintenance:** Binding NSG rules to **Application Security Groups** (`asg-web-tier` $\rightarrow$ `asg-db-tier`) allows workloads to scale out across new IPs automatically without modifying firewall rules—and blocks unauthorized VMs even if they sit in the same subnet.
* **Dual-Layer NSG Evaluation Order:** If you apply NSGs at both the **Subnet** and **NIC** levels, inbound packets must pass the **Subnet NSG first** and then the **NIC NSG second** (outbound evaluates **NIC NSG first**, then **Subnet NSG**). Prefer Subnet-level NSGs + ASGs for clean manageability unless single-NIC isolation is required.
* **Network Watcher Removes Guesswork:** Always use **Effective Security Rules** and **IP Flow Verify** to prove actual control-plane rule compilation rather than relying solely on visual rule inspection.
