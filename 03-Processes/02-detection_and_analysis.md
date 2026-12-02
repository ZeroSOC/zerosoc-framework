---
title: Phase 2 - Detection & Analysis
type: process
status: development
last_updated: 2026-12-02
license: Apache-2.0
---

# Phase 2: Detection & Analysis

Once telemetry is flowing and detection logic is active (Phase 1), the Security Operations Center (SOC) must identify and analyze security-relevant events. This phase governs the process of moving from raw alerts to validated, scoped, and prioritized incidents.

The objective of this phase is to rapidly determine whether the activity is a genuine threat (True Positive), a detection error (False Positive) or authorized activity (Benign Positive), assess the scope of any malicious activity, and pass confirmed Incidents to Response for containment. Root cause analysis is explicitly excluded from the critical path of this phase to avoid delaying containment.

## Process Flowchart

```mermaid
graph TD
    Start([Alert ingested]) --> Agg[Aggregate related Alerts into a Case]
    OOB[Out-of-band report: user, IT, partner, authority, disclosure] --> Agg
    Agg --> Ack[Acknowledge the Case: assignee set]
    Ack --> Cart[Open the domain Triage playbook]
    Cart --> Enrich[Enrich: threat intelligence, asset, identity, SOC Knowledge Base]
    Enrich --> Scope[Scope and correlate: prior Cases, history, lateral scope, campaign]
    Scope --> Prioritize[Assess Severity and Confidence, and Impact where already known]
    Prioritize --> TriageDecision{Triage decision}
    TriageDecision -->|"Close: False Positive / Benign / Duplicate"| CloseT[Close the Case; tuning signal on a False Positive]
    TriageDecision -->|Promote| Hyp[Formulate the Malicious and the Benign hypotheses]
    Hunt[Threat hunt observation] --> Hyp
    Hyp --> Playbooks[Open the Investigation & Response playbook of the candidate category; run discriminating queries]
    Playbooks --> Resolve{Resolve: score both sides}
    Resolve -->|"Benign proven, or duplicate of an open Case"| CloseI[Close the Case: False Positive / Benign / Duplicate]
    Resolve -->|"Neither proven: remaining queries, then On Hold with its questions asked"| Playbooks
    Resolve -->|"Malicious proven"| Reach{Reached the environment?}
    Reach -->|"No: near miss"| CloseN[Close the Case: near miss, severity Informational]
    Reach -->|Yes| Assess[Re-assess severity, confidence and category; estimate impact]
    Assess --> Reclass{Category changed?}
    Reclass -->|"Yes: re-classify"| Playbooks
    Reclass -->|No| PlanR[Plan the initial response actions]
    PlanR --> Decl[Confirm the Incident: verdict True Positive, category, techniques, T0]
    Decl --> Notify[Stakeholder and regulatory notification]
    Decl --> Evid[Evidence preservation and chain of custody]
    Decl --> Pass[Pass scope to Phase 3 Incident Response]
```

---

## Phase 2 sub-phases

Phase 2 (Detection & Analysis) is executed in two sub-phases: **Phase 2.a — Triage** (alert-centric, low-effort, fast) and **Phase 2.b — Investigation** (hypothesis-centric, deep). The object of Triage is **Alerts**; the object of Investigation is the **hypothesis**. The split mirrors the two modes of human reasoning: Triage is **System 1** thinking — fast, pattern-based, low-cost, good at recognizing the familiar and discarding the obvious — and Investigation is **System 2** thinking — slow, deliberate, hypothesis-driven, reserved for what System 1 could not settle. Keeping them distinct keeps the fast path fast and gives the slow path only the Cases that deserve it.

## 1. Phase 2.a — Triage (Verification, Enrichment & Prioritization)

The triage process begins as soon as an Alert is triggered and a Case is opened. The goal is to quickly enrich the context and assign a severity score.

**Domain playbook selection.** Identify the alert's **telemetry domain** (Endpoint, Identity, Network, Cloud, Email, Data, Application, OT/ICS) and open the corresponding **triage playbook** under [`04-Playbooks/01-Triage/`](../04-Playbooks/01-Triage/). That playbook supplies the domain alert catalog, entity normalization & enrichment, and known false-positive conditions used in the steps below, and defines the Triage → Investigation phase transition contract it must populate (see [Playbook Architecture §5](../04-Playbooks/playbook_architecture.md)). The two-layer playbook model and the domain → Incident Category pivot are defined in [Playbook Architecture](../04-Playbooks/playbook_architecture.md).

### Inputs & Outputs

| | |
|---|---|
| **Consumes** | One or more **Security Alerts** (`Detection Finding [2004]`, `severity_id ≥ Low`) aggregated into a **Case** (`Incident Finding [2005]`), each with what it asserts about the threat — technique identifiers, threat name and family, detection source, per-entity remediation state, description and recommended actions (§1.1); enrichment sources (threat intelligence, CMDB, identity directory, SOC knowledge base); the active-Cases store. **Signals** (Informational Detection Findings) do not trigger triage; they are consulted during it. |
| **Produces (exactly one)** | (a) a **Closed Case** — `verdict_id` False Positive (`1`), Benign (`5`) or Duplicate (`10`, §1.5), at `severity_id = 1`; a False Positive additionally emits a tuning signal to [Phase 1](01-preparation_and_engineering.md); or (b) a **Case promoted to Investigation**, carrying the Triage → Investigation phase transition contract (field schema in [Playbook Architecture §5](../04-Playbooks/playbook_architecture.md)) and the Triage Note (§1.6). Triage does **not** confirm an Incident. |

### 1.1 Reception, Aggregation, and Assignment
1.  **Alert Registration & Aggregation:** An incoming Alert is registered in the queue. To reduce alert fatigue and provide broader visibility of the potential incident, SIEM, SOAR, or XDR tools may aggregate multiple related alerts (e.g., sharing common attributes like host, user, or threat actor) into a consolidated **Security Case**.
2.  **Deduplication & Throttling Rules:**
    *   *Active Case Correlation:* The triage system queries the active Cases database. If an open, unresolved Case exists for the same host, identity, IP address or operation, incoming alerts are automatically appended to that existing Case instead of spawning a new one.
    *   *Rate Throttling:* If the same alert type repeatedly triggers from a single source within a sliding window (e.g., 1 hour), the system consolidates them into a single summary signal and suppresses duplicate alerts.
    *   *Shared service identities:* a service identity that acts for every run of a service (the operating system's built-in principals, the cloud provider's own service identities, a service account the SOC Knowledge Base records as shared) is on its own no host, identity or source for either rule: two alerts that share only such an identity are neither appended to one Case nor consolidated, whatever produced them. The identity stays an entity of the Case, enriched and available to investigation. This matters most for throttling, which suppresses: keyed on a shared identity, an alert raised by misuse of it would be absorbed into the Case of a benign run. Misuse spread across several operations is therefore not grouped by correlation; it is left to detection and triage, which look for the identity acting outside its usual pattern.
