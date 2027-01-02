---
id: PROC-001
title: KitchenOS Product Development Lifecycle
type: process
status: active
owner: product
depends_on: [GDR-003, GOV-004, GOV-003]
referenced_by: [GOV-004]
tags: [process, lifecycle, stage-gates, delivery, development, ai-agents, governance]
date: 2026
---

# KitchenOS: Product Development Lifecycle

> This document defines how KitchenOS transforms an idea into a shipped product feature. It governs how all other knowledge documents get created, reviewed, and updated. Every team member — human or AI agent — follows this lifecycle.

---

## Two Dimensions of Documentation

KitchenOS documentation has two distinct dimensions that must not be confused:

| Dimension | Purpose | Documents |
|---|---|---|
| **Knowledge** | What we know — static, enduring facts about product and technology | `Company/`, `Products/KitchenOS/`, `Knowledge/` — Vision, Domain Model, Architecture, Shared Patterns etc. |
| **Process** | How work flows — dynamic, operational, from idea to production | `Process/` — this document |

Knowledge documents describe *what exists*. This document describes *what happens next*.

---

## The Three Sections

```text
Product Design/
├── Company/        Why the company exists; Operating Principles and Governance that constrain all work
├── Products/KitchenOS/  What KitchenOS is, how it works, why decisions were made
├── Knowledge/      Shared concepts reusable across all products
├── Process/        How ideas become shipped features
└── Templates/      Reusable formats and checklists
```

---

## Lifecycle Overview

```text
1. Idea
        │
        ▼
2. Discovery
        │
        ▼
3. Product Definition (PRD)
        │
        ▼
4. UX Design
        │
        ▼
5. Architecture Review
        │
        ▼
6. Planning
        │
        ▼
7. Development
        │
        ▼
8. Testing
        │
        ▼
9. Release
        │
        ▼
10. Operate
        │
        ▼
11. Learn
        │
        ▼
12. Iterate  ──────────────────► back to Stage 3 or Stage 1
```

**Current vs. Future:**
Stages 1–9 are active at MVP. Stages 10–12 become operational post-launch. All stages are documented now so the process is ready when needed.

---

## Lanes

Not every change needs every stage. `Company/Governance/Change_Risk_Governance.md` decides which lane a change is in and who approves it. This table says what each lane does. Why we work this way, including the Stage 6 task format and early samples, is recorded in GDR-003.

| Stage | Small | Normal | High-risk |
|---|---|---|---|
| 1–2 Idea, Discovery | Skip | A few lines in the PRD's Background section | Full stage |
| 3 Product Definition | Skip | Short PRD: problem, scope, acceptance criteria, scenarios | Full PRD |
| 4 UX Design | Skip | Only if a screen changes | Full stage, including error and empty states |
| 5 Architecture | Skip | Confirm that no High-risk trigger applies; brief design section in the PRD | Architecture Review Checklist, Solution Design if complex, Security Review if flagged |
| 6 Planning | One task | Task list | Task list, approved by a founder |
| 7 Development | Tests for the change; independent review | Full stage | Full stage; founder approval to merge |
| 8 Testing | Automated tests | The test types that apply to the change | Every applicable test type, plus founder acceptance |
| 9 Release | Normal pipeline | Behind a feature flag | Behind a feature flag, with a rehearsed rollback |

A Normal change with nothing visible to users, such as a refactor or a dependency patch, needs no PRD or feature flag. Where a stage below asks for more documentation than the lane requires, the lane wins. A lane never overrides `Company/Governance/`, the Engineering Handbook, the bug and regression gates, or the P1 hotfix route. If a change turns out to meet a High-risk trigger partway through, stop and complete the stages it skipped before continuing.

---

## Stage 1 — Idea

**Question:** Is this worth exploring?

**Activities:**
- Articulate the problem in one sentence.
- Check alignment with Operating Principles (`Company/Operating_Principles.md`) — does this reveal a better possibility or reduce complexity for real users?
- Check alignment with Product Vision principles (`Products/KitchenOS/10_Product_Vision.md`, Sections 1–9).
- Check alignment with North Star Metric: does this increase Weekly Trusted Household Decisions Completed?
- Check the Open Questions register (`Products/KitchenOS/10_Product_Vision.md`, Section 60) — is this already logged?
- Quick competitor check.

