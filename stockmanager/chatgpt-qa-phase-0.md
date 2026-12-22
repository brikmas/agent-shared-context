# ChatGPT QA — Phase 0 Documentation Remediation

**Target repository:** `brikmas/agent-shared-context`  
**Target branch:** `main`  
**Reviewed baseline:** commit `a9d43d40ad4ae0dd36036fad46afb6db455d8ef8`  
**Source documents:**
- `stockmanager/MASTER-SRS.md`
- `stockmanager/PHASE-2-PLAN.md`

## Cursor instructions

Act as a senior Laravel enterprise architect and accounting-systems reviewer. Read this entire instruction file first, then read both source documents in full. This is a **documentation-only P0 remediation** based on the independent QA review.

Do not assume a previous summary is authoritative. Verify the relevant sections and cross-references in the current files before editing.

## Hard scope and safeguards

1. **Documentation only.** You may edit only:
   - `stockmanager/MASTER-SRS.md`
   - `stockmanager/PHASE-2-PLAN.md`
2. Do not create or modify application code, migrations, tests, packages, configuration, or any other project file.
3. Do not change the ten approved architectural decisions in Phase 2 §2.1, the approved U16 Option A policy, the GRNI-first commercial return waterfall, or accepted Phase 1 Gate 1–5 behavior.
4. Do not silently resolve owner decisions U10, U14, U17, U18, U19, U5, U9, U11, or U13. Preserve their current status and restricted-scope rules.
5. Do not use placeholder accounts or invent account codes to bypass pending owner decisions.
6. Do not authorize, start, or implement P1. P0 approval and P1 implementation authorization are separate owner decisions. The documents must continue to state that **P1 is NOT STARTED and NOT AUTHORIZED**.
7. Keep the edits narrowly scoped to the three blockers below and the necessary cross-document references, schema notes, and acceptance criteria. Avoid unrelated cleanup or redesign.
8. Preserve existing terminology and document structure where practical. Where a rule is superseded, explicitly identify the old wording as superseded rather than leaving contradictory instructions.

## Blocker 1 — Account-role lifecycle before the CoA exists

### Finding

The current gate sequence says P1–P6 operate without the Accounting module and without GL posting. The Chart of Accounts and posting engine are introduced in P7, and exact account mappings remain subject to U5/U9/U11/U13.

However, the P5/P6 conceptual records already require frozen actual account IDs (for example, `debit_account_id`, `credit_account_id`, reversal source/actual account IDs) even though those CoA account records and approved mappings do not yet exist. This makes the P5/P6 schema and workflow sequence ambiguous or impossible to implement as written.

### Required documentation outcome

Define one consistent lifecycle for **semantic account roles** and **actual CoA account IDs**:

1. During P1–P6, operational records must preserve the accounting meaning of each side using stable semantic roles, not require actual `chart_of_accounts` IDs that do not exist yet.
2. Define the canonical account-role vocabulary used by this plan. It must cover every role actually referenced in the current Phase 2 journals, including at least:
   - inventory
   - grni
   - ap_control
   - supplier_advances
   - landed_cost_clearing
   - landed_cost_variance
   - freight_expense / freight_clearing (as applicable)
   - accrued_landed_clearing
   - bank / financial-account counterpart where applicable
   - opening_equity_or_cutover_clearing
3. For each role, state which gate first needs it, whether it is a control account, whether it is branch-aware, whether it requires a supplier dimension, and which owner decision (if any) controls its mapping.
4. Define where the role is stored on each source record. Keep source meaning immutable. For example, landed capitalization postings and reversals must preserve the original semantic debit/credit roles and funding-source context.
5. At P7, after the owner-approved CoA and mappings exist, define how the Accounting posting engine resolves a source role to an actual account ID. State how the mapping is validated, versioned or frozen for each journal, and how the resulting actual account IDs are retained for audit and future reversals.
6. Define back-posting of P1–P6 records using the stored semantic roles and the P7-approved mapping. Back-posting must create journals only; it must not rewrite operational records, recompute business amounts, or change historical source roles.
7. After a source has been posted, future reversals must use the actual account IDs frozen on the original journal/source snapshot as appropriate—not silently consult a changed live mapping.
8. Explain how U5/U9/U11/U13 and U14/U17 restrictions interact with role resolution. A semantic role is not permission to invent or use an unapproved account. A gate must reject the restricted operation where the mapping/decision is unresolved, exactly as the existing restricted-scope rules require.
9. Reconcile the schema tables in §9.2 and the Master SRS with this lifecycle. Remove or qualify any requirement that actual account FKs must be populated before P7. Do not remove account snapshots needed for posted audit/reversal.

