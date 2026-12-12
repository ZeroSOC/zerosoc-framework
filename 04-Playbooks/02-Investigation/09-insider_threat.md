---
title: 09-Insider Threat & Privilege Misuse Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-09
mitre_ttps:
  - T1078        # Valid Accounts
  - T1074        # Data Staged
  - T1560        # Archive Collected Data
  - T1567        # Exfiltration Over Web Service
  - T1052.001    # Exfiltration Over Physical Medium: Exfiltration over USB
default_severity: Medium
required_data_sources:
  - DLP / file-access audit logs
  - Identity Provider / directory audit logs
  - CASB
  - Endpoint telemetry
  - HR context (joiner-mover-leaver)
status: draft
---

# 09-Insider Threat & Privilege Misuse Investigation

The actor is authorized, so technical evidence rarely settles intent, and the investigation is legally sensitive from the first query. HR and Legal own every action visible to the subject, an interview included, under employee-privacy, works-council and data-protection constraints.

## Hypotheses

* **Malicious:** an authorized user is deliberately collecting or exfiltrating data, or abusing privileges beyond their job function.
* **Benign:** a bulk business task (migration, backup, e-discovery, audit) that a ticket or a manager's attestation names with the data set and the time window, carried out by the person in their own session; access the role grants that tripped a volume threshold.

## Validation queries

* *Query 1:* Did the user disguise the data being moved: archives renamed to a harmless extension, encrypted containers, files renamed before transfer? → `Malicious (Medium)` when they did; `Benign (Low)` when the data moved under its original names.

**Re-classification pivots:** sign-in evidence shows a stolen session acting under the account → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); confirmed large-scale data theft → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md).

## Completion Criteria & Critical Failures

**Complete when:** where the data went is established for every sensitive data set the user reached.

**Critical failures:** a Benign close that leaves unknown where the data went; a record naming the employee as a malicious insider before the Malicious hypothesis is proven, or produced outside HR and Legal direction.

## Hunting Pivots

* Sweep the department and its peer groups for the same egress channel (the personal-cloud service, removable-media writes, sends to personal addresses) following sensitive-data access.
* Sweep the sensitive repositories touched for reads by users outside their owning role in the last 30 days.

## References

* MITRE ATT&CK: T1078, T1074, T1560, T1567, T1052.001; NIST SP 800-61 Rev. 3.
* [IC-09 Response](../03-Response/09-insider_threat.md); [Incident Categories](../../02-Taxonomy/incident_categories.md); [Identity enrichment](../99-Shared/sub_enrichment_identity.md).
