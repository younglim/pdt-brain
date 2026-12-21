---
council: design
domain: visual-and-design-systems
title: "Visual and design systems"
summary: "Build and govern accessible, reusable visual foundations and components while accommodating product variation and version compatibility."
keywords: ["design token", "component", "pattern", "typography", "contrast", "theme", "dark mode", "governance", "versioning", "component API", "visual regression", "design system"]
use_when: ["Create design system", "fix inconsistent components", "design themes", "plan component migration"]
related: ["./03-accessibility-wcag.md", "./04-interaction-and-information-architecture.md", "../tech/09-code-quality-and-maintainability.md", "../tech/07-delivery-and-devops.md", "../product/03-prioritisation.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Visual and design systems

> **Summary:** Visual and design systems provide reusable foundations and components, such as tokens, patterns and code, and the governance that keeps them accessible and consistent across products. The main decision it supports is what to standardise, what to leave flexible and how to change shared parts without breaking the teams that use them.

## Why this matters

Visual and design systems decide how much consistency, accessibility and speed teams get from shared parts, and how much each team must rebuild. A good system lets accessibility fixes and brand changes reach many products at once. A poor one adds a layer teams work around.

Two patterns recur. **Pixel copying** recreates a component from a mockup without its shared behaviour, so each copy drifts. **Raw values** put hex colours and pixel sizes directly in code, bypassing the intent behind them, so a theme change or contrast fix requires hunting through every file. Affected groups include users who meet inconsistent behaviour, designers and engineers who duplicate work, and anyone relying on accessibility that was fixed in one place but not another.

In the B2B dashboard example below, many near-identical button variants make accessibility fixes slow. In the mobile app example, dark mode built by inverting colours can fail contrast. Investing in structure costs effort up front. Retrofitting consistency across products costs more.

## Core principles

### Layer tokens by meaning

Design tokens store design decisions as named values. Primitive tokens hold raw values, such as a specific blue. Semantic tokens say how a value is used, such as the colour for an error message. Component tokens bind semantics to a component. Code and design should reference semantic names, so a theme can change the primitive underneath without rewriting components. Document a state matrix for each component: default, hover, focus, active, disabled, error, loading and selected where relevant.

### Build accessibility into foundations

Typography, spacing, contrast, focus indication and reduced-motion behaviour belong in the foundations. Test contrast and states in every theme, including dark mode, which is a distinct design and not simple inversion. Test across zoom, text scaling and input methods, including keyboard and touch. Note that a component's accessibility does not guarantee accessible use: a consumer can misuse it, so document usage constraints and test common compositions (see `./03-accessibility-wcag.md`).

### Govern contributions and change

Set contribution criteria, such as evidence of a real use case before adding a variant, and a review process. Name component owners. Version design assets and code together, keep a changelog and publish compatibility and migration notes. Central governance gives consistency but can create a bottleneck; federated governance gives speed but risks drift. Choose based on team size and how many products share the system.

### Measure adoption by outcomes

Downloads or installs do not show consistency. Measure usage of the components in production, duplicates replaced and defects reduced.

## Frameworks and models

- **Design tokens (Design Tokens Community Group).** Specifications for describing tokens in a tool-neutral format. These are community reports, not W3C Recommendations. Failure case: tokens that mirror raw values with no semantic layer.
- **Atomic design (Brad Frost).** A mental model for building interfaces from small parts into larger ones. Practitioner framework. Failure case: rigid debates about whether something is a molecule or an organism.
- **GOV.UK Design System.** A public-sector design system with documented evidence and research notes for components. Use as an example of governance and documentation, not a template for every organisation.
- **Component-driven design.** A practitioner convention for developing UI in isolation. Failure case: components that fit isolated demos but not real compositions.

## Questions to ask

Consistency and meaning:
- Which patterns are truly equivalent, and which only look alike?
- What role does each token represent, and could two roles share a value by accident?
- What changes meaning between themes, such as a colour used for status?
- Which source is authoritative when the design file and the code disagree?

Use and misuse:
- What can a consumer misuse in this component, and how would they know?
- Can composition solve this need without a new variant?
- Does the component work without sight or a mouse?

Governance and migration:
- Who depends on the old API, and how will they migrate?
- How can a team propose a change, and how long does it take to hear back?
- Are teams actually replacing their duplicates, as shown by usage data?

## Checklist

Foundations:
- [ ] Map raw values to semantic tokens (evidence: token audit showing no raw colours in components).
- [ ] Test contrast and states in all themes (evidence: contrast report per theme).
- [ ] Document usage constraints and test common compositions (evidence: usage guidance and composition tests).

Components and quality:
- [ ] Require use-case evidence for new variants (evidence: contribution record).
- [ ] Add interaction and accessibility tests (evidence: keyboard and assistive technology tests in the pipeline).
- [ ] Version design and code assets together (evidence: release notes covering both).

Governance and adoption:
- [ ] Inventory duplicates and a migration plan (evidence: duplicate inventory with owners).
- [ ] Publish compatibility and migration notes for breaking changes (evidence: changelog entry and migration guide).
- [ ] Define the contribution and review process, including a response time (evidence: published process).
- [ ] Measure usage and defect reduction (evidence: adoption dashboard from production usage).

## Common pitfalls and anti-patterns

- **Pixel copying** — Components are recreated without shared behaviour. Correct by inventorying duplicates and migrating.
- **Raw values** — Colours bypass semantic intent. Correct by mapping values to semantic tokens.
- **Accessibility inheritance myth** — Consumers assume a component guarantees all usage. Correct by documenting constraints and testing compositions.
- **Theme inversion** — Dark mode simply reverses colours. Correct by testing contrast and states in every theme.
- **Variant explosion** — Every exception adds a variant. Correct by requiring use-case evidence.
- **Design-code drift** — Mockups disagree with implementation. Correct by versioning assets together.
- **Breaking update** — Consumers silently regress. Correct by publishing compatibility and migration notes.
- **Governance bottleneck** — Central approval delays necessary changes. Correct by defining a contribution process with a response time.
- **Visual-only QA** — Behaviour and semantics go untested. Correct by adding interaction and accessibility tests.
- **Adoption vanity** — Downloads are mistaken for consistency. Correct by measuring production usage and defect reduction.

## Worked example: B2B dashboard

All details are synthetic and illustrative, not observed data.

**Context.** A B2B dashboard has grown many button styles across teams. **Observed problem.** An accessibility fix to focus styling must be applied in many places, and some are missed. **Assumptions.** Most variants differ only by minor spacing; a shared component library exists but is only partly used.

**Application.** The team consolidates button variants using semantic tokens and a documented state matrix. Before migration it audits keyboard behaviour and runs visual regression tests, then migrates screens in stages.

**Decision and trade-off.** Before: fix focus styling separately in each team's copy. After: fix it once in the shared component and migrate consumers. The rejected alternative is leaving the variants and adding a style guide. The trade-off is migration effort and a short period of visible change.

**Verification.** Track the number of distinct button implementations in production, confirm keyboard and focus tests pass in all themes, and check that a seeded focus defect is fixed in all migrated screens by a single change. Treat numbers as illustrative.

## Worked example: Mobile app

All details are synthetic and illustrative, not observed data.

**Context.** A mobile app adds dark mode. **Observed problem.** The first prototype inverted colours and some text and icons became hard to read. **Assumptions.** Colours are referenced through semantic tokens in most places; the platform supports text scaling; images may contain text.

**Application.** The team introduces dark mode through semantic colour tokens rather than inversion, then tests contrast, focus indication, imagery and platform text scaling across both themes.

**Decision and trade-off.** Before: invert the light theme. After: define a dark palette per semantic role and review each. The rejected alternative is automatic inversion. The trade-off is design time to define and review the roles.

**Verification.** Run contrast checks for each text and control state in both themes, and test with large text settings on a sample of devices. A contrast failure in an essential flow blocks release.

## Signals you're doing it right

- A token audit, a component state matrix and a duplicate inventory exist and are reviewed by design and engineering.
- The team can answer "Does the component work without sight or a mouse?" and "Are teams replacing duplicates?" with test results and usage data.
- A reviewer can show where a **Governance bottleneck** would be caught, for example through the response time on contribution requests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/03-prioritisation.md`):** prioritise shared components using usage and defect data.
- **Tech (`../tech/09-code-quality-and-maintainability.md`, `../tech/07-delivery-and-devops.md`):** version component contracts, test behaviour and migrate consumers safely. Tension to record: central consistency against team speed.
- **Design (`./03-accessibility-wcag.md`):** accessibility criteria apply to components and their compositions.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D19 — Design Tokens Community Group specifications (community reports, not W3C Recommendations)](https://www.designtokens.org/)
- [D20 — GOV.UK Design System](https://design-system.service.gov.uk/)
- [D21 — Brad Frost, Atomic Design (author's book)](https://atomicdesign.bradfrost.com/)
- [D9 — W3C WCAG 2.2, normative Recommendation](https://www.w3.org/TR/WCAG22/)
