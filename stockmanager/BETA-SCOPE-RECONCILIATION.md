# Stock Manager — Beta Scope Reconciliation Report

**Date:** 2026-12-24  
**Subject:** Independent assessment of the proposed *Stock Manager — Beta Release Scope* (multi-branch business beta) against existing documentation and implementation.  
**Status:** Analysis only. The beta scope is **proposed, not approved**. This report does **not** approve Phase 2 Gate P0, does **not** authorize Gate P1, does **not** resolve any owner decision, and does **not** change any approved architecture decision or Master SRS requirement.

**2026-12-26 addendum:** The owner approved five beta decisions (costing D1, mandatory bulk cost D2, additive Inventory GL design D3, periods in beta D4, basic landed costs in beta D5). Those approvals do **not** approve the rest of the beta scope, P0, or P1. Technical design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). Sections below that describe B1/B2/B3/B11/B21 as fully undecided are historical to 2026-12-24; current status is in the design document §6.2. Unselected items (tax, CoA codes, Cash Flow, audit-trail scope, U10, U20, landed funding/accounts, etc.) remain unresolved.

**2026-12-27 addendum:** Design refined after independent review. D1–D5 remain the only 2026-12-26 approvals. C-B0/C-B1/C-B2/C-B4/C-B5/C-B7 and serialized/bulk sale COGS were reclassified as recommended technical choices or D1 consequences; they are **not** newly owner-approved. New owner decisions C-B9 (consumed landed cents) and C-B10 (compensation valuation) remain unresolved. P0 is not approved. P1 is not authorized.

**2026-12-27 concurrency clarification:** Lock order, provenance-lot conservation, `valuation_seq` integrity, P5 whole-transaction rejection while U4/C-B9 remain open, C-B10 feasibility, and C-B1 residual bounds were specified. No open decision was approved. P0 is not approved. P1 is not authorized.

**Labels used throughout**

| Label | Meaning |
|-------|---------|
| **[Existing]** | Present in committed code/tests or in an approved document today |
| **[Planned]** | Specified in `docs/PHASE-2-PLAN.md` (P0 blueprint, not yet approved) |
| **[Proposed]** | Stated in the beta scope document, not yet approved |
| **[Recommendation]** | This report's suggestion; requires owner approval before it has any effect |
| **[Owner decision]** | Must be decided by the owner; this report only describes impact |

---

## 1. Beta scope assessment

### 1.1 Summary

