---
council: product
domain: prioritisation
title: "Prioritisation"
summary: "Choose work against an outcome, scarce capacity and uncertainty; make scoring assumptions visible rather than treating arithmetic as an objective ranking."
keywords: ["RICE", "ICE", "Kano", "WSJF", "MoSCoW", "cost of delay", "opportunity cost", "roadmap", "reach", "confidence", "effort", "dependencies"]
use_when: ["Rank competing features", "handle an urgent request", "plan a roadmap", "decide what not to build"]
related: ["./01-problem-discovery.md", "./02-strategy-and-vision.md", "./05-metrics-and-experimentation.md", "../tech/01-architecture-and-system-design.md", "../design/03-accessibility-wcag.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Prioritisation

> **Summary:** Prioritisation chooses which work to do against an outcome, scarce capacity and uncertainty. Scoring models help make assumptions visible, but the arithmetic is not an objective ranking. The main decision this file supports is what to do next, what to defer and what to decline, with the reasons recorded.

## Why this matters

Prioritisation decides what the team gives up. Every item chosen displaces another, so the cost of a choice includes the opportunity cost of what was not done. A clear method makes the trade-offs discussable; an unclear one lets the loudest voice or latest request win.

Two patterns are common. **False precision** presents scores such as 7.3 versus 7.1 as meaningful although the inputs are rough estimates. **Mixed horizons** compare items whose reach is counted over different time windows, so the totals are not comparable. Affected groups include users waiting on neglected work, teams whose items are scored inconsistently and stakeholders who are promised dates that estimates cannot support.

In the developer API example below, comparing SDK examples, webhooks and rate-limit visibility needs consistent units and a view of what depends on what. In the public service example, treating a mandatory accessibility fix as one more scored idea risks harming users and breaching obligations. Making assumptions visible costs an hour. Reversing a wrongly sequenced quarter costs far more.

## Core principles

### Use scores as structured conversation

RICE estimates reach, impact, confidence and effort: score = (reach × impact × confidence) ÷ effort. State units: reach as users per quarter, impact on an agreed scale, confidence as a percentage and effort in person-months. Hypothetical calculation: an item reaching 2,000 users per quarter, impact 1, confidence 80 per cent and effort 2 person-months scores 2,000 × 1 × 0.8 ÷ 2 = 800. Use ranges, not single numbers, and run a sensitivity check: does the ranking survive plausible changes? ICE (impact, confidence, ease) is a lighter heuristic whose scales vary between teams, so do not compare scores across teams.

### Separate constraints from discretionary work

Legal, safety and accessibility obligations and serious user harm are constraints. Schedule them first, then rank discretionary work. Keep an override log recording who overrode a ranking, why and what was displaced.

### Consider expectation and delay

The Kano model classifies features as basic expectations, performance features and delighters, using paired questions to users; categories shift as expectations rise. Cost of delay estimates the value lost per unit of time of waiting. WSJF, as adapted in SAFe, divides relative cost of delay by job size. Sunk cost, money already spent, should not drive future choice. Ask whether the team would start the work today.

### Handle uncertainty openly

MoSCoW (must, should, could, won't) helps negotiate scope within a fixed time. Now-next-later roadmaps express confidence by horizon without false dates. Map dependencies and enabling work, because items rarely start in isolation, and include delivery and lifecycle effort such as integration, support and maintenance.

## Frameworks and models

- **RICE (Intercom).** Supports ranking comparable candidates. Assumes estimates are made consistently. Inspect ranges, units and the sensitivity check. Failure case: comparing a score with one-month reach to one with annual reach.
- **ICE (Sean Ellis, practitioner attribution).** A quick heuristic. Scales are subjective, so use it only inside one team. Failure case: treating ease scores as effort estimates.
- **Kano model (Noriaki Kano and colleagues).** Supports understanding expectations. Needs user data and periodic refresh. Failure case: freezing categories that have since become basic.
- **WSJF (SAFe, drawing on Don Reinertsen).** Supports sequencing by cost of delay over size. Assumes relative estimates are credible. Failure case: inflating urgency to win a slot.
- **MoSCoW (Dai Clegg and DSDM).** Supports scope negotiation. Failure case: everything labelled must.
- **Now-next-later.** A practitioner convention for roadmaps; not a validated method.

## Questions to ask

Method and sensitivity:
- How sensitive is the ranking to our estimates, and would it change within plausible ranges?
- Are all candidates measured with the same units and time horizon?
- What work is outside the estimate, such as integration, support or migration?

Trade-offs and constraints:
- Who bears the opportunity cost of this choice?
- What cannot be traded off, such as legal, safety or accessibility obligations?
- Which dependency changes the sequence?

Commitment and review:
- What has become a basic expectation for users?
- What can we responsibly promise, and at what confidence?
- Would we start this today, knowing what we know now?
- What evidence would change the order?

## Checklist

Scoring discipline:
- [ ] Record ranges and units for reach and effort (evidence: scoring sheet with units and ranges).
- [ ] Use one time horizon across all compared items (evidence: stated window in the sheet).
- [ ] Run a sensitivity check on the top-ranked items (evidence: note on ranking stability).

Constraints and overrides:
- [ ] Separate mandatory constraints from discretionary scoring (evidence: two lists in the planning document).
- [ ] Record the override reason and the displaced work (evidence: override log).

Dependencies and effort:
- [ ] Map blockers and enabling work (evidence: dependency map reviewed by engineering).
- [ ] Include delivery and lifecycle effort in estimates (evidence: effort breakdown).

Roadmap honesty:
- [ ] Validate Kano categories with current users (evidence: dated survey or interview notes).
- [ ] Mark now-next-later confidence and scope (evidence: roadmap labels).
- [ ] Evaluate remaining cost and benefit rather than sunk cost, and schedule reprioritisation triggers (evidence: review date and trigger list).

## Common pitfalls and anti-patterns

- **False precision** — Scores disguise uncertainty. Correct by using ranges and sensitivity checks.
- **Mixed horizons** — Reach windows are incompatible. Correct by using one time horizon.
- **Highest voice** — Authority overrides evidence. Correct by logging overrides.
- **Mandatory scored away** — Safety or legal obligations lose to popularity. Correct by treating them as constraints.
- **Dependency omission** — Work cannot start in isolation. Correct by mapping blockers.
- **Effort optimism** — Integration and support are excluded. Correct by estimating delivery and lifecycle effort.
- **Kano freezing** — Expectations change over time. Correct by revalidating categories.
- **Roadmap promise** — Uncertain dates become commitments. Correct by labelling confidence and using horizons.
- **Sunk-cost ranking** — Past spending drives future choice. Correct by evaluating remaining cost and benefit.
- **No review** — Scores are never updated. Correct by scheduling reprioritisation triggers.

## Worked example: Developer API

All figures below are synthetic and illustrative, not observed data.

**Context.** A developer API team is choosing between better SDK examples, webhooks and rate-limit visibility. **Observed problem.** Support requests and sales asks point in different directions. **Assumptions.** Reach is measured as developers per quarter; webhooks are the largest and least certain effort; documentation work has fewer dependencies.

**Application.** The team scores each item with ranges for reach, impact and effort in a single quarterly window and runs a sensitivity check. SDK examples rank first under most plausible estimates. Webhooks might rank first only at the optimistic end, with low confidence, so the team schedules a time-boxed feasibility spike before committing.

**Decision and trade-off.** Before: commit the quarter to webhooks on the strength of one large customer's request. After: ship SDK examples and rate-limit visibility now, run a webhook spike, and decide at a review date. The rejected alternative is committing to webhooks immediately. The trade-off is a delayed answer to the large customer.

**Verification.** Track time to first successful call and support tickets about rate limits as success measures, with a guardrail that no existing integration regresses. Review the spike result against a stated threshold.

## Worked example: Public service

All figures below are synthetic and illustrative, not observed data.

**Context.** A public service team must balance mandatory accessibility fixes with a new reporting feature that stakeholders want. **Observed problem.** The fixes score low on reach because affected users are fewer, so they keep slipping. **Assumptions.** Accessibility obligations apply; failures block some users entirely; the reporting feature has an agreed benefit but no legal deadline.

**Application.** The team treats compliance and user harm as constraints and schedules them first. It then ranks the remaining discretionary work by outcome and cost of delay. An override log records any change and what it displaces.

**Decision and trade-off.** Before: rank everything on one reach-weighted list. After: constraints first, then ranked discretionary items. The rejected alternative is scoring accessibility fixes alongside new features. The trade-off is reduced capacity for reporting this quarter.

**Verification.** Check that every blocking accessibility finding has a scheduled fix and an owner, and track reporting delivery against a revised plan. Treat any constraint dropped from the plan as a failing review.

## Signals you're doing it right

- A scoring sheet with ranges, units and one time horizon exists, along with a dependency map and an override log, reviewed by product and engineering.
- The team can answer "Would we start this today?" and "What evidence changes the order?" with named evidence.
- A reviewer can show where a **Roadmap promise** would be caught, for example by confidence labels on the roadmap.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/03-accessibility-wcag.md`):** treat accessibility blockers as constraints, not low-reach ideas. Tension to record: stakeholder demand against obligations.
- **Tech (`../tech/01-architecture-and-system-design.md`):** include dependencies, technical uncertainty and lifecycle effort in scoring, and use spikes before commitment.
- **Product (`./05-metrics-and-experimentation.md`):** agree the outcome measures that scoring serves.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P9 — Intercom, RICE prioritisation (originating team)](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/)
- [P10 — Noriaki Kano et al., Attractive Quality and Must-Be Quality (1984); bibliographic DOI](https://doi.org/10.20684/quality.14.2_147)
- [P11 — Scaled Agile, WSJF; read with Don Reinertsen, The Principles of Product Development Flow](https://scaledagileframework.com/wsjf/)
- [P12 — Agile Business Consortium, DSDM MoSCoW prioritisation](https://www.agilebusiness.org/dsdm-project-framework/moscow-prioririsation.html)