You may choose a different technically sound mechanism if it satisfies all the above, but explain it precisely and keep the P1–P6 no-Accounting dependency intact.

### Required acceptance coverage

Add explicit P0 blueprint acceptance criteria and P7 tests for:

- P1–P6 source records can be created with semantic roles and without actual CoA account rows.
- An unresolved or owner-blocked role cannot be posted using a placeholder mapping.
- P7 refuses to seed/post until the relevant owner-approved mappings exist.
- Back-post resolves roles deterministically and creates one journal per existing posting key.
- Re-running or concurrently running back-post does not duplicate journals or change source rows.
- Posted journals retain the actual account IDs used at posting time.
- A later account-mapping change does not alter an existing journal or its reversal account selection.
- Restricted U14/U17 paths remain rejected until approved.

## Blocker 2 — Supplier and branch dimensions on GL journal lines

### Finding

The plan requires per-supplier reconciliation for AP, GRNI, and supplier advances, as well as company-level control-account reconciliation. It also requires branch-level operational reporting and branch-aware financial accounts.

But the Master SRS's Accounting schema defines `journal_entry_lines` only with journal, account, debit, and credit fields. Phase 2 §9.4 refers back to that minimal schema without defining how supplier and branch dimensions are represented on journal lines.

The requirement to reconcile the supplier sub-ledger against the GL per supplier is therefore underspecified.

### Required documentation outcome

Define the GL dimension model in both documents, including the schema and enforcement rules.

1. Specify how a journal line identifies its supplier and branch. A reasonable baseline is nullable `supplier_id` and `branch_id` columns on `journal_entry_lines`, but you may choose a separate dimension table if you justify why it is safer and more appropriate.
2. Define which control-account roles require `supplier_id`. At minimum, supplier AP, GRNI, and supplier advances must carry the correct supplier dimension on every supplier-specific line.
3. Define branch-dimension rules for purchase receipts, GRNI, inventory, returns, payments, and other branch-scoped sources. Explicitly define which entries are company-wide and therefore may have a null branch dimension (for example, opening cutover entries if that is the intended policy).
4. Ensure supplier and branch dimensions are copied from authoritative source records—not accepted as arbitrary client input.
5. Explain how the dimensions are validated. Use database constraints/triggers where practical and application-level posting validation where account-role metadata is needed. Do not claim a normal CHECK constraint can validate data in another table unless the chosen schema supports that.
6. Define how the Accounting module knows an account's semantic control role (for example, account-role metadata on CoA accounts or an explicit role-to-account mapping). Keep this consistent with Blocker 1.
7. Define reconciliation queries/aggregations:
   - per supplier and balance type (`ap`, `grni`, `advance`);
   - per branch where applicable;
   - company-wide totals against the corresponding GL control account;
   - treatment of null/company-wide dimensions;
   - prevention of double-counting when aggregating dimensions.
8. Keep the supplier sub-ledger as the supplier subsidiary ledger and GL as the control ledger. A supplier's balance must be compared with GL lines tagged to that same supplier, not with the unsegmented company-wide control balance.
9. Reconcile the schema in Master SRS §11, Phase 2 §9.4, §5.3.1, §5.6, §5.7, §8.2, and any relevant reports/acceptance tests.
10. Do not expand Phase 2 into a full analytic-dimensions framework. Add only the dimensions required to make the stated supplier and branch reconciliation requirements implementable.

