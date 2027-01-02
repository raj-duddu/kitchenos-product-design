---
id: SD-001
title: Receipt Scanning to Pantry Update — Solution Design
type: solution-design
status: draft
owner: architect
feature: PRD-001
depends_on: [PRD-001, DOC-071, ADR-010, ADR-012, DOC-020, DOC-040, GDR-002, GOV-001]
referenced_by: [ARC-001]
tags: [solution-design, receipt, document-understanding, pantry, budget, async, offline]
date: 2026-07-11
---

# SD-001: Receipt Scanning to Pantry Update — Solution Design

**Type:** Solution Design (Low-Level Design)
**Status:** Draft
**Date:** 2026-07-11
**Author:** Architect role (drafted; sponsored by @raj-duddu)
**Reviewer:** Tech Lead (approval required before Stage 6)
**Stage Gate:** Stage 5 — Technical Design

> **Scope:** This document covers the module-level design for receipt scanning. System-level architecture is in `Products/KitchenOS/40_Technical_Architecture.md`. This document describes *how* this feature is built, not *why* the architectural choices were made (ADR-010, ADR-012).

---

## Feature Summary

A household member photographs a grocery receipt; Document Understanding (multimodal LLM behind the AI Provider Abstraction, ADR-012) converts it asynchronously into a structured proposal with per-field confidence and food/non-food classification; the member reviews only uncertain rows and confirms; confirmation — and nothing before it (ADR-010) — adds items to the pantry and records budget spend, with a 30-second undo window.

Reference: `Products/KitchenOS/30_PRDs/PRD-001_Receipt_Scanning.md`; UX: `Products/KitchenOS/70_UX_Design_System/01_Receipt_Scanning_Wireframes.md`.

---

## Affected Building Blocks

| Building Block | Nature of change |
|---|---|
| Receipt module (modular monolith) | Full implementation: capture intake, proposal lifecycle, confirmation, undo, delete |
| AI Provider Abstraction | New Document Understanding call type (image → structured extraction contract) |
| Domain Event Bus | Emits existing Receipt-context events plus `ReceiptConfirmationUndone`, `ReceiptDeleted` |
| Pantry module | Consumes `ReceiptItemsConfirmed` → `PantryItemsAddedFromReceipt`; reversal on undo |
| Budget module | Consumes confirmation → `BudgetSpendRecorded`; reversal on undo |
| Sync Engine | Offline image queue; upload-on-reconnect |
| Household Timeline | Pending / ready / confirmed cards (UXDR-001) |

---

## Domain Events

No new event *types* beyond those already catalogued in `Products/KitchenOS/20_Domain_Model.md`. Events in this flow:

| Event | Trigger | Payload fields (key) | Criticality |
|---|---|---|---|
| `ReceiptScanned` | Capture accepted (client) | receipt_id, image_ref, captured_at, quality_flags | Low |
| `ReceiptOcrCompleted` | Extraction job finishes | receipt_id, proposal_id, totals_check, item_count, needs_review_count | Low |
| `ReceiptItemsConfirmed` | User confirms review | receipt_id, confirmed_items[], corrections[], header_corrections[], excluded_items[] | Medium |
| `PantryItemsAddedFromReceipt` | Caused by confirmation | pantry_item_ids[], receipt_id | Medium |
| `BudgetSpendRecorded` | Caused by confirmation | amount, store, receipt_id | Medium |
| `ReceiptMarkedDuplicate` | Duplicate detected at confirmation | receipt_id, matched_receipt_id, match_basis | Low |
| `ReceiptConfirmationUndone` | Undo within window | receipt_id, undone_at | Medium |
| `PantryReceiptAdditionsReversed` / `BudgetSpendReversed` | Caused by undo | receipt_id, reversed refs | Medium |
| `ReceiptDeleted` | Delete from review | receipt_id, deleted_at | Low |

