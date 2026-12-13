# 🛡️ Lab A1: Hub-Spoke, Virtual WAN & Virtual Network Manager Topology
> *Architecting a zero-trust, centrally inspected Azure network backbone combining Virtual Network Manager security admin rules, NSG/ASG micro-segmentation, Azure Firewall inspection, and Private Link / Microsoft Entra Private Access.*

---

## 📋 Executive Summary

Modern enterprise Azure environments require strict east-west and north-south segmentation without creating unmanageable peering and firewall rule sprawl. In **Lab A1**, you will build and validate a segmented **Hub-and-Spoke** topology (with design alignment to **Azure Virtual WAN** routing principles) governed by **Azure Virtual Network Manager (AVNM)**.

You will implement:
* **Centralized Hub & Spoke VNets:** A dedicated `hub` VNet hosting `AzureFirewallSubnet` and `AzureBastionSubnet`, paired with isolated workload spokes (`spoke-app`, `spoke-data`, and `spoke-identity`).
* **AVNM Security Admin Rules:** Tenant/subscription-scale security rules enforced ahead of or alongside NSGs using Network Groups.
* **NSG & Application Security Group (ASG) Boundaries:** Role-based workload micro-segmentation (`ASG-Web`, `ASG-App`, `ASG-DB`) tied to Network Security Groups.
* **Azure Firewall Inspection:** Forced tunneling / User-Defined Routes (UDRs) steering spoke-to-spoke and outbound egress traffic through Azure Firewall.
* **Private Link & Entra Private Access:** Private DNS resolution and Private Endpoints for PaaS resources, alongside architectural and connector readiness for **Microsoft Entra Private Access** (Zero Trust Network Access for private apps).

---

## ✅ Prerequisites

Before starting the lab, ensure you have the following in place:

1. **Azure Subscription & Permissions:**
   * Active Azure subscription with **Owner** or **User Access Administrator + Network Contributor** rights on the target resource group/subscription.
   * Resource providers registered: `Microsoft.Network`, `Microsoft.PrivateDns`, `Microsoft.KeyVault`, `Microsoft.Storage`.
2. **Workstation & Tooling:**
   * **Azure PowerShell (`Az` module)** installed (`Install-Module -Name Az -Scope CurrentUser -Repository PSGallery -Force`).
   * **Azure CLI** (optional, helpful for quick verification) and **Git** for committing the lab to your repository.
3. **Microsoft Entra ID Readiness (for Entra Private Access):**
   * Microsoft Entra ID P1/P2 or Microsoft Entra Suite licensing (as applicable) if deploying an Entra Private Network Connector in a dedicated connector subnet.
4. **IP Addressing Plan (Non-Overlapping CIDRs):**
   * Hub VNet (`vnet-lba1-hub`): `10.10.0.0/16`
     * `AzureFirewallSubnet`: `10.10.1.0/26` (minimum `/26` required for Azure Firewall)
     * `AzureBastionSubnet`: `10.10.2.0/26` (minimum `/26` required for Azure Bastion)
     * `snet-mgmt-jump`: `10.10.3.0/24`
   * App Spoke (`vnet-lba1-app`): `10.20.0.0/16` (`snet-web` `10.20.1.0/24`, `snet-app` `10.20.2.0/24`)
   * Data Spoke (`vnet-lba1-data`): `10.30.0.0/16` (`snet-data` `10.30.1.0/24`, `snet-privatelink` `10.30.2.0/24`)

---

## 🛠️ How to Perform the Lab

Execute the steps in sequence via the **Azure Portal** (using the Automation section below if you prefer scripted provisioning).

### Step 1: Create Resource Group & Hub-Spoke Virtual Networks
1. Create a resource group (for example, `rg-laba1-netsec`) in your preferred Azure region.
2. Create `vnet-lba1-hub` (`10.10.0.0/16`) with `AzureFirewallSubnet` (`10.10.1.0/26`), `AzureBastionSubnet` (`10.10.2.0/26`), and `snet-mgmt-jump` (`10.10.3.0/24`).
3. Create `vnet-lba1-app` (`10.20.0.0/16`) with `snet-web` (`10.20.1.0/24`) and `snet-app` (`10.20.2.0/24`).
4. Create `vnet-lba1-data` (`10.30.0.0/16`) with `snet-data` (`10.30.1.0/24`) and `snet-privatelink` (`10.30.2.0/24`) with network policies disabled on Private Link subnets as needed.

