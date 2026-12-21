---
council: design
domain: trust-privacy-and-ai-ux
title: "Trust, privacy and AI UX"
summary: "Help people understand data and AI behaviour, make meaningful choices, correct errors and maintain appropriate—not maximal—trust in the system."
keywords: ["trust", "consent", "deceptive patterns", "AI UX", "uncertainty", "explainability", "human review", "recourse", "privacy notice", "calibration", "automation bias", "undo"]
use_when: ["Design consent", "introduce AI assistant", "handle uncertain output", "review dark patterns"]
related: ["../tech/03-privacy-and-data.md", "../tech/04-ai-and-llm-engineering.md", "../product/07-stakeholders-and-ethics.md", "./05-content-and-ux-writing.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Trust, privacy and AI UX

> **Summary:** Trust, privacy and AI UX helps people understand what a system does with their data and what an AI feature can and cannot do, so they can make real choices, correct errors and rely on it to an appropriate degree. The aim is calibrated trust, not maximal trust.

## Why this matters

Trust, privacy and AI UX decides whether people can make informed choices about their data and judge how far to rely on automated output. Too little trust makes a useful feature unused; too much leads people to accept wrong answers or share more than they intended.

Two patterns recur. **Consent coercion** makes refusing harder than accepting, through hidden buttons, repeated prompts or penalties, so the choice is not meaningful. **Capability overclaim** presents AI as reliable or human-checked when it is neither. Affected groups include users who share data or act on output they cannot verify, and support teams who handle the consequences.

In the AI email assistant example below, a draft that looks like a sent message invites mistakes. In the budgeting app example, an opt-in rate can look healthy while users misunderstand what they agreed to. Designing these moments carefully costs testing time. Repairing broken trust costs far more.

## Core principles

### Organise AI interaction by phase

The Microsoft HAX guidelines group guidance into initial interaction, during use, when the system is wrong and over time. The Google People + AI Guidebook adds attention to users' mental models and to feedback. Make clear what the system can do and how well, give contextual information when it matters, support efficient correction and dismissal, and learn from behaviour without surprising people.

### Design consent as a real choice

Present accept and decline with comparable effort and prominence. State the purpose in plain language, offer granular options where purposes differ, make withdrawal as easy as giving consent, and provide an alternative path where possible. Recognise deceptive patterns, such as preselected sharing, confirmshaming and obstruction, as design failures. This file does not decide whether a pattern is unlawful; seek qualified review for that.

### Calibrate trust with evidence and limits

State capability limits and give examples of failure. Show sources or evidence where available so users can check a claim. Present uncertainty in a way users can act on, and avoid numbers that imply unsupported precision. Humanlike framing can lead people to over-trust, so match the persona to the actual capability.

### Keep people in control of consequences

Separate drafts from actions. Show editable previews, require confirmation for consequential or irreversible actions, and provide undo where possible. Give a route to correct errors, give feedback, escalate to a person and appeal. Warn that a human review is only meaningful if the reviewer has time and evidence.

### Keep promises true

What the interface says must match real data flows, model behaviour and enforced permissions (see `../tech/03-privacy-and-data.md` and `../tech/04-ai-and-llm-engineering.md`). A notice cannot substitute for a control.

## Frameworks and models

- **Human-AI interaction guidelines (Amershi et al., Microsoft HAX).** Eighteen guidelines grounded in research and practice. Supports reviewing an AI feature across phases. Failure case: ticking guidelines without user testing.
- **People + AI Guidebook (Google PAIR).** Practitioner guidance and patterns. Supports setting expectations and handling errors. Failure case: copying patterns without checking fit.
- **Deceptive patterns (Harry Brignull).** A taxonomy of manipulative interface designs, which has evolved over time. Supports reviewing flows. It is not a legal test.
- **Privacy by design (Ann Cavoukian).** Principles for building privacy in proactively, including privacy as the default.

## Questions to ask

Choice and consent:
- Can users decline without penalty, and is declining as easy as accepting?
- Which option is preselected, and why?
- What data leaves the device when the user gives feedback or a correction?

Understanding and calibration:
- What might users wrongly assume about what the system can do?
- What evidence supports each confidence cue we show?
- Does the user believe a person checked this output?
- What matters most at this decision point, and what can wait?

Control and recovery:
- What can happen without the user's explicit intent?
- How can the user check a claim?
- How is an error repaired, and who can the user reach?

## Checklist

Consent and data:
- [ ] Compare effort and salience of accept and decline choices (evidence: side-by-side screens reviewed for parity).
- [ ] Validate defaults against purpose and user expectations (evidence: defaults review with privacy owner).
- [ ] Disclose feedback contents and controls (evidence: feedback flow documentation).
- [ ] Layer timely, concise explanations (evidence: notice review with comprehension check).

Calibration:
- [ ] State capability limits and examples of failure (evidence: in-product limits text).
- [ ] Use calibrated uncertainty and source context (evidence: confidence design reviewed against model evaluation).
- [ ] Show sources or evidence where available (evidence: provenance display).
- [ ] Test understanding of system limits (evidence: comprehension test results).

Control:
- [ ] Preview consequential actions and require confirmation (evidence: action risk table).
- [ ] Provide edit, feedback and escalation pathways (evidence: correction and escalation flows).

## Common pitfalls and anti-patterns

- **Consent coercion** — Refusal is made harder than acceptance. Correct by comparing effort and salience of choices.
- **Capability overclaim** — AI is presented as infallible. Correct by stating limits and failure examples.
- **Fake confidence** — Numbers imply unsupported certainty. Correct by calibrating against evaluation.
- **Automation surprise** — AI acts without informed control. Correct by previews and confirmation.
- **Opaque provenance** — The user cannot verify output. Correct by showing sources where available.
- **Correction dead end** — Wrong output cannot be fixed. Correct by providing edit and escalation paths.
- **Dark defaults** — Optional sharing is enabled without choice. Correct by validating defaults.
- **Anthropomorphic trust** — Humanlike framing misleads. Correct by matching persona to capability.
- **Notice overload** — Dense disclosure hides key facts. Correct by layering explanations.
- **Feedback leakage** — Correction sends sensitive content unexpectedly. Correct by disclosing feedback contents and controls.

## Worked example: AI email assistant

All details are synthetic and illustrative, not observed data.

**Context.** An email client adds an AI assistant that drafts replies. **Observed problem.** Early prototypes show drafts that look like final messages and sometimes contain invented details. **Assumptions.** Users are busy and may skim; the assistant can cite the messages it used; sending is hard to undo.

**Application.** The team distinguishes draft from send visually, shows editable suggestions with the source messages used, requires explicit send approval and offers a short undo window where the mail system allows it. Limits are stated in the first-use message.

**Decision and trade-off.** Before: a one-click "reply with AI" that sends. After: insert an editable draft with evidence and require the user to send. The rejected alternative is auto-send for routine replies. The trade-off is more steps for users.

**Verification.** In moderated sessions, seed drafts with a factual error and observe whether participants catch it, and track edits and undo use. A pre-agreed catch rate is a proposal, not a finding.

## Worked example: Budgeting app

All details are synthetic and illustrative, not observed data.

**Context.** A budgeting app asks users to share transaction data for analytics. **Observed problem.** The consent screen highlights Accept and shows Decline as faint text. **Assumptions.** Users have varied understanding of analytics; withdrawal must be possible later.

**Application.** The team offers balanced accept and decline buttons, separates purposes such as product improvement and personalised tips, and provides easy withdrawal in settings. It tests whether participants can explain what they agreed to, not only whether they opted in.

**Decision and trade-off.** Before: a single pre-highlighted accept. After: granular, balanced choices with a plain-language summary. The rejected alternative is the highlighted accept. The trade-off is a likely lower opt-in rate.

**Verification.** Measure comprehension in testing, complaints and withdrawal ease, with a guardrail against hidden defaults. Review the result with the privacy owner and do not treat opt-in rate alone as success.

## Signals you're doing it right

- Consent screens, limit statements and correction flows are documented and reviewed by design, privacy and engineering.
- The team can answer "What matters at this decision point?" and "What data leaves the device on feedback?" with evidence.
- A reviewer can show where **Anthropomorphic trust** would be caught, for example in persona and capability reviews.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/07-stakeholders-and-ethics.md`):** define user harm thresholds, consent requirements and accountable review.
- **Tech (`../tech/03-privacy-and-data.md`, `../tech/04-ai-and-llm-engineering.md`):** ensure UX promises match actual data flows, model capabilities and enforced approvals. Tension to record: persuasive simplicity against accuracy about limits.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D22 — Microsoft HAX, 18 human-AI interaction guidelines](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/)
- [D23 — Google People + AI Guidebook](https://pair.withgoogle.com/guidebook/)
- [D24 — Harry Brignull, Deceptive Patterns taxonomy](https://www.deceptive.design/)
- [T5 — Ann Cavoukian, Privacy by Design; Ontario IPC resource hub](https://www.ipc.on.ca/en/privacy-organizations/privacy-by-design)
