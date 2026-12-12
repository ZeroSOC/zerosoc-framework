---
title: 00-Generic Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: ANY
mitre_ttps: []   # catch-all: selected when no category playbook applies
default_severity: Medium
required_data_sources:
  - Depends on the triggering alert (endpoint, identity, network, cloud, email, data, application, or OT/ICS telemetry)
status: draft
---

# 00-Generic Investigation

The catch-all resolves a Case whose activity has not clustered into an [Incident Category](../../02-Taxonomy/incident_categories.md), and recognizes early the category the evidence trends toward, so that its playbook takes over with the evidence carried forward. A confirmed Incident it keeps gets the common response actions.

## Hypotheses

* **Malicious:** the actor is malicious; the activity trends toward a foothold (a person, an endpoint, an identity, an application, infrastructure, a supplier) or an objective (fraud, extortion, denial of service, exfiltration, resource theft, destruction).
* **Benign:** a business operation, a misconfiguration or an authorized test produced the telemetry: a change an approved ticket or maintenance window covers on the entity, a sanctioned scan or test on the test schedule, an automation the Knowledge Base records.

## Validation queries

The common checks are the catch-all's queries; the executor adds those of the category the Case calls for.

**Re-classification pivots:** the category the evidence clusters into: a payload executed → [IC-05 (Commodity Malware / Loader)](05-commodity_malware.md); an identity taken over → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); a server, network device or domain controller used as a foothold or pivot → [IC-08 (Infrastructure Compromise)](08-infrastructure_compromise.md); bulk data leaving the organization → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); any other category as its objective shows. Where the established category has no playbook, this one continues.

## Completion Criteria & Critical Failures

**Complete when:** a category the evidence establishes and the taxonomy lacks is recorded in the Investigation Note.

**Critical failures:** a close with an external indicator in scope whose threat intelligence was not asked.

## Hunting Pivots

* Sweep the retention window for the same technique on the same entity class (the alert type across all hosts or identities), to recover the earlier occurrences that never alerted.

## References

* NIST SP 800-61 Rev. 3; MITRE ATT&CK; OCSF.
* [Incident Categories](../../02-Taxonomy/incident_categories.md); [Incident Response](../../03-Processes/03-response.md); the [shared enrichment sub-playbooks](../99-Shared/).
