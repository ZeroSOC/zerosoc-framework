---
title: Network Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Network
required_data_sources:
  - Network flow / NDR
  - Proxy / web gateway logs
  - Firewall logs
  - DNS logs
  - Network device logs
  - EDR / endpoint process telemetry
status: draft
---

# Network Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Network** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| C2 beaconing / known-bad destination | Network / proxy / firewall | Command and Control | T1071 (Application Layer Protocol), T1571 (Non-Standard Port) | IC-05 (Commodity Malware / Loader) |
| Download from known-malicious / newly-registered domain | Proxy / DNS / firewall | Command and Control | T1105 (Ingress Tool Transfer) | IC-05 (Commodity Malware / Loader) |
| Outbound data spike | Network / CASB / firewall | Exfiltration | T1567 (Exfiltration Over Web Service), T1048 (Exfiltration Over Alternative Protocol) | IC-11 (Data Breach / Exfiltration), IC-03 (Ransomware & Digital Extortion) |
| DoS / DDoS pattern | Network / DDoS appliance | Impact | T1498 (Network Denial of Service), T1499 (Endpoint Denial of Service) | IC-04 (Denial of Service) |
| Internal scan / lateral movement | Network / NDR | Discovery | T1046 (Network Service Discovery), T1021 (Remote Services) | IC-06 (Identity & Credential Attack), IC-08 (Infrastructure Compromise) |
| DNS tunneling / suspicious DNS | DNS / NDR | Command and Control | T1071.004 (DNS), T1572 (Protocol Tunneling) | IC-11 (Data Breach / Exfiltration), IC-05 (Commodity Malware / Loader) |
| Anomalous access / change on network-edge device | Network device logs | Persistence | T1133 (External Remote Services) | IC-08 (Infrastructure Compromise) |

## Common checks

These apply to the C2 beaconing, download, outbound data spike and DNS tunneling alert types.

1. **Destination.** Who owns the destination and what does it serve? → `Benign (Medium)` when it has an established owner and the traffic is what its service serves; context when its owner cannot be established.

## Per-Alert Triage

### C2 beaconing / known-bad destination

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (destination IP/domain), [Device](../99-Shared/sub_enrichment_asset.md) (source host), [User](../99-Shared/sub_enrichment_identity.md) (host owner).
- **Checks:**
  1. **Periodicity and jitter.** Is the connection interval tightly regular, or does it match a known software-update or telemetry schedule? → `Malicious (Low)` on a rigid, low-jitter interval, since update and telemetry traffic is regular too; `Benign (Medium)` when the interval matches a known update or telemetry schedule.
  2. **Port/protocol mismatch.** Is the traffic using a non-standard port for its apparent protocol, or tunneling inside an allowed protocol? → `Malicious (Medium)` on a mismatch or tunneling; `Benign (Low)` when protocol and port agree.
- **False Positive conditions:** beacon-like update or telemetry traffic to a vendor endpoint missing from the detection's allowlist; a threat-intelligence indicator naming a sinkholed, reassigned or shared-hosting address, or legitimate infrastructure (a vendor's update, telemetry or content-delivery service) whose traffic this is.
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader).

### Download from known-malicious / newly-registered domain

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (source domain/URL), [Device](../99-Shared/sub_enrichment_asset.md) (requesting host).
- **Checks:**
  1. **Content retrieved.** Does the response deliver an executable, script or archive, or ordinary web content? → `Malicious (Medium)` on a binary, script or archive; `Benign (Low)` on ordinary web content.
  2. **Host follow-through.** Did the requesting host write and execute the downloaded content? → `Malicious (Low)` when execution followed the download, since a new vendor's installer does the same; the Endpoint "Ingress tool transfer to host" subsection applies; `Benign (Low)` when host telemetry shows it was never executed; context when the perimeter blocked it or no host telemetry reaches the host.
