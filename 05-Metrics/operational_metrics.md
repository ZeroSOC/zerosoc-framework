---
title: SOC Operational Metrics
type: concept
status: draft
last_updated: 2026-12-15
license: Apache-2.0
description: Process-anchored volume, speed, quality, autonomy and token-economics metrics for the detection and response pipeline
---

# SOC Operational Metrics

> **Draft.** This module defines the small set of metrics the operating loop can compute from its own records. Metrics that need a program the Roadmap stages later — adversary emulation, hunting, coverage economics — are listed in the Roadmap's backlog, not here. Expect the reference bands to change as adopters report their baselines.

Every metric in this module is anchored to a defined state transition in the [Detection & Response Lifecycle](../03-Processes/00-detection_and_response_lifecycle.md): if a metric's start and stop cannot be pointed to as a field change on the [Case](../02-Taxonomy/case_schema.md), the metric is not conformant. Speed alone does not measure security, and in an autonomous SOC **automation volume alone measures nothing**: "95% of alerts closed automatically" describes equally a world-class autonomous SOC and a noisy detection stack flushing its own garbage. The metrics below make those two worlds distinguishable: they measure noise at each pipeline stage, pair every autonomy metric with a quality counterweight, and price the compute that autonomous operations consume.

**Terminology** (canonical definitions in [Definitions §5](../01-Foundation/definitions.md#5-measurement--performance-terminology)). A **metric** is a measure defined below with a formula and a gate (§2); it is descriptive and carries no target. A **KPI** is a metric an organization elevates to steer Security Operations: tracked over time, sliced by executor, reviewed at a governance cadence. The metrics the framework recommends an organization set as its KPIs are marked **KPI candidate**; the selection remains the organization's. A **boundary rule** states what a metric's denominator includes and excludes, and the conditions under which the figure may be reported at all. A **KPO** is the target value or band an organization commits to for a KPI, calibrated to its own baseline; the framework sets none, and the reference bands of §8 are inputs for setting them.

## 1. Measurement Principles

1. **Process-anchored.** Each metric starts and stops at a measurement gate (§2), a defined state transition on the Case. No gate, no metric.
2. **Precise.** A conformant metric states its numerator, its denominator and its boundary rules: what is included, what is excluded, where the edge cases fall.
3. **Vendor-agnostic.** Metrics are computed from Case fields and framework deliverables — Cases, Notes, attributed action logs — never from a product's built-in dashboard definitions, which are neither portable nor comparable.
4. **Executor-neutral.** A metric's definition is identical whether the work was performed by a human, automation or an agent, or a blend. The **Provenance** element of the [Triage Note and Investigation Note](../03-Processes/02-detection_and_analysis.md) records the executor, so every metric can be *sliced* by executor; the definition never changes.
5. **Computable from the audit trail.** Every input already exists as an artifact the framework mandates elsewhere: Note provenance, Case-attributed actions ([Agentic Guardrails](../07-Governance/agentic_guardrails.md)), QA sampling records ([Agentic Supervision](../07-Governance/agentic_supervision.md)). Measurement is a by-product of auditability, never a parallel bookkeeping.
6. **Paired reporting.** When a measure becomes a target it stops measuring: optimizing a speed or automation metric alone degrades the quality it was meant to serve. Efficiency metrics are non-conformant unless reported with their quality counterweight (§6.4).
7. **Distributions, not averages.** A 20-minute average is compatible with "everything takes 20 minutes" and with "everything takes 5 minutes except one six-hour outlier". Time metrics are reported as **median and 95th percentile**, per severity band. The "Mean Time To" names are kept for interoperability; the mean alone is never a conformant report.
8. **Bands, not extremes.** Most quality metrics have a healthy *band*: a 100% Triage Precision means triage closes too aggressively and breeds false negatives; a 0% noise share means detections are tuned so tightly they detect nothing new.
9. **Few metrics.** Publish the handful that are acted on; keep the rest as diagnostics.

## 2. Measurement Gates

All metrics reference the eight gates below, in the order a Case passes them, and the verdict review, an event outside that order. A Case passes only the gates its path reaches: one closed at G2 or G3 goes no further. Objects and verdicts are as defined in [Definitions](../01-Foundation/definitions.md) and the [Case Schema](../02-Taxonomy/case_schema.md); the pipeline is Telemetry → Events → Signals → **Alerts → Cases → Incidents**.

| Gate | State transition | Process anchor |
|---|---|---|
| **G0 — Alert created** | The Case's first Alert, a `Detection Finding [2004]` with `severity_id ≥ Low (2)`, created at its source: the earliest `created_time` of its Alerts. An Alert that joins later with an earlier time moves G0 earlier | [Detection & Analysis §1.1](../03-Processes/02-detection_and_analysis.md#11-reception-aggregation-and-assignment) |
| **G1 — Triage starts** | The executor starts triage on the Case and sets its `status_id` to In Progress (`2`) | [Detection & Analysis §1.1](../03-Processes/02-detection_and_analysis.md#11-reception-aggregation-and-assignment) |
| **G2 — Triage disposition** | Case closed (`verdict_id` False Positive `1`, Benign `5`, Duplicate `10`) **or** promoted to Investigation | [Detection & Analysis §1.5](../03-Processes/02-detection_and_analysis.md#15-triage-decision) |
| **G3 — Incident declaration** | Case closed (`verdict_id` `1`, `5`, `10`, Insufficient Data `7`, or a near miss) **or** confirmed Incident (`verdict_id = 2`, `severity_id` 2–5) | [Detection & Analysis §2.4](../03-Processes/02-detection_and_analysis.md#24-hypothesis-resolution-verdict-and-confidence) |
| **G4 — Containment completed** | The initial containment actions applied and confirmed | [Incident Response §2](../03-Processes/03-response.md#2-containment) |
| **G5 — Eradication verified** | Every eradication action confirmed, with no foothold left | [Incident Response §3](../03-Processes/03-response.md#3-eradication) |
| **G6 — Recovery complete** | Containment lifted and services restored; the Case's `status_id` set to Resolved (`4`) | [Incident Response §4, §5](../03-Processes/03-response.md#5-transition-to-phase-4) |
| **G7 — Case closed** | The Case's `status_id` set to Closed (`5`) when Phase 4 completes | [Phase 4 §6](../03-Processes/04-post_incident_activity.md#6-closing-the-case) |
| **Verdict review** *(event)* | A verdict re-examined: an approval rejected or a containment rolled back, [QA sampling](../07-Governance/agentic_supervision.md), or the [Post-Incident Review](../03-Processes/04-post_incident_activity.md) | Governance and Phase 4 |

**Denominator discipline.** Alerts consolidated by the deduplication, throttling and aggregation rules applied at reception ([Detection & Analysis §1.1](../03-Processes/02-detection_and_analysis.md#11-reception-aggregation-and-assignment)) never enter triage and are excluded from every triage denominator and from every *automation* numerator: consolidation is plumbing, not a verdict. A Case closed as **Duplicate** is merged into its master Case and leaves every denominator the same way. A Case closed as **Insufficient Data** is a disposition — it counts in the denominators — but it is neither noise nor an Incident; the Disposition Mix (§5.1) reports it on its own.

## 3. Volume Metrics

Context metrics: they size the pipeline so that the rates and costs downstream are interpretable. Reported per telemetry domain and per [Alert Type](../02-Taxonomy/alert_types.md).

*   **Alert Volume:** G0 alerts per window. The capacity-planning input, never a performance metric: a SOC "improving" by alerting less may just be seeing less.
*   **Consolidation Rate:** alerts consolidated at reception (deduplicated, throttled, aggregated into an existing Case) ÷ alerts generated. Reported separately from every verdict metric per the denominator discipline; in practice most of a headline "auto-close" number is consolidation, not verdicts. A rising rate is better correlation *or* a campaign in progress: the Campaign Check of [Detection & Analysis §1.3](../03-Processes/02-detection_and_analysis.md#13-scope--correlation-analysis) tells the two apart.

## 4. Speed Metrics

**T0**, *Incident occurred*, anchors MTTD: the timestamp of the *earliest confirmed malicious* event, which a confirmed Incident carries as its `start_time` ([Case Schema](../02-Taxonomy/case_schema.md)). It opens at the earliest Alert and moves earlier whenever a Malicious Observation cites an earlier event, through Investigation ([Detection & Analysis §2.6](../03-Processes/02-detection_and_analysis.md#26-investigation-note-verdict-evidence-record)) and the Post-Incident Review. Every Case carries a `start_time`, but only a confirmed Incident has proven that it is T0: **T0-anchored metrics are computed for Cases whose verdict is True Positive**, and for no others. All speed metrics: median and p95, per severity band. Each counts the Cases that reach its stop gate: MTTC and MTTR count confirmed Incidents, so a Case closed at G2 or G3 enters neither, and Cases still open past the organization's response-time target are reported beside them. The headline covers every Case the metric counts; a figure for a narrower set, such as automation only, is reported beside it with its count. G0 → G1 holds delivery, aggregation into a Case and the queue; it is reported as a diagnostic duration.

### Mean Time To Detect (MTTD)
*   **KPI candidate.**
*   **Start:** T0. **Stop:** the originating Alert created (G0).
*   **Two populations, never blended:** Incidents whose originating Alert was produced by Phase 1 detection content, and Incidents discovered by threat hunting or out-of-band intake ([Detection & Analysis §4.3 and §5](../03-Processes/02-detection_and_analysis.md)), for which the stop is the registration of the Alert by that step. The second population is the cost of a miss expressed in time; averaging it into the first hides it.

### Mean Time To Investigate (MTTI)
*   **KPI candidate.**
*   **Start:** triage starts (G1). **Stop:** the Case's disposition — closed at G2, or closed or confirmed at G3.
*   **Purpose:** the end-to-end throughput of Detection & Analysis. It stops at a *verdict*, not at queue removal, which is what makes it the honest replacement for "we close alerts fast". Sliced by the gate at which the Case was dispositioned, since triage-stage and investigation-stage verdicts run on different clocks.

### Mean Time To Contain (MTTC)
*   **KPI candidate.**
*   **Start:** the originating Alert created (G0). **Stop:** containment completed (G4).

### HITL Dwell Time
*   **KPI candidate.**
*   **Start:** the request to a person, when an action enters `Pending HITL`, a closure is proposed outside the autonomy grant ([Agentic Supervision §1](../07-Governance/agentic_supervision.md)), or a Case goes On Hold ([Detection & Analysis §2.4](../03-Processes/02-detection_and_analysis.md#24-hypothesis-resolution-verdict-and-confidence)). **Stop:** the person decides, or the answer arrives.
*   **Purpose:** the human-side target, tracked per class: action approvals, proposed closures and questions. The number to fix when MTTC is excellent but Incidents still run long.

### Mean Time To Respond (MTTR)
*   **Start:** the originating Alert created (G0). **Stop:** the confirmed Incident (G3).
*   **Purpose:** how long until the response began.

## 5. Disposition Quality

A single "false positive rate" is not a metric; it is an ambiguity. The term conflates detection failures with correctly detected but benign activity, and the famous "99% false positive rate" is mostly benign triggers, not a measure of the technology (§10). The framework measures noise **per verdict and per gate**: noise caught at triage costs triage capacity, while a wrongly confirmed Incident costs the trust of asset owners and leadership, and those are different failures with different owners.

**Verdict split.** False Positive (`verdict_id 1`, detection failure → tuning ticket) and Benign (`verdict_id 5`, context gap → exception ticket, the Knowledge Base entry a person confirms) are tracked separately at every gate; their remediation paths differ ([Definitions §3](../01-Foundation/definitions.md#3-case-dispositions-verdicts)). "Noise" below means the two together.

### 5.1 Disposition Mix
*   **KPI candidate.**
*   **Definition:** the distribution of the decisions taken at a gate in the window. Each share is the count of Cases with that outcome ÷ all Cases decided at the gate. At **G2** the outcomes are Closed False Positive, Closed Benign, Closed Duplicate and Promoted; at **G3** they are Closed False Positive, Closed Benign, Closed Duplicate, Closed Insufficient Data, Closed near miss and Confirmed Incident. The **noise share** of a gate is its False Positive share plus its Benign share.
*   **Reading the shares by gate:**

| Share | At G2 (triage decisions) | At G3 (investigation verdicts) |
|---|---|---|
| **False Positive** | Detection misfires caught cheaply; each is a tuning ticket. Read with Detection Precision (§5.2). | Misfires that survived triage: the subtle rule problems, and the tuning tickets that matter most. |
| **Benign** | Authorized activity the Knowledge Base already explained. | Context the Knowledge Base lacked; each raises an exception ticket for a person to confirm. |
| **Duplicate** | Recurrences of open Cases: a volume, not a quality signal. | Rare. A Duplicate found only after investigation means correlation failed at reception. |
| **Insufficient Data** | — | Cases whose deciding evidence could not be obtained: missing telemetry, or a source that no longer holds it. Read with the Visibility-Gap Rate (§5.7). |
| **Near miss** | — | Attacks stopped before they reached the environment. Counted with detection efficacy and kept out of the Incident counts. |
| **Promoted / Confirmed Incident** | The promotion share. Read with Triage Precision (§5.3). | The confirmation share. Read with Verdict Precision (§5.4). |

*   **Purpose:** one distribution answers the questions a SOC asks about its noise: how much of the pipeline is noise, whether it is caught at triage or only after an investigation, how much triage promotes, and how much ends undecided. A high noise share is acceptable only while Detection Precision (§5.2) shows the detection layer is being tuned in response; a stable high noise share with no rising precision means the tuning loop is broken, and Tuning Loop Latency (§5.6) proves it.

**Precision and recall, per gate.** Quality is expressed in two questions asked at each decision gate. **Precision**: of what the gate flagged, how much was real? **Recall**: of what was real, how much did the gate flag?

| Question | At G0 (detection) | At G2 (triage decisions) | At G3 (investigation verdicts) |
|---|---|---|---|
| **Precision** — of what we flagged, how much was real | **Detection Precision** (§5.2): alerts whose Case was confirmed ÷ alerts whose Case reached a verdict | **Triage Precision** (§5.3): promoted Cases confirmed ÷ promoted Cases | **Verdict Precision** (§5.4): confirmed Incidents that stand at review ÷ confirmed Incidents |
| **Recall** — of what was real, how much we flagged | **Observed Detection Recall** (§5.5): confirmed Incidents that detection content alerted on ÷ all confirmed Incidents | **Observed Triage Recall** (§5.5): confirmed Incidents that triage promoted ÷ those plus the threats triage closed | **Observed Verdict Recall** (§5.5): confirmed Incidents ÷ those plus the threats investigation closed |

An **overturn** is the event that feeds the G3 metrics: a verdict review reversing a verdict. Every recall is *Observed*: an estimate bounded by the channels that surface misses (§5.5). Precision and recall of the same gate are reported together and never averaged into one "accuracy": most Cases are noise, so a single figure would be dominated by correct closes and hide the missed threats.

### 5.2 Detection Precision
*   **KPI candidate.**
*   **Definition:** alerts whose Case was confirmed True Positive ÷ all alerts whose Case reached a verdict, per detection rule and per [Alert Type](../02-Taxonomy/alert_types.md). Alerts inherit their Case's verdict; alerts of Cases closed as Insufficient Data are excluded.
*   **Purpose:** drives the retirement or refinement of detection content through the Phase 1 tuning loop. The upstream number every automation claim is read against (§6.4).

### 5.3 Triage Precision
*   **KPI candidate.**
*   **Definition:** promoted Cases confirmed True Positive, as Incidents or near misses ÷ promoted Cases. Of what triage flagged, how much was real.
*   **A band, not a maximum:** triage promotes a Case whenever the Benign observations do not cover its alerts ([Detection & Analysis §1.5](../03-Processes/02-detection_and_analysis.md#15-triage-decision)), so promoting an unexplained Case is correct triage. A value near 100% signals over-closing at triage, a false-negative risk; a very low value signals promotion out of fear. Its recall side is Observed Triage Recall (§5.5).

### 5.4 Verdict Precision
*   **KPI candidate.**
*   **Definition:** confirmed Incidents that stand at review ÷ all confirmed Incidents, in the window. A confirmed Incident is **overturned** when a verdict review finds it was noise: an approval rejected on its evidence, a containment rolled back, a Post-Incident re-classification to False Positive or Benign. Of what the verdict flagged, how much was real.
*   **Purpose:** an efficiency and trust measure: every wrongly confirmed Incident mobilizes asset owners and leadership and may start a regulatory deadline. Every confirmed Incident is examined by the Response phase and the Post-Incident Review, so the figure needs no sampling.
*   **Slices:** by executor, and by the Case **confidence** at the verdict. Low-confidence Incidents are expected to be overturned more often than High ones; a High-confidence Incident overturned is an observation against the playbook, and equal rates across confidence levels mean the evidence model is not calibrated.

### 5.5 False Negatives & Recall

False negatives never appear in a queue, but they are measurable. Precision asks: of what was flagged, how much was real? **Recall** asks: of what was real, how much was flagged? For an autonomous SOC recall is the safety metric — an executor that closes everything scores perfect efficiency and zero recall. A miss occurs at one of two places: a **detection miss** (malicious activity raised no Alert) or a **verdict miss** (an Alert fired but its Case was wrongly closed).

**Observation channels.** Recall is reportable only when the channels through which misses surface are operated as process steps with countable outputs. A conformant SOC operates all of the following:

| Channel | Surfaces | Process anchor |
|---|---|---|
| Threat hunting | Detection misses in production | [Detection & Analysis §4](../03-Processes/02-detection_and_analysis.md#4-threat-hunting) |
| Out-of-band intake (user and IT reports, partner and authority notifications, disclosures) | Detection misses | [Detection & Analysis §5](../03-Processes/02-detection_and_analysis.md#5-out-of-band-incident-intake) |
| Retrospective entity sweep at confirmation | Verdict misses: prior Cases on the same entities wrongly closed | [Detection & Analysis §3.1](../03-Processes/02-detection_and_analysis.md#31-incident-promotion) |
| QA sampling, oversampled on Low-confidence closes and Duplicates | Verdict misses, statistically estimable | [Agentic Supervision §2](../07-Governance/agentic_supervision.md); Observed Verdict Recall below |
| Reopened Cases | Verdict misses: a close whose entities recur, including Insufficient Data closes whose monitoring watch fired | [Detection & Analysis §2.4](../03-Processes/02-detection_and_analysis.md#24-hypothesis-resolution-verdict-and-confidence) |
| Post-Incident missed-detection walk | Detection misses *within* a confirmed Incident: actions that should have alerted and did not | [Phase 4 §3](../03-Processes/04-post_incident_activity.md#3-review-agenda) |

An Alert produced by Phase 1 detection content carries its producing analytic (the `analytic` object of the Detection Finding); an Alert registered by hunting or intake is created by that process step and carries none. That is how the discovery channel is known without a new field.

#### Observed Detection Recall
*   **KPI candidate.**
*   **Definition:** confirmed Incidents whose originating Alert was produced by Phase 1 detection content ÷ all confirmed Incidents, in the window.
*   **Boundary rule:** an optimistic estimate — misses no channel surfaced are absent from the denominator, so the figure can only overstate recall. It is conformant only when reported with the activity of the channels that bound it: hunts executed, intake reports received, QA sample size (§6.4). Recall measured against a known denominator, through adversary emulation, is staged on the [Roadmap](../01-Foundation/roadmap.md).

#### Observed Triage Recall
*   **KPI candidate.**
*   **Definition:** confirmed Incidents that triage promoted ÷ (confirmed Incidents that triage promoted + triage misses surfaced), in the window. A **triage miss** is a Case closed at G2 that review finds was a threat, surfaced through three channels: a triage close overturned in the QA sample, extrapolated to the closes of the window with its confidence interval; a prior triage close flagged by the retrospective entity sweep and confirmed; a reopened triage close confirmed as an Incident. Cases that entered at Investigation (hunt-found) are outside both terms.
*   **Slices:** by executor, by alert type and by the confidence of the wrong close. Every miss is critical; per executor and alert type, this is the number the autonomy grant for triage is withdrawn on ([Agentic Supervision §4](../07-Governance/agentic_supervision.md)).

#### Observed Verdict Recall
*   **KPI candidate.**
*   **Definition:** confirmed Incidents ÷ (confirmed Incidents + investigation misses surfaced), in the window. An **investigation miss** is a Case closed at G3 — False Positive, Benign, Duplicate or Insufficient Data — that review finds was a threat, surfaced through the same three channels: the QA sample (extrapolated with its confidence interval), the retrospective entity sweep, a reopen confirmed as an Incident.
*   **Slices:** by executor, by Incident Category and by the confidence of the wrong close. Every miss is critical; per executor and Incident Category, this is the number the autonomy grant for verdicts is withdrawn on ([Agentic Supervision §4](../07-Governance/agentic_supervision.md)).
*   **Boundary rule (both recalls):** optimistic estimates, as with Observed Detection Recall: reported with the QA sample size, the sweeps run and the reopens counted, never as a bare figure.
*   **Reopen Rate** (auxiliary): closed Cases reopened within 30 days ÷ Cases closed — the passive complement to QA sampling, including Insufficient Data closes whose monitoring watch fired. A reopen that ends in a confirmed Incident is a verdict miss.

### 5.6 Tuning Loop Latency
*   **Definition:** time from a False Positive or Benign disposition emitting a tuning ticket ([Preparation & Engineering §1.2](../03-Processes/01-preparation_and_engineering.md)) to the corresponding detection change deployed ([Preparation & Engineering §1.1](../03-Processes/01-preparation_and_engineering.md)); median and p95 per ticket.
*   **Boundary rule:** a sample exists only for a ticket that *reached* deployment. Reported with the count and age of open tuning tickets: a flattering median next to a growing, aging backlog is the gamed state.

### 5.7 Visibility-Gap Rate
*   **Definition:** Cases whose Triage or Investigation Note records at least one Visibility Gap — a required data source unavailable ([Playbook Architecture §7](../04-Playbooks/playbook_architecture.md#7-execution)) — ÷ Cases dispositioned.
*   **Purpose:** the telemetry-investment signal for SOC leadership and Phase 1 log-source health. A persistent gap is a telemetry problem, never an executor problem.

## 6. Autonomy Metrics

"How automated is our SOC?" is meaningful only as "what share of the defined decisions were made autonomously, and were they right?". All autonomy metrics are computed from the **Provenance** element of the Notes (executor: human, automation, agent, blends listed); no new instrumentation is required.

### 6.1 Autonomous Disposition Rate (ADR)
*   **KPI candidate.**
*   **Definition:** Cases dispositioned at G2 (and, separately, at G3) by automation or an agent with **zero human touch** ÷ all Cases dispositioned at that gate. Zero human touch means no approval and no human edit of the verdict; a Case an executor investigated and a human approved is supervised, not autonomous.
*   **Boundary rules:** consolidated alerts and Duplicates are excluded (§2). Always sliceable into an automation share and an agent share, never reported only as a blended total.

### 6.2 Proposed Closure Rate
*   **Definition:** closures automation or an agent proposed outside its autonomy grant ([Agentic Supervision §4](../07-Governance/agentic_supervision.md#4-autonomy-grant)) ÷ Cases on which automation or an agent reached a closing verdict other than an Incident, closed under the grant or proposed, in the window; sliced by executor and by the person's decision.

### 6.3 Approval Override Rate
*   **Definition:** of the containment actions automation or an agent submitted for approval in the window ([Incident Response §2.1](../03-Processes/03-response.md#21-risk-based-autonomy-matrix-for-containment)), the share the approver **modified** — approved with a changed target, scope or timing — and the share **rejected**, each ÷ actions submitted; the remainder were approved as proposed. Sliced by executor, by Incident Category playbook and by action type.
*   **Purpose:** consistent modification is the playbook-drift signal of [Agentic Supervision §3](../07-Governance/agentic_supervision.md); a rising rejection share is the early warning of confirmed Incidents being overturned (§5.4).

### 6.4 Paired Reporting

Reporting the left column without the right column is non-conformant:

| Efficiency claim | Mandatory quality pair |
|---|---|
| Autonomous Disposition Rate | Detection Precision (§5.2), Verdict Precision (§5.4), Observed Triage Recall and Observed Verdict Recall (§5.5) |
| "X% of alerts closed automatically" | Disposition Mix (§5.1) — closing 95% automatically while 90% of alerts are noise is automated waste, not capability |
| Alert-volume reduction | Consolidation Rate (§3) and autonomous verdicts (§6.1), split |
| Any speed metric (§4) | Verdict Precision (§5.4) |
| Recall claims (§5.5) | The activity of the observation channels: hunts executed, intake reports, QA sample size |
| Token cost per Case (§7) | Noise Tax (§7.3) |

## 7. Economic Metrics — Token Economics

Autonomous SecOps converts what used to be headcount into **inference spend that scales per Case**. That makes the economics measurable — with the same numerator and denominator rigor as everything above. Published production figures (§10) put triage-stage inference at low single-digit dollars per investigated alert, with token consumption rising by roughly an order of magnitude per stage: thousands of tokens for a triage classification, tens of thousands for a scoped investigation, unbounded for an open agentic loop.

### 7.1 Attribution and capture
*   **Every model invocation is attributed to a Case.** Already mandated by [Agentic Guardrails §4](../07-Governance/agentic_guardrails.md#4-resource--token-metering); token accounting is a by-product of auditability, not new plumbing.
*   **Input and output token counts are captured for every invocation**, named per the OpenTelemetry GenAI semantic conventions, adopted provisionally while that specification remains in Development status.
*   **Reported in tokens first, currency second.** Token counts are stable; prices are not. A currency figure states the model mix and the price date.

### 7.2 Boundary rules
*   **Include:** all inference attributed to the Case across triage, investigation and response, including retries, abandoned reasoning paths and guardrail checks the Case triggered. Failure costs are real costs.
*   **Exclude, tracked separately as standing compute:** telemetry embedding and indexing, model training and fine-tuning, hunts (attributed to the hunt, not a Case), QA sampling reviews.
*   **Deterministic work costs zero tokens.** A check resolvable by a query is a query, not a model call — the token-cost expression of the manifest's [deterministic-first principle](../01-Foundation/framework_manifest.md#executor-neutrality-and-human-readability). Work automation can do at zero token cost is not agent work.

### 7.3 The metrics
*   **Token Cost per Case (TCpC).** *KPI candidate.* Tokens of the invocations attributed to a Case, over Cases dispositioned in the window, **sliced by outcome**: closed at triage, investigated and closed, confirmed Incident. The order-of-magnitude difference between the slices makes a blended average meaningless; the closed-at-triage slice is the cost of an alert.
*   **Noise Tax.** *KPI candidate, the pair of TCpC.* Share of Case-attributed tokens spent on Cases dispositioned as noise. §5 expressed in compute: a high ADR with a high Noise Tax means the organization pays, per token, to automate waste. The cheapest token is the alert Phase 1 never generated.

Coverage economics — token cost per protected endpoint or identity, the figure an adopter compares against managed-detection market norms — is staged on the [Roadmap](../01-Foundation/roadmap.md) until enough baselines exist to make it comparable.

## 8. Reference Bands for Setting KPOs

The bands below are **illustrative**, synthesized from industry practice and the sources of §10. They are inputs for setting a [KPO](../01-Foundation/definitions.md#5-measurement--performance-terminology), not targets: alert mix, telemetry coverage and risk tolerance vary enough that an imported number misleads as easily as it guides. Establish the organization's own baseline in the first 90 days, then manage the trend.

| Metric | Human-led | Automation | Agent-led | Notes |
|---|---|---|---|---|
| MTTI (§4) | 15–60 min per Case closed at triage | Instant, only for fully specifiable False Positive classes | ≤ 10 min per Case closed at triage | Investigation-stage verdicts run longer; slice by gate. |
| MTTD (§4) | Executor-independent: a detection-content property | Executor-independent | Executor-independent | Minutes to hours for actively tuned techniques; track the trend. |
| MTTC (§4) | 4–24 h typical | Minutes, for actions applied without approval | ≤ 30 min, for actions applied without approval | — |
| HITL Dwell Time (§4) | Critical ≤ 30 min · High ≤ 2 h | n/a: automation requests approval, it does not grant it | n/a: agents request approval, they do not grant it | — |
| Detection Precision (§5.2) | Executor-independent | Executor-independent | Executor-independent | ≥ 80–90% per active rule, after tuning. |
| Disposition Mix (§5.1) | Noise share ≤ 30% and falling | same | same | Legacy human-run SOCs commonly run 30–70% noise. An Insufficient Data share above 10% is a telemetry or playbook signal. |
| Triage Precision (§5.3) | 50–90% | 50–90% | 50–90% | Below 50%, triage over-promotes; above 90%, it over-closes. Parity across executors on the same alert mix. |
| Verdict Precision (§5.4) | ≥ 95–98% (confirmed Incidents overturned ≤ 2–5%) | same, ≥ the human baseline | same, ≥ the human baseline | Reported with Observed Verdict Recall, never averaged with it. |
| Observed Triage Recall, Observed Verdict Recall (§5.5) | ≈ 100%: every miss surfaced is critical | same, ≥ the human baseline | same, ≥ the human baseline | Reported with the QA sample size; never averaged with the gate's precision. |
| Approval Override Rate (§6.3) | n/a: humans are the reviewers here | ≤ 10% of proposed actions modified or rejected | ≤ 10% | A higher share means the playbooks or the autonomy matrix need work. |
| Autonomous Disposition Rate (§6.1) | n/a by definition | Maturity-staged: initial < 20% → operating 20–60% → mature > 80% of G2 dispositions | same | The binding constraint at every stage is the observed recall of the gate being automated, not this band. |
| Tuning Loop Latency (§5.6) | Executor-independent: a Phase 1 property | Executor-independent | Executor-independent | ≤ 14 days median, matching the High risk band of the Phase 4 [remediation deadlines](../03-Processes/04-post_incident_activity.md#5-remediation-deadlines). |
| Visibility-Gap Rate (§5.7) | Trending to < 5% of Cases | same | same | A persistent gap is a telemetry-investment signal. |
| TCpC and Noise Tax (§7) | Organization-specific by design | same | same | No industry reference exists: baseline in the first 90 days, then manage the trend, Noise Tax down. |

## 9. Metric → Process Traceability

| Metric | Gate | Process anchor | Primary consumer |
|---|---|---|---|
| Alert Volume, Consolidation Rate | G0 | [Phase 1](../03-Processes/01-preparation_and_engineering.md) output; [Detection & Analysis §1.1](../03-Processes/02-detection_and_analysis.md#11-reception-aggregation-and-assignment) | Capacity planning |
| MTTD — *KPI candidate* | T0 → G0 | Phase 1; [Detection & Analysis §4, §5](../03-Processes/02-detection_and_analysis.md) | Detection Engineer |
| MTTI — *KPI candidate* | G1 → G2/G3 | [Detection & Analysis §1.5, §2.4](../03-Processes/02-detection_and_analysis.md) | SOC Manager |
| MTTC — *KPI candidate*, MTTR | G0 → G4; G0 → G3 | [Incident Response §2](../03-Processes/03-response.md#2-containment); [Detection & Analysis §2.5](../03-Processes/02-detection_and_analysis.md#25-incident-confirmation) | SOC Manager, leadership |
| HITL Dwell Time — *KPI candidate* | `Pending HITL`, proposed closure | [Agentic Supervision §1](../07-Governance/agentic_supervision.md) | SOC Manager |
| Detection Precision — *KPI candidate* | G0, judged at G2/G3 | Phase 1 tuning loop | Detection Engineer |
| Disposition Mix — *KPI candidate* | G2, G3 | [Detection & Analysis §1.5, §2.4](../03-Processes/02-detection_and_analysis.md) | SOC Manager, Detection Engineer |
| Triage Precision — *KPI candidate* | G2, judged at G3 | [Detection & Analysis §1.5](../03-Processes/02-detection_and_analysis.md#15-triage-decision) | SOC Manager |
| Verdict Precision — *KPI candidate* | Verdict review | [Incident Response §2.1](../03-Processes/03-response.md#21-risk-based-autonomy-matrix-for-containment); [Phase 4 §3](../03-Processes/04-post_incident_activity.md#3-review-agenda) | SOC Manager |
| Observed Triage Recall, Observed Verdict Recall — *KPI candidates*; Reopen Rate | Verdict review | [Agentic Supervision §2](../07-Governance/agentic_supervision.md); [Detection & Analysis §3.1](../03-Processes/02-detection_and_analysis.md#31-incident-promotion); [Phase 4 §3](../03-Processes/04-post_incident_activity.md#3-review-agenda) | SOC Manager, leadership |
| Observed Detection Recall — *KPI candidate* | G3 / verdict review | [Detection & Analysis §3.1, §4, §5](../03-Processes/02-detection_and_analysis.md); [Phase 4 §3](../03-Processes/04-post_incident_activity.md#3-review-agenda) | Leadership, Detection Engineer |
| Tuning Loop Latency | G2/G3 → Phase 1 | [Phase 1 §1.1, §1.2](../03-Processes/01-preparation_and_engineering.md) | Detection Engineer |
| Visibility-Gap Rate | G2/G3 | Note Visibility Gaps; [Playbook Architecture §7](../04-Playbooks/playbook_architecture.md#7-execution) | SOC leadership, Security Platform Engineer |
| ADR — *KPI candidate*, Proposed Closure Rate, Approval Override Rate | G2–G4 | Note Provenance; [Agentic Supervision](../07-Governance/agentic_supervision.md) | SOC Manager |
| TCpC, Noise Tax — *KPI candidates* | G1–G4 | [Agentic Guardrails §4](../07-Governance/agentic_guardrails.md#4-resource--token-metering) | Leadership, FinOps |

## 10. Sources & Prior Art

Foundations this module builds on rather than reinvents, credited here once.

*   **Standards and schemas:** [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (lifecycle), [OCSF v1.9.0](https://schema.ocsf.io/1.9.0/categories) (state fields), SOC-CMM (maturity alignment), [OpenTelemetry GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai) (token-capture naming, provisional), [FinOps FOCUS 1.2](https://www.finops.org/insights/focus-1-2-available/) (cost data normalization).
*   **Research and practitioner:** [Alahmadi et al., USENIX Security 2022](https://www.usenix.org/system/files/sec22summer_alahmadi.pdf) (false-positive ambiguity; benign triggers), [SpecterOps, Funnel of Fidelity](https://specterops.io/blog/2019/11/20/introducing-the-funnel-of-fidelity/) (stage model), MITRE, *11 Strategies of a World-Class Cybersecurity SOC* (measurement strategy), SANS SOC Surveys (noise burden, adoption data), [Bono et al., arXiv:2511.13860](https://arxiv.org/abs/2511.13860) (randomized controlled trial of AI-assisted phishing triage: human reviewers under-catch the assistant's false negatives — the basis of the oversampling rule), Gartner's evaluation guidance on investigation quality over alert volume.
*   **Empirical anchors, vendor-published and indicative only:** [RunReveal](https://blog.runreveal.com/ai-soc-investigation-cost-token-pricing/) (per-alert token cost), [Elastic Security Labs](https://www.elastic.co/security-labs/alert-triage-agentic-soc-elastic-workflows) (deterministic-first cost architecture), [SecurityWeek](https://www.securityweek.com/the-ai-token-costs-that-can-break-cybersecurity/) (token tiering), managed-detection per-endpoint pricing aggregates.
