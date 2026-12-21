---
council: tech
domain: supply-chain-and-release
title: "Supply chain and release integrity"
summary: "Protect source, dependencies, builds and release artifacts from tampering; verify provenance and manage vulnerabilities across the lifecycle."
keywords: ["supply chain", "SBOM", "SLSA", "provenance", "attestation", "lockfile", "dependency pinning", "signing", "CI hardening", "vulnerability", "artifact", "digest"]
use_when: ["Harden CI", "review dependency risk", "verify release artifact", "plan vulnerability management"]
related: ["./02-security.md", "./07-delivery-and-devops.md", "./09-code-quality-and-maintainability.md", "../product/07-stakeholders-and-ethics.md", "../design/06-visual-and-design-systems.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Supply chain and release integrity

> **Summary:** Supply chain and release integrity protects source code, dependencies, builds and release artifacts from tampering, and lets consumers verify where an artifact came from. The main decision it supports is which controls make a release trustworthy and how vulnerabilities are triaged and fixed across its lifetime.

## Why this matters

Supply chain and release integrity decides whether what runs in production is what the team intended. Modern software includes many third-party dependencies, build tools and CI actions, any of which can change or be compromised. A weakness anywhere on the path from source to artifact can affect every consumer.

Two patterns recur. A **floating dependency** lets build inputs change silently, so the same commit can produce different results. **Tag trust** refers to a mutable tag or branch instead of an immutable reference, so an upstream owner or attacker can replace what the build pulls. Affected groups include customers who install the artifact, maintainers who must respond to incidents and teams who cannot tell which deployed components are affected by a new vulnerability.

In the developer CLI example below, an unsigned artifact cannot be distinguished from a tampered one. In the internal tool example, a broadly privileged CI credential turns one compromised job into access to everything. Hardening costs setup effort. Recovering from a compromised release costs far more.

## Core principles

### Map trust boundaries along the path

Identify the boundaries between source, dependencies, build and release. Use lockfiles and reviewed update processes for dependencies, refer to third-party CI actions by immutable commit rather than tag, and issue short-lived, narrowly scoped credentials. Run untrusted code, such as pull request builds from forks, in isolated runners without access to secrets.

### Distinguish inventory, provenance and signatures

A software bill of materials (SBOM) lists components, in formats such as SPDX or CycloneDX. Provenance is a signed statement of how an artifact was built: which source, builder and inputs. A signature proves who vouches for an artifact. They answer different questions, and none helps unless something verifies them. Before deploying, verify the signer, the digest and a policy, for example that the artifact came from the expected build. SLSA, version 1.2 of which is approved with Build and Source tracks, gives levels for increasing assurance.

### Triage vulnerabilities by exposure

Severity scores alone do not show risk. Consider whether the vulnerable code is present, reachable and exposed, whether an exploit exists and what the impact would be. Set patch deadlines by risk, plan for upstream fixes and disclosure, and keep a procedure to revoke, rotate and re-release when an artifact or secret is compromised. Review dependency maintenance status and replacement options, since abandoned components accumulate risk.

### Align with secure development frameworks

NIST SSDF 1.1 (SP 800-218) is final; a later revision was listed as a draft at the time of research, so check its status when citing. Treat frameworks as a structure for practices, not as certificates.

## Frameworks and models

- **SLSA v1.2 (community specification).** Levels of build and source integrity. Inspect provenance and verification, not just a claimed level. Failure case: claiming a level without verifying at deploy.
- **NIST SSDF 1.1.** A secure development practice framework. Failure case: treating it as a certification.
- **SPDX and CycloneDX.** Standard SBOM formats. Failure case: generating an SBOM that nobody checks.
- **Sigstore.** Tooling for signing and verifying artifacts. Failure case: signing without enforcing verification.
- **OpenSSF Scorecard.** Automated checks of a project's security practices. A signal, not a guarantee.

## Questions to ask

Inputs and builds:
- Can the same commit resolve to different dependencies on different days?
- Can an upstream owner replace the reference we pull?
- What can code from a pull request access during a build?
- What inputs and which builder produced this artifact?

Trust and verification:
- Who is trusted to sign, and how is that checked before deploy?
- Can a consumer extract secrets from the artifact or build logs?

Vulnerabilities:
- Which deployed component is affected by this advisory?
- Is the vulnerable code used and exposed in our deployment?
- Who fixes it upstream, and how are our consumers warned and protected?

## Checklist

Inputs:
- [ ] Use a lockfile and a reviewed update process (evidence: lockfile in source control and update pull requests).
- [ ] Pin third-party CI actions to a reviewed commit (evidence: workflow files referencing full commit hashes).
- [ ] Review maintenance status and replacement options for key dependencies (evidence: dependency review notes).

Build and release:
- [ ] Scope credentials and isolate untrusted jobs (evidence: runner and permission configuration).
- [ ] Generate an SBOM per artifact and scan it against policy (evidence: SBOM and scan report).
- [ ] Generate and verify an attestation of provenance (evidence: attestation verified in the pipeline).
- [ ] Verify signer, digest and policy before deploy (evidence: verification step in the deployment pipeline).
- [ ] Scan images or packages and build logs for secrets (evidence: scan results).

Response:
- [ ] Prioritise vulnerabilities using reachability and impact (evidence: triage record with reasoning).
- [ ] Document the revoke, rotate and re-release procedure and rehearse it (evidence: runbook and rehearsal record).

## Common pitfalls and anti-patterns

- **Floating dependency** — Build inputs change silently. Correct by using a lockfile and a reviewed update process.
- **Tag trust** — Mutable tags replace immutable references. Correct by pinning to a commit or digest.
- **SBOM theatre** — Inventory is never checked. Correct by scanning SBOMs against policy.
- **Signature without verification** — Signing offers no enforcement. Correct by verifying signer and digest before deploy.
- **Provenance claim** — Build origin is asserted without evidence. Correct by generating and verifying attestations.
- **Overprivileged runner** — A CI compromise grants broad access. Correct by scoping credentials and isolating jobs.
- **Secret in artifact** — The build embeds a credential. Correct by scanning artifacts and logs.
- **Abandoned dependency** — An unsupported component accumulates risk. Correct by reviewing maintenance and alternatives.
- **CVSS-only triage** — Exploitability and exposure are ignored. Correct by prioritising with reachability and impact.
- **No revocation** — A compromised artifact remains trusted. Correct by documenting revoke, rotate and re-release.

## Worked example: Developer CLI

All details are synthetic and illustrative, not observed data.

**Context.** A team publishes a command-line tool that developers download and run. **Observed problem.** Users cannot tell whether a downloaded binary is genuine, and dependencies float between builds. **Assumptions.** Builds run in CI; users can verify signatures with documented steps; a compromised release would run on developer machines.

**Application.** The team locks dependencies, builds the artifact in an isolated runner, generates an SBOM and provenance attestation, signs the artifact and verifies the digest before publishing. It publishes a checksum and verification instructions with each release.

**Decision and trade-off.** Before: upload a binary built on a maintainer's machine. After: a reproducible CI build with signing and provenance. The rejected alternative is a checksum alone, which does not show who produced it. The trade-off is pipeline complexity and a need to manage signing identities.

**Verification.** Test that a deliberately tampered artifact is rejected by the verification step, that the SBOM lists the locked dependencies and that a build from a clean checkout gives the same digest where reproducibility is claimed. Any verification bypass is a release blocker.

## Worked example: Internal tool

All details are synthetic and illustrative, not observed data.

**Context.** An internal tool's CI uses a long-lived, broadly privileged credential and several third-party actions referenced by tag. **Observed problem.** A review shows any job could use the credential, and a tag could be repointed. **Assumptions.** The platform supports workload identity; actions can be pinned to commits; credentials can be rotated.

**Application.** The team replaces broad credentials with workload identity and scoped permissions, reviews the third-party actions and pins them to immutable commits, rotates existing credentials and rehearses a compromise response.

**Decision and trade-off.** Before: a shared secret for all jobs. After: per-job, short-lived access with minimum scope. The rejected alternative is keeping the secret and adding monitoring. The trade-off is effort to update actions when they change.

**Verification.** Check that workflows reference full commit hashes, that a job without the deploy permission cannot deploy and that the rotation and revocation rehearsal completes within a target time. An unpinned action in a release workflow fails review.

## Signals you're doing it right

- Lockfiles, pinned actions, an SBOM per artifact and verified attestations exist and are reviewed by engineering and security.
- The team can answer "Is vulnerable code used and exposed?" and "How are consumers warned and protected?" with triage records and advisories.
- A reviewer can show where an **Abandoned dependency** would be caught, for example in a maintenance review.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/07-stakeholders-and-ethics.md`):** decide exposure and risk acceptance with a named accountable owner.
- **Design (`../design/06-visual-and-design-systems.md`):** verify shared component dependency versions and the effect of migrations on accessibility. Tension to record: fast updates against verification effort.
- **Tech (`./02-security.md`, `./07-delivery-and-devops.md`):** general security controls and the delivery pipeline are owned there.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [T12 — NIST SSDF SP 800-218 v1.1 (final)](https://csrc.nist.gov/pubs/sp/800/218/final)
- [T31 — SLSA v1.2 approved specification](https://slsa.dev/spec/v1.2/)
- [T32 — SPDX specifications](https://spdx.dev/use/specifications/)
- [T33 — CycloneDX specifications](https://cyclonedx.org/specification/overview/)
- [T34 — Sigstore documentation](https://docs.sigstore.dev/)
- [T35 — OpenSSF Scorecard](https://scorecard.dev/)
