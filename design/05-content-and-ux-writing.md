---
council: design
domain: content-and-ux-writing
title: "Content and UX writing"
summary: "Write useful, comprehensible interface content, especially for decisions, errors and consequential actions; design content for translation and accessibility."
keywords: ["plain language", "microcopy", "voice", "tone", "error message", "readability", "localisation", "content design", "labels", "translation", "comprehension", "help"]
use_when: ["Rewrite confusing UI", "design error messages", "prepare translation", "review service instructions"]
related: ["./04-interaction-and-information-architecture.md", "./02-inclusive-design.md", "./09-service-design-onboarding-and-forms.md", "../product/06-launch-and-go-to-market.md", "../tech/02-security.md", "../tech/11-api-design-and-integration.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Content and UX writing

> **Summary:** Content and UX writing makes interface text useful and understandable, especially for decisions, errors and consequential actions, and prepares it for translation and accessibility. The main decision it supports is what words users need at each step and how to check that they understood them.

## Why this matters

Content and UX writing decides whether people can understand what a product asks of them and what will happen next. Words are part of the interface: a clear label can remove the need for help, and a confusing error can end a task.

Two patterns recur. **Internal jargon** uses the organisation's terms, so users cannot map them to their goals. **Blame copy** phrases errors as the user's fault or leaves them cryptic, which shames or confuses people at the moment they need help. Affected groups include people with lower literacy, non-native speakers, people under stress and anyone using translation or a screen reader.

In the public benefit service example below, policy language can hide eligibility. In the developer tool example, an opaque failure code leaves developers guessing. Testing the words costs a few short sessions. Fixing misunderstanding after launch costs support contacts, failed applications and rework.

## Core principles

### Separate voice from tone

Voice is the consistent character of the product's writing. Tone adapts to the situation, such as calm and direct for an error. Plain language means writing so the intended readers can find, understand and use the information. Replace jargon with users' vocabulary, use action-specific labels such as "Submit application" rather than "Continue", and explain a problem and how to recover from it without blame.

### Structure content around user questions

Order content by what users need to decide or do, and layer it: essential information first, full detail available when wanted. Use persistent visible labels for form fields; placeholders alone disappear once users type. Support accessibility by ensuring links, buttons and errors make sense out of context.

### Test comprehension, not only readability scores

Readability formulas such as Flesch estimate sentence and word length. They are a limited proxy and cannot say whether people understood. Ask participants to paraphrase instructions or complete a task using only the text, and record where they misread.

### Write for translation and change

Use complete, translatable strings with named placeholders instead of joining fragments, since word order differs between languages. Allow for text expanding, perhaps by a third or more, and for zoom. Keep a terminology list so one concept has one label, use inclusive terms and assign ownership and versioning for content. See `./10-localisation-and-global-experience.md` for wider localisation.

### Keep diagnostics safe

Show users what they can act on and keep technical detail, such as stack traces, secrets or internal hostnames, out of user-visible messages. Provide a reference or request ID that support can look up, and log the detail separately (see `../tech/02-security.md`).

## Frameworks and models

- **Plain language (ISO 24495-1).** An international standard for plain language principles. The standard is paywalled; cite the catalogue entry and verify wording before quoting. Failure case: applying rules without testing with readers.
- **GOV.UK content design.** Public-sector practitioner guidance centred on user needs. Use as a practice example rather than a universal rule.
- **Content design (Sarah Richards).** A practitioner approach starting from user needs. Failure case: treating content as decoration added after design.
- **Readability formulas (Rudolf Flesch).** A limited proxy for text difficulty. Failure case: optimising the score while meaning suffers.
- **W3C Internationalisation guidance.** Informative guidance on localisation-ready content.

## Questions to ask

Understanding:
- What words do users use for this task or concept?
- Can users paraphrase the instruction correctly?
- What must be understood before the user takes this action?

Action and consequence:
- What can the user do next, and what happens after they click?
- Which labels refer to the same thing, and are they consistent?
- Can the field's purpose be recalled after the user has typed?

Translation and safety:
- Can word order vary in other languages without breaking this string?
- What happens if the text doubles in length or the user zooms?
- What should never be shown to users, such as internal identifiers or secrets?

## Checklist

Clarity:
- [ ] Test labels in users' vocabulary (evidence: card sort or first-click results).
- [ ] Explain the problem and recovery neutrally in error messages (evidence: error message inventory reviewed by content design).
- [ ] Use action-specific labels on buttons and links (evidence: label review).
- [ ] Conduct comprehension tests with representative readers (evidence: paraphrase or task results).

Structure and accessibility:
- [ ] Layer essential information and full details (evidence: content hierarchy per page).
- [ ] Provide persistent accessible labels for inputs (evidence: form review).

Translation and maintenance:
- [ ] Maintain a terminology list with owners (evidence: published glossary).
- [ ] Use complete translatable strings with named placeholders (evidence: string review by localisation).
- [ ] Test expanded strings and zoom (evidence: pseudo-localisation test).
- [ ] Review user-visible errors against the logging split (evidence: security review of messages).

## Common pitfalls and anti-patterns

- **Internal jargon** — Users cannot map terms to goals. Correct by testing labels in users' vocabulary.
- **Blame copy** — Errors shame or confuse. Correct by explaining the problem and recovery neutrally.
- **Vague CTA** — A button hides its consequence. Correct by using action-specific labels.
- **Readability fetish** — A score replaces comprehension. Correct by testing with readers.
- **Legal wall** — Important facts are buried. Correct by layering essential information first.
- **Inconsistent terminology** — The same concept has several labels. Correct by keeping a terminology list.
- **String concatenation** — Translation grammar breaks. Correct by using complete translatable strings.
- **Truncation blindness** — Long translations clip. Correct by testing expanded strings and zoom.
- **Secret leakage** — Errors expose private technical detail. Correct by separating user messages from logs.
- **Placeholder label** — The input loses its visible name. Correct by providing persistent labels.

## Worked example: Public benefit service

All details are synthetic and illustrative, not observed data.

**Context.** A public benefit service explains eligibility using policy terms. **Observed problem.** Many applicants submit incomplete applications and phone for help. **Assumptions.** Applicants have varied literacy and first languages; some legally required wording must stay; examples help.

**Application.** The team replaces policy jargon with eligibility steps, examples and next actions, keeps the legally required wording nearby rather than removing it, and tests comprehension by asking applicants to explain whether they qualify in sample cases.

**Decision and trade-off.** Before: publish the policy text as guidance. After: publish a plain-language step list with the formal wording linked. The rejected alternative is a rewritten policy that drops required wording. The trade-off is maintaining two layers of content that must stay consistent.

**Verification.** Compare paraphrase accuracy and incomplete application rates before and after, with a guardrail that legal review confirms nothing material was lost. Report observed counts.

## Worked example: Developer tool

All details are synthetic and illustrative, not observed data.

**Context.** A developer tool returns an opaque failure code when a deployment fails. **Observed problem.** Developers open support tickets asking what the code means. **Assumptions.** Internal details such as hostnames and tokens must not be shown; a request ID helps support.

**Application.** The team replaces the code with a message giving the cause in plain terms, safe retry advice and a request ID, and tests whether developers can find the relevant documentation page from the message. Logs keep the sensitive detail.

**Decision and trade-off.** Before: show the raw error. After: show a safe, actionable message with a reference. The rejected alternative is exposing full diagnostics, which risks leaking secrets. The trade-off is that support must use the request ID to retrieve detail.

**Verification.** Track tickets mentioning the error and time to resolution, review a sample of messages for exposed internal data, and test documentation findability with new users. A message that exposes a secret is a release blocker.

## Signals you're doing it right

- Label tests, comprehension results and a terminology list exist and are reviewed by content design and the owning team.
- The team can answer "What should never be shown?" and "Can field purpose be recalled after typing?" with evidence.
- A reviewer can show where **Truncation blindness** would be caught, for example in pseudo-localisation or zoom tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/06-launch-and-go-to-market.md`):** coordinate change messaging and support content.
- **Tech (`../tech/02-security.md`, `../tech/11-api-design-and-integration.md`):** translate safe error codes into actionable language without exposing secrets. Tension to record: helpful detail against information disclosure.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D16 — GOV.UK, Content design guidance](https://www.gov.uk/guidance/content-design)
- [D17 — ISO 24495-1:2023, Plain language (catalogue)](https://www.iso.org/standard/78907.html)
- [D18 — W3C Internationalisation](https://www.w3.org/International/)
