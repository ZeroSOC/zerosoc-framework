---
title: Data Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Data
required_data_sources:
  - Data Loss Prevention (DLP)
  - File / object access audit logs
  - Data classification labels
  - Identity provider sign-in logs
  - HR leaver records
status: draft
---

# Data Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Data** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| DLP violation (regulated data) | DLP | Exfiltration | T1567 (Exfiltration Over Web Service) | IC-11 (Data Breach / Exfiltration), IC-09 (Insider Threat & Privilege Misuse) |
| Mass sensitive-file access by one principal | DLP / file audit | Collection | T1039 (Data from Network Shared Drive), T1005 (Data from Local System) | IC-09 (Insider Threat & Privilege Misuse), IC-11 (Data Breach / Exfiltration) |
| Ransom-note file dropped | DLP / EDR | Impact | T1486 (Data Encrypted for Impact) | IC-03 (Ransomware & Digital Extortion) |
| Data staging / archiving for exfil | DLP / file audit | Collection | T1074 (Data Staged), T1560 (Archive Collected Data) | IC-11 (Data Breach / Exfiltration), IC-09 (Insider Threat & Privilege Misuse) |

## Common checks

These checks apply to DLP violations, mass sensitive-file access and data staging; the ransom-note type is left out.

1. **Session origin.** Did the activity come from the principal's usual device and network, through its usual sign-in or client? → `Malicious (Medium)` when it comes from hosting or anonymizing infrastructure, follows a risky sign-in, or uses a scripting or API client the principal has not used before; `Benign (Low)` when it is the usual device and network.
2. **Data fate.** Where did the data go, in the alerted activity and after it? → `Malicious (High)` when it reached an anonymous file-sharing service, or was deleted at its source after copying; `Malicious (Medium)` when it reached a personal account (a personal tenant of a sanctioned service, webmail, consumer storage), an unmanaged device, removable media, or a public web service the organization has not sanctioned; `Malicious (Low)` when it reached another organization's system; `Benign (Medium)` when it reached only internal systems or the organization's own tenant of a service; `Benign (Low)` when the audit covering the principal shows it stayed in place.
3. **Departure status.** Is the principal in a notice period or on a leaver list? → context: a recorded departure raises the severity.

## Per-Alert Triage

### DLP violation (regulated data)

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (the principal), [File](../99-Shared/sub_enrichment_artifact.md) (the object), [Network observable](../99-Shared/sub_enrichment_network.md) (the destination, if egress), [Device](../99-Shared/sub_enrichment_asset.md) (the originating host).
- **Checks:**
  1. **Data classification match.** Does the flagged content contain regulated data (personal, payment or health records), or is it a pattern hit on test data, a document template with sample numbers, or numbers that fail their checksum? → `Benign (High)` when the matched content is not regulated data: the detection misfired; context when it is.
- **False Positive conditions:** a pattern hit on test, sample or template data; numbers that match a regulated format but fail validation; a rule keyed on a classification label the file no longer carries; an encrypted or compressed file misread as regulated content.
- **Candidate Incident Category(ies):** IC-11 (Data Breach / Exfiltration); IC-09 (Insider Threat & Privilege Misuse) when the principal is an insider moving data outside role.

### Mass sensitive-file access by one principal

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [File](../99-Shared/sub_enrichment_artifact.md), [Device](../99-Shared/sub_enrichment_asset.md) (the accessing host).
- **Checks:** the common checks; Session origin weighs the client that made the reads.
- **False Positive conditions:** a threshold that fires on a service account (backup, indexing, classification scanning) that reads files by design; a rule counting file-listing or metadata reads as content access; a stale baseline that no longer reflects the principal's function after a role change; a sync client's first synchronization of a library newly shared with the principal.
- **Candidate Incident Category(ies):** IC-09 (Insider Threat & Privilege Misuse); IC-11 (Data Breach / Exfiltration) when staging or egress follows.

### Ransom-note file dropped

- **Enrich entities:** [File](../99-Shared/sub_enrichment_artifact.md) (the note artifact), [Device](../99-Shared/sub_enrichment_asset.md), [User](../99-Shared/sub_enrichment_identity.md), [Process](../99-Shared/sub_enrichment_artifact.md) (the writing process, when host telemetry exists).
- **Checks:**
  1. **Note content.** Does the file content carry ransom language: a payment demand, decryption instructions, a contact channel, threat-actor branding? → `Malicious (High)` when it does; `Benign (High)` when the content is unrelated to extortion.
  2. **Distribution pattern.** Does the same file appear across many directories or shares in a short window, written by one process? → `Malicious (High)` on that fan-out pattern; `Benign (Low)` for a single instance in one location.
- **False Positive conditions:** a filename-only match on a common name (`readme.txt`, `HOW_TO_*`, `RECOVER*`) with unrelated content; a security product's own test artifact; a saved threat-intelligence report or training material describing a ransom note.
- **Candidate Incident Category(ies):** IC-03 (Ransomware & Digital Extortion).

### Data staging / archiving for exfil

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [File](../99-Shared/sub_enrichment_artifact.md) (the archive or staged files), [Device](../99-Shared/sub_enrichment_asset.md), [Process](../99-Shared/sub_enrichment_artifact.md) (the archiving process), [Network observable](../99-Shared/sub_enrichment_network.md) (if followed by egress).
- **Checks:**
  1. **Staging location.** Where is the data being collected? → `Malicious (Medium)` when it is a hidden location or a recycle bin; `Malicious (Low)` when it is a temporary or world-writable location; `Benign (Low)` when it is a designated backup or archive path.
  2. **Archiver command.** Does the archiving command set a password, split the archive into volumes, or gather files from several unrelated directories or shares? → `Malicious (Medium)` when it does; `Benign (Low)` when it packages one project or directory.
- **False Positive conditions:** a detection firing on the write pattern of a backup, packaging or compression job; an application's own cache, export or log-rotation archive; a sync client compressing files; a developer build packaging its artifacts.
- **Candidate Incident Category(ies):** IC-11 (Data Breach / Exfiltration); IC-09 (Insider Threat & Privilege Misuse) when the principal is an insider collecting outside role.
