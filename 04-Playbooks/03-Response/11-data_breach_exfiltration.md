---
title: 11-Data Breach / Exfiltration Response
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
incident_category: IC-11
status: draft
---

# 11-Data Breach / Exfiltration Response

## Containment

* Block the egress channel the transfer used at the proxy and the DLP (reversed by removing the rules).
* Revoke the live storage grants the transfer used: signed URLs, shared links, access keys (reversed by issuing new ones).

## Recovery

* Where regulated data (personal, health or payment-card data) is confirmed exfiltrated, trigger the regulatory notification of [Detection & Analysis §3.2](../../03-Processes/02-detection_and_analysis.md#32-stakeholder--regulatory-notification) through its Critical-severity path, with Legal and the data-protection officer.
* Monitor leak sites and dark-web markets for the data; an extortion contact re-classifies the Incident to IC-03.

## Completion Criteria & Critical Failures

**Complete when:** the notification decision is recorded with the scoped data set it rests on.

**Critical failures:** regulated data confirmed exfiltrated and the Incident closed, or the response continued, without the regulatory notification triggered; a notification decision made without the scoped data set.

## References

* [IC-11 Investigation](../02-Investigation/11-data_breach_exfiltration.md); [Incident Response](../../03-Processes/03-response.md).
