# Stock Manager — Beta Costing, Inventory Accounting, Periods, and Landed-Cost Design

**Date:** 2026-12-26  
**Status:** Documentation and technical-design only. Incorporates the five owner decisions approved on 2026-12-26. Does **not** approve Gate P0, does **not** authorize Gate P1, and does **not** settle any decision that was not in those five approvals.  
**Depends on:** [`docs/BETA-SCOPE-RECONCILIATION.md`](BETA-SCOPE-RECONCILIATION.md), [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md), [`docs/MASTER-SRS.md`](MASTER-SRS.md), Stage 1B Inventory (frozen).  
**Does not replace:** PHASE-2-PLAN as the purchasing/supplier blueprint; this document is the authoritative costing and period-control design, and the additive Inventory–Accounting integration design.

**Labels**

| Label | Meaning |
|-------|---------|
| **[Approved 2026-12-26]** | One of the five owner decisions. Binding for design. |
| **[Existing]** | Current Stage 1B code or an already documented Phase 2 rule. |
| **[Proposal]** | Design treatment that follows from an approval but was **not** itself approved. Requires owner confirmation before implementation. |
| **[Owner decision]** | Unresolved. This document does not choose. |
| **[Restricted]** | Unsupported until a named decision or explicit restricted-scope authorization. |

---

## 0. Approved decisions (exactly as approved)

| # | Decision | What it does **not** decide |
|---|----------|-----------------------------|
| D1 | Serialized IMEI devices: specific identification using each serial unit's actual acquisition cost. Bulk stock: perpetual moving weighted-average costing, independently per branch and product variant. | Rounding remainder treatment beyond integer cents; sales-return restock cost; whether historical `unit_cost` on movements is rewritten (it is not). |
| D2 | Cost is mandatory for opening stock, purchases, and positive adjustments. Negative adjustments consume stock at the current moving-average cost. | Treatment of existing cost-less bulk rows already in the database; whether a positive adjustment may use current average instead of a supplied cost (approval says cost is mandatory, so a supplied cost is required). |
| D3 | Design a separate, additive integration for opening stock, adjustments, and transfers. Preserve existing Inventory behaviour and architecture. Do not redesign Inventory or replace `StockLedger` as the sole stock writer. | Account codes, opening-equity mapping, in-transit account, whether posting is live from first GL go-live or back-posted. |
| D4 | Include accounting periods and closed-period posting protection in beta scope. | Fiscal year, period granularity, company-wide vs per-branch periods, close/reopen permissions, backdating policy, reversal dating. |
| D5 | Include basic landed costs in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval. | U4, U9, U11, U13, U14, U17, U18; eligible category catalog; third-party creditors beyond the existing `supplier_ap` design. |

U16 Option A (approved 2026-12-19) remains in force for `supplier_ap` landed expenses. This document does not reopen it.

---

## 1. Inventory costing design

### 1.1 Scope and invariants

**[Approved D1/D2]** plus **[Existing]** Stage 1B facts:

- Quantity: bulk `numeric(18,3)` (integer milli-units in costing arithmetic); serialized ±1.000.
- Money in Inventory today: `DecimalString::money` — non-negative decimal string, at most 2 places, **floats rejected**.
- `serial_units.cost` is **NOT NULL**. Serialized openings already require `unit_cost`.
- Bulk openings, bulk adjustments, bulk transfer movements, and `stock_balances` currently have **no** carrying-value field. Bulk `unit_cost` is nullable. Transfer dispatch/receive currently pass **no** `unit_cost` for bulk (`DispatchStockTransfer`, `ReceiveStockTransfer`).
- `StockLedger` is the sole writer of `stock_movements`, `stock_balances`, and serial location/status.
- Movements are append-only (PostgreSQL trigger). Corrections are new movements.

**Invariants after costing is implemented** (additive; quantity rules unchanged):

1. For every `(branch_id, bulk variant)`: on-hand quantity and on-hand inventory **value** are maintained together under the same balance-row lock.
2. Serialized on-hand value at a branch = Σ `serial_units.cost` of units `in_stock` at that branch. Serial `cost` is not rewritten by transfer, sale, or return.
3. Company inventory value = Σ branch on-hand values + Σ in-transit transfer values (§2.6). Company-wide pooling of bulk averages across branches is forbidden.
4. Catalog `product_prices.reference_cost` never drives valuation ([Existing] PHASE-1 §3).
5. No binary floating point. All money arithmetic is integer cents (Phase 2 `app/Support/Money` when introduced; Inventory may keep decimal-string storage).

### 1.2 Serialized inventory — specific identification

**[Approved D1]** Each serial unit keeps its **actual acquisition cost**.

