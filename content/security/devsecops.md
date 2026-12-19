---
title: "DevSecOps"
date: 2026-09-26T00:00:00+03:00
draft: false
description: "A structured collection of notes on DevSecOps and application security: how maturity models, secure development processes, supply chain controls, threat modeling and risk management fit together."
summary: "Reference notes on application security and DevSecOps: an overview of security frameworks, secure development lifecycle processes, supply chain protection, threat modeling methodologies, risk management and standards."
---

{{< toc >}}

## Overview

Frameworks covered in this note fall into six levels, from abstract to concrete:

- Maturity models — "where we are now and where to move"
    - SAMM, BSIMM, DSOMM, DAF
- Process frameworks / SDL — "how to build a secure development process"
    - MS SDL, NIST SSDF, BSA Framework, SAFECode
- Supply chain security — "integrity and provability of artifacts"
    - SLSA, OpenSSF Scorecard
- Approaches and practices — "how security is embedded into team work"
    - Paved Road + Guardrails, Shift Left
- Standards and checklists — "specific requirements and control lists"
    - ISO/IEC 27034, GOST R 56939-2024, GOST R 58412-2019, OWASP ASVS, OWASP Top 10, OWASP API Security Top 10, OWASP LLM Top 10, CIS Controls, CWE Top 25, CISQ, MISRA C/C++
- Static analysis internals — "how SAST tools actually see the code"
    - AST, IR, SSA, CFG, ICFG, dataflow, taint analysis

## Tools

Tools that implement the practices described in this note. Grouped by where they fit in the pipeline.

### Secret scanning

