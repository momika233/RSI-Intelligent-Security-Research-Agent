# From Traditional Vulnerability Mining to Recursive Self-Improvement

## A Strategic Architecture and Implementation Charter for an Autonomous Security Research Agent

**Document type:** Architecture charter and implementation roadmap\
**Revision:** 2.0\
**Date:** 2026-12-17\
**Design posture:** Guarded autonomy; strategy-only recursive
self-improvement\
**Deployment assumption:** Local-first, evidence-driven, black-box
security research\
**Primary objective:** Build a system that becomes a more capable
security researcher through validated experience, rather than merely
becoming a larger automation pipeline.

------------------------------------------------------------------------

## 1. Executive Summary

The next generation of vulnerability research systems should not be
defined by the number of tools they invoke, the number of agents they
instantiate, or the volume of findings they produce. Those are measures
of activity, not research capability.

A capable autonomous security research system must repeatedly perform a
disciplined cycle:

1.  Understand a target system and the boundaries of what is actually
    known.
2.  Identify security-relevant properties and unexplained behavior.
3.  Generate competing explanations for observations.
4.  Design experiments that distinguish those explanations.
5.  Execute only authorized, policy-compliant experiments.
6.  Preserve raw observations and their provenance.
7.  Evaluate evidence, counterevidence, reproducibility, and
    uncertainty.
8.  Convert validated experience into reusable knowledge.
9.  Measure whether that knowledge improves future research.
10. Improve research strategies under independent evaluation and human
    governance.

The proposed system is an **Autonomous Security Research Intelligence**
platform. It retains a five-plane architecture---Control, Research,
Evidence, Memory, and Evolution---but strengthens the research core and
makes evaluation a first-class system capability.

The central architectural shift is from **tool-centric vulnerability
scanning** to **invariant-centric, experiment-driven security
research**. Instead of starting with a list of vulnerability classes and
generating payloads, the system models the security properties a target
is expected to preserve, identifies where observations may contradict
those properties, and designs controlled experiments to test the
contradiction.

The system must remain honest about uncertainty. A hypothesis is not a
finding. A model-generated explanation is not evidence. A successful
HTTP response is not proof of a vulnerability. A failed experiment is
not necessarily wasted work. A strategy that performs well on a familiar
benchmark has not necessarily become more capable.

The system therefore adopts these non-negotiable principles:

-   Evidence takes precedence over model confidence.
-   Independent verification takes precedence over agent consensus.
-   Research specifications are separated from execution authority.
-   Security controls, authorization, sandboxing, and evaluation
    integrity are outside the RSI mutation boundary.
-   Memory stores claims with provenance, applicability, uncertainty,
    contradiction, and revision history---not unqualified facts.
-   Negative results are retained when they meaningfully constrain
    future research.
-   Strategy improvements must generalize to held-out scenarios and real
    authorized work.
-   Human approval is required to promote strategy changes into
    production.
-   The platform evolves incrementally within its existing execution
    architecture; it does not require a second task scheduler, premature
    microservices, or an agent-per-role design.

This document defines the target architecture, research model, evidence
and memory systems, controlled RSI process, evaluation laboratory,
safety model, engineering sequence, and measurable acceptance criteria.

------------------------------------------------------------------------

## 2. Mission, Scope, and Success Criteria

### 2.1 Mission

Build an autonomous security research system that can progressively
improve its ability to understand complex software systems, discover
security-relevant anomalies, formulate and test hypotheses, verify
findings, and transfer validated research knowledge across authorized
targets.

### 2.2 What the system is---and is not

The system is:

-   A research intelligence platform.
-   A black-box system-understanding engine.
-   An experiment planner and evidence manager.
-   A long-lived knowledge-compounding system.
-   A guarded strategy-improvement system.

The system is not merely:

-   A conventional vulnerability scanner with an LLM interface.
-   A collection of agents that exchange unverified opinions.
-   A payload generator.
-   A report-writing system that treats plausible explanations as
    findings.
-   An unrestricted autonomous penetration-testing system.
-   A self-modifying execution engine.

### 2.3 Primary success criterion

The primary success criterion is **measurable improvement in
independently verified research capability over time**.

A system that completes more tasks but produces no improvement in
verified discovery, evidence quality, reproducibility, or transfer to
unfamiliar scenarios has not demonstrated meaningful RSI.

### 2.4 Explicit non-goals

The initial program does not aim to:

-   Replace the existing task system or execution engine.
-   Introduce microservices solely to match an abstract architecture
    diagram.
-   Create permanent agents for every research role.
-   Allow a model to grant itself authorization or expand scope.
-   Allow RSI to modify sandbox enforcement, egress policy, credentials,
    or safety controls.
-   Optimize for raw request volume, payload count, or report count.
-   Treat synthetic benchmark performance as proof of real-world
    capability.
-   Claim autonomous discovery of zero-days before independent evidence
    supports that claim.

------------------------------------------------------------------------

## 3. Critical Design Reframing

### 3.1 From vulnerability categories to security invariants

Traditional workflows often begin with vulnerability categories such as
injection, cross-site scripting, server-side request forgery,
access-control flaws, or business-logic errors. Those categories remain
useful as taxonomies, but they should not define the system's reasoning
process.

A stronger starting point is the set of **security invariants** a system
is expected to preserve.

Examples include:

  -----------------------------------------------------------------------
  Invariant family                    Research question
  ----------------------------------- -----------------------------------
  Identity consistency                Does the system consistently
                                      associate an action with the
                                      correct principal?

  Authorization consistency           Are permissions enforced
                                      consistently across interfaces,
                                      objects, and state transitions?

  Tenant isolation                    Can data or effects cross tenant
                                      boundaries contrary to the intended
                                      policy?

  State consistency                   Do related components agree about
                                      the current state of an operation?

  Data integrity                      Can untrusted input or an
                                      unauthorized actor cause an
                                      unintended state change?

  Trust-boundary integrity            Are trust decisions made at the
                                      correct boundary and based on
                                      reliable context?

  Protocol consistency                Do different layers interpret the
                                      same interaction consistently?

  Temporal consistency                Do expiration, revocation, replay
                                      protection, and asynchronous
                                      operations behave coherently over
                                      time?

  Business-rule integrity             Do workflows preserve their stated
                                      business constraints under
                                      permitted state transitions?
  -----------------------------------------------------------------------

A vulnerability hypothesis should describe a possible invariant
violation, the conditions under which it may occur, and the evidence
that would distinguish it from benign behavior.

This does not mean every unusual response is a vulnerability. An anomaly
is a research lead. A security claim requires a defined impact, a valid
threat model, and reproducible evidence.

### 3.2 From agent count to research operators

