---
id: ARC-002
title: Architecture Review — SD-002 MVP-0 Infrastructure Bootstrap
type: architecture-review
status: in-review
owner: architect
depends_on: [SD-002, ADR-001, ADR-002, ADR-003, ADR-004, ADR-005, ADR-006, ADR-009, ADR-014, ADR-015, ADR-016, ADR-017, ADR-018, ADR-019, GDR-002]
referenced_by: []
tags: [architecture-review, stage-5, infrastructure, bootstrap, non-feature]
date: 2026-07-27
---

# Architecture Review — SD-002: MVP-0 Infrastructure Bootstrap

**Feature / PRD:** N/A — this is the first non-feature (infrastructure-only) case to reach Stage 5. Precedent (ARC-001) was written for a feature (PRD-001); this review resolves SD-002 Open Question #4 by establishing that Stage 5 Part A's gate criterion ("Architecture Review Checklist completed") applies regardless of whether the work is tied to a PRD.
**Reviewer:** Architect role (founder sign-off pending — Gate 5, no self-approval)
**Date:** 2026-07-27
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** 9 (Simplicity Is a Feature — least machinery for the bootstrap sequence), 7 (Truth Before Convenience — immutable event/schema history), 5 (Earn Trust Through Transparency — least-privilege IAM, no long-lived secrets)

---

## Operating Principles Alignment

- [x] Governing principles: 5, 7, 9 (infrastructure has no user-facing surface, so principles 0–4, 6, 8 do not apply directly).
- [x] Design aligns with all relevant principles — no conflicts to escalate.
- [x] Feature involves AI output? No — infrastructure only, no AI-generated output at this stage.
- [x] Feature collects or processes user data? No — SD-002 Privacy Impact section confirms no user data exists yet; schema only.

---

## Domain Model Impact

- [x] New domain entities: **none**, except `identities` (auth layer, not a domain entity — see Technical Architecture §37.A).
- [x] New domain events: **none** — this SD provisions the `domain_events` table skeleton but produces no events itself.
- [x] New business invariants: **none.**
- [x] Aggregate boundary changes: **none** — no aggregates exist yet.
- [x] Four-layer identity model: `identities` table created per TA §37.A; Person/Domain/Intelligence layers deferred to feature work. Dependency direction not at risk — no intelligence-layer tables exist yet to reverse against.

**Correction found during this review:** SD-002's original `domain_events` table draft used a nullable `household_id` (reasoned as "not every event is household-scoped, e.g. identity events") and omitted `event_version`, `domain`, `actor_type`, `actor_id`, `source_type`, `reversal_of`, and `privacy_level`, and used a different `learning_impact` enum than the Standard Event Envelope. Per `00_Knowledge_Map.md` Single Source of Truth, the Domain Model owns the data model and the Standard Event Envelope — not SD-002. This has been corrected in SD-002's Data Model section to match `Products/KitchenOS/20_Domain_Model.md` exactly, including the non-negotiable domain rule that every domain event carries `household_id`. Identity events (sign-up, sign-in) are not domain events and were never meant to live in `domain_events` — they belong to the `identities` table only.

---

## API Impact

- [x] New endpoints: `GET /healthz` only (skeleton health check, no domain logic).
- [x] Existing contracts changed: N/A — nothing exists yet.

---

## Database Impact

- [x] New tables/columns: `domain_events` (corrected to match Standard Event Envelope, see above), `identities` (per TA §37.A).
- [x] Schema migration: yes — this is the first migration ever applied. Tooling resolved by ADR-019 (Flyway).
- [x] New indexes: `idx_domain_events_aggregate`, `idx_domain_events_household` (partial, `WHERE household_id IS NOT NULL` — to be removed now that `household_id` is required, see correction above), `idx_domain_events_correlation`.

---

## AI / Household Decision Engine Impact

N/A — no AI signals, recommendations, or ranking exist at this stage. Confirmed by SD-002's own AI Decision Criticality section (GOV-001 does not apply).

---

## Infrastructure Impact

- [x] New infrastructure: GCP project(s), Firebase/Identity Platform, Cloud Run, Cloud SQL, Memorystore, Cloud Storage, Secret Manager, GitHub Actions + Artifact Registry + Cloud Build, Cloud Logging/Error Reporting/Sentry — all already covered by Accepted ADRs (ADR-001–006, ADR-018); no new ADR required for these.
- [x] New GCP services requiring cost/ops assessment: all covered in SD-002's Cost Shape section; two-project topology (Open Question #2, resolved separately) roughly doubles the always-on Cloud SQL/Memorystore footprint — founder sign-off already flagged there, not re-litigated here.
- [x] Offline/Sync impact: N/A — no client application exists at this stage.
- [x] New external dependency requiring an ADR: **yes — database migration tooling.** This was informal until now (no tool specified anywhere in TA or the Engineering Handbook) and is a cross-cutting standard affecting every backend module, CI/CD, Testcontainers, and future products — squarely within Architecture Governance's "informal decision becomes a standard" ADR trigger. See ADR Decision below.
- [ ] Operational signals: smoke-test pass/fail, Cloud SQL connection pool saturation, migration job success/failure and duration. Action per template: add to `Products/KitchenOS/90_Platform_Operations/OPS-001_Monitoring_Signals_Backlog.md` (the active backlog register — Knowledge Map §90) before this review is marked Approved — **outstanding, tracked as a condition below.**

---

## Security Impact