### Step 2: Configure VNet Peering & Route Tables (UDRs)
1. Peer `vnet-lba1-hub` bidirectionally with `vnet-lba1-app` and `vnet-lba1-data`, enabling **Allow forwarded traffic** on all peerings and **Allow gateway transit / Use remote gateways** as appropriate.
2. Create a route table (`rt-spoke-to-hub-fw`) associated with spoke subnets:
   * Add a route for `0.0.0.0/0` (or spoke-to-spoke prefixes such as `10.20.0.0/16` and `10.30.0.0/16`) pointing to **Virtual appliance** set to the Azure Firewall private IP (`10.10.1.4` or your deployed Firewall private IP).

### Step 3: Deploy Azure Firewall & Inspection Rules
1. Deploy **Azure Firewall** (`azfw-laba1-hub`) into `AzureFirewallSubnet` with a Standard/Premium SKU and a new Public IP.
2. Note the Firewall's **private IP address**.
3. Configure **Network Rule Collection** and **Application Rule Collection** (or Firewall Policy) to explicitly allow required spoke-to-spoke traffic (e.g., `snet-web` -> `snet-app` on TCP `8080`/`443`, `snet-app` -> `snet-data` on TCP `1433`/`5432`) and block unauthorized lateral movement by default.

### Step 4: Stand Up Azure Virtual Network Manager (AVNM) & Security Admin Rules
1. Create an **Azure Virtual Network Manager** instance (`avnm-laba1-global`) covering your target subscription/scope with **Connectivity** and **Security Admin** features enabled.
2. Create a **Network Group** (`ng-spokes-all`) and add `vnet-lba1-app` and `vnet-lba1-data` as members (static or Azure Policy-backed dynamic membership).
3. Create a **Security Admin Configuration** (`sac-laba1-baseline`) with a rule collection targeting `ng-spokes-all`:
   * Add a high-priority **Deny** rule for high-risk management ports (`22`, `3389`) from broad ranges (`Internet` / `0.0.0.0/0`), and an **Allow** rule only from `snet-mgmt-jump` (`10.10.3.0/24`).
4. Deploy the Security Admin Configuration to the target region(s).

### Step 5: Apply ASGs & NSG Micro-Segmentation
1. Create **Application Security Groups (ASGs)**: `asg-web`, `asg-app`, and `asg-db` in the lab resource group.
2. Create **Network Security Groups (NSGs)** for `snet-web`, `snet-app`, and `snet-data`:
   * Restrict inbound traffic to specific source ASGs or subnets rather than broad CIDR blocks.
   * Deny direct `snet-web` -> `snet-data` access so database traffic must traverse the application tier and Azure Firewall.
3. Associate each NSG with its respective subnet.

### Step 6: Configure Private Link, Private DNS & Entra Private Access Readiness
1. Create a target PaaS resource (such as an **Azure Storage Account** with blob/file access or **Azure Key Vault**), disable public network access if testing strict private access, and create a **Private Endpoint** inside `snet-privatelink` (`10.30.2.0/24`).
2. Create a **Private DNS Zone** (e.g., `privatelink.blob.core.windows.net`), link it to the Hub and Spoke VNets, and register the Private Endpoint's A record.
3. For **Microsoft Entra Private Access** (Entra Internet Access / Entra Private Access):
   * Plan a dedicated connector subnet/host group in the hub or management tier for the **Microsoft Entra Private Network Connector** so users authenticate via Entra ID (Conditional Access, MFA, device compliance) before reaching private apps/subnets without exposing public endpoints.
   * *(Note: If using **Azure Virtual WAN** instead of a classic Hub-Spoke VNet, Hub Router, Azure Firewall Manager, and VNet connections replace manual hub peering and UDRs while preserving AVNM, NSG/ASG, Private Link, and Entra Private Access patterns.)*

