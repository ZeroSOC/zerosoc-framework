---
title: 06-Identity & Credential Attack Investigation
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-06
mitre_ttps:
  - T1110        # Brute Force
  - T1621         # Multi-Factor Authentication Request Generation
  - T1528         # Steal Application Access Token
  - T1550.001     # Use Alternate Authentication Material: Application Access Token
  - T1098         # Account Manipulation
  - T1556         # Modify Authentication Process
  - T1003         # OS Credential Dumping
  - T1555         # Credentials from Password Stores
default_severity: High
required_data_sources:
  - Identity provider sign-in logs
  - Directory audit logs
  - MFA logs
  - CASB / access-policy logs
  - Mailbox audit logs (pivot)
  - EDR / endpoint process telemetry
status: draft
---

# 06-Identity & Credential Attack Investigation

The investigation establishes whether the attack succeeded, on how many identities, and what the adversary planted afterwards; persistence lives in the identity plane: tokens, MFA methods, application consents, device registrations and role grants.

## Hypotheses

* **Malicious:** an adversary sprays, brute-forces, fatigues MFA, steals tokens or takes credential material from a host, and achieves account takeover with persistence in the identity plane.
* **Benign:** broken automation, or a service account whose owner rotated its password; travel or a VPN egress a travel record covers; an MFA re-registration a service-desk ticket covers; an application onboarding whose record names the application and its consent.

## Validation queries

Query 1 applies to an attack on accounts at the identity provider; Queries 2 and 3, to credentials taken from a host: LSASS memory, the SAM and SECURITY hives, `ntds.dit`, DPAPI, browser and credential-manager stores.

* *Query 1:* Did the identity provider's own configuration change in the attack window: federation or trust settings, access policies, tenant-wide MFA settings, a trusted tenant, a credential added to an application? → `Malicious (High)` when the change weakens authentication or adds a way in; `Benign (Low)` when the configuration is unchanged.
* *Query 2:* Was the dumped material moved off the host afterwards, by any process or account? → `Malicious (High)` when it was; `Benign (Low)` when the host's telemetry covers the window and shows none.
* *Query 3:* Which accounts did the dumped store hold, and did any of them authenticate after the dump, to other hosts or from sources they never used? → `Malicious (High)` when one did; `Benign (Low)` when none did over a window the telemetry covers; the list is context that sets the scope.

**Re-classification pivots:** mailbox abuse or financial fraud → [IC-02 (Business Email Compromise)](02-bec.md); data access at scale following the takeover → [IC-11 (Data Breach / Exfiltration)](11-data_breach_exfiltration.md); the identity system itself compromised, such as a federation server, a domain controller or the identity provider's configuration → [IC-08 (Infrastructure Compromise)](08-infrastructure_compromise.md). The phish that obtained the credential stays recorded as the entry path.

## Completion Criteria & Critical Failures

**Complete when:** every identity targeted and every identity taken over is enumerated; on a host, every account the dumped store held.

**Critical failures:** a close with Query 1 unanswered on an attack at the identity provider, or with Query 3 unanswered on credentials taken from a host.

## Hunting Pivots

* Sweep for MFA methods and devices registered in the last 7 days from a location or device other than the identity's usual ones.
* Sweep the application consents and application credentials granted in the last 30 days against the sanctioned-application list.

## References

* MITRE ATT&CK: T1110, T1621, T1528, T1550.001, T1098, T1556, T1003, T1555; NIST SP 800-61 Rev. 3.
* [Incident Categories](../../02-Taxonomy/incident_categories.md); [IC-06 Response](../03-Response/06-identity_credential_attack.md).
