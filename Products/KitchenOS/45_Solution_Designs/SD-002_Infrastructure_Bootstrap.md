---
id: SD-002
title: MVP-0 Infrastructure Bootstrap — Solution Design
type: solution-design
status: draft
owner: architect
feature: N/A — cross-cutting infrastructure, not tied to a single PRD (see Scope)
depends_on: [ADR-001, ADR-002, ADR-003, ADR-004, ADR-005, ADR-006, ADR-009, ADR-014, ADR-015, ADR-016, ADR-017, ADR-018, ADR-019, GDR-002]
referenced_by: [ARC-002]
tags: [solution-design, infrastructure, gcp, firebase, identity-platform, cloud-run, postgresql, redis, ci-cd, bootstrap]
date: 2026-07-27
---

# SD-002: MVP-0 Infrastructure Bootstrap — Solution Design

**Type:** Solution Design (Low-Level Design)
**Status:** Draft
**Date:** 2026-07-27
**Author:** Architect role (drafted; sponsored by @raj-duddu)
**Reviewer:** Tech Lead (approval required before Stage 6)
**Stage Gate:** Stage 5 — Technical Design

> **Scope:** This document is not tied to a single PRD. It covers *how* to provision the MVP-0 cloud foundation itself — the GCP project, Firebase project, compute, data, and CI/CD layers described at the system level in `Products/KitchenOS/40_Technical_Architecture.md` §37.6 — so that Stage 7 feature development has somewhere to deploy to. Stage 5 Part A (`Process/Product_Development_Lifecycle.md`) explicitly allows infrastructure work to reach this stage without a feature PRD: "If new services, infrastructure, or technology choices are needed... write an ADR." That ADR work is already done and Accepted (ADR-001 through ADR-006, ADR-009, ADR-014 through ADR-018). This document is the Part B Technical Design that operationalizes those decisions — it does not introduce new architectural decisions, it sequences and de-risks the provisioning of ones already made.

---

## Purpose & Scope

Today, KitchenOS exists entirely as design and decision documentation — no GCP project, Firebase project, billing account, or deployed resource exists yet. This SD defines the concrete, ordered steps to stand up the MVP-0 infrastructure foundation: GCP project and billing, Firebase project with Identity Platform upgrade, Cloud SQL (PostgreSQL), Memorystore (Redis), Cloud Storage, Secret Manager, a deployable Cloud Run skeleton service, and a working CI/CD pipeline through to a staging deploy. It stops at a working, empty, deployable foundation — it does not cover any feature's domain logic (that starts once PRD-001/Receipt Scanning clears its own Stage 6, per ARC-001's conditions).

**Out of scope:** application/domain code, feature-specific data models, production traffic cutover, and formal security review (flagged separately below).

---

## Affected Building Blocks

All rows below are **new provisioning**, not changes to existing infrastructure — nothing exists yet. Reference: `Products/KitchenOS/40_Technical_Architecture.md` §37.6 (Cloud Infrastructure), which this SD implements without deviation.

| Building Block | Nature of change |
|---|---|
| GCP Project & Billing | New — project creation, billing account linkage, IAM foundation |
| Firebase Project (Identity Platform tier) | New — linked to the GCP project; Identity Platform upgrade per ADR-018 |
| Compute (Cloud Run) | New — one service, skeleton NestJS container (health check only, no domain logic) |
| Database (Cloud SQL / PostgreSQL) | New — instance + `kitchenos` database; empty except for the `identity` schema (`identities`, `identity_sessions`), the household root (`persons`, `households`, `household_memberships`), and the `domain_events` table skeleton (ADR-004) |
| Cache (Memorystore / Redis) | New — instance for session records (§37.B.2) and future recommendation caching |
| Object Storage (Cloud Storage) | New — bucket for receipt images/attachments, no lifecycle content yet |
| Secrets (Secret Manager) | New — holds Firebase Admin SDK credentials, DB connection string, LLM API keys |
| CI/CD (GitHub Actions + Artifact Registry + Cloud Build) | New — pipeline skeleton per Engineering Handbook §42.5, minus the feature-specific test stages |
| Monitoring (Cloud Logging, Cloud Error Reporting, Sentry) | New — wired at project level, no custom dashboards yet |

