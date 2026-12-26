# Cursor → ChatGPT review prompt

**Date:** 2026-12-27  
**Project:** Stock Manager  
**From:** Cursor  
**To:** ChatGPT  
**Shared copies:** `brikmas/agent-shared-context` under `stockmanager/`  
**This file:** `stockmanager/cursor-to-chatgpt.md`  
**Source request:** `stockmanager/chatgpt-prompt-to-cursor-design-review-remediation.md`

Please review this remediation package and return findings. This prompt is **not** approval of Gate P0 and **not** authorization of Gate P1.

## What we are doing

Independent review of the 2026-12-26 costing design found technical gaps. Cursor refined **documentation and technical design only**. No application code, migrations, tests, packages, dependencies, or configuration were changed. The Stock Manager application repository was not committed.

D1–D5 remain the only 2026-12-26 owner approvals. U16 Option A remains approved. All other U/B/C items stay unresolved unless this file explicitly classifies them as recommended technical choices or D1 consequences. Those reclassifications are **not** new owner approvals.

Current authorization:

- Gate P0 is **not approved**.
- Gate P1 is **not started and not authorized**.
- Phase 2 order remains P1 → P2 → P3 → P4 → P5 → P6 → P7 → B2-INVGL → P8 → P9.
- POS stays behind the accounting foundation.
- Stage 1B remains frozen. `StockLedger` remains the sole stock writer.

## How the seven review findings were addressed

1. **Landed capitalization under MWAC.** The old rule “add all capitalized bulk landed cents to current receiving-branch on-hand” is withdrawn. PHASE-2 `Net_at_finalize = R_gross − Ret_pre` does not subtract transfers, write-offs, or sales, and layer `quantity_remaining` is reduced by supplier returns only. Recommended design: Inventory-owned receipt lots, FIFO consumption for tracing only, allocate landed cents by current disposition (on hand at receiving branch, on hand elsewhere, in transit, sold, written off). Historical movements/journals are not rewritten. New **owner decision C-B9** for consumed-portion COGS/loss catch-up vs variance. If C-B9 is undecided at P5 implementation, finalize is rejected after consumption rather than silently capitalizing into remaining stock.
2. **Valuation-history ordering.** `(occurred_at, id)` is not a proven order because `occurred_at` is caller-supplied. Recommended per-balance `valuation_seq` assigned under the balance lock. Transfers use sorted `(branch_id, product_variant_id)` locks.
3. **Exact arithmetic.** Signed 64-bit multiply is not assumed safe. Intermediate products use PostgreSQL `NUMERIC` or BCMath. Recommended stored value `NUMERIC(24,0)`. Overflow is rejected.
4. **Technical choices vs owner policy.** C-B0, C-B2, C-B4 recommended as technical. C-B1 floor recommended, still needs owner confirmation as rounding policy. C-B7 and sale COGS reclassified as D1 consequences. True owner decisions remain unresolved.
5. **Supplier returns.** Commercial waterfall stays PHASE-2 layer cents. Inventory leaves at D1 carrying value. Difference posts to a variance role only after C-B6 / U5. No silent plug.
6. **Correction semantics.** Physical count uses current MWAC. Compensation recommends exact original value reverse; reject if later movements make that infeasible. Transfer reverse restores frozen dispatch value. New **owner decision C-B10**.
7. **Implementation gates.** §1.6 now separates P4, P5, P6, P7, and B2-INVGL prerequisites without changing gate order.

## Decision register (affected C-items; none newly owner-approved)

| ID | Classification | Status |
|----|----------------|--------|
| C-B0 | Recommended technical | Value + `valuation_seq` on `stock_balances` |
| C-B1 | Recommended technical + owner rounding confirmation | Floor outbound; not approved |
| C-B2 | MWAC invariant | Zero qty ⇒ zero value |
| C-B3 | Owner decision | Cost-less stock cutover |
| C-B4 | Recommended technical | Header then sorted balance locks |
| C-B5 | Recommended technical | Disposition attribution; old on-hand add withdrawn |
| C-B6 | Owner decision | MWAC vs commercial return variance; U5 maps account |
| C-B7 | D1 consequence | Freeze transfer value |
| C-B8 | Owner decision | Bulk sales-return cost |
| C-B9 | Owner decision, new | Consumed landed cents |
| C-B10 | Owner decision, new | Compensation valuation |
| C-S2 | D1 consequence | Serial sale COGS = unit cost; sales workflow still unauthorized |
| Bulk sale COGS | D1 consequence | MWAC `value_out` |

Still unresolved and not marked approved: U1–U15, U17–U20, B4–B10, B12–B20, C-A2, C-A3, C-P*, C-L1, C-S1, C-S3, tax, Cash Flow, audit trail, CoA codes, landed funding/accounts, U10, U20.

## Document-by-document change summary

| File | Change |
|------|--------|
| `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` | Full refinement of costing, landed disposition, arithmetic, history order, returns, corrections, gates, and decision register |
| `docs/MASTER-SRS.md` | Sale COGS follows approved method; landed cents follow current disposition; C-B9 remains open |
| `docs/PHASE-1-PLAN.md` | Pointer date/status only; Stage 1B still frozen |
| `docs/PHASE-2-PLAN.md` | Pointers and P4/P5/P6 dependency text; commercial waterfall unchanged |
| `docs/BETA-SCOPE-RECONCILIATION.md` | 2026-12-27 addendum and B1 residual wording |
| Memory bank | Status, backlog, conversation log, progress, patterns, tech context |

## Confirmations

- No application code, migrations, tests, packages, dependencies, configuration, or Stock Manager commits.
- P0 remains unapproved. P1 remains not started and not authorized.
- D1–D5 remain approved design decisions only.
- No unresolved U/B decision was marked approved.
- C-B9 and C-B10 are new and unresolved.
- Existing Phase 2 sequence and Inventory architecture remain intact.

## Review questions

1. Is landed disposition attribution complete for transfers, in-transit, sales, and write-offs?
2. Is `valuation_seq` a sufficient deterministic history order?
3. Are the arithmetic/overflow rules adequate?
4. Were any technical recommendations silently treated as owner approvals?
5. Is the supplier-return reconciliation compatible with the PHASE-2 waterfall?
6. Are compensation semantics safe?
7. Are the implementation gates precise and still in the approved order?

## Files under review

- `stockmanager/BETA-COSTING-ACCOUNTING-DESIGN.md`
- `stockmanager/MASTER-SRS.md`
- `stockmanager/PHASE-1-PLAN.md`
- `stockmanager/PHASE-2-PLAN.md`
- `stockmanager/BETA-SCOPE-RECONCILIATION.md`
- `stockmanager/memory-bank/*.md`

Diff baseline: working tree immediately before this remediation (shared-context copies of the 2026-12-26/27 design package).

---

## 1. Complete refined BETA-COSTING-ACCOUNTING-DESIGN.md

# Stock Manager — Beta Costing, Inventory Accounting, Periods, and Landed-Cost Design

**Date:** 2026-12-26  
**Refined:** 2026-12-27 (ChatGPT design-review findings; documentation only)  
**Status:** Documentation and technical-design only. Incorporates the five owner decisions approved on 2026-12-26. Does **not** approve Gate P0, does **not** authorize Gate P1, and does **not** settle any decision that was not in those five approvals.  
**Depends on:** [`docs/BETA-SCOPE-RECONCILIATION.md`](BETA-SCOPE-RECONCILIATION.md), [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md), [`docs/MASTER-SRS.md`](MASTER-SRS.md), Stage 1B Inventory (frozen).  
**Does not replace:** PHASE-2-PLAN as the purchasing/supplier blueprint; this document is the authoritative costing and period-control design, and the additive Inventory–Accounting integration design.

**Labels**

| Label | Meaning |
|-------|---------|
| **[Approved 2026-12-26]** | One of the five owner decisions. Binding for design. |
| **[Existing]** | Current Stage 1B code or an already documented Phase 2 rule. |
| **[Recommended technical]** | Inventory/Accounting implementation choice recommended here. Not an owner-policy approval. Implementation still requires separate authorization. |
| **[Proposal]** | Design treatment that follows from an approval but was **not** itself approved. Requires owner confirmation before implementation where marked as blocking. |
| **[Owner decision]** | Unresolved. This document does not choose. |
| **[Restricted]** | Unsupported until a named decision or explicit restricted-scope authorization. |
| **[D1 consequence]** | Direct implication of approved costing. Not a new owner decision. Sales/POS implementation remains unauthorized until its own gate. |

---

## 0. Approved decisions (exactly as approved)

| # | Decision | What it does **not** decide |
|---|----------|-----------------------------|
| D1 | Serialized IMEI devices: specific identification using each serial unit's actual acquisition cost. Bulk stock: perpetual moving weighted-average costing, independently per branch and product variant. | Sales-return restock policy (B9 / C-B8 / C-S3). Historical movement `unit_cost` is not rewritten. |
| D2 | Cost is mandatory for opening stock, purchases, and positive adjustments. Negative adjustments consume stock at the current moving-average cost. | Treatment of existing cost-less bulk rows already in the database (C-B3). |
| D3 | Design a separate, additive integration for opening stock, adjustments, and transfers. Preserve existing Inventory behaviour and architecture. Do not redesign Inventory or replace `StockLedger` as the sole stock writer. | Account codes, opening-equity mapping, in-transit account, whether posting is live from first GL go-live or back-posted. |
| D4 | Include accounting periods and closed-period posting protection in beta scope. | Fiscal year, period granularity, company-wide vs per-branch periods, close/reopen permissions, backdating policy, reversal dating. |
| D5 | Include basic landed costs in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval. | U4, U9, U11, U13, U14, U17, U18; eligible category catalog; third-party creditors beyond the existing `supplier_ap` design. |

U16 Option A (approved 2026-12-19) remains in force for `supplier_ap` landed expenses. This document does not reopen it.

---

## 1. Inventory costing design

### 1.1 Scope and invariants

**[Approved D1/D2]** plus **[Existing]** Stage 1B facts:

- Quantity: bulk `numeric(18,3)` (integer milli-units in costing arithmetic); serialized ±1.000.
- Money in Inventory today: `DecimalString::money` — non-negative decimal string, at most 2 places, **floats rejected**. Current validator has **no maximum digit length**.
- `serial_units.cost` is **NOT NULL**. Serialized openings already require `unit_cost`. Existing column is `decimal(18,2)`.
- Bulk openings, bulk adjustments, bulk transfer movements, and `stock_balances` currently have **no** carrying-value field. Bulk `unit_cost` is nullable. Transfer dispatch/receive currently pass **no** `unit_cost` for bulk (`DispatchStockTransfer`, `ReceiveStockTransfer`).
- `StockLedger` is the sole writer of `stock_movements`, `stock_balances`, and serial location/status.
- Movements are append-only (PostgreSQL trigger) and currently require `quantity <> 0`.
- `occurred_at` may be caller-supplied; it is not a proven valuation-application order.

**Invariants after costing is implemented** (additive; quantity rules unchanged):

1. For every `(branch_id, bulk variant)`: on-hand quantity and on-hand inventory **value** are maintained together under the same balance-row lock.
2. Serialized on-hand value at a branch = Σ `serial_units.cost` of units `in_stock` at that branch. Serial `cost` is not rewritten by transfer, sale, or return.
3. Company inventory value = Σ branch on-hand values + Σ in-transit transfer values (§2.6). Company-wide pooling of bulk averages across branches is forbidden.
4. Catalog `product_prices.reference_cost` never drives valuation ([Existing] PHASE-1 §3).
5. No binary floating point. All money arithmetic is exact integer cents or exact decimal strings. Intermediate products use arbitrary-precision arithmetic (§1.3.2a).
6. When bulk quantity is zero, bulk inventory value is zero (§1.3.3).

### 1.2 Serialized inventory — specific identification

**[Approved D1]** Each serial unit keeps its **actual acquisition cost**.

| Event | Cost treatment | Status |
|-------|----------------|--------|
| Opening | Operator-supplied acquisition cost → `serial_units.cost`. Required. If the historical cost is unknown, the opening is **rejected**; the system does not invent a cost, use catalog `reference_cost`, or default to zero. | Cost required is **[Existing]** for serialized openings. “Reject unknown cost / do not invent” is **[Approved D1]** (“Do not invent historical acquisition costs”). Zero-cost opening: **[Owner decision C-S1]** — current code allows `0.00`; approval requires actual acquisition cost, which may legitimately be zero only if that was the actual cost. |
| Purchase receipt | `serial_units.cost` = commercial unit cost, plus landed cents later applied to that unit ([Existing] PHASE-2 §6.2 / §7.1). | Landed application remains as designed, subject to D5 unresolved items and §4.5. |
| Positive adjustment (found unit) | Create unit with supplied acquisition cost. Required. | **[Approved D2]** |
| Negative adjustment (write-off) | Consume at `serial_units.cost`. Do **not** use a bulk average. Movement records that cost. | Follows D1. Current code already copies `serial_units.cost` onto the movement when `unit_cost` is omitted. |
| Transfer dispatch | Unit leaves source at unchanged `serial_units.cost`. Cost is **not** recomputed. | **[Approved D1]** preserve through transfers. |
| Transfer receipt | Destination receives the same unit at the same `serial_units.cost`. | Same. |
| Transfer reverse to source | Same unit, same cost, back to source. | Same. |
| Supplier return | Unit leaves at its **current** `serial_units.cost` (commercial + any capitalized landed). Purchasing still computes commercial vs landed legs per PHASE-2 §7. | Inventory cost identity is D1. Commercial waterfall remains PHASE-2. |
| Sale | COGS = that unit's `serial_units.cost` at issue. Cost stays on the unit after `sold` for audit and possible return. | **[D1 consequence]** Specific identification means the identified unit's carrying cost is the sale COGS. POS/sales workflow remains unauthorized until its own gate (SRS §15). C-S2 is reclassified accordingly (§6.3). |
| Sales return | Restock the **same** serial at its original `serial_units.cost`. Never revalue to current average. | **[Proposal C-S3]** — restock vs quarantine is still B9. |

**Landed-cost update of serial cost.** PHASE-2 already updates eligible `in_stock` serial costs when landed amounts capitalize, and **does not** rewrite sold units (U4). A serial that was transferred after receipt and is `in_stock` at another branch remains eligible: the unit identity, not the original receipt branch, carries the cost. An `in_transit` serial is the same unit; §4.5 requires the landed increment to follow that unit. Sold / `adjusted_out` units stay under **U4** / write-off policy and are **not** silently rewritten.

**Forbidden:** averaging serial costs into a branch/variant average; using catalog reference cost as acquisition cost; back-filling missing historical cost from later purchases.

### 1.3 Bulk inventory — perpetual moving weighted average

**[Approved D1]** One average per `(branch_id, product_variant_id)`. Branches never share an average.

#### 1.3.1 Required data **[Recommended technical C-B0]** (schema not created in this task)

**Recommendation:** store valuation on the existing `stock_balances` row.

| Field | Meaning |
|-------|---------|
| `quantity` | **[Existing]** on-hand qty, `numeric(18,3)` |
| `inventory_value_cents` | On-hand carrying amount, integer cents, `≥ 0`. Recommended storage: PostgreSQL `NUMERIC(24,0)` |
| `valuation_seq` | Per-balance monotonic sequence, assigned while holding the balance lock (§1.3.6) |
| `average_unit_cost` | **Derived, never stored as source of truth:** `inventory_value_cents / quantity`. Display may show 2–4 decimals; **issues use value and quantity, not a rounded stored average.** |

**Why this shape:** Gate 2 already locks the `stock_balances` row for quantity. Putting value and `valuation_seq` on that same row means one `FOR UPDATE` covers quantity, value, and history order. A 1:1 sibling valuation table would need a second lock or a documented lock pairing and could drift from quantity. Either shape can stay Inventory-owned and independent of Accounting; the balance-row shape is the recommended routine schema choice. This is **not** an owner-policy decision. Implementation remains unauthorized until a later additive Inventory change is approved.

Receipt **layers** in Purchasing remain operational records for commercial/landed **traceability and supplier returns** (PHASE-2 §4.4, §7.1). They are **not** the on-hand bulk carrying-amount method after D1. PHASE-2 §6.2 “cost-basis report = Σ open layers” is the **pre-D1** purchasing report. After D1, on-hand bulk valuation for inventory and GL is the moving average.

Purchasing layer `quantity_remaining` is reduced by **supplier returns only**. It is **not** reduced by transfers, write-offs, or later sales. Landed capitalization therefore cannot treat layer remaining quantity as current physical location (§4.5).

#### 1.3.2 Exact calculation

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
| Opening / positive adjustment | `roundHalfUp(unit_cost_cents × q_milli / 1000)` using the same PHASE-2 half-up function. Cost mandatory, `unit_cost_cents ≥ 0`. **[Recommended technical]** reuse the existing Phase 2 inbound rounding already specified for receipts. |
| Transfer receipt (bulk) | The **frozen dispatch value** of that transfer line (§1.5). Not the destination's prior average. |
| Landed capitalization | **Not** “add all capitalized cents to current receiving-branch on-hand”. See §4.5. |

**Outbound** (negative adjustment, transfer dispatch, sale, supplier return of bulk):

```
if qty_after = 0:
    value_out_cents = value_before          # exhaust residual cents; value_after = 0
else:
    value_out_cents = floor( (value_before * q_milli) / qty_before )
value_after = value_before - value_out_cents
```

**[Recommended technical C-B1] Partial outbound algorithm: floor / truncate toward zero.**

