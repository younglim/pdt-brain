---
council: product
domain: strategy-and-vision
title: "Strategy and vision"
summary: "Make a coherent strategic choice about target users, differentiated value, constraints and outcomes; distinguish ambition from diagnosis and action."
keywords: ["vision", "strategy", "positioning", "competitive analysis", "North Star", "trade-offs", "market", "segment", "diagnosis", "guiding policy", "coherent action", "differentiation"]
use_when: ["Define product direction", "choose target market", "challenge roadmap alignment", "evaluate competitive pressure"]
related: ["./01-problem-discovery.md", "./03-prioritisation.md", "./05-metrics-and-experimentation.md", "../tech/01-architecture-and-system-design.md", "../design/02-inclusive-design.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Strategy and vision

> **Summary:** Strategy and vision set out which users a product serves, why it is better for them than the alternatives, and which actions follow. The main decision this file supports is a coherent choice, including what the team will not do, rather than a list of aspirations or projects.

## Why this matters

Strategy and vision turn limited capacity into a deliberate choice. The decision is who the product is for, what obstacle stands in the way, and which small set of actions addresses it. Without that choice, every request looks equally reasonable and the roadmap grows by accretion.

Two symptoms are common. A **vision slogan** states an aspiration but makes no choices, so it cannot settle a disagreement. **Strategy as backlog** presents a list of projects as strategy, with no diagnosis of why those projects matter. Both leave teams unable to say no, and both hide the real trade-offs from the people affected: target users, sales, support and engineering.

In the B2B dashboard example below, a team that tries to serve small operations teams and enterprise buyers at once ends up with shallow features for both. In the marketplace example, adding supply may look like growth while unreliable fulfilment keeps users from returning. Clarifying the choice early costs a few hard conversations. Correcting it after a year of divergent work costs rework, morale and market position.

## Core principles

### Vision, strategy and roadmap are different things

A vision describes the future state for users that the team wants to help create. A strategy explains how the team will get closer to it given real constraints. A roadmap sequences work under the strategy and should change more often than either. Confusing them produces either a slogan with no path or a plan with no purpose.

### Use a strategy kernel

Rumelt describes good strategy as a diagnosis of the challenge, a guiding policy for dealing with it, and coherent actions that carry the policy out. Diagnosis simplifies a messy situation to the obstacle that matters. The guiding policy chooses an approach and rules out others. The actions must reinforce one another and be fundable.

Apply it by writing three short paragraphs, one per element, and checking that every item on the roadmap maps to an action. Evidence to inspect: customer and operational data supporting the diagnosis. Failure case: a diagnosis that merely restates a goal, such as "we need to grow".

### Position against real alternatives

A positioning statement names the competitive alternatives users have today, the unique attributes the product offers, the value those attributes deliver, the segment that cares most, and the market category that frames the comparison. Alternatives include direct competitors, substitutes, workarounds such as spreadsheets, and doing nothing. Positioning that ignores the last two usually overestimates the market.

### Metrics follow strategy

A North Star metric expresses the value users receive, supported by input metrics the team can influence and guardrails that guard against harm. Test it by asking whether the metric could rise while user value falls. If so, add countermetrics for quality and inclusion. A single metric is a hypothesis about value, not a fact.

## Frameworks and models

- **Strategy kernel (Richard Rumelt).** Supports deciding what to do and what to stop. Assumes the team can name the central obstacle. Inspect the written diagnosis, guiding policy and action list. Failure case: a "strategy" that is a goal, a list of initiatives or a slogan.
- **Positioning (April Dunford).** Supports choosing the segment, alternatives and value to lead with. Assumes the team knows what customers compare it to. Inspect customer interviews, win and loss notes and alternatives actually used. Failure case: choosing the category that flatters the product rather than the one customers use.
- **Product vision and four risks (Marty Cagan).** Supports checking that a vision is testable for value, usability, feasibility and viability. Practitioner guidance, not a controlled study. Failure case: an inspiring vision with no named risk.
- **North Star framework (Amplitude).** Practitioner guidance for choosing one value metric and its inputs. Treat it as a convention, not established evidence. Failure case: choosing a growth proxy, such as sign-ups, that does not reflect value.

## Questions to ask

Direction and focus:
- Who is deliberately not the target, and what do we lose by excluding them?
- What obstacle explains the choices we have made, and what evidence supports that diagnosis?
- Which attractive idea should we decline, and what must be stopped to make room?

Differentiation:
- Why would users switch from their current alternative, including doing nothing?
- Which segment is underserved by existing options, and how do we know?

Measurement and honesty:
- Can the North Star metric rise while user value falls?
- Who loses if this metric wins?
- What signal would invalidate the diagnosis?
- What is known versus forecast in this plan?

## Checklist

Choice:
- [ ] Publish the target segment and the user outcome sought (evidence: one-page strategy with named segment).
- [ ] Write the diagnosis, guiding policy and coherent actions (evidence: three short paragraphs reviewed by leads).
- [ ] Identify the primary segment and the rejected segments, with reasons (evidence: decision log).
- [ ] Record explicit exclusions and non-goals (evidence: published non-goals list).

Evidence and comparison:
- [ ] Compare alternatives including doing nothing (evidence: alternatives table from interviews).
- [ ] Define the metric with a value hypothesis and guardrails (evidence: metric definition document).
- [ ] Add countermetrics for quality and inclusion (evidence: dashboard with paired measures).

Delivery and review:
- [ ] Map resources to coherent actions and flag unfunded items (evidence: capacity plan against actions).
- [ ] Set review triggers and a named owner (evidence: calendar entry and listed trigger conditions).
- [ ] Label assumptions and scenarios as forecast, not fact (evidence: assumptions register).

## Common pitfalls and anti-patterns

- **Vision slogan** — Aspirations lack choices, so nothing can be ruled out. Correct by adding a segment, an outcome and a non-goal.
- **Strategy as backlog** — Projects substitute for diagnosis. Correct by writing the diagnosis first and mapping projects to it.
- **Competitor copying** — Feature parity replaces differentiation. Correct by stating why users would switch.
- **Everyone market** — Segments need conflicting promises. Correct by choosing a primary segment.
- **North Star vanity** — A growth proxy lacks value. Correct by testing whether it can rise while value falls.
- **Unfunded ambition** — Capacity and dependencies are ignored. Correct by mapping actions to resources and dependencies.
- **No non-goals** — Scope expands without choice. Correct by publishing exclusions.
- **Static strategy** — Changing evidence is ignored. Correct by setting review triggers.
- **Metric monoculture** — One measure hides harms. Correct by adding guardrails and countermetrics.
- **False certainty** — Forecasts are presented as facts. Correct by labelling assumptions and scenarios.

## Worked example: B2B dashboard

All figures below are synthetic and illustrative, not observed data.

**Context.** A B2B operations dashboard is pulled between small operations teams who want quick exception handling and enterprise buyers who ask for custom reporting. **Observed problem.** Roadmap discussions repeat because the target buyer is undecided. **Assumptions.** Small teams currently use spreadsheets and email; fast exception resolution is their critical outcome; enterprise needs would delay the core.

**Application.** The team compares spreadsheets and two named competitors, selects fast exception resolution as the outcome, and writes the diagnosis: exceptions are found late and resolved through scattered messages. The guiding policy is to be the quickest way for a small team to see and resolve an exception. Custom reporting is deferred and written down as a non-goal.

**Decision and trade-off.** Before: serve both segments with a shared roadmap. After: commit to small operations teams for the next two quarters. The rejected alternative is a configurable reporting layer for enterprise buyers, which would cost significant capacity and dilute the core. The trade-off is lost enterprise deals in the short term.

**Verification.** Track median time to resolve an exception and weekly active resolving users as the North Star inputs, with a guardrail on error reopen rate. Review at a pre-set date and if enterprise loss exceeds a stated threshold, revisit the policy.

## Worked example: Marketplace

All figures below are synthetic and illustrative, not observed data.

**Context.** A local services marketplace sees stalled growth and assumes it needs more suppliers. **Observed problem.** Buyers who book once often do not return. **Assumptions.** Cancellations and no-shows drive churn; verified availability would reduce them; fairness matters for small suppliers.

**Application.** The team diagnoses unreliable fulfilment rather than insufficient supply. The guiding policy is to prioritise verified availability in one locality before expanding. Actions include availability confirmation, a reliability signal for suppliers and support routing for failed bookings.

**Decision and trade-off.** Before: spend on supplier acquisition across several localities. After: concentrate on one locality and fulfilment quality. The rejected alternative is broad acquisition, which could add listings without fixing returns. The trade-off is slower geographic spread.

**Verification.** Measure successful completed transactions per active buyer, with guardrails for supplier fairness (for example, no group of suppliers losing bookings disproportionately). Compare the pilot locality to a similar one and report results as hypothetical until observed.

## Signals you're doing it right

- A published one-page strategy names the target segment, user outcome and non-goals, and is reviewed by product, design and engineering leads.
- The team answers "Who loses if this metric wins?" and "What is known versus forecast?" with named evidence.
- Every roadmap item maps to an action in the strategy, and a reviewer can show where **Static strategy** would be caught by a review trigger.
- Each worked context has a measurable success metric and a guardrail.

## Cross-council handoffs

- **Design (`../design/02-inclusive-design.md`):** Design tests whether positioning and target segments exclude users unintentionally. Tension to record: focus against breadth of inclusion.
- **Tech (`../tech/01-architecture-and-system-design.md`):** Tech validates differentiation against capacity, constraints and lifecycle cost. Tension to record: strategic ambition against technical feasibility.
- **Prioritisation (`./03-prioritisation.md`):** Strategy sets the outcome that scoring serves.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P1 — Marty Cagan, Inspired, 2nd ed.; SVPG, four product risks](https://www.svpg.com/four-big-risks/)
- [P6 — Richard Rumelt, Good Strategy/Bad Strategy (book)](https://www.goodreads.com/book/show/11721966-good-strategy-bad-strategy)
- [P7 — April Dunford, Obviously Awesome (author)](https://www.aprildunford.com/books)
- [P8 — Amplitude, North Star Playbook (practitioner guide)](https://amplitude.com/books/north-star)
