---
title: ZeroSOC Framework Index
type: index
last_updated: 2026-12-15
license: Apache-2.0
---

<p align="center">
  <img src="assets/zerosoc_logo.svg" alt="ZeroSOC Logo" width="450">
</p>

# ZeroSOC Framework

![ZeroSOC Framework Infographic](assets/zerosoc_infographic.svg)

The ZeroSOC Framework is a vendor-independent standard for Security Operations, providing an authoritative body of knowledge defining taxonomy, playbooks, performance metrics, and agentic governance.

> **Practitioners — start here →** [Playbook Operating Guide](04-Playbooks/README.md): the operational entry-point that routes any alert through triage → investigation → response.

## Mission

Our mission is to standardize how human analysts, deterministic automation, and AI agents reason about, investigate, and respond to security threats. By formalizing the definitions and providing extensible, hierarchical playbooks, the ZeroSOC Framework aims to build a scalable, precise and measurable approach to modern Detection and Response.

## Core Principles & Philosophy

The ZeroSOC Framework is built upon the strategic mandate of providing a trustworthy foundation for autonomous Security Operations. This philosophy is governed by three core principles detailed in the [Framework Manifest](01-Foundation/framework_manifest.md):

```mermaid
graph TD
    classDef principal fill:#1b2a47,stroke:#3b5998,stroke-width:2px,color:#fff;
    classDef axis fill:#2d3748,stroke:#4a5568,color:#e2e8f0;
    classDef quote fill:#742a2a,stroke:#9b2c2c,color:#fff;

    subgraph Principles ["ZeroSOC Core Philosophy"]
        Mandate["Strategic Mandate: trustworthy, grounded autonomous SecOps"]
        
        subgraph Neutrality ["Executor Neutrality"]
            TechAxis["Technology Independence<br>(No vendor/query lock-in)"]
            ExecAxis["Executor Independence<br>(Human = Automation = Agent)"]
        end

        Readability["Human Readability & Actionability<br>(Conformance Property)"]
        Transparency["Transparency & Auditability<br>(Glass Box Execution)"]
    end

    Mandate --> Readability
    Readability --> Transparency
    Neutrality --> Readability
    TechAxis -.->|Process & Playbook level| ExecAxis
```

1. **Strategic Mandate for Trustworthy Autonomy:** SecOps agents must execute actions based on grounded, precise and measurable playbooks to guarantee consistency and safety.
2. **Executor Neutrality:** Processes are designed to be independent of both technology (vendor-neutral) and executor (human, deterministic automation, or agent — or any blend of the three). Every step must be fully executable by a qualified analyst reading the documentation alone.
3. **Human Readability as a Conformance Property:** Because *"you can outsource thinking, but you cannot outsource understanding"* (Andrej Karpathy), every playbook must remain human-readable and actionable. Human comprehension is the ultimate boundary for agent auditability and transparency.

## Operational Architecture & Pipeline

ZeroSOC structures the flow of security observations from raw telemetry through to incident containment and post-hoc metrics review. The operational pipeline governs how alerts pivot into security cases and resolved outcomes:

```mermaid
graph TD
    classDef input fill:#1b2a47,color:#fff,stroke:#3b5998,stroke-width:1.5px;
    classDef process fill:#2d3748,color:#e2e8f0,stroke:#4a5568,stroke-width:1.5px;
    classDef decision fill:#2d3748,color:#e2e8f0,stroke:#4a5568,stroke-width:1.5px;
    classDef gate fill:#b45309,color:#fff,stroke:#d97706,stroke-width:2px;
    classDef deliverable fill:#1e3a5f,color:#90cdf4,stroke:#3182ce,stroke-dasharray: 5 5;
    classDef gov fill:#742a2a,color:#fff,stroke:#9b2c2c;

    subgraph P1 ["Phase 1: Preparation & Detection"]
        Telemetry[Raw Telemetry] -->|Parsed & Normalized| Events[Security Events]
        Events -->|Security Observations| Signals["Signals<br>(Informational Detection Finding)"]
        Signals -->|Correlated & Thresholded| G0["G0: Alert Created<br>(Detection Finding severity ≥ 2)"]
        Events -->|Direct Detection Rules| G0
    end

    subgraph P2 ["Phase 2: Detection & Analysis"]
        subgraph P21 ["Phase 2.a: Triage"]
            G0 --> G1["G1: Triage Starts"]
            G1 --> Triage[Domain Triage Playbook<br>Enrich Context & Validate Priority]
            Triage --> G2{"G2: Triage Disposition"}
            G2 -->|Close: FP / Benign| Close1[Close Case & Emit Tuning Signal]
        end

        subgraph P22 ["Phase 2.b: Investigation"]
            G2 -->|Promote to Investigation| Investigate[IC Playbook<br>Concurrent Malicious/Benign hypothesis testing]
            Investigate --> G3{"G3: Incident Declaration"}
            G3 -->|Close: Benign / FP| Close2[Close Case & Emit Tuning Signal]
        end
    end

    subgraph P3 ["Phase 3: Incident Response"]
        G3 -->|A: Confirmed TP Incident| Respond[Containment, Eradication & Recovery]
        Respond --> G4["G4: Containment Completed"]
        G4 --> G5["G5: Eradication Verified"]
        G5 --> G6["G6: Recovery Complete"]
    end

    subgraph P4 ["Phase 4: Post-Incident Activity"]
        G6 --> G7["G7: Case Closed<br>after the Post-Incident Review"]
    end

    subgraph Deliverables ["06-Deliverables"]
        Triage -.->|Produces at G2| TNote[Triage Note]
        Investigate -.->|Produces at G3| INote[Investigation Note]
    end

    subgraph Governance ["07-Governance"]
        Guardrails[Agentic Guardrails & JIT Scoping] -.->|Constrains Execution| Respond
        Supervision[Agentic Supervision & QA] -.->|Verdict review| TNote
        Supervision -.->|Verdict review| INote
    end

    subgraph Metrics ["05-Metrics"]
        Gates[Operational Metrics<br>Speed: MTTD / MTTI / MTTC / MTTR<br>Quality: precision and recall per gate<br>Cost: Token Economics]
    end

    P2 -.->|Measured by Gates G0-G7| Gates
    P3 -.->|Measured by Gates G0-G7| Gates

    class Telemetry,Events,Signals input;
    class Triage,Investigate,Respond,Close1,Close2 process;
    class G0,G1,G2,G3,G4,G5,G6,G7 gate;
    class TNote,INote deliverable;
    class Guardrails,Supervision,Gates gov;
```

* **Domain Triage Playbooks (Phase 2.a):** Initial alert ingest (Gates G0, G1) routes to one of 8 telemetry domains (Endpoint, Cloud, Identity, Network, etc.) where entities are enriched and operational priority is recalibrated. Alerts are either closed as False Positive / Benign Positive (emitting tuning feedback) or promoted to active investigation with a candidate Incident Category (Gate G2).
* **Incident Category (IC) Investigation Playbooks (Phase 2.b):** Promoted cases undergo Concurrent Malicious/Benign hypothesis testing (Malicious vs. Benign) to establish a definitive Case Verdict (Gate G3).
* **Incident Response (Phase 3):** Confirmed True Positive incidents trigger active incident response, tactical containment execution (Gate G4), eradication (G5) and recovery (G6), then the Post-Incident Review and the Case's closure (G7).
* **Deliverables & Provenance:** Every Phase produces structured, human-readable documentation (Triage Note, Investigation Note) with mandatory audit trails.
* **Governance & Metrics:** Agent and automation execution is bound by Least Access / JIT guardrails and audited by human supervision QA (the verdict review), with metrics tracking speed (MTTD/MTTI/MTTC/MTTR), stage-differentiated false-positive surfaces, and token economics.

## Core Modules Index

The framework is organized into seven foundational modules:

1. **[01-Foundation](01-Foundation/framework_manifest.md)**: The core manifest, roles and responsibilities, design decisions, roadmap, and OCSF-aligned SOC glossary. Standardizes terminology against OCSF's `type_id` values, which name either a full entity object (`20`–`30`: Endpoint, User, File, Process) or a scalar property of one (Hostname, IP, Hash, File Path).
2. **[02-Taxonomy](02-Taxonomy/incident_categories.md)**: An incident classification system focusing on Business Impact. Includes the telemetry domain-specific [Alert Type Taxonomy](02-Taxonomy/alert_types.md), 15 business-impact Incident Categories (IC-01 to IC-15), and the [Case Schema](02-Taxonomy/case_schema.md) — the single definition of the Case, with a JSON Schema; MITRE ATT&CK/ATLAS technique mappings are carried by the alert types and by each investigation playbook.
3. **[03-Processes](03-Processes/00-detection_and_response_lifecycle.md)**: Core operational workflows mapped to NIST CSF 2.0, NIST SP 800-61 Rev. 3, ISO/IEC 27035:2023, and ISO/IEC 27001:2022 (A.5.24 - A.5.28). Outlines the operational phases (Preparation, Detection & Analysis, Response, and Post-Incident).
4. **[04-Playbooks](04-Playbooks/README.md)**: Hierarchical playbook standard powered by Concurrent Malicious/Benign hypothesis testing (Malicious vs. Benign). Divided into domain-specific **Triage Playbooks** (normalizing/enriching alerts at Gate G2) and Incident-Category-specific **Investigation Playbooks** (Gate G3) and **Response Playbooks**.
5. **[05-Metrics](05-Metrics/operational_metrics.md)**: Process-anchored speed metrics (MTTD, MTTI, MTTC, MTTR, HITL Dwell Time), disposition quality as precision and recall per gate (Disposition Mix, Triage Precision, Verdict Precision, Observed Verdict Recall), paired autonomy-quality metrics, and Token Economics (compute/LLM pricing).
6. **[06-Deliverables](06-Deliverables/README.md)**: Fill-in templates and golden exemplars for the framework's written deliverables (Triage Note and Investigation Note), with mandatory provenance metadata for Glass Box audit trails.
7. **[07-Governance](07-Governance/agentic_guardrails.md)**: Guardrails for autonomous execution (automation and AI agents) in SecOps. Details Least Access identity (JIT Scoping, Time-Boxing), standard HITL containment payloads, autonomous action boundaries, and OSINT data egress restrictions.


## Module & Component Relationships

The diagram below illustrates how standard definitions, governance rules, playbook architectures, operational processes, and metrics interface with each other in the ZeroSOC framework:

```mermaid
graph TD
    subgraph Foundation ["01-Foundation"]
        F1["SOC Glossary (OCSF-aligned)"]
        F2["Framework Manifest & Roles"]
    end

    subgraph Taxonomy ["02-Taxonomy"]
        T1["Alert Types (by domain)"]
        T2["Incident Categories (business impact)"]
        T3["MITRE ATT&CK / ATLAS Mapping"]
    end

    subgraph Processes ["03-Processes"]
        P1["Phase 1: Preparation (DaC)"]
        P2["Phase 2: Detection & Analysis (Triage + Investigation)"]
        P3["Phase 3: Incident Response (C/E/R)"]
        P4["Phase 4: Post-Incident (RCA)"]
    end

    subgraph Playbooks ["04-Playbooks"]
        PB1["Playbook Architecture (standard)"]
        PB2["Triage Playbooks (by domain)"]
        PB3["Investigation and Response Playbooks (by IC)"]
    end

    subgraph Metrics ["05-Metrics"]
        ME1["Funnel & Volume Metrics"]
        ME2["Speed Metrics<br>(MTTD/A/V/C/R, HITL Dwell)"]
        ME3["Disposition Quality<br>(False-Positive Surface)"]
        ME4["Autonomy & Paired Metrics"]
        ME5["Token Economics & Cost"]
    end

    subgraph Deliverables ["06-Deliverables"]
        D1["Triage Note template"]
        D2["Investigation Note template"]
    end

    subgraph Governance ["07-Governance"]
        GV1["Agentic Guardrails"]
        GV2["Agentic Supervision"]
        GV3["Glass Box Protocols"]
    end

    %% Relationships
    F1 -.->|Standardizes Terminology| T1
    F1 -.->|Standardizes Terminology| T2
    F1 -.->|Standardizes Terminology| P2
    T3 -->|Maps techniques to| T1
    T1 -->|Classifies to candidate| T2
    T1 -->|Sourced by| PB2
    T2 -->|Selects| PB3
    PB1 -.->|Governs structure of| PB2
    PB1 -.->|Governs structure of| PB3
    P2 -->|Triage uses| PB2
    P2 -->|Investigation executes Malicious/Benign| PB3
    PB3 -->|Confirms Incident| P3
    P2 -->|Produces| Deliverables
    P3 -->|Triggers Post-Mortem| P4

    ME2 -->|Measures timelines of| P2
    ME2 -->|Measures timelines of| P3
    ME2 -->|Measures timelines of| P4
    ME3 -->|Measures precision of| P1
    ME3 -->|Measures precision of| P2
    ME3 -->|Measures precision of| P3
    ME5 -->|Tracks compute cost of| P2
    ME5 -->|Tracks compute cost of| P3
    GV2 -->|Audits feed QA to| ME3

    GV1 -->|Constrains Containment in| P3
    GV2 -->|Monitors Agent Actions in| P2
    GV2 -->|Monitors Agent Actions in| P3
    GV3 -->|Ensures Auditable Reasoning in| PB3
```

