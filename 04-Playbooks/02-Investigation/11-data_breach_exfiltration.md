---
title: 11-Data Breach / Exfiltration Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-11
mitre_ttps:
  - T1048   # Exfiltration Over Alternative Protocol
  - T1567   # Exfiltration Over Web Service
  - T1041   # Exfiltration Over C2 Channel
  - T1530   # Data from Cloud Storage
  - T1074   # Data Staged
  - T1560   # Archive Collected Data
  - T1020   # Automated Exfiltration
default_severity: High
required_data_sources:
  - DLP
  - Netflow / proxy / CASB egress logs
  - Cloud-storage audit logs
  - File audit + classification labels
  - EDR
status: draft
---

# 11-Data Breach / Exfiltration Investigation

The category is defined by the removal of confidential data, whoever the actor: an external adversary, a compromised account or an insider. Whether the removed data is regulated starts the notification clock.

## Hypotheses

* **Malicious:** an adversary, or a compromised or insider account, has staged confidential data and moved it to infrastructure under their control.
* **Benign:** a backup, migration, partner exchange, content-delivery or analytics sync that an approved transfer ticket or a recorded workflow covers with its data set, destination and time window.

## Validation queries

* *Query 1:* Which objects left, and do the reads at the store match the bytes sent out ([Network](../99-Shared/sub_enrichment_network.md))? → `Malicious (Medium)` when the reads match the egress; `Benign (Medium)` when what left is public or unclassified. The classification of what left is context that sets the impact.
* *Query 2:* What does the staged archive contain ([Artifact](../99-Shared/sub_enrichment_artifact.md))? → `Malicious (Medium)` when it pulls sensitive files from many unrelated sources; `Benign (Low)` when it holds one project or directory.

**Re-classification pivots:** a clean, authorized insider whose privilege misuse is confirmed without a confirmed removal of confidential data → [IC-09 (Insider Threat & Privilege Misuse)](09-insider_threat.md); once removal is confirmed, the Case stays IC-11 whoever the actor is; an extortion contact or a leak-site threat → [IC-03 (Ransomware & Digital Extortion)](03-ransomware.md).

## Completion Criteria & Critical Failures

**Complete when:** the data that left is scoped and its classification, regulated or not, is recorded.

**Critical failures:** a close with Query 1 unanswered.

## Hunting Pivots

* Sweep the egress logs for the same destination, hosting network or protocol from every other host and identity in the last 30 days.
* Sweep the storage audit logs for bulk reads by principals that never read those stores before, followed by archives in staging paths and outbound transfers.

## References

* MITRE ATT&CK: T1048, T1567, T1041, T1530, T1074, T1560, T1020; NIST SP 800-61 Rev. 3.
* [IC-11 Response](../03-Response/11-data_breach_exfiltration.md); [Incident Categories](../../02-Taxonomy/incident_categories.md); [Network enrichment](../99-Shared/sub_enrichment_network.md).