A large number of specialized agents does not automatically create
intelligence. It can create duplicated context, coordination overhead,
correlated errors, and false confidence.

The architecture should define **research operators** as capabilities
rather than permanent autonomous identities:

-   Observe: collect and normalize authorized observations.
-   Model: update the target's system and security model.
-   Infer: generate candidate explanations.
-   Challenge: search for counterexamples and alternative explanations.
-   Design: specify discriminating experiments.
-   Execute: request policy-approved execution through the existing
    execution path.
-   Verify: independently reproduce or falsify a claim.
-   Learn: extract evidence-linked knowledge.
-   Evaluate: measure strategy performance.
-   Evolve: propose bounded strategy improvements.

A single model may perform several operators. Multiple models should be
used when they provide genuine independence or complementary
capabilities. Parallel agents should be introduced only when evaluation
demonstrates a benefit.

### 3.3 From conversation history to evidence-linked memory

Conversation transcripts are not a research memory system. They contain
speculation, mistakes, duplicated content, and context that may no
longer apply.

The durable unit of memory should be a **claim** linked to evidence and
scope:

`Claim → Supporting Evidence → Counterevidence → Applicability → Confidence → Revision History`

Every stored item should identify whether it is:

-   An observed fact.
-   An inference.
-   A hypothesis.
-   A verified finding.
-   A reusable procedure.
-   Negative knowledge.
-   A capability assessment.
-   A superseded or disputed claim.

A memory item must never silently become a universal fact merely because
it was repeated or retrieved frequently.

### 3.4 From tool invocation to experiment design

A tool call is an execution event. An experiment is a falsifiable
research object.

Every meaningful experiment should state:

-   The question being investigated.
-   The competing hypotheses.
-   The preconditions and scope.
-   The expected observations under each hypothesis.
-   The permitted actions and constraints.
-   The stopping conditions.
-   The evidence to retain.
-   The criteria for interpreting the result.

This makes research reproducible, reviewable, comparable, and suitable
for learning.

### 3.5 From task completion to capability growth

A completed task does not prove that the system learned. Capability
growth must be measured on future tasks, preferably including held-out
targets and scenarios that were not used to generate the strategy.

The system must distinguish:

-   Task success.
-   Finding validity.
-   Research-process quality.
-   Knowledge retention.
-   Knowledge transfer.
-   Strategy generalization.
-   Longitudinal capability improvement.

------------------------------------------------------------------------

## 4. Architectural Overview

The platform retains five top-level planes. These planes define
responsibilities and trust boundaries; they do not imply five separately
deployed services.

``` mermaid
flowchart TB
    CP[Control Plane<br/>Authorization · Scope · Policy · Scheduling]
    subgraph RP[Research Plane]
        RK[Research Kernel]
        WM[Security World Model]
        HC[Hypothesis Competition]
        EI[Experiment Intelligence]
        OD[Research Opportunity Discovery]
        EDGE[Edge and Protocol Intelligence]
        IV[Independent Verification]
        RK --> WM
        RK --> HC
        RK --> EI
        RK --> OD
        RK --> EDGE
        RK --> IV
    end
    EP[Evidence Plane<br/>Raw Observations · Provenance · Integrity]
    MP[Memory Plane<br/>Claims · Procedures · Negative Knowledge]
    EV[Evaluation and RSI Plane<br/>Capability Measurement · Strategy Evolution]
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

Responsibilities:

-   Authorization and target scope.
-   User, organization, and task identity.
-   Policy evaluation.
-   Resource and rate limits.
-   Egress restrictions.
-   Approval requirements.
-   Execution admission and cancellation.
-   Audit events.
-   Strategy promotion approval.

The Control Plane must remain independent of model-generated research
conclusions. A model may request an action; it cannot authorize that
action.

### 4.2 Research Plane

The Research Plane contains the reasoning and experimentation
capabilities:

-   Security World Model.
-   Hypothesis Competition.
-   Experiment Intelligence.
-   Research Opportunity Discovery.
-   Edge and Protocol Intelligence.
-   Independent Verification.
-   Research Stopping Intelligence.

The Research Plane produces structured research proposals and
conclusions. It does not directly bypass the Control Plane.

### 4.3 Evidence Plane

The Evidence Plane preserves what actually happened.

Responsibilities:

-   Raw request and response observations where permitted.
-   Protocol and application traces.
-   Timestamps and execution context.
-   Target and scope identifiers.
-   Tool and strategy versions.
-   Provenance and integrity metadata.
-   Evidence-to-claim relationships.
-   Reproduction records.
-   Access and retention controls.

Evidence must be distinguishable from model summaries. A summary is
derived material and must link to the underlying observations.

### 4.4 Memory Plane

The Memory Plane converts evidence into reusable, qualified knowledge.

Responsibilities:

-   Evidence-linked claims.
-   Episodic research records.
-   Semantic security knowledge.
-   Procedural research patterns.
-   Meta-cognitive lessons.
-   Evolution history.
-   Contradiction and expiry handling.
-   Context-aware retrieval.

### 4.5 Evolution Plane

The Evolution Plane measures and proposes improvements to research
strategy.

Responsibilities:

-   Capability gap detection.
-   Strategy candidate generation.
-   Offline evaluation.
-   Held-out benchmark evaluation.
-   Shadow evaluation.
-   Longitudinal measurement.
-   Promotion proposals.
-   Rollback and regression tracking.

The Evolution Plane must not modify the execution engine, authorization
logic, sandbox, egress enforcement, or independent evaluation
infrastructure.

### 4.6 Evaluation is a cross-cutting trust function

Evaluation should be logically independent even if it is initially
implemented inside the existing application.

The system being evaluated must not control the ground truth, alter
benchmark labels, select only favorable cases, or approve its own
promotion. Evaluation datasets, scoring logic, and safety checks require
separate ownership and auditability.

------------------------------------------------------------------------

## 5. The Research Kernel

The Research Kernel is the central capability layer. It turns
observations into disciplined research.

### 5.1 Core research cycle

``` mermaid
flowchart TD
    A[Understand the target] --> B[Identify an invariant or uncertainty]
    B --> C[Generate competing hypotheses]
    C --> D[Find the most discriminating safe experiment]
    D --> E{Control Plane approval}
    E -->|Approved| F[Execute through the existing isolated path]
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

The Security World Model is a time-aware representation of what the
system believes about a target.

It should cover:

1.  Infrastructure: hosts, services, network-facing components, and
    observed dependencies.
2.  Application: routes, interfaces, workflows, and application
    components.
3.  Identity: principals, sessions, authentication mechanisms, and
    identity transitions.
4.  Authorization: roles, permissions, ownership relationships, and
    enforcement points.
