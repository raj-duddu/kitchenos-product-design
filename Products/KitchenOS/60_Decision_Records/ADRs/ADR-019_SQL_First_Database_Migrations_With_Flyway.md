---
id: ADR-019
title: SQL-First Database Migrations with Flyway
type: adr
status: accepted
owner: architecture
depends_on: [ADR-003, ADR-004, ADR-006, GDR-002]
referenced_by: []
operating_principles: ["7. Truth Before Convenience", "8. We Are Stewards, Not Owners", "9. Simplicity Is a Feature"]
tags: [migrations, flyway, postgresql, ci-cd, schema, event-sourcing]
date: 2026-07-27
---

# ADR-019: SQL-First Database Migrations with Flyway

**Status:** Accepted
**Date:** 2026-07-27
**Deciders:** Founder (@raj-duddu); drafted by the Architect role, independently reviewed by a separate agent
**Stage Gate:** Stage 5 of Product Development Lifecycle
**Operating Principles:** implements 7 (Truth Before Convenience) and 9 (Simplicity Is a Feature); trades off against 8 (We Are Stewards, Not Owners) — append-only enforcement leaves account erasure unresolved, see Risks

---

## Context

SD-002 (MVP-0 Infrastructure Bootstrap) needs to provision the `domain_events` and `identities` tables before any feature can deploy, but no tool exists to apply, track, or promote schema changes across local Testcontainers, staging Cloud SQL, and production Cloud SQL — SD-002 Open Question #3 flagged this as blocking its Data Model bootstrap step. Nothing in the Technical Architecture or Engineering Handbook specifies migration tooling; this has been informal until now. Per `Company/Governance/Architecture_Governance.md` ("When an ADR is Required" — a decision that was previously informal becomes a standard), this needs a formal decision: the tool touches every backend module, CI/CD, local development, Testcontainers, staging/production promotion, incident recovery, and whatever future products inherit from this pattern.

The schema itself is not incidental. ADR-004 (Event Sourcing) commits KitchenOS to an append-only `domain_events` table, materialised views, and PostgreSQL-specific behaviour (`JSONB`, partial indexes, append-only constraints). The Engineering Handbook (§42.5) already requires integration tests to run against real PostgreSQL via Testcontainers rather than mocks, for the same underlying reason: this system's correctness depends on actual PostgreSQL behaviour, not an abstraction over it.

---

## Decision

**We will use Flyway with immutable, versioned, forward-only SQL migrations as the schema-evolution mechanism**, run as a dedicated **Cloud Run Job** with its own migration service account — never at application startup, and never through an ORM's schema-sync feature.

