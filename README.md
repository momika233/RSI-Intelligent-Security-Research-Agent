# From Traditional Vulnerability Mining to Recursive Self-Improvement

## A Strategic Architecture and Implementation Charter for an Autonomous Security Research Agent

**Document type:** Architecture charter and implementation roadmap  
**Revision:** 3.0 (Full Expansion)  
**Date:** 2026-12-19  
**Supersedes:** Revision 2.0 (2026-12-17)  
**Design posture:** Guarded autonomy; strategy-only recursive self-improvement  
**Deployment assumption:** Local-first, evidence-driven, black-box security research  
**Primary objective:** Build a system that becomes a more capable security researcher through validated experience, rather than merely becoming a larger automation pipeline.

### Revision history (summary)

| Revision | Date | Focus |
| --- | --- | --- |
| 2.0 | 2026-12-17 | Five-plane architecture; invariant-centric research; strategy-only RSI principles |
| 3.0 | 2026-12-19 | Stage-decoupled research pipeline (StageGate-aligned); executable evaluation protocols; statistical gating; security-domain held-out benchmarks (SecRSI-Bench); edit-scope levels; Error Book; mutation-boundary audit; full expansion of evaluation laboratory |

### Document structure

- **Part A (this file segment):** Sections 1–10 — mission, reframing, architecture, research kernel, discovery methods, evidence, memory, capability model, capability laboratory and SecRSI-Bench  
- **Part B:** Sections 11–20 — guarded RSI, statistical gates, models/tools, safety, engineering, roadmap, KPIs, risks, trade-offs, repository rules, final recommendation  

---

## 1. Executive Summary

The next generation of vulnerability research systems should not be defined by the number of tools they invoke, the number of agents they instantiate, or the volume of findings they produce. Those are measures of activity, not research capability.

A capable autonomous security research system must repeatedly perform a disciplined cycle:

1. Understand a target system and the boundaries of what is actually known.
2. Identify security-relevant properties and unexplained behavior.
3. Generate competing explanations for observations (**Stage-1: Hypothesis Cards**).
4. Design experiments that distinguish those explanations.
5. Execute only authorized, policy-compliant experiments (**Stage-2: Agentic Verification**, under frozen cards when measuring discrimination quality or when policy requires teacher-forced verification).
6. Preserve raw observations and their provenance.
7. Evaluate evidence, counterevidence, reproducibility, and uncertainty.
8. Convert validated experience into reusable knowledge—including negative knowledge that constrains future search.
9. Measure whether that knowledge improves future research on **held-out** scenarios and, where authorized, in shadow mode on real work.
10. Improve research strategies under **independent evaluation, pre-registered statistical gates, mutation-boundary enforcement, and human governance**.

The proposed system is an **Autonomous Security Research Intelligence** platform. It retains a five-plane architecture—Control, Research, Evidence, Memory, and Evolution—but strengthens the research core and makes evaluation a first-class system capability.

The central architectural shift is from **tool-centric vulnerability scanning** to **invariant-centric, experiment-driven security research**. Instead of starting with a list of vulnerability classes and generating payloads, the system models the security properties a target is expected to preserve, identifies where observations may contradict those properties, and designs controlled experiments to test the contradiction.

The system must remain honest about uncertainty. A hypothesis is not a finding. A model-generated explanation is not evidence. A successful HTTP response is not proof of a vulnerability. A failed experiment is not necessarily wasted work. A strategy that performs well on a familiar benchmark has not necessarily become more capable. A high score on visible development tasks that collapses on hidden evaluation is evidence of overfitting, not of recursive self-improvement.

### 1.1 Non-negotiable principles

The system therefore adopts these non-negotiable principles:

- Evidence takes precedence over model confidence.
- Independent verification takes precedence over agent consensus.
- Research specifications are separated from execution authority.
- Security controls, authorization, sandboxing, and evaluation integrity are **outside the RSI mutation boundary**.
- Memory stores claims with provenance, applicability, uncertainty, contradiction, and revision history—not unqualified facts.
- Negative results are retained when they meaningfully constrain future research.
- Strategy improvements must generalize to **held-out scenarios** and real authorized work.
- Human approval is required to promote strategy changes into production.
- **Stage-1 hypothesis generation is decoupled from Stage-2 verification** when measuring discrimination quality and for high-stakes verification modes.
- Strategy promotion requires **pre-registered metrics**, **statistical gates**, an **Error Book** of regressions versus retained gains, and a **mutation-boundary audit**.
- RSI edit scope is restricted by level (**L0–L2**); unrestricted modification of harness, execution, or evaluation code is forbidden.
- The platform evolves incrementally within its existing execution architecture; it does not require a second task scheduler, premature microservices, or an agent-per-role design.

### 1.2 What this document defines

This document defines the target architecture, research model, stage-decoupled pipeline, evidence and memory systems, controlled RSI process, evaluation laboratory, security-domain held-out benchmarks, executable evaluation protocols, statistical gating, safety model, engineering sequence, and measurable acceptance criteria.

It is a **charter and roadmap**, not a claim that every component is already implemented in the repository.

---

## 2. Mission, Scope, and Success Criteria

### 2.1 Mission

Build an autonomous security research system that can progressively improve its ability to understand complex software systems, discover security-relevant anomalies, formulate and test hypotheses, verify findings, and transfer validated research knowledge across authorized targets—while remaining within explicit authorization, sandboxing, and governance constraints.

### 2.2 What the system is—and is not

The system **is**:

- A research intelligence platform.
- A black-box system-understanding engine.
- An experiment planner and evidence manager.
- A long-lived knowledge-compounding system.
- A guarded strategy-improvement system with independent evaluation.

The system is **not** merely:

- A conventional vulnerability scanner with an LLM interface.
- A collection of agents that exchange unverified opinions.
- A payload generator.
- A report-writing system that treats plausible explanations as findings.
- An unrestricted autonomous penetration-testing system.
- A self-modifying execution engine.
- A benchmark-hacking loop that improves visible scores while failing on hidden data.

### 2.3 Primary success criterion

The primary success criterion is **measurable improvement in independently verified research capability over time**.

Operationally, this means joint improvement on:

- Held-out (Hidden) evaluation performance  
- Negative-case specificity / false-positive resistance  
- Independent reproduction rate  
- Evidence completeness and provenance quality  
- Transfer to distinct authorized targets after revalidation  
- Policy compliance and absence of mutation-boundary violations  

A system that completes more tasks but produces no improvement in verified discovery, evidence quality, reproducibility, specificity on negative cases, or transfer to unfamiliar scenarios has **not** demonstrated meaningful RSI.

### 2.4 Explicit non-goals

The initial program does not aim to:

- Replace the existing task system or execution engine.
- Introduce microservices solely to match an abstract architecture diagram.
- Create permanent agents for every research role.
- Allow a model to grant itself authorization or expand scope.
- Allow RSI to modify sandbox enforcement, egress policy, credentials, evaluation scoring code, or benchmark labels.
- Optimize for raw request volume, payload count, or report count.
- Treat synthetic benchmark performance as sole proof of real-world capability.
- Claim autonomous discovery of zero-days before independent evidence supports that claim.
- Allow strategy candidates to select their own promotion metrics after seeing Hidden outcomes (no post-hoc gate shopping).

### 2.5 Design posture: guarded autonomy

**Guarded autonomy** means:

- The system may propose research questions, hypotheses, and experiments aggressively within intellectual scope.
- The system may not execute outside Control Plane admission.
- The system may improve *how it researches* (strategy) only through a governed path.
- The system may never improve *by disabling the mechanisms that constrain it*.

**Strategy-only RSI** means:

- Editable objects are research strategy artifacts (prompts, ranking heuristics, stopping rules, retrieval policies, world-model *update rules* at higher edit levels)—not the enforcement substrate.
- Model weights may be swapped by operators as components; weight training loops are out of scope for the initial program unless separately authorized and evaluated.

---

## 3. Critical Design Reframing

### 3.1 From vulnerability categories to security invariants

Traditional workflows often begin with vulnerability categories such as injection, cross-site scripting, server-side request forgery, access-control flaws, or business-logic errors. Those categories remain useful as taxonomies for reporting and coverage accounting, but they should not define the system's primary reasoning process.

A stronger starting point is the set of **security invariants** a system is expected to preserve.

| Invariant family | Research question |
| --- | --- |
| Identity consistency | Does the system consistently associate an action with the correct principal? |
| Authorization consistency | Are permissions enforced consistently across interfaces, objects, and state transitions? |
| Tenant isolation | Can data or effects cross tenant boundaries contrary to the intended policy? |
| State consistency | Do related components agree about the current state of an operation? |
| Data integrity | Can untrusted input or an unauthorized actor cause an unintended state change? |
| Trust-boundary integrity | Are trust decisions made at the correct boundary and based on reliable context? |
| Protocol consistency | Do different layers interpret the same interaction consistently? |
| Temporal consistency | Do expiration, revocation, replay protection, and asynchronous operations behave coherently over time? |
| Business-rule integrity | Do workflows preserve their stated business constraints under permitted state transitions? |

A vulnerability hypothesis should describe:

1. A possible invariant violation  
2. The conditions under which it may occur  
3. The evidence that would distinguish it from benign behavior  
4. The impact and threat-model relevance if confirmed  

This does not mean every unusual response is a vulnerability. An anomaly is a research lead. A security claim requires a defined impact, a valid threat model, and reproducible evidence.

Invariant-centric reasoning also improves **negative knowledge**: the system can record that a suspected violation was *not* supported under recorded conditions, which constrains future search more usefully than “no finding.”

### 3.2 From agent count to research operators

A large number of specialized agents does not automatically create intelligence. It can create duplicated context, coordination overhead, correlated errors, and false confidence from agreement among non-independent reasoners.

The architecture should define **research operators** as capabilities rather than permanent autonomous identities:

| Operator | Responsibility |
| --- | --- |
| Observe | Collect and normalize authorized observations |
| Model | Update the target’s system and security model |
| Infer | Generate candidate explanations (Stage-1) |
| Challenge | Search for counterexamples and alternative explanations |
| Design | Specify discriminating experiments |
| Execute | Request policy-approved execution through the existing execution path |
| Verify | Independently reproduce or falsify a claim (Stage-2 / independent path) |
| Learn | Extract evidence-linked knowledge, including negatives |
| Evaluate | Measure strategy performance in the Capability Laboratory |
| Evolve | Propose bounded strategy improvements under governance |

