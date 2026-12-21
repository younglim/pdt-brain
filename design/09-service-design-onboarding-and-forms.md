---
council: design
domain: service-design-onboarding-and-forms
title: "Service design, onboarding and forms"
summary: "Design the whole journey across channels and backstage operations, making onboarding and form completion understandable, recoverable and proportionate to the task."
keywords: ["service blueprint", "journey map", "onboarding", "form", "channel shift", "assisted digital", "progress", "save and resume", "validation", "activation", "service recovery", "handoff"]
use_when: ["Reduce onboarding drop-off", "design complex form", "map end-to-end service", "improve channel handoffs"]
related: ["./04-interaction-and-information-architecture.md", "./05-content-and-ux-writing.md", "./03-accessibility-wcag.md", "../product/05-metrics-and-experimentation.md", "../tech/11-api-design-and-integration.md", "../product/01-problem-discovery.md", "../tech/03-privacy-and-data.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Service design, onboarding and forms

> **Summary:** Service design, onboarding and forms looks at the whole journey a person takes, across screens, channels and the staff and systems behind them, and designs onboarding and forms that are understandable, recoverable and no longer than the task needs. The main decision it supports is where to simplify, support or remove steps so people reach a real outcome.

## Why this matters

Service design, onboarding and forms decides whether people get what they came for, not only whether a screen looks right. A clear interface can still sit on top of a failing back office, a lost application or a phone line that cannot see the case.

Two patterns recur. **Screen-only design** polishes the interface while backstage failures, such as delayed checks or lost records, undermine the experience. **Tour overload** shows features before the user has a reason to care, so people skip it and still do not know how to start. Affected groups include applicants and new customers, support and back-office staff and people who use an assisted channel.

In the public service example below, an application that looks complete can still be rejected downstream. In the B2B SaaS example, a generic product tour does not help an administrator invite a team. Mapping the journey costs workshop time. Fixing drop-off after launch costs support load and lost users.

## Core principles

### Map the service, frontstage and backstage

A service blueprint (Shostack; Bitner, Ostrom and Morgan) lays out what the user does, what is visible to them, what staff and systems do behind the scenes and what supports them, with failure points marked. A journey map shows the person's steps and feelings. Include all channels, such as web, phone, post and in person, and who owns each handoff. Measure the end-to-end outcome, meaning the person got the service, not just that a form was submitted. Link to discovery methods in `../product/01-problem-discovery.md`.

### Onboard to the first useful task

Progressive onboarding takes the person to their first meaningful outcome quickly, shows features when they are relevant and lets users skip. Tailor to roles, because an administrator and a team member need different first steps. Ask whether an account is needed before the person has seen any value.

### Design forms around purpose and recovery

Ask only for what is needed and explain why a field is requested, especially for sensitive data. Validate at a helpful moment, and avoid showing errors before the person has finished typing. Provide an error summary that links to fields (see `./03-accessibility-wcag.md`), progress indicators that say what remains, save and resume for long tasks and a way to continue after a session expires. Reuse known data only where lawful and let people correct it (see `../tech/03-privacy-and-data.md`). Offer assisted channels and keep the case reference when the person changes channel.

### Keep promises across channels

A person who switches from web to phone should not start over. Define handoff points, shared references and what staff can see.

## Frameworks and models

- **Service blueprint (G. Lynn Shostack; Bitner, Ostrom and Morgan).** Supports exposing backstage dependencies and failure points. Inspect the blueprint against real cases. Failure case: a tidy diagram that omits the manual workarounds.
- **Journey mapping.** A service design tradition for showing the person's experience over time. Failure case: maps built from assumptions.
- **GOV.UK form and service patterns.** Public-sector patterns for forms and services, with published research notes. Use as an example, not a universal rule.
- **Double Diamond (Design Council).** A model of divergent and convergent thinking for problem and solution. Failure case: treating it as a strict linear process.

## Questions to ask

Journey and backstage:
- Which invisible step creates the most friction or delay for the person?
- What is the first meaningful outcome, and how soon can they reach it?
- Did the person actually get the service, as confirmed downstream?
- Can support see and resume the person's case?

Forms:
- Why is each field needed now, and could it be asked later or not at all?
- When is validation feedback helpful, and when is it premature?
- What happens if the session expires or the person is interrupted?
- What can be safely and lawfully reused, and can the person correct it?
- What remains to be done, and how long will it take?

Access:
- Can the person start the task without creating an account?

## Checklist

Journey:
- [ ] Map frontstage, backstage and dependencies in a blueprint (evidence: blueprint validated with staff).
- [ ] Define handoffs and reference continuity across channels (evidence: handoff table with owners).
- [ ] Measure a valid end-to-end outcome, such as a successful decision (evidence: metric definition including downstream status).

Onboarding:
- [ ] Test task-based onboarding with a skip path (evidence: usability sessions by role).
- [ ] Assess whether an account is needed before the person gets value (evidence: decision note).

Forms:
- [ ] Justify every field with a purpose (evidence: field inventory with reason and owner).
- [ ] Test validation timing and error recovery (evidence: test notes including assistive technology).
- [ ] Implement and test save and resume where appropriate (evidence: interruption and expiry tests).
- [ ] Review lawful reuse and editable prefill (evidence: privacy review).
- [ ] Test meaningful step indicators (evidence: comprehension check of remaining effort).

## Common pitfalls and anti-patterns

- **Screen-only design** — Backstage failures undermine the experience. Correct by mapping frontstage, backstage and dependencies.
- **Tour overload** — Features are shown before need. Correct by onboarding to the first useful task.
- **Form overcollection** — Unnecessary fields cause abandonment. Correct by justifying every field.
- **Premature validation** — Errors fire before the person has finished. Correct by testing validation timing.
- **Lost progress** — Interruption erases work. Correct by implementing save and resume.
- **Repeated evidence** — People re-enter available data. Correct by reviewing lawful reuse with editable prefill.
- **Channel dead end** — Switching channel restarts the journey. Correct by defining handoffs and reference continuity.
- **Unknown progress** — People cannot estimate remaining effort. Correct by testing meaningful step indicators.
- **Forced account** — Registration blocks exploration. Correct by assessing whether an account is needed first.
- **Completion-only metric** — Submission hides downstream rejection. Correct by measuring valid end-to-end outcomes.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service takes applications online and by phone. **Observed problem.** Many submitted applications are returned for missing evidence, and applicants re-enter information they already gave. **Assumptions.** Back-office checks cause delays; some applicants need a phone route; some data can lawfully be reused.

**Application.** The team blueprints the application from eligibility to decision, including phone support and back-office checks. It removes repeated fields, adds save and resume, keeps a reference when someone switches channel and tracks successful decisions, not submissions.

**Decision and trade-off.** Before: judge the redesign by form submissions. After: judge it by applications that reach a correct decision without being returned. The rejected alternative is shortening the form without examining backstage causes. The trade-off is more cross-team work with the back office.

**Verification.** Compare return rates, time to decision and assisted-channel contacts before and after, by group, with a guardrail that people who need assistance do not wait longer. Report observed counts once available.

## Worked example: B2B SaaS

All details are synthetic and illustrative, not observed data.

**Context.** A B2B product shows every new user the same product tour. **Observed problem.** Administrators skip the tour and then fail to invite their team, and invitation emails sometimes expire. **Assumptions.** Value comes when a team is set up; roles need different first steps; invitations can be recovered.

**Application.** The team replaces the generic tour with a first useful task, a role-specific setup checklist and an easy way to resend or recover invitations. It measures time to first value and support burden.

**Decision and trade-off.** Before: a five-step feature tour for everyone. After: a short checklist that gets an administrator to invite a team and complete one task. The rejected alternative is a longer, more detailed tour. The trade-off is that some features are found later through contextual help.

**Verification.** Compare the share of accounts completing the first task and inviting a team within a set period, and support contacts about invitations, with a guardrail that the checklist can be skipped without harm. Treat targets as proposals.

## Signals you're doing it right

- A blueprint validated with staff, a field inventory with purposes and a save-and-resume test record exist and are reviewed by design, operations and engineering.
- The team can answer "Can the task proceed anonymously?" and "Did the user actually get the service?" with evidence.
- A reviewer can show where **Unknown progress** would be caught, for example in step indicator comprehension tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/01-problem-discovery.md`, `../product/05-metrics-and-experimentation.md`):** connect first value and end-to-end completion to discovery and metrics.
- **Tech (`../tech/11-api-design-and-integration.md`, `../tech/03-privacy-and-data.md`):** design save and resume, validation, secure prefill and channel continuity. Tension to record: convenience of reuse against data minimisation.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
- [D20 — GOV.UK Design System](https://design-system.service.gov.uk/)
- [D28 — Bitner, Ostrom and Morgan, Service Blueprinting (2008)](https://doi.org/10.2307/41166446)
- [D29 — Design Council, Framework for Innovation / Double Diamond](https://www.designcouncil.org.uk/our-resources/framework-for-innovation/)