### Required acceptance coverage

Add explicit acceptance tests for:

- Every AP, GRNI, and supplier-advance GL control line carries the correct `supplier_id`.
- Branch-scoped purchase/receipt/return/financial transactions carry the expected `branch_id`.
- Company-level opening entries follow the explicitly documented null/non-null branch policy.
- Missing or mismatched supplier/branch dimensions cause posting to fail atomically.
- Per-supplier sub-ledger balances reconcile to GL lines tagged to the same supplier, by balance type.
- Per-branch balances reconcile where branch dimensions apply.
- Sum of supplier-dimensioned control balances reconciles to the company control account without double-counting.
- P7 live posting and P2–P6 back-post produce identical dimension semantics.
- Posting retries and concurrent back-posts preserve dimensions and do not duplicate journals.

## Blocker 3 — Branch ownership of supplier payments and allocations

### Finding

The current plan assigns purchase-linked AP/GRNI/advance movements to the purchase branch, but assigns supplier payment and allocation supplier-control lines to `branch_id = NULL`. This means payments and allocations that settle a branch's supplier liability disappear from that branch's supplier-control reconciliation. It also leaves the branch ownership of an unallocated supplier advance ambiguous.

A payment has three distinct branch concepts that must not be conflated:

- **Supplier-balance / settlement branch:** the branch whose supplier liability or advance is affected.
- **Financial-account branch:** the branch that owns the cash/bank account used for the outflow; it may be null for a company-wide account.
- **Target purchase branch:** the branch owning the purchase payable being settled.

### Approved policy and required documentation outcome

The owner has approved the following Phase 2 policy: **supplier payments are branch-owned, and cross-branch allocations are prohibited**. Do not present this as a pending owner decision.

1. Add mandatory `settlement_branch_id` to `supplier_payments`. Every supplier payment must identify exactly one settlement branch.
2. A branch-specific financial account may pay only for its own branch: its `branch_id` must equal `settlement_branch_id`. A company-wide financial account (`branch_id = NULL`) may pay on behalf of the selected settlement branch.
3. A payment's supplier-advance sub-ledger row and corresponding supplier-advance GL line use `settlement_branch_id`, not null.
4. An allocation may target only a commercial purchase, landed-expense payable recognition, or other supported payable whose branch equals the payment's `settlement_branch_id`. Reject a cross-branch allocation atomically before any ledger or GL effect.
5. The AP and supplier-advance GL lines created by an allocation use the same settlement/purchase branch. For a permitted allocation these are the same branch.
6. An unallocated payment remains a supplier advance owned by its `settlement_branch_id`; it must not become a company-wide/null-branch advance merely because it has not yet been allocated.
7. An unallocation/reversal must reverse the original allocation using the original allocation's branch attribution. It must not derive a new branch from current payment or purchase state.
8. Keep purchase-linked receipt, GRNI, invoice recognition, return, and landed-cost payable movements attributed to the purchase branch.
9. Keep company-wide supplier opening balances attributed to `branch_id = NULL`, as currently specified. Do not silently redistribute opening balances among branches.
10. Apply the same authoritative branch attribution to `supplier_ledger_entries` and `journal_entry_lines`. Branch IDs must be derived from locked source records and validated server-side; they are not client-selectable dimensions.
11. Define the resulting reconciliation semantics: branch-level supplier AP/GRNI/advance balances include payment and allocation movements attributed to that branch; company-wide/null-branch opening balances are separately identified and included exactly once in company totals. Do not describe a null-branch payment/allocation as branch-reconciled.
12. This policy provides branch-level supplier balance reconciliation; it does **not** by itself promise a fully balanced independent trial balance for each branch. If full branch-level books are required later, design explicit inter-branch due-to/due-from or clearing entries as a separate approved scope. Do not invent those accounts or add that mechanism to Phase 2.
13. A single payment has one settlement branch in Phase 2. A payment split across multiple branches, or a branch-specific bank account paying another branch's liability, is cross-branch settlement and must be rejected. Record any future multi-branch payment distribution/inter-branch settlement as deferred scope requiring a separate design and owner approval.

