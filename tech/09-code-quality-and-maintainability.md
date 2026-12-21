---
council: tech
domain: code-quality-and-maintainability
title: "Code quality and maintainability"
summary: "Keep code understandable and safely changeable through cohesive boundaries, review, automated feedback, purposeful documentation and explicit debt trade-offs."
keywords: ["maintainability", "refactoring", "technical debt", "code review", "naming", "cohesion", "coupling", "documentation", "complexity", "convention", "lint", "ownership"]
use_when: ["Review maintainability", "plan refactor", "triage technical debt", "improve code review"]
related: ["./01-architecture-and-system-design.md", "./06-testing-and-quality.md", "./08-supply-chain-and-release.md", "../design/06-visual-and-design-systems.md", "../product/03-prioritisation.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Code quality and maintainability

> **Summary:** Code quality and maintainability keeps code understandable and safe to change through clear boundaries, effective review, automated feedback, useful documentation and explicit decisions about technical debt. The main decision it supports is when to refactor, when to live with a flaw and how to show the cost of each to the people deciding.

## Why this matters

Code quality and maintainability decides how cheaply a team can change a system next month and next year. Most software spends most of its life being changed, so code that is hard to read or to change slows every later feature and raises the risk of each release.

Two patterns recur. **Clever code** favours brevity or technique over clarity, so the next reader cannot see the intent. A **god module** collects unrelated responsibilities, so any change touches it and conflicts with everyone else. Affected groups include new team members, the maintainers who inherit the code and product teams whose delivery slows without explanation.

In the developer SDK example below, duplicated retry logic has diverged between clients. In the B2B dashboard example, a tangled reporting module makes every change risky. Investing in clarity costs time now. Paying interest on unmanaged debt costs more each quarter.

## Core principles

### Aim for cohesion, low coupling and clear names

Group things that change together and separate things that change for different reasons (see `./01-architecture-and-system-design.md`). Use names that state intent, keep control flow readable, and write comments that explain why, not what. Review changes in small pieces, and automate formatting and linting so reviewers spend their attention on design and risk, not style.

### Refactor in small, safe steps

Refactoring changes structure without changing behaviour. When a module lacks tests, add characterisation tests that record what it currently does before changing it. Make incremental changes with a way to back out, instead of a big rewrite that replaces everything at once. Weigh duplication against abstraction: merge code only when the behaviours evolve together, because a premature shared abstraction can couple unrelated things.

### Make technical debt visible

The debt metaphor, from Ward Cunningham, describes a shortcut that is cheap now and costs interest later. Record debt with its impact, the cost of repaying it, an owner and a trigger to revisit. Show the effect in terms product decisions can weigh, such as slower changes in a specific area or a higher defect rate, so the trade-off can be prioritised with feature work (see `../product/03-prioritisation.md`).

### Review with purpose

Code review should check design, correctness, tests, security and maintainability, and keep the change small enough to review properly. Google's engineering guidance emphasises that the reviewer should ensure that the change improves overall code health. Rotate review so knowledge is shared.

### Keep ownership and documentation current

Document runbooks and the decisions that are not obvious from code. Make sure more than one person can maintain each area. Complexity metrics, such as cyclomatic complexity, are signals for investigation, not targets, and fixing the number does not guarantee better code.

## Frameworks and models

- **Refactoring (Martin Fowler).** A catalogue of behaviour-preserving changes. Supports safe restructuring. Failure case: refactoring without tests.
- **Technical debt metaphor (Ward Cunningham).** Describes the cost of shortcuts. Failure case: using "debt" to label any code someone dislikes.
- **Code review guidance (Google).** Practices for effective, healthy review. Failure case: applying a standard of perfection that stalls changes.
- **Information hiding (David Parnas).** A criterion for module boundaries.
- **Clean architecture (Robert C. Martin).** A practitioner approach to layering; treat it as an opinion, not a standard.

## Questions to ask

Understanding and structure:
- Could a new maintainer explain what this code does and why?
- Which changes should be independent of each other?
- Do these behaviours really evolve together, or only look similar?
- Which source is authoritative where two copies exist?

Safety of change:
- What proves behaviour is preserved after the refactor?
- Can we improve this in small steps with a way to back out?
- What substantive risk should the reviewer concentrate on?

Debt and ownership:
- What does this debt prevent the team from doing, and what evidence shows it?
- Who can maintain this if its owner leaves?
- What user or developer pain is evidenced, rather than assumed?

## Checklist

Readability and review:
- [ ] Review naming and control flow with a peer (evidence: review comments on intent and clarity).
- [ ] Automate formatting and linting (evidence: pipeline checks that fail on violations).
- [ ] Keep changes small enough to review properly (evidence: pull request size trend).

Structure and refactoring:
- [ ] Identify cohesive boundaries and split safely (evidence: module dependency review).
- [ ] Compare reasons for change before extracting shared code (evidence: note on how behaviours differ).
- [ ] Add characterisation tests before refactoring (evidence: tests committed ahead of the change).
- [ ] Plan incremental seams and a way to roll back (evidence: step plan in the pull request).

Debt and continuity:
- [ ] Record impact, cost, owner and revisit trigger for each debt item (evidence: debt register).
- [ ] Review documentation alongside behaviour changes (evidence: docs updated in the same change).
- [ ] Document a runbook and rotate reviewers (evidence: runbook and review rota).
- [ ] Use complexity metrics only as signals for investigation (evidence: notes on how metrics were used).

## Common pitfalls and anti-patterns

- **Clever code** — Conciseness obscures intent. Correct by reviewing naming and control flow with a peer.
- **God module** — Unrelated responsibilities are coupled. Correct by identifying cohesive boundaries.
- **DRY absolutism** — Unrelated code is forced into one abstraction. Correct by comparing reasons for change first.
- **Refactor without tests** — Behaviour changes unintentionally. Correct by adding characterisation tests first.
- **Style wars** — Review energy is spent on formatting. Correct by automating formatting and linting.
- **Debt invisible** — Future cost is omitted from the roadmap. Correct by recording impact, owner and trigger.
- **Comment rot** — Documentation contradicts code. Correct by updating docs with behaviour changes.
- **Big rewrite** — Risky replacement without a migration path. Correct by planning incremental seams.
- **Ownership silo** — Only one person understands a module. Correct by documenting runbooks and rotating review.
- **Metric fetish** — A complexity count replaces judgement. Correct by using metrics as investigation signals.

## Worked example: Developer SDK

All details are synthetic and illustrative, not observed data.

**Context.** An SDK has clients in several languages, each with its own retry logic. **Observed problem.** The retry behaviour has diverged, so some clients retry too aggressively and others not at all. **Assumptions.** The differences are partly deliberate, for platform reasons; customers rely on current behaviour; contract tests are feasible.

**Application.** The team first maps the differences between the retry implementations, then extracts a shared policy only where behaviour should be the same. It adds contract tests that describe the intended behaviour, documents the semantics and publishes migration notes for any change.

**Decision and trade-off.** Before: copy a fix into each client when a bug appears. After: a shared, documented retry policy with tests. The rejected alternative is a single abstraction forced onto all clients, which would hide platform differences. The trade-off is effort now and a need to coordinate releases across clients.

**Verification.** Run the contract tests against each client, count defects related to retries after release and check that migration notes cover every changed behaviour. A client that fails the contract tests is not released.

## Worked example: B2B dashboard

All details are synthetic and illustrative, not observed data.

**Context.** A reporting module has grown tangled over several years. **Observed problem.** Changes to reports take longer than expected and often break unrelated reports. **Assumptions.** The module has few tests; two engineers understand it; the roadmap has pressure for new reports.

**Application.** The team adds characterisation tests around current outputs, refactors behind those tests in small steps and records debt repayment against the opportunity cost of delayed features. It measures change lead time and defect rate for the module before and after.

**Decision and trade-off.** Before: add each new report to the existing structure. After: spend a bounded period restructuring, then build new reports on the cleaner seams. The rejected alternative is a full rewrite, which risks losing behaviour customers rely on. The trade-off is slower feature delivery for a period.

**Verification.** Compare lead time and defects for the module against the earlier baseline, confirm the characterisation tests still pass after each step and review the debt register at a set date. Figures are illustrative until measured.

## Signals you're doing it right

- Automated formatting and lint checks, a debt register with owners and triggers, and characterisation tests for risky areas exist and are reviewed by engineering leads.
- The team can answer "Who can maintain it if the owner leaves?" and "What user or developer pain is evidenced?" with named people and data.
- A reviewer can show where a **Big rewrite** would be caught, for example in a requirement for incremental seams and a rollback plan.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/03-prioritisation.md`):** quantify debt impact and the product investment it displaces.
- **Design (`../design/06-visual-and-design-systems.md`):** align component APIs, semantic tokens and code and design migration. Tension to record: delivering features against paying down structure.
- **Tech (`./06-testing-and-quality.md`):** tests give the safety net for refactoring.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T6 — David Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623)
- [T36 — Martin Fowler, Refactoring (author resource)](https://refactoring.com/)
- [T37 — Ward Cunningham, Debt Metaphor (author)](https://wiki.c2.com/?TechnicalDebt)
- [T38 — Google Engineering Practices, Code Review](https://google.github.io/eng-practices/review/)
