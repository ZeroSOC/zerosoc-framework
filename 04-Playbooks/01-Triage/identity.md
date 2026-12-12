---
title: Identity Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Identity
required_data_sources:
  - Identity provider sign-in logs
  - CASB / access-policy evaluation logs
  - Directory audit logs
status: draft
---

# Identity Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Identity** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| Impossible-travel / anomalous sign-in | IdP / CASB | Initial Access | T1078 (Valid Accounts) | IC-06 (Identity & Credential Attack), IC-02 (Business Email Compromise) |
| Brute force / password spray | IdP | Credential Access | T1110 (Brute Force) | IC-06 (Identity & Credential Attack) |
| MFA fatigue / push bombing | IdP | Credential Access | T1621 (Multi-Factor Authentication Request Generation) | IC-06 (Identity & Credential Attack) |
| Legacy-auth sign-in | IdP | Initial Access | T1078 (Valid Accounts) | IC-06 (Identity & Credential Attack), IC-02 (Business Email Compromise) |
| OAuth app consent / token-session theft | IdP / CASB | Persistence | T1528 (Steal Application Access Token), T1550.001 (Application Access Token) | IC-06 (Identity & Credential Attack), IC-02 (Business Email Compromise) |
| Privileged role / group grant | IdP | Privilege Escalation | T1098 (Account Manipulation) | IC-06 (Identity & Credential Attack), IC-09 (Insider Threat & Privilege Misuse) |

## Common checks

These checks apply to every alert type; check 2, to a brute force or password spray only when an attempt succeeded.

1. **Session origin.** Did the activity come from the account's usual device and network, through its usual sign-in or client? → `Malicious (Medium)` when it comes from hosting or anonymizing infrastructure, follows a risky sign-in, or uses a scripting or API client the account has not used before; `Benign (Low)` when it is the usual device and network, or a recorded corporate egress.
2. **Recent changes.** Was a password, authenticator or recovery method reset or registered on the account in the days before the alert, and from where? → `Malicious (High)` when it was registered from the alert's session or source; `Malicious (Medium)` when a reset is followed by the alert's sign-in from an unfamiliar source; context otherwise.

## Per-Alert Triage

### Impossible-travel / anomalous sign-in

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP).
- **Checks:**
  1. **Access policy and device compliance.** Did the sign-in pass or fail the identity provider's access policy, and was the device managed and compliant? → `Malicious (Medium)` when the password was accepted and the access policy blocked the session; `Malicious (Low)` when the device is unmanaged; `Benign (Low)` when a managed, compliant device passed the policy.
  2. **Travel record.** Does a travel record or calendar entry place the user at the sign-in location? → `Benign (High)` when it does; context when none does.
- **False Positive conditions:** corporate VPN or proxy egress producing geo-velocity artifacts; a cloud-hosted mail or sync client signing in on the user's behalf from the provider's region; an IP-geolocation error placing a mobile-carrier address in the wrong country; legitimate travel or roaming.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-02 (Business Email Compromise) when the account is a mailbox user and the sign-in is followed by mail access.

### Brute force / password spray

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP).
- **Checks:**
  1. **Failure pattern.** Are failures concentrated on one account (brute force) or spread thin across many accounts from one or few sources (spray)? → `Malicious (Medium)` when the shape is a spray — one attempt per account across many accounts — or a sustained brute force on one account from an external source; `Benign (Medium)` when failures repeat against one service account from the same client at machine-regular intervals, the shape of broken automation.
  2. **Outcome.** Did any attempt succeed? → `Malicious (High)` when a sign-in succeeded from an attempting source, especially on an account that failed earlier in the same campaign; context when every attempt failed and lockout held.
- **False Positive conditions:** broken automation or a misconfigured service account retrying a stale credential; a lockout storm from a single legitimate application hammering the identity provider; a threshold counting many users behind one NAT egress as a single attacking source.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack).

### MFA fatigue / push bombing

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md), [Network observable](../99-Shared/sub_enrichment_network.md).
- **Checks:**
  1. **Prompt volume and timing.** How many push prompts fired in how short a window, and from how many distinct sign-in attempts? → `Malicious (Medium)` on a rapid burst of prompts from distinct sign-in attempts; `Benign (Low)` when a handful of prompts repeat from one sign-in attempt at retry-sized intervals.
  2. **Requesting source.** Do the sign-in attempts behind the prompts come from the user's own client? → `Malicious (High)` when another device or network drives the prompts: someone else holds the password; `Benign (High)` when every attempt traces to the user's enrolled device on its usual network: the retries are the user's own.
  3. **Eventual response.** Did the user approve, deny or ignore? → `Malicious (High)` when an approval followed repeated denials from an unfamiliar source; `Malicious (Medium)` when an approval came from an unfamiliar source without prior denials; context when every prompt was denied or ignored.
- **False Positive conditions:** the user's own client retrying a genuinely failing prompt (network issue, app bug); a detection counting the re-sent prompts of a single sign-in attempt as separate attempts; a user enrolling a new authenticator and triggering prompts during setup.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack).

### Legacy-auth sign-in

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md), [Network observable](../99-Shared/sub_enrichment_network.md).
- **Checks:**
  1. **Client identification.** Does the client or user-agent name a known legacy application (an old mail client, a printer or scanner integration)? → `Malicious (Medium)` when it is a scripted or attack-tool agent; `Malicious (Low)` when it is unidentifiable; `Benign (Low)` when it names a known legacy application.
  2. **Credential validity on a blocked attempt.** When the identity provider rejected the attempt on protocol grounds, was the password correct? → `Malicious (Medium)` when the password was accepted and only the protocol block stopped the session — whoever tried holds a valid credential; context when the password was wrong.
- **False Positive conditions:** a parser classifying a modern client as a legacy protocol on a malformed user-agent.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-02 (Business Email Compromise) when the legacy protocol is a mail protocol.

### OAuth app consent / token-session theft

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md), [Network observable](../99-Shared/sub_enrichment_network.md).
- **Checks:**
  1. **App provenance and scope.** Is the application publisher-verified, and does the requested scope (mail read, files, offline access) exceed what the app plausibly needs? → `Malicious (Medium)` on broad scopes from an unverified publisher — the consent-phishing pattern; `Benign (Low)` when the publisher is verified and the scopes fit the app's stated function.
  2. **Token use.** Was the token used from the device it was issued to? → `Malicious (High)` when another device used it: adversary-in-the-middle token theft; context when only the address changed within the user's usual carrier or network. A sanctioned app explains a consent and says nothing about who holds a token.
- **False Positive conditions:** a rule that flags every consent regardless of publisher verification and scope, with no allowlist; a token-replay detection triggered by a client that legitimately refreshes its token from a changed network (a phone moving between networks).
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-02 (Business Email Compromise) when mail scopes are granted or mail is collected.

### Privileged role / group grant

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (grantor and grantee), [Network observable](../99-Shared/sub_enrichment_network.md) (source of the grant call).
- **Checks:**
  1. **Grant path.** Which path made the grant? → `Malicious (Low)` when a direct call bypassed the access-management workflow.
  2. **Grantee.** Is the grantee dormant, recently created or external? → `Malicious (Medium)` when it is; `Benign (Low)` when it is an established, active account.
- **False Positive conditions:** a rule that fires on the renewal or re-evaluation of an existing eligible assignment as if it were a new grant; a group the rule lists as privileged that no longer carries privileges; a detection firing on the cloud provider's own provisioning or maintenance of the tenant, as the source's records show.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-09 (Insider Threat & Privilege Misuse) when the grantor is a legitimate administrator acting outside process.
