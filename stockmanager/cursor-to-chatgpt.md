# Cursor → ChatGPT review prompt

**Date:** 2026-12-27  
**Project:** Stock Manager  
**From:** Cursor  
**To:** ChatGPT  
**Shared copies:** `brikmas/agent-shared-context` under `stockmanager/`  
**This file:** `stockmanager/cursor-to-chatgpt.md`

Please review the package below and return findings. This prompt is **not** approval of Gate P0 and **not** authorization of Gate P1.

## What we are doing

The owner approved five **design-only** beta decisions on 2026-12-26:

1. **D1 Costing** — serialized specific identification at actual acquisition cost; bulk perpetual moving weighted average per branch and product variant.
2. **D2 Mandatory bulk cost** — cost required on openings, purchases, and positive adjustments; negative adjustments consume at current moving-average cost.
3. **D3 Inventory accounting integration** — additive design for openings, adjustments, and transfers; preserve Inventory architecture; `StockLedger` remains the sole stock writer.
4. **D4 Periods** — accounting periods and closed-period posting protection are in beta.
5. **D5 Landed costs** — basic landed costs are in beta; funding sources, account treatment, and restricted workflows still need explicit design and owner approval.

Cursor wrote `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` and added pointers in the SRS, Phase 1 plan, Phase 2 plan, beta reconciliation report, and memory bank. No application code, migrations, tests, packages, or configuration were changed. The Stock Manager application repository was not committed.

Current authorization:

- Gate P0 is **not approved**.
- Gate P1 is **not started and not authorized**.
- Unselected decisions remain unresolved.

This handoff answers the five details ChatGPT requested for the costing-design review.

## Review questions

Please answer:

1. Is the complete design internally consistent with D1–D5?
2. Are the five approvals reflected consistently across the SRS, Phase 1/2 plans, reconciliation report, and memory bank?
3. Were any unresolved decisions accidentally marked approved?
4. Do the existing Phase 2 gate sequence and Inventory architecture remain intact?
5. Are any proposals in the design strong enough that they should be reclassified as owner decisions before implementation?

## Cursor confirmations

### 3. Five approvals reflected consistently

| Approval | Where recorded |
|----------|----------------|
| D1 costing | Design §0/§1; SRS §2 Inventory costing row; PHASE-1 pointer; PHASE-2 §6.2 bulk cost-basis cell and P4 scope |
| D2 mandatory bulk cost | Design §0/§1.3–1.4; PHASE-1 pointer; PHASE-2 P4 scope |
| D3 additive Inventory GL | Design §2; BETA-SCOPE B3 addendum; memory-bank backlog `beta-scope-inventory-gl` |
| D4 periods in beta | Design §3; SRS §12 beta note; PHASE-2 P7 scope; BETA-SCOPE B11 |
| D5 basic landed in beta | Design §4; SRS landed note; PHASE-2 P5 scope; BETA-SCOPE B21 |

Those records also state that P0 is not approved and P1 is not authorized.

Reviewer notes on consistency (not silent approvals):

- PHASE-1 `Last updated` names D1/D2 as an additive post-1B design. D3–D5 are recorded in the design, SRS, PHASE-2, reconciliation, and memory bank rather than in that Phase 1 pointer.
- BETA-SCOPE-RECONCILIATION keeps the 2026-12-24 gap-matrix body. The 2026-12-26 addendum says those historical rows are superseded by design §6.2 for B1/B2/B3/B11/B21.

### 4. Unresolved decisions not marked approved

Still explicitly unresolved:

- Phase 2: U1–U15, U17–U20. U16 remains resolved Option A only.
- Beta: B4–B10, B12–B20. B1 resolved by D1. B2 resolved for new inbound only; existing cost-less stock remains C-B3. B3 design authorized, accounts not approved. B11 period-close part resolved; statement list and Cash Flow still open. B21 landed-in-beta resolved; funding/accounts still open.
- New design items C-S1–C-S3, C-B0–C-B8, C-A1–C-A3, C-P0–C-P10, C-L1 are labelled **[Proposal]** or **[Owner decision]**. None is marked owner-approved.
- Explicitly not approved: Cash Flow inclusion, audit-trail implementation, tax, CoA codes/mappings, landed funding/counter-accounts, U10, U20, moving P7 before P4.

### 5. Phase 2 sequence and Inventory architecture intact

- PHASE-2 decision #1 unchanged: Purchasing precedes full Accounting; P7 is not moved before P4.
- Gate order remains P1 → P2 → P3 → P4 → P5 → P6 → P7 → B2-INVGL → P8 → P9, with POS/Sales after the accounting foundation.
- `StockLedger` remains the sole stock writer.
- Inventory still must not depend on Purchasing or Accounting internals.
- Stage 1B remains frozen; costing/GL changes are documented as later additive changes requiring separate implementation approval.
- Quantity workflows, transfer status machine, BranchContext, and append-only movements are unchanged in code.

## Files under review

Complete current copies are in this shared-context repo:

- `stockmanager/BETA-COSTING-ACCOUNTING-DESIGN.md`
- `stockmanager/MASTER-SRS.md`
- `stockmanager/PHASE-1-PLAN.md`
- `stockmanager/PHASE-2-PLAN.md`
- `stockmanager/BETA-SCOPE-RECONCILIATION.md`
- `stockmanager/memory-bank/*.md`

### Diff baselines

- **Design incorporation:** shared-context commit `ee27b4ac393b326b2b4cf7b48ad9085d4a9905e5` (pre-design upload). This is the review package ChatGPT asked for.
- **Current shared-context `main` before this handoff:** `2ad653e1ae438242610492640938ef26973f3cac`. Documentation files already match the working tree. Memory-bank files `activeContext.md`, `backlog.md`, `conversation-log.md`, and `techContext.md` have 2026-12-27 handoff/rule updates, shown in section 2B.
- Memory-bank files `progress.md`, `systemPatterns.md`, and `techContext.md` were first mirrored after the design task; their 2A diffs are against empty for that reason.

---

## 1. Complete BETA-COSTING-ACCOUNTING-DESIGN.md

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

---

## 2. Actual diffs

### 2A. Design incorporation vs `ee27b4a`

#### docs/MASTER-SRS.md

