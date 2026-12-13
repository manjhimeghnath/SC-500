# 🛡️ Exam SC-500 Lab Series: Cloud & AI Security Engineering (Admin to Evangelist)
> *A complete, hands-on GitHub lab repository taking practitioners from **Administrator** configuration through **Architect** design and **Evangelist / Consultant** storytelling across Microsoft SC-500 (**Microsoft Certified: Cloud and AI Security Engineer Associate**, which succeeded AZ-500 in 2026).*

---

## 👋 Welcome & Repository Overview

This repository is a practical, lab-as-code companion for mastering **Exam SC-500: Implementing End-to-End Security Controls for Cloud and AI Workloads**. Rather than treating cloud security and AI governance as separate silos, these labs connect **core Azure security engineering** (hub-spoke/Virtual WAN networking, Virtual Network Manager, Entra ID/PIM, Key Vault/CMK, storage/SQL/Purview data protection, Defender for Cloud, and Microsoft Sentinel) with **AI security and executive communication** (AI Gateway via APIM, AI guardrails, Entra Agent ID, Copilot Studio protections, Defender for AI, Purview DSPM, Security Copilot, CISO trade-offs, live attack-to-defense demos, and a 20-minute keynote kit).

Every lab in this series is designed to be **reproducible, cost-conscious, and portfolio-ready**, pairing step-by-step instructions and PowerShell automation with Mermaid diagrams, screenshot placeholders, cost-saving guardrails, and clear takeaways.

---

## 🧭 Progression Path: Administrator → Architect → Evangelist

Whether you are building hands-on technical muscle, designing enterprise landing zones, or speaking to CISOs and technical audiences, use this series as a three-stage progression:

| Stage | Focus & Mindset | Core Labs in This Series | What You Can Demonstrate |
| :--- | :--- | :--- | :--- |
| **1. Administrator** | **Configure, Harden & Validate:** Build real topologies, enforce RBAC/PIM/NSG/CMK/Sentinel controls, and run repeatable PowerShell & KQL checks. | **Lab A1**, **Lab A2**, **Lab A3**, **Lab A4**, **Lab A5** (core builds & telemetry) | Working configurations, verified routing/access/encryption/telemetry, and clean cost/teardown discipline |
| **2. Architect** | **Design for Scale, Boundaries & Trade-Offs:** Govern cross-tenant/multi-domain identity, key/backup constraints, multi-agent trust boundaries, and TCO vs. SLAs. | **Lab A1**, **Lab A2**, **Lab A3**, **Lab A4**, **Lab A5** (design & governance) | End-to-end reference architectures, blast-radius/recovery plans, and SLA-aligned licensing/ingestion models |
| **3. Evangelist & Consultant** | **Teach, Advise & Present Under Pressure:** Translate complex cloud + AI risk into CISO decision playbooks, deterministic live demos, 20-minute talks, and reusable repos. | **Lab E1**, **Lab E2**, **Lab E3**, **Lab E4** | CISO *"Why This, Not That"* playbooks, resettable demos, 5-min architecture + live KQL/guardrail talks, and reproducible lab kits |

---

## 🗂️ Complete Lab Catalog (Labs A1–A5 & E1–E4)

### 🏗️ Architecture & Engineering Labs (`A1`–`A5`)

* **[Lab A1 — Hub-Spoke, Virtual WAN & Virtual Network Manager Topology](./lab-a1-hub-spoke-avnm/README.md):** Architect a segmented hub-and-spoke or Virtual WAN network with Azure Virtual Network Manager security admin rules, NSG/ASG boundaries, Azure Firewall inspection, and Private Link / Microsoft Entra Private Access.
* **[Lab A2 — Zero Trust Identity, PIM & Governance Blueprint](./lab-a2-zero-trust-identity-pim/README.md):** Design a cross-tenant/multi-domain identity and governance model combining Microsoft Entra ID, Privileged Identity Management (PIM), Conditional Access, Enterprise App governance, and break-glass / subscription ownership recovery procedures.
* **[Lab A3 — End-to-End Data & Cryptographic Key Architecture](./lab-a3-data-cmk-purview/README.md):** Architect customer-managed encryption keys (CMK), cross-region/cross-subscription Key Vault backup/restore constraints, storage SAS vs. Managed Identity governance, and Azure SQL / Microsoft Purview data protection.
* **[Lab A4 — Secure AI & Agentic Workload Reference Architecture](./lab-a4-secure-ai-agentic-lz/README.md):** Design an enterprise AI landing zone combining AI Gateway (APIM), AI guardrails, Microsoft Entra Agent ID, Copilot Studio protections, Defender for AI, and Microsoft Purview DSPM for multi-agent workflows.
* **[Lab A5 — Unified SecOps, Posture & TCO Architecture](./lab-a5-unified-secops-tco/README.md):** Design a combined Defender CSPM + Defender workload plans + Microsoft Sentinel + Security Copilot architecture across Azure, hybrid, and multicloud (AWS/GCP), mapping tier/plan selection to cost and operational SLAs.

