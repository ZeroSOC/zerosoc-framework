---
title: Endpoint Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Endpoint
required_data_sources:
  - EDR / endpoint process telemetry
  - Anti-virus / anti-malware
  - File-integrity monitoring
status: draft
---

# Endpoint Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Endpoint** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| Malware / loader execution | EDR / AV | Execution | T1204 (User Execution), T1059 (Command and Scripting Interpreter) | IC-05 (Commodity Malware / Loader), IC-03 (Ransomware & Digital Extortion) |
| Suspicious script / interpreter execution | EDR | Execution | T1059 (Command and Scripting Interpreter), T1218 (System Binary Proxy Execution) | IC-05 (Commodity Malware / Loader) |
| Credential dumping | EDR | Credential Access | T1003 (OS Credential Dumping) | IC-06 (Identity & Credential Attack) |
| Remote execution / lateral movement | EDR | Lateral Movement | T1021 (Remote Services), T1021.002 (SMB/Windows Admin Shares), T1047 (Windows Management Instrumentation), T1550 (Use Alternate Authentication Material), T1569.002 (Service Execution) | IC-06 (Identity & Credential Attack), IC-08 (Infrastructure Compromise), IC-03 (Ransomware & Digital Extortion) |
| Ransomware mass-encryption | EDR / file-integrity monitoring | Impact | T1486 (Data Encrypted for Impact), T1490 (Inhibit System Recovery) | IC-03 (Ransomware & Digital Extortion) |
| Security-tool / AMSI tampering | EDR | Defense Evasion | T1562.001 (Disable or Modify Tools) | IC-05 (Commodity Malware / Loader), IC-03 (Ransomware & Digital Extortion) |
| Persistence mechanism created | EDR | Persistence | T1543 (Create or Modify System Process), T1053 (Scheduled Task/Job), T1547 (Boot or Logon Autostart Execution) | IC-05 (Commodity Malware / Loader) |
| Ingress tool transfer to host | EDR | Command and Control | T1105 (Ingress Tool Transfer) | IC-05 (Commodity Malware / Loader) |
| Trusted software / updater anomalous behaviour | EDR | Initial Access | T1195.002 (Compromise Software Supply Chain), T1574.001 (DLL), T1554 (Compromise Host Software Binary) | IC-10 (Supply-Chain Compromise), IC-05 (Commodity Malware / Loader) |
| Mass file destruction / disk wipe | EDR / file-integrity monitoring | Impact | T1485 (Data Destruction), T1561 (Disk Wipe), T1490 (Inhibit System Recovery) | IC-13 (Destructive / Wiper Attack), IC-03 (Ransomware & Digital Extortion) |

## Per-Alert Triage

