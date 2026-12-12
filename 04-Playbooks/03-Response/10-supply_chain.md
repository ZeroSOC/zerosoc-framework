---
title: 10-Supply-Chain Compromise Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-10
status: draft
---

# 10-Supply-Chain Compromise Response

## Containment

* Quarantine the affected package version on hosts where a prior version or an alternative keeps the service running (reversed by releasing it).
* Block the compromised update channel or package source at the perimeter, the proxy and DNS (reversed by removing the rules).

## Eradication

* Roll back or remove the compromised versions on every host and in every artifact store and registry mirror.

## Recovery

* Deploy the vendor-fixed build only after its hashes and, where available, its provenance attestation verify, in stages watched for the behaviour the compromised version showed.
* Reassess the vendor's risk posture before restoring full trust; restore a provider's access only under a renewed, narrower scope and window.
* Track the advisory as the vendor's investigation continues and sweep the fleet for each new indicator.
* Coordinate with the vendor, notify under contract and disclose publicly through the organization's external-communications channel ([Detection & Analysis §3.2](../../03-Processes/02-detection_and_analysis.md#32-stakeholder--regulatory-notification)); where the organization redistributes the affected software, its customer-notification and disclosure obligations apply.

## Completion Criteria & Critical Failures

**Complete when:** where the organization redistributes the affected software, the customer-notification decision is recorded.

**Critical failures:** the vendor-fixed build deployed without verifying its hashes; a provider's access restored under its old scope; vendor, customer or public communication issued outside the external-communications channel.

## References

* [IC-10 Investigation](../02-Investigation/10-supply_chain.md); [Incident Response](../../03-Processes/03-response.md).
