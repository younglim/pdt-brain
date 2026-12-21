---
council: design
domain: user-research
title: "User research"
summary: "Plan ethical, credible research that reveals behaviours and constraints, and turn observations into appropriately bounded insights and design decisions."
keywords: ["research", "recruitment", "contextual inquiry", "interview", "observation", "affinity mapping", "persona", "archetype", "sampling", "bias", "consent", "synthesis"]
use_when: ["Plan user interviews", "recruit participants", "analyse qualitative evidence", "investigate workflow friction"]
related: ["../product/01-problem-discovery.md", "./02-inclusive-design.md", "./08-usability-testing-and-validation.md", "../tech/03-privacy-and-data.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# User research

> **Summary:** User research plans ethical, credible studies that reveal what people do and what constrains them, then turns observations into bounded insights and design decisions. The main decision it supports is which method, sample and consent approach will answer a pending question without overclaiming.

## Why this matters

User research decides what the team can responsibly claim about people. A study that recruits only accessible participants, or asks prompts that prescribe answers, produces confident findings about the wrong people. The cost appears later as redesign, support demand and exclusion of groups nobody asked.

Two failure patterns recur. **Convenience sampling** recruits whoever is easy to reach, so harder-to-reach users, often those with the greatest need, are missing. A **leading script** signals the expected answer, so participants agree rather than describe. Both affect designers who rely on the findings, product managers who prioritise from them and the users who live with the result.

In the public service example below, recruiting only independent applicants would hide the friction assisted applicants face. In the B2B SaaS example, interviewing only administrators would miss how analysts actually work at month end. Planning sampling and consent up front costs days. Discovering the gap after launch costs rework and trust.

## Core principles

### Choose the method by the question

Generative research explores problems and behaviours; evaluative research tests a specific design (see `./08-usability-testing-and-validation.md`). Interviews explain motives and recalled events, contextual inquiry observes work in its setting, diary studies capture behaviour over time, and surveys estimate how common something is. Match method to question and say what each cannot show: interviews cannot give prevalence, and surveys rarely explain why.

### Plan the sample and consent

Build a sampling matrix of the characteristics that matter to the decision, such as experience, access needs, channel and context, and record gaps honestly. Consent must be informed, accessible and revocable: state what is collected, why, how long it is kept and how to withdraw. Collect only what the question needs, and set a deletion date before recruiting (see `../tech/03-privacy-and-data.md`).

### Keep observation, interpretation and recommendation apart

Write what was seen or said, then what it might mean, then what to do. Preserve contradictory evidence and name who dissented. This lets others challenge an interpretation without discarding the observation.

### Bound what qualitative evidence can claim

Affinity clustering groups observations into themes. Archetypes or personas should be built from observed patterns and link back to evidence. A qualitative sample does not support statements about how many people behave a certain way. Use labels such as "observed in 5 of 8 sessions" and avoid percentages that imply a population rate.

### Deliver a readout tied to a decision

A good readout states the decision the research informs, the evidence, its limits and the recommended change. If no decision will change, the study should not run.

## Frameworks and models

- **Generative and evaluative research.** An established distinction for choosing what a study is for. Inspect the research question and the decision it feeds. Failure case: running an evaluative test of a design when the problem is not yet understood.
- **Contextual inquiry (Beyer and Holtzblatt).** Supports observing work in its real setting with the participant as expert. Assumes access to the setting. Inspect field notes and workflow models. Failure case: observing a staged task that hides interruptions.
- **Affinity diagram or KJ method (Kawakita).** Supports collaborative clustering of observations. Inspect whether notes trace to sessions. Failure case: the loudest voice sets the themes.
- **Personas (Cooper).** Supports communicating patterns of goals and behaviour. Practitioner tool whose value depends on evidence behind it. Failure case: invented traits treated as findings.
- **GOV.UK service manual guidance.** Public-sector practitioner guidance on researching with users, including those with access needs. Use as a practice example, not a universal rule.

## Questions to ask

Sampling and bias:
- Which users are hard to reach, and what would it take to include them?
- What language in our prompts could bias responses?
- Which trait in this archetype is supported by observed evidence?
- What contradicts the emerging theme?

Method and evidence:
- What can be observed directly instead of recalled?
- Can this method estimate frequency, or only describe variety?
- What will change if we learn this?

Ethics and burden:
- What are participants actually agreeing to, and can they withdraw easily?
- Which data we plan to collect is unnecessary?
- How is participant burden reduced, and how do participants see the benefit?

## Checklist

Planning:
- [ ] Document recruitment coverage and gaps (evidence: sampling matrix with unmet cells stated).
- [ ] Tie each research question to a pending decision (evidence: question-to-decision table).
- [ ] Plan accessible participation, including formats, timing and feedback (evidence: accommodation plan).

Fieldwork:
- [ ] Pilot neutral prompts and remove leading wording (evidence: reviewed script).
- [ ] Observe relevant real or simulated tasks, not only interviews (evidence: observation notes).
- [ ] Record informed consent and the withdrawal process (evidence: consent record).
- [ ] Set collection limits and a deletion date (evidence: data plan approved by privacy owner).

Synthesis:
- [ ] Link archetypes to observed patterns (evidence: trace from persona trait to session notes).
- [ ] Preserve the evidence trail and dissent (evidence: readout with contrary cases).
- [ ] Label qualitative claims and their limits (evidence: wording reviewed in readout).

## Common pitfalls and anti-patterns

- **Convenience sampling** — Only accessible participants are recruited, so excluded groups go unheard. Correct by documenting coverage and recruiting for gaps.
- **Leading script** — Prompts prescribe answers. Correct by piloting neutral wording.
- **Self-report only** — Memory differs from behaviour. Correct by observing real or simulated tasks.
- **Consent ambiguity** — Participants lack a clear choice. Correct by recording informed consent and withdrawal.
- **Data overcollection** — Sensitive recordings are retained unnecessarily. Correct by setting limits and a deletion date.
- **Persona fiction** — Invented traits become evidence. Correct by linking each trait to observations.
- **Affinity authority** — The loudest researcher controls themes. Correct by clustering independently before comparing.
- **Small-sample prevalence** — Qualitative themes are treated as rates. Correct by labelling claims and using suitable methods for frequency.
- **Research theatre** — Findings have no decision path. Correct by tying each question to a decision.
- **Extractive research** — Participants never see benefit. Correct by sharing outcomes and reducing burden.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service redesigns an application form. **Observed problem.** Completion is lower than expected and call volume is high, but reasons are unknown. **Assumptions.** Assisted and independent applicants face different friction; dummy data can reproduce real tasks safely.

**Application.** The team recruits both assisted and independent applicants, including people with access needs, using a sampling matrix. Participants complete the application with safe dummy data while researchers observe. Notes separate what was seen, such as a participant re-entering an address, from interpretation, such as unclear guidance, and from recommendations.

**Decision and trade-off.** Before: shorten the form based on staff opinion. After: rewrite the guidance for the three points where observed friction clustered, and keep the assisted route. The rejected alternative is the shortened form, which would remove fields still required. The trade-off is a longer fix cycle for clearer evidence.

**Verification.** Re-test with a new small group and track completion and assisted-channel contacts by group, with a guardrail that no group does worse. Report observed counts rather than percentages.

## Worked example: B2B SaaS

All details are synthetic and illustrative, not observed data.

**Context.** A SaaS reporting product wants to improve month-end close. **Observed problem.** Administrators describe the process one way; support tickets suggest another. **Assumptions.** Analysts and administrators have different workflows; interviewing both separately reveals the difference.

**Application.** Researchers observe analysts during month-end, interview administrators separately, cluster evidence by workflow stage and then validate the emerging archetypes in follow-up sessions. The current workflow is compared with a proposed intervention, and the decision to build is made conditional on what the validation shows.

**Decision and trade-off.** Before: build an administrator dashboard. After: prioritise an analyst-facing reconciliation view, because most observed delays occurred there. The rejected alternative is the dashboard. The trade-off is delaying a request from a senior stakeholder.

**Verification.** Observe time to complete a close task with a prototype against the current workflow, using a pre-agreed threshold, and add a guardrail for errors found later. Treat the threshold as a proposal.

## Signals you're doing it right

- The recruitment matrix and deletion plan exist and are reviewed by research and privacy owners.
- The team can say what will change if it learns the finding, and how participant burden was reduced, with evidence.
- Claims in readouts are labelled by strength, and a reviewer can show where **Small-sample prevalence** would be caught.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/01-problem-discovery.md`):** agree the decision and target outcome. Research owns method, sampling and evidence limits; product owns the decision to invest.
- **Tech (`../tech/03-privacy-and-data.md`):** define safe recording, storage and deletion before recruitment. Tension to record: richer recordings against data minimisation.
- **Design (`./02-inclusive-design.md`):** coordinate recruitment of people with relevant lived experience.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D1 — GOV.UK Service Manual](https://www.gov.uk/service-manual)
- [D2 — Beyer and Holtzblatt, Contextual Design (publisher)](https://www.sciencedirect.com/book/9781558604117/contextual-design)
- [D3 — Alan Cooper, About Face (publisher)](https://www.wiley.com/en-us/About+Face%3A+The+Essentials+of+Interaction+Design%2C+4th+Edition-p-9781118766576)
- [D4 — ASQ, Affinity Diagram (KJ method)](https://asq.org/quality-resources/affinity)