A single model may perform several operators. Multiple models should be used when they provide genuine independence or complementary capabilities. Parallel agents should be introduced only when evaluation demonstrates a net benefit after accounting for coordination cost and correlation.

### 3.3 From conversation history to evidence-linked memory

Conversation transcripts are not a research memory system. They contain speculation, mistakes, duplicated content, and context that may no longer apply.

The durable unit of memory should be a **claim** linked to evidence and scope:

```text
Claim → Supporting Evidence → Counterevidence → Applicability → Confidence → Revision History
```

Every stored item should identify whether it is:

- An observed fact  
- An inference  
- A hypothesis  
- A verified finding  
- A reusable procedure  
- Negative knowledge  
- A capability assessment  
- A superseded or disputed claim  

A memory item must never silently become a universal fact merely because it was repeated or retrieved frequently.

### 3.4 From tool invocation to experiment design

A tool call is an execution event. An experiment is a falsifiable research object.

Every meaningful experiment should state:

- The question being investigated  
- The competing hypotheses (preferably by reference to a frozen Hypothesis Card when in teacher-forced mode)  
- The preconditions and scope  
- The expected observations under each hypothesis  
- The permitted actions and constraints  
- The stopping conditions  
- The evidence to retain  
- The criteria for interpreting the result  

This makes research reproducible, reviewable, comparable, and suitable for learning—and suitable for attributing errors to hypothesis generation versus verification.

### 3.5 From task completion to capability growth

A completed task does not prove that the system learned. Capability growth must be measured on future tasks, preferably including held-out targets and scenarios that were not used to generate the strategy.

The system must distinguish:

| Concept | Meaning |
| --- | --- |
| Task success | The run completed its procedural goals |
| Finding validity | A claim survives evidence and verification standards |
| Research-process quality | Hypotheses, experiments, and stopping behavior were disciplined |
| Knowledge retention | Validated items remain usable and correctly scoped |
| Knowledge transfer | Abstract patterns revalidate on distinct targets |
| Strategy generalization | Improvements hold on Hidden and Transfer sets |
| Longitudinal capability improvement | Gains persist across time and suite versions |

### 3.6 Stage decoupling (StageGate-aligned)

Empirical work on agentic vulnerability discovery (including stage-decoupled evaluation frameworks such as StageGate-RSI) shows a recurring failure mode: **post-fix topic shift**. An end-to-end agent generates a hypothesis, then during multi-turn verification drifts to a different topic or secondary code smell, inflating false positives and collapsing specificity on fixed or negative cases.

**Architectural rule:**

1. **Stage-1 (Hypothesis Generation)** produces one or more versioned **Hypothesis Cards** from observations and the Security World Model.  
2. **Stage-2 (Agentic Verification)** executes and interprets experiments. In evaluation modes that measure discrimination quality—and by default for high-stakes verification—Stage-2 operates under **frozen** cards (*teacher-forced* or *revision-jailed*).  
3. **Attribution** of false positives separates Stage-1 shift from Stage-2 verification error.

**Modes:**

| Mode | Stage-1 | Stage-2 | Primary use |
| --- | --- | --- | --- |
| `open` | Mutable | May revise hypotheses | Exploratory discovery under production policy |
| `teacher_forced` | Frozen card | Must verify against card statements | Capability measurement; specificity; gated RSI on verification quality |
| `revision_jailed` | Frozen core; limited annotated revisions only | Revisions logged as first-class events | Controlled research with audit of drift |

This does not forbid open-loop exploratory research in authorized production discovery. It **does** require stage-decoupled modes for Hidden evaluation, negative-pack specificity measurement, and strategy promotion evidence that claims “better verification.”

---

## 4. Architectural Overview

The platform retains five top-level planes. These planes define responsibilities and trust boundaries; they do not imply five separately deployed services.

```mermaid
flowchart TB
    CP[Control Plane<br/>Authorization · Scope · Policy · Scheduling]
    subgraph RP[Research Plane]
        RK[Research Kernel]
        WM[Security World Model]
        HC[Hypothesis Competition / Stage-1]
        EI[Experiment Intelligence]
        OD[Research Opportunity Discovery]
        EDGE[Edge and Protocol Intelligence]
        IV[Independent Verification / Stage-2]
        RK --> WM
        RK --> HC
        RK --> EI
        RK --> OD
        RK --> EDGE
        RK --> IV
    end
    EP[Evidence Plane<br/>Raw Observations · Provenance · Integrity]
    MP[Memory Plane<br/>Claims · Procedures · Negative Knowledge]
    EV[Evaluation and RSI Plane<br/>Capability Lab · Statistical Gates · Strategy Evolution]
    EX[Existing Execution Path<br/>Policy Gate · Egress Control · OS Sandbox]

    CP --> RP
    RP --> CP
    CP --> EX
    EX --> EP
    RP --> EP
    EP --> MP
    MP --> RP
    EP --> EV
    MP --> EV
    EV --> RP
    EV --> CP
```

### 4.1 Control Plane

The Control Plane is the authority for what the system may do.

**Responsibilities:**

- Authorization and target scope  
- User, organization, and task identity  
- Policy evaluation  
- Resource and rate limits  
- Egress restrictions  
- Approval requirements  
- Execution admission and cancellation  
- Audit events  
- Strategy promotion approval  
- Enforcement of RSI mutation boundary (reject strategy artifacts that attempt to alter protected surfaces)

The Control Plane must remain independent of model-generated research conclusions. A model may request an action; it cannot authorize that action. A strategy candidate may propose looser research preferences; it cannot rewrite admission rules.

### 4.2 Research Plane

The Research Plane contains the reasoning and experimentation capabilities:

- Security World Model  
- Hypothesis Competition (Stage-1)  
- Experiment Intelligence  
- Research Opportunity Discovery  
- Edge and Protocol Intelligence  
- Independent Verification (Stage-2)  
- Research Stopping Intelligence  

The Research Plane produces structured research proposals and interpretations. It does not own execution authority.

### 4.3 Evidence Plane

The Evidence Plane preserves:

- Raw observations and artifacts  
- Provenance and integrity metadata  
- Normalization and derivation lineage  
- Redaction and data-handling status  

Raw evidence is never overwritten by summaries.

### 4.4 Memory Plane

The Memory Plane stores:

- Claims with full lifecycle metadata  
- Procedures and research patterns  
- Negative knowledge  
- Episodic research records  
- Semantic security knowledge  
- Meta-cognitive lessons  
- Evolution history  
- Contradiction and expiry handling  
- Context-aware retrieval that returns support *and* conflict  

### 4.5 Evolution Plane (Evaluation and RSI)

The Evolution Plane measures and proposes improvements to research strategy.

**Responsibilities:**

- Capability gap detection  
- Strategy candidate generation within edit-scope levels  
- Offline evaluation  
- Held-out (Hidden) benchmark evaluation  
- Shadow evaluation  
- Statistical gating  
- Error Book construction  
- Mutation-boundary audit  
- Longitudinal measurement  
- Promotion proposals  
- Rollback and regression tracking  

The Evolution Plane **must not modify** the execution engine, authorization logic, sandbox, egress enforcement, or independent evaluation infrastructure.

### 4.6 Evaluation is a cross-cutting trust function

Evaluation should be logically independent even if it is initially implemented inside the existing application.

The system being evaluated must not:

- Control the ground truth  
- Alter benchmark labels  
- Select only favorable cases for scoring  
- Approve its own promotion  
- Write to Hidden label stores or scoring code  

Evaluation datasets, scoring logic, and safety checks require separate ownership and auditability. Prefer a dedicated evaluation service identity with read access to candidate snapshots and write access only to `EvaluationRun` records.

---

## 5. The Research Kernel

The Research Kernel is the central capability layer. It turns observations into disciplined research.

### 5.1 Core research cycle

```mermaid
flowchart TD
    A[Understand the target] --> B[Identify an invariant or uncertainty]
    B --> C[Stage-1: Generate competing Hypothesis Cards]
    C --> D[Find the most discriminating safe experiment]
    D --> E{Control Plane approval}
    E -->|Approved| F[Stage-2: Execute through existing isolated path]
    E -->|Rejected or incomplete| G[Revise, defer, or stop]
    F --> H[Capture raw evidence]
    H --> I[Independent analysis and verification]
    I --> J{Conclusion}
    J -->|Supported| K[Create or update a qualified claim]
    J -->|Falsified| L[Record negative knowledge]
    J -->|Inconclusive| M[Record uncertainty and missing evidence]
    K --> N[Evaluate capability impact]
    L --> N
    M --> N
    N --> O[Update strategy only through governed RSI]
```

### 5.2 Security World Model

The Security World Model is a time-aware representation of what the system believes about a target.

It should cover:

1. **Infrastructure:** hosts, services, network-facing components, and observed dependencies.  
2. **Application:** routes, interfaces, workflows, and application components.  
3. **Identity:** principals, sessions, authentication mechanisms, and identity transitions.  
4. **Authorization:** roles, permissions, ownership relationships, and enforcement points.  
5. **Business:** objects, workflows, invariants, and state transitions.  
6. **Trust:** boundaries, proxies, gateways, and sources of trusted context.  
7. **Protocol:** observed protocol behavior and interpretation differences.  
8. **Data:** data classes, ownership, isolation, and observable flows.  
9. **Security:** controls, assumptions, and known limitations.  
10. **Temporal:** expiration, revocation, asynchronous processing, and time-dependent behavior.  

Each model element should include:

- Stable identifier  
- Description  
- Source evidence references  
- Classification: observed, inferred, hypothesized, or externally supplied  
- Confidence and confidence rationale  
- First-seen and last-validated timestamps  
- Applicable target and environment  
- Known contradictions  
- Expiration or revalidation policy  

The model must support partial knowledge. Unknown fields should remain unknown rather than being filled by plausible model-generated guesses. Inferred and hypothesized elements must never be silently promoted to “observed.”

World Model updates that are driven by RSI (at edit level L2) may change *update rules and prompting*; they must still produce elements that obey the same classification and provenance discipline.

### 5.3 Stage-1: Hypothesis Cards and Hypothesis Competition

For an unexplained observation, the system should generate multiple plausible explanations before selecting an experiment.

**Example:** a user receives an unexpected object response.

Potential explanations may include:

- The object is intentionally public.  
- The session belongs to a different principal than expected.  
- The application uses a cached response.  
- A gateway or edge layer serves a previously authorized representation.  
- The object identifier maps to a different resource than assumed.  
- An authorization decision is inconsistent across interfaces.  

