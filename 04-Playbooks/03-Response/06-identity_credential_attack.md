---
title: 06-Identity & Credential Attack Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-06
status: draft
---

# 06-Identity & Credential Attack Response

## Containment

* Block the attack's source addresses in the identity provider's access policy (reversed by removing the rule).
* For a spray in progress, require MFA or a compliant device of the targeted identities (reversed by restoring the policy). Applied to many identities, it is one action on all of them.

## Eradication

* Remove the MFA methods and device registrations the attacker registered, and require MFA re-registration with the password reset of each identity taken over.
* Revert the attacker's change to the identity provider's configuration: a federation trust, an access policy, tenant-wide MFA settings — **requires approval**.
* After a dump of the domain's account database, reset the domain's ticket-signing account twice — **requires approval**.

## Recovery

* Restore access through a verified out-of-band channel, never the one the attack used.

## Completion Criteria & Critical Failures

**Complete when:** no change the attacker made to the identity provider's configuration stands.

**Critical failures:** access restored through the channel the attack used.

## References

* [IC-06 Investigation](../02-Investigation/06-identity_credential_attack.md); [Incident Response](../../03-Processes/03-response.md).
