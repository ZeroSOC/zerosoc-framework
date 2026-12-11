---
title: Artifact Entity Enrichment
type: reference
last_updated: 2026-12-12
license: Apache-2.0
status: draft
---

# Artifact Entity Enrichment

> **Draft.** This enrichment reference has not been verified in detail. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Enrichment content for **artifact** entities (file, hash, process, registry key; the **email message** artifact has its own [sub-playbook](sub_enrichment_email_message.md)). This is one of the phase-neutral per-entity enrichment sub-playbooks consumed by both the Triage and Investigation methods ([Detection & Analysis](../../03-Processes/02-detection_and_analysis.md)); the entity concept and its OCSF mapping are defined in the [Entity definitions](../../01-Foundation/definitions.md). Data-handling and OSINT egress constraints on *how* enrichment is performed are canonical in [Data-Handling & OSINT Egress Boundaries §4](../../07-Governance/agentic_guardrails.md).

Sibling references: [Identity](sub_enrichment_identity.md) · [Asset](sub_enrichment_asset.md) · [Network](sub_enrichment_network.md) · [Artifact](sub_enrichment_artifact.md) · [Email message](sub_enrichment_email_message.md).

## Process

- Reconstruct the process tree: the ancestors show how the process was started, the children what it went on to do, the siblings what else its parent started. Intent is read from all of them.
- Resolve each signer or publisher, and enrich every hash, address, domain and file the tree's command lines carry as an entity of its own.
- Decode/deobfuscate encoded command lines to reveal the underlying action.

## File

- Resolve multi-engine hash reputation (engine count + family attribution).
- **Query the hash only, never upload the file** — see [Data-Handling & OSINT Egress Boundaries §4](../../07-Governance/agentic_guardrails.md).
- Validate the path (sanctioned install location vs world-writable).

## Produces

- **Process tree and signer assessment** — ancestors, children and siblings, their signers, and the indicators their command lines carry.
- **Hash reputation and family attribution** — multi-engine reputation verdict and malware family attribution for the file hash.
- **Path legitimacy assessment** — whether the file resides in a sanctioned install location or a world-writable/anomalous path.