### Step 7: Validate Connectivity, Routing & Security Enforcement
1. Deploy a lightweight test VM in `snet-web` and `snet-app` (or use **Azure Network Watcher -> Next Hop / IP Flow Verify**).
2. Verify:
   * **Next Hop** for spoke traffic points to the Azure Firewall private IP.
   * **IP Flow Verify** confirms allowed app flows pass and unauthorized flows are blocked.
   * **DNS resolution** from a spoke resolves the Private Endpoint to its `10.30.2.x` private IP.
   * **AVNM Security Admin rules** block unauthorized SSH/RDP while permitting approved jump-host paths.

---

## ⚙️ Automation (PowerShell)

The following PowerShell script provisions the core lab topology using the `Az` module. Review and adjust variables at the top before running.

```powershell
#Requires -Modules Az.Accounts, Az.Network, Az.PrivateDns, Az.Resources

[CmdletBinding()]
param (
    [string]$Location = "centralindia",
    [string]$ResourceGroupName = "rg-laba1-netsec",
    [string]$Prefix = "laba1"
)

$ErrorActionPreference = "Stop"

# --- Step 1: Resource Group & Virtual Networks ---
Write-Host "[1/6] Creating Resource Group and VNets..." -ForegroundColor Cyan
$rg = New-AzResourceGroup -Name $ResourceGroupName -Location $Location -Force

$fwSubnet      = New-AzVirtualNetworkSubnetConfig -Name "AzureFirewallSubnet" -AddressPrefix "10.10.1.0/26"
$bastionSubnet = New-AzVirtualNetworkSubnetConfig -Name "AzureBastionSubnet"  -AddressPrefix "10.10.2.0/26"
$mgmtSubnet    = New-AzVirtualNetworkSubnetConfig -Name "snet-mgmt-jump"      -AddressPrefix "10.10.3.0/24"

$vnetHub = New-AzVirtualNetwork `
    -Name "vnet-$Prefix-hub" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -AddressPrefix "10.10.0.0/16" `
    -Subnet @($fwSubnet, $bastionSubnet,$mgmtSubnet)

$webSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-web" -AddressPrefix "10.20.1.0/24"
$appSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-app" -AddressPrefix "10.20.2.0/24"

$vnetApp = New-AzVirtualNetwork `
    -Name "vnet-$Prefix-app" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -AddressPrefix "10.20.0.0/16" `
    -Subnet @($webSubnet, $appSubnet)

$dataSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-data"       -AddressPrefix "10.30.1.0/24"
$plSubnet   = New-AzVirtualNetworkSubnetConfig -Name "snet-privatelink" -AddressPrefix "10.30.2.0/24" -PrivateEndpointNetworkPolicies "Disabled"

$vnetData = New-AzVirtualNetwork `
    -Name "vnet-$Prefix-data" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -AddressPrefix "10.30.0.0/16" `
    -Subnet @($dataSubnet,$plSubnet)

# --- Step 2: VNet Peerings ---
Write-Host "[2/6] Configuring bidirectional VNet peerings..." -ForegroundColor Cyan
Add-AzVirtualNetworkPeering -Name "peer-hub-to-app"  -VirtualNetwork $vnetHub  -RemoteVirtualNetworkId$vnetApp.Id  -AllowForwardedTraffic
Add-AzVirtualNetworkPeering -Name "peer-app-to-hub"  -VirtualNetwork $vnetApp  -RemoteVirtualNetworkId$vnetHub.Id  -AllowForwardedTraffic
Add-AzVirtualNetworkPeering -Name "peer-hub-to-data" -VirtualNetwork $vnetHub  -RemoteVirtualNetworkId$vnetData.Id -AllowForwardedTraffic
Add-AzVirtualNetworkPeering -Name "peer-data-to-hub" -VirtualNetwork $vnetData -RemoteVirtualNetworkId$vnetHub.Id  -AllowForwardedTraffic

# --- Step 3: Azure Firewall & Route Table ---
Write-Host "[3/6] Deploying Azure Firewall and Route Table..." -ForegroundColor Cyan
$fwPip = New-AzPublicIpAddress `
    -Name "pip-azfw-$Prefix" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -AllocationMethod Static `
    -Sku Standard

$azFw = New-AzFirewall `
    -Name "azfw-$Prefix-hub" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -VirtualNetwork $vnetHub `
    -PublicIpAddress $fwPip `
    -SkuName AZFW_VNet `
    -SkuTier Standard

$fwPrivateIp =$azFw.IpConfigurations[0].PrivateIpAddress
Write-Host "Azure Firewall Private IP: $fwPrivateIp" -ForegroundColor Green

$rtSpoke = New-AzRouteTable `
    -Name "rt-$Prefix-spoke-to-fw" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location

