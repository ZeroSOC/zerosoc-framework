---
title: Cloud Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Cloud
required_data_sources:
  - Cloud control-plane audit logs
  - Cloud data-plane access logs
  - Identity provider sign-in logs
  - Network flow or workload runtime telemetry
  - Cloud Security Posture Management (CSPM)
  - CASB / SaaS discovery
  - Cloud billing / cost telemetry
status: draft
---

# Cloud Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Cloud** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| Suspicious IAM policy / role change | Cloud audit logs | Privilege Escalation | T1078.004 (Cloud Accounts), T1098.003 (Additional Cloud Roles) | IC-06 (Identity & Credential Attack), IC-09 (Insider Threat & Privilege Misuse) |
| Resource hijacking / cryptomining | Cloud audit / billing | Impact | T1496 (Resource Hijacking) | IC-12 (Resource Hijacking / Cryptojacking) |
| Cloud storage anomalous access | Cloud audit / CASB | Exfiltration | T1530 (Data from Cloud Storage) | IC-11 (Data Breach / Exfiltration) |
| Logging / guardrail disabled | Cloud audit logs | Defense Evasion | T1562.008 (Disable or Modify Cloud Logs) | IC-09 (Insider Threat & Privilege Misuse), IC-05 (Commodity Malware / Loader) |
| New principal / access-key creation | Cloud audit logs | Persistence | T1136.003 (Cloud Account) | IC-06 (Identity & Credential Attack), IC-09 (Insider Threat & Privilege Misuse) |
| Public exposure of a resource | Cloud posture / CSPM | Initial Access | T1190 (Exploit Public-Facing Application) | IC-07 (Web App Exploitation), IC-11 (Data Breach / Exfiltration) |
| Unsanctioned SaaS app usage (Shadow IT / Shadow AI discovery) | CASB / SaaS discovery | Exfiltration | T1567 (Exfiltration Over Web Service) | IC-09 (Insider Threat & Privilege Misuse), IC-11 (Data Breach / Exfiltration) |

## Common checks

These checks apply to every alert type of this domain except Unsanctioned SaaS app usage.

1. **Session origin.** Did the activity come from the calling principal's usual device and network, through its usual sign-in or client? → `Malicious (High)` when a workload's credential is used outside the compute it is bound to; `Malicious (Medium)` when it comes from hosting or anonymizing infrastructure, follows a risky sign-in, or uses a scripting or API client the principal has not used before; `Benign (Low)` when it is the usual device and network, or the workload's own compute.
2. **Actor's credential.** Was the calling principal's credential exposed or changed just before: a key reported leaked, or a key created minutes before the call? → `Malicious (High)`; context otherwise.

## Per-Alert Triage

### Suspicious IAM policy / role change

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (principal), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP).
- **Checks:**
  1. **Pipeline provenance.** Was the change made by a direct call where the Knowledge Base records that IAM changes go only through the pipeline? → `Malicious (Low)`; context otherwise.
  2. **Privilege delta.** Does the change grant broad or wildcard permissions (`*:*`, administrator-equivalent roles)? → `Malicious (Medium)` on a large privilege jump; `Benign (Low)` on a scoped addition.
- **False Positive conditions:** a write that grants or removes no permission (a tag, a description); a detection firing on an idempotent re-apply that changes nothing.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-09 (Insider Threat & Privilege Misuse) when a legitimate administrator acts outside process.

### Resource hijacking / cryptomining

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (cloud resource/instance), [User](../99-Shared/sub_enrichment_identity.md) (provisioning principal).
- **Checks:**
  1. **Workload signature.** Does the instance show mining-pool connections, known miner process or binary names, or sustained near-100% CPU/GPU with no application logic? → `Malicious (High)` on mining-pool connectivity or a miner fingerprint; `Malicious (Medium)` on sustained saturation with no application logic; `Benign (Medium)` when the processes are the workload's own (a training job, a render, a batch computation).
- **False Positive conditions:** a rule keyed on instance family (GPU) alone; a CPU-utilization heuristic firing on a batch job; autoscaling under the account's own policy.
- **Candidate Incident Category(ies):** IC-12 (Resource Hijacking / Cryptojacking).

