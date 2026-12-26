# Active Context

## Current focus

**2026-12-27**: ChatGPT concurrency/landed edge-case clarification (docs only). Specified global lock order, provenance-lot conservation, `valuation_seq` integrity, whole-transaction P5 rejection while U4/C-B9 remain open, C-B10 feasibility, and C-B1 residual bounds. D1–D5 unchanged. **P0 not approved. P1 not started / not authorized.**

**2026-12-27**: ChatGPT design-review remediation (docs only). Refined [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md): landed cents follow current disposition; `valuation_seq` replay; NUMERIC/BCMath arithmetic; C-item reclassification; supplier-return variance reconciliation; compensation vs physical adjustment. D1–D5 unchanged. New unresolved owner decisions C-B9 and C-B10. **P0 not approved. P1 not started / not authorized.**

**2026-12-27**: Standing instruction — after any `docs/` or `.cursor/memory-bank/` change, mirror exact copies to `brikmas/agent-shared-context` under `stockmanager/` (docs at `stockmanager/<file>`, memory bank at `stockmanager/memory-bank/<file>`). Also post the ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md`. Commit/push only in the shared-context repo unless the owner separately asks to commit Stock Manager. Rule: `.cursor/rules/shared-context.mdc`.

**2026-12-26**: Owner approved five **beta design** decisions only: (D1) serial specific identification + bulk MWAC per branch/variant; (D2) mandatory bulk cost on openings/purchases/positive adjustments, negative adjustments at current average; (D3) additive GL design for openings/adjustments/transfers, StockLedger unchanged as sole writer; (D4) accounting periods + closed-period protection in beta; (D5) basic landed costs in beta, funding/accounts/restricted workflows still need approval. Design: [`docs/BETA-COSTING-ACCOUNTING-DESIGN.md`](../../docs/BETA-COSTING-ACCOUNTING-DESIGN.md). **P0 not approved. P1 not started / not authorized.** Unselected decisions (tax, CoA, Cash Flow, audit trail, U10/U20, landed funding, period policies, C-* design choices) remain open.

**2026-12-24**: Owner shared a proposed **Beta Release Scope** (multi-branch business beta; PKR; full double-entry for supported flows). Status: **proposed — pending owner approval**; does **not** authorize Gate P1. Reconciliation gaps recorded in `backlog.md` (`beta-scope-*`). Note: `docs/PHASE-2-PLAN.md` is ahead of this file — U16 **resolved (Option A)**; U17–U20 open (see plan §2.3 / §2.3.1, updates 2026-12-20 / 12-22).

**2026-12-19**: Phase 2 **Gate P0.6 review round 2** documentation remediation (P0.6 was NOT APPROVED by independent review). Blueprint: [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md). §2.1 decisions **unchanged**. **Gate P1 is NOT STARTED and NOT AUTHORIZED.**

## Phase 2 status

| Gate | Status |
|------|--------|
| P0 … P0.6 Technical blueprint | P0.6 round 2 remediated — await independent re-review |
| P1–P9 Implementation | **NOT STARTED / NOT AUTHORIZED** |

## P0.6 themes (docs)

1. Receive always Cr GRNI (never commercial AP)
2. `supplier_ap_balance` = commercial + landed + opening AP
3. FIFO-only capitalization reversal + append-only reversal rows
4. Postings ↔ receipts only via `purchase_expense_posting_layers`
5. Per-level largest-remainder tie-breakers; canonical `supplier_payment_allocations`

## P0.6 round 2 themes (docs)

1. Commercial receipt value = cumulative line target − previously booked (batch-independent; §7.1)
2. Reversals scoped to exact posting-layer link (`original_posting_layer_id`); lock-based SUM enforcement, not CHECK (§6.2)
3. PostgreSQL-safe idempotency: purchase lock → re-check → `INSERT … ON CONFLICT DO NOTHING`; loser rolls back then replays (§4.5.2)
4. All-zero line weights → authorized manual override or reject finalize (§6.1)
5. Single canonical `supplier_ledger_entries` (§9.1.1); `supplier_payment_allocations` integrity (§5.5.1); canonical serialization v1 (§4.5.1)
6. Landed return journals keyed on frozen `funding_source`; AP-funded reversal capped at `landed_ap_open(P)`, excess → creditor advance (§7.3)
7. New **U16 OWNER DECISION REQUIRED**: AP-funded excluded/deferred landed cents recognition — blocks Gate P5

## Next steps

1. Independent review of the 2026-12-27 concurrency/landed edge-case clarification and remaining P0 blueprint  
2. Owner resolves remaining costing/period/account-role choices (C-B1 confirmation, C-B3, C-B6, C-B9, C-B10, C-A2, C-A3, C-P*) and open U-decisions, or explicitly authorizes restricted scopes  
3. Owner approves/amends remaining Beta Release Scope items  
4. Only then: P0 approval and explicit authorize Gate P1  
