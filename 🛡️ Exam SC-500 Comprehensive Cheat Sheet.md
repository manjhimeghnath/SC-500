# 🛡️ Exam SC-500 Comprehensive Cheat Sheet
> *A single-page, README-ready revision reference for **Microsoft Certified: Cloud and AI Security Engineer Associate (Exam SC-500: Implementing End-to-End Security Controls for Cloud and AI Workloads)**—covering every exam domain, service decision rule, CLI/KQL pattern, and architecture guardrail.*

---

## 📋 Exam Snapshot & Domain Weights

* **Certification:** Microsoft Certified: Cloud and AI Security Engineer Associate (`SC-500`)
* **Passing Score / Duration:** `700 / 1000` | `120 minutes` (proctored, includes interactive components/case studies)
* **Role Focus:** Implementing, configuring, and hardening security controls across Azure, hybrid, and AI workloads (not just monitoring)

| Domain | Exam Weight | Core Pillars |
| :--- | :---: | :--- |
| **1. Manage Identity, Access & Governance** | **20–25%** | Entra ID, PIM, Conditional Access, App/Service Principal Governance, Azure Key Vault, RBAC, Azure Policy, Locks, Azure Backup Security |
| **2. Secure Storage, Databases & Networking** | **25–30%** | Storage Firewalls/SAS/Entra Auth, Defender for Storage, Azure SQL TDE/Auditing/Masking, NSGs/ASGs, Azure Firewall, Private Link/DNS, Virtual WAN, AVNM, Entra Private Access |
| **3. Secure Compute & AI Security** | **20–25%** | AI Foundry Guardrails, Entra Agent ID, Copilot Studio Protections, Purview DSPM for AI, Defender for AI, Trusted Launch VMs, Bastion/JIT, Defender for Servers, AKS/Containers, App Service/WAF/APIM |
| **4. Manage & Monitor Security Posture** | **20–25%** | Defender CSPM & Attack Paths, Defender Workload Plans, Multicloud (AWS/GCP) & Arc, Microsoft Sentinel Ingestion/Retention/Automation, Microsoft Security Copilot |

---

## 🔐 Domain 1: Manage Identity, Access & Governance (20–25%)

### Microsoft Entra ID, PIM & Conditional Access
* **Privileged Identity Management (PIM):** Convert permanent **Active** admins into **Eligible** (JIT) assignments; enforce **MFA**, **justification**, **approval**, and bounded duration (e.g., 4–8 hours) for both Entra roles and Azure RBAC.
* **Break-Glass Accounts:** Maintain **two cloud-only** emergency accounts (`*.onmicrosoft.com`), store credentials out-of-band, exclude them from restrictive Conditional Access policies (device compliance/location), and trigger high-priority alerts on any sign-in.
* **Conditional Access (CA):** Test in **Report-only** mode first; block legacy authentication; enforce MFA and compliant/hybrid-joined device posture; use **Workload Identities CA** for service principals where supported.
* **App Registrations vs. Enterprise Applications:**
  * *App Registration* = global application blueprint/definition in the home tenant.
  * *Enterprise Application (Service Principal)* = local tenant instance where permissions, user/group assignments, and CA/SSO policies apply.
* **Consent Governance:** Disable unrestricted user consent to high-risk Graph permissions; require admin consent workflows and assign explicit **Owners** to every app.

### Azure Key Vault & Governance
* **Key Vault Hardening:** Enable **Azure RBAC** (preferred over legacy vault access policies), **Soft-Delete**, and **Purge Protection** (mandatory for CMK scenarios).
* **Rotation & Versionless URIs:** Configure automated **Key Rotation Policies** and reference **versionless key/secret URIs** in apps so rotations do not break workloads.
* **Key Vault Backup/Restore Rules:** Backups can only be restored within the **same Microsoft Entra tenant**, **same Azure geography**, and **compatible vault SKU/key type** (HSM keys require Premium/Managed HSM targets).
* **Azure RBAC, Policy & Locks:**
  * Prefer **Managed Identities** over service principal secrets.
  * **Azure Policy** enforces compliance (`Audit`, `Deny`, `DeployIfNotExists`, `Modify`) across management groups/subscriptions.
  * **Resource Locks** (`CanNotDelete`, `ReadOnly`) protect control-plane resources, *not* data-plane blobs/rows; **Deployment Stacks** deny settings can block even `Owner` modifications.