### Cloud storage anomalous access

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (accessing principal), [Device](../99-Shared/sub_enrichment_asset.md) (storage resource), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP).
- **Checks:**
  1. **Container scope.** Do the reads span sensitive containers outside the principal's usual ones? → `Malicious (Medium)` when they span several unrelated sensitive containers; `Benign (Low)` when they stay within its usual containers.
- **False Positive conditions:** a baseline learned before a workload's legitimate growth; a rule counting the listing calls of a backup or lifecycle job; a log-replication artifact double-counting reads.
- **Candidate Incident Category(ies):** IC-11 (Data Breach / Exfiltration).

### Logging / guardrail disabled

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (principal disabling the control), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP).
- **Checks:**
  1. **Scope of impairment.** Does the change blind logging or detection broadly (an organization-wide trail, all regions, a detached guardrail policy) or narrowly (one non-critical log stream)? → `Malicious (High)` on broad impairment; `Malicious (Low)` on a narrow one. What the disabled control covered is a visibility gap from the change on.
- **False Positive conditions:** a detection firing on a log-destination rotation; a rule matching an update that only changed retention, or that enabled or strengthened logging and disabled nothing; a sink's transient delivery error reported as disabled logging; a detection firing on the cloud provider's own provisioning or maintenance of the tenant, as the source's records show.
- **Candidate Incident Category(ies):** IC-09 (Insider Threat & Privilege Misuse); IC-05 (Commodity Malware / Loader) when malware or automated tooling disables the control.

### New principal / access-key creation

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (new principal and creator), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP of first use).
- **Checks:**
  1. **Privilege at birth.** Is the new principal granted broad or administrative privileges immediately on creation? → `Malicious (Medium)` on high privilege at creation; `Benign (Low)` on a scoped starter role.
  2. **Key usage pattern.** Is a new access key used immediately from an unfamiliar IP or region? → `Malicious (High)` on rapid, geographically inconsistent first use; `Benign (Low)` when first use comes from the corporate network or the intended workload's compute.
- **False Positive conditions:** a rule flagging the service principal a managed service creates for itself, as the source's records show.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack); IC-09 (Insider Threat & Privilege Misuse) when a legitimate administrator creates it outside process.

### Public exposure of a resource

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (exposed resource), [User](../99-Shared/sub_enrichment_identity.md) (principal who changed the exposure), [Network observable](../99-Shared/sub_enrichment_network.md) (external accessors, if any).
- **Checks:**
  1. **Intent.** Do the resource's naming and environment (a production database, a secrets store) indicate it should be private? → `Malicious (Low)` on a mismatch between the resource type and its public state; `Benign (Medium)` when the resource is configured to serve public content and holds only web assets.
- **False Positive conditions:** a posture rule that judges a resource behind a private endpoint or a web application firewall as internet-reachable on its policy text alone; a scan evaluating a stale configuration snapshot; a resource reachable only by the cloud provider's own service.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation) when the exposed resource is an application; IC-11 (Data Breach / Exfiltration) when it holds data that was read.

### Unsanctioned SaaS app usage (Shadow IT / Shadow AI discovery)

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (principal), [Device](../99-Shared/sub_enrichment_asset.md) (accessing host), [Network observable](../99-Shared/sub_enrichment_network.md) (destination domain).
- **Checks:**
  1. **Content exposure.** Where DLP or CASB content inspection is available (browser upload or API post inspection), was regulated or sensitive data actually submitted into the app, or is this browsing or prompting with no sensitive content? → `Malicious (High)` when inspection confirms regulated or sensitive content submitted; `Benign (Medium)` when inspection shows no sensitive content.
  2. **Access path.** Was the app reached through the normal corporate network or proxy path, or via a personal device, a VPN bypass or a private-browsing session that evades inspection? → `Malicious (Medium)` on a concealed access path — a personal device or a VPN bypass; `Malicious (Low)` on a private-browsing session alone — common normal behaviour; `Benign (Low)` on the normal corporate path.
- **False Positive conditions:** a discovery catalog misclassifying a sanctioned app's new domain or a CDN as an unknown app; a rule flagging an app already approved but not yet synchronized to the discovery list.
- **Candidate Incident Category(ies):** IC-09 (Insider Threat & Privilege Misuse); IC-11 (Data Breach / Exfiltration) when sensitive content is confirmed submitted.