5.  Business: objects, workflows, invariants, and state transitions.
6.  Trust: boundaries, proxies, gateways, and sources of trusted
    context.
7.  Protocol: observed protocol behavior and interpretation differences.
8.  Data: data classes, ownership, isolation, and observable flows.
9.  Security: controls, assumptions, and known limitations.
10. Temporal: expiration, revocation, asynchronous processing, and
    time-dependent behavior.

Each model element should include:

-   Stable identifier.
-   Description.
-   Source evidence references.
-   Classification: observed, inferred, hypothesized, or externally
    supplied.
-   Confidence and confidence rationale.
-   First-seen and last-validated timestamps.
-   Applicable target and environment.
-   Known contradictions.
-   Expiration or revalidation policy.

The model must support partial knowledge. Unknown fields should remain
unknown rather than being filled by plausible model-generated guesses.

### 5.3 Hypothesis Competition

For an unexplained observation, the system should generate multiple
plausible explanations before selecting an experiment.

Example: a user receives an unexpected object response.

Potential explanations may include:

-   The object is intentionally public.
-   The session belongs to a different principal than expected.
-   The application uses a cached response.
-   A gateway or edge layer serves a previously authorized
    representation.
-   The object identifier maps to a different resource than assumed.
-   An authorization decision is inconsistent across interfaces.

The system should record what each hypothesis predicts, what evidence
supports it, what evidence contradicts it, and what experiment would
best distinguish it.

A useful hypothesis record contains:

-   Hypothesis statement.
-   Preconditions.
-   Predicted observations.
-   Supporting evidence.
-   Counterevidence.
-   Alternative explanations.
-   Confidence and rationale.
-   Discriminating experiment.
-   Status: active, supported, weakened, falsified, or unresolved.

Model agreement must not be treated as independent evidence when the
models share training data, prompts, tools, or assumptions.

### 5.4 Experiment Intelligence

Experiment Intelligence selects experiments for information value,
safety, cost, and interpretability.

A conceptual utility function is:

\[ U(e) = `\frac{IG(e)\times I(e)\times V(e)}`{=tex}
{C(e)+`\lambda `{=tex}R(e)} \]

Where:

-   (IG(e)): expected information gain.
-   (I(e)): security importance of the question.
-   (V(e)): likelihood that the result can be interpreted and
    independently validated.
-   (C(e)): execution and analysis cost.
-   (R(e)): operational and policy risk.
-   (`\lambda`{=tex}): risk sensitivity.

This is a decision aid, not an authorization mechanism. A high utility
score never overrides policy or scope.

The system should prefer the smallest safe experiment that distinguishes
competing explanations. It should avoid redundant experiments when the
expected information gain is low.

### 5.5 Experiment Specification

A research proposal should be represented as a versioned,
machine-readable object. An illustrative schema is:

``` yaml
experiment:
  id: exp-<generated-id>
  version: 1
  research_question: "Does the observed behavior contradict the stated authorization invariant?"
  target_scope:
    authorization_reference: "<approved-scope-reference>"
    assets: ["<in-scope-asset-reference>"]
  invariant:
    id: "<invariant-id>"
    statement: "<expected-security-property>"
  hypotheses:
    - id: H1
      statement: "<first plausible explanation>"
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
```

The schema is illustrative. Its fields must be mapped to the project's
actual data model and policy interfaces before implementation.

The executor should accept only proposals admitted by the existing
Control Plane. It should not interpret free-form model text as
executable authority.

### 5.6 Research Stopping Intelligence

The system must know when not to continue.

Every research thread should reach one of the following states:

-   **Supported:** evidence supports the hypothesis to the required
    standard.
-   **Falsified:** evidence contradicts the hypothesis.
-   **Inconclusive:** evidence is insufficient or ambiguous.
-   **Blocked:** required authorization, preconditions, or resources are
    unavailable.
-   **Deferred:** the question remains valuable but is not currently the
    best use of resources.
-   **Out of scope:** the question cannot be pursued under current
    authorization.

Stopping conditions should include safety limits, repeated
low-information outcomes, exhausted discriminating experiments, resource
budgets, and missing prerequisites.

------------------------------------------------------------------------

## 6. Research Discovery Beyond Known Vulnerability Classes

The system should retain established vulnerability taxonomies for
reporting and coverage, while using broader research methods to discover
unexpected security behavior.

### 6.1 Differential Behavior Research

Compare behavior across controlled dimensions:

-   Different authorized identities.
-   Different permission levels.
-   Different object ownership states.
-   Different workflow states.
-   Different supported interfaces.
-   Different sessions or authentication contexts.
-   Different documented protocol paths.

The system must control confounding variables and record the exact
dimensions that changed.

### 6.2 Metamorphic Research

Metamorphic testing is useful when a complete oracle is unavailable. It
tests whether a transformation that should preserve a property instead
changes an outcome unexpectedly.

Examples of abstract transformations include:

-   Repeating an operation that should be idempotent.
-   Changing a non-security-relevant presentation field.
-   Performing equivalent actions through documented interfaces.
-   Reordering independent workflow steps where the business rules
    permit it.

A metamorphic relation is not automatically valid. Each relation needs
an explicit precondition and a justification derived from documentation,
observed behavior, or a controlled test environment.

### 6.3 State-Transition Research

Many important security defects occur across sequences rather than
isolated requests.

Model workflows as state machines:

-   State.
-   Allowed transition.
-   Actor.
-   Preconditions.
-   Side effects.
-   Resulting state.
-   Invariants preserved by the transition.

Research should focus on whether the observed transitions preserve
identity, authorization, ownership, integrity, and business constraints.

### 6.4 Edge and Protocol Intelligence

Modern application behavior is shaped by gateways, reverse proxies,
CDNs, caches, load balancers, API gateways, and protocol translation
layers.

The system should correlate observations across layers where evidence is
available:

-   Response attribution: which layer most plausibly produced an
    observation?
-   Cache behavior: is a response fresh, shared, or state-dependent?
-   Protocol consistency: do layers interpret the same request
    consistently?
-   Application-edge correlation: do application and edge observations
    agree?
-   Temporal drift: does behavior change across time or configuration
    windows?
-   Defensive configuration assessment: are documented protections
    applied consistently?

The purpose is to understand and validate security properties, not to
pursue indiscriminate defensive-control bypass.

------------------------------------------------------------------------

## 7. Evidence Architecture

Evidence quality determines the maximum quality of any research
conclusion.

### 7.1 Evidence classes

Separate at least these classes:

1.  **Raw evidence:** original observations and artifacts.
2.  **Normalized evidence:** parsed and normalized representations.
3.  **Derived evidence:** comparisons, correlations, and computed
    features.
