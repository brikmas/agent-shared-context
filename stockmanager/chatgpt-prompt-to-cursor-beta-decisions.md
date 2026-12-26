# Cursor Prompt — Incorporate Approved Beta Decisions (Documentation & Technical Design Only)

**Project:** Stock Manager  
**Repository:** Application repository (open in Cursor)  
**Shared context:** `brikmas/agent-shared-context`, folder `stockmanager/`  
**Task type:** Documentation and technical-design review only  
**Authorization:** No implementation authorization

## 1. Objective

Read the current project documents and shared-context materials, then incorporate the project owner's newly approved beta decisions consistently into the relevant Stock Manager documentation and technical designs.

The owner has approved these five decisions:

1. **Inventory costing**
   - Serialized IMEI devices use specific identification, retaining each serial unit's actual acquisition cost.
   - Bulk stock uses perpetual moving weighted-average costing, calculated independently per branch and product variant.

2. **Mandatory bulk-stock cost**
   - Cost is mandatory for opening stock, purchases, and positive adjustments.
   - Negative adjustments consume stock at the current moving-average cost.

3. **Inventory accounting integration**
   - Design a separate, additive integration for opening stock, adjustments, and transfers.
   - Preserve existing Inventory behaviour and architecture. Do not redesign Inventory or replace `Modules\\Inventory\\Services\\StockLedger` as the sole stock writer.

4. **Period closing**
   - Accounting periods and closed-period posting protection are included in beta scope.

5. **Landed costs**
   - Basic landed costs are included in beta scope.
   - Funding sources, account treatment, and restricted workflows remain subject to explicit design and owner approval.

These are approvals for **documentation and technical design review only**.

## 2. Mandatory authorization boundaries

- Gate P0 is **not approved or closed**.
- Gate P1 is **not started and not authorized**.
- Do not implement application code.
- Do not create or modify migrations, models, services, Actions, Filament resources, tests, packages, dependencies, or configuration.
- Do not commit, push, create branches, or modify the application repository's Git history.
- Do not treat these five decisions as approval of any other pending decision.
- Any unselected or previously unresolved decision remains unresolved.
- Stop after documentation and technical-design review. Wait for explicit owner approval before implementation or gate closure.

## 3. Source documents and shared context

First inspect the current versions of the following application-repository documents:

- `docs/BETA-SCOPE-RECONCILIATION.md`
- `docs/MASTER-SRS.md`
- `docs/PHASE-1-PLAN.md`
- `docs/PHASE-2-PLAN.md`
- Relevant memory-bank files, only where needed to keep project status and decision records consistent.

Also inspect the shared-context repository's corresponding current files under `stockmanager/`, including the previous ChatGPT/Cursor prompt file, to understand the latest review history and avoid duplicating or contradicting prior instructions.

Treat the application repository's current files as the working source of truth for edits. Treat shared-context files as review/context snapshots unless the owner explicitly directs otherwise. Do not overwrite or modify the shared-context repository from Cursor as part of this task.

Preserve existing document structure, terminology, decision identifiers, and historical rationale where practical. Do not silently reconcile contradictions by inventing policy.

## 4. Required documentation and technical design

### A. Inventory costing

Document the approved costing model separately for serialized and bulk inventory.

**Serialized inventory**
- Specific identification using the serial unit's actual acquisition cost.
- Explain how unit cost is retained through transfers and used for eventual sale/COGS.
- Analyse opening serial stock valuation and identify how missing historical acquisition costs are handled; do not fabricate costs.
- Analyse supplier returns and sales returns. If detailed return valuation/status behaviour is not already approved, mark it as a proposal or unresolved decision.

**Bulk inventory**
- Perpetual moving weighted-average cost per branch and product variant.
- Define the valuation state required to calculate quantity, carrying value, and average cost.
- Define the calculation, precision, rounding, and monetary-cent reconciliation rules.
- Define zero-quantity behaviour and the handling of existing cost-less stock.
- Define PostgreSQL concurrency controls, transaction boundaries, and row-locking strategy.
- Explain how append-only stock movements preserve quantity and valuation history.

Analyse, at minimum:
- Opening stock
- Purchase receipt
- Positive adjustment
- Negative adjustment
- Transfer dispatch and receipt
- Supplier return
- Sales issue
- Sales return

The owner has approved the costing methods and mandatory-cost rules above, not every edge-case policy. Mark unapproved treatments as proposals or unresolved decisions.

### B. Additive Inventory-to-Accounting integration

Design a separate integration for:
- Opening stock
- Positive and negative adjustments
- Transfer dispatch and receipt

