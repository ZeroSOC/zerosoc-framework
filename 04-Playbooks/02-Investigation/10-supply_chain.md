---
title: 10-Supply-Chain Compromise Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-10
mitre_ttps:
  - T1195.001    # Compromise Software Dependencies and Development Tools
  - T1195.002    # Compromise Software Supply Chain
  - T1195.003    # Compromise Hardware Supply Chain
  - T1554        # Compromise Host Software Binary
  - T1105        # Ingress Tool Transfer
  - T1078        # Valid Accounts
  - T1199        # Trusted Relationship
default_severity: High
required_data_sources:
  - Software inventory / SBOM
  - EDR
  - Update-infrastructure logs
  - Vendor advisories / threat intelligence
  - Cloud & remote-access audit for vendor/MSP accounts
status: draft
---

# 10-Supply-Chain Compromise Investigation

The malicious code or access arrives through a channel the organization trusts: a vendor, an update feed, a dependency, a provider's remote access. For a provider's access, the contract is the account's recorded role: the systems and actions it covers and the provider's declared source addresses.

## Hypotheses

* **Malicious:** a trusted vendor, software update, dependency or build step has been compromised and delivers malicious code, or a vendor's or provider's access into the environment is being abused.
* **Benign:** a vendor update that its release notes document and the sanctioned update channel delivered; a provider's work that a maintenance ticket covers on these systems in this window; a published advisory that does not apply to the deployed version or configuration.

## Validation queries

* *Query 1:* Is the affected component and version deployed (software inventory or SBOM), with the conditions the advisory names met; how many projects consumed it or ran the tampered step, and did an artifact reach production? → `Benign (Medium)` when it is absent or the conditions do not hold; context otherwise, the reach setting scope and severity.
* *Query 2:* Did the dependency's install hooks or a build step read environment variables or credential files, fetch and run remote content, spawn shells or write outside the build workspace ([Asset](../99-Shared/sub_enrichment_asset.md))? → `Malicious (High)` when they read secrets and sent them out; `Malicious (Medium)` when they fetched and ran remote content, spawned shells or wrote outside the workspace; `Benign (Low)` when they ran only the package's documented build steps.
* *Query 3:* Do the lockfile and the built artifact match what was declared ([Artifact](../99-Shared/sub_enrichment_artifact.md))? → `Malicious (High)` when the lockfile hash changed for an unchanged version, or the artifact or image digest differs from its provenance attestation or reproducible build; `Benign (Medium)` when digests and attestations match. A compromised pipeline signs and attests its own output.

**Re-classification pivots:** the delivered code establishes an objective: encryption or extortion → [IC-03 (Ransomware & Digital Extortion)](03-ransomware.md), data moved → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md), mining → [IC-12 (Resource Hijacking / Cryptojacking)](12-resource_hijacking.md); the provider's credentials are used outside its contracted access → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); the compromised component is the image of an edge device or core infrastructure → [IC-08 (Infrastructure Compromise)](08-infrastructure_compromise.md).

## Completion Criteria & Critical Failures

**Complete when:** for a component or build, Query 1 is recorded, on a Benign resolution too.

**Critical failures:** a close of a component or build Case with Query 1 unanswered; an Incident declared on a component before Query 1 shows it deployed.

## Hunting Pivots

* Sweep every host running the affected software family for anomalous egress.
* Sweep the other products of the same vendor or build pipeline for the same behaviour after their latest update: a compromised pipeline rarely taints one release.
* Sweep every vendor and provider account for sessions beyond its contracted scope in the last 90 days.

## References

* MITRE ATT&CK: T1195.001, T1195.002, T1195.003, T1554, T1105, T1078, T1199; NIST SP 800-61 Rev. 3.
* [IC-10 Response](../03-Response/10-supply_chain.md); [Incident Categories](../../02-Taxonomy/incident_categories.md); [Artifact enrichment](../99-Shared/sub_enrichment_artifact.md).
