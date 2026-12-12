---
title: 02-Business Email Compromise (BEC) Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-02
status: draft
---

# 02-Business Email Compromise (BEC) Response

The response runs on two tracks: the mailbox and the money.

## Containment

* Disable the forwarding and redirection rules the attacker created (reversed by re-enabling them).
* Ask finance to hold every pending payment to the changed details and freeze the disputed payment instruction (reversed by releasing the hold).

## Eradication

* Delete the forwarding, redirection, hiding and delegation rules the attacker created.
* Request the takedown of the lookalike domain from its registrar.

## Recovery

* With finance, recall every transfer made under the impersonation.
* Tell the deceived counterparties through a contact already on record.

## Completion Criteria & Critical Failures

**Complete when:** every payment made under the impersonation is held or recalled, and every deceived counterparty is told.

**Critical failures:** a confirmed payment-redirection message with no hold or recall in the Case timeline.

## References

* [02-BEC Investigation](../02-Investigation/02-bec.md).
