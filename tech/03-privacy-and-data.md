---
council: tech
domain: privacy-and-data
title: "Privacy and data protection"
summary: "Map personal data across its lifecycle, justify purpose and collection, choose appropriate access, retention and deletion controls, and identify jurisdiction-specific obligations without generalising law."
keywords: ["privacy", "PII", "personal data", "purpose limitation", "data minimisation", "retention", "pseudonymisation", "anonymisation", "DPIA", "telemetry", "consent", "data lifecycle"]
use_when: ["Review telemetry collection", "design retention", "assess personal data", "prepare privacy impact assessment"]
related: ["../product/07-stakeholders-and-ethics.md", "../design/07-trust-privacy-and-ai-ux.md", "../product/05-metrics-and-experimentation.md", "./02-security.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Privacy and data protection

> **Summary:** Privacy and data protection maps personal data across its lifecycle and justifies what is collected, who can see it and how long it is kept. The main decision it supports is which data a feature may collect and retain, with jurisdiction-specific obligations identified rather than assumed. It is engineering guidance, not legal advice.

## Why this matters

Privacy and data protection decides what a system knows about people and what it can be made to reveal. Data that is never collected cannot leak, so the cheapest control is often omission. Collection, retention and sharing choices made casually become hard to unwind once data is spread across logs, backups and processors.

Two patterns recur. **Collect everything** gathers data speculatively, which increases exposure without a stated purpose. **Pseudonym equals anonymous** assumes that replacing a name with an identifier removes identifiability, although anyone holding the linking key or other data can often re-identify people. Affected groups include the people whose data is held, staff who handle it, and the organisation that carries legal and trust risk.

In the fitness app example below, raw location history reveals homes and routines. In the internal tool example, employee names and emails in telemetry may be wider than the purpose needs. Reviewing early costs a short assessment. Retrofitting deletion across copies and processors costs far more.

## Core principles

### Map the data lifecycle

Trace each data item through collection, processing, sharing, storage, logs, backups and deletion. Identify who acts as controller or processor where those roles apply, and who receives the data, in which regions and under which contracts. Data also persists in places teams forget: analytics tools, caches, error reports and exports.

### Separate identifiable, pseudonymous and anonymous data

Identifiable data points to a person. Pseudonymous data replaces identifiers but remains linkable, so it is still personal data under many regimes. Anonymous data cannot reasonably be linked back, which is a high bar and should be assessed for re-identification and linkage risk. Keep internal sensitivity labels separate from legal definitions of personal data. A label such as "internal" does not answer a legal question.

### Justify purpose and necessity per field

For each field, state the purpose, why it is necessary and the applicable basis. Consent is one basis among others where laws provide several, and it is not universally required or sufficient. Where a law applies, identify the jurisdiction and obtain qualified review for high-risk processing.

### Treat law as jurisdiction-specific

The EU GDPR and Singapore's PDPA are examples of regimes that differ in scope, terms and obligations; do not treat them as interchangeable. Use official texts and regulator guidance, and ask qualified counsel where the answer affects a decision.

### Control retention, access and deletion

Set retention for each store, including logs and backups, and test that deletion propagates and backups expire. Limit access by role and audit it. Assess high-risk processing before release, for example with a data protection impact assessment (DPIA) where one is required or advisable, not after launch.

## Frameworks and models

- **Privacy by design (Ann Cavoukian).** Seven foundational principles for building privacy in proactively. Supports early design choices. Failure case: citing the principles without changing data flows.
- **GDPR principles (EU).** Official legal text including lawfulness, purpose limitation, data minimisation, storage limitation and accountability. Applies where its scope is met. Failure case: assuming it applies, or does not apply, without analysis.
- **Singapore PDPA (PDPC).** Official law and regulator guidance for organisations in scope. Failure case: copying GDPR terms onto it.
- **NIST Privacy Framework.** A voluntary risk management framework; check current published version when citing. Failure case: using it as a compliance certificate.
- **DPIA guidance (UK ICO).** Jurisdiction-specific practical guidance on assessing high-risk processing, useful as a method example. Failure case: running it after release.

## Questions to ask

Necessity and purpose:
- What data can be omitted without defeating the purpose?
- Does collection still match the stated purpose, or has it crept?
- Who actually needs raw identifiers, and who needs only aggregates?

Identifiability and law:
- Who holds the linking key, and what other data could be combined with it?
- What is the actual legal basis, and which jurisdictions apply?
- Which classification scheme applies, and is it distinct from the legal definition?
- What risk needs review by a qualified person?

Lifecycle:
- When is the data deleted, and where else does it persist?
- Who receives the data, in which region and under which contract?

## Checklist

Purpose and minimisation:
- [ ] Document purpose and necessity per field (evidence: data inventory with a purpose column).
- [ ] Assess re-identification and linkage risk for pseudonymous data (evidence: documented assessment).
- [ ] Review schema changes against notices and purpose (evidence: change review record).

Law and risk:
- [ ] Identify applicable jurisdiction and lawful basis with qualified input (evidence: legal or privacy review note).
- [ ] Record separate policy classification and privacy assessment (evidence: both recorded for each dataset).
- [ ] Assess high-risk processing before release (evidence: completed assessment prior to launch).

Lifecycle and access:
- [ ] Set retention per store, including logs and backups (evidence: retention schedule).
- [ ] Test deletion propagation and backup expiry (evidence: test run with results).
- [ ] Inventory recipients, regions and contracts (evidence: processor register).
- [ ] Apply role controls and audit access to identifiers (evidence: access review).

## Common pitfalls and anti-patterns

- **Collect everything** — Speculative collection increases exposure. Correct by documenting purpose and necessity per field.
- **Pseudonym equals anonymous** — Linkable identifiers still identify. Correct by assessing re-identification risk.
- **Consent universalism** — Consent is assumed to be the only or a sufficient basis. Correct by identifying the lawful basis for the jurisdiction.
- **Retention forever** — Data outlives its purpose. Correct by setting retention per store.
- **Deletion fiction** — Copies and processors retain data. Correct by testing deletion and backup expiry.
- **Unmapped transfer** — External processors receive data unexpectedly. Correct by inventorying recipients and regions.
- **Telemetry creep** — New fields exceed the original purpose. Correct by reviewing schema changes and notices.
- **Broad access** — Operators can see unnecessary identifiers. Correct by role controls and audits.
- **Classification conflation** — Legal personal data and security labels are confused. Correct by recording both separately.
- **DPIA after launch** — Risk review arrives too late. Correct by assessing before release.

## Worked example: Fitness app

All details are synthetic and illustrative, not observed data.

**Context.** A fitness app stores each run's GPS trace on its servers to draw maps and compute statistics. **Observed problem.** The raw traces reveal home and work locations and are kept indefinitely. **Assumptions.** Most features need only summaries; some users want to share routes; the app serves users in more than one jurisdiction.

**Application.** The team replaces raw GPS history with route summaries computed on the device where feasible, makes sharing optional and off by default, sets a retention period, defines deletion on account closure and lists third parties with access. It tests withdrawal of sharing.

**Decision and trade-off.** Before: upload and retain every trace. After: keep summaries by default and upload raw traces only for opted-in sharing. The rejected alternative is keeping all traces for possible future analytics, which has no stated purpose. The trade-off is less data for future analysis and more on-device work.

**Verification.** Check that no raw traces are stored for default users, test that withdrawal removes shared routes and that deletion removes copies in backups after the stated period. Any raw trace found for a non-opted-in user is a defect.

## Worked example: Internal enterprise tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal tool logs usage events with employee name and email. **Observed problem.** Analysts and engineers can see identities although most analyses need only counts by team. **Assumptions.** Local policy classifies the data; employees are told about monitoring; the legal position varies by country.

**Application.** The team assesses whether names and emails are necessary, separates identifiers from usage events, restricts access to the identifier table, and sets retention. It confirms the applicable legal and policy classification with the data owner instead of assuming it.

**Decision and trade-off.** Before: identity on every event. After: events keyed by a pseudonymous identifier, with the linking table held separately under tighter access. The rejected alternative is removing all identifiers, which would block legitimate support lookups. The trade-off is more complexity and a gated process for identity lookups. This still counts as personal data because the key exists.

**Verification.** Test that analyst roles cannot query the linking table, review access logs sampled monthly and verify retention deletion runs. Where a specific, authorised programme requires named attribution, the legal and policy basis must be recorded by the owner rather than decided by engineering.

## Signals you're doing it right

- A data inventory records purpose, necessity, retention and recipients per field, reviewed by engineering and a privacy owner.
- The team can answer "Which classification scheme applies?" and "What risk needs qualified review?" with a named reviewer and record.
- A reviewer can show where **Broad access** would be caught, for example through access reviews and role tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/05-metrics-and-experimentation.md`, `../product/07-stakeholders-and-ethics.md`):** justify each measurement field, its purpose and retention, and route legal questions to a qualified reviewer. Tension to record: measurement depth against data minimisation.
- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** communicate actual data handling and user choices accurately. A notice cannot substitute for controls.
- **Tech (`./02-security.md`):** security owns the safeguards protecting the data.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; legal texts and regulator guidance change, so re-check availability, edition and claims during subject review. This is not legal advice.

- [T5 — Ann Cavoukian, Privacy by Design; Ontario IPC resource hub](https://www.ipc.on.ca/en/privacy-organizations/privacy-by-design)
- [T14 — EU GDPR, official legal text](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [T15 — Singapore PDPC, Personal Data Protection Act](https://www.pdpc.gov.sg/overview-of-pdpa/the-legislation/personal-data-protection-act)
- [T16 — NIST Privacy Framework (check current final status)](https://www.nist.gov/privacy-framework)
- [T17 — UK ICO, DPIAs (jurisdiction-specific)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/)
