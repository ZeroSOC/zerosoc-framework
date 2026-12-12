---
title: Email Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Email
required_data_sources:
  - Email gateway / secure email gateway
  - Mailbox audit logs
  - Email detonation / sandbox
  - User-reported phishing mailbox
  - Identity provider sign-in logs
status: draft
---

# Email Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Email** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| User-reported phishing | Email gateway / user report | Initial Access | T1566 (Phishing) | IC-01 (Phishing / Social Engineering), IC-02 (Business Email Compromise) |
| Malicious attachment / URL delivered | Email gateway / sandbox | Initial Access | T1566.001 (Spearphishing Attachment), T1566.002 (Spearphishing Link), T1204 (User Execution) | IC-01 (Phishing / Social Engineering), IC-05 (Commodity Malware / Loader) |
| Inbox forwarding / redirect or hide rule | Mailbox audit | Collection | T1114 (Email Collection), T1564 (Hide Artifacts) | IC-02 (Business Email Compromise) |
| BEC impersonation / display-name spoof | Email gateway | Initial Access | T1656 (Impersonation), T1566 (Phishing) | IC-02 (Business Email Compromise), IC-01 (Phishing / Social Engineering) |

## Common checks

Checks 1, 2 and 4 apply to the alert types about a message; check 3, to every alert type whose message or change comes from an account of the organization.

1. **Sender authentication and domain.** Does the message pass sender authentication aligned with its From domain, and is that domain a lookalike of the organization's or a known counterpart's domain? → `Malicious (Medium)` on a lookalike, or on a message claiming the organization's own domain that fails authentication; `Malicious (Low)` on failed authentication from another domain, which misconfigured senders cause too; `Benign (Low)` on aligned authentication from an established domain, which a compromised account passes too.
2. **Sender history.** Has the organization corresponded with this sender address before, and does the reply address match it? → `Malicious (Medium)` when a known contact's name arrives from an address absent from prior correspondence, or the reply address points to an unrelated domain; `Malicious (Low)` on a first-time sender alone; `Benign (Low)` on an established history, which a compromised counterpart and a hijacked thread have too.
3. **Session origin.** Did the message or the change come from the usual device and network of the account behind it (the sender's or the mailbox owner's), through its usual sign-in or client? → `Malicious (Medium)` when it comes from hosting or anonymizing infrastructure, follows a risky sign-in, or uses a scripting or API client the account has not used before; `Benign (Low)` when it is the usual device and network.
4. **Link rendering.** Rendered in an isolated sandbox, where does each link lead, one in a QR code or behind a file-sharing page included? → `Malicious (High)` on a credential-harvesting page or a payload; `Benign (Low)` on a legitimate destination, since evasive pages render clean too.

## Per-Alert Triage

### User-reported phishing

- **Enrich entities:** [Email message](../99-Shared/sub_enrichment_email_message.md), [Network observable](../99-Shared/sub_enrichment_network.md) (sender domain, URLs), [User](../99-Shared/sub_enrichment_identity.md) (reporter and recipient).
- **Checks:**
  1. **Content intent.** Does the message solicit credentials, payment or urgent action, or is it unsolicited but harmless (marketing, a newsletter)? → `Malicious (Medium)` on a lure that induces action; `Benign (Medium)` on graymail with no ask.
  2. **Simulation.** Do the message's sender and links match a recorded phishing-awareness simulation? → `Benign (High)` when they match; context when a simulation is running but does not match.
  3. **Other reports.** Did other users report the same message? → `Malicious (Medium)` when several did.
- **False Positive conditions:** unwanted marketing or graymail reported as phishing; a mistaken report on a legitimate internal or vendor email.
- **Candidate Incident Category(ies):** IC-01 (Phishing / Social Engineering); IC-02 (Business Email Compromise) when the lure impersonates a business counterpart to obtain payment.

### Malicious attachment / URL delivered

- **Enrich entities:** [Email message](../99-Shared/sub_enrichment_email_message.md), [Network observable](../99-Shared/sub_enrichment_network.md) (URL/domain), [File](../99-Shared/sub_enrichment_artifact.md) (attachment hash), [User](../99-Shared/sub_enrichment_identity.md) (recipient).
- **Checks:**
  1. **Attachment type.** What type of file is the attachment, by its content? → `Malicious (Medium)` on a disk image, shortcut, script, HTML or SVG file, or an executable disguised as a document, from an external sender; `Malicious (Low)` on a password-protected archive or a macro document, which banks and accountants send; `Benign (Low)` on an ordinary document with no active content.
- **False Positive conditions:** a sandbox false positive on a safe file or link; a legitimate vendor document flagged by heuristics (a signed macro template); a URL reputation lookup flagging a link shortener or a shared-hosting domain.
- **Candidate Incident Category(ies):** IC-01 (Phishing / Social Engineering); IC-05 (Commodity Malware / Loader) when the payload executes.

### Inbox forwarding / redirect or hide rule

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (mailbox owner), [Network observable](../99-Shared/sub_enrichment_network.md) (forwarding destination domain, if external).
- **Checks:**
  1. **Forwarding destination.** Where does the rule forward or redirect mail? → `Malicious (Medium)` on an external, personal or lookalike address; `Benign (Low)` on an internal address.
  2. **Concealment behavior.** Does the rule hide or delete matching mail (auto-delete, move to a folder, mark as read), and on which terms? → `Malicious (High)` on hiding keyed on payment, invoice or security-warning terms or a counterpart's name, with or without forwarding; `Malicious (Medium)` on moving all mail to a folder the user does not use; `Benign (Low)` on a plain forward with no hiding.
- **False Positive conditions:** an internal shared mailbox or an alias domain classified as external by a parsing error; an out-of-office or delegation setting misread as a rule.
- **Candidate Incident Category(ies):** IC-02 (Business Email Compromise).

### BEC impersonation / display-name spoof

- **Enrich entities:** [Email message](../99-Shared/sub_enrichment_email_message.md), [Network observable](../99-Shared/sub_enrichment_network.md) (sender domain), [User](../99-Shared/sub_enrichment_identity.md) (impersonated party and recipient).
- **Checks:**
  1. **Request type.** Does the message request a wire transfer, a gift-card purchase, a payroll or banking-detail change, or an urgent confidential action? → `Malicious (Medium)` on these canonical asks; context when nothing is requested yet, since BEC often opens with a request-free availability probe.
  2. **Thread continuity.** Does the message continue a real thread from a different or lookalike address? → `Malicious (High)` when it does.
- **False Positive conditions:** a legitimate sender who is a namesake of an executive; a rule matching on common first names; a mailing list or ticketing system rewriting the display name.
- **Candidate Incident Category(ies):** IC-02 (Business Email Compromise); IC-01 (Phishing / Social Engineering) when the lure seeks credentials rather than payment.
