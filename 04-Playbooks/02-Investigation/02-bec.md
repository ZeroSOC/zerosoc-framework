---
title: 02-Business Email Compromise (BEC) Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-02
mitre_ttps:
  - T1078       # Valid Accounts
  - T1114       # Email Collection
  - T1564.008   # Email Hiding Rules
default_severity: High
required_data_sources:
  - Identity provider sign-in logs
  - Mailbox audit logs
  - Email gateway logs
  - CASB / access-policy logs
status: draft
---

# 02-Business Email Compromise (BEC) Investigation

BEC is an objective category: the mailbox, taken over or impersonated from a lookalike domain, is the instrument, and the payment or the data is the target. The investigation establishes both halves.

## Hypotheses

* **Malicious:** an attacker holds the credentials or a session of a business mailbox, or a lookalike of it, watches its mail, hides it with rules, and impersonates the owner to redirect funds or data.
* **Benign:** a forwarding or delegation the owner requested by ticket; travel a record covers; a payment-detail change the counterparty confirmed through a contact already on record.

## Validation queries

* *Query 1:* Did the mailbox, or a lookalike domain, send finance staff, customers or suppliers changed bank details, a new invoice or an urgent payment instruction, and was any payment made against them ([Email message](../99-Shared/sub_enrichment_email_message.md))? → `Malicious (High)` on a payment-redirection message; context when none exists yet.

**Re-classification pivots:** no use of the mailbox beyond the lure → [IC-01 (Phishing / Social Engineering)](01-phishing.md); the identity or session taken and used with no fraud attempted → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); mailbox or file access at scale with no redirection of funds → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md).

## Completion Criteria & Critical Failures

**Complete when:** every payment instruction sent, every payment made against one, and every counterparty that received one are recorded.

**Critical failures:** a close with Query 1 unanswered.

## Hunting Pivots

* Sweep all mailboxes for rules created in the last 30 days that forward externally or hide mail matching finance, invoice or payment terms.
* Sweep outbound mail for changed bank details, and registration feeds for lookalikes of the organization's and its suppliers' domains registered in the last 90 days.

## References

* MITRE ATT&CK: T1078, T1114, T1564.008; NIST SP 800-61 Rev. 3.
* [Identity enrichment](../99-Shared/sub_enrichment_identity.md); [Email message enrichment](../99-Shared/sub_enrichment_email_message.md); [02-BEC Response](../03-Response/02-bec.md).