* **Azure Backup Security:** Enable **Soft Delete**, **Immutable Vault** (locked for irreversible protection), and **Multi-User Authorization (MUA)** via a **Resource Guard** in a separate subscription or tenant.

---

## 🌐 Domain 2: Secure Storage, Databases & Networking (25–30%)

### Azure Storage Security
* **Authentication Hierarchy (Best → Worst):**
  1. **Microsoft Entra ID / Managed Identity** + Azure RBAC (`Storage Blob Data Reader/Contributor`) + `AllowSharedKeyAccess = $false`.
  2. **User Delegation SAS** (signed with Entra ID credentials, short-lived, HTTPS-only).
  3. **Service / Account SAS** (signed with storage account key—avoid when Entra auth is possible; revoking requires rotating account keys).
* **Network & Threat Controls:** Restrict storage firewall to selected VNets/IPs or **Private Endpoints**; enable **Defender for Storage** (malware scanning and sensitive data threat detection) and **Immutable Storage (WORM)** where compliance requires.

### Azure Database Security (SQL & Managed Instance)
* **Encryption:**
  * **TDE (Transparent Data Encryption):** Encrypts database files, logs, and backups at rest (Service-Managed Key or **CMK** in Key Vault).
  * **Always Encrypted:** Client-side encryption of sensitive columns so even DBAs and cloud admins cannot view plaintext.
* **Access & Governance:** Enforce **Microsoft Entra-only authentication**, configure **Dynamic Data Masking** for non-privileged queries, enable **Auditing** (to Log Analytics/Storage), and activate **Defender for Databases** (SQL vulnerability assessments + Advanced Threat Protection).

### Azure & Hybrid Networking
* **NSG vs. ASG vs. AVNM:**
  * **NSG:** Stateful Layer-4 packet filter evaluated at subnet and NIC levels (lowest priority number wins; `100`–`4096`).
  * **ASG (Application Security Group):** Groups NICs by workload role (`ASG-Web`, `ASG-App`, `ASG-DB`) so NSG rules avoid hardcoded IPs.
  * **AVNM (Azure Virtual Network Manager):** Centrally manages connectivity topologies and **Security Admin Rules** across subscriptions—evaluated *before* NSGs (`Allow`, `AlwaysAllow`, `Deny`).
* **Azure Firewall & Routing:**
  * Deploy in `AzureFirewallSubnet` (minimum `/26`) or inside a **Virtual WAN Secured Hub**.
  * Use **User-Defined Routes (UDRs)** (`0.0.0.0/0` -> `Virtual Appliance` IP) to force spoke egress and east-west traffic through Azure Firewall.
  * Rule evaluation order in Firewall Policy: **DNAT → Network Rules → Application Rules**.
* **Private Link & Private DNS:** **Private Endpoints** map PaaS services to a private VNet IP; pair with linked **Private DNS Zones** (`privatelink.<service>.core.windows.net`) so FQDNs resolve privately.
* **Microsoft Entra Private Access:** ZTNA replacement for legacy VPNs—grants identity- and Conditional Access-governed access to private internal apps/subnets without opening inbound firewall ports.
* **Diagnostics:** Use **Azure Network Watcher** (*IP Flow Verify*, *Next Hop*, *Effective Security Rules*, *Connection Troubleshoot*) to debug NSG/UDR/peering issues.

---

## 🤖 Domain 3: Secure Compute & AI Security (20–25%)

### AI & Agentic Workload Security
* **Azure AI Foundry Guardrails & Content Safety:**
  * Filter harmful categories (Hate, Self-Harm, Sexual, Violence) plus **Prompt Shields** (jailbreak / indirect prompt injection) and **Groundedness** detection.
  * *Exam Nuance:* An agent-level guardrail overrides/replaces the underlying model's default guardrail; tool-point moderation applies only to tools supporting moderation.
