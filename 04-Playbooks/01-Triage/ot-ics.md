---
title: OT/ICS Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: OT/ICS
required_data_sources:
  - OT / ICS intrusion detection (IDS)
  - Process historian
  - Engineering-workstation / HMI endpoint telemetry
status: draft
---

# OT/ICS Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **OT/ICS** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| Unauthorized controller / PLC command or logic change | OT IDS / historian | Impair Process Control | T0855 (Unauthorized Command Message), T0831 (Manipulation of Control) | IC-14 (OT/ICS Attack) |
| Industrial-protocol anomaly | OT IDS | Collection | T0801 (Monitor Process State), T0830 (Adversary-in-the-Middle) | IC-14 (OT/ICS Attack) |
| Engineering-workstation / HMI compromise | OT IDS / EDR | Lateral Movement | T0866 (Exploitation of Remote Services), T0822 (External Remote Services) | IC-14 (OT/ICS Attack), IC-08 (Infrastructure Compromise) |

## Common checks

1. **IT-to-OT path.** Which path did the activity take into the OT network? → `Benign (Medium)` through the sanctioned jump host or remote-access broker in the demilitarized zone, with multi-factor authentication; `Malicious (High)` when it crossed directly from the IT network or the internet, through a dual-homed host, through a remote-access tool relaying over the internet, or by exploiting a remote service.
2. **IT-side precursor.** Did the account or source host show credential theft, malware or lateral movement on the IT side before the activity? → `Malicious (High)` on a traced IT-to-OT pivot; context when none is found. An IT alert already in the Case counts as that alert.
3. **Process effect.** Did a process variable leave its normal band, or an alarm or trip fire, after the activity? → `Malicious (Medium)` when it did; context when no effect is visible, since replayed values can hide one.

## Per-Alert Triage

### Unauthorized controller / PLC command or logic change

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (the controller and the issuing workstation), [User](../99-Shared/sub_enrichment_identity.md) (the issuing engineer or workstation account), [File](../99-Shared/sub_enrichment_artifact.md) (the controller logic file, if a program change).
- **Checks:**
  1. **Change content.** What changed: a logic download, a setpoint write, a mode change (run, stop, program), a firmware push? → `Malicious (High)` when the logic adds hooks on inputs, outputs or timers or disables a trip, or the firmware matches no image the controller's maker released; `Malicious (Medium)` when a controller running the process was put in stop or its outputs forced, a setpoint was written outside the process's engineered operating range, or the logic differs from the stored baseline; `Benign (Medium)` when the downloaded logic matches the approved version in the engineering repository.
  2. **Process-safety relevance.** Does the change touch a safety-critical setpoint, an interlock or a safety-instrumented function? → context: a safety-relevant change raises the Case severity whatever explains it.
  3. **Command path.** Did the write come through the engineering software's own session? → `Malicious (High)` when it came as a raw protocol write the engineering software does not issue; context otherwise.
- **False Positive conditions:** a baseline learned before a plant change flagging a periodic write the supervisory system performs by design; a parser reading a read request as a write; a diagnostic or keepalive message classified as a command; the passive monitoring tool's own inventory queries.
- **Candidate Incident Category(ies):** IC-14 (OT/ICS Attack).

### Industrial-protocol anomaly

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (the source and target controllers), [Network observable](../99-Shared/sub_enrichment_network.md) (the industrial-protocol session, if IP-routable).
- **Checks:**
  1. **Function codes.** Which function codes did the session use? → `Malicious (Medium)` on rare or diagnostic codes outside routine operation: force outputs, write multiple registers, restart, clear memory, firmware; `Benign (Low)` on the reads and writes this process normally uses.
  2. **Traffic pattern.** What does the session look like? → `Malicious (High)` on sequential sweeps of unit identifiers, registers or addresses, or one new source polling many controllers; `Malicious (Medium)` on adversary-in-the-middle signs: a new hardware address answering for the controller or the master, duplicated or delayed responses; `Benign (Low)` on a changed poll cycle from a known source.
- **False Positive conditions:** a baseline learned before a plant change, such as a new poller or a new register set, and not relearned; a parser mis-decoding a vendor-extended function code; the OT security tool's own asset-discovery probe; a retransmission storm from a faulty link classified as protocol anomaly.
- **Candidate Incident Category(ies):** IC-14 (OT/ICS Attack).

### Engineering-workstation / HMI compromise

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (the engineering workstation or HMI), [User](../99-Shared/sub_enrichment_identity.md) (the logged-on account), [File](../99-Shared/sub_enrichment_artifact.md) (any dropped tooling), [Process](../99-Shared/sub_enrichment_artifact.md) (processes launched in the session), [Network observable](../99-Shared/sub_enrichment_network.md) (the remote-access source).
- **Checks:**
  1. **Controller interaction.** Did the session write to controllers or download logic? → `Malicious (Medium)` when it reached controllers this workstation does not normally program; context otherwise.
  2. **Host artifacts.** Was ICS-specific tooling dropped, or removable media introduced? → `Malicious (High)` on ICS-specific tooling; context on removable media.
- **False Positive conditions:** the endpoint detection flagging the engineering software's own behaviour, such as polling controllers or loading vendor libraries, as compromise; a detection firing on every remote session or on routine administration through the sanctioned broker; an allowlist not updated after the remote-support tool was upgraded.
- **Candidate Incident Category(ies):** IC-14 (OT/ICS Attack); IC-08 (Infrastructure Compromise) when the compromise stops at the workstation without controller interaction.