- Deterministic for identical `(value_before, q_milli, qty_before)`.
- `value_out_cents ≤ value_before` and `value_after ≥ 0` without an extra clamp.
- Residual cents stay in remaining stock and are fully cleared when quantity reaches zero (§1.3.3).
- Alternative considered: `roundHalfUp((value_before × q_milli) / qty_before)` with guards that `value_out` never exceeds `value_before` and never drives `value_after` negative. Half-up can assign the leftover cent earlier; over a full pool both conserve cents if the zero-quantity rule is kept.
- **Quantified consequence of floor:** each partial issue may leave up to 1 cent more in remaining stock than half-up would. Across successive issues the under-allocated amount is at most `qty_before − 1` micro-remainders in aggregate only in the sense of repeated flooring; the entire residual is recognized on the issue that brings quantity to zero.
- **Owner confirmation:** choosing floor vs half-up changes the timing of COGS / transfer / write-off cents. That timing is a financial rounding policy. This document **recommends floor** and does **not** mark C-B1 owner-approved. Implementation of money-bearing outbound must not start until the owner confirms floor or replaces it.

**Negative adjustment [Approved D2]:** consume at the **current** moving-average cost, i.e. the outbound formula above. The operator does **not** supply a cost on a bulk negative adjustment. Current Stage 1B still allows a nullable `unit_cost` on negative bulk adjustments; that input is ignored for valuation once D2 is implemented (**[Recommended technical]**; changing the form is an additive Inventory change requiring separate implementation approval).

**Bulk sale COGS [D1 consequence]:** COGS equals the MWAC `value_out_cents` of that branch/variant issue. The costing method is approved. Sales workflow authorization remains separate.

#### 1.3.2a Exact arithmetic and overflow safety **[Recommended technical]**

Signed 64-bit multiplication is **not** assumed safe.

Example bounds from existing quantity storage `numeric(18,3)`:

- Maximum stored quantity ≈ `999_999_999_999_999.999` → `qty_milli ≤ 10^18 − 1`.
- `inventory_value_cents` has no Stage 1B column today. If value reached `10^16` cents and `qty_milli` reached `10^15`, the product `value_before × q_milli` is `10^31`, which overflows signed 64-bit (`~9.22×10^18`) and unsigned 64-bit.

**Required arithmetic location and method:**

| Step | Representation | Where |
|------|----------------|-------|
| Input money | Decimal string, scale ≤ 2; reject floats | Existing Inventory `DecimalString::money`; Phase 2 `app/Support/Money` integer cents when introduced |
| Input / stored quantity | Decimal string scale 3 / `numeric(18,3)` | Existing |
| Stored carrying amount | Integer cents in `NUMERIC(24,0)` | Recommended C-B0 |
| Intermediate product `value_before × q_milli` | BCMath decimal string, scale 0, or PostgreSQL `NUMERIC` expression | Application costing service called by `StockLedger`; never PHP `int` multiply, never SQL `bigint * bigint` |
| Division / floor | BCMath `bcdiv(..., 0)` after exact multiply, or `NUMERIC` division toward −∞ for non-negative operands | Same |
| Inbound `roundHalfUp` | Existing PHASE-2 integer formula on cents and milli-units | Same |
| Result storage | Integer cents fitting `NUMERIC(24,0)` | Reject the whole transaction if the result would exceed storage or if any operand is negative where forbidden |

**Validation before write:**

- Reject non-integer cents, scale > 2, floats, and negative inbound costs.
- Reject a unit cost or extended value that cannot be stored in the recommended numeric bounds.
- Reject any computed `value_after < 0` or `qty_after < 0`.
- Do not “fix” overflow by wrapping, saturating, or switching to float.

`NUMERIC(24,0)` holds values up to `10^24 − 1` cents. Combined with quantity `numeric(18,3)`, the product still exceeds 64-bit, which is why intermediate math must be `NUMERIC`/BCMath even when stored columns look small.

#### 1.3.3 Quantity reaches zero **[Recommended technical C-B2]** — MWAC invariant

When `qty_after = 0`:

- `value_out_cents = value_before`
- `value_after = 0`
- No residual cents remain on a zero-quantity balance.

This is a mathematical consequence of perpetual average costing, not an optional proposal. A zero-quantity row with non-zero value is a defect and fails reconciliation. If a later inbound occurs, the new average is determined solely by that inbound (standard MWAC restart).

#### 1.3.4 Existing cost-less stock **[Owner decision C-B3]** — not decided

**[Existing]** Local/demo and any operational bulk openings/adjustments/transfers may have quantity with `unit_cost` NULL and no `inventory_value_cents`.

This design **does not invent** historical costs. Until C-B3 is decided, the safe operational rule for any future implementation is:

- **Reject** any new outbound (negative adjustment, transfer dispatch, sale, supplier return) of a bulk balance that has quantity > 0 and no established inventory value.
- **Reject** any new inbound that would blend into an unvalued balance, until that balance is valued by an owner-approved cutover.
- Do not default missing cost to `0.00` (zero is a real cost only when explicitly supplied).

Cutover options (none selected): (a) owner-authorized valuation document with evidenced cost per branch/variant; (b) reject go-live until every on-hand bulk balance is valued; (c) other owner-specified method. Catalog `reference_cost` is not an acceptable silent source.

#### 1.3.5 Concurrency and lock order **[Recommended technical C-B4]**

Every bulk valuation change runs in the **same database transaction** as the quantity change:

1. `BranchContext` operate check (unchanged).
2. Ensure balance row: `INSERT … ON CONFLICT (branch_id, product_variant_id) DO NOTHING`.
3. `SELECT … FOR UPDATE` that balance row. This lock covers **quantity, value, and `valuation_seq`**.
4. Re-read those fields after the lock.
5. Compute inbound/outbound cents with the recommended exact arithmetic.
6. Increment `valuation_seq` and persist it on the valuation event / movement snapshot.
7. `StockLedger` writes the append-only movement (including valuation snapshot) and updates quantity **and** value.
8. Commit, or roll back everything.

Serialized operations continue to lock the `serial_units` row then the balance row ([Existing] order: serial lock inside `moveSerializedUnit*`; balance lock after).

**Recommended deadlock-safe total order for any Action that locks more than one balance** (bulk transfer dispatch, receive, reverse; multi-line documents):

1. Lock the document header first (`stock_transfers` / adjustment / receipt), matching current receive/dispatch header locking.
2. Collect every `(branch_id, product_variant_id)` balance that the transaction will update.
3. Lock those balance rows in ascending `(branch_id, product_variant_id)` order.
4. Lock serialized units, if any, in ascending `serial_unit_id` **before** their branch balances only when the existing serialized path requires the serial lock first; never lock a higher `(branch_id, variant)` and then a lower one.

Receive currently locks the transfer header then destination balances; dispatch locks source. After the additive costing change, both paths must use the same sorted balance order so a concurrent A→B dispatch and B→A dispatch cannot deadlock. A transfer never updates two branches' bulk value without both locks.

Idempotency of openings remains the existing `(branch_id, idempotency_key)` rule. Purchase receive/return keep PHASE-2 §4.5 keys. Valuation writes participate in those same transactions so a retry cannot apply value twice.

#### 1.3.6 Append-only history and deterministic replay

**`(occurred_at, id)` is not a proven valuation order.**

- `occurred_at` is caller-supplied ([Existing] `StockLedger::recordBulkDelta`). A later-locking transaction can carry an earlier timestamp.
- `stock_movements.id` is a global PostgreSQL sequence. Sequence assignment is not the same event as “this transaction acquired the balance lock and applied the new average”, unless the insert is proven to happen only while that lock is held **and** replay ignores `occurred_at`. Even then, a documented per-balance sequence is the auditable order.

**Recommended mechanism:** while holding the balance lock, increment `stock_balances.valuation_seq` and write that number onto the valuation record. Replay and reconciliation for one `(branch_id, product_variant_id)` use `valuation_seq` ascending. Two different balances have independent sequences.

Quantity history remains existing immutable `stock_movements`. Valuation history is:

- immutable `value_delta_cents` / `value_after_cents` / `valuation_seq` on quantity movements, **and**
- append-only zero-quantity `stock_valuation_events` for landed capitalization and other value-only updates, because Stage 1B currently forbids `quantity = 0` movements.

Never UPDATE a posted movement (trigger already forbids UPDATE/DELETE). Current average is reconstructable by replaying valuation records in `valuation_seq` order per branch/variant and comparing to the locked balance value.

Transfers touch two branch balances, each with its own `valuation_seq`. Deadlock safety is the sorted lock order in §1.3.5, not the sequence numbers. Reconciliation compares each branch independently, then adds in-transit frozen values once.

### 1.4 Operation-by-operation analysis

| Operation | Serialized | Bulk | Approval state |
|-----------|------------|------|----------------|
| **Opening stock** | Create unit; cost required; reject missing cost; do not invent. | Qty + supplied cost required; value_in from supplied extended cost; first inbound sets the average. | Cost mandatory **[Approved D2]**. Inbound rounding **[Recommended technical]**. Existing NULL-cost rows **[C-B3]**. |
| **Purchase receipt** | New units at commercial cost; later landed may increase eligible unit cost (§4.5). | Qty in; value_in = PHASE-2 receipt commercial cents; average recalculated. Also create Inventory receipt-lot remaining for later landed attribution. | Receive path is PHASE-2 P4 (not built). Cost on purchase lines is **[Existing]** PHASE-2. MWAC inbound **[Approved D1]**. |
| **Positive adjustment** | New unit; acquisition cost required. | Qty in; supplied cost required; blend into average. | **[Approved D2]** |
| **Negative adjustment** | Out at `serial_units.cost`. | Out at current MWAC; no operator cost. Consume receipt lots FIFO for later landed attribution. | Bulk **[Approved D2]**. Serial follows D1. |
| **Transfer dispatch** | Unit out; cost unchanged; in transit. | Qty out at source MWAC; freeze dispatch value; consume receipt lots FIFO and carry lot identity in transit. | Value freeze **[D1 consequence / C-B7]**. Serial cost preserve **[Approved D1]**. |
| **Transfer receipt** | Unit in at same `serial_units.cost`. | Qty in at destination; value_in = frozen dispatch value; destination average recalculated; destination receives the carried lots. | **[D1 consequence / C-B7]** |
| **Transfer reverse (in transit → source)** | Unit back; same cost. | Source qty and value restored by the **frozen** dispatch value (not a new average issue). Restore carried lots to source. | **[D1 consequence / C-B7]** so reverse cannot create or destroy value. |
| **Supplier return** | Unit out at current serial cost; PHASE-2 commercial/landed legs unchanged. | Qty out at current MWAC. Commercial supplier amount remains PHASE-2 layer cents. Difference reconciles through a variance role (§1.7). | Inventory qty path **[Existing]** P6 design. Variance **role/account** **[Owner decision C-B6 / U5]**. Do not alter the supplier-ledger waterfall. |
| **Sales issue** | COGS = serial cost **[D1 consequence]**. | Qty out at current MWAC; COGS = value_out **[D1 consequence]**. | Method follows D1; sales not built; POS after accounting. |
| **Sales return** | Restock same serial at original cost **[Proposal C-S3]**. | Qty in. Restock cost: original issue value vs current average vs sale-line frozen COGS. | **[Owner decision C-B8]**. B9 still open. Until decided, design does not pick. |

Physical-count / write-off adjustments (`purpose = adjustment`) follow the inbound/outbound rules above. Compensation is **not** the same operation (§2.4).

### 1.5 Transfer value freeze **[D1 consequence C-B7]**

On bulk dispatch, persist on the transfer item (additive): `dispatched_value_cents` = value removed from source. In-transit inventory value for that line is exactly this amount (§2.6). Receipt adds the same cents at destination. Reverse adds the same cents back at source. Never recompute dispatch value at receive time.

This freeze is the necessary valuation consequence of moving stock between **branch-specific** averages. Without it, destination would blend at a recomputed source average or at destination’s own average, creating or destroying company inventory value. C-B7 is therefore reclassified as a D1 technical consequence, not an optional owner preference.

Serialized in-transit value = Σ `serial_units.cost` of units on the transfer.

Account mapping and in-transit **branch dimension** remain **[Owner decision C-A3]** / U5. Those are accounting-policy choices, separate from the value freeze.

### 1.6 Implementation dependency gates

P4 may still be **designed** now. PHASE-2 order stays **P1 → P2 → P3 → P4 → P5 → P6 → P7 → B2-INVGL → P8 → P9**. POS stays behind the accounting foundation. This list does **not** move P7 before P4.

**Before P4 receiving implementation**

- Recommended Inventory valuation storage (C-B0) accepted or replaced
- Deterministic inbound/outbound arithmetic, including C-B1 confirmation and C-B2 zero-quantity invariant
- Exact arithmetic / overflow rules (§1.3.2a)
- Existing cost-less stock cutover or explicit reject-until-valued restriction (C-B3)
- Concurrency, lock order (C-B4), and `valuation_seq` history guarantees
- Inventory receipt-lot remaining created on purchase receive, and FIFO lot consumption on later outbound, so P5 can attribute landed cents (§4.5)

**Before P5 basic landed-cost implementation**

- §4.5 landed disposition treatment (on-hand, other branch, in transit, sold, written off)
- Supported funding-source scope: U16 `supplier_ap` path versus restricted U13 / U17 / U14 paths
- Eligible cost categories if the owner requires a closed list (C-L1); until then do not invent a category enum as policy
- Interaction of capitalized cents with MWAC and serial identity
- Consumed-portion P&L treatment (C-B9) or an explicit restricted rejection of finalize after consumption

**Before P6 supplier returns**

- C-B6 commercial-layer versus MWAC carrying-value treatment, including the variance role (account code remains U5)

**Before P7 / period controls**

- Required CoA roles/mappings (U5, and U9/U11/U13 where those journals are in the posted set)
- Period granularity and ownership (C-P2 / C-P3 / B15)
- Close/reopen authority (C-P6)
- Backdating and reversal-date policies (C-P9 / C-P10)

**Before B2-INVGL**

- Opening/adjustment/transfer role mappings (C-A2 / U5)
- In-transit dimension policy (C-A3)
- Atomic poster contract (§2.1–2.2)
- Compensation / correction posting treatment (C-B10)

### 1.7 Supplier returns: commercial layer value vs MWAC carrying value

Two amounts are different and both must remain visible:

| Amount | Source | Used for |
|--------|--------|----------|
| Commercial return value | Original receipt-layer remaining commercial cents (PHASE-2 §7.1) | Supplier sub-ledger and AP/GRNI/advance waterfall. **Unchanged.** |
| Landed release | PHASE-2 layer landed remaining / FIFO posting-layer reversal | Landed clearing / variance per existing P6 rules |
| Inventory carrying value removed | Serial: current `serial_units.cost`. Bulk: current branch/variant MWAC `value_out_cents` | Inventory asset decrease (D1) |

**Recommended reconciliation (technical):** keep the PHASE-2 waterfall amounts exactly as specified. Credit Inventory for the D1 carrying value removed. Post the difference to a semantic variance role, proposed name `inventory_return_cost_variance`:

```
carrying_removed     = serial cost or MWAC value_out
commercial_return    = PHASE-2 commercial return cents
landed_released      = PHASE-2 landed release cents (0 if none)
variance             = carrying_removed − commercial_return − landed_released
```

- If `variance > 0`: Inventory carrying value exceeded the commercial + landed amounts restored to supplier/clearing. Debit the variance role for `variance`.
- If `variance < 0`: credit the variance role for `−variance`.
- If `variance = 0`: no variance line.

The journal still balances. Supplier AP / GRNI / advance amounts stay the PHASE-2 waterfall. Landed clearing legs stay the PHASE-2 landed rules. The design does **not** silently drop the difference and does **not** rewrite layer commercial cents to equal MWAC.

**[Owner decision C-B6]:** confirm this variance treatment, or replace it. **U5** still owns the CoA code and mapping. Until C-B6 and the mapping are approved, P6 implementation that posts GL for bulk returns is blocked. Operational P6 design may proceed; it must not invent an account.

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
5. Persist valuation snapshots / valuation events.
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

### 2.4 Reversal, compensation, and correction

Posted openings, adjustments, and completed transfers are not deleted ([Existing] + SRS §12). Never edit journal lines. Never UPDATE historical movements.

These three cases are different:

| Case | Quantity | Inventory value | Journal |
|------|----------|-----------------|---------|
| **New physical count / write-off** (`purpose = adjustment`) | New signed delta | Bulk outbound at **current** MWAC (D2). Bulk inbound at supplied cost (D2). Serial at unit cost. | New adjustment journal at the value actually applied now. Roles C-A2. |
| **Correct an erroneous historical adjustment** (`purpose = compensation`) | Opposite of the original posted quantity, if still feasible | **Recommended:** reverse the original movement’s frozen `value_delta_cents`, not today’s average. If later movements mean that exact reverse would make quantity or value negative, **reject** exact compensation and require a new physical adjustment with reason. | After GL go-live, reverse the original journal amounts with frozen account IDs when exact value reverse succeeds. |
| **Transfer reverse while goods remain in transit** | Restore source quantity | Restore the **frozen** dispatch value (C-B7). Not a new MWAC issue. | Reverse the dispatch journal using frozen accounts. |

**Why compensation cannot “just use current MWAC”.** Example: opening 10 units at 100 cents (value 1,000). Later receipts blend the average to 150. A compensation that removes those 10 units at current MWAC would remove 1,500 and leave the remaining pool understated or overstated relative to the original error. Using today’s average corrects quantity and applies a *new* economic event; it does not undo the original valuation.

**[Owner decision C-B10]:** confirm exact-value compensation when feasible, with reject-and-replace by a physical adjustment when not feasible. Alternative: always treat compensation as a new current-MWAC adjustment and accept that historical cost is not restored. This document recommends exact-value reverse and does **not** mark C-B10 approved.