- **gitleaks** — scans git repositories and commit history for leaked secrets; fits pre-commit hooks and CI ([repo](https://github.com/gitleaks/gitleaks))
- **betterleaks** — secret detection across repositories and beyond git history ([repo](https://github.com/betterleaks/betterleaks))
- **trufflehog** — secret scanning with verification of found credentials against the live services ([repo](https://github.com/trufflesecurity/trufflehog))

### Supply chain

- **renovate** — automated dependency updates: fresh dependencies mean fewer known CVEs in the supply chain ([repo](https://github.com/renovatebot/renovate))

### Vulnerability scanning

- **grype** — vulnerability scanner for container images and filesystems; pairs with syft-generated SBOMs ([repo](https://github.com/anchore/grype))

### SAST

- **semgrep** — lightweight static analysis based on pattern matching: rules are written as code snippets with metavariables, so custom checks are easy to write and read ([repo](https://github.com/semgrep/semgrep), [rules registry](https://semgrep.dev/explore))
- **CodeQL** — GitHub's semantic static analysis engine: code is extracted into a queryable relational database (an IR in the sense of the [static analysis internals](#static-analysis-internals) section), and vulnerabilities are found by querying it in QL — a declarative query language; taint tracking is built into the language (`DataFlow::hasFlow`), with per-framework source/sink/sanitizer model libraries; free for open-source research and use on public repos ([repo](https://github.com/github/codeql), [docs](https://codeql.github.com/docs/), [cli](https://github.com/github/codeql-cli-binaries/tree/main), [cli doc](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities/scan-from-the-command-line/set-up-codeql-cli), [bundle](https://github.com/github/codeql-action/releases))
- **SonarQube** — code quality and security platform: scans ~30 languages for bugs, vulnerabilities and code smells, enforces "quality gates" in CI, maps findings to CWE, OWASP Top 10, STIG; deep taint analysis requires a commercial edition ([repo](https://github.com/SonarSource/sonarqube), [site](https://www.sonarsource.com/products/sonarqube/))

## SBOM

Software Bill of Materials — a machine-readable inventory of components in an artifact. Generators:

- **trivy** — vulnerability and SBOM scanner for containers, filesystems and repositories; can emit CycloneDX/SPDX reports ([repo](https://github.com/aquasecurity/trivy))
- **syft** — SBOM generator from container images and directories, with CycloneDX/SPDX output ([repo](https://github.com/anchore/syft))
- **cdxgen** — CycloneDX SBOM generator with support for many languages and package managers ([repo](https://github.com/CycloneDX/cdxgen))

## Static analysis internals

- **AST (Abstract Syntax Tree)** — tree representation of the code's syntactic structure, built by the parser; drops syntax noise (braces, semicolons), keeping only structure. Basis for structural pattern matching in SAST: rules search for code shapes instead of regexes (semgrep, tree-sitter); also the source for metavariables and data flow extraction. Limitation: per-file, per-language, no cross-file context
- **IR (Intermediate Representation)** — normalized, language-independent form that code is lowered into after parsing, so one analysis engine works over many languages. Typical forms: SSA (each variable assigned once — makes data flow explicit), call graphs, CFGs. Examples: CodeQL database, LLVM IR, Joern CPG. Deep taint analysis and cross-file findings require the IR level, which is why they sit in commercial SAST engines (e.g., semgrep Pro)
- **SSA (Static Single Assignment)** — form of IR in which every variable is assigned exactly once: on reassignment a new version is created (`x1`, `x2`, ...), and at control-flow merge points (where different versions of a variable meet) a special φ-function (phi node) picks the right version depending on the path taken. Key property: use and definition are directly linked — each use refers to exactly one definition, so def-use chains come for free without running reaching-definitions analysis; dataflow through branches becomes explicit in the φ-nodes. This makes SSA the standard substrate for modern analyses (constants propagation, liveness, taint tracking becomes "follow the version chain"). Prerequisite for building SSA: dominance frontiers computed over the CFG. Examples: LLVM IR is in SSA form, CodeQL and Joern use SSA-based representations
- **CFG (Control Flow Graph)** — graph where nodes are basic blocks (straight-line sequences of instructions with no jumps except at the end) and edges are possible transfers of control (branches, loops, calls, returns). Shows all paths execution can take; entry block → ... → exit block. Used for: unreachable code detection, dominance analysis, path-sensitive checks (a check before a use on all paths vs. some), loop analysis, and as the backbone over which dataflow analysis is computed. Builds on IR; combined with a call graph gives the interprocedural view
- **ICFG (Interprocedural CFG)** — extension of the CFG for the whole program: per-procedure CFGs connected by call edges (caller → callee at each call site) and return edges (callee back to caller). Makes the analysis interprocedural — a value can be tracked into a function and back, which is exactly what cross-file and cross-function vulnerability detection needs (e.g., tainted data passed as an argument). Cost: much larger graph, so practical engines use call graphs to prune and analyze only reachable code
- **Dataflow analysis** — a family of static techniques that compute facts about how values propagate through the program over the CFG/ICFG: which definitions reach which uses (reaching definitions), where a variable is live (liveness), what constant a variable can hold (constant propagation). Formulated as fixpoint computation: facts are propagated along graph edges until nothing changes (monotone framework, worklist algorithm). In SAST it powers things like "variable used uninitialized", "null dereference possible", and is the foundation layer for taint analysis
- **Taint analysis** — specialized dataflow analysis tracking "tainted" data: sources (entry points of untrusted input — HTTP params, DB reads, env vars) propagate taint through assignments, string operations, and function calls (ICFG call/return edges), until they reach sinks (dangerous operations — SQL query, command exec, file path, HTML output). If tainted data reaches a sink without passing through a sanitizer (escaping, parameterized queries), a vulnerability is reported (SQL injection, XSS, RCE, path traversal). This is the core engine of SAST vulnerability detection (CodeQL, Joern, semgrep Pro, Checkmarx, Fortify); rule quality comes down to a good source/sink/sanitizer model per framework

### Analysis tooling

- **ssadump** — Go SSA-form builder/dump tool from `golang.org/x/tools/go/ssadump` (part of `golang.org/x/tools`): prints a Go program reconstructed into SSA form, function by function, with φ-nodes at control-flow merge points — the fastest way to see SSA on a real language without touching LLVM ([repo](https://pkg.go.dev/golang.org/x/tools/go/ssa))
- **callgraph** — Go call graph construction tool from `golang.org/x/tools/cmd/callgraph`: builds and renders the interprocedural call graph of a Go program (via RTA or CHA algorithms), output as text, DOT (Graphviz) or numbered edges; a hands-on example of the call graph concept from the IR/ICFG entries above ([repo](https://pkg.go.dev/golang.org/x/tools/cmd/callgraph))

## Maturity models

Assess how mature the secure development processes are within an organization and provide a growth roadmap.

- **OWASP SAMM** — prescriptive, OWASP
    - Holistic AppSec: Governance → Design → Implementation → Verification → Operations (5 functions, 15 practices)
    - 3 maturity levels per practice
- **BSIMM** — descriptive, Synopsys (formerly Cigital)
    - Benchmarking: what other companies actually do (4 domains, 12 practices, 116+ activities)
    - 3 levels per activity
- **DSOMM** — prescriptive, OWASP
    - DevSecOps specifics: integrating security into DevOps pipelines (5 dimensions)
    - 4 levels
- **DAF** — prescriptive, Jet Security (Russia)
    - Combines BSIMM + SAMM + DSOMM + GOST 56939-2024, adapted to Russian realities
    - Includes mapping to other frameworks, FTE calculators, roadmap
    - Levels 0-4 (Basic → Advanced)

Key difference: SAMM says "what should be", BSIMM — "what others actually do", DSOMM focuses on DevOps practices, DAF tries to combine everything and add Russian context. [Source](https://habr.com/ru/companies/owasp/articles/817241/), [DAF repo](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework)

## Process frameworks / SDL

Describe how to embed security into the software development lifecycle — from requirements to release and incident response.

### Microsoft SDL

- Original process framework that started the AppSec industry
- 7 components: 5 phases (Requirements → Design → Implementation → Verification → Release) + 2 cross-cutting (Training, Response)
- Includes:
    - Threat modeling ([STRIDE](#stride))
    - Safe deployment process (staged release through "rings")
    - Final Security Review before release
- [Source](https://learn.microsoft.com/en-us/compliance/assurance/assurance-microsoft-security-development-lifecycle), [Wikipedia](https://en.wikipedia.org/wiki/Microsoft_Security_Development_Lifecycle)

### NIST SSDF (SP 800-218)

- NIST recommendations, de facto standard for software supplied to US government customers
- 4 practice groups, 19 practices, 42 tasks
    - **PO** — Prepare the Organization (people, processes, tools)
    - **PS** — Protect the Software (defending code and builds from tampering)
    - **PW** — Produce Well-Secured Software (secure design, code, dependencies, testing)
    - **RV** — Respond to Vulnerabilities (vulnerability response)
- Methodology-agnostic — maps to any SDLC
- Version 1.1 plus supplement SP 800-218A for generative AI
- [Source](https://csrc.nist.gov/projects/ssdf)

### BSA Framework for Secure Software

- Risk-oriented, outcome-based framework from the Business Software Alliance
- 3 directions:
    - Secure Development
    - Security Capabilities
    - Secure Lifecycle Management
- Focused on providing a common language for suppliers, customers, and regulators

### SAFECode

- Set of foundational secure development practices from a non-profit association (Microsoft, Oracle, Adobe, etc.)
- Not a framework per se, but a source of best practices that SSDF and BSA build upon

### GOST R 56939-2024

- Russian standard "Development of secure software. General requirements"
- Used as a checklist for assessing processes, especially in the context of FSTEC
- DAF contains a mapping to this GOST

## Supply chain security

Protecting the software supply chain: build integrity, provability of origin, assessment of dependency risk.

### SLSA (Supply-chain Levels for Software Artifacts)

- Framework from OpenSSF (originally Google) that assesses the maturity of the supply chain process
- Since v1.0 the specification is split into **tracks**: each track measures one aspect and has its own levels, so progress in one area does not block another
    - **Build track** — trustworthiness and completeness of artifact provenance
    - **Source track** — trustworthiness of how a source revision was created (added in v1.2)
- **Build track** — describes how trustworthy the provenance of an artifact is:
    - **L0** — no requirements, represents the lack of SLSA
    - **L1** — provenance exists (build platform, process, top-level inputs), may be unsigned
    - **L2** — signed provenance generated by a hosted build platform on dedicated infrastructure; verification validates the signature
    - **L3** — hardened build platform: runs cannot influence each other, signing secrets unavailable to build steps
- **Source track** — describes trust in the source revision and the controls enforced on it:
    - **L1** — version controlled: source lives in a modern VCS
    - **L2** — history and provenance: branch history is continuous and immutable, the SCS issues source provenance attestations
    - **L3** — continuous technical controls: technical controls on protected references are enforced and evidenced
    - **L4** — two-party review: every change to protected branches is approved by two trusted persons
- Levels are communicated with attestations: **provenance** (raw evidence) and **VSA** (verification summary attestation, the summarized verdict)
- [Source](https://slsa.dev/spec/v1.2/), [tracks](https://slsa.dev/spec/v1.2/tracks), [v1.0 levels rationale](https://slsa.dev/spec/v1.0/levels)

### OpenSSF Scorecard

- Automated tool: scans a GitHub repository and gives a 0-10 score across ~19 checks
- Critical — Branch Protection, Dangerous Workflows, Binary Artifacts, Pinned Dependencies, Token Permissions
- Quality — Code Review, SAST, Fuzzing, CI Tests, Signed Releases
- Maintenance — Maintained, Contributors, Security Policy, Vulnerabilities

### Additional tools

- **in-toto** — specification for supply chain attestations
- **Sigstore** — artifact signing infrastructure (cosign, rekor)
- **CycloneDX / SPDX** — SBOM (Software Bill of Materials) formats
- **GUAC** (Graph for Understanding Artifact Composition) — dependency graph analysis

Relationship: SLSA defines "how trustworthy provenance and source process should be", Scorecard — "how good the repository itself is". Scorecard can be used as a gate when choosing dependencies.

### Containers

- [How to build a custom Java image](https://github.com/lebmax/java-custom-container) — best practices for building minimal and secure Java container images

## Approaches and practices

### Paved Road + Guardrails

- Concept popularized by Netflix and AWS
- Not a framework in the classic sense, but an approach to organizing DevSecOps
- **Paved Road** — "the asphalted road": a set of ready-made tools, templates, and CI/CD pipelines with built-in security. The developer follows it and gets security "out of the box"
- **Guardrails** — rails: automatic controls that prevent insecure actions (policy-as-code, admission controllers, SAST gate, secret scanning in pre-commit)
- **Principle:** security by default, not opt-in. It is easier for developers to follow the secure path than to bypass it
- **Mapping to other frameworks**
    - CISA Secure by Design = paved road as an operational definition
    - SLSA L2/L3 = one of the guardrail contracts
- [Source](https://www.secureworld.io/industry-news/security-guardrails-matter-appsec)

### Shift Left

- Basic principle: move security checks left in the lifecycle — the earlier a vulnerability is found, the cheaper it is to fix
- Not a standalone framework, but the philosophical foundation for all the others

## Standards and checklists

- **OWASP Top 10** (OWASP)
    - Top 10 web application risks. The de facto starting point
- **OWASP API Security Top 10** (OWASP)
    - Top 10 API risks
- **OWASP LLM Top 10** (OWASP)
    - Generative AI and LLM risks
- **CWE Top 25** (MITRE)
    - Top 25 dangerous software weaknesses
- **CIS Controls** (Center for Internet Security)
    - Prioritized set of protective measures (18 controls)
- **ISO/IEC 27034** (ISO)
    - International application security standard: processes, trust levels, ASC (Application Security Controls)
    - Adopted in Russia as GOST R ISO/IEC 27034-1-2014
- **Russian Federation GOST R 56939-2024**
    - Secure software development, general requirements
- **Russian Federation GOST R 58412-2019**
    - Security threats in software development
- **Russian Federation GOST R ISO/IEC 12207-2010**
    - System and software engineering. Software life cycle processes (IDT)
- **GOST R 50922-2006**
    - Protection of information. Basic terms and definitions
- **Russian Federation GOST R 57628-2017**
    - Information technology. Security techniques. Guide for the production of Protection Profiles and Security Targets
- **CISQ** (Consortium for IT Software Quality)
    - Standards for automated code quality measurement (Security, Reliability, Maintainability, Performance)
- **MISRA C/C++** (MISRA)
    - Secure coding standards for C/C++ (embedded, automotive)
- **OWASP ASVS** (OWASP)
    - Detailed application security requirements: 3 priority-based levels, ~350 requirements in 17 chapters
    - Used for verification and pentesting

### OWASP ASVS (Application Security Verification Standard)

Open standard from OWASP — a detailed catalogue of security requirements and controls for verifying the security of web applications and APIs at the development and testing stages. Unlike [OWASP Top 10](#standards-and-checklists), which only names the most common risks, ASVS provides a granular checklist of verifiable requirements that an application "must meet".

- **Purpose** — to serve as:
    - A checklist for developers and architects when designing secure-by-default applications
    - A basis for security code review, pentesting, and acceptance testing
    - A reference for procurement and contracts (the customer can demand "ASVS Level 2 compliance")
    - A baseline for secure CI/CD pipelines (requirements can be turned into automated tests)
    - A basis for secure development training (positive mechanisms instead of "top 10 of what not to do")
- **Structure (5.0)** — ~350 requirements divided into 17 chapters, each chapter further divided into sections:
    - **V1** Encoding and Sanitization
    - **V2** Validation and Business Logic
    - **V3** Web Frontend Security
    - **V4** API and Web Service
    - **V5** File Handling
    - **V6** Authentication
    - **V7** Session Management
    - **V8** Authorization
    - **V9** Self-contained Tokens
    - **V10** OAuth and OIDC
    - **V11** Cryptography
    - **V12** Secure Communication
    - **V13** Configuration
    - **V14** Data Protection
    - **V15** Secure Coding and Architecture
    - **V16** Security Logging and Error Handling
    - **V17** WebRTC
- **Documentation requirements** — each chapter may start with a section of documentation requirements: the organization must document its security decisions (allowed file types, permissions model, session rules), and those decisions are verified separately from the implementation. This keeps requirements flexible instead of prescriptive
- **Verification levels** — three priority-based, cumulative levels; to comply with a level you must meet all requirements of that level and the ones below it:
    - **Level 1** — ~20% of requirements: critical, first-layer-of-defense controls against common attacks. The minimum starting point; not necessarily verifiable by black-box pentesting alone
    - **Level 2** — ~50% of requirements: most applications should target this level; less common attacks or protections that need preconditions; L2 compliance means implementing ~70% of all requirements
    - **Level 3** — ~30% of requirements: defense-in-depth and hard-to-implement controls; the goal for the highest-risk applications (finance, healthcare, critical infrastructure)
    - The level for an application is chosen by the organization based on its own risk analysis, not prescribed by the standard
- **Requirement identifiers** — `<chapter>.<section>.<requirement>`, e.g. `1.2.5`; a stable reference must include the version: `v5.0.0-1.2.5`
- **Release strategy** — `Major.Minor.Patch`: a major release reorganizes everything and renumbers requirements, a minor one adds/removes requirements keeping numbering, a patch one only removes or relaxes requirements
- **How it relates to other documents**
    - Extends and operationalizes **OWASP Top 10** by mapping each Top-10 risk to concrete ASVS requirements.
    - Forms a pair with **OWASP MASVS** (Mobile Application Security Verification Standard) — the same approach adapted for mobile apps.
    - Used alongside **OWASP Testing Guide (WSTG)** — ASVS says "what to verify", WSTG says "how to test it"; implementation guidance lives in the **OWASP Cheat Sheet Series**.
    - Can be embedded into SDL (e.g., Microsoft SDL, NIST SSDF `PW` group) as the verification criteria for the "Verification" phase.
    - Maps to **ISO/IEC 27034** trust levels and Application Security Controls (ASC), and to **NIST SSDF** `PW.6` "Review approved software components" and `RV.1` vulnerability response.
- **Practical use**
    - Turn each requirement into an automated test (unit, integration, or pipeline gate) — this is how ASVS becomes part of the Paved Road.
    - Use the levels as acceptance criteria: the contract states "the application must pass ASVS L2", and the report shows which controls are met/missing.
    - As a scope for [threat modeling](#threat-modeling): the requirements list helps check that countermeasures cover all the standard threats.
    - Fork the standard per organization: drop irrelevant chapters (WebRTC, OAuth, GraphQL), keep traceability of requirement IDs
- Current version: **ASVS 5.0.0** (published 30 May 2025; full rework of chapters, priority-based levels, documentation requirements). [Project page](https://owasp.org/www-project-application-security-verification-standard/), [repo](https://github.com/OWASP/ASVS), [PDF](https://github.com/OWASP/ASVS/raw/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf)

## Threat modeling

Structured process of finding threats, attacks, vulnerabilities, and countermeasures at the design stage — before code is written. Answers four questions:

1. What are we building?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good job?

- Part of Shift Left: cheaper to fix a design flaw than a shipped vulnerability
- Not a one-off document — the model is updated when the architecture changes
- Inputs: architecture diagrams, Data Flow Diagrams (DFD), assets, entry points, trust boundaries
- Generic steps
    1. Decompose the system — draw the DFD, mark trust boundaries, entry points, assets
    2. Identify threats — per element and per data flow
    3. Determine countermeasures — map each threat to a control (mitigate, transfer, accept, eliminate)
    4. Assess and prioritize — rank by risk
    5. Validate — verify the model against the implementation, track findings

### STRIDE

Threat classification from Microsoft; each letter maps to a violated security property and to a DFD element where it applies.

- **S**poofing — impersonating a user or component → Authentication
- **T**ampering — unauthorized modification of data or code → Integrity
- **R**epudiation — denying that an action took place → Non-repudiation
- **I**nformation disclosure — exposure of data to unauthorized parties → Confidentiality
- **D**enial of service — making a resource unavailable → Availability
- **E**levation of privilege — gaining more rights than granted → Authorization

DFD mapping (which letter to consider on which element):

- External entity → Spoofing, Repudiation
- Process → all six
- Data store → Tampering, Information disclosure, Repudiation, Denial of service
- Data flow → Tampering, Information disclosure, Denial of service

STRIDE-per-element is the practical variant: walk every DFD element and ask only the relevant letters.

### DREAD

Risk-rating model for already-identified threats (Microsoft, now deprecated). Each criterion is scored 1–10, the risk is the average.

- **D**amage — how bad is the impact if the threat is realized?
- **R**eproducibility — how easy is it to reproduce the attack?
- **E**xploitability — how much skill/effort does the attack require?
- **A**ffected users — how many users are impacted?
- **D**iscoverability — how easy is it to find the vulnerability?

Criticism: highly subjective scores, no clear thresholds, poor reproducibility between teams. Superseded by CVSS and bug bars (severity gates) in modern practice; still useful as a quick, memorable ranking heuristic.

### PASTA

**P**rocess for **A**ttack **S**imulation and **T**hreat **A**nalysis — risk-centric, attacker-centric methodology aligned with business objectives. Seven stages:

1. Define objectives — business goals and risk appetite
2. Define technical scope — technologies, infrastructure, dependencies
3. Application decomposition — DFD, assets, trust boundaries
4. Threat analysis — relevant threat actors, TTPs (ATT&CK/CAPEC)
5. Vulnerability and weakness analysis — CVEs/CWEs, controls gaps
6. Attack modeling and simulation — attack trees, exploitation paths
7. Risk and impact analysis — residual risk, prioritized countermeasures

Key difference from STRIDE: PASTA starts from business impact and simulates real attacker paths, so it produces better prioritization at the cost of more effort.

### Other methodologies

- **Trike** — risk-based, security-centric; emphasizes acceptable-risk levels and a formal requirement model
- **VAST** — Visual, Agile, and Simple Threat modeling; scales to Agile/DevOps, two model types (application and operational)
- **LINDDUN** — privacy threat modeling (Linkability, Identifiability, Non-repudiation, Detectability, Disclosure, Unawareness, Non-compliance)
- **Attack trees** — hierarchical decomposition of an attacker's goal into sub-goals and steps
- **OCTAVE** — organizational, self-directed risk/threat assessment (also listed under risk management)
- **MITRE ATT&CK / CAPEC** — knowledge bases of adversary tactics, techniques, and attack patterns used as input for threat analysis

### Threat modeling tooling

- Microsoft Threat Modeling Tool — DFD-based, STRIDE-per-element, free
- OWASP Threat Dragon — open-source, DFD + STRIDE/LINDDUN, web and desktop
- IriusRisk, ThreatModeler — commercial, threat libraries plus automation
- pytm — "threat modeling as code" (Python, DFD from code, CI-friendly)

## Risk management

### Risk calculation

- The amount of risk = the probability of the event × the amount of damage
- Probability of an event = the probability of a threat × the magnitude of the vulnerability
- ALE = SLE × ARO

### Vulnerability registries

- **CVE** (Common Vulnerabilities and Exposures) — publicly disclosed security flaws
- **CWE** (Common Weakness Enumeration) — catalog of common software weakness types

### Risk analysis process

1. Asset identification — identify all assets within the system scope
2. Asset valuation — determine the criticality and value of each asset
3. Threat identification — identify potential threats to each asset
4. Vulnerability identification — identify weaknesses in the security controls
5. Risk probability and impact assessment — evaluate the likelihood of threats and their business impact
6. Cost assessment — estimate potential damage costs and the cost of security measures
7. Recommendation generation — produce prioritized recommendations for risk mitigation

### Risk assessment

- **CVSS** (Common Vulnerability Scoring System) — open standard for scoring vulnerability severity (0–10)

### Qualitative analysis

The risk is described by a set of qualitative attributes:

| Attribute | Description |
| --- | --- |
| Risk | identified risk item |
| Description | nature and context of the risk |
| Probability | likelihood of occurrence |
| Impact | consequences if realized |
| Result | overall risk level (e.g. low, medium, high) |
| Risk mitigation measures | actions to reduce or eliminate the risk |

### Quantitative analysis

Quantitative risk indicators:

| Metric | Formula / meaning |
| --- | --- |
| **ALE** (Annual Loss Expectancy) | SLE × ARO |
| **SLE** (Single Loss Expectancy) | asset value × exposure factor |
| **EF** (Exposure Factor) | percentage of asset loss from a single incident |
| **ARO** (Annualized Rate of Occurrence) | expected frequency of incidents per year |

Static analysis methods:

- **Trend analysis** — examining data over time to predict future patterns
- **Regression analysis** — modeling relationships between variables
- **Time series analysis** — analyzing time-ordered data points
- **Bayesian analysis** — updating probabilities as new evidence emerges
- **Monte Carlo** — simulating risk outcomes through random sampling

### Combined analysis

- **OCTAVE** (Operationally Critical Threat, Asset, and Vulnerability Evaluation) — self-directed risk assessment methodology
- **FAIR** (Factor Analysis of Information Risk) — quantitative risk analysis taxonomy
- **RMF** (NIST Risk Management Framework) — structured risk management process (categorize, select, implement, assess, authorize, monitor)
- **ISO/IEC 27005** — international standard for information security risk management
- **ENISA Risk Management Framework** — European framework for risk assessment and management
- **COBIT** (Control Objectives for Information and Related Technologies) — IT governance and management framework
- **Risk IT Framework** — IT risk management extension to COBIT
- **ISO 31000** — international standard for generic risk management

### Information security architecture

- Access control mechanisms
- Threat monitoring and management systems
- Data protection measures
- Measures to comply with regulatory requirements
