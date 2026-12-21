---
council: design
domain: localisation-and-global-experience
title: "Localisation and global experience"
summary: "Design content, layouts and interactions for languages, scripts, locale conventions and cultural contexts; separate internationalisation engineering from translation and local policy review."
keywords: ["localisation", "internationalisation", "i18n", "l10n", "RTL", "bidirectional", "CLDR", "pluralisation", "pseudo-localisation", "locale", "language fallback", "translation"]
use_when: ["Prepare multilingual product", "review RTL layout", "expand to new locale", "test local date or currency formatting"]
related: ["./05-content-and-ux-writing.md", "./02-inclusive-design.md", "../product/10-segments-and-market-expansion.md", "../tech/10-tech-pitfalls.md", "../tech/15-mobile-and-client-engineering.md"]
version: '0.1'
last_reviewed: null
review_status: draft
---

# Localisation and global experience

> **Summary:** Localisation and global experience adapts content, layout and interaction to languages, scripts, locale conventions and cultural context. It separates internationalisation, which is engineering that makes adaptation possible, from localisation, which is the adaptation itself, and from review of local policy. The main decision it supports is what must change for a new locale beyond translating words.

## Why this matters

Localisation and global experience decides whether a product feels usable and trustworthy to people outside the context it was built in. Words are the visible part; dates, numbers, names, direction of text, examples and legal wording also change.

Two patterns recur. **Translation equals localisation** swaps the words but leaves formats, images and cultural meaning untouched. **Concatenated copy** builds sentences from fragments, which breaks grammar, word order and plural rules in other languages. Affected groups include speakers of other languages, people reading right-to-left scripts, users with long or unusual names and support teams in new markets.

In the marketplace example below, mixed-direction seller names and prices can break layouts. In the public service example, an eligibility example that makes sense in one country may confuse in another. Preparing the engineering early costs a little. Retrofitting a product that hard-coded text and formats costs a lot.

## Core principles

### Separate internationalisation from localisation

Internationalisation (i18n) is the engineering and design work that lets a product support many locales: externalised strings, locale identifiers, Unicode text handling and flexible layouts. Localisation (l10n) adapts the product to a particular locale. Use standard locale data, such as the Unicode CLDR, for formatting dates, numbers, currencies and plurals instead of hand-coding rules. Use a message format that supports plurals and named parameters, so translators can reorder phrases. See `../tech/10-tech-pitfalls.md` for Unicode and time pitfalls.

### Test for the hard cases early

Pseudo-localisation replaces text with accented, expanded characters to reveal hard-coded strings and layouts that clip. Test long strings, text scaling and zoom. Check right-to-left (RTL) layouts and mixed-direction text using the Unicode bidirectional algorithm, noting that not everything mirrors: numbers, some icons and media controls usually keep their direction. Test names and addresses of varied forms, since a single first and last name schema excludes many people.

### Let users choose and recover

Offer an accessible, persistent language selector, label each language in its own name and do not infer language only from location or equate language with a flag, since countries and languages do not map one to one. Define a fallback strategy for missing translations so the task remains understandable, and test it.

### Review meaning, not only words

Have native readers check comprehension and cultural fit. Machine translation can help drafts, but critical content, such as legal, medical or financial text, needs qualified human review. Confirm local legal and policy requirements with a qualified local adviser rather than assuming they match another locale (see `../product/10-segments-and-market-expansion.md`).

## Frameworks and models

