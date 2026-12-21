---
council: design
domain: interaction-and-information-architecture
title: "Interaction and information architecture"
summary: "Structure navigation and interaction around user tasks, feedback, recovery and cognitive load; verify mental models rather than assuming internal taxonomy."
keywords: ["interaction", "IA", "navigation", "card sorting", "tree testing", "heuristics", "mental model", "progressive disclosure", "feedback", "error prevention", "empty state", "flow"]
use_when: ["Redesign navigation", "design multi-step flow", "reduce cognitive load", "review interaction states"]
related: ["./01-user-research.md", "./03-accessibility-wcag.md", "./08-usability-testing-and-validation.md", "../product/04-requirements-and-specs.md", "../tech/01-architecture-and-system-design.md", "../tech/05-reliability-and-performance.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Interaction and information architecture

> **Summary:** Interaction and information architecture structures navigation, flows and system feedback around user tasks, recovery and cognitive load. The main decision it supports is how content and actions are grouped, labelled and sequenced, verified against how users think rather than how the organisation is built.

## Why this matters

Interaction and information architecture decides whether people can find what they need and know what happened after they act. When structure follows the organisation chart or the database, users have to learn the system's logic before they can use it.

Two patterns recur. **Org-chart navigation** groups items by internal team rather than user goals, so people guess which team owns their task. **Invisible state** gives no feedback after an action, so users repeat it or abandon it. Affected groups include new users, infrequent users, support staff who explain the structure and anyone working under time pressure.

In the internal tool example below, new employees may not know which department owns an expense task. In the marketplace example, a seller who cannot tell whether a listing is a draft, pending or live may publish twice or never. Testing structure early costs a few sessions. Restructuring after content and links have grown costs migration and retraining.

## Core principles

### Use heuristics as prompts, not laws

Nielsen's ten usability heuristics include visibility of system status, match between system and the real world, user control and freedom, consistency, error prevention, recognition rather than recall, flexibility, minimalist design, help recovering from errors, and help and documentation. They are practitioner rules of thumb from expert evaluation. They help find problems but can conflict with context, so validate trade-offs with task tests rather than treating them as absolute.

### Map mental models, tasks and structure

Start from how users describe their tasks, then draw the task flows and derive the grouping and labels. Open card sorting, where participants create their own groups, helps discover mental models. Closed card sorting tests placement into fixed categories. Tree testing checks whether people can find items in a proposed hierarchy without visual design. They answer different questions and are not interchangeable. Compare navigation, search and progressive disclosure, which shows advanced options only when needed, and keep frequent tasks prominent.

### Specify the full state matrix

For each screen or flow, define loading, empty, error, permission-denied, offline, partial and success states. Provide useful next actions in empty states, and make progress and outcomes visible. Support back, cancel and resume, and give undo or consequence-aware confirmation in proportion to risk, rather than confirming everything.

### Manage cognitive load carefully

Cognitive load theory (Sweller) suggests working memory is limited. Reduce the need to remember values across screens, keep needed context visible and remove unnecessary choices. Adapt the theory cautiously; it comes from learning research and is applied here as a design heuristic.

### Keep the interface consistent with the system

Displayed state must match backend state, including timeouts and cancellation (see `../tech/05-reliability-and-performance.md`).

## Frameworks and models

- **Usability heuristics (Jakob Nielsen, with Rolf Molich).** Supports expert review. Inspect findings against tasks. Failure case: heuristic absolutism that overrides observed needs.
- **Card sorting and tree testing.** Established IA methods for grouping and findability. Assume representative participants. Failure case: using card sorts to judge a final navigation.
- **Cognitive load theory (John Sweller).** Supports reasoning about information volume. Adapt cautiously. Failure case: reducing content so far that users cannot complete tasks.
- **Progressive disclosure.** An interaction design convention. Failure case: hiding essential options.

## Questions to ask

Structure and language:
- How do users describe this task in their own words?
- Where do our labels or conventions diverge from what users expect?
- What should a first-time user do first?

Feedback and recovery:
- How does the user know the action succeeded?
- Can users recover from an error, and how?
- Can the user leave, cancel and return safely?
- What happens if the network or a permission fails?

Load and trade-offs:
- What information must the user remember across steps?
- Which options are needed now, and which can wait?
- When does a heuristic conflict with this context?

## Checklist

Structure:
- [ ] Validate labels and hierarchy via tree testing (evidence: findability results by task).
- [ ] Inventory common interactions and align them (evidence: interaction pattern inventory).
- [ ] Prioritise frequent tasks and disclose advanced options progressively (evidence: task frequency data and layout review).

States and feedback:
- [ ] Specify loading, success, failure and empty states (evidence: state matrix per flow).
- [ ] Define useful empty-state actions (evidence: empty-state designs).
- [ ] Keep needed context visible across steps (evidence: flow review).

Safety and validation:
- [ ] Provide confirmation or undo proportionate to risk (evidence: action risk table).
- [ ] Test back, cancel and resume behaviour (evidence: test script results).
- [ ] Prototype failure and edge states (evidence: prototype covering errors and permissions).
- [ ] Validate trade-offs with task tests (evidence: usability session notes).

## Common pitfalls and anti-patterns

- **Org-chart navigation** — Internal structure replaces user goals. Correct by validating labels with tree testing.
- **Invisible state** — There is no feedback after an action. Correct by specifying loading, success and failure states.
- **Recall overload** — Users memorise values across screens. Correct by keeping context visible.
- **Premature complexity** — All options are shown at once. Correct by prioritising frequent tasks and disclosing the rest.
- **Inconsistent patterns** — The same action behaves differently. Correct by inventorying and aligning interactions.
- **Irreversible surprise** — Destructive actions are unclear. Correct by proportionate confirmation or undo.
- **Dead end** — An empty state lacks a next action. Correct by defining useful actions.
- **Navigation trap** — Users cannot exit or resume. Correct by testing back, cancel and resume.
- **Happy-path prototype** — Error flows are never designed. Correct by prototyping failure and edge states.
- **Heuristic absolutism** — Rules override observed needs. Correct by validating trade-offs with task tests.

## Worked example: Internal tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal portal groups links by department. **Observed problem.** New employees repeatedly ask colleagues where to find tasks such as booking travel. **Assumptions.** Employees think in tasks, not departments; the portal has about forty links; search is weak.

**Application.** The team replaces organisation-chart navigation with task-based groups derived from an open card sort with staff, then runs a tree test on the proposed hierarchy and a critical flow test with recently joined employees.

**Decision and trade-off.** Before: keep department groups and add a help page. After: adopt task-based groups and keep a department view as secondary. The rejected alternative is the help page alone. The trade-off is a migration of links and updating of documentation.

**Verification.** Compare first-click success and time to find five common tasks in the tree test against the current structure, with a guardrail that experienced staff do not do worse by more than an agreed threshold. Report observed counts.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace lets sellers create listings. **Observed problem.** Sellers publish duplicates and ask whether listings are live. **Assumptions.** Listing review takes time; sellers sometimes lose connection while editing; mistakes in published listings are costly.

**Application.** The team designs listing states: draft, validation, pending review and published. It uses recognition rather than recall by showing the saved summary, explains consequences before publishing and offers undo for non-final actions. Error and offline states are prototyped.

**Decision and trade-off.** Before: a single publish button with no visible status. After: explicit states with status labels and a confirmation that names the effect. The rejected alternative is a confirmation dialog for every action, which causes fatigue. The trade-off is a longer flow for experienced sellers.

**Verification.** Test task completion and duplicate creation in moderated sessions including a simulated connection loss, then track duplicate listings after release as a guardrail.

## Signals you're doing it right

- Tree test results, an interaction inventory and a state matrix exist for the main flows, reviewed by design and engineering.
- The team can answer "What if network or permission fails?" and "When does a heuristic conflict with context?" with evidence.
- A reviewer can show where a **Navigation trap** would be caught, for example in back, cancel and resume tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/04-requirements-and-specs.md`):** define task outcomes and non-goals, including failure-state acceptance.
- **Tech (`../tech/01-architecture-and-system-design.md`, `../tech/05-reliability-and-performance.md`):** align displayed state with backend state, cancellation and timeouts. Tension to record: simple interface against complex system behaviour.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D14 — Jakob Nielsen, Ten Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [D15 — NN/g, Tree testing and IA methods](https://www.nngroup.com/articles/tree-testing/)
- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