All events use the Standard Event Envelope; one scan shares a `correlation_id` end-to-end; `learning_impact`: unedited confirms → `learning`, edited rows or an edited store, date or total → `correction_signal`, unresolved-uncertainty rows flagged unverified.

---

## Data Model Changes

### New tables or columns

```sql
-- Table creation ownership. No physical Receipt-context schema exists yet —
-- the Domain Model is pseudo-schema. SD-002's bootstrap creates the
-- identity schema and the household root (persons, households,
-- household_memberships), so receipts' household_id FK resolves. This
-- feature's migration CREATEs `receipts` outright (per the Domain Model,
-- which now carries the columns below), plus the tables its event consumers
-- write: pantry_items (pantry additions) and budgets/budget_entries (spend).
-- receipts.shopping_trip_id carries NO foreign key yet: shopping_trips is
-- created by the Shop feature and the column is never written until then;
-- the constraint is added with that table.
-- Proposal storage: receipt_proposals (Open Question 2, resolved 2026-12-31).
-- It does not fit `receipts`: a proposal is what the user is asked to review,
-- a receipt is the evidence record, and manual entry needs the former without
-- an extraction. Columns are in the Domain Model. The migration also creates
-- household_timeline_entries (read model, Domain Model).

-- Duplicate detection (PRD-001 BDD: "matches store, date, and extraction
-- hash"). printed_store_name and receipt_date are the values printed on the
-- receipt, populated from extraction at proposal time — distinct from
-- shopping_trips.store_name, which records what the trip said. extraction_hash
-- is computed over the normalized line-item set. All nullable until a
-- proposal exists.
CREATE INDEX idx_receipts_dedupe ON receipts (household_id, printed_store_name, receipt_date, extraction_hash);
```

### Modified tables

```sql
-- N/A — nothing physical exists to modify. `receipts` itself is created by
-- this feature's migration; its columns beyond the pre-feature Domain Model
-- spec are printed_store_name, receipt_date, extraction_hash (dedupe) and
-- photo_expires_at, photo_kept (retention, PRD-001 OQ-3), all now in the
-- Domain Model receipts table.
```

### Four-layer impact check

| Layer | Affected? | Notes |
|---|---|---|
| Auth (identities) | No | |
| Person | No | |
| Domain (pantry, budget, receipt) | Yes | All state changes confirmation-gated (ADR-010) |
| Intelligence (beliefs, confidence) | Yes | Correction learning signals only; read-side |

> **Invariant check:** intelligence consumes domain events; domain never reads intelligence in this flow. Direction preserved.

---

### Receipt status transitions

```text
(scan)    processing ──► ready_for_review ──► confirmed ──(undo ≤ window)──► ready_for_review
              └──► rejected        │  └──► duplicate
(manual)  ready_for_review ────────┘
DELETE is legal from any status except processing and confirmed; it removes the receipt and
proposal rows and leaves the `ReceiptDeleted` event as the record.
```

---

## Module Responsibilities

### Receipt module (backend)

**Responsibility:** own the receipt lifecycle: intake → extraction job → proposal → confirmation/undo/delete.
**Inputs:** uploaded image, user confirmation payload, remote config (needs-review threshold, undo window, photo retention days).
**Outputs:** proposal (via API), Receipt-context events.
**Consumes:** none.
**Produces:** all events in the table above.

### AI Provider Abstraction

**Responsibility:** single Document Understanding entry point; provider selection per AI Governance Model Evaluation; enforces no-training/no-retention terms; returns the extraction contract below. No provider types leak into the Receipt module.

**Extraction output contract (per ADR-012 + PRD-001 OQ-7):**