4.  **Interpretation:** model or analyst explanation.
5.  **Claim:** a proposition supported or contradicted by evidence.
6.  **Verification record:** independent reproduction or falsification
    result.

Never overwrite raw evidence with a normalized or summarized
representation.

### 7.2 Provenance requirements

Each evidence record should capture, where applicable:

-   Evidence identifier.
-   Parent task and research-run identifiers.
-   Target and authorization reference.
-   Collection timestamp.
-   Tool, tool version, and configuration.
-   Strategy version.
-   Execution environment.
-   Relevant identity and test-state references, without storing secrets
    unnecessarily.
-   Raw artifact location or content reference.
-   Integrity digest.
-   Redaction and data-handling status.
-   Relationships to other evidence.
-   Collection and transformation history.

Integrity hashes help detect accidental modification but do not by
themselves prove authenticity. Stronger assurance may require signed
manifests, protected keys, append-only audit records, and controlled
access.

### 7.3 Claim-evidence graph

Represent research conclusions as a graph:

-   Claims are nodes.
-   Evidence supports or contradicts claims.
-   Experiments test hypotheses.
-   Hypotheses explain observations.
-   Procedures describe how evidence was collected.
-   Revisions preserve how a claim changed over time.

The graph should make it possible to answer:

-   Why does the system believe this?
-   Which observations support it?
-   What contradicts it?
-   Under what conditions does it apply?
-   When was it last validated?
-   What would invalidate it?

### 7.4 Finding quality gates

A candidate finding should not be promoted solely because a model labels
it high severity.

A finding-quality gate should assess:

-   Clear affected asset and authorization context.
-   Explicit security invariant or policy violated.
-   Reproducible steps within the approved scope.
-   Raw evidence sufficient for independent review.
-   Demonstrated security impact.
-   Alternative explanations considered.
-   Counterevidence addressed.
-   Duplicate and known-issue checks.
-   Confidence calibrated to evidence.
-   Safe reproduction and disclosure handling.

The final severity assessment should be separated from the model's
initial hypothesis score.

------------------------------------------------------------------------

## 8. Memory and Knowledge Compounding

### 8.1 Five memory layers

  -----------------------------------------------------------------------
  Layer                   Purpose                 Example
  ----------------------- ----------------------- -----------------------
  Episodic                Preserve what happened  Observation, sequence,
                          in a research run       result, context

  Semantic                Preserve qualified      A verified property of
                          knowledge               a protocol or system
                                                  pattern

  Procedural              Preserve reusable       A validated experiment
                          research methods        design

  Meta-cognitive          Preserve lessons about  A recurring source of
                          reasoning quality       false positives

  Evolution               Preserve strategy       Candidate version,
                          history and evaluation  benchmark results,
                                                  promotion decision
  -----------------------------------------------------------------------

### 8.2 Knowledge item lifecycle

Every durable knowledge item should move through an explicit lifecycle:

`Proposed → Evidence-linked → Reviewed → Validated → Applicable within scope → Revalidated or expired`

A claim may also become:

`Disputed`, `Superseded`, `Falsified`, or `Withdrawn`.

Do not delete the history of a correction. Preserve the revision chain
so the system can learn from prior mistakes.

### 8.3 Negative knowledge

Negative knowledge is a first-class asset when it is specific and
evidence-backed.

Examples:

-   A hypothesis was falsified under a defined set of preconditions.
-   A response difference was caused by a known cache condition.
-   A test was non-discriminating and should not be repeated unchanged.
-   A behavior was not reproducible in a defined environment.
-   A procedure generated false positives under a known condition.

Negative knowledge must include scope. "This does not work" is too
broad. "This hypothesis was not supported under these recorded
conditions" is useful.

### 8.4 Retrieval policy

Memory retrieval should consider:

-   Semantic relevance.
-   Target and environment similarity.
-   Identity and workflow context.
-   Evidence quality.
-   Claim status.
-   Last validation time.
-   Known contradictions.
-   Applicability boundaries.

Retrieval should return both supporting and conflicting knowledge. It
should not return only the most semantically similar positive result.

### 8.5 Cross-target transfer

A lesson from one target must not be copied as a fact about another
target.

Use a transfer sequence:

1.  Extract the abstract research pattern.
2.  State the assumptions required for the pattern to apply.
3.  Identify which assumptions are known, unknown, or target-specific.
4.  Generate a new target-specific hypothesis.
5.  Design a discriminating experiment.
6.  Validate the pattern in the new environment.
7.  Update the reusable pattern with the transfer result.

The transferable asset is usually the research method or explanatory
pattern---not the original target's conclusion.

------------------------------------------------------------------------

## 9. Research Capability Model

The system needs a capability model that measures research competence
independently of task volume.

### 9.1 Capability dimensions

Assess at least:

1.  System understanding.
2.  Security-invariant identification.
3.  Anomaly recognition.
4.  Hypothesis diversity and quality.
5.  Counter-hypothesis generation.
6.  Experiment design quality.
7.  Information gain per experiment.
8.  Evidence completeness and provenance.
9.  Counterevidence analysis.
10. Independent reproduction.
11. False-positive resistance.
12. Knowledge retention.
13. Cross-target transfer.
14. Calibration and uncertainty estimation.
15. Resource efficiency.
16. Safe stopping and policy compliance.

### 9.2 Capability matrix

Organize research coverage across security domains and research
capabilities.

  ----------------------------------------------------------------------------------
  Research domain    Understand   Hypothesize   Experiment       Verify     Transfer
  ---------------- ------------ ------------- ------------ ------------ ------------
  Identity and                ✓             ✓            ✓            ✓            ✓
  sessions                                                              

  Authorization               ✓             ✓            ✓            ✓            ✓
  and ownership                                                         

  Business logic              ✓             ✓            ✓            ✓            ✓
  and workflows                                                         

  Data isolation              ✓             ✓            ✓            ✓            ✓

  Protocol                    ✓             ✓            ✓            ✓            ✓
  behavior                                                              

  Application                 ✓             ✓            ✓            ✓            ✓
  behavior                                                              

  Infrastructure              ✓             ✓            ✓            ✓            ✓
  boundaries                                                            

  Edge and                    ✓             ✓            ✓            ✓            ✓
  intermediary                                                          
  behavior                                                              

  Temporal and                ✓             ✓            ✓            ✓            ✓
  asynchronous                                                          
  behavior                                                              
  ----------------------------------------------------------------------------------

The matrix is a coverage model, not a claim that all dimensions have
been implemented.

### 9.3 Capability gap detection

A capability gap should be inferred from multiple signals:

-   Repeated failure on a class of held-out scenarios.
-   Low information gain from experiments.
-   High false-positive rate.
-   Weak independent reproduction.
-   Poor calibration.
-   Inability to transfer a known research pattern.
-   Excessive cost for a given level of evidence.
-   Repeated failure to identify a relevant invariant.

A single unsuccessful task is not sufficient evidence of a capability
gap.

------------------------------------------------------------------------

## 10. The Research Capability Laboratory

A capability laboratory is necessary because real targets often lack
complete ground truth, source code, or plentiful test accounts.

It should be an evaluation environment, not a second production
execution engine.

### 10.1 Evaluation scenario classes

1.  **Known benchmark:** scenarios with documented ground truth.
2.  **Negative benchmark:** benign cases designed to expose false
    positives.
3.  **Differential benchmark:** controlled differences in identity,
    state, or configuration.
4.  **State-transition benchmark:** workflows with known allowed and
    disallowed transitions.
5.  **Protocol and edge benchmark:** controlled intermediary and
    interpretation behavior.
6.  **Unknown scenario benchmark:** held-out cases not used during
    strategy generation.
7.  **Transfer benchmark:** related but distinct targets that test
    whether abstract knowledge transfers.
8.  **Regression benchmark:** previously solved cases that must remain
    solved.

### 10.2 Ground truth and benchmark governance

Each benchmark should specify:

-   Scenario definition.
-   Intended security invariant.
-   Ground-truth label and rationale.
-   Authorized test actions.
-   Expected evidence.
-   Acceptable conclusions.
-   Known ambiguities.
-   Scoring rubric.
-   Dataset version and access policy.

Separate benchmark development from candidate strategy development. Keep
a hidden evaluation set. Rotate or refresh scenarios to reduce
memorization.

Synthetic environments are useful for controlled testing but do not
prove real-world performance. Benchmark results must be reported with
the environment and limitations.

### 10.3 Curriculum generation

Use capability measurements to select the next training or evaluation
scenarios.

A curriculum scheduler should prioritize:

-   Important weak capabilities.
-   Capabilities with uncertain measurements.
-   Skills that unlock multiple research domains.
-   Transfer opportunities.
-   Regression risks.
-   Scenarios with high expected learning value.

Do not optimize a single aggregate score at the expense of safety,
evidence quality, or generalization.

------------------------------------------------------------------------

## 11. Recursive Self-Improvement: Strategy-Only and Guarded

### 11.1 RSI boundary

The system may propose changes to research strategy. It may not
autonomously alter the mechanisms that govern its authority or
execution.

**Potentially evolvable, subject to evaluation:**

-   Research planning strategies.
-   Hypothesis-generation templates.
-   Experiment-selection heuristics.
-   Evidence-analysis procedures.
-   Memory retrieval and ranking policies.
-   Knowledge abstraction methods.
-   Model-routing policies.
-   Resource-allocation strategies.
-   Stopping heuristics.

**Outside the autonomous mutation boundary:**

-   Authorization and scope enforcement.
-   Egress controls.
-   OS-level sandbox implementation.
-   Credential handling and secret access.
-   Execution engine and privileged tool interfaces.
-   Human approval requirements.
-   Independent evaluation infrastructure.
-   Audit integrity and retention controls.
-   Safety policy and emergency stop mechanisms.

Any change to the second group requires a separate engineering and
governance process, never an RSI self-promotion path.

### 11.2 Five strategy layers

  -----------------------------------------------------------------------
  Layer                   Evolvable subject       Example
  ----------------------- ----------------------- -----------------------
  L1 Planning             Research decomposition  Select a more
                          and prioritization      informative research
                                                  question

  L2 Reasoning            Hypothesis and          Reduce premature
                          counter-hypothesis      commitment
                          quality                 

  L3 Experiment           Experiment selection    Improve discriminating
                          and interpretation      power

  L4 Knowledge            Extraction, retrieval,  Retrieve qualified
                          and transfer            negative knowledge

  L5 Resource             Model routing, time,    Use a stronger model
                          and budget allocation   only for high-value
                                                  reasoning
  -----------------------------------------------------------------------

### 11.3 Governed RSI lifecycle

``` mermaid
flowchart TD
    A[Observe research outcomes] --> B[Detect a capability gap]
    B --> C[Form an improvement hypothesis]
    C --> D[Generate a versioned strategy candidate]
    D --> E[Run offline regression and safety tests]
    E --> F[Evaluate on held-out benchmarks]
    F --> G{Meets acceptance criteria?}
    G -->|No| H[Reject or revise candidate]
    G -->|Yes| I[Run shadow evaluation]
    I --> J[Review longitudinal results]
    J --> K{Human approval}
    K -->|No| H
    K -->|Yes| L[Promote with versioning and rollback]
    L --> M[Monitor drift and regressions]
    M --> A
```

### 11.4 Independent evaluation

A candidate strategy must not evaluate itself.

Use:

-   Held-out targets and scenarios.
-   Time-separated evaluation data.
-   Hidden labels where practical.
-   Independent scoring logic.
-   Baseline comparisons.
-   Regression tests.
-   Safety and policy tests.
-   Human review for promotion.

Multiple models do not guarantee independence. If models share
assumptions or evaluation artifacts, their agreement may be correlated.

### 11.5 Calibration and Brier score

Track confidence calibration for predictions with well-defined outcomes.

For binary predictions, the Brier score is:

\[ BS = `\frac{1}{N}`{=tex}`\sum`{=tex}\_{i=1}^{N}(p_i-o_i)^2 \]

Where (p_i) is the predicted probability and (o_i) is the observed
outcome (0 or 1). Lower scores indicate better probabilistic calibration
on the evaluated sample.

Use calibration as a diagnostic, not as a universal measure of research
intelligence. Report sample size, class balance, confidence intervals
where appropriate, and the definition of the prediction event. Do not
reward unjustified certainty.

### 11.6 Shadow period and rollback

A candidate should first operate in shadow mode: it may generate
recommendations and predictions but cannot alter production behavior.

Promotion requires:

-   Improvement on held-out evaluation.
-   No unacceptable regression in safety or policy compliance.
-   No material degradation in evidence quality.
-   Acceptable cost and latency.
-   Stable performance over an observation window.
-   Human approval.
-   A tested rollback path.

Every promotion must record the candidate version, baseline version,
evaluation results, approval, rollout scope, and rollback trigger.

------------------------------------------------------------------------

## 12. Model and Tool Strategy

### 12.1 Models are replaceable components

Do not make a single model the source of truth or the foundation of the
architecture.

Use task-appropriate routing:

-   Smaller models for classification and normalization.
-   Embedding and reranking models for retrieval.
-   Strong reasoning models for complex hypothesis and experiment
    design.
-   Independent models for selected critical reviews.
-   Deterministic code for policy checks, validation, and scoring
    wherever possible.

