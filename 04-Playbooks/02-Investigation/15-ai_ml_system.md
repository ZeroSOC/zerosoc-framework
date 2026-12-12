---
title: 15-AI/ML System Attack Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-15
mitre_ttps:
  - AML.T0051   # LLM Prompt Injection
  - AML.T0020   # Poison Training Data
  - AML.T0043   # Craft Adversarial Data
  - AML.T0024   # Exfiltration via ML Inference API
  - AML.T0040   # ML Model Inference API Access
  - AML.T0054   # LLM Jailbreak
  - AML.T0018   # Manipulate AI Model
default_severity: High
required_data_sources:
  - LLM / inference API logs (prompts + completions)
  - Model registry & ML-pipeline audit logs
  - Training-data lineage
  - GPU / compute telemetry
  - Host-application logs for AI features
status: draft
---

# 15-AI/ML System Attack Investigation

Three attack surfaces share this category: the model's inputs, its training data and artifacts, and its inference API. An attacked AI agent reaches whatever tools it can call.

## Hypotheses

* **Malicious:** an adversary injects prompts into a model or an AI agent to obtain unintended actions or disclosures, poisons its training data or artifacts, or extracts the model or its data through the inference API.
* **Benign:** a red-team exercise or an evaluation run that the schedule registers for this window and this client identity; a scheduled retraining run.

## Validation queries

* *Query 1:* Do the training data, the feature store and the model artifacts match what the pipeline recorded? → `Malicious (High)` if an artifact differs from the pipeline's recorded output or was written by a principal other than the pipeline; `Benign (Medium)` if every artifact matches and every run traces to a scheduled job.

**Re-classification pivots:** model or data theft at scale → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); the platform credentials are compromised → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); the poisoned model or dataset came from a third party → [IC-10 (Supply-Chain Compromise)](10-supply_chain.md); the serving host or its application is exploited instead of the model → [IC-07 (Web App Exploitation)](07-web_app_exploitation.md).

## Completion Criteria & Critical Failures

**Complete when:** the attacked surface is recorded, every tool call of an attacked agent is enumerated, and the data the outputs disclosed and the people it concerns are enumerated.

**Critical failures:** a close of a suspected poisoning with Query 1 unanswered.

## Hunting Pivots

* Sweep the prompt logs of every AI-enabled application for the observed injection: one that worked is reused against every model behind the gateway.
* Sweep the model registry for artifacts that differ from the pipeline's recorded output, and the lineage for records added outside a scheduled run.
* Sweep the inference-API logs for keys with systematic query shapes or first used in the last 30 days.

## References

* MITRE ATLAS: AML.T0051, AML.T0020, AML.T0043, AML.T0024, AML.T0040, AML.T0054, AML.T0018; NIST AI 100-2; OWASP Top 10 for LLM Applications.
* [IC-15 Response](../03-Response/15-ai_ml_system.md); [Incident Categories](../../02-Taxonomy/incident_categories.md).
