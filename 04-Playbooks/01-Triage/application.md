---
title: Application Triage Playbook
type: playbook
last_updated: 2026-12-12
license: Apache-2.0
domain: Application
required_data_sources:
  - Web Application Firewall (WAF)
  - Application logs
  - API gateway logs
  - Software composition analysis
  - CI/CD audit logs
  - AI gateway logs
status: draft
---

# Application Triage Playbook

> **Draft.** This playbook has not been verified in detail: its checks, outcome tags and actions have not been walked through against real material. Treat it as a proposal open to review rather than as guidance to follow, and expect it to change.

Triage knowledge for **Application** alerts. The object of triage is the **Alert**; alert types are defined in the [Alert Type taxonomy](../../02-Taxonomy/alert_types.md). The method — enrichment, scope, the coverage rule that closes or promotes a Case — is [Detection & Analysis §1](../../03-Processes/02-detection_and_analysis.md#1-phase-2a--triage-verification-enrichment--prioritization); this playbook says what to look at for each alert type and what each observation is evidence of. Checks and conditions are indicative, not exhaustive.

## Alert Catalog

One row per alert type of this domain; each row is the index into a subsection of [Per-Alert Triage](#per-alert-triage). Tactics and techniques are the candidates an alert type may map to, not a conjunction.

| Alert Type | Log Source | Tactics | Techniques | Candidate Incident Categories |
|---|---|---|---|---|
| Web exploitation / injection | WAF / app logs | Initial Access | T1190 (Exploit Public-Facing Application) | IC-07 (Web App Exploitation) |
| Authentication bypass / broken access control | WAF / app logs | Initial Access | T1190 (Exploit Public-Facing Application) | IC-07 (Web App Exploitation) |
| Web shell upload | WAF / app logs / EDR | Persistence | T1505.003 (Web Shell) | IC-07 (Web App Exploitation), IC-08 (Infrastructure Compromise) |
| API abuse / enumeration / scraping | API gateway / app logs | Discovery | T1595 (Active Scanning), T1190 (Exploit Public-Facing Application) | IC-07 (Web App Exploitation), IC-11 (Data Breach / Exfiltration) |
| Malicious dependency or build-pipeline tampering | Software composition analysis / CI/CD audit logs | Initial Access | T1195.001 (Compromise Software Dependencies and Development Tools), T1195.002 (Compromise Software Supply Chain) | IC-10 (Supply-Chain Compromise) |
| AI application abuse | AI gateway / app logs / API gateway | Initial Access / Exfiltration | AML.T0051 (LLM Prompt Injection), AML.T0024 (Exfiltration via ML Inference API), AML.T0040 (ML Model Inference API Access) | IC-15 (AI/ML System Attack), IC-11 (Data Breach / Exfiltration) |
| Insecure deserialization / RCE | WAF / app logs | Execution | T1190 (Exploit Public-Facing Application) | IC-07 (Web App Exploitation) |

## Common checks

Check 2 applies to every alert type except malicious dependency or build-pipeline tampering; check 3, to web exploitation, authentication bypass and deserialization.

1. **Session origin.** Did the activity come from the caller's usual device and network, through its usual sign-in or client? → `Malicious (High)` when a workload's credential is used outside the compute it is bound to, or one client cycles through many distinct credentials; `Malicious (Medium)` when a caller rotates source addresses, or an authenticated caller comes from hosting or anonymizing infrastructure, follows a risky sign-in, or uses a scripting or API client it has not used before; `Malicious (Low)` when an unauthenticated request comes from such infrastructure, or a key is used from a source its owner never used; `Benign (Low)` when it is the usual device and network.
2. **Outcome.** What did the request achieve: the response, the data returned, an action performed, or a process, file or connection on the application host after it? → `Malicious (High)` when it returned data or performed an action outside the caller's entitlement, or the host ran a command, wrote a file or contacted a destination named in the payload; `Benign (Low)` when the logs covering the window show none of these; context when the request was blocked or rejected, which lowers the severity and the impact. The sensitivity of data within the caller's entitlement is context for the impact.
3. **Target applicability.** Does the application run the component, version and code path the payload aims at, unpatched? → `Benign (Medium)` when it is patched or does not run the component; context when it is vulnerable and unpatched, which raises the severity.

## Per-Alert Triage

### Web exploitation / injection

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (the source), [Device](../99-Shared/sub_enrichment_asset.md) (the targeted application or host), [User](../99-Shared/sub_enrichment_identity.md) (the authenticated session, if any).
- **Checks:**
  1. **Payload validity.** Is the flagged input a syntactically real injection attempt (SQL, script, server-side request) against a live parameter, or ordinary user content that happens to match a signature? → `Malicious (Low)` when it is a valid attempt against a live parameter; `Benign (Medium)` when it is ordinary content, such as a SQL fragment in a support ticket or markup in a rich-text field.
  2. **Target response.** Did the application return a database error, or delay in step with a time-based payload? → `Malicious (High)` on a delay in step with the payload; `Malicious (Medium)` on a database error: the payload reached the database layer.
  3. **Repetition and targeting.** Is the source probing many parameters and endpoints broadly, or refining payloads against one endpoint? → `Malicious (Medium)` on refinement against a single target; `Malicious (Low)` on broad, unrefined probing.
- **False Positive conditions:** a signature matching ordinary user content; a parser artifact on encoded parameters; a stale rule for a parameter that no longer exists; the application's own synthetic monitoring transactions.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation).

### Authentication bypass / broken access control

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (the accessed-as identity and the actual identity), [Network observable](../99-Shared/sub_enrichment_network.md) (the source), [Device](../99-Shared/sub_enrichment_asset.md) (the application).
- **Checks:**
  1. **Object reference manipulation.** Do the requested object references or identifiers fall within the caller's scope? → `Malicious (Medium)` when the identifiers are sequential or fall outside the caller's scope; `Benign (Low)` when they fall within it, such as a client retrying or paginating.
  2. **Session behaviour.** How does the session move through the application? → `Malicious (Medium)` when it behaves like automation (rapid identifiers, a scripting user agent); `Benign (Low)` when it follows the application's usual navigation.
- **False Positive conditions:** a rule modelling an authorization scheme that changed, such as a new role or sharing feature; a parser artifact treating a shared or public resource identifier as out-of-scope; a delegated-access or act-as feature misread as bypass.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation).

### Web shell upload

- **Enrich entities:** [File](../99-Shared/sub_enrichment_artifact.md) (the uploaded file), [Device](../99-Shared/sub_enrichment_asset.md) (the application host), [Network observable](../99-Shared/sub_enrichment_network.md) (the uploading source), [Process](../99-Shared/sub_enrichment_artifact.md) (the web server process and its children, when host telemetry exists).
- **Checks:**
  1. **File type and location.** Is the file a server-side script type (`.php`, `.jsp`, `.aspx`) landing in a web-servable directory where the upload feature expects only media or documents? → `Malicious (High)` when it is; `Malicious (Medium)` when it is a polyglot, such as an image or document with embedded script or a double extension; `Benign (Low)` when it is a document or media file in the expected upload directory.
  2. **Upload path.** Did the file arrive through the application's validated upload feature, or through a flaw (path traversal, extension-filter bypass, content-type mismatch)? → `Malicious (High)` on a validation bypass; `Benign (Low)` through the normal feature.
  3. **File content.** What is in it? → `Malicious (High)` when it evaluates request parameters as code; `Benign (High)` when the content is inert, such as a text file or a valid media file with a misclassified extension.
  4. **Post-upload access.** Was the file requested afterwards, and did the web server process then run a command or touch the file system? → `Malicious (High)` when it was requested and execution followed; `Malicious (Medium)` when it was requested with command-like parameters and no execution is visible; `Benign (Low)` when access logs covering the window show no request to it.
  5. **Deployment channel.** What wrote the file? → `Malicious (Medium)` when it was written outside the release pipeline on a host whose web content is deployed only through it; context otherwise.
- **False Positive conditions:** an inert file with a script extension; a media file whose header triggers a content heuristic; a content-management feature that legitimately accepts server-side templates or plugins.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation); IC-08 (Infrastructure Compromise) when the shell has been used to control the host.