Add-AzRouteConfig `
    -Name "route-default-to-fw" `
    -RouteTable $rtSpoke `
    -AddressPrefix "0.0.0.0/0" `
    -NextHopType "Virtual Appliance" `
    -NextHopIpAddress $fwPrivateIp | Set-AzRouteTable

# Associate route table with spoke subnets
$vnetApp = Get-AzVirtualNetwork -Name "vnet-$Prefix-app" -ResourceGroupName $ResourceGroupName
($vnetApp.Subnets | Where-Object Name -eq "snet-web").RouteTable = $rtSpoke
($vnetApp.Subnets | Where-Object Name -eq "snet-app").RouteTable = $rtSpoke
Set-AzVirtualNetwork -VirtualNetwork $vnetApp | Out-Null

$vnetData = Get-AzVirtualNetwork -Name "vnet-$Prefix-data" -ResourceGroupName $ResourceGroupName
($vnetData.Subnets | Where-Object Name -eq "snet-data").RouteTable = $rtSpoke
Set-AzVirtualNetwork -VirtualNetwork $vnetData | Out-Null

# --- Step 4: ASGs & NSGs ---
Write-Host "[4/6] Creating Application Security Groups and NSGs..." -ForegroundColor Cyan
$asgWeb  = New-AzApplicationSecurityGroup -Name "asg-$Prefix-web"  -ResourceGroupName $ResourceGroupName -Location$Location
$asgApp  = New-AzApplicationSecurityGroup -Name "asg-$Prefix-app"  -ResourceGroupName $ResourceGroupName -Location$Location
$asgData = New-AzApplicationSecurityGroup -Name "asg-$Prefix-data" -ResourceGroupName $ResourceGroupName -Location$Location

$nsgData = New-AzNetworkSecurityGroup -Name "nsg-$Prefix-data" -ResourceGroupName $ResourceGroupName -Location $Location$nsgData | Add-AzNetworkSecurityRuleConfig `
    -Name "Allow-AppAsg-To-DataAsg-1433" `
    -Description "Allow SQL traffic only from App ASG to Data ASG" `
    -Access Allow `
    -Protocol Tcp `
    -Direction Inbound `
    -Priority 100 `
    -SourceApplicationSecurityGroup $asgApp `
    -DestinationApplicationSecurityGroup $asgData `
    -DestinationPortRange 1433 | Set-AzNetworkSecurityGroup

$vnetData = Get-AzVirtualNetwork -Name "vnet-$Prefix-data" -ResourceGroupName $ResourceGroupName
($vnetData.Subnets | Where-Object Name -eq "snet-data").NetworkSecurityGroup = $nsgData
Set-AzVirtualNetwork -VirtualNetwork $vnetData | Out-Null

# --- Step 5: Private DNS Zone for Private Link ---
Write-Host "[5/6] Creating Private DNS Zone and VNet links..." -ForegroundColor Cyan
$dnsZoneName = "privatelink.blob.core.windows.net"
$dnsZone = New-AzPrivateDnsZone -Name $dnsZoneName -ResourceGroupName $ResourceGroupName

New-AzPrivateDnsVirtualNetworkLink -ZoneName $dnsZoneName -ResourceGroupName $ResourceGroupName -Name "link-hub"  -VirtualNetworkId $vnetHub.Id  -EnableRegistration:$false
New-AzPrivateDnsVirtualNetworkLink -ZoneName $dnsZoneName -ResourceGroupName $ResourceGroupName -Name "link-app"  -VirtualNetworkId $vnetApp.Id  -EnableRegistration:$false
New-AzPrivateDnsVirtualNetworkLink -ZoneName $dnsZoneName -ResourceGroupName $ResourceGroupName -Name "link-data" -VirtualNetworkId $vnetData.Id -EnableRegistration:$false

