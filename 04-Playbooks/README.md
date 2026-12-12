---
title: Playbook Operating Guide
type: index
last_updated: 2026-12-12
license: Apache-2.0
---

# Playbook Operating Guide (Start Here)

> **Draft.** The playbook module is published for review; see the [Playbook Architecture](playbook_architecture.md) for what is fixed and what is indicative.

This is the **operational entry-point** to the ZeroSOC playbook system for practitioners — human analysts, deterministic automation, and runtime agents. It routes any alert through the framework. It is **pure navigation**: the *method* (how to triage, investigate, respond) lives in [03-Processes](../03-Processes/00-detection_and_response_lifecycle.md); the *standard* governing playbook structure lives in [playbook_architecture.md](playbook_architecture.md); the *knowledge* lives in the playbooks linked below.

## The operational path

```mermaid
graph TD
    A(["Alert"]) --> B["Identify telemetry domain"]
    B --> C["Open triage playbook in 01-Triage"]
    C --> D["Triage: Close (False Positive, Benign, Duplicate) or Promote - severity, confidence, impact when known, candidate Incident Category (method: Detection and Analysis section 1)"]
    D --> E["Triage to Investigation phase transition contract (OCSF fields: playbook_architecture section 5)"]
    E --> F{"Domain to IC pivot: specialized Investigation & Response playbook exists?"}
    F -->|Yes| G["Open investigation playbook in 02-Investigation"]
    F -->|No| H["Open 00-generic.md catch-all"]
    G --> I["Investigation: Malicious/Benign hypotheses (method: Detection and Analysis section 2)"]
    H --> I
    I --> J(["Confirmed Incident: Incident Response and the response playbook in 03-Response"])
```

## Step 1 — Triage: Domain to Triage playbook

Identify the alert's telemetry domain and open its triage playbook. The playbook provides the domain alert catalog, its common checks and, per alert type, the entities to enrich, the tagged checks and the False Positive conditions; the triage *method* it plugs into is [Detection & Analysis §1](../03-Processes/02-detection_and_analysis.md).

| Telemetry domain | Triage playbook |
|---|---|
| Endpoint (EDR, AV, process/file telemetry) | [01-Triage/endpoint.md](01-Triage/endpoint.md) |
| Identity (IdP, AD, IAM) | [01-Triage/identity.md](01-Triage/identity.md) |
| Network (firewall, IDS/IPS, NDR) | [01-Triage/network.md](01-Triage/network.md) |
| Cloud (CSP control plane, CSPM) | [01-Triage/cloud.md](01-Triage/cloud.md) |
| Email (secure email gateway) | [01-Triage/email.md](01-Triage/email.md) |
| Data (DLP, data-access) | [01-Triage/data.md](01-Triage/data.md) |
| Application (app/API, WAF) | [01-Triage/application.md](01-Triage/application.md) |
| OT/ICS | [01-Triage/ot-ics.md](01-Triage/ot-ics.md) |

Triage output is the **Triage → Investigation phase transition contract** defined in [Playbook Architecture §5](playbook_architecture.md#5-phase-transition-contracts) — promoted Cases only, no verdict yet — a subset of the [Case Schema](../02-Taxonomy/case_schema.md).

## Step 2 — Investigation: Incident Category to playbook

Using the candidate `incident_category` from triage (the **domain → IC pivot**), open the matching investigation playbook; for activity that fits no category, use the catch-all [00-generic.md](02-Investigation/00-generic.md). The investigation *method* (verify or retract, score, coverage, verdict) is [Detection & Analysis §2](../03-Processes/02-detection_and_analysis.md).

## Step 3 — Response: the confirmed category

A confirmed Incident takes the actions of [Incident Response](../03-Processes/03-response.md) and those of its category's response playbook. All playbooks are drafts.

| Incident Category | Investigation playbook | Response playbook |
|---|---|---|
| IC-01 Phishing / Social Engineering | [01-phishing.md](02-Investigation/01-phishing.md) | [01-phishing.md](03-Response/01-phishing.md) |
| IC-02 Business Email Compromise | [02-bec.md](02-Investigation/02-bec.md) | [02-bec.md](03-Response/02-bec.md) |
| IC-03 Ransomware & Digital Extortion | [03-ransomware.md](02-Investigation/03-ransomware.md) | [03-ransomware.md](03-Response/03-ransomware.md) |
| IC-04 Denial of Service | [04-dos.md](02-Investigation/04-dos.md) | [04-dos.md](03-Response/04-dos.md) |
| IC-05 Commodity Malware / Loader | [05-commodity_malware.md](02-Investigation/05-commodity_malware.md) | Incident Response only |
| IC-06 Identity & Credential Attack | [06-identity_credential_attack.md](02-Investigation/06-identity_credential_attack.md) | [06-identity_credential_attack.md](03-Response/06-identity_credential_attack.md) |
| IC-07 Web App Exploitation | [07-web_app_exploitation.md](02-Investigation/07-web_app_exploitation.md) | [07-web_app_exploitation.md](03-Response/07-web_app_exploitation.md) |
| IC-08 Infrastructure Compromise | [08-infrastructure_compromise.md](02-Investigation/08-infrastructure_compromise.md) | [08-infrastructure_compromise.md](03-Response/08-infrastructure_compromise.md) |
| IC-09 Insider Threat & Privilege Misuse | [09-insider_threat.md](02-Investigation/09-insider_threat.md) | [09-insider_threat.md](03-Response/09-insider_threat.md) |
| IC-10 Supply-Chain Compromise | [10-supply_chain.md](02-Investigation/10-supply_chain.md) | [10-supply_chain.md](03-Response/10-supply_chain.md) |
| IC-11 Data Breach / Exfiltration | [11-data_breach_exfiltration.md](02-Investigation/11-data_breach_exfiltration.md) | [11-data_breach_exfiltration.md](03-Response/11-data_breach_exfiltration.md) |
| IC-12 Resource Hijacking / Cryptojacking | [12-resource_hijacking.md](02-Investigation/12-resource_hijacking.md) | [12-resource_hijacking.md](03-Response/12-resource_hijacking.md) |
| IC-13 Destructive / Wiper Attack | [13-destructive_wiper.md](02-Investigation/13-destructive_wiper.md) | [13-destructive_wiper.md](03-Response/13-destructive_wiper.md) |
| IC-14 OT/ICS Attack | [14-ot_ics.md](02-Investigation/14-ot_ics.md) | [14-ot_ics.md](03-Response/14-ot_ics.md) |
| IC-15 AI/ML System Attack | [15-ai_ml_system.md](02-Investigation/15-ai_ml_system.md) | [15-ai_ml_system.md](03-Response/15-ai_ml_system.md) |
| Catch-all (IC = ANY) | [00-generic.md](02-Investigation/00-generic.md) | Incident Response only |

Incident Category definitions: [02-Taxonomy/incident_categories.md](../02-Taxonomy/incident_categories.md).

## References

*   Method (how): [Detection & Analysis](../03-Processes/02-detection_and_analysis.md), [Incident Response](../03-Processes/03-response.md).
*   Standard (structure): [Playbook Architecture](playbook_architecture.md).
*   Taxonomy: [Alert Types](../02-Taxonomy/alert_types.md), [Incident Categories](../02-Taxonomy/incident_categories.md).
