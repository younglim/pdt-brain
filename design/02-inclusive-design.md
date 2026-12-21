---
council: design
domain: inclusive-design
title: "Inclusive design"
summary: "Recognise exclusion arising from mismatches between people and systems; design for varied abilities, circumstances, languages, connectivity and access routes beyond formal compliance."
keywords: ["inclusion", "persona spectrum", "disability", "age", "neurodiversity", "literacy", "low bandwidth", "exclusion", "assistive technology", "language", "context", "universal design"]
use_when: ["Design for older users", "identify exclusion", "support low-connectivity users", "review inclusive service"]
related: ["./03-accessibility-wcag.md", "./01-user-research.md", "./05-content-and-ux-writing.md", "../product/07-stakeholders-and-ethics.md", "../tech/05-reliability-and-performance.md", "../tech/15-mobile-and-client-engineering.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Inclusive design

> **Summary:** Inclusive design finds where a product mismatches the people, devices, languages and circumstances it meets, and removes those mismatches. The main decision it supports is which users and contexts a design must work for, and which alternative routes are needed, beyond formal accessibility compliance.

## Why this matters

Inclusive design decides who a product works for in practice. Exclusion usually arises from a mismatch between a person and a system, not from a fault in the person. A design built around an imagined average user quietly fails people with different abilities, devices, languages, connectivity and levels of confidence.

Two patterns recur. The **average user** assumption sets one default and ignores diversity. The **compliance ceiling** treats WCAG conformance as the whole of inclusion, although a page can pass and still be confusing, slow or unusable for some people. Affected groups include disabled and older people, people with limited literacy or bandwidth, speakers of other languages, and anyone in a temporary or situational constraint.

In the mobile banking example below, one-handed use and a temporary injury expose the same mismatch as a permanent tremor. In the public service example, a digital-only route blocks people who most need the service. Designing for these cases early often improves the experience for everyone. Remediation after launch costs more and falls hardest on the people already excluded.

## Core principles

### Mismatches can be permanent, temporary or situational

The persona spectrum shows that one capability, such as using one arm, can be permanent (limb difference), temporary (a broken arm) or situational (holding a child). Designing for the permanent case helps the others. Include intersecting and non-disability constraints such as language, age, cost of data and shared devices.

### Inclusive design, universal design and accessibility are related but different

Accessibility conformance, such as WCAG, gives testable criteria and is owned by `./03-accessibility-wcag.md`. Universal design aims for a single design usable by as many people as possible. Inclusive design is a method: recognise exclusion, learn from people who experience it, and offer alternatives where one design cannot serve everyone. Audit exclusion by task, channel, capability and context, not only by page.

### Cover the contexts that conformance does not

Check older devices, limited bandwidth, literacy, neurodiversity, multilingual support and assisted channels. Test with real people with relevant lived experience. Simulation exercises can build empathy but do not replace participation.

### Avoid creating stigma or a second-class route

An accommodation that requires disclosing a disability, or that is slower, can deter use. Offer equivalent options with the same quality, and design them as ordinary paths.

## Frameworks and models

- **Persona spectrum (Microsoft Inclusive Design).** Supports identifying permanent, temporary and situational mismatches. Practitioner toolkit; use it to widen thinking, not as evidence of prevalence. Failure case: stopping at three neat personas.
- **Mismatch model (Kat Holmes).** Frames exclusion as a mismatch between a person and their environment, and invites learning from excluded people. Inspect who was consulted. Failure case: treating it as a slogan without participation.
- **Universal design principles (Center for Universal Design).** Seven principles for broadly usable design. Supports checking flexibility and tolerance for error. Failure case: assuming one design fits all and skipping alternatives.
- **W3C WAI user stories.** Informative descriptions of how people with disabilities use the web. Supports understanding needs, not conformance claims.

## Questions to ask

Who is excluded:
- Who cannot complete the task today, and how do we know?
- What passes WCAG but still excludes people?
- Whose experience is missing from our research?
- Who still fails despite overall gains in the average?

Context and access:
- What if the device or connectivity is unavailable or poor?
- What is the minimal viable connection for the core task?
- What does not translate culturally or linguistically?
- Which demands on time, memory or sensory processing are avoidable?

Dignity and comprehension:
- Can users explain the next step in their own words?
- Does using an accommodation disclose a disability or mark the user as different?

## Checklist

Understanding:
- [ ] Map exclusion across user contexts, tasks and channels (evidence: exclusion map reviewed by design and research).
- [ ] Include participants with relevant lived experience in research (evidence: recruitment record).
- [ ] Inspect group-specific outcomes responsibly, with privacy safeguards (evidence: outcome breakdown by group).

Testing:
- [ ] Test actual tasks with diverse participants (evidence: session notes by task).
- [ ] Test on a throttled network and an older device (evidence: test log with device and network profile).
- [ ] Test comprehension of key instructions with target users (evidence: comprehension results).

Design provision:
- [ ] Document accessible alternative routes, such as phone or in-person help (evidence: channel inventory).
- [ ] Review language, names and cultural assumptions (evidence: content review).
- [ ] Offer a predictable flow with pause and resume options (evidence: flow review).
- [ ] Provide equivalent, discreet options that do not require disclosure (evidence: journey comparison).

## Common pitfalls and anti-patterns

- **Average user** — One default ignores diversity. Correct by mapping mismatches across contexts.
- **Compliance ceiling** — WCAG is treated as total inclusion. Correct by testing real tasks with real people as well.
- **Simulation substitution** — Disability simulation replaces lived experience. Correct by involving participants.
- **One-channel mandate** — Digital-only blocks users. Correct by documenting accessible alternatives.
- **Bandwidth blindness** — Heavy assets make the service unusable. Correct by testing on throttled networks.
- **Literacy assumption** — Complex language hides eligibility. Correct by testing comprehension.
- **Culture default** — Local conventions are treated as universal. Correct by reviewing names, dates and idioms.
- **Neurotypical bias** — Time and sensory demands go unexamined. Correct by offering predictable flows and pause options.
- **Accommodation stigma** — An alternative path exposes personal needs. Correct by making equivalent options discreet.
- **Aggregate success** — An excluded group is hidden in averages. Correct by inspecting outcomes by group.

## Worked example: Mobile banking

All details are synthetic and illustrative, not observed data.

**Context.** A mobile banking app relies on small targets and swipe gestures. **Observed problem.** Support reports mention failed transfers among some users. **Assumptions.** Permanent tremor, temporary injury and one-handed use create the same mismatch; recovery flows are a common failure point.

**Application.** The team maps the three situations using a persona spectrum, then tests larger targets, non-gesture alternatives and readable recovery flows with participants who have relevant experience.

**Decision and trade-off.** Before: keep the compact design and add a help article. After: enlarge targets in the transfer flow and add button alternatives to swipes. The rejected alternative is the help article alone. The trade-off is reduced screen density and some visual redesign work.

**Verification.** Compare task completion and error recovery in moderated sessions before and after, with a guardrail that the change does not slow experienced users beyond an agreed threshold. Report counts, not prevalence.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service moves applications online. **Observed problem.** Some groups complete less often. **Assumptions.** Differences in literacy, language and bandwidth explain part of the gap; an assisted channel matters.

**Application.** The team tests translated instructions, a low-bandwidth submission path and an assisted channel with users who differ in literacy and access, then measures completion gaps by group.

**Decision and trade-off.** Before: digital-only submission in one language. After: keep digital as the main route, add plain-language and translated guidance, a lightweight form and an assisted option. The rejected alternative is digital-only. The trade-off is ongoing cost to maintain multiple routes.

**Verification.** Track the completion gap between groups and assisted-channel demand, with a guardrail that the assisted route has equivalent processing times.

## Signals you're doing it right

- An exclusion map and a throttled-network, older-device test log exist and are reviewed.
- The team can answer "Does accommodation disclose disability?" and "Who still fails despite overall gains?" using group-level evidence.
- A reviewer can point to where **Neurotypical bias** would be caught, for example through pause options and predictable flow checks.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/07-stakeholders-and-ethics.md`):** escalate exclusion and equity impacts when scope choices disadvantage a group. Tension to record: scope and cost against inclusion.
- **Tech (`../tech/05-reliability-and-performance.md`, `../tech/15-mobile-and-client-engineering.md`):** verify low-bandwidth and older-device performance. `./03-accessibility-wcag.md` owns normative accessibility.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D5 — Microsoft Inclusive Design Toolkit](https://inclusive.microsoft.design/)
- [D6 — Kat Holmes, Mismatch (MIT Press)](https://mitpress.mit.edu/9780262539487/mismatch/)
- [D8 — W3C WAI, How People with Disabilities Use the Web](https://www.w3.org/WAI/people-use-web/)
- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
