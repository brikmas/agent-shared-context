# Stock Manager — Phase 2 Plan (Purchasing & Supplier Ledgers)

**Phase:** Project Phase 2 — Purchasing, Suppliers, thin Accounting integration, payments  
**SRS mapping:** SRS sequence step 3 (“Purchasing and supplier ledgers”), with Accounting foundation (SRS step 4) introduced inside Phase 2 Gates P7–P8  
**Status:** Gate **P0** blueprint — **P0.6 remediation, review round 2 + U16 Option A + final consistency review + ChatGPT QA Phase 0 remediation** (batch-independent cumulative commercial valuation; layer-scoped FIFO landed reversals; PostgreSQL-safe idempotency race recovery; zero-weight landed allocation; canonical supplier ledger / allocation / serialization rules; full landed AP recognition at finalize through Landed Cost Clearing; credit-note lifecycle; purchase closure; operational-record vs GL-journal boundary; module ownership; semantic account roles before CoA; supplier/branch dimensions on journal lines; settlement-branch ownership of supplier payments). Not approved; pending owner review. **Gate P1 is not started and is not authorized** until the project owner provides explicit approval after independent review.
**Depends on:** Phase 0, Phase 0.5, Phase 1 Stage 1A Catalog, Stage 1B Inventory Gates 1–5 (closed)  
**Sources:** [`docs/MASTER-SRS.md`](MASTER-SRS.md), Discovery & Architecture Report, [`docs/PHASE-1-PLAN.md`](PHASE-1-PLAN.md), Gate 1–5 acceptance history, memory bank  
**Last updated:** 2026-12-27 (pointer only: owner-approved beta costing D1–D2 and landed-in-beta D5; design refined for MWAC arithmetic, landed disposition, and return reconciliation, then clarified for lock order, provenance lots, and P5 rejection; P0 still not approved; P1 not authorized). Costing, Inventory GL, and period-control design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md).

---

## 1. Purpose

Deliver supplier master data, a unified purchase document with partial goods receiving, landed costs, supplier returns, an append-only supplier sub-ledger, thin double-entry posting for purchase/AP/payment flows, and purchasing/supplier reports — without redesigning accepted Inventory Gate 1–5 behavior.

**Inbound stock rule (locked):** only **receiving** (and return posting) mutates stock, and only via `Modules\Inventory\Services\StockLedger` under `BranchContext`. **Confirming** a purchase never increases stock.

---

## 2. Decision register

### 2.1 Approved decisions (locked — Discovery §Q, 2026-12-15)

| # | Decision |
|---|----------|
| 1 | Purchasing precedes **full** Accounting. Build purchasing with a thin accounting integration boundary; then posting engine and financial workflows (Gates P7–P8). |
| 2 | One **unified** `purchases` document (no separate PO / supplier-invoice tables in Phase 2). |
| 3 | **Partial goods receiving** with accurate outstanding quantities. |
| 4 | Landed costs allocated **proportionally by purchase-line value** by default; authorized **manual overrides** allowed. |
| 5 | Append-only **supplier sub-ledger**; balances must reconcile to the AP **control account** in the GL. |
| 6 | Supplier **invoice numbers optional**; **internal purchase numbers unique**. |
| 7 | Shared monetary helpers in **`app/Support/Money`**. |
| 8 | **Users stay in `app/`** — no Users module. |
| 9 | **`purchasing.view-costs`** enforced independently via backend authorization (policies/Actions), not Filament visibility alone. |
| 10 | Controlled **supplier opening balances** with corresponding accounting treatment. |

### 2.2 Previously existing architecture (preserve)

| Item | Source |
|------|--------|
| InterNACHI modular monolith; modules under `app-modules/*/src` | Phase 0 |
| Filament Shield + Spatie Permission; teams disabled | Phase 0 |
| Scoped `BranchContext`; tenancy `/admin/branch/{code}`; policies + Actions | Phase 0.5 / 1B |
| Catalog company-wide; Inventory branch-scoped; StockLedger sole stock writer | Phase 1 |
| Decimal qty/money; append-only `stock_movements`; IMEI via `serial_unit_identifiers` | Phase 1B |
| Hybrid serialized/bulk; no `reserved_quantity` in Phase 1 | Phase 1 |
| **PostgreSQL only** (app + Pest `stockmanager_testing`); MySQL/SQLite not targets | Phase 0 / SRS stack |
| Domain logic in Actions/Services; Filament presentation only | Project rules |

### 2.3 Remaining unresolved decisions (owner approval required)