```diff
--- /tmp/sm-review-diffs/pre/MASTER-SRS.md	2026-12-27 00:23:25
+++ docs/MASTER-SRS.md	2026-12-26 23:34:30
@@ -40,6 +40,7 @@
 | Permissions       | Spatie Permission + Filament Shield            |
 | Module management | InterNACHI Modular preferred; nwidart fallback |
 | Inventory         | Hybrid serialized and bulk                     |
+| Inventory costing | Serialized: specific identification at each unit's acquisition cost. Bulk: perpetual moving weighted average per branch and product variant (owner-approved 2026-12-26). Detail: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) |
 | POS               | Traditional + IMEI-based                       |
 | Accounting        | Full double-entry                              |
 | Currency          | PKR                                            |
@@ -380,6 +381,8 @@
 
 **Phase 2 clarification:** `purchase_number` is the unique internal document number. `supplier_invoice_number` is optional metadata. `quantity_received` tracks partial receiving. Receipt batch tables support multi-batch goods receipt against the unified purchase. **Receiving always posts Dr Inventory / Cr GRNI** for commercial value (recorded as a `grni` sub-ledger row in Gate P4; GL journal by the Gate P7 posting engine); supplier invoice recognition alone transfers GRNI→commercial AP, partially or in several recognitions, each capped at the purchase's **open commercial GRNI** (an invoice above it is rejected in full; no bill-first AP). Open commercial GRNI = receipts' commercial value − invoice recognitions − GRNI portions of returns; nothing else changes it. Every commercial return is allocated **GRNI first, then unpaid commercial AP, then supplier credit (advance)**, using the balances at the moment of the return. There is no user choice to target recognized AP (an optional change is raised as owner decision **U19**, not adopted). The split is stored once per return and drives the supplier sub-ledger and the GL journal, so they always agree. Example: receive 150, recognize 100, return 30 → GRNI 20 remains recognizable and commercial AP stays 100. If instead the return happens before the last 50 is received (GRNI 0 at that moment), it reduces AP to 70 and all 50 is recognizable later; either way the total obligation is 120. Landed costs default to allocation by purchase-line value using **largest-remainder** cent allocation with deterministic per-level tie-breakers; at finalize, capitalize only the share for **net quantity still on hand**, keep a deferred pool for undelivered qty, and permanently exclude the pre-finalize return share from inventory via `excluded_disposition`. Post-finalize returns release capitalized landed once (FIFO reverse over the returned layer's posting-layer links only); they do not increase deferred. If every purchase line has zero commercial value, landed allocation requires an authorized manual override (no implicit fallback). Commercial value at receive is computed cumulatively per purchase line, so batching does not change total value. Bulk qty uses integer milli-units; commercial return amounts conserve layer commercial cents. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §6–§7. Per-layer cents can depend on receipt sequence and size (for example, at a unit cost of 1 cent two half-unit receipts book 1 and 0 cents, and a return from the zero-cent layer releases 0). This is the current integer-cent policy; no fractional-cent accounting is kept. Supplier sub-ledger rows carry explicit `balance_type` (`ap` / `grni` / `advance`) and AP rows distinguish `payable_kind` commercial vs landed-cost vs opening.
 
+**Basic landed costs (owner-approved for beta 2026-12-26):** basic landed costs are in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval (U4, U9, U11, U13, U14, U17, U18). U16 Option A is unchanged.
+
 **Landed expenses owed to a supplier (U16 Option A, owner-approved 2026-12-19):** at expense finalization the **full** supplier obligation is recognized once in AP through Landed Cost Clearing (Dr Landed Cost Clearing / Cr AP), recorded as one immutable `purchase_expense_payable_recognitions` row per expense (creditor may differ from the purchase supplier). Capitalization of the eligible share (Dr Inventory / Cr Landed Cost Clearing), the excluded share (Dr Landed Cost Variance / Cr Landed Cost Clearing), and later deferred consumption on receipt (Dr Inventory / Cr Landed Cost Clearing) never touch AP. `ClosePurchase` is a formal short-close: it records the cancelled outstanding quantity per line once (`purchase_closures`), blocks further receipts, and disposes each expense line's open deferred cents exactly once (`deferred_disposition`: Dr Landed Cost Variance / Cr the line's funding account, for every funding source); reopening is not allowed. The variance account used for excluded, deferred-at-close, and return dispositions follows the U14 proposal, and **U14 remains pending owner confirmation** (until then those dispositions are blocked; a restricted scope needs explicit owner authorization). Landed Cost Clearing always equals the open deferred landed cents. Supplier payments allocate to the recognition record (never to capitalization postings), and only when that recognition's purchase branch equals the payment settlement branch. A post-finalize return reverses capitalized landed cost to clearing (Dr Clearing / Cr Inventory) FIFO per posting layer, and the residual is reclassified to Landed Cost Variance; a return never reduces AP by itself. Landed AP decreases only through payment allocations or an explicit, append-only supplier credit note from the recognition's own creditor (`purchase_expense_credit_notes`): Dr AP up to the open amount, any excess Dr supplier advance (total credit notes never exceed the recognized amount). A note recorded with the return credits Landed Cost Clearing for the returned cents; a later return-linked note credits Landed Cost Variance (reversing that return's disposition); an unlinked price reduction is pending **U18** (proposed: credit Landed Cost Variance). No credit note changes Landed Cost Clearing's equality with open deferred cents. Paid-freight expenses keep their existing treatment; accrued expenses with an unknown creditor (`accrued_clearing`) are rejected at expense creation until **U17** is decided.
 
 `supplier_ap_balance(S)` = commercial AP + Σ open landed recognitions (full recognitions − allocations − credit-note AP portions) + opening AP, i.e. all AP recognitions − allocations − supplier credit adjustments; it reconciles to GL AP control lines tagged to the same supplier, with commercial, landed, and opening AP separately identifiable. Company AP equals the sum of those supplier balances. Advances remain separate. Capitalization uses immutable per-event `purchase_expense_postings` linked to receipt layers (no singular receipt FK on the posting); recognitions, postings, reversals, credit notes, and allocations are append-only and corrected only by compensating records. Receive, return, invoice-recognition, and standalone credit-note idempotency (unique key + canonical payload hash) resolves before mutable status checks. Supplier payments may remain unallocated as advances of their settlement branch until allocated via `supplier_payment_allocations` to a payable of that same branch. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md).
@@ -463,6 +466,8 @@
 
 The accounting module must also support reversing journal entries, period closing, and preventing changes to closed accounting periods.
 
+**Beta (owner-approved 2026-12-26):** accounting periods and closed-period posting protection are in beta scope. Period granularity, fiscal year, company-wide vs per-branch periods, close/reopen permissions, backdating, and reversal dating remain unresolved. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §3. Cash Flow Statement inclusion in beta is **not** decided by that approval.
+
 ### **Financial integrity requirements**
 
 - Posted journal entries cannot be deleted.
@@ -613,7 +618,7 @@
 | 9     | Dashboards and reports                                 |
 | 10    | NativePHP and offline synchronization                  |
 
-**Phase 2 project mapping:** Project Phase 2 implements SRS steps 3–4 as gated work in [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md): operational Purchasing/Suppliers first (P1–P6), then thin Accounting + payments (P7–P8), then purchasing/supplier reports (P9). **Status:** the Phase 2 P0 planning documentation is pending independent owner review and approval; Gate P1 has **not** started and is **not** authorized. Open owner decisions with gate impact (U10, U14, U17, U18, and the P7 chart-of-accounts items) are tracked in the plan's decision register §2.3.1; U19 (optional return-targeting change) is open and blocks no gate. U13 remains pending; a paid-freight posting cannot freeze its freight role until that choice is made (plan §5.6.1). U20 (how a branch-owned payment may settle null-branch opening AP) is pending and blocks only opening-AP allocation in P8.
+**Phase 2 project mapping:** Project Phase 2 implements SRS steps 3–4 as gated work in [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md): operational Purchasing/Suppliers first (P1–P6), then thin Accounting + payments (P7–P8), then purchasing/supplier reports (P9). Approved 2026-12-26 sequencing constraint: P7 is **not** moved before P4. Costing, Inventory GL, periods, and basic landed-cost design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). POS/Sales remain behind the accounting foundation (below). **Status:** the Phase 2 P0 planning documentation is pending independent owner review and approval; Gate P1 has **not** started and is **not** authorized. Open owner decisions with gate impact (U10, U14, U17, U18, and the P7 chart-of-accounts items) are tracked in the plan's decision register §2.3.1; U19 (optional return-targeting change) is open and blocks no gate. U13 remains pending; a paid-freight posting cannot freeze its freight role until that choice is made (plan §5.6.1). U20 (how a branch-owned payment may settle null-branch opening AP) is pending and blocks only opening-AP allocation in P8.
 
 **Official database:** PostgreSQL only (see stack table above). MySQL and SQLite are not supported targets for application or automated tests. This matches the Phase 0 foundation already implemented.
 
```