# --- Step 6: Azure Virtual Network Manager (AVNM) ---
Write-Host "[6/6] Provisioning Azure Virtual Network Manager..." -ForegroundColor Cyan
$subId = (Get-AzContext).Subscription.Id
$avnm = New-AzNetworkManager `
    -Name "avnm-$Prefix-global" `
    -ResourceGroupName $ResourceGroupName `
    -Location $Location `
    -NetworkManagerScope @{ Subscriptions = @("/subscriptions/$subId") } `
    -NetworkManagerScopeAccess @("Connectivity", "SecurityAdmin")

$netGroup = New-AzNetworkManagerGroup `
    -NetworkManagerName $avnm.Name `
    -ResourceGroupName $ResourceGroupName `
    -Name "ng-$Prefix-spokes" `
    -Description "All workload spoke virtual networks"

New-AzNetworkManagerStaticMember `
    -NetworkManagerName $avnm.Name `
    -ResourceGroupName $ResourceGroupName `
    -NetworkGroupName $netGroup.Name `
    -Name "member-vnet-app" `
    -ResourceId $vnetApp.Id | Out-Null

New-AzNetworkManagerStaticMember `
    -NetworkManagerName $avnm.Name `
    -ResourceGroupName $ResourceGroupName `
    -NetworkGroupName $netGroup.Name `
    -Name "member-vnet-data" `
    -ResourceId $vnetData.Id | Out-Null

Write-Host "Lab A1 base infrastructure provisioning complete." -ForegroundColor Green
```

---

## 💰 Best Practices for Saving Lab Costs

* **Tear Down Immediately After Testing:** Azure Firewall bills continuously per hour while deployed. Delete `rg-laba1-netsec` as soon as you finish capturing screenshots and validation outputs.
* **Use Standard SKU Rather Than Premium for Labs:** Unless you specifically need TLS inspection or IDPS features for a separate test, **Azure Firewall Standard** costs less per hour than Premium.
* **Avoid Leaving Compute/Bastion Running:** If you spin up test VMs or Azure Bastion to verify connectivity, deallocate VMs and remove Bastion/Public IPs when idle.
* **Reuse Private DNS Zones & Storage Accounts:** Keep test PaaS endpoints in the same lab resource group so cleanup is a single atomic operation with zero orphaned resources.
* **Set Budget Alerts:** Configure a cost threshold alert (e.g., `$5` or `$10` USD / ₹500–₹800 INR) on your lab subscription or resource group before starting.

---

## 📸 Evidence & Screenshots Placeholder

Replace each placeholder below with relative links to screenshots stored in a `screenshots/` folder inside your lab directory (for example, `./screenshots/01-topology-hub-spoke.png`).

| Step | Evidence Needed | Placeholder |
| :--- | :--- | :--- |
| **Step 1–2** | Hub & Spoke VNets, peerings (`Connected`), and route table associations | `![Hub and Spoke Topology](./screenshots/01-hub-spoke-peerings.png)` |
| **Step 3** | Azure Firewall private IP, rule collections, and Firewall logs/metrics | `![Azure Firewall Rules](./screenshots/02-azure-firewall-rules.png)` |
| **Step 4** | AVNM Network Group members and deployed Security Admin rule configuration | `![AVNM Security Admin Rules](./screenshots/03-avnm-security-admin.png)` |
| **Step 5** | ASGs (`asg-web`, `asg-app`, `asg-data`) and NSG rule enforcement | `![NSG and ASG Rules](./screenshots/04-nsg-asg-segmentation.png)` |
| **Step 6–7** | Private Endpoint, Private DNS zone link, and Next Hop / IP Flow Verify test result | `![Private Link and Flow Test](./screenshots/05-privatelink-validation.png)` |

---

## 🗺️ Related Diagrams (Mermaid)

### 1. Hub-Spoke Inspection, AVNM & Private Link Architecture

