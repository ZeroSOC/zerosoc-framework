---
title: 04-Denial of Service Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-04
mitre_ttps:
  - T1498        # Network Denial of Service
  - T1498.001    # Direct Network Flood
  - T1499        # Endpoint Denial of Service
default_severity: High
required_data_sources:
  - Netflow / DDoS appliance telemetry
  - CDN / WAF logs
  - Application & API gateway logs
  - Upstream ISP / scrubbing-provider telemetry
status: draft
---

# 04-Denial of Service Investigation

## Hypotheses

* **Malicious:** a deliberate volumetric, protocol or application-layer flood is degrading the availability of a targeted service.
* **Benign:** an organic surge that a business event, release or marketing campaign recorded for the service and the time explains; a client or partner integration retrying; an internal capacity or deployment problem.

## Validation queries

* *Query 1:* Does the degradation trace to an internal cause, such as a deployment, a saturated dependency or a resource limit, while the inbound request rate stays within its baseline? → `Benign (High)` when it does; context otherwise.
* *Query 2:* Is the flood concentrated on one business-critical or computationally expensive endpoint, such as login, checkout, search or a specific API? → `Malicious (Medium)` when it is; `Benign (Low)` when the load spreads across the service as organic traffic does.
* *Query 3:* Has a ransom demand referencing this outage been received, or has a group claimed the attack publicly? → `Malicious (High)` on a demand or claim that preceded or predicted the flood; `Malicious (Medium)` on one that followed a publicly visible outage, since opportunistic demands also follow outages of internal cause; context when there is none.

**Re-classification pivots:** systems, volumes or backups destroyed so that availability does not return when the traffic stops → [IC-13 (Destructive / Wiper Attack)](13-destructive_wiper.md); an outage caused by an exploit against the application → [IC-07 (Web App Exploitation)](07-web_app_exploitation.md); a flood used as cover for an intrusion elsewhere → the category of that intrusion.

## Completion Criteria & Critical Failures

**Complete when:** the degradation is traced to the flood or to an internal cause.

**Critical failures:** a close with Query 1 unanswered; a received extortion demand left out of the Investigation Note.

## Hunting Pivots

* Sweep the 7 days before T0 for short, low-volume floods from the same sources: the calibration runs that precede a full attack.
* Sweep the application inventory for other expensive unauthenticated endpoints of the kind the flood targeted.

## References

* MITRE ATT&CK: T1498, T1498.001, T1499; NIST SP 800-61 Rev. 3.
* [Incident Categories](../../02-Taxonomy/incident_categories.md); [IC-04 Response](../03-Response/04-dos.md).
