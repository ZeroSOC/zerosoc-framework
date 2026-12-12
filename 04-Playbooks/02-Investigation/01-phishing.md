---
title: 01-Phishing / Social Engineering Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-01
mitre_ttps:
  - T1566.001   # Phishing: Spearphishing Attachment
  - T1566.002   # Phishing: Spearphishing Link
  - T1204        # User Execution
  - T1598        # Phishing for Information
default_severity: Medium
required_data_sources:
  - Email gateway / sandbox
  - Mailbox audit logs
  - Proxy / DNS logs
  - Identity provider sign-in logs
  - EDR
status: draft
---

# 01-Phishing / Social Engineering Investigation

Phishing is usually an entry vector: the lure buys a click, a credential or an execution, and the payoff lands elsewhere. The investigation follows every recipient downstream.

## Hypotheses

* **Malicious:** a campaign is delivering credential-harvesting links or weaponized attachments, and one or more recipients interacted with it.
* **Benign:** graymail, a legitimate message reported by mistake, or a phishing-awareness simulation the simulation platform records with this sender and payload.

## Validation queries

* *Query 1:* Which recipients clicked a link, submitted data to the page or opened the attachment, by proxy, DNS and endpoint telemetry? → `Malicious (High)` on a submission to a harvesting page or an execution; context when no recipient interacted or the gateway held the message: it decides reach and impact.

**Re-classification pivots:** credentials submitted and then used (a sign-in, a new mail rule, authenticator or consent on the account) → [IC-06 (Identity & Credential Attack)](06-identity_credential_attack.md); a fraud attempted through the mailbox → [IC-02 (Business Email Compromise)](02-bec.md); a payload executed → [IC-05 (Commodity Malware / Loader)](05-commodity_malware.md).

## Completion Criteria & Critical Failures

**Complete when:** every mailbox that received the message cluster is enumerated, and each recipient's interaction (none, clicked, submitted, executed) is recorded.

**Critical failures:** a close with Query 1 unanswered for any recipient.

## Hunting Pivots

* Sweep all mailboxes for rules created in the last 7 days that forward or delete mail matching security or finance terms.

## References

* MITRE ATT&CK: T1566.001, T1566.002, T1204, T1598; NIST SP 800-61 Rev. 3.
* [Email message enrichment](../99-Shared/sub_enrichment_email_message.md); [01-Phishing Response](../03-Response/01-phishing.md).