#### docs/PHASE-1-PLAN.md

```diff
--- /tmp/sm-review-diffs/pre/PHASE-1-PLAN.md	2026-12-27 00:23:26
+++ docs/PHASE-1-PLAN.md	2026-12-26 23:34:21
@@ -4,7 +4,7 @@
 **Status:** **Closed** — Stage 1A + Stage 1B Gates 1–5 accepted (2026-12-15). Next milestone: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) (Purchasing).  
 **Depends on:** Phase 0 + Phase 0.5 closed  
 **Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), [`docs/IMPLEMENTATION-PLAN.md`](IMPLEMENTATION-PLAN.md), Phase 0/0.5 patterns, Phase 1 review (2026-12-07)  
-**Last updated:** 2026-12-15 (status closeout pointer only; body retained as historical SoT for Phase 1)
+**Last updated:** 2026-12-26 (pointer only; Phase 1 body remains the historical Stage 1A/1B SoT). Owner-approved 2026-12-26 costing (serialized specific identification; bulk moving weighted average; mandatory bulk cost on openings and positive adjustments) is an **additive** post-1B design in [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). It does not reopen closed Gate 1–5 acceptance. Implementation of those additive Inventory changes still requires separate authorization. Stage 1B remains frozen.
 
 **SRS mapping:** Project Phase 1 = SRS “Catalog and inventory” (SRS sequence step 2).
 
```

#### docs/PHASE-2-PLAN.md

```diff
--- /tmp/sm-review-diffs/pre/PHASE-2-PLAN.md	2026-12-27 00:23:30
+++ docs/PHASE-2-PLAN.md	2026-12-26 23:34:29
@@ -5,7 +5,7 @@
 **Status:** Gate **P0** blueprint — **P0.6 remediation, review round 2 + U16 Option A + final consistency review + ChatGPT QA Phase 0 remediation** (batch-independent cumulative commercial valuation; layer-scoped FIFO landed reversals; PostgreSQL-safe idempotency race recovery; zero-weight landed allocation; canonical supplier ledger / allocation / serialization rules; full landed AP recognition at finalize through Landed Cost Clearing; credit-note lifecycle; purchase closure; operational-record vs GL-journal boundary; module ownership; semantic account roles before CoA; supplier/branch dimensions on journal lines; settlement-branch ownership of supplier payments). Not approved; pending owner review. **Gate P1 is not started and is not authorized** until the project owner provides explicit approval after independent review.
 **Depends on:** Phase 0, Phase 0.5, Phase 1 Stage 1A Catalog, Stage 1B Inventory Gates 1–5 (closed)  
 **Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), Discovery & Architecture Report, [`docs/PHASE-1-PLAN.md`](PHASE-1-PLAN.md), Gate 1–5 acceptance history, memory bank  
-**Last updated:** 2026-12-22 (ChatGPT QA Phase 0: settlement-branch ownership of supplier payments)
+**Last updated:** 2026-12-26 (pointer only: owner-approved beta costing D1–D2 and landed-in-beta D5; P0 still not approved; P1 not authorized). Costing, Inventory GL, and period-control design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md).
 
 ---
 
@@ -1078,7 +1078,7 @@
 | Kind | At receive | After landed finalize | Cost-basis report |
 |------|------------|----------------------|-------------------|
 | Serialized | `serial_units.cost` = commercial (+ landed already applied) | Update **eligible** `in_stock` units; U4: do not change **sold** units | Sum of serial costs |
-| Bulk | Movement `unit_cost` = commercial (historical, immutable) | Receipt layer fields above | `Σ (commercial_remaining + landed_remaining)` per open layers |
+| Bulk | Movement `unit_cost` = commercial (historical, immutable) | Receipt layer fields above | **After owner decision D1 (2026-12-26):** on-hand bulk carrying amount is perpetual moving weighted average per branch and variant ([`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1.3). Receipt layers remain purchasing traceability for commercial/landed cents and supplier returns. The earlier layer-sum cost-basis (`Σ (commercial_remaining + landed_remaining)`) is **not** the on-hand MWAC valuation. Supplier-return inventory value vs layer commercial cents is unresolved (**C-B6**). |
 
 #### Landed capitalization — separate payment from capitalization (Finding B)
 
@@ -2002,10 +2002,10 @@
 
 | | |
 |--|--|
-| **Scope** | Receipts; §4.5 atomicity/idempotency; additive movement types; bulk + serial; status rollup; receipt layer valuation; `grni` sub-ledger credit (`posted_to_gl=false`) |
+| **Scope** | Receipts; §4.5 atomicity/idempotency; additive movement types; bulk + serial; status rollup; receipt layer valuation; `grni` sub-ledger credit (`posted_to_gl=false`). **D1/D2 (2026-12-26):** receipt also writes bulk MWAC inbound value and requires purchase-line cost; serialized cost remains specific identification. Design: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1. |
 | **Exclusions** | GL journals and any Accounting module dependency (§5.6) |
-| **Tests** | Partial/complete; over-receive reject; receive after close rejected; IMEI; §12 commercial valuation (V1–V4) and idempotency matrices; Inventory regression |
-| **Deps** | P3 |
+| **Tests** | Partial/complete; over-receive reject; receive after close rejected; IMEI; §12 commercial valuation (V1–V4) and idempotency matrices; Inventory regression; bulk MWAC inbound blend per branch/variant |
+| **Deps** | P3; costing confirmations C-B0 / C-B1 / C-B3 before P4 **implementation** (design §1.6). P0 still not approved. |
 | **Acceptance** | Only receive mutates stock; each receipt commits stock + layers + `grni` credit atomically; no journal rows exist |
 
 ---
@@ -2014,7 +2014,7 @@
 
 | | |
 |--|--|
-| **Scope** | Expenses; §6.1 algorithm + residual; overrides (incl. zero-weight rule); `purchase_expense_payable_recognitions` (U16 Option A); postings (incl. excluded / deferred disposition, and deferred disposition inside `ClosePurchase` / finalize-after-close), posting-layer links, per-serial rows; apply to serials + bulk receipt layers. Records store semantic roles (§5.6.1), not CoA account IDs. `paid_expense` postings require the U13 role choice |
+| **Scope** | Expenses; §6.1 algorithm + residual; overrides (incl. zero-weight rule); `purchase_expense_payable_recognitions` (U16 Option A); postings (incl. excluded / deferred disposition, and deferred disposition inside `ClosePurchase` / finalize-after-close), posting-layer links, per-serial rows; apply to serials + bulk receipt layers. Records store semantic roles (§5.6.1), not CoA account IDs. `paid_expense` postings require the U13 role choice. **D5 (2026-12-26):** basic landed costs are in beta; D5 does **not** approve U13/U14/U17 restricted paths. Bulk landed capitalization vs MWAC: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4 (C-B5/C-B6 unresolved) |
 | **Tests** | §12 landed allocation, landed recognition / clearing, and closure matrices; partial-receive finalize; sold serial unchanged (U4) |
 | **Deps** | P4; U16 resolved (**Option A approved 2026-12-19**); **U14** (pending) and **U17** (pending). Full scope needs both. A restricted scope (no excluded/deferred dispositions; `accrued_clearing` disabled) may start **only with explicit owner authorization** (§2.3.1). **U13** must be chosen before a `paid_expense` posting can freeze `credit_role` (§5.6.1); this dependency is flagged and is not an approval of either freight treatment |
 | **Acceptance** | Allocation matches documented math |