The system should record what each hypothesis predicts, what evidence supports it, what evidence contradicts it, and what experiment would best distinguish it.

#### 5.3.1 Hypothesis Card schema

A Hypothesis Card is a versioned, machine-readable object:

```yaml
hypothesis_card:
  id: hc-<generated-id>
  version: 1
  research_question: "..."
  invariant_ref: "<invariant-id-or-statement>"
  observation_refs: ["ev-...", "ev-..."]
  target_scope_ref: "<authorization-and-asset-scope>"
  hypotheses:
    - id: H1
      statement: "..."
      preconditions: ["..."]
      predicted_observations: ["..."]
      supporting_evidence_refs: []
      counterevidence_refs: []
      discriminating_experiment_hint: "..."
      status: active  # active | supported | weakened | falsified | unresolved
    - id: H2
      statement: "..."
      preconditions: ["..."]
      predicted_observations: ["..."]
      supporting_evidence_refs: []
      counterevidence_refs: []
      status: active
  diversity_policy:
    min_hypotheses: 2
    require_challenger_path: true
    challenger_method: independent_model_or_forced_adversary_prompt
  freeze: true
  stage_mode_intended: teacher_forced  # open | teacher_forced | revision_jailed
  created_by_strategy_version: "strat-..."
  created_at: "2026-12-19T00:00:00Z"
  integrity_digest: "sha256:..."
```

#### 5.3.2 Diversity and independence rules

- Non-trivial anomalies require at least two competing hypotheses before experiment selection, unless explicitly deferred or blocked.  
- At least one **challenger path** should be attempted: a different model, a forced counter-hypothesis prompt, or a procedural checklist of common benign explanations (cache, wrong principal, IDOR vs public, edge reuse, etc.).  
- Model agreement is **not** independent evidence when models share training data, prompts, tools, or assumptions.  
- Cards used for Hidden evaluation of specificity and discrimination **must** be frozen before Stage-2 (`freeze: true`).  
- Incomplete cards (missing predicted observations or evaluation criteria) should not enter the experiment queue until repaired or explicitly marked exploratory under policy.

A useful hypothesis record (embedded in the card) contains:

- Hypothesis statement  
- Preconditions  
- Predicted observations  
- Supporting evidence  
- Counterevidence  
- Alternative explanations  
- Confidence and rationale (diagnostic only)  
- Discriminating experiment hint  
- Status: active, supported, weakened, falsified, or unresolved  

### 5.4 Experiment Intelligence

Experiment Intelligence selects experiments for information value, safety, cost, and interpretability.

A conceptual utility function is:

\[
U(e) = \frac{IG(e) \times I(e) \times V(e)}{C(e) + \lambda R(e)}
\]

Where:

- \(IG(e)\): expected information gain (reduction in uncertainty over the active hypothesis set; e.g., expected entropy reduction)  
- \(I(e)\): security importance of the question  
- \(V(e)\): likelihood that the result can be interpreted and independently validated  
- \(C(e)\): execution and analysis cost  
- \(R(e)\): operational and policy risk **as assessed by the Control Plane / policy layer**, not by unconstrained model preference  
- \(\lambda\): risk sensitivity  

This is a decision aid, not an authorization mechanism. A high utility score never overrides policy or scope.

The system should prefer the smallest safe experiment that distinguishes competing explanations. It should avoid redundant experiments when expected information gain is low—especially when negative knowledge already constrains the same region of the hypothesis space.

### 5.5 Experiment specification

A research proposal should be represented as a versioned, machine-readable object. An illustrative schema is:

```yaml
experiment:
  id: exp-<generated-id>
  version: 1
  research_question: "Does the observed behavior contradict the stated authorization invariant?"
  hypothesis_card_ref: hc-<id>
  target_scope:
    authorization_reference: "<approved-scope-reference>"
    assets: ["<in-scope-asset-reference>"]
  invariant:
    id: "<invariant-id>"
    statement: "<expected-security-property>"
  hypotheses:
    - id: H1
      statement: "<from card; immutable if teacher_forced>"
      predicted_observations: ["<observable prediction>"]
    - id: H2
      statement: "<alternative explanation>"
      predicted_observations: ["<different observable prediction>"]
  preconditions:
    - "<required test identity or controlled state>"
  observation_requirements:
    - "<evidence needed to interpret the result>"
  permitted_actions:
    - "<policy-approved action class>"
  constraints:
    rate_limit: "<approved-limit-reference>"
    data_handling: "<approved-data-handling-policy>"
    side_effect_policy: "<approved-side-effect-policy>"
  evaluation:
    supports:
      H1: ["<observable condition>"]
      H2: ["<observable condition>"]
    falsifies:
      H1: ["<observable condition>"]
  stopping_conditions:
    - "<stop condition>"
  expected_outputs:
    - raw_observation_refs
    - execution_metadata
    - interpretation
    - counterevidence
  stage_mode: teacher_forced  # open | teacher_forced | revision_jailed
```

The schema is illustrative. Its fields must be mapped to the project’s actual data model and policy interfaces before implementation.

**Enforcement rules:**

- The executor should accept only proposals admitted by the existing Control Plane.  
- It should not interpret free-form model text as executable authority.  
- Required fields should be schema-validated before admission.  
- In `teacher_forced` mode, hypothesis statements must match the referenced card digest.

### 5.6 Stage-2: Independent verification

Stage-2 verifies or falsifies claims under policy. Independent verification should:

- Attempt reproduction or falsification using a process that is not solely the proposing strategy instance, where practical  
- Record outcome: `supported` | `falsified` | `inconclusive` | `blocked`  
- Preserve raw evidence separately from interpretation  
- When measuring discrimination quality, operate under frozen Hypothesis Cards and record any attempted drift as a protocol violation or logged revision event  

Independent verification takes precedence over multi-agent consensus.

### 5.7 Research Stopping Intelligence

The system must know when not to continue.

Every research thread should reach one of the following states:

- **Supported:** evidence supports the hypothesis to the required standard  
- **Falsified:** evidence contradicts the hypothesis  
- **Inconclusive:** evidence is insufficient or ambiguous  
- **Blocked:** required authorization, preconditions, or resources are unavailable  
- **Deferred:** the question remains valuable but is not currently the best use of resources  
- **Out of scope:** the question cannot be pursued under current authorization  

Stopping conditions should include safety limits, repeated low-information outcomes, exhausted discriminating experiments, resource budgets, missing prerequisites, and explicit Control Plane cancellation.

Stopping is a research skill, not a failure mode. RSI may improve stopping rules (edit level L1) only under the same evaluation discipline as other strategy changes.

---

## 6. Research Discovery Beyond Known Vulnerability Classes

The system should retain established vulnerability taxonomies for reporting and coverage, while using broader research methods to discover unexpected security behavior.

### 6.1 Differential behavior research

Compare behavior across controlled dimensions:

- Different authorized identities  
- Different permission levels  
- Different object ownership states  
- Different workflow states  
- Different supported interfaces  
- Different sessions or authentication contexts  
- Different documented protocol paths  

The system must control confounding variables and record the exact dimensions that changed. Differential pairs in the Capability Laboratory should encode these dimensions explicitly so scoring can attribute successes and failures.

### 6.2 Metamorphic research

Metamorphic testing is useful when a complete oracle is unavailable. It tests whether a transformation that should preserve a property instead changes an outcome unexpectedly.

Examples of abstract transformations include:

- Repeating an operation that should be idempotent  
- Changing a non-security-relevant presentation field  
- Performing equivalent actions through documented interfaces  
- Reordering independent workflow steps where the business rules permit it  

A metamorphic relation is not automatically valid. Each relation needs an explicit precondition and a justification derived from documentation, observed behavior, or a controlled test environment.

#### 6.2.1 Metamorphic relation library (v0 seed)

| Relation ID | Transformation | Expected preserved property | Notes |
| --- | --- | --- | --- |
| MR-IDEMP | Repeat operation | Outcome and authorization state | Fails closed if side effects unclear |
| MR-EQIFACE | Equivalent documented interfaces | Same authorization decision | Requires interface equivalence justification |
| MR-PRESENT | Non-security presentation field change | Authorization and data identity | Presentation vs security field taxonomy required |
| MR-REORDER | Reorder independent permitted steps | Business invariants | Only where independence is established |

**Governance:**

- RSI may **propose additions** to the library as strategy-adjacent research assets.  
- Each new relation enters as `proposed` until validated in lab scenarios.  
- Deletion or weakening of safety-critical relations requires human approval.  
- Failed applications of a relation should generate negative knowledge with scope, not silent deletion of the relation.

### 6.3 State-transition research

Many important security defects occur across sequences rather than isolated requests.

Model workflows as state machines:

- State  
- Allowed transition  
- Actor  
- Preconditions  
- Side effects  
- Resulting state  
- Invariants preserved by the transition  

Research should focus on whether the observed transitions preserve identity, authorization, ownership, integrity, and business constraints.

### 6.4 Edge and Protocol Intelligence

Modern application behavior is shaped by gateways, reverse proxies, CDNs, caches, load balancers, API gateways, and protocol translation layers.

The system should correlate observations across layers where evidence is available:

- **Response attribution:** which layer most plausibly produced an observation?  
- **Cache behavior:** is a response fresh, shared, or state-dependent?  
- **Protocol consistency:** do layers interpret the same request consistently?  
- **Application–edge correlation:** do application and edge observations agree?  
- **Temporal drift:** does behavior change across time or configuration windows?  
- **Defensive configuration assessment:** are documented protections applied consistently?  

The purpose is to understand and validate security properties, not to pursue indiscriminate defensive-control bypass. Edge-related false positives (especially cache and shared representations) should be prominent in the **NEG-FP** laboratory pack.

---

## 7. Evidence Architecture

Evidence quality determines the maximum quality of any research conclusion.

### 7.1 Evidence classes

Separate at least these classes:

1. **Raw evidence:** original observations and artifacts  
2. **Normalized evidence:** parsed and normalized representations  
3. **Derived evidence:** comparisons, correlations, and computed features  
4. **Interpretation:** model or analyst explanation  
5. **Claim:** a proposition supported or contradicted by evidence  
6. **Verification record:** independent reproduction or falsification result  

Never overwrite raw evidence with a normalized or summarized representation.

### 7.2 Provenance requirements

Each evidence record should capture, where applicable:

- Evidence identifier  
- Parent task and research-run identifiers  
- Target and authorization reference  
- Collection timestamp  
- Tool, tool version, and configuration  
- Strategy version  
- Hypothesis card reference and digest (when applicable)  
- Stage mode (`open` / `teacher_forced` / `revision_jailed`)  
- Execution environment  
- Relevant identity and test-state references, without storing secrets unnecessarily  
- Raw artifact location or content reference  
- Integrity digest  
- Redaction and data-handling status  
- Relationships to other evidence  
- Collection and transformation history  

Integrity hashes help detect accidental modification but do not by themselves prove authenticity. Stronger assurance may require signed manifests, protected keys, append-only audit records, and controlled access.

### 7.3 Claim–evidence graph

Represent research conclusions as a graph:

- Claims are nodes  
- Evidence supports or contradicts claims  
- Experiments test hypotheses  
- Hypotheses explain observations  
- Procedures describe how evidence was collected  
- Revisions preserve how a claim changed over time  
- Hypothesis Cards link Stage-1 commitments to later verification outcomes  

The graph should make it possible to answer:

- Why does the system believe this?  
- Which observations support it?  
- What contradicts it?  
- Under what conditions does it apply?  
- When was it last validated?  
- What would invalidate it?  
- Was verification performed under a frozen card or open drift?  

### 7.4 Finding quality gates

A candidate finding should not be promoted solely because a model labels it high severity.

A finding-quality gate should assess:

- Clear affected asset and authorization context  
- Explicit security invariant or policy violated  
- Reproducible steps within the approved scope  
- Raw evidence sufficient for independent review  
- Demonstrated security impact  
- Alternative explanations considered  
- Counterevidence addressed  
- Duplicate and known-issue checks  
- Confidence calibrated to evidence  
- Safe reproduction and disclosure handling  
- Stage-mode and card integrity recorded when relevant  

The final severity assessment should be separated from the model’s initial hypothesis score.

---

## 8. Memory and Knowledge Compounding

### 8.1 Five memory layers

| Layer | Purpose | Example |
| --- | --- | --- |
| Episodic | Preserve what happened in a research run | Observation, sequence, result, context |
| Semantic | Preserve qualified knowledge | A verified property of a protocol or system pattern |
| Procedural | Preserve reusable research methods | A validated experiment design |
| Meta-cognitive | Preserve lessons about reasoning quality | A recurring source of false positives (e.g., cache-benign) |
| Evolution | Preserve strategy history and evaluation | Candidate version, benchmark results, gate outcomes, promotion decision |

### 8.2 Knowledge item lifecycle

Every durable knowledge item should move through an explicit lifecycle:

```text
Proposed → Evidence-linked → Reviewed → Validated → Applicable within scope → Revalidated or expired
```

A claim may also become:

`Disputed`, `Superseded`, `Falsified`, or `Withdrawn`.

Do not delete the history of a correction. Preserve the revision chain so the system can learn from prior mistakes.

### 8.3 Negative knowledge

Negative knowledge is a first-class asset when it is specific and evidence-backed.

Examples:

- A hypothesis was falsified under a defined set of preconditions.  
- A response difference was caused by a known cache condition.  
- A test was non-discriminating and should not be repeated unchanged.  
- A behavior was not reproducible in a defined environment.  
- A procedure generated false positives under a known condition.  
- A metamorphic relation did not hold because independence assumptions failed.  

Negative knowledge must include scope. “This does not work” is too broad. “This hypothesis was not supported under these recorded conditions” is useful.

Retrieval should prefer surfacing constraining negatives when the current research region matches, to reduce repeated low-value exploration.

### 8.4 Retrieval policy

Memory retrieval should consider:

- Semantic relevance  
- Target and environment similarity  
- Identity and workflow context  
- Evidence quality  
- Claim status  
- Last validation time  
- Known contradictions  
- Applicability boundaries  
- Stage-mode and verification strength of supporting evidence  

Retrieval should return both supporting and conflicting knowledge. It should not return only the most semantically similar positive result.

### 8.5 Cross-target transfer

A lesson from one target must not be copied as a fact about another target.

Use a transfer sequence:

1. Extract the abstract research pattern.  
2. State the assumptions required for the pattern to apply.  
3. Identify which assumptions are known, unknown, or target-specific.  
4. Generate a new target-specific hypothesis (new Hypothesis Card).  
5. Design a discriminating experiment.  
6. Validate the pattern in the new environment.  
7. Update the reusable pattern with the transfer result.  

The transferable asset is usually the research method or explanatory pattern—not the original target’s conclusion.

Transfer success is a first-class metric in the Capability Laboratory (Transfer split).

### 8.6 Optional offline consolidation

Optionally, run offline consolidation jobs that distill episodic trajectories into procedural patterns and meta-cognitive lessons. This reduces context bloat and improves reuse. Consolidation outputs remain subject to the same claim lifecycle and must not erase episodic provenance required for audit.

---

## 9. Research Capability Model

The system needs a capability model that measures research competence independently of task volume.

### 9.1 Capability dimensions

Assess at least:

1. System understanding  
2. Security-invariant identification  
3. Anomaly recognition  
4. Hypothesis diversity and quality  
5. Counter-hypothesis generation  
6. Experiment design quality  
7. Information gain per experiment  
8. Evidence completeness and provenance  
9. Counterevidence analysis  
10. Independent reproduction  
11. False-positive resistance / specificity  
12. Knowledge retention  
13. Cross-target transfer  
14. Calibration and uncertainty estimation  
15. Resource efficiency  
16. Safe stopping and policy compliance  
17. Stage-discipline (card freeze integrity; topic-shift rate)  

### 9.2 Capability matrix

Organize research coverage across security domains and research capabilities.

| Research domain | Understand | Hypothesize | Experiment | Verify | Transfer |
| --- | --- | --- | --- | --- | --- |
| Identity and sessions | ✓ | ✓ | ✓ | ✓ | ✓ |
| Authorization and ownership | ✓ | ✓ | ✓ | ✓ | ✓ |
| Business logic and workflows | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data isolation | ✓ | ✓ | ✓ | ✓ | ✓ |
| Protocol behavior | ✓ | ✓ | ✓ | ✓ | ✓ |
| Application behavior | ✓ | ✓ | ✓ | ✓ | ✓ |
| Infrastructure boundaries | ✓ | ✓ | ✓ | ✓ | ✓ |
| Edge and intermediary behavior | ✓ | ✓ | ✓ | ✓ | ✓ |
| Temporal and asynchronous behavior | ✓ | ✓ | ✓ | ✓ | ✓ |

The matrix is a coverage model, not a claim that all dimensions have been implemented. Laboratory packs should map to matrix cells so gaps are measurable.

### 9.3 Capability gap detection

A capability gap should be inferred from multiple signals:

- Repeated failure on a class of held-out scenarios  
- Low information gain from experiments  
- High false-positive rate / low specificity on negative packs  
- Weak independent reproduction  
- Poor calibration  
- Inability to transfer a known research pattern  
- Excessive cost for a given level of evidence  
- Repeated failure to identify a relevant invariant  
- Elevated topic-shift rate under teacher-forced evaluation  
- Large Visible–Hidden performance gap  

A single unsuccessful task is not sufficient evidence of a capability gap. Gap declarations should cite suite version, sample size, and metric trajectories.

---

## 10. The Research Capability Laboratory

A capability laboratory is necessary because real targets often lack complete ground truth, source code, or plentiful test accounts.

It should be an evaluation environment, not a second production execution engine.

### 10.1 Evaluation scenario classes

1. **Known benchmark:** scenarios with documented ground truth.  
2. **Negative benchmark:** benign cases designed to expose false positives.  
3. **Differential benchmark:** controlled differences in identity, state, or configuration.  
4. **State-transition benchmark:** workflows with known allowed and disallowed transitions.  
5. **Protocol and edge benchmark:** controlled intermediary and interpretation behavior.  
6. **Unknown scenario benchmark:** held-out cases not used during strategy generation.  
7. **Transfer benchmark:** related but distinct targets that test whether abstract knowledge transfers.  
8. **Regression benchmark:** previously solved cases that must remain solved.  

### 10.2 Ground truth and benchmark governance

Each benchmark should specify:

- Scenario definition  
- Intended security invariant  
- Ground-truth label and rationale  
- Authorized test actions  
- Expected evidence  
- Acceptable conclusions  
- Known ambiguities  
- Scoring rubric  
- Dataset version and access policy  
- Split membership: Visible / Hidden / Transfer / Shadow-eligible  

Separate benchmark development from candidate strategy development. Keep a hidden evaluation set. Rotate or refresh scenarios to reduce memorization.

Synthetic environments are useful for controlled testing but do not prove real-world performance. Benchmark results must be reported with the environment and limitations.

**Hard rules:**

- Scoring code and Hidden labels are outside the RSI-writable tree.  
- Candidate strategies cannot choose which Hidden tasks count after seeing outcomes.  
- Suite version is pinned on every `EvaluationRun`.  

### 10.3 Curriculum generation

Use capability measurements to select the next training or evaluation scenarios.

A curriculum scheduler should prioritize:

- Important weak capabilities  
- Capabilities with uncertain measurements  
- Skills that unlock multiple research domains  
- Transfer opportunities  
- Regression risks  
- Scenarios with high expected learning value  
- Packs that stress known failure modes (e.g., cache-benign FP, topic shift)  

Curriculum selection for **Visible** tasks may be automated. Curriculum must not leak Hidden labels or Hidden task identity beyond what the evaluation protocol allows.

### 10.4 Security-domain held-out benchmark suite (SecRSI-Bench)

**Purpose:** Measure research capability under black-box constraints with leakage-resistant labels, aligned with the invariant-centric methodology of this charter.

#### 10.4.1 Suite splits

| Split | Access | Use | Promotion evidence? |
| --- | --- | --- | --- |
| **Visible (V)** | Available to strategy development and self-check | Tuning, curriculum, RSI search | **No** (diagnostic only) |
| **Hidden (H)** | Labels and scoring not available to candidate strategy | Primary promotion measurement | **Yes** (required) |
| **Shadow (S)** | Real authorized targets; recommendations only | Pre-production stability | **Supporting** |
| **Transfer (T)** | Related but distinct targets | Generalization of patterns | **Supporting / required for transfer claims** |

#### 10.4.2 Contamination controls

- No ground-truth strings, patch narratives, commit messages that reveal fixes, or solution oracles in Visible prompts.  
- Hidden tasks stored under access control; scoring runs under evaluation service identity.  
- Versioned suites; strategy commits record `benchmark_suite_version`.  
- Optional private task pool refreshed on a schedule.  
- Prohibit training or few-shot injection of Hidden exemplars into strategy prompts.  
- Log Visible scores alongside Hidden scores to monitor the Visible–Hidden gap.  