- **Internationalisation and localisation (W3C i18n).** Informative guidance on making content work across languages and regions. Failure case: treating it as a translation-only task.
- **Unicode CLDR.** A shared database of locale conventions for formats, names and plurals. Failure case: hand-written formats that drift from the data.
- **Pseudo-localisation.** An established engineering practice for exposing localisation defects before translation. Failure case: running it once and not on later changes.
- **Bidirectional text (Unicode UAX #9).** The specification for displaying mixed-direction text. Failure case: mirroring the whole interface without testing mixed content.

## Questions to ask

Beyond words:
- What differs in this locale beyond language, such as date order, address format, payment methods or legal wording?
- Which valid input cannot fit our name, address or phone fields?
- Does this symbol or example carry a different meaning here?

Engineering and layout:
- Can translators reorder phrases and handle plurals in our strings?
- What if a translation is much longer, or the user zooms?
- Which elements must not mirror in right-to-left layouts?

Choice and accuracy:
- Can users override the language or format we inferred?
- What happens if a translation is missing?
- Who validates accuracy for high-stakes content, and are they qualified?

## Checklist

Engineering:
- [ ] Use a message format with plural and named-parameter support (evidence: string files and review by localisation).
- [ ] Use locale-aware formatting and show currency explicitly (evidence: formatting tests across several locales).
- [ ] Define and test a fallback strategy for missing translations (evidence: fallback test results).

Layout and testing:
- [ ] Pseudo-localise and test text scaling (evidence: pseudo-locale screenshots and zoom tests).
- [ ] Test bidirectional isolation and direction-aware layout (evidence: RTL and mixed-script test results).
- [ ] Test varied names, scripts and addresses (evidence: test data covering several conventions).

Experience and review:
- [ ] Review locale-specific workflows and formats with local users (evidence: review notes by locale).
- [ ] Provide an accessible, persistent language selector (evidence: accessibility test of the selector).
- [ ] Label languages in their own names, not with flags (evidence: selector design review).
- [ ] Require qualified review for high-stakes content (evidence: reviewer record).

## Common pitfalls and anti-patterns

- **Translation equals localisation** — Formats and cultural meaning are ignored. Correct by reviewing locale-specific workflows and formats.
- **Concatenated copy** — Grammar and plural rules break. Correct by using message formats with parameters.
- **Fixed-width layout** — Long strings clip. Correct by pseudo-localising and testing text scaling.
- **RTL mirror blindly** — Numbers and mixed content break. Correct by testing bidirectional isolation.
- **Hard-coded formats** — Dates and money become ambiguous. Correct by locale-aware formatting and explicit currency.
- **Language by location** — Users cannot choose their preferred language. Correct by an accessible, persistent selector.
- **Fallback confusion** — Mixed untranslated strings obscure the task. Correct by defining and testing fallback.
- **Flag as language** — Country and language are conflated. Correct by labelling languages in their own names.
- **Unreviewed machine translation** — The meaning of critical content changes. Correct by qualified review.
- **Name schema bias** — One naming convention excludes users. Correct by testing varied names and addresses.

## Worked example: Marketplace

All details are synthetic and illustrative, not observed data.

**Context.** A marketplace launches Arabic alongside English. **Observed problem.** The English-first interface shows seller names, prices and plural messages built from fragments. **Assumptions.** Seller names mix Arabic and Latin scripts; prices carry currency codes; product identifiers must remain stable across languages.

**Application.** The team externalises strings with plural-aware messages, applies direction-aware layout and bidirectional isolation for mixed-direction names and prices, and tests the checkout with native readers. Stable product identifiers stay unchanged in every language.

**Decision and trade-off.** Before: mirror the English layout and translate the strings. After: build direction-aware layout and test mixed content. The rejected alternative is mirroring everything automatically. The trade-off is design and test effort for each screen.

**Verification.** Test seller names and prices in mixed scripts, plural messages in several counts and the full checkout with native readers, with a guardrail that no layout clips at larger text sizes. A broken price display in checkout blocks release.

## Worked example: Public service

All details are synthetic and illustrative, not observed data.

**Context.** A public service provides guidance in several languages. **Observed problem.** Translated pages use examples that do not match local circumstances, and an untranslated page appears without warning. **Assumptions.** Some applicants rely on assisted support; critical eligibility content needs qualified translation.

**Application.** The team provides multiple languages, writes culturally appropriate eligibility examples, offers an accessible language selector and tests the fallback for missing pages. It tests assisted support with local users.

**Decision and trade-off.** Before: machine-translate all pages. After: qualified translation for eligibility and legal wording, with lighter review for low-risk pages. The rejected alternative is unreviewed machine translation. The trade-off is cost and a slower update cycle.

**Verification.** Check comprehension with native readers on a sample of eligibility cases, track completion and assisted contacts by language and ensure the fallback tells the person clearly which content is not yet available. Report observed counts once available.

## Signals you're doing it right

- A pseudo-locale test, RTL and mixed-script test results, a fallback test and a reviewer record exist and are reviewed by design, engineering and localisation.
- The team can answer "Who validates accuracy?" and "Which valid input cannot fit?" with named reviewers and test data.
- A reviewer can show where **Flag as language** would be caught, for example in the selector design review.
- Each worked context has a measurable success criterion and a guardrail.

## Cross-council handoffs

- **Product (`../product/10-segments-and-market-expansion.md`):** validate market-specific needs, local policy and language support. Tension to record: speed of launch against depth of localisation.
- **Tech (`../tech/10-tech-pitfalls.md`, `../tech/15-mobile-and-client-engineering.md`):** implement Unicode, locale formatting, bidirectional handling and compatible clients.
- **Design (`./05-content-and-ux-writing.md`):** content design supplies translatable strings and terminology.
- Record the tension, primary owner, shared evidence and unresolved decision rather than duplicating the linked domain.

## Further reading

Sources are from the plan's register; re-check availability, edition and claims during subject review.

- [D18 — W3C Internationalisation](https://www.w3.org/International/)
- [T41 — Unicode Standard and annexes](https://www.unicode.org/standard/standard.html)
- [D30 — Unicode CLDR, locale data](https://cldr.unicode.org/)