```json
{
  "store": {"value": "Costco", "confidence": 0.98},
  "date": {"value": "2026-07-09", "confidence": 0.97},
  "printed_total": {"value": 87.43, "confidence": 0.99},
  "line_items": [{
    "name": {"value": "Organic spinach", "confidence": 0.61},
    "quantity": {"value": 10, "unit": "oz", "confidence": 0.55},
    "price": {"value": 3.49, "confidence": 0.93},
    "item_type": "food | tax | deposit | fee | other",
    "item_type_rationale": "why this classification — feeds the review explanation",
    "image_region": {"page": 1, "bbox": [x, y, w, h]}
  }],
  "totals_check": {"line_sum": 82.15, "reconciles": false, "gap": 5.28},
  "model_version": "…", "prompt_version": "…"
}
```

`image_region` is optional per line (PRD-001 OQ-6 — see Open Questions).

### Pantry / Budget modules

**Responsibility:** react to confirmation and undo events; no direct calls from the Receipt module (event-driven, per DOC-040 module isolation). Events are dispatched synchronously inside the confirming database transaction (ADR-004, ADR-005): either the receipt, pantry, budget, Timeline and events all change, or none do.

- **Pantry, confirm:** one new PantryItem per confirmed food row. No merging with existing items by name (normalization is MVP-1). Quantity defaults to 1 `each` when the row has none; category is `uncategorized` until a feature sets it.
- **Pantry, undo:** the quantity this receipt added is subtracted, never below zero. Rows stay (no hard deletes, Domain Model); items at zero are not shown.
- **Budget, confirm:** records the printed total; if there is none, the sum of all rows still on the receipt, food and non-food. Period selection follows the Domain Model Budget invariant. Currency defaults to USD.
- **Budget, undo:** a negative entry, never an edit.
- **Finding what to reverse:** handlers ask the Event module for the event of a given type, under the receipt's `correlation_id`, that no other event reverses yet. There is at most one, so the answer never depends on a clock. This is the one permitted read of `domain_events` by a domain module: a reversal must name the event it reverses (`reversal_of`). Household state is never read from it.

### Flutter (mobile)

| Layer | Responsibility |
|---|---|
| `receipt_capture_screen.dart` | Camera, client-side quality check (blur/glare/cutoff), offline queue handoff |
| `receipt_review_screen.dart` | Proposal rendering, settled/needs-review states, totals banner, edit sheet, confirm |
| `receipt_provider.dart` (Riverpod) | Proposal state, confirmation, undo countdown |
| Sync Engine | Offline image persistence + upload on reconnect |

---

## Architecture Fit

- **Bounded context:** Receipt (`receipt.*` events, DOC-020).
- **Backend module:** `receipt` module within the modular monolith (boundary pre-defined in DOC-040).
- **Flutter layer:** `features/receipt_scanning/` with Riverpod providers.
- **New infrastructure:** none — Cloud Storage (images + lifecycle rule for retention), Cloud Tasks (extraction jobs), FCM (ready notification) are stack-standard.

---

## Sequence Diagram

```text
[Flutter]            [Receipt module]        [Cloud Tasks]   [AI Provider Abstr.]   [Event Bus]

   │── POST /receipts ──────►│                     │                 │                  │
   │   (image)               │── enqueue job ─────►│                 │                  │
   │◄─ 202 + receipt_id ─────│                     │── run ─────────►│                  │
   │   (pending card)        │                     │                 │── extract ──►LLM │
   │                         │◄─ proposal + confidence + totals ─────│                  │
   │                         │── ReceiptOcrCompleted ───────────────────────────────────►│
   │◄─ FCM "ready to review" │                     │                 │                  │
   │── GET /receipts/{id}/proposal ►│              │                 │                  │
   │◄─ proposal ─────────────│                     │                 │                  │
   │── POST /receipts/{id}/confirm ►│  (duplicate check → 409 + ReceiptMarkedDuplicate) │
   │                         │── ReceiptItemsConfirmed ─────────────────────────────────►│
   │                         │      └─► PantryItemsAddedFromReceipt, BudgetSpendRecorded │
   │◄─ 200 (undo window) ────│                     │                 │                  │
   │── POST /receipts/{id}/undo (≤30s) ►│── ReceiptConfirmationUndone + reversals ──────►│
```

