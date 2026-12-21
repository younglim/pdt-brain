---
council: tech
domain: tech-pitfalls
title: "Technical pitfalls"
summary: "Build a searchable diagnostic catalogue of subtle failure modes, with reproducible symptoms, safe mitigation and links to owners rather than duplicating full engineering chapters."
keywords: ["race condition", "TOCTOU", "ReDoS", "hidden state", "timezone", "Unicode", "floating point", "idempotency", "concurrency", "exception", "distributed monolith", "anti-pattern"]
use_when: ["Review edge cases", "diagnose intermittent bug", "review concurrency", "identify subtle engineering risk"]
related: ["./01-architecture-and-system-design.md", "./02-security.md", "./05-reliability-and-performance.md", "./06-testing-and-quality.md", "./09-code-quality-and-maintainability.md", "../product/04-requirements-and-specs.md", "../design/05-content-and-ux-writing.md", "../design/10-localisation-and-global-experience.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Technical pitfalls

> **Summary:** Technical pitfalls is a diagnostic catalogue of subtle engineering failure modes. For each it gives the symptom, the invariant that is being broken, a safe mitigation and the test that guards it, and it points to the file that owns the full treatment. The main decision it supports is which edge cases a design or review must explicitly rule out.

## Why this matters

Technical pitfalls collects failures that pass casual testing and appear under load, at unusual times or with unusual input. They are costly because they are intermittent, hard to reproduce and often found by users first.

Two examples show the pattern. **TOCTOU** (time of check to time of use) separates a check from the action it protects, so state can change in between and the check no longer holds. **ReDoS** (regular expression denial of service) lets a pathological input make a regular expression consume huge amounts of processing time. Affected groups include users who hit a rare failure, on-call engineers chasing an irreproducible bug and the business when totals or inventory are wrong.

In the marketplace checkout example below, two buyers can race for the last item. In the budgeting app example, day boundaries and rounding silently corrupt reports. Naming these risks in design review costs minutes. Diagnosing them in production costs days. This file describes symptoms and mitigations only; it does not need exploit payloads.

## Core principles

### Group by the kind of failure

Organise pitfalls by concurrency, resource exhaustion, state, time, text, numeric precision and exception handling, and link to the full owner: `./02-security.md` for hostile input, `./05-reliability-and-performance.md` for load and failure handling and `./06-testing-and-quality.md` for tests. For each pitfall, state the symptom, a safe description of how to reproduce it, the invariant that must hold, the mitigation and a regression test.

### Make invariants and atomicity explicit

An invariant is a condition that must always hold, such as "an item is sold at most once". Enforce it where the data lives, for example through a database constraint, a transaction or an atomic reservation, not by a check in application code that another request can overtake. Treat duplicate and out-of-order events as normal in systems with at-least-once delivery, and use idempotency keys with a deduplication window.

### Use the right clock, text model and number type

Wall-clock time can jump, so measure elapsed durations with a monotonic clock and store timestamps with explicit time zones. A user-visible character is not necessarily one code unit; text may need normalisation and grapheme-aware handling, and names vary across languages. Binary floating point, as defined by IEEE 754, cannot represent many decimal fractions exactly, so money should use decimal or integer minor units with an explicit rounding rule stated by the business.

### Bound input and shared state

Limit input size and regular expression execution time. Make state explicit instead of relying on mutable globals, and test concurrent use. Profile a representative workload before optimising, because unmeasured optimisation adds complexity without benefit. Handle exceptions specifically: catch what can be handled, let the rest propagate with useful telemetry.

## Frameworks and models

- **CWE and TOCTOU (MITRE).** A catalogue of weakness types with identifiers for naming and searching. Failure case: citing a CWE number as proof of safety.
- **Concurrency and data consistency (Martin Kleppmann).** Explains isolation levels, ordering and delivery guarantees. Failure case: assuming a database default gives stronger isolation than it does.
- **Unicode standard.** Defines code points, normalisation and text segmentation. Failure case: counting code units as characters.
- **IEEE 754 floating point.** Defines binary floating-point arithmetic. The standard is paywalled; cite the catalogue entry.
- **IANA time zone database.** Records time zone rules and historical changes. Failure case: hard-coding offsets.

## Questions to ask

State and concurrency:
- Can the state we checked change before we act on it?
- What state survives between requests, and who can change it?
- What happens if the same event arrives twice or out of order?
- What requires a coordinated deployment, and what happens if one side lags?

Input and resources:
- Can crafted long input exhaust CPU, memory or connections?
- What bottleneck has actually been measured on a representative workload?
- Which exceptions should propagate rather than be swallowed?

Time, text and numbers:
- What happens across a clock change, a time zone change or a day boundary?
- What counts as a character here, and for which languages?
- Which rounding rule does the business require, and where is it written?

## Checklist

Concurrency and state:
- [ ] Test atomic operations or transaction constraints with competing requests (evidence: concurrency test results).
- [ ] Make state explicit and test concurrent use (evidence: review noting no shared mutable globals, plus tests).
- [ ] Test idempotency and the deduplication window (evidence: duplicate-event test).
- [ ] Check independent deployment and failure isolation (evidence: failure-injection or compatibility test).

Input and failure:
- [ ] Test bounded input size and regular expression execution time (evidence: tests with long inputs and time limits).
- [ ] Profile a representative workload before optimising (evidence: profile or benchmark report).
- [ ] Test specific failure handling and its telemetry (evidence: test showing error classified and logged).

Time, text and numbers:
- [ ] Use monotonic time for durations and explicit zones for dates (evidence: code review and daylight saving test).
- [ ] Test normalisation, graphemes and multilingual names (evidence: test data covering several scripts).
- [ ] Use decimal or minor units and explicit rounding rules (evidence: documented rule with test cases).

## Common pitfalls and anti-patterns

- **TOCTOU** — A check and its use are separated by a race. Correct by enforcing the invariant atomically.
- **ReDoS** — A pathological regular expression consumes CPU. Correct by bounding input and execution time.
- **Hidden state** — Implicit mutable globals break isolation. Correct by making state explicit and testing concurrent use.
- **Premature optimisation** — Complexity is added without a profile. Correct by profiling first.
- **Distributed monolith** — Networked components are tightly coupled. Correct by checking independent deployment and failure isolation.
- **Catch-all exception** — Failure is swallowed or misclassified. Correct by handling specific failures with telemetry.
- **Clock confusion** — Wall-clock time is used for elapsed duration. Correct by using a monotonic clock.
- **Unicode assumption** — Code units are treated as user-visible characters. Correct by testing normalisation and graphemes.
- **Floating money** — Binary floating-point rounding corrupts totals. Correct by using decimal or minor units.
- **Duplicate event** — At-least-once delivery repeats a side effect. Correct by idempotency keys and deduplication.

## Worked example: Marketplace checkout

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace sells items with limited stock. **Observed problem.** Occasionally two buyers pay for the last unit. **Assumptions.** Stock is checked by reading a count, then decremented later; payment confirmations can be delivered more than once; the database supports atomic updates.

**Application.** The team enforces an atomic reservation, so that the stock decrement and the check happen in a single conditional update, and adds a unique idempotency key per order so a repeated payment event does not create a second order. It tests two competing requests and a repeated event, and verifies recovery when a reservation expires.

**Decision and trade-off.** Before: read the count, check it in application code, then write. After: a conditional atomic update with an idempotency key. The rejected alternative is a lock in application memory, which fails across several servers. The trade-off is added database load on hot items and some reserved-but-unpaid stock.

**Verification.** Run a concurrent test that fires many simultaneous purchases of a single unit and confirm exactly one succeeds, replay a payment event and confirm a single order, and monitor oversell incidents as a guardrail. Any oversell in the test blocks release.

## Worked example: Budgeting mobile app

All details are synthetic and illustrative, not observed data.

**Context.** A budgeting app groups spending by day and currency. **Observed problem.** Some daily totals are off by a small amount, and transactions near midnight appear on the wrong day for travelling users. **Assumptions.** Amounts are stored as floating-point numbers; timestamps are stored without a time zone; the app supports several currencies and locales.

**Application.** The team stores amounts as integer minor units with a documented rounding rule, stores timestamps in UTC with the user's time zone for display, and defines day boundaries explicitly. It tests daylight saving changes, negative amounts and locale-specific number formatting.

**Decision and trade-off.** Before: floating-point amounts and local timestamps. After: minor units and explicit zones. The rejected alternative is rounding for display only, which leaves totals inconsistent. The trade-off is a data migration and care at every display and input boundary.

**Verification.** Run tests across daylight saving transitions and for amounts such as 0.10 plus 0.20, compare migrated totals with the old values for a sample of accounts and review differences with the finance owner. Unexplained differences are investigated before release. Figures are illustrative.

## Signals you're doing it right

- Concurrency, idempotency and boundary tests exist for the critical invariants, reviewed by engineering and QA.
- The team can answer "Which rounding rule is required?" and "What if the event arrives twice or out of order?" with documented rules and tests.
- A reviewer can show where a **Unicode assumption** would be caught, for example in tests with several scripts and combined characters.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`):** record edge-case business rules for money, dates and duplicated actions, because engineering cannot guess them.
- **Design (`../design/05-content-and-ux-writing.md`, `../design/10-localisation-and-global-experience.md`):** specify locale-visible formatting and clear recovery from conflicting state. Tension to record: simple presentation against accurate handling of edge cases.
- **Tech (`./02-security.md`, `./05-reliability-and-performance.md`):** hostile input and failure handling are covered by their owners.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T39 — Martin Kleppmann, Designing Data-Intensive Applications (author resource)](https://dataintensive.net/)
- [T40 — MITRE CWE weakness catalogue](https://cwe.mitre.org/)
- [T41 — Unicode Standard and annexes](https://www.unicode.org/standard/standard.html)
- [T42 — IEEE 754-2019 floating-point arithmetic (catalogue)](https://standards.ieee.org/ieee/754/6210/)
- [T43 — IANA Time Zone Database](https://www.iana.org/time-zones)
