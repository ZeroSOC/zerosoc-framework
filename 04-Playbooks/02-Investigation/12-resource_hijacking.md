---
title: 12-Resource Hijacking / Cryptojacking Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-12
mitre_ttps:
  - T1496.001   # Resource Hijacking: Compute Hijacking
  - T1496.002   # Resource Hijacking: Bandwidth Hijacking
  - T1496.004   # Resource Hijacking: Cloud Service Hijacking
  - T1078.004   # Valid Accounts: Cloud Accounts
  - T1136.003   # Create Account: Cloud Account
  - T1190       # Exploit Public-Facing Application
default_severity: Medium
required_data_sources:
  - Cloud audit + billing/cost telemetry
  - Compute/GPU utilization metrics
  - Container / Kubernetes logs
  - Netflow (mining-pool destinations)
  - Model-API usage logs
status: draft
---

# 12-Resource Hijacking / Cryptojacking Investigation

The stolen compute is usually the symptom of a compromised credential or an exploited workload, which the investigation identifies.

## Hypotheses

* **Malicious:** an adversary holding stolen credentials, or controlling an exploited workload, provisions compute, containers, serverless functions or inference-API capacity for cryptomining, proxyjacking or LLM-jacking.
* **Benign:** a sanctioned machine-learning, analytics or batch workload, which an approved project, quota request or change ticket covers for these resources and this time.

## Validation queries

* *Query 1:* Does billing show spend in a region or instance family the account does not use? → `Malicious (Medium)` if it does; `Benign (Low)` if the spend stays within the account's forecast.
* *Query 2:* Do the prompts sent to the inference API belong to the organization's applications? → `Malicious (Medium)` if they relate to none of them; `Benign (Low)` if they are an application's own.

**Re-classification pivots:** the compromised credential is the objective → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); the principal also accessed data → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); an internet-facing application was exploited and no compute was provisioned yet → [IC-07 (Web App Exploitation)](07-web_app_exploitation.md).

## Completion Criteria & Critical Failures

**Complete when:** the credential or workload that provisioned the compute is identified with its privilege level, and every account and region the principal reached is enumerated.

**Critical failures:** a close of inference-API spend with Query 2 unanswered.

## Hunting Pivots

* Sweep every account and region for compute created by the same principal, from the same source or from the same image in the last 30 days.
* Sweep egress flows for mining-pool destinations, and hosts for sustained high utilization with no matching workload.
* Sweep the inference-API logs for keys first used in the last 30 days whose spend exceeds their baseline.

## References

* MITRE ATT&CK: T1496.001, T1496.002, T1496.004, T1078.004, T1136.003, T1190.
* [IC-12 Response](../03-Response/12-resource_hijacking.md); [Incident Categories](../../02-Taxonomy/incident_categories.md).