| ID | Topic | Notes |
|----|-------|-------|
| U1 | Tax on purchases | Rates/classes not in Catalog; Phase 2 totals may carry `tax_total = 0` until tax design |
| U2 | Purchase credit limits / supplier holds | Not in SRS detail — defer unless product asks |
| U3 | Over-receipt tolerance | Default **reject** qty_received > ordered; tolerance % not approved |
| U4 | Landed-cost / return effects after serial already **sold** | Phase 2 does **not** rewrite sold-unit COGS; full COGS correction deferred to Sales/Accounting follow-on |
| U5 | Chart of accounts seed chart (exact account codes) | P7 must propose a minimal PKR chart for owner review before seeding |
| U6 | Opening-stock Actions after Purchasing go-live | Soft-deprecate openings for operational branches — product call at P9 closeout |
| U7 | Whether supplier advances earn interest / have expiry | Not in SRS — **out of Phase 2**; advances are plain prepayments only |
| U8 | Multi-currency supplier bills | Deferred (SRS: PKR only initially) |
| U9 | Landed-cost expense **counter-account** when creditor ≠ purchase supplier (and preferred return reverse path) | Proposed default in §6.2 / §7; owner must approve CoA mapping with U5 |
| U10 | **Debit** supplier opening balances (supplier prepaid / debit balance at cutover) | Proposed: **supported** as `balance_type=advance` opening — owner confirm or exclude (§8.1). **Still pending** — gate impact §2.3.1 |
| U11 | Landed-cost variance / clearing account code when original expense creditor cannot be reversed 1:1 | Bundled with U5/U9 CoA proposal |
| U12 | Cash **refund** from supplier after overpayment/return vs retaining credit as advance only | Phase 2 **recommended default:** retain as supplier credit (`advance`); cash refund Action optional/deferred — owner confirm (§7.2) |
| U13 | Freight paid via temporary P&L expense vs dedicated clearing account before capitalization | Behavior defined in §6.2; exact CoA codes with U5 |
| U14 | Disposition of **non-capitalizable** landed cents to **Landed Cost Variance** (P&L) | Covers: (a) share of goods **returned before finalize** (`excluded_disposition`); (b) deferred share of quantities **cancelled by `ClosePurchase`** (`deferred_disposition`, §4.6); (c) clearing/liability residual left by a **post-finalize return** (§7.3 step 2); (d) reversal of (c) by a return-linked credit note. Recommended default: expense to a Landed Cost Variance P&L account — **never** capitalized into remaining stock. Account code with U5/U11. **Still pending** — gate impact §2.3.1 |
| U15 | Whether post-return goods may reopen `open_to_receive` on the same purchase line (replacements) | Phase 2 **default:** returns do **not** reopen receive capacity (`open_to_receive = Q − R_gross`); replacements = new purchase/line unless owner approves reopen (§6.1) |
| U16 | Recognition of AP-funded landed expenses | **RESOLVED 2026-12-19 — owner approved Option A.** Full supplier obligation is recognized in AP at expense finalization through **Landed Cost Clearing**; capitalization, excluded disposition, and deferred consumption credit clearing; inventory returns never reduce supplier AP automatically (§5.3.1, §6.2 “Landed expense payable recognition”, §7.3) |
| U17 | **OWNER DECISION REQUIRED** — whether Option A also applies to **accrued** landed expenses whose creditor is not yet known (`accrued_clearing`) | Today an accrued expense credits Accrued landed clearing only when cents are capitalized, so the deferred and excluded share of the accrual is not on the books — the same gap U16 closed for supplier-owed expenses. Recommended: apply the same pattern (finalize Dr Landed Cost Clearing / Cr Accrued landed liability for the full amount; reclass to supplier AP when the creditor is known). Until decided, the `accrued_clearing` funding source is **disabled** (§2.3.1); the capitalize-time behavior documented in §6.2 / §7.3 is the proposed fallback, not an approved one. **Still pending** |
| U18 | **OWNER DECISION REQUIRED** — accounting for a landed-expense **price reduction** credit note that is **not** linked to a returned quantity (`price_adjustment`, §6.2 “Supplier credit notes”) | Proposed default: Dr AP / Cr Landed Cost Variance (recovery to P&L); inventory carrying value and the deferred pool unchanged. Alternative: reduce landed cost of goods still on hand and of the deferred pool pro rata (needs a new negative-capitalization event; not designed). Consequence of the default: goods on hand keep the original landed cost; later deferred consumption still capitalizes the original amount. **Still pending** — gate impact §2.3.1 |
| U19 | **OWNER DECISION REQUESTED (optional change)** — whether an authorized commercial return may **target recognized commercial AP** (matching the supplier's credit note against an earlier invoice) instead of following the GRNI-first waterfall | Documented rule since P0.2 (2026-12-16), **unchanged**: every commercial return follows GRNI → unpaid commercial AP → supplier credit (§7.2) with no user choice. Both options give the same total supplier obligation (GRNI + commercial AP); they differ in how much later invoicing fits under open GRNI (§7.2 "Document-matching consequence"). Adopting the alternative would add an explicit, permissioned allocation mode to the return and its `purchase_return_commercial_allocations` row, change the recognition-cap examples, and require new tests; it is **not** adopted. Gate impact §2.3.1 |
| U20 | **OWNER DECISION REQUIRED** — how a branch-owned supplier payment may settle company-wide opening AP | Approved payment policy (§5.5): every payment has one `settlement_branch_id`, and an allocation may target only a payable of that same branch. Opening balances remain `branch_id = NULL` and must not be silently redistributed among branches (§8.1). Those two rules cannot both be satisfied by allocating a branch-owned advance to a null-branch opening. This plan does **not** choose a resolution. Until U20 is decided, `AllocatePayment` rejects `allocation_target = opening_ap`. Payment, unallocated advance, and same-branch commercial/landed allocation proceed. Gate impact §2.3.1 |

#### 2.3.1 Open decisions — affected behavior and gate impact

| ID | Still undecided | Accounting behavior affected | Gate blocked | Restricted scope allowed? |
|----|-----------------|------------------------------|--------------|---------------------------|
| U10 | Whether debit (supplier-owes-us) openings are supported | `opening_debit` → `advance` debit; Dr Supplier advances / Cr cutover clearing (§8.1) | **P2** (debit side only); P7 opening GL for debit openings | **Yes:** P2 ships credit openings only; `RecordSupplierOpeningBalance` rejects `side = debit` until U10 is confirmed |
| U14 | Whether non-capitalizable landed cents go to a Landed Cost Variance P&L account (and its code with U5/U11) | `excluded_disposition`, `deferred_disposition`, return step-2 reclass, return-linked credit notes (§6.2, §7.3) | **P5** dispositions; **P6** landed reversals of clearing/liability-funded postings; `ClosePurchase` with deferred cents | **Yes, only with explicit owner authorization of the restricted scope:** P5 finalize rejects any line with `excluded_i > 0`; `ClosePurchase` rejects while any finalized expense line has `deferred_remaining_i > 0`; P6 rejects returns that would release landed cents funded by Landed Cost Clearing, Freight clearing, or Accrued landed clearing. No placeholder account is ever used |
| U17 | Whether accrued (creditor-unknown) landed expenses follow the Option A pattern | `accrued_clearing` finalize, capitalization, dispositions, returns (§6.2, §7.3) | **P5/P6** for `accrued_clearing` only | **Yes:** `accrued_clearing` funding is rejected at expense creation until U17 is decided; `paid_expense` and `supplier_ap` proceed |
| U18 | Treatment of an unlinked landed price-reduction credit note | `price_adjustment` credit notes (§6.2) | **P6** for `price_adjustment` only | **Yes:** `return_in_transaction` and `return_subsequent` credit notes proceed; `price_adjustment` is rejected until U18 is decided |
| U19 | Whether a return may target recognized commercial AP before open GRNI | Commercial return allocation (§7.2) and therefore the recognition cap (§5.2) | **None** while the documented waterfall stands; P6 implements the waterfall only. If the owner adopts the alternative before P6, P6 scope and tests change accordingly | **Not applicable:** the waterfall is a complete rule; no targeted mode exists unless approved |
| U20 | How a branch-owned payment may settle null-branch opening AP | `allocation_target = opening_ap` (§5.5, §8.1) | **P8** for opening-AP allocation only | **Yes:** P8 records payments and same-branch commercial/landed allocations; opening-AP allocation is rejected until U20 is decided. Openings themselves stay null-branch |

Other open items (U1–U9, U11–U13, U15) keep their gate notes in the table above; U5/U9/U11/U13 block **P7** CoA seeding and role mapping only. They do not block P1–P6 operational records, which store semantic roles rather than CoA account IDs (§5.6.1).

### 2.4 Explicitly deferred (out of Phase 2)

- Separate purchase-order and supplier-invoice **document types** (unified `purchases` remains)  
- Separate GRN **module**; receipt batches implement partial GRN (§4.4)  
- Sales/POS, customers, sales returns/warranty  
- Full financial statement suite beyond AP aging, supplier statement, inventory **cost-basis** valuation, and thin TB/GL needed to prove posting  
- Multi-branch payment distribution, branch-specific bank accounts paying another branch, and inter-branch due-to/due-from or clearing books. Phase 2 supplier-balance reconciliation is branch-attributed; it is not a fully balanced independent trial balance per branch (§5.5)  
- Multi-currency; NativePHP/offline; Activitylog package; Spatie teams; `reserved_quantity`; partial **transfer** receipts; manufacturer-scoped IMEI  
- Catalog tax / supplier-SKU / purchase-UOM conversion  
- Domain events bus (unless a gate proves need)  
- Bill-first accrual (AP without goods) — receive-driven valuation remains  
- Redesign of Gate 1–5 opening/adjust/transfer Action **behavior** (additive StockLedger API + movement types only)

### 2.5 P0 / P0.1 remediation log

**2026-12-16 P0:** invoice recognition + partial GRNI→AP; landed-cost partial/rounding; return↔receipt; receive atomicity; opening cutover; advances; cancel/close; bulk layers; PostgreSQL; min Accounting before POS.

**2026-12-16 P0.1:** return journals split commercial vs landed (§7); invoice recognition lifecycle after returns (§5.2); explicit applied/deferred landed formulas (§6.1); supplier ledger `balance_type` (§5.3 / §9.1); idempotency globally unique + payload hash (§4.5); status validation fix; third-party landed creditor (§6.2); debit openings (§8.1 / U10); P7 cutover includes landed capitalization (§5.7 / §8.2).

**2026-12-16 P0.2:** returns after payment → AP waterfall + supplier credit/advance (§5.2 / §7.2); paid freight capitalization credits expense/clearing not Bank (§6.2); receipt-layer landed release invariants for repeated partial returns (§6.1 / §7.4).

**2026-12-16 P0.3:** finalize uses net-on-hand (not gross received) so returned-before-finalize share is not stuffed into remaining units (§6.1 / U14); immutable capitalization account snapshot for returns (§6.2 / §7.3); §5.3 advance debit/credit direction corrected.

**2026-12-16 P0.4:** full landed lifecycle (deferred vs released vs excluded); no negative `delta`; largest-remainder cent allocation; worked examples; U15 replacement receive policy.

**2026-12-16 P0.5:** `commercial_ap_open` vs landed-cost AP; immutable `purchase_expense_postings` per capitalize event; exact layer release + deferred consume algorithms; idempotency resolved before mutable status checks (§4.5 / §7).

**2026-12-16 P0.6:** receive always Cr GRNI (never Cr commercial AP); `supplier_ap_balance` = commercial + landed + opening; milli-unit commercial return math; FIFO-only capitalization reversal with append-only reversal rows; remove singular `purchase_receipt_id` from postings; per-level largest-remainder tie-breakers; canonical `supplier_payment_allocations`; excluded_disposition GL; idempotency canonical payload (§4.3–§9).

**2026-12-19 P0.6 review round 2:** commercial receipt value = cumulative line target − previously booked (batch-independent, §7.1); reversals scoped to the exact posting-layer link with lock-based aggregate enforcement (§6.2); PostgreSQL-safe idempotency claim/loser recovery (§4.5.2); all-zero line weights require authorized manual override (§6.1); single canonical `supplier_ledger_entries` schema (§9.1.1); explicit `supplier_payment_allocations` integrity (§5.5.1); canonical serialization v1 (§4.5.1); landed return examples per funding source with AP waterfall (§7.3); unambiguous reversal account fields (§6.2); U16 raised for AP-funded non-capitalized landed cents; §12 acceptance matrix expanded.

**2026-12-19 P0.6 U16 Option A incorporation:** owner approved U16 Option A. New immutable expense-level `purchase_expense_payable_recognitions` (full supplier AP at finalize, Dr Landed Cost Clearing / Cr AP); capitalization, excluded, and deferred consumption credit Landed Cost Clearing; payments target the recognition record (no longer capitalization postings); inventory returns reverse Inventory ↔ Clearing and reclassify the clearing residual to Landed Cost Variance without touching AP; supplier credit notes are separate append-only `purchase_expense_credit_notes`; stranded deferred cents on close disposed via `deferred_disposition` (U14 proposal); AP formula and §9/§12 reconciled; two idempotency scenarios added; receipt-layer rounding consequence documented; U17 raised for accrued expenses.

**2026-12-20 P0 final consistency review:** credit notes split into three kinds with one disposition each, caps, and a schema reference to the source expense (§6.2); U18 raised for unlinked price reductions; `ClosePurchase` defined as a formal short-close with an append-only `purchase_closures` record, per-line cancelled quantities, and a once-only `deferred_disposition` per expense line for **every** funding source (§4.6, §6.2) — superseding the `supplier_ap`-only rule of the previous round; postings now reference their expense line; operational records (P1–P6) vs GL journals (P7) split into one authoritative table with idempotent posting and back-post (§5.6); invoice recognition capped at open commercial GRNI (previous formula could under-cap) with an append-only, idempotent `purchase_invoice_recognitions` document (§5.2); module ownership and dependency model made authoritative (§3); open decisions with gate impact (§2.3.1).

**2026-12-20 return-allocation consistency check:** confirmed the documented GRNI → unpaid commercial AP → supplier credit waterfall as the only commercial return allocation (§7.2, unchanged policy); the §5.2 recognition-cap example was ambiguous about when the return happened relative to the second receipt and is restated with both orders (return when GRNI is open → recognizable 20; return when GRNI is 0 → recognizable 50). Return allocation is now stored in an insert-only `purchase_return_commercial_allocations` row per return (portions plus the before-balances) with deterministic CHECKs, and sub-ledger rows and GL journals (live and back-post) use the stored portions only. Exact open-GRNI formula including credit adjustments (§5.2); return-allocation acceptance matrix (§12). U19 raised for an optional owner-approved change (targeting recognized AP); not adopted.

**2026-12-22 ChatGPT QA Phase 0 remediation:** P1–P6 source records now store immutable semantic account **roles**, not `chart_of_accounts` IDs (those tables do not exist until P7). Canonical role vocabulary, P7 role→account resolution, mapping freeze, back-post, and reversal-from-frozen-journal rules are in §5.6.1. Earlier wording that required frozen `debit_account_id` / `credit_account_id` (and reversal `*_account_id` fields) **before** a journal exists is superseded; posted journals remain the account-ID snapshot used for audit and later reversals. Journal lines gain nullable `supplier_id` and `branch_id`, with reconciliation rules in §5.3.1 / §9.4. U5/U9/U11/U13/U14/U17/U18/U19 status unchanged. U13's choice of freight-expense vs freight-clearing role must be decided before a `paid_expense` posting can freeze `credit_role`; this is flagged, not silently decided.

**2026-12-22 ChatGPT QA Phase 0 Blocker 3:** owner-approved policy recorded — supplier payments are branch-owned. `supplier_payments.settlement_branch_id` is mandatory; a branch-specific financial account may pay only for its own branch; a company-wide account may pay for the selected settlement branch; unallocated advances stay on that settlement branch; allocations to commercial or landed payables must match that branch; cross-branch allocation is rejected atomically; unallocation reuses the original allocation's stored branch. Earlier wording that payment and allocation supplier-control lines use `branch_id = NULL` is superseded. Bank/cash lines still use the financial account's own branch (or NULL if the account is company-wide). Opening balances stay null-branch. Allocating a branch-owned payment to null-branch opening AP is raised as **U20** and is rejected until decided; it is not silently resolved. Full inter-branch books remain deferred.

---

## 3. Architectural boundaries (mandatory)

1. Purchasing **must not** write `stock_balances`, `stock_movements`, or serial location/status except through `StockLedger`.  
2. Inventory **must not** depend on Purchasing (Purchasing → Inventory only).  
3. Confirm purchase ≠ receive stock.  
4. Posted journals and posted supplier-ledger entries are **immutable**; corrections via reversal / compensating entries.  
5. Money via `app/Support/Money` (Phase 2); quantities remain decimal-string safe (Inventory `DecimalString` or shared helpers — migrate Inventory to shared Money only if a dedicated approved gate; **default for P1:** introduce `app/Support/Money` for Purchasing/Accounting first without forcing Inventory refactor).  
6. Module edges (architecture Pest) — **authoritative** (MASTER-SRS §10 mirrors this):

| Module | May depend on (code) | Must not depend on |
|--------|----------------------|--------------------|
| `Suppliers` | Core, Branches (membership patterns as needed), `app/Support` (Money; `app/Support/Accounting` contracts from P7, for posting opening balances) | Purchasing, Accounting module, Inventory |
| `Purchasing` | Inventory (public `StockLedger` API only), Suppliers (public services: supplier lookup, `SupplierLedger` writer), Catalog (read variants), Branches / BranchContext, `app/Support` (Money; `app/Support/Accounting` contracts from P7) | Accounting module internals (never imports Accounting models/services) |
| `Accounting` | Core, Branches (financial accounts may be branch-scoped), `app/Support` (implements the `app/Support/Accounting` contracts) | Purchasing, Suppliers, Inventory |
| Inventory | Catalog, Branches | **Purchasing**, Suppliers, Accounting |

**Accounting boundary:** `app/Support/Accounting` holds only contracts and DTOs: a journal-draft DTO built from account **roles** (§5.6.1 canonical vocabulary), a `GeneralLedgerPoster` contract, and a financial-account lookup contract. Accounting (P7) implements them and maps roles to CoA accounts (U5). The contracts are introduced with the Accounting module in P7; during P1–P6 they do not exist yet and **no domain Action calls any poster** (§5.6), so Purchasing and Suppliers run without the Accounting module. P1–P6 records may still store semantic roles as plain strings; they never store CoA account IDs. Database-level FKs that cross modules (for example `supplier_payments.financial_account_id`) are created by the migration of the gate that introduces the referencing table, after the referenced table exists; they are not code dependencies.

7. **Ownership (authoritative):**

| Data / operation | Owning module | Gate | Writers |
|------------------|---------------|------|---------|
| Supplier profiles (`suppliers`) | Suppliers | P1–P2 | Suppliers Actions |
| Supplier opening balances (`supplier_opening_balances`) | Suppliers | P1–P2 | `RecordSupplierOpeningBalance` |
| Supplier sub-ledger (`supplier_ledger_entries`, §9.1.1) | Suppliers (table + append-only `SupplierLedger` writer service) | P1 (table), rows from P2/P4+ | Only the `SupplierLedger` service; Purchasing calls it with typed source references. FK constraints from its reference columns to Purchasing tables are added by the Purchasing migration that creates each referenced table, so Suppliers code never references Purchasing |
| Purchases, items, receipts, receipt items, serial links, returns, return items, closures | Purchasing | P3–P6 | Purchasing Actions (stock only via `StockLedger`) |
| Commercial invoice recognitions (`purchase_invoice_recognitions`) | Purchasing | P7 (Action delivered with the posting engine) | `RecognizeSupplierInvoice` |
| Landed expenses, line allocations, overrides, **expense payable recognitions** | Purchasing | P5 | Finalize Action |
| Landed-cost **postings**, posting layers, posting serials, **reversals** | Purchasing | P5 (postings), P6 (reversals) | Finalize / receive / close / return Actions |
| Landed **supplier credit notes** (`purchase_expense_credit_notes`) | Purchasing | P6 | Return Action (in-transaction) and credit-note Action |
| Supplier payments and `supplier_payment_allocations` | Purchasing | P8 | Payment / allocate / unallocate Actions (targets are Purchasing documents and Suppliers openings; bank via the financial-account contract) |
| Chart of accounts, financial accounts, journal entries/lines, posting engine, back-post command | Accounting | P7 | `GeneralLedgerPoster` implementation only (no direct JE inserts from domain modules) |
| Supplier statement, AP aging, purchase register | Purchasing read models (or Reporting) | P9 | Read-only |

8. Filament never owns business rules.  
9. Do not refactor accepted Gate 1–5 functionality without a documented genuine dependency or defect.

### Known Gate 1–5 touch points (additive only)

| Change | Gate | Constraint |
|--------|------|------------|
| Add movement types `purchase`, `purchase_return` to enum + DB CHECK | P4 | Additive CHECK widen; no change to existing type semantics |
| Optional `purchaseItemId` on serialized create / set `purchase_item_id` | P4 | Additive API; openings/adjustments unchanged |
| FK `serial_units.purchase_item_id` → `purchase_items` | P4 | Nullable; delete policy documented in P4 |
| Cost visibility on Inventory read resources | P3+ | Policy/column visibility gated by `purchasing.view-costs` — **authorization**, not UX-only |

**Conflict note:** Phase 1 deferred “partial receipts” for **transfers**. Phase 2 **allows** partial receipts for **purchases**. Different document types — not a Gate 1–5 conflict.

**Conflict note:** Inventory Filament may show costs to Inventory viewers. Decision #9 requires backend cost protection — P3+ aligns Inventory cost columns with `purchasing.view-costs`.

---

## 4. Purchasing and receiving lifecycle

### 4.1 Unified purchase document

One `purchases` row represents the commercial and receiving lifecycle (order + invoice fields on the same document).

| Field (conceptual) | Rule |
|--------------------|------|
| `purchase_number` | Required; **unique** company-wide (internal) |
| `supplier_invoice_number` | Optional metadata (supplier’s bill reference string) |
| `commercial_received_amount` | Cumulative **commercial** value of posted receipts (append-only increment on receive; never rewritten) |
| `invoice_recognized_amount` | Cumulative GRNI→AP recognition via `RecognizeSupplierInvoice` (append-only increment; **never rewritten** after returns — §5.2) |
| `commercial_returned_amount` | Cumulative **commercial** value of posted returns (append-only) |
| `grni_return_credit_amount` | Cumulative commercial return applied to **GRNI** |
| `ap_return_credit_amount` | Cumulative commercial return applied to **AP** (never exceeds unpaid AP) |
| `advance_return_credit_amount` | Cumulative commercial return applied as **supplier credit** (`advance`) when AP already settled |
| `commercial_allocations_to_this_purchase` | Cumulative payment allocations to this purchase’s commercial AP (append-only) |
| `branch_id` | Receiving / liability branch; operate via BranchContext |
| `status` | See state machine |
| Line `quantity` | Ordered qty |
| Line `quantity_received` | Cumulative received (≤ quantity) |
| Line `quantity_returned` | Cumulative returned (≤ quantity_received) |
| Line `unit_cost` | Commercial unit cost (pre-landed unless receipt landed fields set) |

Derived (not stored, or stored as cache with reconciliation tests): see §5.2.

### 4.2 Status state machine

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> confirmed: ConfirmPurchase
  draft --> cancelled: CancelDraftPurchase
  confirmed --> partially_received: ReceivePurchaseItems partial
  confirmed --> received: ReceivePurchaseItems full
  partially_received --> partially_received: ReceivePurchaseItems more
  partially_received --> received: ReceivePurchaseItems completes lines
  confirmed --> cancelled: CancelConfirmedPurchase_if_zero_received
  partially_received --> closed: ClosePurchase
  received --> closed: ClosePurchase
  closed --> closed: payments_may_continue
```

| Status | Meaning |
|--------|---------|
| `draft` | Editable header/lines; **no** stock; **no** receive; **no** invoice recognition |
| `confirmed` | Commercial terms locked for receiving; **still no stock** until receive |
| `partially_received` | At least one posted receipt; some lines still outstanding |
| `received` | All lines fully received (`quantity_received = quantity` for every line) |
| `closed` | No further **receive**; may still recognize invoice, allocate payments, or post returns within returnable qty (see §4.6) |
| `cancelled` | Terminal; **zero** quantity ever received; no financial stock postings |

### 4.3 Confirm vs receive

| Operation | Stock | Supplier ledger / AP | Notes |
|-----------|-------|----------------------|-------|
| `ConfirmPurchase` | **None** | None | Locks lines/costs for receiving |
| `ReceivePurchaseItems` | **Yes** via StockLedger | **Cr GRNI only** for commercial receipt value | Only path that increases stock; **never** Cr commercial AP |
| `RecognizeSupplierInvoice` | None | Dr GRNI / Cr commercial AP (partial allowed, capped at open GRNI) | Sole path GRNI→commercial AP; see §5.2–5.3 |
| `CancelDraftPurchase` / `CancelConfirmedPurchase` | None | None | §4.6 |
| `ClosePurchase` | None | None (landed `deferred_disposition` postings only, no supplier ledger row) | Formal short-close; §4.6 |

Ledger effects in this table are the **business accounting rule**. In P1–P6 they are recorded as operational / sub-ledger rows only; balanced GL journals for them are created by the Accounting posting engine from P7 (§5.6).

**Locked receive accounting (P0.6):** Receiving **always** posts commercial inventory value as `Dr Inventory / Cr GRNI`. Receiving must **not** credit commercial AP, even if invoice recognition already occurred or will occur later. Bill-first accrual (AP without goods) remains **out of Phase 2** (§2.4). Invoice recognition is the only Action that transfers amounts from GRNI to commercial AP.

### 4.4 Receipt batches

Phase 2 uses **`purchase_receipts` / `purchase_receipt_items`** (and serial links) as the GRN implementation detail on the unified purchase — not a separate PO/invoice split.

| Rule | Detail |
|------|--------|
| Outstanding | `quantity - quantity_received` per line |
| Cap | Reject if batch would make `quantity_received > quantity` (U3: no tolerance) |
| Serialized | Exactly `qty` new units; `purchase_item_serials` + `serial_units.purchase_item_id`; also link serial → **`purchase_receipt_item_id`** for return traceability |
| Bulk | `recordBulkDelta` with commercial `unit_cost`; receipt item stores qty (milli-units) + commercial value computed by the **cumulative line** rule (§7.1) |
| One item per line per receipt | A receipt contains at most one `purchase_receipt_items` row per `purchase_item_id` (UNIQUE `(purchase_receipt_id, purchase_item_id)`); duplicate lines in a request are rejected (§4.5.1) |
| Duplicate / concurrent | §4.5 |

**Confirm never calls StockLedger.**

### 4.5 Receive / return: processing order, atomicity, idempotency (P0.5 / P0.6)

**Locked order** for `ReceivePurchaseItems` and `PostPurchaseReturn` (same semantics):

1. Authenticate user; authorize operation permission (`purchasing.receive` / `purchasing.post-return`).  
2. Resolve `BranchContext`; assert operate + branch access for the purchase branch.  
3. Stateless request validation and normalization into the **canonical payload** (§4.5.1). Malformed input (unknown fields, more than 3 quantity decimals, duplicate lines/serials) is rejected here; this never consults mutable purchase state.  
4. Compute `payload_hash` = lowercase hex SHA-256 of the canonical payload bytes (§4.5.1).  
5. **Pre-check** (plain read, outside the write transaction): look up `idempotency_key` in the operation table (`purchase_receipts` or `purchase_returns`; key unique company-wide per table).  
6. **If key exists →** replay path (§4.5.2 “Replay path”). No mutable validation, no mutation.  
7. **Only if key is new →** write transaction (§4.5.2 “Claim path”): lock purchase; re-check key; claim key with `INSERT … ON CONFLICT DO NOTHING`; then mutable validation:  
   - Receive: status ∈ {`confirmed`,`partially_received`}; each qty ≤ outstanding; serial/IMEI rules.  
   - Return: returnable qty; serial `in_stock` at branch; layer/posting-link limits (§6.2).  
8. Insert remaining domain rows (items + serials); StockLedger; supplier sub-ledger rows (**receive → `grni` credit only**, never commercial AP; return → GRNI/AP/advance waterfall recorded first in `purchase_return_commercial_allocations`, §7.2) and landed reversals; from P7 only, the GL journal for the document through `GeneralLedgerPoster` in the same transaction (§5.6); commit.  
9. Any concurrent duplicate is resolved by §4.5.2; a loser never continues inside an aborted transaction.

**Invariant:** same-key/same-payload replay succeeds even if the purchase was later `closed` or quantities changed after the original success.

| Concern | Rule |
|---------|------|
| Key | NOT NULL; UNIQUE per table (`purchase_receipts.idempotency_key`, `purchase_returns.idempotency_key`; same pattern for `purchase_invoice_recognitions` and standalone `purchase_expense_credit_notes`, §4.5.1 “Other keyed Actions”) |
| Payload | Stored `payload_hash` + `payload_canon_version` on the created header row |
| Failure after claim | Full rollback, including the claimed header row; the key is **not** consumed by a failed request (a retry with the same key re-runs validation) |
| StockLedger refs | Receipt/return item; movement `purchase` / `purchase_return` |
| Isolation | PostgreSQL default `READ COMMITTED` (each statement sees rows committed before it starts — required by the re-check in §4.5.2) |

#### 4.5.1 Canonical idempotency payload and serialization (v1)

**Included fields** (economically material — any change changes the hash):

| Key | Receive | Return | Notes |
|-----|---------|--------|-------|
| `canon_v` | `1` | `1` | Canonicalization version |
| `operation` | `"receive"` | `"return"` | |
| `company_id` | int | int | Single company today; kept for forward safety |
| `branch_id` | int | int | Purchase branch from BranchContext |
| `purchase_id` | int | int | |
| `business_date` | `"YYYY-MM-DD"` or `null` | same | Only if the client may set the receive/return date; `null` = server date |
| `reason_code` | — | string or `null` | Return reason code (always present for returns) |
| `lines[]` receive | `purchase_item_id`, `quantity_milli`, `serial_identities[]` | — | `serial_identities` only for serialized variants, else `[]` |
| `lines[]` return | — | `purchase_item_id`, `purchase_receipt_item_id`, `serial_unit_id` (int or `null`), `quantity_milli` | |
| `landed_credit_notes[]` | — | `purchase_expense_payable_recognition_id`, `amount_cents`, `supplier_document_number` (string or `null`) | Optional supplier credit notes recorded with the return (U16 Option A, §6.2 / §7.3); `[]` when none. Money the user enters, so it is hashed |

**Excluded fields** (transport / audit / server-derived — never hashed):

- Client timestamps, request UUIDs other than `idempotency_key`, user-agent, IP.  
- Display labels, sort preferences, UI-only flags, free-text notes.  
- Actor user id (authorization runs before replay; the stored row keeps the original `created_by`).  
- **All server-derived amounts.** Receiving always uses the confirmed purchase-line `unit_cost` (no client cost input; corrections follow §4.6). Return commercial and landed amounts are server-derived (§7.1, §6.1). The only client money input in receive/return payloads is `landed_credit_notes[].amount_cents` (included above).

**Serialization rules (deterministic):**

| Concern | Rule |
|---------|------|
| Format | JSON, no insignificant whitespace, UTF-8 bytes, no BOM |
| Object keys | Every key defined for the operation is present; sorted ascending by byte value (all keys are ASCII) |
| Null vs missing | Optional values are emitted as explicit `null`; a missing optional input and an explicit `null` hash identically. Unknown input keys → reject at step 3 (never silently dropped, except the excluded list above) |
| Integers | JSON integers only: no decimal point, no exponent, no leading zeros, no `+`, no `-0`. Ids are integers |
| Quantity | Input decimal string parsed exactly to integer milli-units (`"1.5"` → `1500`, `"2"` → `2000`). More than 3 fractional digits → reject (never round). Must be `> 0`. Serialized lines must be multiples of 1000 |
| Money | Only `landed_credit_notes[].amount_cents` (return) and the `amount_cents` of the other keyed Actions: input decimal string parsed exactly to integer cents (`"50"` → `5000`, `"50.5"` → `5050`); more than 2 fractional digits → reject (never round); must be `> 0`; emitted as a JSON integer |
| Strings | Apply the existing Inventory identifier rule (Gate 1–5 `StockLedger`): trim surrounding whitespace; empty → `null`. No Unicode normalization or case folding, so hash equality matches stored identity equality byte-for-byte |
| Duplicate lines | Receive: at most one line per `purchase_item_id`. Return bulk: at most one line per `purchase_receipt_item_id`. Return serialized: at most one line per `serial_unit_id`. Return credit notes: at most one per `purchase_expense_payable_recognition_id`. Duplicates → reject (never merged) |
| Duplicate serials | Any repeated serial identity within the request → reject |
| Array order | Receive `lines` by `purchase_item_id` ASC; `serial_identities` by byte order ASC of the normalized string. Return `lines` by `purchase_receipt_item_id` ASC, then `serial_unit_id` ASC with `null` first; `landed_credit_notes` by `purchase_expense_payable_recognition_id` ASC |
| Hash | `payload_hash = lowercase_hex(SHA-256(canonical_bytes))` (64 chars) |
| Versioning | `payload_canon_version` stored with the row. On replay, the incoming request is canonicalized with the **stored** version's rules before comparison; old canonicalizers are retained |

**Behavior (unchanged guarantees):**

- Same key + same canonical payload → replay original result (after authz + BranchContext).  
- Same key + different canonical payload → conflict.  
- Existing-key replay happens **before** mutable business-state validation.  
- Concurrent duplicates: DB UNIQUE on `idempotency_key` + PostgreSQL-safe recovery (§4.5.2).

**Other keyed Actions (same order, serialization, claim, and replay rules; `canon_v = 1`):**

| Action (`operation`) | Header table (UNIQUE `idempotency_key`) | Included fields besides `canon_v`, `operation`, `company_id`, `branch_id`, `purchase_id` |
|----------------------|------------------------------------------|----------------------------------------------------------------------------------------|
| `RecognizeSupplierInvoice` (`"recognize_invoice"`) | `purchase_invoice_recognitions` (§5.2) | `amount_cents`, `supplier_invoice_number` (string or `null`), `business_date` (or `null`) |
| `RecordLandedCreditNote` (`"landed_credit_note"`) | `purchase_expense_credit_notes` (standalone kinds, §6.2) | `credit_note_kind`, `purchase_expense_payable_recognition_id`, `purchase_return_id` (int or `null`), `amount_cents`, `supplier_document_number` (string or `null`), `credit_note_date` |

Money fields follow the Money rule below. Mutable checks (status, open GRNI, open AP, caps) run only after a successful claim, under the purchase lock.

`ClosePurchase` is **not** client-keyed: closing is a one-time event per purchase guarded by UNIQUE `purchase_closures.purchase_id` (§4.6).

#### 4.5.2 PostgreSQL-safe claim and loser recovery

PostgreSQL aborts the current transaction after an unhandled error such as a unique violation (SQLSTATE `23505`); every later statement in it fails until rollback. The flow therefore never relies on catching that error and continuing.

**Claim path** (inside one write transaction, after steps 1–5 found no key):

1. `SELECT … FROM purchases WHERE id = :purchase_id FOR UPDATE`. A concurrent request for the same purchase blocks here until the other transaction commits or rolls back.  
2. **Re-check** the key with a fresh statement. Under `READ COMMITTED` it sees a winner that committed while this request waited. If found → `ROLLBACK`, then go to the replay path.  
3. Claim: `INSERT INTO purchase_receipts (…, idempotency_key, payload_hash, payload_canon_version) VALUES (…) ON CONFLICT (idempotency_key) DO NOTHING RETURNING id`. `ON CONFLICT DO NOTHING` does not raise and does not abort the transaction. If another uncommitted transaction holds the same key (e.g. a different purchase id in the payload, so no shared purchase lock), PostgreSQL waits for it to finish first.  
4. If `RETURNING` produced **no row** → the key belongs to someone else → `ROLLBACK` (nothing else was written), then go to the replay path.  
5. If a row was returned → this request is the winner. Run mutable validation (§4.5 step 7), write items, serials, StockLedger movements, supplier ledger rows, and — only once the P7 posting engine is live — the document's journal (§5.6), then `COMMIT`. A validation failure rolls back everything, including the claimed row.

**Fallback:** if a `23505` on the idempotency constraint still surfaces (e.g. code path without `ON CONFLICT`), the whole transaction (or the savepoint opened immediately before the insert) is rolled back **before** any further query; the request then continues on the replay path in a new statement outside the aborted transaction. Laravel transaction auto-retry (`attempts > 1`) is not used for this flow.

**Replay path** (outside any aborted transaction):

1. Read the header row by `idempotency_key` (it is committed, because the winner committed before releasing its locks or its insert became visible).  
2. Authorization for the stored row: the stored `branch_id` must be accessible to the current user under BranchContext; otherwise respond as a conflict without exposing the stored document.  
3. Canonicalize the incoming request with the stored `payload_canon_version`; compare with stored `payload_hash`.  
4. Equal → return the stored result (header + items as persisted; nothing is recomputed). Different → conflict.

**No duplicates:** the claimed header row, items, StockLedger movements, supplier ledger rows, and journals are written in one transaction behind the single successful claim, so a loser can never produce a second receipt, return, stock movement, journal, or ledger entry.

### 4.6 Cancellation, closing, and corrections

| Action | Allowed when | Effect |
|--------|--------------|--------|
| `CancelDraftPurchase` | `draft` | Terminal `cancelled`; delete or soft-discard draft lines per implementation (no stock/GL) |
| `CancelConfirmedPurchase` | `confirmed` **and** `quantity_received = 0` on all lines | Terminal `cancelled` |
| `ClosePurchase` | `partially_received` or `received` | Formal short-close (below): sets `closed`, cancels every outstanding quantity, **blocks further receive**; does **not** reverse stock or clear GRNI/AP; disposes open deferred landed cents once (§6.2) |
| Re-open closed | **Not in Phase 2** unless owner unlocks later | Unresolved product need → treat as deferred |
| Correct commercial `unit_cost` after confirm | **Not** by editing posted lines | Use compensating purchase correction flow **Deferred**; before any receive, `CancelConfirmed` + new draft is allowed |
| Correct after receive | Never mutate posted receipt/stock silently | Reverse via **purchase return** (§7) and/or Accounting reversal journals; optional replacement purchase |
| Un-close / un-cancel | Forbidden | — |

**Closed purchases:** invoice recognition and payment allocation **remain allowed**. Returns remain allowed up to returnable qty. Receiving is forbidden.

#### 4.6.1 `ClosePurchase` — formal short-close (authoritative)

| Question | Rule |
|----------|------|
| May a purchase close with unreceived quantity? | **Yes** (approved state machine: `partially_received → closed`). A `received` purchase closes with nothing outstanding |
| Is explicit cancellation of outstanding quantity required? | **Yes — `ClosePurchase` itself is that explicit cancellation.** It requires permission `purchasing.close` and a reason, and records the cancelled quantity per line; there is no separate line-cancel Action in Phase 2 |
| When are deferred landed cents disposed? | Only inside the close transaction, **after** the cancelled quantities are recorded, for every finalized expense line with `deferred_remaining_i > 0` (all funding sources, §6.2 “Excluded and deferred disposition”). Until U14 is confirmed, close is rejected in this case (§2.3.1) |
| Further receipts after close? | **Prohibited**: `ReceivePurchaseItems` requires status ∈ {`confirmed`, `partially_received`}; `open_to_receive_i = Q_i − R_gross_i − cancelled_i = 0` for every line. Replacement goods use a new purchase |
| Duplicate close requests | Close locks `purchases … FOR UPDATE`, then checks for an existing closure. UNIQUE `purchase_closures.purchase_id` guarantees at most one closure. A second or concurrent request writes nothing and returns `PurchaseAlreadyClosed` with the stored closure |
| Deferred disposition unique / idempotent? | Yes: at most one `deferred_disposition` posting per expense line (partial UNIQUE index, §6.2), created only by the single successful close (or by a later finalize on the closed purchase, below). It sets `deferred_remaining_i = 0`, so no later event can consume or dispose those cents again |
| Expense finalized **after** close | Allowed. Lifecycle buckets are computed normally (`Out_at_finalize_i` = cancelled qty); the deferred bucket is disposed by a `deferred_disposition` posting in the **same** finalize transaction, so it never sits as consumable deferred |
| Corrections / reopening | Reopen and un-close are **forbidden** in Phase 2. A mistaken close is corrected only prospectively: a new purchase for the outstanding goods (with its own landed expense if any). The closure, cancelled quantities, and disposition postings are never updated or reversed; previously disposed cents are never re-capitalized (owner-visible consequence) |
| Posting layers | `deferred_disposition` has **zero** posting-layer links (composite FK restricts links to capitalize events), so it is never inventory-reversible and does not change any receipt-layer valuation |
| Clearing reconciliation | For `supplier_ap`, clearing decreases by exactly the disposed cents and the invariant `Landed Cost Clearing = Σ open deferred` still holds (both sides drop to 0 for the line) |

**Append-only records:** `purchase_closures` (`id`, `uuid`, `purchase_id` **UNIQUE**, `closed_at`, `reason`, `closed_by`) and `purchase_closure_lines` (`purchase_closure_id`, `purchase_item_id`, `quantity_cancelled_milli ≥ 0` = `Q_i − R_gross_i` at close; UNIQUE `(purchase_closure_id, purchase_item_id)`). The deferred disposition postings reference the closure (`source_closure_id`); each posting is its own posting source (§5.6), the closure has no journal. Journal per disposed line (§6.2):

```
Dr Landed Cost Variance (U14)                   deferred_remaining_i
   Cr <expense line's funding account>                   deferred_remaining_i
   # supplier_ap → Landed Cost Clearing; paid_expense → Freight expense / clearing;
   # accrued_clearing → Accrued landed clearing (U17); closed_period_variance → no JE (would net to 0)
```

---

## 5. Accounting integration

### 5.1 Sequencing (invoice vs goods) — receive-driven

| Scenario | Treatment |
|----------|-----------|
| Any goods receive (before or after partial invoice recognition) | Dr Inventory, Cr **GRNI** for receipt **commercial** value — **always**; never Cr commercial AP on receive (§4.3) |
| `RecognizeSupplierInvoice` (partial or full) | Dr **GRNI**, Cr commercial **AP** for recognition amount; never rewrite after returns (§5.2) |
| `supplier_invoice_number` alone | **Metadata only** — does **not** post GL or clear GRNI |
| Bill without goods | **Deferred** (not Phase 2) — no implicit bill-first exception |

### 5.2 Supplier invoice recognition (explicit Action) and post-return lifecycle

**Action:** `RecognizeSupplierInvoice`

| Input | Rule |
|-------|------|
| `purchase_id` | Status ∈ {`confirmed`, `partially_received`, `received`, `closed`} |
| `amount` | Money string → integer cents; `amount > 0` |
| `supplier_invoice_number` | Optional metadata only |
| `idempotency_key` | Required; §4.5.1 “Other keyed Actions” |
| Cap | `amount ≤ remaining_recognizable_amount` (formula below), computed under the purchase lock |

**Recognition limits (authoritative):**

| Case | Rule |
|------|------|
| Maximum recognizable | **Open commercial GRNI** of the purchase: `remaining_recognizable_amount = grni_balance`. Never more than received commercial value net of returns credited to GRNI and of earlier recognitions |
| Partial recognition | Allowed: any `0 < amount ≤ grni_balance` |
| Multiple recognitions | Allowed; each is its own append-only `purchase_invoice_recognitions` row; each one reduces `grni_balance` |
| After partial receiving | Only the received (and not yet recognized) commercial value is eligible; outstanding unreceived quantity is never recognizable |
| Invoice amount > open GRNI | **Rejected in full** (`InvoiceRecognitionExceedsOpenGrni`); no partial clamp, no AP for the excess. The user may recognize the eligible amount now and the rest after further receipts. Bill-first AP remains out of Phase 2 (§2.4) |
| Retries | Same key + same payload → stored recognition returned; different payload → conflict (§4.5) |
| Concurrent requests | Both lock `purchases … FOR UPDATE`; the second recomputes `grni_balance` after the first commits, so the sum of recognitions can never exceed eligible GRNI |
| Closed purchase | Allowed (§4.6) within the same cap |

**Document:** `purchase_invoice_recognitions` (`id`, `uuid`, `purchase_id`, `amount_cents > 0`, `supplier_invoice_number` nullable, `recognized_on`, `idempotency_key` UNIQUE, `payload_hash`, `payload_canon_version`, GL state columns, `created_by`, `created_at`). Append-only. `invoice_recognized_amount` is the cached Σ of these rows (reconciliation test). Its two sub-ledger rows (`grni` debit, `ap` credit `payable_kind=commercial`) reference it as `source_type/source_id`.

**Historical fields (never rewritten downward):**

| Field | Meaning |
|-------|---------|
| `commercial_received_amount` | Σ commercial value of receipts |
| `invoice_recognized_amount` | Σ recognition Actions (GRNI→AP). **Not reduced** when goods are later returned |
| `commercial_returned_amount` | Σ commercial value of returns |
| `grni_return_credit_amount` / `ap_return_credit_amount` / `advance_return_credit_amount` | How return commercial value was applied (§7.2) |
| `commercial_allocations_to_this_purchase` | Σ commercial AP allocations (append-only) |

**Derived balances — commercial purchase payable only** (never includes landed-cost AP — §5.3.1):

```
grni_balance =
    Σ purchase_receipts commercial value                    # receive: grni credit
  − Σ purchase_invoice_recognitions.amount_cents            # recognize: grni debit
  − Σ purchase_return_commercial_allocations.grni_portion_cents   # return, GRNI step of §7.2
  = commercial_received_amount − invoice_recognized_amount − grni_return_credit_amount
  = Σ (credit − debit) of the purchase's grni sub-ledger rows

remaining_recognizable_amount = grni_balance          # ≥ 0

commercial_ap_open =
  invoice_recognized_amount − ap_return_credit_amount − commercial_allocations_to_this_purchase
  # ≥ 0 always; waterfall never debits commercial AP beyond this
```

**Credit adjustments and open GRNI:** only the GRNI portion of a commercial return reduces `grni_balance`. The AP and advance portions of a return, payment allocations and unallocations, landed-expense recognitions, landed credit notes, and supplier openings never change commercial GRNI. Phase 2 has no commercial supplier credit-adjustment document other than a return; a commercial price reduction without a return would need its own owner-approved rule and is not part of this plan.

**Why open GRNI is the cap (supersedes the earlier `received − returned − recognized` formula):** returns allocated to AP or advance (§7.2) already reduced the payable side, so subtracting them again from the recognizable amount under-caps later receipts. The cap therefore depends on **when** the return happened, because the §7.2 waterfall reads the balances at that moment:

| Sequence (Rs.) | Return allocation (§7.2) | Open GRNI after | Commercial AP open | Remaining recognizable |
|----------------|--------------------------|-----------------|--------------------|------------------------|
| **A.** Receive 150, recognize 100 (GRNI 50), **return 30** | GRNI 30, AP 0, advance 0 | 150 − 100 − 30 = **20** | 100 | **20** |
| **B.** Receive 100, recognize 100 (GRNI 0), **return 30**, then receive 50 | GRNI 0, AP 30, advance 0 | 150 − 100 − 0 = **50** | 70 | **50** |

In both, total commercial obligation to the supplier is GRNI + AP = 120 = 150 received − 30 returned. In B the superseded formula gave 150 − 30 − 100 = 20 (under-cap). In A both formulas give 20. Where no return used the AP or advance path, both formulas agree.

**Reconciliation (per purchase):** `grni_balance` = Σ purchase `grni` sub-ledger rows = (from P7) GL GRNI lines tagged to the purchase; `commercial_ap_open` = Σ purchase `ap` rows with `payable_kind=commercial`; `commercial_received_amount = invoice_recognized_amount + grni_return_credit_amount + grni_balance`; `grni_return_credit_amount` / `ap_return_credit_amount` / `advance_return_credit_amount` = Σ of the stored portions in `purchase_return_commercial_allocations` (§7.2) = Σ of the purchase's return-sourced `grni` / commercial `ap` / `advance` sub-ledger rows = (from P7) the GRNI / AP / Supplier advances lines of the return journals.

**Naming:** Prefer `commercial_ap_open` everywhere. Do **not** call this “AP balance” when landed-cost payables also exist.

**Invariant:** `grni_return + ap_return + advance_return = commercial_returned`.  
**Invariant:** `grni_balance ≥ 0`, `commercial_ap_open ≥ 0`.  
**Invariant:** `invoice_recognized_amount` and commercial allocations only increase.

**Worked commercial examples:** unpaid, partially paid, fully paid, and uninvoiced returns are in §7.3 (C1–C5), using `commercial_ap_open`.

**Effects of `RecognizeSupplierInvoice`:** append a `purchase_invoice_recognitions` row; increase `invoice_recognized_amount`; sub-ledger `grni` debit + `ap` credit with `payable_kind=commercial` (§5.3.1); GL Dr GRNI / Cr AP from P7 (§5.6); no StockLedger; does **not** change landed-cost AP.

**Locked receive policy:** Dr Inventory / Cr GRNI for **commercial** only. Landed capitalization is §6.2 / `purchase_expense_postings`.

### 5.3 Control accounts and supplier sub-ledger `balance_type`

GL controls (company): Inventory, GRNI, AP, Supplier advances — exact codes via U5.

**Conceptual schema (Suppliers module — not implemented in P0):** the single canonical definition of `supplier_ledger_entries` (columns, CHECKs, reference rules, GL state) is **§9.1.1**. Each row has a required **`balance_type`** ∈ {`ap`, `grni`, `advance`} **in addition to** `entry_type`, and AP rows carry `payable_kind`. Do **not** infer category from `entry_type` alone. Amounts below are `debit_cents` / `credit_cents`.

| `balance_type` | Nature | **Increases** | **Decreases** |
|----------------|--------|---------------|---------------|
| `ap` | Liability | **Credit** (invoice recognize, credit opening, landed expense payable recognition, unallocate) | **Debit** (allocation, commercial AP-path return, landed credit note) |
| `grni` | Liability clearing | **Credit** (receive commercial **only**) | **Debit** (invoice recognize, GRNI-path return) |
| `advance` | Asset (prepaid / supplier credit) | **Debit** (payment, return→supplier credit, debit opening U10) | **Credit** (allocate to AP target, optional cash refund U12) |

**Balance formulas (agree with the table):**

```
ap_balance(S)     = sum(credit) − sum(debit)    # liability; credit increases; supplier_id = S
grni_balance(S)   = sum(credit) − sum(debit)    # liability clearing; credit increases
advance_balance(S) = sum(debit) − sum(credit)   # asset; debit increases
```

**Which transactions post which type:**

| Transaction | Ledger effect |
|-------------|----------------|
| Receive (commercial) | `grni` **credit** only — **never** `ap` |
| Recognize invoice | `grni` **debit** + `ap` **credit** (`payable_kind=commercial`) |
| Return → GRNI path | `grni` **debit** |
| Return → commercial AP path (≤ `commercial_ap_open`) | `ap` **debit**, `payable_kind=commercial` |
| Landed expense payable recognition (finalize, U16 Option A) | Creditor: `ap` **credit** full expense amount, `payable_kind=landed_cost`, linked to the recognition record (creditor may differ from purchase supplier) |
| Landed capitalization / excluded / deferred consumption / inventory-return reversal | **No supplier ledger entry** (GL only: Inventory, Landed Cost Clearing, Landed Cost Variance) |
| Landed supplier credit note | Creditor: `ap` **debit** up to `landed_ap_open(R)`; excess → `advance` **debit** (§7.3) |
| Unallocate (correction of an allocation) | `ap` **credit** (same `payable_kind`) + `advance` **debit** |
| Allocate payment to commercial AP | `advance` credit + `ap` debit (`payable_kind=commercial`) |
| Allocate payment to landed AP | `advance` credit + `ap` debit (`payable_kind=landed_cost`) |
| Allocate payment to opening AP | `advance` credit + `ap` debit (`payable_kind=opening`) |
| Return → supplier credit | `advance` **debit** |
| Supplier payment | `advance` **debit** |
| Optional cash refund (U12) | `advance` **credit** (+ Bank debit in GL) |
| Credit opening | `ap` **credit**, `payable_kind=opening` |
| Debit opening (U10) | `advance` **debit** (not AP) |

Same supplier may hold non-zero `ap`, `grni`, and `advance` simultaneously. **Advance openings are never classified as AP.**

### 5.3.1 Commercial AP, landed-expense AP, and opening AP (P0.5 / P0.6 / U16 Option A)

| Category | How created | Creditor | Payable record (settlement target) | Sub-ledger |
|----------|-------------|----------|-------------------------------------|------------|
| **A. Commercial purchase payable** | `RecognizeSupplierInvoice` | Purchase supplier | The purchase (`commercial_ap_open`, §5.2) | `balance_type=ap`, `payable_kind=commercial`, `purchase_id` |
| **B. Landed-expense payable** | Expense finalization for `funding_source = supplier_ap` (U16 Option A) — **full** expense amount, once | Purchase supplier **or** third party | `purchase_expense_payable_recognitions` row R (§6.2) | `balance_type=ap`, `payable_kind=landed_cost`, `purchase_expense_payable_recognition_id`, `purchase_id` |
| **C. Opening AP** | `RecordSupplierOpeningBalance` credit side (§8.1) | Named supplier | `supplier_opening_balances` row O | `balance_type=ap`, `payable_kind=opening`, `supplier_opening_balance_id` (no `purchase_id`) |

Landed-expense AP is **independent of capitalization**: capitalization, excluded disposition, deferred consumption, and inventory-return reversals move amounts between Inventory, Landed Cost Clearing, and Landed Cost Variance only. None of them creates, increases, or reduces AP.

**Component formulas (supplier S; all amounts integer cents):**

```
commercial_purchase_ap(S) =
  Σ (credit − debit) where balance_type=ap AND payable_kind=commercial AND supplier_id=S
  # = Σ over S's purchases of commercial_ap_open
  #   (invoice recognitions − commercial AP-path return credits − net commercial allocations)

landed_ap_open(R) =                          # per landed payable recognition R
  R.amount_cents
  − Σ net allocations targeting R            # allocate − unallocate
  − Σ credit note AP portions against R      # purchase_expense_credit_notes.ap_cents
  # ≥ 0; equals Σ (credit − debit) where balance_type=ap AND payable_kind=landed_cost
  #   AND purchase_expense_payable_recognition_id=R

landed_expense_ap(S) = Σ_R landed_ap_open(R) where R.creditor_supplier_id = S

opening_ap_open(O) =                         # per credit-side opening document O
  O.amount_cents − Σ net allocations targeting O          # ≥ 0
opening_ap(S) = Σ_O opening_ap_open(O) for supplier S

supplier_ap_balance(S) =
    commercial_purchase_ap(S)
  + landed_expense_ap(S)
  + opening_ap(S)
  = Σ (credit − debit) where balance_type=ap AND supplier_id=S
```

Equivalently, as a roll-forward: recognitions (commercial invoice recognitions + full landed payable recognitions + credit openings + unallocations) − settlements (net payment allocations) − supplier credit adjustments (commercial AP-path return credits + landed credit note AP portions). Supplier **debit** adjustments that exceed open AP are carried as `advance` (supplier credit), never as negative AP.

**Opening AP settlement:**

1. Supplier payment still Dr advances / Cr Bank (full amount).  
2. Allocation targets `allocation_target=opening_ap` with `supplier_opening_balance_id` (credit-side opening document, §9.1): Dr AP (`payable_kind=opening`) / Cr advances. **Until U20 is decided this allocation is rejected**, because the payment is branch-owned and the opening remains null-branch (§5.5).  
3. Allocations append-only; may not exceed `opening_ap_open(S)`.  
4. Supplier **statement** shows opening AP as a distinct line type (cutover opening), separate from purchase invoices (commercial AP) and landed-expense bills (landed AP, one line per recognition with its credit notes and allocations).  
5. Debit openings (U10) post to `advance`, **not** into `supplier_ap_balance`.

**Dimensions vs GL control:**

- **Supplier dimension:** every AP / GRNI / advance sub-ledger row carries `supplier_id`. From P7, every journal line whose `account_role` is `ap_control`, `grni`, or `supplier_advances` carries that same `supplier_id` (§9.4). Reconcile **per supplier and balance type**: the sub-ledger balance equals Σ (credit − debit) of GL lines with that control role **and** `supplier_id = S`.  
- **Company aggregation:** `Σ_S` of those supplier-dimensioned balances = the company control-account balance. Company totals include NULL-branch lines; they do not add a second copy of the same lines.  
- **Branch:** purchase-linked control lines carry the purchase `branch_id`. Payment and allocation supplier-control lines carry the payment's `settlement_branch_id` (§5.5). Company-wide openings use NULL `branch_id` and appear only in company (and supplier) totals, not in a branch total. Earlier wording that payments and allocations use NULL `branch_id` is superseded.  
- **Never** assert a single supplier’s balance against the unsegmented company-wide GL control total.

**Invariants:**

1. `invoice_recognized_amount` never includes landed amounts or openings.  
2. `commercial_ap_open` ignores landed and opening credits/debits.  
3. Every landed AP credit references exactly one immutable `purchase_expense_payable_recognitions` row; each finalized `supplier_ap` expense has exactly one recognition (never re-recognized on capitalization, deferred consumption, release, or reversal).  
4. Every opening AP credit references exactly one opening-balance document; never silently reclassified as commercial or landed.  
5. Payment allocations declare `allocation_target ∈ {commercial_purchase, landed_expense_payable, opening_ap}` and must not exceed that target’s open amount. Capitalization postings are never allocation targets.  
6. Inventory returns never debit landed AP. Landed AP is reduced only by payment allocations and by explicit supplier credit notes (§7.3).  
7. `Σ_S supplier_ap_balance(S)` = GL AP control (company).

### 5.4 AP recognition summary

- Sub-ledger append-only: `balance_type` + `payable_kind` ∈ {`commercial`, `landed_cost`, `opening`} for AP rows.  
- Commercial fields (§5.2) reconcile only to `payable_kind=commercial` rows for that purchase.  
- Landed AP reconciles per `purchase_expense_payable_recognitions` row (recognition − allocations − credit notes).  
- Opening AP reconciles via opening-balance documents (§8.1).  
- Commercial, landed-expense, and opening AP remain separately identifiable on supplier statements, AP aging, and reports via `payable_kind`.  
- GL via Accounting posting service only.

### 5.5 Payments, allocations, advances, unallocated cash

**Canonical table name (P0.6):** `supplier_payment_allocations`.

| Entity | Role |
|--------|------|
| `supplier_payments` | Outflow from `financial_account_id`; mandatory `settlement_branch_id`; full amount → advance first, owned by that settlement branch |
| `supplier_payment_allocations` | amount > 0; target ∈ {commercial purchase, landed expense payable recognition, opening AP}; sum ≤ payment; commercial and landed payable targets must match the payment's settlement branch; opening-AP allocations are disabled pending U20 owner decision |

**Naming note:** Earlier drafts used `payment_allocations` and `purchase_payment_allocations`. Those names are **retired** for Purchasing. Sales/AR may keep its own `payment_allocations` table (MASTER-SRS Sales section) — different module, different FK targets. Phase 2 Purchasing/P8 uses **only** `supplier_payment_allocations`.

**Locked Phase 2 approach:**

1. Payment: Dr Supplier advances / Cr Bank (full amount).  
2. Allocation: Dr AP / Cr advances for the targeted open amount (`commercial_ap_open` or `landed_ap_open(R)` on that recognition). `opening_ap_open(O)` remains a documented target type, but allocation to it is rejected while U20 is pending.  
3. Over-allocate rejected. Append-only.  
4. Commercial return credits (§7.2) and landed credit notes (§7.3) never edit allocation rows. Cash refund of advance = U12.

**Approved settlement-branch policy (2026-12-22).** Supplier payments are branch-owned. Cross-branch allocation is prohibited in Phase 2. This is not a pending owner decision.

Three branch concepts stay distinct:

| Concept | Source | Used for |
|---------|--------|----------|
| Settlement branch | `supplier_payments.settlement_branch_id` (mandatory, exactly one) | Supplier-advance ownership; AP/advance lines of the payment and of its allocations |
| Financial-account branch | `financial_accounts.branch_id` (NULL if the account is company-wide) | Bank/cash GL line only |
| Target purchase branch | Purchase `branch_id` of a commercial purchase or of a landed recognition's purchase | Same-branch allocation check |

Rules:

1. Every payment stores one `settlement_branch_id`. The operator selects it; the server validates that the user may operate that branch and then stores it. Later GL and ledger dimensions are copied from the stored payment, not taken as a free client dimension.
2. If the financial account has a `branch_id`, it must equal `settlement_branch_id`. A company-wide account (`branch_id` NULL) may pay for the selected settlement branch. A branch-specific account paying another branch is rejected atomically.
3. The payment's `advance` sub-ledger row and supplier-advance GL line use `settlement_branch_id`, never NULL. An unallocated payment remains a supplier advance of that settlement branch.
4. The bank/cash GL line uses the financial account's own `branch_id`, or NULL when the account is company-wide. It is not copied from `settlement_branch_id`.
5. An allocation to commercial AP or landed AP is allowed only when the target purchase branch equals the payment `settlement_branch_id`. The recognition's branch is its purchase branch, even when the creditor differs from the purchase supplier. Cross-branch allocation is rejected atomically before any allocation row, ledger row, or journal.
6. Allocation AP and advance lines use that same settlement/purchase branch.
7. Unallocation copies `branch_id` from the original allocation row. It does not re-derive the branch from the current payment or purchase.
8. Purchase-linked receipt, GRNI, invoice recognition, return, and landed-payable movements stay on the purchase branch.
9. Opening balances stay `branch_id = NULL`. They are not redistributed among branches.
10. One payment has one settlement branch. Splitting a payment across branches is deferred and rejected.
11. This policy supports branch-level supplier AP/GRNI/advance reconciliation. It does not create a fully balanced independent trial balance for each branch. Inter-branch due-to/due-from entries are out of Phase 2.
12. **U20 (pending):** allocating a branch-owned payment to null-branch opening AP is rejected until the owner decides how those two rules interact. Opening-AP settlement remains documented as the intended target type, but it is not executable while U20 is open.

#### 5.5.1 `supplier_payment_allocations` integrity

**Columns:** `id`, `uuid`, `supplier_payment_id`, `supplier_id`, `branch_id` (frozen settlement/target branch), `entry_kind` ∈ {`allocate`, `unallocate`}, `reverses_allocation_id` (nullable), `allocation_target` ∈ {`commercial_purchase`, `landed_expense_payable`, `opening_ap`}, `purchase_id` (nullable), `purchase_expense_payable_recognition_id` (nullable), `supplier_opening_balance_id` (nullable), `amount_cents`, `created_at`, `created_by`, GL state columns as in §9.1.1.

| Rule | Enforcement |
|------|-------------|
| Exactly one target reference | CHECK: `commercial_purchase` ⇒ only `purchase_id` set; `landed_expense_payable` ⇒ only `purchase_expense_payable_recognition_id` set; `opening_ap` ⇒ only `supplier_opening_balance_id` set |
| Payment supplier = allocation supplier | Composite FK `(supplier_payment_id, supplier_id)` → `supplier_payments(id, supplier_id)` (UNIQUE on that pair) |
| Target supplier = allocation supplier | Composite FKs: `(purchase_id, supplier_id)` → `purchases(id, supplier_id)`; `(purchase_expense_payable_recognition_id, supplier_id)` → `purchase_expense_payable_recognitions(id, creditor_supplier_id)`; `(supplier_opening_balance_id, supplier_id)` → `supplier_opening_balances(id, supplier_id)` |
| Landed target is the expense-level payable | Only recognition rows can be referenced; there is no FK path from allocations to `purchase_expense_postings`, so a capitalization posting can never be a payment target |
| Opening target is a credit-side opening | Application check under lock: `side = credit` (debit openings are advances, not AP). While U20 is pending, `opening_ap` allocation is rejected |
| Same-branch target | Under the payment lock, then the target lock: commercial and landed targets must have purchase `branch_id` equal to `supplier_payments.settlement_branch_id`. Mismatch rejects the whole transaction. Stored allocation `branch_id` equals that settlement branch |
| Unallocate branch | Copied from the original allocation's stored `branch_id`; never recomputed |
| Amount positive | CHECK `amount_cents > 0` |
| `unallocate` references its original | CHECK: `entry_kind = unallocate` ⇔ `reverses_allocation_id IS NOT NULL`; same payment and same target as the original (application check) |
| Not above open payable | Inside the transaction: compute the target's open amount (`commercial_ap_open`, `landed_ap_open(R)` net of allocations and credit notes, or `opening_ap_open(O)`) and reject if `amount_cents` exceeds it |
| Not above payment | Σ(`allocate`) − Σ(`unallocate`) for the payment ≤ `supplier_payments.amount_cents` |
| Unallocate limit | Σ `unallocate` referencing an allocation ≤ that allocation's `amount_cents` |
| Concurrency | One transaction: `SELECT … FOR UPDATE` the payment row first, then the target row (purchase / recognition / opening). Fixed lock order (payment → target) prevents deadlocks; all aggregates are computed after both locks are held. Credit notes lock the same recognition row, so allocations and credit notes on one recognition serialize |
| Append-only | No UPDATE/DELETE of amounts or references. Corrections append an `unallocate` row (permission `accounting.reverse`); its ledger effect is `ap` credit + `advance` debit with the same `payable_kind` |

Sales/AR allocation (`payment_allocations` in MASTER-SRS Sales) is a separate table in a separate module and is not used by Purchasing.

**P1–P6:** domain sub-ledger only (`posted_to_gl=false`); no fake banks.

### 5.6 Operational records vs GL journals (authoritative boundary)

Every journal direction in this plan (for example `Dr Inventory / Cr GRNI`) is the **business accounting rule**. Who records it depends on the gate:

| Layer | What it is | Created by | Gate |
|-------|-----------|------------|------|
| Stock | `stock_movements`, balances, serial status/location | `StockLedger` only | P4 (receive), P6 (return) |
| Operational valuation | Receipt items/layers (commercial cents), landed postings, links, serial rows, reversals, recognitions, credit notes, closures | Purchasing Actions | P4–P6 |
| Supplier sub-ledger | `supplier_ledger_entries` (`grni` / `ap` / `advance`); `posted_to_gl = false` until journaled | `SupplierLedger` service, called by the owning Action in the same transaction | P2 (openings), P4 (receive `grni` credit), P5 (landed recognitions), P6 (returns, credit notes), P7 (invoice recognition), P8 (payments) |
| GL journal | Balanced `journal_entries` / lines | **Only** the Accounting posting engine through `GeneralLedgerPoster` | **P7+** |

**Gate rules:**

1. **P1–P6 never require Accounting.** The `app/Support/Accounting` contracts arrive in P7; domain Actions in P1–P6 make no posting call. Receiving (P4) is complete when stock, the receipt layer, and the `grni` sub-ledger credit are committed atomically. Every GL-relevant domain row carries the GL-state columns (§9.1.1) with `posted_to_gl = false`.  
2. **P7 never re-creates operational records.** The posting engine only reads committed domain rows and writes journals; it never inserts receipts, stock movements, layers, postings, or ledger rows. Back-post (§5.7) covers rows created before go-live.  
3. **From P7 go-live,** each financial Action calls `GeneralLedgerPoster` inside its own domain transaction, after its domain rows are written. Domain rows and the journal commit or roll back together, and the GL-state columns are set in that transaction.  
4. **One journal per posting source:** posting key = (`source_type`, `source_id`, `posting_purpose`), UNIQUE on `journal_entries`. Sources: opening, receipt, invoice recognition, return (commercial leg + landed reversals + dispositions + in-return credit notes), landed payable recognition, landed posting (including excluded and deferred dispositions — a closure itself has no journal), standalone credit note, payment, allocation / unallocation. A row that belongs to a larger source (for example an in-return credit note) stores that source's `journal_entry_id`.  
5. **Idempotent posting and retries:** the poster locks the source row `FOR UPDATE`. If it is already posted it returns the existing journal; otherwise it inserts with `INSERT … ON CONFLICT (source_type, source_id, posting_purpose) DO NOTHING RETURNING id` and, if nothing returned, rolls back and reads the existing journal (the same PostgreSQL-safe pattern as §4.5.2). Then it sets `journal_entry_id` / `posted_to_gl` / `gl_posted_at` once. Re-running a post or back-post therefore never creates a second journal.  
6. **Pending / unposted reconciliation:** until back-post completes, the reconciliation report shows, per control account and supplier, **sub-ledger balance − GL balance = Σ unposted domain rows**. After back-post, this difference must be 0. Any other difference is drift: acceptance fails, and the fix is reverse + new entry, never an edit.  
7. **Roles before accounts:** P1–P6 source records store semantic roles (§5.6.1). They never require `chart_of_accounts` rows or account-ID foreign keys. Actual account IDs appear only on posted journal lines (and optional once-set posted snapshots) from P7.

#### 5.6.1 Semantic account roles and CoA account IDs (authoritative lifecycle)

**Problem this section closes.** Earlier P0 wording required P5/P6 records to freeze actual `debit_account_id` / `credit_account_id` values. Those IDs cannot exist before P7, because `chart_of_accounts` and owner-approved mappings (U5/U9/U11/U13, and U14/U17 where a role is still blocked) are introduced only in P7. That earlier requirement is **superseded**. P1–P6 preserve accounting meaning with stable roles. Actual account IDs are assigned only when a journal is posted.

**Canonical role vocabulary.** Every Phase 2 journal line names exactly one of these roles. Names are lowercase snake_case strings and are immutable on the source record.

| Role | Display name used in journals | First gate that stores it | Control account? | Branch-aware | Supplier dimension | Mapping controlled by |
|------|-------------------------------|---------------------------|------------------|--------------|--------------------|------------------------|
| `inventory` | Inventory | P4 (receive); P5/P6 (landed capitalize / reverse) | Yes | Yes — purchase / return branch | No | U5 |
| `grni` | GRNI | P4 | Yes | Yes — purchase branch | Yes — purchase supplier | U5 |
| `ap_control` | AP | P5 (landed recognition); P7 (invoice recognition); P2 opening GL | Yes | Purchase-linked lines: purchase branch. Opening AP: NULL (company-wide) | Yes | U5 |
| `supplier_advances` | Supplier advances | P6 (return advance portion; credit-note excess); P8 (payments); U10 debit opening GL | Yes | Purchase-linked return/credit-note lines: purchase branch. Payment and allocation lines: payment `settlement_branch_id`. Debit openings (U10): NULL | Yes | U5 |
| `landed_cost_clearing` | Landed Cost Clearing | P5 | Yes | Yes — purchase branch | No | U5 |
| `landed_cost_variance` | Landed Cost Variance | P5/P6 dispositions and reversals | No (P&L) | Yes — purchase branch | No | U14 for use; U5/U11 for code. **Unmapped and unused while U14 is pending** |
| `freight_expense` | Freight expense | P5 `paid_expense` when U13 selects the P&L path | No (P&L) | Yes — purchase branch | No | U13 selects this role vs `freight_clearing`; U5 for code |
| `freight_clearing` | Freight clearing | P5 `paid_expense` when U13 selects the clearing path | Yes (balance-sheet clearing) | Yes — purchase branch | No | U13 / U5 |
| `accrued_landed_clearing` | Accrued landed clearing | P5 `accrued_clearing` | Yes | Yes — purchase branch | No | U17. **Role rejected while U17 is pending** |
| `bank` | Bank / cash (financial-account counterpart) | P8 | Yes | Financial account's `branch_id` (NULL if that account is company-wide) | No | U5; resolved from `financial_accounts.chart_account_id`, not from a free client account id |
| `opening_cutover_clearing` | Opening equity / cutover clearing | P7 opening GL | No | NULL (company-wide cutover) | No | U5 |

`closed_period_variance` funding uses `landed_cost_variance` on both sides and produces **no journal** (§6.2). A semantic role is not permission to invent an account code or to post a blocked path.

**Where roles are stored (immutable source meaning):**

| Source | Role storage |
|--------|----------------|
| Receipt | Derived, not stored as account IDs: Dr `inventory` / Cr `grni`. Amount = receipt commercial cents |
| Invoice recognition | Derived: Dr `grni` / Cr `ap_control` |
| Return commercial leg | Derived from the stored `purchase_return_commercial_allocations` portions: Dr `grni` / `ap_control` / `supplier_advances` as applicable / Cr `inventory` |
| Opening | Derived: credit opening Dr `opening_cutover_clearing` / Cr `ap_control`; debit opening (U10) Dr `supplier_advances` / Cr `opening_cutover_clearing` |
| `purchase_expense_payable_recognitions` | `debit_role` = `landed_cost_clearing`, `credit_role` = `ap_control` |
| `purchase_expense_postings` | `debit_role` / `credit_role` frozen from `event_type` + `funding_source` (capitalize: `inventory` / funding role; excluded or deferred disposition: `landed_cost_variance` / funding role). Funding role: `paid_expense` → `freight_expense` or `freight_clearing` per the U13 choice frozen on the expense; `supplier_ap` → `landed_cost_clearing`; `accrued_clearing` → `accrued_landed_clearing`; `closed_period_variance` → `landed_cost_variance` |
| `purchase_expense_posting_reversals` | `source_debit_role` / `source_credit_role` copied from the original posting; `reversal_credit_role` = `inventory`; `reversal_debit_role` = source credit role, or `landed_cost_variance` when U11 substitution applies; `disposition_debit_role` = `landed_cost_variance` when `disposition_cents > 0` |
| Credit notes | Derived from stored cents: Dr `ap_control` / `supplier_advances`; Cr `landed_cost_clearing` or `landed_cost_variance` |
| Payment | Derived: Dr `supplier_advances` (branch = `settlement_branch_id`) / Cr `bank` (bank counterpart = the payment's `financial_account_id`; branch = that account's `branch_id`, or NULL if company-wide) |
| Allocation / unallocation | Derived: Dr/Cr `ap_control` and `supplier_advances`, both on the allocation's stored `branch_id` |

These role columns replace the earlier `*_account_id` columns on unposted P5/P6 records. Posted account-ID snapshots, if stored on the source for convenience, are nullable, set once when `journal_entry_id` is set, and are never required before P7.

**U13 flag (not decided here).** A `paid_expense` posting cannot freeze `credit_role` until the owner chooses `freight_expense` or `freight_clearing`. Until that choice, creating such a posting is rejected. This is a consequence of the role lifecycle. It does **not** approve either U13 option, and it does not invent a placeholder role.

**U14 / U17 interaction.** While U14 is pending, any Action that would store or post `landed_cost_variance` is rejected under the existing restricted-scope rules (§2.3.1). While U17 is pending, `accrued_clearing` / `accrued_landed_clearing` is rejected at expense creation. P7 must not map a blocked role to a placeholder account in order to post it.

**P7 resolution.** After the owner approves the CoA and mappings:

1. Accounting stores `account_role_mappings` (`role` UNIQUE, `chart_account_id`, `mapping_version`, `approved_at`, `approved_by`). `bank` is not given a single company-wide mapping; the poster resolves the source `financial_account_id` to that financial account's `chart_account_id`.
2. `chart_of_accounts.control_role` is NULL or one role, UNIQUE when set. The mapped account's `control_role` must equal the mapping role for control accounts.
3. The poster resolves each draft line's role through the **current approved** mapping version. Missing mapping, inactive account, role mismatch, or a still-blocked owner decision → the whole posting transaction fails. No placeholder account is used.
4. The journal header stores `mapping_version`. Each line stores the resolved `account_id`, the source `account_role`, and the dimensions (§9.4). Those line values are immutable.
5. P7 refuses to seed or post until the mappings required by the journals being posted exist and are owner-approved.

**Back-post.** Back-post reads the stored roles and amounts, resolves them with the P7-approved mapping, and writes journals only. It does not rewrite operational records, recompute business amounts, change historical roles, or invent dimensions. One journal per posting key (§5.6 rules 4–5). Re-running or concurrently running back-post does not duplicate journals.

**Reversals after a source is posted.** A later capitalization reversal uses the **account IDs frozen on the original posting's journal lines** for the roles being reversed. It does not consult a later live mapping. The only permitted departure is the already documented U11 substitution for a non-control source account that is inactive or in a closed period; the substitute account ID is then frozen on the reversal journal, and `account_substitution_reason` is recorded. Landed Cost Clearing is never substituted. If the original posting is not yet journaled (P6 return before P7), the reversal stores roles only; back-post journals the original posting before its reversals so the frozen IDs exist, and the reversal journal uses those IDs.

**Posted audit.** The journal lines are the authoritative account-ID snapshot. A later mapping change does not alter an existing journal or the accounts selected by its reversal.

| Allowed in P1–P6 | Not allowed in P1–P6 |
|------------------|----------------------|
| Domain supplier sub-ledger (`posted_to_gl=false`) | Fake `financial_accounts` or placeholder GL accounts |
| Inventory acquisition costs on serials / receipt valuation fields | Second journal engine in Purchasing or Suppliers |
| GL-state columns present and unposted (contracts arrive in P7) | Production bank payments (P8) |

### 5.7 Double-entry integration (from P7)

```mermaid
flowchart LR
  Rec[ReceivePurchaseItems]
  InvRec[RecognizeSupplierInvoice]
  Pay[SupplierPayment]
  Alloc[AllocatePayment]
  SL[StockLedger]
  Sub[SupplierLedger]
  Post[GeneralLedgerPoster_Accounting_P7plus]
  JE[journal_entries]
  Rec --> SL
  Rec --> Sub
  Rec --> Post
  InvRec --> Sub
  InvRec --> Post
  Pay --> Sub
  Pay --> Post
  Alloc --> Sub
  Alloc --> Post
  Post --> JE
```

The flow applies from P7 (rule 3 of §5.6); in P1–P6 the `Post` edges do not exist.

**P7 cutover / back-post scope** (one journal per posting key, §5.6 rules 4–5; processed in this order, oldest `occurred_at` first within each group; each source in its own transaction). Back-post resolves each source's stored semantic roles through the approved P7 mapping (§5.6.1) and writes journals only:

1. Opening-balance ledger rows (§8).  
2. Receipts (Dr Inventory / Cr GRNI) — journals only; the P4 receipts, layers, and `grni` rows are not touched.  
3. Invoice recognitions (Dr GRNI / Cr AP).  
4. **Landed expense payable recognitions** (Dr Landed Cost Clearing / Cr AP), then **landed-cost postings** (capitalization, excluded and deferred dispositions).  
5. Return commercial + landed legs (§7), including inventory-return reversals and their clearing dispositions. Reversal journals use the account IDs already frozen on the original posting journals.  
6. Standalone landed supplier credit notes (§6.2); in-return notes are part of their return's journal.  
7. Payments / allocations if any were staged domain-only.

Each journal still balances on its own. Original landed postings are journaled **before** their reversals so reversal account selection can use the frozen original journal IDs (§5.6.1). Controls are compared only after back-post completes.

Each back-post creates a new journal referencing the domain row; `posted_to_gl` flips true once. **Never rewrite** historical journal lines — corrections = reverse + new post. Reconciliation after cutover must include Inventory (commercial + capitalized landed net of reverses), GRNI, AP, advances, Landed Cost Clearing (must equal Σ open deferred for `supplier_ap` expenses, §6.2), and landed variance accounts (U5/U9/U11/U14).

### 5.8 Minimum Accounting foundation before POS (SRS step 5)

POS/Sales **must not** start until all of the following exist and pass Pest:

| Capability | Gate |
|------------|------|
| `chart_of_accounts` + seeded minimal PKR chart (after U5 approval) | P7 |
| `financial_accounts` (cash/bank) mapped to CoA | P7 |
| Balanced `journal_entries` / lines; post + reverse; immutability | P7 |
| Posting service API used by Purchasing (no direct JE inserts from domain) | P7 |
| Inventory, GRNI, AP, Supplier advances accounts in use | P7–P8 |
| Receive → GRNI; Recognize invoice → AP; Payment/allocate → advances/AP | P7–P8 |
| Debit=credit + sub-ledger↔control reconciliation fixtures | P7–P8 |
| PKR decimal money via `app/Support/Money` | P1/P7 |

Full P&L/BS product UI may wait; the **posting engine** must be ready before POS creates financial transactions (SRS intent).

---

## 6. Partial receiving and valuation

### 6.1 Landed-cost allocation and lifecycle (P0.4)

**Default method (decision #4):** proportional by purchase-line extended commercial value.  
Integer weight `w_i = unit_cost_cents_i × Q_milli_i` (exact integer; the common factor 1/1000 cancels in the ratio, so no rounding is involved), `W = Σ w_i`.

#### Zero total weight (all purchase lines have zero commercial value)

| Case | Behavior |
|------|----------|
| `W > 0` | Approved proportional allocation (largest remainder below). Lines with `w_i = 0` receive 0 unless an authorized manual override is used |
| `W = 0` (e.g. complimentary goods with freight) | **No implicit fallback** (no equal split, no quantity basis). Finalization requires an authorized **manual allocation override** |
| `W = 0` and no valid override | Reject finalization with domain error `LandedCostAllocationRequiresManualOverride`; the expense stays `draft` |

**Manual override requirements** (also apply when `W > 0`): permission `purchasing.override-landed-cost`; one share per purchase line of this purchase; each share integer cents `≥ 0`; Σ shares = `E` exactly; append-only override record with `user_id`, timestamp, reason (required), and the full share vector; the override record is referenced by the immutable `purchase_expense_allocations`.

**Examples:**

- Lines A (Q 10, cost 0) and B (Q 5, cost 0); freight 3,000 cents → `W = 0`. No override → finalize rejected. Override A 2,000 / B 1,000 (Σ = 3,000) → accepted, audit row stored. Override A 2,000 / B 900 → rejected (Σ ≠ 3,000).  
- Lines A (cost 0) and B (Q 5, cost 1,000 cents) → `W = 5,000,000 > 0` → proportional: A 0, B 3,000. No override needed.

**Finalize once:** `draft` → `finalized` only once. Corrections = new expense or reversing journals — never rewrite posted allocation headers.

#### Cent-preserving proportional allocation (largest remainder)

**Forbidden:** independently half-up round multiple buckets (can sum above the original and force a negative residual).  
**Forbidden:** relying on DB result-set order; ordering must use explicit stable keys below.

**Required method** for any split of amount `A` (integer **cents**) across buckets with non-negative integer weights `w_k` (sum `W > 0`; if `W = 0` the caller must follow the level-specific rule — zero-weight purchase lines above; every other level is guaranteed `W > 0` by its own precondition, listed in the table below):

1. Order buckets into a **stable sequence** using the tie-break table for this allocation level (below).  
2. `raw_k = A × w_k / W` (exact rational; integer arithmetic: compare `A × w_k` vs `W` without binary float).  
3. `floor_k = ⌊raw_k⌋` (whole cents).  
4. `frac_k = raw_k − floor_k` (equivalently compare remainders `A × w_k mod W`).  
5. `R = A − Σ floor_k` (remainder cents, `0 ≤ R < number of positive-weight buckets`).  
6. Award `+1` cent to the `R` buckets with the **largest** `frac_k`.  
7. **Ties on `frac_k`:** earlier position in the stable sequence wins (step 1).  
8. Result `share_k = floor_k` (+1 if awarded). **Σ share_k = A** exactly. No negative shares. Zero-weight buckets receive 0 and are omitted from remainder competition.

**Manual override:** user-supplied shares must sum exactly to `A`; otherwise reject.

**Stable ordering by allocation level (P0.6 Blocker 6):**

| Allocation level | Bucket identity | Stable order (ASC) | `W > 0` precondition |
|------------------|-----------------|--------------------|----------------------|
| Purchase-line allocation of expense `E` | One bucket per `purchase_item` | `purchase_item_id` | `W = 0` → manual override rule above |
| Lifecycle bucket split of `E_i` | `inventory_now`, `deferred`, `excluded` | Fixed order: **(1) inventory_now, (2) deferred, (3) excluded** | Weights sum to `Q_i > 0` |
| Receipt-layer allocation of `delta_i` | One bucket per open receipt layer | `purchase_receipt_item_id` | Only invoked when `delta_i > 0`, which implies on-hand qty `> 0` |
| Serial-level allocation within a layer | One bucket per serial on that receipt item (weight 1 each) | `serial_unit_id` | Layer has ≥ 1 serial |
| Two-bucket split (bulk landed release, bulk commercial return, deferred consume) | `returned`/`received` vs `staying`/`outstanding` | Fixed order: **(1) returned or received, (2) staying or still_outstanding** | Only invoked when both weights `> 0` |
| Capitalization **reversal** | Not largest-remainder — **FIFO only** over posting-layer links (§6.2) | Original posting `posted_at`, then `purchase_expense_postings.id`, then `purchase_expense_posting_layers.id` | n/a |

**Invariants (every level):** Σ shares = original cents; no share < 0; no residual lost; identical inputs → identical outputs across retries/concurrency.

**Example — Rs. 0.01 (= 1 cent) into two equal buckets:**  
raw = 0.5, 0.5 → floor 0, 0 → remainder 1 → +1 to first in stable order → **(1, 0)** cents. Sum = 1.  
(Independent half-up would give 1 + 1 = 2 — **rejected**.)

**Example — 10,001 cents across weights 1 and 2** (return release / two-bucket):  
`W = 3`. Exact rationals: `10001×1/3 = 3333⅔`, `10001×2/3 = 6667⅓`.  
Floors: 3333, 6667. Remainder `R = 10001 − (3333+6667) = 1`.  
Fractional parts are `⅔` (weight-1 bucket) and `⅓` (weight-2 bucket); the larger, `⅔`, receives the +1. No tie, so stable order is not needed here.  
**Result: 3,334 and 6,667.** Sum = 10,001.

Same algorithm allocates expense `E` across purchase lines → immutable `E_i`, and splits each `E_i` into lifecycle buckets / layers.

#### Distinct money pools (per line allocation `E_i`, after finalize)

| Pool | Symbol | Mutability |
|------|--------|------------|
| Original line allocation | `E_i` | Immutable |
| Permanently excluded (pre-finalize returns) | `excluded_i` | Immutable at finalize (= `returned_pre_share`) |
| Deferred for future receipts | `deferred_remaining_i` | Decreases only when a **new receipt** capitalizes from deferred, or to 0 by the line's single `deferred_disposition` (at `ClosePurchase`, or at finalize on an already-closed purchase — §4.6.1) |
| Deferred disposed (quantity cancelled by close) | `deferred_disposed_i` | Set once by `deferred_disposition` (any funding source); immutable; 0 while the purchase is open |
| Historical capitalized into inventory | `capitalized_cum_i` | Increases only on capitalize events; **never** decreases |
| Released from inventory by post-finalize returns | `released_cum_i` | Increases only on post-finalize return release |
| Inventory landed balance | `inv_landed_i = capitalized_cum_i − released_cum_i` | Derived |
| Capitalize this event | `delta_i` | Always **`≥ 0`**; taken only from `deferred_remaining_i` (or initial inventory bucket at finalize) |

**Invariant after finalize:**  
`E_i = excluded_i + deferred_remaining_i + deferred_disposed_i + capitalized_cum_i`  
(and `inv_landed_i + released_cum_i = capitalized_cum_i`).

**Forbidden:** recomputing a “target inventory” from current net qty and setting `delta = target − capitalized_cum` (can go negative after returns).  
**Forbidden:** moving `excluded_i` into inventory later.  
**Forbidden:** capitalizing the same deferred cent twice, or releasing more than `inv_landed` on a layer.

#### Quantity definitions

| Symbol | Meaning |
|--------|---------|
| `Q_i` | Ordered qty |
| `R_gross_i` | Cumulative received (append-only) |
| `Ret_pre_i` | Returned **before** finalize |
| `Net_at_finalize_i` | `R_gross_i − Ret_pre_i` at finalize instant |
| `Out_at_finalize_i` | `Q_i − R_gross_i` at finalize (= open to receive then) |
| `cancelled_i` | Quantity cancelled by `ClosePurchase` (`purchase_closure_lines`, §4.6.1); 0 while open |
| `open_to_receive_i` | **`Q_i − R_gross_i − cancelled_i`** ongoing (returns do **not** reopen — **U15**); 0 for every line after close |

#### Finalize event

Using largest remainder on weights `(Net_at_finalize, Out_at_finalize, Ret_pre)` relative to `Q_i` (zero-weight buckets get 0), with lifecycle stable order **inventory_now → deferred → excluded**:

```
inventory_now_i       // Net share → capitalize immediately
deferred_remaining_i  // Out share
excluded_i            // Ret_pre share — U14: expense/variance, never inventory
```

Then: `capitalized_cum_i = inventory_now_i`, `released_cum_i = 0`, `delta_i = inventory_now_i` (≥ 0).  
Spread `delta_i` across layers by weights = each layer’s `quantity_remaining` (milli-units; layers with 0 remaining omitted) using largest remainder ordered by `purchase_receipt_item_id ASC`. Create one immutable `finalize_inventory` posting for the line (§6.2; every posting references exactly one expense line) and one posting-layer link per layer with a non-zero share (`link.amount_cents` = that share); serialized layers also get per-serial rows. Each layer's `landed_extended_original` is the derived Σ of its links. Receipt relationships exist **only** via `purchase_expense_posting_layers` (no singular receipt FK on the posting). If `excluded_i > 0`, a sibling `excluded_disposition` posting is created in the same transaction (§6.2). For `funding_source = supplier_ap` (U16 Option A), the same finalize transaction first creates the expense's single `purchase_expense_payable_recognitions` row for the **full** expense amount `E` (Dr Landed Cost Clearing / Cr AP), then the postings above credit Landed Cost Clearing; after finalize the clearing balance of the expense equals `Σ_i deferred_remaining_i`. If the purchase is already closed, each line's deferred bucket is disposed in the same transaction (§4.6.1), so `deferred_remaining_i = 0` at commit.

#### Exact partial landed release (P0.5 Blocker 3, refined in P0.6 round 2)

Quantities are **integers**: bulk qty in integer **milli-units** (10⁻³), so DECIMAL(18,3) maps to integers without binary float; serialized qty is whole units (= multiples of 1000 milli). Money is **integer cents**.

**Layer landed fields are derived from posting-layer links (§6.2):**

```
landed_extended_original(layer) = Σ link.amount_cents            over all capitalize links of the layer
landed_released_cumulative(layer) = Σ reversal.amount_cents      over reversals of those links
landed_remaining(layer) = Σ layer_reversible_remaining(link)     = original − released
```

A layer can be funded by several postings (finalize of expense A, a later finalize of expense B, …). Cached columns on `purchase_receipt_items` must equal these sums (reconciliation test).

**Bulk layer** — return of `q` milli-units:

- `Q_rem_before` = layer `quantity_remaining` (milli) before return, `0 < q ≤ Q_rem_before`  
- `L` = `landed_remaining(layer)` before return  
- `Q_rem_after` = `Q_rem_before − q`

**If `Q_rem_after = 0`:** `released_cents = L` (entire remainder).  
**If `Q_rem_after > 0`:** split `L` with largest remainder (§6.1), weights `(q, Q_rem_after)`, fixed order returned → staying. `released_cents = returned share`, `staying = L − released_cents`.

**Serialized layer** — return of specific serial units: every capitalize link on a serialized layer **must** have `purchase_expense_posting_serials` rows (per-serial cents, largest remainder with weight 1 per serial, ordered `serial_unit_id ASC`; Σ serial rows = link amount). Then:

```
released_cents = Σ over returned serials s, over links ℓ of: serial_reversible_remaining(ℓ, s)
serial_reversible_remaining(ℓ, s) = posting_serial(ℓ, s).amount_cents − Σ reversals for (ℓ, s)
```

Releasing exactly the returned devices' landed cents keeps `serial_units.cost` and layer valuation equal; no qty-ratio rounding is applied to serials.

**Effects:** `released_cents` is consumed FIFO across the layer's links (§6.2), producing append-only reversal rows; layer caches update; per-expense `released_cum_i` = Σ reversals whose original posting belongs to that expense and line.

**Example (bulk layer 3.000 units = 3,000 milli; L = 10,001 cents):** return 1.000 → weights (1000, 2000) → **released 3,334, staying 6,667** (same ratio as the arithmetic example above). Return 1.000 from remaining 2.000 → weights (1000, 1000) on 6,667 → **3,334 / 3,333**. Return last 1.000 → `Q_rem_after = 0` → **3,333**. Σ = 10,001.

**Invariant:** for each layer, `landed_released_cumulative + landed_remaining = landed_extended_original` at all times.

**Pre-finalize return:** `landed_extended_original = 0` → `released_cents = 0`.

#### Exact deferred consumption (P0.5 Blocker 4)

On subsequent receipt after finalize, let:

- `D` = `deferred_remaining_i` in **cents**  
- `q` = receipt quantity (integer / milli-units as above)  
- `O` = `open_to_receive_i` **immediately before** this receipt  

**Validate:** `D ≥ 0`, `O ≥ 1`, `0 < q ≤ O`.

**If `D = 0`:** `delta = 0`; no posting; attach layer with zero landed.

**If `q = O`:** `delta = D`; `deferred_remaining_i = 0` (must consume all remaining deferred).

**If `0 < q < O`:** split `D` with largest remainder into two buckets:

| Bucket | Weight |
|--------|--------|
| received | `q` |
| still_outstanding | `O − q` |

Then `delta = received_share`, `deferred_remaining_i = still_outstanding_share`, and `delta + deferred_remaining_i = D`.

Always: `capitalized_cum_i += delta`; if `delta > 0`, create a new `deferred_consume` posting for `delta` with exactly one posting-layer link to the **new** receipt layer (`link.amount_cents = delta`; for serialized layers also per-serial rows). The new layer's `landed_extended_original` therefore starts at `delta` (plus any later expense finalizations).

Post-finalize returns never increase `D`. If `O = 0`, no further receive on this line (U15).

#### Post-finalize return (landed side)

- Commercial waterfall §7.2 using `commercial_ap_open`.  
- Compute `released_cents` per exact algorithm above.  
- Reverse it FIFO across that layer's posting-layer links only (§6.2 “Layer-scoped FIFO capitalization reversal”).  
- Each reversal credits Inventory and debits the original posting's frozen credit **role** (and, after posting, the account ID frozen on that posting's journal); when that role is `landed_cost_clearing` or `accrued_landed_clearing`, the residual is reclassified to Landed Cost Variance in the same transaction unless covered by a supplier credit note (§6.2, §7.3). Supplier AP is never changed by the return.
- `deferred_remaining_i` and `capitalized_cum_i` unchanged (release is tracked by reversal rows).

---

#### Worked examples (money in Rs.; one line; `E_i` already allocated)

**Ex 1 — Partial receipt, finalize, then receive remainder**  
`Q=10`, `E=20,000`. Receive 5 → finalize → receive 5.

| Step | R_gross | Ret | open | excluded | deferred | cap_cum | released | inv_landed | delta |
|------|---------|-----|------|----------|----------|---------|----------|------------|-------|
| Recv 5 | 5 | 0 | 5 | — | — | — | — | 0 | — |
| Finalize | 5 | 0 | 5 | 0 | 10000 | 10000 | 0 | 10000 | +10000 |
| Recv 5 | 10 | 0 | 0 | 0 | 0 | 20000 | 0 | 20000 | +10000 |

**Ex 2 — Full receive, finalize, return; replacement on same line**  
`Q=10`, `E=10,000`. Receive 10 → finalize → return 5.

| Step | deferred | cap_cum | released | inv_landed | open |
|------|----------|---------|----------|------------|------|
| Finalize | 0 | 10000 | 0 | 10000 | 0 |
| Return 5 | 0 | 10000 | 5000 | 5000 | 0 |

Replacement receive: **blocked** (`open=0`). Use new purchase/line, or owner **U15**. Landed on returned qty was released once; not re-capitalized.

**Ex 3 — Partial receive, return before finalize, finalize, receive remainder**  
`Q=10`, `E=10,000`. Receive 6 → return 2 → finalize → receive 4.

At finalize: `R_gross=6`, `Ret_pre=2`, `Net=4`, `Out=4` → buckets (largest remainder): excluded 2000, deferred 4000, inventory 4000.

| Step | excluded | deferred | cap_cum | released | inv_landed | delta |
|------|----------|----------|---------|----------|------------|-------|
| Finalize | 2000 | 4000 | 4000 | 0 | 4000 | +4000 |
| Recv 4 | 2000 | 0 | 8000 | 0 | 8000 | +4000 |

Excluded 2000 never enters the 4 on-hand or the later 4 received.

**Ex 4 — Multiple returns before and after finalize**  
`Q=10`, `E=10,000`. Receive 10 → return 2 (pre) → finalize → return 3 → return 2.

Finalize: Ret_pre=2, Net=8, Out=0 → excluded 2000, deferred 0, inventory 8000.

| Step | released | inv_landed | notes |
|------|----------|------------|-------|
| Finalize | 0 | 8000 | |
| Return 3 | 3000 | 5000 | post-finalize release |
| Return 2 | 2000 | 3000 | |
| (Pre-finalize return 2) | — | — | no landed release |

**Ex 5 — Final return empties layer**  
Bulk layer `landed_extended_original = 10001` cents on 3.000 units (3,000 milli; weights below shown reduced).  
Return 1: weights (1,2) → **3334 released, 6667 staying**.  
Return 1: split 6667 with weights (1,1) → floors 3333, 3333; `R=1` → +1 to returned bucket (first in fixed order) → **3334 released, 3333 staying**.  
Return last 1: `Q_rem_after=0` → **3333 released**.  
Total released = 3334+3334+3333 = **10001**. Invariant holds.

---

Cross-ref: return commercial/AP waterfall §7; capitalization accounts §6.2; StockLedger qty only.

### 6.2 Serialized vs bulk valuation and landed expense creditors

| Kind | At receive | After landed finalize | Cost-basis report |
|------|------------|----------------------|-------------------|
| Serialized | `serial_units.cost` = commercial (+ landed already applied) | Update **eligible** `in_stock` units; U4: do not change **sold** units | Sum of serial costs |
| Bulk | Movement `unit_cost` = commercial (historical, immutable) | Receipt layer fields above | **After owner decision D1 (2026-12-26):** on-hand bulk carrying amount is perpetual moving weighted average per branch and variant ([`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1.3). Receipt layers remain purchasing traceability for commercial/landed cents and supplier returns. Layer `quantity_remaining` is reduced by supplier returns only, not by transfers, write-offs, or sales. The earlier layer-sum cost-basis (`Σ (commercial_remaining + landed_remaining)`) is **not** the on-hand MWAC valuation. Landed capitalization follows current disposition of the receipt quantity (design §4.5). Supplier-return inventory carrying value vs layer commercial cents reconciles through C-B6; the commercial waterfall is unchanged. |

