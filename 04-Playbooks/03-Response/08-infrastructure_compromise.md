---
title: 08-Infrastructure Compromise Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-08
status: draft
---

# 08-Infrastructure Compromise Response

## Containment

* Cut the external management interfaces and restrict the management plane to the jump host or the management network (reversed by restoring the interfaces); the system keeps serving.
* Take an edge device out of path or offline (reversed by returning it to path): everything behind it decides the impact.
* Isolate the management network segment or change its routing (reversed by restoring the routing).

## Eradication

* Reflash an edge device with the vendor's known-good firmware and restore its golden configuration.
* Revert the trusts, authentication modules, hypervisor administrators, host keys, backup jobs and retention the threat actor changed.
* Rotate every secret, key and certificate the system held. On identity infrastructure, rotate the ticket-granting key twice, which invalidates every ticket in the domain — **requires approval**.

## Recovery

* Reintroduce the system in stages, diffing its configuration against the golden baseline and checking its firmware or image integrity before each stage.
* Enforce out-of-band management and administrative tiering before reopening any external management interface that must stay.
* Where the system was enrolled as relay infrastructure, notify the upstream provider and, where policy requires, law enforcement through the organization's external-communications channel ([Detection & Analysis §3.2](../../03-Processes/02-detection_and_analysis.md#32-stakeholder--regulatory-notification)).

## Completion Criteria & Critical Failures

**Complete when:** every secret, key and certificate the system held is rotated.

**Critical failures:** reflashing or rebuilding before the exploited vulnerability is patched and the compromised credentials rotated, so the foothold returns through the same door.

## References

* [IC-08 Investigation](../02-Investigation/08-infrastructure_compromise.md); [Incident Response](../../03-Processes/03-response.md).
