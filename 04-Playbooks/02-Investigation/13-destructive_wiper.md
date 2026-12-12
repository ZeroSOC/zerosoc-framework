---
title: 13-Destructive / Wiper Attack Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-13
mitre_ttps:
  - T1485   # Data Destruction
  - T1561   # Disk Wipe
  - T1490   # Inhibit System Recovery
  - T1486   # Data Encrypted for Impact
  - T1531   # Account Access Removal
default_severity: Critical
required_data_sources:
  - EDR
  - Backup-system logs
  - Storage / hypervisor audit logs
  - AD/GPO & deployment-infrastructure logs
  - Netflow
status: draft
---

# 13-Destructive / Wiper Attack Investigation

Wipers often pose as ransomware, and the communications and the recovery depend on telling them apart.

## Hypotheses

* **Malicious:** a wiper, a raw-disk overwrite or the mass deletion of systems, volumes or backups aims to leave systems and data unrecoverable, possibly disguised as ransomware and pushed through central deployment infrastructure.
* **Benign:** a patch or storage-firmware rollout, or a decommissioning, that an approved change or maintenance window covers on these hosts; an administrator's script error; a hardware or filesystem fault the host's own storage error logs record.

## Validation queries

* *Query 1:* Does a ransom note offer a working payment or contact path? → `Malicious (High)` if the path does not work; context if it works, and the Case moves to IC-03 when the encryption is also recoverable.
* *Query 2:* Were backups deleted or weakened before the destruction: snapshots or backup jobs deleted, retention shortened, replication severed, immutability locks changed? → `Malicious (High)` if so; `Benign (Low)` if the backups are untouched since before the first damage.
* *Query 3:* Were accounts disabled, passwords changed en masse or administrators locked out around the destruction? → `Malicious (High)` if so; context if the identity plane shows no change.

**Re-classification pivots:** a working ransom demand and recoverable encryption → [IC-03 (Ransomware & Digital Extortion)](03-ransomware.md); availability lost with systems and data intact, returning when the activity stops → [IC-04 (Denial of Service)](04-dos.md).

## Completion Criteria & Critical Failures

**Complete when:** the answer to Query 1, the state of the backups and the mechanism that spread the destructive binary (group policy, the software deployment platform, the hypervisor management plane) are recorded.

**Critical failures:** a close with Query 2 unanswered; a verdict with Query 1 unanswered.

## Hunting Pivots

* Hunt the fleet for staged, untriggered destructive payloads and the scheduled tasks or deployment jobs that would trigger them.
* Sweep the backup-infrastructure access logs for reconnaissance before the attack: enumeration of backup sets, retention policies and immutability settings.
* Sweep the deployment platform and group policy for objects created or changed in the last 30 days by principals that never did so before.

## References

* MITRE ATT&CK: T1485, T1561, T1490, T1486, T1531.
* [IC-13 Response](../03-Response/13-destructive_wiper.md); [Incident Categories](../../02-Taxonomy/incident_categories.md).
