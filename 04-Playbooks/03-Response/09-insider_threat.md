---
title: 09-Insider Threat & Privilege Misuse Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-09
status: draft
---

# 09-Insider Threat & Privilege Misuse Response

HR and Legal direct every action visible to the subject; the executor supplies the evidence record.

## Containment

* Before any action visible to the subject, preserve the evidence; where the subject holds administrative access, first the logs and audit trails the subject could alter.
* Restrict the egress channels involved with controls the subject does not see: block the personal-cloud destination, disable writes to removable media, hold outbound mail to the personal address (reversed by removing the rules).
* End the subject's sessions or disable the identity while data is leaving; otherwise only at the time HR and Legal direct (reversed by re-enabling it).

## Eradication

* Revoke access, recover the devices and the exfiltrated data (deletion from the personal cloud account, return of removable media), interview, suspend and notify only as HR and Legal direct.

## Recovery

* Lift the egress restrictions and the identity actions at the time HR and Legal direct.
* Review the entitlements on the affected data stores and fix the entitlement, joiner-mover-leaver or offboarding process that allowed the misuse.

## Completion Criteria & Critical Failures

**Complete when:** every action visible to the subject is recorded with the HR and Legal direction it was taken under.

**Critical failures:** an action visible to the subject taken without HR and Legal direction, except ending the sessions or disabling the identity while data is leaving, which is reported to HR and Legal at once.

## References

* [IC-09 Investigation](../02-Investigation/09-insider_threat.md); [Incident Response](../../03-Processes/03-response.md).