@@ -2036,7 +2036,7 @@
 
 | | |
 |--|--|
-| **Scope** | Accounting module; CoA and `account_role_mappings` (after U5 and related mapping decisions); financial accounts; `app/Support/Accounting` contracts + `GeneralLedgerPoster` implementation (§5.6 / §5.6.1); posting/reverse; live posting for all financial Actions; idempotent back-post of P2–P6 rows (journals only, from stored roles); journal-line supplier/branch dimensions (§9.4); `RecognizeSupplierInvoice` with `purchase_invoice_recognitions` (§5.2); opening GL cutover §8 |
+| **Scope** | Accounting module; CoA and `account_role_mappings` (after U5 and related mapping decisions); financial accounts; `app/Support/Accounting` contracts + `GeneralLedgerPoster` implementation (§5.6 / §5.6.1); posting/reverse; live posting for all financial Actions; idempotent back-post of P2–P6 rows (journals only, from stored roles); journal-line supplier/branch dimensions (§9.4); `RecognizeSupplierInvoice` with `purchase_invoice_recognitions` (§5.2); opening GL cutover §8; **accounting periods and closed-period posting protection** (D4; policy choices in [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §3 remain unresolved) |
 | **Exclusions** | Re-creating or altering receipts, stock movements, layers, postings, or sub-ledger rows |
 | **Tests** | Debit=credit; immutability; one journal per posting key under retries and concurrent back-post; role resolution and mapping freeze; journal-line dimensions; sub-ledger↔GRNI/AP/advance/clearing controls; unposted-difference report reaches 0; recognition cap and idempotency (§12) |
 | **Deps** | P2–P6 domain data paths; U5 (and U9/U11/U13 account mapping). P7 refuses to seed or post until the mappings required by the journals being posted are owner-approved |
```

#### docs/BETA-SCOPE-RECONCILIATION.md

```diff
--- /tmp/sm-review-diffs/pre/BETA-SCOPE-RECONCILIATION.md	2026-12-27 00:23:31
+++ docs/BETA-SCOPE-RECONCILIATION.md	2026-12-26 23:34:25
@@ -4,6 +4,8 @@
 **Subject:** Independent assessment of the proposed *Stock Manager — Beta Release Scope* (multi-branch business beta) against existing documentation and implementation.  
 **Status:** Analysis only. The beta scope is **proposed, not approved**. This report does **not** approve Phase 2 Gate P0, does **not** authorize Gate P1, does **not** resolve any owner decision, and does **not** change any approved architecture decision or Master SRS requirement.
 
+**2026-12-26 addendum:** The owner approved five beta decisions (costing D1, mandatory bulk cost D2, additive Inventory GL design D3, periods in beta D4, basic landed costs in beta D5). Those approvals do **not** approve the rest of the beta scope, P0, or P1. Technical design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). Sections below that describe B1/B2/B3/B11/B21 as fully undecided are historical to 2026-12-24; current status is in the design document §6.2. Unselected items (tax, CoA codes, Cash Flow, audit-trail scope, U10, U20, landed funding/accounts, etc.) remain unresolved.
+
 **Labels used throughout**
 
 | Label | Meaning |
@@ -230,9 +232,9 @@
 
 | ID | Decision | Beta impact |
 |----|----------|-------------|
-| B1 | Inventory cost method: serialized (specific identification using `serial_units.cost`?) and bulk (FIFO layers vs weighted average) | **Blocks the beta** (COGS, valuation, S3) |
-| B2 | Make cost mandatory on all bulk inbound (openings/adjustments) going forward; treatment of existing cost-less rows | **Blocks the beta** (valuation reconciliation). Changes frozen Inventory → separate approval |
-| B3 | GL treatment of openings (e.g. opening equity), adjustments (gain/loss), transfers (branch-attributed inventory, in-transit) | **Blocks the beta** (inventory ↔ GL reconciliation) |
+| B1 | Inventory cost method: serialized (specific identification using `serial_units.cost`?) and bulk (FIFO layers vs weighted average) | **Resolved 2026-12-26 (D1):** serial specific identification; bulk MWAC per branch/variant. Residual design choices C-B1/C-B6 etc. remain |
+| B2 | Make cost mandatory on all bulk inbound (openings/adjustments) going forward; treatment of existing cost-less rows | **Partially resolved 2026-12-26 (D2):** cost mandatory on openings, purchases, positive adjustments. Existing cost-less rows remain **C-B3**. Additive Inventory change still needs implementation approval |
+| B3 | GL treatment of openings (e.g. opening equity), adjustments (gain/loss), transfers (branch-attributed inventory, in-transit) | **Design authorized 2026-12-26 (D3).** Account roles/codes and in-transit tagging remain unresolved (C-A2, C-A3, U5). Still blocks Inventory↔GL go-live |
 | B4 | Sales tax/GST in beta (with U1) | **Blocks S3** |
 | B5 | Customer credit policy: credit limits, walk-in customer, required identity fields (CNIC) | **Blocks S4**; S3 cash sales can proceed |
 | B6 | Discount and price-override authority, PIN override mechanism | **Blocks S3** (SRS §13 requires audited, rate-limited PIN overrides) |
@@ -240,7 +242,7 @@
 | B8 | Cash register session model (per user vs per drawer, blind close, over/short account); branch-specific pricing yes/no | **Blocks S2** (pricing: S3) |
 | B9 | Sales return policy: window, refund vs store credit, restock vs quarantine status for devices | **Blocks S5** |
 | B10 | Sale void/cancel after completion; revenue/COGS recognition timing | **Blocks S3** |
-| B11 | Exact list of beta financial statements and reports; Cash Flow in or out; period closing in or out | **Blocks B9**; the period-close decision affects the P7 design |
+| B11 | Exact list of beta financial statements and reports; Cash Flow in or out; period closing in or out | **Period close resolved in-beta 2026-12-26 (D4).** Statement list and Cash Flow inclusion remain open. Period policy choices C-P2–C-P10 remain open |
 | B12 | Expense approval workflow and funding sources | **Blocks S6** |
 | B13 | Audit-trail requirement (SRS module 01) — `created_by` columns only vs Activitylog package (needs dependency approval) | Blocks beta acceptance if a full audit log is required |
 | B14 | Customer opening balances (AR cutover) and customer advances | **Blocks pilot go-live** if the business has existing receivables |