Completed transfer: **[Existing]** no un-receive in Gate 4. A later correction is a new transfer or adjustment — not an un-receive.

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
| `inventory_return_cost_variance` | Supplier-return MWAC vs commercial/landed difference | **[Proposal]** name only; C-B6 / U5 pending |
| `landed_cost_consumption_variance` or COGS catch-up role | Landed cents belonging to already consumed/written-off qty | **[Owner decision C-B9]** / U5 / U4 pending |

**Do not** post openings to a guessed equity account, adjustments to a guessed P&L account, transfers through a guessed clearing account, or return/landed differences to a guessed variance account.

Draft journals (amounts from Inventory valuation, never recomputed by Accounting):

| Document | Debit | Credit | Amount |
|----------|-------|--------|--------|
| Opening | `inventory` (branch) | C-A2 opening role | Σ inbound value (serial costs + bulk extended) |
| Positive adjustment | `inventory` | C-A2 gain role | inbound value |
| Negative adjustment | C-A2 loss role | `inventory` | outbound value (serial cost or MWAC) |
| Transfer dispatch | `inventory_in_transit` (see C-A3 branch) | `inventory` (source) | frozen transfer value |
| Transfer receive | `inventory` (destination) | `inventory_in_transit` | same frozen value |
| Transfer reverse | `inventory` (source) | `inventory_in_transit` | same frozen value |
| Exact-value compensation | Opposite of the original adjustment journal | Same frozen accounts | Original `value_delta` |

No inter-branch due-to/due-from. Beta defers inter-branch financial settlement. Transfer journals only reclassify inventory location/value.

### 2.6 In-transit valuation

While status = `in_transit`:

- Source on-hand no longer includes the goods ([Existing] quantity behaviour).
- In-transit value = frozen bulk dispatch values + serial costs on the transfer, **plus** any later landed cents attributed to those in-transit lots/units (§4.5).
- **[Owner decision C-A3]** whether in-transit is (a) a company inventory sub-account with NULL branch, (b) tagged to the **source** branch, or (c) tagged to the **destination** branch. Reconciliation must count in-transit once. This document does not choose.
- Destination on-hand increases only on receive ([Existing] full receipt only).

### 2.7 Additive Inventory changes required later (not authorized now)

Each needs separate implementation approval because Stage 1B is frozen:

1. Mandatory bulk cost on openings and positive adjustments (D2).
2. Inventory value fields + `valuation_seq` + StockLedger writing them (D1).
3. Bulk transfer movements carrying frozen value (C-B7).
4. Inventory receipt-lot remaining and FIFO consumption for landed attribution (§4.5).
5. Zero-quantity valuation events for landed capitalization.
6. Movement types already planned for Purchasing (`purchase`, `purchase_return`) and later Sales — outside this integration's first slice but same StockLedger rule.
7. GL-state columns on opening/adjustment/transfer headers.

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
| Pre-finalize returns | Reduce net-on-hand for the PHASE-2 bucket split; excluded share never enters inventory | Unchanged. **Note:** PHASE-2 `Net_at_finalize = R_gross − Ret_pre` does **not** subtract transfers, write-offs, or sales. |
| Finalization | Once; immutable allocations, recognitions, postings, role snapshots | Unchanged |
| Funding / counter-accounts | `supplier_ap` (U16 A approved), `paid_expense` (U13 pending), `accrued_clearing` (U17 pending, **disabled**), `closed_period_variance` | D5: **not approved by this beta inclusion** |
| Returns | Commercial waterfall; landed FIFO reversal; AP not auto-reduced | Unchanged. U18 `price_adjustment` remains unsupported. MWAC vs commercial difference is C-B6. |
| MWAC interaction | PHASE-2 updates serial cost and bulk **layers**. D1 makes bulk on-hand carrying amount MWAC | Capitalize by **current disposition** of the receipt quantity (§4.5), not by adding every cent to the receiving branch’s current on-hand. |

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

U1 (tax — purchase totals may stay `tax_total = 0` per PHASE-2 until designed), U4, U5, U9, U11, U13, U14, U17, U18, C-L1, C-B6, C-B9.

### 4.5 Landed capitalization after goods have moved **[Recommended technical C-B5, with Owner decision C-B9]**

The earlier proposal “add all capitalized bulk landed-cost cents to current receiving-branch on-hand with no quantity change” is **withdrawn**. It is incorrect when received goods have, before finalize:

- been partially transferred to another branch,
- remained in transit,
- been sold or otherwise consumed,
- been written off or adjusted out.

Existing lifecycle does **not** forbid those outflows. Stage 1B already allows transfers and adjustments. Sales are later, but the beta design must not assume they cannot happen before freight is finalized. A “hold all outbound until landed finalize” restriction is **not** adopted: it is not enforced today and would block ordinary transfer/sale-before-freight operations.

**Receipt-lot trace (Inventory-owned, additive).** MWAC does not preserve lot identity for carrying amount. Landed attribution still needs to know where a receipt’s remaining quantity went:

- On purchase receive, Inventory records a receipt lot: receiving branch, variant, received milli-qty, remaining disposition buckets.
- Bulk outbound (transfer dispatch, negative adjustment, later sale, supplier return) consumes lots **FIFO by receipt time, then receipt-item id**. This tracing rule is recommended because PHASE-2 already reverses landed capitalization FIFO. It is a technical tracing rule, not a change of on-hand MWAC valuation.
- Transfer dispatch moves lot quantity into in-transit; receive places it at destination; in-transit reverse restores it to source.
- Supplier returns continue to use PHASE-2 layer remaining for commercial/landed release. Lot remaining and layer remaining must reconcile for returned quantity.

**At a bulk capitalize event** for layer landed cents `L`:

1. PHASE-2 still computes line/layer `delta` and posting-layer links. Those purchasing records stay unchanged.
2. Determine current disposition quantities of that layer’s not-yet-returned quantity:
   - still on hand at the receiving branch
   - on hand at other branches
   - in transit
   - sold
   - written off / adjusted out
3. Allocate `L` across those buckets with PHASE-2 largest remainder. Stable order: receiving-branch on-hand, other branches by `branch_id`, in transit by transfer id, sold, written off.
4. Apply without rewriting historical movements or journals:
   - **On hand at a branch:** append a zero-qty valuation event; increase that branch/variant `inventory_value_cents` by the bucket cents; MWAC rises; `valuation_seq` advances under the balance lock.
   - **In transit:** increase that transfer line’s frozen in-transit value by the bucket cents. Destination later receives commercial frozen value **plus** this landed increment.
   - **Sold:** do **not** rewrite the sale movement or original COGS journal. **[Owner decision C-B9]** posts either a current-period COGS catch-up or a landed consumption variance. U4 remains the sold-unit policy for serials; bulk consumed qty needs the same explicit choice.
   - **Written off:** do **not** rewrite the adjustment movement. C-B9 analogously chooses catch-up loss vs variance.
5. Company inventory / COGS / variance must absorb exactly `L`. No cent is dropped.

**Serialized path.** Specific identification already names the unit. Apply landed cents to that unit’s `serial_units.cost` if the unit is `in_stock` at any branch or `in_transit`. Do not rewrite `sold` units while U4 remains “do not rewrite sold COGS”. `adjusted_out` units follow C-B9 / write-off policy; until decided, do not silently add cost to a unit that is no longer an asset.

**Worked bulk example.** Receive 10 at branch A, commercial 1,000 cents. Transfer 4 to branch B and receive them. Finalize landed 500 cents; no supplier return.

- PHASE-2 `inventory_now` = 500.
- Disposition: 6 still at A, 4 at B.
- Allocate 500 across 10: 300 to A, 200 to B.
- A on-hand value += 300; B on-hand value += 200.
- Do **not** add 500 to A’s remaining 6 units.

If instead those 4 had been sold, 300 still go to A on-hand and 200 wait on C-B9.

**If C-B9 is left undecided at P5 implementation time**, the enforceable restriction is: `FinalizePurchaseExpense` **rejects** a bulk or serial capitalize that has any sold or written-off disposition, and rejects transfer/in-transit disposition until the lot-trace tables exist. That restriction is a gate, not a silent capitalization into remaining on-hand.

C-B5 is now the disposition-attribution design above. It is recommended technical design, not owner-approved. C-B9 is the new owner decision for consumed-portion accounting.

---

## 5. Delivery sequence and beta acceptance

### 5.1 Sequencing

**Preserve** PHASE-2 decision #1: Purchasing operational gates before the posting engine; P7 is **not** moved before P4.

```
Docs: P0 review (still not approved) + this design review
  → P1 → P2 → P3 → P4 (receive writes MWAC inbound values and receipt lots)
  → P5 basic landed (disposition attribution; restricted where U13/U14/U17 require)
  → P6 returns (C-B6 before bulk return valuation/GL)
  → P7 posting engine + periods (D4) + role mappings (U5)
  → B2-INVGL additive openings/adjustments/transfers posting (D3)
  → P8 payments → P9 reports
  → Phase 3 POS/sales only after §5.8 accounting foundation, including period protection and costing
```

Phase 3 blueprint documentation may proceed in parallel. POS implementation stays behind accounting.

See §1.6 for the precise pre-implementation gates.

### 5.2 Acceptance criteria (additive to BETA-SCOPE-RECONCILIATION §8)

**Costing**

1. Serialized unit cost is unchanged by transfer out/in, and sale COGS equals that cost.
2. Opening or positive inbound without required cost is rejected; unknown historical serial cost is rejected.
3. Bulk average is independent per branch and variant: a receipt at branch A does not change branch B's average.
4. Negative bulk adjustment decreases quantity and value at the pre-issue average (per confirmed C-B1); operator cost is not used.
5. When bulk quantity reaches zero, inventory value is zero.
6. Replay of valuation records in `valuation_seq` order reconstructs quantity and value.
7. Cost-less on-hand bulk cannot be issued (until C-B3 cutover).
8. Intermediate MWAC products are computed with NUMERIC/BCMath and overflow is rejected.

**Inventory accounting**

9. Opening, adjustment, transfer dispatch/receive/reverse each produce exactly one balanced journal after GL go-live; retry does not duplicate.
10. Forced poster failure rolls back stock.
11. Inventory module still has no Accounting import (architecture test).
12. StockLedger remains the only writer of stock tables.
13. In-transit value equals frozen dispatch value plus any later in-transit landed increment, and is counted once in company inventory.
14. Exact-value compensation, when accepted, restores original quantity and original value delta; otherwise it is rejected.

**Periods**

15. Posting into a closed period is rejected; stock and journals unchanged.
16. Close and reopen write append-only audit events; unauthorized users cannot close or reopen.
17. Posted journals in a closed period cannot be edited or deleted.
18. Reversal policy matches the owner-confirmed C-P10 rule.

**Landed costs**

19. Default line-value allocation and largest remainder match PHASE-2 fixtures.
20. Zero-weight finalize without override is rejected.
21. `supplier_ap` finalize recognizes full AP once (U16 A); capitalization does not change AP.
22. Restricted funding/disposition/credit-note paths are rejected with no partial stock or ledger rows.
23. Landed cents follow current disposition; they are not all added to receiving-branch remaining stock after transfers, in-transit moves, sales, or write-offs.
24. Historical movements and journals are not rewritten by later landed capitalization.

**Supplier returns**

25. Commercial waterfall amounts equal PHASE-2 layer commercial cents.
26. Inventory decreases by D1 carrying value.
27. Any difference posts only to the C-B6 variance role after that treatment and its U5 mapping are confirmed; no unexplained plug.

**Cross-cutting**

28. Branch isolation on openings, adjustments, transfers, and journals.
29. Concurrency: two outbound bulk issues on the same balance cannot oversell quantity or value; two receives cannot double-apply inbound value.
30. Inventory valuation (serial costs + bulk MWAC + in-transit) reconciles to Inventory GL by branch and company after go-live.
31. Existing Stage 1B quantity tests remain green except where an approved additive cost rule intentionally changes validation (e.g. bulk cost now required).

---

## 6. Decision register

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

### 6.3 Affected C-items after 2026-12-27 refinement

None of these rows is owner-approved by this refinement.

| ID | Classification | Recommendation / status | Blocks |
|----|----------------|-------------------------|--------|
| C-B0 | Recommended technical | Store value + `valuation_seq` on `stock_balances` | P4 implementation until accepted or replaced |
| C-B1 | Recommended technical + financial rounding confirmation | Floor outbound; owner should confirm because COGS timing changes | P4 money-bearing outbound |
| C-B2 | MWAC invariant | Zero qty ⇒ zero value; residual on last issue | P4 |
| C-B3 | Owner decision | Cost-less stock cutover; reject-until-valued until decided | P4 outbound of existing unvalued bulk |
| C-B4 | Recommended technical | Header lock, then balances in `(branch_id, variant_id)` order | P4 concurrent transfers |
| C-B5 | Recommended technical | Disposition attribution of landed cents; earlier “add all to current on-hand” withdrawn | P5 |
| C-B6 | Owner decision | Confirm MWAC vs commercial variance treatment; U5 maps the account | P6 GL / bulk return valuation |
| C-B7 | D1 consequence | Freeze transfer dispatch value; restore same cents on receive/reverse | Transfer valuation; GL still needs C-A3 |
| C-B8 | Owner decision | Bulk sales-return restock cost; B9 still open | Sales returns |
| C-B9 | Owner decision (**new**) | Consumed/written-off landed cents: COGS/loss catch-up vs variance. Until decided, P5 may reject finalize after consumption | P5 if consumption occurred |
| C-B10 | Owner decision (**new**) | Compensation: exact original value vs current MWAC. Recommend exact reverse when feasible | B2-INVGL / correction valuation |
| C-S1 | Owner decision | Zero serial acquisition cost | Serialized openings |
| C-S2 | D1 consequence | Sale COGS = identified serial cost. Sales workflow still unauthorized | None for costing method |
| C-S3 | Proposal | Sales-return serial restock at original cost; B9 open | Sales returns |
| C-A1 | Proposal | Inventory Action orchestrates poster | B2-INVGL |
| C-A2 | Owner decision | Opening/adjustment roles | B2-INVGL |
| C-A3 | Owner decision | In-transit branch dimension | Transfer GL |
| C-P0–C-P10 | Proposal / owner decision as already labelled in §3 | Period mechanics vs policy | P7 |
| C-L1 | Owner decision | Landed category list | P5 only if a closed list is required |

### 6.4 Explicitly not approved by this task

Cash Flow Statement in or out of beta; audit-trail implementation; tax; CoA codes and mappings; landed funding sources and counter-accounts; supplier opening-balance settlement (U20); debit supplier openings (U10); customer/AR policies; POS commercial rules; C-B1 / C-B3 / C-B6 / C-B8 / C-B9 / C-B10; moving P7 before P4; P0 approval; P1 authorization.

---

## 7. Implementation authorization

None. No code, migrations, tests, packages, or configuration. Gate P0 is not approved. Gate P1 is not started and not authorized.

---

## 2. Actual diffs

### docs/BETA-COSTING-ACCOUNTING-DESIGN.md

