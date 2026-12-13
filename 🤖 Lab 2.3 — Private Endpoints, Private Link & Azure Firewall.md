# 🧱 Lab 2.3 — Private Endpoints, Private Link & Azure Firewall

> **Eliminating Public Internet Exposure on Azure PaaS Services via Private Link, Private DNS Zones, and Hub-Spoke Azure Firewall Inspection**

## 📋 Executive Summary

By default, Azure Platform-as-a-Service (PaaS) offerings—such as **Azure Storage**, **Azure Key Vault**, and **Azure SQL Database**—expose publicly resolvable DNS endpoints (`*.blob.core.windows.net`, `*.vault.azure.net`, `*.database.windows.net`). Even with firewall IP allowlists, public endpoints remain susceptible to DNS enumeration, misconfigured IP rules, and data exfiltration to unauthorized tenants.

In this hands-on lab, you will build a **Hub-and-Spoke Zero Trust network topology** (`vnet-hub-sec` and `vnet-spoke-app`). You will completely **disable public network access** (`publicNetworkAccess = Disabled`) on **Azure Storage**, **Azure Key Vault**, and **Azure SQL Server**, project private IPv4 interfaces into your spoke network using **Azure Private Endpoints** and **Private DNS Zones**, deploy an **Azure Firewall** in the hub with **User Defined Routes (UDRs)** to inspect egress and East-West traffic, and expose a custom internal application via an **Azure Private Link Service**—proving end-to-end private DNS resolution (`10.23.x.x`) and zero public reachability.

### 🎯 Learning Objectives

* **Public Endpoint Elimination:** Disable public network access (`Disabled`) on Azure Storage, Azure Key Vault, and Azure SQL Server so public internet connections receive an immediate `403` / connection refusal.

* **Private Endpoints & Private DNS Split-Horizon Resolution:** Deploy Private Endpoints (`privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`, `privatelink.database.windows.net`) and verify that FQDNs resolve to private RFC 1918 VNet IPs rather than public Azure VIPs.

* **Hub-and-Spoke Egress & East-West Inspection:** Deploy **Azure Firewall** (`Basic` or `Standard` SKU) in `AzureFirewallSubnet` and force-tunnel spoke subnet traffic via **Route Tables (UDRs)** (`0.0.0.0/0` $\rightarrow$ Firewall Private IP) with FQDN/Network policy rules.

* **Custom Private Link Service Exposure:** Publish an internal Load Balancer-backed service as an **Azure Private Link Service** and consume it privately across network boundaries without VNet peering overlap.

## 🗺️ Hub-Spoke Private Link & Azure Firewall Architecture Diagram

```
flowchart LR
    subgraph Internet["Public Internet"]
        EXT["External Attacker or Public Client"]
    end

    subgraph HubVNet["Hub VNet - vnet-hub-sec 10.23.0.0/16"]
        direction TB
        FW_SUB["AzureFirewallSubnet 10.23.1.0/26 - Azure Firewall 10.23.1.4 - Network and Application FQDN Rules, Threat Intelligence and Egress Inspection"]
    end

    subgraph SpokeVNet["Spoke VNet - vnet-spoke-app 10.24.0.0/16"]
        direction TB
        subgraph WorkloadSub["snet-workload 10.24.1.0/24 with UDR to 10.23.1.4"]
            VM["vm-app-client-01 10.24.1.4"]
        end
        subgraph PeSub["snet-private-endpoints 10.24.2.0/24"]
            PE_STG["pe-storage 10.24.2.4"]
            PE_KV["pe-keyvault 10.24.2.5"]
            PE_SQL["pe-sql 10.24.2.6"]
        end
    end

    subgraph PaaS["Hardened Azure PaaS - Public Network Access Disabled"]
        direction TB
        STG["Azure Storage Account"]
        KV["Azure Key Vault"]
        SQL["Azure SQL Server"]
        DNS["Azure Private DNS Zones - privatelink zones"]
    end

    EXT -.->|Blocked - Public Access Disabled| STG
    EXT -.->|Blocked - Public Access Disabled| KV
    EXT -.->|Blocked - Public Access Disabled| SQL
    VM -->|Egress Internet Traffic via UDR| FW_SUB
    VM -->|Private DNS to 10.24.2.x| PE_STG
    VM -->|Private DNS to 10.24.2.x| PE_KV
    VM -->|Private DNS to 10.24.2.x| PE_SQL
    PE_STG ===|Microsoft Backbone Private Link| STG
    PE_KV ===|Microsoft Backbone Private Link| KV
    PE_SQL ===|Microsoft Backbone Private Link| SQL
    DNS -.->|Linked to Spoke and Hub VNets| SpokeVNet

    style Internet fill:#FDE7E9,stroke:#A80000,stroke-width:2px,color:#000000
    style HubVNet fill:#FFF8E6,stroke:#D83B01,stroke-width:2px,color:#000000
    style SpokeVNet fill:#F3F9FF,stroke:#0078D4,stroke-width:2px,color:#000000
    style PaaS fill:#F4FBF4,stroke:#107C10,stroke-width:2px,color:#000000
    style FW_SUB fill:#FFE8D6,stroke:#D83B01,stroke-width:1.5px,color:#000000
    style DNS fill:#EDE3FA,stroke:#5C2D91,stroke-width:1.5px,color:#000000

```