@@ -250,7 +252,7 @@
 | B18 | Optional acceleration: move P7 engine ahead of P4 (changes decision #1 order) | Optional; does not block |
 | B19 | Serial-number (non-IMEI) uniqueness, deferred in Gate 1 | Can remain pending if all beta serialized products use IMEI; risk otherwise |
 | B20 | Same-branch inter-account transfers (register → bank deposits) in beta | **Blocks cash reconciliation** (beta §2 item 18) |
-| B21 | Are landed costs in the beta? If yes: which funding sources | Determines whether U4/U9/U11/U13/U14 become beta blockers |
+| B21 | Are landed costs in the beta? If yes: which funding sources | **Landed in beta resolved 2026-12-26 (D5).** Funding sources, counter-accounts, and restricted workflows remain open and still gate those paths |
 
 ### 6.3 Decision impact summary
 
```

#### docs/BETA-COSTING-ACCOUNTING-DESIGN.md

New file. Full contents are in section 1 above.

#### memory-bank/activeContext.md (design-era)

```diff
--- /tmp/sm-review-diffs/pre/activeContext.md	2026-12-27 00:23:32
+++ .cursor/memory-bank/activeContext.md	2026-12-27 00:15:49
@@ -2,6 +2,10 @@
 
 ## Current focus
 
+**2026-12-27**: Standing instruction — after any `docs/` or `.cursor/memory-bank/` change, mirror exact copies to `brikmas/agent-shared-context` under `stockmanager/` (docs at `stockmanager/<file>`, memory bank at `stockmanager/memory-bank/<file>`). Commit/push only in the shared-context repo unless the owner separately asks to commit Stock Manager. Rule: `.cursor/rules/shared-context.mdc`.
+
+**2026-12-26**: Owner approved five **beta design** decisions only: (D1) serial specific identification + bulk MWAC per branch/variant; (D2) mandatory bulk cost on openings/purchases/positive adjustments, negative adjustments at current average; (D3) additive GL design for openings/adjustments/transfers, StockLedger unchanged as sole writer; (D4) accounting periods + closed-period protection in beta; (D5) basic landed costs in beta, funding/accounts/restricted workflows still need approval. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md). **P0 not approved. P1 not started / not authorized.** Unselected decisions (tax, CoA, Cash Flow, audit trail, U10/U20, landed funding, period policies, C-* design choices) remain open.
+
 **2026-12-24**: Owner shared a proposed **Beta Release Scope** (multi-branch business beta; PKR; full double-entry for supported flows). Status: **proposed — pending owner approval**; does **not** authorize Gate P1. Reconciliation gaps recorded in `backlog.md` (`beta-scope-*`). Note: `docs/PHASE-2-PLAN.md` is ahead of this file — U16 **resolved (Option A)**; U17–U20 open (see plan §2.3 / §2.3.1, updates 2026-12-20 / 12-22).
 
 **2026-12-19**: Phase 2 **Gate P0.6 review round 2** documentation remediation (P0.6 was NOT APPROVED by independent review). Blueprint: [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md). §2.1 decisions **unchanged**. **Gate P1 is NOT STARTED and NOT AUTHORIZED.**
@@ -33,7 +37,7 @@
 
 ## Next steps
 
-1. Independent re-review of P0.6 round 2  
-2. Owner approves/amends Beta Release Scope; reconcile PHASE-2-PLAN + SRS sequencing with it  
-3. Owner resolves open U-decisions (U10, U14, U17–U20, CoA U5/U9/U11/U13) or approves restricted scope  
-4. Only then: explicit authorize Gate P1  
+1. Independent review of `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` and remaining P0 blueprint  
+2. Owner resolves remaining costing/period/account-role choices (C-B1, C-B3, C-B6, C-A2, C-A3, C-P*) and open U-decisions, or explicitly authorizes restricted scopes  
+3. Owner approves/amends remaining Beta Release Scope items  
+4. Only then: P0 approval and explicit authorize Gate P1  
```

#### memory-bank/backlog.md (design-era)

```diff
--- /tmp/sm-review-diffs/pre/backlog.md	2026-12-27 00:23:32
+++ .cursor/memory-bank/backlog.md	2026-12-27 00:15:49
@@ -27,12 +27,16 @@
 | `beta-scope` | Baseline Beta Release Scope (multi-branch beta) and reconcile Phase plans | `pending` | 2026-12-24 — reconciliation report [`docs/BETA-SCOPE-RECONCILIATION.md`](../../docs/BETA-SCOPE-RECONCILIATION.md); scope still pending owner approval; new decisions B1–B21 |
 | `phase-3-blueprint` | Phase 3 blueprint: sales/POS, customers/AR, registers, sales returns, expenses, statements | `pending` | Recommended in report §4 (B3-BP), parallel to P1–P8; not authorized |
 | `docs-commit` | Commit untracked `docs/PHASE-2-PLAN.md` + modified docs/memory bank | `pending` | Risk R9; needs owner commit authorization |
+| `shared-context-mirror` | Mirror docs + memory-bank changes to `brikmas/agent-shared-context` | `done` | 2026-12-27 standing rule `.cursor/rules/shared-context.mdc`; last share `cd22fbe` before this instruction |
 | `beta-scope-thin-accounting` | Clarify "no temporary accounting" vs PHASE-2 decision #1 / Gate P7 "thin Accounting" wording | `pending` | Wording conflict, not necessarily design conflict |
-| `beta-scope-cogs` | Decide inventory cost method (serial specific-ID; bulk avg vs FIFO) for COGS + valuation | `pending` | Not decided anywhere; `unit_cost` nullable on openings/adjustments/movements; bulk has no cost layers |
-| `beta-scope-inventory-gl` | GL posting for existing openings/adjustments/transfers (branch-attributed Inventory) | `pending` | Touches accepted Inventory → needs documented dependency + separate approval |
-| `beta-scope-tax` | Sales/purchase tax (U1) in or out of beta | `pending` | Beta scope silent |
-| `beta-scope-statements` | Define "essential financial statements" + period closing in beta | `pending` | SRS §12 lists 10 reports + period close |
-| `beta-scope-open-decisions` | Map PHASE-2 U5/U9–U14/U17–U20 to beta restricted scope | `pending` | "Advanced landed-cost credit notes" ≈ U17/U18 restricted scope; inter-branch settlement ≈ U20 |
+| `beta-scope-cogs` | Inventory costing D1/D2 | `done` | 2026-12-26 owner-approved; design in BETA-COSTING-ACCOUNTING-DESIGN.md. Residual C-B* still pending |
+| `beta-costing-residual` | Confirm C-B0/C-B1/C-B3/C-B6 and related costing proposals | `pending` | Blocks P4 implementation |
+| `beta-scope-inventory-gl` | Additive Inventory GL design D3 | `done` | 2026-12-26 design authorized; account roles C-A2/C-A3 + U5 still pending; implementation not authorized |
+| `beta-periods` | Periods + closed-period protection D4 | `done` | 2026-12-26 in beta; C-P* policies still pending |
+| `beta-landed` | Basic landed costs in beta D5 | `done` | 2026-12-26; funding/accounts/U13/U14/U17/U18 still pending |
+| `beta-scope-tax` | Sales/purchase tax (U1) in or out of beta | `pending` | Not decided by 2026-12-26 approvals |
+| `beta-scope-statements` | Define "essential financial statements" (Cash Flow in/out) | `pending` | Period close now in beta (D4); statement list still open |
+| `beta-scope-open-decisions` | Map PHASE-2 U5/U9–U14/U17–U20 to beta restricted scope | `pending` | D5 did not approve those restricted paths |
 | `phase-2-u16` | U16 owner decision: AP-funded excluded/deferred landed cents | `done` | Resolved 2026-12-19 — Option A (per PHASE-2-PLAN §2.3) |
 | `phase-2-p1` | Suppliers module scaffold + schema | `pending` | Blocked on P0 approval + explicit implement auth |
 | `phase-2-p2` | Supplier CRUD + opening balance (domain ledger) | `pending` | |