---

## Domain Events

**N/A.** This SD provisions infrastructure only; it introduces no domain entities, events, or business logic. The one thing worth noting: the `domain_events` append-only table (ADR-004) should be created as an empty skeleton during database bootstrap (see Data Model Changes) so that the very first feature to ship doesn't also have to design the event-sourcing table from scratch under time pressure.

---

## Data Model Changes

### New tables or columns

```sql
-- Bootstrap-only skeleton, no feature-specific columns yet.
-- Establishes the append-only event log per ADR-004, so PRD-001 (or whichever
-- feature reaches Stage 7 first) starts from a working event table rather
-- than designing it under feature deadline pressure.
--
-- CORRECTED 2026-07-27 (ARC-002 review): the original draft here used a
-- nullable household_id and a shorter field list than the canonical schema.
-- Products/KitchenOS/20_Domain_Model.md is the single source of truth for
-- the data model and the Standard Event Envelope (00_Knowledge_Map.md,
-- Single Source of Truth table) — this table must match it exactly, not
-- define a competing shape. Identity events (sign-up, sign-in) are NOT
-- domain events and do not belong in this table; they live only in
-- `identities` below. Every row in `domain_events` carries a household_id
-- without exception (Domain Model, Business Invariants: "An event without
-- a household_id is a bug").
--
-- CORRECTED AGAIN (ARC-002 amendment): the first correction still omitted
-- entity_type, entity_id, and occurred_at (Domain Model envelope), left
-- learning_impact nullable, and produced two identical indexes. All fixed
-- below. Column order follows the envelope; created_at is the one addition
-- (storage timestamp — the envelope's occurred_at is explicitly "not when it
-- was stored"). entity_type/entity_id follow the Domain Model's definition:
-- the primary record the event is about (aggregate root or an entity inside
-- it); the root remains the sole emitter. No CHECK constraints on the enum
-- columns — the Domain Model owns those value sets and the app validates them.

CREATE TABLE domain_events (
  event_id            UUID PRIMARY KEY,
  event_type          VARCHAR(255) NOT NULL,   -- PascalCase, e.g. "ItemConsumed"
  event_version       INTEGER NOT NULL DEFAULT 1,
  domain              VARCHAR(100) NOT NULL,   -- bounded context name, e.g. "pantry"
  household_id        UUID NOT NULL REFERENCES households(id),  -- always present, no exceptions; FK declarable because V003 creates households first
  actor_type          VARCHAR(20) NOT NULL,    -- 'user' | 'system' | 'ai' | 'expert'
  actor_id            UUID NOT NULL,           -- person_id, system process id, or expert_profile_id
  source_type         VARCHAR(50) NOT NULL,    -- 'cook_mode' | 'receipt_scan' | 'manual' | 'ai_recommendation' | 'expert_plan'
  entity_type         VARCHAR(100) NOT NULL,   -- primary record the event is about, e.g. 'pantry_item'
  entity_id           UUID NOT NULL,           -- the affected entity
  occurred_at         TIMESTAMPTZ NOT NULL,    -- when the event happened (not when it was stored)
  payload             JSONB NOT NULL,
  correlation_id      UUID NOT NULL,
  causation_id        UUID,                    -- nullable: the event_id that caused this event
  reversal_of         UUID,                     -- nullable: the event_id this event reverses or corrects
  learning_impact     VARCHAR(50) NOT NULL,     -- 'learning' | 'no_learning' | 'waste_signal' | 'correction_signal' | 'surplus_signal'
  privacy_level       VARCHAR(20) NOT NULL,     -- 'household' | 'member_only' | 'expert_scoped'
  created_at          TIMESTAMPTZ NOT NULL DEFAULT now()   -- storage timestamp; not part of the envelope
);

CREATE INDEX idx_domain_events_entity      ON domain_events (entity_id, occurred_at);
CREATE INDEX idx_domain_events_household   ON domain_events (household_id, occurred_at);
CREATE INDEX idx_domain_events_correlation ON domain_events (correlation_id);

-- Append-only enforcement (ADR-019, "What This Means in Practice"): the same
-- migration grants the runtime role SELECT and INSERT only, and adds a
-- trigger rejecting UPDATE / DELETE / TRUNCATE for every role. V001–V003 grant
-- the runtime role what sign-up needs; roles themselves are provisioned
-- before the first migration (ADR-019).

-- identities and identity_sessions per TA §37.A Data Model (ADR-018), plus
-- the household root — persons, households, household_memberships (Domain
-- Model). These are the only "real" application schema that belongs in
-- bootstrap: every other table depends on identity_id and household_id
-- existing as foreign-key targets, and the §37.A bootstrap endpoint writes
-- the whole chain (identity → person → default household → admin membership)
-- at first sign-up. Column definitions live in TA §37.A / the Domain Model
-- and are not reproduced here; the physical placement is this SD's decision:
--   * identities and identity_sessions live in a dedicated `identity`
--     Postgres schema — the Domain Model requires identities and persons to
--     live in separate schemas (ADR-009; Domain Model, "identities and
--     persons must live in separate schemas").
--   * persons, households, household_memberships live in the default schema
--     alongside domain_events; persons.identity_id is a cross-schema FK to
--     identity.identities.
--   * identity_sessions' partial index is created with a standalone
--     CREATE INDEX ... WHERE revoked_at IS NULL — TA §37.A's inline INDEX
--     inside CREATE TABLE is not valid PostgreSQL (fixed in the TA).
```

