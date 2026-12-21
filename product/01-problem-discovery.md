---
council: product
domain: problem-discovery
title: "Problem discovery"
summary: "Determine whether a recurring problem merits investment before committing to a solution; translate observed behaviour into a prioritised opportunity and testable assumptions."
keywords: ["JTBD", "problem statement", "customer interview", "opportunity tree", "assumption mapping", "evidence", "workaround", "discovery", "segment", "desirability", "feasibility", "viability"]
use_when: ["Investigate a feature request", "validate a user problem", "choose a discovery experiment", "find underserved users"]
related: ["../design/01-user-research.md", "./03-prioritisation.md", "../tech/01-architecture-and-system-design.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Problem discovery

> **Summary:** Problem discovery decides whether a recurring problem merits investment before a solution is chosen. It turns observed behaviour into a prioritised opportunity and a short list of testable assumptions, and it ends with a dated decision to proceed, change direction or stop.

## Why this matters

Problem discovery is the product work that happens before specification. Its decision is simple to state and hard to make well: is there a recurring, costly problem for an identifiable group, and is it worth solving now? Teams that skip it tend to build what was requested rather than what was needed, and learn the difference only after launch, when correction is most expensive.

Two failure patterns dominate. **Solution-first** discovery treats a feature request as evidence of need: a customer asks for a chatbot, so the chatbot is scoped. **Leading interviews** ask whether people would like an idea, which primes polite praise rather than describing what they do. Both produce confident, unrepresentative evidence.

The people affected include users with the unaddressed problem, support and operations teams who absorb the consequences, and engineers who build the wrong thing. In the B2C budgeting app example below, a team could spend a quarter on automatic categorisation that users then re-edit by hand. In the public service example, a chatbot could be built on top of confusing forms and leave the confusion intact. Prevention costs a few conversations and a data pull. Late remediation costs rework, lost trust and opportunity cost.

## Core principles

### Separate the problem from the proposed solution

Record what people are trying to achieve, what they do today and where it fails, in a statement that does not mention the product idea. A request is a hypothesis about a solution. Keep it, but file it as a lead to investigate, not as the finding.

### Distinguish two schools of jobs to be done

Christensen and colleagues frame a job as the progress a person wants to make in a particular circumstance, and examine what they hire and fire to make it. Ulwick's Outcome-Driven Innovation breaks a job into steps and writes measurable desired-outcome statements that are surveyed for importance and satisfaction. They share vocabulary but differ in method and evidence. Do not blend them; say which one is being used and why.

### Use an evidence ladder

From weakest to strongest as evidence of behaviour: opinions and anecdotes, recalled past behaviour, observed behaviour, operational data (tickets, funnel logs, rejected forms) and controlled experiments. Strength is not representativeness. Observing five users can be strong evidence of what happens and weak evidence of how often. Record both qualities and triangulate across at least two rungs before investing.

### Map outcome, opportunities, alternatives and tests

An opportunity solution tree (Torres) places one desired outcome at the root, customer opportunities beneath it, candidate solutions beneath those, and assumption tests at the leaves. It forces comparison of alternatives. It presumes a clear outcome already exists; if strategy is unsettled, resolve that first (see `./02-strategy-and-vision.md`).

### Test four kinds of risk

Cagan's four product risks are value, usability, feasibility and business viability. Name the highest risk for each opportunity and choose the cheapest test for it. Desirability, viability, feasibility and usability are decision criteria, and any one failing can stop the work.

## Frameworks and models

- **Jobs to be done (Christensen and colleagues).** Supports deciding which circumstances and trade-offs matter to the person and which alternatives they already hire. Assumes people can recall a recent switching decision. Inspect interview timelines of a recent purchase or change. Failure case: job statements so abstract that every product fits.
- **Outcome-Driven Innovation (Ulwick).** Supports ranking underserved outcomes quantitatively. Assumes outcomes can be stated as stable, solution-free measures and surveyed at adequate sample size. Inspect importance and satisfaction ratings by segment. Failure case: surveying poorly formed outcomes and treating the arithmetic as truth.
- **Opportunity solution trees (Torres).** Supports comparing several routes to one outcome and linking tests to them. Assumes a team that interviews continuously. Inspect the tree with dated assumption tests. Failure case: a tree with one branch, which is a plan in disguise.
- **The Mom Test (Fitzpatrick).** Practitioner guidance for interview questions about past behaviour and specifics rather than opinions on ideas; it is not empirical research. Failure case: using the script mechanically while still steering answers.
- **Four product risks (Cagan).** Supports choosing what to test next. Practitioner framework without formal validation studies. Failure case: testing feasibility first because it is easiest.

## Questions to ask

Evidence and bias:
- What did the user actually do the last time this problem occurred, and what evidence do we have beyond their recollection?
- Which question in our interview script could bias the answer towards praise for our idea?
- How representative is this signal, and what would a contrary case look like?
- Whose experience is absent from the evidence, including non-users and people who gave up?

Problem and context:
- What has the user already tried, and what does that workaround cost them?
- Which outcome matters in this situation, and for which segment?
- How do users succeed today without our product?

Decision and risk:
- What must be true for investment to be worthwhile, and which of those assumptions is least certain?
- What is the cheapest alternative that would test the highest risk?
- What evidence would make us stop, and by what date will we decide?

## Checklist

Evidence quality:
- [ ] Document the observed problem separately from the proposed solution (owner: product manager; evidence: problem brief with no solution language).
- [ ] Pilot the interview script and remove leading or hypothetical questions (evidence: reviewed script and pilot notes).
- [ ] Recruit across relevant segments, including non-users and lapsed users (evidence: recruitment grid with gaps stated).
- [ ] Capture recent actions and workarounds, not opinions (evidence: timeline notes per participant).
- [ ] Triangulate interview evidence with operational evidence such as tickets, logs or rejected submissions (evidence: both sources cited together).

Framing and assumptions:
- [ ] Write separate job and context statements (evidence: statements reviewed by design research).
- [ ] Rank assumptions by uncertainty and impact (evidence: assumption map with a named highest-risk item).
- [ ] Compare at least two solution hypotheses for each opportunity (evidence: opportunity solution tree with more than one branch).

Decision discipline:
- [ ] Set a decision date and the evidence threshold that triggers proceed, pivot or stop (evidence: dated entry in the decision log).
- [ ] Record current friction, frequency and impact as a baseline before any solution ships (evidence: baseline measures with method and date).

## Common pitfalls and anti-patterns

- **Solution-first** — A request is treated as evidence of need, so the solution is scoped before the problem is understood. Correct by restating each request as a problem and testing that.
- **Leading interview** — Questions prime praise and produce false encouragement. Correct by asking about specific past events and piloting the script.
- **Convenience sample** — Easy-to-reach participants hide excluded or less engaged groups. Correct by recruiting deliberately across segments, including non-users.
- **Hypothetical intent** — Stated willingness to use or pay replaces observed behaviour. Correct by looking for actions already taken, such as time, money or workarounds.
- **Anecdote inflation** — One vivid account is generalised to everyone. Correct by sizing with operational data before prioritising.
- **Problem soup** — Several distinct needs are merged into one vague problem. Correct by separating jobs and contexts and testing them individually.
- **Assumption blindness** — Uncertainty stays implicit, so the riskiest belief is never tested. Correct by mapping assumptions and testing the riskiest first.
- **Premature convergence** — One idea receives all the tests and alternatives are never compared. Correct by requiring at least two hypotheses per opportunity.
- **Unbounded discovery** — Research continues without informing a decision. Correct by setting a decision date and an evidence threshold at the start.
- **Missing baseline** — Improvement cannot be estimated because the current state was never measured. Correct by recording friction, frequency and impact before building.


## Worked example: B2C budgeting app

All figures below are synthetic and illustrative, not observed data.

**Context.** A consumer budgeting app has many requests for automatic transaction categorisation. **Observed problem.** The requests describe a solution; the underlying problem is unclear. **Assumptions.** Users want less manual work at month end; existing rules do not already meet most needs; users will trust automated categories.

**Application.** The team interviews users about last month's reconciliation, asking them to walk through what they actually did. They compare the current rule-based tool with the manual workflow, noting where people correct categories. They then test a correction-focused prototype that suggests categories and records overrides.

**Decision and trade-off.** Before: the plan was to build a full automatic categoriser. After: build the suggestion-with-correction flow first, because the interviews suggest the main cost is reviewing and fixing, not initial entry. The rejected alternative is the full categoriser, which carries higher build cost and trust risk. The trade-off is a slower path to the headline feature in exchange for earlier evidence.

**Verification.** Compare median reconciliation time and override rate for prototype users against a baseline cohort, with a pre-agreed threshold, for example a hypothetical 20 per cent reduction, and a guardrail on category errors reported by users. The threshold is a proposal, not a finding.

## Worked example: Public service

All figures below are synthetic and illustrative, not observed data.

**Context.** A public service receives requests for a chatbot to help applicants. **Observed problem.** Staff report repeat calls and rejected forms, but nobody has examined the reasons. **Assumptions.** Many rejections stem from missing or unclear guidance; applicants include people with limited digital confidence; automation will not fix unclear rules.

**Application.** The team analyses call reasons and rejected-form causes, maps where guidance is missing, and tests a plain-language preflight checklist before any automation. They include applicants who abandoned the process, not only those who completed it.

**Decision and trade-off.** Before: commission a chatbot. After: ship the preflight and improved guidance first, and revisit a chatbot only if residual demand justifies it. The rejected alternative is the chatbot built over existing content, which risks automating confusion. The trade-off is a less visible deliverable than a chatbot, in exchange for addressing causes.

**Verification.** Compare form completion rate and assisted-channel demand before and after, with a guardrail that no applicant group (for example, assisted-digital users) does worse. Report results by group.

## Signals you're doing it right

- The team can show the problem brief and an interview and operational data summary side by side, reviewed by research and product.
- Questions such as "What evidence would stop investment?" and "How do users succeed today?" are answered with named evidence and a decision date, not opinion.
- At least two solution hypotheses were tested for each prioritised opportunity, and a reviewer can point to where **Premature convergence** was prevented or caught.
- Each worked context has a measurable success criterion, a baseline and a guardrail.

## Cross-council handoffs

- **Design (`../design/01-user-research.md`):** Design owns recruiting representative users and separating observation from interpretation. Product owns the decision to invest. Tension to record: research depth against decision date.
- **Tech (`../tech/01-architecture-and-system-design.md`):** Tech converts high-risk feasibility assumptions into time-boxed spikes. Do not promise architecture or dates before evidence. Tension to record: early technical commitment against open discovery.
- **Prioritisation (`./03-prioritisation.md`):** Hand over the opportunity with its evidence and confidence so scoring reflects uncertainty.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register. Availability, edition and claims should be re-checked during subject review.

- [P1 — Marty Cagan, Inspired, 2nd ed.; SVPG, four product risks](https://www.svpg.com/four-big-risks/)
- [P2 — Teresa Torres, Continuous Discovery Habits; author guide to opportunity solution trees](https://www.producttalk.org/opportunity-solution-trees/)
- [P3 — Rob Fitzpatrick, The Mom Test](https://www.momtestbook.com/)
- [P4 — Clayton Christensen Institute, Jobs to Be Done theory](https://www.christenseninstitute.org/theory/jobs-to-be-done/)
- [P5 — Tony Ulwick, Outcome-Driven Innovation, Strategyn](https://strategyn.com/outcome-driven-innovation/)
