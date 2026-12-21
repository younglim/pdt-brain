---
council: product
domain: metrics-and-experimentation
title: "Metrics and experimentation"
summary: "Define outcome measures and reliable experiments with explicit hypotheses, instrumentation quality, statistical uncertainty and user-harm guardrails."
keywords: ["HEART", "AARRR", "experiment", "A/B test", "baseline", "guardrail", "cohort", "randomisation", "power", "confidence interval", "SRM", "telemetry"]
use_when: ["Define success metrics", "design A/B test", "diagnose funnel drop-off", "interpret experiment results"]
related: ["./02-strategy-and-vision.md", "../design/08-usability-testing-and-validation.md", "../tech/03-privacy-and-data.md", "../tech/05-reliability-and-performance.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Metrics and experimentation

> **Summary:** Metrics and experimentation define outcome measures and run reliable tests with explicit hypotheses, sound instrumentation, stated statistical uncertainty and guardrails against user harm. The main decision it supports is whether the evidence is good enough to ship, keep iterating or stop.

## Why this matters

Metrics and experimentation decide what the team believes about the effect of its work. Weak measures lead teams to celebrate activity that does not help users, and flawed experiments produce confident but false conclusions.

Two patterns recur. A **vanity metric** mistakes activity, such as page views, for value. **Peeking** checks significance repeatedly and stops when the result looks good, which inflates false positives. Affected groups include users who receive a change that does not help or that harms them, analysts who are blamed when results do not replicate, and leaders who allocate effort on false evidence.

In the fitness app example below, comparing reminder timings without proper randomisation could confuse novelty with benefit. In the B2B SaaS example, page views say little about whether alerts get resolved. Planning measures and tests up front costs a design review. Unwinding a wrong decision costs a quarter.

## Core principles

### Map goals to signals to metrics

The goals, signals, metrics approach starts with what the team wants, asks what user behaviour would show it, then picks a measurable metric. HEART groups metrics into happiness, engagement, adoption, retention and task success. AARRR (acquisition, activation, retention, referral, revenue) is a funnel lens, useful for finding where users drop off, but it does not by itself say what is valuable. Distinguish outputs, such as features shipped, from outcomes, such as users completing their task.

### Specify the experiment before running it

Write down the hypothesis, the unit of randomisation, the primary metric, the minimum detectable effect (MDE), power, sample size, duration, the stopping rule and the guardrails. Hypothetical calculation: to detect a 2 percentage point change in a 30 per cent weekly completion rate at common power and significance settings, a team would need a sample in the thousands per arm; the exact number depends on assumptions the team must state. Check for sample ratio mismatch (SRM): if observed allocation differs from the planned split beyond chance, the result is unreliable until the cause is found. Control multiple comparisons by designating one primary metric.

### Read results with uncertainty

A confidence interval shows the range of effects consistent with the data and matters more than a bare p-value. Statistical significance is not practical significance: ask whether the interval includes effects that matter. Watch for novelty effects, interference between users, missing data and survivorship. Observational comparisons can suggest hypotheses but do not establish cause.

### Plan for low traffic

When samples are too small for a conventional test, use alternative evidence: phased rollouts, qualitative pilots with observed task success, or sequential designs, and label the evidence as weaker.

### Guard against harm

Define guardrail metrics and stop conditions, such as opt-out rate, error rate or complaints, before launch.

## Frameworks and models

- **HEART and goals, signals, metrics (Rodden, Hutchinson and Fu).** Supports choosing user-centred metrics. Inspect the mapping from each goal to a metric. Failure case: metrics for every category with no decision attached.
- **AARRR (Dave McClure).** A funnel framework useful for locating drop-off. Practitioner convention. Failure case: optimising conversion at one stage while harming later retention.
- **Controlled experiments (Kohavi, Tang and Xu).** Supports trustworthy online experiments, including SRM and guardrails. Assumes enough traffic. Failure case: running tests with no pre-registered primary metric.
- **North Star framework (Amplitude).** Practitioner guidance for one value metric and its inputs; treat as convention, not established evidence.

## Questions to ask

Meaning and validity:
- What user benefit does this metric actually measure?
- When is the decision valid, and what would make the result unreliable?
- Which hypothesis existed before we saw data?
- Who vanished from the denominator, and why?

Design and power:
- Are groups randomised at the right unit and allocated as planned?
- Can this test detect a change that would matter to users?
- Can historical values be compared, given any changes to event definitions?

Interpretation and harm:
- Will the effect persist after the novelty fades?
- What deterioration is unacceptable, and what stops the test?
- What else could explain the result?

## Checklist

Definition:
- [ ] Define the outcome metric and its denominator (evidence: metric definition document).
- [ ] Predefine primary and exploratory metrics (evidence: experiment plan dated before launch).
- [ ] Define inclusion and missing-data handling (evidence: analysis plan).
- [ ] Version and validate event definitions (evidence: tracking plan and validation test).

Design:
- [ ] Estimate the detectable effect and sample needs (evidence: power calculation with assumptions).
- [ ] Predefine a stopping rule or sequential design (evidence: stated rule in the plan).
- [ ] Set duration and inspect time trends (evidence: weekly pattern review).

Integrity and harm:
- [ ] Check expected against observed allocation (evidence: SRM check in the report).
- [ ] Set thresholds for harm and stop conditions (evidence: guardrail list with owners).
- [ ] Label design limitations and confounders (evidence: limitations section in the readout).

## Common pitfalls and anti-patterns

- **Vanity metric** — Activity is mistaken for value. Correct by tying each metric to a user benefit.
- **Peeking** — Repeated significance checks inflate false positives. Correct by predefining a stopping rule or using a sequential design.
- **Sample-ratio mismatch** — An assignment or logging defect biases the result. Correct by checking allocation before reading outcomes.
- **Underpowered test** — A small sample hides meaningful effects. Correct by estimating detectable effect and sample first.
- **Metric fishing** — Many comparisons create spurious winners. Correct by predefining primary and exploratory metrics.
- **Novelty effect** — A short-term reaction is mistaken for durable change. Correct by setting duration and inspecting trends.
- **Survivorship** — Dropouts disappear from the analysis. Correct by defining inclusion and missing-data handling.
- **Instrumentation drift** — Events change meaning over time. Correct by versioning and validating definitions.
- **Guardrail omission** — Benefit masks harm. Correct by setting harm thresholds and stop conditions.
- **Correlation as cause** — An observational association drives a causal claim. Correct by labelling limitations and confounders.

## Worked example: Fitness app

All figures below are synthetic and illustrative, not observed data.

**Context.** A fitness app wants to know whether morning or evening reminders lead to more completed workouts. **Observed problem.** Opens rise after reminders but it is unclear whether workouts do. **Assumptions.** Users can be randomised individually; weekly workout completion is the outcome that reflects value; some users dislike reminders.

**Application.** The team randomises at user level, sets weekly completion as the primary metric, and sets opt-out of reminders and negative feedback as guardrails. It predefines the duration, for example four weeks to look past novelty, and a minimum effect of interest, for example a hypothetical 2 percentage points. It checks allocation for SRM before reading results.

**Decision and trade-off.** Before: pick the timing with the higher open rate. After: decide on weekly completion with guardrails. The rejected alternative is deciding on opens, a vanity metric. The trade-off is a slower decision and more users in the test.

**Verification.** Report the effect with a confidence interval, check the guardrails and review weekly trends for novelty. Ship only if the interval supports the pre-agreed minimum effect and guardrails hold. Any stated outcome here is hypothetical.

## Worked example: B2B SaaS

All figures below are synthetic and illustrative, not observed data.

**Context.** A B2B alerting product wants to show that a redesign helps. **Observed problem.** Page views rose but customers still complain about slow resolution. **Assumptions.** Few accounts exist, so a standard A/B test would lack power; event timestamps may be inconsistent between clients.

**Application.** The team measures time to resolve an alert rather than page views. It validates event timestamps, segments by role, and, because the sample is too small, runs a phased qualitative pilot with observed task success alongside the quantitative data.

**Decision and trade-off.** Before: report page view growth as success. After: report median time to resolve with its range and observed task outcomes. The rejected alternative is a conventional A/B test, which would be underpowered. The trade-off is weaker, more qualified evidence.

**Verification.** Compare pilot accounts with a matched baseline for time to resolve, track a guardrail for reopened alerts and clearly label the limits of the design. Treat results as indicative until more data exists.

## Signals you're doing it right

- Metric definitions, tracking plan and an experiment plan dated before launch exist, reviewed by product, analytics and engineering.
- The team can answer "What deterioration is unacceptable?" and "What else explains the result?" with evidence.
- A reviewer can show where **Instrumentation drift** would be caught, for example through versioned event definitions and validation tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/08-usability-testing-and-validation.md`):** pair behavioural metrics with observed task success and qualitative explanation.
- **Tech (`../tech/03-privacy-and-data.md`):** approve a minimal event schema, legal basis and retention before instrumentation. Tension to record: measurement depth against data minimisation.
- **Tech (`../tech/05-reliability-and-performance.md`):** operational guardrails, such as latency and error rates, belong to reliability.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P8 — Amplitude, North Star Playbook (practitioner guide)](https://amplitude.com/books/north-star)
- [P16 — Rodden, Hutchinson and Fu, HEART, CHI 2010](https://research.google/pubs/measuring-the-user-experience-on-a-large-scale-user-centered-metrics-for-web-applications/)
- [P17 — Kohavi, Tang and Xu, Trustworthy Online Controlled Experiments (authors' resource)](https://experimentguide.com/)
- [P18 — Dave McClure, Startup Metrics for Pirates (AARRR, original talk slides)](https://www.slideshare.net/dmc500hats/startup-metrics-for-pirates-long-version)
