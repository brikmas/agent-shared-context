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
