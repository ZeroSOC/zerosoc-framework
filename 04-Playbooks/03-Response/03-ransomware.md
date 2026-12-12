---
title: 03-Ransomware & Digital Extortion Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-03
status: draft
---

# 03-Ransomware & Digital Extortion Response

## Containment

* Protect the backups: set the repositories immutable or read-only and revoke the credentials the attacker used against them (reversed by restoring write access and issuing new credentials).

## Eradication

* Re-image the compromised hosts in preference to cleaning them — **requires approval**.
* A domain-wide credential reset, the directory's ticket-signing account included — **requires approval**.

## Recovery

* A ransom payment, or a commitment to pay, is an executive decision under legal counsel and never a playbook action; the Case records any such decision.

## Completion Criteria & Critical Failures

**Complete when:** every encrypted host and share is restored or rebuilt.

**Critical failures:** a restore from backups not verified clean and untampered; paying, or committing to pay, the ransom without executive authorization under legal counsel.

## References

* [03-Ransomware Investigation](../02-Investigation/03-ransomware.md).