**Gate criteria — cannot proceed to Stage 2 until:**
- [ ] Problem statement written in one sentence.
- [ ] Aligned with at least one Product Vision principle.
- [ ] Not a duplicate of an existing feature or open question.

**Outputs:**
- Epic (1 paragraph: problem, hypothesis, success signal).

**Responsible:** Product Owner / Product Agent.

---

## Stage 2 — Discovery

**Question:** Do we understand the problem well enough to define a solution?

**Activities:**
- User research or interview synthesis (for human users).
- Review existing household behaviour data if available.
- Review any related PRDs already in `Products/KitchenOS/30_PRDs/`.
- Document findings in discovery notes.
- Assess effort vs. value at a high level.

**Gate criteria — cannot proceed to Stage 3 until:**
- [ ] Discovery notes written.
- [ ] Problem validated (not just assumed).
- [ ] Effort-value assessment completed.

**Outputs:**
- Discovery Notes (informal, may live in the PRD as a "Background" section).

**Responsible:** Product Owner / Research Agent.

---

## Stage 3 — Product Definition

**Question:** What exactly are we building and how do we know it's done?

**Activities:**
- Write a PRD using `Templates/PRD_Template.md`.
- Define user stories with acceptance criteria.
- Write BDD scenarios (Given / When / Then).
- Identify any new domain entities or events — if found, flag for Domain Model review (Stage 5).
- Review against Product Vision principles.
- If this is a significant product scope or strategy decision, write a PDR using `Templates/PDR_Template.md`. PDR must cite Operating Principles.

**Gate criteria — cannot proceed to Stage 4 until:**
- [ ] PRD written and reviewed.
- [ ] Acceptance criteria defined for all user stories.
- [ ] BDD scenarios written for all critical paths.
- [ ] PDR written if a significant product decision is being made.

**Outputs:**
- `Products/KitchenOS/30_PRDs/PRD-XXX_Feature_Name.md`
- `Products/KitchenOS/60_Decision_Records/PDRs/PDR-XXX_Decision.md` (if applicable)

**Responsible:** Product Owner / Product Agent.

---

## Stage 4 — UX Design

**Question:** What will the user see and how will they interact with it?

**Activities:**
- Create wireframes and screen flows referenced in the PRD.
- Validate every screen against the "Every Screen Answers a Question" principle (`Products/KitchenOS/10_Product_Vision.md`, Section 8.3).
- Reference — do not modify — `Products/KitchenOS/70_UX_Design_System/` for existing components.
- Identify any new reusable components needed — document them in `Products/KitchenOS/70_UX_Design_System/` if they qualify.
- If a significant UX pattern decision is made, write a UXDR using `Templates/PDR_Template.md` (adapted for UX). UXDR must cite Operating Principles.

**Gate criteria — cannot proceed to Stage 5 until:**
- [ ] Wireframes or screen flows exist for all user stories in the PRD.
- [ ] Each screen's question is identified.
- [ ] Empty states, error states, and loading states designed.
- [ ] UX aligned with Product Vision principles (Sections 8–23).

**Outputs:**
- Wireframes / flows (attached to PRD or in Design System).
- `Products/KitchenOS/60_Decision_Records/UXDRs/UXDR-XXX_Decision.md` (if applicable).

**Responsible:** Designer / Design Agent.

---

## Stage 5 — Architecture Review and Technical Design

**Question:** Does this feature change how the system is built? How specifically will it be implemented?

Stage 5 has two parts that may overlap for simple features or run sequentially for complex ones.

### Part A — Architecture Review

**Activities:**
- Review the PRD and UX for new domain entities, events, or services.
- If new domain entities or events are needed: update `Products/KitchenOS/20_Domain_Model.md`.
- If new services, infrastructure, or technology choices are needed: update `Products/KitchenOS/40_Technical_Architecture.md`.
- Use `Templates/Architecture_Review_Checklist.md` to assess impact — including Operating Principles alignment.
- If a significant technology or infrastructure decision is made, write an ADR using `Templates/ADR_Template.md`. ADR must cite Operating Principles.
- Security review: does this feature touch auth, encryption, consent, or PII? Flag for Security review.

### Part B — Technical Design (LLD)