* **Microsoft Entra Agent ID & Governance:**
  * Treat AI agents as distinct identities (**Entra Agent ID**) rather than shared human accounts.
  * Apply **Conditional Access for Agent ID**, least-privilege API/tool scopes, and explicit admin approval for third-party/partner data access.
* **Microsoft Copilot Studio Protections:** Enforce authenticated user context, restrict knowledge sources to permissioned repositories, enable **real-time agent protection**, and gate high-impact actions/connectors.
* **Microsoft Purview DSPM for AI:** Discover sensitive data exposure in AI prompts/responses, identify **SharePoint overexposure**, and enforce sensitivity labels/DLP across Copilot and AI apps.
* **Defender for AI Services:** Enabled at the subscription level to detect prompt injection, credential theft, and anomalous AI usage (supports optional prompt evidence and `UserSecurityContext` enrichment).

### Servers, VMs, Containers & App Platforms
* **VM Hardening:**
  * **Trusted Launch:** Enables **Secure Boot**, **vTPM**, and boot integrity monitoring.
  * **Disk Encryption:** Azure Disk Encryption (BitLocker/dm-crypt) or Encryption at Host / CMK Disk Encryption Sets.
  * **Zero Public IP Access:** Combine **Azure Bastion** (browser TLS 443 RDP/SSH) + **JIT VM Access** (temporarily opens NSG ports).
  * **Azure Machine Configuration:** Audits and enforces OS baselines (`ApplyAndAutoCorrect` + remediation tasks; requires system-assigned identity + guest configuration extension).
  * **Defender for Servers:** Provides EDR (MDE), vulnerability management, File Integrity Monitoring, and **agentless VM scanning** (via disk snapshots).
* **Containers & AKS:** Harden images in **Azure Container Registry (ACR)** (Microsoft Entra auth, Defender vulnerability scanning, content trust/signing); secure **AKS** with Entra RBAC, **Azure Policy for AKS** (Gatekeeper/OPA), network policies, Private Cluster, and **Defender for Containers**.
* **App Service, Logic Apps & APIs:**
  * **App Service / Functions:** Enforce HTTPS-only, TLS 1.2+, Managed Identity, Easy Auth (Entra ID), VNet Integration, and Private Endpoints.
  * **Azure Logic Apps:** Restrict trigger/run-history IP ranges, secure inputs/outputs on sensitive actions, and use Managed Identities.
  * **WAF (Application Gateway / Front Door):** Must be in **Prevention** mode (not *Detection*) to actively block OWASP/bot threats; custom rules evaluate by lowest priority number first.
  * **API Management (APIM):** Acts as both API and **AI Gateway**—enforces JWT/Entra validation, subscription keys, IP filtering, and rate/token-limit policies.

---

## 📊 Domain 4: Manage & Monitor Security Posture (20–25%)

### Microsoft Defender for Cloud (CSPM & Workload Plans)
* **Defender CSPM vs. Workload Plans:**
  * **Defender CSPM:** Agentless posture governance, **Attack Path Analysis** (chaining exposures to crown-jewel assets), **Cloud Security Explorer** (graph queries), and regulatory compliance frameworks.
  * **Workload Plans:** Runtime threat detection and alerts for Servers, Storage, Databases, Containers, Key Vault, App Service, and AI Services.
* **Hybrid & Multicloud:** Onboard on-premises/edge servers with **Azure Arc**; connect **AWS** and **GCP** accounts natively in Defender for Cloud for unified CSPM and workload coverage.

### Microsoft Sentinel (SIEM / SOAR)
* **Data Collection & Custom Tables:**
  * Use **Data Collection Rules (DCRs)** with **Azure Monitor Agent (AMA)** to filter noisy logs at ingestion.
  * Custom log tables end with `_CL`.
* **Log Table Plans & Retention:**
  * **Analytics Logs:** Full KQL alerting, NRT/scheduled rules, up to 2 years interactive retention (up to 12 years total retention).
  * **Basic / Auxiliary Logs:** Lower-cost ingestion for high-volume verbose logs; **Auxiliary** is the lowest-cost queryable tier (use **Search Jobs** and **Restore** for deep historical investigation).