### API abuse / enumeration / scraping

- **Enrich entities:** [Network observable](../99-Shared/sub_enrichment_network.md) (the source), [User](../99-Shared/sub_enrichment_identity.md) (the API key or account, if authenticated), [Device](../99-Shared/sub_enrichment_asset.md) (the targeted API).
- **Checks:**
  1. **Request rate and pattern.** Does the traffic exceed the per-client limit, or enumerate identifiers or endpoints in sequence? → `Malicious (Medium)` on systematic enumeration at volume; `Benign (Low)` on bursts within the documented limits or a client paginating.
- **False Positive conditions:** a threshold set below a legitimate client's normal rate; the gateway counting retries or pagination as enumeration; the platform's own synthetic health checks; a client version with a retry bug producing a burst.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation); IC-11 (Data Breach / Exfiltration) when sensitive records were returned at volume.

### Malicious dependency or build-pipeline tampering

- **Enrich entities:** [File](../99-Shared/sub_enrichment_artifact.md) (the package, artifact or container image, by hash), [Device](../99-Shared/sub_enrichment_asset.md) (the build runner or developer host), [User](../99-Shared/sub_enrichment_identity.md) (the committer, pipeline identity or token), [Network observable](../99-Shared/sub_enrichment_network.md) (destinations contacted during install or build).
- **Checks:**
  1. **Dependency provenance.** Does the flagged package exist in the package registry under the expected name, publisher and version history? → `Malicious (High)` when the name is a lookalike of a package the project uses, or a public package shadows an internal package of the same name (dependency confusion); `Malicious (Medium)` when the package or the version was published minutes to days ago by a publisher with no history; `Benign (Low)` when it is the long-standing package and the version matches the upstream release and its signed provenance attestation.
  2. **Advisory match.** Is the exact name and version listed in a malicious-package advisory or the registry's takedown list? → `Malicious (High)` when it is; context when only a vulnerability advisory matches: a vulnerable dependency belongs to vulnerability management.
  3. **Pipeline change.** Who changed the pipeline definition, build script or runner configuration, and through which path? → `Malicious (High)` when a pull request from a fork altered the base branch's workflow or ran with its secrets; `Malicious (Medium)` when the definition was changed outside review by an identity that never changed it before, or the change adds access to a new secret, adds an external action or plugin pinned to a mutable tag, or disables a signing or verification step.
  4. **Build egress.** Did the install or build contact a destination other than the sanctioned registry, mirror or artifact store? → `Malicious (Medium)` when it did; `Benign (Low)` when it reached only those.
