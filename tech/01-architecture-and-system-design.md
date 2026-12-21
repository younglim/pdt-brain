---
council: tech
domain: architecture-and-system-design
title: "Architecture and system design"
summary: "Choose architecture according to quality attributes, boundaries, failure domains and change costs; use evidence and reversible experiments before adding distributed complexity."
keywords: ["architecture", "C4", "ADR", "boundary", "coupling", "cohesion", "monolith", "microservice", "scaling", "trade-off", "quality attribute", "reversibility"]
use_when: ["Design system architecture", "choose monolith or services", "review technical proposal", "decide architecture trade-offs"]
related: ["../product/04-requirements-and-specs.md", "./02-security.md", "./05-reliability-and-performance.md", "./09-code-quality-and-maintainability.md", "../design/04-interaction-and-information-architecture.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Architecture and system design

> **Summary:** Architecture and system design chooses structure according to quality attributes, boundaries, failure domains and the cost of change. The main decision it supports is how much complexity a system needs now, using evidence and reversible experiments before adding distributed complexity.

## Why this matters

Architecture decides which changes are cheap and which are expensive, and which failures stay local and which spread. Choices made early are hard to reverse, so the decision benefits from explicit trade-offs and a plan to revisit.

Two patterns are common. A **distributed monolith** splits a system into services that must still be deployed and changed together, so the team pays the operational cost of distribution without the independence. **Premature services** introduce that cost before any scaling or team-autonomy need exists. Affected groups include engineers who carry the operational burden, on-call staff, product teams waiting on cross-team changes and users who meet cascading failures.

In the marketplace example below, splitting catalogue, orders and payments into services on day one multiplies deployment and data coordination work. In the AI summariser example, a synchronous design can time out and leak load between tenants. Deciding with evidence costs a short design review. Reversing a premature split costs months.

## Core principles

### Describe the system at the right level

The C4 model offers context, container, component and code views. Draw the levels that help the decision, not all of them. Map trust boundaries, data ownership and the dependency graph, and verify diagrams against the deployed system, since a diagram that diverges from runtime misleads.

### Decide from quality attributes

Write quality attribute scenarios: a stimulus, the environment, the required response and a measure. For example, a hypothetical "under normal load, 95 per cent of summary requests return within 5 seconds". Compare options such as a modular monolith and services, or synchronous and asynchronous processing, against these scenarios, expected scaling and team structure. Benchmark the actual bottleneck before optimising it.

### Draw boundaries that hide change

Information hiding (Parnas) says to divide a system so that each module hides a design decision likely to change. Bounded contexts (Evans) draw boundaries around consistent domain models. Aim for high cohesion inside a boundary and low coupling across it, with public contracts and a single owner for each data set. A shared database that several writers use bypasses those contracts.

### Model failure domains

Identify critical dependencies and what happens when each is unavailable. A single failure domain, such as one database or provider, can take the whole system down. Decide where to isolate, degrade or queue (see `./05-reliability-and-performance.md`).

### Record decisions and keep them reversible

An architecture decision record (ADR) states the context, the options considered, the decision, the consequences, an owner and a trigger to revisit. Prefer reversible experiments, such as a time-boxed spike, when the decision is expensive to undo. Record what would change the decision.

## Frameworks and models

- **C4 model (Simon Brown).** Supports communicating structure at several levels. Inspect diagrams against deployed infrastructure. Failure case: diagram fiction, drawn once and never updated.
- **Architecture decision records (Michael Nygard).** Supports keeping rationale with the code. Inspect whether records list alternatives and revisit triggers. Failure case: records that only describe the chosen option.
- **Bounded contexts (Eric Evans).** From domain-driven design; supports deciding where models and ownership separate. Assumes domain understanding. Failure case: drawing boundaries around technical layers instead of domain concepts.
- **Information hiding (David Parnas).** A classic criterion for decomposition. Failure case: splitting by processing step, which spreads change across modules.
- **Quality attribute scenarios (SEI).** Supports making architectural goals testable. Failure case: scenarios with no measure.

## Questions to ask

Boundaries and ownership:
- What breaks if one service or module changes, and who finds out?
- Who owns this data, and who can change its schema safely?
- Which dependencies are missing from our diagram?

Justifying complexity:
- What scaling or team-autonomy need justifies a split, and what is the evidence?
- What load or failure must the design handle, and how will we measure it?
- What evidence supports this complexity over a simpler option?

Failure and change:
- What happens when a critical dependency is unavailable?
- Can we undo this decision safely, and at what cost?
- Why was this choice made, and what would make us revisit it?

## Checklist

Structure:
- [ ] Map dependencies and deployment coupling (evidence: dependency graph reviewed by the owning teams).
- [ ] Verify C4 views against the deployed system (evidence: diagram review dated against release).
- [ ] Document ownership and public contracts (evidence: contract or interface documentation with owner).
- [ ] Specify data ownership and access patterns (evidence: data ownership table).

Decision quality:
- [ ] Compare a modular monolith against services for this case (evidence: options in the ADR).
- [ ] Write quality attribute scenarios with measures (evidence: scenario list linked to tests).
- [ ] Benchmark the current bottleneck before optimising (evidence: profile or load test results).
- [ ] Record alternatives, decision and revisit triggers (evidence: ADR in the repository).

Risk and reversibility:
- [ ] Identify reversal cost and a migration plan (evidence: ADR section on reversal).
- [ ] Map critical dependencies and failure paths (evidence: failure mode table).

## Common pitfalls and anti-patterns

- **Distributed monolith** — Services deploy independently in name only. Correct by mapping deployment coupling and merging or decoupling.
- **Premature services** — Operational cost precedes need. Correct by starting modular and splitting on evidence.
- **Boundary leakage** — Domain internals are shared across components. Correct by defining public contracts.
- **Diagram fiction** — The diagram diverges from runtime. Correct by verifying views against deployment.
- **One-way gamble** — An irreversible choice is made without a spike. Correct by identifying reversal cost first.
- **Quality vagueness** — Architecture lacks measurable targets. Correct by writing quality attribute scenarios.
- **Shared database coupling** — Independent writers bypass contracts. Correct by assigning single data ownership.
- **Single failure domain** — One dependency takes everything down. Correct by mapping failure paths and isolating.
- **Architecture astronaut** — Complexity solves hypothetical scale. Correct by benchmarking the real bottleneck.
- **ADR amnesia** — Rationale disappears. Correct by recording decisions and triggers.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A new marketplace with one team needs catalogue, orders and payments. **Observed problem.** The team is debating microservices from the start. **Assumptions.** One team of eight; moderate early load; payments carry the strictest security and audit needs; no evidence yet that components scale differently.

**Application.** The team starts with a modular monolith with separate catalogue and order modules and isolates the payment boundary behind an interface with its own data. It models failure for the payment provider and defines growth triggers, such as sustained load on search or a second team owning orders, before extracting any service.

**Decision and trade-off.** Before: three services from the outset. After: a modular monolith with a hardened payment boundary. The rejected alternative is early microservices, which would add deployment, tracing and data coordination cost. The trade-off is that extraction later requires migration work if triggers are met.

**Verification.** Check that module dependencies follow the intended direction using an automated dependency test, run a payment-provider outage drill and review growth metrics against the triggers each quarter. Treat any direct access to payment data from other modules as a failing check.

## Worked example: AI summariser

All details are synthetic and illustrative, not observed data.

**Context.** A B2B product adds a feature that summarises support tickets with a language model. **Observed problem.** Model calls are slow and variable, and large tenants could starve small ones. **Assumptions.** Summaries can arrive within a minute; model provider has rate limits; tenant data must not mix.

**Application.** The team compares synchronous processing with queued processing, draws context and container diagrams, and evaluates latency, tenant isolation and cost. It writes an ADR with the options and a reversal plan.

**Decision and trade-off.** Before: call the model inside the request. After: queue summarisation jobs, with per-tenant limits and status shown to the user. The rejected alternative is synchronous calls, which risk timeouts and cross-tenant interference. The trade-off is added complexity and a delay in showing results.

**Verification.** Load test with a mix of large and small tenants, confirm per-tenant isolation and measure the proposed latency scenario. A failed isolation test blocks release. See `./04-ai-and-llm-engineering.md` for model-specific controls.

## Signals you're doing it right

- Dependency maps, C4 views checked against deployment, and ADRs with revisit triggers exist and are reviewed by the owning teams.
- The team can answer "What evidence supports this complexity?" and "Why was this choice made?" from the records.
- A reviewer can show where a **Single failure domain** would be detected, for example through a failure path table or outage drill.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`):** translate quality attributes into explicit requirements and trade-off decisions. Tension to record: delivery speed against structural investment.
- **Design (`../design/04-interaction-and-information-architecture.md`):** make sure system state and failure recovery can be represented in the interaction design.
- **Tech (`./02-security.md`, `./05-reliability-and-performance.md`):** trust boundaries and failure domains are shared concerns; security owns controls and reliability owns targets.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T1 — ISO/IEC 25010:2023, product quality model (catalogue)](https://www.iso.org/standard/78176.html)
- [T6 — David Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623)
- [T7 — Simon Brown, C4 model](https://c4model.com/)
- [T8 — Michael Nygard, Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