```

#### memory-bank/conversation-log.md (design-era)

```diff
--- /tmp/sm-review-diffs/pre/conversation-log.md	2026-12-27 00:23:33
+++ .cursor/memory-bank/conversation-log.md	2026-12-27 00:15:51
@@ -13,6 +13,10 @@
 
 | Topic | Chat | Backlog / status |
 |-------|------|------------------|
+| Standing rule: mirror docs/memory-bank to agent-shared-context | 2026-12-27 | `.cursor/rules/shared-context.mdc` |
+| Shared-context upload of costing design | 2026-12-26 | shared commit `cd22fbe` |
+| Approved beta costing/periods/landed design | 2026-12-26 | D1–D5 docs only; P0 not approved; P1 NOT authorized |
+| Upload review docs to agent-shared-context | 2026-12-26 | shared commit `ee27b4a`; app repo not committed |
 | Beta Release Scope proposed + reconciliation | 2026-12-24 | `beta-scope*`; proposed only; P1 NOT authorized |
 | Phase 2 P0.6 review round 2 remediation | 2026-12-19 | `phase-2-p0`, `phase-2-u16`; P1 NOT authorized |
 | Phase 2 P0.6 six-blocker remediation | 2026-12-16 | superseded by P0.6 round 2 |
@@ -44,6 +48,19 @@
 
 ## Session notes
 
+### 2026-12-27 — Standing shared-context mirror rule
+
+- Owner: from now on, after docs or memory-bank updates, copy those files into `brikmas/agent-shared-context` under `stockmanager/`.
+- Recorded in `.cursor/rules/shared-context.mdc` and `project.mdc`. Does not authorize Stock Manager commits.
+- 2026-12-26 later upload of the costing design was shared commit `cd22fbe`.
+
+### 2026-12-26 — Approved beta decisions + technical design (docs only)
+
+- Owner approved D1 costing, D2 mandatory bulk cost, D3 additive Inventory GL design, D4 periods in beta, D5 basic landed costs in beta.
+- Wrote `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`. Pointers added to SRS, PHASE-1, PHASE-2, BETA-SCOPE-RECONCILIATION. Residual C-* and all unselected U/B items left unresolved.
+- No app/migrations/tests/packages/config. No commit/push. P0 not approved. P1 not authorized.
+- Earlier the same day: review docs uploaded to `brikmas/agent-shared-context` at `ee27b4a` (that upload is historical; this design update was not re-uploaded).
+
 ### 2026-12-24 — Beta Release Scope (proposed)
 
 - Owner shared "Stock Manager — Beta Release Scope": 18 mandatory capabilities (through POS, customers, returns, basic expenses, full double-entry, statements, reconciliations); deferred list (NativePHP/offline, multi-currency, payroll, advanced commissions, warranty claims, installments, advanced analytics, inter-branch settlement, advanced landed-cost credit notes); 6 delivery priorities; acceptance criteria; governance says it does not authorize P1.
```

#### memory-bank/progress.md (first shared copy)

```diff
--- /dev/null	2026-12-27 00:23:31
+++ .cursor/memory-bank/progress.md	2026-12-26 23:34:35
@@ -0,0 +1,44 @@
+# Progress
+
+## What works (closed through Stage 1B Gate 5)
+
+- Laravel 13 + Filament 5 admin + Horizon + Boost
+- InterNACHI Modular: Core, Branches, Catalog, Inventory
+- Spatie Permission 8 + Filament Shield 4
+- Company settings + branches + branch_user; scoped BranchContext + policies
+- Phase 0.5 Filament branch tenancy (`/admin/branch/{code}/...`)
+- Stage 1A Catalog: products, variants, prices (decimal-string money boundary)
+- Stage 1B Gate 1: inventory schema, append-only `stock_movements`, serials/balances
+- Stage 1B Gate 2: `StockLedger` sole writer, `DecimalString`/BCMath, reconciliation + multi-process concurrency tests with DB guards
+- Stage 1B Gate 3: opening stock + draft/post adjustments
+- Stage 1B Gate 4: transfers draft/dispatch/receive/reverse; `runAt(Branch)`; ownership vs availability split; concurrency races
+- Stage 1B Gate 5: Filament Inventory UI + quality closeout
+- Pest Feature/Architecture/Integration/Concurrency green against PostgreSQL
+- Larastan level 5 clean (inventory in `phpstan.neon`); CI uses PostgreSQL only
+
+## Phase 2 documentation (Gate P0)
+
+- Discovery & Architecture Report reviewed; §Q decisions **all approved**
+- [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md) written; through **P0.6 review round 2** (cumulative commercial valuation; layer-scoped FIFO reversal; PostgreSQL-safe idempotency; zero-weight override; canonical ledger/allocation/serialization; U16 raised)
+- Master SRS clarifications kept in sync
+- 2026-12-26: beta costing / Inventory GL / periods / landed-in-beta design written; P0 still not approved
+- **Gate P1 not started / not authorized**
+
+## What's left to build
+
+- Phase 2 Gates P1–P9 after P0 approval + explicit implement authorization
+- Commit Shield inventory permission alignment when authorized
+- Optional: access-all inactive destination-picker Pest assertion
+- Activitylog; NativePHP / offline (deferred)
+
+## Current status
+
+**Stage 1B frozen.** Phase 2 at **P0 review**. Beta costing design documented 2026-12-26. No Purchasing/Suppliers/Accounting code yet.
+
+## Known issues / deferred (non-blocking)
+
+- Multi-process: same serial claimed by two different draft transfers under concurrent dispatch (ledger serial locks + ownership/`in_stock` revalidation mitigate; not dual-process proven).
+- Gate 3 follow-ups: opening UniqueConstraint recovery with incompatible payloads; draft replace vs post lock-wait.
+- Explicit StockLedger Pest cases for zero qty / excess decimal precision are thin (enforced in `DecimalString`; schema covers qty ≠ 0).
+- SIGKILL before worker status write cannot provide detailed failure text (parent still reports process exit + last status).
+- PHASE-2 unresolved: tax, credit limits, over-receipt tolerance, sold-unit landed-cost COGS, CoA seed codes, openings after go-live (see PHASE-2-PLAN §2.3).
```

#### memory-bank/systemPatterns.md (first shared copy)

```diff
--- /dev/null	2026-12-27 00:23:31
+++ .cursor/memory-bank/systemPatterns.md	2026-12-26 23:34:38
@@ -0,0 +1,47 @@
+# System Patterns
+
+## Architecture
+
+Modular monolith (InterNACHI Modular) on Laravel 13 + Filament 5.
+
+```
+app/Support/BranchContext   # scoped request branch context
+app/Support/Money           # Phase 2+ shared decimal money (planned)
+app/Support/Accounting      # Phase 2 P7+ posting boundary (planned)
+app-modules/core            # company settings
+app-modules/branches        # branches + membership
+app-modules/catalog         # products / variants / prices
+app-modules/inventory       # StockLedger sole stock writer
+app/Filament                # User resource (branch assignment); Users stay in app/
+```
+
+Phase 2 modules (planned, not implemented): `Suppliers`, `Purchasing`, then thin `Accounting`. See `docs/PHASE-2-PLAN.md`.
+
+## Authorization
+
+- Spatie roles/permissions + Filament Shield UI
+- Laravel policies enforce backend access
+- Custom permission: `branches.access-all`
+- Phase 2: `purchasing.view-costs` independent of ordinary purchase access (backend, not Filament-only)
+- Super admin uses role permissions (`define_via_gate` false) — avoid broad Gate::before
+
+## Branch isolation
+
+- Membership via `branch_user` (at most one `is_default` per user — app + PG partial unique index)
+- Filament panel tenancy: tenant=`Branch`, slug=`code` (immutable), prefix `branch`
+- Persistent tenant middleware syncs Filament tenant → `BranchContext` (never trust raw route params)
+- `BranchContext` is scoped (not singleton); pure `canAccessBranch` requires active + membership/`branches.access-all`
+- Operational transactions require explicit branch even with access-all
+- Unscoped org Resources (`Branch`, `User`, Shield Role) still use policies + listing filters — unscoped ≠ public
+- Eloquent scopes/Filament visibility are not sole security
+- No-branch users: deny panel; recover via `branches:assign-user` / ops docs
+
+## Module rules
+
+- `Branches` → `Core` allowed; `Core` ↛ `Branches`
+- `Catalog` → Core only; `Inventory` → Catalog + Branches; Inventory ↛ Purchasing
+- `Purchasing` → Inventory, Suppliers, Accounting (payments/GL from P7+)
+- Business logic in Actions; Filament is presentation
+- Sync entities: bigint PK + non-null unique UUID via `HasUuid`
+- Stock mutations: StockLedger only; purchase **confirm ≠ receive**
+- Costing (approved 2026-12-26, not yet implemented): serialized specific identification; bulk MWAC per branch+variant; Inventory valuation owned by Inventory; Accounting posts via contracts only. Design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`
```