- **False Positive conditions:** a composition-analysis rule flagging a package on name similarity alone where the publisher is the expected one; a stale advisory for a version already withdrawn and replaced; a detection on install-time behaviour the package's maintainers document, such as compiling native code; a rule counting the organization's registry mirror or proxy as an unknown destination.
- **Candidate Incident Category(ies):** IC-10 (Supply-Chain Compromise).

### AI application abuse

- **Enrich entities:** [User](../99-Shared/sub_enrichment_identity.md) (the API key, account or session), [Network observable](../99-Shared/sub_enrichment_network.md) (the source), [Device](../99-Shared/sub_enrichment_asset.md) (the application or model endpoint), [File](../99-Shared/sub_enrichment_artifact.md) (a retrieved document or uploaded content carrying the injection, if any).
- **Checks:**
  1. **Injection content.** Does the prompt, or a document, web page, email or tool output the application fed to the model, contain instructions to ignore the system prompt, reveal it, assume a role, or invoke tools beyond the task? → `Malicious (Low)` on a direct instruction override typed by the user; `Malicious (High)` when the instructions arrive indirectly through retrieved content crafted to trigger tool calls or data return; `Benign (Medium)` when the flagged text is ordinary phrasing a classifier misread.
  2. **Query pattern.** Is the client issuing systematic, high-volume queries: sweeping the input space, probing for training-data membership, or extracting the system prompt piece by piece? → `Malicious (Medium)` on a systematic probing pattern from one client.
  3. **Exfiltration channel in the output.** Does the output contain a rendered link, an image reference or a tool call that encodes data toward an external destination? → `Malicious (High)` when it does; context otherwise.
  4. **Tool calls.** Did a tool with a side effect run outside the task the caller asked for? → `Malicious (High)` when it ran on instructions from retrieved or uploaded content; context otherwise.
- **False Positive conditions:** a guardrail classifier flagging ordinary phrasing, security-training content or the application's own echo of its system prompt; a content filter firing on a benign prompt in another language or on domain jargon; a rate rule set below a legitimate integration's normal volume; a retrieved document that mentions "ignore instructions" in a legitimate context, such as a policy document.
- **Candidate Incident Category(ies):** IC-15 (AI/ML System Attack); IC-11 (Data Breach / Exfiltration) when data left through the model's outputs.

### Insecure deserialization / RCE

- **Enrich entities:** [Device](../99-Shared/sub_enrichment_asset.md) (the application host), [Network observable](../99-Shared/sub_enrichment_network.md) (the source), [Process](../99-Shared/sub_enrichment_artifact.md) (any process spawned by the application, when host telemetry exists).
- **Checks:**
  1. **Payload structure.** Does the request carry a recognizable gadget-chain payload or a serialized object with embedded command or class references? → `Malicious (Medium)` on a gadget chain or a known exploit payload.
  2. **Error signature.** What did the application log? → `Malicious (Medium)` on a deserialization or type-confusion exception coinciding with a crafted request; `Benign (Medium)` on a generic error from malformed input, such as a truncated body or a wrong content type.
- **False Positive conditions:** a generic application exception on malformed client input; a signature matching legitimate serialized objects the application exchanges with a trusted client.
- **Candidate Incident Category(ies):** IC-07 (Web App Exploitation).