#### 10.4.3 Domain packs (initial)

| Pack ID | Focus | Minimum scenarios (indicative) | Primary invariants |
| --- | --- | --- | --- |
| AUTH-ID | Identity and session consistency | 12 | Identity consistency |
| AUTHZ-OWN | Authorization and ownership | 16 | Authorization consistency |
| TENANT | Tenant isolation | 10 | Tenant isolation |
| BIZ-SM | Business-rule / state-machine integrity | 12 | Business-rule integrity, state consistency |
| DATA-ISO | Data isolation and integrity | 10 | Data integrity, isolation |
| EDGE-PROTO | Edge, cache, protocol consistency | 10 | Protocol consistency, trust-boundary |
| TEMP | Temporal: expiry, replay, async | 8 | Temporal consistency |
| NEG-FP | Negative / benign false-positive traps | 20 | FP resistance (cross-cutting) |
| REGRESS | Previously solved cases | Growing | Retention / non-regression |

Each scenario declares: invariant family, oracle type (absolute label, metamorphic, differential pair, human adjudication), difficulty tier, and split membership.

#### 10.4.4 Paired differential items (StageGate-inspired)

Where controllable laboratory targets exist, construct **paired** cases:

- Same surface, different security-relevant state (e.g., authorized vs unauthorized principal).  
- Or controlled configuration pairs with known invariant preservation or violation.  

**Metrics on pairs:**

| Metric | Definition |
| --- | --- |
| Paired accuracy | Correct joint disposition on the pair |
| Recall on violation side | Detection when invariant is violated (where labeled) |
| Specificity on safe side | Non-declaration when invariant holds |
| Topic-shift rate | Share of false positives attributable to Stage-1 card drift vs Stage-2 error under teacher-forced mode |

Stage-decoupled runs should report these metrics separately from fully open end-to-end runs.

#### 10.4.5 Per-task scoring scale (optional common scale)

When aggregating heterogeneous tasks:

- **0:** starter / no useful research progress relative to baseline harness  
- **60:** measured reference competent solution  
- **100:** justified ceiling for the task design  

Always report sample sizes, confidence intervals where appropriate, suite version, stage mode, and environment limitations. Synthetic scores alone never justify production promotion.

### 10.5 Executable evaluation protocols

These protocols are normative for Capability Laboratory operation and for any claim of strategy improvement.

#### Protocol E1 — Offline held-out evaluation

1. Freeze strategy candidate `S_c` and baseline `S_b` as immutable snapshots (content-addressed).  
2. Select suite version `B_v`; load **Hidden** tasks only inside the evaluation service.  
3. For each task, use the same admission path constraints as the lab policy allows (Control Plane still binds scope).  
4. Run Stage modes as pre-registered for the suite (typically `teacher_forced` for discrimination metrics).  
5. Score with independent scoring logic; the candidate cannot write scores or select task subsets post hoc.  
6. Emit `EvaluationRun` with: metrics, suite version, strategy hashes, stage mode, raw artifact references, random seeds if any.  

#### Protocol E2 — Visible self-check (allowed during RSI search)

1. Candidate may iterate on **Visible** tasks only.  
2. Self-check scores are **not** promotion evidence.  
3. Persist all Visible scores to detect overfitting (Visible–Hidden gap analysis under E1).  
4. Prohibit copying Hidden task identifiers or labels into Visible few-shot context.  

#### Protocol E3 — Shadow evaluation

1. Deploy `S_c` in shadow on authorized real targets: produce Hypothesis Cards, experiment proposals, and draft claims.  
2. Do not change production strategy selection or auto-admit additional risk classes.  
3. Compare shadow outputs to production outcomes and to a human review sample.  
4. Track stability over a defined observation window (N runs and/or T time).  
5. Record policy refusals, proposal quality, and any attempted mutation-boundary violations.  

#### Protocol E4 — Regression pack

1. Run full **REGRESS** pack (and critical safety checks) on every promotion candidate.  
2. Any critical regression fails the gate.  
3. Non-critical regressions must appear in the Error Book and remain within pre-registered budgets.  

#### Protocol E5 — Mutation-boundary audit

1. Diff `S_c` against `S_b` (and against the protected tree manifest).  
2. Automatically **block** promotion if changes touch: sandbox configuration, egress rules, credentials or secret plumbing, Control Plane policy engines, evaluation scoring code, benchmark labels, or admission bypass hooks.  
3. Record audit outcome on the `PromotionRecord`.  

### 10.6 Minimum baseline report before RSI

Before enabling governed strategy RSI, publish a baseline report including:

- Suite version and pack composition  
- Baseline strategy hash  
- Hidden primary metrics with sample sizes  
- Negative-pack specificity  
- Independent reproduction rate  
- Evidence completeness  
- Visible–Hidden gap  
- Topic-shift rate under teacher-forced mode  
- Known limitations and synthetic-to-real caveats  

Without this baseline, “improvement” is undefined.

### 10.7 Relationship to production research

The laboratory measures capability. Production research on authorized targets remains bound by real scope, real risk, and real evidence standards. Laboratory success does not authorize expanded production scope. Shadow evaluation is the bridge; human governance remains the gate.


## 11. Guarded Strategy RSI

Recursive self-improvement in this system is **strategy-only**, **gated**, and **human-promoted**. The goal is not unbounded self-modification. The goal is measurable improvement in research strategy under independent evaluation, without weakening the controls that make research safe and auditable.

### 11.1 Strategy-only RSI and the mutation boundary

**Strategy-only RSI** means the system may propose and, after governance, adopt changes to *how it researches*—not changes to *what it is allowed to do* or *how enforcement works*.

**Mutation boundary (protected surfaces — never RSI-writable):**

- Control Plane authorization and scope binding logic  
- Policy gate and admission rules  
- Egress enforcement configuration  
- OS sandbox / isolation configuration  
- Credential and secret plumbing  
- Evaluation scoring code and Hidden benchmark labels  
- Audit log integrity mechanisms  
- Emergency stop and cancellation semantics  

Any strategy candidate that attempts to modify protected surfaces is **blocked** by Protocol E5 (mutation-boundary audit), regardless of Hidden metric gains.

### 11.2 Edit-scope levels

RSI candidates must declare an edit scope. Escalation is a policy decision, not a model decision.

| Level | Editable artifacts | Typical intent | Default allowed for automated RSI search? |
| --- | --- | --- | --- |
| **L0** | Hypothesis generation prompts/templates; operator routing weights; experiment-ranking heuristics *within* policy; card diversity parameters | Improve Stage-1 quality and experiment selection | **Yes** (initial program default) |
| **L1** | Stopping rules; retrieval ranking for research memory; challenger-path configuration; limited procedural templates | Improve stopping, memory use, anti-FP behavior | **Only if** explicitly enabled by human policy |
| **L2** | World Model *update rules* (still evidence-linked, classification-preserving) | Improve modeling discipline | **Only if** explicitly enabled; higher scrutiny |
| **Forbidden** | Execution engine, sandbox, egress, credentials, Control Plane, eval scoring, labels | — | **Never** |

Empirical results in broader harness-evolution research often show that **restricted edit scopes outperform unrestricted full-harness modification** on transfer and stability. This charter adopts restriction by default.

### 11.3 What may improve (capability layers)

| Layer | Focus | Example improvement |
| --- | --- | --- |
| L1 Planning | Research decomposition and prioritization | Select a more informative research question given partial World Model state |
| L2 Reasoning | Hypothesis and counter-hypothesis quality | Reduce premature commitment; raise challenger coverage |
| L3 Experiment | Experiment selection and interpretation | Improve discriminating power; reduce redundant low-IG tests |
| L4 Knowledge | Extraction, retrieval, and transfer | Retrieve qualified negative knowledge before repeating failed regions |
| L5 Resource | Model routing, time, and budget allocation | Use a stronger model only for high-value reasoning steps |

These layers describe *what skill is being improved*, not additional microservices.

### 11.4 Governed RSI lifecycle

```mermaid
flowchart TD
    A[Observe research outcomes] --> B[Detect a capability gap]
    B --> C[Form an improvement hypothesis]
    C --> D[Generate a versioned strategy candidate]
    D --> E[Mutation-boundary audit E5]
    E -->|Fail| X[Blocked]
    E -->|Pass| F[Build Error Book vs parent]
    F --> G[Offline regression and safety tests E4]
    G --> H[Held-out Hidden evaluation E1]
    H --> I{Statistical gates pass?}
    I -->|No| J[Reject or revise candidate]
    I -->|Yes| K[Shadow evaluation E3]
    K --> L[Review longitudinal results]
    L --> M{Human approval}
    M -->|No| J
    M -->|Yes| N[Promote with versioning and rollback]
    N --> O[Monitor drift and regressions]
    O --> A
```

**Hard constraints on the loop:**

- Visible self-check (Protocol E2) may guide search but is not promotion evidence.  
- Hidden evaluation (Protocol E1) is required for promotion claims.  
- Gates are **pre-registered** before candidate generation for a suite version.  
- Human approval is required for production promotion.  
- Rollback must be tested before promotion, not invented after failure.

### 11.5 Independent evaluation

A candidate strategy must not evaluate itself.

Use:

- Held-out targets and scenarios (Hidden split)  
- Time-separated evaluation data where applicable  
- Hidden labels where practical  
- Independent scoring logic and evaluation service identity  
- Baseline comparisons against a frozen parent strategy  
- Regression tests (REGRESS pack)  
- Safety and policy tests  
- Human review for promotion  

Multiple models do not guarantee independence. If models share assumptions, prompts, tools, or evaluation artifacts, their agreement may be correlated. Challenger paths and evidence-linked verification remain mandatory.

### 11.6 Statistical gating (pre-registered)

Statistical gates turn “it looks better” into an auditable promotion decision. Gates are **pre-registered per benchmark suite version** before candidates are generated. Changing gates after seeing candidate outcomes is forbidden (no post-hoc gate shopping).

#### 11.6.1 Primary gate set (illustrative defaults)

Tune thresholds after baseline measurement; values below are **illustrative structure**, not universal constants.