The design must:
- Preserve `StockLedger` as the sole stock writer.
- Keep the Inventory module independent of Accounting internals.
- Identify the orchestration/integration boundary and ownership.
- Define atomicity and failure handling so stock and accounting cannot silently diverge.
- Define idempotency keys and duplicate-posting protection.
- Define reversal/correction behaviour.
- Define branch dimensions and account-mapping requirements.
- Explain in-transit inventory valuation for transfers.
- Preserve existing Inventory workflows and behaviour; any required additive touch point must be explicitly identified and separately authorized before implementation.

Do not invent or approve account codes, account mappings, or funding sources.

### C. Accounting periods and closed-period protection

Design beta requirements covering:
- Period structure, granularity, and ownership.
- Opening, closing, and authorized reopening.
- Permissions for close/reopen.
- Posting-date validation and rejection of postings into closed periods.
- Backdated transactions.
- Corrections and reversals after close.
- Interaction with immutable posted journals.
- Auditability of close/reopen actions.
- Company-wide versus branch-level implications.

Do not reduce period control to a simple boolean such as `is_closed`. Identify unresolved policy choices explicitly; do not choose them for the owner.

### D. Basic landed costs

Include basic landed costs in beta scope and reconcile the design with the existing Phase 2 plan and decisions U1–U20, including approved U16 Option A.

Document:
- Eligible landed-cost categories and supported workflows.
- Default allocation proportional to purchase-line value.
- Authorized manual allocation overrides.
- Capitalized, non-capitalized, and deferred amounts.
- Goods received versus not-yet-received treatment.
- Pre-finalization supplier returns and their effect on capitalization.
- Finalization rules and immutable accounting snapshots.
- Funding sources and counter-account requirements.
- Return, reversal, and rounding/variance treatment.
- Explicitly unsupported or restricted beta scenarios.

Do not invent account codes or approve funding sources. Retain all unresolved U-identifiers and show which ones block the basic beta workflow versus only advanced/unsupported cases.

### E. Delivery sequence and beta acceptance

Reconcile the revised designs with the existing Phase 2 gate sequence and the approved beta target: **a beta for a complete multi-branch business**.

- Preserve existing approved sequencing unless a genuine dependency is identified.
- Do not move P7 before P4 merely for convenience. That changes the existing approved sequencing decision and requires separate owner approval.
- Identify which costing/accounting decisions must be settled before purchase receiving or other money-bearing workflows can be implemented safely.
- Keep POS/sales implementation behind the required accounting foundation.
- Plan Phase 3 design in parallel where useful, without authorizing its implementation.
- Add acceptance criteria for costing accuracy, branch isolation, valuation reconciliation, balanced journals, period protection, concurrency, idempotency, immutable posting, and safe rejection of unsupported cases.

## 5. Decisions that remain unresolved

Only the five decisions in Section 1 are approved. All other decisions remain unresolved unless already separately approved in the project's decision log.

In particular, do not silently settle:
- Cash Flow Statement inclusion or deferral in beta.
- Audit-trail scope and implementation requirements.
- Tax treatment.
- Chart-of-Accounts codes and account mappings.
- Landed-cost funding sources and unresolved counter-accounts.
- Supplier opening balances, refunds, and payment-allocation policies.
- Customer credit, discounts, payment methods, cash-register model, and sales policies.
- Sales-return valuation and post-sale inventory treatment.
- Any other outstanding U1–U20 or B1–B21 decision.

Preserve existing decision identifiers and status. Add a new identifier only if a genuinely new decision is required; explain its impact and do not mark it approved.

## 6. Required deliverables

1. Update the relevant documentation consistently, including the beta reconciliation, Master SRS, and applicable Phase 1/Phase 2 plans.
2. Keep the decision log/status accurate: the five approved decisions should be marked approved for documentation/design, while all other decisions retain their existing unresolved status.
3. Produce or update a focused technical-design review containing:
   - Approved decisions incorporated.
   - Technical design proposals that still require owner approval.
   - Remaining unresolved decisions.
   - Dependencies and implementation blockers.
   - Risks, contradictions, and any changes to delivery sequence proposed.
4. Provide a document-by-document change summary.
5. Confirm explicitly that no application code, migrations, tests, packages, dependencies, configuration, or Git history were changed.
6. Confirm explicitly that P0 remains unapproved/unclosed and P1 remains not started/unauthorized.

## 7. Final stop condition

This task ends when the documentation and technical-design review are ready for independent owner review.

**Do not begin implementation, close P0, authorize P1, commit, or push. Wait for the project owner's next explicit instruction.**