---

## AI Decision Criticality

- **Criticality level:** **Medium** (GOV-001) — proposal with explanation and confidence; one primary confirm action; no autonomous effect.
- **Allergy Guard required:** No at pantry entry — applies downstream at recommendation time (PRD-001).
- **Explanation field required:** Yes — totals-check result, needs-review reasons, `item_type` classification.
- **Explicit user confirmation required:** Yes — sole state-changing trigger (ADR-010).
- **Safeguard implementation:** confirmation-gated event emission; totals reconciliation marks proposals low-confidence on mismatch; needs-review threshold from server-side remote config (never client-hardcoded, never displayed); undo window remote-configurable (default 30s).

---

## Error Cases and Edge Cases

| Case | Expected behaviour |
|---|---|
| Poor capture quality | Client-side retake prompt with reason; "Use anyway" always offered |
| Extraction fails | Notification with retake + manual quick-entry (same confirmation flow/events) |
| Extraction slow / provider down | Pending card explains delay; automatic retry with backoff; manual entry offered |
| Totals mismatch | Proposal marked low-confidence; amber banner; user marks tax/deposit or corrects rows |
| Duplicate at confirmation | 409; `ReceiptMarkedDuplicate`; no pantry additions. The check uses the corrected store and date |
| Wrong store, date or total | Editable in review, before anything reaches pantry or spend. Once confirmed, only by undoing within the window |
| Undo after window expiry | 410; UI hides Undo at expiry; PantryCorrection path remains |
| Confirm with unresolved uncertain rows | Allowed; extracted values stand; rows flagged unverified for learning |
| Offline capture | Image queued locally; "waiting for connection"; resumes without user action |
| App killed during pending | State recoverable from server on next open (proposal is server-side) |
| Likely truncated long receipt | Warn at capture (multi-shot deferred to MVP-1, PRD-001 OQ-5) |

---

## Security Considerations

- Authorization: all endpoints household-scoped; membership check on every receipt access; undo/delete restricted to household members.
- PII: receipt images may contain loyalty numbers / partial card digits — images in Cloud Storage with household-scoped ACLs; provider under no-training/no-retention terms (GDR-002/ADR-012).
- No new consent class; camera permission only.
- **Security review required before Stage 7** (Architecture Review ARC-001, condition 1): upload validation (type/size), signed URLs, provider data-handling verification.

---

## Privacy Impact

- New data: receipt images — justified as the extraction source; auto-deleted after remote-configurable window (default 90 days) with visible expiry and per-receipt Keep pin (PRD-001 OQ-3). Line items and events persist independently.
- AI layer data flow: image only; no household profile or member PII in the extraction context.
- ConsentGrant: no new or modified grant.

---

## API Contract

| Method | Path | Purpose | Error cases |
|---|---|---|---|
| POST | /receipts | Upload capture; create extraction job | 400 invalid image, 401/403, 413 too large |
| POST | /receipts/manual | Manual quick-entry (PRD-001 Story 4): creates a receipt directly in `ready_for_review` with an `origin: manual` proposal; every row settled | 401/403, 422 invalid entry |
| GET | /receipts | List the household's receipts with status | 401/403 |
| GET | /receipts/{id}/proposal | Fetch proposal for review | 401/403, 404 receipt missing, 409 proposal not ready |
| POST | /receipts/{id}/confirm | Confirm reviewed items | 401/403, 404, 409 duplicate / not in review, 422 invalid edits |
| POST | /receipts/{id}/undo | Undo within window | 401/403, 404, 410 window expired |
| DELETE | /receipts/{id} | Delete receipt + image + proposal | 401/403, 404, 409 already confirmed (must undo first) |

Another household's receipt returns 404, not 403, so its existence is not disclosed. The confirm request carries the full reviewed row list; a proposal row missing from it counts as removed. It may also carry a corrected `store_name`, `receipt_date` or `total_amount`: a field that is not sent stays as it was, and `null` clears it. What changed is recorded in `header_corrections`, compared with the values shown in that review. The server, not the client, works out corrections and exclusions by comparing with the proposal.

