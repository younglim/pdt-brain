---
council: product
domain: requirements-and-specs
title: "Requirements and specifications"
summary: "Translate intent into testable behaviour, constraints, exclusions and quality attributes without dictating avoidable implementation details."
keywords: ["PRD", "user story", "acceptance criteria", "BDD", "non-goals", "NFR", "edge case", "definition of done", "traceability", "requirements", "scope", "quality attributes"]
use_when: ["Draft a PRD", "review acceptance criteria", "clarify feature scope", "specify failure behaviour"]
related: ["../design/04-interaction-and-information-architecture.md", "../tech/01-architecture-and-system-design.md", "../tech/06-testing-and-quality.md", "./01-problem-discovery.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Requirements and specifications

> **Summary:** Requirements and specifications turn product intent into testable behaviour, constraints, exclusions and quality attributes. The main decision they support is what counts as done for a change, stated clearly enough that design, engineering and QA can verify it without guessing and without prescribing avoidable implementation.

## Why this matters

Requirements and specifications decide what the team agrees to build and how it will know the work is complete. Unclear requirements are expensive because each reader fills the gap differently, and the difference surfaces late, in review or after release.

Two symptoms are common. A **solution masquerade** states a user interface as the requirement, which closes off better options before the problem is understood. A **vague adjective**, such as "fast" or "secure", cannot be tested, so teams argue about whether it was met. Affected groups include designers who inherit a fixed solution, engineers who guess, testers who cannot verify and users who meet the unspecified failure case.

In the marketplace example below, a refund flow that ignores duplicate requests risks paying twice. In the internal tool example, a report export without role rules may leak data. Writing these cases before design costs a short review. Finding them in production costs money, trust and incident work.

## Core principles

### Use a compact PRD skeleton

A product requirements document should cover: the evidence and problem, the objective and outcome, the users, scope and explicit non-goals, risks and assumptions, functional requirements, quality requirements, and how success is measured. Keep it short enough to be read and updated. Link to discovery evidence instead of copying it (see `./01-problem-discovery.md`).

### Write stories and criteria that can be tested

The INVEST heuristic asks whether a story is independent, negotiable, valuable, estimable, small and testable. Acceptance criteria can use Given, When, Then form to describe observable behaviour: the starting state, the action and the expected result. Acceptance criteria belong to one change. A definition of done is a shared standard for every change, such as review, tests and documentation. Do not mix the two.

### Make quality attributes measurable

State quality requirements with a scenario, a measure and a condition: for example, a hypothetical "95 per cent of export requests under 10,000 rows complete within 30 seconds at normal load". The ISO/IEC 25010 quality model gives a vocabulary, including performance efficiency, security, reliability and usability, but the targets are the team's to set and justify. Do not present illustrative numbers as requirements.

### Cover the cases that are usually missing

Specify who may do what to whose data, concurrency and duplicate actions, timeouts, empty and error states, offline behaviour, accessibility, localisation and privacy constraints. Name actor and authorisation per action. These are where defects hide.

### Trace and control change

Link each requirement to the problem it serves and to the tests that verify it. When requirements change, record the change, the reason and who agreed, and review criteria that are affected. This prevents the specification drifting from what ships.

## Frameworks and models

- **User stories and INVEST (Bill Wake).** Supports checking stories are small and testable. Practitioner heuristic. Failure case: using the story template without observable acceptance.
- **Given, When, Then (BDD, Dan North).** Supports describing behaviour in examples that can become tests. Assumes the team agrees on the domain language. Failure case: scripts that describe UI clicks rather than behaviour.
- **Definition of done (Scrum Guide).** A shared quality bar for increments. Applies to Scrum teams but the idea transfers. Failure case: a definition so loose that done means merged.
- **ISO/IEC 25010 quality model.** A catalogue of quality characteristics for specifying and evaluating software. The standard is paywalled; cite the catalogue entry and verify wording before quoting. Failure case: adding every attribute without prioritising.

## Questions to ask

Purpose and scope:
- What alternative would satisfy the user need, and why is this one chosen?
- What is explicitly out of scope, and who agreed?
- Why is each requirement necessary, and what problem does it trace to?

Behaviour and quality:
- How will acceptance be measured, and by whom?
- What happens on interruption, timeout or retry?
- Which quality attribute is critical for this change, and what is its measurable target?
- Who may do what to whose data?

Completion and change:
- How would QA prove completion without asking the author?
- What remains to be done after the code merges, such as monitoring or documentation?
- Which change needs stakeholder sign-off, and how is it recorded?

## Checklist

Clarity:
- [ ] State the user outcome and separate it from constraints (evidence: PRD sections kept distinct).
- [ ] Give measurable latency and security criteria (evidence: criteria with numbers, conditions and test method).
- [ ] Publish non-goals and assumptions (evidence: scope section reviewed by design and engineering).

Coverage:
- [ ] Include timeout, empty and recovery scenarios (evidence: scenario list in the spec).
- [ ] Specify actor and authorisation per action (evidence: role by action table).
- [ ] Record accessibility, reliability and privacy constraints (evidence: constraint list linked to owners).

Traceability and change:
- [ ] Link acceptance criteria to test evidence (evidence: test IDs beside each criterion).
- [ ] Trace requirements to the problem and outcome (evidence: link to discovery evidence).
- [ ] Agree a shared definition of done and release gate (evidence: team working agreement).
- [ ] Version decisions and review changed criteria (evidence: change log with approvals).

## Common pitfalls and anti-patterns

- **Solution masquerade** — Requirements prescribe the interface prematurely. Correct by stating the outcome and constraints and leaving options to design.
- **Vague adjective** — Words such as fast or secure cannot be tested. Correct by giving a measure, condition and method.
- **Happy-path only** — Failure cases are missing. Correct by listing timeouts, empty states and recovery.
- **Unbounded scope** — There is no exclusion list. Correct by publishing non-goals.
- **Role blindness** — Permissions are unspecified. Correct by writing actor and authorisation per action.
- **Hidden NFR** — Quality is added late. Correct by recording quality constraints up front.
- **Untestable story** — There is no observable result. Correct by writing acceptance criteria in observable terms.
- **Orphan requirement** — It has no link to a need. Correct by tracing to the problem and outcome.
- **Definition mismatch** — Teams disagree on what done means. Correct by agreeing a definition of done.
- **Change drift** — The spec diverges from delivery. Correct by versioning changes and reviewing criteria.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace adds buyer refunds. **Observed problem.** Support handles partial refunds and duplicate requests manually, with inconsistent results. **Assumptions.** Refund rules differ by order state; payment provider calls can time out; sellers must be told.

**Application.** The team specifies the workflow: eligibility, partial refund amounts, handling of a duplicate request, seller notification and an audit record. Criteria use Given, When, Then. For example: Given an order already refunded in full, When a buyer submits another refund request, Then the system rejects it and shows the existing refund status. Another covers retry after a provider timeout without paying twice.

**Decision and trade-off.** Before: a requirement that said "add a refund button". After: a specification of states and outcomes, leaving layout to design. The rejected alternative is the button-only requirement. The trade-off is more upfront specification effort.

**Verification.** Map each criterion to an automated test and a manual check, track duplicate refund incidents as a guardrail, and review the audit record in a sample of cases.

## Worked example: Internal tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal tool lets staff export reports. **Observed problem.** Exports contain data some roles should not see, and large exports freeze the screen. **Assumptions.** Roles are defined centrally; exports above a size limit can run in the background; retention rules apply.

**Application.** The team specifies authorised and denied behaviour for each role before design, size limits, retention of generated files, accessible progress indication and cancellation. A quality scenario states a hypothetical target for completion time under normal load.

**Decision and trade-off.** Before: allow any export to any signed-in user. After: role-based exports with limits. The rejected alternative is unrestricted export with after-the-fact auditing. The trade-off is reduced flexibility for some users.

**Verification.** Test denied cases for each role, check retention deletion on a schedule, and confirm progress and cancellation work with a keyboard and screen reader. Treat any permitted access beyond the specification as a release blocker.

## Signals you're doing it right

- A PRD or specification exists with non-goals, role by action rules and measurable quality criteria, reviewed by product, design, engineering and QA.
- The team can answer "What remains after code merges?" and "Which change needs stakeholder sign-off?" with a named owner and record.
- A reviewer can show where an **Orphan requirement** would be caught through the trace to a problem and outcome.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/04-interaction-and-information-architecture.md`):** translate outcomes into interaction states and recovery flows without prescribing the design prematurely. Tension to record: specificity against design freedom.
- **Tech (`../tech/06-testing-and-quality.md`):** map each acceptance criterion and quality attribute to tests and release evidence.
- **Tech (`../tech/01-architecture-and-system-design.md`):** flag quality attributes that drive architecture early.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P13 — Bill Wake, INVEST in Good Stories](https://xp123.com/articles/invest-in-good-stories-and-smart-tasks/)
- [P14 — Dan North, Introducing BDD](https://dannorth.net/introducing-bdd/)
- [P15 — Schwaber and Sutherland, Scrum Guide (2020)](https://scrumguides.org/scrum-guide.html)
- [T1 — ISO/IEC 25010:2023, product quality model (catalogue)](https://www.iso.org/standard/78176.html)