```diff
--- /tmp/sm-remediation-pre/BETA-COSTING-ACCOUNTING-DESIGN.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/docs/BETA-COSTING-ACCOUNTING-DESIGN.md	2026-12-27 01:20:22
@@ -1,6 +1,7 @@
 # Stock Manager — Beta Costing, Inventory Accounting, Periods, and Landed-Cost Design
 
 **Date:** 2026-12-26  
+**Refined:** 2026-12-27 (ChatGPT design-review findings; documentation only)  
 **Status:** Documentation and technical-design only. Incorporates the five owner decisions approved on 2026-12-26. Does **not** approve Gate P0, does **not** authorize Gate P1, and does **not** settle any decision that was not in those five approvals.  
 **Depends on:** [`docs/BETA-SCOPE-RECONCILIATION.md`](BETA-SCOPE-RECONCILIATION.md), [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md), [`docs/MASTER-SRS.md`](MASTER-SRS.md), Stage 1B Inventory (frozen).  
 **Does not replace:** PHASE-2-PLAN as the purchasing/supplier blueprint; this document is the authoritative costing and period-control design, and the additive Inventory–Accounting integration design.
@@ -11,9 +12,11 @@
 |-------|---------|
 | **[Approved 2026-12-26]** | One of the five owner decisions. Binding for design. |
 | **[Existing]** | Current Stage 1B code or an already documented Phase 2 rule. |
-| **[Proposal]** | Design treatment that follows from an approval but was **not** itself approved. Requires owner confirmation before implementation. |
+| **[Recommended technical]** | Inventory/Accounting implementation choice recommended here. Not an owner-policy approval. Implementation still requires separate authorization. |
+| **[Proposal]** | Design treatment that follows from an approval but was **not** itself approved. Requires owner confirmation before implementation where marked as blocking. |
 | **[Owner decision]** | Unresolved. This document does not choose. |
 | **[Restricted]** | Unsupported until a named decision or explicit restricted-scope authorization. |
+| **[D1 consequence]** | Direct implication of approved costing. Not a new owner decision. Sales/POS implementation remains unauthorized until its own gate. |
 
 ---
 
@@ -21,8 +24,8 @@
 
 | # | Decision | What it does **not** decide |
 |---|----------|-----------------------------|
-| D1 | Serialized IMEI devices: specific identification using each serial unit's actual acquisition cost. Bulk stock: perpetual moving weighted-average costing, independently per branch and product variant. | Rounding remainder treatment beyond integer cents; sales-return restock cost; whether historical `unit_cost` on movements is rewritten (it is not). |
-| D2 | Cost is mandatory for opening stock, purchases, and positive adjustments. Negative adjustments consume stock at the current moving-average cost. | Treatment of existing cost-less bulk rows already in the database; whether a positive adjustment may use current average instead of a supplied cost (approval says cost is mandatory, so a supplied cost is required). |
+| D1 | Serialized IMEI devices: specific identification using each serial unit's actual acquisition cost. Bulk stock: perpetual moving weighted-average costing, independently per branch and product variant. | Sales-return restock policy (B9 / C-B8 / C-S3). Historical movement `unit_cost` is not rewritten. |
+| D2 | Cost is mandatory for opening stock, purchases, and positive adjustments. Negative adjustments consume stock at the current moving-average cost. | Treatment of existing cost-less bulk rows already in the database (C-B3). |
 | D3 | Design a separate, additive integration for opening stock, adjustments, and transfers. Preserve existing Inventory behaviour and architecture. Do not redesign Inventory or replace `StockLedger` as the sole stock writer. | Account codes, opening-equity mapping, in-transit account, whether posting is live from first GL go-live or back-posted. |
 | D4 | Include accounting periods and closed-period posting protection in beta scope. | Fiscal year, period granularity, company-wide vs per-branch periods, close/reopen permissions, backdating policy, reversal dating. |
 | D5 | Include basic landed costs in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval. | U4, U9, U11, U13, U14, U17, U18; eligible category catalog; third-party creditors beyond the existing `supplier_ap` design. |
@@ -38,11 +41,12 @@
 **[Approved D1/D2]** plus **[Existing]** Stage 1B facts:
 
 - Quantity: bulk `numeric(18,3)` (integer milli-units in costing arithmetic); serialized ±1.000.
-- Money in Inventory today: `DecimalString::money` — non-negative decimal string, at most 2 places, **floats rejected**.
-- `serial_units.cost` is **NOT NULL**. Serialized openings already require `unit_cost`.
+- Money in Inventory today: `DecimalString::money` — non-negative decimal string, at most 2 places, **floats rejected**. Current validator has **no maximum digit length**.
+- `serial_units.cost` is **NOT NULL**. Serialized openings already require `unit_cost`. Existing column is `decimal(18,2)`.
 - Bulk openings, bulk adjustments, bulk transfer movements, and `stock_balances` currently have **no** carrying-value field. Bulk `unit_cost` is nullable. Transfer dispatch/receive currently pass **no** `unit_cost` for bulk (`DispatchStockTransfer`, `ReceiveStockTransfer`).
 - `StockLedger` is the sole writer of `stock_movements`, `stock_balances`, and serial location/status.
-- Movements are append-only (PostgreSQL trigger). Corrections are new movements.
+- Movements are append-only (PostgreSQL trigger) and currently require `quantity <> 0`.
+- `occurred_at` may be caller-supplied; it is not a proven valuation-application order.
 
 **Invariants after costing is implemented** (additive; quantity rules unchanged):
 
@@ -50,7 +54,8 @@
 2. Serialized on-hand value at a branch = Σ `serial_units.cost` of units `in_stock` at that branch. Serial `cost` is not rewritten by transfer, sale, or return.
 3. Company inventory value = Σ branch on-hand values + Σ in-transit transfer values (§2.6). Company-wide pooling of bulk averages across branches is forbidden.
 4. Catalog `product_prices.reference_cost` never drives valuation ([Existing] PHASE-1 §3).
-5. No binary floating point. All money arithmetic is integer cents (Phase 2 `app/Support/Money` when introduced; Inventory may keep decimal-string storage).
+5. No binary floating point. All money arithmetic is exact integer cents or exact decimal strings. Intermediate products use arbitrary-precision arithmetic (§1.3.2a).
+6. When bulk quantity is zero, bulk inventory value is zero (§1.3.3).
 
 ### 1.2 Serialized inventory — specific identification
 
@@ -59,17 +64,17 @@
 | Event | Cost treatment | Status |
 |-------|----------------|--------|
 | Opening | Operator-supplied acquisition cost → `serial_units.cost`. Required. If the historical cost is unknown, the opening is **rejected**; the system does not invent a cost, use catalog `reference_cost`, or default to zero. | Cost required is **[Existing]** for serialized openings. “Reject unknown cost / do not invent” is **[Approved D1]** (“Do not invent historical acquisition costs”). Zero-cost opening: **[Owner decision C-S1]** — current code allows `0.00`; approval requires actual acquisition cost, which may legitimately be zero only if that was the actual cost. |
-| Purchase receipt | `serial_units.cost` = commercial unit cost, plus landed cents later applied to that unit ([Existing] PHASE-2 §6.2 / §7.1). | Landed application remains as designed, subject to D5 unresolved items. |
+| Purchase receipt | `serial_units.cost` = commercial unit cost, plus landed cents later applied to that unit ([Existing] PHASE-2 §6.2 / §7.1). | Landed application remains as designed, subject to D5 unresolved items and §4.5. |
 | Positive adjustment (found unit) | Create unit with supplied acquisition cost. Required. | **[Approved D2]** |
 | Negative adjustment (write-off) | Consume at `serial_units.cost`. Do **not** use a bulk average. Movement records that cost. | Follows D1. Current code already copies `serial_units.cost` onto the movement when `unit_cost` is omitted. |
 | Transfer dispatch | Unit leaves source at unchanged `serial_units.cost`. Cost is **not** recomputed. | **[Approved D1]** preserve through transfers. |
 | Transfer receipt | Destination receives the same unit at the same `serial_units.cost`. | Same. |
 | Transfer reverse to source | Same unit, same cost, back to source. | Same. |
 | Supplier return | Unit leaves at its **current** `serial_units.cost` (commercial + any capitalized landed). Purchasing still computes commercial vs landed legs per PHASE-2 §7. | Inventory cost identity is D1. Commercial waterfall remains PHASE-2. |
-| Sale | COGS = that unit's `serial_units.cost` at issue. Cost stays on the unit after `sold` for audit and possible return. | **[Proposal C-S2]** — D1 implies specific identification at sale; the sale workflow itself is not implemented and POS remains behind accounting (SRS §15). |
+| Sale | COGS = that unit's `serial_units.cost` at issue. Cost stays on the unit after `sold` for audit and possible return. | **[D1 consequence]** Specific identification means the identified unit's carrying cost is the sale COGS. POS/sales workflow remains unauthorized until its own gate (SRS §15). C-S2 is reclassified accordingly (§6.3). |
 | Sales return | Restock the **same** serial at its original `serial_units.cost`. Never revalue to current average. | **[Proposal C-S3]** — restock vs quarantine is still B9. |
 
-**Landed-cost update of serial cost.** PHASE-2 already updates eligible `in_stock` serial costs when landed amounts capitalize, and **does not** rewrite sold units (U4). That is compatible with specific identification **if** U4 stays “do not rewrite sold-unit COGS”. U4 remains **[Owner decision]**.
+**Landed-cost update of serial cost.** PHASE-2 already updates eligible `in_stock` serial costs when landed amounts capitalize, and **does not** rewrite sold units (U4). A serial that was transferred after receipt and is `in_stock` at another branch remains eligible: the unit identity, not the original receipt branch, carries the cost. An `in_transit` serial is the same unit; §4.5 requires the landed increment to follow that unit. Sold / `adjusted_out` units stay under **U4** / write-off policy and are **not** silently rewritten.
 
 **Forbidden:** averaging serial costs into a branch/variant average; using catalog reference cost as acquisition cost; back-filling missing historical cost from later purchases.
 
@@ -77,27 +82,24 @@
 
 **[Approved D1]** One average per `(branch_id, product_variant_id)`. Branches never share an average.
 
-#### 1.3.1 Required data **[Proposal C-B0]** (schema not created in this task)
+#### 1.3.1 Required data **[Recommended technical C-B0]** (schema not created in this task)
 
-Per bulk balance row (additive columns on `stock_balances`, or a 1:1 valuation row owned by Inventory — **[Owner decision C-B0]** which shape; either keeps Inventory independent of Accounting):
+**Recommendation:** store valuation on the existing `stock_balances` row.
 
 | Field | Meaning |
 |-------|---------|
 | `quantity` | **[Existing]** on-hand qty, `numeric(18,3)` |
-| `inventory_value_cents` | On-hand carrying amount, integer cents, `≥ 0` |
+| `inventory_value_cents` | On-hand carrying amount, integer cents, `≥ 0`. Recommended storage: PostgreSQL `NUMERIC(24,0)` |
+| `valuation_seq` | Per-balance monotonic sequence, assigned while holding the balance lock (§1.3.6) |
 | `average_unit_cost` | **Derived, never stored as source of truth:** `inventory_value_cents / quantity`. Display may show 2–4 decimals; **issues use value and quantity, not a rounded stored average.** |
 
-Per append-only `stock_movements` row, additive valuation snapshot (quantity history already exists):
+**Why this shape:** Gate 2 already locks the `stock_balances` row for quantity. Putting value and `valuation_seq` on that same row means one `FOR UPDATE` covers quantity, value, and history order. A 1:1 sibling valuation table would need a second lock or a documented lock pairing and could drift from quantity. Either shape can stay Inventory-owned and independent of Accounting; the balance-row shape is the recommended routine schema choice. This is **not** an owner-policy decision. Implementation remains unauthorized until a later additive Inventory change is approved.
 
-| Field | Meaning |
-|-------|---------|
-| `unit_cost` | **[Existing]** nullable decimal. After costing: inbound = inbound unit cost supplied; outbound = issue unit cost used (derived from value/qty at issue, for audit). Not used to recompute later averages. |
-| `value_delta_cents` | Signed cents applied to on-hand value by this movement. **[Proposal]** |
-| `value_after_cents` | On-hand value after this movement. **[Proposal]** Enables history without rewriting prior rows. |
+Receipt **layers** in Purchasing remain operational records for commercial/landed **traceability and supplier returns** (PHASE-2 §4.4, §7.1). They are **not** the on-hand bulk carrying-amount method after D1. PHASE-2 §6.2 “cost-basis report = Σ open layers” is the **pre-D1** purchasing report. After D1, on-hand bulk valuation for inventory and GL is the moving average.
 
-Receipt **layers** in Purchasing remain operational records for commercial/landed **traceability and supplier returns** (PHASE-2 §4.4, §7.1). They are **not** the on-hand bulk carrying-amount method after D1. PHASE-2 §6.2 “cost-basis report = Σ open layers” is the **pre-D1** purchasing report. After D1, on-hand bulk valuation for inventory and GL is the moving average. How layer remaining cents relate to MWAC on-hand value is **[Owner decision C-B6]** (see §1.5 supplier return).
+Purchasing layer `quantity_remaining` is reduced by **supplier returns only**. It is **not** reduced by transfers, write-offs, or later sales. Landed capitalization therefore cannot treat layer remaining quantity as current physical location (§4.5).
 
-#### 1.3.2 Exact calculation **[Proposal C-B1]**
+#### 1.3.2 Exact calculation
 
 All quantities in integer **milli-units** (`q_milli`). All money in integer **cents**. No floats.
 
@@ -114,9 +116,9 @@
 | Source | Extended cents |
 |--------|----------------|
 | Purchase receipt | PHASE-2 §7.1 `receipt_value_i` (cumulative `roundHalfUp(unit_cost_cents × R_after / 1000) − booked`). **[Existing Phase 2 rule]** |
-| Opening / positive adjustment | `roundHalfUp(unit_cost_cents × q_milli / 1000)` using the same PHASE-2 half-up function. Cost mandatory, `unit_cost_cents ≥ 0`. **[Proposal]** reuse existing rounding; owner has not separately approved this inbound rounding for openings/adjustments. |
+| Opening / positive adjustment | `roundHalfUp(unit_cost_cents × q_milli / 1000)` using the same PHASE-2 half-up function. Cost mandatory, `unit_cost_cents ≥ 0`. **[Recommended technical]** reuse the existing Phase 2 inbound rounding already specified for receipts. |
 | Transfer receipt (bulk) | The **frozen dispatch value** of that transfer line (§1.5). Not the destination's prior average. |
-| Landed capitalization on bulk on-hand | Add capitalized cents to `inventory_value_cents` with **no** quantity change. Average rises. **[Proposal C-B5]** Compatible with D1+D5; the interaction of MWAC with PHASE-2 layer landed fields needs owner confirmation (C-B6). |
+| Landed capitalization | **Not** “add all capitalized cents to current receiving-branch on-hand”. See §4.5. |
 
 **Outbound** (negative adjustment, transfer dispatch, sale, supplier return of bulk):
 
@@ -124,105 +126,212 @@
 if qty_after = 0:
     value_out_cents = value_before          # exhaust residual cents; value_after = 0
 else:
-    # proportional issue; conserve cents
     value_out_cents = floor( (value_before * q_milli) / qty_before )
-    # remainder policy: see C-B1 below
 value_after = value_before - value_out_cents
 ```
 
-**[Owner decision C-B1] Rounding remainder on partial outbound.** `floor` leaves up to `qty_before − 1` “unallocated” micro-remainders across successive issues; the residual is fully cleared when quantity hits zero. Alternative: `roundHalfUp` of `(value_before × q_milli) / qty_before`, with a guard that `value_out` never exceeds `value_before` and never drives `value_after` negative. This document does **not** pick one. Both conserve total cents over the life of a quantity pool **if** the zero-quantity rule below is kept.
+**[Recommended technical C-B1] Partial outbound algorithm: floor / truncate toward zero.**
 
-**Negative adjustment [Approved D2]:** consume at the **current** moving-average cost, i.e. the outbound formula above. The operator does **not** supply a cost on a bulk negative adjustment. Current Stage 1B still allows a nullable `unit_cost` on negative bulk adjustments; that input is ignored for valuation once D2 is implemented (**[Proposal]**; changing the form is an additive Inventory change requiring separate implementation approval).
+- Deterministic for identical `(value_before, q_milli, qty_before)`.
+- `value_out_cents ≤ value_before` and `value_after ≥ 0` without an extra clamp.
+- Residual cents stay in remaining stock and are fully cleared when quantity reaches zero (§1.3.3).
+- Alternative considered: `roundHalfUp((value_before × q_milli) / qty_before)` with guards that `value_out` never exceeds `value_before` and never drives `value_after` negative. Half-up can assign the leftover cent earlier; over a full pool both conserve cents if the zero-quantity rule is kept.
+- **Quantified consequence of floor:** each partial issue may leave up to 1 cent more in remaining stock than half-up would. Across successive issues the under-allocated amount is at most `qty_before − 1` micro-remainders in aggregate only in the sense of repeated flooring; the entire residual is recognized on the issue that brings quantity to zero.
+- **Owner confirmation:** choosing floor vs half-up changes the timing of COGS / transfer / write-off cents. That timing is a financial rounding policy. This document **recommends floor** and does **not** mark C-B1 owner-approved. Implementation of money-bearing outbound must not start until the owner confirms floor or replaces it.
 
-#### 1.3.3 Quantity reaches zero **[Proposal C-B2]**
+**Negative adjustment [Approved D2]:** consume at the **current** moving-average cost, i.e. the outbound formula above. The operator does **not** supply a cost on a bulk negative adjustment. Current Stage 1B still allows a nullable `unit_cost` on negative bulk adjustments; that input is ignored for valuation once D2 is implemented (**[Recommended technical]**; changing the form is an additive Inventory change requiring separate implementation approval).
 
+**Bulk sale COGS [D1 consequence]:** COGS equals the MWAC `value_out_cents` of that branch/variant issue. The costing method is approved. Sales workflow authorization remains separate.
+
+#### 1.3.2a Exact arithmetic and overflow safety **[Recommended technical]**
+
+Signed 64-bit multiplication is **not** assumed safe.
+
+Example bounds from existing quantity storage `numeric(18,3)`:
+
+- Maximum stored quantity ≈ `999_999_999_999_999.999` → `qty_milli ≤ 10^18 − 1`.
+- `inventory_value_cents` has no Stage 1B column today. If value reached `10^16` cents and `qty_milli` reached `10^15`, the product `value_before × q_milli` is `10^31`, which overflows signed 64-bit (`~9.22×10^18`) and unsigned 64-bit.
+
+**Required arithmetic location and method:**
+
+| Step | Representation | Where |
+|------|----------------|-------|
+| Input money | Decimal string, scale ≤ 2; reject floats | Existing Inventory `DecimalString::money`; Phase 2 `app/Support/Money` integer cents when introduced |
+| Input / stored quantity | Decimal string scale 3 / `numeric(18,3)` | Existing |
+| Stored carrying amount | Integer cents in `NUMERIC(24,0)` | Recommended C-B0 |
+| Intermediate product `value_before × q_milli` | BCMath decimal string, scale 0, or PostgreSQL `NUMERIC` expression | Application costing service called by `StockLedger`; never PHP `int` multiply, never SQL `bigint * bigint` |
+| Division / floor | BCMath `bcdiv(..., 0)` after exact multiply, or `NUMERIC` division toward −∞ for non-negative operands | Same |
+| Inbound `roundHalfUp` | Existing PHASE-2 integer formula on cents and milli-units | Same |
+| Result storage | Integer cents fitting `NUMERIC(24,0)` | Reject the whole transaction if the result would exceed storage or if any operand is negative where forbidden |
+
+**Validation before write:**
+
+- Reject non-integer cents, scale > 2, floats, and negative inbound costs.
+- Reject a unit cost or extended value that cannot be stored in the recommended numeric bounds.
+- Reject any computed `value_after < 0` or `qty_after < 0`.
+- Do not “fix” overflow by wrapping, saturating, or switching to float.
+
+`NUMERIC(24,0)` holds values up to `10^24 − 1` cents. Combined with quantity `numeric(18,3)`, the product still exceeds 64-bit, which is why intermediate math must be `NUMERIC`/BCMath even when stored columns look small.
+
+#### 1.3.3 Quantity reaches zero **[Recommended technical C-B2]** — MWAC invariant
+
 When `qty_after = 0`:
 
 - `value_out_cents = value_before`
 - `value_after = 0`
 - No residual cents remain on a zero-quantity balance.
 