* **Automation:** **Automation Rules** handle lightweight incident triage (assign, tag, close, trigger playbooks); **Playbooks (Logic Apps)** execute multi-step enrichment and containment.

### Microsoft Security Copilot
* **Architecture & RBAC:** Configure dedicated Security Copilot workspaces and capacity (**SCUs**); access to underlying data respects the signed-in analyst's **Entra / Defender / Sentinel RBAC** permissions.
* **Plugins & Agents:** Enable Microsoft plugins (Defender XDR, Sentinel, Entra, Intune, Purview) and **Security Store** / custom agents (requires Global Admin approval where partner agents access Microsoft data).

---

## ⚡ Quick Decision Matrix ("Choose This When...")

| Scenario Requirement | Best-Fit Control / Service | Why Not the Alternative? |
| :--- | :--- | :--- |
| Enforce security rules *before* NSGs across 50 VNets | **AVNM Security Admin Rules** | Manual NSGs per subnet do not scale and can be overridden by local subnet admins |
| Temporary admin access with approval & justification | **Microsoft Entra PIM** | Standing RBAC/Entra roles leave permanent blast radius |
| Access Azure Storage from a VM without secrets | **Managed Identity + Entra RBAC** | Account keys and long-lived SAS tokens create secret rotation and leakage risks |
| Block OWASP SQLi/XSS at global HTTP edge | **Azure WAF in Prevention Mode** | NSGs and Azure Firewall network rules do not inspect Layer-7 HTTP payloads |
| Throttle tokens and authenticate AI model calls | **APIM as AI Gateway** | Direct model endpoints lack centralized token-rate quotas and multi-backend routing |
| Find chained exposures to critical cloud data | **Defender CSPM Attack Path Analysis** | Raw Secure Score lists lack graph context showing exploit chains |
| Store verbose firewall/proxy logs cheaply for compliance | **Sentinel Auxiliary / Archive Tier** | Standard Analytics ingestion is costly for high-volume low-signal telemetry |

---

## 🛠️ Essential Commands & KQL Snippets

### PowerShell / Azure CLI Quick Checks
```powershell
# Disable Shared Key access on Storage to enforce Entra ID / Managed Identity
Set-AzStorageAccount -ResourceGroupName "rg-sec" -Name "stsecure01" -AllowSharedKeyAccess $false

# Enable Purge Protection on Key Vault
Update-AzKeyVault -VaultName "kv-sec-01" -ResourceGroupName "rg-sec" -EnablePurgeProtection

# Check Defender for Cloud pricing plans on current subscription
Get-AzSecurityPricing | Select-Object Name, PricingTier, SubPlan
```

### High-Yield Sentinel KQL Patterns
```kusto
// 1. Detect high-severity Defender / Sentinel alerts in the last 24h
SecurityAlert
| where TimeGenerated > ago(24h)
| where AlertSeverity in ("High", "Critical")
| summarize AlertCount = count() by AlertName, CompromisedEntity, ProviderName
| order by AlertCount desc

// 2. Audit Key Vault secret/key access failures or unusual callers
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where ResultType != "Success"
| project TimeGenerated, OperationName, CallerIPAddress, identity_claim_upn_s, ResultSignature
```

---

## 🎯 Exam Tie-Breaker Rules (SC-500 Strategy)

When two answers both seem technically plausible on **SC-500**, check the prompt's constraints:
* **"Least privilege"** → Choose Managed Identity over service principal secret, JIT/PIM over standing access, and narrow data-plane RBAC roles over `Contributor`/`Owner`.
* **"Lowest cost / no additional licensing"** → Prefer built-in features (standard NSGs, Entra Free/existing P1/P2 features, Auxiliary/Basic logs, agentless scanning) before adding premium SKUs.
* **"Minimize administrative effort"** → Prefer Azure Policy (`DeployIfNotExists`/`Modify`), AVNM network groups, ASGs, and Managed Identities over manual per-resource scripts.
* **"Zero public exposure"** → Pair **Private Endpoints + Private DNS Zones** and disable public network access on Key Vault, Storage, SQL, and AI endpoints.