```mermaid
flowchart TB
    subgraph GOVERNANCE [Governance and Access]
        AVNM["AVNM Security Admin Rules - Network Group ng-laba1-spokes"]
        ENTRA["Microsoft Entra ID and Private Access Connector"]
    end

    subgraph HUB [Hub VNet 10.10.0.0/16]
        FW["Azure Firewall - AzureFirewallSubnet 10.10.1.0/26"]
        BASTION["Azure Bastion - AzureBastionSubnet 10.10.2.0/26"]
        MGMT["Jump Host - snet-mgmt-jump 10.10.3.0/24"]
    end

    subgraph SPOKE_APP [App Spoke 10.20.0.0/16]
        WEB["snet-web 10.20.1.0/24 - ASG Web and NSG"]
        APP["snet-app 10.20.2.0/24 - ASG App and NSG"]
    end

    subgraph SPOKE_DATA [Data Spoke 10.30.0.0/16]
        DATA["snet-data 10.30.1.0/24 - ASG Data and NSG"]
        PE["Private Endpoint - snet-privatelink 10.30.2.0/24"]
        PDNS["Private DNS Zone - privatelink.blob.core.windows.net"]
    end

    subgraph PAAS [Azure PaaS]
        STG["Storage Account - Private Access Only"]
    end

    AVNM -.->|"Enforces baseline rules"| WEB
    AVNM -.->|"Enforces baseline rules"| APP
    AVNM -.->|"Enforces baseline rules"| DATA
    ENTRA -->|"Zero Trust private app path"| MGMT

    WEB -->|"UDR 0.0.0.0/0 to FW"| FW
    APP -->|"UDR 0.0.0.0/0 to FW"| FW
    FW -->|"Inspected flow"| APP
    FW -->|"Inspected flow"| DATA
    APP -->|"DNS lookup via Private DNS"| PDNS
    APP -->|"Private IP 10.30.2.x"| PE
    PE -->|"Private Link backbone"| STG
```

### 2. Traffic & Policy Evaluation Sequence

```mermaid
sequenceDiagram
    participant Client as Spoke Workload or Entra User
    participant AVNM as AVNM Security Admin Rule
    participant NSG as Subnet NSG and ASG
    participant FW as Azure Firewall
    participant Target as Data Spoke or Private Link

    Client->>AVNM: Evaluate mandatory tenant/org security rule
    AVNM-->>Client: Pass or Block at high priority
    Client->>NSG: Evaluate subnet NSG and ASG membership
    NSG-->>Target: Forward if permitted
    Target->>FW: UDR routes inter-spoke / egress traffic to Firewall
    FW->>FW: Evaluate Network / Application rules
    FW-->>Target: Forward inspected traffic or drop
```

---

## 🔗 Reference Links & Further Reading

* **Azure Virtual Network Manager Overview:** [Microsoft Learn — What is Azure Virtual Network Manager?](https://learn.microsoft.com/azure/virtual-network-manager/overview)
* **AVNM Security Admin Rules:** [Microsoft Learn — Security Admin rules in Azure Virtual Network Manager](https://learn.microsoft.com/azure/virtual-network-manager/concept-security-admin-rules)
* **Hub-and-Spoke Network Topology:** [Microsoft Learn — Hub-spoke network topology in Azure](https://learn.microsoft.com/azure/architecture/networking/hub-spoke)
* **Azure Virtual WAN Architecture:** [Microsoft Learn — What is Azure Virtual WAN?](https://learn.microsoft.com/azure/virtual-wan/virtual-wan-about)
* **Azure Firewall Inspection & Routing:** [Microsoft Learn — Azure Firewall documentation](https://learn.microsoft.com/azure/firewall/)
* **Azure Private Link & Private DNS:** [Microsoft Learn — What is Azure Private Link?](https://learn.microsoft.com/azure/private-link/private-link-overview)
* **Microsoft Entra Private Access:** [Microsoft Learn — What is Microsoft Entra Private Access?](https://learn.microsoft.com/entra/global-secure-access/how-to-enable-private-access)

---

## 🎯 Takeaways from the Lab

1. **Layered Defense Works Best Together:** AVNM enforces broad, consistent guardrails across many VNets; NSGs and ASGs enforce workload-level micro-segmentation by role rather than brittle IP lists; Azure Firewall provides deep inspection and central egress control.
2. **Routing and Security Must Align:** Peering alone enables connectivity, while **UDRs** steer traffic through Azure Firewall—forget a route or peering flag, and traffic will either bypass inspection or fail silently.
3. **Private Link Eliminates Public Exposure:** Pairing Private Endpoints with linked **Private DNS Zones** keeps PaaS traffic strictly on the Microsoft private backbone while preserving seamless hostname resolution.
4. **Zero Trust Extends Beyond Network Perimeters:** Combining network segmentation with **Microsoft Entra Private Access** ensures access to internal applications is governed by identity and session posture alongside network controls.
