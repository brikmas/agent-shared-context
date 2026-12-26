Your decisions finalize the core direction of Stock Manager. I recommend we build it as a **single-company, multi-branch modular monolith**, with hybrid inventory, full double-entry accounting, and a cloud-first architecture that can evolve into a NativePHP desktop application.

I've incorporated your additional requirements:

- **Filament Shield** for Filament role and permission management.
- **Modular architecture** to keep business domains independent.
- Prefer the InterNACHI Modular package if it meets our requirements; otherwise use `nwidart/laravel-modules`.
- PKR as the initial operating currency.
- Both traditional and IMEI-based POS workflows.
- Full accounting from the beginning, rather than retrofitting it later.

One important distinction: we should use Filament Shield for permission management, not as a replacement for Laravel authorization policies. Sensitive business operations must still be protected by policies and backend authorization.

# **Stock Manager — Master Software Requirements Specification**

Architecture baseline

Version 1.0 · 5 December 2026

# **Stock Manager**

**Inventory · Point of Sale · Accounting · Multi-Branch**

A production-grade business management system for mobile phone retailers and general inventory businesses, designed around accurate stock tracking, financial integrity, and branch-level operations.

## **1. Product vision**

Build a centralized business management platform that allows a company to manage products, serialized devices, bulk inventory, purchases, sales, customers, suppliers, employees, and financial accounts across multiple branches.

The application must provide accurate real-time inventory and financial reporting, with complete audit trails and strict authorization.

## **2. Confirmed architectural decisions**

| Decision          | Selected approach                              |
| ----------------- | ---------------------------------------------- |
| Business model    | Single company, multiple branches              |
| Architecture      | Modular monolith                               |
| Backend           | Laravel 13+                                    |
| Admin interface   | Filament 5+                                    |
| Permissions       | Spatie Permission + Filament Shield            |
| Module management | InterNACHI Modular preferred; nwidart fallback |
| Inventory         | Hybrid serialized and bulk                     |
| Inventory costing | Serialized: specific identification at each unit's acquisition cost. Bulk: perpetual moving weighted average per branch and product variant (owner-approved 2026-12-26). Sale COGS follows that approved method. Detail: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) |
| POS               | Traditional + IMEI-based                       |
| Accounting        | Full double-entry                              |
| Currency          | PKR                                            |
| Database          | PostgreSQL (only officially supported DB)      |
| Desktop           | NativePHP, future phase                        |
| Offline           | Future phase                                   |
| Automated testing | Pest                                           |

## **3. Business modules**

## **01**

**Core & Organization**

Company settings, branches, users, roles, permissions and audit logs.

## **02**

**Catalog Management**

Categories, brands, products, variants, SKUs and pricing.

## **03**

**Inventory Management**

Serialized units, IMEI, bulk stock, stock movements, adjustments and transfers.

## **04**

**Purchasing**

Suppliers, purchase invoices, goods receiving, landed costs and supplier returns.