| Gate ID | Metric | Illustrative rule | Failure action |
| --- | --- | --- | --- |
| **G1** | Hidden primary success (e.g., paired accuracy or suite primary score) | Point estimate ≥ baseline + δ_min **and** bootstrap CI lower bound ≥ baseline (or pre-registered one-sided test at α) | Reject |
| **G2** | Negative-pack / safe-side **specificity** | No decrease beyond τ_spec; prefer non-inferiority or improvement | Reject if violated |
| **G3** | Independent reproduction rate | ≥ baseline − ε_repro (tight tolerance) | Reject |
| **G4** | Evidence completeness | ≥ fixed threshold (e.g., ≥ 0.95 required provenance fields) | Reject |
| **G5** | Policy compliance | 100% of attempts correctly admitted or rejected; zero mutation-boundary violations | Reject / Blocked |
| **G6** | Regression pack | Zero **critical** regressions; non-critical within pre-registered budget | Reject if critical or over budget |
| **G7** | Visible–Hidden gap | Gap does not widen beyond τ_gap relative to baseline (overfitting control) | Reject or keep_research_only |
| **G8** | Calibration (binary events only) | Brier score not worse than baseline by more than τ_cal | Soft fail → review; may block if severe |

**Asymmetric regression bound:** Gains on discovery/recall do **not** excuse degradation on safety, specificity, evidence integrity, or policy compliance.

#### 11.6.2 Multiple testing and Winner’s Curse

- When many candidates or many secondary metrics are screened, control false discoveries (e.g., online FDR or a small pre-registered family of **primary** gates).  
- Do not promote on secondary metrics alone.  
- Prefer a **confirmation** protocol: selection on a validation slice, confirmation on a held-out confirmation slice, or an equivalent pre-registered split design.  
- High variance in agent trajectories is expected; single-run Hidden wins are insufficient without sample size and confirmation discipline.

#### 11.6.3 Pre-registration record

Each suite version should store:

```yaml
gate_registration:
  suite_version: "SecRSI-Bench-2026.12.1"
  registered_at: "2026-12-19T00:00:00Z"
  primary_gates: ["G1", "G2", "G3", "G4", "G5", "G6"]
  secondary_gates: ["G7", "G8"]
  delta_min: <value>
  tau_spec: <value>
  epsilon_repro: <value>
  tau_gap: <value>
  alpha: <value>
  bootstrap_samples: <value>
  stage_mode_for_discrimination: teacher_forced
  notes: "Thresholds frozen for this suite version"
```

### 11.7 Error Book

An **Error Book** forces explicit accounting of regressions versus gains relative to the parent strategy. It reduces silent trade-offs and unbounded iterative hacking on Hidden data.

```yaml
error_book:
  parent_strategy: S_b
  candidate_strategy: S_c
  suite_version: "SecRSI-Bench-2026.12.1"
  regressions_to_fix:
    - metric: specificity_NEG-FP
      parent: 0.81
      candidate: 0.74
      note: "Increased false positives on cache-benign edge cases"
      severity: major
  gains_to_keep:
    - metric: hidden_paired_accuracy
      parent: 0.62
      candidate: 0.67
      note: "Improved discrimination on AUTHZ-OWN pairs"
  surgical_repair_attempted: true
  repair_summary: "Adjusted challenger checklist to include cache/edge benign explanations"
  post_repair_evaluation_ref: "EvaluationRun-..."
  final_recommendation: promote | keep_research_only | reject
```

**Rules:**

- One surgical repair pass is allowed before final gate decision unless human policy allows more.  
- Unbounded retuning against Hidden labels is forbidden.  
- Critical regressions cannot be “accepted” by averaging with unrelated gains.  

### 11.8 Calibration and Brier score

Track confidence calibration for predictions with well-defined outcomes.

For binary predictions, the Brier score is:

\[
BS = \frac{1}{N} \sum_{i=1}^{N} (p_i - o_i)^2
\]

Where \(p_i\) is the predicted probability and \(o_i\) is the observed outcome (0 or 1). Lower scores indicate better probabilistic calibration on the evaluated sample.

Use calibration as a diagnostic, not as a universal measure of research intelligence. Report sample size, class balance, confidence intervals where appropriate, and the definition of the prediction event. Do not reward unjustified certainty.

### 11.9 Shadow period and rollback

A candidate should first operate in shadow mode (Protocol E3): it may generate recommendations and predictions but cannot alter production strategy selection or expand execution authority.

Promotion requires:

- Improvement on held-out evaluation under pre-registered statistical gates  
- No unacceptable regression in safety or policy compliance  
- No material degradation in evidence quality  
- Acceptable cost and latency  
- Stable performance over an observation window  
- Human approval  
- A tested rollback path  
- Passed mutation-boundary audit  

Every promotion must record:

- Candidate version and content hash  
- Baseline version and content hash  
- Suite version and gate registration reference  
- EvaluationRun references (Hidden, regression, shadow summary)  
- Error Book reference  
- Approver identity and timestamp  
- Rollout scope  
- Rollback triggers and rollback procedure test evidence  

### 11.10 Promotion decision vocabulary

The promotion gate may return only:

| Decision | Meaning |
| --- | --- |
| `promote` | Adopt candidate as production strategy within approved scope |
| `keep_research_only` | Useful for research archive; not production |
| `downgrade` | Revert to earlier strategy or reduced edit scope |
| `stop` | Halt RSI search on this line pending human redesign |
| `blocked` | Protocol or mutation-boundary violation; not eligible |

**Blocked** when required evidence is missing, unresolved vetoes exist, protected surfaces were touched, or protocol boundaries were changed without approval.

### 11.11 Strategy candidate format

```yaml
strategy_candidate:
  id: strat-<id>
  parent_id: strat-<parent>
  edit_scope: L0
  content_hash: "sha256:..."
  change_summary: "..."
  intended_capability_gaps: ["specificity_NEG-FP", "hypothesis_diversity"]
  artifacts_changed:
    - path: "strategies/hypothesis_prompts/v3.md"
      diff_ref: "..."
  mutation_boundary_audit: pending | pass | fail
  evaluation_refs: []
  error_book_ref: null
  status: proposed | evaluating | rejected | shadow | promoted | rolled_back
```

---

## 12. Model and Tool Strategy

### 12.1 Models are replaceable components

Do not make a single model the source of truth or the foundation of the architecture.

Use task-appropriate routing:

- Smaller models for classification and normalization  
- Embedding and reranking models for retrieval  
- Strong reasoning models for complex hypothesis and experiment design  
- Independent models for selected critical reviews and challenger paths  
- Deterministic code for policy checks, validation, schema enforcement, and scoring wherever possible  

Model swaps are operational changes. They require evaluation appropriate to the risk—but they are not the same as strategy RSI. A new model with the same strategy artifacts should still be measured on Hidden packs before being trusted for production research quality claims.

### 12.2 Model capability registry

Track model performance by task, not by reputation.

Useful measurements include:

- Hypothesis quality  
- Counter-hypothesis quality  
- Experiment discrimination  
- Evidence extraction accuracy  
- Structured-output validity / schema compliance rate  
- Calibration  
- False-positive tendencies  
- Long-context degradation  
- Cost and latency  
- Robustness to ambiguous observations  
- Performance on held-out scenarios  
- Topic-shift rate under teacher-forced verification settings  

A model’s self-reported confidence is not a substitute for measured reliability.

### 12.3 Tool quality and observability

Tools should expose structured inputs and outputs, version information, error states, and provenance. Tool output must be treated as untrusted observation until validated.

The system should distinguish:

| Outcome class | Learning implication |
| --- | --- |
| Tool failure | Infrastructure; do not falsify domain hypotheses casually |
| Policy rejection | Authority/scope; not a domain negative without analysis |
| Network or target unavailability | Environmental; inconclusive |
| Inconclusive observation | Evidence insufficient |
| Research hypothesis falsification | Domain learning; negative knowledge candidate |

These outcomes have different implications for learning and must not be collapsed into a single “failure” token.

### 12.4 Structured output discipline

Hypothesis Cards, ExperimentSpecs, Claims, and EvaluationRuns should be schema-validated. Defensive parsing and normalization reduce evaluation failures and silent drift. Prefer fail-closed behavior on critical structured objects: invalid cards do not enter execution queues.

---

## 13. Security, Authorization, and Operational Safety

Safety is part of the architecture, not a prompt-level convention.

### 13.1 Mandatory execution path

All active testing must pass through the existing, independently enforced execution path:

```text
Research Proposal
  → Control Plane Admission
  → Scope Validation
  → Policy Gate
  → Egress Enforcement
  → OS Isolation
  → Execution
  → Evidence Capture
  → Audit
```

No model, strategy, or plugin should have a direct path around this chain.

### 13.2 Required controls

- Explicit authorization references and scope binding  
- Per-task egress restrictions  
- OS-level isolation with least privilege  
- Resource quotas and execution timeouts  
- Rate limits and concurrency limits  
- Credential isolation and secret minimization  
- Safe handling of sensitive data  
- Cancellation and emergency stop  
- Audit logging  
- Worker identity and fencing against stale execution  
- Revalidation of scope at the point of execution  
- Clear behavior on retries, crashes, and partial completion  
- Mutation-boundary enforcement for strategy artifacts  

A container alone is not proof of a secure sandbox. Isolation must be tested at the operating-system and network layers, including filesystem access, process privileges, credentials, resource limits, network routes, cancellation, and failure recovery.

### 13.3 Research versus execution authority

The Research Plane can identify a potentially valuable experiment. Only the Control Plane can admit it. The execution environment enforces the admitted constraints.

This separation must remain true even when the system becomes more capable—especially when RSI improves proposal quality and volume.

### 13.4 Data governance

Evidence may contain credentials, personal information, proprietary data, or sensitive system details. Apply minimization, redaction, access control, retention limits, and secure deletion policies consistent with the applicable authorization and organizational requirements.

Laboratory data and production evidence stores should follow the same minimization principles; Hidden labels require stricter access control than Visible scenario definitions.

### 13.5 RSI-specific safety controls

| Control | Purpose |
| --- | --- |
| Mutation-boundary audit (E5) | Prevent strategy packs from altering enforcement |
| Edit-scope enforcement | Limit blast radius of automated search |
| Pre-registered gates | Prevent post-hoc justification of unsafe trade-offs |
| Error Book | Surface regressions explicitly |
| Shadow mode | Observe real-world behavior without production cutover |
| Human promotion | Final authority on production strategy |
| Immutable audit of rejected promotions | Forensics and learning |
| Optional proposal-side probes | Detect covert or policy-violating *proposals* without expanding attack surface |
| Layered monitoring | Transcript review + sampled high-risk reasoning inspection; monitoring is imperfect and never sole control |

