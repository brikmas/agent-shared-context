# Stock Manager — Phase 1 Plan (revised)

**Phase:** Catalog (1A) and Inventory (1B)  
**Status:** **Closed** — Stage 1A + Stage 1B Gates 1–5 accepted (2026-12-15). Next milestone: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) (Purchasing).  
**Depends on:** Phase 0 + Phase 0.5 closed  
**Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), [`docs/IMPLEMENTATION-PLAN.md`](IMPLEMENTATION-PLAN.md), Phase 0/0.5 patterns, Phase 1 review (2026-12-07)  
**Last updated:** 2026-12-27 (pointer only; Phase 1 body remains the historical Stage 1A/1B SoT). Owner-approved 2026-12-26 costing (serialized specific identification; bulk moving weighted average; mandatory bulk cost on openings and positive adjustments) is an **additive** post-1B design in [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md), refined 2026-12-27 for valuation order, exact arithmetic, landed disposition, and correction semantics, and clarified the same day for lock order, provenance lots, P5 rejection, compensation feasibility, and rounding bounds. It does not reopen closed Gate 1–5 acceptance. Implementation of those additive Inventory changes still requires separate authorization. Stage 1B remains frozen.

**SRS mapping:** Project Phase 1 = SRS “Catalog and inventory” (SRS sequence step 2).

~~Stage 1A implementation approved. Do **not** start Stage 1B until the Stage 1A review gate passes.~~ **Superseded:** Phase 1 complete; do **not** start Phase 2 implementation without explicit authorization after P0 blueprint review.

---

## 1. Purpose and stage split

| Stage | Module | Focus |
|-------|--------|--------|
| **1A** | `Modules\Catalog` | Units, categories, brands, products, variants, SKU/barcode, sale prices |
| **1B** | `Modules\Inventory` | Hybrid serial/bulk stock, balances, movements, opening, adjustments, transfers |

Separate acceptance gates. Do not start 1B until 1A is accepted. Do not start Purchasing/Sales/Accounting until Phase 1 is closed and Phase 2+ approved.

---

## 2. Preserved decisions (do not reopen)

