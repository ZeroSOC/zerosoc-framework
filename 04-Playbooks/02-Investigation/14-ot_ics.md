---
title: 14-OT/ICS Attack Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-14
mitre_ttps:
  - T0855   # Unauthorized Command Message
  - T0831   # Manipulation of Control
  - T0866   # Exploitation of Remote Services
  - T0822   # External Remote Services
  - T0801   # Monitor Process State
  - T0843   # Program Download
  - T0858   # Change Operating Mode
  - T0839   # Module Firmware
default_severity: Critical
required_data_sources:
  - OT IDS
  - Process historian
  - Engineering-workstation / HMI endpoint telemetry
  - Control-network flows
  - Change / maintenance schedule
status: draft
---

# 14-OT/ICS Attack Investigation

A deviation toward a safety limit is passed to plant operations on the plant's life-safety channel the moment it is observed, before any verdict, and the time is recorded in the Case timeline.

## Hypotheses

* **Malicious:** an adversary manipulates controllers or the physical process through a compromised engineering workstation or HMI, or by direct industrial-protocol access (write, mode-change or command messages), threatening process integrity and safety.
* **Benign:** engineering, commissioning or maintenance work that a work order or maintenance window names for this controller, this change and this engineer.

## Validation queries

* *Query 1:* Does the process as independent measurements show it (field instruments, the historian, a local panel) agree with what the HMI displays? → `Malicious (High)` if they disagree; `Benign (Low)` if they agree.

**Re-classification pivots:** the compromise stops at the IT-side bridge and never reached the control network → [IC-08 (Infrastructure Compromise)](08-infrastructure_compromise.md); OT hosts are encrypted or wiped with no manipulation of the process → [IC-03 (Ransomware & Digital Extortion)](03-ransomware.md) or [IC-13 (Destructive / Wiper Attack)](13-destructive_wiper.md); an authorized engineer abused their access → [IC-09 (Insider Threat & Privilege Misuse)](09-insider_threat.md).

## Completion Criteria & Critical Failures

**Complete when:** every controller the source reached is enumerated and its logic compared with the known-good project file, and every deviation toward a safety limit carries the time plant operations were notified.

**Critical failures:** a close with Query 1 unanswered; a deviation toward a safety limit not notified the moment it was observed.

## Hunting Pivots

* Sweep the OT monitoring for write, mode-change and firmware-upload operations from non-engineering sources in the last 30 days, across every controller.
* Sweep the IT side for remote-access tools and engineering software on hosts with a route into the control network.
* Compare every controller's running program with its project file: a modified controller nobody alerted on is the one to find.

## References

* MITRE ATT&CK for ICS: T0855, T0831, T0866, T0822, T0801, T0843, T0858, T0839; NIST SP 800-82; ISA/IEC 62443.
* [IC-14 Response](../03-Response/14-ot_ics.md); [Incident Categories](../../02-Taxonomy/incident_categories.md).
