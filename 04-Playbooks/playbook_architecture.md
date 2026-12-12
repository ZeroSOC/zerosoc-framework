---
title: Playbook Architecture
type: concept
status: draft
last_updated: 2026-12-12
license: Apache-2.0
---

# Playbook Architecture

> **Draft.** The playbook module is published for review with the structure below and the first set of triage, investigation and response playbooks. The checks, hypotheses and queries in the playbooks are indicative and will grow with adopters' contributions; the structure is what this document fixes.

Traditional SOC playbooks are monolithic per-incident documents that repeat the generic method in every one of them and assume malicious intent the moment an alert fires. The framework separates the two: the **method** is written once in the processes, and the playbooks hold only the **knowledge** specific to an alert type or an Incident Category — what to look at, what each observation is evidence of, what to do once the Incident is confirmed.

This document is the **normative standard** every playbook in this directory MUST follow.

## 1. Conformance & Normative Keywords

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are to be interpreted as described in RFC 2119. A playbook is **conformant** when it satisfies every MUST for its playbook type (§4) and is executable alike by a human analyst, deterministic automation or an agent ([Executor Neutrality](../01-Foundation/framework_manifest.md#executor-neutrality-and-human-readability)).

## 2. Two-Layer Architecture

**Layer 1 — the method ("how"), authored once in [03-Processes](../03-Processes/00-detection_and_response_lifecycle.md).** Alert-type-independent. Playbooks reference it and never restate it:

*   **Phase 2 Detection & Analysis** — Triage (object: the Alerts) and Investigation (object: the hypotheses): [Detection & Analysis](../03-Processes/02-detection_and_analysis.md).
*   **Phase 3 Incident Response** — containment, eradication, recovery, and the containment autonomy matrix: [Incident Response](../03-Processes/03-response.md).
*   **Phase 4 Post-Incident Activity** — generic, at the process level: [Post-Incident Activity](../03-Processes/04-post_incident_activity.md); no per-category playbook.

**Layer 2 — the knowledge ("what"), in this directory**, split by the object each phase works on:

*   **Triage playbooks, by telemetry domain** ([`01-Triage/`](01-Triage/)): Endpoint, Identity, Network, Cloud, Email, Data, Application, OT/ICS. They index the [Alert Type taxonomy](../02-Taxonomy/alert_types.md) and say, per alert type, which entities to enrich, what to check and what each result is evidence of.
*   **Investigation playbooks, by Incident Category** ([`02-Investigation/`](02-Investigation/)): one per category, plus a catch-all. They hold the Malicious and Benign hypotheses and the validation queries specific to the category.
*   **Response playbooks, by Incident Category** ([`03-Response/`](03-Response/)): one per category that has containment, eradication or recovery actions of its own, with the investigation playbook's number and file name.
*   **Shared sub-playbooks** ([`99-Shared/`](99-Shared/)): per-entity enrichment content — identity, asset, network, artifact, email message — that both layers reference rather than duplicate. They are phase-neutral and named with a `sub_` prefix. Every shared sub-playbook MUST end with a **Produces** block naming its outputs, so that the Notes cite enrichment results by a stable name.

The **domain → Incident Category pivot** connects the two: triage proposes candidate categories, and the investigation playbook of the candidate takes over through the Triage → Investigation phase transition contract (§5).

## 3. Canonical Homes

Each concept has one home; everything else links to it.

| Concept | Canonical home |
|---|---|
| Triage method: enrichment, scope, the coverage rule that closes or promotes; Investigation method: verify or retract, score, coverage, verdict and confidence | [Detection & Analysis](../03-Processes/02-detection_and_analysis.md) §1 and §2 |
| Observation tags — `Malicious (Low\|Medium\|High)`, `Benign (Low\|Medium\|High)` | [Detection & Analysis §2.4](../03-Processes/02-detection_and_analysis.md#24-hypothesis-resolution-verdict-and-confidence) |
| Classification: severity, confidence, impact | [Detection & Analysis §1.4](../03-Processes/02-detection_and_analysis.md#14-case-classification-severity-confidence--impact); levels in [Definitions §7](../01-Foundation/definitions.md#7-classification-levels) |
| Response actions every category uses; the critical failures of any investigation and any response | [Incident Response §2–§4](../03-Processes/03-response.md#2-containment); [Detection & Analysis §2.2](../03-Processes/02-detection_and_analysis.md#22-playbook-execution) |
| Containment autonomy: which actions require approval, and the approval payload | [Incident Response §2.1](../03-Processes/03-response.md#21-risk-based-autonomy-matrix-for-containment) |
| Egress and metering | [Agentic Guardrails](../07-Governance/agentic_guardrails.md) |
| The Case and its fields | [Case Schema](../02-Taxonomy/case_schema.md) |
| Playbook structure, routing and the phase transition contracts | this document |
| Practitioner entry point | [Playbook Operating Guide](README.md) |

Playbooks therefore contain no approval conditions, no autonomy boundaries and no restatement of the resolution rule.

## 4. Playbook Templates (mandatory sections)

### 4.1 Triage playbook (`01-Triage/`, see [_TEMPLATE](01-Triage/_TEMPLATE.md))

Front matter MUST include `title`, `type: playbook`, `last_updated`, `license`, `domain`, `required_data_sources` and `status` (release status per [GOVERNANCE.md](../GOVERNANCE.md#3-document-maturity); a playbook copied from the template starts as `draft`). Body MUST contain, in order:

1. **Alert Catalog** (MUST) — the domain's alert types drawn from the [Alert Type taxonomy](../02-Taxonomy/alert_types.md), as a table `Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories`, indexing the Per-Alert Triage subsections. Tactics and techniques are the candidates an alert type *may* map to, from which the executor selects those matching the observation; they are not a conjunction and not exhaustive.
2. **Common checks** (SHOULD, where the domain has them) — the checks every alert type of the domain shares, numbered and tagged like the per-alert checks. The checks of Detection & Analysis §1.2 and §1.3 are asked on every alert type and are not restated.
3. **Per-Alert Triage** (MUST) — one `###` subsection per catalog row, with exactly these labeled elements. Every subsection is entered with what the detection asserted already read ([Detection & Analysis §1.1](../03-Processes/02-detection_and_analysis.md#11-reception-aggregation-and-assignment)) — its techniques, threat name, detection source, per-entity remediation state, description and recommended actions — so the elements below refine, test or contradict those assertions and never re-derive them:
   - **Enrich entities:** the entities in scope, each linked to its enrichment sub-playbook in [`99-Shared/`](99-Shared/).
   - **Checks:** the observations specific to this alert type, numbered. Each check states the question and **what its result is evidence of**, in the tags of Detection & Analysis §2.4: `Malicious (Low|Medium|High)` when ..., `Benign (Low|Medium|High)` when .... A result that bears on neither hypothesis is context. The levels follow the confidence table of Definitions §7: High when the observation alone establishes the side, Medium when it is a strong signal that needs a second, Low when it is consistent with the side but common in normal operation. A check whose answer the detection already supplies is recorded with the detection as its source rather than run again, and is re-asked only where the decision turns on it and the answer can be checked independently; a check on an entity the source has already remediated is still run — the block answers what was stopped, not how it arrived.
   - **False Positive conditions:** activity that is *not* what the detection looks for, yet triggers it — a heuristic misfire, a parser artifact, a stale rule. A detection that fires on the cloud provider's own provisioning or maintenance of the organization's tenant has misfired the same way. The source's records establish it; the actor's name alone does not. When such a condition explains the alert, the Case closes as **False Positive** (`verdict_id` 1) and emits a tuning ticket to Phase 1.
   - **Candidate Incident Category(ies):** the categories this alert type promotes to.

   Checks and conditions are indicative. The decision — close or promote — is taken on the tagged observations by the triage decision rule, which no playbook restates.

### 4.2 Investigation playbook (`02-Investigation/`, see [_TEMPLATE](02-Investigation/_TEMPLATE.md))

Front matter MUST include `incident_category`, `mitre_ttps` (indicative), `default_severity`, `required_data_sources` and `status`. The playbook holds only what the common checks of [Detection & Analysis §1.2 and §1.3](../03-Processes/02-detection_and_analysis.md#12-multi-vector-context-enrichment) and the triage checks of the alert types that pivot to its category do not ask. Body MUST contain, in order:

1. **Hypotheses** (MUST) — the **Malicious** and **Benign** hypotheses for the category. The Benign hypothesis names the records that would explain the category's alerts, which the common Explanation on record check looks for.
2. **Validation queries** (MUST) — each stated as a question the executor translates to its own query language, naming what its outcomes are evidence of in the tags of Detection & Analysis §2.4: `→ Malicious (High) if <result>; Benign (Low) if <result>`. A query MAY yield context for one of its outcomes.
3. **Re-classification pivots** (SHOULD) — the adjacent categories an investigation commonly re-classifies to.
4. **Completion Criteria & Critical Failures** (MUST) — the category's own conditions for completion, and the queries a close requires answered.
5. **Hunting Pivots** (SHOULD) — one to three hunt hypotheses linking the category to the fleet-wide sweeps it suggests, per [Threat Hunting](../03-Processes/02-detection_and_analysis.md#4-threat-hunting).
6. **References** (SHOULD).

### 4.3 Response playbook (`03-Response/`, see [_TEMPLATE](03-Response/_TEMPLATE.md))

Front matter MUST include `incident_category` and `status`. The playbook holds only the actions the common ones of [Incident Response §2–§4](../03-Processes/03-response.md#2-containment) do not cover. Body MUST contain, in order:

1. **Containment**, **Eradication**, **Recovery** (each where the category has actions of its own). A containment action states how it is reversed and carries no mark; where its impact is not plain from the action, the playbook says what decides it. An eradication or recovery action that destroys what the organization holds, or resets credentials beyond the confirmed scope, is marked **requires approval**.
2. **Completion Criteria & Critical Failures** (MUST) — the category's own.
3. **References** (SHOULD).

## 5. Phase Transition Contracts

A [phase transition contract](../01-Foundation/definitions.md#phase-transition-contract) states which [Case Schema](../02-Taxonomy/case_schema.md) fields MUST be populated when a Case moves forward. One Case object crosses every phase — a contract carries nothing and copies nothing, it is the condition the object meets at the boundary. No field is defined here.

*   **Triage → Investigation** (promoted Cases only; a closed Case meets no contract): `metadata.correlation_uid`, `status_id` (In Progress), `severity_id`, `confidence_id`, `impact_id` when already known, `start_time`, `observables` (the normalized entities), `finding_info_list` (the Alerts and every triage Observation, each with its side and confidence, and the techniques it carries), `candidate_incident_categories`, `entry_path`, `master_case_uid` when correlated to an open Case, `visibility_gaps`, `provenance`, `desc`, and `notes` carrying the **Triage Note**. `verdict_id` stays `0`: the promoted Case carries no verdict.
*   **Investigation → Response** (confirmed Incidents only): the fields above, refined, plus `verdict_id` (2), `incident_category` (confirmed), `attacks` (the Incident's techniques), `reclassification_pivots` when the category changed, `impact_id`, `significant`, `cross_border`, `is_suspected_breach`, the planned response actions ([Detection & Analysis §2.5](../03-Processes/02-detection_and_analysis.md#25-incident-confirmation)), and `notes` carrying the **Investigation Note**.

Verdict values: `1` False Positive, `2` True Positive, `5` Benign, `7` Insufficient Data, `10` Duplicate ([Definitions §3](../01-Foundation/definitions.md#3-case-dispositions-verdicts)).

## 6. Coverage Matrix

The playbooks cover the eight telemetry domains and the fifteen Incident Categories; new categories or domains are added here as the taxonomies grow. The Status column mirrors each playbook's frontmatter, which is authoritative.

| Layer | Unit | Playbook(s) | Status |
|---|---|---|---|
| Triage | Endpoint, Identity, Network, Cloud, Email, Data, Application, OT/ICS | `01-Triage/` | draft |
| Investigation and response | IC-01 Phishing / Social Engineering | `02-Investigation/01-phishing.md`, `03-Response/01-phishing.md` | draft |
| Investigation and response | IC-02 Business Email Compromise | `02-Investigation/02-bec.md`, `03-Response/02-bec.md` | draft |
| Investigation and response | IC-03 Ransomware & Digital Extortion | `02-Investigation/03-ransomware.md`, `03-Response/03-ransomware.md` | draft |
| Investigation and response | IC-04 Denial of Service | `02-Investigation/04-dos.md`, `03-Response/04-dos.md` | draft |
| Investigation and response | IC-05 Commodity Malware / Loader | `02-Investigation/05-commodity_malware.md` | draft |
| Investigation and response | IC-06 Identity & Credential Attack | `02-Investigation/06-identity_credential_attack.md`, `03-Response/06-identity_credential_attack.md` | draft |
| Investigation and response | IC-07 Web App Exploitation | `02-Investigation/07-web_app_exploitation.md`, `03-Response/07-web_app_exploitation.md` | draft |
| Investigation and response | IC-08 Infrastructure Compromise | `02-Investigation/08-infrastructure_compromise.md`, `03-Response/08-infrastructure_compromise.md` | draft |
| Investigation and response | IC-09 Insider Threat & Privilege Misuse | `02-Investigation/09-insider_threat.md`, `03-Response/09-insider_threat.md` | draft |
| Investigation and response | IC-10 Supply-Chain Compromise | `02-Investigation/10-supply_chain.md`, `03-Response/10-supply_chain.md` | draft |
| Investigation and response | IC-11 Data Breach / Exfiltration | `02-Investigation/11-data_breach_exfiltration.md`, `03-Response/11-data_breach_exfiltration.md` | draft |
| Investigation and response | IC-12 Resource Hijacking / Cryptojacking | `02-Investigation/12-resource_hijacking.md`, `03-Response/12-resource_hijacking.md` | draft |
| Investigation and response | IC-13 Destructive / Wiper Attack | `02-Investigation/13-destructive_wiper.md`, `03-Response/13-destructive_wiper.md` | draft |
| Investigation and response | IC-14 OT/ICS Attack | `02-Investigation/14-ot_ics.md`, `03-Response/14-ot_ics.md` | draft |
| Investigation and response | IC-15 AI/ML System Attack | `02-Investigation/15-ai_ml_system.md`, `03-Response/15-ai_ml_system.md` | draft |
| Investigation and response | Catch-all (any category) | `02-Investigation/00-generic.md` | draft |

## 7. Execution

The playbooks are Markdown read by whoever executes them: a human analyst opens them, automation and agents load them at runtime. The triage playbook classifies the alert and proposes the candidate categories; the `incident_category` front matter of the investigation and response playbooks is the deterministic selection key; `required_data_sources` lets the executor detect a **visibility gap** before running. When a required data source is unavailable, the executor MUST record the gap in the Note's Visibility Gaps element ([Detection & Analysis §1.6](../03-Processes/02-detection_and_analysis.md#16-triage-note), [§2.6](../03-Processes/02-detection_and_analysis.md#26-investigation-note-verdict-evidence-record)). Queries are stated as questions; the executor translates them to the query language of its tools, so no playbook carries product-specific query code. Containment actions run under the autonomy matrix, and every response action under the [Agentic Guardrails](../07-Governance/agentic_guardrails.md).

## 8. References

*   NIST SP 800-61 Rev. 3; MITRE ATT&CK and ATLAS; OCSF.
*   [Alert Type taxonomy](../02-Taxonomy/alert_types.md), [Incident Categories](../02-Taxonomy/incident_categories.md), [Case Schema](../02-Taxonomy/case_schema.md), [Detection & Analysis](../03-Processes/02-detection_and_analysis.md), [Incident Response](../03-Processes/03-response.md), [Agentic Guardrails](../07-Governance/agentic_guardrails.md).