3.  **Acknowledgment:** The Analyst (human, automation, or agent — see [Definitions §6](../01-Foundation/definitions.md#6-executors-and-functions)) acknowledges the Case (and its constituent alerts) and shifts its state to `In Progress`.
4.  **Review the Alert(s):** Read the detection logic and key fields and form a first impression before enrichment — do not skim. Identify what behavior triggered the alert and whether it plainly warrants deeper work, so the steps that follow are directed rather than exploratory. In case multiple alerts are aggregated in a Case by the SecOps tools try to understand the relationships between the alerts and the related entities. A case with multiple alerts of different types and mapping to multiple techniques has a higher probability of representing an incident compared to an alert with a single Low / Medium severity alert.
5.  **Read what the detection asserts** before enrichment, and record it on the Case ([Case Schema §3](../02-Taxonomy/case_schema.md#3-observations)):

    | Input | What it is | What triage does with it |
    |---|---|---|
    | **Technique identifiers** | the ATT&CK / ATLAS techniques the detection maps the behavior to | narrow the candidate Incident Categories (§1.4) and select the per-alert section of the triage playbook; a technique the detection names and the alert type's catalog row does not **widens** the candidates rather than being dropped |
    | **Threat name and family** | the malware, tool or activity-group name the detection assigns | seeds the Malicious hypothesis (§2.1) and directs enrichment: a named family has documented behavior, persistence and follow-on activity to look for |
    | **Detection source and detector identity** | what detected it — a signature, a behavioral rule, a learned model, a custom rule — and which detector | weighs the Alert: a signature match on a known sample and a first-of-its-kind model score are not the same evidence, and the detector is what a tuning ticket has to name |
    | **Remediation state, per entity** | whether the source blocked, quarantined, removed or left active each entity it names | recorded with the Observations on that entity (§1.6) and applied in the decision (§1.5): what was already neutralized changes what remains to be proven, and what was not is the live part of the Case |
    | **The source's description of the detection** | the source's own account of what the detection fires on | read before the checks: it states what behavior the Alert is evidence of, and it is what a False Positive condition is judged against |
    | **Recommended actions** | the procedure the source publishes for this detection | **indicative**: read as a set across the Case and used where they bear on it (§1.5). One the executor runs is recorded as the Observation it produced; one it does not is not recorded at all |

    > **Note:** what the executor itself wrote into a source's record (its Note, its verdict, the Case) is not one of these inputs.
6.  **Watch the Case while it is open:** a source may append alerts to a Case after it was opened, and may change its severity or the assets it names. Before a gate decision the executor MUST **check whether the Case changed while it was being worked on**, so that activity arriving mid-work is decided on rather than missed.

### 1.2 Multi-Vector Context Enrichment
Before performing deep-dive analysis, the alert is enriched with the business and environmental context the decision will rest on. Enrichment starts from what the detection already asserted (§1.1) and does not repeat it: a family the detection names is looked up for its behavior rather than re-attributed, and a question the detection has already answered is recorded with the detection as its source and asked again only where the decision turns on it and the answer can be checked independently.

**What follows is indicative**, here and in §1.3: it is what is usually worth knowing, not a list to be discharged. An executor that queries every capability on every Case spends its budget proving that a printer is a printer. The executor chooses what this Case turns on, and what it chose not to ask is not a gap — a **visibility gap** (§1.6) is a question it needed answered and could not get, never one it decided not to ask.

**Before deciding, triage needs:**

*   **the role of every entity the decision rests on**: what the asset is for, what the identity is entitled to;
*   **the prior Cases on the same entities or alert type**.

Where one of them cannot be found, record a visibility gap (§1.6) and continue.
*   **Threat Intelligence & Enrichment Capabilities:** Query indicators of compromise (IOCs) — public IPs, file hashes, domains, and URLs — against threat-intelligence and enrichment services to check reputation and known threat-actor affiliations. Use these capability classes, subject to the [Data-Handling & OSINT Egress Boundaries](../07-Governance/agentic_guardrails.md):
    *   **Multi-engine reputation lookup** for hashes, IPs, domains, and URLs — interpret the *number* of engines flagging an indicator, not a single verdict.
    *   **URL detonation / rendering** to inspect a suspicious link's behavior and content without visiting it directly. Detonation is a risky activity: perform it only in a controlled fashion on hardened, isolated sandbox systems, never from an analyst workstation or a production network.
    *   **Malware-sample / behavioral repository** lookup (by indicator) for family attribution and observed behavior.
    *   **Domain registration-age / WHOIS** — a newly-registered domain carries elevated risk.
    *   **Decoding / deobfuscation** of encoded command lines and payloads to reveal the underlying action.
*   **Asset Context:** Query the CMDB or asset inventory to retrieve:
    *   Asset business criticality (e.g., critical entity, production system, dev/test).
    *   Network segment (e.g., external-facing DMZ, internal database zone).
    *   Operating system, patch level, and installed software.
*   **Identity Context:** Query directory services (e.g., Active Directory, LDAP, cloud IAM) to retrieve:
    *   User role, department, and geographic location.
    *   Privilege levels (e.g., Domain Admin, Billing Admin, standard employee).
    *   Active sessions and standard access hours.
*   **Organizational Context (SOC Knowledge Base):** Query the [SOC Knowledge Base](../01-Foundation/definitions.md#soc-knowledge-base-soc-kb) for what the CMDB and the directory do not know: VIP or high-risk status of the user, approved exceptions and known-benign activity for the entity, naming conventions that reveal an asset's role, network ranges, vulnerability scans or maintenance windows covering the alert time, and lessons learned from prior Incidents on the same entities.

### 1.3 Scope & Correlation Analysis
To understand if an alert is an isolated event or part of a wider campaign, the executor draws on the following, as the Case warrants:
*   **Prior Cases:** Query prior Cases for this alert type, host, or identity — the activity may already have been investigated and dispositioned, and a prior verdict with its documented reasons is valuable context. It is context, not a verdict: a Case is never closed because similar Cases were closed before. Read the prior Case's reasoning and verify that it applies to the details of this one; "similar" alerts differ in exactly the attributes that separate a benign recurrence from a new intrusion.
*   **Historical Correlation:** Query system execution, authentication, and network flow logs (typically the last 30 days) to determine if this specific asset or identity has exhibited similar anomalous patterns.
*   **Lateral Scope Analysis:** Pivot on shared parameters (such as source IP, admin credentials used, or file hashes) to check adjacent systems and shared cloud services for related activity, defining the initial blast radius.
*   **Campaign Check:** Query whether the same alert type or indicator cluster is firing across many entities in the current window. If so, aggregate the alerts into a single campaign-level Case and set `severity_id` for the campaign scope, not the single alert.

### 1.4 Case Classification: Severity, Confidence & Impact

Every Case carries three measures, defined level by level in [Definitions §7](../01-Foundation/definitions.md#7-classification-levels) and recorded in the [Case Schema](../02-Taxonomy/case_schema.md). Triage assigns them; Investigation refines them. Triage does not accept the alert's source `severity_id` at face value: it validates it and overrides it where context (asset criticality, identity privilege, blast radius) warrants.

#### A. Severity — "how bad" (OCSF `severity_id`)
**Informational (1) · Low (2) · Medium (3) · High (4) · Critical (5)**. Potential harm: the threat severity of the observed behavior combined with the criticality of what it touches. Sets the response deadlines.

#### B. Confidence — "how sure" (OCSF `confidence_id`)
**Low (1) · Medium (2) · High (3)**. The likelihood that the Malicious hypothesis is true. The same scale tags every observation (§1.6): the Case's confidence starts from its strongest alert's — or, when the tool gives none, from its severity (Informational/Low → Low, Medium → Medium, High/Critical → High) — and is set by the triage rule (§1.5) and the resolution rule (§2.4). Sets, with Impact, what is applied without approval ([Incident Response §2.1](03-response.md#21-risk-based-autonomy-matrix-for-containment)).

#### C. Impact — "how much harm" (OCSF `impact_id`)
**Low (1) · Medium (2) · High (3) · Critical (4)**. Realized or expected harm. Assessed at triage when already known — an external report stating the harm, or affected entities recorded as critical entities or as VIPs' identities — and otherwise at incident confirmation (§2.5); **unknown** until then, never guessed. Sets what must be reported (§3.2) and, with confidence, what is applied without approval.

#### D. Candidate Incident Categories

Triage proposes the **candidate Incident Categories** the Case may belong to, and the technique identifiers the detection supplies (§1.1) are their first input: the triage playbook's alert catalog maps each alert type to its techniques and to the categories it promotes to ([Playbook Architecture §4.1](../04-Playbooks/playbook_architecture.md#4-playbook-templates-mandatory-sections)), so a technique the detection names is looked up there and the categories it points at are added to the candidates. A technique that matches no catalog row stays on the Alert and is named in the Note; it is a signal the catalog is incomplete, not a value to discard. The threat name and family do the same work for the hypotheses (§2.1).

None of this decides the category. Techniques describe *how*, and an Incident Category is decided by the adversary's **objective and impact** (§2.2): the candidates are where Investigation starts, and Investigation confirms or re-classifies them.

There is no separate "priority" axis. Organizations running risk-based alerting MAY add an entity **risk score** as an extension.

### 1.5 Triage Decision

Triage ends in a decision: **Close** the Case (False Positive, Benign, or Duplicate) or **Promote** it to Investigation. There is no "escalate" outcome: stakeholder notification (§3.2) happens only after Investigation confirms an Incident, and a change of assignee (§2.3) is not a triage outcome.

**Evidence at triage.** Every observation is tagged with a **side** and a **confidence** — `Malicious (High)`, `Benign (Medium)`, … — or left untagged as context (§1.6). The alerts themselves are the first Malicious observations: each independent alert in the Case is tagged `Malicious` at the confidence its tool assigned, or at the level its severity maps to when the tool gives none. Alerts of the same type on the same entity count once. A `Benign (High)` observation is one that **explains** an alert on its own: an approved exception or documented change in the SOC Knowledge Base, an authorized test window covering the host and the time, a known-benign recurrence with the same parameters.

**What the source already did.** An entity the source blocked, quarantined or removed (§1.1) is **not** an explanation of the Alert. The behavior happened; the source responded to it. So the remediation state never retracts an Observation and never lowers its confidence — it changes what remains to be proven, and it is recorded with every Observation on that entity:

*   A remediated entity leaves the questions the block does not answer: **how it arrived**, **what ran before it was stopped**, and **whether the same thing is elsewhere**. Those questions are the triage checks that remain.
*   An entity the source left **active** is the live part of the Case and is where the checks go first.
*   A Case is never closed because everything in it was blocked. A blocked payload whose delivery is unexplained is an unexplained Case, and the rule below promotes it.
*   The source's remediation is an action the Case records, not evidence for a hypothesis, so it carries no side and no confidence ([Case Schema §3](../02-Taxonomy/case_schema.md#3-observations), [§5](../02-Taxonomy/case_schema.md#5-events-the-case-references)). Recording it is what lets Response see what has already been done, and what has not.

**Recommended actions.** What a source recommends is **indicative**, like the playbook's own checks (§1.2) and the hypotheses of §2.1. It is a procedure written for an alert type, before anything was known about this Case, and the executor is the one that knows the Case: it reads the recommendations as a set — the same instruction is one instruction however many alerts carried it — and runs those that bear on the Case.

One it runs produces an Observation like any other check, tagged on the evidence it returns and naming the recommendation it came from. One it does not run produces nothing: an entry recording that a recommendation was considered and found irrelevant is not evidence, and a Note that carries one per published action states the source's checklist in place of the Case's own account of itself. A recommendation the executor would have run but **may not** — a containment action that requires approval under the autonomy matrix ([Incident Response §2.1](03-response.md#21-risk-based-autonomy-matrix-for-containment)) — is a different thing, and is recorded as the pending action it is.

**The rule.** Close as False Positive or Benign only when both hold:

1. no Malicious observation exists beyond the alerts themselves. An observation is beyond the alerts when it says something the detections did not: what a check or a query returned; what the alert's own evidence shows on a closer reading — a decoded command line, the process chain it carries; or what two alerts show together — failed sign-ins in one and a successful one in the next, an alert of another Case on the same entity. It cites what it read: the event, the evidence item, each alert. An observation that only repeats what one alert's detection asserted is not beyond that alert, whatever it is tagged; the alert itself is weighed by condition 2;
2. the Benign observations **cover every alert** in the Case: an alert at High confidence is covered only by a `Benign (High)` observation; an alert at Low or Medium confidence by Benign observations whose weights (Low 1, Medium 2, High 3) sum to more than its own.

Otherwise promote — including when there is no observation at all: an alert that enrichment could neither explain nor corroborate is an unexplained alert, and Investigation, not Triage, resolves ambiguity. If a required data source was unavailable, that is a Visibility Gap (§1.6), recorded as such.

**Which verdict a Close carries.** Each Benign observation that covers an alert names the playbook condition it matched, from the alert type's two lists ([Playbook Architecture §4](../04-Playbooks/playbook_architecture.md#4-playbook-templates-mandatory-sections)): a **False Positive condition** is activity that is not what the detection's description says it fires on — the detection misfired; a **Benign condition** is that activity, authorized. The observation names the condition; which list it is in decides the verdict:

*   **Benign (`5`)** when the covering observation of the highest confidence names a Benign condition.
*   **False Positive (`1`)** otherwise: the conditions named are False Positive ones, both kinds are named at the same confidence, or no observation names a condition at all.

The default is False Positive because a detection that fired on activity no named authorization explains needs the tuning ticket. A False Positive raises a `tuning` ticket to Phase 1; a Benign close raises an `exception` ticket — the Knowledge Base entry it proposes, so that the next occurrence is explained by the Knowledge Base itself — unless the statement it rested on is already a Knowledge Base object ([Case Schema §2](../02-Taxonomy/case_schema.md#2-ocsf-fields-used-by-the-framework)). The executor proposes; a person confirms.

**Confidence of a Close.** A Close is as sure as its least explained alert: the confidence of the strongest Benign observation covering that alert, raised one level when two or more independent Benign observations at Medium or High cover it.

**Confidence leaving triage.** Start from the strongest alert's confidence; raise one level when the Case aggregates independent alerts of different types or techniques, or holds two or more independent Malicious observations at Medium or High beyond them; lower one level when Benign observations exist but do not close the Case. High at triage is legitimate and authorizes nothing by itself: autonomous action keys on the confidence Investigation resolves.

*   **Checklist — can I explain *why* this is suspicious?** If you cannot articulate, in one sentence and with evidence, why the activity is suspicious, you are missing context: gather more. Do not promote out of fear, and do not close prematurely to clear the queue.

> **Example — a Case that closes at triage.** Identity alert "OAuth app consent / token-session theft", tool confidence Medium → `Malicious (Medium)`, weight 2. Observations: the user is in Marketing (context); the consented app is on the sanctioned list in the SOC Knowledge Base, onboarded last week → `Benign (High)`, 3; the same consent is seen for six colleagues the same morning → `Benign (Medium)`, 2; the publisher domain is four years old with a clean reputation → `Benign (Low)`, 1. No Malicious observation beyond the alert; the Benign observations covering it sum to 6 > 2 (and one of them explains it outright). **Close as Benign Positive**, confidence High.
>
> **Example — a Close is as sure as its weakest explanation.** Two alerts on one workstation. "Persistence mechanism created", tool confidence High → `Malicious (High)`, 3: the scheduled task matches a sanctioned administrative task in the SOC Knowledge Base, same target and parameters → `Benign (High)`, 3, which covers it. "Ingress tool transfer", severity Medium → `Malicious (Medium)`, 2: a browser fetched the file → `Benign (Low)`, 1, from a well-known vendor's site → `Benign (Medium)`, 2; together 3 > 2, so it is covered. Nothing stands beyond the alerts: **Close as Benign Positive**. The first alert is explained at High, the second at Medium: the Close carries confidence **Medium**.
>
> **Example — the source blocked it, and the Case still promotes.** Endpoint alert "Malware / loader execution", tool confidence High → `Malicious (High)`, 3. The detection asserts `T1204 (User Execution)` and `T1059 (Command and Scripting Interpreter)`, names the threat as a known loader family, was raised by a signature rather than a behavioral rule, and reports the file **quarantined** and the process **terminated**. Its recommended actions are a full scan of the device and a check for the same file elsewhere. Triage runs both, and neither bears on the side: a clean scan says no *other* malware is on the device and the file being on no other device bounds the blast radius — both are **context**, because neither is consistent with the activity having been authorized or the detection having misfired (§2.4). Two checks the block does not answer remain: the file was written by the mail client twenty minutes earlier, from an attachment no email alert fired on → `Malicious (Medium)`, 2, and the user opened it. Nothing weighs on the Benign side at all, and a Malicious observation stands beyond the Alert. **Promote** — quarantining the payload closed the execution, not the delivery, and the unexamined mail path is the Case. The quarantine and the termination are recorded as actions of the Case, so Response is not asked to contain what is already contained.
>
> **Example — a Case that promotes.** Endpoint alerts "Credential dumping" (tool confidence High → `Malicious (High)`, 3) and "Remote execution / lateral movement" (no confidence field, severity Medium → `Malicious (Medium)`, 2) on the same host. Observations: the host is a jump server used by administrators → `Benign (Low)`, 1; the knowledge base records an authorized penetration test this week whose scope does not include this host (context); the dumping process was launched from a scheduled task created two hours earlier → `Malicious (Medium)`, 2; the task creator is a service account that never created tasks before → `Malicious (Low)`, 1. A Malicious observation exists beyond the alerts and neither alert is covered. **Promote**; two independent techniques raise the confidence to High.

**Closing as Duplicate.** A Case is closed as Duplicate (`verdict_id` 10) — at triage or during investigation — when its activity, root cause and threat vector are already being handled by an open **master Case** (a tuning ticket submitted, an investigation or a response in progress) and the recurrence adds neither risk nor evidence to it. Because a wrongly closed duplicate is a missed threat, all of the following are validated first:

*   **Matching core entities:** the same primary identifiers — host, user, file hash, process, command line — as the master Case, not merely the same detection rule name.
*   **Overlapping timeline:** the activity falls in the master Case's time window and is a known step of the attack it is tracking (e.g., further beacons during an intrusion already under investigation).
*   **Active assignment:** the master Case has an assignee and is In Progress, or its tuning ticket is open.
*   **Evidence merged:** every new timestamp, event reference or indicator from the recurrence is linked or merged into the master Case before the duplicate is closed.

Do **not** close as Duplicate when the identical alert fires on a *different* host or user — that is scope expansion (possible lateral movement): add the entity to the master Case instead; when the recurrence comes long after the prior Case was resolved — treat it as possible re-infection, incomplete eradication or new compromise; or when the only similarity is the rule name. The Triage Note (§1.6) of a duplicate records the master Case identifier and the parameters that matched (e.g., "same host, user and file hash; part of the containment in progress"), so the lineage survives audit and post-incident review.

### 1.6 Triage Note

Every triage — whether performed by a human, automation, or an agent — produces a **Triage Note**, the decision record that travels with the Case and its phase transition contract. It is distinct from, and lighter than, the forensic **Evidence Preservation & Chain of Custody** record (§3.3), which is incident-grade and tamper-proof.

**The Note holds no state of its own.** Everything it shows is already on the Case, sampled at this gate: the Note is one `note` on the Case — `title` the deliverable name, `comment` the rendering, `owner` the executor, `created_time` and `modified_time` its anchors ([Case Schema](../02-Taxonomy/case_schema.md)). What follows is therefore what the rendering MUST contain, and in what order; it is not a second place the same facts are kept. What has no field of its own — the reasoning — is what the rendering carries, and it is on the Case because the Note is.

A conformant Triage Note renders, in this order — the account first, then what was decided, then why, then what it rests on, so a reader reaches the substance before the apparatus:

1.  **Summary** — a factual account, current as at this gate: **what happened and when**, which entities were involved and **who acted on whom**, and **the root cause** where it was discovered — how it is known, and how confident the executor is of it. That last confidence is prose and is **not** `confidence_id`, which is confidence in the Malicious/Benign verdict alone.
2.  **Classification** — the Case's `severity_id`, `confidence_id` and `impact_id` (§1.4, `impact_id` **Unknown** until it is known), the candidate Incident Categories, and the decision: **Close** or **Promote** (§1.5), with the `verdict_id` on a Close and the master Case identifier where that verdict is Duplicate. It follows the Summary, and a reader comparing a Triage Note against its Investigation Note reads this block in both.
3.  **Rationale** — one to two sentences, citing the Observations, saying why the decision follows: which alerts the Benign observations cover, or which Malicious observation stands beyond them (§1.5).
4.  **Observations** — every Observation the Case holds: the Alerts, and the result of each check run — entity context, entity and process analysis, threat-intelligence results, and the historical baseline (was this seen before, and how many of the prior Cases on the same entities or alert type were confirmed True Positive?). Each Observation renders with its **side and confidence** — `Malicious (High)`, `Benign (Medium)`, … — or with neither where it is pure context — asset role, user department (§1.5, §2.4); with **what produced it**, the check or query being the Observation's `analytic`; and with **the events it rests on**, cited by OCSF identifier or platform event link. An Observation without a traceable event reference is not conformant, and a raw-log dump is not an event reference. The Note cites what the Case keeps: the events an Observation rests on are preserved on the Case with what the Observation reasoned from ([Case Schema §3](../02-Taxonomy/case_schema.md#3-observations)), so a Note read after the source's retention window has closed still rests on something. Observations are numbered O1, O2, … across the Case.
    Each **Alert** Observation also renders what its detection asserted (§1.1): the technique identifiers as `ID (Name)`, the name being ATT&CK's or ATLAS's own, the threat name and family where one was assigned, the detection source and the detector, and the remediation state of each entity the Alert names — blocked, quarantined, removed or active. A **Malicious** Observation renders the techniques it shows, in the same form. A **recommended action the executor ran** renders as the Observation it produced, naming the recommendation it came from; one it did not run renders nowhere.
5.  **Case Timeline** — what happened, as far as triage establishes it: the Alerts, the actions the Observations establish (the adversary's, where there is one), and the response actions that ran, a remediation the source performed included. Each entry is timestamped (UTC) and cites its event reference, in `first_seen_time` order ([Case Schema §3, §5](../02-Taxonomy/case_schema.md)). Triage compiles the timeline: a Case closed here keeps it as its timeline, and investigation extends it rather than starting it. The checks triage ran are not entries; each is the Observation it produced.
6.  **Response Actions** — the remediation the Case carries, in one place: the **observed remediation** each Remediation Activity the Case references reports, with the entity it acted on and whether it succeeded, and the **planned remediation** each open ticket the Case raised asks for, with its kind — a tuning request, an exception proposed for a person to confirm ([Case Schema §5](../02-Taxonomy/case_schema.md)). A remediation the source performed before triage opened renders here like any other, so a reader sees what is already contained; it is recorded and never weighed as evidence (§1.5). Write "None." when the Case carries neither.
7.  **Visibility Gaps** — every `required_data_sources` entry ([Playbook Architecture §7](../04-Playbooks/playbook_architecture.md#7-execution)) unavailable during triage, each paired with the check it prevented; write "None." when no gap occurred. The countable source for [Visibility-Gap Rate](../05-Metrics/operational_metrics.md).
8.  **Provenance** — the playbook(s) used (path plus its `last_updated` date as version), the executor (human / automation / agent — list all classes that materially contributed, e.g. `automation + agent`), the capability classes invoked, and the case/incident ID(s). Required for Glass Box auditability ([Agentic Guardrails](../07-Governance/agentic_guardrails.md)).

Notes must be specific and concise: state observations in accurate terms rather than vague language, and summarize evidence rather than pasting raw logs — what the Note summarizes, the Case keeps, and neither holds what no Observation rested on. Whenever ATT&CK/ATLAS technique codes appear in a Note, they SHOULD be written as `ID (Name)` (e.g. `T1114.003 (Email Forwarding Rule)`). The name is the catalogue's — ATT&CK's or ATLAS's — which an executor knows or looks up; the framework's own tables name only the techniques they categorize and do not replicate the catalogue. The form is a property of the rendering, not a test of the Note: a Note is never non-conformant for a technique written bare.

**A Note that fails its conformance check is corrected and rendered again.** What the check tests is what this section requires — the elements and their order, a side with a confidence or neither on every Observation, an event reference on each, a check named for each Visibility Gap — and never wording or notation. A failure is a defect of the rendering, not of the decision: the Case holds everything the Note shows, so the executor renders again from the Case with the failures in hand, and the decision already taken stands. It does not discard the account, does not re-decide the Case and does not change its assignee. A rendering that cannot be repaired is recorded on the Case as such, with the failures named, so that the state reached is never silent.

---

## 2. Phase 2.b — Investigation

Investigation is driven by testing competing hypotheses rather than unstructured searching. It executes the Investigation & Response playbooks under [`04-Playbooks/02-Investigation-Response/`](../04-Playbooks/02-Investigation-Response/), selected by candidate Incident Category (the domain → Incident Category pivot of the [Playbook Architecture](../04-Playbooks/playbook_architecture.md)).

### Inputs & Outputs

| | |
|---|---|
| **Consumes** | The promoted Case, its Triage → Investigation phase transition contract, and its Triage Note (§1.6). The Note's tagged Observations — the enrichment of §1.2 and the scope and correlation results of §1.3 — are the starting evidence of the investigation and seed its score (§2.4); they are verified and extended, not re-collected. The Note also carries the reason the Case could not close: the Malicious observations beyond the alerts, and the Benign observations they were weighed against — the conflict Investigation starts from. |
| **Produces (exactly one)** | (a) a **Closed Case** — Benign hypothesis proven, `verdict_id` False Positive (`1`) or Benign (`5`) (a False Positive emits a tuning ticket to [Phase 1](01-preparation_and_engineering.md)), or a **near miss** (§2.5), at `severity_id = 1`; or (b) a **Confirmed Incident** — Malicious hypothesis proven — with the severity, confidence, Incident Category, impact estimate and planned response actions of §2.5, `verdict_id = 2` (True Positive) and the timeline, and emitting the Investigation → Response phase transition contract (field schema in [Playbook Architecture §5](../04-Playbooks/playbook_architecture.md)). Stakeholder and regulatory notification (§3.2) is triggered after confirmation; a change of assignee (§2.3) is a within-phase control. |

### 2.1 Concurrent Malicious/Benign Hypothesis Formulation
The executor formulates two competing narratives based on the observed behaviors and MITRE ATT&CK techniques:
*   **Malicious hypothesis (True Positive):** The telemetry indicates a threat actor performing unauthorized, malicious actions.
*   **Benign hypothesis (False Positive or Benign Positive):** The telemetry is explained by standard IT administration, developer testing, scheduled tasks, or expected user activities.

Where the detection named a **threat or family** (§1.1), that name is where the Malicious hypothesis starts: a named family has documented behavior, persistence and follow-on activity, and the investigation asks whether *those* are present rather than whether the activity is malicious in general. A name is a lead and not a verdict — an attribution the evidence does not support is retracted like any observation (§2.4), and its absence narrows nothing.

There are always exactly two sides. Competing explanations within a side — which Incident Category on the malicious side, which authorized activity on the benign side — are sub-hypotheses; the evidence they gather scores for their side (§2.4). The hypotheses as worded in the playbooks are indicative: the executor refines them to the Case.

### 2.2 Playbook Execution
1. **Verify the triage observations, starting from the conflict** that promoted the Case: confirm each tagged Observation (§1.6) or **retract** it when it does not hold or does not apply to this Case, and aim the first discriminating queries at the observations that conflict.
2. Apply the **domain → Incident Category pivot**: using the candidate `incident_category` from the Triage → Investigation phase transition contract, open the matching Investigation & Response playbook in [`04-Playbooks/02-Investigation-Response/`](../04-Playbooks/02-Investigation-Response/); if no specialized playbook exists, use the catch-all `00-generic.md`. (Contract fields per [Playbook Architecture §5](../04-Playbooks/playbook_architecture.md).) The technique lists in the playbooks and alert types are indicative, not exhaustive: the relation between techniques and Incident Categories is intentionally loose, and a category is decided by the adversary's objective and impact, not by technique lookup.
3. Execute the validation queries. The playbook's queries are **indicative, non-exhaustive examples** of the discriminating evidence that has worked for that category: the executor chooses the applicable ones and adds any step their experience warrants; every query run, listed or added, is recorded in the Investigation Note with its tag (§2.6). Queries must be **discriminating** and state the reading of both outcomes. Seek evidence against the favoured hypothesis, not only for it.
4. **Before resolving, check whether alerts joined the Case since it was promoted** (§1.1, step 6). A new alert is investigated here and does not return the Case to triage. It is scored as an Alert Observation (§2.4), and the executor assesses whether it brings information that changes the verdict: a repeat of an alert type or technique the Case already holds adds little, a new technique shows the attacker progressing along the attack path, and a new targeted entity may be lateral movement. The validation queries extend to what it adds. Then resolve the hypotheses and act on the outcome: a proven Malicious hypothesis confirms the Incident (§2.5); a proven Benign hypothesis closes the Case (a False Positive submits a tuning ticket to [Phase 1: Preparation & Engineering](01-preparation_and_engineering.md)).
5. **Re-classify on evidence drift:** if evidence reveals the activity's objective differs from, or exceeds, the current candidate Incident Category (e.g. a commodity loader staging ransomware, or phishing that yielded credentials), update the candidate `incident_category`, switch to the matching Investigation & Response playbook, and carry all accumulated evidence forward. Record the pivot, and its reason, in the Investigation Note (§2.6). The classification remains provisional until `verdict_id = 2` is set (§2.5).

### 2.3 Case Assignment
Every Case has one **assignee** (OCSF `assignee`): the executor responsible for advancing it and for its verdict. Any executor may take a Case over, and the change of assignee is recorded on the Case. This process applies the same resolution rule (§2.4) whoever the assignee is; the metering of automation and agents is specified in [Agentic Guardrails](../07-Governance/agentic_guardrails.md).

### 2.4 Hypothesis Resolution, Verdict and Confidence

Every observation — an alert, a tagged Triage Note Observation (§1.6) or a query result — carries a **side** and a **confidence**: `Malicious (Low | Medium | High)` or `Benign (Low | Medium | High)`. Playbook query tags MUST use exactly this vocabulary. A Malicious observation SHOULD also carry the tactics and techniques it shows, as an alert carries the ones its detection asserted. The levels are the framework's confidence levels ([Definitions §7](../01-Foundation/definitions.md#7-classification-levels)): **Low** (weight 1) — consistent with the side, explainable otherwise; **Medium** (2) — corroborates the side, not conclusive alone; **High** (3) — sufficient on its own; on the Benign side, an observation that explains the alert.

**What carries no weight.** A result that yields no information carries neither side: an indicator no source holds a record of is **context**. This is narrower than "found nothing" — a covered host showing no child process in the window is a scoped negative observation and a real `Benign` observation, because something was learned; a threat-intelligence lookup that knows nothing is not, nor is a search that finds no approval. A check that could not be run at all is a **visibility gap** (§1.6), not an observation. A **remediation the source performed** carries neither side either, at this gate as at triage (§1.5): it is an action the Case records, and the questions it leaves open — how the entity arrived, what ran before it was stopped, whether the same thing is elsewhere — are the ones the validation queries answer.

**Score and retraction.** Each side scores the sum of its observations' weights, triage and investigation together. Observations derived from the same underlying telemetry artifact count once — a triage lookup and an investigation lookup on the same indicator are one observation. A query result that refutes an observation **retracts** it: its tag is removed, the score recomputed, and the retraction with its reason recorded in the Note. A result that indicates the other side is tagged on that side at the confidence it deserves.

**Resolution.**

1. **Malicious is proven** when the Malicious observations neither retracted nor covered (point 2) score **3 or more**, and at least one of them is an alert at High confidence or an observation **beyond the alerts**: what a check, a query or a closer reading of the evidence returned. An observation that only restates an alert counts as that alert. Alerts at Medium or Low confidence never prove Malicious on their own: they are what triage could not explain, and an investigation that could not check them has not resolved them. Such a Case is *neither proven*.
2. **Benign is proven** when its score is **3 or more** *and* its explanation **covers every Medium and High confidence Malicious observation** — each is retracted or covered: a High one only by a `Benign (High)` observation, a Medium or Low one by Benign observations whose weights sum to more than its own. Uncovered Low-confidence Malicious observations never block a Benign verdict; they lower its confidence one level and are listed in the Note as residual observations, which the monitoring watch covers.
3. **Verdict and confidence:**

| Outcome | Verdict (`verdict_id`) | Confidence (`confidence_id`) | Next step |
|---|---|---|---|
| Benign proven | False Positive (`1`) if the detection was wrong; Benign Positive (`5`) if the activity was authorized | as for a triage Close (§1.5), over the Medium and High confidence Malicious observations; with none, the highest on the Benign side | Close; a False Positive raises a `tuning` ticket to Phase 1, a Benign an `exception` ticket unless the Knowledge Base already holds the exception (§1.5); a Low-confidence close carries a monitoring watch and is flagged for QA sampling |
| Malicious proven (and Benign not) | True Positive (`2`) | the highest confidence of the Malicious observations neither retracted nor covered, raised or lowered one level as a Case leaving triage (§1.5) | Assess reach (§2.5): confirm the Incident, or close the Case as a near miss; containment autonomy keys on its confidence ([Incident Response §2.1](03-response.md#21-risk-based-autonomy-matrix-for-containment)) |
| The activity is already handled by an open master Case (§1.5 duplicate criteria met) | Duplicate (`10`) | — | Close; evidence merged into the master Case |
| Neither proven | none — **insufficient data** | — | Investigate what stands, with the playbook's queries and any added: each new entity a standing observation brings (an address, a hash, an account, a command) is enriched, searched across the environment and compared with its own history, and a command is read for what it does. When no query is left that the executor can run, the Case goes **On Hold** with verdict Unknown (`0`): the questions whose answers could prove a side are named and asked of whoever can answer them. Each answer is an Observation, tagged with a side and a confidence like any check, and the Case returns to In Progress to be resolved again. The Case closes as Insufficient Data (`7`) when no evidence that could prove either side can be obtained: every open question has been answered that the evidence does not exist or cannot be reached, an answer that adds no Observation. It closes with a monitoring watch (re-open on recurrence of the entities; active monitoring for the retention window at High/Critical severity) and a visibility or tuning ticket |

> **Example — retraction flips the verdict.** A user-reported phishing alert, tool confidence Medium → `Malicious (Medium)`, 2. Triage found: sender domain registered three days ago → `Malicious (Medium)`, 2; the link is a credential-harvesting page per detonation → `Malicious (High)`, 3; the SOC Knowledge Base lists a running phishing-awareness campaign by the training vendor → `Benign (High)`, 3. Malicious 7, Benign 3 — promoted, because Malicious observations exist beyond the alert. Investigation starts from the conflict: the vendor confirms the message is theirs and the harvesting page is their mock-up. That **retracts** the harvesting-page and young-domain observations, which belong to the simulation. Malicious is back to the alert alone, 2; Benign 3 covers it (the only remaining Medium/High Malicious observation is the alert, explained by the campaign). **Benign proven → Benign Positive, confidence High.**
>
> **Example — coverage decides, no arbitration needed.** Credential-dumping alert, tool confidence High → `Malicious (High)`, 3. Investigation: the credential was used from a new host forty minutes later → `Malicious (High)`, 3; the process that read LSASS is the backup agent's signed binary, which does so by design on every host → `Benign (High)`, 3. The Benign explanation covers the alert, which leaves the count, and not the later credential use, which stands at 3 beyond the alerts: **Benign is not proven; Malicious is** — True Positive, Medium, one level below the credential use because a Benign observation stands. The playbook's next query asks whether that use was the agent's own authentication to the backup target. If it was, the observation is retracted, the explanation now covers everything, and the verdict is **Benign Positive, High**. If it was not, the Incident stands.
>
> **Example — the alerts alone do not prove it.** Two custom audit alerts on one configuration change of a cloud tenant, tool confidence Medium each → `Malicious (Medium)`, 2 and 2. Triage could not cover them and promoted. The investigation's queries could not reach the audit records and the identity checks were refused: each is a visibility gap and carries no weight. Malicious 4, Benign 0, but nothing stands beyond the two alerts: **neither proven**. The remaining queries run; with none left, the Case goes On Hold and asks for the audit records and the identity checks it could not reach. If they cannot be obtained, it closes as Insufficient Data with its watch, naming the gaps that blocked it. Had one alert been at High confidence, or had a query returned one Malicious observation of its own, Malicious would be proven.
>
> **Example — confidence is the strongest observation, not an average.** C2-beaconing alert, Medium → `Malicious (Medium)`, 2. Investigation: the destination is an active C2 server on a threat-intelligence feed → `Malicious (High)`, 3; the beacon interval is regular to the second → `Malicious (Low)`, 1; the process is unsigned → `Malicious (Low)`, 1; first contact at 02:14 → `Malicious (Low)`, 1. Malicious 8, Benign 0: **True Positive, confidence High** — the feed hit is sufficient on its own. An average (1.6) would have said Medium, which allows less without approval than a confirmed C2 destination warrants; the three Low observations describe the intrusion, they do not dilute it.
>
> **Example — a Low-confidence verdict is acted on, not escalated.** New cloud access key, tool confidence Low → `Malicious (Low)`, 1. Investigation adds: created outside change windows → `Malicious (Low)`, 1; by a principal that never created keys → `Malicious (Low)`, 1; used from a region the account never used → `Malicious (Low)`, 1. Malicious 4, Benign 0: **True Positive at Low confidence.** The Incident is declared and passed to Response, where at Low confidence revoking the key requires approval under the autonomy matrix ([Incident Response §2.1](03-response.md#21-risk-based-autonomy-matrix-for-containment)). The remaining queries, or the response itself, raise the confidence or retract the observations.

### 2.5 Incident Confirmation

When the Malicious hypothesis is proven (§2.4), the executor first assesses whether the activity **reached the environment** ([Definitions](../01-Foundation/definitions.md#security-incident)). If it did not, and nothing else in the same activity succeeded, the Case is a **near miss**: the executor sets `severity_id = 1` and `verdict_id = 2`, writes the Investigation Note and closes the Case without response. Otherwise it MUST, before writing the Investigation Note:

1. **Re-assess the classification:** the severity and the Incident Category, based on its understanding of the Incident (§1.4), and the confidence by applying the resolution rule again to the Observations that stand (§2.4). A value that changes is recorded with its reason in the Note's Rationale (§2.6); a change of category is a re-classification (§2.2, step 5).
2. **Estimate the impact** (`impact_id`) from the information available.
3. **Plan the initial response actions.** The executor chooses them from three inputs: the actions the detecting source recommends, carried by the Alerts (§1.1); the actions the Incident Category's Investigation & Response playbook describes; and its own judgment of the Case. It prioritizes the planned actions, drops the unnecessary or redundant ones, and adds the ones the Incident, its context, its severity and the impact estimate call for. Each planned action is a ticket the Case raises, of its kind (§1.6).
4. **Confirm the Incident** by setting `verdict_id = 2` (True Positive), with `severity_id` Low to Critical, the step that distinguishes an Incident from a Case (see [Definitions](../01-Foundation/definitions.md)).
5. **Record** the definitive [Incident Category](../02-Taxonomy/incident_categories.md), the Incident's MITRE ATT&CK tactics and techniques, and the timeline: the Investigation Note's **Case Timeline** (§2.6), whose earliest **confirmed malicious** event is **T0**, the anchor for MTTD ([Operational Metrics §4](../05-Metrics/operational_metrics.md)). The techniques are assessed from the Observations that stand. Each technique is recorded under the tactic its use served in this Incident, judged from the attack path and the context the investigation established; a technique ATT&CK lists under several tactics is recorded under more than one only where the Incident shows it served each. The Alerts' mappings are provisional: one that no Observation shows is left out, and a broad one is narrowed to what the evidence shows. The response keeps them current as it reveals more ([Incident Response §1](03-response.md#1-scope-confirmation)).

> **Example — a redundant action.** A host is isolated, and the Case shows a local, non-domain account on it was used by the threat. Disabling that account after the isolation succeeded is redundant: the account exists only on the host, and the isolated host reaches nothing. The executor drops it from the plan; eradication deals with the account.

### 2.6 Investigation Note (Verdict Evidence Record)

Every Investigation — whether performed by a human, automation, or an agent — produces an **Investigation Note** on Investigation close or incident confirmation (§2.5). It has the **same element structure as the Triage Note** (§1.6), and the same rendering contract: it holds no state of its own, and renders the Case at this gate. It **extends and updates** the Triage Note rather than mirroring it — the same Case further along, with the Observations triage made now verified or retracted.

A conformant Investigation Note renders, in this order:

1.  **Summary** — a factual account, current as at this gate: what happened and when, which entities were involved and who acted on whom, and the root cause where discovered, how it is known and how confident the executor is of it. That confidence is prose and is not `confidence_id`.
2.  **Classification** — the confirmed (or, on close, the last candidate) Incident Category, the assessed `severity_id`, `confidence_id` and `impact_id`, and for a confirmed Incident its tactics and techniques (§2.5) and whether it is significant and whether it is cross-border (§3.1); and the decision: the `verdict_id` the resolution rule produced (§2.4), with the master Case identifier where that verdict is Duplicate.
3.  **Rationale** — the §2.4 resolution applied: the score of each side, the side proven and the Observations that carry it, and the Observations retracted and why. The confidence is in Classification; the Rationale says **how it was reached**, not what it is.
4.  **Observations** — every Observation the Case holds: the Alerts; the Observations triage made, each now **verified or retracted** with the reason; and the result of each validation query run. Each renders with its side and confidence or with neither, with what produced it — the validation query being the Observation's `analytic` — and with the events it rests on, cited by identifier. The Alerts render what their detection asserted and the Malicious Observations the techniques they show, with the remediation state of each entity **as it stands at this gate**, and any recommended action run at this gate renders as the Observation it produced. The triage Observations keep their numbers, and investigation numbers its own from the next one.
5.  **Re-classification Pivots** — any candidate `incident_category` change (§2.2), with the reason and the evidence that triggered it.
6.  **Case Timeline** — the timeline triage compiled (§1.6), extended by what investigation established: a chronological reconstruction of what happened, **the course of the attack** (initial access → progression → objective, where established) interleaved with the detection and the response actions that ran, each entry timestamped (UTC) and citing its supporting event reference. The timeline is the entries the Case flags for it, in `first_seen_time` order ([Case Schema §5](../02-Taxonomy/case_schema.md)), not a field the Case stores. The validation queries investigation ran are not entries; each is the Observation it produced. The Case's `start_time` opens at its earliest Alert and moves earlier whenever a Malicious Observation cites an earlier event; on a **confirmed Incident** it is the earliest confirmed malicious event — the Case's **T0**, the anchor for MTTD ([Operational Metrics §4](../05-Metrics/operational_metrics.md)) and for the Phase 4 reconstruction ([Post-Incident Activity](04-post_incident_activity.md)). A Case that closes without the Malicious hypothesis being proven still carries a Case Timeline, the account of what happened whoever did it, and its `start_time` is its earliest Alert's own start, which is not a T0 and anchors no metric.
7.  **Response Actions** — at this gate, the observed remediation the Case references, with the entity each acted on and whether it succeeded, and the planned remediation each open ticket asks for, with its kind. On a confirmed Incident this is what Response is handed, so a ticket awaiting approval renders as such rather than being left out. Write "None." when the Case carries neither.
8.  **Visibility Gaps** — every `required_data_sources` entry ([Playbook Architecture §7](../04-Playbooks/playbook_architecture.md#7-execution)) unavailable to the Case, each paired with the check it prevented; write "None." when no gap occurred. A gap accumulates: one triage recorded stands here too unless investigation closed it, because the Case carries the gaps and the Note renders what the Case carries. The countable source for [Visibility-Gap Rate](../05-Metrics/operational_metrics.md).
9.  **Provenance** — the playbook(s) used (path plus its `last_updated` date as version), the executor (human / automation / agent — list all classes that materially contributed, e.g. `automation + agent`), the capability classes invoked, the case/incident ID(s), and — once evidence has been preserved — the pointer to it (§3.3). The playbooks, the executor classes and the capability classes **accumulate**: this Note names triage's as well as investigation's, because the Case carries them and the Note renders the Case. Required for Glass Box auditability ([Agentic Guardrails](../07-Governance/agentic_guardrails.md)).

The Investigation Note is the machine-reviewable record consumed by QA sampling ([Agentic Supervision](../07-Governance/agentic_supervision.md)) and by post-incident review (Phase 4). As in the Triage Note, ATT&CK/ATLAS technique codes SHOULD be written as `ID (Name)` (e.g. `T1114.003 (Email Forwarding Rule)`).

---

## 3. Incident Declaration & Notification

The promotion of a Case to an Incident is a formal event that triggers technical, management, and regulatory communication channels.

### 3.1 Incident Promotion
Once the Incident is confirmed (§2.5):
1. **Confirm Impact and assess regulatory significance:** confirm the impact estimated in §2.5 — `impact_id` (Low / Medium / High / Critical) as the realized or expected harm to operations, data and third parties; determine whether the Incident is **significant** under NIS2 Article 23(3) — it caused or can cause severe operational disruption or financial loss, or considerable material or non-material damage to other persons — and whether it has **cross-border** effect. For financial entities, DORA's classification criteria (clients and counterparts affected, duration, geographic spread, data losses, criticality of the services, economic impact) inform the same assessment. These are fields of the [Case Schema](../02-Taxonomy/case_schema.md) and drive §3.2.
2. **Retrospective entity sweep:** query Cases closed as False Positive or Benign within the lookback window (default 90 days) that share the incident's entities. Every match is a candidate **verdict false negative** — flag it for mandatory QA review ([Agentic Supervision §2](../07-Governance/agentic_supervision.md)); confirmed misses are adjudicated in the Post-Incident Review ([Phase 4 §3](04-post_incident_activity.md)). Candidate matches are never silently dismissed.
3. Pass the initial scope (blast radius) and the planned response actions directly to [Phase 3: Incident Response](03-response.md) for immediate containment.

### 3.2 Stakeholder & Regulatory Notification
Notification is the responsibility of the [SOC Manager](../01-Foundation/definitions.md#6-executors-and-functions) and keyed on the Incident's severity and impact (§2.5).

**Internal notification, by severity** (reference response times; the values are an organization policy knob):
*   **Low / Medium:** incident ticket to the affected asset owners; no out-of-hours notification.
*   **High:** notify the affected asset owners and the security lead within 30 minutes.
*   **Critical:** notify the CISO, legal counsel, risk management and executive leadership within 15 minutes.

**Regulatory notification** applies when the Incident is **significant** (§3.1) and the organization is in scope of the regulation. Deadlines run from awareness of the Incident; the reporting procedure and the content of each report are specified in [Incident Response §6](03-response.md#6-regulatory-reporting-nis2--dora):
*   **NIS2 (Article 23):** early warning within **24 hours** (whether the Incident is suspected to be malicious or unlawful, and whether it has cross-border effect); incident notification within **72 hours** with the initial assessment of severity and impact and the indicators of compromise; final report within **one month**.
*   **DORA (Article 19):** initial notification, intermediate report and final report on the deadlines of the regulation, with the classification of the Incident as major.

The recipient of these notifications is the national CSIRT or the competent authority designated by the regulation; the framework uses the term CSIRT in that sense only.

### 3.3 Evidence Preservation & Chain of Custody
All data collected during triage and investigation must be preserved to support subsequent forensics, root cause analysis, or legal prosecution:
*   Maintain a timestamped audit trail of all commands run, scripts executed, and queries submitted.
*   Preserve volatile evidence (e.g., memory captures, active network sessions, process lists) using non-destructive gathering scripts.
*   Store all evidence, screenshots, and logs in a secure, write-once, tamper-proof incident ledger.

**A Case must be able to show what its verdict rests on.** This holds for **every Case, not only a declared Incident**: a citation is evidence only for as long as the source still holds the event, and detection telemetry is commonly retained for weeks while the regulatory report, the Post-Incident Review and the quality sample come later. A Case whose references have expired asserts a verdict it can no longer show. What a deployment does to meet this — preserving what each Observation reasoned from, archiving it, or holding a durable reference of its own — is its own to choose; that the Case can still answer is not.

---

## 4. Threat Hunting

Threat Hunting is a proactive sub-process that runs in parallel with continuous monitoring to detect adversaries that have bypassed automated rules.

### 4.1 Sprint-Based Cadence
Threat hunting is conducted in structured sprints at a cadence defined by the organization (bi-weekly recommended). Each hunt must target a specific hypothesis rather than generalized log parsing.

### 4.2 Hypothesis Generation
Hunt hypotheses are generated from:
*   **Threat Intelligence:** Newly published MITRE ATT&CK TTPs or threat group profiles.
*   **Vulnerability Disclosures:** Supply chain concerns or newly discovered software flaws.
*   **Critical Entity Review:** Proactive baselining and verification of access logs to the organization's critical entities.

### 4.3 Pipeline Integration
If a threat hunt uncovers signs of malicious activity:
1. Immediately generate a high-priority Alert.
2. Formulate a Case and ingest it directly into **Investigation** (§2) for immediate validation, prioritization, and response. A hunt-found incident is, by definition, a detection false negative — its Alert was registered by the hunt, not produced by Phase-1 detection content — and feeds the recall metrics in [Operational Metrics §5.5](../05-Metrics/operational_metrics.md).

---

## 5. Out-of-Band Incident Intake

Detection does not only fail loudly; it also fails silently. Suspected incidents surface outside the alert pipeline: a user report, an IT anomaly ticket, a partner / CERT / law-enforcement notification, a vendor breach disclosure, or activity stumbled upon during an unrelated investigation. Each of these is a potential **detection false negative**. The framework treats their intake as a first-class Phase 2 entry point — not an ad-hoc side channel — so that misses are investigated with the same rigor as alerts and measured honestly ([Operational Metrics §5.5](../05-Metrics/operational_metrics.md)).

1. **Register:** create an Alert (`Detection Finding [2004]`, severity per initial assessment) and aggregate it into a Case like any Alert. Out-of-band reports run the standard triage → investigation pipeline and produce the same Notes and deliverables — no shadow process. Because the Alert is registered by this intake step rather than produced by Phase-1 detection content, the discovery channel is evident from the Case itself; no additional marking is required ([Operational Metrics §5.5](../05-Metrics/operational_metrics.md)).
2. **Evaluate & attribute:** triage and investigate it like any Case. If the Case is confirmed as an Incident, it is a **confirmed detection false negative**: the Post-Incident Review MUST perform the missed-detection analysis ([Phase 4 §3](04-post_incident_activity.md)), converting the miss into detection requirements rather than just a closed ticket.