### Required acceptance coverage

Add explicit acceptance tests for:

- A payment from a branch-specific financial account is accepted when its branch matches `settlement_branch_id`.
- A payment from a company-wide financial account can settle the selected branch.
- A branch-specific financial account whose branch differs from `settlement_branch_id` is rejected atomically.
- Payment creation requires a valid `settlement_branch_id`.
- An unallocated payment's supplier advance is attributed to its settlement branch in both sub-ledger and GL.
- Allocation to a payable in the same branch succeeds and both AP/advance movements carry that branch.
- Allocation to a payable in another branch is rejected atomically, with no partial allocation, sub-ledger row, or journal.
- Unallocation reverses the original allocation with the original branch attribution.
- Branch-level supplier reconciliation includes payment and allocation movements and reconciles to GL for the same supplier, balance type, and branch.
- Company-wide opening balances remain null-branch and are included exactly once in company totals.
- Live posting and P7 back-posting use identical settlement-branch semantics.
- Concurrent payment/allocation operations preserve the same purchase/payment lock-order rules and cannot bypass the branch check.

### Superseded wording to reconcile

Update any wording that currently says supplier payments, payment allocations, or their supplier-control lines use `branch_id = NULL`. Null branch remains valid for company-wide opening balances and for the bank/cash GL line when the financial account itself is company-wide. The bank/cash line's branch is always the financial account's own branch (or null for a company-wide account); it is not automatically copied from `settlement_branch_id`.

### Cross-document references

Reconcile at least:

- Master SRS Accounting schema and branch-dimension rules.
- Phase 2 §5.3, §5.5, §5.6, §6.2, §8.2, §9.1.1, §9.4, payment/allocation schema, and all affected worked examples.
- Supplier ledger ownership and the Purchasing/Accounting module boundary.
- Branch-level and company-level reconciliation reports and acceptance criteria.

Do not introduce a generic analytic-dimensions framework.

## Cross-document consistency checklist

After making the two changes, review both documents together and ensure:

- Master SRS and Phase 2 Plan describe the same account-role lifecycle.
- Master SRS and Phase 2 Plan describe the same journal-line dimension schema and the approved supplier-payment settlement-branch policy.
- Phase 2 §3 module dependencies remain acyclic; Purchasing/Suppliers do not import Accounting internals.
- P1–P6 remain operational/sub-ledger stages with no Accounting poster dependency.\n- Supplier payments have one mandatory settlement branch; same-branch allocations only; cross-branch settlement is rejected in Phase 2.\n- Payment supplier-control lines use settlement branch; bank/cash lines use financial-account branch (or null for company-wide accounts).\n- Supplier ledger and GL branch dimensions agree for payments, allocations, and unallocations.
- P7 introduces account mappings, journal posting, and back-posting.
- U5/U9/U11/U13 account-code decisions remain pending where currently pending.
- U14/U17/U18 restricted paths remain blocked as documented.
- U16 Option A remains unchanged: full supplier-owed landed AP is recognized once at finalization through Landed Cost Clearing; capitalization and returns do not automatically reduce AP.
- The GRNI → unpaid commercial AP → supplier advance return waterfall remains mandatory, with no user override (U19 remains unadopted).
- No formula, worked example, table, state transition, ownership rule, or acceptance test is left contradictory after the edits.
- Existing P0 approval wording remains pending owner approval, and P1 remains not authorized.

## Deliverables and response format

When finished:

1. Update only the two source documents listed above.
2. Provide a concise change summary with exact section references.
3. List any remaining ambiguity or owner decision that prevents a gate from proceeding. Do not silently decide it.
4. Report the Git commit SHA and changed-file list.
5. Confirm explicitly:
   - no application code/migrations/tests were changed;
   - no P1 work was started;
   - no implementation authorization was inferred;
   - P0 is still pending owner review unless the owner separately approves it.

**Do not mark P0 approved. Do not begin P1.**
