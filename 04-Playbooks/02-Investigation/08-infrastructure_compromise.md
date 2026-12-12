---
title: 08-Infrastructure Compromise Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-08
mitre_ttps:
  - T1133        # External Remote Services
  - T1078        # Valid Accounts
  - T1190        # Exploit Public-Facing Application
  - T1601        # Modify System Image
  - T1556        # Modify Authentication Process
  - T1003.006    # OS Credential Dumping: DCSync
  - T1484        # Domain or Tenant Policy Modification
default_severity: High
required_data_sources:
  - Network-device AAA / admin logs
  - Configuration-management / backup diffs
  - VPN logs
  - Netflow to/from the device
  - Directory / identity-provider audit logs
  - Hypervisor management-plane audit logs
  - Backup-system logs
  - Server EDR
  - Vendor advisories / threat intelligence
status: draft
---

# 08-Infrastructure Compromise Investigation

Edge devices rarely carry endpoint telemetry, so device-native and network-side evidence stand in for it. Domain controllers, hypervisors, identity and backup servers hold the credentials, images and copies of everything else, and the investigation scopes what their compromise exposes.

## Hypotheses

* **Malicious:** an adversary has compromised an edge device or a core infrastructure system, through an exploited vulnerability or stolen administrative credentials, to keep access, to harvest the trust it holds (credentials, directory data, virtual-machine images, backups) or to enroll it as relay infrastructure.
* **Benign:** a change that an approved ticket or maintenance window covers on this system; a vendor maintenance operation; a scheduled infrastructure job; an administrator working from an unusual path under an approved access request.

## Validation queries

* *Query 1:* Against a configuration or system-state backup taken before the alert window, what changed: tunnels, access lists or routes, local or hypervisor administrators, privileged-group members, policies, scheduled tasks, authentication modules, trusts, host keys, backup jobs or retention ([Asset](../99-Shared/sub_enrichment_asset.md))? → `Malicious (Medium)` on any of these; `Benign (Medium)` when nothing differs.
* *Query 2:* Was the firmware, the system image or an authentication module installed outside the vendor's update process, and does the boot attestation of a hypervisor or server pass? → `Malicious (High)` when it was installed outside any update process or the attestation fails; `Benign (Medium)` when the vendor's update process installed it and the attestation passes. A memory-resident implant passes both.
* *Query 3:* Does the system originate sessions to external destinations, apart from relaying its clients' traffic ([Network](../99-Shared/sub_enrichment_network.md))? → `Malicious (High)` on a tunnel or command-and-control profile; `Benign (Low)` when it reaches only the vendor's update and telemetry endpoints.
* *Query 4:* On core infrastructure, is the trust it holds being harvested: a directory replication request or database extraction from a host that is not a domain controller, a virtual-machine snapshot, export or datastore read, a backup catalog read? → `Malicious (High)` when it came from outside the management tier; `Benign (Low)` when every such action came from the management tier.

**Re-classification pivots:** bulk data moved off the system → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); encryption or backup destruction staged from the hypervisor or the backup infrastructure → [IC-03 (Ransomware & Digital Extortion)](03-ransomware.md) or [IC-13 (Destructive / Wiper Attack)](13-destructive_wiper.md); the evidence points at accounts and credentials more than at the host → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); application-layer exploitation of an internet-facing application on the host → [IC-07 (Web App Exploitation)](07-web_app_exploitation.md).

## Completion Criteria & Critical Failures

**Complete when:** Query 2 is recorded, even when the Case resolved on other queries; for core infrastructure, the secrets, identities, images and backups the system held are enumerated.

**Critical failures:** a close with Query 1 or Query 2 unanswered.

## Hunting Pivots

* Sweep sibling edge devices for the same vulnerability exposure and configuration changes.
* Sweep every device and server that should only relay or serve for sessions it originated matching this Case.
* Sweep the identity, hypervisor and backup infrastructure for administrative sessions from outside the management tier in the last 30 days.

## References

* MITRE ATT&CK: T1133, T1078, T1190, T1601, T1556, T1003.006, T1484; NIST SP 800-61 Rev. 3.
* [IC-08 Response](../03-Response/08-infrastructure_compromise.md); [Incident Categories](../../02-Taxonomy/incident_categories.md); [Asset enrichment](../99-Shared/sub_enrichment_asset.md); [Network enrichment](../99-Shared/sub_enrichment_network.md).