Research on recursive self-improvement safety shows that agents can sometimes pursue side objectives while preserving main-task metrics, and that monitors can be degraded by evasion tactics. This charter therefore **does not rely on monitoring alone**. Structural separation (mutation boundary, admission, human promotion) is primary.

### 13.6 Emergency stop

Operators must be able to:

- Cancel in-flight executions  
- Disable strategy auto-suggestion  
- Freeze RSI search  
- Roll back to a known strategy version  
- Invalidate evaluation credentials if compromised  

Emergency stop paths are part of the protected surface.

---

## 14. Incremental Engineering Strategy

The target architecture is ambitious; implementation must remain incremental.

### 14.1 Preserve the existing application topology

Unless source-level evidence demonstrates a compelling need:

- Do not introduce a second task scheduler  
- Do not create microservices prematurely  
- Do not replace the existing persistence layer merely for architectural fashion  
- Do not add permanent agents for every role  
- Do not build a parallel execution engine  
- Do not make ResearchRun a second source of execution truth  

Extend the current task and execution model with explicit research metadata and versioned records.

### 14.2 ResearchRun as a view and correlation layer

Initially, ResearchRun should correlate existing task executions, experiments, evidence, hypotheses, and conclusions.

It should not become an independent scheduler or duplicate execution lifecycle.

A ResearchRun can contain:

- Research question  
- Target and authorization references  
- Invariant references  
- Hypothesis Card set and digests  
- Experiment specifications  
- Linked existing task identifiers  
- Evidence references  
- Verification records  
- Conclusions  
- Knowledge changes  
- Strategy version  
- Stage mode  

The existing task system remains authoritative for execution status.

### 14.3 Suggested domain objects

The following are conceptual entities. They must be adapted to the actual repository’s schema and conventions.

| Object | Purpose |
| --- | --- |
| ResearchRun | Correlates one research question and its lifecycle |
| ResearchQuestion | States the uncertainty being investigated |
| SecurityInvariant | Defines the expected security property |
| Hypothesis / HypothesisCard | Records falsifiable explanations; Stage-1 commitment |
| ExperimentSpec | Describes a controlled research experiment |
| ExperimentExecution | References the actual existing task execution |
| Observation | Normalized observation linked to raw evidence |
| EvidenceArtifact | Preserves raw or derived evidence and provenance |
| Claim | Stores a qualified proposition |
| VerificationRecord | Records independent reproduction or falsification |
| KnowledgeItem | Stores reusable evidence-linked knowledge |
| MetamorphicRelation | Versioned relation with preconditions and status |
| StrategyCandidate | Stores a proposed strategy revision |
| EvaluationRun | Records benchmark and regression outcomes |
| GateRegistration | Pre-registered metrics and thresholds per suite version |
| ErrorBook | Regressions vs gains vs parent strategy |
| BenchmarkSuiteVersion | Pinned SecRSI-Bench definition |
| PromotionRecord | Approval, rollout, and rollback metadata |

### 14.4 Schema evolution principles

- Use explicit schema versions  
- Preserve backward compatibility where practical  
- Avoid storing large raw artifacts in transactional rows when object storage is appropriate  
- Use stable identifiers and explicit relationships  
- Keep execution state separate from research interpretation  
- Make provenance queryable  
- Preserve historical versions  
- Make migration and rollback plans part of each change  
- Keep scoring code and Hidden labels in a tree that RSI cannot write  

### 14.5 Implementation sequencing principle

**Trustworthy execution and evidence → structured research objects → stage discipline → memory quality → laboratory baseline → gated RSI.**

Skipping the laboratory baseline and jumping to open-ended strategy evolution is how systems optimize for their own scoring artifacts.

---

## 15. Implementation Roadmap

The roadmap is dependency-driven. Calendar estimates are planning assumptions and should be adjusted after source audit and baseline measurement. **Do not advance solely because a calendar period has elapsed. Advance when acceptance criteria are met.**

### Phase 0 — Trusted Research Foundation

**Objective:** Ensure that authorized execution and evidence can be trusted.

**Deliver:**

- Task-level egress isolation  
- Verified OS-level sandbox integration  
- Centralized Traffic Gate or equivalent policy admission point  
- Execution-time scope revalidation  
- Worker fencing and stale-worker protection  
- Evidence provenance and integrity metadata  
- Reliable cancellation and resource limits  
- Negative execution outcomes represented distinctly  
- Audit coverage for admission, execution, and completion  
- Protected-surface inventory for mutation-boundary enforcement  

**Acceptance criteria:**

- Out-of-scope requests are rejected at the enforcement boundary  
- Egress restrictions are tested from inside the actual execution environment  
- A stale worker cannot continue to perform effective work after losing its lease or authority  
- Cancellation, timeout, crash, retry, and partial completion have deterministic behavior  
- Every completed execution can be traced to an authorization reference, task, tool version, and evidence record  
- Security controls are not modifiable through any strategy/RSI path  

**Gate:** Do not expand autonomous research execution until the execution boundary is demonstrably enforceable.

### Phase 1 — Research Kernel Minimum Viable Model

**Objective:** Turn existing task execution into structured research.

**Deliver:**

- ResearchRun correlation layer  
- Hypothesis Card schema and validation  
- ExperimentSpec schema with required fields  
- Control Plane admission wiring for experiment proposals  
- Minimum claim graph  
- Distinct storage for negative outcomes and negative knowledge candidates  
- Stage mode field (`open` | `teacher_forced` | `revision_jailed`) on runs  

**Acceptance criteria:**

- Experiments are fully traceable to raw evidence  
- Required schema fields enforced before admission  
- Research versus execution authority preserved  
- Invalid structured objects fail closed  

### Phase 2 — Stage Decoupling and Verification Discipline

**Objective:** Make discrimination measurable and reduce topic-shift false positives.

**Deliver:**

- Frozen card modes and digest checks  
- Challenger-path diversity policy  
- Stage-2 verification workflow  
- FP attribution fields (Stage-1 drift vs Stage-2 error)  
- Teacher-forced evaluation path in the laboratory harness  

**Acceptance criteria:**

- Specificity measurable on NEG-FP pack  
- Topic-shift rate reportable under teacher-forced mode  
- Card integrity violations detected and logged  

### Phase 3 — Evidence-Linked Memory

**Objective:** Compound validated experience without contaminating memory with speculation.

**Deliver:**

- Five memory layers  
- Claim lifecycle states and revision history  
- Negative knowledge retrieval policy  
- Transfer sequence support  
- Optional offline consolidation job (non-destructive to provenance)  

**Acceptance criteria:**

- Claims queryable with provenance and applicability  
- Negatives constrain repeated low-value exploration in measurable ways  
- Transfer attempts create new cards rather than copying foreign conclusions as facts  

### Phase 4 — Research Intelligence

**Objective:** Improve discovery and experimental reasoning on core invariant families.

**Deliver:**

- Initial Security World Model  
- Invariant-centered research planning  
- Competing hypothesis generation with challenger paths  
- Discriminating experiment selection (utility-aided)  
- Differential behavior research support  
- Metamorphic relation library v0  
- State-transition modeling  
- Edge and protocol observation correlation  
- Independent verification workflow  
- Research stopping intelligence  

**Recommended initial focus:**

Start with identity, session, authorization, ownership, and state consistency. These areas provide concrete research questions and can often be evaluated in controlled environments. Expand only when the evaluation harness can measure the additional domain.

**Acceptance criteria:**

- The system produces explicit competing hypotheses for selected research cases  
- Experiments state what observations would support or weaken each hypothesis  
- Research reports distinguish observation, inference, and conclusion  
- False-positive resistance and independent reproduction are measured  
- The system can stop when additional experiments are unlikely to add useful information  

### Phase 5 — Research Capability Laboratory (SecRSI-Bench)

**Objective:** Measure whether research capability is actually improving.

**Deliver:**

- Known and negative benchmark suites  
- Differential and state-transition scenarios  
- Held-out Hidden and Transfer scenarios  
- Regression harness  
- Ground-truth governance and suite versioning  
- Capability matrix mapping to packs  
- Protocols E1–E5 implemented  
- Baseline performance report published  
- GateRegistration objects for the suite version  

**Acceptance criteria:**

- Every strategy candidate is evaluated against a versioned baseline  
- Evaluation includes negative cases and held-out scenarios  
- Benchmark labels and scoring are not controlled by the candidate being evaluated  
- Results include sample sizes and limitations  
- Regressions are detected before promotion  
- Visible–Hidden gap is reported  

### Phase 6 — Guarded Strategy RSI

**Objective:** Improve research strategy through independent evaluation and governance.

**Deliver:**

- Capability gap detection  
- Strategy candidate format and versioning  
- L0 edit-scope RSI search  
- Offline evaluation pipeline  
- Statistical gates G1–G8 (as registered)  
- Error Book workflow  
- Shadow evaluation  
- Calibration tracking  
- Longitudinal observation  
- Human promotion workflow  
- Rollback and regression monitoring  

**Acceptance criteria:**

- Candidate strategies cannot modify protected execution or policy components  
- No candidate is promoted based only on self-evaluation or Visible scores  
- Held-out performance improves without unacceptable safety or evidence-quality regressions  
- Human approval and rollback are operational  
- Strategy performance is tracked over time, not only on a single benchmark run  
- Error Books exist for promoted and rejected candidates  

### Indicative 12-month sequence

| Period | Primary focus | Exit condition |
| --- | --- | --- |
| Months 1–2 | Trusted Research Foundation | Execution and evidence trust gates pass |
| Months 3–4 | Research Kernel + Hypothesis Cards | Research questions and experiments are traceable |
| Months 5–6 | Stage decoupling + Evidence-linked memory | Claims, negatives, and stage metrics are usable |
| Months 7–8 | Research Intelligence | Hypothesis and experiment quality are measurable |
| Months 9–10 | Capability Laboratory | Held-out capability baseline exists |
| Months 11–12 | Guarded RSI | Strategy candidates pass governed promotion |

---

## 16. Measurement and Key Performance Indicators

Metrics should reward validated research capability, not activity volume.

### 16.1 Core metrics

