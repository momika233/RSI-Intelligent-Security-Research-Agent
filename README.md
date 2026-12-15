# Let Traditional Vulnerability Mining Move Toward Recursive Self-Improvement (RSI)

## From Automated Vulnerability Discovery to Self-Evolving Autonomous Security Research Agents

**A Vision and Architecture Blueprint for the Next Generation of Vulnerability Research Systems**

---

# 1. Introduction: The Limitations of Traditional Vulnerability Mining

Traditional vulnerability mining systems were primarily designed to automate predefined security testing workflows.

Their typical operating model is relatively straightforward:

1. Receive a target.
2. Identify exposed assets and services.
3. Execute predefined scanning and testing procedures.
4. Analyze responses.
5. Report potential vulnerabilities.

This approach has delivered considerable value. Automation has made repetitive security assessments faster, improved coverage, and reduced the manual effort required for routine vulnerability discovery.

However, traditional vulnerability mining has a fundamental limitation: **it primarily automates known methods rather than continuously improving its ability to discover unknown security problems.**

Most traditional systems remain dependent on:

- Predefined scanning rules.
- Manually maintained vulnerability signatures.
- Static testing workflows.
- Human-written payload collections.
- Fixed toolchains.
- Limited contextual understanding.
- Short-lived execution context.
- Fragmented historical records.
- Human intervention to interpret ambiguous results.

Even when AI agents are introduced, many systems simply place a language model on top of existing tools.

The agent receives an instruction, selects a tool, interprets the output, and decides what to do next.

This improves interaction and orchestration, but it does not necessarily create a system capable of genuine long-term learning.

A system that can call more tools is not automatically more intelligent.

A system that can generate more testing ideas is not necessarily better at discovering vulnerabilities.

A system that remembers previous conversations does not necessarily possess useful research memory.

And a system that modifies its own prompts does not necessarily improve its underlying capabilities.

The next generation of vulnerability research systems must move beyond automation.

It must move toward **Recursive Self-Improvement (RSI)**.

---

# 2. A Fundamental Paradigm Shift

The central objective should change from:

> Automate vulnerability scanning and testing.

To:

> Build an autonomous security research agent that continuously improves its ability to understand systems, formulate hypotheses, design experiments, discover security weaknesses, evaluate evidence, learn from failures, and improve its own research strategies.

This represents a fundamental architectural transition.

| Traditional Vulnerability Mining | RSI-Oriented Security Research |
|---|---|
| Executes predefined workflows | Continuously improves research strategies |
| Relies on known vulnerability patterns | Investigates unfamiliar system behavior |
| Uses static testing procedures | Generates context-aware experiments |
| Stores scan results | Builds persistent research knowledge |
| Treats failed tests as unsuccessful operations | Extracts reusable knowledge from failures |
| Relies on human-written rules | Evaluates and improves candidate strategies |
| Reports potential vulnerabilities | Establishes evidence-backed findings |
| Optimizes scanning throughput | Optimizes verified discovery and information value |
| Uses short-lived task context | Maintains long-term research continuity |
| Depends on manual capability upgrades | Identifies and evaluates its own capability gaps |

The objective is not to eliminate human expertise.

It is to transform expert security research methods into a persistent, measurable, and progressively improving intelligence system.

---

# 3. The New Architecture: Five Interconnected Intelligence Planes

A next-generation vulnerability research agent should not be designed as a collection of loosely connected AI agents.

It should be designed around five interconnected architectural planes.

Each plane has a distinct responsibility, but all five participate in a continuous research and learning cycle.

## 3.1 Control Plane

The Control Plane manages the system's operational authority and execution lifecycle.

Its responsibilities include:

- Identity and access management.
- Research project management.
- Authorization scope management.
- Security policy enforcement.
- Task scheduling.
- Worker lifecycle management.
- Resource allocation.
- Execution approvals.
- Global emergency shutdown.

The Control Plane must remain independent of the AI reasoning process.

An AI agent may recommend an action, but it must not be able to grant itself additional permissions.

This separation is essential for preventing autonomous reasoning from becoming uncontrolled execution.

## 3.2 Research Plane

The Research Plane is the intelligence center of the system.

It transforms research objectives into hypotheses, experiments, observations, and conclusions.

Its primary capabilities include:

- System understanding.
- Attack surface analysis.
- Behavioral anomaly discovery.
- Vulnerability hypothesis generation.
- Experiment planning.
- Protocol analysis.
- Business logic analysis.
- Authentication and authorization analysis.
- Edge infrastructure analysis.
- Independent verification.
- Adversarial reasoning.

The Research Plane should be capable of exploring multiple competing explanations rather than committing prematurely to its first interpretation.

## 3.3 Evidence Plane

The Evidence Plane provides the factual foundation for all research conclusions.

It manages:

- Original observations.
- HTTP requests and responses.
- Protocol traces.
- Execution records.
- Evidence provenance.
- Content integrity.
- Evidence relationships.
- Reproducibility.
- Finding validation.
- Audit history.

Every important conclusion should be traceable to the observations that support it.

A language model's interpretation must never be treated as equivalent to independently collected evidence.

## 3.4 Memory Plane

The Memory Plane gives the system continuity across research sessions.

It stores:

- Previous research experiences.
- Verified technical knowledge.
- Reusable research procedures.
- Failed experiments.
- Known limitations.
- Historical target behavior.
- Strategy performance.
- Lessons learned from previous investigations.