- **False Positive conditions:** a threat-intelligence indicator naming a shared-hosting address, a CDN edge serving many unrelated sites, or legitimate infrastructure (a vendor's update, telemetry or content-delivery service) whose traffic this is; a rule keyed on domain age alone, firing on a legitimate new site (a product launch, a rebranded partner).
- **Candidate Incident Category(ies):** IC-05 (Commodity Malware / Loader).

### Outbound data spike

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (source host), [User](../99-Shared/sub_enrichment_identity.md), [Network observable](../99-Shared/sub_enrichment_network.md) (destination).
- **Checks:**
  1. **Destination account.** Does the data go to a personal or file-drop service, or to an account the organization does not own? → `Malicious (Medium)` when it does.
  2. **Transfer mechanics.** Which protocol or channel carried the data? → `Malicious (Medium)` when it went over an alternative protocol (DNS, ICMP, raw TCP to an unusual port); `Benign (Low)` when it went over the destination service's own protocol.
- **False Positive conditions:** a threshold on raw volume with no baseline, firing on a routine bulk process or a scheduled backup; a NAT egress aggregating many hosts counted as one source; a parser double-counting bidirectional flows; a threat-intelligence indicator naming legitimate infrastructure (a vendor's update, telemetry or content-delivery service) whose traffic this is.
- **Candidate Incident Category(ies):** IC-11 (Data Breach / Exfiltration); IC-03 (Ransomware & Digital Extortion) when the spike follows extortion indicators.

### DoS / DDoS pattern

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (source IPs), [Device](../99-Shared/sub_enrichment_asset.md) (targeted service).
- **Checks:**
  1. **Source distribution.** Is the traffic spread across many disparate or spoofed sources, or concentrated on a few identifiable clients? → `Malicious (Medium)` on a wide distribution of spoofed or disparate sources; `Benign (Low)` when concentrated on a few identifiable clients, the shape of a misconfiguration.
  2. **Traffic shape.** Does the flood match a known denial-of-service vector (SYN flood, UDP amplification, application-layer flood with no valid sessions), or an organic usage pattern? → `Malicious (High)` on a vector fingerprint; `Benign (Medium)` when sessions complete, the request mix is normal and the geography matches real users.
- **False Positive conditions:** a threshold set below the service's normal peak; a detection counting a load balancer's or a CDN's health checks as a flood; a monitoring system's synthetic traffic; a surge from a business event; an internal retry or failover loop.
- **Candidate Incident Category(ies):** IC-04 (Denial of Service).

### Internal scan / lateral movement

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (source and target hosts), [User](../99-Shared/sub_enrichment_identity.md) (source-host owner).
- **Checks:**
  1. **Scope and pattern.** Is the source touching many hosts and ports in a systematic sweep, or making targeted connections to specific hosts? → `Malicious (Low)` on a systematic sweep, which scanners also produce; `Benign (Low)` when the connections are few and go to the same targets each time (a monitoring server polling its targets).
  2. **Credential and protocol used.** For host-to-host connections, are remote-administration protocols (RDP, SMB, WinRM, SSH) used with credentials not normally used by that source? → `Malicious (High)` on anomalous credential use over an administration protocol; `Benign (Low)` when protocol and credential match the source's normal administrative pattern.
  3. **Target outcome.** Were authenticated sessions established on the targets? → `Malicious (Medium)` when sessions were established on several targets; context when every connection was refused.
- **False Positive conditions:** a threshold that makes a monitoring system's routine polling look like a sweep; a rule not updated after a scanner's address changed; a discovery-protocol broadcast counted as a scan.
- **Candidate Incident Category(ies):** IC-06 (Identity & Credential Attack) when the movement rides on stolen credentials; IC-08 (Infrastructure Compromise).

### DNS tunneling / suspicious DNS

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (queried domain), [Device](../99-Shared/sub_enrichment_asset.md) (querying host).
- **Checks:**
  1. **Query characteristics.** Are query names abnormally long, high-entropy, or high-frequency to a single parent domain? → `Malicious (Medium)` on those encoding artifacts of a tunneled channel; `Benign (Low)` when length and rate are ordinary.
  2. **Record-type anomalies.** Is the traffic dominated by TXT, NULL or CNAME queries, or is it the A/AAAA mix a resolver produces? → `Malicious (Medium)` on an unusual record-type distribution; `Benign (Low)` on the typical mix.
- **False Positive conditions:** a detection scoring as tunneling the encoded-looking names of a CDN, a cloud provider's service discovery, or a service that uses DNS as its transport (reputation or anti-spam lookups, endpoint agents); an entropy or length threshold too low for the organization's normal resolver traffic; a threat-intelligence indicator naming legitimate infrastructure (a vendor's update, telemetry or content-delivery service) whose traffic this is.
- **Candidate Incident Category(ies):** IC-11 (Data Breach / Exfiltration); IC-05 (Commodity Malware / Loader).

### Anomalous access / change on network-edge device

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (edge device), [User](../99-Shared/sub_enrichment_identity.md) (administrator account), [Network observable](../99-Shared/sub_enrichment_network.md) (source IP of the administrative session).
- **Checks:**
  1. **Access origin.** Was the session initiated from a recognized management network or jump host, or from an unfamiliar external IP? → `Malicious (Medium)` on external-origin administrative access to an edge device, though vendor-support sessions are external too; `Benign (Low)` when it comes from the management network.
  2. **Change content.** Does the change add remote-access paths (a new VPN user, an opened port, an added static route, disabled logging), or is it routine tuning? → `Malicious (Medium)` when it expands external reachability or reduces visibility; `Benign (Low)` for routine tuning.
  3. **Exposure to known exploitation.** Did exploit attempts against a known exploited vulnerability precede the access, and is the running version vulnerable to them? → `Malicious (Medium)` when they did and it is; `Benign (Medium)` when the device is not vulnerable to the attempted exploit; context on a vulnerable version with no attempt, which raises severity.
- **False Positive conditions:** a configuration-backup or compliance-audit tool's read-only sessions flagged as administrative access; a monitoring system's polling; a high-availability pair's automatic configuration sync counted as a change.
- **Candidate Incident Category(ies):** IC-08 (Infrastructure Compromise).
