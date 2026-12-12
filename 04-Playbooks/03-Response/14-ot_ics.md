---
title: 14-OT/ICS Attack Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-14
status: draft
---

# 14-OT/ICS Attack Response

Every action on the control side follows the plant's operating procedures and is applied with the process engineer.

## Containment

* Place a controller in manual mode, cut engineering access to it or stop it (reversed by returning it to automatic, restoring access or restarting it). The process the controller runs decides the impact, and so does it for isolating an HMI the operators need to see or control that process.

## Eradication

* Restore the controller logic, configuration and firmware from the known-good project files, under engineering supervision — **requires approval**.

## Recovery

* Restart the process in stages under the plant's procedures, with the approval of plant operations, checking the process values against the historian baselines before normal operation resumes.
* Hold a joint safety review with plant operations as input to [Post-Incident Activity](../../03-Processes/04-post_incident_activity.md).

## Completion Criteria & Critical Failures

**Complete when:** every controller the threat actor reached runs its known-good logic and the process values match the historian baselines.

**Critical failures:** controller logic restored without verification against the known-good project file; a restart without the approval of plant operations.

## References

* [IC-14 Investigation](../02-Investigation/14-ot_ics.md); [Incident Response](../../03-Processes/03-response.md).
