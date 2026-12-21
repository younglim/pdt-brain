---
council: tech
domain: ai-and-llm-engineering
title: "AI and LLM engineering"
summary: "Build AI-assisted features with bounded trust, validated output, measurable quality, data protection and safe failure; separate retrieval, generation and actions."
keywords: ["LLM", "RAG", "prompt injection", "grounding", "provenance", "evaluation", "hallucination", "output validation", "tool calling", "model fallback", "latency", "token cost"]
use_when: ["Design RAG system", "review AI assistant risk", "evaluate LLM outputs", "control model cost and actions"]
related: ["./02-security.md", "./03-privacy-and-data.md", "../design/07-trust-privacy-and-ai-ux.md", "../product/07-stakeholders-and-ethics.md", "./05-reliability-and-performance.md", "../product/01-problem-discovery.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# AI and LLM engineering

> **Summary:** AI and LLM engineering builds model-assisted features with bounded trust, validated output, measured quality, data protection and safe failure. The main decision it supports is which parts of a feature the model may influence, which it may never control, and what evidence shows the feature is good enough to release.

## Why this matters

AI and LLM engineering decides how much authority a language model has over data, decisions and actions. A model produces fluent text whether or not it is correct, and it can be steered by content it reads. Engineering controls, not the model's good behaviour, have to set the limits.

Two patterns recur. **Instruction confusion** lets retrieved or user-supplied text act as instructions, so a document can redirect the system (prompt injection). **Cross-tenant retrieval** runs a similarity search over a shared index without applying access rules, so one customer's content can surface for another. Affected groups include customers whose data leaks, users who act on wrong output and teams who face unbounded cost.

In the support ticket summariser example below, a malicious ticket could try to change the summary. In the developer copilot example, an unrestricted tool could expose secrets or change code. Setting boundaries early costs design effort. Incidents involving data or actions cost much more.

## Core principles

### Separate ingest, retrieval, generation and action

Map each stage and how far its input is trusted. Treat retrieved text, user input and tool results as untrusted data, not instructions. Keep trusted instructions separate and test resistance to prompt injection. Use the current OWASP GenAI LLM Top 10 2026 and, for agents, the separate Agentic Applications list as awareness prompts, and do not rely on risk numbers from older editions.

### Ground and attribute answers in retrieval

For retrieval-augmented generation (RAG), apply access control before retrieval so that only authorised content can enter the context. Record provenance, source version and date, handle stale or deleted content, and allow the system to abstain when evidence is missing. Show sources so people can check claims (see `../design/07-trust-privacy-and-ai-ux.md`).

### Validate output and limit agency

Validate model output against a schema and business rules on the server before it reaches other systems, because a well-formed answer can still be wrong or unsafe. Allowlist tools, run them in a sandbox with least privilege, and require confirmation for writes or irreversible actions. Fallback models must preserve the same safety and permission guarantees.

### Evaluate with labelled, held-out data

Build an evaluation set covering relevance, factual accuracy, refusal, injection, tenant isolation, cost, latency and fallback behaviour. Keep evaluation cases separate from tuning data to avoid leakage, version the model, prompt, index and dataset, and re-run on change. Measure whether human review actually catches errors, since a rubber-stamp reviewer provides no protection.

### Bound cost and latency

Set input and output budgets, quotas, timeouts and a worst-case cost estimate. Unbounded context inflates cost and delay (see `./05-reliability-and-performance.md`).

## Frameworks and models

- **OWASP GenAI LLM Top 10 2026.** An awareness list of LLM application risks. Not a verification standard; cite the edition. Failure case: treating the list as a checklist of completeness.
- **NIST AI RMF and generative AI profile.** A voluntary risk management framework; check the current version. Failure case: using it as a compliance certificate.
- **Retrieval-augmented generation (Lewis et al., 2020).** The original paper on combining retrieval with generation. Supports grounding but does not guarantee correctness.
- **Retrieval and grounded evaluation.** Established information retrieval metrics, such as precision, recall and rank-based measures, adapted for model output. Failure case: evaluating only on questions the system already handles.
- **NIST SP 800-218A.** Secure development practices for generative AI; check the current status when citing.

## Questions to ask

Trust and isolation:
- Can a document or message override the system's policy or instructions?
- Can another tenant's chunk ever surface in this context?
- Which policy or source has been superseded, and does the index still hold it?

Output and action:
- Which claims in the output lack supporting evidence?
- What happens if output is malformed, unsafe or empty?
- What irreversible action is possible, and who confirms it?
- Does the fallback model preserve the same guarantees?

Evidence and cost:
- Is the test set independent of what we optimised against?
- What is the worst-case cost of a single request or a day of traffic?
- Can a human reviewer actually detect errors with the time and evidence given?

## Checklist

Trust boundaries:
- [ ] Separate trusted instructions from untrusted content, and test injection resistance (evidence: injection test suite results).
- [ ] Apply access control before retrieval and test tenant isolation (evidence: cross-tenant retrieval tests).
- [ ] Track source version, date and deletion (evidence: index metadata and deletion test).

Output and tools:
- [ ] Validate schema and business rules on the server (evidence: validation tests with malformed output).
- [ ] Allowlist tools and require confirmation for writes (evidence: tool permission list and confirmation tests).
- [ ] Test fallback quality and permissions (evidence: fallback test results).

Evaluation and operations:
- [ ] Score factual grounding and abstention on labelled cases (evidence: evaluation report).
- [ ] Separate held-out evaluations and version datasets (evidence: dataset versions and split record).
- [ ] Set input and output budgets, quotas and timeouts (evidence: configuration and cost alerts).
- [ ] Provide provenance and measure whether human override is effective (evidence: reviewer error-catch sample).

## Common pitfalls and anti-patterns

- **Instruction confusion** — Retrieved text controls the agent. Correct by separating instructions from untrusted content and testing injection.
- **Cross-tenant retrieval** — Similarity search ignores access. Correct by filtering by authorisation before retrieval.
- **Hallucination acceptance** — A fluent answer is mistaken for truth. Correct by scoring grounding and abstention.
- **Schema trust** — Model output is passed directly to other systems. Correct by server-side validation.
- **Excessive agency** — Tools exceed task authority. Correct by allowlists and confirmation.
- **Stale knowledge** — Outdated chunks are presented as current. Correct by tracking source version and date.
- **Eval leakage** — Test prompts appear in tuning data. Correct by keeping held-out sets.
- **Fallback mismatch** — A cheaper model silently changes safety. Correct by testing fallbacks.
- **Token blowout** — Unbounded context inflates cost and delay. Correct by budgets and quotas.
- **Human rubber stamp** — The reviewer lacks time or evidence. Correct by providing provenance and measuring effectiveness.

## Worked example: Support ticket summariser

All details are synthetic and illustrative, not observed data.

**Context.** A B2B support tool summarises ticket threads for agents using a language model. **Observed problem.** Agents want speed but one ticket contains text addressed to the model, trying to alter the summary. **Assumptions.** Tickets contain customer content that must stay within the tenant; agents edit before sending; no automatic replies.

**Application.** The system retrieves only tickets the agent is authorised to see, treats ticket text as data, cites the messages behind each point, validates the output format, and keeps a human edit step with no automatic send. The evaluation set includes omission, invented-fact and injection cases.

**Decision and trade-off.** Before: pass the whole thread into the prompt and show the answer. After: scoped retrieval with citations and validation. The rejected alternative is sending summaries directly to customers. The trade-off is slower responses and less automation.

**Verification.** Run the held-out evaluation for omissions and invented facts against pre-agreed thresholds, run injection and cross-tenant tests in the release pipeline, and sample agent edits after launch. A successful cross-tenant retrieval blocks release.

## Worked example: Developer copilot

All details are synthetic and illustrative, not observed data.

**Context.** A copilot suggests code changes in a developer's repository. **Observed problem.** Suggestions can touch files with secrets and can run commands. **Assumptions.** Developers review diffs; the repository has tests and static checks; secrets exist in the environment.

**Application.** The copilot proposes a patch in a sandbox with an explicit diff, runs tests and static checks, restricts tools and hides secrets from the model, and requires the developer's approval before applying changes.

**Decision and trade-off.** Before: allow the tool to edit files and run commands directly. After: propose in a sandbox and apply only on approval. The rejected alternative is autonomous editing. The trade-off is added friction for each change.

**Verification.** Track suggestion acceptance and regressions after acceptance, test that secrets never appear in prompts or logs, and check that every write required approval. Treat any secret exposure as a release blocker.

## Signals you're doing it right

- Injection and tenant isolation tests, a versioned evaluation set and a tool permission list exist and are reviewed by engineering and security.
- The team can answer "What is the worst-case cost?" and "Can a human meaningfully detect errors?" with evidence.
- A reviewer can show where **Fallback mismatch** would be caught, for example in fallback tests.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/01-problem-discovery.md`, `../product/07-stakeholders-and-ethics.md`):** validate value, acceptable error rates and harm boundaries before automation.
- **Design (`../design/07-trust-privacy-and-ai-ux.md`):** expose provenance, correction and human approval that match the real tool permissions. Tension to record: smooth experience against visible limits.
- **Tech (`./02-security.md`, `./03-privacy-and-data.md`):** security and privacy own the general controls.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T18 — OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
- [T4 — NIST AI RMF and GenAI profile](https://www.nist.gov/itl/ai-risk-management-framework)
- [T19 — OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/top-10-for-agentic-applications-2026/)
- [T20 — NIST SP 800-218A, secure development practices for generative AI and dual-use foundation models](https://csrc.nist.gov/pubs/sp/800/218/a/final)
- [R1 — Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020)](https://arxiv.org/abs/2005.11401)
