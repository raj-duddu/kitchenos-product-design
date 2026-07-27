---
id: ADR-016
title: Firebase App Check + reCAPTCHA Enterprise for Login Rate Limiting, Instead of Hard Account Lockout
type: adr
status: accepted
owner: architecture
depends_on: [ADR-009, ADR-014, ADR-018]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "8. We Are Stewards, Not Owners", "9. Simplicity Is a Feature"]
tags: [auth, rate-limiting, captcha, app-check, recaptcha, bot-mitigation, security, firebase]
date: 2026
---

# ADR-016: Firebase App Check + reCAPTCHA Enterprise for Login Rate Limiting, Instead of Hard Account Lockout

**Status:** Accepted
**Date:** 2026-07-27
**Deciders:** Product Architect, Founder
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners), 9 (Simplicity Is a Feature)

---

## Context

`Products/KitchenOS/40_Technical_Architecture.md` §37.A's rate-limiting policy specifies that after 5 failed login attempts on a single identity within 15 minutes, the login endpoint requires a CAPTCHA-class challenge for that identity for the next 15 minutes, instead of a hard account lockout. The reasoning already in TA: a hard per-account lockout lets an attacker who only knows a victim's email address deny that victim access simply by submitting wrong passwords repeatedly — the fix intended to close a brute-force gap would otherwise open a denial-of-service gap.

This ADR originally proposed Cloudflare Turnstile as the CAPTCHA provider, since it was drafted before ADR-018 resolved whether KitchenOS uses Firebase Authentication or a fully custom backend for credential storage. ADR-018 has since established Firebase Authentication (with Identity Platform) as the credential and identity-verification layer. That changes the right answer here: **Firebase App Check, paired with reCAPTCHA Enterprise, is a native, already-integrated abuse-protection mechanism for exactly this problem** — adding a separate third-party vendor (Turnstile) alongside a Firebase-based auth stack would mean maintaining two unrelated bot-mitigation integrations for no benefit.

---

## Decision

**We will gate the login endpoint's 5th-failed-attempt escalation behind Firebase App Check with reCAPTCHA Enterprise as its attestation provider, rather than a hard per-identity account lockout or a separate third-party CAPTCHA vendor.**

App Check verifies that requests originate from a genuine instance of the KitchenOS app (not a script or emulator) before they reach sensitive endpoints; reCAPTCHA Enterprise additionally scores the risk of a given interaction. The challenge/scoring applies once an identity has exceeded 5 failed attempts in 15 minutes — not to a first attempt or a correct password on the first try — consistent with the existing IP-level limit in TA §37.A.

---

## Reasons

- **Native to the already-adopted Firebase stack (ADR-018)** — no second vendor integration, no separate SDK to maintain, one fewer third-party relationship to track for GDR-002 data-flow review.
- reCAPTCHA Enterprise gives 10,000 free assessments/month, comfortably covering MVP-0 and MVP-1 volume, and returns a graduated risk score (0.0–1.0) rather than a binary pass/fail — this fits an escalating-response model (score-based friction) better than a single third-party CAPTCHA widget would.
- Requires the Identity Platform upgrade already needed for ADR-017's blocking functions — no incremental "new tier" decision beyond what ADR-018 already commits to.
- Solves the same self-DoS problem as the original proposal: raises the cost of automated guessing without giving an attacker a free lever to lock a legitimate user out of their own account.

---

## Alternatives Considered

### Option A: Hard per-account lockout after 5 failed attempts

Rejected, same reasoning as the original draft of this ADR: it hands an attacker who only has a victim's email address a free way to deny that victim access.

### Option B: Cloudflare Turnstile (original proposal, superseded)

Proposed before ADR-018 settled the Firebase-vs-custom question. Superseded, not because Turnstile is a bad product, but because it would now be a second, unrelated third-party bot-mitigation integration sitting alongside a Firebase-native one that does the same job with less integration surface.

### Option C: Google reCAPTCHA v3 standalone (without App Check)

Considered and still partially relevant — reCAPTCHA Enterprise (the option we're adopting) is the more capable successor Google itself recommends over v3 for new integrations. Rejected as a standalone choice in favor of the full App Check + reCAPTCHA Enterprise pairing, which additionally verifies app authenticity, not just interaction risk.

### Option D: IP-based rate limiting only, no per-identity challenge

Rejected, unchanged from the original draft: a single attacker from a single IP staying under the IP threshold can still hammer one targeted identity indefinitely, and IP limits alone are trivially bypassed by botnets or rotating proxies.

### Option E: Do nothing — no defined response to exceeding the rate limit

Rejected, unchanged from the original draft: re-opens the "rate limiting policy is missing concrete response behavior" gap this line of work exists to close.

---

## Consequences

### Positive

- One fewer third-party vendor relationship than the original proposal — App Check/reCAPTCHA Enterprise is part of the Firebase/GCP surface already being adopted via ADR-018.
- Free tier (10,000 assessments/month) comfortably covers MVP-0/MVP-1.
- Closes the self-DoS gap in the rate-limiting design without weakening brute-force protection.

### Negative

- Requires the Identity Platform upgrade (shared cost with ADR-017 and ADR-018 — not an incremental new expense specific to this decision).
- Still a network dependency on the login path. **Fail-open, not fail-closed**, if App Check/reCAPTCHA is unreachable: allow the attempt through without the challenge and log for review, rather than blocking legitimate rate-limited users because a Google-side service is briefly degraded. Same reasoning as the original draft, carried forward.

### Risks

- **Deepens Firebase/GCP dependency** — already accepted as a trade-off in ADR-018; this decision doesn't introduce new lock-in beyond what that ADR already commits to.
- **Third-party data flow, now within the already-adopted Firebase/Google boundary** rather than a separate vendor — narrower risk surface than the original Turnstile proposal, since it's one relationship (Google/Firebase) to review under GDR-002 instead of two.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Product Architect | Follow-up to auth-spec review remediation — CAPTCHA was added to TA §37.A as implementation prose without an ADR; this record corrected that gap, originally proposing Cloudflare Turnstile |
| 2026-07-27 | Revised and Accepted | Founder, Product Architect | ADR-018 established Firebase Authentication as the credential layer; this record was revised in the same sitting to adopt Firebase App Check + reCAPTCHA Enterprise instead of a standalone third-party CAPTCHA vendor, and accepted alongside ADR-018 |

---

## Related

- `Products/KitchenOS/40_Technical_Architecture.md` §37.A — Rate limiting and abuse prevention (the policy this ADR governs)
- ADR-018: Firebase Authentication for Credential Storage — establishes the Firebase/Identity Platform foundation this decision builds on
- ADR-014: Session Continuity Model
- ADR-009: Privacy-by-Design — Identity Isolation
- `Company/Governance/GDRs/GDR-002_Privacy_By_Design.md` — data-minimization posture relevant to the third-party data flow
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required," the rule this record satisfies

---