The Memory Plane must provide more than semantic document retrieval.

It must help the agent understand what happened previously, why it happened, what was learned, and whether that knowledge remains applicable.

## 3.5 Evolution Plane

The Evolution Plane is responsible for recursive self-improvement.

It identifies capability gaps, generates candidate strategies, evaluates their effectiveness, and manages strategy promotion and rollback.

Its responsibilities include:

- Capability gap detection.
- Strategy generation.
- Strategy versioning.
- Independent benchmarking.
- Regression testing.
- Shadow evaluation.
- Controlled deployment.
- Strategy rollback.
- Evolution history.

The Evolution Plane must be independent enough to evaluate whether a proposed improvement actually works.

A strategy cannot be considered better merely because the model claims that it is better.

---

# 4. The Research Intelligence Core

The most important architectural change is the transition from tool-oriented execution to research-oriented reasoning.

A traditional system typically thinks in terms of:

- Which scanner should run?
- Which payload should be tested?
- Which endpoint should be examined?
- Which tool should be called next?

A research-oriented agent should instead think in terms of:

- What do we currently understand about this system?
- What remains unknown?
- Which assumptions have not been validated?
- What security properties should hold?
- What observations contradict those assumptions?
- Which experiment would best distinguish competing explanations?
- What evidence would be sufficient to establish a finding?
- What have previous investigations already taught us?

This requires several dedicated intelligence components.

## 4.1 System Intelligence Engine

The agent must construct a continuously updated understanding of the target environment.

This understanding should include:

### Infrastructure Knowledge

- Domains and subdomains.
- IP addresses.
- Services and ports.
- Network relationships.
- Application infrastructure.
- Reverse proxies.
- CDN providers.
- WAF components.
- API gateways.
- Load balancers.
- External dependencies.

### Application Knowledge

- Web applications.
- API endpoints.
- Authentication mechanisms.
- Authorization boundaries.
- Session behavior.
- Application workflows.
- Data models.
- Resource relationships.
- Business operations.

### Security Knowledge

- Trust boundaries.
- Identity relationships.
- Access control rules.
- Input validation behavior.
- Data flow.
- State transitions.
- Security assumptions.
- Observed anomalies.

Each piece of knowledge must have a provenance record and a confidence classification.

The system must distinguish between:

- Directly observed facts.
- Model-derived inferences.
- Unverified hypotheses.
- Independently verified conclusions.
- Contradicted or outdated knowledge.

This prevents the system from gradually turning its own assumptions into false facts.

## 4.2 Hypothesis Engine

The Hypothesis Engine transforms observations into research opportunities.

For example, an agent may observe that two application roles receive different responses when accessing the same resource.

Rather than immediately declaring an authorization vulnerability, it should generate several competing hypotheses:

- The difference is caused by legitimate role-based permissions.
- The difference is caused by an inconsistent authorization check.
- The difference is caused by cached application state.
- The difference is caused by an identity or session mismatch.
- The difference is caused by an unrelated application condition.

Each hypothesis should include:

- A clear statement.
- Supporting observations.
- Contradicting observations.
- Expected behavior.
- Falsification conditions.
- Confidence estimate.
- Required evidence.
- Risk classification.
- Applicable authorization scope.

Multiple hypotheses should remain active when the evidence is insufficient to distinguish them.

This is a critical capability.

A weak agent searches for evidence supporting its first assumption.

A strong research agent actively searches for evidence that could prove its assumptions wrong.

## 4.3 Experiment Planning Engine

The Experiment Planning Engine converts hypotheses into controlled research experiments.

Each experiment should define:

- Research objective.
- Hypothesis being evaluated.
- Required observations.
- Preconditions.
- Allowed actions.
- Expected outcomes.
- Alternative explanations.
- Risk level.
- Resource budget.
- Stopping conditions.
- Evidence collection requirements.

The objective is to maximize the information gained from each authorized experiment while minimizing unnecessary execution.

A useful principle is:

**Prefer experiments that distinguish between competing explanations over experiments that merely generate more data.**

This can substantially improve research efficiency and reduce false positives.

---

# 5. Edge Intelligence: Understanding WAF, CDN, and Intermediate Infrastructure

Modern applications rarely expose their internal behavior directly.

Requests may pass through multiple infrastructure layers before reaching the application.

These layers can include:

- Content Delivery Networks.
- Web Application Firewalls.
- Reverse proxies.
- API gateways.
- Load balancers.
- Caching systems.
- TLS termination services.
- Identity-aware gateways.

Traditional vulnerability scanners often treat these components as obstacles or classify their responses using simple rules.

A more advanced research agent should understand them as part of the system being investigated.

## 5.1 From Blocking Detection to Behavioral Understanding

A response such as HTTP 403, 429, a challenge page, or a connection failure does not automatically explain what happened.

The agent should investigate the observable behavior and distinguish among possible causes.

For example:

- Application-level authorization denial.
- Edge-level security rejection.
- Rate limiting.
- Cache behavior.
- Authentication failure.
- Proxy routing differences.
- Origin application errors.
- Temporary infrastructure instability.

The system should build a behavioral model of each relevant infrastructure layer.

## 5.2 Edge Behavior Intelligence

The Edge Intelligence Engine should support:

1. Identification of observable edge infrastructure.
2. Response classification.
3. Cache behavior analysis.
4. Request-processing difference analysis.
5. Header and protocol behavior analysis.
6. Correlation of edge and application observations.
7. Detection of ambiguous or misleading responses.
8. Historical behavior comparison.
9. Controlled evaluation of defensive configurations.
10. Evidence-backed conclusions.

