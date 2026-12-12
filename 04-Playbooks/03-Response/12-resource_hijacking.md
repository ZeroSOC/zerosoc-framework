---
title: 12-Resource Hijacking / Cryptojacking Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-12
status: draft
---

# 12-Resource Hijacking / Cryptojacking Response

## Containment

* Stop the compute the threat actor created or took over, snapshotting it first (reversed by restarting it). A hijacked workload of the organization is rated by the service it runs.
* Clamp the provisioning quotas of the affected account (reversed by restoring them). A quota that production workloads share is rated by those workloads.

## Eradication

* Delete the rogue compute, its images and templates, and what re-creates it (autoscaling groups, restart policies, scheduled functions) in every account and region the principal reached.

## Recovery

* Reconcile billing and claim the provider's credits where available.

## Completion Criteria & Critical Failures

**Complete when:** no compute or re-creating mechanism of the threat actor remains in any account or region, and spend is back within the forecast.

**Critical failures:** the threat actor's resources removed in the affected account or region only.

## References

* [IC-12 Investigation](../02-Investigation/12-resource_hijacking.md); [Incident Response](../../03-Processes/03-response.md).