| Event | Cost treatment | Status |
|-------|----------------|--------|
| Opening | Operator-supplied acquisition cost → `serial_units.cost`. Required. If the historical cost is unknown, the opening is **rejected**; the system does not invent a cost, use catalog `reference_cost`, or default to zero. | Cost required is **[Existing]** for serialized openings. “Reject unknown cost / do not invent” is **[Approved D1]** (“Do not invent historical acquisition costs”). Zero-cost opening: **[Owner decision C-S1]** — current code allows `0.00`; approval requires actual acquisition cost, which may legitimately be zero only if that was the actual cost. |
| Purchase receipt | `serial_units.cost` = commercial unit cost, plus landed cents later applied to that unit ([Existing] PHASE-2 §6.2 / §7.1). | Landed application remains as designed, subject to D5 unresolved items. |
| Positive adjustment (found unit) | Create unit with supplied acquisition cost. Required. | **[Approved D2]** |
| Negative adjustment (write-off) | Consume at `serial_units.cost`. Do **not** use a bulk average. Movement records that cost. | Follows D1. Current code already copies `serial_units.cost` onto the movement when `unit_cost` is omitted. |
| Transfer dispatch | Unit leaves source at unchanged `serial_units.cost`. Cost is **not** recomputed. | **[Approved D1]** preserve through transfers. |
| Transfer receipt | Destination receives the same unit at the same `serial_units.cost`. | Same. |
| Transfer reverse to source | Same unit, same cost, back to source. | Same. |
| Supplier return | Unit leaves at its **current** `serial_units.cost` (commercial + any capitalized landed). Purchasing still computes commercial vs landed legs per PHASE-2 §7. | Inventory cost identity is D1. Commercial waterfall remains PHASE-2. |
| Sale | COGS = that unit's `serial_units.cost` at issue. Cost stays on the unit after `sold` for audit and possible return. | **[Proposal C-S2]** — D1 implies specific identification at sale; the sale workflow itself is not implemented and POS remains behind accounting (SRS §15). |
| Sales return | Restock the **same** serial at its original `serial_units.cost`. Never revalue to current average. | **[Proposal C-S3]** — restock vs quarantine is still B9. |

**Landed-cost update of serial cost.** PHASE-2 already updates eligible `in_stock` serial costs when landed amounts capitalize, and **does not** rewrite sold units (U4). That is compatible with specific identification **if** U4 stays “do not rewrite sold-unit COGS”. U4 remains **[Owner decision]**.

**Forbidden:** averaging serial costs into a branch/variant average; using catalog reference cost as acquisition cost; back-filling missing historical cost from later purchases.

### 1.3 Bulk inventory — perpetual moving weighted average

**[Approved D1]** One average per `(branch_id, product_variant_id)`. Branches never share an average.

#### 1.3.1 Required data **[Proposal C-B0]** (schema not created in this task)

Per bulk balance row (additive columns on `stock_balances`, or a 1:1 valuation row owned by Inventory — **[Owner decision C-B0]** which shape; either keeps Inventory independent of Accounting):

| Field | Meaning |
|-------|---------|
| `quantity` | **[Existing]** on-hand qty, `numeric(18,3)` |
| `inventory_value_cents` | On-hand carrying amount, integer cents, `≥ 0` |
| `average_unit_cost` | **Derived, never stored as source of truth:** `inventory_value_cents / quantity`. Display may show 2–4 decimals; **issues use value and quantity, not a rounded stored average.** |

Per append-only `stock_movements` row, additive valuation snapshot (quantity history already exists):

| Field | Meaning |
|-------|---------|
| `unit_cost` | **[Existing]** nullable decimal. After costing: inbound = inbound unit cost supplied; outbound = issue unit cost used (derived from value/qty at issue, for audit). Not used to recompute later averages. |
| `value_delta_cents` | Signed cents applied to on-hand value by this movement. **[Proposal]** |
| `value_after_cents` | On-hand value after this movement. **[Proposal]** Enables history without rewriting prior rows. |

Receipt **layers** in Purchasing remain operational records for commercial/landed **traceability and supplier returns** (PHASE-2 §4.4, §7.1). They are **not** the on-hand bulk carrying-amount method after D1. PHASE-2 §6.2 “cost-basis report = Σ open layers” is the **pre-D1** purchasing report. After D1, on-hand bulk valuation for inventory and GL is the moving average. How layer remaining cents relate to MWAC on-hand value is **[Owner decision C-B6]** (see §1.5 supplier return).

#### 1.3.2 Exact calculation **[Proposal C-B1]**

All quantities in integer **milli-units** (`q_milli`). All money in integer **cents**. No floats.

**Inbound** (opening, purchase receipt, positive adjustment, transfer receipt, sales-return restock of bulk):

```
value_in_cents  = inbound extended cost in cents   # see operation table
qty_after       = qty_before + q_milli
value_after     = value_before + value_in_cents
```

Inbound extended cost:

| Source | Extended cents |
|--------|----------------|
| Purchase receipt | PHASE-2 §7.1 `receipt_value_i` (cumulative `roundHalfUp(unit_cost_cents × R_after / 1000) − booked`). **[Existing Phase 2 rule]** |
| Opening / positive adjustment | `roundHalfUp(unit_cost_cents × q_milli / 1000)` using the same PHASE-2 half-up function. Cost mandatory, `unit_cost_cents ≥ 0`. **[Proposal]** reuse existing rounding; owner has not separately approved this inbound rounding for openings/adjustments. |
| Transfer receipt (bulk) | The **frozen dispatch value** of that transfer line (§1.5). Not the destination's prior average. |
| Landed capitalization on bulk on-hand | Add capitalized cents to `inventory_value_cents` with **no** quantity change. Average rises. **[Proposal C-B5]** Compatible with D1+D5; the interaction of MWAC with PHASE-2 layer landed fields needs owner confirmation (C-B6). |

**Outbound** (negative adjustment, transfer dispatch, sale, supplier return of bulk):

```
if qty_after = 0:
    value_out_cents = value_before          # exhaust residual cents; value_after = 0
else:
    # proportional issue; conserve cents
    value_out_cents = floor( (value_before * q_milli) / qty_before )
    # remainder policy: see C-B1 below
value_after = value_before - value_out_cents
```

**[Owner decision C-B1] Rounding remainder on partial outbound.** `floor` leaves up to `qty_before − 1` “unallocated” micro-remainders across successive issues; the residual is fully cleared when quantity hits zero. Alternative: `roundHalfUp` of `(value_before × q_milli) / qty_before`, with a guard that `value_out` never exceeds `value_before` and never drives `value_after` negative. This document does **not** pick one. Both conserve total cents over the life of a quantity pool **if** the zero-quantity rule below is kept.

**Negative adjustment [Approved D2]:** consume at the **current** moving-average cost, i.e. the outbound formula above. The operator does **not** supply a cost on a bulk negative adjustment. Current Stage 1B still allows a nullable `unit_cost` on negative bulk adjustments; that input is ignored for valuation once D2 is implemented (**[Proposal]**; changing the form is an additive Inventory change requiring separate implementation approval).

#### 1.3.3 Quantity reaches zero **[Proposal C-B2]**

When `qty_after = 0`:

- `value_out_cents = value_before`
- `value_after = 0`
- No residual cents remain on a zero-quantity balance.

If a later inbound occurs, the new average is determined solely by that inbound (standard MWAC restart).

A zero-quantity row with non-zero value is a defect and fails reconciliation.

#### 1.3.4 Existing cost-less stock **[Owner decision C-B3]** — not decided

**[Existing]** Local/demo and any operational bulk openings/adjustments/transfers may have quantity with `unit_cost` NULL and no `inventory_value_cents`.

This design **does not invent** historical costs. Until C-B3 is decided, the safe operational rule for any future implementation is:

- **Reject** any new outbound (negative adjustment, transfer dispatch, sale, supplier return) of a bulk balance that has quantity &gt; 0 and no established inventory value.
- **Reject** any new inbound that would blend into an unvalued balance, until that balance is valued by an owner-approved cutover.
- Do not default missing cost to `0.00` (zero is a real cost only when explicitly supplied).

Cutover options (none selected): (a) owner-authorized valuation document with evidenced cost per branch/variant; (b) reject go-live until every on-hand bulk balance is valued; (c) other owner-specified method. Catalog `reference_cost` is not an acceptable silent source.

#### 1.3.5 Concurrency (PostgreSQL) **[Proposal]**, extending **[Existing]** Gate 2 locking

Every bulk valuation change runs in the **same database transaction** as the quantity change:

1. `BranchContext` operate check (unchanged).
2. Ensure balance row: `INSERT … ON CONFLICT (branch_id, product_variant_id) DO NOTHING`.
3. `SELECT … FOR UPDATE` that balance row. This lock covers **quantity and value**.
4. Re-read `quantity` and `inventory_value_cents` after the lock.
5. Compute inbound/outbound cents with the approved/proposed formulas.
6. `StockLedger` writes the append-only movement (including valuation snapshot) and updates quantity **and** value.
7. Commit, or roll back everything.

Serialized operations continue to lock the `serial_units` row then the balance row ([Existing] order: serial lock inside `moveSerializedUnit*`; balance lock after). Bulk transfers lock source then destination in a documented order to avoid deadlocks: **[Proposal C-B4]** lock lower `branch_id` first, then higher, then variant — owner/implementer may substitute another total order if proven deadlock-free. Receive currently locks the transfer header then destination balances; dispatch locks source. A transfer never updates two branches' bulk value without both locks.

Idempotency of openings remains the existing `(branch_id, idempotency_key)` rule. Purchase receive/return keep PHASE-2 §4.5 keys. Valuation writes participate in those same transactions so a retry cannot apply value twice.

#### 1.3.6 Append-only history

