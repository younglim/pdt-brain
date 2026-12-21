---
council: tech
domain: reliability-and-performance
title: "Reliability and performance"
summary: "Define acceptable user-facing reliability and performance, design bounded failure handling and observability, and use operational evidence to allocate reliability work."
keywords: ["SLI", "SLO", "error budget", "latency", "availability", "back-pressure", "timeout", "retry", "circuit breaker", "observability", "incident", "performance budget"]
use_when: ["Investigate slow service", "define reliability targets", "design resilient dependency calls", "review operational readiness"]
related: ["./01-architecture-and-system-design.md", "./07-delivery-and-devops.md", "../product/05-metrics-and-experimentation.md", "../design/04-interaction-and-information-architecture.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Reliability and performance

> **Summary:** Reliability and performance define how well a system must work from the user's point of view, design bounded failure handling, and use operational evidence to decide where reliability work goes. The main decision it supports is what level of reliability is worth its cost, and what the system does when it cannot meet it.

## Why this matters

Reliability and performance decide whether users can complete tasks when conditions are imperfect. Every dependency can be slow or fail, and unbounded retries, queues and timeouts turn a small fault into an outage. Targets set from the user's perspective let a team trade reliability against feature work explicitly.

Two patterns recur. **Average latency** reports a mean that hides slow tail requests, so a minority of users suffer while the dashboard looks healthy. **SLO by infrastructure** measures server health instead of whether users can complete a task, so healthy servers mask a broken journey. Affected groups include users in the slow tail, on-call engineers and product teams who cannot judge whether to invest.

In the B2B dashboard example below, one slow report query can degrade the page for a whole tenant. In the marketplace payments example, naive retries can double-charge or overload a recovering provider. Defining targets and failure behaviour up front costs design time. Learning during an outage costs trust and revenue.

## Core principles

### Define reliability from the user's view

A service level indicator (SLI) is a measure of good events divided by valid events, such as the proportion of checkout requests that succeed within 2 seconds. A service level objective (SLO) sets a target for the SLI over a window, such as a hypothetical 99.5 per cent over 28 days. The error budget is the allowed shortfall; here, 0.5 per cent of valid events. Agree a policy for when the budget is exhausted, for example slowing releases to prioritise reliability work. Use percentiles such as p50, p95 and p99, segmented by user group, rather than averages. For front-end performance, user-centred measures such as Core Web Vitals can set a performance budget.

### Bound every failure response

Set deadlines and propagate them with cancellation so abandoned requests stop work downstream. Retry only idempotent operations, with a retry budget, exponential backoff and jitter, and stop after a limit. Use circuit breakers to stop calling a failing dependency, bounded queues with back-pressure and load shedding so overload degrades gracefully, and resource limits. Design a useful degraded mode, such as a pending state, rather than a blank error (see `../design/04-interaction-and-information-architecture.md`).

### Measure with the golden signals

Latency, traffic, errors and saturation give a compact view of service health. Alert on symptoms that need human action and affect users, not on every metric, to avoid alert fatigue. Detailed incident workflow is covered in `./14-observability-and-incident-management.md`.

### Test with realistic load and failure

Model the actual workload: concurrency, payload sizes and data distribution. Little's law, L = λW (the average number in a system equals arrival rate times average time in it), gives a quick check on capacity assumptions when the system is stable. Run controlled failure exercises and restore tests, because an untested recovery plan is a hypothesis. Make caches safe: define keys, time to live and invalidation, and never serve one user's data to another.

## Frameworks and models

- **SLI, SLO, error budget and golden signals (Google SRE).** Supports setting and managing reliability targets. Inspect SLI definitions and the budget policy. Failure case: an SLO nobody acts on.
- **Little's law (John Little).** Relates concurrency, arrival rate and time in system. Assumes a stable system with long-run averages. Failure case: applying it during overload.
- **Resilience patterns.** Established distributed systems practices such as timeouts, retries, circuit breakers and bulkheads. Failure case: retries stacked at several layers.
- **Core Web Vitals (Google).** Field metrics for loading, interactivity and visual stability. Thresholds change, so check the current definitions.

## Questions to ask

User impact:
- Which users experience the worst delays, and in what conditions?
- What counts as a successful user action for this journey?
- How long does recovery really take, as shown by an exercise rather than a plan?

Failure behaviour:
- When must we stop retrying, and who bears the cost of one more attempt?
- What happens under overload, and what is shed first?
- Can abandoned requests keep consuming resources downstream?
- What data must never be shared through a cache?

Evidence and operations:
- What action should each alert trigger, and who takes it?
- Does our load test match the real workload and data?
- When does release pace slow down, and who decides?

## Checklist

Targets and measurement:
- [ ] Define a user-centred success SLI (evidence: SLI definition with good and valid events).
- [ ] Track percentile and segmented latency (evidence: dashboard with p95 and p99 by segment).
- [ ] Agree a policy for error budget exhaustion (evidence: written policy approved by product and engineering).

Failure handling:
- [ ] Set retry budgets, jitter and deadlines (evidence: client configuration and tests).
- [ ] Propagate deadlines and cancellation (evidence: tracing showing cancelled downstream work).
- [ ] Set bounded queues and a load shedding policy (evidence: queue limit configuration and overload test).
- [ ] Define cache key, TTL and invalidation (evidence: cache design review including tenant scoping).

Assurance:
- [ ] Alert on actionable user-impact signals (evidence: alert list with owners and runbooks).
- [ ] Test representative concurrency and payloads (evidence: load test report with workload model).
- [ ] Run controlled failure and restore exercises (evidence: exercise report with recovery time).

## Common pitfalls and anti-patterns

- **Average latency** — Tail failures are hidden. Correct by tracking percentiles by segment.
- **SLO by infrastructure** — Healthy servers mask a broken task. Correct by defining the SLI on user success.
- **Infinite retries** — Overload is amplified. Correct by retry budgets, backoff and limits.
- **No back-pressure** — Queues grow until outage. Correct by bounded queues and load shedding.
- **Timeout mismatch** — Downstream work outlives the request. Correct by propagating deadlines and cancellation.
- **Cache unsafe** — Stale or cross-user data is served. Correct by defining keys, TTL and invalidation.
- **Alert flood** — Noise hides urgent failures. Correct by alerting on actionable user-impact signals.
- **No load model** — The benchmark is unrealistic. Correct by testing representative workloads.
- **Error budget ignored** — Reliability work is never prioritised. Correct by agreeing a budget policy.
- **Recovery untested** — The restore plan fails in an outage. Correct by running controlled exercises.

## Worked example: B2B dashboard

All figures below are synthetic and illustrative, not observed data.

**Context.** A multi-tenant dashboard loads reports from a shared database. **Observed problem.** Some customers report slow pages, while the average response time looks fine. **Assumptions.** A few large tenants run heavy queries; the report data can be a few minutes old; caches must be tenant-scoped.

**Application.** The team measures p95 time to interactive and query latency by tenant size, finds that slow report queries dominate the tail, isolates them to a separate pool, and caches results with a tenant-scoped key. It compares the load reduction with the staleness trade-off.

**Decision and trade-off.** Before: tune the average. After: set a p95 target for the report view and add the isolated pool and cache. The rejected alternative is scaling the whole database, which treats the symptom at higher cost. The trade-off is data that may be a few minutes stale.

**Verification.** Replay a representative workload in a load test, check p95 against a hypothetical 3-second target and test that no tenant ever receives another's cached data. A cross-tenant cache hit is a release blocker.

## Worked example: Marketplace payments

All figures below are synthetic and illustrative, not observed data.

**Context.** A marketplace calls a payment provider during checkout. **Observed problem.** During provider slowness, retries pile up and some customers are charged twice. **Assumptions.** The provider supports idempotency keys; a pending order state is acceptable for a short time.

**Application.** The team uses bounded retries with idempotency keys, queue pressure limits and a graceful pending state that tells the customer the payment is being confirmed. It tests a provider outage and recovery with synthetic traffic.

**Decision and trade-off.** Before: retry until success. After: a few retries with backoff, then a pending state and asynchronous confirmation. The rejected alternative is unlimited retry. The trade-off is added states to design and reconcile.

**Verification.** In an outage exercise, confirm no duplicate charges, queue depth stays within limits and customers see the pending state. Track duplicate charge incidents as a guardrail.

## Signals you're doing it right

- SLI definitions, a dashboard with percentiles by segment and an error budget policy exist and are reviewed by engineering and product.
- The team can answer "When does release slow down?" and "How long does recovery really take?" with exercise evidence.
- A reviewer can show where **No load model** would be caught, for example in a documented workload model.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/05-metrics-and-experimentation.md`):** negotiate SLO and performance budgets against outcomes and investment. Tension to record: feature delivery against reliability work.
- **Design (`../design/04-interaction-and-information-architecture.md`):** define graceful degradation, loading, stale state and recovery experience.
- **Tech (`./01-architecture-and-system-design.md`):** failure domains and boundaries shape reliability options.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T2 — Google SRE books, including original book, workbook and 2026 second edition](https://sre.google/books/)
- [T21 — OpenTelemetry specification and documentation](https://opentelemetry.io/docs/)
- [T22 — Google, Web Vitals](https://web.dev/articles/vitals)
- [T23 — John Little, A Proof for the Queuing Formula L = lambda W](https://doi.org/10.1287/opre.9.3.383)