1. **About a quarter of the beta is built.** Company, branches, users, branch authorization, Catalog and Inventory (serialized IMEI + bulk, openings, adjustments, transfers) are implemented and verified: 171 Pest tests / 731 assertions pass on PostgreSQL (`stockmanager_testing`), run 2026-12-24.
2. **About a third is designed but not built.** Suppliers, purchasing, partial receiving, landed costs, supplier returns, a purchasing-scoped double-entry engine and supplier payments are specified in `docs/PHASE-2-PLAN.md` Gates P1–P9. That plan is still at P0 review; P1 is not authorized.
3. **The remaining ~40% has no technical design at all.** POS, sales, cost of goods sold, customers and receivables, sales returns, cash registers, expenses, financial statements, period closing and reconciliations exist only as Master SRS outlines (SRS §3, §11, §12).
4. **The beta is broadly consistent with approved architecture.** No approved decision has to change. Three items, though, need owner attention before the scope is approved:
   - **Inventory costing method is undecided.** Bulk stock has no cost layers, and `unit_cost` is optional on bulk openings, adjustments and movements. Without a decided method, "inventory valuation reconciles with accounting" and cost of goods sold cannot be delivered.
   - **Existing Stage 1B inventory flows never post to the general ledger.** Openings, adjustments and transfers would need journal postings. That is a documented dependency on frozen Inventory, which beta scope §5 says needs separate approval.
   - **"No temporary accounting" (beta §3) vs "thin Accounting" (Phase 2 decision #1, Gate P7).** The P7 design is a real, permanent engine with a limited initial scope, so this is a wording conflict rather than a design conflict. It should still be reconciled explicitly.
5. **Landed costs are ambiguous in the beta.** The mandatory list (beta §2) does not name landed costs, yet the deferral list (beta §4) defers only "advanced landed-cost credit-note scenarios", which implies basic landed costs are in. Several open decisions (U4, U9, U11, U13, U14, U17, U18) apply only if landed costs are in.

### 1.2 Fit with existing governance

| Beta statement | Existing position | Fit |
|----------------|-------------------|-----|
| Single company, multiple branches, PKR | SRS §2; `company_settings.currency` default `PKR` | Consistent |
| Laravel modular monolith | SRS §2; IMPLEMENTATION-PLAN §4; four InterNACHI modules exist | Consistent |
| Full double-entry for supported transactions | SRS §2, §12 | Consistent; Phase 2 covers purchasing only |
| Posted transactions not deleted; reversal corrections | SRS §12; PHASE-2 §3 rule 4; `stock_movements` append-only trigger | Consistent |
| "Must not introduce a temporary or replaceable accounting implementation" | PHASE-2 §2.1 #1 "thin accounting integration boundary"; Gate P7 title "Thin Accounting" | **Wording conflict.** P7 is a permanent engine (CoA, role mappings, balanced journals, post/reverse, immutable). Recommend clarifying "thin" = initial scope, not replaceable |
| Purchasing → posting engine → POS ordering | PHASE-2 §5.8 / §16; SRS §15 note | Consistent |
| Inter-branch financial settlement deferred | PHASE-2 §2.4; U20 | Consistent |
| Advanced landed-cost credit notes deferred | U17/U18 restricted scopes (PHASE-2 §2.3.1) | Consistent |
| Customer installments, warranty claims, payroll, commissions, advanced analytics deferred | SRS modules 06/09/10/12 include them; SRS §15 places them in steps 6–10 | Acceptable as **beta** deferrals. They must stay in the Master SRS as post-beta scope, not be removed |
| NativePHP / offline deferred | SRS §2 "future phase"; SRS §15 step 10 | Consistent |
| "Existing accepted Catalog and Inventory functionality must be preserved" | PHASE-2 §3 rule 9 and §14; Stage 1B frozen | Consistent. Additive touch points already listed in PHASE-2 §3. Beta needs **more** of them (§7 risks R2/R3) |
| Unsupported operations rejected safely | PHASE-2 §2.3.1 restricted-scope pattern | Consistent |
| SRS §12 period closing / closed-period protection | Not mentioned in beta scope | **Gap.** Beta must state whether period close is in |
| SRS §3 module 01 "audit logs" | Not mentioned; Activitylog deferred (IMPLEMENTATION-PLAN §11, PHASE-1 §9) | **Gap.** Beta must state the audit-trail requirement |

---

## 2. Capability-by-capability gap matrix

Status keys: **Implemented & verified** (code + passing tests) · **Partial** · **Designed only** (PHASE-2-PLAN, not built) · **Not designed** (SRS outline only or nothing).  
"Essential" = essential for a credible complete multi-branch beta per this report's assessment.

### 2.1 Matrix

| # | Capability | Status | Existing evidence | Gaps | Missing decisions | Dependencies | Essential |
|---|-----------|--------|-------------------|------|-------------------|--------------|-----------|
| 1 | Company, branch, user management | **Implemented & verified** | `app-modules/core` (CompanySettings, ManageCompanySettings page); `app-modules/branches` (Create/Update/Deactivate/SyncUserBranches); `app/Filament/Resources/Users`; tests `CompanySettingsTest`, `BranchPolicyTest`, `BranchDeactivationTest`, `SyncUserBranchesTest`, `UpdateBranchImmutabilityTest`, `AssignUserBranchesCommandTest` | Audit log (SRS module 01) absent; first-admin bootstrap is a backlog item (`admin-user`) | Audit-trail requirement for beta (B13) | None | Yes (audit: owner decision) |
| 2 | Branch-level authorization and permissions | **Implemented & verified** for existing modules; must extend to every new module | `app/Support/BranchContext`, `SyncFilamentTenantToBranchContext`, tenancy `/admin/branch/{code}`, Shield + policies; tests `BranchContextTest` (8), `FilamentBranchTenancyTest` (9), `InventoryFilamentAuthorizationTest` (11), `OrganizationResourceAuthorizationTest` | Financial-account branch rules (planned PHASE-2 §5.5/§13); sales/cashier permissions (SRS §13 list) not seeded; cost protection on Inventory read models not yet gated by `purchasing.view-costs` (planned P3+) | Role matrix for Manager/Cashier finalized (SRS §13 marks some "Configurable"/"Limited") | Each new gate | Yes |
| 3 | Catalog: categories, brands, variants | **Implemented & verified** | `app-modules/catalog` (11 Actions, 6 models, SKU/barcode services); tests `CatalogCrudTest`, `CatalogAuthorizationTest`, `ProductPriceConstraintsTest` (8), `ProductVariantUniquenessTest`, `ProductTrackingTypeTest` | No tax class (U1); `product_prices` is company-wide (no branch pricing); `reference_cost` is explicitly not valuation (PHASE-1 §5.1) | Tax (U1/B4); branch-specific pricing yes/no (B8) | None | Yes |
| 4 | Serialized IMEI / serial inventory | **Partial** | `serial_units` + `serial_unit_identifiers` (global IMEI uniqueness across both slots); statuses `in_stock`/`in_transit`/`sold`/`adjusted_out` with CHECKs; `StockLedger::createSerializedUnitInStock/moveSerializedUnitOut/moveSerializedUnitInStock`; per-unit `cost` NOT NULL; tests `StockLedgerTest` (21), `InventorySchemaConstraintsTest` (15) | No sale path or `sale` movement type (movement CHECK allows only `opening, adjustment, transfer_out, transfer_in, compensation`); `purchase_item_id` unused (P4); **serial-number uniqueness deferred** (migration 200200 comment); no returned/defective/quarantine status for sales returns | Returned-device handling (B9); serial-number uniqueness timing (B19) | P4 (purchase intake), Sales gate (sale out), Sales returns | Yes |
| 5 | Bulk inventory tracking | **Partial** | `stock_balances.quantity` numeric(18,3), non-negative enforced, row locks, `DecimalString`; concurrency tests `StockLedgerConcurrencyTest` (5) | **No cost layers or average cost** for bulk; `unit_cost` nullable on bulk openings/adjustments/movements; transfers carry no cost. Bulk inventory cannot be valued today | **Inventory cost method (B1)**; mandatory cost on bulk inbound (B2) | B1 before Accounting/Sales | Yes |
| 6 | Stock receiving, adjustments, transfers | **Partial** | Openings (`RecordOpeningStock`, idempotent), adjustments (draft/post, approve permission, compensation), transfers (draft/dispatch/receive/reverse, `runAt`) — Gates 3–4; tests `OpeningStockTest` (13), `StockAdjustmentWorkflowTest` (12), `StockTransferWorkflowTest` (19), `StockTransferConcurrencyTest` (6), Filament tests | **Purchase receiving not built** (P4). None of these flows post to the GL; adjustments have no gain/loss account; transfers have no branch-attributed inventory journal | GL treatment of openings/adjustments/transfers (B3); U6 openings after go-live | P4; Accounting gate; documented Inventory dependency approval | Yes |
| 7 | Supplier management and balances | **Designed only** | PHASE-2 §8, §9.1, §9.1.1 (canonical `supplier_ledger_entries`), Gates P1–P2 | Everything | U10 (debit openings), U2 | P0 approval → P1 | Yes |
| 8 | Purchase documents and partial receiving | **Designed only** | PHASE-2 §4 (unified `purchases`, state machine, receipt batches, idempotency §4.5), Gates P3–P4 | Everything | U3 (default reject over-receipt exists), U15 (default exists), U1 tax on purchases | P2; additive Inventory movement types | Yes |
| 9 | Supplier payments and allocations | **Designed only** | PHASE-2 §5.5, §5.5.1 (settlement branch), Gate P8 | Everything | **U20** (opening-AP allocation), U12 (cash refund) | P7 (financial accounts, posting) | Yes |
| 10 | Traditional and IMEI-based POS | **Not designed** | SRS §3 module 05, §11 tables `sales`, `sale_items`, `sale_payments`, `cash_register_sessions` | Everything: sale document, scan-by-IMEI, StockLedger `sale` movement, concurrency (duplicate IMEI sale), idempotent completion | B1, B4, B5–B8, B10 | P7 posting engine, B1 costing, customers (credit sales), cash registers | Yes |
| 11 | Sales invoices, discounts, payment collection | **Not designed** | SRS §13 permissions `sales.discount`, `sales.override-price`; PIN override rule | Invoice numbering, discount rules, split payments, void/cancel after completion | B6, B7, B10, B16 | Capability 10 | Yes |
| 12 | Customer profiles, credit balances, payment history | **Not designed** | SRS §11 `customers`, `customer_payments`, `customer_ledger_entries`, `payment_allocations` | Customers module, AR sub-ledger ↔ AR control reconciliation, customer openings, advances | B5 (credit policy), B14 (customer openings), branch ownership of customer payments (mirror of U20 issue) | P7; sales | Yes |
| 13 | Purchase and sales returns | Purchase: **Designed only** (P6). Sales: **Not designed** | PHASE-2 §7 (receipt-level traceability, GRNI→AP→advance waterfall); SRS §11 `sales_returns`, `return_payments` | Sales return document, restock vs defective, revenue/COGS reversal, refund vs store credit | U14/U18/U19 (purchase); B9 (sales) | P4/P5 (purchase); sales gate (sales) | Yes (supported subset) |
| 14 | Basic branch expenses | **Not designed** | SRS §11 `expenses`, `expense_categories.chart_account_id`; SRS §13 "Manage expenses" | Everything | B12 (approval, funding source) | P7 (CoA, financial accounts) | Yes |
| 15 | Full double-entry accounting for beta transactions | **Designed only, purchasing scope** | PHASE-2 §5.6/§5.6.1 roles, §5.7, §9.4, Gate P7 (CoA, role mappings, journals, post/reverse, dimensions, back-post) | Not designed: revenue, COGS, AR, customer advances, cash-register over/short, expense, tax payable, inventory adjustment/transfer journals, opening equity, period close | U5, U9, U11, U13 (CoA); B1, B3, B4, B11, B15 | P0 approval; owner CoA approval | Yes |
| 16 | Financial accounts, cash registers, payment methods | Financial accounts: **Designed only** (P7). Cash registers / payment methods: **Not designed** | PHASE-2 §9.4 `financial_accounts` (branch nullable); SRS §11 `cash_register_sessions`, `inter_account_transfers` | Register sessions, open/close, variance, cash deposits register→bank, payment-method catalog | B7, B8, B20 (same-branch inter-account transfers) | P7 | Yes |
| 17 | Operational, inventory, supplier, customer reports | **Partial** (inventory read lists only) | Filament `StockBalanceResource`, `StockMovementResource`, `SerialUnitResource`; PHASE-2 Gate P9 (AP aging, supplier statement, purchase register, inventory cost-basis) | Customer reports, sales reports, branch performance, stock valuation (needs B1) | Report list for beta (B11) | Respective gates | Yes |
| 18 | Essential financial statements and reconciliations | **Not designed** beyond thin TB/GL in P7 | SRS §12 list of 10 reports; PHASE-2 §2.4 defers full statements | TB, GL, P&L, BS, (Cash flow?), AR/AP aging, inventory valuation ↔ GL, cash/bank reconciliation, branch profitability, period close | B11, B15 | All posting gates | Yes |

### 2.2 Focus areas requested

| Area | Finding |
|------|---------|
| **Purchasing and partial receiving** | Fully specified at high rigor (PHASE-2 §4–§5). Zero code. Additive Inventory touch points already listed (PHASE-2 §3: movement types `purchase`, `purchase_return`; `serial_units.purchase_item_id` FK). Ready to implement once P0 is approved. |
| **Serialized IMEI and bulk inventory** | Quantity tracking is solid and concurrency-tested. **Valuation is the gap.** Serial units carry an immutable per-unit `cost`, which suits specific identification. Bulk carries no cost basis; Phase 2 adds bulk *receipt layers* for purchased stock only (§4.4, §7.1), but no consumption method (FIFO vs average) is defined for sales. Opening/adjustment bulk stock may have no cost at all. |
| **Supplier balances and payments** | Specified: append-only sub-ledger with `ap`/`grni`/`advance` balance types, reconciliation to supplier-dimensioned control lines, branch-owned payments. U20 blocks paying **opening** AP — operationally significant for any pilot business that migrates opening supplier balances. |
| **Purchase returns** | Specified with receipt-level traceability and a fixed GRNI → AP → advance waterfall. Landed-cost return legs depend on U14/U18. |
| **Full double-entry accounting** | Engine architecture is sound and reusable for sales (role-based journal drafts, `GeneralLedgerPoster` contract, posting-key idempotency, dimensions). But its role vocabulary and CoA cover purchasing only. Sales, AR, COGS, expenses, inventory adjustments/transfers, tax, period close are unspecified. |
| **POS and sales** | Nothing designed. Needs a Phase 3 blueprint at the same rigor as PHASE-2 (idempotent completion, duplicate-IMEI concurrency, StockLedger `sale`/`sale_return` movement types as additive Inventory changes). |
| **Customer balances and payments** | Nothing designed. Should mirror the supplier sub-ledger pattern (append-only, reconciled to AR control by customer dimension). The branch-ownership question raised by U20 recurs for customer payments and must be decided for AR. |
| **Sales returns** | Nothing designed. Inventory has no status for returned-but-not-resellable devices; warranty claims are deferred but defective returns still need a safe stock state. |
| **Branch expenses** | Nothing designed. Small, but depends on CoA and financial accounts (P7). |
| **Financial and operational reports** | Only inventory list views exist. Statement generation must read posted journals only (beta §3). |

---

## 3. Recommended implementation priorities

**[Recommendation]** Ordered by real dependency, keeping all controls:

1. **Governance first (documents only).** Approve or amend the beta scope; approve PHASE-2 P0; issue a *Beta Decision Pack* covering the items that block the whole beta (§6.1). No code until the decisions that gate the next step are made.
2. **Costing and accounting model before any money-bearing code beyond P4.** Decide the inventory cost method (B1) and the accounting treatment of Stage 1B flows (B3). Then extend the P7 role vocabulary/CoA proposal to cover the whole beta (revenue, COGS, AR, expenses, tax, adjustments, opening equity), so U5 is approved **once** for the full beta rather than twice.
3. **Suppliers and purchasing operational core (P1–P4)** as already planned. This is the longest critical path that is ready to go.
4. **Purchase returns (P6, commercial leg)** and **landed costs (P5) in an owner-authorized restricted scope**, if landed costs are in the beta at all.
5. **Accounting engine (P7)** extended to beta-wide roles, plus **GL posting for openings/adjustments/transfers** as a separately approved additive Inventory dependency.
6. **Supplier payments (P8)** with same-branch allocation.
7. **Phase 3 blueprint** (sales, POS, customers, cash registers, sales returns, expenses, statements), written and reviewed **in parallel with steps 3–6** so Sales does not wait on paperwork.
8. **Customers + cash registers → POS/sales (cash) → credit sales + customer payments → sales returns → expenses.**
9. **Reports, statements, reconciliations, period close.**
10. **Hardening, data migration, pilot.**

**Why not build POS earlier:** SRS §15 and PHASE-2 §5.8 both require the posting engine before sales create financial transactions. The beta's own acceptance criteria (balanced journals, reconciled reports) make this a hard dependency. Building POS without the engine would produce exactly the "temporary accounting" the beta forbids.

**Optional acceleration requiring an owner decision (not recommended or rejected here):** PHASE-2 §2.1 decision #1 places Purchasing before full Accounting and relies on a P7 back-post of P2–P6 records. Moving the P7 engine core ahead of P4 would let receipts post live and remove most back-post work. It would also change the order set by an approved decision, so **only the owner** can choose it. The current plan remains valid without it.

---

## 4. Revised phase and gate sequence

**[Recommendation]** Gate names prefixed **B** are new proposals. Existing P-gates keep their approved scope unless a restricted scope is explicitly authorized.

| Order | Gate | Scope | Depends on | Owner decisions required before start |
|-------|------|-------|-----------|----------------------------------------|
| 0 | **B0 — Beta baseline (docs)** | Approve beta scope; reconcile SRS §15 + PHASE-2 with it; approve P0; Beta Decision Pack | — | Beta scope approval; P0 approval |
| 1 | **P1** Suppliers scaffold | As planned | B0 | Explicit P1 authorization |
| 2 | **P2** Supplier foundation | As planned; credit openings only unless U10 decided | P1 | U10 for debit openings only |
| 3 | **P3** Purchase documents | As planned | P2 | — |
| 4 | **P4** Goods receiving | As planned. **Recommended addition (needs approval):** receipt layers usable by the chosen cost method (B1) | P3 | B1 (so layers fit the method) |
| 5 | **P5** Landed costs (restricted) | Only if landed costs are in beta (B21). Restricted scope per §2.3.1 unless U14/U17 decided | P4 | B21; U13 for `paid_expense`; U4 rule under live sales |
| 6 | **P6** Supplier returns | Commercial waterfall; landed legs within restricted scope | P4 (P5) | U14/U18 only for their workflows |
| 7 | **B1-ACC — Beta accounting model (docs)** | Extend §5.6.1 role vocabulary and the U5 CoA proposal to revenue, COGS, AR, customer advances, cash over/short, expenses, tax payable, inventory adjustment gain/loss, opening equity; define period model | B0 | B1, B3, B4, B11, B15; U5 (with U9/U11/U13 if landed) |
| 8 | **P7** Accounting engine | As planned **plus** beta-wide roles from B1-ACC | P2–P6, B1-ACC | U5 (+U9/U11/U13) |
| 9 | **B2-INVGL** Inventory GL posting | Additive posting for openings, adjustments, transfers (branch-attributed); mandatory cost on bulk inbound going forward. **Documented dependency on frozen Stage 1B → separate approval** | P7 | B2, B3 |
| 10 | **P8** Supplier payments | As planned; opening-AP allocation rejected until U20 | P7 | U20 for opening AP only |
| 11 | **P9′** Purchasing reports | AP aging, supplier statement, purchase register; inventory valuation moves to B9 | P8 | U6 |
| — | **B3-BP — Phase 3 blueprint (docs, parallel with 1–11)** | Sales/POS, customers/AR, cash registers, payment methods, sales returns, expenses, statements, period close; same rigor as PHASE-2 (idempotency, concurrency, posting keys, reconciliation) | B0, B1-ACC | B5–B12, B14, B16, B20 |
| 12 | **S1** Customers + AR sub-ledger | Customers module, customer ledger, customer openings | P7, B3-BP | B5, B14 |
| 13 | **S2** Cash registers + payment methods | Sessions, open/close, variance, same-branch deposits | P7, B3-BP | B7, B8, B20 |
| 14 | **S3** POS / cash sales (IMEI + bulk) | Sale document; StockLedger `sale` movement (additive); COGS per B1; discounts; idempotent completion; duplicate-IMEI concurrency | S1, S2, B2-INVGL | B4, B6, B10, B16 |
| 15 | **S4** Credit sales + customer payments | AR posting; allocations; branch ownership of customer payments | S3 | B5 |
| 16 | **S5** Sales returns / refunds | `sale_return` movement (additive); restock vs quarantine; revenue/COGS reversal; refund or customer credit | S4 | B9 |
| 17 | **S6** Branch expenses | Expense categories → CoA; paid from register or bank | P7, S2 | B12 |
| 18 | **B9** Statements, reconciliation, period close | TB, GL, P&L, BS, AR/AP aging, inventory valuation ↔ GL, cash/bank reconciliation, branch profitability; period close | All posting gates | B11, B15 |
| 19 | **B10** Beta hardening + pilot | Full regression, concurrency, authorization sweep, migration/cutover runbook, backups, pilot deploy | B9 | U6, U20 (if opening AP migrated) |

**Parallelism (all governance-compatible):**

- B3-BP documentation can run alongside P1–P8 implementation.
- S6 (expenses) can run alongside S3–S5 once P7 and S2 exist.
- Reports for each domain can be built at the end of that domain's gates rather than all in B9.

---

## 5. Requirements that can be deferred until after beta

### 5.1 Phase 2 requirements: mandatory for beta vs safely deferrable

| Phase 2 item | Beta classification | Reason |
|--------------|---------------------|--------|
| P1–P4 (suppliers, openings, purchases, partial receiving, idempotency, concurrency) | **Mandatory** | Beta §2 items 7–8; acceptance "purchase-to-receiving" |
| P6 commercial supplier returns | **Mandatory** | Beta §2 item 13 |
| P7 engine, back-post, dimensions, reconciliation | **Mandatory** | Beta §3 |
| P8 payments, advances, same-branch allocations | **Mandatory** | Beta §2 item 9 |
| P9 AP aging, supplier statement | **Mandatory** | Beta §2 item 17 |
| `purchasing.view-costs` backend enforcement | **Mandatory** | Approved decision #9; SRS §13 |
| P5 landed costs — `supplier_ap` and `paid_expense` funding | **Owner decision (B21).** Mandatory if landed costs are in the beta | Beta §2 is silent; §4 implies basic landed costs are in |
| P5/P6 excluded and deferred landed dispositions | **Deferrable via restricted scope** (PHASE-2 §2.3.1) pending U14 | Rejected safely; limits short-closing purchases with deferred landed cents |
| `accrued_clearing` funding | **Deferrable** (U17) | Already disabled until decided |
| `price_adjustment` landed credit notes | **Deferrable** (U18) | Matches beta §4 "advanced landed-cost credit notes" |
| Debit supplier openings | **Deferrable** (U10) | Rejected until decided |
| Opening-AP allocation from branch payments | **Deferrable in code** (U20). **Operational risk** if the pilot has opening supplier balances | See §6 |
| Supplier cash refunds | **Deferrable** (U12) | Default retains supplier credit as advance |
| Return targeting recognized AP | **Deferrable** (U19) | Waterfall is complete |
| Over-receipt tolerance; supplier credit limits; advance interest | **Deferrable** (U3, U2, U7) | Defaults exist or out of scope |
| Bank reconciliation UI beyond cash/bank matching needed for beta | **Deferrable** | PHASE-2 §9.4 allows thin |

**Not deferrable for speed (controls that must stay):** StockLedger sole writer; append-only movements and ledgers; idempotency keys and PostgreSQL-safe claim; row locks and concurrency tests; branch-attributed dimensions; sub-ledger ↔ control reconciliation; backend cost authorization; reversal-only corrections.

### 5.2 Master SRS capabilities deferred to post-beta (retained in SRS)

[Proposed] by beta §4. Recorded here as **post-beta**, not removed:

- NativePHP / offline sync (SRS §15 step 10)
- Multi-currency (U8)
- Payroll, attendance, advanced commissions (SRS module 10)
- Warranty claims, exchange orders (SRS module 09; `warranties`, `warranty_claims`, `exchange_orders`)
- Customer installments (SRS module 06)
- Advanced analytics/dashboards (SRS module 12 beyond beta reports)
- Inter-branch due-to/due-from settlement (PHASE-2 §2.4)
- Advanced landed-cost credit-note scenarios (U17/U18)

**[Recommendation] — also flag explicitly as post-beta unless the owner includes them:** Cash Flow Statement (SRS §12 item 5), `reserved_quantity`/held sales, separate PO/invoice documents, Activitylog package (if B13 accepts `created_by`-level audit), partial transfer receipts, manufacturer-scoped IMEI.

---

## 6. Unresolved decisions and their actual impact

This report does **not** decide any item.

### 6.1 Existing decisions (PHASE-2-PLAN §2.3 / §2.3.1)

| ID | Topic | Beta impact |
|----|-------|-------------|
| P0 | Approval of PHASE-2-PLAN blueprint | **Blocks the beta** (P1 cannot start) |
| U1 | Tax on purchases (and, by extension, sales) | **Blocks beta sales (S3)** — a decision is needed either way; "no tax in beta" is itself a valid owner answer. Purchasing may proceed with `tax_total = 0` per PHASE-2 |
| U2 | Supplier credit limits / holds | Can remain pending |
| U3 | Over-receipt tolerance | Can remain pending (default: reject) |
| U4 | Landed cost / return effects after serial already sold | **Blocks landed costs under live sales.** In a beta, sales run concurrently with purchasing, so this stops being theoretical. Blocks P5 only if landed costs are in the beta |
| U5 | Chart of accounts seed codes | **Blocks the beta** (P7). Recommend approving once for the beta-wide CoA |
| U6 | Opening-stock Actions after purchasing go-live | **Blocks pilot go-live procedure**, not implementation |
| U7 | Supplier advance interest/expiry | Can remain pending (out of scope) |
| U8 | Multi-currency supplier bills | Can remain pending (deferred) |
| U9 | Landed expense counter-account (third-party creditor) | Blocks landed costs (P7 mapping) only if landed costs are in the beta |
| U10 | Debit supplier openings | Blocks only the debit-opening workflow |
| U11 | Landed variance / clearing account code | Blocks landed costs only |
| U12 | Supplier cash refund vs retain as advance | Blocks only supplier cash refunds; beta "refund workflows" can be met on the customer side |
| U13 | Freight via P&L expense vs clearing | Blocks only `paid_expense` landed postings |
| U14 | Non-capitalizable landed cents → variance account | Blocks only excluded/deferred landed dispositions (restricted scope allowed) |
| U15 | Returns reopening receive capacity | Can remain pending (default exists) |
| U16 | AP-funded landed recognition | **Resolved 2026-12-19 (Option A)** — no impact |
| U17 | Accrued landed expenses (creditor unknown) | Blocks only `accrued_clearing` (already disabled) |
| U18 | Unlinked landed price-reduction credit note | Blocks only `price_adjustment` (matches beta deferral) |
| U19 | Return targeting recognized AP | Can remain pending (blocks no gate) |
| U20 | Branch payment settling null-branch opening AP | Blocks only opening-AP allocation in code. **Blocks pilot go-live if the pilot business migrates opening supplier balances**: those balances could not be paid through the system |

### 6.2 New decisions raised by the beta scope (not in any existing document)

Numbered **B1–B21** for tracking only. None is decided here.

| ID | Decision | Beta impact |
|----|----------|-------------|
| B1 | Inventory cost method: serialized (specific identification using `serial_units.cost`?) and bulk (FIFO layers vs weighted average) | **Resolved 2026-12-26 (D1):** serial specific identification; bulk MWAC per branch/variant. Residual items: C-B1 rounding confirmation, C-B3 cost-less stock, C-B6 return variance, C-B8 sales-return cost. Sale COGS method follows D1 |
| B2 | Make cost mandatory on all bulk inbound (openings/adjustments) going forward; treatment of existing cost-less rows | **Partially resolved 2026-12-26 (D2):** cost mandatory on openings, purchases, positive adjustments. Existing cost-less rows remain **C-B3**. Additive Inventory change still needs implementation approval |
| B3 | GL treatment of openings (e.g. opening equity), adjustments (gain/loss), transfers (branch-attributed inventory, in-transit) | **Design authorized 2026-12-26 (D3).** Account roles/codes and in-transit tagging remain unresolved (C-A2, C-A3, U5). Still blocks Inventory↔GL go-live |
| B4 | Sales tax/GST in beta (with U1) | **Blocks S3** |
| B5 | Customer credit policy: credit limits, walk-in customer, required identity fields (CNIC) | **Blocks S4**; S3 cash sales can proceed |
| B6 | Discount and price-override authority, PIN override mechanism | **Blocks S3** (SRS §13 requires audited, rate-limited PIN overrides) |
| B7 | Supported payment methods (cash, card, bank transfer, wallets) and split payments | **Blocks S2/S3** |
| B8 | Cash register session model (per user vs per drawer, blind close, over/short account); branch-specific pricing yes/no | **Blocks S2** (pricing: S3) |
| B9 | Sales return policy: window, refund vs store credit, restock vs quarantine status for devices | **Blocks S5** |
| B10 | Sale void/cancel after completion; revenue/COGS recognition timing | **Blocks S3** |
| B11 | Exact list of beta financial statements and reports; Cash Flow in or out; period closing in or out | **Period close resolved in-beta 2026-12-26 (D4).** Statement list and Cash Flow inclusion remain open. Period policy choices C-P2–C-P10 remain open |
| B12 | Expense approval workflow and funding sources | **Blocks S6** |
| B13 | Audit-trail requirement (SRS module 01) — `created_by` columns only vs Activitylog package (needs dependency approval) | Blocks beta acceptance if a full audit log is required |
| B14 | Customer opening balances (AR cutover) and customer advances | **Blocks pilot go-live** if the business has existing receivables |
| B15 | Fiscal year (e.g. July–June) and accounting period granularity | Blocks B9; affects P7 if periods are enforced |
| B16 | Invoice numbering (per branch vs company; regulatory format) | **Blocks S3** |
| B17 | Branch ownership of customer payments and AR allocations (mirror of the supplier settlement-branch policy and U20) | **Blocks S4** |
| B18 | Optional acceleration: move P7 engine ahead of P4 (changes decision #1 order) | Optional; does not block |
| B19 | Serial-number (non-IMEI) uniqueness, deferred in Gate 1 | Can remain pending if all beta serialized products use IMEI; risk otherwise |
| B20 | Same-branch inter-account transfers (register → bank deposits) in beta | **Blocks cash reconciliation** (beta §2 item 18) |
| B21 | Are landed costs in the beta? If yes: which funding sources | **Landed in beta resolved 2026-12-26 (D5).** Funding sources, counter-accounts, and restricted workflows remain open and still gate those paths |

### 6.3 Decision impact summary

| Impact class | Decisions |
|--------------|-----------|
| **Blocks the beta** | P0 approval, beta scope approval, U5, B1, B2, B3, B11 (period-close part), and U1/B4 (before sales) |
| **Blocks a specific gate or workflow** | U4, U9, U11, U13, U14 (landed costs only, if B21 = in); U10; U12; U17; U18; U20 (opening AP); B5, B6, B7, B8, B9, B10, B12, B16, B17, B20 (their Sales-phase gates) |
| **Blocks pilot go-live, not implementation** | U6, U20 (if opening AP migrated), B14 |
| **Can remain pending** | U2, U3, U7, U8, U15, U19, B18, B19 (with the stated caveat) |

---

## 7. Risks and dependencies

| ID | Risk | Severity | Mitigation [Recommendation] |
|----|------|----------|-----------------------------|
| R1 | **Scope size.** The beta covers SRS §15 steps 3–9 (minus deferrals). Roughly 60% of the beta has no code; ~40% has no technical design | High | Phase 3 blueprint in parallel; restricted scopes where already designed |
| R2 | **Valuation cannot reconcile without B1/B2.** Bulk has no cost basis; cost-less openings exist by design | High | Decide B1/B2 before P4 closes so receipt layers fit the method |
| R3 | **Frozen Inventory must change** (cost mandatory, GL posting, `purchase`/`purchase_return`/`sale`/`sale_return` movement types, possibly a quarantine serial status) | Medium | Treat each as an additive, documented dependency with separate approval, as PHASE-2 §3 already does for P4 |
| R4 | **Accounting designed twice.** P7 roles cover purchasing only; sales roles added later could force a second CoA approval or a remapping | Medium | B1-ACC: approve one beta-wide role vocabulary + CoA before P7 seeds |
| R5 | **Back-post complexity** (PHASE-2 §5.7) adds an idempotent replay path and unposted-difference reporting | Medium | Keep as designed, or owner considers B18 |
| R6 | **Landed-cost machinery** (PHASE-2 §6, ~600 lines of spec) can dominate schedule | Medium | B21 + restricted scope; U4 rule for sales |
| R7 | **POS concurrency**: duplicate IMEI sale, simultaneous bulk sales, double-submitted payments | High | Reuse StockLedger locks + idempotent sale completion; dedicated `tests/Concurrency` coverage (SRS §14 example) |
| R8 | **Opening balances at pilot cutover** (stock with costs, supplier AP, customer AR) — U6, U20, B14 unresolved | High for pilot | Cutover runbook gate inside B10; decide before pilot |
| R9 | **Documentation not under version control.** `git status`: `docs/PHASE-2-PLAN.md` is **untracked**; `docs/MASTER-SRS.md`, `docs/PHASE-1-PLAN.md` and several memory-bank files are modified and uncommitted | High (loss of the approved-in-progress blueprint) | Owner to authorize a docs-only commit (not done by this task) |
| R10 | **Memory bank drift.** It lagged PHASE-2-PLAN (U16 status, U17–U20). Partially synced 2026-12-24 | Low | Full sync on next "update memory bank" |
| R11 | **Serial-number uniqueness deferred** (B19). Non-IMEI serialized products could duplicate | Low–Medium | Decide before S3 if non-IMEI serialized items are sold |
| R12 | **No audit log** (B13); financial overrides (PIN, discounts, reversals) need traceability | Medium | Decide B13 before S3 |
| R13 | **Tax/regulatory invoicing** (B4, B16) | Medium–High depending on business | Decide before S3 |
| R14 | **Report performance** on append-only movements/journals as data grows | Low for beta | Indexed read models; measure in B10 |

**Key dependency chain (critical path):**  
B0 → P1 → P2 → P3 → P4 → (P5) → P6 → P7 (+B1-ACC) → B2-INVGL → P8 → S1/S2 → S3 → S4 → S5 → B9 → B10.  
The Phase 3 blueprint (B3-BP) must be approved before S1 starts. Running it in parallel with P1–P8 keeps it off the critical path.

---

## 8. Recommended beta acceptance criteria

[Recommendation] A testable refinement of beta §6. Every item requires passing Pest on PostgreSQL `stockmanager_testing`.

**Workflows (end-to-end feature tests)**

1. Purchase draft → confirm (zero stock impact) → partial receive → complete receive; serialized (IMEI) and bulk; over-receipt rejected.
2. Receipt → stock via StockLedger only; receipt + stock + GRNI sub-ledger + journal committed atomically; idempotent retry returns the original receipt.
3. Invoice recognition GRNI → AP within cap; supplier payment with settlement branch; allocation; cross-branch allocation rejected.
4. Supplier return traced to the receipt item; GRNI → AP → advance waterfall; stock and sub-ledger consistent.
5. Stock transfer between branches (existing behavior preserved) with branch-attributed inventory journals per B3.
6. IMEI sale and bulk sale: cash sale and credit sale; discount within authority; split payment (if B7 includes it); COGS per B1.
7. Customer payment and allocation; customer statement matches AR sub-ledger.
8. Sales return: restock or quarantine per B9; refund or customer credit; revenue and COGS reversed; a returned unit cannot be sold twice without a valid restock.
9. Branch expense paid from register or bank, posted to its CoA account.
10. Cash register open → sales → close with variance posted per B8.

**Accounting integrity**

11. Every posting source produces exactly one balanced journal per posting key, including under concurrent retries.
12. Posted journals and ledger rows cannot be updated or deleted (DB-level and Action-level tests); corrections only by reversal.
13. Supplier sub-ledger = AP/GRNI/advance control by supplier and by branch; customer sub-ledger = AR control by customer and by branch.
14. Inventory valuation (serial costs + bulk method per B1) = Inventory GL balance by branch and company.
15. Trial balance balances; P&L, Balance Sheet and the other statements chosen in B11 are generated only from posted journals.
16. Cash/bank reconciliation for at least one register and one bank account per branch.
17. Period close prevents posting to closed periods (if B11 includes period close).

**Security and concurrency**

18. Branch isolation: a user cannot read or operate another branch's documents through Filament, direct Action calls, or forged tenant/route parameters.
19. Cost and profit visibility enforced in the backend (`purchasing.view-costs`, profit-report permission).
20. Concurrency suites: parallel receive, duplicate IMEI sale, simultaneous bulk sale at zero-crossing quantity, concurrent payment allocations, concurrent register close.
21. Unsupported operations (deferred decisions) are rejected with no partial stock, ledger or journal rows.

**Regression and quality**

22. All existing Phase 0–1B suites keep passing (baseline 2026-12-24: 171 tests / 731 assertions).
23. Architecture tests enforce module edges for every new module.
24. Pint clean; Larastan level 5 clean.
25. No unresolved critical defects in supported workflows; pilot cutover runbook executed on a staging copy.

---

## Appendix A — Files inspected

**Documents**

- `docs/MASTER-SRS.md` — §1–§4, §11 (Sales, Accounting, Returns, Employees schemas), §12, §13, §14, §15 (§10 module tree headings only)
- `docs/PHASE-2-PLAN.md` — §1, §2 (all), §3, §4.1–§4.5 (opening), §5.7, §5.8, §9, §10, §11 (all gates), §12 (head), §13–§16 (sections §4.5.1–§8 and §12.1 matrix inspected by heading only)
- `docs/PHASE-1-PLAN.md` — headings plus decision/deferral/IMEI/valuation lines (§3, §5.1, §6.1, §6.10, §9)
- `docs/IMPLEMENTATION-PLAN.md` — headings, §11
- `docs/PHASE-0.5-PLAN.md`, `docs/OPS-BRANCH-ACCESS-RECOVERY.md` — listed, not read (tenancy and ops recovery; covered by tests and memory bank)
- `.cursor/memory-bank/` — `projectbrief.md`, `productContext.md`, `activeContext.md`, `systemPatterns.md`, `techContext.md`, `progress.md`, `backlog.md`, `conversation-log.md`
- `.cursor/rules/project.mdc`, `modular.mdc`, `memory-bank.mdc`; `AGENTS.md`

**Implementation**

- Module tree: `app-modules/{core,branches,catalog,inventory}` (Actions, Models, Enums, Policies, Filament, migrations listed)
- `app-modules/inventory/src/Services/StockLedger.php` (public API and bulk/serial intake)
- Inventory migrations `2026_12_13_200100` (serial_units), `200200` (identifiers; serial-number uniqueness deferred), `200300` (stock_balances — no cost), `200400` (stock_movements — movement-type CHECK, nullable `unit_cost`, append-only trigger), `200500`, `200700` (nullable `unit_cost`)
- `app-modules/catalog/database/migrations/2026_12_07_100600_create_product_prices_table.php`
- `app-modules/core/database/migrations/2026_12_06_160000_create_company_settings_table.php`
- Inventory enums (`StockMovementType`, `SerialUnitStatus`, `StockTransferStatus`, `StockAdjustment*`, `SerialUnitIdentifierKind`), `Catalog\Enums\TrackingType`
- `RecordOpeningStock.php`, `PostStockAdjustment.php` (cost handling); `DispatchStockTransfer.php`, `ReceiveStockTransfer.php` (no cost)
- `app/` tree (BranchContext, middleware, Users resource, policies), `database/seeders/`, `composer.json` (no Activitylog package)
- `tests/` tree with per-file test counts; full suite run

**Evidence commands**

- `php artisan test --compact` → passed, 171 tests, 731 assertions (2026-12-24)
- `git status --short` → `docs/PHASE-2-PLAN.md` untracked; `docs/MASTER-SRS.md`, `docs/PHASE-1-PLAN.md`, memory-bank files modified
- `git log --oneline` → head `d985e90` (Inventory Shield permissions + demo seeders)

## Appendix B — Not accessed

- The Phase 2 "Discovery & Architecture Report" (§Q decisions) referenced by memory bank and PHASE-2 §2.1 — not present in `docs/`. Its approved decisions were taken from PHASE-2 §2.1.
- Stage 1B Gate 5 review bundles under `storage/app/agent-tools/` — not read (closure recorded in memory bank).
- `.ai/plans/` — contains only `.gitkeep`.
- Larastan was not re-run for this analysis; the "Larastan clean" status comes from memory bank `progress.md`.