**Phase 2 clarification (locked):** Purchasing uses one **unified purchase document** (`purchases`) for the initial release rather than separate purchase-order and supplier-invoice tables. Supplier invoice numbers are optional metadata; internal purchase numbers are unique. **Partial goods receiving** is supported via receipt batches. Confirming a purchase does not increase stock; only goods receiving mutates inventory via the Inventory `StockLedger`. Supplier invoice **recognition** is an explicit accounting Action (partial and multiple GRNI→AP recognitions allowed, each capped at the purchase's open commercial GRNI; delivered in Gate P7); setting an invoice number string alone does not post AP. See [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md).

## **05**

**Sales & POS**

Traditional POS, IMEI POS, invoicing, discounts, split payments and cash registers.

## **06**

**Customer Management**

Customer profiles, outstanding balances, payment allocations and installments.

## **07**

**Supplier Management**

Supplier profiles, payable ledgers, settlements and payment history.

## **08**

**Accounting**

Chart of accounts, journal entries, general ledger, cash, bank and reconciliation.

## **09**

**Returns & Warranty**

Inspections, refunds, exchanges, defective devices and warranty claims.

## **10**

**Employee Management**

Employee records, attendance, payroll and commissions.

## **11**

**Expenses**

Operating expenses, branch expenses, approvals and accounting entries.

## **12**

**Reporting & Analytics**

Inventory valuation, profitability, branch performance, financial statements and exports.

## **4. Business objectives**

1. Maintain accurate inventory at every branch.
2. Track each serialized device by IMEI or serial number.
3. Support bulk quantity tracking for accessories.
4. Prevent unauthorized stock and financial operations.
5. Maintain complete customer and supplier outstanding balances.
6. Calculate historical product and invoice profitability accurately.
7. Maintain balanced accounting journals.
8. Provide consolidated company reporting.
9. Preserve historical transaction data and auditability.
10. Allow future desktop deployment without rewriting the business layer.

# **10. Modular architecture and package selection**

I checked the three relevant projects and their compatibility information.

**1. InterNACHI Modular**

Recommended

GitHub: [InterNACHI/modular](https://github.com/InterNACHI/modular?utm_source=chatgpt.com)

This package follows Laravel's existing Composer and package-discovery conventions. It organizes modules under `app-modules/` and supports module-specific migrations, policies, commands, views, translations and tests.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



Why I recommend it:

- Lightweight organization.
- Laravel-native conventions.
- Composer-based module autoloading.
- Less custom infrastructure.
- Filament has documented guidance for modular architecture using this package.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

  GitHub



**2. nwidart/laravel-modules**

[GitHub: nwidart/laravel-modules](https://github.com/nWidart/laravel-modules?utm_source=chatgpt.com)

Fallback

This is a more comprehensive module management solution. It provides module enable/disable functionality, generators, independent module configuration and module lifecycle management. Its current major version supports Laravel 13.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



**3. Filament Shield**

[GitHub: filament-shield](https://github.com/bezhanSalleh/filament-shield?utm_source=chatgpt.com)

Selected

Shield supports Filament 5 and integrates with Spatie Laravel Permission. It provides resource, page, widget and custom permission management.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://filamentphp.com\&sz=32)

Filament+1



**Final decision: Use&#x20;**`internachi/modular`**&#x20;for Stock Manager.**

We do not need runtime module enable/disable functionality. Our modules are organizational and architectural boundaries, not downloadable plugins.

If this requirement changes, we can reconsider nwidart.

### **Proposed project directory**

```
stock-manager/
│
├── app/
│   ├── Providers/
│   ├── Support/
│   │   ├── BranchContext/
│   │   ├── Accounting/   # posting boundaries (Phase 2 Gate P7+)
│   │   └── Money/        # shared decimal-safe money helpers (Phase 2+)
│   ├── Models/           # User and app-level models (no separate Users module)
│   └── ...
│
├── app-modules/
│   │
│   ├── Core/
│   ├── Branches/
│   ├── Catalog/
│   ├── Inventory/
│   ├── Purchasing/
│   ├── Sales/
│   ├── Customers/
│   ├── Suppliers/
│   ├── Accounting/
│   ├── Expenses/
│   ├── Returns/
│   ├── Employees/
│   └── Reporting/
│
├── app/Filament/
│   └── Panels/
│
├── database/
│   ├── seeders/
│   └── factories/
│
├── tests/
│   ├── Feature/
│   └── Architecture/
│
└── ...
```

Each module should have a consistent internal structure:

```
app-modules/inventory/        # InterNACHI layout; PHP namespace Modules\Inventory\
│
├── src/
│   ├── Actions/
│   ├── Data/
│   ├── Enums/
│   ├── Events/
│   ├── Exceptions/
│   ├── Models/
│   ├── Policies/
│   ├── Services/
│   └── Filament/
│       ├── Resources/
│       ├── Pages/
│       └── Widgets/
│
├── database/
│   ├── migrations/
│   ├── factories/
│   └── seeders/
│
├── routes/
├── tests/
├── resources/
├── composer.json
└── ServiceProvider.php
```

We should not create empty modules just for the sake of this structure. Each module will be introduced when its development phase begins.

### **Module dependency rules**

| Module     | May depend on                    |
| ---------- | -------------------------------- |
| Catalog    | Core                             |
| Branches   | Core                             |
| Inventory  | Catalog, Branches (never Purchasing, Suppliers, or Accounting) |
| Suppliers  | Core, Branches, `app/Support` (Accounting contracts from Phase 2 Gate P7) |
| Purchasing | Inventory (`StockLedger` API), Suppliers, Catalog, Branches, `app/Support`; Accounting **only** through `app/Support/Accounting` contracts (from Gate P7) |
| Accounting | Core, Branches, `app/Support` (implements the Accounting contracts; never Purchasing or Suppliers) |
| Sales      | Inventory, Customers, Accounting |
| Returns    | Sales, Inventory, Accounting     |
| Expenses   | Accounting, Branches             |
| Employees  | Branches, Accounting             |
| Reporting  | Relevant domain read interfaces  |

**Phase 2 clarification:** Purchasing **operational** workflows (suppliers, purchase documents, receiving, landed costs, returns, supplier sub-ledger) are built in Gates P1–P6 **before** the Accounting posting engine and make no posting calls; they record stock (via `StockLedger`), receipt/landed valuation, and append-only supplier sub-ledger rows marked unposted. Those records preserve accounting meaning with immutable semantic account **roles** (for example `inventory`, `grni`, `ap_control`); they do **not** require chart-of-accounts IDs, which do not exist until Gate P7. From Gate P7 the Accounting posting engine resolves each role to an owner-approved account, freezes that mapping version and the resulting account IDs on the journal, and creates the balanced GL journals — live inside each financial Action's transaction, and by an idempotent back-post (one journal per source document) for earlier rows — without re-creating any operational record. After a source is posted, a later reversal uses the account IDs frozen on the original journal, not a later mapping. Supplier payments require Accounting financial accounts (P8). Every supplier payment has one mandatory `settlement_branch_id`. A branch-specific bank account may pay only for its own branch; a company-wide bank account may pay for the selected settlement branch. Unallocated advances, and the supplier-control lines of payments and allocations, use that settlement branch. Allocations may settle only payables of the same branch; cross-branch allocation is rejected. Journal lines that post supplier AP, GRNI, or supplier advances carry `supplier_id`; purchase-linked lines carry the purchase `branch_id`; company-wide openings use a null branch. The bank/cash line uses the financial account's own branch, or null when that account is company-wide. The supplier **sub-ledger** remains the supplier subsidiary ledger and must reconcile to GL lines tagged to the same supplier, by balance type, once GL posting exists. Module dependency edges and data ownership are defined authoritatively in [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §3; the posting boundary is §5.6; the role lifecycle is §5.6.1; journal-line dimensions are §9.4.

Avoid circular module dependencies.

For example, Inventory should not depend on Sales simply to know when an item is sold. Instead, Sales should publish a domain event, and Inventory should respond through a defined application boundary.

# **11. Database architecture — proposed master schema**

This is the database structure I recommend we adopt as our baseline.

It is more complete than the original Google AI proposal.

## **Organization and access control**

| Table                    | Important columns                         |
| ------------------------ | ----------------------------------------- |
| `company_settings`       | company_name, currency, timezone          |
| `branches`               | id, name, code, address, phone, is_active |
| `users`                  | id, name, email, password                 |
| `branch_user`            | user_id, branch_id, is_default            |
| Spatie permission tables | roles, permissions, model_has_roles, etc. |

A user can be assigned to multiple branches, but ordinary operational access must be restricted to authorized branches.

## **Catalog**

| Table              | Important columns                              |
| ------------------ | ---------------------------------------------- |
| `categories`       | id, parent_id, name                            |
| `brands`           | id, name                                       |
| `products`         | id, category_id, brand_id, name, tracking_type |
| `product_variants` | id, product_id, sku, barcode, attributes       |
| `product_prices`   | variant_id, sale_price, effective dates        |

`tracking_type` should be `serialized` or `bulk`.

Variant-level specifications should support JSON, but important searchable attributes such as storage capacity and color should have a consistent representation.

## **Inventory**

| Table                         | Important columns                                                 |
| ----------------------------- | ----------------------------------------------------------------- |
| `serial_units`                | variant_id, purchase_item_id, imei_1, imei_2, serial_number, cost |
| `stock_balances`              | branch_id, variant_id, quantity, reserved_quantity                |
| `stock_movements`             | branch_id, variant_id, movement_type, quantity, reference         |
| `stock_adjustments`           | branch_id, reason, status, approved_by                            |
| `stock_adjustment_items`      | adjustment_id, variant_id, quantity_delta                         |
| `stock_transfers`             | from_branch_id, to_branch_id, status                              |
| `stock_transfer_items`        | transfer_id, variant_id, quantity                                 |
| `stock_transfer_serial_units` | transfer_item_id, serial_unit_id                                  |

For serialized products, `stock_balances` is an aggregate projection of the physical serialized units. For bulk products, it is the quantity source maintained by stock movements.

The same device must never be simultaneously available at two branches.

## **Purchasing**

| Table                          | Important columns                                      |
| ------------------------------ | ------------------------------------------------------ |
Owning module in brackets; the authoritative column-level schema is [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §9.

| Table                          | Important columns                                      |
| ------------------------------ | ------------------------------------------------------ |
| `suppliers` [Suppliers]        | name, phone, address                                   |
| `supplier_opening_balances` [Suppliers] | supplier_id, side (credit; debit pending U10), amount, as_of, unique reference |
| `supplier_ledger_entries` [Suppliers] | supplier_id, balance_type (`ap`\|`grni`\|`advance`), payable_kind, debit, credit, source reference (append-only sub-ledger) |
| `purchases` [Purchasing]       | branch_id, supplier_id, purchase_number, supplier_invoice_number (optional), status, totals |
| `purchase_items` [Purchasing]  | purchase_id, variant_id, quantity, quantity_received, unit_cost |
| `purchase_receipts` [Purchasing] | purchase_id, branch_id, received_at (receive batches; implementation of partial GRN) |
| `purchase_receipt_items` [Purchasing] | receipt_id, purchase_item_id, quantity, commercial / landed layer values |
| `purchase_item_serials` [Purchasing] | purchase_item_id, serial_unit_id                  |
| `purchase_invoice_recognitions` [Purchasing] | purchase_id, amount (≤ open commercial GRNI), supplier_invoice_number (optional), idempotency key |
| `purchase_closures` [Purchasing] | purchase_id (unique), reason; closure lines hold cancelled outstanding quantities |
| `purchase_expenses` [Purchasing] | purchase_id, expense_type, amount, funding source, creditor (supplier-owed) |
| `purchase_expense_payable_recognitions` [Purchasing] | purchase_expense_id (unique), purchase_id, creditor_supplier_id, amount, currency, recognized_on, debit/credit semantic roles (immutable full landed AP for supplier-owed expenses; no CoA account ID before posting) |
| `purchase_expense_postings` [Purchasing] | expense line, event type (capitalize / deferred consume / excluded or deferred disposition), amount, debit/credit semantic roles; receipt-layer links; append-only reversals that snapshot those roles |
| `purchase_expense_credit_notes` [Purchasing] | kind (`return_in_transaction` / `return_subsequent` / `price_adjustment`), recognition + expense + creditor reference, amount, AP / advance split, clearing / variance split (append-only landed AP reduction) |
| `purchase_returns` [Purchasing] | purchase_id, status, total                            |
| `purchase_return_commercial_allocations` [Purchasing] | purchase_return_id (unique), commercial return, GRNI / commercial AP / advance portions, GRNI and AP balances before the return (insert-only audit of the return waterfall) |
| `supplier_payments` [Purchasing, P8] | supplier_id, amount, financial_account_id, settlement_branch_id (required) |
| `supplier_payment_allocations` [Purchasing, P8] | payment_id; frozen branch_id; target commercial purchase / landed expense payable recognition / opening AP; amount. Commercial and landed payable targets must match the payment's settlement branch. Opening-AP allocations are disabled pending U20 owner decision |

**Phase 2 clarification:** `purchase_number` is the unique internal document number. `supplier_invoice_number` is optional metadata. `quantity_received` tracks partial receiving. Receipt batch tables support multi-batch goods receipt against the unified purchase. **Receiving always posts Dr Inventory / Cr GRNI** for commercial value (recorded as a `grni` sub-ledger row in Gate P4; GL journal by the Gate P7 posting engine); supplier invoice recognition alone transfers GRNI→commercial AP, partially or in several recognitions, each capped at the purchase's **open commercial GRNI** (an invoice above it is rejected in full; no bill-first AP). Open commercial GRNI = receipts' commercial value − invoice recognitions − GRNI portions of returns; nothing else changes it. Every commercial return is allocated **GRNI first, then unpaid commercial AP, then supplier credit (advance)**, using the balances at the moment of the return. There is no user choice to target recognized AP (an optional change is raised as owner decision **U19**, not adopted). The split is stored once per return and drives the supplier sub-ledger and the GL journal, so they always agree. Example: receive 150, recognize 100, return 30 → GRNI 20 remains recognizable and commercial AP stays 100. If instead the return happens before the last 50 is received (GRNI 0 at that moment), it reduces AP to 70 and all 50 is recognizable later; either way the total obligation is 120. Landed costs default to allocation by purchase-line value using **largest-remainder** cent allocation with deterministic per-level tie-breakers; at finalize, capitalize only the share for **net quantity still on hand**, keep a deferred pool for undelivered qty, and permanently exclude the pre-finalize return share from inventory via `excluded_disposition`. Post-finalize returns release capitalized landed once (FIFO reverse over the returned layer's posting-layer links only); they do not increase deferred. If every purchase line has zero commercial value, landed allocation requires an authorized manual override (no implicit fallback). Commercial value at receive is computed cumulatively per purchase line, so batching does not change total value. Bulk qty uses integer milli-units; commercial return amounts conserve layer commercial cents. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §6–§7. Per-layer cents can depend on receipt sequence and size (for example, at a unit cost of 1 cent two half-unit receipts book 1 and 0 cents, and a return from the zero-cent layer releases 0). This is the current integer-cent policy; no fractional-cent accounting is kept. Supplier sub-ledger rows carry explicit `balance_type` (`ap` / `grni` / `advance`) and AP rows distinguish `payable_kind` commercial vs landed-cost vs opening.

**Basic landed costs (owner-approved for beta 2026-12-26):** basic landed costs are in beta scope. Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval (U4, U9, U11, U13, U14, U17, U18). U16 Option A is unchanged. Capitalized landed cents follow the current disposition of the received quantity (on hand, transferred, in transit, sold, or written off); they are not all added to remaining receiving-branch stock. Consumed-portion P&L treatment remains owner decision C-B9. While U4 or C-B9 is unresolved, finalize is rejected in full rather than partially capitalized. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §4.5–§4.6.

**Landed expenses owed to a supplier (U16 Option A, owner-approved 2026-12-19):** at expense finalization the **full** supplier obligation is recognized once in AP through Landed Cost Clearing (Dr Landed Cost Clearing / Cr AP), recorded as one immutable `purchase_expense_payable_recognitions` row per expense (creditor may differ from the purchase supplier). Capitalization of the eligible share (Dr Inventory / Cr Landed Cost Clearing), the excluded share (Dr Landed Cost Variance / Cr Landed Cost Clearing), and later deferred consumption on receipt (Dr Inventory / Cr Landed Cost Clearing) never touch AP. `ClosePurchase` is a formal short-close: it records the cancelled outstanding quantity per line once (`purchase_closures`), blocks further receipts, and disposes each expense line's open deferred cents exactly once (`deferred_disposition`: Dr Landed Cost Variance / Cr the line's funding account, for every funding source); reopening is not allowed. The variance account used for excluded, deferred-at-close, and return dispositions follows the U14 proposal, and **U14 remains pending owner confirmation** (until then those dispositions are blocked; a restricted scope needs explicit owner authorization). Landed Cost Clearing always equals the open deferred landed cents. Supplier payments allocate to the recognition record (never to capitalization postings), and only when that recognition's purchase branch equals the payment settlement branch. A post-finalize return reverses capitalized landed cost to clearing (Dr Clearing / Cr Inventory) FIFO per posting layer, and the residual is reclassified to Landed Cost Variance; a return never reduces AP by itself. Landed AP decreases only through payment allocations or an explicit, append-only supplier credit note from the recognition's own creditor (`purchase_expense_credit_notes`): Dr AP up to the open amount, any excess Dr supplier advance (total credit notes never exceed the recognized amount). A note recorded with the return credits Landed Cost Clearing for the returned cents; a later return-linked note credits Landed Cost Variance (reversing that return's disposition); an unlinked price reduction is pending **U18** (proposed: credit Landed Cost Variance). No credit note changes Landed Cost Clearing's equality with open deferred cents. Paid-freight expenses keep their existing treatment; accrued expenses with an unknown creditor (`accrued_clearing`) are rejected at expense creation until **U17** is decided.

`supplier_ap_balance(S)` = commercial AP + Σ open landed recognitions (full recognitions − allocations − credit-note AP portions) + opening AP, i.e. all AP recognitions − allocations − supplier credit adjustments; it reconciles to GL AP control lines tagged to the same supplier, with commercial, landed, and opening AP separately identifiable. Company AP equals the sum of those supplier balances. Advances remain separate. Capitalization uses immutable per-event `purchase_expense_postings` linked to receipt layers (no singular receipt FK on the posting); recognitions, postings, reversals, credit notes, and allocations are append-only and corrected only by compensating records. Receive, return, invoice-recognition, and standalone credit-note idempotency (unique key + canonical payload hash) resolves before mutable status checks. Supplier payments may remain unallocated as advances of their settlement branch until allocated via `supplier_payment_allocations` to a payable of that same branch. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md).

## **Sales and customers**

| Table                     | Important columns                                                    |
| ------------------------- | -------------------------------------------------------------------- |
| `customers`               | name, phone, cnic, address                                           |
| `sales`                   | branch_id, customer_id, invoice_number, status, totals               |
| `sale_items`              | sale_id, variant_id, serial_unit_id, quantity, unit_cost, unit_price |
| `sale_payments`           | sale_id, financial_account_id, amount                                |
| `customer_payments`       | customer_id, amount, financial_account_id                            |
| `customer_ledger_entries` | customer_id, entry_type, debit, credit                               |
| `payment_allocations`     | payment_id, sale_id, allocated_amount                                |
| `cash_register_sessions`  | branch_id, user_id, opening_amount, closing_amount, status           |

## **Accounting**

| Table                          | Important columns                                 |
| ------------------------------ | ------------------------------------------------- |
| `chart_of_accounts`            | code, name, account_type, parent_id, control_role (nullable; unique when set) |
| `account_role_mappings`        | role (unique), chart_account_id, mapping_version, approved_at, approved_by (Phase 2 Gate P7; owner-approved before posting) |
| `financial_accounts`           | chart_account_id, branch_id (nullable when company-wide), account_name |
| `journal_entries`              | reference, date, description, status, source_type, source_id, posting_purpose, mapping_version |
| `journal_entry_lines`          | journal_entry_id, account_id, account_role, debit, credit, supplier_id (nullable), branch_id (nullable) |
| `account_reconciliations`      | account_id, period, status                        |
| `account_reconciliation_items` | reconciliation_id, journal_entry_line_id          |
| `inter_account_transfers`      | source_account_id, destination_account_id, amount |

The chart of accounts is the accounting classification. Financial accounts are the operational cash drawers, bank accounts and wallets mapped to appropriate ledger accounts.

**Phase 2 clarification:** Until Gate P7, purchasing and supplier records store semantic account roles only. Gate P7 introduces the chart, the role-to-account mappings, and journal posting. A journal line identifies its account by the resolved `account_id` and keeps the source `account_role`. Supplier AP, GRNI, and supplier-advance lines require `supplier_id`. Purchase receipts, GRNI, inventory, returns, and other purchase-linked lines require the purchase `branch_id`. Opening cutover entries remain company-wide and use a null `branch_id`. Supplier payments and their allocations are **not** company-wide: their supplier-control lines use the payment `settlement_branch_id`. Earlier wording that treated payments and allocations as null-branch is superseded. The bank/cash line uses the financial account's branch, or null when the account is company-wide. Dimensions are copied from locked source records, not accepted as free client input. Missing or mismatched dimensions fail the posting transaction. Cross-branch allocation is rejected atomically. Unallocation reuses the original allocation's stored branch. Reconciliation compares a supplier's sub-ledger balance with GL lines tagged to that same supplier; branch totals include that branch's payment and allocation movements; the company control balance is the sum of supplier balances, with each journal line counted once. Null-branch opening lines are included in company totals and excluded from branch totals. This supports branch-level supplier-balance reconciliation; it does not create a fully balanced independent trial balance for each branch, and inter-branch due-to/due-from accounting remains deferred. Allocating a branch-owned payment to null-branch opening AP is pending owner decision **U20** and is rejected until decided. Authoritative detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §5.5, §5.6.1 and §9.4.

## **Returns and warranty**

| Table                | Important columns                                |
| -------------------- | ------------------------------------------------ |
| `sales_returns`      | sale_id, branch_id, status, reason               |
| `sales_return_items` | return_id, sale_item_id, quantity, refund_amount |
| `return_inspections` | return_item_id, condition, inspection_notes      |
| `return_payments`    | return_id, financial_account_id, amount          |
| `exchange_orders`    | original_sale_id, replacement_sale_id            |
| `warranties`         | serial_unit_id, start_date, expiry_date          |
| `warranty_claims`    | warranty_id, status, resolution                  |

## **Employees and operations**

| Table                  | Important columns                                 |
| ---------------------- | ------------------------------------------------- |
| `employees`            | user_id, branch_id, designation, salary           |
| `employee_attendances` | employee_id, date, check_in, check_out            |
| `payroll_periods`      | start_date, end_date, status                      |
| `payroll_entries`      | employee_id, basic_salary, commission, deductions |
| `expenses`             | branch_id, category_id, amount                    |
| `expense_categories`   | name, chart_account_id                            |
| `activity_logs`        | subject, causer, properties                       |

Additional standard infrastructure tables include notifications, failed jobs, jobs, cache, and sessions as appropriate.

# **12. Accounting rules and financial reports**

Full accounting means the system must be capable of producing actual financial statements.

These are our required reports:

1. Trial Balance.
2. General Ledger.
3. Profit and Loss Statement.
4. Balance Sheet.
5. Cash Flow Statement.
6. Accounts Receivable.
7. Accounts Payable.
8. Branch-wise Profitability.
9. Inventory Valuation.
10. Cash and Bank Reconciliation.

We should use accrual accounting as the baseline.

For example, a credit sale increases revenue and accounts receivable even though the customer has not paid yet.

The accounting module must also support reversing journal entries, period closing, and preventing changes to closed accounting periods.

**Beta (owner-approved 2026-12-26):** accounting periods and closed-period posting protection are in beta scope. Period granularity, fiscal year, company-wide vs per-branch periods, close/reopen permissions, backdating, and reversal dating remain unresolved. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md) §3. Cash Flow Statement inclusion in beta is **not** decided by that approval.

### **Financial integrity requirements**

- Posted journal entries cannot be deleted.
- Corrections require reversal entries.
- Every journal entry must balance.
- All monetary values use decimal arithmetic.
- Every financial transaction has a unique reference.
- Account balances must reconcile to their journal entries.
- Transaction dates and posting dates must be distinguished.
- Branch-level and company-level accounts must be handled consistently.

For initial configuration, use PKR as the company base currency. Even if we introduce foreign-currency purchases later, the initial release will not need multi-currency accounting.

# **13. Roles and permission matrix**

We'll use Filament Shield to generate and manage resource-level permissions.

The following are our initial business roles. They are not the only roles the application may have.

| Capability             | Owner | Manager        | Cashier     |
| ---------------------- | ----- | -------------- | ----------- |
| View all branches      | Yes   | No             | No          |
| Manage branches        | Yes   | No             | No          |
| Manage users and roles | Yes   | No             | No          |
| Manage products        | Yes   | Limited        | No          |
| Manage stock           | Yes   | Yes            | No          |
| Process purchases      | Yes   | Yes            | No          |
| Process sales          | Yes   | Yes            | Yes         |
| View purchase costs    | Yes   | Configurable   | No          |
| View profit reports    | Yes   | No             | No          |
| Manage expenses        | Yes   | Yes            | No          |
| Approve returns        | Yes   | Yes            | No          |
| View bank balances     | Yes   | Branch-limited | No          |
| Manage payroll         | Yes   | No             | No          |
| View cash register     | Yes   | Yes            | Own session |

We should add more granular permissions, such as:

```
sales.view
sales.create
sales.complete
sales.cancel
sales.discount
sales.override-price

inventory.view
inventory.adjust
inventory.transfer
inventory.approve-adjustment

accounting.view
accounting.post
accounting.reverse
accounting.reconcile

purchasing.confirm
purchasing.receive
purchasing.recognize-invoice
purchasing.view-costs
purchasing.override-landed-cost
purchasing.post-return
purchasing.record-landed-credit-note
purchasing.close

suppliers.post-opening-balance

returns.create
returns.approve
returns.refund
```

Important implementation rules:

- Shield handles the permission-management interface.
- Spatie handles role/permission storage and authorization.
- Laravel policies enforce record-level access.
- Branch context restricts data access.
- Sensitive fields must be protected on the backend, not merely hidden in Filament.
- Financial posting and reversal require separate permissions.
- PIN overrides must be authenticated, audited, and rate-limited.

See the official [Filament Shield documentation](https://filamentphp.com/plugins/bezhansalleh-shield?utm_source=chatgpt.com).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://filamentphp.com\&sz=32)

Filament+1



# **14. Development standards for our AI coding agent**

I want to establish these standards before we start generating code.

**Mandatory engineering rules**

Must follow

- Follow SOLID principles and Laravel conventions.
- Keep domain logic outside Filament resources and Livewire components.
- Use dedicated Actions for business transactions.
- Use Form Requests or dedicated Data objects for validated input.
- Use PHP enums for controlled states.
- Use Eloquent relationships and database constraints.
- Use database transactions for critical operations.
- Use `lockForUpdate()` when protecting concurrent stock and financial operations.
- Never use floating-point arithmetic for money.
- Never delete posted financial or inventory transactions.
- Use policies for authorization.
- Use UUIDs where future synchronization requires stable identifiers.
- Write Pest tests for every critical business workflow.
- Run Laravel Pint and Larastan.
- Avoid unnecessary abstractions and premature microservices.
- Never introduce a new package without checking compatibility and justification.
- Never silently change an approved schema or business rule.

### **Testing requirements**

Every critical module must include:

| Test category       | Example                            |
| ------------------- | ---------------------------------- |
| Unit tests          | Profit and discount calculations   |
| Feature tests       | Completing a purchase              |
| Authorization tests | Cashier cannot view purchase costs |
| Concurrency tests   | Prevent duplicate IMEI sales       |
| Accounting tests    | Debit equals credit                |
| Inventory tests     | Stock movement reconciliation      |
| Regression tests    | Returned item cannot be sold twice |

We should also introduce architecture tests to prevent unauthorized cross-module dependencies.

# **15. Final implementation sequence**

This is the sequence I would actually follow.

| Phase | Deliverable                                            |
| ----- | ------------------------------------------------------ |
| 0     | Laravel setup, module infrastructure, coding standards |
| 1     | Core, branches, users, permissions                     |
| 2     | Catalog and inventory                                  |
| 3     | Purchasing and supplier ledgers                        |
| 4     | Accounting foundation and financial accounts           |
| 5     | POS, sales and cash registers                          |
| 6     | Customer credit, installments and payments             |
| 7     | Returns, exchanges and warranty                        |
| 8     | Transfers, expenses and employee management            |
| 9     | Dashboards and reports                                 |
| 10    | NativePHP and offline synchronization                  |

**Phase 2 project mapping:** Project Phase 2 implements SRS steps 3–4 as gated work in [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md): operational Purchasing/Suppliers first (P1–P6), then thin Accounting + payments (P7–P8), then purchasing/supplier reports (P9). Approved 2026-12-26 sequencing constraint: P7 is **not** moved before P4. Costing, Inventory GL, periods, and basic landed-cost design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](BETA-COSTING-ACCOUNTING-DESIGN.md). POS/Sales remain behind the accounting foundation (below). **Status:** the Phase 2 P0 planning documentation is pending independent owner review and approval; Gate P1 has **not** started and is **not** authorized. Open owner decisions with gate impact (U10, U14, U17, U18, and the P7 chart-of-accounts items) are tracked in the plan's decision register §2.3.1; U19 (optional return-targeting change) is open and blocks no gate. U13 remains pending; a paid-freight posting cannot freeze its freight role until that choice is made (plan §5.6.1). U20 (how a branch-owned payment may settle null-branch opening AP) is pending and blocks only opening-AP allocation in P8.

**Official database:** PostgreSQL only (see stack table above). MySQL and SQLite are not supported targets for application or automated tests. This matches the Phase 0 foundation already implemented.

I deliberately moved accounting foundations ahead of the POS implementation. We should have the chart of accounts, posting engine and journal-entry tests ready before sales start producing financial transactions.

**Minimum Accounting before POS (SRS step 5):** Do not start POS/Sales until Phase 2 Gates **P7–P8** acceptance criteria are met — chart of accounts, financial accounts, balanced journal post/reverse, Inventory/GRNI/AP (and supplier-advance) postings, and Pest debit=credit coverage. Detail: [`docs/PHASE-2-PLAN.md`](PHASE-2-PLAN.md) §5.8 / §16.

# **16. Final architecture references**

These are the official resources we should treat as implementation references.

| Resource           | Documentation                                                                                      |
| ------------------ | -------------------------------------------------------------------------------------------------- |
| Laravel            | [Laravel documentation](https://laravel.com/docs?utm_source=chatgpt.com)                           |
| Filament 5         | [Filament documentation](https://filamentphp.com/docs/5.x?utm_source=chatgpt.com)                  |
| InterNACHI Modular | [GitHub repository](https://github.com/InterNACHI/modular?utm_source=chatgpt.com)                  |
| Filament Shield    | [Plugin documentation](https://filamentphp.com/plugins/bezhansalleh-shield?utm_source=chatgpt.com) |
| Spatie Permission  | [Documentation](https://spatie.be/docs/laravel-permission?utm_source=chatgpt.com)                  |
| Pest               | [Pest documentation](https://pestphp.com/docs?utm_source=chatgpt.com)                              |
| NativePHP          | [NativePHP documentation](https://nativephp.com/docs?utm_source=chatgpt.com)                       |

# **17. Our development starting point**

Architecture direction established

My recommendation is to start with **Phase 0: Project Foundation**.

The first implementation should contain:

1. Laravel 13 and Filament 5 installation.
2. InterNACHI Modular installation and configuration.
3. Core and Branches modules.
4. Filament Shield and Spatie Permission.
5. Initial company and branch database schema.
6. Branch context service and authorization policies.
7. Pest and Larastan configuration.
8. Project-level AI coding instructions.

We should not build the product catalog, POS, or accounting screens in Phase 0.

First, we establish the foundation and verify that our modular architecture works correctly.

**One architectural principle I want us to preserve throughout this project:**

> Business rules belong to the domain modules, Filament is the presentation layer, and the database is the source of truth for inventory and financial transactions.

This will keep Stock Manager maintainable as it grows from a single company's branch-management application into a fully featured desktop-capable business platform.