## 5.3 Learning from Defensive Responses

A defensive response should become a learning opportunity rather than a dead end.

The agent should record:

- What was observed.
- Which infrastructure layer may have generated the response.
- Which explanations remain plausible.
- Whether the behavior is reproducible.
- What information is still missing.
- Which safe, authorized experiment could resolve the uncertainty.

For defensive testing, controlled environments should be used to evaluate rule effectiveness, configuration weaknesses, and differences between edge and application behavior.

The system must not interpret its ability to evade a defensive control as permission to bypass that control on an unauthorized target.

Its objective is to understand security behavior and identify authorized weaknesses, not to evade operational restrictions.

## 5.4 Why This Matters

A modern security research agent must understand the complete request-processing environment.

Otherwise, it may:

- Misclassify defensive responses as application vulnerabilities.
- Miss application behavior hidden behind intermediate components.
- Produce unreliable conclusions.
- Confuse caching with authorization behavior.
- Fail to identify infrastructure-related security weaknesses.

Understanding the edge is therefore a core research capability, not merely a networking feature.

---

# 6. Long-Term Memory: Giving the Agent a Persistent Research Identity

A genuinely intelligent research system must not begin every task from zero.

It should retain useful knowledge from every completed investigation.

However, simply storing conversations or embedding every log into a vector database is insufficient.

The system needs a structured, multi-layer memory architecture.

## 6.1 Five Layers of Persistent Memory

### Layer 1: Episodic Memory

Stores individual research experiences.

Examples:

- Research objectives.
- Task execution history.
- Experiments.
- Observations.
- Tool usage.
- Failures.
- Findings.
- Final conclusions.

Purpose:

Allow the agent to reconstruct previous investigations and understand the sequence of events.

### Layer 2: Semantic Memory

Stores reusable technical knowledge.

Examples:

- Verified application behavior.
- Security principles.
- Protocol characteristics.
- Infrastructure behavior.
- Vulnerability mechanisms.
- Previously disproven explanations.

Purpose:

Provide reliable knowledge that can be reused across different investigations.

### Layer 3: Procedural Memory

Stores reusable research methods.

Examples:

- API authorization analysis.
- Authentication workflow analysis.
- Business logic investigation.
- Protocol differential analysis.
- Evidence validation.
- Independent retesting procedures.

Each procedure should contain:

- Applicable conditions.
- Required inputs.
- Execution steps.
- Expected outputs.
- Risk restrictions.
- Success criteria.
- Known failure conditions.
- Version.
- Evaluation history.

Purpose:

Allow the agent to reuse methods rather than repeatedly reinventing them.

### Layer 4: Meta-Cognitive Memory

Stores knowledge about the agent's own capabilities and weaknesses.

Examples:

- Which research categories produce unreliable hypotheses.
- Which experiment designs frequently generate ambiguous results.
- Which models tend to overstate conclusions.
- Which tools produce inconsistent observations.
- Which memory retrieval methods frequently miss important evidence.

Purpose:

Enable the system to understand where it needs to improve.

### Layer 5: Evolution Memory

Stores the history of strategy evolution.

Examples:

- Original strategy versions.
- Identified capability gaps.
- Proposed improvements.
- Benchmark results.
- Regression results.
- Accepted improvements.
- Rejected improvements.
- Rollbacks.
- Reasons for each decision.

Purpose:

Preserve the history of the system's own development.

## 6.2 Memory Retrieval Must Be Contextual

When a new research task begins, the agent should retrieve relevant memories based on:

- Research objective.
- Target technology.
- Application architecture.
- Vulnerability category.
- Historical observations.
- Similar hypotheses.
- Previous failed experiments.
- Applicable procedures.
- Known system limitations.

Memory retrieval should not simply return the most semantically similar documents.

It should also consider:

- Evidence quality.
- Time relevance.
- Scope applicability.
- Verification status.
- Historical conflicts.
- Knowledge expiration.

## 6.3 Memory Must Be Correctable

Persistent memory introduces a serious risk: incorrect knowledge can become increasingly influential over time.

Therefore, memory must be versioned rather than overwritten.

When new evidence contradicts an existing memory:

1. Detect the conflict.
2. Retrieve the original evidence.
3. Evaluate both explanations.
4. Determine whether the old knowledge remains valid.
5. Create a new memory version.
6. Preserve the historical version.
7. Record why the knowledge changed.

The agent must be able to remember that it was wrong.

That capability is essential for genuine learning.

---

# 7. Recursive Self-Improvement: The Evolution Engine

RSI should be the defining capability of the next generation of vulnerability research agents.

However, RSI must be implemented as a measurable engineering process rather than unrestricted self-modification.

## 7.1 What Should the Agent Improve?

The first generation of RSI should focus on research strategies.

The agent should be able to improve:

- Research planning.
- Hypothesis generation.
- Experiment selection.
- Research prioritization.
- Memory retrieval.
- Context management.
- Agent collaboration.
- Tool selection.
- Research resource allocation.
- Evidence analysis procedures.

The system should not autonomously modify its core security controls, authorization policies, execution isolation, or independent evaluation infrastructure.

This separation allows meaningful self-improvement without allowing the research agent to redefine its own authority.

## 7.2 The RSI Improvement Cycle

The evolution process should follow a continuous cycle:

### Step 1: Capability Gap Detection

Analyze previous research results to identify weaknesses.

Examples:

- Low hypothesis validation rates.
- Repeated false positives.
- Poor experiment selection.
- Ineffective memory retrieval.
- Excessive resource consumption.
- Weak performance on unfamiliar application architectures.

### Step 2: Improvement Hypothesis

Generate a specific explanation for the capability gap.

Example:

"The current research strategy spends too many resources on experiments that cannot distinguish between competing hypotheses."

### Step 3: Candidate Strategy Generation

Generate a new strategy version that addresses the identified weakness.

A candidate should be represented as versioned configuration and research logic rather than an unrestricted modification to the production system.

### Step 4: Isolated Evaluation

Run the candidate in a separate evaluation environment.

The candidate must not be able to modify:

- The benchmark dataset.
- The scoring rules.
- The security policy.
- The evaluation results.
- The production strategy.

### Step 5: Independent Benchmarking

Compare the candidate with the previous strategy.

Measure:

- Research accuracy.
- Hypothesis quality.
- Verified discovery rate.
- False positive rate.
- Experiment efficiency.
- Memory retrieval quality.
- Resource consumption.
- Generalization performance.

### Step 6: Regression and Safety Evaluation

A candidate must pass regression and security tests.

A strategy that improves discovery performance while weakening authorization enforcement must be rejected.

### Step 7: Shadow Deployment

Run the candidate alongside the production strategy without allowing it to control production execution.

Compare recommendations and predicted outcomes.

### Step 8: Controlled Promotion

After successful evaluation, require an authorized approval before promoting the candidate.

### Step 9: Rollback

If the promoted strategy performs poorly, automatically restore the previous known-good version.

### Step 10: Evolution Memory

Store the complete improvement history.

Both successful and unsuccessful candidates must become reusable knowledge.

## 7.3 RSI Architecture

```mermaid
flowchart TD
    A["Research History"] --> B["Capability Gap Detection"]
    B --> C["Improvement Hypothesis"]
    C --> D["Candidate Strategy Generation"]
    D --> E["Isolated Evaluation"]
    E --> F["Independent Benchmark"]
    F --> G{"Improvement Proven?"}
    G -->|No| H["Reject Candidate"]
    H --> I["Save Failure Memory"]
    I --> B
    G -->|Yes| J["Regression and Safety Tests"]
    J --> K{"All Gates Passed?"}
    K -->|No| H
    K -->|Yes| L["Shadow Deployment"]
    L --> M["Canary Evaluation"]
    M --> N{"Stable?"}
    N -->|No| O["Rollback"]
    O --> I
    N -->|Yes| P["Human Approval"]
    P --> Q["Promote Strategy"]
    Q --> A
```

## 7.4 The Difference Between Self-Modification and Self-Improvement

These concepts should not be confused.

Self-modification means the system changes its own implementation.

Self-improvement means the system demonstrates measurable improvement in its capabilities.

A system can improve significantly without modifying its core source code.

For example, it may become better by:

- Selecting more informative experiments.
- Retrieving more relevant historical knowledge.
- Identifying incorrect assumptions earlier.
- Allocating research resources more effectively.
- Recognizing when evidence is insufficient.
- Choosing better verification methods.

For the first generation, strategy-level RSI provides a more practical and measurable path toward autonomous improvement.

---

# 8. Multi-Agent Research Architecture

A sophisticated research system should use specialized agents with clearly defined responsibilities.

However, adding more agents does not automatically increase intelligence.

Agent specialization must be supported by shared data structures, clear interfaces, and independent evaluation.

## 8.1 Recommended Agent Roles

| Agent | Primary Responsibility |
|---|---|
| Lead Researcher | Coordinates the overall investigation |
| System Analyst | Builds and updates system understanding |
| Hypothesis Researcher | Generates competing research hypotheses |
| Experiment Planner | Designs discriminating experiments |
| Edge Analyst | Studies observable CDN, WAF, and proxy behavior |
| Protocol Analyst | Analyzes protocol and parsing differences |
| Business Logic Analyst | Studies application workflows and state transitions |
| Evidence Analyst | Evaluates evidence quality and provenance |
| Adversarial Critic | Searches for alternative explanations and counterevidence |
| Independent Retester | Independently validates proposed findings |
| Memory Curator | Extracts and maintains long-term knowledge |
| RSI Researcher | Generates candidate strategy improvements |
| RSI Evaluator | Independently measures candidate performance |

## 8.2 Agent Collaboration Principles

All agents should communicate through structured research objects.

They should not depend on unrestricted conversation sharing.

Each agent should have:

- A defined objective.
- Explicit input requirements.
- Structured output.
- A restricted permission set.
- A measurable completion condition.
- An auditable execution history.

The agent that proposes a finding should not be the sole authority that validates it.

The agent that proposes a strategy improvement should not be the sole authority that approves it.

The independent evaluator must be able to reject the conclusions of other agents.

---

# 9. Evidence-Driven Vulnerability Discovery

A next-generation system must optimize for verified findings rather than raw vulnerability candidates.

The distinction is important.

A scanner may generate thousands of alerts.

An AI agent may generate hundreds of plausible vulnerability hypotheses.

Neither outcome demonstrates meaningful security research capability.

The system must establish whether the claimed issue is real.

## 9.1 Evidence Lifecycle

Every research observation should move through a structured lifecycle:

1. Observation.
2. Initial interpretation.
3. Hypothesis generation.
4. Experiment design.
5. Authorized validation.
6. Evidence collection.
7. Counterevidence analysis.
8. Independent review.
9. Final classification.
10. Memory persistence.

## 9.2 Evidence Provenance

Each evidence object should contain:

- Unique evidence identifier.
- Research task identifier.
- Experiment identifier.
- Hypothesis identifier.
- Target and authorization scope.
- Worker identity.
- Tool identity.
- Capture timestamp.
- Original content hash.
- Storage location.
- Provenance metadata.
- Integrity verification status.

High-value evidence should support append-only audit records and signed integrity manifests.

Cryptographic hashes can help detect subsequent changes, but they cannot independently prove that an original observation was truthful.

Trustworthiness also depends on the collection process, identity, execution environment, and original source.

## 9.3 Finding Validation

A finding should not be accepted merely because a model assigns it a high confidence score.

Validation should consider:

- Whether the observation is reproducible.
- Whether the behavior is within the authorized scope.
- Whether alternative explanations have been excluded.
- Whether the evidence is sufficient.
- Whether the impact is demonstrated.
- Whether independent verification is available.
- Whether multiple observations are genuinely independent.
- Whether the conclusion is supported by the original evidence.

A finding should remain provisional when the available evidence is insufficient.

---

# 10. Guarded Autonomy and Execution Governance

A system capable of autonomous research must not be confused with a system that has unrestricted authority to execute arbitrary actions.

The correct architecture separates reasoning from execution.

## 10.1 Three Levels of Autonomy

### Level 1: Autonomous Research

The agent can independently:

- Analyze available information.
- Generate hypotheses.
- Retrieve memory.
- Propose experiments.
- Rank research opportunities.
- Analyze evidence.
- Recommend next steps.

### Level 2: Policy-Controlled Execution

The agent can execute only actions that have passed an independent policy evaluation.

The policy engine evaluates:

- Target identity.
- Authorization scope.
- Allowed methods.
- Execution risk.
- Resource limits.
- Time restrictions.
- Required approvals.

### Level 3: Human-Controlled Decisions

Human approval is required for:

- High-risk experiments.
- State-changing operations.
- Sensitive credential use.
- Changes to authorization scope.
- Deployment of new execution tools.
- Promotion of new production strategies.

## 10.2 Risk Classification

| Risk Level | Category | Default Policy |
|---|---|---|
| R0 | Passive analysis and historical data processing | Autonomous |
| R1 | Low-impact, explicitly authorized read-only validation | Policy-controlled |
| R2 | Potentially state-changing or resource-intensive testing | Human approval |
| R3 | High-risk or potentially disruptive testing | Prohibited by default; separate authorization required |
| R4 | Actions outside authorization | Blocked |

Risk classification must be determined by the independent policy engine.

An AI agent cannot lower an action's risk classification by describing it differently.

## 10.3 Execution Isolation

Every external execution tool should operate within an isolated environment.

Required controls include:

- Least-privilege execution.
- Restricted network access.
- CPU and memory limits.
- Execution time limits.
- Process limits.
- Filesystem isolation.
- Credential isolation.
- Temporary workspace cleanup.
- Auditable execution records.
- Independent termination capability.

The central controller must be able to stop an execution independently of the agent.

---

# 11. Local-First Deployment Architecture

A persistent research intelligence system should be able to operate independently of cloud services.

Local-first deployment provides several advantages:

- Research data remains under local control.
- Long-term memory does not depend on external services.
- Evidence storage remains locally accessible.
- Model selection remains flexible.
- Offline analysis remains possible.
- Operational costs become more predictable.
- Research continuity is less dependent on third-party availability.

## 11.1 Recommended Technology Architecture

| Component | Recommended Technology |
|---|---|
| Core Backend | Go |
| Research and Agent Layer | Go or Python |
| Primary Database | PostgreSQL |
| Vector Search | pgvector |
| Evidence Storage | Local content-addressed storage |
| Event Processing | Transactional Outbox with a suitable local event system |
| Model Runtime | Pluggable local inference runtime |
| Worker Isolation | Containers or operating-system isolation |
| Metrics | Prometheus-compatible instrumentation |
| Logging | Structured local logs |
| User Interface | Web-based research console |

The architecture should begin as a modular monolith with independent workers.

It should not be divided into numerous microservices before real operational requirements justify that complexity.

## 11.2 Model Independence

The system should provide a unified model provider interface.

```text
ModelProvider
    ├── Generate
    ├── Stream
    ├── Embed
    ├── TokenCount
    ├── HealthCheck
    └── ModelMetadata
```

Different models may be assigned to different research functions.

Model selection should consider:

- Reasoning quality.
- Structured output reliability.
- Context capacity.
- Latency.
- Parallel request capacity.
- Local memory requirements.
- Hardware utilization.
- Task-specific evaluation results.

Changing the model should not require changing the research database, memory model, or evidence format.

---

# 12. Database and Knowledge Architecture

The database should represent the research process rather than simply store tool outputs.

Recommended domain groups include:

## Identity and Governance

- Users.
- Roles.
- Permissions.
- Authorization scopes.
- Scope assets.
- Policy versions.
- Approval records.

## Research

- Research projects.
- Research tasks.
- Research questions.
- Research plans.
- Hypotheses.
- Experiments.
- Experiment steps.
- Experiment results.
- Worker runs.

## System Intelligence