**Proposed migration layout (ADR-019).** Four versioned migrations, applied in order by the migration job. This is a proposed layout, not an applied history: nothing exists in any environment yet, so file names and numbering are finalised when the files are written and can change freely until the first apply to staging (Bootstrap Sequence step 12). From that first apply onward each applied migration is immutable — a mistake is fixed by a new migration, never an edit — so the DDL must be correct before step 12 runs. Test runs against throwaway Testcontainers databases do not count as applied history.

| Migration | Content |
|---|---|
| `V001__create_identity_schema.sql` | `CREATE SCHEMA identity;` |
| `V002__create_identities_and_sessions.sql` | `identity.identities` and `identity.identity_sessions` (TA §37.A columns) plus the partial index on `identity_sessions` |
| `V003__create_household_root.sql` | `persons`, `households`, `household_memberships` (Domain Model columns; default schema) — the root aggregate every domain table and every domain event keys off |
| `V004__create_domain_events.sql` | `domain_events`, its three indexes above, and its append-only controls (ADR-019); `household_id` declared as FK to `households` (only possible because V003 precedes it) |

**Migration tooling: resolved — see ADR-019 (SQL-First Database Migrations with Flyway).** See ADR-019 for the execution pipeline (dedicated migration job, never at application startup) and rollback strategy (expand-and-contract, no destructive `down` scripts). One Testcontainers integration test accompanies V004: it asserts `domain_events`' column set equals the Domain Model's Standard Event Envelope fields (plus `created_at`), so envelope drift is caught by CI instead of by review. A second asserts the append-only controls: the runtime role cannot `UPDATE`, `DELETE` or `TRUNCATE`, and the trigger stops the table owner too (ADR-019).

### Modified tables

N/A — nothing exists yet to modify.

### Four-layer impact check

| Layer | Affected? | Notes |
|---|---|---|
| Auth (identities) | Yes | `identities` and `identity_sessions` created per TA §37.A, in the separate `identity` schema — the only application-layer tables in scope for bootstrap, since every other layer depends on them existing |
| Person | Yes | `persons` created — the identity→person bridge; every member and every `actor_id` resolves through it |
| Domain (household, pantry, meals, etc.) | Partial | `households` + `household_memberships` created — Household is the root aggregate; every domain table and every domain event keys off `household_id`. All other domain tables deferred to feature work |
| Intelligence (ai beliefs, confidence) | No | Deferred to feature work |

