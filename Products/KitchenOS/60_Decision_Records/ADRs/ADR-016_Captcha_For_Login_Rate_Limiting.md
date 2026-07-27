---
id: ADR-016
title: CAPTCHA-Class Challenge for Login Rate Limiting, Instead of Hard Account Lockout
type: adr
status: proposed
owner: architecture
depends_on: [ADR-009, ADR-014]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "8. We Are Stewards, Not Owners", "9. Simplicity Is a Feature"]
tags: [auth, rate-limiting, captcha, bot-mitigation, security, third-party-dependency]
date: 2026
---

# ADR-016: CAPTCHA-Class Challenge for Login Rate Limiting, Instead of Hard Account Lockout

**Status:** Proposed
**Date:** 2026-07-27
**Deciders:** Product Architect (proposing) — **Founder sign-off required before Accepted**
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners), 9 (Simplicity Is a Feature)

---

## Context

`Products/KitchenOS/40_Technical_Architecture.md` §37.A's rate-limiting policy specifies that after 5 failed login attempts on a single identity within 15 minutes, the login endpoint requires a CAPTCHA-class challenge for that identity for the next 15 minutes, instead of a hard account lockout. The reasoning already in TA: a hard per-account lockout lets an attacker who only knows a victim's email address deny that victim access simply by submitting wrong passwords repeatedly — the fix intended to close a brute-force gap would otherwise open a denial-of-service gap.

That line was written and added directly into TA prose during a review-remediation pass, without going through the ADR process. It introduces a new external dependency — a CAPTCHA/bot-mitigation service — which `Company/Governance/Architecture_Governance.md` requires an ADR for ("A new external dependency or service is introduced ... a new cloud service, AI provider, third-party SDK") and flags for founder-level review ("external cost implications"). This ADR exists to correct that process gap: it formalizes the choice for review rather than leaving it as unreviewed implementation detail. **TA §37.A has been updated to mark this as pending this ADR's acceptance, not settled.**

---

## Decision

**We will gate the login endpoint's 5th-failed-attempt escalation behind a CAPTCHA-class human-verification challenge, proposed as Cloudflare Turnstile, rather than a hard per-identity account lockout.**

The challenge applies only to the specific identity that has exceeded the failed-attempt threshold (plus the existing IP-level limit already in TA §37.A) — never to a first attempt or a correct password on the first try.

---

## Reasons

- Solves the self-DoS problem directly: a CAPTCHA raises the cost of automated guessing without giving an attacker a free lever to lock a legitimate user out of their own account.
- Cloudflare Turnstile specifically (over reCAPTCHA) is proposed because: it does not require a visible puzzle for most legitimate traffic (lower user friction, consistent with Principle 9 — Simplicity Is a Feature), it does not depend on Google's tracking infrastructure the way reCAPTCHA does, and it has a free tier sufficient for MVP-0 volume. This aligns better with GDR-002's privacy-by-design posture than the more tracking-heavy alternative.
- Reusing an established, audited CAPTCHA provider is simpler and more defensible than building custom bot-detection heuristics (Principle 9).

---

## Alternatives Considered

### Option A: Hard per-account lockout after 5 failed attempts

The original, simpler design. Rejected because it hands an attacker who only has a victim's email address a free way to deny that victim access — the exact self-DoS problem this ADR exists to avoid re-introducing.

### Option B: Google reCAPTCHA v3

Considered because it is the most widely deployed option. Rejected as the primary proposal because: it ties the login flow to Google's tracking infrastructure (tension with GDR-002 data minimization), and v3 returns a risk *score* rather than a deterministic pass/fail challenge, which fits an anomaly-scoring system better than a hard "block until solved" gate at a specific, already-identified threshold.

### Option C: IP-based rate limiting only, no per-identity CAPTCHA

Rely solely on the IP-level limit already in TA §37.A (20 failed attempts per IP per 15 min) and drop the per-identity escalation entirely. Rejected because it does not solve the specific problem: a single attacker from a single IP staying under the IP threshold can still hammer one targeted identity indefinitely, and IP limits alone are trivially bypassed by botnets or rotating proxies.

### Option D: Do nothing — revert to no rate-limiting escalation beyond the original one-line policy

Leave the endpoint with only the bare "5 attempts/15 min" limit from before this remediation pass, with no defined response (lockout, CAPTCHA, or otherwise) to exceeding it. Rejected because it re-opens exactly the "rate limiting policy is missing concrete response behavior" gap this remediation pass was meant to close — the point of TA §37.A's rewrite was to make the response to exceeding the limit explicit, not just the limit itself.

---

## Consequences

### Positive

- Closes the self-DoS gap in the rate-limiting design without weakening brute-force protection.
- Turnstile's low-friction default mode keeps the login flow close to frictionless for legitimate users, most of whom will never see it (only identities that have already failed 5 times in 15 minutes trigger it).

### Negative

- Adds a new third-party JavaScript/SDK dependency to the login client and a server-side verification call to the login endpoint — a new moving part in a previously self-contained flow.
- Adds a network dependency to the login path. **Must decide fail-open vs. fail-closed if Turnstile itself is unreachable** — proposed: fail open (allow the login attempt through without the challenge, log the failure for review) rather than fail closed, since blocking all rate-limited logins because a third-party verification service is briefly down is a worse availability outcome than occasionally skipping the extra check. This fail-open decision itself should be confirmed as part of accepting this ADR, not assumed.

### Risks

- **Vendor dependency:** Turnstile is currently free; pricing or terms could change at scale. Low risk at MVP-0 volume, worth revisiting if login volume grows substantially.
- **Third-party data flow:** Turnstile receives some request metadata (IP, user agent) from challenged requests. This is a new, narrow data flow to a third party that GDR-002 review should explicitly bless, not assume.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Product Architect | Follow-up to auth-spec review remediation — CAPTCHA was added to TA §37.A as implementation prose without an ADR; this record corrects that gap and requests founder review before the choice is treated as settled |

---

## Related

- `Products/KitchenOS/40_Technical_Architecture.md` §37.A — Rate limiting and abuse prevention (the policy this ADR governs)
- ADR-014: Session Continuity Model
- ADR-009: Privacy-by-Design — Identity Isolation
- `Company/Governance/GDRs/GDR-002_Privacy_By_Design.md` — data-minimization posture relevant to the third-party data flow
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required," the rule this record satisfies

---
