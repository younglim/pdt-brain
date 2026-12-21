---
council: design
domain: accessibility-wcag
title: "Accessibility and WCAG"
summary: "Translate WCAG 2.2 AA into implementable design and test practices, preserving distinction between normative criteria, informative techniques and actual usability."
keywords: ["WCAG", "POUR", "keyboard", "focus", "ARIA", "semantic HTML", "contrast", "reflow", "screen reader", "accessible name", "target size", "accessible authentication"]
use_when: ["Review web accessibility", "test keyboard and screen reader", "design accessible forms", "triage accessibility findings"]
related: ["./02-inclusive-design.md", "./04-interaction-and-information-architecture.md", "../tech/06-testing-and-quality.md", "./06-visual-and-design-systems.md", "../product/04-requirements-and-specs.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Accessibility and WCAG

> **Summary:** Accessibility and WCAG turns WCAG 2.2 level AA into design and test practices a team can carry out. It keeps normative criteria, informative techniques and real usability distinct, and supports the decision of what to build, test and claim for a given scope. WCAG is a technical reference, not a blanket legal mandate.

## Why this matters

WCAG 2.2 is the W3C Recommendation most often used as the technical reference for web accessibility. Teams use it to decide what to build, how to test and what to state about conformance. Legal obligations vary by jurisdiction and should not be assumed from WCAG alone.

Two patterns cause most avoidable failures. **Scanner-only** testing trusts automated tools, which cannot judge context, meaning or many interactions. A **div button** is a custom control built without native semantics, so it loses keyboard behaviour, name and role. Affected people include keyboard and screen reader users, people with low vision or motor impairments, and anyone using zoom or voice control.

In the marketplace checkout example below, a form with unassociated errors can block a purchase for a screen reader user. In the B2B dashboard example, a chart with no text alternative hides its data. Building accessibility into design and acceptance criteria is cheaper than retrofitting after release, when fixes touch shipped components and contracts.

## Core principles

### Know what WCAG is

WCAG is organised around four principles, perceivable, operable, understandable and robust (POUR), with success criteria at levels A, AA and AAA. Level AA includes level A. Success criteria are normative. Understanding documents and techniques are informative, and the ARIA Authoring Practices Guide (APG) is informative design guidance. A conformance claim applies to defined scope and to complete processes, such as a whole checkout, not isolated pages.

### Start with native semantics

Use native HTML controls where possible. They provide name, role, keyboard behaviour and state for free. Use ARIA only to fill gaps, and verify the computed accessibility tree. Incorrect ARIA can make an experience worse than none.

### Cover the core criteria

- **Keyboard and focus:** all functionality works by keyboard, focus order is logical, focus is visible and not obscured by sticky content.
- **Contrast:** 4.5:1 for normal text and 3:1 for large text, plus 3:1 for meaningful non-text elements, where the criteria apply.
- **Reflow and zoom:** content remains usable without two-dimensional scrolling at the specified viewport width, with exceptions such as data tables and maps.
- **Colour and motion:** do not rely on colour alone; respect reduced motion preferences.
- **Names, roles and values:** each control exposes an accessible name and correct role and state.

### Apply the WCAG 2.2 additions

WCAG 2.2 adds criteria including dragging movements (provide a single-pointer alternative), target size minimum (24 by 24 CSS pixels, with exceptions), redundant entry, consistent help, and accessible authentication (do not require a cognitive function test without an alternative). Check the exact wording and exceptions in the Recommendation before asserting conformance.

### Test with a matrix, not one tool

Combine automated checks, manual keyboard testing, assistive technology (AT) checks and review of the accessibility tree. Automated tools find only part of the issues. State exactly what was evaluated, with what tools and AT, and what was out of scope.

## Frameworks and models

- **WCAG 2.2 and POUR (W3C).** Normative criteria for conformance claims. Inspect scope, complete processes and exceptions. Failure case: claiming conformance for a service from a sample of pages.
- **ARIA Authoring Practices Guide (W3C WAI).** Informative patterns for widgets. Assumes semantics are used correctly. Failure case: copying a pattern without testing with AT.
- **WCAG-EM (W3C).** A methodology for evaluating conformance of a website, written for WCAG 2.0 scope, so check applicability to 2.2. Failure case: unrepresentative page sampling.
- **Native semantic HTML (WHATWG).** The HTML Living Standard defines native elements and behaviour. Failure case: replacing them with scripted equivalents.

## Questions to ask

Testing and evidence:
- Which criteria cannot be checked by automation, and who tests them?
- What exactly was evaluated, with which tools, assistive technology and scope?
- Does the role match the actual behaviour of the control?

Structure and semantics:
- Why not use a native HTML control here?
- What information is essential, and is it available without colour or images?
- Can a screen reader user locate and understand the error?

Interaction and resilience:
- Where does focus go after a modal closes?
- Can the content be used without two-axis scrolling where reflow applies?
- Can the task be completed without dragging?
- Is the authentication process usable without recalling or transcribing information?

## Checklist

Testing:
- [ ] Run manual keyboard and AT tests on critical flows (evidence: test log with tool and AT versions).
- [ ] Test the computed accessibility tree for name, role and value (evidence: browser accessibility inspector output).
- [ ] Test reflow at the applicable WCAG viewport and zoom (evidence: screenshots or notes at 320 CSS pixels width and 400 per cent zoom).
- [ ] Document scope, complete processes and exceptions (evidence: conformance statement scope).

Build:
- [ ] Prefer native controls and verify name, role and value (evidence: code review notes).
- [ ] Verify visible and unobscured focus (evidence: keyboard walkthrough recording).
- [ ] Add text or symbols where colour carries meaning, and verify contrast (evidence: contrast checks).
- [ ] Review informative and decorative image alternatives (evidence: alt text review).

Resilience:
- [ ] Verify error identification, association and recovery (evidence: form test notes).
- [ ] Test reduced motion and a non-drag alternative (evidence: test notes).

## Common pitfalls and anti-patterns

- **Scanner-only** — Automation misses context and interactions. Correct by adding manual keyboard and AT testing.
- **Div button** — A custom control loses semantics. Correct by using native elements.
- **Invisible focus** — Keyboard location is unclear. Correct by verifying visible, unobscured focus.
- **Colour-only** — Meaning is unavailable without colour. Correct by adding text or symbols.
- **ARIA overreach** — Incorrect ARIA overrides native semantics. Correct by testing the accessibility tree.
- **Alt boilerplate** — Text fails to convey purpose. Correct by reviewing each image's role.
- **Zoom clipping** — Fixed layouts hide content. Correct by testing reflow.
- **Error ambiguity** — Errors are not associated with fields. Correct by linking messages and testing recovery.
- **Motion trap** — Animation or drag-only interaction blocks access. Correct by providing alternatives.
- **Partial conformance claim** — Selected pages are presented as the whole service. Correct by documenting scope and complete processes.

## Worked example: Marketplace checkout

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace checkout has address, payment and sign-in steps. **Observed problem.** Keyboard users report being unable to finish, and error messages appear only as red text. **Assumptions.** The checkout is a complete process within conformance scope; authentication uses a one-time code.

**Application.** The team maps keyboard order, adds an error summary with links to fields, associates messages with inputs, restores focus after dialogs, enlarges small targets and allows pasting codes. The full process is verified manually and with tools.

**Decision and trade-off.** Before: patch the red text with an icon. After: rework the form error pattern across checkout. The rejected alternative is the icon patch, which leaves association missing. The trade-off is engineering time in the design system component.

**Verification.** Complete the checkout by keyboard and with a screen reader in a pre-agreed test script, and re-run automated checks. Treat any open blocker on the critical path as a release guardrail.

## Worked example: B2B dashboard

All details are synthetic and illustrative, not observed data.

**Context.** A dashboard shows trends in charts and live status updates. **Observed problem.** Charts convey values only visually and status changes are silent. **Assumptions.** Users include screen reader and zoom users; a data table can present the same information.

**Application.** The team adds text alternatives and a data table view, tests zoom and reflow, gives meaningful accessible names to filters, and announces status updates through an appropriate live region. The current workflow is compared with the proposed change and the decision is conditional on test results.

**Decision and trade-off.** Before: leave charts as images. After: ship the table alternative with the charts. The rejected alternative is a long image description, which is hard to navigate. The trade-off is added interface complexity.

**Verification.** Run a screen reader task to find the highest value in a period, and test at 400 per cent zoom. A failure blocks release of the chart component.

## Signals you're doing it right

- Manual keyboard and AT test logs and accessibility tree checks exist for critical flows, reviewed by design and engineering.
- The team can answer "Can the task be completed without drag?" and "What exactly was evaluated?" with evidence.
- A reviewer can show where **Error ambiguity** would be caught, for example in form error tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`):** write applicable accessibility criteria and scope as testable acceptance requirements.
- **Tech (`../tech/06-testing-and-quality.md`):** combine automated and manual tests. Native platform accessibility is covered in `../tech/15-mobile-and-client-engineering.md`.
- **Design (`./02-inclusive-design.md`):** inclusive design covers needs beyond conformance.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D9 — W3C WCAG 2.2, normative Recommendation](https://www.w3.org/TR/WCAG22/)
- [D10 — W3C WAI, Understanding WCAG 2.2 (informative)](https://www.w3.org/WAI/WCAG22/Understanding/)
- [D11 — W3C WAI ARIA Authoring Practices Guide (informative)](https://www.w3.org/WAI/ARIA/apg/)
- [D12 — W3C WCAG Evaluation Methodology (WCAG-EM 1.0; note original WCAG 2.0 scope)](https://www.w3.org/TR/WCAG-EM/)
- [D13 — WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
