---
id: GOV-004
title: Change Risk Governance
type: governance
status: active
owner: founders
scope: company-wide
applies_to: [KitchenOS, HealthOS, FinanceOS, LearningOS, all future products]
depends_on: [GDR-001, GDR-002, GDR-003, GOV-001, GOV-003]
date: 2026-12-31
---

# Change Risk Governance

> This document decides how risky a change is and who must approve it. It does not describe the steps each lane follows; those live in `Process/Product_Development_Lifecycle.md` (Lanes).

**Operating Principles:** 7 (Truth Before Convenience), 8 (We Are Stewards, Not Owners), 9 (Simplicity Is a Feature).

---

## Why Lanes Exist

Review attention is the scarcest resource in a team of humans and AI agents, so it goes where a mistake would hurt most. The full reasoning, the alternatives we rejected and what we gave up are in GDR-003.

---

## What Counts as a Change

Code, prompts, AI models, configuration, thresholds, feature flags, infrastructure, data scripts and governed documents. Each needs a reviewed record, even when no pull request is technically required. Prompt, model and threshold changes are never Small.

---

## The Three Lanes

| Lane | A change belongs here when | Approval needed to merge |
|---|---|---|
| **Small** | It meets every Small condition below | Automated checks, plus one reviewer who is not the author (human or agent) |
| **Normal** | It is neither Small nor High-risk | Automated checks, plus one reviewer who is not the author (human or agent) |
| **High-risk** | It meets any High-risk trigger below | Automated checks, one reviewer who is not the author, **and** a founder |

Small and Normal need the same approval. They differ in how much must be written down first, which the lifecycle document defines.

### Small: every condition must hold

- It corrects wording, or restores behaviour that is already documented.
- It adds no dependency, API endpoint, domain event, table or column.
- Reverting it completely undoes it.
- It meets no High-risk trigger.

### High-risk: any one trigger is enough

| Area | Trigger |
|---|---|
| **Safety** | Allergies, dietary restrictions, medical constraints, any rule that blocks unsafe output, or data those rules rely on, such as ingredient names, product matching and household members |
| **AI output** | Anything rated High or Critical by `Company/Governance/AI_Governance.md`, a change to such a rating, or anything that removes or weakens a user confirmation |
| **Identity and access** | Sign-in, sessions, permissions, or who can see which household's data |
| **Security** | Secrets, encryption, network exposure, or removing or weakening a security control |
| **Privacy** | New personal data, a new use of existing data, logging it, consent, retention, deletion, or sending household data to a third party |
| **Money** | Payments, billing, refunds or payouts. Displaying recorded spend is not a trigger |
| **Stored data** | A migration, script or job that changes or removes existing data or columns, or touches the event log or identity tables. Adding a new table is not a trigger |
| **Architecture** | Anything that needs an ADR under `Company/Governance/Architecture_Governance.md` |
| **The rules themselves** | Anything in `Company/` or `Agents/`, the lifecycle's gates, accepting or superseding any decision record, `CODEOWNERS`, the High-risk path list, or the checks that enforce any of these |

**High-risk does not always mean slow.** A High-risk change with no new behaviour, such as an added allergy test or a corrected sentence in this folder, keeps its tests, independent reviewer and founder approval but skips Stages 1–4.

This is not a second AI risk scale. `AI_Governance.md` rates what the AI tells a user; lanes rate how risky a change is to make.

---

## Choosing the Lane

1. **The author proposes a lane** and gives the reason in one line on the pull request.
2. **The files changed set the minimum.** Each implementation repository keeps a list that maps its own paths to the triggers above. If a change touches a listed path, the lane is High-risk whatever the author proposed. Until that list and its automated check exist, a founder confirms the lane of every implementation change.
3. **A reviewer may raise the lane. Only a founder may lower it**, with the reason recorded on the pull request.
4. **When unsure, use the higher lane.**
5. **Splitting is fine; hiding is not.** A High-risk part may be separated so the rest moves faster. Splitting one risky change into harmless-looking pieces is a violation.

---

## What No Lane Relaxes

- GDRs and accepted decision records.
- Domain Model names, events and invariants.
- Automated tests for changed behaviour.
- The author never approves their own change. An agent does not count as a separate reviewer if it wrote the change or shares the author's working context. The reviewer receives the change, its task and the rules, not the author's argument for approval, and records what it checked.
- If the only founder is the author, an independent reviewer approves and the founder records the decision to merge.
- Decision records keep the approval rules in `Company/Governance/Architecture_Governance.md`, including its second reviewer when two or more modules are affected.

---

## Urgent Fixes

**Contain first.** When a live system may be harming users or exposing data, anyone responsible for it, human or agent, may switch off a feature or roll back to the previous release without waiting for approval. They report it to a founder straight away and record what they did. The limits:

- Never switch off a safety, privacy or access control. Switch off the feature that depends on it.
- Never delete data or ship new code.
- Do not roll back to a release with a known P1.
- Revoking a leaked credential is allowed.
- An agent may act only on systems a founder has assigned to it.
- Restoring service needs founder approval. If no founder can be reached, the system stays contained.

**Then fix.** A P1 fix may skip Stages 1–6, as the lifecycle document describes. A weakness that could expose household data, bypass access control or disable a safety check is always P1. The fix does not change lane: a High-risk urgent fix still needs an independent reviewer and a founder before it is released.

---

## Review

Review this document after the first 20 merged changes, and then quarterly. Two questions: did anything harmful get through a lane that was too light, and did founder approval hold up changes that did not need it?

---

## Related

- GDR-003 (Match Process to Risk) — why this policy exists
- `Process/Product_Development_Lifecycle.md` — what each lane must do at each stage, and Early Samples
- `Process/Quality_Gates.md` — how these rules are enforced
- `Company/Governance/AI_Governance.md` — criticality of AI output
- `Company/Governance/Architecture_Governance.md` — when an ADR is required; approval of decision records
- `Company/Operating_Principles.md`
