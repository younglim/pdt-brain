---
council: tech
domain: data-engineering-and-integrity
title: "Data engineering and integrity"
summary: "Build trustworthy data pipelines and storage with defined ownership, quality, schema evolution, lineage, replay and lifecycle controls."
keywords: ["data pipeline", "schema", "data contract", "lineage", "ETL", "ELT", "quality", "consistency", "transaction", "backfill", "deduplication", "ownership"]
use_when: ["Design analytics pipeline", "fix data quality", "plan schema migration", "trace data lineage"]
related: ["./03-privacy-and-data.md", "./01-architecture-and-system-design.md", "./05-reliability-and-performance.md", "../product/05-metrics-and-experimentation.md", "../design/07-trust-privacy-and-ai-ux.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Data engineering and integrity

> **Summary:** Data engineering and integrity builds pipelines and stores whose data can be trusted: each dataset has an owner, a schema, quality checks, lineage, safe replay and a lifecycle. The main decision it supports is when data is good enough to publish, and what happens when it is wrong, late or duplicated.

## Why this matters

Data engineering and integrity decides whether the numbers people use to make decisions are right. Reports, experiments and models all inherit the quality of the data under them, and defects tend to be found by users of the report rather than by the pipeline.

Two patterns recur. **Schema drift** lets a producer change a field without telling consumers, so downstream jobs break or, worse, quietly compute wrong values. The **exactly-once assumption** treats retries and replays as if they never duplicate records, so totals inflate. Affected groups include analysts and decision-makers, the product teams who run experiments on the data and the people whose records are held.

In the B2B SaaS example below, duplicate or late events can distort customer analytics. In the public service example, joining application and decision records needs care with identifiers and deletion. Defining ownership and checks early costs design effort. Correcting published figures costs trust.

## Core principles

### Map sources, transformations and consumers

Trace each dataset from source through transformations and storage to its consumers, with lineage that records where a value came from and which version of the logic produced it. Assign an owner who fixes defects. Define the schema and a contract between producer and consumer, covering field meaning, types, allowed nulls and change rules. Decide what consistency and transaction guarantees are required (see `./01-architecture-and-system-design.md`).

### Handle time, duplicates and replays

Separate event time, when something happened, from processing time, when the system saw it. Decide how late arrivals are handled and when a window closes. Assume at-least-once delivery and make writes idempotent with deduplication keys, so retries and backfills do not double count. Plan backfills as dry runs followed by reconciliation against source totals and an audit record, and make sure replays cannot overwrite good records.

### Define meaning explicitly

Missing is not zero: define null semantics and validation rules. Publish shared definitions for metrics and denominators, and version them, so that two reports do not disagree because of hidden differences (see `../product/05-metrics-and-experimentation.md`). Dimensional modelling, as in Kimball's approach, is one way to organise analytical data around facts and dimensions.

### Check quality before publication

Set quality and freshness thresholds with an owner, and run checks before data is published, such as uniqueness, referential integrity, value ranges and row count reconciliation. Quarantine invalid records rather than dropping them silently. Test with representative synthetic fixtures and monitor freshness.

### Apply lifecycle rules to derived data

Access, retention and deletion must reach copies and derived datasets, not only the source (see `./03-privacy-and-data.md`). Preserve an audit trail of changes.

## Frameworks and models

- **Designing Data-Intensive Applications (Martin Kleppmann).** A reference on storage, streaming and consistency trade-offs. Failure case: assuming a system provides stronger guarantees than documented.
- **ACID properties (Haerder and Reuter).** Atomicity, consistency, isolation and durability for transactions. Failure case: assuming isolation levels prevent every anomaly.
- **Data contracts.** A practitioner convention for agreeing schema and semantics between producers and consumers. Not a formal standard. Failure case: contracts that are never enforced.
- **OpenLineage.** An open specification for lineage metadata. Failure case: collecting lineage that nobody uses.
- **Dimensional modelling (Ralph Kimball).** A method for analytical data design. Failure case: modelling for a tool rather than for the questions asked.

## Questions to ask

Ownership and meaning:
- Who consumes this field, and what breaks if it changes?
- Who fixes bad data, and how quickly are they told?
- Does a missing value mean zero, unknown or not applicable?
- What denominator is authoritative for this metric?

Time and repetition:
- What happens when the pipeline replays or retries?
- How are delayed or out-of-order events handled?
- Can a replay or backfill be reversed if it goes wrong?

Provenance and lifecycle:
- Where did this value originate, and which transformation produced it?
- Where are derived copies stored, and do they follow deletion rules?
- Which data failure would be caught before publication, and which would reach users?

## Checklist

Contracts and ownership:
- [ ] Version the schema and validate compatibility on change (evidence: schema registry or compatibility check in the pipeline).
- [ ] Assign an owner and a quality objective to each dataset (evidence: dataset catalogue entry).
- [ ] Publish shared semantic definitions for metrics and denominators (evidence: versioned definitions document).
- [ ] Define null semantics and validation rules (evidence: schema documentation and tests).

Correctness:
- [ ] Test idempotent writes and deduplication (evidence: replay test results).
- [ ] Define event time and a late-arrival policy (evidence: documented policy and test with late data).
- [ ] Dry-run, reconcile and audit backfills (evidence: backfill report with source reconciliation).
- [ ] Test with representative synthetic fixtures and monitor freshness (evidence: fixture tests and freshness alerts).

Provenance and lifecycle:
- [ ] Capture source, transformations and versions (evidence: lineage records).
- [ ] Apply retention and deletion across the pipeline, including derived data (evidence: deletion propagation test).

## Common pitfalls and anti-patterns

- **Schema drift** — Producer changes silently break consumers. Correct by versioning schemas and validating compatibility.
- **Exactly-once assumption** — Retries duplicate records. Correct by idempotent writes and deduplication.
- **Late-data blindness** — A window closes before events arrive. Correct by defining event time and a late-arrival policy.
- **Missing lineage** — A metric cannot be traced. Correct by capturing source, transformations and versions.
- **Unowned dataset** — No one resolves defects. Correct by assigning an owner and a quality objective.
- **Backfill corruption** — Historical replay overwrites good records. Correct by dry runs, reconciliation and audit.
- **Null coercion** — Missing and zero are conflated. Correct by defining null semantics.
- **Unbounded retention** — Copies proliferate. Correct by applying retention and deletion across the pipeline.
- **Metric mismatch** — Different definitions give conflicting reports. Correct by publishing shared definitions.
- **Test only production** — Quality is discovered by users. Correct by testing with representative synthetic fixtures.

## Worked example: B2B SaaS

All details are synthetic and illustrative, not observed data.

**Context.** A B2B SaaS product sends usage events to a pipeline that feeds customer-facing analytics. **Observed problem.** Customers report totals that change between days and differ from exports. **Assumptions.** Events are delivered at least once; clients send events late when offline; the event format has changed twice without notice.

**Application.** The team defines versioned event schemas with a unique event identifier, sets a freshness objective and a late-arrival window, quarantines invalid records for review and makes backfills idempotent. It reconciles pipeline totals with source totals before publishing.

**Decision and trade-off.** Before: append every event and count rows. After: deduplicate by event identifier and close windows after a defined delay. The rejected alternative is counting at query time with no deduplication. The trade-off is that figures for the most recent period are provisional until the window closes.

**Verification.** Replay a day of events twice and confirm identical totals, inject late and malformed events in a test run, and compare published totals with source counts. A mismatch beyond an agreed tolerance blocks publication.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service wants to understand how many applications end in a decision and how long that takes. **Observed problem.** Application and decision records sit in different systems and some decisions have no matching application. **Assumptions.** Authorised, pseudonymous keys can link records; analysts do not need names; deletion requests must propagate.

**Application.** The team joins application and decision records using authorised pseudonymous keys, maintains lineage for every derived table, propagates deletion to derived datasets and sets quality thresholds for records with missing outcomes.

**Decision and trade-off.** Before: copy full records into an analytics store. After: keep only the fields analysis needs, under access controls. The rejected alternative is a broad copy for future use. The trade-off is that new analyses may need a change request.

**Verification.** Report the share of applications with no matched outcome against a threshold, test that a deletion request removes the person's records from derived tables, and review access logs on a schedule. Any record that survives deletion in a derived table is a defect.

## Signals you're doing it right

- Schema versions, owners, quality objectives, lineage and a backfill procedure exist and are reviewed by data and engineering leads.
- The team can answer "What denominator is authoritative?" and "Which data failure is caught before publication?" with documented rules and checks.
- A reviewer can show where **Unbounded retention** would be caught, for example in a deletion propagation test.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/05-metrics-and-experimentation.md`):** version metric definitions, denominators and freshness expectations. Tension to record: speed of insight against verified data.
- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** ensure data reuse and deletion match what users were told and the controls they were given.
- **Tech (`./03-privacy-and-data.md`):** privacy owns the purpose, basis and retention rules that pipelines must implement.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T39 — Martin Kleppmann, Designing Data-Intensive Applications (author resource)](https://dataintensive.net/)
- [T50 — OpenLineage specification](https://openlineage.io/docs/spec/)
- [T51 — Kimball Group, dimensional modelling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/)
