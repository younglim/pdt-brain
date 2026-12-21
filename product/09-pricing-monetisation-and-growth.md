---
council: product
domain: pricing-monetisation-and-growth
title: "Pricing, monetisation and growth"
summary: "Choose sustainable value exchange and acquisition/retention mechanisms without manipulative conversion tactics; distinguish commercial revenue from mission-oriented cost-effectiveness."
keywords: ["pricing", "monetisation", "growth", "freemium", "trial", "conversion", "retention", "unit economics", "CAC", "LTV", "churn", "packaging"]
use_when: ["Design pricing", "evaluate freemium", "improve growth sustainably", "assess unit economics"]
related: ["./02-strategy-and-vision.md", "./05-metrics-and-experimentation.md", "../design/07-trust-privacy-and-ai-ux.md", "../tech/13-cost-and-finops.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Pricing, monetisation and growth

> **Summary:** Pricing, monetisation and growth decides how a product exchanges value for money or other support, and how it acquires and keeps users sustainably. The main decision it supports is a price and growth approach that users can understand and that covers cost, without manipulative tactics. For public or mission-led services, it covers cost-effectiveness rather than revenue.

## Why this matters

Pricing, monetisation and growth decides whether a product can sustain itself and whether users feel fairly treated. A price that ignores user value leaves money or users behind, and growth bought with misleading tactics produces churn, complaints and reputational harm.

Two patterns recur. **Vanity acquisition** celebrates sign-ups that never activate, so cost rises with no value. A **free-tier trap** gives away usage whose marginal cost exceeds what the paying users fund. Affected groups include users who face surprise charges or are priced out, finance and engineering teams who carry the cost, and support teams who handle disputes.

In the B2B SaaS example below, seat pricing can discourage collaboration, while usage pricing can make bills unpredictable. In the public-sector example, revenue is the wrong measure altogether. Modelling this early costs analysis time. Changing prices after customers have committed costs trust.

## Core principles

### Choose a pricing logic deliberately

Value-based pricing sets price from the value customers receive, cost-plus adds a margin to cost and competitor-based pricing follows the market. Each answers a different question and they are best used together: cost sets the floor, competitors set context and value sets the ceiling. Test willingness to pay with transparent research and with behaviour, because stated price intentions often overstate purchase. The Van Westendorp price sensitivity meter asks four price questions to find an acceptable range, but it is a survey method and its results are not a forecast of sales.

### Model unit economics with ranges

Customer acquisition cost (CAC) is the cost to win a customer, and lifetime value (LTV) estimates the margin a customer yields over their life. Hypothetical example: if CAC is 300 per account and contribution margin is 50 per month with a payback of 6 months, the account only pays back if retention exceeds 6 months. Model by cohort and channel, use ranges instead of single figures and test how sensitive LTV is to churn, since small changes in churn move LTV a lot. Do not extrapolate unstable early churn indefinitely.

### Distinguish packaging and usage

Seat, usage and tiered pricing create different incentives. Seat pricing can discourage adding collaborators. Usage pricing aligns with cost but makes bills hard to predict. Model the cost of a free tier per active account and set usage caps so cost cannot outrun funding (see `../tech/13-cost-and-finops.md`).

### Keep growth honest

Compare activation, expansion and churn with indicators of user value. Show the full price and renewal terms before commitment, make cancellation as easy as sign-up and measure voluntary retention, meaning people who stay by choice. Add guardrails for harm, abuse and quality, and test consent and disclosure without coercion (see `../design/07-trust-privacy-and-ai-ux.md`).

### Adapt for non-commercial missions

When no fee is charged, measure cost per successful outcome and equitable access instead of revenue. Be explicit about who might be priced out in any model.

## Frameworks and models

- **Value-based pricing (Nagle and colleagues).** Supports setting price from customer value. Assumes the team can estimate value by segment. Failure case: guessing value without customer evidence.
- **Van Westendorp price sensitivity meter.** A survey technique for an acceptable price range. Locate the original source before quoting. Failure case: treating survey answers as purchase behaviour.
- **AARRR (Dave McClure).** A funnel lens covering acquisition, activation, retention, referral and revenue. Practitioner convention. Failure case: optimising one stage and harming later ones.
- **Unit economics (FinOps Foundation).** A complementary operational lens on cost per unit of value. Failure case: reporting averages that hide heavy users.

## Questions to ask

Value and fairness:
- Which users gain durable value, and would they stay by choice?
- Who is priced out, and does that match our intent?
- Can a user predict their total cost before committing?
- Is monetisation appropriate at all for this service?

Economics:
- What usage becomes unsustainable, and what caps it?
- How sensitive is LTV to churn, and how stable is the churn data?
- Which acquisition channel pays back, and for which cohort?
- What happens to cost and quality if growth doubles?

Evidence:
- What willingness-to-pay evidence is behavioural rather than stated?

## Checklist

Measurement:
- [ ] Track cohort activation and retention (evidence: cohort tables by acquisition month).
- [ ] Allocate acquisition cost by channel and cohort (evidence: CAC by channel with method).
- [ ] Use ranges and observed cohorts in LTV models (evidence: model with sensitivity to churn).
- [ ] Model cost per active account and usage caps (evidence: cost model reviewed with engineering).

Fair practice:
- [ ] Display full price and renewal terms before commitment (evidence: purchase flow review).
- [ ] Test easy cancellation and measure voluntary retention (evidence: cancellation flow test and retention data).
- [ ] Add harm and quality guardrails to growth targets (evidence: guardrail metrics beside growth metrics).

Evidence and mission:
- [ ] Validate price with ethical real-world behaviour as well as surveys (evidence: pilot or offer test results).
- [ ] Test packaging against the needs of each segment, with transparent comparison (evidence: plan comparison test).
- [ ] Define public value and cost-effectiveness separately for non-commercial services (evidence: outcome and cost measures).

## Common pitfalls and anti-patterns

- **Vanity acquisition** — Registrations never activate. Correct by tracking cohort activation and retention.
- **Free-tier trap** — Marginal cost exceeds funding. Correct by modelling cost per active account and setting caps.
- **Price surprise** — Fees appear late. Correct by displaying full price and renewal terms up front.
- **Dark cancellation** — Retention is inflated artificially. Correct by testing easy cancellation and measuring voluntary retention.
- **LTV fiction** — Unstable churn is extrapolated indefinitely. Correct by using ranges and observed cohorts.
- **CAC averaging** — Channels differ materially. Correct by allocating cost by channel and cohort.
- **Pricing survey literalism** — Stated price is treated as purchase. Correct by validating with real behaviour.
- **Growth at any cost** — Abuse or quality declines. Correct by adding harm and quality guardrails.
- **One price fits all** — Value and affordability differ. Correct by testing packaging against segments.
- **Mission mismatch** — A revenue proxy conflicts with service access. Correct by defining public value and cost-effectiveness separately.

## Worked example: B2B SaaS

All figures below are synthetic and illustrative, not observed data.

**Context.** A B2B collaboration product charges per seat. **Observed problem.** Customers limit seats to save money and share logins, which hurts both usage and security. **Assumptions.** The cost to serve rises with activity, not seats; customers want predictable bills; some customers are small teams.

**Application.** The team compares seat-based and usage-based pricing using customer interviews and a cost model, and tests plan comparisons with transparent renewal terms. It avoids penalising collaboration, for example by offering unlimited viewers and pricing the heavy actions.

**Decision and trade-off.** Before: price per seat only. After: a platform fee with an included usage band and clear overage rates. The rejected alternative is pure usage pricing, which made bills unpredictable in interviews. The trade-off is a more complex price page.

**Verification.** Track activation and expansion by cohort, support disputes about bills and renewal outcomes, with a guardrail on involuntary churn. Treat any projected lift as a hypothesis until cohorts mature.

## Worked example: Public-sector digital service

All figures below are synthetic and illustrative, not observed data.

**Context.** A public service has no user fee. **Observed problem.** Leadership asks for conversion-style growth targets that do not fit. **Assumptions.** The goal is that eligible people complete the service; outreach costs money; some groups are harder to reach.

**Application.** The team models cost per successful service completion and equitable adoption across groups, and tests outreach channels rather than revenue optimisation. It reports public value and cost-effectiveness separately.

**Decision and trade-off.** Before: track sign-ups as the success measure. After: track completed outcomes and cost per completion by group. The rejected alternative is a sign-up target, which would favour easy-to-reach groups. The trade-off is slower, less flattering headline numbers.

**Verification.** Compare completion and cost per completion by group across outreach channels, with a guardrail that no group's completion falls below an agreed level. Report observed values only after data exists.

## Signals you're doing it right

- Cohort tables, a cost-to-serve model, a price test record and a cancellation flow review exist and are reviewed by product, finance and design.
- The team can answer "Who is priced out?" and "Is monetisation appropriate at all?" with evidence.
- A reviewer can show where **Growth at any cost** would be caught, for example in guardrail metrics beside growth targets.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** test price disclosure, cancellation and consent without coercion. Tension to record: conversion targets against honest presentation.
- **Tech (`../tech/13-cost-and-finops.md`):** reconcile unit economics with measured cost per successful task and enforce budgets.
- **Product (`./05-metrics-and-experimentation.md`):** run price and packaging tests with proper experiment design.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; the Nagle and Van Westendorp entries point to catalogue or index pages, so locate the original works before quoting. Re-check availability and claims during subject review.

- [P18 — Dave McClure, Startup Metrics for Pirates (AARRR, original talk slides)](https://www.slideshare.net/dmc500hats/startup-metrics-for-pirates-long-version)
- [P24 — Nagle et al., The Strategy and Tactics of Pricing (book/publisher search)](https://www.routledge.com/search?kw=The%20Strategy%20and%20Tactics%20of%20Pricing)
- [P25 — Van Westendorp price sensitivity meter; ESOMAR resource catalogue (locate original 1976 paper before quoting)](https://ana.esomar.org/)
- [T44 — FinOps Foundation Framework](https://www.finops.org/framework/)