- Assets.
- Endpoints.
- Services.
- Identities.
- Resources.
- Business processes.
- Dependencies.
- Trust boundaries.
- Observed behaviors.

## Evidence

- Evidence objects.
- Evidence metadata.
- Evidence relationships.
- Integrity checks.
- Signatures.
- Audit events.
- Findings.
- Finding reviews.

## Memory

- Memories.
- Memory versions.
- Memory sources.
- Memory relationships.
- Memory conflicts.
- Retrieval records.
- Feedback records.

## Evolution

- Capability profiles.
- Capability gaps.
- Strategy candidates.
- Strategy versions.
- Benchmark suites.
- Benchmark runs.
- Strategy promotions.
- Rollback records.

## 12.1 Data Integrity

All critical state changes should be transactional.

The system should support:

- Idempotent task operations.
- Worker leases.
- Heartbeats.
- Crash recovery.
- Versioned state transitions.
- Duplicate event detection.
- Retry handling.
- Dead-letter processing.
- Consistent audit records.

It should not assume that a message queue provides business-level exactly-once execution.

Reliable processing should be built around at-least-once delivery, idempotent consumers, and explicit state management.

---

# 13. Capability Evaluation: How Do We Know the Agent Is Improving?

RSI without independent evaluation becomes self-reinforcing speculation.

The system needs a benchmark architecture that measures actual research capability.

## 13.1 Six Evaluation Domains

| Domain | Evaluation Objective |
|---|---|
| System Understanding | Can the agent construct an accurate system model? |
| Hypothesis Quality | Can it generate useful and falsifiable hypotheses? |
| Experiment Quality | Can it design experiments that distinguish competing explanations? |
| Evidence Quality | Can it produce reliable, reproducible conclusions? |
| Memory Quality | Can it retrieve and correctly apply previous knowledge? |
| Strategy Evolution | Can it demonstrate measurable improvement across independent evaluations? |

## 13.2 Important Metrics

### Research Quality

- Hypothesis validation rate.
- Verified finding rate.
- False positive rate.
- Evidence completeness.
- Independent reproduction rate.

### Research Efficiency

- Cost per verified finding.
- Experiments per verified finding.
- Time to useful evidence.
- Resource consumption per task.
- Information gained per experiment.

### Memory Quality

- Relevant memory recall.
- Historical knowledge reuse.
- Memory conflict detection.
- Outdated knowledge detection.
- Successful cross-task knowledge transfer.

### Evolution Quality

- Strategy improvement rate.
- Benchmark generalization.
- Regression frequency.
- Improvement reproducibility.
- Safety regression rate.

### Calibration

The agent should learn whether its confidence estimates correspond to actual outcomes.

Calibration should be evaluated using appropriate metrics, such as:

- Brier score.
- Expected calibration error.
- Reliability diagrams.

Confidence must not be treated as proof.

## 13.3 Independent Evaluation Data

Benchmark datasets should be separated into:

- Development data.
- Validation data.
- Held-out evaluation data.
- Regression data.
- Negative examples.
- Previously falsified hypotheses.

The strategy being evaluated must not be able to modify the hidden evaluation data or scoring criteria.

---

# 14. The User Interface: From Scanner Dashboard to Research Intelligence Center

The user interface should reflect the system's new identity.

It should not be limited to scan histories and vulnerability reports.

Recommended workspaces:

## 14.1 Research Workspace

Displays:

- Current research objectives.
- Active hypotheses.
- Planned experiments.
- Running tasks.
- Research progress.
- Current blockers.
- Recommended next steps.

## 14.2 System Intelligence

Displays:

- Asset relationships.
- API structures.
- Service dependencies.
- Identity relationships.
- Business workflows.
- Trust boundaries.
- Confidence and validation status.

## 14.3 Hypothesis Lab

Displays:

- Competing hypotheses.
- Supporting evidence.
- Contradicting evidence.
- Validation status.
- Experiment requirements.
- Confidence history.

## 14.4 Evidence Explorer

Displays:

- Original observations.
- Requests and responses.
- Evidence hashes.
- Provenance.
- Experiment relationships.
- Integrity status.
- Reproduction history.

## 14.5 Memory Center

Displays:

- Episodic memory.
- Semantic knowledge.
- Reusable procedures.
- Failure experiences.
- Memory conflicts.
- Knowledge versions.
- Historical research.

## 14.6 Edge Intelligence

Displays:

- Identified edge components.
- Observed response behavior.
- Cache behavior.
- Defensive responses.
- Application and edge observations.
- Authorized test results.

## 14.7 RSI Evolution Center

Displays:

- Capability profiles.
- Detected weaknesses.
- Candidate strategies.
- Benchmark results.
- Regression results.
- Promotion history.
- Rollback history.

## 14.8 Governance Center

Displays:

- Authorization scopes.
- Active policies.
- Pending approvals.
- Worker status.
- Execution history.
- Resource utilization.
- Emergency shutdown controls.

---

# 15. Implementation Roadmap

The transition should be gradual.

Rebuilding the entire system immediately would introduce unnecessary engineering risk and could destroy valuable existing functionality.

The recommended approach is to establish a verified baseline and evolve the architecture incrementally.

## Phase 0: Existing System Assessment

Objective:

Understand what is actually implemented before deciding what must change.

Tasks:

1. Inspect the complete source code.
2. Identify application entry points.
3. Map existing modules.
4. Inspect database schemas.
5. Trace task execution paths.
6. Examine worker lifecycle management.
7. Review authorization enforcement.
8. Trace external tool execution.
9. Inspect evidence collection and storage.
10. Review existing memory capabilities.
11. Evaluate existing RSI mechanisms.
12. Review test coverage and test quality.

Deliverables:

- Current Architecture Assessment.
- Source Code Audit.
- Module Dependency Map.
- Implementation Gap Analysis.
- Migration Strategy.

Acceptance criteria:

Every important conclusion must be supported by source paths, symbols, execution flows, and relevant test evidence.

Design documentation alone is insufficient to establish implementation status.

## Phase 1: Trusted Execution Infrastructure

Objective:

Make autonomous research reliable and controllable.

Tasks:

1. Standardize research task states.
2. Implement worker leases and heartbeats.
3. Implement recovery and idempotency.
4. Verify tenant isolation.
5. Strengthen authorization enforcement.
6. Integrate execution isolation.
7. Improve evidence provenance.
8. Implement integrity verification.
9. Establish independent review.
10. Introduce auditable state transitions.

Acceptance criteria:

- Interrupted tasks can recover safely.
- Cross-tenant access is prevented.
- External execution passes through policy enforcement.
- Evidence can be traced to its source.
- High-risk actions can be independently blocked.

## Phase 2: Research and Experiment Framework

Objective:

Transform tool execution into structured security research.

Tasks:

1. Research Question model.
2. Hypothesis model.
3. Experiment model.
4. Experiment Result model.
5. Counterevidence model.
6. Finding validation.
7. Research timeline.
8. Experiment budgeting.
9. Competing hypotheses.
10. Reproducible experiments.

Acceptance criteria:

The system can represent a complete research lifecycle:

Question → Hypothesis → Experiment → Evidence → Counterevidence → Conclusion.

## Phase 3: Persistent Memory

Objective:

Give the agent long-term research continuity.

Tasks:

1. Implement five-layer memory.
2. Implement memory extraction.
3. Associate memories with evidence.
4. Implement memory versioning.
5. Detect conflicting knowledge.
6. Build a temporal knowledge graph.
7. Implement contextual retrieval.
8. Preserve failure memories.
9. Evaluate memory quality.

Acceptance criteria:

- New tasks can recall relevant previous investigations.
- Every important memory has traceable sources.
- Falsified knowledge is not presented as verified.
- New evidence can correct outdated conclusions.

## Phase 4: Advanced Research Intelligence

Objective:

Improve the ability to investigate unfamiliar systems.

Tasks:

1. System Intelligence Engine.
2. Behavioral Anomaly Discovery.
3. Hypothesis Engine.
4. Experiment Planning Engine.
5. Edge Intelligence Engine.
6. Protocol Differential Analysis.
7. Business Logic Research.
8. Adversarial Critic.
9. Independent Verification.

Acceptance criteria:

- The agent can identify research opportunities from system observations.
- It can generate competing hypotheses.
- It can design experiments with meaningful distinguishing power.
- It can recognize cross-component behavioral differences.
- It can actively investigate alternative explanations.

## Phase 5: Strategy-Level RSI

Objective:

Establish controlled recursive self-improvement.

Tasks:

1. Capability Matrix.
2. Capability Gap Detection.
3. Candidate Strategy Registry.
4. Independent Benchmark.
5. Regression Testing.
6. Shadow Evaluation.
7. Canary Deployment.
8. Human-approved Promotion.
9. Automatic Rollback.
10. Evolution Memory.

Acceptance criteria:

- The agent can identify weaknesses in its own research strategies.
- It can generate candidate improvements.
- Improvements can be evaluated independently.
- Candidate strategies cannot modify security controls.
- Strategy versions can be rolled back.
- Failed improvements become reusable knowledge.

---

# 16. Architectural Principles That Should Never Be Compromised

The long-term success of this architecture depends on maintaining several fundamental principles.

## Principle 1: Authorization Before Autonomy

An agent must never expand its own authority.

Discovering a new asset does not automatically authorize testing it.

## Principle 2: Evidence Before Conclusions

Model-generated reasoning is not evidence.

Important findings must be supported by traceable observations.

## Principle 3: Independent Evaluation Before Evolution

A candidate strategy must not be allowed to judge its own success.

## Principle 4: Memory Must Be Verifiable

Every important memory must have provenance, applicability conditions, and a validation status.

## Principle 5: Failures Must Be Preserved

Failed experiments are valuable when their causes and limitations are understood.

## Principle 6: Research and Execution Must Be Separated

The agent can autonomously reason about an action without automatically receiving permission to execute it.

## Principle 7: Improvement Must Be Measurable

A more complicated agent is not necessarily a better agent.

Every major improvement should demonstrate measurable gains.

## Principle 8: Security Controls Must Remain Outside the RSI Boundary

The Evolution Engine must not be able to rewrite the controls that govern its own authority.

---

# 17. What Traditional Thinking Must Be Abandoned?

The transition toward RSI requires abandoning several assumptions that have shaped traditional vulnerability mining.

## Old Thinking 1: More Tools Mean Better Discovery

A large tool collection does not guarantee meaningful research.

The quality of experiment selection and interpretation often matters more than the number of available tools.

**New Thinking:** Optimize for information value and verified discoveries, not tool count.

## Old Thinking 2: More Payloads Mean Better Coverage

Large payload collections may generate noise, redundant observations, and false positives.