#### Landed capitalization — separate payment from capitalization (Finding B)

**Never credit Bank a second time** when freight was already paid.

| # | Situation | `funding_source` | Step 1 (if any) | Capitalization journal | Notes |
|---|-----------|------------------|-----------------|------------------------|-------|
| 1 | Freight **already paid** | `paid_expense` | Original payment: `Dr Freight expense` (or Freight clearing) / `Cr Bank` | `Dr Inventory` / **`Cr Freight expense`** (or **Cr Freight clearing**) for amount capitalized | Does **not** touch Bank |
| 2 | Freight owed to **same** purchase supplier | `supplier_ap` | Finalize (once, full `E`): `Dr Landed Cost Clearing` / `Cr AP` (purchase supplier); recognition row + sub-ledger `ap` credit `payable_kind=landed_cost` | `Dr Inventory` / **`Cr Landed Cost Clearing`** | Commercial GRNI / `commercial_ap_open` unchanged; capitalization never touches AP |
| 3 | Freight owed to **different** supplier | `supplier_ap` | Finalize (once, full `E`): `Dr Landed Cost Clearing` / `Cr AP` (expense supplier); that supplier’s recognition + `ap` credit `payable_kind=landed_cost` | `Dr Inventory` / **`Cr Landed Cost Clearing`** | Not purchase GRNI; capitalization never touches AP |
| 4 | Accrued, creditor unknown | `accrued_clearing` | — | `Dr Inventory` / `Cr Accrued landed clearing` | Later reclass to supplier AP is a separate document; the posting snapshot is not changed |
| 5 | Original expense in **closed period** | `closed_period_variance` | Do not reopen period | `Dr Inventory` / `Cr Landed cost variance` (or owner-approved P&L) **or** defer capitalization — **U5/U11** | No Bank credit |

