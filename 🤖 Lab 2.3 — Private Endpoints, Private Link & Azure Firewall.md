<div align="center">

# 🔐 Lab 2.3 — Private Endpoints, Private Link & Azure Firewall

### *Take your PaaS services off the public internet and inspect every packet that reaches them.*

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-Az_Module-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Level](https://img.shields.io/badge/Level-Intermediate-F2C811?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-~2_hours-00B7C3?style=for-the-badge)
![Cost](https://img.shields.io/badge/Est._Cost-%3C_%245_if_cleaned_up-107C10?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Network_Security-D13438?style=for-the-badge)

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
| 🎯 **Objective** | Remove the public attack surface of three Azure PaaS services and force all private access through a central, inspecting Azure Firewall. |
| 🧱 **Services secured** | Azure Storage (Blob), Azure SQL Database, Azure Key Vault |
| 🛡️ **Controls implemented** | Public network access **disabled** · **Private Endpoints** (Azure Private Link) · **Private DNS zones** · **Azure Firewall** application rules (FQDN-based) · **UDRs** to steer traffic through the firewall |
| 🏗️ **Topology** | Hub-and-spoke: Hub (firewall + private endpoints) and Spoke (client VM, no public IP) |
| 🔎 **What you prove** | (1) FQDNs resolve to private IPs inside the VNet, (2) the same FQDNs are unreachable from the internet, (3) the firewall logs and allows only the FQDNs you whitelisted, (4) everything else is denied. |

> [!IMPORTANT]
> **Why this matters:** Disabling public access alone gives you isolation. Adding Azure Firewall in the path gives you **visibility, FQDN allow-listing and a single choke point** for audit. This is the pattern auditors and Zero Trust architectures expect for regulated workloads.

**Learning outcomes**

- 🔹 Explain the difference between *Service Endpoints*, *Private Endpoints* and *Private Link Service*.
- 🔹 Deploy Private Endpoints for `blob`, `sqlServer` and `vault` sub-resources.
- 🔹 Configure Private DNS zones and zone groups so name resolution "just works".
- 🔹 Force private-endpoint traffic through Azure Firewall using UDRs and application rules.
- 🔹 Validate, log and tear down the environment safely.

---

## ✅ Prerequisites

| # | Requirement | Details |
|---|---|---|
| 1 | ☁️ **Azure subscription** | Contributor + User Access Administrator (or Owner) on a **lab / sandbox** subscription |
| 2 | 💻 **Shell** | [Azure Cloud Shell (PowerShell)](https://shell.azure.com) *(recommended, Az modules pre-installed)* or PowerShell 7.4+ locally |
| 3 | 📦 **Az modules (local only)** | `Az.Accounts`, `Az.Network`, `Az.Storage`, `Az.Sql`, `Az.KeyVault`, `Az.PrivateDns`, `Az.Compute`, `Az.Resources`, `Az.Monitor`, `Az.OperationalInsights` |
| 4 | 🌍 **Region with capacity** | Example uses `westeurope`. Change `$location` if a VM size or service is unavailable |
| 5 | 🔑 **Resource providers registered** | `Microsoft.Network`, `Microsoft.Storage`, `Microsoft.Sql`, `Microsoft.KeyVault`, `Microsoft.Compute`, `Microsoft.OperationalInsights`, `Microsoft.Insights` |
| 6 | 🧠 **Knowledge** | Basic VNets, subnets, peering, DNS and routing concepts |

**Address plan used in this lab**

| Network | Subnet | CIDR | Purpose |
|---|---|---|---|
| 🟦 `vnet-hub` | `AzureFirewallSubnet` | `10.0.1.0/26` | Azure Firewall (name is mandatory, /26 minimum) |
| 🟦 `vnet-hub` | `snet-pe` | `10.0.2.0/24` | Private Endpoints |
| 🟩 `vnet-spoke` | `snet-workload` | `10.1.1.0/24` | Client VM (no public IP) |

> [!WARNING]
> Run this lab only in a **non-production subscription**. It creates billable resources (Azure Firewall is the main one). Always complete the [clean-up](#step-11--clean-up) step.

---

## 🗺️ Architecture & Diagrams

### 1️⃣ Target architecture

```mermaid
flowchart LR
    subgraph SPOKE["🟩 Spoke VNet 10.1.0.0/16"]
        VM["🖥️ Ubuntu client VM<br/>snet-workload 10.1.1.0/24<br/>no public IP"]
        UDR["🧭 Route table<br/>10.0.2.0/24 and 0.0.0.0/0<br/>next hop = Firewall"]
    end

    subgraph HUB["🟦 Hub VNet 10.0.0.0/16"]
        FW["🔥 Azure Firewall<br/>AzureFirewallSubnet 10.0.1.0/26<br/>FQDN application rules"]
        subgraph PES["snet-pe 10.0.2.0/24"]
            PE1["🔌 PE blob"]
            PE2["🔌 PE sqlServer"]
            PE3["🔌 PE vault"]
        end
    end

    DNS["📖 Private DNS zones<br/>privatelink.blob / database / vaultcore"]

    ST[("🗄️ Storage<br/>public access Disabled")]
    SQL[("🛢️ Azure SQL<br/>public access Disabled")]
    KV[("🔑 Key Vault<br/>public access Disabled")]

    VM --> UDR --> FW
    FW --> PE1
    FW --> PE2
    FW --> PE3
    PE1 -. Private Link .-> ST
    PE2 -. Private Link .-> SQL
    PE3 -. Private Link .-> KV
    DNS -. linked to hub and spoke .- HUB
    DNS -. linked to hub and spoke .- SPOKE
    SPOKE <-- VNet peering --> HUB
```

### 2️⃣ Name resolution and traffic flow

```mermaid
sequenceDiagram
    autonumber
    participant VM as 🖥️ Client VM (spoke)
    participant AD as 📡 Azure DNS 168.63.129.16
    participant PDZ as 📖 Private DNS zone
    participant FW as 🔥 Azure Firewall
    participant PE as 🔌 Private Endpoint
    participant PaaS as ☁️ PaaS service

    VM->>AD: Resolve stlab23xxxx.blob.core.windows.net
    AD->>PDZ: CNAME to privatelink.blob.core.windows.net
    PDZ-->>VM: A record 10.0.2.x (private IP)
    VM->>FW: HTTPS to 10.0.2.x (UDR next hop = Firewall)
    FW->>FW: Match FQDN application rule (SNI) and log
    FW->>PE: Forward (SNAT to firewall IP)
    PE->>PaaS: Private Link (Microsoft backbone)
    PaaS-->>PE: Response
    PE-->>FW: Response
    FW-->>VM: Response (symmetric path)
```

### 3️⃣ Lab execution flow

```mermaid
flowchart TD
    A["Step 0<br/>Login and variables"] --> B["Step 1<br/>RG, VNets, peering"]
    B --> C["Step 2<br/>Deploy Storage, SQL, Key Vault<br/>and seed data"]
    C --> D["Step 3<br/>Private DNS zones and links"]
    D --> E["Step 4<br/>Create Private Endpoints<br/>and DNS zone groups"]
    E --> F["Step 5<br/>Disable public network access"]
    F --> G["Step 6<br/>Deploy Azure Firewall<br/>and policy rules"]
    G --> H["Step 7<br/>UDR to force traffic via Firewall"]
    H --> I["Step 8<br/>Deploy client VM"]
    I --> J["Step 9<br/>Validate"]
    J --> K["Step 10<br/>Firewall logs"]
    K --> L["Step 11<br/>Clean up"]
    style F fill:#D13438,color:#fff
    style G fill:#F2C811,color:#000
    style J fill:#107C10,color:#fff
```

### 4️⃣ Service Endpoint vs Private Endpoint (quick comparison)

| Feature | 🚪 Service Endpoint | 🔌 Private Endpoint |
|---|---|---|
| IP used to reach service | Public IP (over the Azure backbone) | **Private IP from your subnet** |
| Public access can be fully disabled | ❌ No (firewall rules only) | ✅ Yes |
| Reachable from on-premises / peered VNets | ❌ Limited | ✅ Yes (VPN / ExpressRoute / peering) |
| Per-instance granularity | ❌ Per service type | ✅ Per resource and sub-resource |
| DNS change needed | No | ✅ Yes (Private DNS zone) |
| Inspectable by Azure Firewall | ❌ | ✅ |

---

## 🧪 Lab Walkthrough (Step-by-Step)

> [!NOTE]
> Each step lists the **portal path** and the **expected result**. The exact PowerShell for every step is in the [Automation section](#️-automation--powershell-snippets) using the same step numbers.

### Step 0 — Prepare the environment
1. Open **Azure Cloud Shell → PowerShell**.
2. Select the lab subscription and define naming variables (a random suffix keeps globally unique names unique).
- ✅ *Expected:* `Get-AzContext` shows the correct subscription.

### Step 1 — Create resource group, hub and spoke networks
1. **Resource groups → Create** → `rg-lab23-privatelink`.
2. **Virtual networks → Create** `vnet-hub` (`10.0.0.0/16`) with `AzureFirewallSubnet` and `snet-pe`.
3. Create `vnet-spoke` (`10.1.0.0/16`) with `snet-workload`.
4. On each VNet → **Peerings → Add**, create peering in both directions.
- ✅ *Expected:* Both peerings show **Connected**.

### Step 2 — Deploy the PaaS services and seed test data
1. **Storage account** (Standard LRS) → container `data` (private) → upload `hello.txt`.
2. **SQL server + Basic database** (`sqldb-lab23`), SQL authentication.
3. **Key Vault** (Standard, Azure RBAC) → grant yourself *Key Vault Secrets Officer* → create secret `lab-secret`.
> [!TIP]
> Seed data **before** disabling public access. Afterwards, data-plane operations from outside the VNet will be blocked (which is exactly what we want to prove).
- ✅ *Expected:* All three services are reachable publicly at this stage.

### Step 3 — Create Private DNS zones and link them
1. **Private DNS zones → Create** the three zones below.
2. For each zone → **Virtual network links → Add** → link **both** `vnet-hub` and `vnet-spoke` (no auto-registration).

| Service | Private DNS zone | Private Endpoint group ID |
|---|---|---|
| Storage (Blob) | `privatelink.blob.core.windows.net` | `blob` |
| Azure SQL | `privatelink.database.windows.net` | `sqlServer` |
| Key Vault | `privatelink.vaultcore.azure.net` | `vault` |

> [!IMPORTANT]
> The **hub** link is required: Azure Firewall resolves the FQDNs in its application rules through the hub VNet DNS. Without it, the rule would resolve the *public* IP and fail.
- ✅ *Expected:* 6 VNet links (3 zones × 2 VNets) in **Completed** state.

### Step 4 — Create Private Endpoints (with DNS zone groups)
1. Open each PaaS resource → **Networking → Private endpoint connections → + Private endpoint**.
2. Place them in `vnet-hub / snet-pe`; target sub-resource `blob`, `sqlServer`, `vault` respectively.
3. On the DNS tab, integrate with the matching Private DNS zone.
- ✅ *Expected:* Connection state **Approved**; A records appear automatically in each private zone.

### Step 5 — Disable public network access
1. Storage → **Networking → Public network access → Disabled**.
2. SQL server → **Networking → Public network access → Disable**.
3. Key Vault → **Networking → Allow public access from → Disable public access**.
- ✅ *Expected:* Access from Cloud Shell / the internet now fails with `403 Forbidden`.

### Step 6 — Deploy Azure Firewall and allow-list the FQDNs
1. Create a **Firewall Policy** (Standard tier).
2. Create **Azure Firewall** (Standard, `AZFW_VNet`) in `vnet-hub` with a Standard static public IP.
3. In the policy add an **Application rule collection** (priority 200, *Allow*), source `10.1.1.0/24`:

| Rule | Protocol | Target FQDN |
|---|---|---|
| `allow-blob` | `Https:443` | `<storage>.blob.core.windows.net` |
| `allow-sql` | `Mssql:1433` | `<sqlserver>.database.windows.net` |
| `allow-kv` | `Https:443` | `<keyvault>.vault.azure.net` |

> [!NOTE]
> **Why application rules?** Application rules always SNAT to the firewall IP. This keeps traffic **symmetric** (client → firewall → PE → firewall → client) without extra SNAT configuration. The alternative (network rules) needs the firewall to SNAT private ranges, otherwise the return path from the hub PE goes directly to the spoke and is dropped.
- ✅ *Expected:* Firewall status **Succeeded**; note its private IP (typically `10.0.1.4`).

### Step 7 — Force traffic through the firewall with UDRs
1. **Route tables → Create** `rt-spoke-workload` (disable BGP propagation).
2. Add routes: `10.0.2.0/24 → Virtual appliance → <firewall private IP>` and `0.0.0.0/0 → Virtual appliance → <firewall private IP>`.
3. Associate the route table with `vnet-spoke / snet-workload`.
> [!NOTE]
> The `/24` route is **more specific** than the `/16` peering route, so it wins and diverts PE-bound traffic to the firewall. The default route also makes the firewall control all other egress.
- ✅ *Expected:* Effective routes on the VM NIC show the next hop as *Virtual appliance*.

### Step 8 — Deploy the client VM (no public IP)
1. Create an Ubuntu 24.04 `Standard_B1s` VM in `snet-workload` with **no public IP** and no NSG exposure.
2. Use **Run command** (no Bastion needed) to execute tests.
- ✅ *Expected:* VM provisioning state **Succeeded**.

### Step 9 — Validate (the proof)

| # | Test | Where | Expected result |
|---|---|---|---|
| 1 | DNS lookup of the three FQDNs | Client VM | Private IPs `10.0.2.x` |
| 2 | HTTPS to blob / Key Vault endpoints | Client VM | **An HTTP status code** from the service (401/403/404/409 depending on endpoint). `000` means blocked |
| 3 | TCP 1433 to SQL FQDN | Client VM | Connection succeeds |
| 4 | HTTPS to `https://example.com` | Client VM | **Fails** (`000`) — not in the allow-list |
| 5 | HTTPS to blob FQDN | Cloud Shell / internet | `403 Forbidden` (`AuthorizationFailure`) |
| 6 | Blob upload using storage key | Cloud Shell / internet | **Fails** |

### Step 10 — Review firewall logs (optional but recommended)
1. Firewall → **Diagnostic settings** → send `AZFWApplicationRule` to a Log Analytics workspace (resource-specific tables).
2. Run the KQL query from the automation section and confirm the **Allow** and **Deny** entries.

### Step 11 — Clean up
Delete the resource group, then purge the soft-deleted Key Vault (see automation). ✅ *Expected:* No billable resources remain.

---

## ⚙️ Automation — PowerShell Snippets

> [!TIP]
> Run the blocks **in order** in the same Cloud Shell session so the variables persist. Each block maps to the step number above.

### Step 0 — Login and variables

```powershell
# Connect (not required in Cloud Shell)
Connect-AzAccount
Set-AzContext -Subscription "<your-subscription-id-or-name>"

# Register providers (safe to re-run)
"Microsoft.Network","Microsoft.Storage","Microsoft.Sql","Microsoft.KeyVault",
"Microsoft.Compute","Microsoft.OperationalInsights","Microsoft.Insights" |
    ForEach-Object { Register-AzResourceProvider -ProviderNamespace $_ | Out-Null }

# Variables
$suffix    = Get-Random -Minimum 1000 -Maximum 9999
$location  = "westeurope"
$rg        = "rg-lab23-privatelink"

$hubName   = "vnet-hub"
$spokeName = "vnet-spoke"
$saName    = "stlab23$suffix"            # 3-24 chars, lowercase/numbers
$sqlName   = "sql-lab23-$suffix"
$dbName    = "sqldb-lab23"
$kvName    = "kv-lab23-$suffix"          # 3-24 chars
$fwName    = "afw-lab23"
$fwPolName = "afwp-lab23"
$rtName    = "rt-spoke-workload"
$vmName    = "vm-lab23-client"
$lawName   = "law-lab23-$suffix"

# Credentials used for SQL admin and the VM (stored only in memory)
$cred = Get-Credential -Message "Admin username/password for SQL and the VM (min 12 chars, complex)"

$tags = @{ lab = "2.3"; purpose = "privatelink"; owner = $env:USER }
```

### Step 1 — Resource group, hub/spoke networks, peering

```powershell
New-AzResourceGroup -Name $rg -Location $location -Tag $tags | Out-Null

# Hub VNet
$hubSubnets = @(
    New-AzVirtualNetworkSubnetConfig -Name "AzureFirewallSubnet" -AddressPrefix "10.0.1.0/26"
    New-AzVirtualNetworkSubnetConfig -Name "snet-pe"             -AddressPrefix "10.0.2.0/24"
)
$hub = New-AzVirtualNetwork -Name $hubName -ResourceGroupName $rg -Location $location `
        -AddressPrefix "10.0.0.0/16" -Subnet $hubSubnets

# Spoke VNet
$spokeSubnet = New-AzVirtualNetworkSubnetConfig -Name "snet-workload" -AddressPrefix "10.1.1.0/24"
$spoke = New-AzVirtualNetwork -Name $spokeName -ResourceGroupName $rg -Location $location `
          -AddressPrefix "10.1.0.0/16" -Subnet $spokeSubnet

# Bidirectional peering
Add-AzVirtualNetworkPeering -Name "hub-to-spoke" -VirtualNetwork $hub   -RemoteVirtualNetworkId $spoke.Id | Out-Null
Add-AzVirtualNetworkPeering -Name "spoke-to-hub" -VirtualNetwork $spoke -RemoteVirtualNetworkId $hub.Id   | Out-Null

Get-AzVirtualNetworkPeering -ResourceGroupName $rg -VirtualNetworkName $hubName |
    Select-Object Name, PeeringState
```

### Step 2 — Deploy PaaS services and seed test data

```powershell
# ---------- Storage ----------
$sa = New-AzStorageAccount -ResourceGroupName $rg -Name $saName -Location $location `
        -SkuName Standard_LRS -Kind StorageV2 -MinimumTlsVersion TLS1_2 `
        -AllowBlobPublicAccess $false -Tag $tags

$saKey = (Get-AzStorageAccountKey -ResourceGroupName $rg -Name $saName)[0].Value
$ctx   = New-AzStorageContext -StorageAccountName $saName -StorageAccountKey $saKey
New-AzStorageContainer -Name "data" -Context $ctx -Permission Off | Out-Null

"Hello from a private endpoint - Lab 2.3" | Out-File ./hello.txt
Set-AzStorageBlobContent -File ./hello.txt -Container "data" -Blob "hello.txt" -Context $ctx | Out-Null

# ---------- Azure SQL ----------
New-AzSqlServer -ResourceGroupName $rg -Location $location -ServerName $sqlName `
    -SqlAdministratorCredentials $cred -MinimalTlsVersion "1.2" -Tags $tags | Out-Null

New-AzSqlDatabase -ResourceGroupName $rg -ServerName $sqlName -DatabaseName $dbName `
    -Edition "Basic" -RequestedServiceObjectiveName "Basic" | Out-Null

# ---------- Key Vault (Azure RBAC) ----------
New-AzKeyVault -Name $kvName -ResourceGroupName $rg -Location $location `
    -EnableRbacAuthorization -Tag $tags | Out-Null

$me = (Get-AzADUser -SignedIn).Id
$kv = Get-AzKeyVault -VaultName $kvName -ResourceGroupName $rg
New-AzRoleAssignment -ObjectId $me -RoleDefinitionName "Key Vault Secrets Officer" -Scope $kv.ResourceId | Out-Null

Write-Host "Waiting 60s for RBAC propagation..." ; Start-Sleep -Seconds 60
Set-AzKeyVaultSecret -VaultName $kvName -Name "lab-secret" `
    -SecretValue (ConvertTo-SecureString "PrivateLink-Works!" -AsPlainText -Force) | Out-Null
```

### Step 3 — Private DNS zones and VNet links

```powershell
$zoneNames = @{
    blob  = "privatelink.blob.core.windows.net"
    sql   = "privatelink.database.windows.net"
    vault = "privatelink.vaultcore.azure.net"
}
$zones = @{}

foreach ($key in $zoneNames.Keys) {
    $zones[$key] = New-AzPrivateDnsZone -ResourceGroupName $rg -Name $zoneNames[$key]

    # Link to BOTH hub and spoke (no auto-registration)
    New-AzPrivateDnsVirtualNetworkLink -ResourceGroupName $rg -ZoneName $zoneNames[$key] `
        -Name "link-hub"   -VirtualNetworkId $hub.Id   | Out-Null
    New-AzPrivateDnsVirtualNetworkLink -ResourceGroupName $rg -ZoneName $zoneNames[$key] `
        -Name "link-spoke" -VirtualNetworkId $spoke.Id | Out-Null
}
```

### Step 4 — Private Endpoints with DNS zone groups

```powershell
$hub      = Get-AzVirtualNetwork -Name $hubName -ResourceGroupName $rg
$peSubnet = $hub.Subnets | Where-Object Name -eq "snet-pe"
$sqlSrv   = Get-AzSqlServer -ResourceGroupName $rg -ServerName $sqlName
$kv       = Get-AzKeyVault -VaultName $kvName -ResourceGroupName $rg

$targets = @(
    @{ Key="blob";  Name="pe-$saName-blob";  ResId=$sa.Id;          GroupId="blob"      },
    @{ Key="sql";   Name="pe-$sqlName-sql";  ResId=$sqlSrv.ResourceId; GroupId="sqlServer" },
    @{ Key="vault"; Name="pe-$kvName-vault"; ResId=$kv.ResourceId;  GroupId="vault"     }
)

foreach ($t in $targets) {
    $conn = New-AzPrivateLinkServiceConnection -Name "plsc-$($t.Key)" `
                -PrivateLinkServiceId $t.ResId -GroupId $t.GroupId

    $pe = New-AzPrivateEndpoint -ResourceGroupName $rg -Name $t.Name -Location $location `
                -Subnet $peSubnet -PrivateLinkServiceConnection $conn

    # Auto-create/maintain the A record in the private zone
    $cfg = New-AzPrivateDnsZoneConfig -Name "cfg-$($t.Key)" -PrivateDnsZoneId $zones[$t.Key].ResourceId
    New-AzPrivateDnsZoneGroup -ResourceGroupName $rg -PrivateEndpointName $t.Name `
        -Name "default" -PrivateDnsZoneConfig $cfg | Out-Null
}

# Verify
Get-AzPrivateEndpoint -ResourceGroupName $rg |
    Select-Object Name, @{n="State";e={$_.PrivateLinkServiceConnections[0].PrivateLinkServiceConnectionState.Status}}
```

### Step 5 — Disable public network access

```powershell
# Storage
Set-AzStorageAccount -ResourceGroupName $rg -Name $saName -PublicNetworkAccess Disabled | Out-Null

# Azure SQL
Set-AzSqlServer -ResourceGroupName $rg -ServerName $sqlName -PublicNetworkAccess "Disabled" | Out-Null

# Key Vault
Update-AzKeyVault -VaultName $kvName -ResourceGroupName $rg -PublicNetworkAccess "Disabled" | Out-Null

# Verify
(Get-AzStorageAccount -ResourceGroupName $rg -Name $saName).PublicNetworkAccess
(Get-AzSqlServer -ResourceGroupName $rg -ServerName $sqlName).PublicNetworkAccess
(Get-AzKeyVault -VaultName $kvName -ResourceGroupName $rg).PublicNetworkAccess
```

### Step 6 — Azure Firewall, policy and application rules

```powershell
# Firewall policy + public IP
$fwPolicy = New-AzFirewallPolicy -Name $fwPolName -ResourceGroupName $rg -Location $location -SkuTier "Standard"
$fwPip    = New-AzPublicIpAddress -Name "pip-$fwName" -ResourceGroupName $rg -Location $location `
              -Sku Standard -AllocationMethod Static

# Application rules (FQDN allow-list for the spoke workload subnet only)
$src = "10.1.1.0/24"
$ruleBlob = New-AzFirewallPolicyApplicationRule -Name "allow-blob" -SourceAddress $src `
              -Protocol "Https:443" -TargetFqdn "$saName.blob.core.windows.net"
$ruleSql  = New-AzFirewallPolicyApplicationRule -Name "allow-sql"  -SourceAddress $src `
              -Protocol "Mssql:1433" -TargetFqdn "$sqlName.database.windows.net"
$ruleKv   = New-AzFirewallPolicyApplicationRule -Name "allow-kv"   -SourceAddress $src `
              -Protocol "Https:443" -TargetFqdn "$kvName.vault.azure.net"

$appColl = New-AzFirewallPolicyFilterRuleCollection -Name "app-allow-private-paas" `
              -Priority 200 -ActionType Allow -Rule $ruleBlob, $ruleSql, $ruleKv

New-AzFirewallPolicyRuleCollectionGroup -Name "rcg-private-paas" -Priority 200 `
    -RuleCollection $appColl -FirewallPolicyObject $fwPolicy | Out-Null

# Deploy the firewall (takes ~5-10 minutes)
$hub = Get-AzVirtualNetwork -Name $hubName -ResourceGroupName $rg
$fw  = New-AzFirewall -Name $fwName -ResourceGroupName $rg -Location $location `
         -VirtualNetwork $hub -PublicIpAddress $fwPip `
         -SkuName "AZFW_VNet" -SkuTier "Standard" -FirewallPolicyId $fwPolicy.Id

$fwPrivateIp = $fw.IpConfigurations[0].PrivateIPAddress
Write-Host "Firewall private IP: $fwPrivateIp"
```

### Step 7 — User-Defined Routes on the spoke

```powershell
$rt = New-AzRouteTable -Name $rtName -ResourceGroupName $rg -Location $location -DisableBgpRoutePropagation

Add-AzRouteConfig -Name "to-pe-subnet-via-fw" -RouteTable $rt -AddressPrefix "10.0.2.0/24" `
    -NextHopType VirtualAppliance -NextHopIpAddress $fwPrivateIp | Out-Null
Add-AzRouteConfig -Name "default-via-fw"      -RouteTable $rt -AddressPrefix "0.0.0.0/0" `
    -NextHopType VirtualAppliance -NextHopIpAddress $fwPrivateIp | Out-Null
$rt | Set-AzRouteTable | Out-Null

# Associate with the workload subnet
$spoke = Get-AzVirtualNetwork -Name $spokeName -ResourceGroupName $rg
Set-AzVirtualNetworkSubnetConfig -VirtualNetwork $spoke -Name "snet-workload" `
    -AddressPrefix "10.1.1.0/24" -RouteTable $rt | Out-Null
$spoke | Set-AzVirtualNetwork | Out-Null
```

### Step 8 — Client VM (no public IP)

```powershell
$spoke  = Get-AzVirtualNetwork -Name $spokeName -ResourceGroupName $rg
$subnet = $spoke.Subnets | Where-Object Name -eq "snet-workload"

$nic = New-AzNetworkInterface -Name "nic-$vmName" -ResourceGroupName $rg -Location $location -SubnetId $subnet.Id

$vmCfg = New-AzVMConfig -VMName $vmName -VMSize "Standard_B1s" |
    Set-AzVMOperatingSystem -Linux -ComputerName $vmName -Credential $cred |
    Set-AzVMSourceImage -PublisherName "Canonical" -Offer "ubuntu-24_04-lts" -Skus "server" -Version "latest" |
    Set-AzVMOSDisk -CreateOption FromImage -StorageAccountType "Standard_LRS" |
    Add-AzVMNetworkInterface -Id $nic.Id |
    Set-AzVMBootDiagnostic -Disable

New-AzVM -ResourceGroupName $rg -Location $location -VM $vmCfg | Out-Null
```

### Step 9 — Validation

**9a. From inside the VNet (client VM via Run Command, no Bastion/public IP needed)**

```powershell
$script = @'
echo "=== 1. DNS (expect 10.0.2.x) ==="
for h in __SA__.blob.core.windows.net __SQL__.database.windows.net __KV__.vault.azure.net; do
  echo "--- $h"; getent hosts $h
done

echo; echo "=== 2. HTTPS via firewall (any HTTP code = path works, 000 = blocked) ==="
curl -s -m 20 -o /dev/null -w "blob  : HTTP %{http_code}\n" "https://__SA__.blob.core.windows.net/data/hello.txt"
curl -s -m 20 -o /dev/null -w "vault : HTTP %{http_code}\n" "https://__KV__.vault.azure.net/secrets?api-version=7.4"

echo; echo "=== 3. SQL TCP 1433 ==="
timeout 10 bash -c "</dev/tcp/__SQL__.database.windows.net/1433" && echo "SQL 1433: OPEN" || echo "SQL 1433: BLOCKED"

echo; echo "=== 4. Negative test: non-allow-listed site (expect 000) ==="
curl -s -m 10 -o /dev/null -w "example.com : HTTP %{http_code}\n" https://example.com
'@

$script = $script.Replace("__SA__",$saName).Replace("__SQL__",$sqlName).Replace("__KV__",$kvName)

$result = Invoke-AzVMRunCommand -ResourceGroupName $rg -VMName $vmName `
            -CommandId "RunShellScript" -ScriptString $script
$result.Value[0].Message
```

**9b. From the public internet (Cloud Shell / your laptop) — must FAIL**

```powershell
# DNS from outside resolves to a PUBLIC address
Resolve-DnsName "$saName.blob.core.windows.net" | Select-Object Name, Type, IPAddress

# Expect 403 Forbidden (AuthorizationFailure)
try { Invoke-WebRequest "https://$saName.blob.core.windows.net/data/hello.txt" -ErrorAction Stop }
catch { "Public blob access  -> HTTP $([int]$_.Exception.Response.StatusCode) (blocked)" }

# Expect failure using the storage key
try { Get-AzStorageBlob -Container "data" -Context $ctx -ErrorAction Stop }
catch { "Data-plane via key   -> blocked: $($_.Exception.Message.Split("`n")[0])" }

# Key Vault data plane from outside - expect Forbidden
try { Get-AzKeyVaultSecret -VaultName $kvName -Name "lab-secret" -ErrorAction Stop }
catch { "Key Vault public     -> blocked" }
```

### Step 10 — Firewall diagnostics and KQL (optional)

```powershell
$law = New-AzOperationalInsightsWorkspace -ResourceGroupName $rg -Name $lawName -Location $location -Sku "PerGB2018"

$fw   = Get-AzFirewall -Name $fwName -ResourceGroupName $rg
$logs = @("AZFWApplicationRule","AZFWNetworkRule","AZFWDnsQuery") | ForEach-Object {
    New-AzDiagnosticSettingLogSettingsObject -Enable $true -Category $_
}
New-AzDiagnosticSetting -Name "fw-diag" -ResourceId $fw.Id -WorkspaceId $law.ResourceId `
    -Log $logs -LogAnalyticsDestinationType "Dedicated" | Out-Null
```

Re-run the Step 9a script, wait ~5-10 minutes, then run in **Log Analytics → Logs**:

```kusto
AZFWApplicationRule
| where TimeGenerated > ago(1h)
| project TimeGenerated, SourceIp, Fqdn, DestinationPort, Protocol, Action, Rule
| order by TimeGenerated desc
```

### Step 11 — Clean up

```powershell
# Remove everything in the lab (firewall, VM, PEs, DNS zones, PaaS, networks)
Remove-AzResourceGroup -Name $rg -Force

# Key Vault is soft-deleted by default - purge it to free the name and avoid residual objects
Remove-AzKeyVault -VaultName $kvName -Location $location -InRemovedState -Force

# Remove local artifacts
Remove-Item ./hello.txt -ErrorAction SilentlyContinue
```

---

## 💰 Best Practices for Saving Lab Costs

> [!CAUTION]
> **Azure Firewall is billed per hour from the moment it is deployed**, even with no traffic (Standard SKU is roughly in the range of **~US$1.25/hour** plus data processing at the time of writing). Always confirm current prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/).

| # | 💡 Practice | Impact |
|---|---|---|
| 1 | 🕐 **Deploy the firewall last, delete it first.** Do Steps 1-5 (cheap) first, then Steps 6-9 in one focused sitting. | 🔥 High |
| 2 | ⏸️ **Deallocate the firewall** between sessions (snippet below). Billing for the firewall stops while deallocated. | 🔥 High |
| 3 | 🧹 **Delete the whole resource group** the same day. One command, no orphans. | 🔥 High |
| 4 | 🛢️ Use **SQL Basic (5 DTU)** or the free offer / serverless auto-pause where available. | Medium |
| 5 | 🖥️ Use a **B-series VM** with **Standard_LRS** disk, **no public IP**, and **deallocate** when idle. | Medium |
| 6 | 🚫 **Skip Azure Bastion**: use `Invoke-AzVMRunCommand` instead (saves the Bastion hourly fee). | Medium |
| 7 | 📊 Log to Log Analytics **only during validation**, then delete the diagnostic setting/workspace. | Medium |
| 8 | 🔌 Create **only the three private endpoints** you need; each PE is billed hourly plus data. | Low |
| 9 | 🔔 Set an **Azure Budget + alert** (e.g., $10) on the resource group. | 🛡️ Safety net |
| 10 | 🏷️ **Tag** resources (`lab`, `owner`, `expires`) and use Azure Policy / Automation to flag leftovers. | Governance |
| 11 | 🎓 Use **Visual Studio / MSDN credits or Free Trial credit**, not a production subscription. | Safety |

**Deallocate / reallocate the firewall between sessions**

```powershell
# ⏸️ Stop billing
$azfw = Get-AzFirewall -Name $fwName -ResourceGroupName $rg
$azfw.Deallocate()
Set-AzFirewall -AzureFirewall $azfw | Out-Null

# ▶️ Resume
$azfw = Get-AzFirewall -Name $fwName -ResourceGroupName $rg
$vnet = Get-AzVirtualNetwork -Name $hubName -ResourceGroupName $rg
$pip  = Get-AzPublicIpAddress -Name "pip-$fwName" -ResourceGroupName $rg
$azfw.Allocate($vnet, $pip)
Set-AzFirewall -AzureFirewall $azfw | Out-Null
# ⚠️ Re-check the firewall private IP still matches the UDR next hop after resuming.
```

**Create a budget guardrail (Portal path)**: *Cost Management + Billing → Budgets → Add → scope: resource group `rg-lab23-privatelink` → amount: 10 → alert at 50% / 90%.*

---

## 📸 Evidence & Screenshots

> Store images in `./images/` of your repository. Replace each placeholder with your actual capture and keep the file names. Mask subscription IDs and public IPs before publishing.

| # | Evidence | Placeholder | ✔ |
|---|---|---|---|
| 1 | Resource group with all resources | `![RG overview](./images/01-resource-group.png)` | ☐ |
| 2 | VNet peerings in **Connected** state | `![Peering](./images/02-vnet-peering.png)` | ☐ |
| 3 | Private DNS zones with VNet links | `![DNS links](./images/03-private-dns-links.png)` | ☐ |
| 4 | Private endpoints — connection state **Approved** | `![PE approved](./images/04-private-endpoints.png)` | ☐ |
| 5 | A records auto-created in each private zone | `![A records](./images/05-dns-a-records.png)` | ☐ |
| 6 | Public network access **Disabled** (Storage / SQL / Key Vault) | `![Public disabled](./images/06-public-access-disabled.png)` | ☐ |
| 7 | Azure Firewall policy — application rules | `![FW rules](./images/07-firewall-rules.png)` | ☐ |
| 8 | Route table and effective routes on the VM NIC | `![UDR](./images/08-effective-routes.png)` | ☐ |
| 9 | Client VM test output — private IPs + HTTP codes | `![VM tests](./images/09-vm-validation.png)` | ☐ |
| 10 | Public internet test — `403 Forbidden` / blocked | `![Public blocked](./images/10-public-blocked.png)` | ☐ |
| 11 | Firewall logs (KQL) showing Allow / Deny | `![KQL](./images/11-firewall-logs.png)` | ☐ |
| 12 | Resource group deleted / Key Vault purged | `![Cleanup](./images/12-cleanup.png)` | ☐ |

**Example embed (uncomment after adding your image):**

```markdown
<!-- ![Client VM validation](./images/09-vm-validation.png) -->
```

---

## 📚 Further Reading & Resources

| 🔗 Topic | Link |
|---|---|
| What is a Private Endpoint? | https://learn.microsoft.com/azure/private-link/private-endpoint-overview |
| What is Azure Private Link? | https://learn.microsoft.com/azure/private-link/private-link-overview |
| Private endpoint DNS integration (zone names) | https://learn.microsoft.com/azure/private-link/private-endpoint-dns |
| Use Azure Firewall to inspect traffic destined to a private endpoint | https://learn.microsoft.com/azure/private-link/inspect-traffic-with-azure-firewall |
| Azure Firewall features and SKUs | https://learn.microsoft.com/azure/firewall/features |
| Azure Firewall SNAT private ranges | https://learn.microsoft.com/azure/firewall/snat-private-range |
| Azure Firewall structured logs / Log Analytics tables | https://learn.microsoft.com/azure/firewall/firewall-structured-logs |
| Manage network policies for private endpoints (NSG / UDR support) | https://learn.microsoft.com/azure/private-link/disable-private-endpoint-network-policy |
| Hub-spoke network topology reference architecture | https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke |
| Azure Storage network security | https://learn.microsoft.com/azure/storage/common/storage-network-security |
| Azure SQL private link | https://learn.microsoft.com/azure/azure-sql/database/private-endpoint-overview |
| Azure Key Vault private link | https://learn.microsoft.com/azure/key-vault/general/private-link-service |
| Az PowerShell reference | https://learn.microsoft.com/powershell/azure/ |
| Azure Policy: deny public network access for PaaS | https://learn.microsoft.com/azure/governance/policy/samples/built-in-policies |
| Microsoft Cloud Security Benchmark (Network Security) | https://learn.microsoft.com/security/benchmark/azure/mcsb-network-security |
| Azure Well-Architected Framework — Security pillar | https://learn.microsoft.com/azure/well-architected/security/ |

---

## 🎯 Take-Aways

- ✅ **Private Endpoint = private IP in your VNet for one specific PaaS resource.** Combined with *"Public network access: Disabled"*, the service has **no internet-facing door**.
- ✅ **DNS is the glue.** Most Private Link failures are DNS failures. Link the private zones to **every VNet that resolves the name** (including the hub where the firewall resolves FQDNs).
- ✅ **Routing decides inspection.** Peering creates system routes; a **more specific UDR** (`/24` for the PE subnet) is what steers PE-bound traffic into Azure Firewall.
- ✅ **Application rules keep the path symmetric** thanks to SNAT. With network rules, plan SNAT or PE-subnet route/NSG policies explicitly.
- ✅ **Least privilege at the network layer:** only the exact FQDNs you listed are reachable; everything else (e.g., `example.com`) is denied by default.
- ✅ **Seed first, lock down second:** data-plane operations from outside the VNet stop working once public access is disabled; plan automation and CI/CD access accordingly (self-hosted agents inside the VNet).
- ✅ **Cost discipline is a security skill:** deploy the firewall only when needed, deallocate it, and delete the RG when done.

**🚀 Stretch goals**

- 🔸 Enable **Azure Firewall DNS proxy** and set the spoke VNet's custom DNS to the firewall IP.
- 🔸 Add **NSG and PE network policies** (`RouteTableEnabled` / `NetworkSecurityGroupEnabled`) on `snet-pe` for defence in depth.
- 🔸 Enforce the pattern with **Azure Policy** (Deny public network access; Audit private endpoint usage).
- 🔸 Upgrade to **Azure Firewall Premium** (TLS inspection, IDPS) or add **Private Link Service** to publish your own service privately.
- 🔸 Convert this lab to **Bicep / Terraform** and run it from a CI pipeline with an auto-expiry tag.

---

<div align="center">

**🏁 Lab 2.3 complete — your PaaS services are now private, inspected and auditable.**

*Made with ☁️ for hands-on Azure security learning · Contributions and issues welcome*

</div>