- Quantity history: existing immutable `stock_movements`.
- Valuation history: **[Proposal]** immutable `value_delta_cents` / `value_after_cents` on those same rows (or an append-only sibling table keyed by `stock_movement_id`). Never UPDATE a posted movement (trigger already forbids UPDATE/DELETE).
- Current average is always reconstructable as: start from zero (or approved cutover), replay movements in `(occurred_at, id)` order per branch/variant, and compare to the locked balance value.
- Corrections: compensating movements with opposite quantity and the value delta computed at **correction time** for bulk (MWAC), or at the serial's unchanged cost for serialized. Historical rows stay.

### 1.4 Operation-by-operation analysis

| Operation | Serialized | Bulk | Approval state |
|-----------|------------|------|----------------|
| **Opening stock** | Create unit; cost required; reject missing cost; do not invent. | Qty + supplied cost required; value_in from supplied extended cost; first inbound sets the average. | Cost mandatory **[Approved D2]**. Rounding **[Proposal]**. Existing NULL-cost rows **[C-B3]**. |
| **Purchase receipt** | New units at commercial cost; later landed may increase eligible in-stock cost. | Qty in; value_in = PHASE-2 receipt commercial cents; average recalculated. Landed later adds value, no qty (§1.3.2). | Receive path is PHASE-2 P4 (not built). Cost on purchase lines is **[Existing]** PHASE-2 (`unit_cost` on lines). MWAC inbound **[Approved D1]**. |
| **Positive adjustment** | New unit; acquisition cost required. | Qty in; supplied cost required; blend into average. | **[Approved D2]** |
| **Negative adjustment** | Out at `serial_units.cost`. | Out at current MWAC; no operator cost. | Bulk **[Approved D2]**. Serial follows D1. |
| **Transfer dispatch** | Unit out; cost unchanged; in transit. | Qty out at source MWAC; freeze `transfer_line_value_cents` = value_out; source average of **remaining** stock unchanged except residual-cent effects of the issue formula. | Value freeze **[Proposal C-B7]**. Serial cost preserve **[Approved D1]**. |
| **Transfer receipt** | Unit in at same `serial_units.cost`. | Qty in at destination; value_in = frozen dispatch value; destination average recalculated. | **[Proposal C-B7]** |
| **Transfer reverse (in transit → source)** | Unit back; same cost. | Source qty and value restored by the **frozen** dispatch value (not a new average issue). | **[Proposal C-B7]** so reverse cannot create or destroy value. |
| **Supplier return** | Unit out at current serial cost; PHASE-2 commercial/landed legs unchanged. | Qty out. **Conflict:** PHASE-2 return commercial amount is the **receipt-layer** remaining cents (§7.1), while D1 on-hand carrying amount is MWAC. Inventory value decrease vs supplier/GRNI amount may differ. | Inventory qty path **[Existing]** P6 design. Valuation difference **[Owner decision C-B6]**. Do not silently post a variance. |
| **Sales issue** | COGS = serial cost **[Proposal C-S2]**. | Qty out at current MWAC; COGS = value_out. | Method follows D1; sales not built; POS after accounting. |
| **Sales return** | Restock same serial at original cost **[Proposal C-S3]**. | Qty in. Restock cost: original issue value vs current average vs sale-line frozen COGS. | **[Owner decision C-B8]**. B9 still open. Until decided, design does not pick. |

Compensation adjustments ([Existing] `purpose = compensation`) follow the same cost rules as the direction of the quantity delta.

### 1.5 Transfer value freeze **[Proposal C-B7]**

On bulk dispatch, persist on the transfer item (additive): `dispatched_value_cents` = value removed from source. In-transit inventory value for that line is exactly this amount (§2.6). Receipt adds the same cents at destination. Reverse adds the same cents back at source. Never recompute dispatch value at receive time.

Serialized in-transit value = Σ `serial_units.cost` of units on the transfer.

### 1.6 Decisions that must be settled before money-bearing workflows

Before **P4 purchase receiving** is implemented, the owner must confirm or replace:

- C-B1 outbound rounding
- C-B3 cost-less existing stock (or accept the reject-until-valued operational rule as an explicit restricted scope)
- C-B0 where value is stored (Inventory-owned)

Before **P6 supplier returns** that affect bulk inventory value vs layer commercial cents:

- C-B6

Before **transfer GL** (not before quantity transfers, which already work):

- C-B7 value freeze
- In-transit account mapping (C-A3, §2.6)

P4 may still be **designed** now. Implementation of P4 that writes stock without a defined bulk inbound value would contradict D1/D2.

---

## 2. Inventory accounting integration (openings, adjustments, transfers)

### 2.1 Boundary **[Approved D3]** + PHASE-2 contract pattern

```
Inventory Actions (existing workflows)
    → StockLedger          sole stock writer (quantity, serials, and — additively — Inventory valuation fields)
    → [from Accounting go-live] GeneralLedgerPoster contract in app/Support/Accounting
Accounting module          implements poster; owns journals, periods, CoA mappings
Inventory                  must not import Accounting models or services
Accounting                 must not write stock tables
```

