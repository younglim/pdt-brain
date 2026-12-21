---
council: design
domain: usability-testing-and-validation
title: "Usability testing and validation"
summary: "Test whether representative users complete realistic tasks effectively, efficiently and satisfactorily; use findings to prioritise fixes and verify improvements."
keywords: ["usability test", "moderated", "unmoderated", "task success", "think aloud", "SUS", "severity", "benchmark", "participant", "validation", "prototype", "iteration"]
use_when: ["Test prototype", "validate redesign", "benchmark task success", "turn findings into backlog"]
related: ["./01-user-research.md", "./04-interaction-and-information-architecture.md", "./03-accessibility-wcag.md", "../product/05-metrics-and-experimentation.md", "../tech/06-testing-and-quality.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Usability testing and validation

> **Summary:** Usability testing and validation checks whether representative users can complete realistic tasks effectively, efficiently and with acceptable satisfaction, then turns findings into prioritised fixes and verifies them. The main decision it supports is whether a design is ready, needs another iteration or needs rethinking.

## Why this matters

Usability testing and validation decides whether a design works for the people who will use it, before the cost of change grows. Opinions about a design are cheap and unreliable; watching people try to complete tasks shows where it fails.

Two patterns recur. A **leading task** gives instructions that reveal interface labels, such as "click Settings", so the test measures reading rather than finding. **Convenience participants** are recruited because they are easy to reach, not because they match the target roles, so findings miss the problems real users face. Affected groups include users who meet the unfound problems, designers who are misled by flattering results and teams who ship fixes that were never retested.

In the public service example below, an eligibility task that passes with colleagues may fail with real applicants. In the B2B SaaS example, a redesign that feels faster may not improve alert triage. Testing costs a few sessions. Redesigning after launch costs far more.

## Core principles

### Match the method to the goal

Formative testing finds problems to fix while a design is still changing; summative testing measures performance against a benchmark. Moderated sessions allow probing, and unmoderated sessions scale but lose context. Choose fidelity to fit the question: a low-fidelity prototype can test structure, but may hide failures in interaction detail. Justify the sample by method and uncertainty. Small formative samples find problems but cannot estimate rates, and "five users" is a heuristic with limits, not a universal rule.

### Build realistic tasks and neutral scripts

Write goal-based tasks without hints, such as "find out whether you qualify", not "click Eligibility". Define success independently of the facilitator, and log interventions, errors, time and assistance. Recruit by task context and access needs, including participants who use assistive technology.

### Use scales correctly

The System Usability Scale (SUS) produces a score from 0 to 100 after a standard ten-item questionnaire. It is not a percentage and does not show why people struggled. Interpret it against benchmarks or a comparison, and record the method used. Preference is not performance: users may like a design that they fail to complete tasks with.

### Rank findings and close the loop

Rank findings by impact, frequency and recoverability, and note that one rare but severe failure can be unacceptable. Assign an owner, a fix and retest criteria for each critical finding. Repeat key tasks after changes to verify that the issue is resolved.

## Frameworks and models

- **Think-aloud protocol (Ericsson and Simon).** Supports eliciting reasoning during tasks. Can alter behaviour. Failure case: prompting so much that participants stop acting naturally.
- **System Usability Scale (John Brooke).** A quick, widely used questionnaire. Inspect scoring and comparison. Failure case: reporting it as a percentage of success.
- **Formative usability testing (Nielsen; Rubin and Chisnell).** Practitioner methods for iterative testing. Failure case: treating small samples as rates.
- **ISO 9241-11 usability concepts.** Defines usability as effectiveness, efficiency and satisfaction in a context of use. The standard is paywalled; cite the catalogue entry and verify wording before quoting.

## Questions to ask

Design of the test:
- Would the user know where to click without a prompt from us?
- Who is missing from the study, and what would they have found?
- Are we discovering issues or estimating rates?
- Which behaviour cannot be tested in this setting?

Interpreting results:
- What happens without the facilitator's help?
- What does this score actually represent?
- Could a single failure be unacceptable regardless of frequency?
- Can participants actually finish, or did we help them?

Closing the loop:
- Who addresses each critical finding, and by when?
- What would prove the issue was resolved?

## Checklist

Planning:
- [ ] Write goal-based tasks without hints (evidence: task script reviewed by a second researcher).
- [ ] Recruit by task context and access needs (evidence: participant grid).
- [ ] Justify the sample by method and uncertainty (evidence: stated rationale in the plan).
- [ ] Match prototype fidelity to the research question (evidence: fidelity note in the plan).

Running and analysing:
- [ ] Log interventions and independent success (evidence: session log with assistance codes).
- [ ] Score and interpret SUS correctly for the method (evidence: scoring sheet on the 0–100 scale).
- [ ] Rate impact, frequency and recovery for each finding (evidence: severity scheme applied).
- [ ] Compare behaviour with stated preference (evidence: readout section on differences).

Follow-through:
- [ ] Assign a fix, evidence and retest criteria to each critical finding (evidence: tracker entries with owners).
- [ ] Repeat key tasks after changes (evidence: retest results).

## Common pitfalls and anti-patterns

- **Leading task** — Instructions reveal interface labels. Correct by writing goal-based tasks without hints.
- **Convenience participants** — The sample excludes target roles. Correct by recruiting by task context and access needs.
- **Five-user dogma** — A universal sample claim ignores goals. Correct by justifying the sample by method.
- **Moderator rescue** — Help masks failure. Correct by logging interventions and independent success.
- **SUS misuse** — The score is treated as a percentage of success. Correct by using the 0–100 scale properly.
- **Prototype mismatch** — Fidelity hides relevant failures. Correct by matching fidelity to the question.
- **Severity by frequency only** — Rare severe harms are ignored. Correct by rating impact and recovery too.
- **Preference wins** — A liked design may fail tasks. Correct by comparing behaviour with preference.
- **Backlog dump** — Findings lack ownership. Correct by assigning fixes and retest criteria.
- **No retest** — A fix is assumed effective. Correct by repeating key tasks.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service has redesigned its eligibility check and application. **Observed problem.** Staff testing passed, but call volume suggests applicants struggle. **Assumptions.** Applicants differ in confidence and access needs; some use screen readers; reasonable accommodations are available.

**Application.** The team tests eligibility and submission with realistic tasks and accessible accommodations, including screen reader users. Findings are rated by impact and recoverability, and critical fixes are scheduled with owners and retested.

**Decision and trade-off.** Before: launch after internal sign-off. After: fix the two critical findings, retest, then launch. The rejected alternative is launching and fixing later. The trade-off is a short delay.

**Verification.** Retest the failed tasks with new participants and track completion and assisted contacts after launch, with a guardrail that no accommodation group performs worse. Report counts, not rates.

## Worked example: B2B SaaS

All details are synthetic and illustrative, not observed data.

**Context.** A B2B product has redesigned alert triage. **Observed problem.** Users say the new design looks better but support reports slower handling. **Assumptions.** Existing and new users differ in expertise; a task-equivalent baseline is available.

**Application.** The team benchmarks alert triage across existing and new users, measuring completion, errors and time, and compares the redesign with a task-equivalent baseline. SUS is collected as a secondary measure and interpreted on its own scale.

**Decision and trade-off.** Before: judge the redesign by preference comments. After: decide using task performance and keep the redesign only where it matches or improves on the baseline. The rejected alternative is rolling back entirely. The trade-off is a mixed release for a period.

**Verification.** Compare completion, error and time measures against pre-agreed thresholds, and repeat after fixes. Treat small-sample results as indicative and say so in the readout.

## Signals you're doing it right

- Task scripts, session logs with intervention codes and a severity scheme exist and are reviewed by research and product.
- The team can answer "Who addresses each critical finding?" and "What proves the issue was resolved?" with a tracker and retest evidence.
- A reviewer can show where **Preference wins** would be caught, for example by comparing performance with stated preference.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/05-metrics-and-experimentation.md`):** align task success with outcome metrics and avoid extrapolating small qualitative samples.
- **Tech (`../tech/06-testing-and-quality.md`):** convert reproducible critical findings into regression tests while keeping human validation. Tension to record: automation coverage against human judgement.
- **Design (`./03-accessibility-wcag.md`):** combine usability testing with accessibility evaluation.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D25 — John Brooke, SUS: a quick and dirty usability scale (1996); author paper record](https://www.researchgate.net/publication/228593520_SUS_A_quick_and_dirty_usability_scale)
- [D26 — ISO 9241-11:2018, usability definitions and concepts](https://www.iso.org/standard/63500.html)
- [D27 — NN/g, Why You Only Need to Test with 5 Users (read limits, not universal)](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/)
- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