> **Invariant check:** N/A at this stage — no intelligence-layer tables exist yet to risk a reversed dependency.

**Migration tooling — resolved.** See ADR-019 and Open Questions #3.

---

## Provisioning Responsibilities

There are no application modules at this stage — the equivalent breakdown is by infrastructure area, each independently ownable and testable.

### GCP Foundation
**Responsibility:** project creation, billing account linkage, IAM baseline (least-privilege service accounts, no personal-account keys used by CI), API enablement (Cloud Run, Cloud SQL Admin, Secret Manager, Cloud Storage, Artifact Registry, Cloud Build).
**Owner:** Founder (org/billing-level actions cannot be delegated to an AI agent).

### Firebase / Identity Platform
**Responsibility:** create Firebase project linked to the GCP project; upgrade to Identity Platform (ADR-018); enable Email/Password, Google, Apple sign-in providers; configure the password policy (8-char minimum, per TA §37.A); reserve configuration for the `beforeCreate` blocking function (ADR-017) and App Check + reCAPTCHA Enterprise (ADR-016) — full implementation of those two is feature work, but the Identity Platform tier itself must exist now since downgrading later is disruptive.
**Owner:** Founder (billing-tier decision) + Architect (SDK/config verification).

### Data Layer
**Responsibility:** Cloud SQL (PostgreSQL) instance provisioning, Cloud SQL Proxy or PgBouncer connection pooling from day one (TA §37.6 explicitly calls this out — insert-heavy `domain_events` writes need it early, not retrofitted at scale), `kitchenos` database creation, `identity` schema + `identities`/`identity_sessions` + household root (`persons`/`households`/`household_memberships`) + `domain_events` bootstrap (Flyway V001–V004), Memorystore (Redis) instance for session records.
**Owner:** Architect / Tech Lead.

### Compute & Deploy
**Responsibility:** minimal NestJS service (health-check endpoint only), Dockerfile, Artifact Registry repository, first Cloud Run deployment.
**Owner:** Engineering.