For `supplier_ap` funding, U16 Option A applies (approved 2026-12-19): the full obligation is on AP from finalize; excluded and deferred cents stay in or leave Landed Cost Clearing as described below. Row 4 behavior is unchanged pending **U17**.

**Example — already paid (Rs. 5,000 freight):**

```
# Payment (earlier)
Dr Freight expense                 5,000
   Cr Bank                                   5,000

# Capitalize into inventory
Dr Inventory                       5,000
   Cr Freight expense                        5,000
```

Both journals balance; Bank is credited **once**.

**Example — supplier-owed landed expense, full lifecycle (U16 Option A; PKR 10,000; same or different creditor):**

Finalize with buckets inventory_now 6,000, excluded 2,000, deferred 2,000.

```
# 1. Finalize — recognize the full obligation (recognition row R; AP never recognized again)
Dr Landed Cost Clearing           10,000
   Cr AP (creditor of R)                    10,000

# 2. Finalize — capitalize the eligible share (finalize_inventory posting)
Dr Inventory                       6,000
   Cr Landed Cost Clearing                   6,000

# 3. Finalize — excluded share (excluded_disposition posting; U14 proposal, pending)
Dr Landed Cost Variance            2,000
   Cr Landed Cost Clearing                   2,000

# Clearing balance now 2,000 = deferred_remaining

# 4. Later receipt of the outstanding qty (deferred_consume posting)
Dr Inventory                       2,000
   Cr Landed Cost Clearing                   2,000

# Clearing 0; AP for R still 10,000 until paid (allocation) or reduced by a credit note
```

