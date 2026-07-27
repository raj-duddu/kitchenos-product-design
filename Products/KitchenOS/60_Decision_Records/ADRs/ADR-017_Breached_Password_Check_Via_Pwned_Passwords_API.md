---
id: ADR-017
title: Breached-Password Check via Identity Platform Blocking Functions and the Pwned Passwords k-Anonymity API
type: adr
status: accepted
owner: architecture
depends_on: [ADR-009, ADR-018]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "8. We Are Stewards, Not Owners"]
tags: [auth, password-policy, breached-password, third-party-dependency, security, privacy, firebase, blocking-functions]
date: 2026
---

# ADR-017: Breached-Password Check via Identity Platform Blocking Functions and the Pwned Passwords k-Anonymity API

**Status:** Accepted
**Date:** 2026-07-27
**Deciders:** Product Architect, Founder
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners)

---

## Context

The auth working session's decision log (and `Products/KitchenOS/70_UX_Design_System/02_Authentication_Wireframes.md` Screen 3.3's error state, "This password appears in public data breaches") already assumed a breached-password check exists. TA §37.A originally specified this as our own server checking candidate passwords via the Pwned Passwords k-anonymity API, enforced on our own `/api/v1/auth/signup` and `/api/v1/auth/password-reset/confirm` endpoints.

ADR-018 has since established that Firebase Authentication (with Identity Platform), not a custom backend, owns credential storage and the signup/password-reset flows. **We don't have our own signup or password-reset-confirm endpoint to enforce this check on anymore** — the mechanism needs to be reframed around what Identity Platform actually offers.

---

## Decision

**We will check candidate passwords against the Pwned Passwords k-anonymity range API in two places, both server-side:**

1. **At signup:** an Identity Platform `beforeCreate` blocking function (a Cloud Function that runs before the user record is saved and before a token is returned) computes SHA-1(candidate password), sends only the first 5 hex characters to the Pwned Passwords range API, and throws an error to reject account creation on a match. This is a verified, documented Identity Platform capability — blocking functions run server-side, before the account exists, which is exactly the enforcement point we need.
2. **At password-reset confirm:** rather than letting the Flutter client call Firebase's `confirmPasswordReset()` directly (which — unlike account creation — has no equivalent blocking-function trigger; Identity Platform only exposes `beforeCreate` and `beforeSignIn`), the reset-confirmation step is routed through our own backend. Our backend verifies the Firebase reset code, runs the same breach check, and only then uses the Firebase Admin SDK to complete the password change. **The exact Admin SDK/Identity Toolkit call sequence for this needs to be confirmed during implementation (Solution Design) — this ADR commits to server-side enforcement at both points, not to Firebase magically providing a reset-time hook it doesn't have.**

The full password and full password hash never leave our infrastructure or Google's in this design — only a 5-character hash prefix, shared by hundreds of thousands of other passwords on average, is sent to the Pwned Passwords API.

---

## Reasons

- Meaningfully raises password quality without complexity rules (uppercase/digit/symbol requirements), which NIST SP 800-63B guidance — already this project's basis — recommends against.
- `beforeCreate` is a real, documented Identity Platform mechanism built for exactly this purpose (custom validation before an account is created), not a workaround.
- The k-anonymity design keeps this consistent with GDR-002 data-minimization even though it's a call to an external service — the API operator cannot reconstruct the checked password from a 5-character hash prefix.
- Being honest that the reset-confirm path doesn't have a symmetric native hook, rather than asserting one exists, is itself an application of Principle 7 (Truth Before Convenience) — better to flag the implementation-detail gap now than have it discovered mid-build.

---

## Alternatives Considered

### Option A: No breached-password check

Rejected: this is the identified gap the second-round auth review found — DOC-072's error state and the working-notes decision log both assume this check exists.

### Option B: Client-side check before calling `confirmPasswordReset()` / before calling Firebase's `createUserWithEmailAndPassword()`

Check the password against the k-anonymity API directly from the Flutter client, before ever calling Firebase. Rejected as the primary mechanism for either signup or reset: a modified or scripted client can skip a client-side check entirely, and "enforced server-side" was already an explicit requirement in the original working-notes decision. Acceptable as an *additional* early-feedback UX layer (faster error display before submission) but not a substitute for the server-side enforcement in Decision.

### Option C: Self-host the full Pwned Passwords corpus

Download and query the full breach hash list locally instead of calling the hosted API. Rejected for MVP-0: multi-gigabyte dataset, needs periodic refresh, disproportionate operational overhead. Remains the fallback plan if the hosted API becomes unreliable (see Risks).

### Option D: Skip the reset-confirm check, enforce only at signup

Accept that `beforeCreate` cleanly covers signup and simply not enforce the breach check when a user resets their password. Rejected: a user could set a compromised password at reset time with zero check — a real gap, not a theoretical one, since password reset is exactly the moment a user is most likely to be choosing a new password under some duress (they just requested a reset). The extra backend-mediated step in Decision is worth the implementation complexity to avoid this.

---

## Consequences

### Positive

- Closes the gap between the UX (assumes the check exists) and the technical spec (now specifies exactly how, at both signup and reset).
- Signup enforcement (`beforeCreate`) is a clean, native mechanism with no workaround required.
- k-anonymity design means this remains one of the few third-party calls in the system that doesn't force a "convenience vs. exposing user data" trade-off.

### Negative

- Password-reset confirmation can no longer be a pure client-to-Firebase call — it requires our backend to sit in the middle of a flow that would otherwise be entirely Firebase SDK-handled, which is real added complexity directly attributable to wanting the breach check at that point. This should be scoped explicitly in whatever Solution Design covers the auth implementation.
- **Fail-open, not fail-closed**, if the Pwned Passwords API is unreachable during either check — log for review, don't block signup or reset entirely because a third-party API is briefly down.

### Risks

- **Single external dependency** (Have I Been Pwned). If deprecated or unreliable, Option C (self-hosted corpus) is the pre-decided fallback.
- **Third-party network call from within a Cloud Function on the signup path** — GDR-002 review should explicitly bless this data flow (hash-prefix only) rather than assume it's fine by inheritance from the k-anonymity design alone.
- **The reset-confirm mechanism is the least-verified part of this ADR.** Flag for Solution Design / Stage 5 Part B follow-up: confirm the exact Admin SDK or Identity Toolkit REST API sequence for backend-mediated password-reset completion before implementation begins.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Product Architect | Follow-up to auth-spec review remediation — the breached-password check was added to TA §37.A as implementation prose without an ADR; this record corrected that gap, originally scoped around our own signup/reset endpoints |
| 2026-07-27 | Revised and Accepted | Founder, Product Architect | ADR-018 established Firebase Authentication as the credential layer, removing our own signup/reset endpoints; this record was revised to use Identity Platform `beforeCreate` blocking functions for signup and a backend-mediated flow for reset-confirm, and accepted alongside ADR-018 |

---

## Related

- `Products/KitchenOS/40_Technical_Architecture.md` §37.A — Password Policy (the section this ADR governs)
- `Products/KitchenOS/70_UX_Design_System/02_Authentication_Wireframes.md` Screen 3.3 — the error state this mechanism implements
- ADR-018: Firebase Authentication for Credential Storage — establishes the Identity Platform foundation this decision builds on
- ADR-009: Privacy-by-Design — Identity Isolation
- `Company/Governance/GDRs/GDR-002_Privacy_By_Design.md` — data-minimization posture relevant to the third-party data flow
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required," the rule this record satisfies

---
