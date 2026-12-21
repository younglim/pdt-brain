---
council: tech
domain: api-design-and-integration
title: "API design and integration"
summary: "Design stable, secure contracts for clients and integrations, with explicit failure semantics, compatibility, limits and idempotency."
keywords: ["API", "REST", "OpenAPI", "HTTP", "contract", "versioning", "pagination", "idempotency", "webhook", "rate limit", "error schema", "compatibility"]
use_when: ["Design API", "review webhook", "plan API versioning", "integrate external service"]
related: ["./01-architecture-and-system-design.md", "./02-security.md", "./06-testing-and-quality.md", "../product/04-requirements-and-specs.md", "../product/10-segments-and-market-expansion.md", "../design/04-interaction-and-information-architecture.md", "../design/05-content-and-ux-writing.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# API design and integration

> **Summary:** API design and integration defines the contract between a system and its clients: resources, errors, limits, retries, security and how the contract changes over time. The main decision it supports is what the team promises to clients and how it keeps that promise while the system behind it evolves.

## Why this matters

API design and integration decides how much of a system's internals clients depend on and how safely both sides can change. A public contract is hard to withdraw, because other teams and customers build on it, often without the provider knowing.

Two patterns recur. A **leaky model** exposes the database schema as the public contract, so storage changes break clients. An **ambiguous retry** leaves clients unsure whether repeating a request duplicates a side effect, so they either risk double actions or give up. Affected groups include integrating developers, support teams who handle breakages and the provider's own engineers who cannot change what clients rely on.

In the marketplace example below, a repeated order request can create two orders. In the developer tool example, an unannounced breaking change breaks customers' builds. Designing the contract carefully costs review time. Breaking clients costs trust and migration work.

## Core principles

### Define resources, semantics and errors

Model resources in terms clients understand, not tables, and review the resource model independently of storage. Use HTTP methods and status codes as defined in HTTP Semantics (RFC 9110) so clients and intermediaries behave predictably. Return errors in a consistent, machine-readable schema, such as problem details (RFC 9457), so clients can tell retryable from permanent failures. Document the API with an OpenAPI description and working examples, and check that a sample request actually works.

### Specify the behaviour that causes incidents

State pagination and a maximum page size, quotas and what clients should do when throttled. Define idempotency: clients send a key so a repeated request has the same effect once. Say how concurrent updates are handled, for example with conditional requests. For webhooks, sign payloads, protect against replay, and document that events can be duplicated or arrive out of order, so consumers must handle both.

### Secure the contract

Authenticate callers and authorise each action with minimal scopes, enforced against the specific resource (see `./02-security.md`). Follow current OAuth security best practice (RFC 9700). Scope inflation, where an integration receives more privilege than it needs, widens the damage of any leak.

### Manage compatibility and change

Adding optional fields is usually compatible; removing or changing the meaning of fields is not. Publish a compatibility and deprecation policy with notice periods and migration guidance, and use consumer contract tests to find who depends on what before a breaking change (see `./06-testing-and-quality.md`). Test duplicates, ordering, invalid input, rate limiting and integration failures.

### Make failure usable for people

Turn status and error semantics into messages developers and users can act on (see `../design/05-content-and-ux-writing.md`).

## Frameworks and models

- **REST (Roy Fielding).** An architectural style described in a doctoral dissertation. Many APIs called REST follow only parts of it. Failure case: labelling an API REST without applying its constraints.
- **HTTP semantics (IETF RFC 9110).** The standard for methods, status codes and caching. Failure case: using POST for everything and ignoring status codes.
- **OpenAPI.** A specification for describing HTTP APIs. Pin the version used. Failure case: a description that diverges from the implementation.
- **Problem details (IETF RFC 9457).** A standard format for HTTP API errors. Failure case: adopting the format but returning vague titles.
- **OAuth 2.0 security best current practice (IETF RFC 9700).** Current guidance on securing OAuth deployments. Failure case: using outdated flows.

## Questions to ask

Contract and compatibility:
- Can storage change without breaking clients?
- Which clients depend on today's behaviour, and how do we know?
- Can the sample request in the documentation actually work?

Failure and limits:
- Can a client safely retry this request, and how does it know?
- Can a client distinguish retryable errors from permanent ones?
- What is the worst-case response size?
- How should a client handle throttling, and does the response tell it?

Events and access:
- How is the authenticity of an event established?
- What if events arrive out of order or more than once?
- Which permission is actually necessary for this action?

## Checklist

Design:
- [ ] Review the resource model independently of storage (evidence: review notes by someone outside the owning team).
- [ ] Define status codes and a consistent error schema (evidence: error catalogue in the OpenAPI description).
- [ ] Set pagination and a maximum page size (evidence: documented limits and tests).
- [ ] Validate the contract against tests or generate tests from it (evidence: contract test results in the pipeline).

Behaviour:
- [ ] Specify idempotency semantics and test replay (evidence: duplicate-request tests).
- [ ] Document quotas and retry guidance (evidence: documentation with rate limit headers explained).
- [ ] Document duplicate and ordering guarantees for events (evidence: webhook documentation).
- [ ] Verify signature and replay protection for webhooks (evidence: negative tests with forged and replayed events).

Security and change:
- [ ] Define minimal scopes and enforce resource-level access (evidence: scope list and authorisation tests).
- [ ] Run compatibility checks and keep a migration plan (evidence: diff report and deprecation notice).

## Common pitfalls and anti-patterns

- **Leaky model** — The database schema becomes the public contract. Correct by reviewing the resource model independently.
- **Ambiguous retry** — A repeated request duplicates a side effect. Correct by specifying idempotency and testing replay.
- **Unbounded list** — Large responses exhaust resources. Correct by setting pagination and a maximum page size.
- **Error inconsistency** — Clients cannot recover reliably. Correct by defining status codes and an error schema.
- **Breaking silently** — Existing clients fail. Correct by running compatibility checks and a migration plan.
- **Rate-limit mystery** — Clients cannot pace requests. Correct by documenting quotas and retry guidance.
- **Unsigned webhook** — Events can be forged. Correct by verifying signatures and replay protection.
- **Auth scope inflation** — An integration receives excess privilege. Correct by defining minimal scopes.
- **Event order assumption** — Consumers depend on perfect delivery. Correct by documenting duplicate and order guarantees.
- **Docs drift** — Examples contradict the implementation. Correct by validating the contract against tests.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace exposes an API for partners to create orders and receive status updates. **Observed problem.** Network timeouts lead partners to retry order creation, and some orders are duplicated. Partners also poll large order lists. **Assumptions.** Partners can generate unique keys; events are delivered at least once; the provider can sign webhook payloads.

**Application.** Order creation accepts a client idempotency key and returns the original result for repeated requests. Responses use explicit status values, lists use cursor pagination with a maximum page size, and webhook deliveries are signed with a timestamp so replays can be rejected. The team tests retries and duplicate events.

**Decision and trade-off.** Before: create an order on every request and let partners poll. After: idempotent creation, pagination and signed webhooks. The rejected alternative is deduplicating by matching order contents, which can wrongly merge genuine orders. The trade-off is key storage and partner effort to adopt keys.

**Verification.** Send the same creation request repeatedly and confirm one order, replay a webhook and confirm it is rejected or ignored, and track duplicate order incidents as a guardrail. A duplicate order from a repeated keyed request blocks release.

## Worked example: Developer tool

All details are synthetic and illustrative, not observed data.

**Context.** A developer tool offers an API used in customers' automation. **Observed problem.** Errors differ between endpoints, limits are undocumented and a field rename broke several customers. **Assumptions.** Consumers can supply contract tests; the team can announce deprecations; examples must stay current.

**Application.** The team publishes an OpenAPI contract with consistent problem-detail errors, examples, rate limits and a deprecation policy. It runs consumer contract tests before any breaking change and validates examples against the implementation in the pipeline.

**Decision and trade-off.** Before: change fields when convenient. After: additive changes by default and a notice period for breaking ones. The rejected alternative is an immediate rename with a changelog entry. The trade-off is supporting old and new fields for a time.

**Verification.** Run the consumer contract tests against the proposed change, check that all documented examples execute, and track support tickets about errors and breakages. A failing consumer contract blocks a breaking release until the migration plan is agreed.

## Signals you're doing it right

- An OpenAPI contract, consumer contract tests, an error catalogue and a deprecation policy exist and are reviewed by engineering and developer relations.
- The team can answer "What if events arrive out of order?" and "Can the sample request actually work?" with tests.
- A reviewer can show where **Auth scope inflation** would be caught, for example in a scope review and authorisation tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`, `../product/10-segments-and-market-expansion.md`):** agree the contract, integration needs and compatibility commitments. Tension to record: promise of stability against speed of change.
- **Design (`../design/04-interaction-and-information-architecture.md`, `../design/05-content-and-ux-writing.md`):** turn status and error semantics into recoverable experiences for users and developers.
- **Tech (`./02-security.md`, `./06-testing-and-quality.md`):** access control and contract testing are shared concerns.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review, and pin the OpenAPI version when citing.

- [T45 — Roy Fielding, Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm)
- [T46 — IETF RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [T47 — OpenAPI Initiative, specifications (pin version at authoring)](https://spec.openapis.org/oas/latest.html)
- [T48 — IETF RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [T49 — IETF RFC 9700, Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