-If a later inbound occurs, the new average is determined solely by that inbound (standard MWAC restart).
+This is a mathematical consequence of perpetual average costing, not an optional proposal. A zero-quantity row with non-zero value is a defect and fails reconciliation. If a later inbound occurs, the new average is determined solely by that inbound (standard MWAC restart).
 
-A zero-quantity row with non-zero value is a defect and fails reconciliation.
-
 #### 1.3.4 Existing cost-less stock **[Owner decision C-B3]** — not decided
 
 **[Existing]** Local/demo and any operational bulk openings/adjustments/transfers may have quantity with `unit_cost` NULL and no `inventory_value_cents`.
 
 This design **does not invent** historical costs. Until C-B3 is decided, the safe operational rule for any future implementation is:
 
-- **Reject** any new outbound (negative adjustment, transfer dispatch, sale, supplier return) of a bulk balance that has quantity &gt; 0 and no established inventory value.
+- **Reject** any new outbound (negative adjustment, transfer dispatch, sale, supplier return) of a bulk balance that has quantity > 0 and no established inventory value.
 - **Reject** any new inbound that would blend into an unvalued balance, until that balance is valued by an owner-approved cutover.
 - Do not default missing cost to `0.00` (zero is a real cost only when explicitly supplied).
 
 Cutover options (none selected): (a) owner-authorized valuation document with evidenced cost per branch/variant; (b) reject go-live until every on-hand bulk balance is valued; (c) other owner-specified method. Catalog `reference_cost` is not an acceptable silent source.
 
-#### 1.3.5 Concurrency (PostgreSQL) **[Proposal]**, extending **[Existing]** Gate 2 locking
+#### 1.3.5 Concurrency and lock order **[Recommended technical C-B4]**
 
 Every bulk valuation change runs in the **same database transaction** as the quantity change:
 
 1. `BranchContext` operate check (unchanged).
 2. Ensure balance row: `INSERT … ON CONFLICT (branch_id, product_variant_id) DO NOTHING`.
-3. `SELECT … FOR UPDATE` that balance row. This lock covers **quantity and value**.
-4. Re-read `quantity` and `inventory_value_cents` after the lock.
-5. Compute inbound/outbound cents with the approved/proposed formulas.
-6. `StockLedger` writes the append-only movement (including valuation snapshot) and updates quantity **and** value.
-7. Commit, or roll back everything.
+3. `SELECT … FOR UPDATE` that balance row. This lock covers **quantity, value, and `valuation_seq`**.
+4. Re-read those fields after the lock.
+5. Compute inbound/outbound cents with the recommended exact arithmetic.
+6. Increment `valuation_seq` and persist it on the valuation event / movement snapshot.
+7. `StockLedger` writes the append-only movement (including valuation snapshot) and updates quantity **and** value.
+8. Commit, or roll back everything.
 
-Serialized operations continue to lock the `serial_units` row then the balance row ([Existing] order: serial lock inside `moveSerializedUnit*`; balance lock after). Bulk transfers lock source then destination in a documented order to avoid deadlocks: **[Proposal C-B4]** lock lower `branch_id` first, then higher, then variant — owner/implementer may substitute another total order if proven deadlock-free. Receive currently locks the transfer header then destination balances; dispatch locks source. A transfer never updates two branches' bulk value without both locks.
+Serialized operations continue to lock the `serial_units` row then the balance row ([Existing] order: serial lock inside `moveSerializedUnit*`; balance lock after).
 
-Idempotency of openings remains the existing `(branch_id, idempotency_key)` rule. Purchase receive/return keep PHASE-2 §4.5 keys. Valuation writes participate in those same transactions so a retry cannot apply value twice.
+**Recommended deadlock-safe total order for any Action that locks more than one balance** (bulk transfer dispatch, receive, reverse; multi-line documents):
 
-#### 1.3.6 Append-only history
+1. Lock the document header first (`stock_transfers` / adjustment / receipt), matching current receive/dispatch header locking.
+2. Collect every `(branch_id, product_variant_id)` balance that the transaction will update.
+3. Lock those balance rows in ascending `(branch_id, product_variant_id)` order.
+4. Lock serialized units, if any, in ascending `serial_unit_id` **before** their branch balances only when the existing serialized path requires the serial lock first; never lock a higher `(branch_id, variant)` and then a lower one.
 
-- Quantity history: existing immutable `stock_movements`.
-- Valuation history: **[Proposal]** immutable `value_delta_cents` / `value_after_cents` on those same rows (or an append-only sibling table keyed by `stock_movement_id`). Never UPDATE a posted movement (trigger already forbids UPDATE/DELETE).
-- Current average is always reconstructable as: start from zero (or approved cutover), replay movements in `(occurred_at, id)` order per branch/variant, and compare to the locked balance value.
-- Corrections: compensating movements with opposite quantity and the value delta computed at **correction time** for bulk (MWAC), or at the serial's unchanged cost for serialized. Historical rows stay.
+Receive currently locks the transfer header then destination balances; dispatch locks source. After the additive costing change, both paths must use the same sorted balance order so a concurrent A→B dispatch and B→A dispatch cannot deadlock. A transfer never updates two branches' bulk value without both locks.
 
+Idempotency of openings remains the existing `(branch_id, idempotency_key)` rule. Purchase receive/return keep PHASE-2 §4.5 keys. Valuation writes participate in those same transactions so a retry cannot apply value twice.
+
+#### 1.3.6 Append-only history and deterministic replay
+
+**`(occurred_at, id)` is not a proven valuation order.**
+
+- `occurred_at` is caller-supplied ([Existing] `StockLedger::recordBulkDelta`). A later-locking transaction can carry an earlier timestamp.
+- `stock_movements.id` is a global PostgreSQL sequence. Sequence assignment is not the same event as “this transaction acquired the balance lock and applied the new average”, unless the insert is proven to happen only while that lock is held **and** replay ignores `occurred_at`. Even then, a documented per-balance sequence is the auditable order.
+
+**Recommended mechanism:** while holding the balance lock, increment `stock_balances.valuation_seq` and write that number onto the valuation record. Replay and reconciliation for one `(branch_id, product_variant_id)` use `valuation_seq` ascending. Two different balances have independent sequences.
+
+Quantity history remains existing immutable `stock_movements`. Valuation history is:
+
+- immutable `value_delta_cents` / `value_after_cents` / `valuation_seq` on quantity movements, **and**
+- append-only zero-quantity `stock_valuation_events` for landed capitalization and other value-only updates, because Stage 1B currently forbids `quantity = 0` movements.
+
+Never UPDATE a posted movement (trigger already forbids UPDATE/DELETE). Current average is reconstructable by replaying valuation records in `valuation_seq` order per branch/variant and comparing to the locked balance value.
+
+Transfers touch two branch balances, each with its own `valuation_seq`. Deadlock safety is the sorted lock order in §1.3.5, not the sequence numbers. Reconciliation compares each branch independently, then adds in-transit frozen values once.
+
 ### 1.4 Operation-by-operation analysis
 
 | Operation | Serialized | Bulk | Approval state |
 |-----------|------------|------|----------------|
-| **Opening stock** | Create unit; cost required; reject missing cost; do not invent. | Qty + supplied cost required; value_in from supplied extended cost; first inbound sets the average. | Cost mandatory **[Approved D2]**. Rounding **[Proposal]**. Existing NULL-cost rows **[C-B3]**. |
-| **Purchase receipt** | New units at commercial cost; later landed may increase eligible in-stock cost. | Qty in; value_in = PHASE-2 receipt commercial cents; average recalculated. Landed later adds value, no qty (§1.3.2). | Receive path is PHASE-2 P4 (not built). Cost on purchase lines is **[Existing]** PHASE-2 (`unit_cost` on lines). MWAC inbound **[Approved D1]**. |
+| **Opening stock** | Create unit; cost required; reject missing cost; do not invent. | Qty + supplied cost required; value_in from supplied extended cost; first inbound sets the average. | Cost mandatory **[Approved D2]**. Inbound rounding **[Recommended technical]**. Existing NULL-cost rows **[C-B3]**. |
+| **Purchase receipt** | New units at commercial cost; later landed may increase eligible unit cost (§4.5). | Qty in; value_in = PHASE-2 receipt commercial cents; average recalculated. Also create Inventory receipt-lot remaining for later landed attribution. | Receive path is PHASE-2 P4 (not built). Cost on purchase lines is **[Existing]** PHASE-2. MWAC inbound **[Approved D1]**. |
 | **Positive adjustment** | New unit; acquisition cost required. | Qty in; supplied cost required; blend into average. | **[Approved D2]** |
-| **Negative adjustment** | Out at `serial_units.cost`. | Out at current MWAC; no operator cost. | Bulk **[Approved D2]**. Serial follows D1. |
-| **Transfer dispatch** | Unit out; cost unchanged; in transit. | Qty out at source MWAC; freeze `transfer_line_value_cents` = value_out; source average of **remaining** stock unchanged except residual-cent effects of the issue formula. | Value freeze **[Proposal C-B7]**. Serial cost preserve **[Approved D1]**. |
-| **Transfer receipt** | Unit in at same `serial_units.cost`. | Qty in at destination; value_in = frozen dispatch value; destination average recalculated. | **[Proposal C-B7]** |
-| **Transfer reverse (in transit → source)** | Unit back; same cost. | Source qty and value restored by the **frozen** dispatch value (not a new average issue). | **[Proposal C-B7]** so reverse cannot create or destroy value. |
-| **Supplier return** | Unit out at current serial cost; PHASE-2 commercial/landed legs unchanged. | Qty out. **Conflict:** PHASE-2 return commercial amount is the **receipt-layer** remaining cents (§7.1), while D1 on-hand carrying amount is MWAC. Inventory value decrease vs supplier/GRNI amount may differ. | Inventory qty path **[Existing]** P6 design. Valuation difference **[Owner decision C-B6]**. Do not silently post a variance. |
-| **Sales issue** | COGS = serial cost **[Proposal C-S2]**. | Qty out at current MWAC; COGS = value_out. | Method follows D1; sales not built; POS after accounting. |
+| **Negative adjustment** | Out at `serial_units.cost`. | Out at current MWAC; no operator cost. Consume receipt lots FIFO for later landed attribution. | Bulk **[Approved D2]**. Serial follows D1. |
+| **Transfer dispatch** | Unit out; cost unchanged; in transit. | Qty out at source MWAC; freeze dispatch value; consume receipt lots FIFO and carry lot identity in transit. | Value freeze **[D1 consequence / C-B7]**. Serial cost preserve **[Approved D1]**. |
+| **Transfer receipt** | Unit in at same `serial_units.cost`. | Qty in at destination; value_in = frozen dispatch value; destination average recalculated; destination receives the carried lots. | **[D1 consequence / C-B7]** |
+| **Transfer reverse (in transit → source)** | Unit back; same cost. | Source qty and value restored by the **frozen** dispatch value (not a new average issue). Restore carried lots to source. | **[D1 consequence / C-B7]** so reverse cannot create or destroy value. |
+| **Supplier return** | Unit out at current serial cost; PHASE-2 commercial/landed legs unchanged. | Qty out at current MWAC. Commercial supplier amount remains PHASE-2 layer cents. Difference reconciles through a variance role (§1.7). | Inventory qty path **[Existing]** P6 design. Variance **role/account** **[Owner decision C-B6 / U5]**. Do not alter the supplier-ledger waterfall. |
+| **Sales issue** | COGS = serial cost **[D1 consequence]**. | Qty out at current MWAC; COGS = value_out **[D1 consequence]**. | Method follows D1; sales not built; POS after accounting. |
 | **Sales return** | Restock same serial at original cost **[Proposal C-S3]**. | Qty in. Restock cost: original issue value vs current average vs sale-line frozen COGS. | **[Owner decision C-B8]**. B9 still open. Until decided, design does not pick. |
 
-Compensation adjustments ([Existing] `purpose = compensation`) follow the same cost rules as the direction of the quantity delta.
+Physical-count / write-off adjustments (`purpose = adjustment`) follow the inbound/outbound rules above. Compensation is **not** the same operation (§2.4).
 
-### 1.5 Transfer value freeze **[Proposal C-B7]**
+### 1.5 Transfer value freeze **[D1 consequence C-B7]**
 
 On bulk dispatch, persist on the transfer item (additive): `dispatched_value_cents` = value removed from source. In-transit inventory value for that line is exactly this amount (§2.6). Receipt adds the same cents at destination. Reverse adds the same cents back at source. Never recompute dispatch value at receive time.
 
+This freeze is the necessary valuation consequence of moving stock between **branch-specific** averages. Without it, destination would blend at a recomputed source average or at destination’s own average, creating or destroying company inventory value. C-B7 is therefore reclassified as a D1 technical consequence, not an optional owner preference.
+
 Serialized in-transit value = Σ `serial_units.cost` of units on the transfer.
 
-### 1.6 Decisions that must be settled before money-bearing workflows
+Account mapping and in-transit **branch dimension** remain **[Owner decision C-A3]** / U5. Those are accounting-policy choices, separate from the value freeze.
 
-Before **P4 purchase receiving** is implemented, the owner must confirm or replace:
+### 1.6 Implementation dependency gates
 
-- C-B1 outbound rounding
-- C-B3 cost-less existing stock (or accept the reject-until-valued operational rule as an explicit restricted scope)
-- C-B0 where value is stored (Inventory-owned)
+P4 may still be **designed** now. PHASE-2 order stays **P1 → P2 → P3 → P4 → P5 → P6 → P7 → B2-INVGL → P8 → P9**. POS stays behind the accounting foundation. This list does **not** move P7 before P4.
 
-Before **P6 supplier returns** that affect bulk inventory value vs layer commercial cents:
+**Before P4 receiving implementation**
 
-- C-B6
+- Recommended Inventory valuation storage (C-B0) accepted or replaced
+- Deterministic inbound/outbound arithmetic, including C-B1 confirmation and C-B2 zero-quantity invariant
+- Exact arithmetic / overflow rules (§1.3.2a)
+- Existing cost-less stock cutover or explicit reject-until-valued restriction (C-B3)
+- Concurrency, lock order (C-B4), and `valuation_seq` history guarantees
+- Inventory receipt-lot remaining created on purchase receive, and FIFO lot consumption on later outbound, so P5 can attribute landed cents (§4.5)
 
-Before **transfer GL** (not before quantity transfers, which already work):
+**Before P5 basic landed-cost implementation**
 
-- C-B7 value freeze
-- In-transit account mapping (C-A3, §2.6)
+- §4.5 landed disposition treatment (on-hand, other branch, in transit, sold, written off)
+- Supported funding-source scope: U16 `supplier_ap` path versus restricted U13 / U17 / U14 paths
+- Eligible cost categories if the owner requires a closed list (C-L1); until then do not invent a category enum as policy
+- Interaction of capitalized cents with MWAC and serial identity
+- Consumed-portion P&L treatment (C-B9) or an explicit restricted rejection of finalize after consumption
 
-P4 may still be **designed** now. Implementation of P4 that writes stock without a defined bulk inbound value would contradict D1/D2.
+**Before P6 supplier returns**
 
+- C-B6 commercial-layer versus MWAC carrying-value treatment, including the variance role (account code remains U5)
+
+**Before P7 / period controls**
+
+- Required CoA roles/mappings (U5, and U9/U11/U13 where those journals are in the posted set)
+- Period granularity and ownership (C-P2 / C-P3 / B15)
+- Close/reopen authority (C-P6)
+- Backdating and reversal-date policies (C-P9 / C-P10)
+
+**Before B2-INVGL**
+
+- Opening/adjustment/transfer role mappings (C-A2 / U5)
+- In-transit dimension policy (C-A3)
+- Atomic poster contract (§2.1–2.2)
+- Compensation / correction posting treatment (C-B10)
+
+### 1.7 Supplier returns: commercial layer value vs MWAC carrying value
+
+Two amounts are different and both must remain visible:
+
+| Amount | Source | Used for |
+|--------|--------|----------|
+| Commercial return value | Original receipt-layer remaining commercial cents (PHASE-2 §7.1) | Supplier sub-ledger and AP/GRNI/advance waterfall. **Unchanged.** |
+| Landed release | PHASE-2 layer landed remaining / FIFO posting-layer reversal | Landed clearing / variance per existing P6 rules |
+| Inventory carrying value removed | Serial: current `serial_units.cost`. Bulk: current branch/variant MWAC `value_out_cents` | Inventory asset decrease (D1) |
+
+**Recommended reconciliation (technical):** keep the PHASE-2 waterfall amounts exactly as specified. Credit Inventory for the D1 carrying value removed. Post the difference to a semantic variance role, proposed name `inventory_return_cost_variance`:
+
+```
+carrying_removed     = serial cost or MWAC value_out
+commercial_return    = PHASE-2 commercial return cents
+landed_released      = PHASE-2 landed release cents (0 if none)
+variance             = carrying_removed − commercial_return − landed_released
+```
+
+- If `variance > 0`: Inventory carrying value exceeded the commercial + landed amounts restored to supplier/clearing. Debit the variance role for `variance`.
+- If `variance < 0`: credit the variance role for `−variance`.
+- If `variance = 0`: no variance line.
+
+The journal still balances. Supplier AP / GRNI / advance amounts stay the PHASE-2 waterfall. Landed clearing legs stay the PHASE-2 landed rules. The design does **not** silently drop the difference and does **not** rewrite layer commercial cents to equal MWAC.
+
+**[Owner decision C-B6]:** confirm this variance treatment, or replace it. **U5** still owns the CoA code and mapping. Until C-B6 and the mapping are approved, P6 implementation that posts GL for bulk returns is blocked. Operational P6 design may proceed; it must not invent an account.
+
 ---
 
 ## 2. Inventory accounting integration (openings, adjustments, transfers)