## Versioning & Document Status

Every framework document declares a **release status** in its frontmatter — `draft` / `development` / `stable` / `deprecated` — defined, together with the promotion rules and the framework's Semantic Versioning scheme (`MAJOR.MINOR.PATCH`, e.g. `v0.1.0`), in [GOVERNANCE.md](GOVERNANCE.md#3-document-maturity). Adopters conform to a tagged release, never to the live repository; [CHANGELOG.md](CHANGELOG.md) doubles as the changelog.

## Standard Alignment

ZeroSOC is designed to interoperate with and build upon the industry's most trusted standards. This section is the **canonical registry of the exact standard/framework versions** ZeroSOC is currently built upon; other documents reference standards by name only and defer to the versions recorded here.

*   **Strategic Governance:** [NIST CSF 2.0](https://www.nist.gov/cyberframework) (Cybersecurity Framework)
*   **Tactical Incident Handling:** [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (Computer Security Incident Handling Guide)
*   **Process Governance:** [ISO/IEC 27035:2023](https://www.iso.org/standard/79393.html) & [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
*   **Data Schema:** [Open Cybersecurity Schema Framework (OCSF)](https://ocsf.io/) v1.9.0
*   **Threat Tactics & Techniques:** [MITRE ATT&CK®](https://attack.mitre.org/) v19 & [MITRE ATLAS™](https://atlas.mitre.org/)
*   **Cost & Billing Normalization:** FinOps Foundation [FOCUS™ v1.2](https://focus.finops.org/) (ratified 2025)
*   **Regulatory Compliance:** Designed to support EU [NIS2](https://eur-lex.europa.eu/eli/dir/2022/2555/oj) (Directive 2022/2555) and [DORA](https://eur-lex.europa.eu/eli/reg/2022/2554/oj) (Regulation 2022/2554) auditing requirements and notification timelines.

## Acknowledgments & Community Influences

The ZeroSOC Framework stands on the shoulders of pioneering research, open standards, and community initiatives that have transformed modern security operations. We gratefully acknowledge the contributions and concepts from:

*   **[Autonomic Security Operations (ASO)](https://cloud.google.com/blog/products/identity-security/autonomic-security-operations-10x-transformation-of-cybersecurity-operations)** (Google Cloud): Pioneering the tier-less operating model, SRE principles applied to SecOps, and a balanced engineering approach to security operations (adopted in the [Framework Manifest](01-Foundation/framework_manifest.md#tier-less-operating-model)).
*   **[SOC Capability Maturity Model (SOC-CMM)](https://www.soc-cmm.com/)** by Rob van Os: Benchmark domain framework for evaluating capability maturity across Business, People, Process, and Technology.
*   **[SANS SEC450: Blue Team Fundamentals](https://www.sans.org/cyber-security-courses/blue-team-fundamentals-secops-triage/)**: Structured analytical triage methodology and decision frameworks for incident analysts.
*   **[dandye/ai-runbooks](https://github.com/dandye/ai-runbooks)**: Foundational patterns for structured AI runbook execution, completion rubrics, typed step outputs, and execution provenance conventions.
*   **The Tier-Less SecOps Movement**: Thought leadership advocating handover-free case ownership, skill-based routing, and cognitive retention in modern SecOps teams.

## License, Trademarks & Contributing

The ZeroSOC Framework is licensed under the **[Apache License 2.0](LICENSE)** (see also [NOTICE](NOTICE) and [Design Decisions](01-Foundation/design_decisions.md)).

Contributions are welcomed! Before contributing, please review our **[Contributing Guidelines](CONTRIBUTING.md)** and ensure all commits are signed off under the Developer Certificate of Origin (DCO).

Guidelines for community usage, compatibility naming, and commercial distributions are defined in the **[Trademark Guidelines](TRADEMARKS.md)**.

---
*An open standard for the next generation of Security Operations.*

