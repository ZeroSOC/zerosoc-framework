---
title: 13-Destructive / Wiper Attack Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-13
status: draft
---

# 13-Destructive / Wiper Attack Response

The backups are protected before anything else: a destructive actor who reaches them leaves nothing to restore from.

## Containment

* Sever replication from the affected zones to the backups (reversed by re-enabling it).
* Stop the abused deployment mechanism: unlink the group policy object, pause the deployment jobs, end the management-plane session (reversed by re-linking or resuming them).

## Eradication

* Where a domain-wide mechanism pushed the destructive binary, rotate every domain credential, the ticket-granting key twice included — **requires approval**.
* Remove the deployment objects the threat actor created (policies, packages, jobs) and the staged, untriggered payloads across the fleet.

## Recovery

* Restore in the priority order of the business-continuity and disaster-recovery plan, from offline or immutable backups.

## Completion Criteria & Critical Failures

**Complete when:** every wiped system is rebuilt or restored, and the deployment mechanism runs under credentials the threat actor never held.

**Critical failures:** a restore from a backup not verified free of the destructive artifact.

## References

* [IC-13 Investigation](../02-Investigation/13-destructive_wiper.md); [Incident Response](../../03-Processes/03-response.md).