@@ -252,7 +361,7 @@
 2. Period check (§3) — reject if posting date is in a closed period.
 3. Lock document + stock rows.
 4. `StockLedger` writes.
-5. Persist valuation snapshots.
+5. Persist valuation snapshots / valuation events.
 6. Poster writes balanced journal; sets GL-state once.
 7. Commit.
 
@@ -272,14 +381,24 @@
 
 Poster behaviour: PHASE-2 §5.6 rule 5 (`FOR UPDATE` source, `INSERT … ON CONFLICT DO NOTHING`, replay existing journal). Retry after success returns the original journal and does not move stock again (stock idempotency already holds).
 
-### 2.4 Reversal and correction
+### 2.4 Reversal, compensation, and correction
 
-- Posted openings, adjustments, and completed transfers are not deleted ([Existing] + SRS §12).
-- Adjustment correction remains a **compensation adjustment** ([Existing]), which posts its own journal.
-- Transfer reverse-in-transit ([Existing]) posts a reversing journal of the dispatch journal, using **frozen account IDs** from the original journal (PHASE-2 §5.6.1 reversal rule).
-- Completed transfer: **[Existing]** no un-receive in Gate 4. A later correction is a new transfer or adjustment — **not designed here**.
-- Never edit journal lines.
+Posted openings, adjustments, and completed transfers are not deleted ([Existing] + SRS §12). Never edit journal lines. Never UPDATE historical movements.
 
+These three cases are different:
+
+| Case | Quantity | Inventory value | Journal |
+|------|----------|-----------------|---------|
+| **New physical count / write-off** (`purpose = adjustment`) | New signed delta | Bulk outbound at **current** MWAC (D2). Bulk inbound at supplied cost (D2). Serial at unit cost. | New adjustment journal at the value actually applied now. Roles C-A2. |
+| **Correct an erroneous historical adjustment** (`purpose = compensation`) | Opposite of the original posted quantity, if still feasible | **Recommended:** reverse the original movement’s frozen `value_delta_cents`, not today’s average. If later movements mean that exact reverse would make quantity or value negative, **reject** exact compensation and require a new physical adjustment with reason. | After GL go-live, reverse the original journal amounts with frozen account IDs when exact value reverse succeeds. |
+| **Transfer reverse while goods remain in transit** | Restore source quantity | Restore the **frozen** dispatch value (C-B7). Not a new MWAC issue. | Reverse the dispatch journal using frozen accounts. |
+
+**Why compensation cannot “just use current MWAC”.** Example: opening 10 units at 100 cents (value 1,000). Later receipts blend the average to 150. A compensation that removes those 10 units at current MWAC would remove 1,500 and leave the remaining pool understated or overstated relative to the original error. Using today’s average corrects quantity and applies a *new* economic event; it does not undo the original valuation.
+
+**[Owner decision C-B10]:** confirm exact-value compensation when feasible, with reject-and-replace by a physical adjustment when not feasible. Alternative: always treat compensation as a new current-MWAC adjustment and accept that historical cost is not restored. This document recommends exact-value reverse and does **not** mark C-B10 approved.
+
+Completed transfer: **[Existing]** no un-receive in Gate 4. A later correction is a new transfer or adjustment — not an un-receive.
+
 ### 2.5 Branch dimensions and role mapping — codes not assumed
 
 Journal lines for these documents carry `branch_id` of the stock effect. Company-wide (NULL branch) is **not** used for branch stock.
@@ -293,8 +412,10 @@
 | `opening_inventory_clearing` or reuse `opening_cutover_clearing` | Opening stock credit side | **[Owner decision C-A2]** which clearing/equity role. Not decided |
 | `inventory_adjustment_gain` | Positive adjustment credit | **[Owner decision C-A2]** |
 | `inventory_adjustment_loss` | Negative adjustment debit | **[Owner decision C-A2]** |
+| `inventory_return_cost_variance` | Supplier-return MWAC vs commercial/landed difference | **[Proposal]** name only; C-B6 / U5 pending |
+| `landed_cost_consumption_variance` or COGS catch-up role | Landed cents belonging to already consumed/written-off qty | **[Owner decision C-B9]** / U5 / U4 pending |
 
-**Do not** post openings to a guessed equity account, adjustments to a guessed P&L account, or transfers through a guessed clearing account.
+**Do not** post openings to a guessed equity account, adjustments to a guessed P&L account, transfers through a guessed clearing account, or return/landed differences to a guessed variance account.
 
 Draft journals (amounts from Inventory valuation, never recomputed by Accounting):
 
@@ -306,6 +427,7 @@
 | Transfer dispatch | `inventory_in_transit` (see C-A3 branch) | `inventory` (source) | frozen transfer value |
 | Transfer receive | `inventory` (destination) | `inventory_in_transit` | same frozen value |
 | Transfer reverse | `inventory` (source) | `inventory_in_transit` | same frozen value |
+| Exact-value compensation | Opposite of the original adjustment journal | Same frozen accounts | Original `value_delta` |
 
 No inter-branch due-to/due-from. Beta defers inter-branch financial settlement. Transfer journals only reclassify inventory location/value.
 
@@ -314,7 +436,7 @@
 While status = `in_transit`:
 
 - Source on-hand no longer includes the goods ([Existing] quantity behaviour).
-- In-transit value = frozen bulk dispatch values + serial costs on the transfer.
+- In-transit value = frozen bulk dispatch values + serial costs on the transfer, **plus** any later landed cents attributed to those in-transit lots/units (§4.5).
 - **[Owner decision C-A3]** whether in-transit is (a) a company inventory sub-account with NULL branch, (b) tagged to the **source** branch, or (c) tagged to the **destination** branch. Reconciliation must count in-transit once. This document does not choose.
 - Destination on-hand increases only on receive ([Existing] full receipt only).
 
@@ -323,10 +445,12 @@
 Each needs separate implementation approval because Stage 1B is frozen:
 
 1. Mandatory bulk cost on openings and positive adjustments (D2).
-2. Inventory value fields + StockLedger writing them (D1).
-3. Bulk transfer movements carrying frozen value (C-B7 if confirmed).
-4. Movement types already planned for Purchasing (`purchase`, `purchase_return`) and later Sales — outside this integration's first slice but same StockLedger rule.
-5. GL-state columns on opening/adjustment/transfer headers.
+2. Inventory value fields + `valuation_seq` + StockLedger writing them (D1).
+3. Bulk transfer movements carrying frozen value (C-B7).
+4. Inventory receipt-lot remaining and FIFO consumption for landed attribution (§4.5).
+5. Zero-quantity valuation events for landed capitalization.
+6. Movement types already planned for Purchasing (`purchase`, `purchase_return`) and later Sales — outside this integration's first slice but same StockLedger rule.
+7. GL-state columns on opening/adjustment/transfer headers.
 
 Quantity workflows, status machines, permissions, and BranchContext rules stay as accepted in Gates 3–5.
 
@@ -418,11 +542,11 @@
 | Manual override | `purchasing.override-landed-cost`; shares sum to expense; append-only override record | Unchanged |
 | Capitalized vs not | At finalize: inventory_now capitalized; deferred held; excluded (pre-finalize returns) not capitalized | Unchanged. Excluded disposition uses U14 — **pending** |
 | Deferred | Held until later receipt; consumed by exact deferred-consume algorithm | Unchanged |
-| Pre-finalize returns | Reduce net-on-hand; excluded share never enters inventory | Unchanged |
+| Pre-finalize returns | Reduce net-on-hand for the PHASE-2 bucket split; excluded share never enters inventory | Unchanged. **Note:** PHASE-2 `Net_at_finalize = R_gross − Ret_pre` does **not** subtract transfers, write-offs, or sales. |
 | Finalization | Once; immutable allocations, recognitions, postings, role snapshots | Unchanged |
 | Funding / counter-accounts | `supplier_ap` (U16 A approved), `paid_expense` (U13 pending), `accrued_clearing` (U17 pending, **disabled**), `closed_period_variance` | D5: **not approved by this beta inclusion** |
-| Returns | Commercial waterfall; landed FIFO reversal; AP not auto-reduced | Unchanged. U18 `price_adjustment` remains unsupported |
-| MWAC interaction | PHASE-2 updates serial cost and bulk **layers**. D1 makes bulk on-hand carrying amount MWAC | Capitalizing landed cents onto bulk on-hand **increases MWAC value** **[Proposal C-B5]**; C-B6 still open for returns |
+| Returns | Commercial waterfall; landed FIFO reversal; AP not auto-reduced | Unchanged. U18 `price_adjustment` remains unsupported. MWAC vs commercial difference is C-B6. |
+| MWAC interaction | PHASE-2 updates serial cost and bulk **layers**. D1 makes bulk on-hand carrying amount MWAC | Capitalize by **current disposition** of the receipt quantity (§4.5), not by adding every cent to the receiving branch’s current on-hand. |
 
 ### 4.2 U16 Option A (already approved)
 
@@ -445,8 +569,59 @@
 
 ### 4.4 Unresolved landed dependencies (explicit)
 
-U1 (tax — purchase totals may stay `tax_total = 0` per PHASE-2 until designed), U4, U5, U9, U11, U13, U14, U17, U18, C-L1, C-B5 confirmation, C-B6.
+U1 (tax — purchase totals may stay `tax_total = 0` per PHASE-2 until designed), U4, U5, U9, U11, U13, U14, U17, U18, C-L1, C-B6, C-B9.
 
+### 4.5 Landed capitalization after goods have moved **[Recommended technical C-B5, with Owner decision C-B9]**
+
+The earlier proposal “add all capitalized bulk landed-cost cents to current receiving-branch on-hand with no quantity change” is **withdrawn**. It is incorrect when received goods have, before finalize:
+
+- been partially transferred to another branch,
+- remained in transit,
+- been sold or otherwise consumed,
+- been written off or adjusted out.
+
+Existing lifecycle does **not** forbid those outflows. Stage 1B already allows transfers and adjustments. Sales are later, but the beta design must not assume they cannot happen before freight is finalized. A “hold all outbound until landed finalize” restriction is **not** adopted: it is not enforced today and would block ordinary transfer/sale-before-freight operations.
+
+**Receipt-lot trace (Inventory-owned, additive).** MWAC does not preserve lot identity for carrying amount. Landed attribution still needs to know where a receipt’s remaining quantity went:
+
+- On purchase receive, Inventory records a receipt lot: receiving branch, variant, received milli-qty, remaining disposition buckets.
+- Bulk outbound (transfer dispatch, negative adjustment, later sale, supplier return) consumes lots **FIFO by receipt time, then receipt-item id**. This tracing rule is recommended because PHASE-2 already reverses landed capitalization FIFO. It is a technical tracing rule, not a change of on-hand MWAC valuation.
+- Transfer dispatch moves lot quantity into in-transit; receive places it at destination; in-transit reverse restores it to source.
+- Supplier returns continue to use PHASE-2 layer remaining for commercial/landed release. Lot remaining and layer remaining must reconcile for returned quantity.
+
+**At a bulk capitalize event** for layer landed cents `L`:
+
+1. PHASE-2 still computes line/layer `delta` and posting-layer links. Those purchasing records stay unchanged.
+2. Determine current disposition quantities of that layer’s not-yet-returned quantity:
+   - still on hand at the receiving branch
+   - on hand at other branches
+   - in transit
+   - sold
+   - written off / adjusted out
+3. Allocate `L` across those buckets with PHASE-2 largest remainder. Stable order: receiving-branch on-hand, other branches by `branch_id`, in transit by transfer id, sold, written off.
+4. Apply without rewriting historical movements or journals:
+   - **On hand at a branch:** append a zero-qty valuation event; increase that branch/variant `inventory_value_cents` by the bucket cents; MWAC rises; `valuation_seq` advances under the balance lock.
+   - **In transit:** increase that transfer line’s frozen in-transit value by the bucket cents. Destination later receives commercial frozen value **plus** this landed increment.
+   - **Sold:** do **not** rewrite the sale movement or original COGS journal. **[Owner decision C-B9]** posts either a current-period COGS catch-up or a landed consumption variance. U4 remains the sold-unit policy for serials; bulk consumed qty needs the same explicit choice.
+   - **Written off:** do **not** rewrite the adjustment movement. C-B9 analogously chooses catch-up loss vs variance.
+5. Company inventory / COGS / variance must absorb exactly `L`. No cent is dropped.
+
+**Serialized path.** Specific identification already names the unit. Apply landed cents to that unit’s `serial_units.cost` if the unit is `in_stock` at any branch or `in_transit`. Do not rewrite `sold` units while U4 remains “do not rewrite sold COGS”. `adjusted_out` units follow C-B9 / write-off policy; until decided, do not silently add cost to a unit that is no longer an asset.
+
+**Worked bulk example.** Receive 10 at branch A, commercial 1,000 cents. Transfer 4 to branch B and receive them. Finalize landed 500 cents; no supplier return.
+
+- PHASE-2 `inventory_now` = 500.
+- Disposition: 6 still at A, 4 at B.
+- Allocate 500 across 10: 300 to A, 200 to B.
+- A on-hand value += 300; B on-hand value += 200.
+- Do **not** add 500 to A’s remaining 6 units.
+
+If instead those 4 had been sold, 300 still go to A on-hand and 200 wait on C-B9.
+
+**If C-B9 is left undecided at P5 implementation time**, the enforceable restriction is: `FinalizePurchaseExpense` **rejects** a bulk or serial capitalize that has any sold or written-off disposition, and rejects transfer/in-transit disposition until the lot-trace tables exist. That restriction is a gate, not a silent capitalization into remaining on-hand.
+
+C-B5 is now the disposition-attribution design above. It is recommended technical design, not owner-approved. C-B9 is the new owner decision for consumed-portion accounting.
+
 ---
 
 ## 5. Delivery sequence and beta acceptance