**Orchestration owner [Proposal C-A1]:** the **Inventory Action** that already owns the business transaction (`RecordOpeningStock`, `PostStockAdjustment`, `DispatchStockTransfer`, `ReceiveStockTransfer`, `ReverseInTransitStockTransfer`) opens one DB transaction, writes stock via `StockLedger`, then calls the poster. Filament stays presentation-only.

This mirrors PHASE-2 §5.6 rule 3 (domain Action calls poster inside its transaction). It does **not** move P7 before P4.

Until the posting engine exists, openings/adjustments/transfers continue to write stock only ([Existing] P1–P6 rule: no fake journals). After go-live, new documents post live; historical unposted documents are back-posted with one journal per posting key (same idempotency pattern as PHASE-2 §5.6).

### 2.2 Transaction and failure behaviour

One transaction per document:

1. Authorize + `BranchContext`.
2. Period check (§3) — reject if posting date is in a closed period.
3. Lock document + stock rows.
4. `StockLedger` writes.
5. Persist valuation snapshots.
6. Poster writes balanced journal; sets GL-state once.
7. Commit.

Any failure (validation, lock, period closed, missing role mapping, unbalanced draft, poster conflict) **rolls back stock and journal together**. There is no “stock posted, journal pending” live state after go-live. The only unposted state is the pre-go-live back-post window, which must be visible on the unposted-difference report (PHASE-2 §5.6 rule 6), extended to Inventory documents.

Purchasing receive already requires stock + GRNI sub-ledger atomicity; Inventory GL does not change that.

### 2.3 Idempotency and duplicate-posting protection

| Document | Existing stock idempotency | GL posting key **[Proposal]** |
|----------|----------------------------|-------------------------------|
| Opening | `(branch_id, idempotency_key)` + payload match | `('stock_opening', opening_id, 'post')` UNIQUE |
| Adjustment | Posted header immutable; second post rejected | `('stock_adjustment', adjustment_id, 'post')` |
| Transfer dispatch | Second dispatch rejected (status) | `('stock_transfer', transfer_id, 'dispatch')` |
| Transfer receive | Second receive rejected | `('stock_transfer', transfer_id, 'receive')` |
| Transfer reverse | Second reverse rejected | `('stock_transfer', transfer_id, 'reverse')` |

Poster behaviour: PHASE-2 §5.6 rule 5 (`FOR UPDATE` source, `INSERT … ON CONFLICT DO NOTHING`, replay existing journal). Retry after success returns the original journal and does not move stock again (stock idempotency already holds).

### 2.4 Reversal and correction

- Posted openings, adjustments, and completed transfers are not deleted ([Existing] + SRS §12).
- Adjustment correction remains a **compensation adjustment** ([Existing]), which posts its own journal.
- Transfer reverse-in-transit ([Existing]) posts a reversing journal of the dispatch journal, using **frozen account IDs** from the original journal (PHASE-2 §5.6.1 reversal rule).
- Completed transfer: **[Existing]** no un-receive in Gate 4. A later correction is a new transfer or adjustment — **not designed here**.
- Never edit journal lines.

### 2.5 Branch dimensions and role mapping — codes not assumed

Journal lines for these documents carry `branch_id` of the stock effect. Company-wide (NULL branch) is **not** used for branch stock.

Semantic roles needed (names are design vocabulary, **not** approved CoA codes). U5 still owns codes and mappings:

| Role | Used by | Mapping status |
|------|---------|----------------|
| `inventory` | On-hand inventory asset | Existing PHASE-2 role; U5 code pending |
| `inventory_in_transit` | Transfer in transit | **New role [Proposal]**; U5 / C-A3 pending. Unmapped ⇒ posting rejected; no placeholder account |
| `opening_inventory_clearing` or reuse `opening_cutover_clearing` | Opening stock credit side | **[Owner decision C-A2]** which clearing/equity role. Not decided |
| `inventory_adjustment_gain` | Positive adjustment credit | **[Owner decision C-A2]** |
| `inventory_adjustment_loss` | Negative adjustment debit | **[Owner decision C-A2]** |

**Do not** post openings to a guessed equity account, adjustments to a guessed P&L account, or transfers through a guessed clearing account.

Draft journals (amounts from Inventory valuation, never recomputed by Accounting):

| Document | Debit | Credit | Amount |
|----------|-------|--------|--------|
| Opening | `inventory` (branch) | C-A2 opening role | Σ inbound value (serial costs + bulk extended) |
| Positive adjustment | `inventory` | C-A2 gain role | inbound value |
| Negative adjustment | C-A2 loss role | `inventory` | outbound value (serial cost or MWAC) |
| Transfer dispatch | `inventory_in_transit` (see C-A3 branch) | `inventory` (source) | frozen transfer value |
| Transfer receive | `inventory` (destination) | `inventory_in_transit` | same frozen value |
| Transfer reverse | `inventory` (source) | `inventory_in_transit` | same frozen value |

No inter-branch due-to/due-from. Beta defers inter-branch financial settlement. Transfer journals only reclassify inventory location/value.

