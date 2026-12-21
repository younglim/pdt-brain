---
council: product
domain: segments-and-market-expansion
title: "Segments and market expansion"
summary: "Distinguish buyer, user and beneficiary across B2B, B2C, marketplaces and public services; choose expansion based on local needs and operational readiness rather than market size alone."
keywords: ["B2B", "B2C", "segment", "buyer", "user", "beneficiary", "market expansion", "localisation", "procurement", "marketplace", "adoption", "distribution"]
use_when: ["Compare B2B and B2C requirements", "enter new market", "design enterprise offering", "segment users and buyers"]
related: ["./02-strategy-and-vision.md", "./09-pricing-monetisation-and-growth.md", "../design/10-localisation-and-global-experience.md", "../tech/15-mobile-and-client-engineering.md", "../tech/11-api-design-and-integration.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Segments and market expansion

> **Summary:** Segments and market expansion separates the people who buy, administer, use and benefit from a product, and decides which segment or market to serve next. The main decision it supports is where to expand based on reachable demand, local needs and operational readiness, rather than total market size alone.

## Why this matters

Segments and market expansion decides who the product is really for and where it goes next. The person who pays is often not the person who uses it, and a market that looks large may be unreachable or need things the product cannot yet provide.

Two patterns recur. **Buyer equals user** designs for the purchaser's stated needs and misses the end user's job, so adoption lags after the sale. **TAM optimism** quotes a total addressable market as if it were reachable customers. Affected groups include end users who get tools they did not choose, sales and support teams who face unplanned requirements and customers in new markets who meet a product that does not fit.

In the developer API example below, developers adopt the product but security and procurement decide whether it can be used. In the marketplace example, expanding to a second country before local supply and demand exist wastes effort. Mapping roles and readiness costs research time. Expanding too early costs a failed launch.

## Core principles

### Map the roles around the product

Distinguish the buyer, the administrator, the user and the beneficiary, and note where they differ. B2B products need to satisfy procurement, security and administration as well as users. B2C products depend on direct discovery and trust. Public services must work for everyone eligible, including those who cannot choose. Marketplaces serve two or more sides whose needs can conflict. Record who can say yes, who can say no and who bears the consequences.

### Size what is reachable

Total addressable market describes demand in principle. Estimate the segment you can actually reach with your channels, price and product, and state the assumptions. Assess distribution: how users discover and obtain the product, and which route buyers use to approve it. For marketplaces, look at liquidity, meaning how often a listing finds a taker, and which side constrains it. Judge strategic fit, so a bespoke request from one customer is not mistaken for a repeatable segment (see `./02-strategy-and-vision.md`).

### Expand only on evidence of repeatable value

Crossing the Chasm (Moore) argues that early adopters differ from the mainstream, so success with one group does not guarantee the next. Demonstrate retention and repeatable value before expanding. Set viability gates, such as retention and unit economics, which must hold before more investment.

### Check readiness beyond translation

A new market may need local language and accessibility, payment methods, support hours and time zones, legal and regulatory review by a qualified local adviser, local incident handling, data residency and technical readiness (see `../design/10-localisation-and-global-experience.md` and `../tech/15-mobile-and-client-engineering.md`). Do not assume that obligations from one jurisdiction apply identically in another.

## Frameworks and models

- **Positioning (April Dunford).** Supports choosing who to lead with and which alternatives to compare against. Failure case: positioning for the buyer while the user is unconvinced.
- **Crossing the Chasm (Geoffrey Moore).** A technology adoption model about moving from early adopters to the mainstream. Practitioner framework, not a law. Failure case: treating it as a forecast.
- **Segmentation, targeting and positioning.** A long-standing marketing approach for choosing segments. Failure case: segments defined by demographics with no difference in need.
- **GOV.UK Service Standard.** Public-sector criteria for building services. Use as an example of public-service expectations, not a universal rule.

## Questions to ask

Roles and decisions:
- Who uses the product but cannot buy it, and who buys but never uses it?
- Who approves deployment, such as security, procurement or legal?
- Is this request strategic and repeatable, or bespoke to one customer?
- How do users obtain access to the product in the first place?

Market and readiness:
- How much of this market is actually reachable by our channels?
- What changes beyond translation in this market?
- Which obligations vary by jurisdiction, and who has reviewed them?
- Who handles incidents and support locally, and during which hours?

Evidence:
- Which side of the marketplace constrains liquidity?
- What proves repeatable value, rather than one successful pilot?

## Checklist

Segments:
- [ ] Map buyer, operator and beneficiary separately (evidence: role map for each segment).
- [ ] Estimate the reachable segment with stated assumptions (evidence: sizing note with sources).
- [ ] Review reusable demand and lifecycle cost for large requests (evidence: request triage record).
- [ ] Validate admin, procurement and support requirements with real buyers (evidence: interview notes).

Expansion:
- [ ] Assess locale readiness before commitment (evidence: readiness assessment with language, payment and legal items).
- [ ] Obtain qualified local review for legal and regulatory questions (evidence: reviewer note naming the jurisdiction).
- [ ] Plan language and time-zone support (evidence: support coverage plan).
- [ ] Test the relevant acquisition or procurement route (evidence: pilot or sales cycle record).

Marketplace and gates:
- [ ] Measure matching and fulfilment on both sides (evidence: supply and demand dashboards).
- [ ] Set retention and viability gates before expanding (evidence: written gates with owners).

## Common pitfalls and anti-patterns

- **Buyer equals user** — Purchaser needs obscure end-user jobs. Correct by mapping roles separately.
- **TAM optimism** — The total market is mistaken for reachable users. Correct by estimating the reachable segment.
- **Enterprise feature creep** — One deal distorts core strategy. Correct by reviewing reusable demand and lifecycle cost.
- **Consumer copy-paste** — Enterprise controls are absent. Correct by validating admin, procurement and support needs.
- **Localisation late** — Architecture and operations block expansion. Correct by assessing locale readiness before commitment.
- **Marketplace one-side** — Supply grows without demand. Correct by measuring both sides.
- **Distribution assumption** — Users cannot discover or obtain the product. Correct by testing the acquisition route.
- **Regulatory copy-paste** — Local legal obligations are assumed identical. Correct by obtaining qualified local review.
- **Support mismatch** — A new market lacks service coverage. Correct by planning language and time-zone support.
- **Expansion before retention** — Core value is not yet demonstrated. Correct by setting retention and viability gates.

## Worked example: Developer API

All details are synthetic and illustrative, not observed data.

**Context.** A developer API is adopted by individual engineers. **Observed problem.** Promising pilots stall when companies ask for security reviews, single sign-on and invoicing. **Assumptions.** Developers can try the product on a self-serve basis; procurement and security approve production use; the product lacks admin controls.

**Application.** The team maps the buyer, administrator and developer roles, defines a self-serve path that proves value quickly, and lists the enterprise controls that approval requires. It measures successful integration and the friction in buying separately.

**Decision and trade-off.** Before: keep optimising self-serve sign-ups. After: add a small set of repeatable enterprise controls that appear in most stalled deals and keep the self-serve path. The rejected alternative is building each customer's bespoke request. The trade-off is engineering effort away from developer-facing features.

**Verification.** Track time from first call to production use and the share of pilots that pass security review, with a guardrail on developer onboarding time. Treat the controls as repeatable only if they recur across several deals.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A services marketplace is successful in one country and considers a second. **Observed problem.** Leadership points to a large potential market. **Assumptions.** Payment methods, language and rules differ; supply must exist before buyers are invited; local support is needed.

**Application.** The team expands only after local supply and demand validation. It tests payment methods, language, support hours and applicable local rules with a qualified local adviser, and runs a small pilot in one city.

**Decision and trade-off.** Before: launch nationally with the existing product. After: pilot in one city with gates for supply density and repeat bookings. The rejected alternative is a national launch. The trade-off is a later entry and a risk that competitors move first.

**Verification.** Measure matching rate, repeat bookings and support contacts per booking in the pilot against pre-agreed gates, with a guardrail that local obligations are confirmed by the adviser. Do not expand until the gates are met.

## Signals you're doing it right

- A role map, a reachable-market note and an expansion readiness assessment exist and are reviewed by product, design and engineering.
- The team can answer "Who handles incidents locally?" and "What proves repeatable value?" with named owners and data.
- A reviewer can show where **Regulatory copy-paste** would be caught, for example in the qualified local review record.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/10-localisation-and-global-experience.md`):** test language, cultural assumptions and locale-specific workflows before launch. Tension to record: speed of entry against depth of localisation.
- **Tech (`../tech/15-mobile-and-client-engineering.md`, `../tech/11-api-design-and-integration.md`):** assess platform, data residency, integration and support readiness.
- **Product (`./09-pricing-monetisation-and-growth.md`):** pricing and packaging differ by segment.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P7 — April Dunford, Obviously Awesome (author)](https://www.aprildunford.com/books)
- [P26 — Geoffrey Moore, Crossing the Chasm (author)](https://geoffreyamoore.com/books/)
- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
- [D18 — W3C Internationalisation](https://www.w3.org/International/)
