---
council: tech
domain: mobile-and-client-engineering
title: "Mobile and client engineering"
summary: "Build dependable, accessible clients across device constraints, platform lifecycles, intermittent connectivity, secure storage and backward-compatible backend releases."
keywords: ["mobile", "client", "offline-first", "synchronisation", "device storage", "permissions", "background task", "app lifecycle", "compatibility", "battery", "network", "crash"]
use_when: ["Design offline mobile feature", "review device data storage", "plan app release", "support older devices"]
related: ["../design/02-inclusive-design.md", "../design/03-accessibility-wcag.md", "./05-reliability-and-performance.md", "./07-delivery-and-devops.md", "./03-privacy-and-data.md", "../product/10-segments-and-market-expansion.md", "../product/06-launch-and-go-to-market.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Mobile and client engineering

> **Summary:** Mobile and client engineering builds apps and other installed clients that keep working on varied devices, interrupted networks and changing platform rules, while protecting stored data and staying compatible with the backend. The main decision it supports is which versions, devices and offline behaviours the client must support, and how releases reach users safely.

## Why this matters

Mobile and client engineering decides how well a product works in the conditions people actually have: older phones, weak signal, low battery and an operating system that can pause or end the app at any time. Unlike a web page, an installed client stays at whatever version the user has until they update.

Two patterns recur. The **always-online assumption** makes basic tasks fail when the connection drops, so people lose work or cannot act. **Conflict overwrite** lets synchronisation silently replace one person's changes with another's. Affected groups include users with poor connectivity or older devices, people who depend on native assistive technology and support teams handling lost data.

In the fitness app example below, a run recorded in a tunnel must survive a lost connection. In the public service example, older devices and app versions must still work. Planning these cases costs design and test effort. Fixing them after release is slow, because an installed app cannot be changed instantly.

## Core principles

### Model the client's environment

Describe the lifecycle: launch, background, suspension and termination by the operating system. Decide which platform versions and devices are supported, what works offline and what the network assumptions are. Define local persistence, an offline queue, synchronisation with a conflict rule, such as last writer wins, merge or ask the user, and a retry policy with backoff. Make sync idempotent so retries do not duplicate records (see `./10-tech-pitfalls.md` and `./05-reliability-and-performance.md`).

### Minimise permissions and protect local data

Ask for permissions only when needed, in context, and make the app work reasonably if the user declines. Store secrets and sensitive data in platform secure storage, and review what goes into device backups. Consider what data remains on the device and for how long (see `./03-privacy-and-data.md`). Minimise battery and background work, for example by avoiding unnecessary polling or sensor use, and handle interruption and resume correctly.

### Build native accessibility, not web rules copied

Native platforms have their own accessibility semantics and assistive technologies, such as VoiceOver on iOS and TalkBack on Android. W3C's WCAG2ICT is informative guidance on applying WCAG concepts to non-web software, but platform guidelines and testing with native tools are essential (see `../design/03-accessibility-wcag.md`). Test text scaling, dark mode, reduced motion and screen readers on real devices.

### Release for compatibility and recovery

An installed app cannot be recalled instantly. Use phased store releases, keep the backend compatible with supported older versions, define a minimum supported version and an update grace policy, and use remote configuration or a kill switch for server-side mitigation. Plan how already-updated clients recover from a bad release (see `./07-delivery-and-devops.md` and `../product/06-launch-and-go-to-market.md`). Test on representative older and low-end devices, under interruption and reconnection.

## Frameworks and models

- **Apple Human Interface Guidelines and platform guidance.** Official design and behaviour guidance for Apple platforms. Failure case: ignoring platform conventions users already know.
- **Android architecture and quality guidelines.** Official guidance for Android apps. Failure case: applying guidance without checking the supported API levels.
- **Offline-first patterns (Android guidance).** Treat local data as the source of truth and synchronise in the background. Failure case: no plan for conflicts.
- **WCAG2ICT (W3C).** Informative guidance for applying WCAG to non-web ICT. Not a native platform standard. Failure case: assuming it replaces testing with native assistive technology.

## Questions to ask

Offline and sync:
- What works without connectivity, and what clearly tells the user it cannot?
- Whose change wins in a conflict, and does the user see it?
- What happens if the app is killed halfway through an upload or write?

Permissions and data:
- What does the app do if the user declines a permission?
- What data remains on the device, in backups and in logs?
- What background work continues without the user seeing it, and what does it cost in battery?

Compatibility and release:
- Which devices and platform versions are excluded by our support policy, and who is affected?
- Can an old client still function when the backend changes?
- How do already-updated clients recover from a bad release?
- How does VoiceOver or TalkBack expose this task?

## Checklist

Resilience:
- [ ] Test offline states and reconnection (evidence: tests with network off, flaky and restored).
- [ ] Define a conflict resolution rule and test concurrent edits (evidence: conflict test cases and documented rule).
- [ ] Test pause, termination and resume at key steps (evidence: lifecycle test results).
- [ ] Profile battery and background work (evidence: profiling report on target devices).

Privacy and security:
- [ ] Request minimum permissions in context (evidence: permission inventory with purposes).
- [ ] Use platform secure storage and review backups (evidence: storage review).

Compatibility and release:
- [ ] Test on representative supported and older devices (evidence: device matrix and results).
- [ ] Define a compatibility and update grace policy (evidence: published minimum version policy).
- [ ] Use phased rollout and safe server-side recovery (evidence: rollout plan and tested kill switch).
- [ ] Test native assistive technology and platform controls (evidence: VoiceOver and TalkBack test logs).

## Common pitfalls and anti-patterns

- **Always-online assumption** — Loss of connection blocks a basic task. Correct by testing offline states and reconnection.
- **Conflict overwrite** — Sync silently loses user work. Correct by defining and testing a conflict rule.
- **Permission grab** — Excessive permissions are requested early. Correct by requesting minimum permissions in context.
- **Insecure local store** — Secrets persist without protection. Correct by using platform secure storage.
- **Lifecycle blindness** — Backgrounding interrupts an operation. Correct by testing pause, termination and resume.
- **Battery drain** — Polling or sensors run unnecessarily. Correct by profiling battery and background work.
- **Latest-device bias** — Old hardware cannot meet demands. Correct by testing representative supported devices.
- **Forced update surprise** — The backend breaks older installed versions. Correct by defining compatibility and an update grace policy.
- **Store rollback fantasy** — Installed versions cannot instantly revert. Correct by phased rollout and server-side recovery.
- **Native accessibility gap** — Web rules are copied without platform semantics. Correct by testing native assistive technology.

## Worked example: Fitness app

All details are synthetic and illustrative, not observed data.

**Context.** A fitness app records runs, often in areas with poor signal. **Observed problem.** Activities recorded without connectivity sometimes vanish or appear twice after reconnection. **Assumptions.** The app can store activities locally; the server accepts uploads with a client-generated identifier; location permission is needed only while recording.

**Application.** The app persists activity data locally as it is recorded, syncs in the background with deduplication by identifier and a documented conflict policy, and requests location permission in context when the user starts a run. The team tests interrupted networks, low battery and a screen reader through the recording flow.

**Decision and trade-off.** Before: upload at the end of the run and discard on failure. After: local-first recording with background sync. The rejected alternative is requiring a connection to start a run. The trade-off is added local storage handling and a more complex sync design.

**Verification.** Record runs with the network disabled, then restore it, and confirm each run appears exactly once. Kill the app mid-run and confirm recovery, and check that a VoiceOver or TalkBack user can start, pause and finish a run. Any lost or duplicated activity is a defect.

## Worked example: Public service mobile app

All details are synthetic and illustrative, not observed data.

**Context.** A public service app lets people check and update their case. **Observed problem.** Many users have older phones, limited data and older app versions. **Assumptions.** The backend can support several app versions; accessible authentication is required; a low-data mode is feasible.

**Application.** The team supports older devices and app versions by policy, provides accessible authentication and a low-data mode, and uses a staged release with crash metrics and backend compatibility.

**Decision and trade-off.** Before: target recent devices and require a forced update on each release. After: a defined support window, compatible backend and a grace period. The rejected alternative is forcing every user onto the latest version at once. The trade-off is maintaining compatibility code for longer.

**Verification.** Test the core tasks on a matrix of older devices and versions, compare crash-free usage and support contacts between release stages and confirm native screen reader tasks pass. Pause the rollout if crash metrics breach the agreed threshold.

## Signals you're doing it right

- A device and version support policy, offline and lifecycle test results, a permission inventory and native assistive technology test logs exist and are reviewed by engineering and design.
- The team can answer "How do already-updated clients recover?" and "How does VoiceOver or TalkBack expose this task?" with tests and a recovery plan.
- A reviewer can show where a **Forced update surprise** would be caught, for example in backend compatibility tests against older versions.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/10-segments-and-market-expansion.md`, `../product/06-launch-and-go-to-market.md`):** set the supported device and version policy, staged rollout and service commitments. Tension to record: broad support against maintenance cost.
- **Design (`../design/02-inclusive-design.md`, `../design/03-accessibility-wcag.md`):** verify native accessibility, offline states and permission experience with representative users.
- **Tech (`./07-delivery-and-devops.md`, `./05-reliability-and-performance.md`):** delivery and reliability practices apply to client releases.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; vendor guidance changes often, so re-check availability, edition and claims during subject review.

- [T54 — Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [T55 — Android developer architecture guidance](https://developer.android.com/topic/architecture)
- [T56 — Android offline-first guidance](https://developer.android.com/topic/architecture/data-layer/offline-first)
- [D31 — W3C WCAG2ICT, informative guidance for non-web ICT](https://www.w3.org/TR/wcag2ict-22/)
