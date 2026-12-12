---
title: 04-Denial of Service Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-04
status: draft
---

# 04-Denial of Service Response

There is no host, payload or account to remediate: containment absorbs or sheds the traffic, eradication outlasts the attacker and closes the abused vector.

## Containment

* Apply rate limits and WAF and CDN filtering rules against the flood signature (reversed by removing them).
* Activate the scrubbing or anycast mitigation of the DDoS-mitigation provider for floods beyond local capacity (reversed by deactivating it). A routing change or upstream filtering that covers a whole prefix acts on everything the prefix carries.
* Fail over to alternate capacity (reversed by failing back). Replacing a service with a maintenance page stops it: its availability requirement decides the impact.

## Eradication

* Sustain the upstream filtering for the duration of the attack.
* Harden, authenticate, cache or throttle the expensive endpoint the flood targeted, and fix the capacity weakness the attack exposed.
* Preserve an extortion demand as evidence and route it through the organization's external-communications channel.

## Recovery

* Feed a capacity and response postmortem to [Post-Incident Activity](../../03-Processes/04-post_incident_activity.md).

## Completion Criteria & Critical Failures

**Complete when:** the duration of the impact against the service's availability objective is recorded, for the regulatory notification, and the postmortem is fed back.

**Critical failures:** an extortion demand not preserved; a ransom paid without executive authorization under legal counsel.

## References

* [IC-04 Investigation](../02-Investigation/04-dos.md); [Incident Response](../../03-Processes/03-response.md).
