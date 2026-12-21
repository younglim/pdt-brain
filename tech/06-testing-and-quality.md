---
council: tech
domain: testing-and-quality
title: "Testing and quality"
summary: "Design a risk-based test portfolio that balances fast feedback, integration confidence, accessibility and security regressions; use meaningful evidence rather than coverage targets alone."
keywords: ["test pyramid", "testing trophy", "unit", "integration", "contract", "E2E", "property-based", "regression", "coverage", "flaky test", "test data", "quality gate"]
use_when: ["Design test strategy", "review CI failures", "test accessibility regression", "improve coverage quality"]
related: ["../product/04-requirements-and-specs.md", "../design/03-accessibility-wcag.md", "./02-security.md", "./07-delivery-and-devops.md", "../design/08-usability-testing-and-validation.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Testing and quality

> **Summary:** Testing and quality designs a risk-based set of tests that balances fast feedback, confidence at integration points, accessibility and security regressions. The main decision it supports is which checks run at which layer and which failures block a release, using evidence of confidence rather than a coverage number alone.

## Why this matters

Testing and quality decides what the team knows before users find out. Tests are only worth their cost if they catch the failures that matter and run fast enough to be used. A suite that is slow, flaky or blind to integration errors gives false confidence.

Two patterns recur. **E2E everything** puts most checks into slow end-to-end tests, so feedback takes hours and failures are hard to diagnose. **Mock illusion** replaces collaborators with mocks that drift from reality, so every test passes while the real integration breaks. Affected groups include developers who wait on or ignore the suite, users who meet escaped defects and on-call staff.

In the marketplace order flow example below, price rules, payment contracts and duplicate events each need a different kind of test. In the public service form example, automated checks will not find keyboard and screen reader problems. Choosing the right layer costs planning. Debugging escaped defects costs far more.

## Core principles

### Choose test types by risk

The test pyramid suggests many fast unit tests, fewer integration tests and few end-to-end tests. The testing trophy emphasises integration tests and static analysis. Both are heuristics; neither prescribes a fixed ratio. Map each risk to the cheapest layer that can detect it: unit tests for logic, integration tests for persistence and boundaries, contract tests for service interfaces, end-to-end tests for a few critical journeys, and property-based tests for invariants over many inputs.

### Test boundaries and failure, not only the happy path

Include invalid input, timeouts, permission denial, duplicate events and concurrency. Assert observable behaviour and public contracts rather than implementation details, so refactoring does not break tests unnecessarily. Add security negative tests such as unauthorised access attempts (see `./02-security.md`).

### Use deterministic data and manage flakiness

Use synthetic or approved minimised test data and avoid copying production data. Make tests deterministic by controlling time, randomness and external services. Treat a flaky test as a defect: quarantine it with an owner and a repair deadline, and do not simply rerun until it passes.

### Separate coverage from confidence

Coverage shows which lines ran, not whether assertions would catch a fault. Map critical invariants to specific assertions and review them. Mutation testing and defect history can show whether tests detect real faults, but use them cautiously because they are costly and need interpretation.

### Combine automation with human checks

Automated accessibility checks find only some issues. Keep manual keyboard and assistive technology checks and usability validation alongside automated regression (see `../design/03-accessibility-wcag.md` and `../design/08-usability-testing-and-validation.md`).

### Make gates explicit

Define which tests block a merge or release, who may waive a failure and how that waiver is recorded.

## Frameworks and models

- **Test pyramid (Mike Cohn).** A heuristic for distributing tests by speed and scope. Failure case: treating the shape as a quota.
- **Testing trophy (Kent C. Dodds).** A practitioner heuristic favouring integration tests. Failure case: copying the shape without considering the system's risks.
- **Contract testing (Pact community).** Supports verifying service interfaces between consumers and providers. Assumes teams maintain the contracts. Failure case: contracts that nobody verifies.
- **Property-based testing (QuickCheck, Claessen and Hughes).** Generates many inputs to check invariants. Failure case: weak properties that always hold.
- **Risk-based testing (ISTQB).** Directs effort by likelihood and impact of failure.

## Questions to ask

Risk and layer:
- Which failure genuinely needs the full stack to detect?
- What behaviour is mocked away, and could the real thing differ?
- Which edge cases are costly if they escape?
- What public behaviour changed in this release?

Test quality:
- Can this test pass even when the result is wrong?
- What makes this test nondeterministic?
- Why is real data needed, and can synthetic data do the job?

Process and human checks:
- Which repeatable checks should be automated, and which are not yet stable enough?
- Which user task still needs human validation?
- Who can waive a failure, and on what grounds?

## Checklist

Strategy:
- [ ] Map each risk to the cheapest effective layer (evidence: risk-to-test map).
- [ ] Add contract or integration tests at service and data boundaries (evidence: tests running in the pipeline).
- [ ] Review assertions against critical invariants (evidence: review notes or mutation sample).

Reliability of tests:
- [ ] Quarantine flaky tests with an owner and a repair deadline (evidence: quarantine list with dates).
- [ ] Use synthetic or approved, minimised data (evidence: data policy and test data generator).
- [ ] Assert observable contracts, not internals (evidence: code review of test style).

Coverage of failure and people:
- [ ] Include invalid input, timeouts and permission cases (evidence: negative test list).
- [ ] Automate stable high-risk regressions (evidence: regression suite linked to past defects).
- [ ] Combine automated and manual assistive technology checks (evidence: manual test log alongside tool results).
- [ ] Define blocking tests and the exception approval process (evidence: documented gate policy).

## Common pitfalls and anti-patterns

- **E2E everything** — Feedback is slow and fragile. Correct by mapping risks to cheaper layers.
- **Mock illusion** — Tests miss real integration errors. Correct by adding contract and integration tests.
- **Coverage vanity** — Executed lines lack assertions. Correct by reviewing assertions against invariants.
- **Flake rerun** — Intermittent defects are hidden. Correct by quarantining with an owner and deadline.
- **Production data copy** — Sensitive data enters test environments. Correct by using synthetic or minimised data.
- **Happy-path only** — Boundary and failure states are omitted. Correct by including invalid input, timeouts and permissions.
- **Implementation coupling** — A refactor breaks tests despite the same behaviour. Correct by asserting observable contracts.
- **Manual-only regression** — Repeated checks are missed. Correct by automating stable high-risk regressions.
- **Automation-only accessibility** — Tools miss real interaction. Correct by adding manual assistive technology checks.
- **No quality gate** — Failed tests are ignored. Correct by defining blocking tests and approval for exceptions.

## Worked example: Marketplace order flow

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace order flow calculates prices, takes payment and supports refunds. **Observed problem.** The team has many end-to-end tests that take an hour and still miss rounding errors and duplicate payment events. **Assumptions.** Price rules are pure logic; the payment provider has a documented interface; events can be delivered twice.

**Application.** The team covers price rules with unit tests, adds property-based tests that totals equal the sum of line items after rounding, adds consumer contract tests for the payment interface, keeps a few end-to-end journeys for purchase and refund, and adds fault tests for duplicate events.

**Decision and trade-off.** Before: add more end-to-end tests for each bug. After: move logic checks down a layer and keep a small end-to-end set. The rejected alternative is more end-to-end tests. The trade-off is upfront work to restructure tests and maintain contracts.

**Verification.** Compare pipeline time and escaped defects before and after, check that a seeded duplicate-event fault is caught, and track the contract verification status. Any seeded fault that passes the suite is a gap to close.

## Worked example: Public service form

All details are synthetic and illustrative, not observed data.

**Context.** A public service has a multi-step form with save and resume. **Observed problem.** Automated accessibility scans pass but users report keyboard and screen reader problems. **Assumptions.** Synthetic personal data only; sessions are permission-scoped.

**Application.** The team writes unit tests for validation, integration tests for persistence, end-to-end tests for save and resume and permission checks, and adds manual keyboard and assistive technology tests on each release for the critical path. Test data is synthetic.

**Decision and trade-off.** Before: rely on the accessibility scanner. After: keep the scanner for fast regression and add scheduled manual checks. The rejected alternative is scanner-only. The trade-off is manual effort each release.

**Verification.** Track escaped accessibility defects, confirm the manual test log is completed for each release, and check that a user cannot resume another person's saved form. A permission test failure blocks release.

## Signals you're doing it right

- A risk-to-test map, a quarantine list with owners and a documented gate policy exist and are reviewed by engineering and QA.
- The team can answer "Which user task requires human validation?" and "Who can waive a failure and why?" with records.
- A reviewer can show where **Manual-only regression** would be caught, for example by the regression suite linked to past defects.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`):** map critical acceptance criteria to test evidence and exception approval.
- **Design (`../design/03-accessibility-wcag.md`, `../design/08-usability-testing-and-validation.md`):** include manual accessibility and usability findings alongside automated regression. Tension to record: speed of automation against depth of human judgement.
- **Tech (`./07-delivery-and-devops.md`):** the delivery pipeline runs and enforces the gates.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T24 — Mike Cohn, Test Pyramid (originator)](https://www.mountaingoatsoftware.com/blog/the-forgotten-layer-of-the-test-automation-pyramid)
- [T25 — Kent C. Dodds, Write tests. Not too many. Mostly integration (testing trophy)](https://kentcdodds.com/blog/write-tests)
- [T26 — Pact contract testing documentation](https://docs.pact.io/)
- [T27 — Claessen and Hughes, QuickCheck (2000)](https://doi.org/10.1145/351240.351266)
- [D9 — W3C WCAG 2.2, normative Recommendation](https://www.w3.org/TR/WCAG22/)