The execution mechanism is fixed by this ADR, not deferred: the migration job connects to Cloud SQL via the Cloud SQL Auth Proxy/connector, the same mechanism the application uses (Engineering Handbook §42.2). A GitHub-hosted CI runner never connects to Cloud SQL directly — it authenticates via Workload Identity Federation (SD-002 Open Question #5) and triggers the Cloud Run Job, then waits for it to complete before releasing the application revision. If Cloud Build is used instead of GitHub Actions for a given step, it must run within a private-pool/VPC configuration using the same proxy mechanism — direct public-IP database access from any CI substrate is prohibited. Exact IAM role bindings are finalized in SD-002 (Provisioning Responsibilities); this ADR fixes the shape, not the exact role names.

### Schema Authority Boundary

Four things exist here and each has exactly one owner, to prevent the drift the "copy verbatim from TA/Domain Model" instruction (SD-002 Data Model) could otherwise invite:

| Layer | Owns | Does not own |
|---|---|---|
| Domain Model (`Products/KitchenOS/20_Domain_Model.md`) | Domain concepts, relationships, invariants, the Standard Event Envelope's semantics | The physical DDL — it describes what a domain event *means*, not the executable schema |
| Flyway migrations (`db/migrations/`) | The authoritative history of the physical PostgreSQL schema — the only place DDL is defined | Domain meaning — a migration file does not need to explain *why*, only *what changed* |
| Deployed PostgreSQL schema | The current materialised result of applying every migration in order | Nothing — it is derived, never edited directly |
| ORM / query models (if adopted later) | A non-authoritative projection used by application code | The schema itself — never define or mutate structure (schema-sync features disabled, see below) |

Migration ownership is kept separate from application data access: Flyway owns schema evolution; whatever data-access layer the backend eventually uses owns application queries. This keeps the schema independently auditable and prevents an ORM-generated model from becoming a second source of truth alongside the Domain Model.

---

## Reasons

- **PostgreSQL behaviour is central, not incidental.** `JSONB` payloads, partial/conditional indexes, materialised views, and append-only event constraints are core to ADR-004. A migration tool that speaks native SQL keeps that behaviour first-class instead of routed through an ORM dialect abstraction.
- **Schema stays decoupled from the eventual data-access layer.** No ORM or query-builder has been chosen (Engineering Handbook §42.2 specifies NestJS + Cloud SQL Proxy, not a specific library). Tying schema ownership to whichever library is picked later would make that later choice harder to reverse — Flyway keeps the two decisions independent (Decision Priority #4: long-term maintainability and reversibility).
- **Matches the testing philosophy already committed to.** Engineering Handbook §42.5 requires Testcontainers against real PostgreSQL specifically because mocks can't validate constraint violations, view updates, or event ordering. The same reasoning favours a migration tool that runs real SQL in every environment over one that generates SQL from an object model.
- **Consistent with the immutability ethos already in the architecture.** ADR-004 commits to an immutable, append-only event log; forward-only, checksum-verified migrations (never edited once applied) are the same principle applied to schema history. Rollback uses expand-and-contract, not destructive `down` scripts — Principle 7 (Truth Before Convenience): a failed migration is answered with a corrective forward migration or a tested backup restore, not a rewritten history.
- **No material added operational cost.** Flyway ships as an official Docker image; since Cloud Run deployment is already container-based, running Flyway as a Cloud Run Job adds no local toolchain requirement (no JVM install needed on any developer machine).

---

## What This Means in Practice

- Versioned migrations live at `db/migrations/V001__*.sql`, `V002__*.sql`, etc. — immutable once applied; a mistake is fixed by a new migration, never by editing an applied one.
- Repeatable migrations (`R__*.sql`) may manage replaceable definitions — views and functions — using deterministic `CREATE OR REPLACE` behaviour where PostgreSQL supports it. A definition change with a destructive dependency impact (e.g. replacing a materialised view in a way that would drop indexes, grants, or dependents) still requires a versioned migration, never a repeatable one.
- Migrations run once per environment, in the dedicated Cloud Run Job (see Decision), before the application revision that depends on them is released — not on every Cloud Run instance start (autoscaling would otherwise race multiple instances against the same migration).
- Every deploy runs `flyway validate -ignoreMigrationPatterns="*:pending,*:future"` before `flyway migrate`: pending migrations are expected at this point. Any other validation failure (checksum mismatch, out-of-order file, missing or failed migration) blocks the deployment.
- `flyway clean` is prohibited outside disposable local/dev databases — it is never available as an option in staging or production. `flyway repair` and any baseline operation require explicit written approval and an audit note in the migration job's log; baseline is never used to paper over undocumented schema drift.
- Manual DDL against staging or production outside the migration job is prohibited except a documented emergency. Any emergency manual DDL must be followed by a reconciliation migration (so the applied-migration history reflects reality again) and an incident note.
- Zero-downtime schema changes use expand-and-contract (add nullable column → dual-write → backfill → switch reads → stop writing old column → drop it in a later release), not in-place destructive changes. A destructive or irreversible migration additionally requires: an explicit note in its PR describing the change, and confirmation that the previous Cloud Run revision (ADR-006's rollback mechanism) remains able to run against the post-migration schema for the duration of the release — a migration must never strand the prior revision as an unusable rollback target.
- The runtime backend service account has no `CREATE`/`ALTER`/`DROP` privileges; only the migration job's service account does.
- **`domain_events` is append-only in the database, not only by convention (ADR-004).** Two independent controls, both created by the migration that creates the table: (1) the runtime role is granted `SELECT` and `INSERT` on `domain_events` and nothing else; (2) a `BEFORE UPDATE OR DELETE OR TRUNCATE … FOR EACH STATEMENT` trigger, set `ENABLE ALWAYS`, rejects those statements for every role, including the table owner (the owner could still disable the trigger, so this guards against mistakes, not a compromised migration account). An integration test asserts both. Removing or disabling either control is itself a versioned migration, never a manual step.
- **Runtime privileges are declared in migrations**, against a group role (`kitchenos_runtime`, no login) that each environment's own runtime login is a member of. A table's grants ship in the same migration as the table, so a table without a deliberate grant is unreadable by the application rather than silently open. Migrations also grant `USAGE` on each non-default schema the runtime needs.
- **Roles are provisioned, not migrated.** `kitchenos_runtime` and its login memberships are created once per environment, before the first migration, by the environment's database administrator (locally and in Testcontainers, by the setup script). The migration login therefore needs no `CREATEROLE`. The runtime login must not be a member of `cloudsqlsuperuser`, hold `CREATEROLE`, or own any object.
- PostgreSQL is version 15 or later in every environment: earlier versions let any role create objects in the `public` schema, which would undermine the no-`CREATE` rule.
- ORM schema-sync features (Prisma `db push`, TypeORM `synchronize`, or equivalents), if an ORM is adopted later purely as a query layer, are disabled outside disposable local/dev databases.
- Flyway runs as the **Community Edition**, via a Docker image pinned to a specific tag/digest in CI — never `latest`. Version upgrades are deliberate, reviewed dependency changes, not silent drift; adopting a paid (Teams/Enterprise) feature would itself be a new decision, not something to fall into via an unpinned image.
- CI validates two paths, not one: a clean migrate-from-zero (`V001` forward, required from day one) and, once a second migration exists, an upgrade path (last-released schema → latest). The upgrade path catches what migrate-from-zero cannot — incompatible constraints against existing rows, unsafe `NOT NULL` additions, or a failed backfill.

---

## What This Does NOT Require at MVP-0

The controls above are calibrated to a database with zero production rows and zero traffic. The following become required once real production data and user traffic exist — named here so they are not lost, not enforced now (Principle 9: the least machinery that solves today's problem):

- Formal point-in-time-recovery/backup verification as a pre-flight gate before every destructive migration.
- Estimated lock-duration and table-impact sizing per migration.
- `lock_timeout` / `statement_timeout` tuning on the migration job.
- Batched, resumable backfills, and `CREATE INDEX CONCURRENTLY` handling for large tables.
- Splitting large data migrations from structural DDL into separate transactions.

Revisit this section — and move the relevant items into "What This Means in Practice" — the first time a migration would touch a table with real production rows.

---

## Alternatives Considered

### Prisma Migrate

Strong developer workflow when Prisma owns the data model, and does support raw SQL migrations. Rejected as the primary tool because it wants `schema.prisma` to be the authoritative model — a second source of truth competing with the Domain Model's Standard Event Envelope, and awkward for the materialised views and partial indexes this schema already anticipates. Nothing here prevents adopting Prisma later purely as a query layer, reading a schema Flyway owns.

### TypeORM migrations

NestJS's other commonly-paired ORM. Rejected for now: no TypeORM decision has been made anywhere, and its migration generator is historically the noisiest and most ORM-coupled of the options considered.

### Plain SQL scripts, applied manually

Maximum control, zero dependency. Rejected: provides no ordering guarantees, checksum verification, applied-migration history, or locking against concurrent execution — all of which would need to be hand-built, under time pressure, exactly where SD-002 already warns against improvising foundational infrastructure.

### Running migrations at NestJS application startup

Simplest to wire up. Rejected: couples deployment to schema mutation and is unsafe under Cloud Run autoscaling, where multiple instances could start concurrently and race to apply the same migration.

### Doing nothing (plain, ungoverned SQL per environment)

Rejected — this is exactly what SD-002 Open Question #3 flagged as blocking; it cannot ship without a tracked, repeatable, checksummed mechanism.

---

## Consequences

### Positive
- Schema evolution is auditable and environment-consistent (identical files promote staging → production), independent of whatever data-access library is chosen later.
- Rollback strategy (expand-and-contract) matches the reversibility standard ADR-004 already set for domain data — schema history and event history are both immutable and forward-only.

### Negative
- Adds Flyway (a JVM-based tool, distributed as a Docker image) as the one non-Node-native dependency in the stack.
- Engineers must learn expand-and-contract migration discipline rather than relying on an ORM to infer schema changes.
- The validate-before-migrate gate, upgrade-path CI test, and clean/repair/baseline approval requirement add process steps beyond "just run the migration" — accepted as the cost of keeping schema history trustworthy (Principle 7).
- Locks in Flyway's file naming and history table, PostgreSQL-specific SQL, and forward-only recovery.

### Risks
- **Append-only versus account deletion is unresolved, and this ADR does not resolve it.** GDR-002 gives users the right to delete their account and all associated data; ADR-004 says no domain event is ever deleted. The controls above block every ordinary role, including an erasure job, and the `household_id` foreign key prevents deleting a household that has events. As built, account erasure of event data is impossible until a later decision changes these controls by versioned migration (for example a privileged, audited erasure path) or makes payloads unreadable (crypto-shredding). That decision record must be Accepted before any real user data is stored. Owner: Architect, with founder sign-off.
- If an ORM is adopted later purely for query building, its models must be kept manually consistent with the Flyway-owned schema — a documentation/discipline risk, not a technical blocker.

---

## History

| Date | Change | By | Evidence |
|---|---|---|---|
| 2026-07-27 | Proposed | Architect role (drafted with @raj-duddu) | SD-002 Open Question #3 |
| 2026-07-27 | Revised — fixed execution mechanism (Cloud Run Job, no direct DB access from CI runners), added Schema Authority Boundary, validate/clean/repair/baseline controls, upgrade-path CI test, edition/version pinning, and a scoped "not required at MVP-0" section | Architect role (second-pass review with @raj-duddu) | Architecture review feedback, pre-acceptance |
| 2026-12-31 | Revised — `domain_events` append-only enforced in the database (grants + trigger); runtime grants declared in migrations; append-only versus GDR-002 erasure recorded as an open risk | Claude (Architect role), at founder's request | Test on PostgreSQL 16: the V001–V004 schema as previously specified accepted `UPDATE` and `DELETE` on `domain_events` |
| 2026-12-31 | Independent review: "accept after minor fixes". Three blocking and several minor findings applied (validate flags, role provisioning, erasure risk restated, Principle 8 trade-off cited). Status unchanged: acceptance needs founder sign-off on the GDR-002 conflict | Independent reviewer agent; fixes by Claude (Architect role) | PR # (add on merge) |
| 2026-12-31 | Accepted "for now", with founder sign-off on leaving the append-only versus account-deletion conflict (GDR-002) open. Condition: that conflict is settled by its own accepted record before any real user data is stored | @raj-duddu | Founder decision in the working session of 2026-12-31; PR # (add on merge) |

---

## Related

- ADR-003: PostgreSQL (event store implementation)
- ADR-004: Domain-Driven Event Sourcing (append-only, immutable event log — the same ethos applied here to schema history)
- ADR-006: Cloud Run (migration job runs in the same deployment substrate)
- GDR-002: Privacy by Design — the account-deletion right that append-only enforcement must eventually be reconciled with (see Risks)
- SD-002: MVP-0 Infrastructure Bootstrap — Open Question #3, resolved by this ADR
- `Products/KitchenOS/50_Engineering_Handbook.md` §42.5 — Testcontainers / real-PostgreSQL testing philosophy this decision extends
- `Products/KitchenOS/20_Domain_Model.md` — Standard Event Envelope, the schema this migration path must converge on
