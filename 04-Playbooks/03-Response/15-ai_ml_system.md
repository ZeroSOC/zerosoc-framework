---
title: 15-AI/ML System Attack Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-15
status: draft
---

# 15-AI/ML System Attack Response

## Containment

* Rate-limit the offending clients and tighten the input and output filters at the model gateway (reversed by lifting them).
* Constrain or suspend the attacked agent's tool permissions, or take the model endpoint offline (reversed by restoring them). The workflows that depend on them decide the impact.

## Eradication

* Reverse every action of the manipulated session: messages sent, records changed, transactions submitted. A reversal that cannot be undone or touches many records — **requires approval**.
* Roll back the production model to a pre-compromise version whose hash matches the pipeline's recorded output — **requires approval**.
* Identify the poisoned records or artifacts by lineage, purge them and retrain — **requires approval**.
* Sanitize retrieved content and tool outputs before they reach the model.

## Recovery

* Verify the restored model against the evaluation suite before it serves, and add the observed adversarial inputs to the suite.
* Tell the people whose data the outputs disclosed what was disclosed and what was done.

## Completion Criteria & Critical Failures

**Complete when:** every action of the manipulated session is reversed or recorded as irreversible.

**Critical failures:** a retrain before the poisoned records are identified and purged; a rollback to a version whose hash was not verified.

## References

* [IC-15 Investigation](../02-Investigation/15-ai_ml_system.md); [Incident Response](../../03-Processes/03-response.md).
