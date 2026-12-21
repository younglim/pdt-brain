---
council: product
domain: launch-and-go-to-market
title: "Launch and go-to-market"
summary: "Plan release readiness, communications, learning and retirement across users and operational teams, with explicit stop/rollback decisions."
keywords: ["launch", "beta", "canary", "feature flag", "rollout", "release notes", "go-to-market", "support", "deprecation", "rollback", "adoption", "readiness"]
use_when: ["Plan launch", "pilot with early users", "deprecate feature", "coordinate support and rollout"]
related: ["./05-metrics-and-experimentation.md", "../design/05-content-and-ux-writing.md", "../tech/07-delivery-and-devops.md", "../tech/05-reliability-and-performance.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Launch and go-to-market

> **Summary:** Launch and go-to-market plans how a change reaches users: who sees it first, what readiness evidence is needed, how support and communications prepare, and who can stop or reverse it. The main decision it supports is when to expand, pause or retire, based on outcomes rather than on release completion.

## Why this matters

Launch and go-to-market decides how much risk users and operational teams absorb when something new arrives. Exposing everyone at once removes the chance to learn cheaply, and treating a release as the finish line hides whether anyone benefited.

Two patterns recur. A **big bang** launch exposes all users before the team has learned anything, so defects and confusion hit everyone together. **Launch equals success** counts the release as the result, so adoption and outcomes are never reviewed. Affected groups include users who meet problems first, support teams who lack answers and engineers who must reverse a change that cannot be undone.

In the B2B dashboard example below, administrators who are trained first can catch problems before wider exposure. In the developer API example, breaking existing clients without a migration path damages trust. Planning stages and stop rules costs a few meetings. Recovering from a failed all-at-once launch costs support load, reputation and weeks of rework.

## Core principles

### Separate deployment, release and adoption

Deployment puts code in production. Release makes it available to users, often behind a feature flag. Adoption is whether people use it and benefit. Treat them as three decisions with different owners and evidence. Define launch tiers, an opt-in beta and a canary cohort that represents real users, not only friendly ones.

### Create a release gate with a stop owner

A release gate states the cohort size, the checks that must pass, such as accessibility and security review, the health thresholds and guardrails from `../tech/05-reliability-and-performance.md`, the rollback or forward-recovery approach, and a named person who can halt the rollout. Agree thresholds before launch, so debate about metrics does not delay a stop while harm continues.

### Prepare people, not only code

Positioning explains who the change is for and why. Support enablement means scripts, known issues and an escalation path before users arrive. Communications map audiences and channels, including those who need advance notice. A changelog records what changed. Where something is retired, publish a migration path and timeline, and identify who still depends on the old behaviour.

### Isolate effects and learn

Avoid launching several changes together, because overlapping effects confound learning. Set a post-launch outcome review that checks value, not only stability, and a date to remove temporary flags. Diffusion of innovations research suggests adoption spreads unevenly across groups, so look at different segments rather than the average.

### Plan the end of life

Every feature and interface eventually needs a retirement trigger, such as low use or high maintenance cost. Silent deprecation breaks clients; announce, migrate and then remove.

## Frameworks and models

- **Diffusion of innovations (Everett Rogers).** Describes how new ideas spread through groups over time. Supports planning staged adoption. Failure case: assuming early adopters represent everyone.
- **Staged rollout and canary release (Google SRE).** Exposes a change to a small share of traffic first. Supports learning at low risk. Failure case: a canary too small or unrepresentative to show a problem.
- **Launch positioning (April Dunford).** Supports explaining value to the right segment. Failure case: positioning that ignores existing alternatives.
- **Feature toggles (Pete Hodgson, on Martin Fowler's site).** A taxonomy of toggle types and their lifespans. Failure case: release toggles left in place indefinitely.

## Questions to ask

Exposure and learning:
- Who is exposed first, and why are they representative?
- What proves value after launch, and when will we look?
- Can the effects of this change be isolated from others launching at the same time?
- Which user group is missing from the beta or canary?

Readiness and recovery:
- Can support explain the change and recover users from failures?
- Who can halt the rollout, and on what evidence?
- What is irreversible, such as a data migration or a notification already sent?
- Who requires advance notice, and through which channel?

Lifecycle:
- When will the feature flag be removed, and who owns that?
- Which dependants of the old behaviour remain?

## Checklist

Rollout control:
- [ ] Define staged cohorts and expansion gates (evidence: rollout plan with cohort sizes and criteria).
- [ ] Set thresholds and name an accountable stop owner (evidence: release gate document).
- [ ] Rehearse rollback or forward recovery (evidence: rehearsal record).
- [ ] Recruit varied early users, including less engaged segments (evidence: beta cohort composition).

People and communication:
- [ ] Provide support scripts, known issues and escalation paths (evidence: enablement pack and training record).
- [ ] Map audiences and channels, and set the notice period (evidence: communications plan).
- [ ] Coordinate the launch calendar to avoid overlapping changes (evidence: shared calendar entry).

Outcomes and end of life:
- [ ] Set a post-launch outcome review with a date and owner (evidence: calendar entry and review template).
- [ ] Assign an expiry and a cleanup owner for each flag (evidence: flag register).
- [ ] Publish a migration path and timeline for anything retired (evidence: migration guide and sunset date).

## Common pitfalls and anti-patterns

- **Big bang** — All users are exposed before learning. Correct by defining staged cohorts and expansion gates.
- **Launch equals success** — Release completion replaces adoption. Correct by setting a post-launch outcome review.
- **Support surprise** — Frontline teams lack answers. Correct by providing scripts, known issues and escalation.
- **Flag forever** — Temporary switches become debt. Correct by assigning expiry and a cleanup owner.
- **Rollback fiction** — Data changes cannot be reversed. Correct by rehearsing recovery.
- **Communication gap** — Affected users miss changes. Correct by mapping audiences and channels.
- **Beta bias** — A friendly cohort hides broad issues. Correct by recruiting varied early users.
- **No stop rule** — Harm continues while metrics are debated. Correct by agreeing thresholds and a stop owner beforehand.
- **Silent deprecation** — Clients break without migration. Correct by publishing a migration path and timeline.
- **Launch overload** — Several changes confound learning. Correct by coordinating the calendar and attribution.

## Worked example: B2B dashboard

All details are synthetic and illustrative, not observed data.

**Context.** A B2B product ships a redesigned dashboard to customer organisations. **Observed problem.** The last redesign launched to everyone and flooded support. **Assumptions.** Administrators can opt in; support can be trained in advance; stability and accessibility gates can be measured.

**Application.** The team runs an opt-in beta for administrators, trains support with scripts and known issues, and tracks successful workflows and ticket volume. It expands cohorts only after stability and accessibility gates pass, and a named owner can pause the rollout.

**Decision and trade-off.** Before: switch all customers on a release date. After: staged expansion with a stop owner. The rejected alternative is the single-date switch. The trade-off is a longer period of maintaining two versions.

**Verification.** At each stage compare successful workflow completion and tickets per active account against pre-agreed thresholds, and keep a guardrail for accessibility defects found. If a threshold is breached, pause and review. Any outcome described here is hypothetical.

## Worked example: Developer API

All details are synthetic and illustrative, not observed data.

**Context.** An API provider releases version 2 with breaking changes. **Observed problem.** Some customers are unaware of the changes and rely on version 1. **Assumptions.** Both versions can run in parallel for a period; client usage can be measured by key.

**Application.** The team introduces version 2 alongside version 1, publishes a migration guide and a sunset date, monitors which clients still call version 1 and contacts them directly, and keeps a rollback path during the transition.

**Decision and trade-off.** Before: replace version 1 on the release date. After: run both with a published timeline. The rejected alternative is silent removal. The trade-off is the cost of operating two versions.

**Verification.** Track the share of traffic still on version 1 by client, support tickets about migration and failed calls after the sunset date. Hold the sunset until remaining usage is below an agreed threshold or the owner explicitly accepts the impact.

## Signals you're doing it right

- A rollout plan, release gate with a named stop owner, support enablement pack and flag register exist and are reviewed by product, engineering and support.
- The team can answer "Which dependants remain?" and "Can effects be isolated?" with usage data and records.
- A reviewer can show where **No stop rule** would be caught, for example in the release gate document.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/05-content-and-ux-writing.md`):** prepare user-facing messages, migration guidance and support scripts.
- **Tech (`../tech/07-delivery-and-devops.md`, `../tech/05-reliability-and-performance.md`):** delivery proves staged deployment and recovery; reliability sets health and stop criteria. Tension to record: launch date pressure against readiness evidence.
- **Product (`./05-metrics-and-experimentation.md`):** agree how adoption and outcomes will be measured.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P7 — April Dunford, Obviously Awesome (author)](https://www.aprildunford.com/books)
- [P19 — Everett Rogers, Diffusion of Innovations (5th ed., publisher)](https://www.simonandschuster.com/books/Diffusion-of-Innovations-5th-Edition/Everett-M-Rogers/9780743222099)
- [T2 — Google SRE books, including original book, workbook and 2026 second edition](https://sre.google/books/)
- [T3 — Pete Hodgson, Feature Toggles (Martin Fowler site)](https://martinfowler.com/articles/feature-toggles.html)