Manual entry emits no event of its own: nothing was scanned and no household state has changed. Its first event is `ReceiptItemsConfirmed`, with `source_type: manual`.

Full request/response schemas to `80_API_Reference/` when that section is created.

---

## Offline Behaviour

- **Capture:** fully offline — image persisted locally, queued by the Sync Engine, uploaded on reconnect without user action.
- **Review/confirm:** requires connectivity (proposal is server-side); pending card communicates state.
- **Conflict resolution:** none needed — a receipt has a single linear lifecycle per household; duplicate detection handles double-submission.

---

## Testing Strategy

| Test Type | What to Test | Tool |
|---|---|---|
| Unit | Totals reconciliation, duplicate hash, threshold classification, undo-window logic | Jest |
| Integration | All five endpoints incl. 404/409/410 paths; event emission + causation chain | Supertest + Testcontainers |
| BDD | All 10 PRD-001 scenarios, incl. the ADR-010 no-confirmation scenario | As defined in PRD |
| Widget | Review screen states: settled/needs-review, totals banner, edit sheet, undo countdown | flutter_test |
| Golden | Review rows, pending/confirmed cards | golden_toolkit |
| Model evaluation | ≥50-receipt evaluation set before release; re-run on prompt/model change | GOV-001 Model Evaluation |
| Offline/sync | Queue, reconnect, kill-and-restore | Stage 8 |

---

## Acceptance Criteria (Technical)

```gherkin
Given a proposal whose line items sum differs from printed_total beyond tax logic
When the proposal is prepared
Then totals_check.reconciles is false and the proposal is marked low-confidence

Given a confirmed receipt
When POST /receipts/{id}/undo arrives within the configured window
Then ReceiptConfirmationUndone, PantryReceiptAdditionsReversed and BudgetSpendReversed
  are emitted with the original correlation_id

Given an extraction job and a provider outage
When retries are exhausted
Then the receipt enters `rejected` state, the user is notified with retake and
  manual-entry options, and no pantry or budget event exists for the receipt
```

---

## Delivery Increments

| Increment | Contains | Status |
|---|---|---|
| 1 — Local sample | Manual quick-entry → review → confirm → pantry, budget, Timeline → undo / delete. Local machine and test data only | Approved to build by founder, 2026-12-31 (PRD-001, Local Sample Increment; ARC-001, Amendment 2) |
| 2 — Photo scanning | Everything else in this document: capture, extraction, offline queue, push | Not started — this Solution Design still needs Tech Lead approval, and ARC-001 condition 1 (security review) applies in full |

---

## Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | PRD-001 OQ-6: per-line `image_region` from extraction, or zoomable full-image viewer as the floor? Contract above makes regions optional; viewer is the guaranteed floor. Proposed: accept optional-region contract. | Architect + Tech Lead | Open — resolve at SD review |
| 2 | Does proposal storage fit existing receipt tables, or is `receipt_proposals` needed? | Tech Lead | **Resolved 2026-12-31** — `receipt_proposals` is needed; see Data Model Changes |
| 3 | Initial needs-review threshold value (calibrated from evaluation set) | Product + Architect | Open — blocked on evaluation set |

---

## Related

- PRD: `Products/KitchenOS/30_PRDs/PRD-001_Receipt_Scanning.md`
- UX: `Products/KitchenOS/70_UX_Design_System/01_Receipt_Scanning_Wireframes.md`
- Architecture Review: `Products/KitchenOS/45_Solution_Designs/ARC-001_PRD-001_Architecture_Review.md`
- ADRs: ADR-010 (confirmation-only mutation), ADR-012 (Document Understanding)
- GDR-002 (Privacy by Design); GOV-001 (AI Governance — criticality, model evaluation)