- [x] Touches auth infrastructure (Identity Platform, Secret Manager) — no real user PII yet (schema only).
- [x] New authn/authz rules: Identity Platform sign-in providers (Email/Password, Google, Apple) configured for the first time.
- [ ] New consent grants: N/A — no consent-governed data flows exist at this stage.
- [x] Attack surface: CI/CD-to-GCP authentication is new attack surface. Resolved via SD-002 Open Question #5: Workload Identity Federation (no long-lived exportable key in GitHub Secrets), matching SD-002's own least-privilege IAM language.

**→ Lightweight security review recommended before production traffic** (IAM scoping, Secret Manager setup) — SD-002's Security Considerations section already flags this; not the full `100_Security/` review, which remains scoped to feature-level PII handling.

---

## ADR Decision

- [x] **Yes — new ADR required: ADR-019 (SQL-First Database Migrations with Flyway).** Migration tooling was never decided (SD-002 Open Question #3) and meets the Architecture Governance trigger for a cross-cutting standard. Drafted as `Products/KitchenOS/60_Decision_Records/ADRs/ADR-019_SQL_First_Database_Migrations_With_Flyway.md`, status `proposed`, pending Tech Lead + founder review before Accepted.
- [x] No new ADR required for CI/CD authentication method (Workload Identity Federation) — this is an IAM configuration choice within the already-Accepted GCP (ADR-002) and CI/CD provisioning scope, not a new external dependency or cross-module standard; recorded as a resolution of SD-002 Open Question #5 instead.
- [x] No new ADR required for GCP project topology (separate staging/prod projects) — same reasoning as Open Question #1 (region): a parameter within already-Accepted ADR-002, not a new architectural pattern.

---

## Architecture Review Outcome

- [x] **Approved with conditions** — conditions:
  1. ADR-019 reviewed and Accepted (Tech Lead + founder, no self-approval) before the Data Model bootstrap step (Bootstrap Sequence step 12) is executed.
  2. SD-002's corrected `domain_events` schema (Standard Event Envelope alignment) is the version implemented — do not implement the original draft table.
  3. Monitoring signals named above (smoke test, connection pool, migration job outcome) added to `Products/KitchenOS/90_Platform_Operations/OPS-001_Monitoring_Signals_Backlog.md` before production traffic.
  4. Lightweight security review of IAM/Secret Manager setup completed before production carries real user data (SD-002 Security Considerations).
  5. Solo-founder access-continuity gap (SD-002 Open Question #6) remains open by founder's choice — not a condition of this approval, but flagged as unresolved before production carries real user data.

---

## Amendment — 2026-12-30

**Scope:** the "Correction found during this review" note (Domain Model Impact) and the Database Impact index line; outcome unchanged (Approved with conditions).

A follow-up review found the original correction incomplete. SD-002's `domain_events` table still omitted three canonical envelope fields — `entity_type`, `entity_id`, `occurred_at` — left `learning_impact` nullable although the envelope marks only `causation_id` and `reversal_of` as nullable, and the household index, after its `WHERE` clause was dropped, duplicated the aggregate index. SD-002's Data Model has been corrected accordingly; condition 2 above now refers to *that* version of the schema. The earlier Database Impact line saying the household index is "partial … to be removed" is superseded: the index is now `(household_id, occurred_at)` and the entity index is `(entity_id, occurred_at)`.

Also added to the bootstrap scope: `identity_sessions` (TA §37.A) alongside `identities`, both in a dedicated `identity` schema (ADR-009), delivered as Flyway V001–V003 (ADR-019). TA §37.A's inline `INDEX` clause on `identity_sessions` was not valid PostgreSQL and has been fixed in the TA. The Domain Model's envelope now defines `entity_type`/`entity_id` as the primary record the event is about (aggregate root or an entity inside it; the root remains the sole emitter).

**Open follow-ups (not conditions of this approval):** (a) the Household Timeline's grouping and visibility contract — which event types appear in the Timeline and how events group into entries (`correlation_id` vs `HouseholdTimelineGroupCreated`) — is not yet specified and belongs to the Timeline read-model design; (b) Receipt is modelled as an entity inside the ShoppingTrip aggregate yet is processed independently of a trip (SD-001/ARC-001), an aggregate-boundary inconsistency that needs its own architecture review before the Domain Model changes.

---

## Amendment 2 — 2026-12-30 (bootstrap scope: household root)

**Scope:** bootstrap scope and migration split; outcome unchanged (Approved with conditions).

Founder decision: `households` is the root aggregate — every domain table and every `domain_events` row keys off `household_id` — so deferring it to a future auth SD would leave both current SDs building on schema that does not exist. Bootstrap scope now includes the household root: `persons`, `households`, `household_memberships`. This is the same "every other table depends on it" argument that put `identities` in bootstrap; `persons` rides along because the §37.A bootstrap endpoint writes identity → person → household → membership as one chain. Migration split becomes V001–V004: the household root moves ahead of `domain_events`, which lets `domain_events.household_id` carry a real FK to `households` — DB-level enforcement of the "an event without a household_id is a bug" invariant. `persons`/`households`/`household_memberships` live in the default schema — `identities` and `persons` must stay schema-separated (ADR-009). The bootstrap acceptance criterion now asserts the full chain (identities row + persons row + default household + admin membership), matching §37.A.

---

## Amendment 3 — 2026-12-31 (condition 1 met)

**Scope:** condition 1 only; outcome unchanged (Approved with conditions).

ADR-019 was independently reviewed and then accepted by the founder on 2026-12-31. The founder's acceptance leaves one conflict open: events cannot be deleted, while GDR-002 gives users the right to delete their data. It must be settled before any real user data is stored. Conditions 2–5 are unchanged.