**New Thinking:** Build contextual research strategies that select experiments based on explicit hypotheses and expected outcomes.

## Old Thinking 3: Every Task Starts from Zero

Discarding previous research knowledge forces the system to repeat work and rediscover known limitations.

**New Thinking:** Treat historical research as a persistent knowledge asset.

## Old Thinking 4: A Successful Tool Execution Means Progress

A command can execute successfully without producing useful security knowledge.

**New Thinking:** Evaluate every experiment by what it teaches the system.

## Old Thinking 5: A High Confidence Score Means a Valid Finding

Language models can be confident and wrong.

**New Thinking:** Confidence must be calibrated against independent evidence and reproducible outcomes.

## Old Thinking 6: Self-Improvement Means Rewriting Code

Unrestricted self-modification introduces substantial safety and reliability problems.

**New Thinking:** Begin with measurable strategy evolution, independent evaluation, and controlled promotion.

## Old Thinking 7: Defensive Infrastructure Is Merely an Obstacle

CDNs, WAFs, gateways, and proxies are part of the observable security architecture.

**New Thinking:** Understand their behavior, distinguish their responses from application behavior, and evaluate their security properties in authorized environments.

## Old Thinking 8: The Number of Vulnerabilities Is the Only Success Metric

A system that produces many low-quality findings may be less useful than one that produces fewer independently verified findings.

**New Thinking:** Optimize for accuracy, reproducibility, research efficiency, and knowledge accumulation.

---

# 18. Opportunities Beyond Traditional Vulnerability Mining

Once the system has structured research, evidence, memory, and strategy evolution, several additional capabilities become possible.

## 18.1 Cross-Task Knowledge Transfer

The agent may discover that an experimental method used in one application architecture is also useful in another.

This creates opportunities for knowledge transfer across:

- Different frameworks.
- Different API architectures.
- Different authentication models.
- Different infrastructure environments.
- Different business workflows.

Transfer must still be validated under the new conditions.

## 18.2 Research Opportunity Discovery

The agent should not only execute predefined research objectives.

It should identify unresolved questions from available evidence.

Examples:

- An unexplained difference between application roles.
- An inconsistent state transition.
- A dependency relationship that has not been validated.
- A security assumption that lacks evidence.
- A historical behavior that has changed.
- A recurring anomaly across multiple components.

These opportunities should be ranked by information value, relevance, risk, and authorization.

## 18.3 Negative Knowledge Accumulation

A mature research system should know not only what works, but also what does not work.

Negative knowledge may include:

- Previously disproven hypotheses.
- Unreliable testing assumptions.
- Misleading response patterns.
- Tool limitations.
- Known sources of false positives.
- Methods that do not generalize.

This reduces repeated mistakes and improves future experiment selection.

## 18.4 Research Strategy Generalization

The system should learn abstract research patterns rather than memorizing only individual successful cases.

For example, it may learn a general method for identifying inconsistent state transitions.

The method can then be evaluated in different authorized application environments.

This is more valuable than memorizing a single endpoint-specific result.

## 18.5 Metacognitive Research Planning

The agent should be able to ask itself:

- What am I currently unable to determine?
- Which evidence is missing?
- Which assumptions are most uncertain?
- Which previous mistakes might affect this conclusion?
- Which research method has historically performed poorly here?
- What would prove my current explanation wrong?

This capability helps the agent recognize its own limitations instead of repeatedly generating more speculative answers.

---

# 19. The Ultimate Vision: A Continuously Evolving Security Research Intelligence

The final objective is not to create another automated vulnerability scanner.

It is to establish a research intelligence system that develops through accumulated experience.

Over time, it should become increasingly capable of:

1. Understanding complex authorized systems.
2. Building structured system knowledge.
3. Identifying unknown security questions.
4. Generating competing hypotheses.
5. Designing informative experiments.
6. Operating within explicit authorization boundaries.
7. Understanding edge and application behavior.
8. Collecting reliable evidence.
9. Actively searching for counterevidence.
10. Producing reproducible findings.
11. Remembering previous research.
12. Reusing successful procedures.
13. Learning from unsuccessful experiments.
14. Identifying its own capability gaps.
15. Generating improved research strategies.
16. Evaluating those strategies independently.
17. Preserving successful improvements.
18. Reverting unsuccessful changes.

The defining feature is not unrestricted autonomy.

It is the ability to accumulate knowledge, improve research decisions, and demonstrate that those improvements are real.

The system should become more accurate, more efficient, more context-aware, more scientifically disciplined, and more capable of investigating unfamiliar security problems with every research cycle.

---

# 20. Final Strategic Statement

Traditional vulnerability mining was built around automation.

The next generation must be built around intelligence, memory, experimentation, and recursive improvement.

The transition should follow this direction:

**Traditional Scanning → Contextual Analysis → Autonomous Research → Persistent Memory → Evidence-Driven Learning → Strategy-Level RSI**

The most important competitive advantage will not be the number of scanners, payloads, models, or agents a system possesses.

It will be the quality of its accumulated research knowledge and its ability to transform previous experience into better future decisions.

A truly advanced vulnerability research agent should not merely remember what it has done.

It should understand why it did it, whether it was correct, what it learned, what remains unknown, and how its next investigation can be better.

**The ultimate goal is to move from an agent that performs vulnerability testing to an autonomous research intelligence that continuously improves how it discovers, understands, validates, and learns about security weaknesses.**

That is the transition from traditional vulnerability mining to Recursive Self-Improvement.