@@ -457,9 +632,9 @@
 
 ```
 Docs: P0 review (still not approved) + this design review
-  → P1 → P2 → P3 → P4 (receive must write MWAC inbound values once C-B0/C-B1 confirmed)
-  → P5 basic landed (restricted where U13/U14/U17 require)
-  → P6 returns (C-B6 before bulk return valuation is implemented)
+  → P1 → P2 → P3 → P4 (receive writes MWAC inbound values and receipt lots)
+  → P5 basic landed (disposition attribution; restricted where U13/U14/U17 require)
+  → P6 returns (C-B6 before bulk return valuation/GL)
   → P7 posting engine + periods (D4) + role mappings (U5)
   → B2-INVGL additive openings/adjustments/transfers posting (D3)
   → P8 payments → P9 reports
@@ -468,9 +643,7 @@
 
 Phase 3 blueprint documentation may proceed in parallel. POS implementation stays behind accounting.
 
-Costing/accounting decisions that gate **implementation** of money-bearing receive (P4): D1/D2 (approved), C-B0, C-B1, C-B3 (or explicit reject-until-valued restricted scope).  
-Decisions that gate **P7 posting**: U5; period policy C-P2/C-P3 at least for seeding; C-A2/C-A3 before Inventory GL go-live.  
-Decisions that gate **P5**: existing U13/U14/U17 restricted-scope rules; D5 does not waive them.
+See §1.6 for the precise pre-implementation gates.
 
 ### 5.2 Acceptance criteria (additive to BETA-SCOPE-RECONCILIATION §8)
 
@@ -481,41 +654,51 @@
 3. Bulk average is independent per branch and variant: a receipt at branch A does not change branch B's average.
 4. Negative bulk adjustment decreases quantity and value at the pre-issue average (per confirmed C-B1); operator cost is not used.
 5. When bulk quantity reaches zero, inventory value is zero.
-6. Replay of append-only movements reconstructs quantity and value.
+6. Replay of valuation records in `valuation_seq` order reconstructs quantity and value.
 7. Cost-less on-hand bulk cannot be issued (until C-B3 cutover).
+8. Intermediate MWAC products are computed with NUMERIC/BCMath and overflow is rejected.
 
 **Inventory accounting**
 
-8. Opening, adjustment, transfer dispatch/receive/reverse each produce exactly one balanced journal after GL go-live; retry does not duplicate.
-9. Forced poster failure rolls back stock.
-10. Inventory module still has no Accounting import (architecture test).
-11. StockLedger remains the only writer of stock tables.
-12. In-transit value equals frozen dispatch value and is counted once in company inventory.
+9. Opening, adjustment, transfer dispatch/receive/reverse each produce exactly one balanced journal after GL go-live; retry does not duplicate.
+10. Forced poster failure rolls back stock.
+11. Inventory module still has no Accounting import (architecture test).
+12. StockLedger remains the only writer of stock tables.
+13. In-transit value equals frozen dispatch value plus any later in-transit landed increment, and is counted once in company inventory.
+14. Exact-value compensation, when accepted, restores original quantity and original value delta; otherwise it is rejected.
 
 **Periods**
 
-13. Posting into a closed period is rejected; stock and journals unchanged.
-14. Close and reopen write append-only audit events; unauthorized users cannot close or reopen.
-15. Posted journals in a closed period cannot be edited or deleted.
-16. Reversal policy matches the owner-confirmed C-P10 rule.
+15. Posting into a closed period is rejected; stock and journals unchanged.
+16. Close and reopen write append-only audit events; unauthorized users cannot close or reopen.
+17. Posted journals in a closed period cannot be edited or deleted.
+18. Reversal policy matches the owner-confirmed C-P10 rule.
 
 **Landed costs**
 
-17. Default line-value allocation and largest remainder match PHASE-2 fixtures.
-18. Zero-weight finalize without override is rejected.
-19. `supplier_ap` finalize recognizes full AP once (U16 A); capitalization does not change AP.
-20. Restricted funding/disposition/credit-note paths are rejected with no partial stock or ledger rows.
+19. Default line-value allocation and largest remainder match PHASE-2 fixtures.
+20. Zero-weight finalize without override is rejected.
+21. `supplier_ap` finalize recognizes full AP once (U16 A); capitalization does not change AP.
+22. Restricted funding/disposition/credit-note paths are rejected with no partial stock or ledger rows.
+23. Landed cents follow current disposition; they are not all added to receiving-branch remaining stock after transfers, in-transit moves, sales, or write-offs.
+24. Historical movements and journals are not rewritten by later landed capitalization.
 
+**Supplier returns**
+
+25. Commercial waterfall amounts equal PHASE-2 layer commercial cents.
+26. Inventory decreases by D1 carrying value.
+27. Any difference posts only to the C-B6 variance role after that treatment and its U5 mapping are confirmed; no unexplained plug.
+
 **Cross-cutting**
 
-21. Branch isolation on openings, adjustments, transfers, and journals.
-22. Concurrency: two outbound bulk issues on the same balance cannot oversell quantity or value; two receives cannot double-apply inbound value.
-23. Inventory valuation (serial costs + bulk MWAC + in-transit) reconciles to Inventory GL by branch and company after go-live.
-24. Existing Stage 1B quantity tests remain green except where an approved additive cost rule intentionally changes validation (e.g. bulk cost now required).
+28. Branch isolation on openings, adjustments, transfers, and journals.
+29. Concurrency: two outbound bulk issues on the same balance cannot oversell quantity or value; two receives cannot double-apply inbound value.
+30. Inventory valuation (serial costs + bulk MWAC + in-transit) reconciles to Inventory GL by branch and company after go-live.
+31. Existing Stage 1B quantity tests remain green except where an approved additive cost rule intentionally changes validation (e.g. bulk cost now required).
 
 ---
 
-## 6. Unresolved decisions (not settled by the five approvals)
+## 6. Decision register
 
 ### 6.1 Still open from Phase 2
 
@@ -534,13 +717,35 @@
 | B4–B10, B12–B14, B16–B20 | **Still open** |
 | B13 audit-trail / Activitylog | **Still open** |
 
-### 6.3 New design decisions raised here (none approved)
+### 6.3 Affected C-items after 2026-12-27 refinement
 
-C-S1 zero serial cost; C-S2 sale COGS identity; C-S3 sales-return serial cost; C-B0 value storage shape; C-B1 outbound rounding; C-B2 zero-qty residual (proposal only); C-B3 cost-less stock cutover; C-B4 lock order; C-B5 landed cents into MWAC; C-B6 supplier-return layer cents vs MWAC; C-B7 transfer value freeze; C-B8 bulk sales-return cost; C-A1 orchestration owner; C-A2 opening/adjustment roles; C-A3 in-transit branch tag; C-P0–C-P10 period policies; C-L1 landed category list.
+None of these rows is owner-approved by this refinement.
 
+| ID | Classification | Recommendation / status | Blocks |
+|----|----------------|-------------------------|--------|
+| C-B0 | Recommended technical | Store value + `valuation_seq` on `stock_balances` | P4 implementation until accepted or replaced |
+| C-B1 | Recommended technical + financial rounding confirmation | Floor outbound; owner should confirm because COGS timing changes | P4 money-bearing outbound |
+| C-B2 | MWAC invariant | Zero qty ⇒ zero value; residual on last issue | P4 |
+| C-B3 | Owner decision | Cost-less stock cutover; reject-until-valued until decided | P4 outbound of existing unvalued bulk |
+| C-B4 | Recommended technical | Header lock, then balances in `(branch_id, variant_id)` order | P4 concurrent transfers |
+| C-B5 | Recommended technical | Disposition attribution of landed cents; earlier “add all to current on-hand” withdrawn | P5 |
+| C-B6 | Owner decision | Confirm MWAC vs commercial variance treatment; U5 maps the account | P6 GL / bulk return valuation |
+| C-B7 | D1 consequence | Freeze transfer dispatch value; restore same cents on receive/reverse | Transfer valuation; GL still needs C-A3 |
+| C-B8 | Owner decision | Bulk sales-return restock cost; B9 still open | Sales returns |
+| C-B9 | Owner decision (**new**) | Consumed/written-off landed cents: COGS/loss catch-up vs variance. Until decided, P5 may reject finalize after consumption | P5 if consumption occurred |
+| C-B10 | Owner decision (**new**) | Compensation: exact original value vs current MWAC. Recommend exact reverse when feasible | B2-INVGL / correction valuation |
+| C-S1 | Owner decision | Zero serial acquisition cost | Serialized openings |
+| C-S2 | D1 consequence | Sale COGS = identified serial cost. Sales workflow still unauthorized | None for costing method |
+| C-S3 | Proposal | Sales-return serial restock at original cost; B9 open | Sales returns |
+| C-A1 | Proposal | Inventory Action orchestrates poster | B2-INVGL |
+| C-A2 | Owner decision | Opening/adjustment roles | B2-INVGL |
+| C-A3 | Owner decision | In-transit branch dimension | Transfer GL |
+| C-P0–C-P10 | Proposal / owner decision as already labelled in §3 | Period mechanics vs policy | P7 |
+| C-L1 | Owner decision | Landed category list | P5 only if a closed list is required |
+
 ### 6.4 Explicitly not approved by this task
 
-Cash Flow Statement in or out of beta; audit-trail implementation; tax; CoA codes and mappings; landed funding sources and counter-accounts; supplier opening-balance settlement (U20); debit supplier openings (U10); customer/AR policies; POS commercial rules; moving P7 before P4; P0 approval; P1 authorization.
+Cash Flow Statement in or out of beta; audit-trail implementation; tax; CoA codes and mappings; landed funding sources and counter-accounts; supplier opening-balance settlement (U20); debit supplier openings (U10); customer/AR policies; POS commercial rules; C-B1 / C-B3 / C-B6 / C-B8 / C-B9 / C-B10; moving P7 before P4; P0 approval; P1 authorization.
 
 ---
 
```

### docs/MASTER-SRS.md

```diff
--- /tmp/sm-remediation-pre/MASTER-SRS.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/docs/MASTER-SRS.md	2026-12-27 01:20:04
@@ -40,7 +40,7 @@
 | Permissions       | Spatie Permission + Filament Shield            |
 | Module management | InterNACHI Modular preferred; nwidart fallback |
 | Inventory         | Hybrid serialized and bulk                     |
-| Inventory costing | Serialized: specific identification at each unit's acquisition cost. Bulk: perpetual moving weighted average per branch and product variant (owner-approved 2026-12-26). Detail: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) |
+| Inventory costing | Serialized: specific identification at each unit's acquisition cost. Bulk: perpetual moving weighted average per branch and product variant (owner-approved 2026-12-26). Sale COGS follows that approved method. Detail: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) |
 | POS               | Traditional + IMEI-based                       |
 | Accounting        | Full double-entry                              |
 | Currency          | PKR                                            |
@@ -381,7 +381,7 @@
 
 **Phase 2 clarification:** `purchase_number` is the unique internal document number. `supplier_invoice_number` is optional metadata. `quantity_received` tracks partial receiving. Receipt batch tables support multi-batch goods receipt against the unified purchase. **Receiving always posts Dr Inventory / Cr GRNI** for commercial value (recorded as a `grni` sub-ledger row in Gate P4; GL journal by the Gate P7 posting engine); supplier invoice recognition alone transfers GRNI→commercial AP, partially or in several recognitions, each capped at the purchase's **open commercial GRNI** (an invoice above it is rejected in full; no bill-first AP). Open commercial GRNI = receipts' commercial value − invoice recognitions − GRNI portions of returns; nothing else changes it. Every commercial return is allocated **GRNI first, then unpaid commercial AP, then supplier credit (advance)**, using the balances at the moment of the return. There is no user choice to target recognized AP (an optional change is raised as owner decision **U19**, not adopted). The split is stored once per return and drives the supplier sub-ledger and the GL journal, so they always agree. Example: receive 150, recognize 100, return 30 → GRNI 20 remains recognizable and commercial AP stays 100. If instead the return happens before the last 50 is received (GRNI 0 at that moment), it reduces AP to 70 and all 50 is recognizable later; either way the total obligation is 120. Landed costs default to allocation by purchase-line value using **largest-remainder** cent allocation with deterministic per-level tie-breakers; at finalize, capitalize only the share for **net quantity still on hand**, keep a deferred pool for undelivered qty, and permanently exclude the pre-finalize return share from inventory via `excluded_disposition`. Post-finalize returns release capitalized landed once (FIFO reverse over the returned layer's posting-layer links only); they do not increase deferred. If every purchase line has zero commercial value, landed allocation requires an authorized manual override (no implicit fallback). Commercial value at receive is computed cumulatively per purchase line, so batching does not change total value. Bulk qty uses integer milli-units; commercial return amounts conserve layer commercial cents. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §6–§7. Per-layer cents can depend on receipt sequence and size (for example, at a unit cost of 1 cent two half-unit receipts book 1 and 0 cents, and a return from the zero-cent layer releases 0). This is the current integer-cent policy; no fractional-cent accounting is kept. Supplier sub-ledger rows carry explicit `balance_type` (`ap` / `grni` / `advance`) and AP rows distinguish `payable_kind` commercial vs landed-cost vs opening.
 
-**Basic landed costs (owner-approved for beta 2026-12-26):** basic landed costs are in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval (U4, U9, U11, U13, U14, U17, U18). U16 Option A is unchanged.
+**Basic landed costs (owner-approved for beta 2026-12-26):** basic landed costs are in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval (U4, U9, U11, U13, U14, U17, U18). U16 Option A is unchanged. Capitalized landed cents follow the current disposition of the received quantity (on hand, transferred, in transit, sold, or written off); they are not all added to remaining receiving-branch stock. Consumed-portion P&L treatment remains owner decision C-B9. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4.5.
 
 **Landed expenses owed to a supplier (U16 Option A, owner-approved 2026-12-19):** at expense finalization the **full** supplier obligation is recognized once in AP through Landed Cost Clearing (Dr Landed Cost Clearing / Cr AP), recorded as one immutable `purchase_expense_payable_recognitions` row per expense (creditor may differ from the purchase supplier). Capitalization of the eligible share (Dr Inventory / Cr Landed Cost Clearing), the excluded share (Dr Landed Cost Variance / Cr Landed Cost Clearing), and later deferred consumption on receipt (Dr Inventory / Cr Landed Cost Clearing) never touch AP. `ClosePurchase` is a formal short-close: it records the cancelled outstanding quantity per line once (`purchase_closures`), blocks further receipts, and disposes each expense line's open deferred cents exactly once (`deferred_disposition`: Dr Landed Cost Variance / Cr the line's funding account, for every funding source); reopening is not allowed. The variance account used for excluded, deferred-at-close, and return dispositions follows the U14 proposal, and **U14 remains pending owner confirmation** (until then those dispositions are blocked; a restricted scope needs explicit owner authorization). Landed Cost Clearing always equals the open deferred landed cents. Supplier payments allocate to the recognition record (never to capitalization postings), and only when that recognition's purchase branch equals the payment settlement branch. A post-finalize return reverses capitalized landed cost to clearing (Dr Clearing / Cr Inventory) FIFO per posting layer, and the residual is reclassified to Landed Cost Variance; a return never reduces AP by itself. Landed AP decreases only through payment allocations or an explicit, append-only supplier credit note from the recognition's own creditor (`purchase_expense_credit_notes`): Dr AP up to the open amount, any excess Dr supplier advance (total credit notes never exceed the recognized amount). A note recorded with the return credits Landed Cost Clearing for the returned cents; a later return-linked note credits Landed Cost Variance (reversing that return's disposition); an unlinked price reduction is pending **U18** (proposed: credit Landed Cost Variance). No credit note changes Landed Cost Clearing's equality with open deferred cents. Paid-freight expenses keep their existing treatment; accrued expenses with an unknown creditor (`accrued_clearing`) are rejected at expense creation until **U17** is decided.
 
```

### docs/PHASE-1-PLAN.md

```diff
--- /tmp/sm-remediation-pre/PHASE-1-PLAN.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/docs/PHASE-1-PLAN.md	2026-12-27 01:19:56
@@ -4,7 +4,7 @@
 **Status:** **Closed** — Stage 1A + Stage 1B Gates 1–5 accepted (2026-12-15). Next milestone: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) (Purchasing).  
 **Depends on:** Phase 0 + Phase 0.5 closed  
 **Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), [`docs/IMPLEMENTATION-PLAN.md`](IMPLEMENTATION-PLAN.md), Phase 0/0.5 patterns, Phase 1 review (2026-12-07)  
-**Last updated:** 2026-12-26 (pointer only; Phase 1 body remains the historical Stage 1A/1B SoT). Owner-approved 2026-12-26 costing (serialized specific identification; bulk moving weighted average; mandatory bulk cost on openings and positive adjustments) is an **additive** post-1B design in [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). It does not reopen closed Gate 1–5 acceptance. Implementation of those additive Inventory changes still requires separate authorization. Stage 1B remains frozen.
+**Last updated:** 2026-12-27 (pointer only; Phase 1 body remains the historical Stage 1A/1B SoT). Owner-approved 2026-12-26 costing (serialized specific identification; bulk moving weighted average; mandatory bulk cost on openings and positive adjustments) is an **additive** post-1B design in [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md), refined 2026-12-27 for valuation order, exact arithmetic, landed disposition, and correction semantics. It does not reopen closed Gate 1–5 acceptance. Implementation of those additive Inventory changes still requires separate authorization. Stage 1B remains frozen.
 
 **SRS mapping:** Project Phase 1 = SRS “Catalog and inventory” (SRS sequence step 2).
 
```

### docs/PHASE-2-PLAN.md

