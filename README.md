# CrowdStrike Falcon XIoT — OT Identity Risk Module

**Independent Portfolio PRD | Author: Kushal Zambare | June 2026**

> ⚠️ **Disclaimer:** This is an independent, unsolicited portfolio PRD written by Kushal Zambare based solely on public CrowdStrike materials (Fal.Con 2025, Falcon for XIoT product pages, public press releases). It is **not affiliated with, endorsed by, or produced for CrowdStrike, Inc.** All sizing numbers and financial projections are illustrative assumptions from public industry research — not internal CrowdStrike data.

---

## What This PRD Covers

This 28-page product requirements document proposes an **OT Identity Risk module** for CrowdStrike Falcon for XIoT — extending Falcon's existing asset visibility into OT credential risk quantification, ownership attribution, and IT→OT lateral movement path detection.

### The Gap This PRD Addresses

Falcon for XIoT already delivers zero-touch OT asset discovery and segmentation visibility. But it has a critical blind spot: **OT credentials.**

In industrial environments — manufacturing plants, energy grids, water utilities — credentials are:
- Shared across operators and multiple PLCs
- Hardcoded into SCADA systems and historian servers
- Never rotated (88% of enterprises have no formal OT credential rotation policy)
- Completely invisible to IT identity tools

Falcon Next-Gen Identity Security covers IT identities. Falcon for XIoT covers OT assets. **The gap between them — OT credential risk — is unowned, unscored, and unpatched.**

> *A Siemens S7 PLC running on a shared operator account with a 6-character password last changed in 2019 is the most dangerous identity in the enterprise. Nobody owns it.*

---

## Architecture Constraint — PASSIVE ONLY

> 🔴 **Critical:** The Falcon sensor collects OT credential telemetry **PASSIVELY ONLY** from engineering workstations (historian, HMI, SCADA servers). **Zero active packets are generated toward OT device IPs (PLCs, DCS, RTUs).** One malformed packet to a PLC can halt a production line. This is a non-negotiable safety constraint enforced at the platform level.

---

## PRD Scope — 4 Solution Pillars

| Pillar | Description |
|--------|-------------|
| **1. Passive OT Credential Inventory** | Falcon sensor on EW/historian passively observes auth sessions; no active probing; ≥90% coverage target |
| **2. OT Credential Risk Scoring** | Exposure × Exploitability × OT Blast Radius; shared credential detection (≥2 devices = Shared, ≥10 = Critical Shared) |
| **3. IT/OT Ownership Attribution** | 4-signal model; resolves IT/OT ownership deadlock via shared_it_ot co-assignment |
| **4. IT→OT Lateral Movement Path Graph** | Bridge credential detection; chokepoint identification; ITSM ticket with blast-radius note + staged rotation |

---

## Document Contents

```
PRD-for-Crowdstrike/
├── CrowdStrike-Falcon-XIoT-PRD-Final v3.pdf    ← Main PRD (28 pages)
```

### What's inside the PRD

- **Problem Definition** — OT credential blind spot in Falcon for XIoT
- **Goals & Business–Product Outcome Mapping**
- **Success Metrics** — North star: ↓ # IT-to-OT lateral movement paths via shared credentials
- **User Segmentation** — 5 personas (IT/OT SOC Analyst, OT Security Engineer, IT Admin, Plant Manager, CISO)
- **Size & Impact Analysis** — $5.4M incremental ARR Year 1 (illustrative); $40M avoided OT incident cost
- **Problem Validation** — Claroty 2024 (63% OT devices use shared creds), SANS ICS Survey 2024, Dragos OT Report 2024
- **Competitor Research** — Claroty, Dragos, Nozomi, CyberArk — none produce unified IT+OT credential risk score
- **User Persona & Journey Map** — IT/OT SOC Analyst "Rajan"
- **Descoped Items** — Active probing, automated rotation (v0-v2), PAM replacement
- **Solution Prioritization** — RICE scoring
- **User Stories** — 6 features with full Given/When/Then acceptance criteria
- **Risk & Mitigation** — 8 pairs including passive-only safety constraint and blast-radius confidence
- **Schema Changes** — 26 new `ot_` prefixed fields across 5 categories
- **Data Instrumentation** — 10 events with full variable lists
- **System Design** — Architecture overview + 6 edge-case tests including passive-only verification
- **Launch Readiness** — 8-milestone checklist
- **Future Iterations** — 8 user stories for v1–v3 including vendor-specific rotation playbooks

