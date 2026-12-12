---
title: 03-Ransomware & Digital Extortion Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-03
mitre_ttps:
  - T1486   # Data Encrypted for Impact
  - T1490   # Inhibit System Recovery
  - T1567   # Exfiltration Over Web Service
default_severity: High
required_data_sources:
  - EDR / endpoint process telemetry
  - File system / storage audit logs
  - Backup system logs
  - Network / CASB / firewall logs
status: draft
---

# 03-Ransomware & Digital Extortion Investigation

IC-03 covers encryption, data-theft extortion or both, with a demand, leak-only extortion included. By the time encryption shows, the actor has usually held a foothold, moved laterally and taken data.

## Hypotheses

* **Malicious:** a threat actor gained access, moved laterally, possibly took data, and is encrypting systems or threatening to leak the data to demand a ransom.
* **Benign:** a backup, archiving, migration or encryption job that the change calendar or the Knowledge Base records on these hosts at this time.

## Validation queries

* *Query 1:* Do the backup system's own logs show jobs disabled, recovery points or repositories deleted, retention shortened, or its credentials used by the actor? → `Malicious (High)` on any of these; `Benign (Low)` when every recovery point is intact and the logs cover the window.
* *Query 2:* Does a leak site or the demand claim data from the organization, and which data do the claim and any egress before the encryption cover? → `Malicious (High)` on a claim naming the organization; context when none is found: encryption-only extortion stays IC-03, and the data categories feed the breach notification.

**Re-classification pivots:** files destroyed with no functional decryption or ransom path, a wiper disguised as ransomware → [IC-13 (Destructive / Wiper Attack)](13-destructive_wiper.md); data taken with no demand → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); a loader or precursor found before any encryption ran → [IC-05 (Commodity Malware / Loader)](05-commodity_malware.md) until the objective shows. With a demand the Case stays IC-03, encrypted or not.

## Completion Criteria & Critical Failures

**Complete when:** the initial access vector, every encrypted host and share, and the exfiltration status with the data categories affected are recorded.

**Critical failures:** a close with Query 1 unanswered.

## Hunting Pivots

* Sweep every host for shadow-copy deletion, recovery-disable commands and backup-job changes in the last 7 days: recovery inhibition precedes the encryption by hours to days.

## References

* MITRE ATT&CK: T1486, T1490, T1567; NIST SP 800-61 Rev. 3.
* [Asset enrichment](../99-Shared/sub_enrichment_asset.md); [03-Ransomware Response](../03-Response/03-ransomware.md).