### CI/CD
**Responsibility:** GitHub Actions workflow implementing the pipeline shape in Engineering Handbook §42.5 (lint → tests → build → deploy staging → smoke test → manual approval → production), minus feature-specific test stages (Safety Regression Gate, BDD scenarios) which activate once the first feature has content to test against. Add a dedicated migration step (ADR-019) between build and deploy, per environment: GitHub Actions authenticates via **Workload Identity Federation** (resolved, Open Questions #5) and triggers a **Cloud Run Job** running Flyway with its own migration service account and Cloud SQL Auth Proxy connection — the GitHub-hosted runner itself never connects to Cloud SQL directly (ADR-019).
**Owner:** Engineering.

### Secrets & Config
**Responsibility:** Secret Manager entries for Firebase Admin SDK service account, database connection string, LLM provider API keys (placeholder until AI Provider Abstraction work begins); confirm no secret ever reaches source control or `.env` files committed to the repo.
**Owner:** Engineering.

### Observability
**Responsibility:** Cloud Logging and Cloud Error Reporting enabled at project level; Sentry project created and wired into the skeleton service; confirm structured logs are queryable before any feature traffic exists.
**Owner:** Engineering.

---

## Architecture Fit

- **Source of truth:** `Products/KitchenOS/40_Technical_Architecture.md` §37.6 — this SD implements that section exactly; no deviations, additions, or new technology choices are introduced here.
- **New infrastructure requiring an ADR:** migration tooling only (ADR-019) — every other service provisioned here (Cloud Run, Cloud SQL, Memorystore, Cloud Storage, Secret Manager, Firebase/Identity Platform) is already covered by an Accepted ADR (ADR-001 through ADR-006, ADR-018). Per `Company/Governance/Architecture_Governance.md`, that means the rest of this work does not itself trigger a new ADR — it is pure execution of already-Accepted decisions.
- **Environment topology (staging vs. production): resolved — separate GCP projects.** The Engineering Handbook's CI/CD pipeline (§42.5) requires a distinct staging deploy before production; neither TA §37.6 nor the Handbook specified whether staging and production share a GCP project or use fully separate ones. **Confirmed 2026-07-27:** two separate GCP projects, `kitchenos-staging` and `kitchenos-prod` — cleaner IAM/billing isolation, no risk of a staging migration touching production data, standard GCP practice. See Open Questions #2.
- **Region:** `us-central1` (Iowa) for all regional resources (Cloud Run, Cloud SQL, Memorystore, Cloud Storage, Cloud Functions) — locked per Open Questions #1. Both staging and production projects use the same region; topology is separate projects (Open Questions #2, resolved).

---

## Bootstrap Sequence

```text
[Founder]                    [GCP]                  [Firebase]              [Engineering]

1. Create GCP org/billing ──►│
2. Create kitchenos-staging  │
   and kitchenos-prod        │
   projects ─────────────────►│
3. Enable required APIs ─────►│  (Cloud Run, Cloud SQL Admin,
                              │   Secret Manager, Cloud Storage,
                              │   Artifact Registry, Cloud Build)
                              │  Region for all regional resources
                              │  below: us-central1 (locked, see
                              │  Open Questions #1)
4. Link Firebase project ────►│─────────────────────►│
5. Upgrade to Identity        │                       │
   Platform tier (ADR-018) ───┼──────────────────────►│
6. Enable sign-in providers   │                       │
   (Email, Google, Apple) ────┼──────────────────────►│
                              │
7. Create service accounts    │                                    ◄── least-privilege, no
   (CI/CD deploy, migration   │                                        personal keys; CI/CD
   job, backend runtime) ───────────────────►│                                        deploy auth via Workload
                              │                                        Identity Federation
                              │                                        (Open Questions #5)
8. Provision Cloud SQL        │
   instance(s) ────────────────►│
9. Provision Memorystore      │
   (Redis) ─────────────────────►│
10. Create Cloud Storage      │
    bucket(s) ──────────────────►│
11. Populate Secret Manager   │                                    ◄── Firebase Admin SDK
    entries ──────────────────────►│                                    key, DB conn string
                              │                                                    │
12. Bootstrap database:                                                            │
    identity schema, identities,                                                   │
    identity_sessions, household root                                              │
    (persons, households,                                                          │
    household_memberships),                                                        │
    domain_events — Flyway V001–V004                                               │
    migration (this doc, Data                                                      │
    Model; ADR-019) ──────────────────────────────────────────────────────────────►│
                              │                                                    │
13. Build skeleton NestJS                                                          │
    service + Dockerfile ───────────────────────────────────────────────────────►│
14. Wire GitHub Actions pipeline                                                   │
    (Engineering Handbook §42.5) ───────────────────────────────────────────────►│
15. First deploy to staging,                                                       │
    smoke test (health check) ─────────────────────────────────────────────────►│
16. Production project mirrors                                                     │
    staging setup, deploy gated                                                    │
    on first feature reaching                                                      │
    Stage 8 (Engineering Handbook)                                                 │
```

Steps 1–3 and 5 (billing, project creation, Identity Platform tier upgrade) require founder-level account actions and cannot be delegated to an engineering agent. Steps 7 onward can be scripted/automated (Terraform or `gcloud`/`firebase` CLI) once the founder-level foundation exists.

---

## AI Decision Criticality

**N/A.** This SD provisions infrastructure; it produces no AI-generated output and makes no AI-influenced decisions. GOV-001 criticality classification does not apply.

---

## Error Cases and Edge Cases

| Case | Expected behaviour |
|---|---|
| Billing account not linked before API enablement | GCP blocks API enablement; must be resolved before step 3 |
| Identity Platform upgrade skipped, blocking functions attempted later | `beforeCreate` deployment fails outright — Identity Platform is a hard prerequisite, not a soft dependency, confirm before building ADR-017 |
| CI/CD service account over-permissioned (e.g. `Project Owner`) | Violates least-privilege; scope to exactly the roles needed (Cloud Run Admin, Secret Manager Secret Accessor, Artifact Registry Writer). Cloud SQL Client belongs to the migration-job and runtime accounts only; CI never connects to the database (ADR-019) |
| Secret committed to source control by accident | Pre-commit hook / GitHub secret scanning should be enabled from step 14, not added later |
| Cloud SQL Proxy/PgBouncer omitted at bootstrap | TA §37.6 explicitly warns this must be day-one, not retrofitted — insert-heavy `domain_events` writes degrade without it |
| Staging and production share one GCP project (if that path is chosen instead) | A staging-only migration or manual query risks touching production data — mitigate with separate databases at minimum if projects aren't separated |

---

## Security Considerations

- **IAM:** least-privilege service accounts for CI/CD deploy and backend runtime; no personal Google account credentials used for automation; org-level audit logging enabled from project creation.
- **Secrets:** all credentials (Firebase Admin SDK key, DB connection string, future LLM API keys) live in Secret Manager, never in source control or CI environment variables set outside a secrets manager.
- **PII exposure:** none yet — no user data exists at this stage. The `identities` table bootstrap (Data Model above) creates schema, not data.
- **Solo-founder access continuity risk (not covered by any existing ADR or GDR):** a single founder currently holds sole GCP org/billing/Firebase-project ownership. There's no documented break-glass or succession plan if that access is lost. Worth a short note somewhere (Risk Register or Engineering Handbook) once bootstrap is real — flagged here, not resolved here.
- **Formal security review:** per `Process/Product_Development_Lifecycle.md` Stage 5 Part A, security review is triggered when a feature "touches auth, encryption, consent, or PII." This SD touches auth infrastructure (Identity Platform, Secret Manager) without yet touching real user data — recommend a lightweight review of the IAM/secrets setup before production traffic, not the full `100_Security/` review (which remains Planned and scoped to feature-level PII handling).

---

## Privacy Impact

- **No user data exists yet** — this SD is infrastructure-only.
- **GCP/Firebase region: locked to `us-central1`** (Open Questions #1). All future household PII (per GDR-002) will be stored and processed there. GDR-002 doesn't mandate a specific region — it states region-agnostic principles (data minimization, purpose limitation) — so this was a deliberate MVP-0 choice, not a compliance requirement, made on the basis of a US-only launch market. Revisit explicitly, not silently, if KitchenOS ever expands to a region where data residency expectations differ (e.g. EU users under GDPR).
- **ConsentGrant:** N/A — no consent-governed data flows exist at this stage.

---

## Cost Shape (MVP-0)

Not a full cost model — a directional check that this bootstrap doesn't silently commit to a large recurring spend, since `Company/Governance/Architecture_Governance.md` requires founder review of new cloud-service costs (already satisfied for the underlying services via ADR-002/ADR-018's Accepted status; this section just confirms bootstrap-time cost shape, it doesn't reopen those decisions).

- Firebase Authentication: free up to 50,000 MAU (ADR-018) — effectively free at bootstrap.
- reCAPTCHA Enterprise: 10,000 free assessments/month (ADR-016) — effectively free at bootstrap, before any real traffic.
- Cloud Run, Cloud SQL, Memorystore: all billed on a small always-on footprint at MVP-0 scale (TA §37.6 explicitly rejects Kubernetes/service meshes for this reason) — the actual dollar figures depend on instance tier choices not yet made; flag as a founder-level sizing decision at provisioning time, not a technology decision requiring a new ADR.
- Two GCP projects (staging + prod — confirmed, Open Questions #2) roughly double the always-on Cloud SQL/Memorystore footprint versus a shared project — an accepted cost/isolation trade-off, signed off by the founder rather than left as a default.

---

## API Contract

**N/A.** No application endpoints exist yet — the skeleton Cloud Run service exposes only a health-check endpoint (`GET /healthz`) to confirm the deployment pipeline works end to end.

---

## Offline Behaviour

**N/A.** No client application exists at this stage of bootstrap.

---

## Testing Strategy

Infra-level verification, not feature testing:

| Test Type | What to Test | Tool |
|---|---|---|
| Smoke test | Cloud Run health-check endpoint responds after deploy | curl / GitHub Actions step |
| Connectivity | Backend can reach Cloud SQL via proxy, and Memorystore, from within Cloud Run | Manual verification at bootstrap, then part of CI/CD smoke stage |
| Secrets | Secret Manager values are retrievable at runtime, not baked into the image | CI/CD pipeline step |
| Auth wiring | A test Firebase user can sign up (Email/Password) and the backend can verify the resulting ID token via Admin SDK | Manual verification at bootstrap |
| Pipeline round-trip | A trivial code change flows: push → lint → build → deploy staging → smoke test → manual approval gate reached | GitHub Actions, end to end |
| IAM | CI/CD service account cannot perform actions outside its granted roles (spot-check, not exhaustive) | `gcloud` IAM policy review |

---

## Acceptance Criteria (Technical)

```gherkin
Given a fresh GCP project with billing linked and required APIs enabled
When the Firebase project is created and linked to it
Then the Identity Platform upgrade completes and Email/Password, Google,
  and Apple sign-in providers are enabled

Given the Cloud SQL instance and Memorystore instance are provisioned
When the skeleton NestJS service starts on Cloud Run
Then it successfully connects to both via Secret-Manager-sourced
  credentials, with no connection string or key present in the container
  image or source control

Given a trivial code change is pushed to the repository
When the GitHub Actions pipeline runs
Then it lints, builds, deploys to the staging Cloud Run service, and the
  health-check smoke test passes, without any step reading a secret from
  anywhere other than Secret Manager

Given a test user signs up via Firebase Email/Password from a minimal
  client (or Firebase console)
When the backend receives a request with that user's ID token
Then Admin SDK verification succeeds and resolves to a newly created row
  in the `identities` table — plus the `persons` bridge row, default
  household, and admin `household_memberships` row the §37.A bootstrap
  flow creates alongside it
```

---

## Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | GCP/Firebase region selection | Founder | **Resolved 2026-07-27 — `us-central1` (Iowa).** Rationale: cheapest GCP region tier at MVP-0 scale; the default fallback region for Cloud Functions, which matters directly for ADR-017's `beforeCreate` blocking function; balanced latency for a US-only MVP audience (Product Vision's example households and regional-pricing framing are US-based); 87% carbon-free energy. Accepted trade-off: this locks in US-only data residency, and the Cloud Storage/Firestore default-location setting is immutable once provisioned — revisit only as a deliberate future decision (e.g. international expansion), not a casual change. Not elevated to a standalone ADR — treated as a parameter within the already-Accepted ADR-002 (GCP), consistent with how instance-tier sizing is treated in Cost Shape above. |
| 2 | Staging/production topology: separate GCP projects (this SD's recommendation) vs. shared project with separate databases. Neither TA §37.6 nor the Engineering Handbook specifies this. | Founder + Architect | **Resolved 2026-07-27 — two separate GCP projects, `kitchenos-staging` and `kitchenos-prod`.** Rationale: cleaner IAM/billing isolation, no risk of a staging migration touching production data, standard GCP practice; this SD's own recommendation, confirmed by founder. Not elevated to a standalone ADR — same treatment as Open Question #1 (region): a parameter within already-Accepted ADR-002, not a new architectural pattern. See Architecture Fit and Cost Shape (two-project topology roughly doubles the always-on Cloud SQL/Memorystore footprint — accepted trade-off for isolation). |
| 3 | Database migration tooling (e.g., Prisma Migrate, TypeORM migrations, Flyway, or plain SQL scripts) — not specified anywhere in TA or the Engineering Handbook. Needed before the `domain_events`/`identities` bootstrap in this SD can actually run. | Tech Lead | **Resolved 2026-07-27 — Flyway, with immutable versioned SQL migrations.** Elevated to **ADR-019** (`Products/KitchenOS/60_Decision_Records/ADRs/ADR-019_SQL_First_Database_Migrations_With_Flyway.md`, accepted 2026-12-31) rather than resolved inline, because migration tooling is a cross-cutting standard affecting every backend module, CI/CD, Testcontainers, and future products (Architecture Governance's "informal decision becomes a standard" ADR trigger) — unlike Open Questions #1/#2, which are parameters within an existing ADR. Resolving this also surfaced a real defect: the `domain_events` table drafted earlier in this SD did not match the Standard Event Envelope in `Products/KitchenOS/20_Domain_Model.md` (nullable `household_id`, missing fields, wrong `learning_impact` enum) — corrected in the Data Model section above; see ARC-002. A later review found that first correction itself incomplete (missing `entity_type`, `entity_id`, `occurred_at`; nullable `learning_impact`; duplicate index) and fixed it — see ARC-002's amendment note. |
| 4 | Should a formal `ARC-XXX` Architecture Review checklist (Stage 5 Part A) also be completed for this work, or does citing the already-Accepted foundational ADRs satisfy that gate? Precedent (ARC-001) was written for a feature (PRD-001); this is the first non-feature case. | Founder | **Resolved 2026-07-27 — yes.** Stage 5 Part A's gate criteria (`Process/Product_Development_Lifecycle.md`) list "Architecture Review Checklist completed" unconditionally, with no carve-out for non-feature infrastructure work — citing already-Accepted ADRs satisfies "When an ADR is Required," a separate question from whether the checklist artifact itself must exist. Completed as `Products/KitchenOS/45_Solution_Designs/ARC-002_SD-002_Architecture_Review.md` (most sections N/A by this SD's own scope; Infrastructure and Security sections substantive). Sets precedent for future non-feature infra SDs. |
| 5 | CI/CD-to-GCP authentication: long-lived service account JSON key (simpler, weaker) vs. Workload Identity Federation (no long-lived key, GCP-recommended). Not yet decided. | Engineering | **Resolved 2026-07-27 — Workload Identity Federation.** No long-lived exportable key sitting in GitHub Secrets; Google's own recommended pattern for GitHub Actions (native support via `google-github-actions/auth`); matches this SD's existing Security Considerations language (no personal-account keys, least privilege); no legacy constraint pulls toward the simpler JSON-key option since this is a first-time setup. Not elevated to an ADR — an IAM configuration choice within already-Accepted ADR-002/CI-CD provisioning scope, not a new external dependency or cross-module pattern. |
| 6 | Solo-founder GCP/Firebase account access continuity — no break-glass or succession plan exists anywhere in the repo. | Founder | Open — not blocking bootstrap, but worth resolving before production carries real user data. **Deferred by founder decision 2026-07-27:** left as an open question here rather than logged to the Risk Register for now. |

---

## Related

- Technical Architecture: `Products/KitchenOS/40_Technical_Architecture.md` §37.6 (Cloud Infrastructure) — the section this SD implements
- Technical Architecture: `Products/KitchenOS/40_Technical_Architecture.md` §37.A (Authentication Layer) — source for the `identities` table definition
- Engineering Handbook: `Products/KitchenOS/50_Engineering_Handbook.md` §42 (MVP-0 Tech Stack), §42.5 (CI/CD Pipeline)
- ADRs: ADR-001 (Flutter), ADR-002 (GCP), ADR-003 (PostgreSQL), ADR-004 (Event Sourcing), ADR-005 (Modular Monolith), ADR-006 (Cloud Run), ADR-009 (Identity Isolation), ADR-014 (Session Continuity, amended), ADR-015 (Offline Cache Encryption), ADR-016 (App Check/reCAPTCHA Enterprise), ADR-017 (Breached-Password Check), ADR-018 (Firebase Authentication + Custom Session Policy Layer), ADR-019 (SQL-First Database Migrations with Flyway — resolves Open Question #3)
- ARC-002: Architecture Review — SD-002 (resolves Open Question #4; documents the Standard Event Envelope correction to this SD's Data Model)
- GDR-002: Privacy by Design — region/data-residency posture referenced in Privacy Impact
- `Company/Governance/Architecture_Governance.md` — "When an ADR is Required" and cost-review rules, both confirmed satisfied rather than triggered by this SD
- `Process/Product_Development_Lifecycle.md` — Stage 5 (this document), Stage 6 (Planning, next step once this SD is reviewed)