---

## Key Concepts

**OT Credential Risk Formula:**
```
OT Risk Score = Exposure_Score × Exploitability_Score × OT_Blast_Radius_Multiplier
```

**OT Blast Radius:**
```
Purdue_Level_Weight × Shared_Device_Count × Process_Criticality_Weight
```
Safety-Instrumented Systems (SIS) receive **maximum multiplier (10.0)** regardless of other inputs. SIS credentials are **never candidates for automated rotation** in any version.

**Shared Credential Thresholds:**
- ≥2 devices → `Shared`
- ≥5 devices → `Widely Shared`
- ≥10 devices → `Critical Shared` → Auto-escalated to SOC queue + CISO notification

**North Star Metric:** ↓ # IT-to-OT lateral movement paths via shared credentials (QoQ)

---

## Competitive Positioning

| Capability | Claroty | Dragos | Nozomi | CyberArk | Falcon XIoT + OT Identity Risk |
|------------|---------|--------|--------|----------|-------------------------------|
| OT Asset Discovery | ✓ | ✓ | ✓ | — | ✓ |
| OT Credential Visibility | Partial | — | Partial | PAM only | **✓ (proposed)** |
| Shared Credential Risk Scoring | — | — | — | — | **✓ (proposed)** |
| IT+OT Unified Risk Score | — | — | — | — | **✓ (proposed)** |
| IT→OT Lateral Movement Paths | — | Partial | — | — | **✓ (proposed)** |
| Closed ITSM Remediation Loop | — | — | — | — | **✓ via Falcon** |

---

## Schema Highlights

26 new fields introduced, all prefixed `ot_` for namespace separation from existing Falcon `identity_` fields:

**Safety-critical:** `ot_process_criticality_tag ENUM` — values include `safety_instrumented_system`

**Core detection:** `ot_credential_hash VARCHAR(64)` — SHA-256 only, **plaintext NEVER stored**

**Shared credential:** `ot_shared_credential_flag ENUM DEFAULT 'none'` — values: `none | shared | widely_shared | critical_shared`

**IT/OT bridge:** `ot_it_bridge_flag BOOLEAN DEFAULT FALSE` — TRUE when credential observed in both IT domain AND OT network

**Compliance:** `ot_compliance_framework_tags VARCHAR(200)` — values: `NERC_CIP | IEC_62443 | NIS2 | NIST_CSF`

**Approval gate:** `ot_ops_manager_approval_id VARCHAR(255)` — required for Purdue Level ≥2 before any rotation

---

## Why This PRD — Author's IIoT Context

This PRD was written by an engineer who has **deployed the exact devices it proposes to protect.**

- Commissioned Siemens S7-1200/1500, Allen-Bradley CompactLogix, and Delta PLCs across 12+ manufacturing sites
- Deployed Modbus RTU/TCP, OPC-UA, MQTT, and RS-485 networks in production cells
- Witnessed firsthand: shared operator accounts, hardcoded PLC passwords, the IT/OT ownership deadlock, and why teams won't rotate OT credentials without blast-radius clarity

That operational context is embedded in every product decision in this PRD.

---

## About the Author

**Kushal Zambare** — IIoT Solutions Engineer at Covacsis Technologies (Infinite Uptime), Mumbai.

- 3+ years deploying edge gateways across 12+ manufacturing sites
- Protocols: Modbus RTU/TCP, OPC-UA, MQTT, RS-485, DNP3
- PLCs: Siemens S7-1200/1500, Allen-Bradley CompactLogix, Delta
- Certifications: SAFe POPM 6.0, SAFe SSM 6.0
- Targeting: Product Manager — Identity & Cybersecurity / OT Security

**LinkedIn:** [linkedin.com/in/kushalzambare-pm](https://linkedin.com/in/kushalzambare-pm)

---

*This PRD is written for portfolio purposes only. Based exclusively on public CrowdStrike materials. Not affiliated with CrowdStrike, Inc.*
