---
id: GDR-003
title: Match Process to Risk
type: gdr
status: accepted
owner: founders
scope: company-wide
applies_to: [KitchenOS, HealthOS, FinanceOS, LearningOS, all future products]
depends_on: [GDR-001, GDR-002]
referenced_by: [GOV-004, PROC-001]
operating_principles: ["5. Earn Trust Through Transparency", "7. Truth Before Convenience", "8. We Are Stewards, Not Owners", "9. Simplicity Is a Feature"]
tags: [governance, process, speed, security, risk, lanes, ai-agents, human-ai-workforce, early-samples, company-wide]
date: 2026-12-31
---

# GDR-003: Match Process to Risk

**Type:** GDR (Governance Decision Record)
**Status:** Accepted
**Scope:** Company-wide — applies to all current and future products
**Date:** 2026-12-31
**Deciders:** Founder (@raj-duddu); drafted by Claude
**Operating Principles:** 5 (Earn Trust Through Transparency), 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners), 9 (Simplicity Is a Feature). No conflicts identified.

> **GDRs are company-wide policies. They are not superseded by PDRs or ADRs. A PDR or ADR may specify how a product implements this principle, but may not override it.**

---

## Context

**The founder's reasoning (2026-12-31).** The future workforce is a combination of humans and AI. In that world speed is a serious concern, for delivering the service and also for security. Speed must never compromise quality, the trust customers place in us, or our operating principles. The company therefore needs a documented mechanism for how it approaches this, not case-by-case judgement.

**Speed is a security property.** A known weakness stays open until the fix reaches users. A process that is slow for everything is also slow to protect people.

**A mixed workforce moves the bottleneck.** Agents can write code far faster than people can review it. The scarce resource is no longer time to build; it is the attention of the people who decide. Agents also behave differently from colleagues: where information is missing they tend to guess rather than ask, and a rule that nothing checks is easily skipped.


## Decision

**The care a change receives is set by the harm it could do, not by who made it or how urgent it feels. We go fast where a mistake is cheap and easily undone, and we are strict where it could hurt someone or break their trust.**

Four commitments follow, for every product:

1. **Every change has a lane.** Risk decides the review and approval it needs. The person or agent making the change cannot lower it.
2. **Some things never bend for speed:** GDRs, accepted decisions, domain invariants, automated tests, and review by someone other than the author.
3. **Work is written so that a newcomer could do it,** human or AI: what to read, what not to touch, how it will be proven, and when to stop and ask.
4. **We may run a small sample early to learn,** under fixed limits. Gates can move later; none disappears.

This record holds the reasons. The rules live in one place each:

| Rule | Home |
|---|---|
| Lanes, triggers, approvals, urgent fixes | `Company/Governance/Change_Risk_Governance.md` |
| Steps per lane, Stage 6 task format, early samples | `Process/Product_Development_Lifecycle.md` |
| Automated enforcement | `Process/Quality_Gates.md` |

---

## Reasons

- **It protects people sooner.** Lower-risk fixes should reach users faster, serious weaknesses now have a named urgent route, and dangerous changes get more attention because harmless ones no longer compete for it.
- **It keeps judgement with people.** Founders decide what could harm customers and stop approving typo fixes. When everything needs the same approval, approval becomes a habit instead of a judgement.
- **It treats humans and agents alike.** The rules ask what a change could do, not who wrote it, so they hold as the mix of the workforce changes.
- **It makes trust checkable.** A promise to be careful depends on memory. A lane, a test and a named reviewer leave evidence (Principle 7).
- **It is the least process that works** (Principle 9).

---

## Alternatives Considered

### Option A: Keep one process for every change (do nothing)

Simple to explain, and nothing slips into the wrong lane. Rejected: one founder must approve every change, however harmless, so everything moves at the speed of one person. Security weaknesses were not named in the urgent-fix route either. A process this heavy also invites people and agents to skip it.

### Option B: Remove most gates and rely on automated tests

The fastest option. Rejected: tests check what someone thought to test. They cannot say whether a change respects a household's privacy or whether it should exist at all.

### Option C: Stricter rules for AI than for humans

Reassuring, and easy to justify today. Rejected: authorship says little about harm. A human can break an allergy rule as badly as an agent can. The real differences, guessing and skipping unchecked steps, are answered by better task descriptions and by automated checks, which help humans too.

### Option D: Let the author choose the level of review

Lightweight and flexible. Rejected: the author is the person least likely to see their own mistake, and an agent may simply pick the easiest path.

### Option E (chosen): Risk-based lanes, with fixed limits that speed cannot override

---

## Consequences

### Positive

- Small and normal changes stop waiting for a founder, once the automatic lane check exists.
- High-risk changes keep full scrutiny, and compete with fewer harmless ones for it.
- New products inherit the approach instead of inventing one.

### Negative

- **Some changes will reach customers without a founder having seen them.** This is deliberate, and it is the main thing given up.
- A change can be put in the wrong lane. Until the automatic check exists, a reviewer has to catch it.
- Independent agent review costs money and is not proven. Two agents can share the same blind spot, especially if they run on the same model.
- Three documents must stay in agreement.

### Risks

- **One founder is a single point of failure.** High-risk security fixes still need founder approval, so an absent founder could delay the most urgent ones. The policy reduces this by letting anyone responsible for the system switch off a feature or roll back without approval, within limits. It does not remove it; that needs a second trusted approver.
- **Lane creep.** Under pressure, risky work gets described as normal. Mitigation: changed files set the minimum lane, and only a founder may lower it. The automatic check does not exist yet; until it does, a founder confirms each lane.
- **Permanent exceptions.** A sample quietly becomes the product. Mitigation: a sample must end in a recorded decision, and an undecided one blocks the next.

---

## How We Will Know If This Was Right

Review after the first 20 merged changes, then quarterly:

| Question | A warning sign |
|---|---|
| Did harm get through a light lane? | Any safety, privacy or security problem from a Small or Normal change |
| Are we actually faster? | Time from an agreed task to a merged change is not falling |
| Are we protected faster? | Time from finding a security weakness to a released fix is not falling |
| Is founder time going where it matters? | Founders still approve many changes that turn out to be harmless |

If harm gets through a light lane, tighten that lane's triggers first, before slowing everything down.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-12-31 | Proposed | Claude, at the request of @raj-duddu, who supplied the reasoning recorded in Context | PR # (add on merge) |
| 2026-12-31 | Independent review: "accept after fixes". Fixes applied to this record, GOV-004 and PROC-001; fixes not re-reviewed | Independent reviewer agent; fixes by Claude | PR # (add on merge) |
| 2026-12-31 | Accepted | @raj-duddu | Founder decision in the working session of 2026-12-31; PR # (add on merge) |

---

## Related

- `Company/Operating_Principles.md`
- GDR-001 — Trusted Decision Support: people decide, in the product and in how we build it
- GDR-002 — Privacy by Design: one of the areas that is always high-risk
- `Company/Governance/Change_Risk_Governance.md`, `Process/Product_Development_Lifecycle.md`, `Process/Quality_Gates.md` — the rules this record explains
- `Company/Governance/Risk_Register.md`