### Malware / loader execution

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Payload location.** Where did the file run from? → `Malicious (Medium)` when an unsigned binary ran from a temporary or shared folder (`%TEMP%`, `C:\Users\Public\`); `Benign (Low)` when it ran from a sanctioned install location; context when it was not run.
  2. **Proxy execution.** Is a signed system binary (`regsvr32`, `rundll32`, `mshta`) running code from a non-system path? → `Malicious (Low)`; `Benign (Low)` when the loaded library sits in a sanctioned install location.
- **False Positive conditions:** an antivirus or vendor test file, named as such by its threat name; a heuristic firing on signed vendor software; a detection keyed on a file name that a legitimate product also uses; a packed but legitimate installer; a threat-intelligence indicator naming a legitimate, signed tool that ran only clearly benign commands.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader); IC-03 (Ransomware & Digital Extortion) if ransomware behaviors follow.

### Suspicious script / interpreter execution

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md) ([File](../99-Shared/sub_enrichment_artifact.md) if a script artifact exists).
- **Checks:**
  1. **Command-line intent.** Is the command line encoded or obfuscated (Base64 `-enc`, string concatenation, compression)? Decode it, read the content of any script file it runs, and read both as the process's command. → `Malicious (Low)` for the obfuscation when the decoded command carries no Malicious tag of its own.
- **False Positive conditions:** a detection firing on obfuscation that a legitimate product's installer or updater uses; an encoded command that decodes to a benign vendor routine.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader).

### Credential dumping

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Access target.** What did the process read, and on what host? → context that sets the severity; the access is what fired and is not counted again: LSASS memory, the SAM and SYSTEM hives or `ntds.dit` on a domain controller expose every credential of the domain; the same read on a workstation exposes local credentials only.
  2. **Access technique.** How was it read? → `Malicious (High)` when a minidump of LSASS was written, or `comsvcs.dll MiniDump`, `procdump` or direct system calls were used; context for a routine in-process memory read.
  3. **Accessor.** What is the accessing process, and what did it do with the dump? → `Malicious (High)` when it archived or transferred the dump it wrote; `Malicious (Low)` when it is unsigned; `Benign (Low)` when it is a signed security or backup agent that reads protected memory on every host.
- **False Positive conditions:** a detection that fires on every handle to LSASS, including the EDR's own; a signed security product not yet on the detection's allowlist; the operating system's error reporting writing a crash dump of the process; a credential-manager operation by the platform itself.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack).

### Remote execution / lateral movement

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (source and target hosts), [User](../99-Shared/sub_enrichment_identity.md) (the account used), [Process](../99-Shared/sub_enrichment_artifact.md).
- **Checks:**
  1. **Mechanism.** How was access or execution achieved on the target: a service registered and started, a management interface invoked remotely, a write to an administrative share, a task created on the target? → context that sets the severity; the mechanism is what fired and is not counted again.
  2. **Authentication.** How did the account authenticate? → `Malicious (High)` when it presented a password hash, or a ticket forged or taken from another session.
  3. **Fan-out.** How many distinct targets did the source reach in the window, and how quickly? → `Malicious (Medium)` when one source reached many targets in a short window, or hosts of unrelated function; `Benign (Low)` for a single pair.
- **False Positive conditions:** a deployment, patch-management or inventory tool that reaches hosts by the same mechanisms an attacker would; a monitoring or backup agent authenticating to its targets on a schedule; a detection counting one administrative session as movement.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack) when the movement rides on stolen credential material; IC-08 (Infrastructure Compromise) when it reaches servers or domain infrastructure; IC-03 (Ransomware & Digital Extortion) when it precedes or accompanies encryption.

### Ransomware mass-encryption

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Modification pattern.** Is a single process rewriting many files across directories with rising entropy or changed extensions in a short window? → `Malicious (High)` on that fan-out pattern; `Benign (Low)` when a few files changed under an editor or a sync client.
  2. **Ransom-note artifacts.** Were note files dropped into the affected directories? → `Malicious (High)`.
  3. **Encrypting process.** What is the process? → `Malicious (Medium)` when it is an unsigned binary from a user path; `Benign (Low)` when it is a signed backup, archiving or full-disk-encryption tool in its install location.
- **False Positive conditions:** a detection firing on the write pattern of a backup, archiving or compression job; a bulk rename or migration by a signed tool; a rule keyed on the shadow-copy deletion command alone firing on a signed backup agent's scheduled cleanup.
- **Candidate Incident Category(ies):** IC-03 (Ransomware & Digital Extortion).

### Security-tool / AMSI tampering

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Tampering action.** What control was touched? → `Malicious (High)` for an in-memory AMSI bypass, an event-tracing patch, or the EDR's tamper protection disabled; `Malicious (Medium)` for a stopped AV service or an added exclusion.
- **False Positive conditions:** the security product's own upgrade routine stopping and restarting its services; a detection firing on an exclusion added by the product's installer; the vendor's own test detection for the interface, named as such by its threat name.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader); IC-03 (Ransomware & Digital Extortion) if pre-ransomware defense evasion.

### Persistence mechanism created

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Mechanism and target.** What was created (Run key, scheduled task, service, WMI event subscription, startup-folder entry) and what does it launch? → `Malicious (Medium)` when it launches an unsigned binary, or its arguments run a script, an encoded command or a library from a user-writable path; `Benign (Low)` when it launches a signed program from its install location with no argument pointing outside it.
  2. **Creating process.** What created it? → `Benign (Low)` when a known installer or the management agent did.
- **False Positive conditions:** a detection firing on the autostart entries every installation of a legitimate product creates.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader).

### Ingress tool transfer to host

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [Device](../99-Shared/sub_enrichment_asset.md), [Network observable](../99-Shared/sub_enrichment_network.md).
- **Checks:**
  1. **Downloader identity.** What fetched the file? → `Malicious (Medium)` when a system utility not made for downloading did, such as a certificate or transfer-job utility; `Malicious (Low)` when a general-purpose shell or transfer client did; `Benign (Low)` when a browser or a package manager did.
  2. **Execution.** Was the written file run, and by what? → `Benign (Low)` when the host's telemetry shows it was never run; when it ran, the process tree of that run is read too.
- **False Positive conditions:** a detection firing on a package manager or a browser download by command-line shape alone; a threat-intelligence indicator naming a legitimate, signed tool that was not run, or ran only clearly benign commands.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader).

### Trusted software / updater anomalous behaviour

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [Device](../99-Shared/sub_enrichment_asset.md), [Network observable](../99-Shared/sub_enrichment_network.md).
- **Checks:**
  1. **Loaded libraries.** Did the binary load a library from outside its install location, or one whose signer differs from the product's? → `Malicious (High)` on a side-loaded library; `Benign (Low)` when every library is signed by the publisher and sits in place.
  2. **Network behaviour.** Where did the binary connect? → `Malicious (Medium)` when it reached a destination unrelated to the publisher; `Benign (Medium)` when it reached only the publisher's update domains; context for a cloud or content-delivery host.
  3. **Fleet prevalence.** Is the same version behaving the same way on many hosts after the same update? → `Benign (High)` when the binary is signed by the publisher, the publisher's release notes document the new behaviour and every host that received the same update behaves identically: the behaviour is the update's, and the alert is explained; `Benign (Medium)` when the release notes document the behaviour but a fleet-wide comparison is not available; context otherwise.
- **False Positive conditions:** a detection baselined on the previous version's behaviour firing on a legitimate update; a product feature newly using a scripting engine.
- **Candidate Incident Category(ies):** IC-10 (Supply-Chain Compromise); IC-05 (Commodity Malware / Loader) when the trojanized binary is the loader itself.

### Mass file destruction / disk wipe

- **Enrich entities:** [Process](../99-Shared/sub_enrichment_artifact.md), [File](../99-Shared/sub_enrichment_artifact.md), [User](../99-Shared/sub_enrichment_identity.md), [Device](../99-Shared/sub_enrichment_asset.md).
- **Checks:**
  1. **Destruction pattern.** Is a single process deleting or overwriting many files across directories, or writing to the boot record, partition table or volume metadata? → `Malicious (High)` on raw writes to boot or volume structures; `Malicious (Medium)` on a bulk overwrite pattern; `Benign (Low)` for a bulk delete inside a single application's data directory.
  2. **Process provenance.** What is the process? → `Malicious (Medium)` when it is unsigned; `Benign (Low)` when it is a signed imaging or disk-management tool.
- **False Positive conditions:** a detection firing on a disk-cleanup or storage-reclaim job by a signed tool; a large delete by a sync client after a folder was unshared.
- **Candidate Incident Category(ies):** IC-13 (Destructive / Wiper Attack); IC-03 (Ransomware & Digital Extortion) when the destruction follows an extortion demand.