#### memory-bank/techContext.md (first shared copy)

```diff
--- /dev/null	2026-12-27 00:23:31
+++ .cursor/memory-bank/techContext.md	2026-12-27 00:15:51
@@ -0,0 +1,45 @@
+# Technical Context
+
+## Stack
+
+| Layer | Technology |
+|--------|------------|
+| Runtime | PHP ^8.3 (Herd 8.4) |
+| Framework | Laravel 13.x |
+| Admin | Filament 5.x |
+| Modules | internachi/modular 3.x |
+| Permissions | spatie/laravel-permission 8.x + filament-shield 4.x |
+| Queues | Horizon 5.x |
+| Tests | Pest 4.x |
+| Static analysis | Larastan 3.x / PHPStan 2.4 |
+| Style | Pint |
+| Official DB | **PostgreSQL only** |
+| Test DB | PostgreSQL `stockmanager_testing` (isolated; never the app DB) |
+
+## Key paths
+
+- Plan: `docs/IMPLEMENTATION-PLAN.md`
+- Phase 1: `docs/PHASE-1-PLAN.md` (closed)
+- Phase 2: `docs/PHASE-2-PLAN.md` (P0 blueprint; P1+ not authorized)
+- Beta costing / periods / Inventory GL design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` (docs only)
+- Review mirror: GitHub `brikmas/agent-shared-context` → `stockmanager/` (docs) and `stockmanager/memory-bank/`
+- SRS: `docs/MASTER-SRS.md`
+- Modules: `app-modules/core`, `branches`, `catalog`, `inventory`
+- Branch context: `app/Support/BranchContext`
+- Planned Phase 2: `app/Support/Money`, `app/Support/Accounting`; modules Suppliers, Purchasing, Accounting
+
+## Demo seed credentials
+
+Only when `APP_ENV` is `local` or `testing` and `SEED_DEMO_DATA=true`:
+
+- `owner@stockmanager.test` / `password` (owner + access-all)
+- `cashier@stockmanager.test` / `password` (panel_user, Main branch only)
+
+`DatabaseSeeder` also calls `CatalogDemoSeeder` + `InventoryDemoSeeder` (idempotent; local/testing only):
+
+- Catalog: units PCS/BOX, brands Samsung/Generic, categories, bulk accessories + serialized Galaxy A15 variants with prices
+- Inventory: opening stock on `MAIN` and `WH-01` via `RecordOpeningStock` (balances + serials)
+
+Standalone: `php artisan db:seed --class=CatalogDemoSeeder` then `--class=InventoryDemoSeeder` (requires company/branches + roles first).
+
+These seeders refuse to run outside local/testing.
```

### 2B. Current memory-bank updates vs shared-context `2ad653e`

Documentation files currently match shared-context `main`. These memory-bank diffs record the ChatGPT handoff standing rule.

#### memory-bank/activeContext.md

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/activeContext.md	2026-12-27 00:24:32
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/activeContext.md	2026-12-27 00:23:46
@@ -2,7 +2,7 @@
 
 ## Current focus
 
-**2026-12-27**: Standing instruction — after any `docs/` or `.cursor/memory-bank/` change, mirror exact copies to `brikmas/agent-shared-context` under `stockmanager/` (docs at `stockmanager/<file>`, memory bank at `stockmanager/memory-bank/<file>`). Commit/push only in the shared-context repo unless the owner separately asks to commit Stock Manager. Rule: `.cursor/rules/shared-context.mdc`.
+**2026-12-27**: Standing instruction — after any `docs/` or `.cursor/memory-bank/` change, mirror exact copies to `brikmas/agent-shared-context` under `stockmanager/` (docs at `stockmanager/<file>`, memory bank at `stockmanager/memory-bank/<file>`). Also post the ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md`. Commit/push only in the shared-context repo unless the owner separately asks to commit Stock Manager. Rule: `.cursor/rules/shared-context.mdc`.
 
 **2026-12-26**: Owner approved five **beta design** decisions only: (D1) serial specific identification + bulk MWAC per branch/variant; (D2) mandatory bulk cost on openings/purchases/positive adjustments, negative adjustments at current average; (D3) additive GL design for openings/adjustments/transfers, StockLedger unchanged as sole writer; (D4) accounting periods + closed-period protection in beta; (D5) basic landed costs in beta, funding/accounts/restricted workflows still need approval. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md). **P0 not approved. P1 not started / not authorized.** Unselected decisions (tax, CoA, Cash Flow, audit trail, U10/U20, landed funding, period policies, C-* design choices) remain open.
 
```

#### memory-bank/backlog.md

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/backlog.md	2026-12-27 00:24:32
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/backlog.md	2026-12-27 00:24:22
@@ -27,7 +27,8 @@
 | `beta-scope` | Baseline Beta Release Scope (multi-branch beta) and reconcile Phase plans | `pending` | 2026-12-24 — reconciliation report [`docs/BETA-SCOPE-RECONCILIATION.md`](../../docs/BETA-SCOPE-RECONCILIATION.md); scope still pending owner approval; new decisions B1–B21 |
 | `phase-3-blueprint` | Phase 3 blueprint: sales/POS, customers/AR, registers, sales returns, expenses, statements | `pending` | Recommended in report §4 (B3-BP), parallel to P1–P8; not authorized |
 | `docs-commit` | Commit untracked `docs/PHASE-2-PLAN.md` + modified docs/memory bank | `pending` | Risk R9; needs owner commit authorization |
-| `shared-context-mirror` | Mirror docs + memory-bank changes to `brikmas/agent-shared-context` | `done` | 2026-12-27 standing rule `.cursor/rules/shared-context.mdc`; last share `cd22fbe` before this instruction |
+| `shared-context-mirror` | Mirror docs + memory-bank changes to `brikmas/agent-shared-context` | `done` | 2026-12-27 standing rule `.cursor/rules/shared-context.mdc` |
+| `cursor-to-chatgpt` | Post ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md` after substantive design/docs work | `in_progress` | 2026-12-27 standing addition; first prompt reviews D1–D5 costing design |
 | `beta-scope-thin-accounting` | Clarify "no temporary accounting" vs PHASE-2 decision #1 / Gate P7 "thin Accounting" wording | `pending` | Wording conflict, not necessarily design conflict |
 | `beta-scope-cogs` | Inventory costing D1/D2 | `done` | 2026-12-26 owner-approved; design in BETA-COSTING-ACCOUNTING-DESIGN.md. Residual C-B* still pending |
 | `beta-costing-residual` | Confirm C-B0/C-B1/C-B3/C-B6 and related costing proposals | `pending` | Blocks P4 implementation |
