---
council: tech
domain: cost-and-finops
title: "Cost and FinOps"
summary: "Make infrastructure and AI spending attributable, bounded and aligned with user outcomes; compare marginal and total cost under realistic demand and quality constraints."
keywords: ["FinOps", "unit cost", "cost allocation", "budget", "forecast", "quota", "capacity", "token cost", "egress", "TCO", "showback", "anomaly"]
use_when: ["Estimate AI operating cost", "optimise cloud spend", "set usage limits", "compare build and buy cost"]
related: ["../product/09-pricing-monetisation-and-growth.md", "./04-ai-and-llm-engineering.md", "./05-reliability-and-performance.md", "./01-architecture-and-system-design.md", "../design/02-inclusive-design.md", "../design/04-interaction-and-information-architecture.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Cost and FinOps

> **Summary:** Cost and FinOps makes infrastructure and AI spending attributable to owners and to user outcomes, keeps it within enforced limits, and compares options on marginal and total cost under realistic demand. The main decision it supports is where to spend, cap or cut without harming the quality and inclusion that users depend on.

## Why this matters

Cost and FinOps decides whether a product can afford to serve its users. Cloud and model usage scale with demand, and a small number of heavy users or a retry loop can turn a modest forecast into a surprise bill. Cost is also a design input: architecture and model choices fix much of it early.

Two patterns recur. **Average-only costing** divides total spend by users, so the heavy users who dominate marginal cost are invisible. **Budget without enforcement** records a budget but has no quota, alert or owner, so a surge exceeds the plan before anyone acts. Affected groups include the finance and engineering teams who absorb overruns, users who face sudden limits and the organisation when unit economics fail (see `../product/09-pricing-monetisation-and-growth.md`).

In the AI summariser example below, retries and fallbacks raise the real cost per summary above the headline price per token. In the B2B dashboard example, one tenant's heavy reports may drive most of the compute. Measuring this early costs instrumentation. Discovering it on an invoice costs more.

## Core principles

### Measure unit cost per successful outcome

Define cost per successful task, not only per request, and track the median and a high percentile such as p95, because heavy usage drives spend. Include every component: model tokens, compute, storage, data transfer and egress, retries, fallbacks, support and migration effort. Hypothetical calculation: if an average summary uses 4,000 input tokens and 500 output tokens at stated prices, but 20 per cent of requests retry once, the real cost per success is the base cost times 1.2 plus any fallback costs. State prices and assumptions, because they change.

### Attribute and allocate spend

Tag resources and allocate cost to teams, products or tenants, and reconcile shared costs with a stated method. Without ownership, nobody acts on overspend. Showback, which reports cost to teams without charging them, is a common first step. The FinOps Framework describes practices for informing, optimising and operating cloud spend, and is complementary to engineering unit economics.

### Compare total cost, not sticker price

Total cost of ownership includes integration, operations, support, migration and the cost of leaving. A cheaper model or service that increases retries, errors or manual review may cost more per quality-passing outcome. Compare options on cost per outcome that passes the quality bar, using evaluation (see `./04-ai-and-llm-engineering.md`).

### Bound spend and respond to anomalies

Set quotas, budgets and alerts with named owners, and use hard limits where feasible. Plan scenarios and ranges, for example what happens if demand triples, instead of a single forecast. Define a runbook for a spend incident: who is alerted, what can be paused safely and who decides.

### Protect quality and inclusion

Pair every cost target with reliability and quality guardrails, so cost cuts do not harm users (see `./05-reliability-and-performance.md`). Usage caps and degraded modes can disadvantage people with older devices or poor connectivity, so check their effect on inclusion (see `../design/02-inclusive-design.md`).

## Frameworks and models

- **FinOps Framework (FinOps Foundation).** Practices and roles for managing cloud spend. Inspect which capabilities are actually in use. Failure case: a FinOps role with no authority to act.
- **Unit economics and allocation (FinOps Foundation).** Linking cost to business units of value. Failure case: choosing a unit that hides heavy use.
- **Total cost of ownership.** An established accounting and engineering concept. Failure case: omitting migration and operating effort.
- **Architectural cost trade-off analysis.** Comparing designs on cost together with quality attributes. Failure case: optimising a cost number while the quality target quietly slips.

## Questions to ask

Drivers and attribution:
- Which cohort, tenant or feature drives most of the spend?
- Who owns each cost centre, and do they see their own numbers?
- What hidden cost matters, such as retries, egress, storage growth or support?
- Where does data travel, and what does the transfer cost?

Choices and trade-offs:
- Does the cheaper option complete the task to the same quality?
- Which degradation is unacceptable to users, and for which groups?
- What can be stopped or paused safely if costs spike?

Control and resilience:
- What caps runaway usage, and is it enforced or only reported?
- What happens to cost and quality if demand triples?
- Who acts on abnormal spend, and how fast?

## Checklist

Measurement:
- [ ] Measure p50 and p95 cost per successful task (evidence: cost dashboard with percentiles and method).
- [ ] Tag resources and reconcile shared allocation (evidence: allocation report with unallocated share stated).
- [ ] Calculate total cost of ownership including support and migration (evidence: TCO note with assumptions).
- [ ] Compare cost per quality-passing outcome for alternatives (evidence: evaluation results beside cost).

Control:
- [ ] Configure quotas, alerts and hard limits where feasible (evidence: quota configuration and alert rules).
- [ ] Define a spend incident runbook and escalation (evidence: runbook with named owners).
- [ ] Review utilisation and rightsize safely (evidence: utilisation review and change record).

Planning and guardrails:
- [ ] Model data transfer and storage lifecycle costs (evidence: transfer and retention estimates).
- [ ] Use scenario ranges and sensitivity analysis (evidence: forecast with low, expected and high cases).
- [ ] Pair each cost target with a quality or reliability guardrail (evidence: guardrail metrics beside the cost target).

## Common pitfalls and anti-patterns

- **Average-only costing** — Heavy users dominate marginal cost. Correct by measuring p95 cost per successful task.
- **Budget without enforcement** — Surges exceed the plan. Correct by quotas, alerts and hard limits where feasible.
- **Sticker-price comparison** — Integration and operations are omitted. Correct by calculating total cost of ownership.
- **Cheap model illusion** — Lower price increases retries and errors. Correct by comparing cost per quality-passing outcome.
- **Unallocated spend** — Ownership is unclear. Correct by tagging and reconciling shared allocation.
- **Idle capacity** — Resources persist unused. Correct by reviewing utilisation and rightsizing.
- **Egress surprise** — Data movement costs are ignored. Correct by modelling transfer and storage lifecycle.
- **Optimise at expense of SLO** — A cost cut harms users. Correct by pairing targets with guardrails.
- **Forecast certainty** — A demand estimate is treated as fixed. Correct by using scenario ranges.
- **No anomaly response** — An alert lacks an owner. Correct by a spend incident runbook.

## Worked example: AI summariser

All figures below are synthetic and illustrative, not observed data. Prices change; use current figures.

**Context.** A support tool summarises ticket threads with a language model. **Observed problem.** The monthly bill is above forecast, and some tickets with very long threads cost far more than average. **Assumptions.** Failed or malformed outputs are retried; a fallback model is used on timeouts; a smaller model may be good enough for short threads.

**Application.** The team measures tokens per successful summary, including retries and fallbacks, reports the median and p95, caps context length and concurrency and compares a smaller model on a quality evaluation before switching any traffic.

**Decision and trade-off.** Before: send full threads to the largest model. After: truncate or pre-summarise very long threads, route short threads to a smaller model if it passes the quality bar and cap concurrency. The rejected alternative is switching everything to the cheapest model without evaluation. The trade-off is routing complexity and some added latency for long threads.

**Verification.** Compare cost per quality-passing summary and the share of summaries that pass an evaluation set, before and after, with a guardrail that omission and invented-fact rates do not worsen. A quality regression beyond the agreed threshold stops the change. See `./04-ai-and-llm-engineering.md` for evaluation design.

## Worked example: B2B dashboard

All figures below are synthetic and illustrative, not observed data.

**Context.** A multi-tenant dashboard runs on shared compute and storage. **Observed problem.** Costs grow faster than customer numbers, and finance cannot say which customers are profitable. **Assumptions.** Workloads can be tagged by tenant; caching can cut load but adds staleness; a few tenants run heavy reports.

**Application.** The team attributes compute and storage by tenant and workload, compares caching and query optimisation against freshness and isolation needs, and forecasts high-load scenarios with ranges.

**Decision and trade-off.** Before: report total infrastructure cost divided by customers. After: report cost to serve by tenant and workload, and add a usage tier for the heaviest reports. The rejected alternative is raising all prices uniformly. The trade-off is added billing complexity and a need to explain the tier.

**Verification.** Check that the share of unallocated cost falls below an agreed level, compare p95 page latency before and after caching, and confirm no tenant can read another tenant's cached data. A cross-tenant cache hit blocks release; latency regression beyond the SLO reverses the change.

## Signals you're doing it right

- A cost per successful task dashboard, a tagging and allocation report, quota and alert settings and a spend runbook exist and are reviewed by engineering and finance.
- The team can answer "What if demand triples?" and "Who acts on abnormal spend?" with scenario ranges and named owners.
- A reviewer can show where **Optimise at expense of SLO** would be caught, for example in guardrail metrics beside each cost target.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/09-pricing-monetisation-and-growth.md`):** negotiate unit cost, affordability and the funding or price model. Tension to record: price competitiveness against cost to serve.
- **Design (`../design/02-inclusive-design.md`, `../design/04-interaction-and-information-architecture.md`):** validate the performance and inclusion effects of cost reductions and usage quotas.
- **Tech (`./04-ai-and-llm-engineering.md`, `./05-reliability-and-performance.md`):** model quality and reliability targets constrain cost choices.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T44 — FinOps Foundation Framework](https://www.finops.org/framework/)
- [T2 — Google SRE books, including original book, workbook and 2026 second edition](https://sre.google/books/)