## ✅ Prerequisites

Before starting this lab, verify that the following requirements are met:

| Requirement | Specification / Details | 
| ----- | ----- | 
| **Azure Subscription** | An active Azure subscription (Pay-As-You-Go or Visual Studio subscription; note that Azure Firewall requires standard subscription quota). | 
| **Required Permissions** | `Owner` or (`Contributor` + `Network Contributor` + `Private DNS Zone Contributor`) on the target subscription/resource group. | 
| **Cost Awareness (CRITICAL)** | **Azure Firewall** bills per deployment hour (\~\$0.395/hr for Basic, \~\$1.25/hr for Standard). Plan to complete this lab in a single 60–90 minute sitting and run the teardown script immediately afterward. | 
| **Local Tooling (For Automation)** | PowerShell 7.4+ with `Az.Accounts`, `Az.Resources`, `Az.Network`, `Az.PrivateDns`, `Az.Storage`, `Az.KeyVault`, and `Az.Sql` modules installed, or **Azure Cloud Shell**. | 

## 🛠️ Step-by-Step Lab Execution (Portal Walkthrough)

### Phase A: Deploy Hub-and-Spoke VNets & Azure Firewall

1. Sign in to the [**Azure Portal**](https://portal.azure.com).

2. **Create Resource Group:** `rg-sc500-lab23-privatelink` in `Central India` (or your nearest region).

3. **Create Hub VNet (`vnet-hub-sec`):**

   * Address space: `10.23.0.0/16`

   * Subnets:

     * **`AzureFirewallSubnet`**: `10.23.1.0/26` *(exact name required by Azure; minimum `/26`)*

     * **`AzureFirewallManagementSubnet`**: `10.23.2.0/26` *(required if deploying **Azure Firewall Basic** SKU to save \~65% on lab costs)*

4. **Create Spoke VNet (`vnet-spoke-app`):**

   * Address space: `10.24.0.0/16`

   * Subnets:

     * **`snet-workload`**: `10.24.1.0/24` (hosts test client VM)

     * **`snet-private-endpoints`**: `10.24.2.0/24` (hosts PaaS Private Endpoints)

     * **`snet-pls-provider`**: `10.24.3.0/24` (hosts internal Standard Load Balancer for Private Link Service)

5. **Peer Hub and Spoke VNets:**

   * Open `vnet-hub-sec` > **Peerings** > **+ Add**:

     * Peering link name (Hub $\rightarrow$ Spoke): `peer-hub-to-spoke`

     * Remote VNet: `vnet-spoke-app` | Peering link name (Spoke $\rightarrow$ Hub): `peer-spoke-to-hub`

     * Leave **Allow traffic to remote virtual network** enabled > **Add**.

6. **Deploy Azure Firewall (`azfw-hub-sec`) & Firewall Policy (`azfw-policy-sc500`):**

   * Search for **Firewalls** > **Create**.

   * **Resource group:** `rg-sc500-lab23-privatelink` | **Name:** `azfw-hub-sec` | **Region:** `Central India`.

   * **Firewall SKU:** Select **`Basic`** *(lowest cost for labs)* | **Firewall management:** `Use a Firewall Policy to manage this firewall` > create new policy `azfw-policy-sc500` (`Basic` tier).

   * **Virtual network:** Choose existing `vnet-hub-sec`.

   * **Public IP address:** Create new `pip-azfw-data` (and `pip-azfw-mgmt` for Basic SKU) > **Review + create** > **Create**.

   * Once deployed, note the Firewall's **Private IP address** (typically `10.23.1.4`).

7. **Configure Firewall Policy Rules & Spoke UDR:**

   * Open `azfw-policy-sc500` > **Rules** > **Application rule collections** > **+ Add a rule collection**:

     * **Name:** `rc-app-allow-microsoft` | **Priority:** `100` | **Action:** `Allow`

     * **Rule:** `Allow-Azure-And-Ubuntu-Updates` | **Source:** `10.24.1.0/24` | **Protocol:** `Http:80, Https:443` | **Destination Type:** `FQDN` | **Destination:** `*.microsoft.com, *.azure.com, *.ubuntu.com` > **Add**.

   * Create a **Route Table** named `rt-spoke-to-firewall` in `rg-sc500-lab23-privatelink` (keep **Propagate gateway routes:** `Yes`):

     * Add route `default-to-azfw`: **Destination type:** `IP Addresses` | **Destination IP/CIDR:** `0.0.0.0/0` | **Next hop type:** `Virtual appliance` | **Next hop address:** `10.23.1.4` (your Azure Firewall Private IP).

     * Associate `rt-spoke-to-firewall` with **`snet-workload`** in `vnet-spoke-app`.

### Phase B: Deploy PaaS Services & Disable Public Network Access

Deploy three core PaaS targets in `rg-sc500-lab23-privatelink` with public internet ingress completely disabled:

1. **Azure Storage Account (`stsc500lab23<random5digits>`):**

   * On the **Networking** tab during creation (or under **Security + networking** > **Networking** post-creation), set **Public network access** to **`Disabled`** > **Save**.

2. **Azure Key Vault (`kv-sc500-lab23-<random4digits>`):**

   * Under **Networking** > **Public access**, select **`Disable public access`** > **Apply**.

3. **Azure SQL Server (`sql-sc500-lab23-<random4digits>`):**

   * Create a logical **Azure SQL Server** (using **Entra-only authentication** to avoid SQL password management; no need to create a paid SQL database unless testing TDS queries—server endpoint DNS/port resolution works on the logical server itself!).

   * Under **Security** > **Networking** > **Public access**, set **Public network access** to **`Disable`** > **Save**.

### Phase C: Deploy Private Endpoints & Private DNS Zones

For each PaaS service, create a Private Endpoint inside `vnet-spoke-app` / `snet-private-endpoints` with automatic **Private DNS Zone** integration:

1. **Private Endpoint for Storage (`pe-storage-blob`):**

   * Open your Storage Account > **Security + networking** > **Networking** > **Private endpoint connections** > **+ Private endpoint**.

   * **Basics:** Name: `pe-storage-blob` | Region: `Central India`.

   * **Resource:** Target sub-resource: **`blob`**.

   * **Virtual Network:** `vnet-spoke-app` | **Subnet:** `snet-private-endpoints` | **Private IP configuration:** `Dynamically allocate IP address`.

   * **DNS:** **Integrate with private DNS zone:** **`Yes`** (auto-creates/links `privatelink.blob.core.windows.net` to `vnet-spoke-app`) > **Review + create** > **Create**.

2. **Private Endpoint for Key Vault (`pe-keyvault`):**

   * Open your Key Vault > **Networking** > **Private endpoint connections** > **+ Private endpoint**.

   * **Basics:** Name: `pe-keyvault` | **Target sub-resource:** **`vault`**.

   * **Virtual Network:** `vnet-spoke-app` / `snet-private-endpoints` | **Integrate with private DNS zone:** `Yes` (`privatelink.vaultcore.azure.net`) > **Create**.

3. **Private Endpoint for Azure SQL (`pe-sql-server`):**

   * Open your Azure SQL Server > **Networking** > **Private access** > **+ Create a private endpoint**.

   * **Basics:** Name: `pe-sql-server` | **Target sub-resource:** **`sqlServer`**.

   * **Virtual Network:** `vnet-spoke-app` / `snet-private-endpoints` | **Integrate with private DNS zone:** `Yes` (`privatelink.database.windows.net`) > **Create**.

4. **Link Private DNS Zones to Hub VNet (`vnet-hub-sec`):**

   * Open each Private DNS Zone (`privatelink.blob.core.windows.net`, `privatelink.vaultcore.azure.net`, `privatelink.database.windows.net`) > **DNS management** > **Virtual network links** > **+ Add** > link `vnet-hub-sec` so any hub DNS forwarder or jump host can also resolve private endpoints.

### Phase D: Expose an Internal Service via Azure Private Link Service (PLS)

Demonstrate how provider teams expose custom internal services over Private Link without exposing public IPs or requiring VNet peering:

1. **Create an Internal Standard Load Balancer (`ilb-internal-api`):**

   * Search for **Load balancers** > **Create**.

   * **Name:** `ilb-internal-api` | **SKU:** `Standard` | **Type:** **`Internal`** | **Virtual network:** `vnet-spoke-app` | **Subnet:** `snet-pls-provider`.

2. **Create the Private Link Service (`pls-internal-api`):**

   * Search for **Private Link** > **Private link services** > **+ Create**.

   * **Basics:** Name: `pls-internal-api` | **Region:** `Central India`.

   * **Outbound settings:** Select **Load balancer:** `ilb-internal-api` | **Load balancer frontend IP address:** `LoadBalancerFrontEnd` | **Source NAT subnet:** `snet-pls-provider`.

   * **Access security:** Select **Role-based access control only** (or **Restricted by subscription**) > **Review + create** > **Create**.

   * Copy the generated **Alias** (e.g., `pls-internal-api.<guid>.centralindia.azure.privatelinkservice`)—consumer VNets across any subscription/tenant can now connect to this Alias via their own Private Endpoint!

### Phase E: Validate Private DNS Resolution & Firewall Inspection

1. Deploy a lightweight Ubuntu VM (`vm-app-client-01`, `Standard_B1s`, no Public IP) inside `vnet-spoke-app` / `snet-workload`.

2. Open `vm-app-client-01` > **Operations** > **Run command** > **RunShellScript** and run:

   ```
   echo "=== 1. Verify Split-Horizon Private DNS Resolution ==="
   nslookup <your-stg-name>.blob.core.windows.net
   nslookup <your-kv-name>.vault.azure.net
   nslookup <your-sql-name>.database.windows.net
   
   echo "=== 2. Verify HTTPS Reachability to Private Endpoints (10.24.2.x) ==="
   curl -I -s --max-time 5 https://<your-kv-name>.vault.azure.net | head -n 1
   
   echo "=== 3. Verify Egress Traffic Routed Through Azure Firewall ==="
   curl -I -s --max-time 5 https://www.microsoft.com | head -n 1
   curl -I -s --max-time 5 https://www.example.com || echo "Blocked by Azure Firewall Policy as expected!"
   
   ```

3. **Expected Results:**

   * `nslookup` returns a CNAME to `*.privatelink.*` and an **A record in `10.24.2.x`** (never a public Azure IP).

   * Running the same `nslookup` or `curl` from your local laptop over the public internet fails to connect to the PaaS data plane (`403 Public access is disabled`).

   * Outbound requests from `vm-app-client-01` to `www.microsoft.com` succeed via `azfw-hub-sec`, while unapproved domains (`www.example.com`) are denied by Azure Firewall!

## ⚙️ Automation Section (PowerShell Snippets)

Use the following technically verified **Azure PowerShell** (`Az.Network`, `Az.PrivateDns`, `Az.Storage`, `Az.KeyVault`, `Az.Sql`) scripts to provision the Hub-Spoke topology, Azure Firewall, UDRs, disabled-public-access PaaS services, Private Endpoints, Private DNS Zones, and Private Link Service end-to-end.

### 1️⃣ Connect & Initialize Variables

```
# Install required modules if not already installed
# Install-Module Az.Accounts, Az.Resources, Az.Network, Az.PrivateDns, Az.Storage, Az.KeyVault, Az.Sql -Scope CurrentUser -Force

Connect-AzAccount

$RgName       = "rg-sc500-lab23-privatelink"
$Location     = "centralindia"
$RandomSuffix = Get-Random -Minimum 10000 -Maximum 99999
$StgName      = "stsc500lab23$RandomSuffix"
$KvName       = "kv-sc500-lab23-$($RandomSuffix.ToString().Substring(0,4))"
$SqlName      = "sql-sc500-lab23-$($RandomSuffix.ToString().Substring(0,4))"
$CurrentUser  = (Get-AzADUser -SignedIn)

Write-Host "Lab 2.3 Targets -> Storage: $StgName | KV: $KvName | SQL: $SqlName" -ForegroundColor Cyan

```

### 2️⃣ Deploy Hub & Spoke VNets, Peering, Azure Firewall (Basic), and Spoke UDR

```
New-AzResourceGroup -Name $RgName -Location $Location

# 1. Create Hub VNet (with AzureFirewallSubnet & AzureFirewallManagementSubnet for Basic SKU)
$FwSubnet     = New-AzVirtualNetworkSubnetConfig -Name "AzureFirewallSubnet" -AddressPrefix "10.23.1.0/26"
$FwMgmtSubnet = New-AzVirtualNetworkSubnetConfig -Name "AzureFirewallManagementSubnet" -AddressPrefix "10.23.2.0/26"
$HubVNet      = New-AzVirtualNetwork -Name "vnet-hub-sec" -ResourceGroupName $RgName -Location $Location `
    -AddressPrefix "10.23.0.0/16" -Subnet $FwSubnet, $FwMgmtSubnet

# 2. Create Spoke VNet
$SubWork = New-AzVirtualNetworkSubnetConfig -Name "snet-workload" -AddressPrefix "10.24.1.0/24"
$SubPe   = New-AzVirtualNetworkSubnetConfig -Name "snet-private-endpoints" -AddressPrefix "10.24.2.0/24"
$SubPls  = New-AzVirtualNetworkSubnetConfig -Name "snet-pls-provider" -AddressPrefix "10.24.3.0/24" -PrivateLinkServiceNetworkPoliciesFlag "Disabled"
$SpokeVNet = New-AzVirtualNetwork -Name "vnet-spoke-app" -ResourceGroupName $RgName -Location $Location `
    -AddressPrefix "10.24.0.0/16" -Subnet $SubWork, $SubPe, $SubPls

# 3. Peer Hub <-> Spoke
Add-AzVirtualNetworkPeering -Name "peer-hub-to-spoke" -VirtualNetwork $HubVNet -RemoteVirtualNetworkId $SpokeVNet.Id | Out-Null
Add-AzVirtualNetworkPeering -Name "peer-spoke-to-hub" -VirtualNetwork $SpokeVNet -RemoteVirtualNetworkId $HubVNet.Id | Out-Null

# 4. Deploy Azure Firewall Policy & Firewall (Basic SKU for cost efficiency)
$AppRule = New-AzFirewallPolicyApplicationRule -Name "Allow-Microsoft-Domains" `
    -SourceAddress "10.24.1.0/24" -Protocol "Https:443", "Http:80" `
    -TargetFqdn "*.microsoft.com", "*.azure.com", "*.ubuntu.com"
$AppRuleColl = New-AzFirewallPolicyFilterRuleCollection -Name "rc-app-allow-microsoft" `
    -Priority 100 -ActionType "Allow" -Rule $AppRule
$RuleGroup = New-AzFirewallPolicyRuleCollectionGroup -Name "DefaultApplicationRuleCollectionGroup" `
    -Priority 300 -RuleCollection $AppRuleColl
$FwPolicy = New-AzFirewallPolicy -Name "azfw-policy-sc500" -ResourceGroupName $RgName -Location $Location `
    -SkuTier "Basic" -RuleCollectionGroup $RuleGroup

$PipData = New-AzPublicIpAddress -Name "pip-azfw-data" -ResourceGroupName $RgName -Location $Location -AllocationMethod "Static" -Sku "Standard"
$PipMgmt = New-AzPublicIpAddress -Name "pip-azfw-mgmt" -ResourceGroupName $RgName -Location $Location -AllocationMethod "Static" -Sku "Standard"

Write-Host "Deploying Azure Firewall Basic (takes ~5-8 minutes)..." -ForegroundColor Yellow
$AzFw = New-AzFirewall -Name "azfw-hub-sec" -ResourceGroupName $RgName -Location $Location `
    -VirtualNetwork $HubVNet -PublicIpAddress $PipData -ManagementPublicIpAddress $PipMgmt `
    -FirewallPolicyId $FwPolicy.Id -SkuTier "Basic"

$FwPrivateIp = $AzFw.IpConfigurations[0].PrivateIPAddress
Write-Host "Azure Firewall Private IP: $FwPrivateIp" -ForegroundColor Green

# 5. Create UDR Routing Spoke Workload Subnet (0.0.0.0/0) through Azure Firewall
$Route = New-AzRouteConfig -Name "default-to-azfw" -AddressPrefix "0.0.0.0/0" -NextHopType "VirtualAppliance" -NextHopIpAddress $FwPrivateIp
$RouteTable = New-AzRouteTable -Name "rt-spoke-to-firewall" -ResourceGroupName $RgName -Location $Location -Route $Route
$SpokeVNet = Get-AzVirtualNetwork -Name "vnet-spoke-app" -ResourceGroupName $RgName
Set-AzVirtualNetworkSubnetConfig -Name "snet-workload" -VirtualNetwork $SpokeVNet -AddressPrefix "10.24.1.0/24" -RouteTable $RouteTable | Out-Null
$SpokeVNet | Set-AzVirtualNetwork | Out-Null

```

### 3️⃣ Deploy PaaS Services with Public Network Access Disabled (`Disabled`)

```
# 1. Azure Storage Account (PublicNetworkAccess = Disabled)
$Stg = New-AzStorageAccount -ResourceGroupName $RgName -Name $StgName -Location $Location `
    -SkuName "Standard_LRS" -Kind "StorageV2" -PublicNetworkAccess "Disabled" -AllowSharedKeyAccess $false

# 2. Azure Key Vault (PublicNetworkAccess = Disabled)
$KV = New-AzKeyVault -VaultName $KvName -ResourceGroupName $RgName -Location $Location `
    -Sku "Standard" -EnableRbacAuthorization -PublicNetworkAccess "Disabled"

# 3. Azure SQL Logical Server (Entra-Only Auth, PublicNetworkAccess = Disabled)
$Sql = New-AzSqlServer -ResourceGroupName $RgName -ServerName $SqlName -Location $Location `
    -EnableActiveDirectoryOnlyAuthentication `
    -ExternalAdminName $CurrentUser.UserPrincipalName `
    -ExternalAdminSID $CurrentUser.Id `
    -PublicNetworkAccess "Disabled"

Write-Host "Deployed Storage, Key Vault, and SQL Server with Public Network Access = Disabled." -ForegroundColor Green

```

### 4️⃣ Deploy Private Endpoints & Integrate Private DNS Zones

```
$SpokeVNet  = Get-AzVirtualNetwork -Name "vnet-spoke-app" -ResourceGroupName $RgName
$HubVNet    = Get-AzVirtualNetwork -Name "vnet-hub-sec" -ResourceGroupName $RgName
$PeSubnetId = ($SpokeVNet.Subnets | Where-Object { $_.Name -eq "snet-private-endpoints" }).Id

function New-PaaSPrivateEndpoint {
    param(
        [string]$PeName,
        [string]$TargetResourceId,
        [string]$GroupId,
        [string]$DnsZoneName
    )
    # Create Private Link Service Connection
    $PlsConn = New-AzPrivateLinkServiceConnection -Name "$PeName-conn" `
        -PrivateLinkServiceId $TargetResourceId -GroupId $GroupId

    # Create Private Endpoint in snet-private-endpoints
    $PE = New-AzPrivateEndpoint -Name $PeName -ResourceGroupName $RgName -Location $Location `
        -Subnet @{ Id = $PeSubnetId } -PrivateLinkServiceConnection $PlsConn

    # Create Private DNS Zone & Link to both Spoke and Hub VNets
    $DnsZone = New-AzPrivateDnsZone -ResourceGroupName $RgName -Name $DnsZoneName
    New-AzPrivateDnsVirtualNetworkLink -ResourceGroupName $RgName -ZoneName $DnsZoneName `
        -Name "link-spoke-$PeName" -VirtualNetworkId $SpokeVNet.Id | Out-Null
    New-AzPrivateDnsVirtualNetworkLink -ResourceGroupName $RgName -ZoneName $DnsZoneName `
        -Name "link-hub-$PeName" -VirtualNetworkId $HubVNet.Id | Out-Null

    # Create Private DNS Zone Group for automatic A-record registration
    $DnsConfig = New-AzPrivateDnsZoneConfig -Name $DnsZoneName -PrivateDnsZoneId $DnsZone.ResourceId
    New-AzPrivateEndpointDnsZoneGroup -Name "default" -ResourceGroupName $RgName `
        -PrivateEndpointName $PeName -PrivateDnsZoneConfig $DnsConfig | Out-Null

    Write-Host "Configured Private Endpoint $PeName -> $DnsZoneName" -ForegroundColor Cyan
}

New-PaaSPrivateEndpoint -PeName "pe-storage-blob" -TargetResourceId $Stg.Id -GroupId "blob"      -DnsZoneName "privatelink.blob.core.windows.net"
New-PaaSPrivateEndpoint -PeName "pe-keyvault"     -TargetResourceId $KV.Id  -GroupId "vault"     -DnsZoneName "privatelink.vaultcore.azure.net"
New-PaaSPrivateEndpoint -PeName "pe-sql-server"   -TargetResourceId $Sql.ResourceId -GroupId "sqlServer" -DnsZoneName "privatelink.database.windows.net"

```

### 5️⃣ Deploy Internal Load Balancer & Custom Private Link Service (PLS)

```
$PlsSubnet = ($SpokeVNet.Subnets | Where-Object { $_.Name -eq "snet-pls-provider" })

# 1. Internal Standard Load Balancer
$FrontendIp = New-AzLoadBalancerFrontendIpConfig -Name "LoadBalancerFrontEnd" -Subnet $PlsSubnet
$BackendPool = New-AzLoadBalancerBackendAddressPoolConfig -Name "BackendPool"
$ILB = New-AzLoadBalancer -ResourceGroupName $RgName -Name "ilb-internal-api" -Location $Location `
    -Sku "Standard" -FrontendIpConfiguration $FrontendIp -BackendAddressPool $BackendPool

# 2. Private Link Service backed by the Internal Load Balancer
$PlsIpConfig = New-AzPrivateLinkServiceIpConfig -Name "pls-nat-ip" -Subnet $PlsSubnet -Primary
$PLS = New-AzPrivateLinkService -Name "pls-internal-api" -ResourceGroupName $RgName -Location $Location `
    -LoadBalancerFrontendIpConfiguration $ILB.FrontendIpConfigurations[0] `
    -IpConfiguration $PlsIpConfig

Write-Host "Created Private Link Service Alias: $($PLS.Alias)" -ForegroundColor Green

```

### 6️⃣ Cleanup Script (Post-Lab Teardown — Run Immediately to Stop Firewall Billing!)

```
# Delete Resource Group immediately to stop hourly Azure Firewall & Private Endpoint charges
Remove-AzResourceGroup -Name $RgName -Force
Write-Host "Lab 2.3 Resource Group deleted cleanly." -ForegroundColor Gray

```

## 💰 Cost-Saving Best Practices

1. **Select `Azure Firewall Basic` Over `Standard`/`Premium`:** In non-production labs, `Basic` SKU costs **\~\$0.395/hour** vs. **\~\$1.25/hour** for `Standard`—saving nearly **70%** while still supporting Route Tables, Network Rules, and Application FQDN Rules.

2. **Delete the Resource Group Immediately After Capturing Evidence:** Azure Firewall and Private Endpoints (\~\$0.01/hr each) accrue hourly charges while provisioned. Running `Remove-AzResourceGroup` immediately after a 1-hour lab keeps your total lab cost under **\$0.50**.

3. **Test Azure SQL Server Private Endpoint Without Creating a Paid Database:** Creating a logical **Azure SQL Server** (`New-AzSqlServer`) is **\$0.00/hour** and creates a real `*.database.windows.net` Private Endpoint and DNS A-record that you can validate with `nslookup` and TCP port `1433` connectivity checks without paying for compute DTUs/vCores.

## 📸 Evidence of Lab Performance (Verification Placeholders)

> **Instructions for Repository Maintainers:** Capture the screenshots below during execution and save them inside `./screenshots/` in your GitHub repository.

| Step | Verification Artifact | Screenshot Placeholder | 
| ----- | ----- | ----- | 
| **1** | **Azure Firewall & Spoke Route Table (`rt-spoke-to-firewall`)** showing `0.0.0.0/0` routed to `azfw-hub-sec` private IP (`10.23.1.4`). | `![Azure Firewall UDR](./screenshots/01-azure-firewall-udr-routing.png)` | 
| **2** | **PaaS Public Network Access Disabled** showing Storage, Key Vault, and SQL Server networking blades set to `Disabled` with `Approved` Private Endpoints. | `![PaaS Private Endpoints](./screenshots/02-paas-disabled-public-access-pe.png)` | 
| **3** | **Split-Horizon Private DNS Verification (`nslookup`)** proving `*.blob.core.windows.net`, `*.vault.azure.net`, and `*.database.windows.net` resolve to `10.24.2.x` private IPs. | `![Private DNS Resolution](./screenshots/03-private-dns-nslookup-proof.png)` | 
| **4** | **Azure Private Link Service (`pls-internal-api`)** showing the generated consumer **Alias** and attached Internal Standard Load Balancer. | `![Private Link Service](./screenshots/04-private-link-service-alias.png)` | 

## 📚 Further Study & Official Documentation

* 📖 [Microsoft Learn: What is a private endpoint?](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview)

* 📖 [Microsoft Learn: Azure Private Endpoint private DNS zone values](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)

* 📖 [Microsoft Learn: What is Azure Private Link service?](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview)

* 📖 [Microsoft Learn: Deploy and configure Azure Firewall in a hybrid/hub-spoke network](https://learn.microsoft.com/en-us/azure/firewall/tutorial-firewall-deploy-portal)

* 📖 [Microsoft Learn: Azure Firewall Basic overview](https://learn.microsoft.com/en-us/azure/firewall/basic-overview)

* 🎓 [Microsoft Certification: Exam SC-500 Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/sc-500/)

## 🎓 Key Takeaways from the Lab

* **Private Endpoints Disable NSG Evaluation by Default Unless Enabled:** Historically, Private Endpoint subnets bypassed NSG rules; today, you can explicitly enable **Network policies for private endpoints** (`PrivateEndpointNetworkPolicies = Enabled`) on `snet-private-endpoints` if you want NSGs or UDRs to filter traffic destined for your Private Endpoints.

* **Split-Horizon DNS Is Mandatory for TLS SNI Validation:** Never connect to a Private Endpoint by raw IP address (`https://10.24.2.4`)—PaaS TLS certificates validate the public FQDN (`kv-name.vault.azure.net`). **Private DNS Zones** (`privatelink.*`) ensure clients resolve the original FQDN to the private IPv4 address seamlessly.

* **Private Link Prevents Data Exfiltration to Rogue Tenants:** Even if an insider gains credentials to an external attacker's Azure Storage account, if outbound internet access is blocked by **Azure Firewall** and private connectivity is restricted to approved Private Endpoints, they cannot exfiltrate data to an unauthorized storage account.

* **Private Link Service Enables Overlapping-IP SaaS Connectivity:** Unlike VNet Peering (which fails when two VNets share overlapping CIDR blocks), **Azure Private Link Service** uses Source NAT (`snet-pls-provider`) so consumers can connect privately even if their VNet address space collides with the provider's VNet.