> **Terminology:** Technical Design is the activity. The document it produces is called a **Solution Design (SD)**. These terms are interchangeable in conversation; use "Solution Design" when referring to the document.

> **Numbering:** SD numbers are a single sequence assigned in the order Solution Designs are written — they are **not** the PRD number, and the two will drift apart over time (e.g. SD-002 is cross-cutting infrastructure with no PRD at all; the PRD-002 feature's own Solution Design is a later, higher number). A Solution Design links to its PRD through its `feature:` frontmatter field (`feature: PRD-XXX`, or `feature: N/A — <reason>` for cross-cutting work not tied to a single PRD) — never by assuming the numerals match. This mirrors how ADR/PDR/UXDR numbers already relate to PRD numbers: not at all, by design.

**Activities:**
- For **simple features**: add a brief Technical Design section to the PRD.
- For **complex features** (new services, non-trivial data flows, significant domain model changes): write a full Solution Design using `Templates/LLD_Template.md`.
- Solution Design covers: module responsibilities, sequence diagrams, data model changes, API contract, offline behaviour, testing strategy.
- Tech Lead review of Solution Design required before proceeding.

**Gate criteria — cannot proceed to Stage 6 until:**
- [ ] Architecture Review Checklist completed.
- [ ] Domain Model updated if new entities or events are introduced.
- [ ] ADR written if a significant technology decision is being made.
- [ ] Security impact assessed (flag or clear).
- [ ] Technical Design written (brief in PRD, or full Solution Design for complex features).
- [ ] Tech Lead has approved the Technical Design.

**Outputs:**
- `Products/KitchenOS/45_Solution_Designs/ARC-XXX_PRD-XXX_Architecture_Review.md` — the completed Architecture Review Checklist (Part A), including gate outcome and conditions. See `00_Knowledge_Map.md` Documentation Manifest for its governance class.
- Updated `Products/KitchenOS/20_Domain_Model.md` (if changed).
- Updated `Products/KitchenOS/40_Technical_Architecture.md` (if changed).
- `Products/KitchenOS/60_Decision_Records/ADRs/ADR-XXX_Decision.md` (if applicable).
- `Products/KitchenOS/45_Solution_Designs/SD-XXX_Feature.md` (for complex features).

**Responsible:** Architect / Tech Lead / Architect Agent.

---

## Stage 6 — Planning

**Question:** Could someone with no memory of our earlier conversations, human or AI, do each task correctly?

People fill gaps by asking a colleague. Agents fill gaps by guessing. A task must therefore carry what it needs, and say when to stop and ask.

**Activities:**
- Break the work into tasks, each small enough for one person to review in one sitting.
- Write each task using the fields below.
- Order the tasks. Tasks that would change the same files run one after another, not in parallel.
- Name who does each task and who reviews it. They are never the same person or agent.
- Confirm which items in `Templates/Definition_of_Done.md` apply.

**Every task states:**

| Field | What it says |
|---|---|
| Goal | The outcome, linked to a PRD scenario or acceptance criterion |
| Lane | Small, Normal or High-risk, with a one-line reason |
| Read first | The exact documents and sections needed, and no more |
| Boundaries | The modules it may change, and anything it must not touch |
| Proof | The tests or commands that must pass, agreed before the code is written |
| Stop and ask when | At least: a specification contradicts itself, a new dependency or event name seems necessary, or the work leaves its boundaries |
| Done by / reviewed by | Two different people or agents |

A Small change needs only Goal, Lane and Proof.

**Size, not hours.** Tasks are not estimated in time. If a task is too big to review in one sitting, split it.

**Gate criteria — cannot proceed to Stage 7 until:**
- [ ] Every task has all the fields its lane requires.
- [ ] Every PRD scenario in scope is covered by at least one task.
- [ ] Order and file conflicts are identified.
- [ ] High-risk work: a founder has approved the task list.

**Outputs:**
- Tasks, kept as issues in the product's implementation repository (Stage 6+ artifacts live there, ADR-013). Each pull request links to its task.

**Responsible:** Engineering Manager role (`Agents/Engineering_Manager.md`).

---

## Stage 7 — Development

**Question:** Are we building it correctly?

**Activities:**
- Follow `Products/KitchenOS/50_Engineering_Handbook.md` for all engineering practices.
- TDD: write failing tests before implementation.
- BDD: validate acceptance criteria from PRD using BDD scenarios.
- Code review required before merge.
- Feature flag all new features (no dark launches without flags).

**Gate criteria — cannot merge until:**
- [ ] All tests pass.
- [ ] BDD scenarios from PRD pass.
- [ ] Code review approved.
- [ ] Feature flagged.

**Outputs:**
- Code + tests.
- Feature flag configuration.

**Responsible:** Engineer / Flutter Agent + Backend Agent.

---

## Stage 8 — Testing

**Question:** Does it work correctly for users at every level?

### Testing Taxonomy

| # | Type | What It Validates | Who Runs It | When |
|---|---|---|---|---|
| 1 | **Unit tests** | Individual functions, methods, business rules | Engineer | Stage 7 (before merge) |
| 2 | **Widget tests** | Flutter UI components in isolation | Engineer | Stage 7 (before merge) |
| 3 | **Golden tests** | Visual regression for Flutter components | Engineer | Stage 7 (before merge) |
| 4 | **Integration tests** | API endpoints, service ↔ database interactions | Engineer / QA | Stage 8 |
| 5 | **BDD / Acceptance tests** | PRD acceptance criteria end-to-end | QA | Stage 8 |
| 6 | **E2E tests** | Full user journey across mobile + backend | QA | Stage 8 |
| 7 | **Regression tests** | Existing features not broken by the change | QA | Stage 8 |
| 8 | **Offline / Sync tests** | Feature works offline; sync resolves correctly | QA | Stage 8 |
| 9 | **AI recommendation tests** | AI output is safe, contextually correct, not stale | QA + Product | Stage 8 |
| 10 | **Accessibility tests** | Screen reader, contrast, tap target size | Engineer / QA | Stage 8 |
| 11 | **Security tests** | Auth, permissions, PII exposure (if Stage 5 flagged) | Security / QA | Stage 8 |
| 12 | **Performance tests** | Latency, memory, load (for data-heavy or AI features) | Engineer / QA | Stage 8 |
| 13 | **UAT (User Acceptance Testing)** | Feature meets real user needs — validated with actual users or founder | Product | Stage 8 (pre-release) |
| 14 | **Smoke tests** | Critical paths working immediately after deployment | QA / DevOps | Stage 9 (post-deploy) |

Types 1–3 run in Stage 7 and are gates for merge. Types 4–13 run in Stage 8 and are gates for release. Type 14 runs post-deploy in Stage 9.

---

### Bug Severity Classification

Every bug found at any testing level is classified by severity before routing.

| Severity | Definition | Example | Release Impact |
|---|---|---|---|
| **P1 — Blocker** | Feature cannot be used at all; data loss, safety risk, or a weakness that could expose household data, bypass access control or disable a safety check | Receipt scan crashes app; allergy check skipped | Blocks release entirely |
| **P2 — Critical** | Core functionality broken for most users; no workaround | Pantry not updating after cook; shopping list not saving | Blocks release |
| **P3 — Major** | Significant degradation with a workaround; affects many users | Wrong item count displayed; offline mode shows stale data | Deferred to next sprint unless close to fix |
| **P4 — Minor** | Cosmetic or edge-case issue; low user impact | Spacing inconsistency; tooltip typo | Deferred to backlog |

---

### Bug Routing by Test Level

| Found At | Severity | Routes To | Gate |
|---|---|---|---|
| Unit / Widget / Golden | Any | Fix before merge — stay in Stage 7 | Blocks merge |
| Integration / BDD / E2E | P1 or P2 | Back to Stage 7 → re-run Stage 8 | Blocks Stage 9 |
| Integration / BDD / E2E | P3 or P4 | Log in backlog, proceed with release | Does not block |
| Offline / Sync tests | P1 or P2 | Back to Stage 7 → re-run offline tests | Blocks Stage 9 |
| AI recommendation tests | P1 (safety) | Back to Stage 7 — safety issues always block | Blocks Stage 9 |
| AI recommendation tests | P3 or P4 | Log and tune post-release | Does not block |
| Accessibility / Security | Any | Back to Stage 7 → re-test | Blocks Stage 9 |
| UAT | P1 or P2 | Back to Stage 7 | Blocks Stage 9 |
| UAT | P3 or P4 | Captured as new Epic (Stage 1) or PRD amendment | Does not block |
| Post-deploy Smoke (Stage 9) | P1 | Trigger rollback immediately | Rollback |
| Post-deploy Smoke (Stage 9) | P2 | Hotfix sprint → Stages 7→8→9 | Monitor closely |
| Production (Stage 10) | P1 | Hotfix — bypass Stages 1–6, go to 7→8→9 | Freeze other releases |
| Production (Stage 10) | P2 | Hotfix sprint next cycle | Does not freeze |
| Production (Stage 10) | P3/P4 | Backlog | Scheduled normally |

---

### Regression Gate

When a P1 or P2 bug is fixed, the following test types must re-run before proceeding:

```text
Fix committed
      │
      ▼
Unit tests (mandatory)
      │
      ▼
Integration + BDD tests (mandatory)
      │
      ▼
E2E tests (mandatory for P1; recommended for P2)
      │
      ▼
Regression tests (mandatory)
      │
      ▼
Re-verify the specific test that originally failed (mandatory)
```

P3 / P4 fixes only require the directly affected test type to re-run.

---

**Gate criteria — cannot proceed to Stage 9 until:**
- [ ] All PRD acceptance criteria verified (BDD pass).
- [ ] No P1 or P2 bugs open.
- [ ] All P3/P4 bugs logged in backlog with owner.
- [ ] Offline/sync tests pass.
- [ ] Security items from Stage 5 cleared.
- [ ] UAT sign-off from Product Owner.
- [ ] Accessibility tests pass for all new screens.

**Outputs:**
- QA sign-off with bug log.
- Test results summary (pass/fail per type).
- P3/P4 backlog items created.

**Responsible:** QA / Product Owner / QA Agent.

---

## Stage 9 — Release

**Question:** Are we deploying safely?

**Activities:**
- CI/CD pipeline runs automatically on merge to main.
- Enable feature flag for staged rollout (internal → beta → all users).
- Monitor error rates, latency, and user signals in the first 24 hours.
- Rollback plan documented and tested before release.

**Gate criteria — cannot release until:**
- [ ] CI/CD pipeline passes.
- [ ] Rollback plan documented.
- [ ] Monitoring alerts configured.

**Outputs:**
- Deployed feature.
- Release notes (internal).

**Responsible:** DevOps / DevOps Agent.

---

## Stage 10 — Operate *(Post-MVP)*

**Question:** Is the feature running healthily in production?

**Activities:**
- Monitor logs, metrics, and alerts in `Products/KitchenOS/90_Platform_Operations/`.
- Incident response if issues arise.
- Runbook updated for any new operational procedures.

**Responsible:** SRE / SRE Agent.

---

## Stage 11 — Learn *(Post-MVP)*

**Question:** Did we solve the right problem?

**Activities:**
- Review feature analytics against acceptance criteria and North Star Metric.
- Collect user feedback and support signals.
- Update the Open Questions register (`Products/KitchenOS/10_Product_Vision.md`, Section 60) with findings.

**Responsible:** Product Owner / Analytics Agent.

---

## Stage 12 — Iterate *(Post-MVP)*

**Question:** What should we do differently next?

**Activities:**
- Feed findings back into Stage 3 (new PRD iteration) or Stage 1 (new idea).
- Update the PRD with learnings if the feature continues to evolve.

**Responsible:** Product Owner.

---

## Document Output Per Stage

Every stage produces or updates exactly one class of documents. Nothing gets lost.

| Stage | Document(s) Updated or Created |
|---|---|
| 1 — Idea | Epic (informal) |
| 2 — Discovery | Discovery notes (in PRD background) |
| 3 — Product Definition | `Products/KitchenOS/30_PRDs/PRD-XXX.md`, `Products/KitchenOS/60_Decision_Records/PDRs/PDR-XXX.md` |
| 4 — UX Design | Wireframes in PRD, `Products/KitchenOS/60_Decision_Records/UXDRs/UXDR-XXX.md` |
| 5 — Architecture Review | `Products/KitchenOS/45_Solution_Designs/ARC-XXX_Architecture_Review.md`, `Products/KitchenOS/20_Domain_Model.md`, `Products/KitchenOS/40_Technical_Architecture.md`, `Products/KitchenOS/60_Decision_Records/ADRs/ADR-XXX.md` |
| 6 — Planning | Engineering tickets |
| 7 — Development | Code + tests |
| 8 — Testing | QA sign-off |
| 9 — Release | Release notes, monitoring config |
| 10 — Operate | `Products/KitchenOS/90_Platform_Operations/` runbooks |
| 11 — Learn | Open Questions register, analytics |
| 12 — Iterate | Updated PRD or new Epic |

---

## Early Samples (Exception Path)

**Question:** Can we learn something important by running a small slice before every gate is met?

An early sample is a thin, working slice of a feature that already has a PRD. It moves some gates later. It never removes one.

**A sample may start when:**
- [ ] A founder has approved it, by name and date, whatever its lane.
- [ ] The PRD exists, with acceptance criteria and wireframes for the slice being built (Stages 3–4).
- [ ] The PRD has a sample section stating what is included, what is left out, the limits, and every gate being deferred.
- [ ] If a Stage 5 condition is deferred, the Architecture Review carries a dated amendment saying why that is safe for this slice.
- [ ] A Stage 6 task list exists for the slice.

**Limits, for as long as it is a sample:**
- It runs on a developer machine with test data only. No real household data, and no use in a shared or hosted environment. If the code is merged, it stays switched off in every hosted environment.
- It is behind a feature flag that is off by default, and the software refuses to start in production with the flag on.
- One sample at a time.

**Gates that can be deferred:** full Solution Design approval, Security Review, prerequisite features, offline behaviour, and Stage 8 testing beyond the slice itself.

**Never deferred:** GDRs, accepted ADRs, Domain Model names and invariants, automated tests for the slice, and review by someone other than the author (human or agent) before merge.

**A sample ends in one of two ways:**
- **Continue:** every deferred gate is met, in full, before real data, any hosted environment, or work beyond the slice. The PRD's sample section records each one as it closes.
- **Stop:** the code is removed, and what was learned is recorded in the PRD.

The founder makes that choice when the sample is first demonstrated. An undecided sample blocks the next one.

---

## AI Agent Assignments *(Future State)*

When AI agents are introduced, each stage has a designated responsible agent. Stage gates become agent handoff contracts: an agent cannot pass output to the next agent until all gate criteria are met.

| Stage | Responsible Agent | Inputs | Outputs |
|---|---|---|---|
| 1 — Idea | Product Agent | Product Vision, North Star | Epic |
| 2 — Discovery | Research Agent | Epic, existing PRDs | Discovery notes |
| 3 — Product Definition | Product Agent | Discovery notes | PRD, BDD scenarios |
| 4 — UX Design | Design Agent | PRD, Design System | Wireframes, UXDR |
| 5 — Architecture Review | Architect Agent | PRD, Domain Model | Updated Domain Model, ADR |
| 6 — Planning | Engineering Manager Agent | PRD, Solution Design, change lane | Tasks as issues in the implementation repository |
| 7 — Development | Flutter Agent + Backend Agent | Tickets, Engineering Handbook | Code + tests |
| 8 — Testing | QA Agent | PRD acceptance criteria, code | QA sign-off |
| 9 — Release | DevOps Agent | Tested code, rollback plan | Deployed feature |
| 10 — Operate | SRE Agent | Monitoring config | Incident runbooks |
| 11 — Learn | Analytics Agent | Metrics, feedback | Learnings report |
| 12 — Iterate | Product Agent | Learnings | Updated PRD or new Epic |

---

## Governance Summary

Governance activities and where they are defined:

| Activity | When It Happens | Defined In |
|---|---|---|
| Change lane and who approves | Before Stage 6; rechecked at every review | `Company/Governance/Change_Risk_Governance.md` |
| Stage Gate approval | Between every stage | This document |
| Definition of Done | Stage 7 (Development) | `Templates/Definition_of_Done.md` |
| Architecture Review | Stage 5 | `Templates/Architecture_Review_Checklist.md` |
| Security Review | Stage 5 (flagged) | `Products/KitchenOS/100_Security/` *(planned)* |
| Release approval | Stage 9 | `Products/KitchenOS/90_Platform_Operations/` *(planned)* |
