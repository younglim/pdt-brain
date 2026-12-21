---
council: tech
domain: delivery-and-devops
title: "Delivery and DevOps"
summary: "Deliver small, reversible changes with reproducible pipelines, safe database evolution and feedback on throughput and stability."
keywords: ["CI/CD", "trunk-based", "feature flag", "rollback", "roll-forward", "migration", "DORA", "environment", "canary", "artifact", "release gate", "deployment"]
use_when: ["Design CI/CD", "plan database migration", "release safely", "improve delivery flow"]
related: ["./06-testing-and-quality.md", "./08-supply-chain-and-release.md", "./05-reliability-and-performance.md", "../product/06-launch-and-go-to-market.md", "../design/05-content-and-ux-writing.md", "../design/04-interaction-and-information-architecture.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Delivery and DevOps

> **Summary:** Delivery and DevOps covers how changes move from a developer's machine to production: small, reversible steps, reproducible pipelines, safe database changes and feedback on speed and stability. The main decision it supports is how to ship frequently without trading away safety or the ability to recover.

## Why this matters

Delivery and DevOps decides how quickly a team can change a system and how safely. Small, frequent changes are easier to understand, test and undo than large infrequent ones. Slow, manual delivery makes every release a risk and delays the feedback teams need.

Two patterns recur. A **long-lived branch** lets integration conflicts pile up, so merging becomes a large risky event. A **manual snowflake** environment can only be rebuilt by the person who built it, so recovery and consistency depend on memory. Affected groups include engineers who fear releases, users who meet defects from big batches and on-call staff who cannot reproduce an environment.

In the B2B SaaS example below, a database change done in one step can break the running application. In the mobile app example, a store release cannot be recalled quickly, so backend compatibility and a kill switch matter. Building safe delivery costs setup time. Learning it through a failed release costs more.

## Core principles

### Integrate often and promote one artifact

Trunk-based development merges small changes to the main branch frequently, supported by continuous integration (CI) checks. Continuous delivery keeps the main branch deployable. Build an immutable artifact once, test that exact artifact and promote the same one through environments, so what is deployed is what was verified. Version configuration and infrastructure provisioning so environments can be rebuilt.

### Distinguish deploying from releasing

Deployment puts code in production; release exposes it to users. Feature flags let teams deploy dark and release gradually, but each flag needs an owner and a removal condition, or it becomes debt. Rollout planning with cohorts and stop rules is covered in `../product/06-launch-and-go-to-market.md`.

### Change databases in compatible steps

The expand and contract approach adds new structures alongside old ones, migrates data, switches readers and writers, then removes the old structure after verification. Old and new application versions must run together during the change. Decide in advance whether failure is handled by rolling back or by rolling forward, and recognise changes that cannot be undone, such as data deletion. Rehearse recovery and test restores of backups.

### Measure delivery with care

DORA's current published guidance describes five software delivery measures: change lead time, deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate. Check dora.dev for the current definitions. Use them to see trends for a team or system, with context. Ranking individuals with them invites gaming.

### Protect production and verify after release

Scope access to who can deploy to which environment, with approval where risk warrants it. Log emergency changes and apply compensating checks afterwards instead of silently bypassing the pipeline. Run smoke tests after deployment and monitor user-facing health before declaring a release finished (see `./05-reliability-and-performance.md`).

## Frameworks and models

- **Continuous delivery (Jez Humble and David Farley).** The foundational book on deployment pipelines and automation. Failure case: automating deployment without automated verification.
- **Trunk-based development.** A practitioner community approach to short-lived branches. Failure case: merging to trunk without CI, so trunk is unstable.
- **DORA delivery performance research.** Research programme on software delivery measures and capabilities. Metric definitions have changed over time; check the current model.
- **Expand and contract migration (Fowler and Sadalage).** Part of evolutionary database design. Failure case: skipping the contract phase and leaving old schema forever.

## Questions to ask

Flow and environments:
- How long does work stay unintegrated, and why?
- Can the environment be rebuilt from versioned configuration?
- Is the deployed artifact the exact one that was tested?

Change safety:
- Can old and new code coexist during the migration?
- Which change cannot be rolled back, and what is the recovery plan?
- When can this flag be deleted, and who owns it?
- What would indicate a user-facing regression after release?

Governance and measures:
- Who can deploy to which environment, and who approves?
- How is an emergency change reviewed afterwards?
- What behaviour would this delivery metric encourage if it became a target?

## Checklist

Pipeline:
- [ ] Merge small changes with CI checks (evidence: pull request size and CI results).
- [ ] Version configuration and provisioning (evidence: infrastructure as code in the repository).
- [ ] Promote the same verified artifact through environments (evidence: artifact digest recorded at each stage).
- [ ] Run smoke tests and monitor rollout gates (evidence: post-deploy check results).

Safe change:
- [ ] Use compatibility and staged database migrations (evidence: migration plan with expand and contract steps).
- [ ] Rehearse recovery and backup restores (evidence: rehearsal record with timings).
- [ ] Assign a flag owner and removal condition (evidence: flag register).

Governance and measurement:
- [ ] Require scoped access and approval as appropriate to risk (evidence: access policy and deployment permissions).
- [ ] Measure team and system trends with context, not individual rankings (evidence: dashboard design review).
- [ ] Log the emergency path and apply compensating checks (evidence: emergency change log with follow-up).

## Common pitfalls and anti-patterns

- **Long-lived branch** — Integration conflicts accumulate. Correct by merging small changes with CI checks.
- **Manual snowflake** — The environment cannot be reproduced. Correct by versioning configuration and provisioning.
- **Mutable artifact** — Different builds are tested and deployed. Correct by promoting one verified artifact.
- **Destructive migration** — The old application cannot read the new schema. Correct by staged, compatible migrations.
- **Rollback assumption** — An irreversible data change is ignored. Correct by rehearsing recovery and identifying one-way steps.
- **Flag debt** — Temporary branching becomes permanent. Correct by assigning an owner and removal condition.
- **Unprotected production** — Any pipeline can deploy. Correct by scoped access and approval.
- **Metric weaponisation** — Delivery metrics rank individuals. Correct by measuring trends at team and system level.
- **Pipeline bypass** — Urgency removes evidence. Correct by logging the emergency path with compensating checks.
- **No post-deploy check** — A release is reported before user health is verified. Correct by smoke tests and monitored rollout gates.

## Worked example: B2B SaaS

All details are synthetic and illustrative, not observed data.

**Context.** A B2B SaaS team needs to split a customer name column into first and last names. **Observed problem.** A previous one-step schema change broke the running application during deployment. **Assumptions.** Several application instances run during a deployment; a backfill job can run in the background; rollback of data deletion is not possible.

**Application.** The team uses expand and contract: add nullable columns, write to both old and new during a transition, backfill existing rows, switch reads to the new columns, and remove the old column only after verification. It tests old and new application versions together and rehearses recovery from a backup.

**Decision and trade-off.** Before: one migration that renames and drops in a single release. After: several small releases over a period. The rejected alternative is a maintenance window with a one-step change. The trade-off is temporary duplicated code and a longer overall timeline.

**Verification.** Run the old and new application versions against the migrated schema in a staging environment, compare row counts and spot-check values after backfill, and confirm the restore rehearsal meets the recovery target. Do not drop the old column until the checks pass.

## Worked example: Mobile app

All details are synthetic and illustrative, not observed data.

**Context.** A mobile app ships updates through an app store. **Observed problem.** A faulty release stayed on devices for days because users update slowly. **Assumptions.** The backend supports several app versions; a remote kill switch can disable a feature; the store supports phased release.

**Application.** The team uses a phased store release, keeps the backend compatible with prior app versions, and adds a kill switch for new features. It monitors crash-free usage, support contacts and adoption before expanding each phase.

**Decision and trade-off.** Before: release to all users at once. After: phased release with a kill switch and backend compatibility. The rejected alternative is releasing to everyone, relying on a quick hotfix. The trade-off is longer to full adoption and extra backend compatibility work.

**Verification.** Compare crash-free sessions and support volume between phases against pre-agreed thresholds, and test the kill switch in a staging build. Pause expansion if a threshold is breached.

## Signals you're doing it right

- Pipeline definitions, an artifact promotion record, a migration plan and a flag register exist and are reviewed by engineering.
- The team can answer "How is emergency change reviewed?" and "What indicates user-facing regression?" with records and dashboards.
- A reviewer can show where **Metric weaponisation** would be caught, for example in how delivery metrics are reported and used.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/06-launch-and-go-to-market.md`):** agree release cohorts, stop thresholds, rollback authority and deprecation dates.
- **Design (`../design/05-content-and-ux-writing.md`, `../design/04-interaction-and-information-architecture.md`):** coordinate visible changes and migration or recovery experiences. Tension to record: release speed against user-facing communication.
- **Tech (`./08-supply-chain-and-release.md`):** artifact integrity and signing belong to supply chain.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T28 — Humble and Farley, Continuous Delivery (author resource)](https://continuousdelivery.com/)
- [T29 — DORA, software delivery performance metrics (five-metric model)](https://dora.dev/guides/dora-metrics/)
- [T30 — Martin Fowler and Pramod Sadalage, Evolutionary Database Design](https://martinfowler.com/articles/evodb.html)
- [T3 — Pete Hodgson, Feature Toggles (Martin Fowler site)](https://martinfowler.com/articles/feature-toggles.html)