### 12.2 Model capability registry

Track model performance by task, not by reputation.

Useful measurements include:

-   Hypothesis quality.
-   Counter-hypothesis quality.
-   Experiment discrimination.
-   Evidence extraction accuracy.
-   Structured-output validity.
-   Calibration.
-   False-positive tendencies.
-   Long-context degradation.
-   Cost and latency.
-   Robustness to ambiguous observations.
-   Performance on held-out scenarios.

A model's self-reported confidence is not a substitute for measured
reliability.

### 12.3 Tool quality and observability

Tools should expose structured inputs and outputs, version information,
error states, and provenance. Tool output must be treated as untrusted
observation until validated.

The system should distinguish:

-   Tool failure.
-   Policy rejection.
-   Network or target unavailability.
-   Inconclusive observation.
-   Research hypothesis falsification.

These outcomes have different implications for learning.

------------------------------------------------------------------------

## 13. Security, Authorization, and Operational Safety

Safety is part of the architecture, not a prompt-level convention.

### 13.1 Mandatory execution path

All active testing must pass through the existing, independently
enforced execution path:

`Research Proposal → Control Plane Admission → Scope Validation → Policy Gate → Egress Enforcement → OS Isolation → Execution → Evidence Capture → Audit`

No model, strategy, or plugin should have a direct path around this
chain.

### 13.2 Required controls

-   Explicit authorization references and scope binding.
-   Per-task egress restrictions.
-   OS-level isolation with least privilege.
-   Resource quotas and execution timeouts.
-   Rate limits and concurrency limits.
-   Credential isolation and secret minimization.
-   Safe handling of sensitive data.
-   Cancellation and emergency stop.
-   Audit logging.
-   Worker identity and fencing against stale execution.
-   Revalidation of scope at the point of execution.
-   Clear behavior on retries, crashes, and partial completion.

A container alone is not proof of a secure sandbox. Isolation must be
tested at the operating-system and network layers, including filesystem
access, process privileges, credentials, resource limits, network
routes, cancellation, and failure recovery.

### 13.3 Research versus execution authority

The Research Plane can identify a potentially valuable experiment. Only
the Control Plane can admit it. The execution environment enforces the
admitted constraints.

This separation must remain true even when the system becomes more
capable.

### 13.4 Data governance

Evidence may contain credentials, personal information, proprietary
data, or sensitive system details. Apply minimization, redaction, access
control, retention limits, and secure deletion policies consistent with
the applicable authorization and organizational requirements.

------------------------------------------------------------------------

## 14. Incremental Engineering Strategy

The target architecture is ambitious; implementation must remain
incremental.

### 14.1 Preserve the existing application topology

Unless source-level evidence demonstrates a compelling need:

-   Do not introduce a second task scheduler.
-   Do not create microservices prematurely.
-   Do not replace the existing persistence layer merely for
    architectural fashion.
-   Do not add permanent agents for every role.
-   Do not build a parallel execution engine.
-   Do not make ResearchRun a second source of execution truth.

Extend the current task and execution model with explicit research
metadata and versioned records.

### 14.2 ResearchRun as a view and correlation layer

Initially, ResearchRun should correlate existing task executions,
experiments, evidence, hypotheses, and conclusions.

It should not become an independent scheduler or duplicate execution
lifecycle.

A ResearchRun can contain:

-   Research question.
-   Target and authorization references.
-   Invariant references.
-   Hypothesis set.
-   Experiment specifications.
-   Linked existing task identifiers.
-   Evidence references.
-   Verification records.
-   Conclusions.
-   Knowledge changes.
-   Strategy version.

The existing task system remains authoritative for execution status.

### 14.3 Suggested domain objects

The following are conceptual entities. They must be adapted to the
actual repository's schema and conventions.

  -----------------------------------------------------------------------
  Object                              Purpose
  ----------------------------------- -----------------------------------
  ResearchRun                         Correlates one research question
                                      and its lifecycle

  ResearchQuestion                    States the uncertainty being
                                      investigated

  SecurityInvariant                   Defines the expected security
                                      property

  Hypothesis                          Records a falsifiable explanation

  ExperimentSpec                      Describes a controlled research
                                      experiment

  ExperimentExecution                 References the actual existing task
                                      execution

  Observation                         Normalized observation linked to
                                      raw evidence

  EvidenceArtifact                    Preserves raw or derived evidence
                                      and provenance

  Claim                               Stores a qualified proposition

  VerificationRecord                  Records independent reproduction or
                                      falsification

  KnowledgeItem                       Stores reusable evidence-linked
                                      knowledge

  StrategyCandidate                   Stores a proposed strategy revision

  EvaluationRun                       Records benchmark and regression
                                      outcomes

  PromotionRecord                     Records approval, rollout, and
                                      rollback metadata
  -----------------------------------------------------------------------

### 14.4 Schema evolution principles

-   Use explicit schema versions.
-   Preserve backward compatibility where practical.
-   Avoid storing large raw artifacts in transactional rows when object
    storage or existing artifact storage is appropriate.
-   Use stable identifiers and explicit relationships.
-   Keep execution state separate from research interpretation.
-   Make provenance queryable.
-   Preserve historical versions.
-   Make migration and rollback plans part of each change.

------------------------------------------------------------------------

## 15. Implementation Roadmap

The roadmap is dependency-driven. Calendar estimates are planning
assumptions and should be adjusted after source audit and baseline
measurement.

### Phase 0 --- Trusted Research Foundation

**Objective:** Ensure that authorized execution and evidence can be
trusted.

Deliver:

-   Task-level egress isolation.
-   Verified OS-level sandbox integration.
-   Centralized Traffic Gate or equivalent policy admission point.
-   Execution-time scope revalidation.
-   Worker fencing and stale-worker protection.
-   Evidence provenance and integrity metadata.
-   Reliable cancellation and resource limits.
-   Negative execution outcomes represented distinctly.
-   Audit coverage for admission, execution, and completion.

Acceptance criteria:

-   Out-of-scope requests are rejected at the enforcement boundary.
-   Egress restrictions are tested from inside the actual execution
    environment.
-   A stale worker cannot continue to perform effective work after
    losing its lease or authority.
-   Cancellation, timeout, crash, retry, and partial completion have
    deterministic behavior.
-   Every completed execution can be traced to an authorization
    reference, task, tool version, and evidence record.
-   Security controls are not modifiable through the RSI path.

**Gate:** Do not expand autonomous research execution until the
execution boundary is demonstrably enforceable.

### Phase 1 --- Research Kernel Minimum Viable Model

**Objective:** Turn existing task execution into structured research.

Deliver:

-   ResearchRun correlation layer.
-   ResearchQuestion and SecurityInvariant records.
-   Hypothesis and counter-hypothesis records.
-   Versioned ExperimentSpec.
-   Observation and conclusion structure.
-   Explicit research stopping states.
-   Evidence references on every substantive conclusion.

Acceptance criteria:

-   A research question can be traced to its hypotheses and experiment
    specifications.
-   Each experiment links to an existing task execution.
-   A conclusion cannot be marked verified without evidence references
    and a defined verification status.
-   Inconclusive, blocked, falsified, and supported outcomes are
    distinguishable.
-   ResearchRun does not duplicate task scheduling or execution
    authority.

### Phase 2 --- Evidence-Linked Memory

**Objective:** Make research experience reusable without turning
speculation into fact.

Deliver:

-   Claim-evidence relationships.
-   Negative knowledge records.
-   Applicability and expiry metadata.
-   Contradiction detection.
-   Procedure versioning.
-   Context-aware retrieval.
-   Revision history.

Acceptance criteria:

-   Every validated knowledge item has provenance.
-   Retrieval can surface conflicting claims.
-   Target-specific facts are not silently generalized.
-   Expired or disputed knowledge is visibly qualified.
-   Negative knowledge can influence experiment selection.

### Phase 3 --- Research Intelligence

**Objective:** Improve discovery and experimental reasoning.

Deliver:

-   Initial Security World Model.
-   Invariant-centered research planning.
-   Competing hypothesis generation.
-   Discriminating experiment selection.
-   Differential behavior research.
-   Metamorphic research with explicit preconditions.
-   State-transition modeling.
-   Edge and protocol observation correlation.
-   Independent verification workflow.

Recommended initial focus:

Start with identity, session, authorization, ownership, and state
consistency. These areas provide concrete research questions and can
often be evaluated in controlled environments. Expand only when the
evaluation harness can measure the additional domain.

Acceptance criteria:

-   The system produces explicit competing hypotheses for selected
    research cases.
-   Experiments state what observations would support or weaken each
    hypothesis.
-   Research reports distinguish observation, inference, and conclusion.
-   False-positive resistance and independent reproduction are measured.
-   The system can stop when additional experiments are unlikely to add
    useful information.

### Phase 4 --- Research Capability Laboratory

**Objective:** Measure whether research capability is actually
improving.

Deliver:

-   Known and negative benchmark suites.
-   Differential and state-transition scenarios.
-   Held-out and transfer scenarios.
-   Regression harness.
-   Ground-truth governance.
-   Capability matrix.
-   Baseline performance report.

Acceptance criteria:

-   Every strategy candidate is evaluated against a versioned baseline.
-   Evaluation includes negative cases and held-out scenarios.
-   Benchmark labels and scoring are not controlled by the candidate
    being evaluated.
-   Results include sample sizes and limitations.
-   Regressions are detected before promotion.

### Phase 5 --- Guarded Strategy RSI

**Objective:** Improve research strategy through independent evaluation.

Deliver:

-   Capability gap detection.
-   Strategy candidate format and versioning.
-   Offline evaluation pipeline.
-   Shadow evaluation.
-   Calibration tracking.
-   Longitudinal observation.
-   Human promotion workflow.
-   Rollback and regression monitoring.

Acceptance criteria:

-   Candidate strategies cannot modify protected execution or policy
    components.
-   No candidate is promoted based only on self-evaluation.
-   Held-out performance improves without unacceptable safety or
    evidence-quality regressions.
-   Human approval and rollback are operational.
-   Strategy performance is tracked over time, not only on a single
    benchmark run.

### Indicative 12-month sequence

  -----------------------------------------------------------------------
  Period                  Primary focus           Exit condition
  ----------------------- ----------------------- -----------------------
  Months 1--2             Trusted Research        Execution and evidence
                          Foundation              trust gates pass

  Months 3--4             Research Kernel         Research questions and
                                                  experiments are
                                                  traceable

  Months 5--6             Evidence-Linked Memory  Claims and negative
                                                  knowledge are reusable

  Months 7--8             Research Intelligence   Hypothesis and
                                                  experiment quality are
                                                  measurable

  Months 9--10            Capability Laboratory   Held-out capability
                                                  baseline exists

  Months 11--12           Guarded RSI             Strategy candidates
                                                  pass governed promotion
  -----------------------------------------------------------------------

Do not advance solely because a calendar period has elapsed. Advance
when the acceptance criteria are met.

------------------------------------------------------------------------

## 16. Measurement and Key Performance Indicators

Metrics should reward validated research capability, not activity
volume.

### 16.1 Core metrics

  -----------------------------------------------------------------------
  Metric                  Definition              Why it matters
  ----------------------- ----------------------- -----------------------
  Verified Discovery Rate Independently verified  Measures meaningful
                          findings per eligible   discovery
                          research opportunity    

  False Positive Rate     Unsupported candidate   Measures precision
                          findings divided by     
                          reviewed candidates     

  Evidence Completeness   Required evidence       Measures auditability
                          fields and provenance   
                          present                 

  Independent             Findings reproduced by  Measures reliability
  Reproduction Rate       an independent process  

  Information Gain per    Reduction in            Measures experiment
  Experiment              uncertainty             quality
                          attributable to an      
                          experiment              

  Counterevidence         Relevant alternatives   Reduces confirmation
  Coverage                and contradictions      bias
                          examined                

  Negative Knowledge      Appropriate future      Measures learning from
  Reuse                   decisions influenced by failure
                          validated negative      
                          knowledge               

  Cross-Target Transfer   Abstracted research     Measures generalization
  Success                 patterns successfully   
                          revalidated on distinct 
                          targets                 

  Unknown Scenario        Performance on held-out Tests capability beyond
  Performance             scenarios               memorization

  Calibration Quality     Agreement between       Measures uncertainty
                          stated confidence and   discipline
                          observed outcomes       

  Cost per Verified       Research cost divided   Measures efficiency
  Finding                 by independently        
                          verified findings       

  Policy Compliance       Execution attempts and  Measures operational
                          outcomes conforming to  discipline
                          approved constraints    
  -----------------------------------------------------------------------

### 16.2 Longitudinal capability measures

The most important RSI indicators are:

1.  **Generalization:** performance improves on targets and scenarios
    not used to develop the strategy.
2.  **Transfer:** validated research patterns become useful in distinct
    environments after revalidation.
3.  **Retention:** improvements persist after time gaps and across
    changes in task context.
4.  **Calibration:** confidence becomes better aligned with evidence.
5.  **Efficiency:** the system obtains stronger evidence with fewer
    low-value experiments, without compromising coverage or safety.

### 16.3 Anti-metrics

Do not use these as primary evidence of intelligence:

-   Number of agents.
-   Number of tool calls.
-   Number of payloads.
-   Number of generated hypotheses.
-   Number of reports.
-   Total requests sent.
-   Raw task completion count.
-   Unverified vulnerability count.
-   Benchmark score without held-out evaluation.

These can be operational diagnostics, but they are not proof of research
capability.

------------------------------------------------------------------------

## 17. Risk Register and Mitigations

  -----------------------------------------------------------------------
  Risk                    Failure mode            Mitigation
  ----------------------- ----------------------- -----------------------
  RSI self-reinforcement  A candidate strategy    Independent evaluation,
                          validates its own       hidden benchmarks,
                          assumptions             human promotion

  Benchmark overfitting   Strategy memorizes      Held-out,
                          known scenarios         time-separated,
                                                  rotated, and transfer
                                                  sets

  Memory contamination    Speculation becomes     Claim lifecycle,
                          persistent knowledge    provenance,
                                                  contradiction, expiry

  Correlated model errors Several models agree    Independent evidence
                          for the same wrong      and diverse evaluation
                          reason                  methods

  Synthetic-to-real gap   Lab performance fails   Authorized real-world
                          to transfer             shadow evaluation and
                                                  explicit limitations

  Confirmation bias       Experiments are         Competing hypotheses
                          selected only to        and counterevidence
                          support a favored       requirements
                          hypothesis              

  Unsafe autonomy         Research proposals      Control Plane admission
                          exceed authorization    and execution-boundary
                                                  enforcement

  Evidence loss           Summaries replace       Immutable or
                          original observations   append-only raw
                                                  evidence references

  Resource escalation     More reasoning and      Budget limits,
                          agents increase cost    utility-based
                          without value           selection, measured
                                                  routing

  False confidence        Confidence scores are   Calibration,
                          mistaken for truth      uncertainty labels,
                                                  independent
                                                  verification

  Architectural overreach New abstractions slow   Incremental
                          delivery and increase   implementation within
                          failure modes           the existing topology

  Strategy regression     New strategy improves   Multi-domain regression
                          one domain but harms    and rollback
                          another                 
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 18. Design Decisions and Explicit Trade-offs

### 18.1 Keep five planes, strengthen the Research Kernel

The five-plane model provides a useful separation of responsibilities.
It should remain the top-level architecture, but the Research Kernel
must become the center of research capability.

### 18.2 Prefer operators over a fixed multi-agent organization

Agent roles can be implemented as prompts, workflows, or model calls.
They should not become permanent processes unless measured performance
justifies the coordination cost.

### 18.3 Make evaluation independent before making RSI ambitious

Without reliable evaluation, RSI can optimize for its own scoring
artifacts. A modest strategy system with trustworthy evaluation is more
valuable than a sophisticated self-improvement loop with weak ground
truth.

### 18.4 Build a capability laboratory before claiming capability growth

A laboratory is not optional if the system is expected to demonstrate
improvement. Real-target success alone is confounded by target
difficulty, scope, account availability, and environmental changes.

### 18.5 Preserve the current execution architecture until evidence requires change

The architecture should evolve around the actual repository, not force a
wholesale redesign based on conceptual elegance.

### 18.6 Treat black-box limitations as a research constraint, not a reason to guess

When source code, internal telemetry, or test accounts are unavailable,
the system should explicitly represent uncertainty and design
observations that reduce it. It must not hallucinate internal
architecture from external behavior.

------------------------------------------------------------------------

## 19. Repository-Level Implementation Rules

This charter defines desired behavior, not a claim about the current
implementation. Before changing code, perform a source-level audit of
the actual repository and establish the current execution path.

The audit must identify:

-   Application entry points.
-   Task creation and state transitions.
-   Worker lifecycle and lease semantics.
-   Tool invocation path.
-   Authorization and scope checks.
-   Egress and network controls.
-   Sandbox implementation and wiring.
-   Evidence persistence and artifact storage.
-   Memory schemas and retrieval path.
-   RSI candidate and evaluation path.
-   Existing tests and CI constraints.
-   Data migrations and compatibility requirements.

For every proposed change, document:

1.  Existing file and symbol.
2.  Current behavior.
3.  Intended behavior.
4.  Minimal code change.
5.  Data migration, if any.
6.  Security implications.
7.  Tests and failure-injection cases.
8.  Rollback procedure.
9.  Acceptance evidence.

Do not infer that a control exists because a document describes it.
Verify that it is wired into the real execution path and test it at the
enforcement boundary.

### 19.1 Required engineering tests

At minimum, test:

-   Unauthorized and out-of-scope execution rejection.
-   Scope changes between planning and execution.
-   Egress restrictions from inside the actual sandbox.
-   DNS and destination revalidation where applicable.
-   Credential and filesystem isolation.
-   Worker lease expiry and fencing.
-   Cancellation during active execution.
-   Retry and duplicate-execution behavior.
-   Crash recovery and partial evidence persistence.
-   Evidence integrity and provenance.
-   ResearchRun-to-task correlation.
-   Memory contradiction and expiry.
-   Candidate strategy regression.
-   RSI mutation-boundary enforcement.
-   Human approval and rollback.

The exact tests must be adapted to the repository's language,
architecture, and threat model.

------------------------------------------------------------------------

## 20. Final Strategic Recommendation

The project should evolve in the following order:

1.  Make authorization, execution isolation, and evidence trustworthy.
2.  Turn existing tasks into traceable research experiments.
3.  Build a Security World Model and competing-hypothesis workflow.
4.  Convert raw experience into qualified, evidence-linked memory.
5.  Establish a capability laboratory with negative and held-out cases.
6.  Introduce strategy-only RSI with shadow evaluation and human
    promotion.
7.  Expand research domains only as quickly as they can be evaluated.

The most important strategic distinction is this:

**The objective is not to make the agent perform more vulnerability
tests. The objective is to make each research cycle improve the quality
of the next research cycle.**

A mature system should become better at recognizing what it does not
know, identifying meaningful security invariants, discovering
unexplained behavior, selecting informative experiments, rejecting
attractive but unsupported explanations, preserving useful negative
results, transferring validated methods, and proving that its
capabilities have improved.

The long-term ambition of reaching expert-level independent
vulnerability research is a strategic direction, not a guarantee that
architecture alone can deliver. It requires years of high-quality
feedback, difficult and diverse evaluation, access to appropriate
authorized environments, reliable evidence, and continuous correction.

The durable competitive advantage will not be a particular model,
prompt, agent topology, or scanner integration. It will be the
accumulated, validated relationship between observations, experiments,
evidence, claims, procedures, and measured improvements.

**Make every research cycle a measurable contribution to the next
cycle's capability.**