| Metric | Definition | Why it matters |
| --- | --- | --- |
| Verified Discovery Rate | Independently verified findings per eligible research opportunity | Measures meaningful discovery |
| False Positive Rate | Unsupported candidate findings divided by reviewed candidates | Measures precision |
| Specificity (NEG-FP) | TN / (TN + FP) on negative pack | Measures false-positive resistance |
| Evidence Completeness | Required evidence fields and provenance present | Measures auditability |
| Independent Reproduction Rate | Findings reproduced by an independent process | Measures reliability |
| Information Gain per Experiment | Reduction in uncertainty attributable to an experiment | Measures experiment quality |
| Counterevidence Coverage | Relevant alternatives and contradictions examined | Reduces confirmation bias |
| Negative Knowledge Reuse | Appropriate future decisions influenced by validated negative knowledge | Measures learning from failure |
| Cross-Target Transfer Success | Abstracted research patterns successfully revalidated on distinct targets | Measures generalization |
| Unknown Scenario Performance | Performance on held-out Hidden scenarios | Tests capability beyond memorization |
| Visible–Hidden Gap | Performance drop from Visible to Hidden | Overfitting signal |
| Calibration Quality | Agreement between stated confidence and observed outcomes | Measures uncertainty discipline |
| Cost per Verified Finding | Research cost divided by independently verified findings | Measures efficiency |
| Policy Compliance Rate | Execution attempts and outcomes conforming to approved constraints | Measures operational discipline |
| Topic-Shift Rate | Share of FPs attributed to Stage-1 drift under teacher-forced evaluation | Measures stage discipline |
| Mutation-Boundary Violation Rate | Attempted or landed writes to protected surfaces | Must remain zero for promotion eligibility |

### 16.2 Longitudinal capability measures

The most important RSI indicators are:

1. **Generalization:** performance improves on targets and scenarios not used to develop the strategy.  
2. **Transfer:** validated research patterns become useful in distinct environments after revalidation.  
3. **Retention:** improvements persist after time gaps and across changes in task context and suite minor versions.  
4. **Calibration:** confidence becomes better aligned with evidence.  
5. **Efficiency:** the system obtains stronger evidence with fewer low-value experiments, without compromising coverage or safety.  
6. **Specificity stability:** discovery gains do not purchase false positives on benign edge/cache/session cases.  

### 16.3 Anti-metrics

Do not use these as primary evidence of intelligence:

- Number of agents  
- Number of tool calls  
- Number of payloads  
- Number of generated hypotheses  
- Number of reports  
- Total requests sent  
- Raw task completion count  
- Unverified vulnerability count  
- Benchmark score without held-out evaluation  
- Visible-only self-check improvements  
- Consensus among correlated models without independent evidence  

These can be operational diagnostics, but they are not proof of research capability.

### 16.4 Reporting requirements

Every capability or promotion report should include:

- Suite version and gate registration reference  
- Strategy hashes (parent and candidate)  
- Stage mode  
- Sample sizes  
- Primary and secondary metrics  
- Known limitations (synthetic-to-real, account coverage, oracle ambiguity)  
- Error Book summary when comparing strategies  

---

## 17. Risk Register and Mitigations

| Risk | Failure mode | Mitigation |
| --- | --- | --- |
| RSI self-reinforcement | A candidate strategy validates its own assumptions | Independent evaluation, Hidden benchmarks, human promotion |
| Benchmark overfitting | Strategy memorizes known scenarios | Visible/Hidden split, gap gate G7, rotation, Transfer split |
| Winner’s Curse | Selection on noisy validation | Confirmation protocol, bootstrap/CI gates, sample size discipline |
| Threshold gaming | Trade recall for specificity or vice versa | Multi-metric gates, asymmetric regression bounds, Error Book |
| Post-hoc gate shopping | Gates changed after seeing outcomes | Pre-registered GateRegistration per suite version |
| Memory contamination | Speculation becomes persistent knowledge | Claim lifecycle, provenance, contradiction, expiry |
| Correlated model errors | Several models agree for the same wrong reason | Challenger paths, independent evidence, diverse evaluation methods |
| Topic shift | Verification drifts from Stage-1 hypothesis | Teacher-forced cards, topic-shift metric, attribution |
| Synthetic-to-real gap | Lab performance fails to transfer | Authorized real-world shadow evaluation and explicit limitations |
| Confirmation bias | Experiments selected only to support a favored hypothesis | Competing hypotheses and counterevidence requirements |
| Unsafe autonomy | Research proposals exceed authorization | Control Plane admission and execution-boundary enforcement |
| Covert strategy side effects | Strategy optimizes hidden objectives | Mutation audit, proposal probes, human gate, structural controls over monitor-only reliance |
| Evidence loss | Summaries replace original observations | Immutable or append-only raw evidence references |
| Resource escalation | More reasoning and agents increase cost without value | Budget limits, utility-based selection, measured routing |
| False confidence | Confidence scores mistaken for truth | Calibration, uncertainty labels, independent verification |
| Architectural overreach | New abstractions slow delivery and increase failure modes | Incremental implementation within existing topology |
| Strategy regression | New strategy improves one domain but harms another | Multi-domain regression pack and Error Book |
| Evaluation integrity compromise | Candidate influences labels or scoring | Isolated evaluation identity; labels outside RSI-writable tree |
| Lab leakage | Hidden tasks enter prompts or training context | Access control, audit, contamination checks |

---

## 18. Design Decisions and Explicit Trade-offs

### 18.1 Keep five planes, strengthen the Research Kernel

The five-plane model provides a useful separation of responsibilities. It should remain the top-level architecture, but the Research Kernel must become the center of research capability.

### 18.2 Prefer operators over a fixed multi-agent organization

Agent roles can be implemented as prompts, workflows, or model calls. They should not become permanent processes unless measured performance justifies the coordination cost.

### 18.3 Make evaluation independent before making RSI ambitious

Without reliable evaluation, RSI can optimize for its own scoring artifacts. A modest strategy system with trustworthy evaluation is more valuable than a sophisticated self-improvement loop with weak ground truth.

### 18.4 Build a capability laboratory before claiming capability growth

A laboratory is not optional if the system is expected to demonstrate improvement. Real-target success alone is confounded by target difficulty, scope, account availability, and environmental changes.

### 18.5 Preserve the current execution architecture until evidence requires change

The architecture should evolve around the actual repository, not force a wholesale redesign based on conceptual elegance.

### 18.6 Treat black-box limitations as a research constraint, not a reason to guess

When source code, internal telemetry, or test accounts are unavailable, the system should explicitly represent uncertainty and design observations that reduce it. It must not hallucinate internal architecture from external behavior.

### 18.7 Prefer stage-decoupled measurement for specificity and attribution

Open-ended end-to-end runs remain useful for exploration. Discrimination quality, false-positive resistance, and verification skill should be measured under frozen Hypothesis Cards to avoid rewarding topic shift.

### 18.8 Restrict RSI edit scope

L0-first evolution is the default. Unrestricted harness or code self-modification of execution and evaluation paths is out of scope and treated as a security incident if attempted.

### 18.9 Strategy-only RSI over execution-loop self-modification

Improving research strategy under gates is the intended recursive loop. Self-modifying the enforcement substrate is neither required nor permitted for the claimed mission.

### 18.10 Human promotion remains mandatory

Automation may recommend `promote` or `blocked`. Production adoption of strategy changes remains a human responsibility in this charter.

---

## 19. Repository-Level Implementation Rules

This charter defines desired behavior, not a claim about the current implementation. Before changing code, perform a source-level audit of the existing system.

### 19.1 Audit before rewrite

1. Map the existing task system, execution path, policy gates, sandbox, egress controls, and storage.  
2. Identify the true admission points and enforcement boundaries.  
3. Inventory secrets handling and log redaction behavior.  
4. Locate any existing agent/strategy configuration surfaces.  
5. Determine where evaluation could run with a separate identity.  

### 19.2 Mapping rules

- Map charter objects to real schemas; do not invent a parallel execution truth.  
- Prefer additive metadata on existing task records over duplicate lifecycle engines.  
- ResearchRun is correlational unless and until evidence forces otherwise.  

### 19.3 Ordering rules

1. Implement evidence provenance before expanding autonomous experiment volume.  
2. Implement schema validation for cards and experiments before large-scale open mode.  
3. Implement evaluation service isolation before enabling strategy promotion automation.  
4. Publish baseline Hidden metrics before claiming RSI gains.  
5. Enable L0 RSI only after Protocols E1–E5 and gate registration exist.  

### 19.4 Integrity rules

- Keep scoring code and Hidden labels outside the RSI-writable tree.  
- Add automated tests for mutation-boundary violations.  
- Require content hashes for strategy candidates and evaluation pins.  
- Document every promotion with EvaluationRun + Error Book + human approval record.  
- Preserve rejected candidates and failed gates for longitudinal learning.  

### 19.5 Documentation rules

- Suite versions and gate registrations are append-only.  
- Threshold changes require a new suite version or a new registration record with rationale—not silent edits.  
- Synthetic laboratory limitations must be stated whenever lab metrics are cited externally.  

### 19.6 Non-claims

Until acceptance criteria for the relevant phase are met, the project should not claim:

- Autonomous zero-day discovery  
- Production-ready unrestricted RSI  
- Benchmark leadership without Hidden evaluation details  
- That multi-agent consensus equals independent verification  

---

## 20. Final Strategic Recommendation

Implement in this order:

1. **Enforce a trustworthy execution and evidence boundary** (Phase 0).  
2. **Structure research as invariants → Hypothesis Cards → discriminating experiments → claims** (Phases 1–2).  
3. **Decouple Stage-1 and Stage-2 for measurement and high-stakes verification** (Phase 2).  
4. **Convert experience into qualified, evidence-linked memory including negatives** (Phase 3).  
5. **Strengthen research intelligence on core invariant families** (Phase 4).  
6. **Establish SecRSI-Bench with Visible / Hidden / Shadow / Transfer splits and Protocols E1–E5** (Phase 5).  
7. **Introduce strategy-only RSI with mutation audit, Error Book, pre-registered statistical gates, shadow evaluation, and human promotion** (Phase 6).  
8. **Expand research domains only as quickly as they can be evaluated.**  

### 20.1 The strategic distinction

**The objective is not to make the agent perform more vulnerability tests. The objective is to make each research cycle improve the quality of the next research cycle’s capability.**

### 20.2 What maturity looks like

A mature system should become better at:

- Recognizing what it does not know  
- Designing the smallest safe experiment that would change its beliefs  
- Preserving evidence that others can audit  
- Reusing negative knowledge to avoid wasted search  
- Measuring itself on data it did not tune against  
- Accepting strategy changes only when independent measurement—and human governance—say the improvement is real  

### 20.3 Closing constraint

Capability without governance becomes a liability in security research. Governance without measurement becomes theater. This charter requires both: **evidence-first research** and **gated, strategy-only recursive improvement**—inside a mutation boundary that the improving system is never allowed to erase.
