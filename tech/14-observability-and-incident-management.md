---
council: tech
domain: observability-and-incident-management
title: "Observability and incident management"
summary: "Instrument systems for diagnosis without excessive data exposure, coordinate incidents around user impact and recovery, and convert lessons into verified preventive work."
keywords: ["observability", "trace", "metric", "log", "span", "correlation ID", "incident", "severity", "on-call", "runbook", "postmortem", "alert"]
use_when: ["Design telemetry for reliability", "create incident runbook", "diagnose outage", "review postmortem"]
related: ["./05-reliability-and-performance.md", "./02-security.md", "./03-privacy-and-data.md", "../product/06-launch-and-go-to-market.md", "../product/07-stakeholders-and-ethics.md", "../design/05-content-and-ux-writing.md", "../design/07-trust-privacy-and-ai-ux.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Observability and incident management

> **Summary:** Observability and incident management covers the telemetry a team needs to understand its system, the way people coordinate when something breaks, and the follow-up that stops it recurring. The main decision it supports is what to record, who acts on it and how the team proves that a fix actually restored the user's ability to complete tasks.

## Why this matters

Observability and incident management decides how quickly a team can tell what is wrong and how well it responds. Without usable telemetry, diagnosis is guesswork. Without a clear response structure, capable people duplicate effort, users get no status and lessons are lost.

Two patterns recur. **Log everything** records every field, so sensitive data enters logs and real signals are buried in noise. **Missing correlation** leaves events from one request unlinked across services, so a failure cannot be traced. Affected groups include on-call engineers, users waiting for a fix and anyone whose personal data ends up in logs (see `./03-privacy-and-data.md`).

In the marketplace example below, a payment error spike needs a user-impact alert and a coordinated response. In the internal tool example, an authentication failure across deployments needs correlated traces. Designing telemetry and roles in advance costs effort. Improvising during an outage costs far more.

## Core principles

### Design telemetry for questions, safely

Metrics show trends, logs record events and traces follow a request across services. Define a schema with correlation identifiers, such as trace and request IDs, propagated safely across boundaries. Decide what must never be logged, such as credentials, tokens or personal data, redact at the source and set retention. Limit metric label cardinality, because unbounded labels, such as user IDs, inflate cost and slow queries. Use sampling deliberately. OpenTelemetry provides vendor-neutral instrumentation standards. Connect each alert, preferably one tied to a user-facing service level objective (see `./05-reliability-and-performance.md`), to a runbook that says what the responder should do.

### Structure the response

Define severity levels based on user impact. Name an incident commander who coordinates, assign responders and a communications lead, and agree an update cadence for the people who need to know, including support and affected users. Decide who can authorise mitigation, such as rollback. Distinguish a suspected security incident, which needs its own escalation and evidence handling, as in NIST SP 800-61 Rev. 3 (see `./02-security.md`). Keep user-facing status clear and truthful (see `../design/05-content-and-ux-writing.md`).

### Verify recovery from the user's side

Metrics improving is not the same as users succeeding. Run user-facing checks, such as a synthetic transaction or a manual task, before declaring recovery.

### Learn without blame

A blameless postmortem records a timeline, the conditions that allowed the failure, what helped and what hindered, and preventive actions with owners, deadlines and verification. Avoid naming a single root cause when several factors combined. Track actions to completion, and rehearse through drills and restore exercises so the plan is tested before it is needed.

## Frameworks and models

- **OpenTelemetry (CNCF project).** Specifications and tooling for traces, metrics and logs. Check the stability of each signal when adopting. Failure case: instrumenting everything with no questions in mind.
- **Google SRE incident management and blameless postmortems.** Practitioner guidance on roles, communication and learning. Failure case: adopting the template without the culture.
- **NIST SP 800-61 Rev. 3.** Recommendations for incident response, including security incidents. Check the current revision when citing.
- **Incident command concepts.** Roles and span of control from emergency management. Failure case: heavy ceremony for a minor incident.

## Questions to ask

Telemetry:
- What must never be logged, and how is that enforced?
- Can one failed request be traced end to end?
- Which metric label is unbounded?
- Which alert tells a responder exactly what to do?

Response:
- Who coordinates, who communicates and who can authorise a rollback?
- Who needs updates, how often and through which channel?
- When does this become a security incident, and who takes over?

Recovery and learning:
- Can users actually complete the task again, as checked from their side?
- What conditions allowed the failure, beyond the trigger?
- What system change would prevent a repeat, and what proves the work is done?

## Checklist

Telemetry:
- [ ] Define a safe logging schema and retention (evidence: schema document and redaction tests).
- [ ] Propagate trace and request IDs safely across services (evidence: sample trace spanning services).
- [ ] Restrict metric label dimensions (evidence: cardinality review).
- [ ] Link each alert to a severity, an owner and a runbook (evidence: alert catalogue).

Response:
- [ ] Assign an incident commander and roles for each incident (evidence: on-call rota and role descriptions).
- [ ] Set an impact-based communication cadence (evidence: communication plan with templates).
- [ ] Run user-facing recovery checks before closing an incident (evidence: check results in the incident record).

Learning:
- [ ] Record a timeline and systemic contributing factors (evidence: postmortem document).
- [ ] Hold an evidence-focused, blameless review (evidence: review notes without individual blame).
- [ ] Assign owners, deadlines and verification for preventive actions (evidence: tracked actions with completion status).
- [ ] Rehearse response and restore in drills (evidence: drill report).

## Common pitfalls and anti-patterns

- **Log everything** — Sensitive data and noise overwhelm diagnosis. Correct by defining a safe logging schema and retention.
- **Missing correlation** — Events cannot be linked. Correct by propagating trace and request IDs.
- **Cardinality explosion** — Unbounded labels increase cost. Correct by restricting metric label dimensions.
- **Alert without action** — On-call cannot respond. Correct by linking each alert to a runbook.
- **Hero response** — There is no clear coordination. Correct by assigning an incident commander and roles.
- **Silent incident** — Users lack status. Correct by an impact-based communication cadence.
- **Root-cause monoculture** — A single culprit hides contributing factors. Correct by recording systemic contributors.
- **Blame culture** — People conceal errors. Correct by blameless, evidence-focused reviews.
- **Unverified recovery** — Metrics improve but the user task still fails. Correct by user-facing recovery checks.
- **Action graveyard** — Postmortem fixes are never delivered. Correct by assigning owners, deadlines and verification.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace relies on a payment provider for checkout. **Observed problem.** A spike in payment errors is noticed first through customer complaints, and several people investigate separately. **Assumptions.** Error rate by provider and by step can be measured; traces can be correlated by request ID; logs may contain card-related fields unless redacted.

**Application.** The team adds an alert on checkout success rate tied to a service objective and a runbook. When it fires, an incident commander coordinates a rollback of a recent change, support posts a status update and engineers investigate the provider in parallel. Trace sampling and redaction keep sensitive fields out of telemetry.

**Decision and trade-off.** Before: alert on server error counts and let people self-organise. After: user-impact alerts, defined roles and a status cadence. The rejected alternative is logging full request bodies to speed diagnosis, which would store sensitive data. The trade-off is extra setup and on-call training.

**Verification.** In a drill, inject a provider error and measure time to detect, time to assign roles and time to confirm recovery with a synthetic purchase. Review the logs for any sensitive field. A leak of payment data into logs is treated as a defect.

## Worked example: Internal tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal tool authenticates through a shared identity service across several deployments. **Observed problem.** After a release, some staff cannot sign in, and each team's logs show only its own part. **Assumptions.** A correlation ID can follow a sign-in across services; access can be restored by a documented fallback; the failure could also have security causes.

**Application.** The team uses correlated traces and safe metrics to find where sign-in fails, defines a severity, restores access through the fallback and follows up with validation that sign-in works for each affected group. It checks whether the cause could be a security issue and escalates through the security route if so.

**Decision and trade-off.** Before: each team debugs its own service. After: a shared trace and one coordinator. The rejected alternative is adding verbose logging of tokens, which is unsafe. The trade-off is the work to propagate identifiers across teams.

**Verification.** Confirm that a sampled sign-in can be traced across all services, that the fallback restores access within a target time in a drill, and that follow-up actions are closed with evidence. A postmortem action without an owner is not accepted.

## Signals you're doing it right

- A logging schema, an alert catalogue with runbooks, incident roles and postmortem records with tracked actions exist and are reviewed by engineering and operations.
- The team can answer "Can users complete the task again?" and "What proves prevention work is complete?" with checks and closed actions.
- A reviewer can show where **Blame culture** would be caught, for example in postmortem wording and attendance.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/06-launch-and-go-to-market.md`, `../product/07-stakeholders-and-ethics.md`):** coordinate user-impact communication and accountable incident escalation. Tension to record: speed of mitigation against clear decision authority.
- **Design (`../design/05-content-and-ux-writing.md`, `../design/07-trust-privacy-and-ai-ux.md`):** provide clear status, recovery instructions and truthful notices.
- **Tech (`./03-privacy-and-data.md`, `./05-reliability-and-performance.md`):** privacy governs what telemetry may contain, and reliability sets the objectives alerts reflect.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review, and check the current NIST revision when citing.

- [T2 — Google SRE books, including original book, workbook and 2026 second edition](https://sre.google/books/)
- [T21 — OpenTelemetry specification and documentation](https://opentelemetry.io/docs/)
- [T52 — NIST SP 800-61 Rev. 3, incident response recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [T53 — Google SRE Workbook, Incident Response](https://sre.google/workbook/incident-response/)
