---
council: product
domain: product-pitfalls
title: "Product pitfalls"
summary: "Provide a diagnostic index of recurrent product failure modes, observable symptoms and corrective actions, linking detailed treatments rather than duplicating them."
keywords: ["build trap", "feature factory", "HiPPO", "vanity metrics", "scope creep", "sunk cost", "local optimum", "solution-first", "output", "product debt", "feedback loop", "anti-pattern"]
use_when: ["Diagnose product dysfunction", "challenge feature factory", "review roadmap risk", "run product retrospective"]
related: ["./01-problem-discovery.md", "./03-prioritisation.md", "./05-metrics-and-experimentation.md", "../design/01-user-research.md", "../tech/05-reliability-and-performance.md", "../tech/07-delivery-and-devops.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Product pitfalls

> **Summary:** Product pitfalls is a diagnostic index of recurring product failure modes. It lists observable symptoms, likely causes and first corrective actions, and points to the file that owns each fix instead of repeating it. The main decision it supports is where to look first when a product team is shipping but not improving outcomes.

## Why this matters

Product pitfalls helps a team name what is going wrong in terms of symptoms that can be observed, rather than blaming individuals. Many dysfunctions look alike from the inside: lots of activity, few results. Naming the pattern points to the discipline that treats it.

Two patterns are especially common. The **build trap** treats shipping as value, so the team measures output instead of what changed for users. A **feature factory** hands teams a list of outputs without the problem or the authority to decide, so they cannot reject a poor solution. Affected groups include users who receive features they do not need, teams who lose motivation and leaders who cannot tell what the investment achieved.

In the internal tool example below, weekly releases continue while users keep their spreadsheet workaround. In the marketplace example, acquisition targets rise while successful transactions fall. Diagnosing early costs a retrospective. Continuing the pattern costs quarters of effort.

## Core principles

### Diagnose by symptom, then route to the owner

Organise problems by where they arise: strategy (`./02-strategy-and-vision.md`), discovery (`./01-problem-discovery.md`), prioritisation (`./03-prioritisation.md`), measurement (`./05-metrics-and-experimentation.md`) and execution (`../tech/07-delivery-and-devops.md`). Describe what is observable, such as "features ship but the workaround remains", rather than character labels such as "bad stakeholders". Treat this file as an index; the linked files hold the full treatments.

### Recognise proxy gaming and escalation of commitment

Goodhart's law is usually paraphrased as: when a measure becomes a target, it ceases to be a good measure. Popular wordings vary, so cite the original source for exact claims. People then optimise the number, not the outcome. Escalation of commitment, studied by Barry Staw, describes continued investment in a failing course because of past investment. Both are predictable human patterns, not personal failings, and both are reduced by clear stop conditions and by reviewing forward-looking benefit.

### Use a recovery triage

When a team recognises a pitfall: stop work that is clearly harmful, reframe the outcome in terms of user change, gather evidence on what is actually unknown, reallocate capacity to the most valuable bets and set a review date. Keep the steps small and reversible.

### Separate commitments from hypotheses

Mark which roadmap items are commitments, which are hypotheses to test and which are bets that may stop. A roadmap that presents everything as certain encourages theatre and hides uncertainty.

## Frameworks and models

- **Build trap (Melissa Perri).** Describes the focus on output over outcome. Practitioner framework. Failure case: renaming outputs as outcomes without measuring change.
- **Four risks (Marty Cagan).** Value, usability, feasibility and viability, used to see which risk a team neglects. Failure case: assuming risks are covered because the feature shipped.
- **Goodhart's law (Charles Goodhart).** Describes distortion when a measure becomes a target. Popular formulations vary. Failure case: removing all targets rather than pairing them with guardrails.
- **Escalation of commitment (Barry Staw, 1976).** Research on continuing a failing course of action after investment. Failure case: justifying more spend by what has already been spent.

## Questions to ask

Outcomes and evidence:
- What changed for users because of what we shipped?
- What evidence supports the demand, and how strong is it?
- What problem is proven, and what is still uncertain?
- What can inflate this count without improving anything?

Decisions and authority:
- Who can reject a solution, and have they ever done so?
- What will be dropped to make room for this?
- Who absorbs the downstream cost, such as support or operations?

Continuing or stopping:
- Would we invest in this today, knowing what we know now?
- When do we decide to iterate or retire?

## Checklist

Outcome focus:
- [ ] Review outcome per shipped initiative (evidence: outcome review notes within an agreed period of release).
- [ ] Give the team the problem and decision space, not only a solution (evidence: brief that states a problem and outcome).
- [ ] Add a shared end-to-end outcome across teams (evidence: shared metric owned jointly).

Evidence discipline:
- [ ] Require problem evidence before investment (evidence: evidence summary linked in the plan).
- [ ] Audit each metric against actual job success (evidence: metric audit comparing the number to user outcomes).
- [ ] Log evidence and exceptions to the normal process (evidence: decision log).

Scope and stopping:
- [ ] Log scope changes and the trade-offs made (evidence: change log with displaced work).
- [ ] Review forward-looking benefit for any initiative under sunk-cost pressure (evidence: remaining cost against remaining benefit).
- [ ] Separate commitments from hypotheses on the roadmap (evidence: roadmap labels).
- [ ] Assign an outcome review and an action owner (evidence: named owner and date).

## Common pitfalls and anti-patterns

- **Build trap** — Shipping replaces value. Correct by reviewing outcomes for each initiative.
- **Feature factory** — Teams receive outputs without decisions. Correct by giving teams the problem and decision space.
- **HiPPO** — Rank follows seniority rather than evidence. Correct by logging evidence and exceptions.
- **Vanity metrics** — Counts rise without benefit. Correct by auditing metrics against job success.
- **Solution-first** — Ideas precede validated needs. Correct by requiring problem evidence before investment.
- **Scope creep** — Uncontrolled additions displace outcomes. Correct by logging scope changes and trade-offs.
- **Sunk cost** — Prior investment blocks stopping. Correct by reviewing forward-looking benefit.
- **Local optimum** — One team's gain harms the system outcome. Correct by adding a shared end-to-end outcome.
- **Roadmap theatre** — Date certainty masks ambiguity. Correct by separating commitments from hypotheses.
- **Feedback blackout** — Post-launch learning is missing. Correct by assigning an outcome review and owner.

## Worked example: Internal tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal tool team ships features every week. **Observed problem.** Staff still keep a spreadsheet workaround for the same process. **Assumptions.** The team measures releases, not use; some features were requested by one department; no one has reviewed outcomes.

**Application.** The team traces the outcome for the last several releases, interviews users about the spreadsheet, pauses the lowest-value backlog items and tests a workflow that replaces the spreadsheet. The pattern matches the build trap; discovery methods are in `./01-problem-discovery.md`.

**Decision and trade-off.** Before: continue weekly output. After: pause part of the backlog and focus on the workflow users still handle elsewhere. The rejected alternative is more features for the requesting department. The trade-off is slower visible output for a period.

**Verification.** Track how many users still keep the spreadsheet, time to complete the process and tool usage for that workflow, with a guardrail on support contacts. Revisit at a set review date. Any improvement here is hypothetical.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace team has acquisition targets for new listings. **Observed problem.** Listings grow while successful transactions fall. **Assumptions.** An incentive pays for each new listing; low-quality listings attract few buyers and create returns.

**Application.** The team revises the outcome metric to successful transactions, inspects the quality of listings by acquisition source and stops the incentive that rewards low-quality listings. This illustrates Goodhart-style proxy gaming, where the target distorts behaviour.

**Decision and trade-off.** Before: report listing count as the headline. After: report successful transactions with listing quality as a guardrail. The rejected alternative is keeping the count and adding a quality target on top. The trade-off is a visible drop in the headline number.

**Verification.** Compare successful transactions per active buyer and listing-to-sale conversion by source before and after, and watch seller complaints as a guardrail. Treat figures as illustrative.

## Signals you're doing it right

- Outcome reviews exist for recent initiatives, and problem evidence is linked in investment decisions, reviewed by product leadership.
- The team can answer "What is still uncertain?" and "When do we decide to iterate or retire?" with dates and owners.
- A reviewer can show where a **Local optimum** would be caught, for example through a shared end-to-end outcome.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/01-user-research.md`):** challenge solution-first assumptions with direct task evidence.
- **Tech (`../tech/05-reliability-and-performance.md`, `../tech/07-delivery-and-devops.md`):** expose the operational cost and reliability impact of an output-driven roadmap. Tension to record: delivery volume against sustainability.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P1 — Marty Cagan, Inspired, 2nd ed.; SVPG, four product risks](https://www.svpg.com/four-big-risks/)
- [P22 — Melissa Perri, Escaping the Build Trap (author/publisher)](https://www.oreilly.com/library/view/escaping-the-build/9781491973783/)
- [P23 — Barry Staw, Knee-deep in the big muddy (1976), escalation of commitment](https://doi.org/10.1016/0030-5073(76)90005-2)