- PostgreSQL only; Pest/CI on `stockmanager_testing`; never `migrate:fresh` / drop the application DB
- InterNACHI Modular (`Modules\{Name}\`, `app-modules/*/src`)
- Filament Shield + Spatie permissions; **Spatie teams disabled**
- Company-wide Catalog; branch-scoped Inventory
- Phase 0.5 tenancy: Branch tenant, slug `code`, persistent sync → `BranchContext`
- No Purchasing, Sales/POS, Accounting, NativePHP, offline, or Activitylog package in Phase 1
- No new Composer dependencies without separate approval
- Business logic in Actions/Services; Filament is presentation only
- bigint PK + non-null unique `uuid` (`HasUuid`) on sync-worthy entities
- Monetary values: **decimal only** — never floating-point

---

## 3. Locked architectural decisions (revised)

| Topic | Decision |
|-------|----------|
| Modules | `Catalog` → Core only; `Inventory` → Catalog + Branches |
| `tracking_type` | On **product** only (`serialized` \| `bulk`). Variants inherit; cannot override. DB CHECK/enum enforced |
| Sale vs cost | Catalog `product_prices.sale_price` = selling price; optional `reference_cost` = catalog reference only. **Actual acquisition cost** lives on inventory (`serial_units.cost`, movement cost fields) — not overwritten by catalog reference |
| Price periods | Non-overlapping `[effective_from, effective_to)` per variant; **`btree_gist` enabled via migration**; CHECK `effective_to > effective_from` when `effective_to` present; GiST `EXCLUDE` + DB-level tests |
| SKU / barcode | Unique in app validation **and** PostgreSQL unique indexes (barcode: unique among non-null) |
| Bulk qty | `DECIMAL(18,3)` on balances/movements for bulk |
| Serialized qty | Always whole units (±1 per serial unit movement); reject fractional serial quantities |
| Balance locking | Ensure-row-then-`lockForUpdate` (or equivalent race-safe upsert); keep unique `(branch_id, product_variant_id)` |
| `reserved_quantity` | **Deferred** — column not created in Phase 1 |
| Opening | Dedicated `stock_movements.movement_type = opening` |
| Movements | Append-only / immutable once written; corrections = compensating movements |
| Serial location | `in_stock`: `branch_id` **NOT NULL**; `in_transit` / `sold` / `adjusted_out`: `branch_id` **NULL**; `last_branch_id` required when not `in_stock`. Enforced by CHECKs |
| IMEI uniqueness | **Global across `imei_1` and `imei_2`** via normalized `serial_unit_identifiers` (unique IMEI value company-wide), not per-column-only uniques |
| Transfers | Draft cancellable; dispatched not silently cancelled; in-transit reverse → **`cancelled`**; **atomic full receipt**; no partial receive in Phase 1 |
| Authz | Selected `BranchContext` isolates records; `branches.access-all` selects any branch but does **not** bypass isolation; destination receipt authorizes destination separately; policies/Actions independent of Filament scoping |
| `BelongsToBranch` | Inventory models only; relationship required for Filament tenancy; not sole security |
| Inbound without Purchasing | Opening + adjustments; `serial_units.purchase_item_id` nullable until Purchasing |

---

## 4. Architecture overview

```mermaid
flowchart TB
  subgraph stage1a [Stage1A_Catalog]
    Units --> Products
    Categories --> Products
    Brands --> Products
    Products -->|"tracking_type"| Variants
    Variants --> Prices
  end

  subgraph stage1b [Stage1B_Inventory]
    Opening[OpeningStock]
    Adjust[StockAdjustment]
    Transfer[StockTransfer]
    Opening --> Ledger[StockLedger]
    Adjust --> Ledger
    Transfer --> Ledger
    Ledger --> Movements[stock_movements]
    Ledger --> Balances[stock_balances]
    Ledger --> Serials[serial_units]
    Serials --> Identifiers[serial_unit_identifiers]
  end

  Variants --> Opening
  Variants --> Adjust
  Variants --> Transfer
  BranchContext --> Ledger
```

**Hybrid rule**

- **Serialized:** each device is a `serial_units` row. `stock_balances.quantity` is a **projection** of units with `status = in_stock` at that branch.
- **Bulk:** `stock_balances.quantity` is the quantity source of truth, changed only via the stock ledger.
- Both use the same append-only `stock_movements` writer inside transactions.

**Module dependency (architecture tests)**

- Catalog ↛ Inventory, Branches  
- Inventory → Catalog, Branches, `App\Support\BranchContext`  
- Core ↛ Catalog, Inventory  

---

## 5. Stage 1A — Catalog

### 5.1 Schema (company-wide; no `branch_id`)

#### `units`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | char(36) unique not null |
| name | string not null |
| code | string unique not null |
| is_active | boolean default true |
| timestamps | |

#### `categories`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| parent_id | FK → categories nullable |
| name | string not null |
| is_active | boolean default true |
| timestamps | |

Cycle prevention in `CreateCategory` / `UpdateCategory` Actions.

#### `brands`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| name | string unique not null |
| is_active | boolean default true |
| timestamps | |

#### `products`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| category_id | FK → categories |
| brand_id | FK → brands nullable |
| unit_id | FK → units |
| name | string not null |
| tracking_type | **not null**; PostgreSQL CHECK or native enum: `serialized` \| `bulk` |
| is_active | boolean default true |
| timestamps | |

- Variants do **not** store `tracking_type`; they inherit from `product.tracking_type`.
- After any inventory reference (serial unit or stock movement for any variant of the product), `tracking_type` is immutable in `UpdateProduct`.

#### `product_variants`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| product_id | FK → products |
| sku | string **unique not null** (PostgreSQL unique index) |
| barcode | string nullable; **unique where not null** (partial unique index) |
| name | string nullable (display label) |
| attributes | jsonb not null default `{}` |
| is_active | boolean default true |
| timestamps | |

No `tracking_type` column on variants.

#### `product_prices`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| product_variant_id | FK → product_variants |
| sale_price | `decimal(18,2)` not null — **catalog selling price** |
| reference_cost | `decimal(18,2)` nullable — **optional catalog reference cost only** (not inventory COGS) |
| effective_from | timestamptz not null |
| effective_to | timestamptz nullable (null = open-ended) |
| timestamps | |

**Price semantics**

| Concept | Where | Meaning |
|---------|--------|---------|
| Sale price | `product_prices.sale_price` | List/sell price for UI and future Sales |
| Reference cost | `product_prices.reference_cost` | Optional planning/reference; never drives stock valuation in Phase 1 |
| Acquisition cost | Inventory (`serial_units.cost`, movement cost) | Actual cost of goods when stock is received/opened |

**Non-overlapping periods and constraints**

For each `product_variant_id`, half-open intervals `[effective_from, effective_to)` must not overlap (`effective_to` null = unbounded end).

1. **Extension (required for GiST equality on non-range types):** Catalog migrations **must** enable PostgreSQL `btree_gist` where necessary, e.g. in a dedicated early Catalog migration (or the prices migration before creating the exclusion constraint):

   ```sql
   CREATE EXTENSION IF NOT EXISTS btree_gist;
   ```

   Document in the migration comment that `btree_gist` is required for `EXCLUDE (product_variant_id WITH =, …)`. Do **not** assume the extension exists on Herd/CI/`stockmanager_testing` without this migration. Prefer database-level enablement via migration (superuser/extension privilege as available in local/CI); if a hosted environment forbids extensions, that is an ops blocker to resolve before deploying 1A — the plan still mandates the extension for the exclusion constraint.

2. **CHECK (ordering):**

   ```sql
   CHECK (effective_to IS NULL OR effective_to > effective_from)
   ```

3. **GiST exclusion (retain):**

   ```sql
   EXCLUDE USING gist (
     product_variant_id WITH =,
     tstzrange(effective_from, effective_to, '[)') WITH &&
   )
   ```

4. **Application:** validate in `UpsertProductPrice` Action (user-facing errors).  
5. **Tests:** Pest cases that assert **database-level** rejection (overlap insert / bad range raises query exception), not only Action validation.

### 5.2 SKU / barcode generation

- `GenerateSku` / `GenerateBarcode` (or Action helpers) for create-variant UI.
- Manual override allowed; uniqueness enforced in Action **and** DB unique indexes above.
- No hardware scanner integration in Phase 1.

### 5.3 Attributes

- Variant `attributes` jsonb (Filament key/value repeater).
- Convention for common keys (`color`, `storage`); no EAV tables in Phase 1.

### 5.4 Filament

- Navigation group **Catalog**: Units, Categories, Brands, Products (variants + prices as relation managers).
- All Catalog resources: `$isScopedToTenant = false` + policies (unscoped ≠ public).
- Actions own create/update; Filament pages call Actions.

### 5.5 Stage 1A acceptance tests

- CRUD + uuid for units/categories/brands/products/variants/prices
- Variant cannot set/override `tracking_type`; product CHECK/enum rejects invalid values
- SKU duplicate rejected by validation and by DB unique
- Null barcodes allowed multiple times; non-null barcode unique at DB
- `effective_to > effective_from` enforced when `effective_to` is set (CHECK + Action)
- Overlapping price periods rejected by Action **and** by GiST exclusion (DB-level test)
- Migration enables `btree_gist` (assert extension available in test DB after migrate)
- Reference cost does not appear as inventory acquisition cost fields
- HTTP: unauthorized role cannot open ProductResource listing
- Architecture: Catalog ↛ Inventory/Branches
- Pest (`stockmanager_testing`) + Pint + Larastan level 5

**1A out of scope:** stock, serials, transfers, purchasing, POS, accounting.

---

## 6. Stage 1B — Inventory

### 6.1 Schema

#### `serial_units`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| product_variant_id | FK → product_variants |
| branch_id | FK → branches **nullable** — **NOT NULL only when `status = in_stock`**; **NULL when `in_transit`, `sold`, or `adjusted_out`** |
| purchase_item_id | nullable (no Purchasing yet) |
| imei_1 | string nullable (denormalized mirror; uniqueness via identifiers table) |
| imei_2 | string nullable (denormalized mirror; uniqueness via identifiers table) |
| serial_number | string nullable (denormalized mirror; uniqueness via identifiers table) |
| cost | `decimal(18,2)` not null — **acquisition cost** |
| status | enum/CHECK: `in_stock`, `in_transit`, `sold`, `adjusted_out` |
| last_branch_id | FK → branches nullable — last known branch for history / transit source |
| timestamps | |

**Location rules by status (authoritative)**

| Status | `branch_id` | `last_branch_id` | Notes |
|--------|-------------|------------------|--------|
| `in_stock` | **NOT NULL** (current branch) | optional (may equal current) | Counts toward that branch’s balance projection |
| `in_transit` | **NULL** | **NOT NULL** (source branch) | Active transfer identifies destination |
| `sold` | **NULL** | **NOT NULL** (branch where sold / last held) | Traceability without implying on-hand |
| `adjusted_out` | **NULL** | **NOT NULL** (branch removed from) | Removed from stock |

**CHECK constraints (enforce in migration)**

```sql
-- Current location vs status
CHECK (
  (status = 'in_stock' AND branch_id IS NOT NULL)
  OR (status IN ('in_transit', 'sold', 'adjusted_out') AND branch_id IS NULL)
)

-- Historical / transit source branch
CHECK (
  (status = 'in_stock')
  OR (status IN ('in_transit', 'sold', 'adjusted_out') AND last_branch_id IS NOT NULL)
)

-- Same device cannot list the same IMEI in both slots
CHECK (
  imei_1 IS NULL OR imei_2 IS NULL OR imei_1 <> imei_2
)
```

Also: product of variant must have `tracking_type = serialized` when inserting serial units (enforce in Action; optional DB trigger later). Application validates at least one of imei_1 / serial_number for serialized intake.

#### `serial_unit_identifiers` (IMEI / serial uniqueness)

**Chosen approach (simplest reliable PostgreSQL enforcement of cross-slot IMEI uniqueness):** a normalized child table. Per-column `UNIQUE (imei_1)` / `UNIQUE (imei_2)` alone cannot stop the same value appearing once in `imei_1` on unit A and once in `imei_2` on unit B (or both slots abused across rows).

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| serial_unit_id | FK → serial_units ON DELETE CASCADE |
| kind | text/CHECK: `imei_1` \| `imei_2` \| `serial_number` |
| value | text not null |
| timestamps | optional |

**Indexes / constraints**

- `UNIQUE (serial_unit_id, kind)` — at most one row per slot per unit  
- **Global IMEI uniqueness across both slots:**

  ```sql
  CREATE UNIQUE INDEX serial_unit_identifiers_imei_value_unique
    ON serial_unit_identifiers (value)
    WHERE kind IN ('imei_1', 'imei_2');
  ```

- **Serial number uniqueness:**

  ```sql
  CREATE UNIQUE INDEX serial_unit_identifiers_serial_value_unique
    ON serial_unit_identifiers (value)
    WHERE kind = 'serial_number';
  ```

**Write path:** create/update serial unit Actions (and ledger intake) upsert `serial_units` denormalized columns **and** corresponding `serial_unit_identifiers` rows in the **same transaction**. Uniqueness failures surface as DB unique violations. Do not rely on application-only checks for IMEI global uniqueness.

Nullable slots simply omit identifier rows. Multiple units may omit IMEI freely.

No manufacturer scoping in Phase 1.

#### `stock_balances`

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| branch_id | FK → branches not null |
| product_variant_id | FK → product_variants not null |
| quantity | **`decimal(18,3)` not null default 0** |
| timestamps | |
| unique | `(branch_id, product_variant_id)` |

**No `reserved_quantity` in Phase 1.**

For serialized variants, `quantity` must remain an integer value in the decimal column (scale 0 effectively); ledger rejects non-integer deltas for serialized products.

#### `stock_movements` (immutable ledger)

| Column | Type / constraints |
|--------|-------------------|
| id | bigint PK |
| uuid | unique not null |
| branch_id | FK → branches not null (branch of the movement effect) |
| product_variant_id | FK |
| movement_type | enum/CHECK: `opening`, `adjustment`, `transfer_out`, `transfer_in`, `compensation` |
| quantity | `decimal(18,3)` not null (signed: + in, − out) |
| serial_unit_id | FK nullable |
| unit_cost | `decimal(18,2)` nullable (acquisition/context cost for the line) |
| reference_type | string (e.g. `stock_adjustment`, `stock_transfer`, `opening`) |
| reference_id | bigint |
| occurred_at | timestamptz |
| created_by | FK → users |
| timestamps | created_at only preferred; **no update/delete of posted rows** |

Corrections: insert compensating movement(s) with `movement_type = compensation` (or typed reverse); never UPDATE quantity on old rows; never DELETE.

#### `stock_adjustments` / `stock_adjustment_items`

| Header | `draft` \| `posted`; reason; branch_id; approved_by; posted_at |
| Items | variant_id; quantity_delta `decimal(18,3)`; serial_unit_id nullable |

Draft: no movements. Post: ledger writes; header immutable afterward.

#### `stock_transfers` / items / serial pivot

| Header | from_branch_id, to_branch_id, status: `draft` \| `in_transit` \| `completed` \| `cancelled` |
| Items | variant_id, quantity `decimal(18,3)` |
| Serial pivot | transfer_item_id, serial_unit_id |

### 6.2 Concurrency-safe balance strategy

`lockForUpdate()` on a missing row does nothing useful. Phase 1 ledger **must**:

1. Begin transaction.
2. **Ensure** balance row exists for `(branch_id, product_variant_id)` without violating uniqueness:
   - Preferred: `INSERT … ON CONFLICT (branch_id, product_variant_id) DO NOTHING`, then `SELECT … FOR UPDATE` the row; **or**
   - Application `firstOrCreate` + catch unique violation + re-select `FOR UPDATE`.
3. `lockForUpdate()` the existing balance row.
4. For serialized units involved: `lockForUpdate()` those `serial_units` rows.
5. Validate non-negative resulting bulk quantity; integer constraints for serialized.
6. Insert movement(s); update balance; update serial status/location (+ identifiers as needed).
7. Commit.

Never upsert quantity blindly without locking. Preserve unique `(branch_id, product_variant_id)`.

### 6.3 Opening stock

- Dedicated Action → ledger with `movement_type = opening`.
- Bulk: +quantity to balance.
- Serialized: create `serial_units` (`in_stock`, `branch_id` set, cost = acquisition) + `serial_unit_identifiers`; +1 movement each (or batched with per-serial movements); balance += N.

### 6.4 Adjustments

- Draft editable; no stock effect.
- Post requires `inventory.approve-adjustment` (+ branch operate authz).
- Posted adjustment immutable; fix via new compensation adjustment/movements.

### 6.5 Transfer workflows

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> cancelled: cancelDraft
  draft --> in_transit: dispatch
  in_transit --> completed: receiveFull
  in_transit --> cancelled: reverseToSource
```

| Transition | Stock effect | Rules |
|------------|--------------|--------|
| Cancel draft | None | Allowed; no movements; status → `cancelled` |
| Dispatch | `transfer_out` at source; serials → `in_transit`, `branch_id` NULL, `last_branch_id` = source | Requires source BranchContext + `inventory.transfer`; cannot dispatch empty/invalid serials |
| Receive (full) | `transfer_in` at destination; serials → `in_stock`, `branch_id` = dest | **Atomic full receipt only**; validate all quantities and every listed serial; mark transfer `completed`; **idempotent guard** — second receive rejected |
| Reverse in-transit | Compensating return to source; serials → `in_stock` at source (`branch_id` = source) | Documented reversal Action; transfer status → **`cancelled`** after reversal posted. Dispatched/`in_transit` transfers are never hard-deleted or silently cancelled without this reversal |

Receiving must:

- Authorize **destination** branch separately (membership or access-all **and** selected/explicit destination operate context — see §6.6).
- Match item quantities and serial IDs exactly to the transfer.
- Reject partial receipts in Phase 1.
- Reject duplicate receive (status must be `in_transit`).

### 6.6 Branch authorization (strengthened)

| Rule | Detail |
|------|--------|
| Selected branch isolation | Inventory queries/Actions for branch-owned records must match **current** `BranchContext` (or explicit authorized branch argument for receive/dispatch) |
| `branches.access-all` | Allows **selecting** any active branch via tenancy; does **not** mean “see all branches’ stock in one unscoped list” while a branch is selected |
| Destination receipt | `ReceiveStockTransfer` must authorize the **destination** branch independently (user can access dest + `inventory.transfer`), not only the source |
| Defense in depth | Laravel policies + Action checks; Filament tenant scoping is UX — never sole control |
| Operate requirement | `BranchContext::assertCanOperate()` (or explicit branch set) before mutating stock |

`BelongsToBranch` on Inventory models that Filament expects for tenancy (`branch()` / ownership relationship). Policies still filter by context.

### 6.7 Stock ledger (single writer)

`StockLedger` / `RecordStockMovement`:

- Only path that inserts movements and mutates balances/serial locations.
- Filament never edits `stock_balances` or `stock_movements` directly.
- Posted movements immutable.

### 6.8 Filament (1B)

- Tenant-scoped Inventory resources (default scoping) under `/admin/branch/{code}/…`.
- Catalog pickers remain company-wide.
- Transfer receive UI available when user can access destination branch.

### 6.9 Permissions

- Shield CRUD for inventory models as generated/seeded  
- Custom: `inventory.view`, `inventory.adjust`, `inventory.approve-adjustment`, `inventory.transfer`

### 6.10 Stage 1B acceptance tests

**Ledger / qty**

- Bulk opening uses `DECIMAL(18,3)`; serialized rejects fractional qty
- Balance ensure + lock: concurrent first-time creates for same branch/variant do not duplicate rows or lose updates
- Movement sum reconciles to balance for sample scenarios
- Posted movement cannot be updated/deleted; compensation restores correctness

**Serial location / CHECKs**

- `in_stock` requires non-null `branch_id`; DB rejects `in_stock` with null `branch_id`
- `in_transit` / `sold` / `adjusted_out` require null `branch_id` and non-null `last_branch_id`
- In-transit units not counted at source or dest balances until receive
- Sold/adjusted_out retain `last_branch_id` for traceability

**IMEI / identifiers**

- Same IMEI in `imei_1` on one unit and `imei_2` on another → DB unique violation on `serial_unit_identifiers`
- Same IMEI in both slots on the **same** device → rejected (CHECK `imei_1 <> imei_2` and/or unique `value` on identifiers)
- Duplicate IMEI across two devices (both as `imei_1`, or mixed slots) → DB unique violation
- Multiple NULL IMEIs allowed; serial_number uniqueness via identifiers partial unique
- Identifier rows stay in sync with denormalized columns on write

**Transfers**

- Draft cancel: no movements; ends `cancelled`
- Dispatch then receive: source/dest balances and serial locations correct
- Duplicate receive rejected
- Partial receive not offered / rejected
- In-transit reversal returns stock to source and ends status **`cancelled`**; no silent delete of dispatched transfer

**Authorization**

- With branch A selected, user cannot mutate branch B stock even with `branches.access-all` without switching context
- Receive requires destination authorization
- `panel_user` HTTP 403 on adjust/transfer listings/actions
- Policies deny when BranchContext mismatches record branch

**Quality gates**

- Architecture module edges  
- Full Pest on `stockmanager_testing` + Pint + Larastan 5  

**1B out of scope:** Purchasing, Sales/POS, reservations, accounting valuation, warranties, partial receipts, manufacturer-scoped IMEI namespaces.

---

## 7. Implementation order (after plan approval)

1. Persist this document as SoT; update memory bank / IMPLEMENTATION-PLAN pointer.
2. **Stage 1A** implement → acceptance → review gate.
3. **Stage 1B** implement → acceptance → Phase 1 closeout.
4. Do **not** start Phase 2 (Purchasing) without explicit approval.

Safeguards: no app DB reset; no Spatie teams; do not weaken Phase 0/0.5 BranchContext or tenancy.

---

## 8. Filament / tenancy matrix

| Area | Scoping |
|------|---------|
| Catalog resources | `$isScopedToTenant = false` + policies |
| Inventory resources | Tenant-scoped + `BelongsToBranch` where required + policies/Actions |
| Org (User/Branch/Role/Company) | Unchanged from Phase 0.5 |

---

## 9. Deliverables checklist

- [x] This plan approved for implementation  
- [x] Stage 1A Catalog module + tests (2026-12-07) — awaiting review gate before 1B  
- [ ] Stage 1B Inventory module + tests  
- [ ] Shield + custom inventory permissions seeded  
- [ ] Architecture Pest for Catalog/Inventory edges  
- [ ] Memory bank updated at each gate  

**Explicit non-goals:** Purchasing, Sales/POS, Accounting posting, NativePHP, offline sync, Activitylog package, Spatie teams, MySQL, `reserved_quantity`, partial transfer receipts.

---

## 10. Approval gate

**Planning artifact:** this file (revised 2026-12-07; three final corrections applied).  
**Implementation:** not started.

Await explicit approval to implement Phase 1 under these revised rules (Stage 1A first).

---

## 11. Final correction changelog (this revision)

| Area | Change |
|------|--------|
| Price periods | Mandate `CREATE EXTENSION IF NOT EXISTS btree_gist` via migration; CHECK `effective_to > effective_from`; retain GiST `EXCLUDE` + DB-level overlap tests |
| Serial location | `branch_id` NOT NULL only for `in_stock`; NULL for `in_transit`, `sold`, `adjusted_out`; CHECKs for `branch_id` / `last_branch_id`; transfer reverse ends in `cancelled` |
| IMEI uniqueness | Global uniqueness across `imei_1` and `imei_2` via `serial_unit_identifiers` unique-on-value for IMEI kinds; tests for cross-column and same-device duplicates |
