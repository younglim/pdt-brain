---
council: tech
domain: security
title: "Security"
summary: "Identify trust boundaries and realistic abuse cases, then implement layered, verifiable safeguards for applications and operational systems."
keywords: ["STRIDE", "threat model", "OWASP", "ASVS", "authentication", "authorisation", "least privilege", "SSRF", "injection", "secrets", "secure defaults", "access control"]
use_when: ["Review security of feature", "threat model app", "secure auth flow", "investigate security risk"]
related: ["./01-architecture-and-system-design.md", "./03-privacy-and-data.md", "./08-supply-chain-and-release.md", "./04-ai-and-llm-engineering.md", "../product/07-stakeholders-and-ethics.md", "../design/07-trust-privacy-and-ai-ux.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Security

> **Summary:** Security identifies trust boundaries and realistic abuse cases, then applies layered safeguards that can be verified by test. The main decision it supports is which controls a feature needs before release and what evidence shows they work, including who accepts any residual risk.

## Why this matters

Security decides what an attacker, or a well-meaning but mistaken user, can make a system do. Controls added after release are harder to place correctly and leave a window of exposure. Checking early is cheaper than responding to an incident.

Two patterns cause many avoidable failures. **Authentication treated as authorisation** assumes a signed-in user is allowed to do anything they can reach. **Trusting the client** relies on checks in the browser or app, which an attacker can bypass. Affected groups include customers whose data is exposed, support and operations teams who respond, and the organisation that carries legal and reputational risk.

In the B2B dashboard example below, one tenant could read another's reports if only the interface hides the link. In the URL preview tool example, a user-supplied address can make the server reach internal services. Preventing these costs design time and tests. Remediation after exposure costs investigation, disclosure and trust.

## Core principles

### Start from assets, actors and boundaries

Map assets, actors, data flows and trust boundaries, then use STRIDE (spoofing, tampering, repudiation, information disclosure, denial of service, elevation of privilege) as a prompt for what could go wrong at each boundary. Rank by realistic abuse and impact, and decide the response: mitigate, transfer, avoid or accept with a named owner.

### Awareness lists are not verification

The OWASP Top 10:2025 raises awareness of common web application risks. The OWASP Application Security Verification Standard (ASVS) lists requirements that can be verified. Use the first to prompt discussion and the second to define evidence. Risk numbering changes between editions, so cite the edition.

### Enforce the basics on the server

- **Authorisation:** check every request, per object and per action, on the server. Deny by default and apply least privilege.
- **Authentication and sessions:** use established mechanisms and secure session handling rather than custom schemes.
- **Input and output:** validate input, parameterise queries and encode output for its context so untrusted data is not interpreted as code.
- **Secrets:** keep credentials out of source and logs, rotate exposed ones and use scoped, short-lived credentials where possible.
- **Safe defaults and rate limits:** limit abuse of expensive or sensitive operations.

### Defend against server-side reach and path escape

For features that fetch user-supplied URLs, apply an outbound allow policy, resolve and validate destinations including redirects, and limit time and size, to reduce server-side request forgery (SSRF). For file paths, resolve paths and confirm they stay inside the permitted directory, rather than judging by the path's shape.

### Handle failure and tenancy deliberately

Fail closed when an authorisation dependency is unavailable, return safe errors, and redact sensitive values from logs. In multi-tenant systems, scope queries by tenant and test cross-tenant access. Write negative tests that show a mitigation works. Link supply chain concerns to `./08-supply-chain-and-release.md` and model-specific risks to `./04-ai-and-llm-engineering.md`.

## Frameworks and models

- **STRIDE (Microsoft).** Supports enumerating threats per component and boundary. Inspect the data flow diagram and the threat list with owners. Failure case: a one-off workshop with no follow-up tests.
- **OWASP Top 10:2025.** Awareness baseline for web application risks. Not a verification standard. Failure case: treating compliance with the list as secure.
- **OWASP ASVS and Cheat Sheet Series.** Verifiable requirements and practical guidance. Inspect the mapping from requirement to test. Failure case: adopting the highest level without scoping.
- **Least privilege (Saltzer and Schroeder).** Classic design principle for limiting access. Failure case: broad service roles kept for convenience.
- **NIST SSDF (SP 800-218).** A secure development practices framework; version 1.1 is final and a later revision was listed as draft, so verify status when citing.

## Questions to ask

Access and tenancy:
- Can a valid user access another tenant's or user's data by changing an identifier?
- Which checks run only in the user interface?
- What happens when the authorisation service is unavailable?
- What happens when no explicit permission exists?

Input and reach:
- Where is untrusted input interpreted, as a query, command, template or path?
- What can the server reach that the user cannot?
- Can input escape the allowed directory?

Secrets, logs and evidence:
- Where can credentials appear, including logs and error messages?
- What data is written to logs, and who can read them?
- What test demonstrates that this mitigation works?

## Checklist

Access control:
- [ ] Test per-object and per-action authorisation, including cross-tenant cases (evidence: automated negative tests).
- [ ] Enforce policy on the server for every request (evidence: code review and test results).
- [ ] Verify deny-by-default and least privilege for roles and service accounts (evidence: permission review).

Input and reach:
- [ ] Use parameterised queries and contextual encoding (evidence: static analysis and review).
- [ ] Enforce an egress policy and validate resolved destinations and redirects (evidence: tests against blocked addresses in a controlled environment).
- [ ] Use safe path resolution and confinement (evidence: traversal tests).

Operations and assurance:
- [ ] Scan the repository and logs for secrets and rotate exposed ones (evidence: scan report and rotation record).
- [ ] Test fail-closed handling and safe error messages (evidence: failure injection results).
- [ ] Review log redaction and log access (evidence: sample log review).
- [ ] Map risks to ASVS requirements and the evidence for each (evidence: verification matrix with owner and date).

## Common pitfalls and anti-patterns

- **Authn equals authz** — Identity is mistaken for permission. Correct by checking per object and action on the server.
- **Trust client** — Client-side checks are bypassed. Correct by enforcing policy server-side.
- **Injection** — Untrusted data is interpreted as code. Correct by parameterising and encoding.
- **SSRF** — User URLs reach internal services. Correct by egress policy and validated destinations.
- **Path traversal** — Untrusted paths escape the boundary. Correct by resolving and confining paths.
- **Secret sprawl** — Credentials are embedded or logged. Correct by scanning, rotating and scoping.
- **Default allow** — A missing rule grants access. Correct by denying by default.
- **Unsafe exceptions** — Failures expose data or bypass controls. Correct by failing closed with safe errors.
- **Logging leakage** — Sensitive values enter diagnostics. Correct by redaction and restricted access.
- **Checklist security** — An awareness list is mistaken for verification. Correct by mapping to verifiable requirements and tests.

## Worked example: B2B dashboard

All details are synthetic and illustrative, not observed data.

**Context.** A multi-tenant dashboard serves reports to many customer organisations. **Observed problem.** A review finds that report identifiers are sequential and the API checks sign-in but not tenant. **Assumptions.** Tenants must never see each other's data; reports are fetched by identifier; audit logs exist.

**Application.** The team models cross-tenant report access as an information disclosure threat. It enforces server-side object checks, scopes every query by tenant, and logs denied attempts as audit events. It writes tests for a user in tenant A requesting tenant B's report.

**Decision and trade-off.** Before: rely on hiding other tenants' links in the interface. After: enforce tenant checks in the data access layer. The rejected alternative is obscuring identifiers only, which does not control access. The trade-off is some added query complexity and test maintenance.

**Verification.** Run the cross-tenant negative tests in the release pipeline and review denied-access audit events. Any successful cross-tenant read is a release blocker. Residual risk and owner are recorded.

## Worked example: Developer URL-preview tool

All details are synthetic and illustrative, not observed data.

**Context.** A developer tool fetches a user-supplied URL to show a preview. **Observed problem.** The fetcher runs inside the private network and follows redirects. **Assumptions.** Internal services are reachable from the fetcher; some users will try internal addresses.

**Application.** The team treats the URL as untrusted. It restricts outbound destinations, resolves the host and validates the resulting address after each redirect, and limits response time and size. Tests use a controlled environment with stand-in internal endpoints.

**Decision and trade-off.** Before: fetch any URL the user supplies. After: allow only public destinations with validated redirects and run the fetcher in an isolated network segment. The rejected alternative is a string-based block list, which is easy to bypass. The trade-off is that some legitimate private-network previews no longer work.

**Verification.** Confirm blocked internal and loopback destinations, redirect chains to blocked hosts, and oversize responses all fail safely. Track blocked attempts as a signal.

## Signals you're doing it right

- A verification matrix links risks to ASVS requirements, tests and owners, and is reviewed by engineering and security.
- The team can answer "What data is written to logs?" and "What test demonstrates mitigation?" with evidence.
- A reviewer can show where **Unsafe exceptions** would be caught, for example in fail-closed tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/07-stakeholders-and-ethics.md`):** name a risk owner and approval thresholds rather than treating mitigation as a product trade-off. Tension to record: delivery pressure against risk acceptance.
- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** align access and consent experience with enforced authorisation. Usability cannot override isolation.
- **Tech (`./03-privacy-and-data.md`, `./08-supply-chain-and-release.md`):** privacy and supply chain have their own owners.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T9 — Microsoft, STRIDE threat modelling](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)
- [T10 — OWASP Top 10:2025](https://top10.owasp.org/)
- [T11 — OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [T12 — NIST SSDF SP 800-218 v1.1 (final)](https://csrc.nist.gov/pubs/sp/800/218/final)
- [T13 — OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