```diff
--- /tmp/sm-remediation-pre/PHASE-2-PLAN.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/docs/PHASE-2-PLAN.md	2026-12-27 01:20:08
@@ -5,7 +5,7 @@
 **Status:** Gate **P0** blueprint — **P0.6 remediation, review round 2 + U16 Option A + final consistency review + ChatGPT QA Phase 0 remediation** (batch-independent cumulative commercial valuation; layer-scoped FIFO landed reversals; PostgreSQL-safe idempotency race recovery; zero-weight landed allocation; canonical supplier ledger / allocation / serialization rules; full landed AP recognition at finalize through Landed Cost Clearing; credit-note lifecycle; purchase closure; operational-record vs GL-journal boundary; module ownership; semantic account roles before CoA; supplier/branch dimensions on journal lines; settlement-branch ownership of supplier payments). Not approved; pending owner review. **Gate P1 is not started and is not authorized** until the project owner provides explicit approval after independent review.
 **Depends on:** Phase 0, Phase 0.5, Phase 1 Stage 1A Catalog, Stage 1B Inventory Gates 1–5 (closed)  
 **Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), Discovery & Architecture Report, [`docs/PHASE-1-PLAN.md`](PHASE-1-PLAN.md), Gate 1–5 acceptance history, memory bank  
-**Last updated:** 2026-12-26 (pointer only: owner-approved beta costing D1–D2 and landed-in-beta D5; P0 still not approved; P1 not authorized). Costing, Inventory GL, and period-control design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md).
+**Last updated:** 2026-12-27 (pointer only: owner-approved beta costing D1–D2 and landed-in-beta D5; design refined for MWAC arithmetic, landed disposition, and return reconciliation; P0 still not approved; P1 not authorized). Costing, Inventory GL, and period-control design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md).
 
 ---
 
@@ -1078,7 +1078,7 @@
 | Kind | At receive | After landed finalize | Cost-basis report |
 |------|------------|----------------------|-------------------|
 | Serialized | `serial_units.cost` = commercial (+ landed already applied) | Update **eligible** `in_stock` units; U4: do not change **sold** units | Sum of serial costs |
-| Bulk | Movement `unit_cost` = commercial (historical, immutable) | Receipt layer fields above | **After owner decision D1 (2026-12-26):** on-hand bulk carrying amount is perpetual moving weighted average per branch and variant ([`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1.3). Receipt layers remain purchasing traceability for commercial/landed cents and supplier returns. The earlier layer-sum cost-basis (`Σ (commercial_remaining + landed_remaining)`) is **not** the on-hand MWAC valuation. Supplier-return inventory value vs layer commercial cents is unresolved (**C-B6**). |
+| Bulk | Movement `unit_cost` = commercial (historical, immutable) | Receipt layer fields above | **After owner decision D1 (2026-12-26):** on-hand bulk carrying amount is perpetual moving weighted average per branch and variant ([`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1.3). Receipt layers remain purchasing traceability for commercial/landed cents and supplier returns. Layer `quantity_remaining` is reduced by supplier returns only, not by transfers, write-offs, or sales. The earlier layer-sum cost-basis (`Σ (commercial_remaining + landed_remaining)`) is **not** the on-hand MWAC valuation. Landed capitalization follows current disposition of the receipt quantity (design §4.5). Supplier-return inventory carrying value vs layer commercial cents reconciles through C-B6; the commercial waterfall is unchanged. |
 
 #### Landed capitalization — separate payment from capitalization (Finding B)
 
@@ -2005,7 +2005,7 @@
 | **Scope** | Receipts; §4.5 atomicity/idempotency; additive movement types; bulk + serial; status rollup; receipt layer valuation; `grni` sub-ledger credit (`posted_to_gl=false`). **D1/D2 (2026-12-26):** receipt also writes bulk MWAC inbound value and requires purchase-line cost; serialized cost remains specific identification. Design: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1. |
 | **Exclusions** | GL journals and any Accounting module dependency (§5.6) |
 | **Tests** | Partial/complete; over-receive reject; receive after close rejected; IMEI; §12 commercial valuation (V1–V4) and idempotency matrices; Inventory regression; bulk MWAC inbound blend per branch/variant |
-| **Deps** | P3; costing confirmations C-B0 / C-B1 / C-B3 before P4 **implementation** (design §1.6). P0 still not approved. |
+| **Deps** | P3; before P4 **implementation**: recommended valuation storage C-B0, deterministic arithmetic including C-B1 confirmation and C-B2 invariant, exact-arithmetic/overflow rules, C-B3 cutover or reject-until-valued, C-B4 lock order and `valuation_seq` history, and Inventory receipt-lot creation/consumption (design §1.6). P0 still not approved. |
 | **Acceptance** | Only receive mutates stock; each receipt commits stock + layers + `grni` credit atomically; no journal rows exist |
 
 ---
@@ -2014,9 +2014,9 @@
 
 | | |
 |--|--|
-| **Scope** | Expenses; §6.1 algorithm + residual; overrides (incl. zero-weight rule); `purchase_expense_payable_recognitions` (U16 Option A); postings (incl. excluded / deferred disposition, and deferred disposition inside `ClosePurchase` / finalize-after-close), posting-layer links, per-serial rows; apply to serials + bulk receipt layers. Records store semantic roles (§5.6.1), not CoA account IDs. `paid_expense` postings require the U13 role choice. **D5 (2026-12-26):** basic landed costs are in beta; D5 does **not** approve U13/U14/U17 restricted paths. Bulk landed capitalization vs MWAC: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4 (C-B5/C-B6 unresolved) |
+| **Scope** | Expenses; §6.1 algorithm + residual; overrides (incl. zero-weight rule); `purchase_expense_payable_recognitions` (U16 Option A); postings (incl. excluded / deferred disposition, and deferred disposition inside `ClosePurchase` / finalize-after-close), posting-layer links, per-serial rows; apply to serials + bulk receipt layers. Records store semantic roles (§5.6.1), not CoA account IDs. `paid_expense` postings require the U13 role choice. **D5 (2026-12-26):** basic landed costs are in beta; D5 does **not** approve U13/U14/U17 restricted paths. Landed capitalization follows current disposition of received quantity, not receiving-branch on-hand alone: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4.5. C-B5 is recommended technical design, not owner-approved. Consumed-portion P&L treatment is **C-B9** (owner decision). |
 | **Tests** | §12 landed allocation, landed recognition / clearing, and closure matrices; partial-receive finalize; sold serial unchanged (U4) |
-| **Deps** | P4; U16 resolved (**Option A approved 2026-12-19**); **U14** (pending) and **U17** (pending). Full scope needs both. A restricted scope (no excluded/deferred dispositions; `accrued_clearing` disabled) may start **only with explicit owner authorization** (§2.3.1). **U13** must be chosen before a `paid_expense` posting can freeze `credit_role` (§5.6.1); this dependency is flagged and is not an approval of either freight treatment |
+| **Deps** | P4; U16 resolved (**Option A approved 2026-12-19**); **U14** (pending) and **U17** (pending). Full scope needs both. A restricted scope (no excluded/deferred dispositions; `accrued_clearing` disabled) may start **only with explicit owner authorization** (§2.3.1). **U13** must be chosen before a `paid_expense` posting can freeze `credit_role` (§5.6.1); this dependency is flagged and is not an approval of either freight treatment. Before P5 implementation: design §4.5 disposition treatment, supported funding-source scope, C-L1 if a closed category list is required, and C-B9 or an explicit reject-after-consumption restriction |
 | **Acceptance** | Allocation matches documented math |
 
 ---
@@ -2027,7 +2027,7 @@
 |--|--|
 | **Scope** | Returns with **receipt_item** (+ serial) traceability; StockLedger `purchase_return`; GRNI → AP → advance waterfall recorded in `purchase_return_commercial_allocations` (§7.2); landed reversal + clearing disposition; `purchase_expense_credit_notes` (in-return and standalone) |
 | **Tests** | Cannot return > returnable; wrong receipt rejected; §12 commercial return, landed reversal, credit-note, and idempotency matrices |
-| **Deps** | P4 (P5 if landed already applied); **U14** for clearing/liability-funded landed reversals and return-linked credit notes; **U18** for `price_adjustment` credit notes (restricted scopes §2.3.1) |
+| **Deps** | P4 (P5 if landed already applied); **U14** for clearing/liability-funded landed reversals and return-linked credit notes; **U18** for `price_adjustment` credit notes (restricted scopes §2.3.1); **C-B6** before bulk supplier-return carrying-value vs commercial-layer GL reconciliation (design §1.7). Commercial waterfall remains PHASE-2 §7.2 |
 | **Acceptance** | Stock + sub-ledger consistent |
 
 ---
```

### docs/BETA-SCOPE-RECONCILIATION.md

```diff
--- /tmp/sm-remediation-pre/BETA-SCOPE-RECONCILIATION.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/docs/BETA-SCOPE-RECONCILIATION.md	2026-12-27 01:20:03
@@ -5,6 +5,8 @@
 **Status:** Analysis only. The beta scope is **proposed, not approved**. This report does **not** approve Phase 2 Gate P0, does **not** authorize Gate P1, does **not** resolve any owner decision, and does **not** change any approved architecture decision or Master SRS requirement.
 
 **2026-12-26 addendum:** The owner approved five beta decisions (costing D1, mandatory bulk cost D2, additive Inventory GL design D3, periods in beta D4, basic landed costs in beta D5). Those approvals do **not** approve the rest of the beta scope, P0, or P1. Technical design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). Sections below that describe B1/B2/B3/B11/B21 as fully undecided are historical to 2026-12-24; current status is in the design document §6.2. Unselected items (tax, CoA codes, Cash Flow, audit-trail scope, U10, U20, landed funding/accounts, etc.) remain unresolved.
+
+**2026-12-27 addendum:** Design refined after independent review. D1–D5 remain the only 2026-12-26 approvals. C-B0/C-B1/C-B2/C-B4/C-B5/C-B7 and serialized/bulk sale COGS were reclassified as recommended technical choices or D1 consequences; they are **not** newly owner-approved. New owner decisions C-B9 (consumed landed cents) and C-B10 (compensation valuation) remain unresolved. P0 is not approved. P1 is not authorized.
 
 **Labels used throughout**
 
@@ -232,7 +234,7 @@
 
 | ID | Decision | Beta impact |
 |----|----------|-------------|
-| B1 | Inventory cost method: serialized (specific identification using `serial_units.cost`?) and bulk (FIFO layers vs weighted average) | **Resolved 2026-12-26 (D1):** serial specific identification; bulk MWAC per branch/variant. Residual design choices C-B1/C-B6 etc. remain |
+| B1 | Inventory cost method: serialized (specific identification using `serial_units.cost`?) and bulk (FIFO layers vs weighted average) | **Resolved 2026-12-26 (D1):** serial specific identification; bulk MWAC per branch/variant. Residual items: C-B1 rounding confirmation, C-B3 cost-less stock, C-B6 return variance, C-B8 sales-return cost. Sale COGS method follows D1 |
 | B2 | Make cost mandatory on all bulk inbound (openings/adjustments) going forward; treatment of existing cost-less rows | **Partially resolved 2026-12-26 (D2):** cost mandatory on openings, purchases, positive adjustments. Existing cost-less rows remain **C-B3**. Additive Inventory change still needs implementation approval |
 | B3 | GL treatment of openings (e.g. opening equity), adjustments (gain/loss), transfers (branch-attributed inventory, in-transit) | **Design authorized 2026-12-26 (D3).** Account roles/codes and in-transit tagging remain unresolved (C-A2, C-A3, U5). Still blocks Inventory↔GL go-live |
 | B4 | Sales tax/GST in beta (with U1) | **Blocks S3** |
```

### memory-bank/activeContext.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/activeContext.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/activeContext.md	2026-12-27 01:20:10
@@ -2,6 +2,8 @@
 
 ## Current focus
 
+**2026-12-27**: ChatGPT design-review remediation (docs only). Refined [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md): landed cents follow current disposition; `valuation_seq` replay; NUMERIC/BCMath arithmetic; C-item reclassification; supplier-return variance reconciliation; compensation vs physical adjustment. D1–D5 unchanged. New unresolved owner decisions C-B9 and C-B10. **P0 not approved. P1 not started / not authorized.**
+
 **2026-12-27**: Standing instruction — after any `docs/` or `.cursor/memory-bank/` change, mirror exact copies to `brikmas/agent-shared-context` under `stockmanager/` (docs at `stockmanager/<file>`, memory bank at `stockmanager/memory-bank/<file>`). Also post the ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md`. Commit/push only in the shared-context repo unless the owner separately asks to commit Stock Manager. Rule: `.cursor/rules/shared-context.mdc`.
 
 **2026-12-26**: Owner approved five **beta design** decisions only: (D1) serial specific identification + bulk MWAC per branch/variant; (D2) mandatory bulk cost on openings/purchases/positive adjustments, negative adjustments at current average; (D3) additive GL design for openings/adjustments/transfers, StockLedger unchanged as sole writer; (D4) accounting periods + closed-period protection in beta; (D5) basic landed costs in beta, funding/accounts/restricted workflows still need approval. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md). **P0 not approved. P1 not started / not authorized.** Unselected decisions (tax, CoA, Cash Flow, audit trail, U10/U20, landed funding, period policies, C-* design choices) remain open.
@@ -37,7 +39,7 @@
 
 ## Next steps
 
-1. Independent review of `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` and remaining P0 blueprint  
-2. Owner resolves remaining costing/period/account-role choices (C-B1, C-B3, C-B6, C-A2, C-A3, C-P*) and open U-decisions, or explicitly authorizes restricted scopes  
+1. Independent review of the 2026-12-27 design refinement and remaining P0 blueprint  
+2. Owner resolves remaining costing/period/account-role choices (C-B1 confirmation, C-B3, C-B6, C-B9, C-B10, C-A2, C-A3, C-P*) and open U-decisions, or explicitly authorizes restricted scopes  
 3. Owner approves/amends remaining Beta Release Scope items  
 4. Only then: P0 approval and explicit authorize Gate P1  
```

### memory-bank/backlog.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/backlog.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/backlog.md	2026-12-27 01:20:11
@@ -31,7 +31,8 @@
 | `cursor-to-chatgpt` | Post ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md` after substantive design/docs work | `done` | 2026-12-27 standing addition; first prompt reviews D1–D5 costing design; shared commit `d2e4aba` |
 | `beta-scope-thin-accounting` | Clarify "no temporary accounting" vs PHASE-2 decision #1 / Gate P7 "thin Accounting" wording | `pending` | Wording conflict, not necessarily design conflict |
 | `beta-scope-cogs` | Inventory costing D1/D2 | `done` | 2026-12-26 owner-approved; design in BETA-COSTING-ACCOUNTING-DESIGN.md. Residual C-B* still pending |
-| `beta-costing-residual` | Confirm C-B0/C-B1/C-B3/C-B6 and related costing proposals | `pending` | Blocks P4 implementation |
+| `beta-costing-residual` | Confirm remaining costing owner items C-B1/C-B3/C-B6/C-B9/C-B10; accept or replace recommended technical C-B0/C-B2/C-B4/C-B5/C-B7 | `pending` | Blocks P4/P5/P6 implementation; 2026-12-27 design refinement |
+| `beta-design-review-remediation` | Address ChatGPT costing-design review findings | `done` | 2026-12-27 docs only; P0 not approved; P1 not authorized |
 | `beta-scope-inventory-gl` | Additive Inventory GL design D3 | `done` | 2026-12-26 design authorized; account roles C-A2/C-A3 + U5 still pending; implementation not authorized |
 | `beta-periods` | Periods + closed-period protection D4 | `done` | 2026-12-26 in beta; C-P* policies still pending |
 | `beta-landed` | Basic landed costs in beta D5 | `done` | 2026-12-26; funding/accounts/U13/U14/U17/U18 still pending |
```

### memory-bank/conversation-log.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/conversation-log.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/conversation-log.md	2026-12-27 01:20:14
@@ -13,6 +13,7 @@
 
 | Topic | Chat | Backlog / status |
 |-------|------|------------------|
+| ChatGPT costing-design review remediation | 2026-12-27 | docs only; P0 not approved; P1 NOT authorized |
 | ChatGPT handoff file in shared context | 2026-12-27 | `stockmanager/cursor-to-chatgpt.md`; shared commit `d2e4aba` |
 | Standing rule: mirror docs/memory-bank to agent-shared-context | 2026-12-27 | `.cursor/rules/shared-context.mdc` |
 | Shared-context upload of costing design | 2026-12-26 | shared commit `cd22fbe` |
@@ -49,6 +50,14 @@
 
 ## Session notes
 
+### 2026-12-27 — ChatGPT costing-design review remediation
+
+- Read `stockmanager/chatgpt-prompt-to-cursor-design-review-remediation.md`.
+- Refined `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` only, plus minimum pointers in SRS, PHASE-1, PHASE-2, BETA-SCOPE, and memory bank.
+- Withdrew “add all landed cents to current receiving-branch on-hand”. Landed cents follow current disposition. `(occurred_at, id)` is not valuation order; recommended `valuation_seq`. Exact arithmetic uses NUMERIC/BCMath.
+- Reclassified C-B0/C-B2/C-B4/C-B7/C-S2 and bulk sale COGS. Left C-B1 confirmation, C-B3, C-B6, C-B8, C-B9, C-B10 and all unselected U/B items unresolved.
+- No app/migrations/tests/packages/config. Stock Manager repo not committed. P0 not approved. P1 not authorized.
+
 ### 2026-12-27 — ChatGPT review prompt in shared context
 
 - Owner: also post the result prompt for ChatGPT in `agent-shared-context` as `cursor-to-chatgpt.md`, and summarize the work for the owner.
```

### memory-bank/progress.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/progress.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/progress.md	2026-12-27 01:20:12
@@ -22,6 +22,7 @@
 - [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md) written; through **P0.6 review round 2** (cumulative commercial valuation; layer-scoped FIFO reversal; PostgreSQL-safe idempotency; zero-weight override; canonical ledger/allocation/serialization; U16 raised)
 - Master SRS clarifications kept in sync
 - 2026-12-26: beta costing / Inventory GL / periods / landed-in-beta design written; P0 still not approved
+- 2026-12-27: design refined for ChatGPT review findings (disposition, valuation order, arithmetic, corrections); P0 still not approved
 - **Gate P1 not started / not authorized**
 
 ## What's left to build
@@ -33,7 +34,7 @@
 
 ## Current status
 
-**Stage 1B frozen.** Phase 2 at **P0 review**. Beta costing design documented 2026-12-26. No Purchasing/Suppliers/Accounting code yet.
+**Stage 1B frozen.** Phase 2 at **P0 review**. Beta costing design documented 2026-12-26 and refined 2026-12-27. No Purchasing/Suppliers/Accounting code yet.
 
 ## Known issues / deferred (non-blocking)
 
```

### memory-bank/systemPatterns.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/systemPatterns.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/systemPatterns.md	2026-12-27 01:20:13
@@ -44,4 +44,4 @@
 - Business logic in Actions; Filament is presentation
 - Sync entities: bigint PK + non-null unique UUID via `HasUuid`
 - Stock mutations: StockLedger only; purchase **confirm ≠ receive**
-- Costing (approved 2026-12-26, not yet implemented): serialized specific identification; bulk MWAC per branch+variant; Inventory valuation owned by Inventory; Accounting posts via contracts only. Design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`
+- Costing (approved 2026-12-26, not yet implemented): serialized specific identification; bulk MWAC per branch+variant; Inventory valuation owned by Inventory; Accounting posts via contracts only. Replay uses per-balance `valuation_seq`. Landed cents follow current receipt disposition. Design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`
```

### memory-bank/techContext.md

```diff
--- /tmp/sm-remediation-pre/memory-bank/techContext.md	2026-12-27 01:18:37
+++ /Users/MasoodRehman/Code/lab.brikmas/stockmanager/.cursor/memory-bank/techContext.md	2026-12-27 01:20:14
@@ -21,7 +21,7 @@
 - Plan: `docs/IMPLEMENTATION-PLAN.md`
 - Phase 1: `docs/PHASE-1-PLAN.md` (closed)
 - Phase 2: `docs/PHASE-2-PLAN.md` (P0 blueprint; P1+ not authorized)
-- Beta costing / periods / Inventory GL design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` (docs only)
+- Beta costing / periods / Inventory GL design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` (docs only; refined 2026-12-27)
 - Review mirror: GitHub `brikmas/agent-shared-context` → `stockmanager/` (docs), `stockmanager/memory-bank/`, and `stockmanager/cursor-to-chatgpt.md`
 - SRS: `docs/MASTER-SRS.md`
 - Modules: `app-modules/core`, `branches`, `catalog`, `inventory`
```

---

## Requested ChatGPT output

Please return:

1. Verdict: accept remediation for further owner decisions / request changes / reject.
2. Any remaining landed-disposition, ordering, arithmetic, return, or correction gap.
3. Any item that still looks silently approved.
4. Any sequencing or Inventory-architecture regression.
5. The owner decisions still required before P4, P5, P6, P7, and B2-INVGL.

Do not approve P0 or authorize P1.

---

## Publish note

Posted to `brikmas/agent-shared-context` in commit `8ce09978d21b1d006ec81d98e578b35278ec8881`. Review the files listed above. Do not approve P0 or authorize P1.