### 2.6 In-transit valuation

While status = `in_transit`:

- Source on-hand no longer includes the goods ([Existing] quantity behaviour).
- In-transit value = frozen bulk dispatch values + serial costs on the transfer.
- **[Owner decision C-A3]** whether in-transit is (a) a company inventory sub-account with NULL branch, (b) tagged to the **source** branch, or (c) tagged to the **destination** branch. Reconciliation must count in-transit once. This document does not choose.
- Destination on-hand increases only on receive ([Existing] full receipt only).

### 2.7 Additive Inventory changes required later (not authorized now)

Each needs separate implementation approval because Stage 1B is frozen:

1. Mandatory bulk cost on openings and positive adjustments (D2).
2. Inventory value fields + StockLedger writing them (D1).
3. Bulk transfer movements carrying frozen value (C-B7 if confirmed).
4. Movement types already planned for Purchasing (`purchase`, `purchase_return`) and later Sales — outside this integration's first slice but same StockLedger rule.
5. GL-state columns on opening/adjustment/transfer headers.

Quantity workflows, status machines, permissions, and BranchContext rules stay as accepted in Gates 3–5.

---

## 3. Accounting periods and closed-period protection

**[Approved D4]** Periods and closed-period posting protection are **in beta**. SRS §12 already required period closing; the beta now includes it. This is **not** a single `is_closed` flag on company settings.

### 3.1 Structure and ownership **[Proposal C-P0]**

Accounting module owns:

| Record | Purpose |
|--------|---------|
| `accounting_periods` | Identity, start date, end date, status, opened/closed metadata |
| `accounting_period_events` | Append-only open / close / reopen log |

Statuses **[Proposal]**: `future` → `open` → `closed`. Reopen returns `closed` → `open` only via an explicit Action. Overlapping periods rejected. Gaps **[Owner decision C-P1]**.

**[Owner decision C-P2]** Company-wide periods vs per-branch periods. Branch-attributed journals still exist either way. A company-wide close is simpler and matches “company books”; per-branch close needs a rule for company-wide documents (supplier openings, NULL-branch financial accounts). Not decided.

**[Owner decision B15 / C-P3]** Fiscal year start and period granularity (month vs other). Not decided. Until decided, the engine design still requires period rows; seeding waits.

### 3.2 Opening and closing

- Open: create period or transition `future` → `open`. Only one open period? **[Owner decision C-P4]** (strict sequential close vs multiple open periods).
- Close: Action `CloseAccountingPeriod` — permissioned, audited, sets status `closed`, writes event. Close does **not** rewrite journals.
- Close checklist **[Proposal]**: trial balance balances; unposted-difference report = 0; no draft financial documents required to post into that period. Exact checklist **[Owner decision C-P5]**.

### 3.3 Permissions

**[Owner decision C-P6]** Who may close and reopen. SRS §13 lists `accounting.post`, `accounting.reverse`, `accounting.reconcile` but not close/reopen. Design requires **separate** permissions, e.g. `accounting.close-period` and `accounting.reopen-period`, not implied by `accounting.post`. Role assignment is not decided here.

### 3.4 Posting-date validation

Every journal stores:

- `document_date` / transaction date (business date)
- `posting_date` (date that selects the period)
- `posted_at` (timestamp)

**[Proposal C-P7]** `posting_date` defaults to the document date; both must fall in an **open** period. Poster resolves period by `posting_date`. Missing period or `closed`/`future` → reject the **whole** domain transaction (stock + journal).

### 3.5 Closed-period rejection

If `posting_date` falls in a closed period: reject with no stock, sub-ledger, or journal write. No silent move to the next open period unless the owner later approves that policy (**not** approved).

Back-post of historical rows uses each row's stored business date. If that date is already in a closed period at go-live, **[Owner decision C-P8]** (open a conversion period vs reject vs owner-authorized exception). Not decided.

### 3.6 Backdated transactions **[Owner decision C-P9]**

Not approved: whether users may set a past document date inside an open period; how far back; whether backdating into a still-open prior period is allowed. Design requirement: whatever policy is chosen is enforced server-side on the Action, not only in Filament.

### 3.7 Corrections and reversals after close

**[Proposal C-P10]** A reversal of a journal whose period is closed cannot post into that closed period. It posts into the **current open** period, references the original journal, and uses frozen account IDs. The original journal stays in the closed period. This matches immutability. Owner confirmation required because it is a policy choice (alternative: forbid reversal until reopen).

Reopening a period is the only way to post a new journal dated inside it, and only if C-P6 permits reopen.

PHASE-2 already refuses to rewrite closed-period landed expenses (`closed_period_variance` funding, U5/U11). That restricted path stays as documented; it is not expanded here.

### 3.8 Immutability interaction

- Posted journals remain immutable in open **and** closed periods.
- Close does not lock journal rows beyond existing immutability; it blocks **new** postings dated in that period.
- Sub-ledger rows remain append-only.

### 3.9 Auditability

