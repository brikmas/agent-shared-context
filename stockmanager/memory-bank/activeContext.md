# Active Context

## Current focus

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

1. Independent re-review of P0.6 round 2  
2. Owner approves/amends Beta Release Scope; reconcile PHASE-2-PLAN + SRS sequencing with it  
3. Owner resolves open U-decisions (U10, U14, U17–U20, CoA U5/U9/U11/U13) or approves restricted scope  
4. Only then: explicit authorize Gate P1  