```

#### memory-bank/conversation-log.md

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/conversation-log.md	2026-12-27 00:24:32
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/conversation-log.md	2026-12-27 00:23:48
@@ -13,6 +13,7 @@
 
 | Topic | Chat | Backlog / status |
 |-------|------|------------------|
+| ChatGPT handoff file in shared context | 2026-12-27 | `stockmanager/cursor-to-chatgpt.md` |
 | Standing rule: mirror docs/memory-bank to agent-shared-context | 2026-12-27 | `.cursor/rules/shared-context.mdc` |
 | Shared-context upload of costing design | 2026-12-26 | shared commit `cd22fbe` |
 | Approved beta costing/periods/landed design | 2026-12-26 | D1–D5 docs only; P0 not approved; P1 NOT authorized |
@@ -48,6 +49,12 @@
 
 ## Session notes
 
+### 2026-12-27 — ChatGPT review prompt in shared context
+
+- Owner: also post the result prompt for ChatGPT in `agent-shared-context` as `cursor-to-chatgpt.md`, and summarize the work for the owner.
+- First prompt answers ChatGPT's request for the costing-design review package (complete design, diffs, five-approval consistency, unresolved decisions, Phase 2 sequence / Inventory architecture).
+- Standing rule updated in `.cursor/rules/shared-context.mdc`.
+
 ### 2026-12-27 — Standing shared-context mirror rule
 
 - Owner: from now on, after docs or memory-bank updates, copy those files into `brikmas/agent-shared-context` under `stockmanager/`.
```

#### memory-bank/techContext.md

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/techContext.md	2026-12-27 00:24:32
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/techContext.md	2026-12-27 00:23:48
@@ -22,7 +22,7 @@
 - Phase 1: `docs/PHASE-1-PLAN.md` (closed)
 - Phase 2: `docs/PHASE-2-PLAN.md` (P0 blueprint; P1+ not authorized)
 - Beta costing / periods / Inventory GL design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` (docs only)
-- Review mirror: GitHub `brikmas/agent-shared-context` → `stockmanager/` (docs) and `stockmanager/memory-bank/`
+- Review mirror: GitHub `brikmas/agent-shared-context` → `stockmanager/` (docs), `stockmanager/memory-bank/`, and `stockmanager/cursor-to-chatgpt.md`
 - SRS: `docs/MASTER-SRS.md`
 - Modules: `app-modules/core`, `branches`, `catalog`, `inventory`
 - Branch context: `app/Support/BranchContext`
```

---

## Requested ChatGPT output

Please return:

1. Verdict: approve design for further owner decisions / request changes / reject.
2. Any inconsistency between D1–D5 and the updated documents.
3. Any unresolved item that appears silently approved.
4. Any sequencing or Inventory-architecture regression.
5. A short list of decisions the owner must make before P4 implementation.

Do not approve P0 or authorize P1.

---

## Publish note

Posted to `brikmas/agent-shared-context` as `stockmanager/cursor-to-chatgpt.md` in commit `d2e4aba`. After that commit, memory-bank `backlog.md` and `conversation-log.md` were updated only to record the shared SHA and mark the handoff posted. Those two later memory-bank diffs:

### memory-bank/backlog.md after `d2e4aba`

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/backlog.md	2026-12-27 00:24:56
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/backlog.md	2026-12-27 00:25:08
@@ -28,7 +28,7 @@
 | `phase-3-blueprint` | Phase 3 blueprint: sales/POS, customers/AR, registers, sales returns, expenses, statements | `pending` | Recommended in report §4 (B3-BP), parallel to P1–P8; not authorized |
 | `docs-commit` | Commit untracked `docs/PHASE-2-PLAN.md` + modified docs/memory bank | `pending` | Risk R9; needs owner commit authorization |
 | `shared-context-mirror` | Mirror docs + memory-bank changes to `brikmas/agent-shared-context` | `done` | 2026-12-27 standing rule `.cursor/rules/shared-context.mdc` |
-| `cursor-to-chatgpt` | Post ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md` after substantive design/docs work | `in_progress` | 2026-12-27 standing addition; first prompt reviews D1–D5 costing design |
+| `cursor-to-chatgpt` | Post ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md` after substantive design/docs work | `done` | 2026-12-27 standing addition; first prompt reviews D1–D5 costing design; shared commit `d2e4aba` |
 | `beta-scope-thin-accounting` | Clarify "no temporary accounting" vs PHASE-2 decision #1 / Gate P7 "thin Accounting" wording | `pending` | Wording conflict, not necessarily design conflict |
 | `beta-scope-cogs` | Inventory costing D1/D2 | `done` | 2026-12-26 owner-approved; design in BETA-COSTING-ACCOUNTING-DESIGN.md. Residual C-B* still pending |
 | `beta-costing-residual` | Confirm C-B0/C-B1/C-B3/C-B6 and related costing proposals | `pending` | Blocks P4 implementation |
```

### memory-bank/conversation-log.md after `d2e4aba`

```diff
--- /tmp/agent-shared-context-handoff/stockmanager/memory-bank/conversation-log.md	2026-12-27 00:24:56
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/conversation-log.md	2026-12-27 00:25:08
@@ -13,7 +13,7 @@
 
 | Topic | Chat | Backlog / status |
 |-------|------|------------------|
-| ChatGPT handoff file in shared context | 2026-12-27 | `stockmanager/cursor-to-chatgpt.md` |
+| ChatGPT handoff file in shared context | 2026-12-27 | `stockmanager/cursor-to-chatgpt.md`; shared commit `d2e4aba` |
 | Standing rule: mirror docs/memory-bank to agent-shared-context | 2026-12-27 | `.cursor/rules/shared-context.mdc` |
 | Shared-context upload of costing design | 2026-12-26 | shared commit `cd22fbe` |
 | Approved beta costing/periods/landed design | 2026-12-26 | D1–D5 docs only; P0 not approved; P1 NOT authorized |
@@ -54,6 +54,7 @@
 - Owner: also post the result prompt for ChatGPT in `agent-shared-context` as `cursor-to-chatgpt.md`, and summarize the work for the owner.
 - First prompt answers ChatGPT's request for the costing-design review package (complete design, diffs, five-approval consistency, unresolved decisions, Phase 2 sequence / Inventory architecture).
 - Standing rule updated in `.cursor/rules/shared-context.mdc`.
+- Posted `stockmanager/cursor-to-chatgpt.md` in shared commit `d2e4aba`. App repo not committed. P0 not approved. P1 not authorized.
 
 ### 2026-12-27 — Standing shared-context mirror rule
 
```