If the purchase is closed before the outstanding qty arrives, step 4 is replaced by a `deferred_disposition` posting (§4.6.1): Dr Landed Cost Variance 2,000 / Cr Landed Cost Clearing 2,000 (U14 proposal, pending). Clearing 0; AP for R still 10,000.

Purchasing must **not** invent a fake bank or a second journal engine; post via Accounting (P7+) referencing `purchase_expenses`.

#### Landed expense payable recognition (`purchase_expense_payable_recognitions`, U16 Option A)

One immutable, expense-level record of the supplier obligation for a landed expense funded by `supplier_ap`. It is the only landed-cost AP credit and the only landed settlement target.

| Field | Purpose |
|-------|---------|
| `id` / `uuid` | PK; UNIQUE `uuid` (sync entity) |
| `purchase_expense_id` | NOT NULL FK → `purchase_expenses`; **UNIQUE** (one recognition per expense — prevents duplicate recognition) |
| `purchase_id` | NOT NULL FK → `purchases` (the expense's purchase; trace and reporting) |
| `creditor_supplier_id` | NOT NULL FK → `suppliers`; frozen at finalize; may differ from the purchase supplier. UNIQUE `(id, creditor_supplier_id)` is the target of the allocation composite FK (§5.5.1); UNIQUE `(id, purchase_expense_id, creditor_supplier_id)` is the target of the credit-note composite FK |
| `amount_cents` | Full expense amount `E` (> 0); immutable |
| `currency` | `PKR` (Phase 2 single currency; CHECK) |
| `recognized_on` | Accounting date of the AP recognition (the finalize date; period rules U11) |
| `source_type` / `source_id` | `purchase_expense_finalize` + the expense id (what caused it) |
| Idempotency reference | The expense itself: finalize is a one-time status transition of `purchase_expenses` under the expense lock, and UNIQUE `purchase_expense_id` is the database guard. A repeated or concurrent finalize sees the expense already finalized (rejected, or returns the stored recognition) and can never insert a second row. If the finalize Action later adopts a client idempotency key, it follows §4.5 and is stored on the expense, not on R |
| `supplier_ledger_entry_id` | The `ap` credit row (`payable_kind=landed_cost`, `entry_type=landed_payable_recognition`, §9.1.1) |
| `debit_role` / `credit_role` | Frozen semantic roles (§5.6.1): `landed_cost_clearing` / `ap_control`. No CoA account ID is stored before the recognition is journaled |
| `journal_entry_id` + GL state columns | GL state rule (§9.1.1); NULL while domain-only, back-posted at P7 (§5.7) |
| `created_at` / `created_by` | Audit |

**Rules:**

| Rule | Enforcement |
|------|-------------|
| Exactly once | Created only inside the finalize transaction, after `purchases … FOR UPDATE` and the expense row lock; UNIQUE `purchase_expense_id`; plus the ledger-level partial unique index on the recognition credit (§9.1.1) |
| Only for supplier-owed expenses | Application check: expense `funding_source = supplier_ap`. Other funding sources never create a recognition |
| Never re-recognized | Capitalization, `deferred_consume`, `excluded_disposition`, `deferred_disposition`, and return reversals never create AP rows |
| Append-only | No UPDATE/DELETE of amount, creditor, date, or links. Corrections: a lower obligation is a **supplier credit note** (§6.2 “Supplier credit notes”; an unlinked reduction is `price_adjustment`, U18); a higher obligation is a **new** landed expense; a wrong creditor is never fixed by editing R — it needs a separate append-only AP reclass document between suppliers (Accounting, P7+; detailed flow deferred), leaving R's history intact |
| Settlement | `landed_ap_open(R) = R.amount − net allocations to R − credit note AP portions on R` (§5.3.1), never negative |
| Ledger / GL link | One `ap` credit row and one JE (Dr Landed Cost Clearing / Cr AP); Σ landed `ap` rows per R = `landed_ap_open(R)` |

**Clearing invariant (per `supplier_ap` expense, after every committed transaction):**

```
clearing_balance(expense) =
    R.amount_cents                              # finalize Dr
  − Σ capitalize postings (finalize_inventory + deferred_consume)
  − Σ excluded_disposition excluded_cents
  − Σ deferred_disposition deferred_disposed_cents
  + Σ return reversals debited to clearing
  − Σ return clearing dispositions (variance reclass + credit-note-covered portion)
  = Σ_i deferred_remaining_i                   # ≥ 0
```

Because every return reversal that debits clearing is offset in the same transaction (variance reclass or credit-note coverage), clearing only ever carries open deferred cents. GL Landed Cost Clearing = Σ over all `supplier_ap` expenses of this value (reconciliation test).

#### Immutable `purchase_expense_postings` (P0.5 Blocker 2 / P0.6)

Capitalization may occur **multiple times** (finalize inventory share; each deferred consumption). Each event creates one **append-only** child row — never update/overwrite.

**Parent/child model (P0.6 Blocker 5):**

```
purchase_expenses
    └── purchase_expense_postings          # one row per capitalize / disposition event
            └── purchase_expense_posting_layers   # 0..N links, one per receipt layer funded
                    ├── → purchase_receipt_items
                    ├── purchase_expense_posting_serials   # required for serialized layers
                    └── purchase_expense_posting_reversals # append-only, one row per FIFO slice
```

**Do not** store a singular `purchase_receipt_id` on `purchase_expense_postings`. One finalize event may capitalize **many** receipt batches/layers; receipt relationships live **only** in `purchase_expense_posting_layers`. Auditors trace: posting → layers → `purchase_receipt_item_id` → receipt → purchase item → purchase / expense.

**Conceptual fields (`purchase_expense_postings`):**

| Field | Purpose |
|-------|---------|
| `id` / `uuid` | PK (stable tie-break key) |
| `purchase_expense_id` | Parent expense |
| `purchase_expense_allocation_id` | NOT NULL — the expense **line** (`E_i` row) this event belongs to; composite FK `(purchase_expense_allocation_id, purchase_expense_id)` → `purchase_expense_allocations(id, expense_id)` |
| `purchase_id` | Purchase |
| `event_type` | `finalize_inventory` \| `deferred_consume` \| `excluded_disposition` (U14) \| `deferred_disposition` (U14; all funding sources; at `ClosePurchase` or finalize-after-close, §4.6.1) |
| `amount_cents` | Inventory capitalize cents this event (**0** for both disposition events) |
| `excluded_cents` | Excluded share recorded this event (`excluded_disposition` only; 0 otherwise) |
| `deferred_disposed_cents` | Deferred cents disposed (`deferred_disposition` only; 0 otherwise) |
| `source_closure_id` | `purchase_closures` row for `deferred_disposition`; NULL otherwise |
| `deferred_remaining_after_cents` | Snapshot of deferred pool after this event |
| `debit_role` | Semantic role debited by this event (§5.6.1): `inventory` for capitalize events; `landed_cost_variance` (U14 proposal) for disposition events. Earlier `debit_account_id` wording is superseded |
| `credit_role` | Semantic role credited by this event — frozen from `funding_source`: `freight_expense` or `freight_clearing` (`paid_expense`, U13), `landed_cost_clearing` (`supplier_ap`), `accrued_landed_clearing` (`accrued_clearing`), or `landed_cost_variance` (`closed_period_variance`). **Never** `ap_control`. Earlier `credit_account_id` wording is superseded |
| `funding_source` | `paid_expense` \| `supplier_ap` \| `accrued_clearing` \| `closed_period_variance` — frozen; drives return reversal (§7.3) |
| `purchase_expense_payable_recognition_id` | **NOT NULL iff** `funding_source = supplier_ap`: the expense's recognition R (creditor and AP live on R, not on the posting). Postings are never payment targets |
| `source_payment_id` | Optional original freight payment (`paid_expense`) |
| `journal_entry_id` | Accounting JE for this event; NULL while domain-only (P1–P6); set once at P7 back-post (GL state rule, §9.1.1) |
| `posted_at` / `created_by` | Audit; `posted_at` is the FIFO sort key |

UNIQUE `(id, event_type)` supports the link-table composite FK below. Once-only events are enforced per expense line by partial UNIQUE indexes on `(purchase_expense_allocation_id)` `WHERE event_type = 'finalize_inventory'`, `WHERE event_type = 'excluded_disposition'`, and `WHERE event_type = 'deferred_disposition'`; `deferred_consume` may repeat (one per receipt, UNIQUE on its single link's `(posting_id, purchase_receipt_item_id)`).

**Per-line pool counters** (`deferred_remaining_i`, `capitalized_cum_i`, …) are derived from the line's postings and reversals (`deferred_remaining_i` = `deferred_remaining_after_cents` of the line's latest posting); optional cache columns live on `purchase_expense_allocations` and are verified by reconciliation tests.

**Cardinality rules:**

| `event_type` | `amount_cents` | `excluded_cents` | Link rows | Inventory-reversible |
|--------------|----------------|------------------|-----------|----------------------|
| `finalize_inventory` | `inventory_now` (> 0) | 0 | 1..N (one per funded layer) | Yes |
| `deferred_consume` | `delta` (> 0) | 0 | Exactly 1 (the new receipt's layer) | Yes |
| `excluded_disposition` | **0** | `excluded_i` (> 0) | **0** | **No** |
| `deferred_disposition` | **0** | 0 (`deferred_disposed_cents` = `deferred_remaining_i` > 0) | **0** | **No** |

Excluded cents are always a **separate** `excluded_disposition` posting (never mixed into an inventory capitalize row), so the Inventory JE amount equals `amount_cents` exactly. A finalize with `inventory_now = 0` and `excluded_i > 0` creates only the `excluded_disposition` posting. `deferred_disposition` sets `deferred_remaining_i = 0` and `deferred_disposed_i` once; after it, no `deferred_consume` is possible (receiving is blocked by close, `open_to_receive_i = 0`, and the deferred pool is 0).

**Posting-layer links (`purchase_expense_posting_layers`):** `id`, `posting_id`, `posting_event_type`, `purchase_receipt_item_id`, `amount_cents > 0`.

- Σ `amount_cents` of a posting's links = posting `amount_cents`.  
- UNIQUE `(posting_id, purchase_receipt_item_id)` — one link per posting per layer.  
- UNIQUE `(id, posting_id)` — target of the reversal composite FK.  
- `posting_event_type` CHECK ∈ {`finalize_inventory`, `deferred_consume`} with composite FK `(posting_id, posting_event_type)` → `purchase_expense_postings(id, event_type)`. PostgreSQL therefore rejects any link to an `excluded_disposition` or `deferred_disposition` posting, so disposed cents can never be inventory-reversed.

**Per-serial rows (`purchase_expense_posting_serials`):** `id`, `posting_layer_id`, `serial_unit_id`, `amount_cents ≥ 0`; UNIQUE `(posting_layer_id, serial_unit_id)`; Σ per link = link `amount_cents`. Required for every link on a serialized layer; never used for bulk layers.

#### Excluded and deferred disposition accounting (U14 proposal — owner confirmation required)

At finalize, `excluded_i` must not enter inventory and must not be lost from the accounting record. The treatment below is the **recommended default pending U14**; it is not an approved decision.

The disposition **account** (Landed Cost Variance vs another owner-approved P&L account) is U14 and remains **pending**. The credit side is always the expense's own funding account, so the original expense / clearing trail is preserved:

```
Dr Landed Cost Variance (or owner-approved P&L; U14)   excluded_cents
   Cr Freight expense / clearing                                excluded_cents   # paid_expense
   Cr Landed Cost Clearing                                      excluded_cents   # supplier_ap (U16 Option A)
   Cr Accrued landed clearing                                   excluded_cents   # accrued_clearing (U17 pending)
```

| Concern | Rule |
|---------|------|
| Inventory | **Never** debited; `amount_cents = 0`; zero link rows (enforced by composite FK above) |
| Trace | Immutable `excluded_disposition` posting with `excluded_cents`, frozen roles and funding source |
| Landed AP | Unaffected. For `supplier_ap`, the excluded cents are already in AP through the full recognition at finalize; the disposition only empties that part of clearing |
| Bank | Never touched |
| Supplier sub-ledger | No entry. Commercial value of the returned goods is handled by §7.2 |

**Deferred disposition (quantities cancelled by close; all funding sources).** Lifecycle and records: §4.6.1. The journal mirrors the excluded disposition: Dr Landed Cost Variance (U14 proposal, pending) / Cr the line's funding account, amount `deferred_disposed_cents = deferred_remaining_i`:

| Funding source | Credit | Why it is needed |
|----------------|--------|------------------|
| `supplier_ap` | Landed Cost Clearing | Otherwise the cents stay in clearing forever and break the clearing invariant |
| `paid_expense` | Freight expense / Freight clearing | Freight clearing would otherwise keep a balance for goods that will never arrive; for a P&L freight-expense account the entry reclassifies to variance for consistent reporting |
| `accrued_clearing` (U17 pending) | Accrued landed clearing | The cost is still owed for the short-closed goods, matching the excluded treatment |
| `closed_period_variance` | — (posting recorded for the counter, **no JE**: debit and credit would be the same account) | Counter consistency |

This supersedes the previous round's `supplier_ap`-only rule, which left deferred cents of paid expenses stranded in Freight clearing and left `deferred_remaining_i` open forever on closed purchases.

**U16 Option A consequences recorded (conflict resolution).** Option A replaces three earlier P0.5–P0.6 rules, which are now superseded:

| Earlier rule | Replaced by |
|--------------|-------------|
| Landed AP is credited per capitalization posting (`Dr Inventory / Cr AP`) | AP credited once per expense at finalize (`purchase_expense_payable_recognitions`); capitalization credits Landed Cost Clearing |
| Payments to landed AP target an AP-funded posting (`landed_cost_posting`, `landed_ap_open(P)`) | Payments target the recognition (`landed_expense_payable`, `landed_ap_open(R)`) |
| Returns of AP-funded landed cents debit the creditor's landed AP (excess → advance) | Returns debit Landed Cost Clearing, and the residual is reclassified to variance; AP changes only through a supplier credit note or a payment allocation (§7.3) |

#### Layer-scoped FIFO capitalization reversal (not largest-remainder)

The unit of reversal is the exact **posting-layer link**, never the posting as a whole. A return on one layer can never consume cents that a posting allocated to a different layer.

```
layer_reversible_remaining(ℓ) = ℓ.amount_cents − Σ r.amount_cents  for reversals r with r.original_posting_layer_id = ℓ.id
posting_reversible_remaining(P) = Σ layer_reversible_remaining(ℓ) over P's links   # derived; ≤ P.amount_cents by construction
```

Algorithm for a return that releases `released_cents` from layer `X` (bulk) or from specific serials on `X` (serialized):

1. Identify layer `X` from the return line's `purchase_receipt_item_id`.  
2. Collect the links ℓ with `ℓ.purchase_receipt_item_id = X` (only `finalize_inventory` / `deferred_consume` postings can have links).  
3. For each link compute `layer_reversible_remaining(ℓ)` (serialized: `serial_reversible_remaining(ℓ, s)` per returned serial, §6.1).  
4. Sort links by original posting `posted_at ASC`, then `purchase_expense_postings.id ASC`, then link `id ASC`.  
5. FIFO: take `slice = min(need, remaining(ℓ))` from the first link; subtract from `need`; move to the next link only when the current one is exhausted. Stop when `need = 0`.  
6. If links are exhausted while `need > 0` → integrity error, rollback (cannot happen when layer caches match the derived sums).  
7. For each slice append one `purchase_expense_posting_reversals` row referencing `original_posting_layer_id = ℓ.id` (and `original_posting_serial_id` for serialized) plus the compensating JE (§7.3).  
8. Original postings, links, and serial rows are never updated.

Both limits hold: per link, Σ reversals ≤ `ℓ.amount_cents` (step 5); per posting, Σ reversals ≤ `P.amount_cents` because Σ link amounts = `P.amount_cents`.

**PostgreSQL enforcement.** A row-level `CHECK` cannot compare an aggregate SUM across rows, so the limit is enforced transactionally:

| Layer | Mechanism |
|-------|-----------|
| Serialization | Return transaction already holds `purchases … FOR UPDATE` (§4.5.2). It then locks `purchase_receipt_items` row `X FOR UPDATE`, then X's link rows `FOR UPDATE ORDER BY id` (fixed order prevents deadlocks). Every writer of reversals for a link must hold the lock on its layer first, so concurrent returns on the same layer run one after another |
| Aggregate check | Remaining values are computed with `SUM` **after** the locks are held, inside the same transaction, and the slice is capped at the result |
| Row CHECKs | `amount_cents > 0` on reversals; `amount_cents > 0` on links |
| Uniqueness | Two partial unique indexes (no dependency on a specific PostgreSQL major version): `(purchase_return_item_id, original_posting_layer_id) WHERE original_posting_serial_id IS NULL` and `(purchase_return_item_id, original_posting_serial_id) WHERE original_posting_serial_id IS NOT NULL` — one slice per return line per link (bulk) or per serial row (serialized) |
| Consistency FK | Composite FK `(original_posting_layer_id, original_posting_id)` → `purchase_expense_posting_layers(id, posting_id)`, so the denormalized posting id can never disagree with the link |
| Optional trigger | A `DEFERRABLE INITIALLY DEFERRED` constraint trigger that re-checks Σ per link at commit may be added in P6 as defense-in-depth. It is not the primary control and is justified only if code paths outside the return Action ever write reversals |

#### Append-only reversal records (`purchase_expense_posting_reversals`)

**Canonical relationship:** each reversal references exactly one link through `original_posting_layer_id` (NOT NULL). `original_posting_id` is a denormalized copy kept consistent by the composite FK above.

| Field | Purpose |
|-------|---------|
| `id` / `uuid` | PK |
| `original_posting_layer_id` | NOT NULL FK → `purchase_expense_posting_layers` (canonical link) |
| `original_posting_id` | NOT NULL; composite FK with the link |
| `original_posting_serial_id` | FK → `purchase_expense_posting_serials`; NOT NULL iff the layer is serialized |
| `purchase_return_id` / `purchase_return_item_id` | Return that triggered the reversal |
| `amount_cents` | Reversed cents (> 0) |
| `source_debit_role` | Snapshot of the original posting's `debit_role` (`inventory`) — history only. Earlier `source_debit_account_id` wording is superseded |
| `source_credit_role` | Snapshot of the original posting's `credit_role` — history only. Earlier `source_credit_account_id` wording is superseded |
| `source_funding_source` / `source_payable_recognition_id` | Snapshots of the original posting's funding source and (for `supplier_ap`) its recognition R — history only |
| `reversal_credit_role` | Role credited by the compensating journal (always `inventory` = `source_debit_role`) |
| `reversal_debit_role` | Role debited: equals `source_credit_role`, or `landed_cost_variance` when U11 substitution applies. Never `ap_control`. After the original posting is journaled, the reversal journal uses that journal's frozen account IDs (§5.6.1) |
| `credit_note_covered_cents` | Part of the slice offset in the same transaction by a supplier credit note on R (§7.3); 0 otherwise |
| `disposition_cents` | Part of the slice reclassified Dr `landed_cost_variance` (U14 proposal) / Cr `reversal_debit_role`. For clearing / liability roles: `credit_note_covered_cents + disposition_cents = amount_cents`. For P&L roles (`freight_expense`, `landed_cost_variance`): both 0 |
| `disposition_debit_role` | `landed_cost_variance` (U14 proposal); NULL when `disposition_cents = 0` |
| `account_substitution_reason` | NULL, or `u11_source_account_unusable` when `reversal_debit_role ≠ source_credit_role` |
| `journal_entry_id` | Compensating JE including the disposition lines (GL state rule, §9.1.1) |
| `created_at` / `created_by` | Audit |

**Substitution rules:** Landed Cost Clearing is a system control account and is never substituted (it must keep reconciling to open deferred, §6.2). Only other source accounts (expense / freight clearing / accrued clearing / variance) that are inactive or in a closed period may be replaced by the U11 variance account, and the substitution is recorded explicitly. A substitution never moves cents to AP.

**Reversal vs AP (U16 Option A).** A capitalization reversal is an inventory event only: it never creates a supplier ledger row and never reduces `landed_ap_open(R)`. Supplier AP decreases only through a payment allocation (§5.5) or a supplier credit note (below).

#### Supplier credit notes for landed expenses (`purchase_expense_credit_notes`)

A separate append-only AP adjustment, recorded only when R's creditor actually issues a credit to reduce a landed bill. It is never created automatically by a return. Credit notes exist only for `supplier_ap` expenses (only they have a recognition R). A refund of paid freight from a non-AP source is out of Phase 2 (U12).

**Kinds — each has exactly one credit-side disposition:**

| `credit_note_kind` | When | Credit side | Cap (all computed under the purchase → R locks) | Gate status |
|--------------------|------|-------------|--------------------------------------------------|-------------|
| `return_in_transaction` | Recorded inside `PostPurchaseReturn` (`landed_credit_notes[]`) for returned goods whose landed cents came from R | **Landed Cost Clearing** (`clearing_cents = amount`) — offsets the return's step-1 clearing debit instead of variance (§7.3) | `amount ≤` Σ this return's `supplier_ap` reversal slices sourced from R; coverage applied to those slices in FIFO slice order (`credit_note_covered_cents`); the uncovered rest goes to variance (step 2) | P6 (U14 for the uncovered rest) |
| `return_subsequent` | Standalone, after a posted return whose step 2 already moved R-sourced cents to variance; `purchase_return_id` required | **Landed Cost Variance** (`variance_cents = amount`) — reverses that return's disposition | `amount ≤` Σ that return's `disposition_cents` for R − Σ earlier `return_subsequent` notes for (R, that return) | P6 (U14) |
| `price_adjustment` | Standalone price reduction not tied to returned quantity | **Landed Cost Variance** (proposed default, **U18 pending**) | Cumulative cap only | **Blocked until U18** |

**Cumulative cap (every kind):** Σ `amount_cents` of all credit notes on R ≤ `R.amount_cents`; a creditor cannot credit more than it billed. A consequence is that `advance_cents` of any note ≤ net allocations to R not already converted to advance, so a credit note never creates supplier credit beyond cash actually allocated to R.

**AP / advance split (every kind):** `ap_cents = min(amount, landed_ap_open(R))`, `advance_cents = amount − ap_cents`.

**Fields:**

| Field | Purpose |
|-------|---------|
| `id` / `uuid` | PK |
| `credit_note_kind` | CHECK ∈ the three kinds |
| `purchase_expense_payable_recognition_id`, `purchase_expense_id`, `creditor_supplier_id` | All NOT NULL; one composite FK `(purchase_expense_payable_recognition_id, purchase_expense_id, creditor_supplier_id)` → `purchase_expense_payable_recognitions(id, purchase_expense_id, creditor_supplier_id)` (UNIQUE on that triple). This is the immutable reference to the source expense and creditor; a note can never name a different creditor or expense than R |
| `purchase_return_id` | CHECK: NOT NULL iff kind ∈ {`return_in_transaction`, `return_subsequent`}; the return must belong to R's purchase (application check under lock) |
| `amount_cents` | > 0 |
| `ap_cents` / `advance_cents` | ≥ 0; CHECK `ap_cents + advance_cents = amount_cents` |
| `clearing_cents` / `variance_cents` | ≥ 0; CHECK sum = `amount_cents`; CHECK `return_in_transaction` ⇒ `variance_cents = 0`; other kinds ⇒ `clearing_cents = 0` |
| `supplier_document_number` / `credit_note_date` / `reason` | Supplier's document reference and audit text |
| `idempotency_key` / `payload_hash` / `payload_canon_version` | CHECK: NOT NULL iff kind ≠ `return_in_transaction`; partial UNIQUE on `idempotency_key WHERE idempotency_key IS NOT NULL`. Standalone kinds follow §4.5.1 “Other keyed Actions”; in-return notes are covered by the return's key and canonical payload |
| `journal_entry_id` + GL state, `created_at` / `created_by` | GL state rule (§9.1.1); an in-return note stores its return's journal id (§5.6) |

**Journal (one shape for all kinds):**

```
Dr AP — creditor of R (landed_cost, R)       ap_cents
Dr Supplier advances — creditor of R         advance_cents
   Cr Landed Cost Clearing                           clearing_cents   # return_in_transaction only
   Cr Landed Cost Variance (U14 / U18)               variance_cents   # return_subsequent, price_adjustment
```

**Supplier sub-ledger:** for the creditor of R only — an `ap` debit (`payable_kind=landed_cost`, `entry_type=landed_credit_note`) for `ap_cents`, and an `advance` debit (`entry_type=landed_credit_note`) for `advance_cents`, both with `purchase_expense_payable_recognition_id` and `purchase_expense_credit_note_id`. Effects: `supplier_ap_balance(creditor)` decreases by `ap_cents`; `advance_balance(creditor)` increases by `advance_cents`. The purchase supplier is unaffected unless it is the creditor.

**Clearing invariant:** a `return_in_transaction` note credits clearing only for cents the same return debited to clearing, so clearing is unchanged after the return commits. The other kinds never touch clearing. In every case `Landed Cost Clearing = Σ open deferred` still holds, and no credit note changes any deferred pool or inventory layer.

**Case matrix** (R = 10,000, creditor S2 unless stated; purchase supplier S1):

| # | Case | Kind | `ap` / `advance` | Journal | S2 sub-ledger | Δ `supplier_ap_balance(S2)` | Clearing |
|---|------|------|------------------|---------|---------------|------------------------------|----------|
| 1 | Linked to a return: return releases 5,000 R-sourced landed; R unpaid; note 5,000 recorded with the return | `return_in_transaction` | 5,000 / 0 | Return: Dr Clearing 5,000 / Cr Inventory 5,000. Note: Dr AP 5,000 / Cr Clearing 5,000 | `ap` debit 5,000 | −5,000 | +5,000 −5,000 = unchanged |
| 1b | Same, note received after the return was posted (step 2 already Dr Variance 5,000 / Cr Clearing 5,000) | `return_subsequent` | 5,000 / 0 | Dr AP 5,000 / Cr Variance 5,000 (variance nets to 0) | `ap` debit 5,000 | −5,000 | unchanged |
| 2 | Unrelated price reduction of 1,000; R unpaid | `price_adjustment` (U18) | 1,000 / 0 | Dr AP 1,000 / Cr Variance 1,000 (proposed) | `ap` debit 1,000 | −1,000 | unchanged; deferred pool unchanged |
| 3 | After R's landed cost is fully capitalized (deferred 0, clearing 0) | Case 1/1b if linked to a return, else case 2 | as that case | as that case | as that case | as that case | stays 0 |
| 4 | Amount exceeds remaining AP: 7,000 already allocated (open 3,000); return disposed 5,000; note 5,000 | `return_subsequent` | 3,000 / 2,000 | Dr AP 3,000; Dr Supplier advances 2,000 / Cr Variance 5,000 | `ap` debit 3,000; `advance` debit 2,000 | −3,000 (advance +2,000) | unchanged |
| 5 | AP fully paid (open 0); price reduction 2,000 | `price_adjustment` (U18) | 0 / 2,000 | Dr Supplier advances 2,000 / Cr Variance 2,000 | `advance` debit 2,000 | 0 (advance +2,000; refund per U12) | unchanged |
| 6 | Creditor differs from purchase supplier (R creditor S2, purchase supplier S1) | any | as above | Debits always on **S2** | S2 rows only; S1 none | S2 only | as above |

A credit document from S1 for freight billed by S2 cannot reference R (composite FK) and is rejected; if S1 grants a commercial credit, it belongs to the commercial flow, not to landed credit notes.

Lock order: purchase → R (same R row lock as allocations, §5.5.1). Permission: `purchasing.record-landed-credit-note` (standalone kinds; in-return notes need `purchasing.post-return` plus this permission). A credit note is immutable; a mistaken note is corrected by an append-only compensating document that re-credits AP to R and reverses the journal (detailed flow deferred; never by UPDATE or DELETE).

`layer_reversible_remaining` is **derived**; nothing on the original posting or link is rewritten. Cached counters on `purchase_receipt_items` (`landed_released_cumulative`, `landed_remaining`) are updated in the same locked transaction and verified against the derived sums.

Parent `purchase_expenses` stores immutable line allocations `E_i` and current pool counters (`deferred_remaining`, etc.) — **not** a singular capitalization account snapshot.

**Historical preservation:** `stock_movements.unit_cost` append-only. Purchased-stock valuation uses receipt layers + postings + links + reversals.

### 6.3 Duplicate / excess receiving

Guards in §4.5; U3 = hard reject over-receive.

---

## 7. Returns (receipt-level traceability + balanced landed treatment)

| Topic | Rule |
|-------|------|
| Header | `purchase_returns` → `purchase_id`, branch, status |
| Lines | `purchase_item_id` **and** `purchase_receipt_item_id` |
| Serialized | `serial_unit_id` from that receipt; must be `in_stock` at branch |
| Partial | Return qty ≤ receipt_item returnable |
| Stock | `PostPurchaseReturn` → StockLedger `purchase_return` in one TX with accounting/sub-ledger |
| Idempotency | §4.5 order: resolve key/hash **before** mutable status/qty checks |

### 7.1 Commercial valuation at receive and on return (P0.6, round 2)

**Quantity representation:** all quantities are integer **milli-units** (`1.000` = `1000`). Bulk quantities may be fractional (up to 3 decimals). Serialized quantities are multiples of 1000.

**Money:** integer cents via `app/Support/Money`; `unit_cost_cents` is the confirmed purchase-line unit cost in integer cents. No binary floating-point.

**Rounding function** (non-negative integers only, integer division):

```
roundHalfUp(n / 1000) = floor((n + 500) / 1000)
```

#### Receive — cumulative line-level valuation (batch-independent)

Valuation is computed per **purchase line**, never per receipt in isolation, so the same total quantity at the same unit cost always books the same commercial value however it is batched.

For purchase line `i` receiving `q` milli-units in this receipt (inside the purchase lock of §4.5.2, so the reads below cannot race):

```
R_before_i   = purchase_items.quantity_received          # gross cumulative milli, before this receipt
                                                         # (returns never reduce it — U15)
R_after_i    = R_before_i + q
booked_i     = Σ commercial_extended_original_cents over all existing receipt items of line i
               # = cached purchase_items.commercial_received_cents (reconciled)
               # returns never reduce booked_i

target_i     = roundHalfUp(unit_cost_cents_i × R_after_i / 1000)
receipt_value_i = target_i − booked_i
```

- `roundHalfUp` is non-decreasing in quantity, so `receipt_value_i ≥ 0` always.  
- The new receipt item stores `commercial_extended_original_cents = receipt_value_i` and `commercial_remaining_cents = receipt_value_i`. A receipt has one item per line (§4.4), so no further split across items is needed.  
- **Zero-value layers** (`receipt_value_i = 0`) are valid: the layer carries quantity with zero commercial cents, posts no GRNI amount for that line, and any return from it has `commercial_return = 0`.  
- **Serialized lines:** `R` is a multiple of 1000 and `unit_cost_cents` is an integer, so `unit_cost_cents × R / 1000` is exact; `receipt_value_i = unit_cost_cents × units` and each serial's commercial cost is exactly `unit_cost_cents` (largest remainder with weight 1 per serial, ordered `serial_unit_id ASC`, produces no remainder).  
- Receipt GRNI credit = Σ `receipt_value_i` over the receipt's lines; `purchases.commercial_received_amount` increases by the same amount.

**Invariant (line):** `booked_i = roundHalfUp(unit_cost_cents_i × R_gross_i / 1000)` after every receipt. At full receipt it equals the purchase line's commercial extended value `roundHalfUp(unit_cost_cents_i × Q_milli_i / 1000)` — the approved line value is unchanged.

#### Return — consumes the original receipt layer's commercial value

Returns are identified by receipt item (§7), so the commercial amount comes from that layer's remaining cents, not from a fresh price × quantity:

```
Q_before = layer.quantity_remaining        # milli
Q_after  = Q_before − q                    # 0 < q ≤ Q_before
L_comm   = layer.commercial_remaining_cents
```

| Case | `commercial_return` (cents) |
|------|------------------------------|
| `Q_after = 0` | `L_comm` — release **all** remaining commercial cents; no residual can remain |
| `Q_after > 0`, `L_comm = 0` | `0` |
| `Q_after > 0`, `L_comm > 0` | Largest-remainder split of `L_comm` with weights `(q, Q_after)`, fixed order returned → staying (§6.1); `commercial_return` = returned share |
| Serialized | Same formula; because `L_comm = unit_cost_cents × units_remaining`, the split is exact: `commercial_return = unit_cost_cents × units_returned` |

Then `layer.commercial_remaining_cents −= commercial_return`, `commercial_released_cum` (derived Σ of returns) increases, and `purchases.commercial_returned_amount += commercial_return`.

```
landed_return  = released_cents from §6.1 exact landed release
carried_return = commercial_return + landed_return
```

**Invariants:**

- Per layer: `Σ commercial_return + commercial_remaining_cents = commercial_extended_original_cents`.  
- Per line: Σ over layers of `commercial_extended_original_cents` = `booked_i`; after every unit is returned, Σ commercial returns = `booked_i` exactly.  
- No residual cent survives a final return (case `Q_after = 0`).  
- The same milli-unit and cent values feed purchasing totals, receipt-layer valuation, supplier ledger (`grni` / `ap` / `advance`), and GL journals; no component recomputes them independently.

#### Worked examples

**V1 — One receipt versus two** (unit cost 1 cent, total 1.000):

| Scenario | Receipt | `R_after` | `target` | `booked` before | `receipt_value` |
|----------|---------|-----------|----------|-----------------|-----------------|
| A | 1.000 | 1000 | floor((1000+500)/1000) = 1 | 0 | **1** |
| B | 0.500 | 500 | floor((500+500)/1000) = 1 | 0 | 1 |
| B | 0.500 | 1000 | 1 | 1 | **0** (zero-value layer) |

Totals: A = 1 cent, B = 1 + 0 = 1 cent. Identical.

**V2 — Fractional multi-receipt** (unit cost 333 cents; receipts 1.250, 0.333, 2.417 = 4.000):

| Receipt | `R_after` | `333 × R_after` | `target` | `receipt_value` |
|---------|-----------|-----------------|----------|-----------------|
| 1.250 | 1250 | 416,250 | 416 | 416 |
| 0.333 | 1583 | 527,139 | 527 | 111 |
| 2.417 | 4000 | 1,332,000 | 1,332 | 805 |

Σ = 416 + 111 + 805 = 1,332 = single receipt of 4.000 (`333 × 4000 / 1000 = 1,332`).

**V3 — Partial return then final return** (third layer from V2: 2,417 milli, 805 cents):

- Return 1.000 (`q = 1000`, `Q_after = 1417`, `W = 2417`):  
  returned raw `805 × 1000 / 2417` → floor 333, remainder 139/2417;  
  staying raw `805 × 1417 / 2417 = 1,140,685 / 2417` → floor 471, remainder 2,278/2417.  
  `R = 805 − (333 + 471) = 1` → +1 to the larger remainder (staying). **Returned 333, staying 472.**  
- Return 1.417 (`Q_after = 0`) → **472** (all remaining).  
- Σ = 333 + 472 = 805. Layer fully conserved.

**V4 — Rounding boundary (exact half)** (unit cost 3 cents, total 1.000):

| Scenario | Receipt | `3 × R_after` | `target` | `receipt_value` |
|----------|---------|---------------|----------|-----------------|
| Single | 1.000 | 3000 | 3 | 3 |
| Split | 0.500 | 1500 | floor(2000/1000) = 2 (half rounds up) | 2 |
| Split | 0.500 | 3000 | 3 | 1 |

Totals: 3 and 2 + 1 = 3. A return of the whole first split layer (500 milli, 2 cents) returns 2; of the second, 1; Σ = 3.

#### Receipt-layer rounding — current cent-based policy (owner-visible consequence)

| Property | Holds? |
|----------|--------|
| **Total** commercial value of a purchase line for a given cumulative quantity | **Batching-independent** — always `roundHalfUp(unit_cost_cents × R_gross / 1000)` (V1, V2, V4) |
| **Per-layer** cents | **Depend on receipt sequence and size** — each layer receives the cent delta of the cumulative target at the moment it is received |
| Return value | Comes from the specific layer returned (§7, receipt-level traceability), so it inherits that layer's cents |

Consequence (V1 B): unit cost 1 cent, two receipts of 0.500 → layers book **1** and **0** cents. Returning the 0.500 from the second (zero-cent) layer releases **0** cents of commercial value (and posts no GRNI/AP/advance amount); returning it from the first layer releases 1. The same physical quantity can therefore carry a different return value depending on which receipt it came from. Over the full life of the line the totals still agree exactly (Σ layers = line value; a final return releases each layer's remainder).

This is the **current cent-based policy**: money is integer cents; no fractional-cent or sub-cent accumulator is kept per layer, and none is introduced. The effect is bounded: each layer's booked cents differ from its exact `unit_cost × quantity` value by less than 1 cent (both cumulative targets are within half a cent of the exact value), so it matters only at very low unit costs or tiny fractional quantities. It is listed for owner visibility, not as an open decision.

Pre-finalize: `landed_return = 0`. Post-finalize: landed reversed via layer-scoped FIFO (§6.2, §7.3).

### 7.2 Commercial path waterfall: GRNI → unpaid commercial AP → supplier credit (authoritative)

**Policy (documented since P0.2, 2026-12-16; unchanged).** Every commercial return leg is allocated by this waterfall, **always**, with no user choice and no permission that overrides it. A return cannot target recognized commercial AP while the purchase still has open GRNI, regardless of which receipt the goods came from. Allowing that would be a policy change; it is raised as **U19** and is not adopted.

**Rationale.** GRNI and commercial AP are both purchase-level liabilities to the same supplier for the same goods: GRNI is the received-but-not-yet-invoiced part, AP the invoiced-and-unpaid part. They are not tied to individual receipt units (§5.2 recognition is by amount, not by layer). A return reduces the total obligation `G + A` by the commercial return amount. Taking it from GRNI first never reverses or reduces a recognized invoice while unbilled value remains. Debits to AP happen only when unbilled value is exhausted, and debits to advance only when the AP is already settled.

**Inputs.** Read under the purchase row lock (`purchases … FOR UPDATE`, §4.5 step 7), after idempotency resolution:

```
G = grni_balance          (§5.2)
A = commercial_ap_open    (§5.2)
C = commercial_return     (Σ of the return lines' commercial cents, §7.1)

grni_portion    = min(C, G)
ap_portion      = min(C − grni_portion, A)
advance_portion = C − grni_portion − ap_portion
```

Recognitions (`RecognizeSupplierInvoice`) and commercial payment allocations (payment → purchase, §5.5.1) take the same purchase row lock, and returns never lock payments, so `G` and `A` cannot change during the return and there is no lock cycle. Never debit commercial AP beyond `A`. Landed AP and opening AP are separate (§5.3.1 / §7.3); a return never debits landed AP or opening AP.

**Recording (append-only `purchase_return_commercial_allocations`).** The return header is inserted at the idempotency claim, before lines and amounts are known (§4.5.2), so the split is kept in a separate insert-only row. It is written in the same transaction after the lines are valued. Columns:
- `purchase_return_id` (**UNIQUE**, FK) and `purchase_id`, with composite FK `(purchase_return_id, purchase_id)` → `purchase_returns(id, purchase_id)`;
- `commercial_return_cents`, `grni_portion_cents`, `ap_portion_cents`, `advance_portion_cents`;
- `grni_before_cents`, `commercial_ap_open_before_cents`;
- `created_at`.

A `DEFERRABLE INITIALLY DEFERRED` constraint trigger asserts at commit that every `purchase_returns` row has exactly one allocation row. Database CHECKs:

- all six values `≥ 0`;
- `grni_portion_cents + ap_portion_cents + advance_portion_cents = commercial_return_cents`;
- `grni_portion_cents = LEAST(commercial_return_cents, grni_before_cents)`;
- `ap_portion_cents = LEAST(commercial_return_cents − grni_portion_cents, commercial_ap_open_before_cents)`.

The two before-values are snapshots taken under the lock, and the application asserts they equal the live derived balances at insert. The allocation row is immutable: no UPDATE or DELETE. GL state stays on the return header (§9.1.1). A mistaken return is corrected by a new compensating document (out of Phase 2 scope), never by UPDATE.

**Audit and replay.** An idempotent replay returns the stored return and its stored allocation row, never a recomputed split, even when balances have moved since (§4.5). An auditor can recompute each split from the snapshots by the CHECK formulas. Per purchase, the snapshots chain: each return's `grni_before_cents` equals receipts − recognitions − earlier GRNI portions as of that transaction.

**Sub-ledger (same transaction).** One row per non-zero portion, all for the purchase supplier with `source_type = purchase_return`, `source_id` = the return and `purchase_id`:

- `grni` debit = `grni_portion_cents`;
- `ap` debit, `payable_kind = commercial` = `ap_portion_cents`;
- `advance` debit = `advance_portion_cents`.

The purchase's `grni_return_credit_amount`, `ap_return_credit_amount`, and `advance_return_credit_amount` caches increase by exactly the same portions.

**GL (from P7, live or back-post).** The commercial leg is Dr GRNI `grni_portion` / Dr AP (supplier dimension) `ap_portion` / Dr Supplier advances `advance_portion` / Cr Inventory `C`, plus the landed leg (§7.3). The poster builds these lines **only from the stored allocation row**. It never recomputes from current balances, which differ by the time a back-post runs. So the sub-ledger, the purchase caches, and the GL GRNI / AP / advances lines always carry the same split.

**Worked examples (Rs.):**

| Case | Before return (G / A) | Return C | GRNI / AP / advance portions | After (G / A) | Next step |
|------|-----------------------|----------|------------------------------|---------------|-----------|
| Received 150, recognized 100 | 50 / 100 | 30 | 30 / 0 / 0 | 20 / 100 | Recognizable 20; an invoice of 50 is rejected in full |
| Received 100, recognized 100 | 0 / 100 | 30 | 0 / 30 / 0 | 0 / 70 | Receive 50 more → recognizable 50 |
| Received 150, recognized 100 | 50 / 100 | 70 | 50 / 20 / 0 | 0 / 80 | Total obligation 80 = 150 − 70 |
| Received 100, recognized 100, fully paid | 0 / 0 | 30 | 0 / 0 / 30 | 0 / 0 | Supplier credit 30 (advance) |
| Received 100, recognized 60, 30 paid | 40 / 30 | 50 | 40 / 10 / 0 | 0 / 20 | — |
| Uninvoiced | 100 / 0 | 100 | 100 / 0 / 0 | 0 / 0 | — |

**Document-matching consequence (the reason for U19).** In the first example, suppose the returned goods were from the already-invoiced batch. The supplier will typically issue a credit note of 30 against its first invoice and later bill the remaining 50 received goods in full. Under this policy the return already reduced GRNI, so the later bill of 50 exceeds open GRNI (20) and is rejected in full (§5.2). The user recognizes 20, which is the supplier's later bill net of its credit note. The supplier's credit note creates no further AP debit, because the return already did that. Total obligation (GRNI 0 + AP 120) agrees with the supplier's statement (100 + 50 − 30 = 120); only the per-document split differs.

### 7.3 Balanced journals (commercial + landed)

A return produces two independent legs that share one `Cr Inventory` total: the **commercial leg** (§7.2 waterfall on the purchase supplier's commercial GRNI/AP/advance) and the **landed leg** (one compensating entry per FIFO slice, §6.2). Amounts below are in rupees for readability; all arithmetic is integer cents.

#### Landed leg — driven only by the original posting's frozen snapshot

For each FIFO slice of `s` cents from link ℓ of posting P, the debit side is P's frozen `credit_role` (copied to the reversal's `source_*` fields). After P is journaled, the reversal uses the account IDs frozen on P's journal lines (§5.6.1). Live supplier configuration and a later mapping change are never consulted. Bank is never debited because freight was paid earlier. Commercial AP, landed AP, and opening AP are **never** touched by the landed leg (U16 Option A).

**Step 1 — capitalization reversal** (always): Dr `reversal_debit_role` `s` / Cr `inventory` `s`.

**Step 2 — clearing disposition** (same transaction, only when the debit account is a balance-sheet clearing or liability account): the debit left in that account is reclassified, so returns never leave a residual in clearing and never reduce a liability on their own.

| P.`funding_source` (credit account) | Step 1 | Step 2 (same transaction) | Supplier sub-ledger |
|-------------------------------------|--------|---------------------------|---------------------|
| `paid_expense` — Freight expense (P&L) | Dr Freight expense / Cr Inventory | None (cost returns to the expense account) | None |
| `paid_expense` — Freight clearing (balance sheet) | Dr Freight clearing / Cr Inventory | Dr Landed Cost Variance / Cr Freight clearing | None |
| `supplier_ap` — Landed Cost Clearing | Dr Landed Cost Clearing / Cr Inventory | Credit-note-covered part `c` (optional credit note on R in the same transaction): offset by the credit note's Cr Landed Cost Clearing. Rest `s − c`: Dr Landed Cost Variance / Cr Landed Cost Clearing | None from the reversal. A credit note, if any, posts its own `ap` / `advance` debits (§6.2) |
| `accrued_clearing` — Accrued landed clearing | Dr Accrued landed clearing / Cr Inventory | Dr Landed Cost Variance / Cr Accrued landed clearing (the accrual is not reduced by a return; U17 pending) | None |
| `closed_period_variance` — variance | Dr Landed cost variance / Cr Inventory | None | None |

Variance account in step 2 = U14 proposal (pending). Credit-note coverage `c` comes only from a `return_in_transaction` note on that R, is distributed over the return's `supplier_ap` slices for that R in FIFO slice order, and cannot exceed their total (the note's cap, §6.2); a credit beyond the returned cents must be a separate standalone note (`price_adjustment`, U18). Lock order inside the return: purchase → layer → links → recognition R (only if a credit note is recorded). Allocation Actions lock payment → R and returns never lock payments, so no lock cycle exists. A U11 substitute account may replace the step-1 debit only for non-control accounts (§6.2).

**Five distinct operations (never conflated):**

| Operation | What it changes | Created by |
|-----------|-----------------|------------|
| Capitalization reversal | Inventory ↓, funding/clearing account ↑ (step 1) | Every post-finalize return, FIFO per link |
| Variance recognition | Clearing/liability residual → Landed Cost Variance (step 2); also excluded and deferred dispositions | Return (step 2), finalize (excluded), `ClosePurchase` or finalize-after-close (deferred) |
| Supplier credit note | Landed AP ↓ (excess → advance); credits clearing (`return_in_transaction`) or variance (`return_subsequent`, `price_adjustment`) | Explicit `purchase_expense_credit_notes` document only |
| Payment / allocation | Landed AP ↓, advance ↓ | `supplier_payment_allocations` targeting R (§5.5.1) |
| Clearing reconciliation | Nothing (proof only): GL Landed Cost Clearing = Σ open `deferred_remaining` of `supplier_ap` expenses | Report / test (§6.2, §12) |

#### Examples — landed leg only (landed released on the returned goods = 5,000)

**L1 — Freight previously paid, capitalized from Freight expense:**

```
Dr Freight expense            5,000      # = P.source_credit_role (`freight_expense`)
   Cr Inventory                       5,000
# No disposition (P&L account). No supplier ledger, no Bank.
```

**L2 — AP-funded, same purchase supplier S1; R = 10,000 unpaid (`landed_ap_open(R) = 10,000`); no credit note:**

```
# Capitalization reversal
Dr Landed Cost Clearing       5,000
   Cr Inventory                       5,000
# Variance recognition (U14 proposal)
Dr Landed Cost Variance       5,000
   Cr Landed Cost Clearing            5,000
# S1 landed AP unchanged: landed_ap_open(R) = 10,000 (S1 is still owed the agreed freight).
# S1 commercial_ap_open unchanged. Clearing balance unchanged (still Σ deferred_remaining).
```

If S1 later issues a credit note for 5,000 for these returned goods (`return_subsequent`, linked to this return):

```
Dr AP — S1 (landed_cost, R)   5,000
   Cr Landed Cost Variance            5,000      # reverses this return's step-2 disposition
# S1 sub-ledger: ap debit 5,000 (landed_credit_note); landed_ap_open(R) = 5,000.
```

**L2b — Same as L2, but S1's credit note for 5,000 is recorded in the return transaction (`return_in_transaction`):**

```
Dr Landed Cost Clearing       5,000
   Cr Inventory                       5,000
Dr AP — S1 (landed_cost, R)   5,000              # credit note, clearing_cents = 5,000
   Cr Landed Cost Clearing            5,000
# No variance. landed_ap_open(R) = 5,000. Reversal row: credit_note_covered_cents = 5,000, disposition_cents = 0.
```

**L3 — AP-funded, different supplier S2; R = 10,000 of which 7,000 already paid (`landed_ap_open(R) = 3,000`); S2 agrees a credit note for 5,000 in the return (`return_in_transaction`):**

```
Dr Landed Cost Clearing       5,000
   Cr Inventory                       5,000
Dr AP — S2 (landed_cost, R)   3,000              # credit note ap_cents
Dr Supplier advances — S2     2,000              # credit note advance_cents (R was over-covered by payment)
   Cr Landed Cost Clearing            5,000
# S2 sub-ledger: ap debit 3,000 + advance debit 2,000 (credit note). The earlier 7,000 allocation rows are unchanged.
# S1 (purchase supplier) has no landed entry.
```

Without a credit note, L3 posts step 2 as variance (like L2) and S2 still has `landed_ap_open(R) = 3,000` to pay.

**L4 — Accrued landed clearing (creditor unknown; behavior pending U17):**

```
Dr Accrued landed clearing    5,000
   Cr Inventory                       5,000
Dr Landed Cost Variance       5,000
   Cr Accrued landed clearing         5,000
# Net: Dr Variance / Cr Inventory. The accrual stays at the capitalized amount until the creditor bill or a creditor adjustment resolves it.
```

#### Examples — full return (commercial leg + landed leg)

**C1 — Recognized, unpaid; landed per L1:**

```
# commercial 100,000 (commercial_ap_open ≥ 100,000) + landed 5,000 from Freight expense
Dr AP — S1 (commercial)              100,000
Dr Freight expense                     5,000
   Cr Inventory                                105,000
```

**C2 — Recognized, unpaid; landed per L2 (same supplier, no credit note):**

```
Dr AP — S1 (commercial)              100,000
Dr Landed Cost Clearing                5,000
   Cr Inventory                                105,000
Dr Landed Cost Variance                5,000
   Cr Landed Cost Clearing                       5,000
# One S1 sub-ledger row (commercial ap debit). S1 landed AP unchanged.
```

**C3 — Commercial fully paid; return 20,000 commercial + 1,000 landed per L1:**

```
Dr Supplier advances — S1             20,000
Dr Freight expense                     1,000
   Cr Inventory                                 21,000
```

**C4 — Commercial partially paid** (commercial return 50,000; `commercial_ap_open = 40,000`); landed 2,500 AP-funded to S2 (R open 2,500), no credit note:

```
Dr AP — S1 (commercial)               40,000
Dr Supplier advances — S1             10,000
Dr Landed Cost Clearing                2,500
   Cr Inventory                                 52,500
Dr Landed Cost Variance                2,500
   Cr Landed Cost Clearing                       2,500
# S2 landed_ap_open(R) still 2,500 — settled later by payment allocation or reduced only by an S2 credit note.
```

**C5 — Uninvoiced (GRNI); landed per L4:**

```
Dr GRNI                              100,000
Dr Accrued landed clearing             5,000
   Cr Inventory                                105,000
Dr Landed Cost Variance                5,000
   Cr Accrued landed clearing                    5,000
```

**Invariants:** step-1 debits Σ = `Cr Inventory` = `carried_return`; step-2 and credit-note lines net the clearing / liability account back to its pre-return balance (Landed Cost Clearing stays = Σ open deferred). Commercial legs post only to the purchase supplier's commercial `grni` / `ap` / `advance`; landed legs never post to any supplier's AP or advance. Landed AP and advance change only through explicit credit notes and allocations.

### 7.4 Partial returns and layers

Apply §7.1 (commercial) and §6.1 (landed) receipt-layer release math; decrement `quantity_remaining` and increment `quantity_returned` on the layer and line; update `commercial_remaining_cents`, `landed_released_cumulative`, `landed_remaining` caches in the same locked transaction. StockLedger: serials out / bulk negative qty only — no second valuation engine.

---

## 8. Supplier opening balances and cutover

### 8.1 Recording openings (decision #10)

**Action:** `RecordSupplierOpeningBalance`

| | |
|--|--|
| Permission | `suppliers.post-opening-balance` |
| Input | supplier, amount, `as_of`, unique reference, **side** |
| Document | One append-only `supplier_opening_balances` row (§9.1) per opening; ledger rows reference it via `supplier_opening_balance_id` |

**Credit opening (supported — primary cutover case):** we owe the supplier (**opening AP**).

- Sub-ledger: `balance_type=ap`, `payable_kind=opening`, `entry_type=opening_credit`, credit `amount`; `supplier_opening_balance_id` set.  
- **Not** classified as commercial purchase AP or landed-cost AP.  
- P7+ GL: Dr Opening equity/cutover clearing (U5), Cr AP (supplier-dimensioned).  
- Included in `supplier_ap_balance(S)` and supplier statements as “Opening balance”.  
- Intended settlement is `supplier_payment_allocations` with `allocation_target=opening_ap` (§5.3.1 / §5.5). While U20 is pending, that allocation is rejected; the opening itself remains recorded and null-branch.  

**Debit opening (U10 — proposed supported, owner confirm):** supplier prepaid / debit balance at cutover (**advance**, not AP).

- Sub-ledger: `balance_type=advance`, `entry_type=opening_debit`, debit `amount`; `supplier_opening_balance_id` set; `payable_kind` NULL.  
- P7+ GL: Dr Supplier advances, Cr Opening equity/cutover clearing.  
- **Excluded** from `supplier_ap_balance`; appears on statement under advances.  
- If owner **rejects** U10, Phase 2 allows **credit openings only** and debit cutover must be entered as a normal advance payment after banks exist.  
- **Until U10 is decided** (restricted scope, §2.3.1): the Action rejects `side = debit`; credit openings proceed in P2.

Only one controlled opening cutover batch per supplier per books-start unless owner approves additional openings (Action guard).

### 8.2 Cutover and GL reconciliation

| Step | Rule |
|------|------|
| Books start | `cutover_at`; openings `as_of ≤ cutover_at` |
| Back-post | Idempotent by posting key (`source_type`, `source_id`, `posting_purpose`), §5.6; scope and order in §5.7 (openings, receipts, invoice recognitions, landed payable recognitions and postings, then returns with landed reversals / dispositions / in-return credit notes, standalone credit notes, payments/allocations). Resolves stored semantic roles (§5.6.1). Journals only — no operational row is created or changed |
| Reconcile | Per §5.3 / §5.3.1 / §9.4: per-supplier `ap` (commercial + full landed recognitions net of credit notes and allocations + opening) / `grni` / `advance` vs GL lines with the matching control role and the same `supplier_id`; per branch where `branch_id` is set, including payment and allocation movements of that settlement branch; null-branch openings included exactly once in company totals; company `Σ_S supplier_ap_balance(S)` = GL AP control, counting each line once; Inventory vs receipt/serial valuation; GL Landed Cost Clearing = Σ open `deferred_remaining` of `supplier_ap` expenses; variance nets |
| Drift | Fail acceptance; fix via reverse + new entry — **never** edit posted rows |

---

## 9. Database design overview

Conventions: bigint PK, `uuid` unique not null (`HasUuid`), **PostgreSQL** CHECKs, branch FKs where scoped. Money and quantity are stored in exact PostgreSQL types (`numeric(…,2)` money / `numeric(18,3)` qty as in Inventory, or integer columns where named `*_cents`); all domain arithmetic converts them to integer cents / integer milli-units first (§7.1). Never `real` / `double precision`.

### 9.1 Suppliers

| Table | Important columns |
|-------|-------------------|
| `suppliers` | uuid, name, phone, address, is_active |
| `supplier_opening_balances` | uuid, supplier_id, side (`credit`\|`debit`), amount_cents > 0, as_of, reference (UNIQUE), created_by; UNIQUE `(id, supplier_id)`; append-only (§8.1) |
| `supplier_ledger_entries` | Canonical definition below |

#### 9.1.1 `supplier_ledger_entries` — canonical schema (single source of truth)

All other sections reference this definition. Append-only.

| Column | Rule |
|--------|------|
| `id`, `uuid` | bigint PK; uuid unique |
| `supplier_id` | NOT NULL. The supplier whose balance changes: the purchase supplier for commercial/GRNI rows; `creditor_supplier_id` of the payable recognition for landed rows (recognition and credit notes); the opening's supplier for opening rows; the payment's supplier for payment/allocation rows |
| `balance_type` | NOT NULL ∈ {`ap`, `grni`, `advance`} |
| `payable_kind` | ∈ {`commercial`, `landed_cost`, `opening`}; CHECK NOT NULL **iff** `balance_type = ap` |
| `entry_type` | NOT NULL ∈ {`receipt`, `invoice_recognition`, `return_grni`, `return_ap`, `return_advance`, `landed_payable_recognition`, `landed_credit_note`, `opening_credit`, `opening_debit`, `payment`, `allocation`, `unallocation`, `refund` (U12), `correction`} |
| `debit_cents`, `credit_cents` | Integer cents; CHECK both ≥ 0 and exactly one > 0 |
| `branch_id` | Purchase branch for purchase-linked rows, including landed recognition, credit-note, return, receipt, and invoice-recognition rows. Payment rows and allocation/unallocation rows use the payment `settlement_branch_id` (unallocation copies the original allocation branch). NULL only for company-wide opening rows. Earlier wording that payments and allocations use NULL `branch_id` is superseded |
| `purchase_id` | Required for `grni` rows and `payable_kind = commercial`; optional context for landed rows; NULL for opening rows |
| `source_type`, `source_id` | NOT NULL; the originating document (receipt, `purchase_invoice_recognitions` row, return, landed payable recognition, landed credit note, opening, payment, allocation). Landed postings, their reversals, and closures never create supplier ledger rows |
| `purchase_expense_payable_recognition_id` | Required when `payable_kind = landed_cost` (the recognition credit **and** every allocation / unallocation / credit-note debit against that recognition) |
| `purchase_expense_credit_note_id` | Required for `landed_credit_note` rows (the `ap` debit and any `advance` debit of the note) |
| `supplier_opening_balance_id` | Required when `payable_kind = opening` and for `opening_debit` (`advance`) rows |
| `supplier_payment_id`, `supplier_payment_allocation_id` | Required for `payment` / `allocation` / `unallocation` rows |
| `reverses_entry_id` | Required for `correction`; points to the entry being compensated (corrections never edit the original) |
| `occurred_at` | Business timestamp |
| GL state: `posted_to_gl` (bool, default false), `journal_entry_id` (nullable), `gl_posted_at` (nullable) | The **only** mutable columns: may transition once from unposted to posted (P7 back-post or live posting). CHECK `posted_to_gl = (journal_entry_id IS NOT NULL)`. Amounts and references are immutable |
| `created_at`, `created_by` | Audit |

Indexes: `(supplier_id, balance_type, payable_kind)`, `(purchase_id)`, `(purchase_expense_payable_recognition_id)`, `(supplier_opening_balance_id)`, `(source_type, source_id)`. UNIQUE partial index on `(purchase_expense_payable_recognition_id) WHERE entry_type = 'landed_payable_recognition'` — one landed AP credit per recognition (duplicate-recognition guard at ledger level).

**Reconciliation state:** per supplier and `balance_type`, Σ(credit − debit) (or debit − credit for `advance`) must equal the supplier-dimensioned GL control balance (§5.3.1); Σ over suppliers equals the company control account. Rows with `posted_to_gl = false` are reported as unposted differences until P7 back-post completes.

The same GL-state rule (`journal_entry_id` / `posted_to_gl` / `gl_posted_at` set once, everything else immutable) applies to every posting-source row (§5.6 rule 4): `supplier_opening_balances`, `purchase_receipts`, `purchase_invoice_recognitions`, `purchase_returns`, `purchase_expense_payable_recognitions`, `purchase_expense_postings`, `purchase_expense_posting_reversals`, `purchase_expense_credit_notes`, `supplier_payments`, and `supplier_payment_allocations`; sub-ledger rows of a source carry the same `journal_entry_id`.

### 9.2 Purchasing

| Table | Important columns |
|-------|-------------------|
| `purchases` | supplier_id, branch_id, purchase_number UNIQUE, … commercial_received_amount, invoice_recognized_amount, commercial_returned_amount, grni_return_credit_amount, ap_return_credit_amount, advance_return_credit_amount, commercial_allocations_to_this_purchase, status, …; UNIQUE `(id, supplier_id)` for allocation composite FK |
| `purchase_items` | purchase_id, product_variant_id, quantity (milli), quantity_received (gross milli), quantity_returned, unit_cost (cents), commercial_received_cents (cache of Σ receipt-item commercial originals, §7.1); CHECK received ≤ quantity; returned ≤ received |
| `purchase_receipts` | uuid, purchase_id, branch_id, received_at, **idempotency_key** UNIQUE, **payload_hash**, **payload_canon_version**, created_by |
| `purchase_receipt_items` | purchase_receipt_id, purchase_item_id (UNIQUE pair), quantity milli (immutable), quantity_returned, quantity_remaining, commercial_unit_cost, commercial_extended_original_cents (immutable), commercial_remaining_cents, cached landed_extended_original / landed_released_cumulative / landed_remaining (= derived sums, §6.1) |
| `purchase_item_serials` | purchase_item_id, purchase_receipt_item_id, serial_unit_id unique |
| `purchase_invoice_recognitions` | §5.2: uuid, purchase_id, amount_cents > 0, supplier_invoice_number nullable, recognized_on, idempotency_key UNIQUE, payload_hash, payload_canon_version, GL state; append-only |
| `purchase_closures` / `purchase_closure_lines` | §4.6.1: purchase_id **UNIQUE**, closed_at, reason, closed_by / purchase_item_id, quantity_cancelled_milli; append-only |
| `purchase_expenses` | purchase_id, funding_source, creditor_supplier_id (`supplier_ap`), status (`draft` → `finalized` once); **no** singular capitalization snapshot |
| `purchase_expense_allocations` | expense_id, purchase_item_id, amount E_i (immutable after finalize), override_id nullable, optional cached per-line pool counters (derived from postings, §6.2); UNIQUE `(id, expense_id)` |
| `purchase_expense_allocation_overrides` | append-only manual override record: expense_id, user_id, reason, share vector, created_at (§6.1) |
| `purchase_expense_payable_recognitions` | U16 Option A (§6.2): uuid, purchase_expense_id **UNIQUE**, purchase_id, creditor_supplier_id, amount_cents > 0, currency, recognized_on, source_type/source_id, supplier_ledger_entry_id, `debit_role` / `credit_role` (§5.6.1), GL state; UNIQUE `(id, creditor_supplier_id)` and `(id, purchase_expense_id, creditor_supplier_id)`; append-only. No CoA account FK before posting |
| `purchase_expense_postings` | immutable per event (§6.2); **no** `purchase_receipt_id`; purchase_expense_allocation_id (expense line, NOT NULL), event_type (incl. `deferred_disposition`), amount_cents, excluded_cents, deferred_disposed_cents, source_closure_id, `debit_role` / `credit_role` (credit never `ap_control`), funding_source, purchase_expense_payable_recognition_id (NOT NULL iff `supplier_ap`); UNIQUE `(id, event_type)`; partial UNIQUE once-only events per line |
| `purchase_expense_posting_layers` | posting_id, posting_event_type, purchase_receipt_item_id, amount_cents > 0 (sole receipt link); composite FK to postings `(id, event_type)` restricted to capitalize events |
| `purchase_expense_posting_serials` | posting_layer_id, serial_unit_id, amount_cents (required for serialized layers) |
| `purchase_expense_posting_reversals` | append-only FIFO slices (§6.2); original_posting_layer_id (canonical) + original_posting_id (composite FK); original_posting_serial_id; source_* role snapshots; reversal_* roles; credit_note_covered_cents / disposition_cents / disposition role; return refs (no AP fields). Account IDs live on the posted journal |
| `purchase_expense_credit_notes` | append-only (§6.2): uuid, credit_note_kind, recognition id + expense id + creditor (one composite FK), amount_cents > 0, ap_cents / advance_cents, clearing_cents / variance_cents, purchase_return_id (required for return kinds), supplier document number, date, reason, idempotency (standalone kinds), GL state |
| `purchase_returns` | idempotency_key UNIQUE, payload_hash, payload_canon_version (§4.5); UNIQUE `(id, purchase_id)`; GL state |
| `purchase_return_commercial_allocations` | §7.2: purchase_return_id **UNIQUE**, purchase_id (composite FK to the return), commercial_return_cents, grni_portion_cents, ap_portion_cents, advance_portion_cents, grni_before_cents, commercial_ap_open_before_cents; CHECKs for sum and waterfall formulas; deferred constraint trigger: exactly one per return; insert-only |
| `purchase_return_items` | return_id, purchase_item_id, **purchase_receipt_item_id**, quantity (milli-units), serial_unit_id nullable, commercial_return_cents, landed_return_cents |
| `supplier_payments` | P8: supplier_id, amount_cents, financial_account_id, `settlement_branch_id` NOT NULL, paid_at, …; UNIQUE `(id, supplier_id)` |
| `supplier_payment_allocations` | P8: canonical definition in §5.5.1, including frozen `branch_id` |

`supplier_ledger_entries` is defined only in §9.1.1.

### 9.3 Inventory additive

- Movement types: `purchase`, `purchase_return`  
- FK `serial_units.purchase_item_id` → `purchase_items.id` (nullable)

### 9.4 Accounting (P7+)

MASTER-SRS Accounting schema, extended only as required for Phase 2 posting and reconciliation. Bank reconciliation UI / inter-account transfers may remain thin or deferred past P9 if AP proof does not need them.

| Table | Important columns |
|-------|-------------------|
| `chart_of_accounts` | code, name, account_type, parent_id, `control_role` nullable UNIQUE when set (§5.6.1) |
| `account_role_mappings` | role UNIQUE, chart_account_id, mapping_version, approved_at, approved_by. `bank` is resolved from the financial account, not from this table |
| `financial_accounts` | chart_account_id, branch_id nullable, account_name |
| `journal_entries` | reference, date, description, status, source_type, source_id, posting_purpose, mapping_version; UNIQUE `(source_type, source_id, posting_purpose)` |
| `journal_entry_lines` | journal_entry_id, account_id, account_role, debit, credit, `supplier_id` nullable, `branch_id` nullable |

**Why columns on the line, not a separate dimension table.** Phase 2 needs only supplier and branch reconciliation. A general analytic-dimension framework is out of scope. Nullable columns on `journal_entry_lines` keep each control line self-describing and avoid a second join that could double-count.

**Dimension rules:**

| Rule | Enforcement |
|------|-------------|
| Copied from the source, never from free client input | Poster reads supplier/branch from the source document (purchase, recognition creditor, opening, payment, financial account) |
| `ap_control`, `grni`, `supplier_advances` | `supplier_id` NOT NULL and equal to the source supplier/creditor |
| Any other role | `supplier_id` NULL |
| Purchase-linked sources (receipt, invoice recognition, return, landed recognition/posting/reversal/credit note) | `branch_id` = purchase `branch_id` on every line |
| Openings | `branch_id` NULL (company-wide cutover) |
| Payments | Advance line: supplier set, `branch_id` = payment `settlement_branch_id`. Bank line: `branch_id` = financial account `branch_id` (NULL if company-wide). Earlier NULL-branch advance wording is superseded |
| Allocations / unallocations | Supplier set on AP and advance lines; `branch_id` = the allocation's stored settlement branch. Unallocation copies the original allocation branch |
| Missing or mismatched dimension | Posting transaction fails; no journal and no GL-state flip |
| Cross-table role checks | Application validation plus a constraint trigger. A plain CHECK cannot read `chart_of_accounts` or the source row |

**Reconciliation aggregations (no double counting):**

- Per supplier and balance type: sub-ledger `ap` / `grni` / `advance` for S = Σ lines whose `account_role` is the matching control role and `supplier_id = S`. Summing those supplier totals equals the company control account. Do not also add the company total on top of the supplier totals.
- Per branch: same aggregation restricted to `branch_id = B`, including payment and allocation movements attributed to that branch. NULL-branch opening lines are excluded from every branch total and included in the company total exactly once. A null-branch payment or allocation is not a valid Phase 2 state and is not treated as branch-reconciled.
- Unposted domain rows remain outside GL totals until posted (§5.6 rule 6).
- A supplier balance is compared only with GL lines tagged to that supplier.

### 9.5 Support

- `app/Support/Money` — decimal money (reject floats)  
- `app/Support/Accounting` — journal-draft DTO, account roles, `GeneralLedgerPoster` and financial-account lookup contracts (introduced and bound in P7, §3 / §5.6)

---

## 10. Authorization and branch isolation

| Resource | Scoping |
|----------|---------|
| Suppliers | Company-wide (`$isScopedToTenant = false`) + policies |
| Purchases / receipts / returns | Branch-scoped; BranchContext operate for mutations |
| Supplier payments | Financial-account + Accounting rules |
| Catalog pickers | Company-wide (unchanged) |

**Permissions (illustrative — seed in gates):**

- Shield CRUD: `Supplier`, `Purchase`, `PurchaseReturn`, …  
- Custom: `purchasing.confirm`, `purchasing.receive`, `purchasing.recognize-invoice`, `purchasing.view-costs`, `purchasing.override-landed-cost`, `purchasing.post-return`, `purchasing.record-landed-credit-note`, `purchasing.close`, `suppliers.post-opening-balance`  
- Accounting: `accounting.post`, `accounting.reverse` (P7+)  

**Cost protection:** `purchasing.view-costs` on any exposure of unit/landed/serial acquisition cost (Purchasing **and** Inventory read models).

---

## 11. Implementation gates

### Gate P0 — Technical blueprint (this document)

| | |
|--|--|
| **Scope** | PHASE-2-PLAN + SRS/memory consistency; decision register; P0 remediation |
| **Exclusions** | All application code, migrations, packages |
| **Deps** | Discovery §Q approvals |
| **Acceptance** | Docs reviewed; owner authorizes P1. Blueprint also requires: P1–P6 records can be specified with semantic roles and without CoA account rows (§5.6.1); blocked U14/U17 roles cannot be posted through a placeholder mapping; journal lines carry supplier and branch dimensions as specified in §9.4; supplier payments have one mandatory settlement branch and same-branch allocation only (§5.5); MASTER-SRS Accounting schema matches §9.4 |

**Status:** P0.6 review round 2 remediated blueprint with U16 Option A, the final consistency review, and the ChatGPT QA Phase 0 account-role, dimension, and settlement-branch remediation incorporated — awaiting owner review; **not approved**. **Gate P1 is not started and not authorized** until explicit owner approval.

---

### Gate P1 — Suppliers module scaffold + schema

| | |
|--|--|
| **Scope** | `Modules\Suppliers`; `suppliers`, `supplier_opening_balances`, `supplier_ledger_entries` per §9.1.1 (reference columns to later tables are created nullable now; their FK constraints are added in the gate that creates the referenced table); architecture Pest; factories |
| **Exclusions** | Purchasing; payments; Accounting; Filament optional |
| **Deps** | P0 approved + explicit implement auth |
| **Acceptance** | Migrations on testing DB; Pest green; no Inventory behavior change |

---

### Gate P2 — Supplier foundation

| | |
|--|--|
| **Scope** | CRUD Actions; Filament; `RecordSupplierOpeningBalance` (sub-ledger only; credit side; debit side only after U10) |
| **Tests** | Authz; append-only; opening reference uniqueness; debit opening rejected while U10 is pending |
| **Deps** | P1; **U10** for debit openings only (restricted scope §2.3.1) |
| **Acceptance** | Openings create ledger rows with `posted_to_gl=false` |

---

### Gate P3 — Purchase documents (draft / confirm / cancel / close rules)

| | |
|--|--|
| **Scope** | Purchasing module; purchases/items; confirm ≠ stock; cancel rules §4.6; `ClosePurchase` with `purchase_closures` / `purchase_closure_lines` (§4.6.1; landed deferred disposition is added in P5); `purchasing.view-costs`; Inventory cost policy alignment start |
| **Exclusions** | Receiving; StockLedger; payments; Accounting |
| **Tests** | Confirm stock-neutral; cancel guards; close records cancelled qty once; duplicate / concurrent close writes nothing; cashier cannot view costs |
| **Deps** | P2 |
| **Acceptance** | Confirmed purchase has zero stock impact |

---

### Gate P4 — Goods receiving + Inventory contract

| | |
|--|--|
| **Scope** | Receipts; §4.5 atomicity/idempotency; additive movement types; bulk + serial; status rollup; receipt layer valuation; `grni` sub-ledger credit (`posted_to_gl=false`). **D1/D2 (2026-12-26):** receipt also writes bulk MWAC inbound value and requires purchase-line cost; serialized cost remains specific identification. Design: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §1. |
| **Exclusions** | GL journals and any Accounting module dependency (§5.6) |
| **Tests** | Partial/complete; over-receive reject; receive after close rejected; IMEI; §12 commercial valuation (V1–V4) and idempotency matrices; Inventory regression; bulk MWAC inbound blend per branch/variant |
| **Deps** | P3; before P4 **implementation**: recommended valuation storage C-B0, deterministic arithmetic including C-B1 confirmation and C-B2 invariant, exact-arithmetic/overflow rules, C-B3 cutover or reject-until-valued, C-B4 global lock order and `valuation_seq` integrity, and provenance-lot creation/consumption including non-landed opening/adjustment lots (design §1.6 / §1.8). P0 still not approved. |
| **Acceptance** | Only receive mutates stock; each receipt commits stock + layers + `grni` credit atomically; no journal rows exist |

---

### Gate P5 — Landed costs

| | |
|--|--|
| **Scope** | Expenses; §6.1 algorithm + residual; overrides (incl. zero-weight rule); `purchase_expense_payable_recognitions` (U16 Option A); postings (incl. excluded / deferred disposition, and deferred disposition inside `ClosePurchase` / finalize-after-close), posting-layer links, per-serial rows; apply to serials + bulk receipt layers. Records store semantic roles (§5.6.1), not CoA account IDs. `paid_expense` postings require the U13 role choice. **D5 (2026-12-26):** basic landed costs are in beta; D5 does **not** approve U13/U14/U17 restricted paths. Landed capitalization follows current disposition of received quantity, not receiving-branch on-hand alone: [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4.5. C-B5 is recommended technical design, not owner-approved. Consumed-portion P&L treatment is **C-B9** (owner decision). |
| **Tests** | §12 landed allocation, landed recognition / clearing, and closure matrices; partial-receive finalize; sold serial unchanged (U4) |
| **Deps** | P4; U16 resolved (**Option A approved 2026-12-19**); **U14** (pending) and **U17** (pending). Full scope needs both. A restricted scope (no excluded/deferred dispositions; `accrued_clearing` disabled) may start **only with explicit owner authorization** (§2.3.1). **U13** must be chosen before a `paid_expense` posting can freeze `credit_role` (§5.6.1); this dependency is flagged and is not an approval of either freight treatment. Before P5 implementation: design §4.5 disposition treatment, supported funding-source scope, C-L1 if a closed category list is required, and C-B9 / U4 or the §4.6 whole-transaction rejection rule |
| **Acceptance** | Allocation matches documented math |

---

### Gate P6 — Supplier returns

| | |
|--|--|
| **Scope** | Returns with **receipt_item** (+ serial) traceability; StockLedger `purchase_return`; GRNI → AP → advance waterfall recorded in `purchase_return_commercial_allocations` (§7.2); landed reversal + clearing disposition; `purchase_expense_credit_notes` (in-return and standalone) |
| **Tests** | Cannot return > returnable; wrong receipt rejected; §12 commercial return, landed reversal, credit-note, and idempotency matrices |
| **Deps** | P4 (P5 if landed already applied); **U14** for clearing/liability-funded landed reversals and return-linked credit notes; **U18** for `price_adjustment` credit notes (restricted scopes §2.3.1); **C-B6** before bulk supplier-return carrying-value vs commercial-layer GL reconciliation (design §1.7). Commercial waterfall remains PHASE-2 §7.2 |
| **Acceptance** | Stock + sub-ledger consistent |

---

### Gate P7 — Thin Accounting + GRNI/AP + cutover

| | |
|--|--|
| **Scope** | Accounting module; CoA and `account_role_mappings` (after U5 and related mapping decisions); financial accounts; `app/Support/Accounting` contracts + `GeneralLedgerPoster` implementation (§5.6 / §5.6.1); posting/reverse; live posting for all financial Actions; idempotent back-post of P2–P6 rows (journals only, from stored roles); journal-line supplier/branch dimensions (§9.4); `RecognizeSupplierInvoice` with `purchase_invoice_recognitions` (§5.2); opening GL cutover §8; **accounting periods and closed-period posting protection** (D4; policy choices in [`BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §3 remain unresolved) |
| **Exclusions** | Re-creating or altering receipts, stock movements, layers, postings, or sub-ledger rows |
| **Tests** | Debit=credit; immutability; one journal per posting key under retries and concurrent back-post; role resolution and mapping freeze; journal-line dimensions; sub-ledger↔GRNI/AP/advance/clearing controls; unposted-difference report reaches 0; recognition cap and idempotency (§12) |
| **Deps** | P2–P6 domain data paths; U5 (and U9/U11/U13 account mapping). P7 refuses to seed or post until the mappings required by the journals being posted are owner-approved |
| **Acceptance** | §5.2–5.3, §5.6, §5.6.1, §8, and §9.4 satisfied |

---

### Gate P8 — Payments, advances, allocations

| | |
|--|--|
| **Scope** | Payments with mandatory `settlement_branch_id`; §5.5 advances owned by that branch; `supplier_payment_allocations` to same-branch commercial purchases and landed recognitions; opening-AP allocation only after U20; outstanding AP |
| **Tests** | Unallocated advance remains on the settlement branch; §12 allocation integrity and settlement-branch matrices; GL path |
| **Deps** | P7; **U20** for opening-AP allocation only (restricted scope §2.3.1) |
| **Acceptance** | End-to-end purchase + invoice recognize + pay; cross-branch allocation rejected |

---

### Gate P9 — Reports + Phase 2 closeout

| | |
|--|--|
| **Scope** | AP aging; supplier statement (incl. advances); purchase register; inventory **cost-basis** (serial + bulk layers); U6 decision; memory bank |
| **Deps** | P8 |
| **Acceptance** | Pint, Larastan, Pest; no Gate 1–5 regressions; §5.8 checklist green for POS readiness sign-off |

---

## 12. Acceptance test strategy

| Category | Examples |
|----------|----------|
| Feature | Confirm ≠ stock; partial receive; invoice recognize partial GRNI clear; return to receipt; advance then allocate |
| Authorization | Costs; receive; recognize-invoice; opening balance; manual landed override; unallocate |
| Concurrency | Parallel receive; idempotent retry; concurrent returns; concurrent allocations |
| Accounting | Debit=credit; sub-ledger = controls; cutover |
| Valuation | Commercial cumulative valuation; landed rounding residual; bulk layer remaining qty |
| Inventory regression | Opening/adjust/transfer/Ledger suites |
| Architecture | Module edges per §3 (Inventory ↛ Purchasing; Suppliers ↛ Purchasing / Accounting; Purchasing ↛ Accounting internals; Accounting ↛ Purchasing / Suppliers) |

PostgreSQL `stockmanager_testing` only; no `migrate:fresh` on app DB. Concurrency tests use separate database connections (real parallel transactions), following the existing `tests/Concurrency` pattern.

### 12.1 Remediation coverage matrix (mandatory before the owning gate closes)

**Receive accounting (P4/P7)**

| Scenario | Expected |
|----------|----------|
| Receive before any invoice recognition (P4) | `grni` credit sub-ledger row only (`posted_to_gl=false`); no `ap` row; no journal row |
| Receive after go-live (P7) | One journal Dr Inventory / Cr GRNI per receipt, in the receive transaction; GL state set on receipt and its `grni` row |
| Receive after partial invoice recognition | Still Dr Inventory / Cr GRNI only; `commercial_ap_open` unchanged by receive |
| Back-post of P4 receipts (P7) | One journal per receipt; re-run and concurrent runs create none extra (posting-key UNIQUE); no receipt / stock / layer / ledger row created or changed |
| Unposted reconciliation before back-post | Sub-ledger − GL = Σ unposted rows per control and supplier; 0 after back-post |

**Account-role lifecycle (P0 blueprint / P5–P7)**

| Scenario | Expected |
|----------|----------|
| P4 receipt / P5 posting / P6 reversal created before CoA exists | Source rows stored with semantic roles only; no `chart_of_accounts` FK required; `posted_to_gl=false` |
| P7 seed or post while a required mapping is missing or unapproved | Refused; no placeholder account |
| Unresolved or owner-blocked role (`landed_cost_variance` while U14 pending; `accrued_landed_clearing` while U17 pending) | Operation rejected; no journal |
| `paid_expense` posting while U13 role choice is pending | Rejected; neither freight role is invented |
| Back-post of a P5/P6 row | Roles resolved deterministically; one journal per posting key; source roles and amounts unchanged |
| Re-run or concurrent back-post | No duplicate journal; source rows unchanged |
| Posted journal | Lines retain the `account_id` used at posting time and the `mapping_version` |
| Mapping changed after a journal exists | Existing journal unchanged; a later reversal of that source uses the frozen original journal account IDs, not the new mapping |
| Restricted U14/U17 paths | Remain rejected until approved |

**Journal-line dimensions (P7 live post and P2–P6 back-post)**

| Scenario | Expected |
|----------|----------|
| AP, GRNI, and supplier-advance control lines | Each carries the correct `supplier_id` |
| Receipt, return, landed posting, invoice recognition | Every line carries the purchase `branch_id` |
| Credit / debit opening | `branch_id` NULL; supplier set on the AP or advance line |
| Payment | Advance line: supplier set, branch = `settlement_branch_id`; bank line branch = financial account branch (NULL if the account is company-wide) |
| Missing or mismatched supplier/branch | Posting fails atomically; no journal; source remains unposted |
| Per-supplier reconciliation | Sub-ledger `ap` / `grni` / `advance` equals GL lines with the same role and `supplier_id` |
| Per-branch reconciliation | Branch totals use lines with that `branch_id`; NULL-branch lines excluded from branch totals |
| Company control total | Equals the sum of supplier-dimensioned balances; each line counted once |
| Live post vs back-post | Identical role and dimension semantics |
| Retry or concurrent back-post | Dimensions preserved; no duplicate journal |

**Settlement-branch payments and allocations (P8; GL from P7)**

| Scenario | Expected |
|----------|----------|
| Payment missing `settlement_branch_id` | Rejected |
| Branch-specific financial account whose branch equals `settlement_branch_id` | Accepted |
| Company-wide financial account paying the selected settlement branch | Accepted |
| Branch-specific financial account whose branch differs from `settlement_branch_id` | Rejected atomically; no payment, ledger row, or journal |
| Unallocated payment | Advance sub-ledger and GL line use `settlement_branch_id`, not NULL |
| Same-branch commercial or landed allocation | Succeeds; AP and advance lines carry that branch |
| Allocation to a payable of another branch | Rejected atomically; no allocation row, ledger row, or journal |
| Opening-AP allocation while U20 is pending | Rejected; opening remains null-branch |
| Unallocation | Reverses the original allocation using the original stored branch |
| Branch supplier reconciliation | Includes that branch's payment and allocation movements and matches GL for the same supplier, balance type, and branch |
| Null-branch openings | Remain null-branch and are included exactly once in company totals |
| Live post and back-post | Identical settlement-branch semantics |
| Concurrent payment/allocation | Same payment → target lock order; branch check cannot be bypassed |

**Commercial invoice recognition (P7)**

| Scenario | Expected |
|----------|----------|
| Receive 100, recognize 60, recognize 40 | Two recognition rows; `grni_balance` 0; `commercial_ap_open` 100 |
| Recognize 70 when open GRNI = 60 | Rejected in full (`InvoiceRecognitionExceedsOpenGrni`); no rows |
| Partial receipt 40 of 100 ordered, recognize 50 | Rejected; 40 allowed |
| Receive 100, recognize 100, return 30 (GRNI 0 at return → AP path), receive 50, recognize 50 | Accepted (open GRNI = 50; commercial AP open 70 → 120) |
| Receive 150, recognize 100, return 30 (GRNI 50 at return → GRNI path), recognize 50 | Rejected in full (open GRNI = 20); recognize 20 accepted → GRNI 0, commercial AP open 120 |
| Receive 150, recognize 40, recognize 30, return 50, recognize 30 | Return portions GRNI 50 / AP 0 / advance 0; after: GRNI 30, AP 70; final recognition accepted → GRNI 0, AP 100 = 150 − 50 |
| Receive 40 of 100 ordered, recognize 40, receive 60, return 20, recognize 60 | Return: GRNI 20 (GRNI 60 at return); recognize 60 rejected (open 40); 40 accepted → AP 80 = 100 − 20 |
| Same key, same payload / different payload | Stored recognition returned / conflict |
| Two concurrent recognitions of 60 with open GRNI 100 | One succeeds; the other is rejected after the lock (open GRNI 40) |
| Reconciliation | `commercial_received = invoice_recognized + grni_return_credit + grni_balance`; sub-ledger `grni` / commercial `ap` per purchase match the derived fields |

**Commercial return allocation against recognized / unrecognized balances (P6 sub-ledger; recognition cases from P7; payment cases from P8; GL from P7) — §7.2**

| Scenario (Rs.) | Expected |
|----------------|----------|
| Uninvoiced: receive 100, return 100 | Allocation row 100 / 0 / 0; one `grni` debit 100; GRNI 0 |
| Partially recognized: receive 150, recognize 100, return 30 | Allocation 30 / 0 / 0 with snapshots G 50, A 100; GRNI 20; commercial AP open unchanged at 100; no `ap` row from the return |
| Return larger than open GRNI: receive 150, recognize 100, return 70 | Allocation 50 / 20 / 0; `grni` debit 50 + commercial `ap` debit 20; GRNI 0, AP 80 |
| Fully recognized, unpaid: receive 100, recognize 100, return 30 | Allocation 0 / 30 / 0; AP 70 |
| Fully recognized, partially paid: receive 100, recognize 100, allocate 80, return 30 | Allocation 0 / 20 / 10; AP 0; `advance` debit 10 |
| Fully recognized and paid: receive 100, recognize 100, allocate 100, return 30 | Allocation 0 / 0 / 30; supplier advance +30 |
| No targeted mode | Request attempting to direct a return to AP while GRNI is open is rejected as invalid input (unknown field, §4.5.1); allocation always follows §7.2 (U19 not adopted) |
| Concurrency: return and recognition submitted together on one purchase (GRNI 50, return 30, recognize 50) | Serialized by the purchase lock. Return first → recognition rejected (open 20). Recognition first → return allocates 0 / 30 / 0. Either way GRNI ≥ 0 and AP ≥ 0 |
| Concurrency: return and commercial payment allocation together | Serialized by the purchase lock; the return's `commercial_ap_open_before_cents` equals AP after any committed allocation |
| Database CHECKs | Insert with portions not summing to the return, or not matching `LEAST(...)` of the snapshots, fails; UPDATE / DELETE of an allocation row fails; a return committed without an allocation row fails at commit (deferred trigger) |
| Idempotent replay after balances moved | Replay returns the original allocation row unchanged, even after later recognitions or payments |
| Sub-ledger = allocation | Per return: `grni` / commercial `ap` / `advance` rows equal the three portions; purchase return-credit caches equal Σ portions |
| GL = allocation (P7 live and back-post) | Return journal lines Dr GRNI / Dr AP / Dr Supplier advances equal the stored portions; a P6-era return back-posted after later recognitions still uses its stored split; GL GRNI tagged to the purchase = `grni_balance` |
| Invariant sweep | `grni + ap + advance portions = commercial_return_cents` per return; `commercial_received = invoice_recognized + grni_return_credit + grni_balance` per purchase |

**Purchase closure (P3/P5)**

| Scenario | Expected |
|----------|----------|
| Close with outstanding qty | One closure + closure lines with cancelled qty; `open_to_receive = 0`; later receive rejected |
| Duplicate or concurrent close | Second writes nothing; returns `PurchaseAlreadyClosed` with the stored closure |
| Close with finalized expense lines holding deferred cents (any funding source) | One `deferred_disposition` per line; Dr Variance / Cr funding account (no JE for `closed_period_variance`); deferred 0; second disposition impossible (partial UNIQUE) |
| Expense finalized after close | Deferred bucket disposed in the finalize transaction; `deferred_remaining = 0` at commit |
| U14 pending (restricted scope) | Close rejected while any finalized line has deferred cents |

**Commercial valuation (P4/P6)**

| Scenario | Expected |
|----------|----------|
| V1: 1.000 in one receipt vs 0.500 + 0.500 at 1 cent | Both total 1 cent; second split layer is zero-value |
| V2: 1.250 + 0.333 + 2.417 at 333 cents | 416 + 111 + 805 = 1,332 = single-receipt value |
| V4: half-cent boundary (0.500 + 0.500 at 3 cents) | 2 + 1 = 3 = single-receipt value |
| Serialized receipt of n units | Each serial = `unit_cost_cents`; no rounding |
| V3: partial return then final return on one layer | 333 then 472; Σ = 805 = layer original |
| Return from a zero-value layer | `commercial_return = 0`; stock still moves |
| Rounding consequence (V1 B): return 0.500 from the 0-cent layer vs from the 1-cent layer | Releases 0 vs 1 cent respectively (cent-based policy, §7.1); line totals still conserved after both layers are fully returned |
| Line invariant after any sequence | `booked_i = roundHalfUp(unit_cost × R_gross / 1000)`; Σ layer originals = `booked_i` |

**Landed allocation (P5)**

| Scenario | Expected |
|----------|----------|
| All lines zero value, no override | Finalize rejected (`LandedCostAllocationRequiresManualOverride`) |
| All lines zero value, valid override | Accepted; override audit row; shares stored |
| Override Σ ≠ E, negative share, or missing permission | Rejected |
| Mixed zero / non-zero lines, no override | Proportional; zero-value lines get 0 |
| Tie on remainders at each level | Winner follows §6.1 stable order (line id; lifecycle order; receipt item id; serial id) |
| Repeated computation / retry | Identical shares |

**Landed payable recognition and clearing — U16 Option A (P5/P6/P7)**

| Scenario | Expected |
|----------|----------|
| Finalize `supplier_ap` expense E = 10,000 (inventory 6,000 / excluded 2,000 / deferred 2,000) | One recognition R = 10,000; Dr Clearing 10,000 / Cr AP 10,000; Dr Inventory 6,000 / Cr Clearing 6,000; Dr Variance 2,000 / Cr Clearing 2,000; clearing = 2,000; creditor `landed_ap_open(R)` = 10,000 |
| Later receipt consumes deferred 2,000 | Dr Inventory 2,000 / Cr Clearing 2,000; **no** AP row; `landed_ap_open(R)` unchanged; clearing = 0 |
| Same-supplier vs different-supplier creditor | AP credited to R's creditor only; purchase supplier's commercial AP unchanged |
| Second finalize / concurrent finalize of the same expense | No second recognition (UNIQUE `purchase_expense_id` + ledger partial unique index); expense lock serializes |
| UPDATE / DELETE of a recognition | Not possible through Actions; corrections only via credit note / new expense / AP reclass document |
| `ClosePurchase` with deferred 2,000 remaining (`supplier_ap`) | `deferred_disposition`: Dr Variance 2,000 / Cr Clearing 2,000; deferred = 0; AP unchanged |
| Clearing reconciliation after any sequence | GL Landed Cost Clearing = Σ open `deferred_remaining` of `supplier_ap` expenses; per-expense clearing formula (§6.2) holds |
| Paid-freight expenses | No recognition row; capitalize-time behavior (§6.2 row 1) |
| Accrued expense while U17 pending | Rejected at expense creation |

**Landed supplier credit notes (P6) — §6.2 case matrix**

| Scenario | Expected |
|----------|----------|
| Case 1 `return_in_transaction`, R unpaid, 5,000 | Dr AP 5,000 / Cr Clearing 5,000 alongside Dr Clearing 5,000 / Cr Inventory 5,000; clearing unchanged; `credit_note_covered_cents` = 5,000 |
| In-return note above the return's R-sourced slices | Rejected (cap) |
| Case 1b `return_subsequent` after variance disposition | Dr AP / Cr Variance; capped at that return's remaining `disposition_cents` for R |
| Case 2/5 `price_adjustment` while U18 pending | Rejected |
| Case 4: open 3,000, note 5,000 | `ap_cents` 3,000, `advance_cents` 2,000 |
| Case 5: R fully paid, note 2,000 (after U18) | `ap_cents` 0, `advance_cents` 2,000 |
| Σ notes on R would exceed `R.amount` | Rejected |
| Case 6: note naming a creditor or expense other than R's | Rejected by composite FK; purchase supplier unaffected |
| Return-kind note without `purchase_return_id`, or return of another purchase | Rejected (CHECK / application check) |
| Standalone note: same key same payload / different payload | Stored note / conflict |
| Clearing after any credit note | `Landed Cost Clearing = Σ open deferred` unchanged |

**Landed reversals (P6)**

| Scenario | Expected |
|----------|----------|
| One posting funding layers X and Y; full return of X | Only X's link reversed; Y's link remaining unchanged |
| Two postings (FIFO) on one layer; partial return smaller than oldest link | Only the oldest link consumed |
| Partial return larger than oldest link remaining | Oldest exhausted first, remainder from next link |
| Multiple partial returns, then final return | Σ reversals per link ≤ link amount; layer remaining reaches 0 exactly |
| Serialized return of specific devices | Released = those serials' remaining per-serial cents; `serial_units.cost` consistent |
| Two concurrent returns on the same layer | Serialized by layer lock; no over-reversal; second sees first's reversals |
| Posting-level limit | Σ reversals of a posting ≤ `amount_cents` across all its links |
| Attempt to link/reverse an `excluded_disposition` or `deferred_disposition` posting | Rejected by composite FK (no links possible) |
| Duplicate slice for same return line and link | Rejected by partial unique index |
| `supplier_ap` slice, R unpaid / partly paid / fully paid, no credit note | Dr Clearing / Cr Inventory + Dr Variance / Cr Clearing; **no** supplier ledger row; `landed_ap_open(R)` unchanged in all three cases |
| `supplier_ap` slice with in-return credit note (L2b, L3) | Credit note covers clearing residual (`credit_note_covered_cents`); AP debit capped at `landed_ap_open(R)`, excess → advance; variance only for uncovered part |
| `paid_expense` slice (Freight expense) | Dr Freight expense / Cr Inventory; no disposition, no supplier ledger, no Bank |
| `accrued_clearing` slice | Dr Accrued clearing / Cr Inventory + Dr Variance / Cr Accrued clearing; accrual balance unchanged |
| Clearing after any return | Unchanged (= Σ open deferred) |
| Source account unusable (non-control) | U11 variance used; `account_substitution_reason` recorded; `source_*` snapshot unchanged. Landed Cost Clearing never substituted |

**Idempotency (P4/P6; same rows apply to `RecognizeSupplierInvoice` and standalone credit notes)**

| Scenario | Expected |
|----------|----------|
| Same key, same payload | Original result returned; no new rows of any kind |
| Same key, different payload | Conflict |
| Same key, same payload after purchase closed / quantities exhausted | Original result returned (no mutable validation) |
| Concurrent same-key, same payload (two connections) | Exactly one receipt/return, one set of StockLedger movements, ledger rows and journals; loser returns the winner's result |
| Concurrent same-key, different payloads | One succeeds; the other gets conflict |
| Winner rolls back after claim | Loser's claim then succeeds and it processes normally |
| Concurrent same-key requests against **different purchases** (no shared purchase lock) | The UNIQUE `idempotency_key` decides: the second `INSERT … ON CONFLICT DO NOTHING` waits for the first transaction; if the first commits, the second gets no `RETURNING` row, rolls back (nothing written for its purchase), and on the replay path its `payload_hash` (which includes `purchase_id`) differs → **conflict**. It never returns or exposes the other purchase's receipt/return; if the stored branch is inaccessible the response is the same conflict. If the first rolls back, the second's claim succeeds and it processes its own purchase normally |
| Unexpected SQLSTATE `23505` on the idempotency constraint (code path without `ON CONFLICT`) | The transaction (or the savepoint opened just before the insert) is rolled back **first**; no query runs inside the aborted transaction. Only then is the stored row read in a new statement, followed by the normal replay path: same canonical payload → stored result; different payload or inaccessible branch → conflict. No partial rows remain from the failed attempt |
| Same purchase, same key, concurrent (purchase lock path) | Second blocks on `purchases … FOR UPDATE`, re-checks the key after the winner commits, rolls back, replays (existing coverage retained) |
| Return with `landed_credit_notes[]`: same key, different credit-note amount | Conflict (amount is part of the canonical payload) |
| Equivalent requests (line order, `"1.5"` vs `"1.500"`, missing optional vs `null`) | Identical `payload_hash` |
| More than 3 quantity decimals, duplicate lines, duplicate serials, unknown fields | Rejected before key lookup |
| Replay by a user without access to the stored branch | Conflict, stored document not exposed |
| Replay after a canonicalization version bump | Compared with the stored version's rules |

**Supplier ledger, allocations, openings (P2/P7/P8)**

| Scenario | Expected |
|----------|----------|
| `supplier_ap_balance(S)` | = commercial + Σ `landed_ap_open(R)` (full recognitions − allocations − credit-note AP portions) + opening AP for S; advances excluded; each component separately reportable by `payable_kind` |
| Allocation targeting a capitalization posting | Impossible (no FK column); only `landed_expense_payable` → recognition R |
| Allocation to R after a return of its capitalized goods (no credit note) | Allowed up to `landed_ap_open(R)` (unchanged by the return) |
| Concurrent allocation and credit note on the same R | Serialized by the R row lock; combined total never exceeds R amount (excess of a credit note goes to advance) |
| Company reconciliation | Σ_S per-supplier balances = GL control per `balance_type` |
| Allocation to commercial or landed target of the same settlement branch | Correct `payable_kind` debit; open amount decreases; lines carry that branch |
| Allocation to opening AP while U20 is pending | Rejected |
| Allocation with mismatched supplier (payment vs target) | Rejected by composite FK |
| Allocation above target open amount or above payment unallocated | Rejected |
| Two concurrent allocations exhausting the same payable | Second rejected after lock (payment → target order) |
| Unallocate | Appends row; restores open amount; original allocation untouched |
| Ledger row with zero or both debit/credit, or AP row without `payable_kind` | Rejected by CHECK |
| Any UPDATE of amounts/references on append-only tables | Not possible through Actions; only GL state transitions once |

---

## 13. Filament / tenancy matrix (Phase 2)

| Area | Scoping |
|------|---------|
| Suppliers | Unscoped tenant + policies |
| Purchases, receipts, returns | Branch tenant + BranchContext + policies |
| Accounting CoA | Company-wide |
| Financial accounts | Branch-aware as designed; a branch-specific account may fund only a payment whose `settlement_branch_id` equals that account's branch |
| Supplier payments | Settlement branch required; BranchContext operate on that branch |
| Inventory / Catalog | Unchanged except cost authorization |

---

## 14. Conflicts with Gate 1–5 and cross-doc reconciliation

| Item | Resolution |
|------|------------|
| Partial receipts forbidden for transfers | Unchanged; purchases may partial-receive |
| No purchase movement types | Additive in P4 |
| `purchase_item_id` unused | Wired in P4 |
| Inventory cost visible with view permission | Tighten with `purchasing.view-costs` in P3+ |
| Inbound via openings/adjustments | Remain valid; purchasing preferred — U6 |
| `DecimalString` vs `app/Support/Money` | New code uses Support Money; Inventory migrate optional |
| MASTER-SRS module dependency table listed `Purchasing → Accounting` without gate qualification and had no `Suppliers` / `Accounting` rows | Aligned to §3: Purchasing and Suppliers use only `app/Support/Accounting` contracts (bound from P7); Accounting depends on neither |
| MASTER-SRS module tree showed `app-modules/*/app/` | Aligned to the implemented InterNACHI `src/` layout (§2.2) |

### 14.1 Database engine reconciliation

| Source | Statement |
|--------|-----------|
| MASTER-SRS stack table | PostgreSQL only |
| Phase 0 IMPLEMENTATION-PLAN | PostgreSQL only; MySQL not supported; Pest on `stockmanager_testing` |
| This Phase 2 plan | PostgreSQL only |

**No conflict with foundation.** Any historical MySQL mentions in older drafts are obsolete. Phase 2 must not introduce MySQL-targeted migrations or SQLite test shortcuts.

---

## 15. Approval gate (P0 … P0.6)

**Planning artifact:** this file (2026-12-22 ChatGPT QA Phase 0 remediation, including the approved settlement-branch payment policy, on top of the 2026-12-20 consistency reviews, P0.6 round 2, and U16 Option A). Open owner decisions with gate impact: U10, U14, U17, U18, U20 (§2.3.1), plus U5/U9/U11/U13 for P7 CoA and role mapping. U13 must also be chosen before a `paid_expense` posting can freeze its credit role (§5.6.1); that choice is not made here. U19 (optional change to return targeting) is open but blocks no gate while the documented waterfall stands. U20 blocks only opening-AP allocation in P8.  
**Gate P1 is not started and is not authorized** until the project owner provides explicit approval after independent review of this document. Completing documentation remediation does **not** constitute P0 approval or implementation authorization.

Safeguards: no app DB reset; no weakening BranchContext; StockLedger remains sole stock writer; no Gate 1–5 Action behavior changes without separate defect-driven approval; ten §2.1 decisions unchanged.

---

## 16. POS readiness checklist (forward reference)

Before authorizing SRS sequence step 5 (POS/Sales), verify Phase 2 **§5.8** complete (P7–P8 accepted). Purchasing P9 reports are recommended but not a substitute for the posting engine.