### 🎤 Speaker, Advisory & Lab-as-Code Labs (`E1`–`E4`)

* **[Lab E1 — Live Attack-to-Defense Demo Environment](./lab-e1-attack-to-defense-demo/README.md):** Build a deterministic, resettable sandbox that simulates an identity, workload, or AI agent risk, triggers Defender, Sentinel, and XDR telemetry, and demonstrates automated containment—packaged with a talk track and fallback screenshots/recordings.
* **[Lab E2 — Executive & CISO Decision Playbook ("Why This, Not That")](./lab-e2-ciso-decision-playbook/README.md):** Create a visual comparison matrix and consulting decision framework explaining licensing tiers (CSPM vs. workload plans, Sentinel ingestion/automation, Security Copilot capacity), compliance trade-offs, and common enterprise or exam pitfalls without jargon overload.
* **[Lab E3 — 20-Minute Keynote / Technical Talk Kit](./lab-e3-20min-keynote-kit/README.md):** Script and rehearse a live technical presentation on Securing Cloud & AI Agents End-to-End, pairing a 5-minute architectural diagram walkthrough with a live portal, KQL, and guardrail demo plus audience Q&A responses.
* **[Lab E4 — Reusable Lab-as-Code & Reference Repository](./lab-e4-reusable-lab-repo/README.md):** Package deployment scripts/templates, KQL hunting queries, architecture diagrams, and step-by-step lab verification checklists into a documented repository so peers or workshop attendees can reproduce the labs cleanly.

---

## 🗺️ Repository & Learning Flow (Mermaid)

```mermaid
flowchart LR
    subgraph ADMIN_STAGE [Administrator Stage]
        L_A1["Lab A1: Hub-Spoke, AVNM and Private Link"]
        L_A2["Lab A2: Entra ID, PIM and CA"]
        L_A3["Lab A3: CMK, Key Vault and Data"]
    end

    subgraph ARCH_STAGE [Architect Stage]
        L_A4["Lab A4: AI Gateway, Agent ID and DSPM"]
        L_A5["Lab A5: Defender, Sentinel and TCO"]
    end

    subgraph EVANGELIST_STAGE [Evangelist and Consultant Stage]
        L_E2["Lab E2: CISO Playbook"]
        L_E1["Lab E1: Live Demo Sandbox"]
        L_E3["Lab E3: 20-Min Talk Kit"]
        L_E4["Lab E4: Lab-as-Code Repo"]
    end

    L_A1 --> L_A2 --> L_A3 --> L_A4 --> L_A5
    L_A5 --> L_E2
    L_A4 --> L_E1
    L_E1 --> L_E3
    L_E2 --> L_E3
    L_E3 --> L_E4
```

---

## 🛠️ Prerequisites & Cost Discipline Across All Labs

* **Azure & Entra Scope:** An isolated lab subscription with appropriate RBAC permissions and Entra ID/governance access for identity, AI, and security labs.
* **Tooling:** PowerShell with `Az` (and `Microsoft.Graph` where identity automation is used), Git, and a Markdown/Mermaid-capable viewer (such as GitHub).
* **Cost Guardrails:** Every lab includes cost-saving guidance—keep retention short (`30` days) for tests, avoid leaving expensive always-on resources running idle, set budget alerts, and delete lab resource groups once screenshots and validation outputs are captured.

---

## 🔗 Official SC-500 & Reference Resources

* **Microsoft Certified: Cloud and AI Security Engineer Associate (SC-500):** [Microsoft Learn — SC-500 Certification Overview](https://learn.microsoft.com/en-us/credentials/certifications/cloud-and-ai-security-engineer-associate/)
* **Microsoft Defender for Cloud:** [Microsoft Learn — Defender for Cloud Documentation](https://learn.microsoft.com/azure/defender-for-cloud/defender-for-cloud-introduction)
* **Microsoft Sentinel & KQL:** [Microsoft Learn — Microsoft Sentinel Documentation](https://learn.microsoft.com/azure/sentinel/overview)
* **Microsoft Entra ID & Agent Governance:** [Microsoft Learn — Microsoft Entra Documentation](https://learn.microsoft.com/entra/)
* **Microsoft Purview:** [Microsoft Learn — Microsoft Purview Documentation](
