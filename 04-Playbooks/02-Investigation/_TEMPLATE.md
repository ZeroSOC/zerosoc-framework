---
title: NN-<Incident Category Name> Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-NN
mitre_ttps:
  - TXXXX   # <technique name>
default_severity: Medium
required_data_sources:
  - <telemetry source>
status: draft
---

# NN-<Incident Category Name> Investigation

<Optional: one or two sentences on what sets this category apart for the investigation.>

## Hypotheses

* **Malicious:** <the adversary narrative this category represents>
* **Benign:** <the authorized activity that produces the same alerts, naming the records that would explain it: a change an approved ticket or maintenance window covers on this system, a scheduled job, an authorized test>

## Validation queries

Only what the triage checks of the alert types that pivot to this category, and the common checks, do not ask.

* *Query 1:* <question> → `Malicious (High)` if <result>; `Benign (Low)` if <result>.
* *Query 2:* <question> → `Malicious (Medium)` if <result>; context otherwise.

**Re-classification pivots:** <adjacent categories this investigation commonly re-classifies to, and the evidence that moves it>.

## Completion Criteria & Critical Failures

**Complete when:** <category-specific conditions>.

**Critical failures:** <a close with Query N unanswered; other outcomes specific to this category>.

## Hunting Pivots

* <one to three hunt hypotheses linking this category to a fleet-wide sweep>

## References

* <technique references; related playbooks; source standards>