Each close/reopen event stores: period id, action, actor, timestamp, reason (required on close and reopen), previous status, new status. Events are append-only. Whether this replaces a general audit-log package is **B13** and remains **unresolved**.

### 3.10 Branch vs company

Journals stay branch-dimensioned per PHASE-2 §9.4. Period close, whichever C-P2 choice, must not allow a branch user to post around a closed company period. Branch isolation of **documents** is unchanged.

---

## 4. Basic landed costs in beta

**[Approved D5]** Basic landed costs are in beta scope. PHASE-2 §6–§7 remains the design baseline. This section reconciles that baseline with D1 (MWAC) and lists what is still unapproved.

### 4.1 What “basic” includes (from existing Phase 2 design, not newly invented)

| Topic | Existing Phase 2 rule | Beta status |
|-------|----------------------|-------------|
| Eligible costs | Purchase expenses allocated to a purchase; categories are not separately catalogued beyond expense records | **[Owner decision C-L1]** eligible category list (freight, duty, insurance, other). Not decided. Until decided, implementation must not invent a closed category enum as policy. |
| Default allocation | Proportional by purchase-line commercial value (decision #4); largest remainder; zero total weight ⇒ manual override or reject | Unchanged |
| Manual override | `purchasing.override-landed-cost`; shares sum to expense; append-only override record | Unchanged |
| Capitalized vs not | At finalize: inventory_now capitalized; deferred held; excluded (pre-finalize returns) not capitalized | Unchanged. Excluded disposition uses U14 — **pending** |
| Deferred | Held until later receipt; consumed by exact deferred-consume algorithm | Unchanged |
| Pre-finalize returns | Reduce net-on-hand; excluded share never enters inventory | Unchanged |
| Finalization | Once; immutable allocations, recognitions, postings, role snapshots | Unchanged |
| Funding / counter-accounts | `supplier_ap` (U16 A approved), `paid_expense` (U13 pending), `accrued_clearing` (U17 pending, **disabled**), `closed_period_variance` | D5: **not approved by this beta inclusion** |
| Returns | Commercial waterfall; landed FIFO reversal; AP not auto-reduced | Unchanged. U18 `price_adjustment` remains unsupported |
| MWAC interaction | PHASE-2 updates serial cost and bulk **layers**. D1 makes bulk on-hand carrying amount MWAC | Capitalizing landed cents onto bulk on-hand **increases MWAC value** **[Proposal C-B5]**; C-B6 still open for returns |

### 4.2 U16 Option A (already approved)

For `funding_source = supplier_ap`: finalize recognizes full AP via Landed Cost Clearing; capitalization / excluded / deferred consume credit clearing; inventory returns never reduce AP; credit notes are separate documents. Remains authoritative (PHASE-2 §5.3.1, §6.2).

### 4.3 Restricted scenarios that stay unsupported in beta unless later approved

| Scenario | Why restricted |
|----------|----------------|
| `accrued_clearing` | U17 pending; funding disabled |
| `paid_expense` posting | U13 must choose `freight_expense` vs `freight_clearing` before a posting can freeze `credit_role` |
| Excluded / deferred dispositions and clearing-funded return residuals | U14 pending; restricted scope in PHASE-2 §2.3.1 requires **explicit** owner authorization — **not** granted by D5 |
| `price_adjustment` landed credit notes | U18 pending |
| Sold-unit landed / COGS rewrite | U4 pending; Phase 2 does not rewrite sold COGS |
| Third-party creditor counter-account | U9 + U5 pending |
| Variance / clearing account codes | U11 + U5 pending |
| Advanced landed credit-note scenarios | Beta deferral list; matches U17/U18 |

D5 includes **basic** landed costs. It does **not** authorize the restricted workflows above. A restricted P5/P6 scope still needs the explicit authorization PHASE-2 §2.3.1 already requires.

### 4.4 Unresolved landed dependencies (explicit)

U1 (tax — purchase totals may stay `tax_total = 0` per PHASE-2 until designed), U4, U5, U9, U11, U13, U14, U17, U18, C-L1, C-B5 confirmation, C-B6.

---

## 5. Delivery sequence and beta acceptance

### 5.1 Sequencing

**Preserve** PHASE-2 decision #1: Purchasing operational gates before the posting engine; P7 is **not** moved before P4.

```
Docs: P0 review (still not approved) + this design review
  → P1 → P2 → P3 → P4 (receive must write MWAC inbound values once C-B0/C-B1 confirmed)
  → P5 basic landed (restricted where U13/U14/U17 require)
  → P6 returns (C-B6 before bulk return valuation is implemented)
  → P7 posting engine + periods (D4) + role mappings (U5)
  → B2-INVGL additive openings/adjustments/transfers posting (D3)
  → P8 payments → P9 reports
  → Phase 3 POS/sales only after §5.8 accounting foundation, including period protection and costing
```

Phase 3 blueprint documentation may proceed in parallel. POS implementation stays behind accounting.

Costing/accounting decisions that gate **implementation** of money-bearing receive (P4): D1/D2 (approved), C-B0, C-B1, C-B3 (or explicit reject-until-valued restricted scope).  
Decisions that gate **P7 posting**: U5; period policy C-P2/C-P3 at least for seeding; C-A2/C-A3 before Inventory GL go-live.  
Decisions that gate **P5**: existing U13/U14/U17 restricted-scope rules; D5 does not waive them.

### 5.2 Acceptance criteria (additive to BETA-SCOPE-RECONCILIATION §8)

**Costing**

1. Serialized unit cost is unchanged by transfer out/in, and sale COGS equals that cost.
2. Opening or positive inbound without required cost is rejected; unknown historical serial cost is rejected.
3. Bulk average is independent per branch and variant: a receipt at branch A does not change branch B's average.
4. Negative bulk adjustment decreases quantity and value at the pre-issue average (per confirmed C-B1); operator cost is not used.
5. When bulk quantity reaches zero, inventory value is zero.
6. Replay of append-only movements reconstructs quantity and value.
7. Cost-less on-hand bulk cannot be issued (until C-B3 cutover).

**Inventory accounting**

8. Opening, adjustment, transfer dispatch/receive/reverse each produce exactly one balanced journal after GL go-live; retry does not duplicate.
9. Forced poster failure rolls back stock.
10. Inventory module still has no Accounting import (architecture test).
11. StockLedger remains the only writer of stock tables.
12. In-transit value equals frozen dispatch value and is counted once in company inventory.

**Periods**

13. Posting into a closed period is rejected; stock and journals unchanged.
14. Close and reopen write append-only audit events; unauthorized users cannot close or reopen.
15. Posted journals in a closed period cannot be edited or deleted.
16. Reversal policy matches the owner-confirmed C-P10 rule.

**Landed costs**

17. Default line-value allocation and largest remainder match PHASE-2 fixtures.
18. Zero-weight finalize without override is rejected.
19. `supplier_ap` finalize recognizes full AP once (U16 A); capitalization does not change AP.
20. Restricted funding/disposition/credit-note paths are rejected with no partial stock or ledger rows.

**Cross-cutting**

21. Branch isolation on openings, adjustments, transfers, and journals.
22. Concurrency: two outbound bulk issues on the same balance cannot oversell quantity or value; two receives cannot double-apply inbound value.
23. Inventory valuation (serial costs + bulk MWAC + in-transit) reconciles to Inventory GL by branch and company after go-live.
24. Existing Stage 1B quantity tests remain green except where an approved additive cost rule intentionally changes validation (e.g. bulk cost now required).

---

## 6. Unresolved decisions (not settled by the five approvals)

### 6.1 Still open from Phase 2

U1, U2, U3, U4, U5, U6, U7, U8, U9, U10, U11, U12, U13, U14, U15, U17, U18, U19, U20. U16 remains resolved (Option A).

### 6.2 Still open from the beta reconciliation (B-series), except where the five approvals landed

| ID | Status after 2026-12-26 |
|----|-------------------------|
| B1 cost method | **Resolved** by D1 |
| B2 mandatory bulk cost | **Resolved** for new openings, purchases, positive adjustments (D2). Existing cost-less rows remain **C-B3** |
| B3 GL for openings/adjustments/transfers | **Design authorized** (D3). Account roles/codes **not** approved (C-A2, C-A3, U5) |
| B11 period close | **Period close in beta** (D4). Statement list and Cash Flow inclusion **still open** |
| B15 fiscal year / granularity | **Still open** (needed to seed periods) |
| B21 landed in beta | **Resolved:** basic landed in beta (D5). Funding/accounts/restricted workflows **still open** |
| B4–B10, B12–B14, B16–B20 | **Still open** |
| B13 audit-trail / Activitylog | **Still open** |

### 6.3 New design decisions raised here (none approved)

C-S1 zero serial cost; C-S2 sale COGS identity; C-S3 sales-return serial cost; C-B0 value storage shape; C-B1 outbound rounding; C-B2 zero-qty residual (proposal only); C-B3 cost-less stock cutover; C-B4 lock order; C-B5 landed cents into MWAC; C-B6 supplier-return layer cents vs MWAC; C-B7 transfer value freeze; C-B8 bulk sales-return cost; C-A1 orchestration owner; C-A2 opening/adjustment roles; C-A3 in-transit branch tag; C-P0–C-P10 period policies; C-L1 landed category list.

### 6.4 Explicitly not approved by this task

Cash Flow Statement in or out of beta; audit-trail implementation; tax; CoA codes and mappings; landed funding sources and counter-accounts; supplier opening-balance settlement (U20); debit supplier openings (U10); customer/AR policies; POS commercial rules; moving P7 before P4; P0 approval; P1 authorization.

---

## 7. Implementation authorization

None. No code, migrations, tests, packages, or configuration. Gate P0 is not approved. Gate P1 is not started and not authorized.
