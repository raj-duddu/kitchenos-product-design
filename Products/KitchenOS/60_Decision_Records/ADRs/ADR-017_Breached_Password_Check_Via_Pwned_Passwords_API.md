---
id: ADR-017
title: Breached-Password Check via the Pwned Passwords k-Anonymity API
type: adr
status: proposed
owner: architecture
depends_on: [ADR-009]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "8. We Are Stewards, Not Owners"]
tags: [auth, password-policy, breached-password, third-party-dependency, security, privacy]
date: 2026
---

# ADR-017: Breached-Password Check via the Pwned Passwords k-Anonymity API

**Status:** Proposed
**Date:** 2026-07-27
**Deciders:** Product Architect (proposing) — **Founder sign-off required before Accepted**
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners)

---

## Context

The auth working session's decision log (and `Products/KitchenOS/70_UX_Design_System/02_Authentication_Wireframes.md` Screen 3.3's error state, "This password appears in public data breaches") already assumed a breached-password check exists. But `Products/KitchenOS/40_Technical_Architecture.md` §37.A never specified a mechanism for it until a later review-remediation pass added one directly as prose: a server-side call to the Pwned Passwords k-anonymity range API.

That addition introduced a new external dependency without going through the ADR process required by `Company/Governance/Architecture_Governance.md` ("A new external dependency or service is introduced"). This ADR exists to correct that: it formalizes the choice for founder review rather than leaving it as unreviewed implementation detail. **TA §37.A has been updated to mark this as pending this ADR's acceptance, not settled.**

---

## Decision

**We will check candidate passwords against the Have I Been Pwned "Pwned Passwords" corpus at signup and at password-reset confirm, using the k-anonymity range API: the server computes SHA-1(candidate password), sends only the first 5 hex characters of that hash to the API, and checks the returned suffix list for a match. A match blocks submission.**

The full password and full password hash never leave the server in this design — only a 5-character hash prefix shared by, on average, hundreds of thousands of other passwords is transmitted.

---

## Reasons

- Meaningfully raises password quality without imposing complexity rules (uppercase/digit/symbol requirements), which NIST SP 800-63B guidance (already the basis for this project's password policy) recommends against — a breach check catches real-world compromised passwords, which arbitrary complexity rules do not.
- The k-anonymity design is a materially different privacy posture than a typical third-party API call: HIBP's Pwned Passwords endpoint is specifically built so it cannot learn the actual password being checked, only a 5-character prefix shared by many other passwords. This keeps the check consistent with GDR-002 data-minimization even though it is a call to an external service.
- Zero hosting or maintenance overhead compared to running a local copy of the breach corpus, appropriate for MVP-0 scale.

---

## Alternatives Considered

### Option A: No breached-password check

Rely only on the 8-character minimum and passphrase encouragement. Rejected: this was already the identified gap in the second-round auth review — the UX (DOC-072) and the working-notes decision log both assumed this check exists, so dropping it silently would leave the wireframes' error state pointing at nothing.

### Option B: Self-host the full Pwned Passwords corpus

Download and locally host the full breach hash list (800M+ entries as of the last known public release) and query it in-process, eliminating any external network call at auth time.

Rejected for MVP-0: multi-gigabyte dataset, needs periodic re-download to stay current, and adds real operational overhead (storage, refresh jobs) disproportionate to what MVP-0 needs. Worth revisiting as the fallback plan if the hosted API proves unreliable or its terms change (see Risks below).

### Option C: Live k-anonymity API call to the hosted Pwned Passwords endpoint (recommended)

As described in Decision. Lowest operational overhead, privacy-preserving by design, no data to keep current ourselves.

### Option D: Custom heuristic (dictionary + pattern matching) instead of a breach corpus

Build an in-house list of common/weak passwords and pattern rules. Rejected: weaker coverage than an actual breach database (misses passwords that are individually unique but drawn from real leaks), more engineering effort for a worse outcome — reinventing an already-solved problem.

---

## Consequences

### Positive

- Closes the gap the second-round auth review identified between the UX (assumes the check exists) and the technical spec (didn't specify how).
- The k-anonymity design means this is one of the few third-party calls in the system that doesn't require weighing "convenience vs. exposing user data" — it's designed specifically so the API operator cannot reconstruct the checked password.

### Negative

- Adds a network dependency to the signup and password-reset-confirm paths. **Must decide fail-open vs. fail-closed if the API is unreachable** — proposed: fail open (allow the password through, log for review) rather than fail closed, since blocking all signups/resets because a third-party API is briefly down is a worse availability outcome than occasionally allowing an unchecked (but still length- and policy-compliant) password through. This should be confirmed as part of accepting this ADR.

### Risks

- **Single external dependency:** relies on one free, externally-rate-limited service (Have I Been Pwned). If it is deprecated, changes terms, or becomes unreliable, Option B (self-hosted corpus) becomes the fallback — worth deciding now that this is the fallback plan rather than rediscovering it under time pressure later.
- **Third-party network call on the auth path:** even with k-anonymity protecting the password itself, this is still a new outbound call from the auth service to a third party. GDR-002 review should explicitly bless this data flow (IP/hash-prefix only) rather than assume it's fine because "the password itself is safe."

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Product Architect | Follow-up to auth-spec review remediation — the breached-password check was added to TA §37.A as implementation prose without an ADR; this record corrects that gap and requests founder review before the choice is treated as settled |

---

## Related

- `Products/KitchenOS/40_Technical_Architecture.md` §37.A — Password Policy (the section this ADR governs)
- `Products/KitchenOS/70_UX_Design_System/02_Authentication_Wireframes.md` Screen 3.3 — the error state this mechanism implements
- ADR-009: Privacy-by-Design — Identity Isolation
- `Company/Governance/GDRs/GDR-002_Privacy_By_Design.md` — data-minimization posture relevant to the third-party data flow
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required," the rule this record satisfies

---
