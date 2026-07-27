---
id: ADR-018
title: Firebase Authentication for Credential Storage, with a Custom Session Policy Layer on Top
type: adr
status: accepted
owner: architecture
depends_on: [ADR-001, ADR-002, ADR-003, ADR-009]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "9. Simplicity Is a Feature", "8. We Are Stewards, Not Owners"]
tags: [auth, firebase, identity-platform, session-management, third-party-dependency, foundational]
date: 2026
---

# ADR-018: Firebase Authentication for Credential Storage, with a Custom Session Policy Layer on Top

**Status:** Accepted
**Date:** 2026-07-27
**Deciders:** Founder, Product Architect
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 7 (Truth Before Convenience), 9 (Simplicity Is a Feature), 8 (We Are Stewards, Not Owners)

---

## Context

`Products/KitchenOS/40_Technical_Architecture.md` contained two complete, mutually exclusive descriptions of how authentication works, both presented as settled:

- **§23B (Identity & Access Management)**, the Cloud Service Map (line ~1656), the Actor Authorization Summary, and ADR-001's own rationale for choosing Flutter all state authentication is "Implemented via Firebase Authentication," with a 1-hour Firebase ID token and Firebase-managed refresh rotation.
- **§37.A/§37.B**, produced in a later dedicated auth/session working session with no PRD (this was treated as pure infrastructure, per the working session's own framing — TA was the sole source of record), describes a fully custom backend: a `password_hash` column with bcrypt cost ≥12, custom `/api/v1/auth/*` endpoints, a self-issued RS256 JWT (15-minute access token, 30-day refresh ceiling, our own rotation and reuse detection), and a Redis-backed session store. It does not mention Firebase anywhere. Two ADRs — ADR-014 (Session Continuity Model) and ADR-015 (Offline Cache Encryption) — were already Accepted on top of this custom model without reconciling it against §23B.

Neither side superseded the other. This is exactly the kind of undocumented technology fork `Company/Governance/Architecture_Governance.md` requires an ADR to resolve ("A technology is replaced — switching from one database, queue, or provider to another"). This ADR is the resolution, reached after a research-and-discussion pass covering Firebase's actual capabilities, gaps, cost, and lock-in risk — not a unilateral pick.

---

## Decision

**We will use Firebase Authentication (upgraded to Identity Platform, required for blocking functions and advanced abuse protection) as the credential-storage and identity-verification layer: it owns password hashing, OAuth/social sign-in, password-reset email delivery, and issuing the base ID token. Our own backend owns everything Firebase has no opinion on: single-session-per-identity enforcement, the biometric-gated resume window, and household/person authorization — implemented as a policy layer that verifies the Firebase ID token and layers our own session-state record (Redis) on top, rather than replacing Firebase's token with one of our own.**

Concretely: the Flutter client authenticates directly against Firebase (email/password, Google, Apple). Our backend never sees or stores a raw password. Every API request presents the Firebase ID token; our Auth Middleware verifies it (via Admin SDK / cached JWKS) and looks up our own Redis session record — keyed by Firebase UID and device — to enforce single-session-per-identity and the biometric re-authentication window, exactly as already designed in §37.B, just anchored to Firebase's UID instead of a self-issued `sub` claim.

---

## Reasons

- **Password storage is one of the highest-consequence places to introduce a homegrown bug**, and KitchenOS is a solo-founder-stage product without a dedicated security team. Delegating credential storage to a well-audited managed service is the more defensible "world-class" choice for MVP-0, not a lesser one — Principle 9 (Simplicity Is a Feature) points the same direction, and Principle 7 (Truth Before Convenience) means not pretending a hand-rolled bcrypt implementation is equivalently trustworthy just because it's more "ours."
- **The session-policy work already done (ADR-014, ADR-015, §37.B) is not wasted.** Single-session enforcement, the 15-minute biometric window, and the SQLCipher offline-cache key are all orthogonal to which service issues the base identity token — they still have to be built by us regardless of provider, and they still will be.
- **The specific migration/lock-in risk that makes Firebase "uncomfortable at year 3" for some teams doesn't cleanly apply to KitchenOS's shape.** That risk is concentrated in Firestore Security Rules dependencies (not applicable — ADR-003 already put us on Postgres) and enterprise SSO/multi-tenancy demands (not applicable — KitchenOS is a B2C household product, not B2B SaaS). What remains — the passkey gap (Firebase has not shipped native passkey sign-in in production SDKs as of this writing) and general switching-cost lock-in (opaque UIDs, a non-portable scrypt password-hash format, an 8–14 week migration if we ever leave) — is real but conditional and bounded, not a reason to avoid Firebase now.
- **Firebase App Check + reCAPTCHA Enterprise gives native, better-integrated bot/brute-force mitigation** (10,000 free assessments/month) than the standalone third-party CAPTCHA vendor originally proposed in ADR-016 — see that ADR's rewrite.
- **Cost is not a near-term concern:** standard sign-in is free up to 50,000 MAU, then $0.0025–$0.0055/MAU beyond that. The genuinely expensive tiers (SAML/OIDC at $0.015/MAU) are enterprise features KitchenOS doesn't need.
- **KitchenOS's own authorization model was never Firebase-coupled in the risky way.** TA §23B's "Authorization — What Can You Do?" already derives all access decisions from our own domain model (`HouseholdMembership` role/status, `ConsentGrant` scope) enforced in our own backend code against Postgres — not Firestore/Storage Security Rules. This means KitchenOS never adopted the single biggest Firebase-migration failure mode (rules silently denying every request the moment you stop issuing Firebase tokens), because there was never a rules layer to depend on the token format. If this decision is ever revisited, only the token-verification step in one middleware function changes.

---

## Alternatives Considered

### Option A: Fully custom backend-owned authentication (§37.A/§37.B as originally written)

Keep the custom bcrypt/JWT/Redis system already drafted. Rejected as the primary path: it means owning password storage, reset-token security, and JWT signing key management ourselves, with no dedicated security team, when a well-audited managed alternative already exists and was already half-adopted elsewhere in the same document. Also contradicts Engineering Handbook §42.1 and ADR-001, which would both need to be corrected to remove Firebase — a bigger, unforced change than adopting the hybrid.

### Option B: Firebase Authentication only, no custom session layer

Use Firebase's 1-hour ID token and SDK-managed refresh directly, with no additional session-state tracking of our own. Rejected: this drops single-session-per-identity enforcement and the biometric-gated resume model entirely, both of which are deliberate, already-Accepted product/security decisions (ADR-014) grounded in GDR-002 §7 (Breach Containment) and Principle 8 (Stewards, Not Owners). Firebase has no native concept of either.

### Option C: Third-party managed identity platform (Auth0, Okta, Clerk, WorkOS, etc.) instead of Firebase

Considered given Firebase's passkey gap — several alternatives ship native passkey enrollment as a single SDK call. Rejected for MVP-0: this would mean walking back an integration that's already partially built (Flutter's Firebase SDK, Engineering Handbook §42.1, ADR-001's rationale) in favor of a not-yet-evaluated vendor, purely to pre-empt a feature gap (passkeys) not currently on the product roadmap. Worth revisiting if/when passkey support becomes a real product requirement — this ADR does not close that door, see Consequences.

### Option D: Do nothing — leave the TA contradiction unresolved

Let §23B and §37.A/§37.B continue to describe two different systems and let whoever implements first decide by default. Rejected: this is exactly the kind of unreviewed drift Architecture_Governance.md exists to prevent, and it already produced two Accepted ADRs (014, 015) built on an assumption never checked against the rest of the document.

---

## Consequences

### Positive

- Resolves a real, load-bearing contradiction before any code is written against either version.
- KitchenOS gets audited, maintained credential storage without building or maintaining that code itself.
- The session-policy work already invested (ADR-014, ADR-015, most of §37.B) is preserved, just re-anchored to Firebase's UID instead of a self-issued token.
- Native App Check/reCAPTCHA Enterprise integration for abuse protection, replacing a standalone third-party vendor dependency.

### Negative

- Requires the Identity Platform upgrade (paid tier) to use blocking functions for the breached-password check (see ADR-017) and for App Check/reCAPTCHA Enterprise's higher-security mode — a new, if modest, recurring cost line.
- A meaningful rewrite of TA §37.A/§37.B is required to remove content that assumed we own credential storage (password hashing guidance, the reset-token-hashing work done earlier, the custom `/api/v1/auth/*` endpoint contracts) — see the companion TA edits in this same change.
- No native passkey support today. If passkeys become a product requirement before Firebase ships first-class support, we'd be integrating WebAuthn manually against Identity Platform's "bare" tooling, or revisiting Option C at that point.

### Risks

- **Vendor lock-in, bounded but real:** Firebase UIDs are opaque and become embedded as foreign keys; the password hash format (custom scrypt parameters) is not portable to a standard verifier without an export step; a future migration would realistically take 8–14 weeks once social login is in scope. Mitigated by KitchenOS not depending on Firestore/Storage Security Rules — the worst-case migration failure mode documented in the wider industry doesn't apply to our architecture.
- **Identity Platform pricing could shift.** Low risk at MVP-0/MVP-1 volume; worth re-checking before any feature that meaningfully increases MAU or SMS volume (e.g., phone-based recovery, already deferred to MVP-1).
- **Passkey gap persisting longer than expected.** If this becomes a competitive or user-expectation issue sooner than planned, revisit Option C rather than hand-rolling WebAuthn against immature tooling.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Product Architect | Identified as an unresolved TA self-contradiction (§23B/Engineering Handbook §42.1 vs §37.A/§37.B) during self-review of prior auth-spec remediation work |
| 2026-07-27 | Accepted | Founder | Resolved through a dedicated research conversation covering Firebase Authentication's actual capabilities, session/token model, App Check abuse protection, Identity Platform blocking functions, pricing, passkey support status, rate limits, and lock-in risk specific to KitchenOS's architecture (not on Firestore, B2C not B2B) — a more thorough review than this decision would otherwise have received |

---

## Related

- `Products/KitchenOS/40_Technical_Architecture.md` §23B — Identity & Access Management (the Firebase side of the prior contradiction)
- `Products/KitchenOS/40_Technical_Architecture.md` §37.A/§37.B — Authentication Layer and Session Management (the custom side, being reconciled)
- `Products/KitchenOS/50_Engineering_Handbook.md` §42.1 — MVP-0 Mobile Tech Stack, already listed Firebase Authentication
- ADR-001: Flutter — cited Firebase Auth integration as part of its rationale
- ADR-003: PostgreSQL — the reason the worst Firebase lock-in failure mode (Firestore rules) doesn't apply here
- ADR-009: Privacy-by-Design — Identity Isolation
- ADR-014: Session Continuity Model — being amended to reflect this decision, not superseded
- ADR-015: Offline Cache Encryption Strategy — unaffected, orthogonal to identity provider
- ADR-016: CAPTCHA-Class Challenge for Login Rate Limiting — being rewritten around Firebase App Check
- ADR-017: Breached-Password Check — being rewritten around Identity Platform blocking functions
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required" / "A technology is replaced," the rule this record satisfies

---
