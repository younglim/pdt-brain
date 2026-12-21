---
council: product
domain: stakeholders-and-ethics
title: "Stakeholders and ethics"
summary: "Make accountability, affected stakeholders, dissent, harm assessment and escalation part of product decisions; avoid treating approval as ethical clearance."
keywords: ["stakeholder", "RACI", "DACI", "decision log", "ethics", "consequence scanning", "harm", "fairness", "accountability", "AI governance", "legal review", "escalation"]
use_when: ["Resolve stakeholder conflict", "review ethical risks", "assign decision ownership", "assess responsible AI"]
related: ["../design/07-trust-privacy-and-ai-ux.md", "../tech/03-privacy-and-data.md", "../tech/04-ai-and-llm-engineering.md", "./02-strategy-and-vision.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Stakeholders and ethics

> **Summary:** Stakeholders and ethics make accountability, affected people, dissent, harm assessment and escalation explicit parts of a product decision. The main decision it supports is who decides, who is consulted, what harm is accepted and who owns it, without treating sign-off as ethical clearance.

## Why this matters

Stakeholders and ethics decides whose interests shape a product and who answers for the consequences. A decision can be approved by everyone in the room and still harm people who were never in it. Approval shows that someone agreed; it does not show that the decision is sound, lawful or fair.

Two patterns recur. **Approval theatre** treats a signature as a substitute for evidence, so risks are accepted without being understood. **Missing affected people** consults sponsors and internal teams but not the users, applicants or workers the decision affects. Affected groups include people who cannot easily speak for themselves, front-line staff who deal with the consequences and the team that later has to explain the decision.

In the AI hiring support example below, candidates are the people most affected yet least represented. In the public service example, mandatory digital identity may exclude people who lack documents or devices. Raising these issues before commitment costs a workshop and some uncomfortable conversation. Raising them after launch costs harm, remediation and trust.

## Core principles

### Separate who decides from who is consulted

RACI assigns responsible, accountable, consulted and informed roles. DACI assigns driver, approver, contributors and informed. Both are useful only if exactly one person is accountable or the approver, and if consultation is distinct from decision. Everyone consulted and nobody deciding is a failure mode. Keep a decision log with the evidence considered, the options, the rationale and a dissent record that notes objections and the response.

### Scan for consequences early

Consequence scanning asks what the intended and unintended consequences might be, who is affected, how severe and how likely they are, what mitigations exist and when to escalate. Run it before commitment, when options are still open, and repeat it when scope changes.

### Distinguish ethics, law and controls

An action can be legal and still harmful. A technical control, such as encryption, can protect data without making the use of that data appropriate. Treat ethical harm, legal compliance and technical controls as separate questions with separate owners. Legal applicability depends on jurisdiction and facts, so seek qualified review and record which jurisdiction was assumed. This file is not legal advice.

### Assess harm for groups, not only averages

Evaluate outcomes for relevant groups with privacy safeguards, because an aggregate result can hide harm to a subgroup. Define who accepts residual risk and who can overturn a decision. Ensure participation is genuinely optional where it is described as optional.

### Govern AI-specific risks explicitly

The NIST AI Risk Management Framework organises work into govern, map, measure and manage. Use it to structure review, and name an accountable human for automated decisions. Value sensitive design adds a method for identifying values and stakeholders during design.

## Frameworks and models

- **RACI.** A widely used responsibility matrix whose origin is not firmly established. Failure case: several people marked accountable.
- **DACI (Atlassian practitioner guide).** A decision-making role framework; Atlassian is not claimed as its inventor. Failure case: approver named but not empowered.
- **Consequence scanning (Doteveryone).** A structured workshop for anticipating consequences. Inspect the output and whether actions were assigned. Failure case: a one-off workshop with no follow-through.
- **NIST AI RMF.** A voluntary framework for managing AI risk; check the current version and generative AI profile. Failure case: using it as a compliance certificate.
- **Value sensitive design (Friedman and colleagues).** A research approach for incorporating human values into technology design. Failure case: listing values without trade-off decisions.

## Questions to ask

Accountability:
- What does this approval not establish?
- Who accepts the residual risk, and do they understand it?
- Who can overturn this decision, and by what route?
- What would a critic say, and what is the strongest version of their argument?

Affected people and harm:
- Who cannot represent themselves in this decision?
- What could be harmed at scale, and for whom?
- Which disparity might an average hide?
- Is participation genuinely optional, or is refusal penalised?

Rules and change:
- Which law, policy or rule actually applies here, and how do we know?
- What change would require us to reassess?

## Checklist

Ownership and record:
- [ ] Name one accountable decision maker (evidence: decision record naming the person).
- [ ] Record evidence, risks and decision rationale (evidence: decision log entry).
- [ ] Record objections and the response to each (evidence: dissent section in the log).
- [ ] Assign escalation and review authority (evidence: escalation path in the plan).

Affected people and harm:
- [ ] Map direct and indirect affected groups (evidence: stakeholder map including non-sponsors).
- [ ] Run a consequence scan before commitment (evidence: scan output with owners and dates).
- [ ] Evaluate relevant groups with privacy safeguards (evidence: subgroup outcome review).

Legal and ongoing risk:
- [ ] Validate purpose and appropriate legal basis with qualified input (evidence: reviewer's note).
- [ ] Get qualified review and record the jurisdiction assumed (evidence: recorded jurisdiction).
- [ ] Set risk review triggers and owners (evidence: trigger list and calendar entry).

## Common pitfalls and anti-patterns

- **Approval theatre** — Sign-off replaces evidence. Correct by recording evidence and rationale with the decision.
- **Missing affected people** — Only sponsors are consulted. Correct by mapping direct and indirect groups.
- **Diffused ownership** — Everyone is consulted and nobody decides. Correct by naming one accountable decision maker.
- **Ethics late** — Harm is considered after launch. Correct by running a consequence scan before commitment.
- **Fairness averaging** — Aggregate results obscure subgroup harm. Correct by evaluating relevant groups.
- **Dissent suppression** — Uncomfortable evidence is omitted. Correct by recording objections and responses.
- **Consent laundering** — Consent is used to justify any use. Correct by validating purpose and basis.
- **Automation abdication** — Model decisions lack an accountable human. Correct by naming an owner and an appeal route.
- **Policy assumption** — Jurisdiction or applicability is guessed. Correct by obtaining qualified review.
- **No revisit** — Risks persist as conditions change. Correct by setting review triggers.

## Worked example: AI hiring support

All details are synthetic and illustrative, not observed data. Hiring-related automation is regulated in many jurisdictions; obtain qualified review.

**Context.** A company proposes an AI tool to help recruiters shortlist applicants. **Observed problem.** Recruiters are overloaded and the tool could rank candidates in ways nobody can explain. **Assumptions.** Historical hiring data may reflect past bias; recruiters may over-trust rankings; candidates have no visibility.

**Application.** The team maps candidates, recruiters and hiring managers as stakeholders, prohibits unsupported ranking, tests for differences in error rates between groups with privacy safeguards, and provides a human review and an appeal route for candidates. The residual risk and the approval owner are recorded.

**Decision and trade-off.** Before: an automatic score used to filter applications. After: a summariser that highlights evidence for recruiters, who decide. The rejected alternative is automatic filtering. The trade-off is less time saved.

**Verification.** Review group-level error differences on a test set against a pre-agreed threshold, sample recruiter decisions to see whether the tool is over-relied on, and track appeals. Any unresolved disparity above the threshold is escalated to the accountable owner before launch.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service plans to require a digital identity to apply. **Observed problem.** Some applicants lack devices, documents or confidence. **Assumptions.** The service has a duty to remain accessible; an assisted route is feasible; abandonment can be measured by access need with safeguards.

**Application.** The team consults affected groups and the staff who support them, preserves an assisted route and measures abandonment by access need. A named senior owner accepts or rejects residual risk and the decision is logged with dissent.

**Decision and trade-off.** Before: mandate digital identity for all. After: offer digital identity as the main route with an assisted alternative. The rejected alternative is a mandatory digital-only route. The trade-off is higher running cost and slower fraud-check automation.

**Verification.** Track completion and abandonment by access need and assisted-route processing times, with a guardrail that no group's outcome is worse than an agreed threshold. Review at set triggers.

## Signals you're doing it right

- A decision log with a named accountable owner, evidence, dissent and review triggers exists and is reviewed by product leadership and relevant specialists.
- The team can answer "Which rule actually applies?" and "What change requires reassessment?" with a named reviewer and record.
- A reviewer can show where **Automation abdication** would be caught, for example through a named human owner and appeal route.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** ensure user control, comprehensible disclosures and meaningful recourse.
- **Tech (`../tech/03-privacy-and-data.md`, `../tech/04-ai-and-llm-engineering.md`):** provide data flows, risk evidence and control owners before a decision. A technical review cannot itself resolve an ethical question.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [P20 — Atlassian, DACI decision-making framework](https://www.atlassian.com/team-playbook/plays/daci)
- [P21 — Doteveryone, Consequence Scanning (creator resource)](https://doteveryone.org.uk/project/consequence-scanning/)
- [T4 — NIST AI RMF and GenAI profile](https://www.nist.gov/itl/ai-risk-management-framework)
- [D7 — Friedman et al., Value Sensitive Design, author research group](https://vsdesign.org/)
