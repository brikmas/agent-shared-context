# Cursor Prompt — Final Concurrency and Landed-Cost Edge-Case Review

**Project:** Stock Manager  
**Task:** Narrow documentation/design clarification only  
**Source:** Latest `stockmanager/cursor-to-chatgpt.md` review of the 2026-12-27 refinement  
**Authorization:** No implementation. Gate P0 remains unapproved. Gate P1 remains not started and unauthorized.

## Objective

Address only the remaining gaps identified in the independent review. Do not repeat the D1–D5 documentation work or rewrite the costing design. Read the current application-repository source documents first; update the authoritative application docs, then mirror exact copies to shared context and publish the next self-contained review handoff at `stockmanager/cursor-to-chatgpt.md`.

## Authorization boundaries

- Documentation/design only: no code, migrations, tests, packages, dependencies, configuration, or application commits.
- Do not approve P0 or authorize/start P1.
- Do not convert C-B1, C-B3, C-B6, C-B8, C-B9, C-B10, U4, C-A2/C-A3, U5, or any other open decision into an owner approval.
- Do not change the approved Phase 2 sequence or Stage 1B architecture.
- Preserve D1–D5 and U16 Option A exactly.

## Findings to address

### 1. Define one consistent global lock order

The current §1.3.5 ordering is internally ambiguous: it says balance rows are locked before serial rows, but also says serial rows must be locked before their branch balances to preserve the existing serialized StockLedger path.

Provide one unambiguous total lock order covering mixed bulk/serialized documents and all affected resources. At minimum analyze:

- document headers (purchase, transfer, adjustment, receipt);
- serialized unit rows;
- branch/variant stock-balance rows;
- Inventory receipt-lot rows;
- transfer-line/in-transit value rows;
- landed-cost posting/finalization rows.

Explicitly analyze concurrent:
- A→B and B→A bulk transfers;
- mixed serialized + bulk transfers;
- purchase landed-cost finalization while a transfer is dispatched, received, or reversed;
- two outbound transactions consuming the same receipt lots;
- supplier return racing with landed finalization.

State which rows are locked, in what stable order, and where the common serialization point is. If a single global hierarchy is impractical, specify transaction boundaries/retry behavior that demonstrably prevents deadlocks and lost updates. Do not leave contradictory lock instructions.

### 2. Make receipt-lot tracing enforceable and reconcilable

The FIFO receipt-lot trace is a recommended technical mechanism, but its integrity contract needs precision.

Specify:
- the lot identity and relationship to `purchase_receipt_items`;
- quantity conservation across receiving branch, other branches, in-transit, sold, written-off/adjusted-out, and returned buckets;
- how every StockLedger outbound consumes lots atomically with the balance quantity/value update;
- how transfer dispatch/receive/reverse moves the same lot quantities;
- uniqueness/locking rules preventing concurrent over-consumption;
- how lot quantities reconcile to Phase 2 receipt-layer quantities without pretending MWAC is FIFO.

Clarify how the system handles openings and positive adjustments, which are not purchase receipt lots but may later be transferred, sold, or written off. They must not accidentally receive a purchase's landed costs. State whether they need non-landed-cost trace lots or another explicit source classification.

### 3. Close the landed-cost disposition gaps

The design must show how every capitalized landed cent is accounted for across current dispositions, including serialized and bulk stock.

In particular:
- U4 still prohibits rewriting sold serial COGS.
- C-B9 is unresolved for consumed/written-off landed cents.
- §4.5 says company inventory/COGS/variance must absorb exactly the landed amount, but the sold-serial path currently says not to rewrite and does not define a balancing treatment.
- Define an enforceable P5 rejection rule for any disposition whose accounting treatment is not approved (including sold/adjusted-out serials), or clearly specify the approved treatment only if it already exists in an owner decision. Do not invent an approval.
- Clarify the exact behavior when C-B9 is unresolved: reject the entire finalize transaction before any posting, stock valuation event, supplier ledger row, or partial capitalization.
- Cover multiple landed expense finalizations against the same receipt lot, partial receipts, pre-finalize returns, post-finalize returns, and transfer reversal after an in-transit landed increment.
- Define how each disposition bucket's cents are stored immutably and how their sum is reconciled exactly to the capitalized amount.

### 4. Tighten valuation sequence guarantees

Add the necessary integrity rules for `valuation_seq`:
- unique per `(branch_id, product_variant_id, valuation_seq)` across all valuation-affecting events;
- one sequence assignment per committed balance mutation, including zero-quantity landed valuation events;
- same transaction for sequence increment, event/movement write, and balance update;
- failed transaction does not consume a committed sequence;
- replay/reconciliation rejects gaps, duplicates, missing events, or a mismatch with current balance value.

Explain how a transfer has a source sequence and destination sequence, and how in-transit value is reconciled exactly once without pretending the two branch sequences are globally comparable.

### 5. Refine C-B10 compensation feasibility

The current rule rejects exact compensation only if the aggregate balance would become negative. That is not necessarily enough to prove the original positive adjustment's quantity/value remains available after intervening issues.

Clarify:
- how original adjustment quantity is tracked as still unconsumed, if exact reversal is allowed;
- whether receipt-lot/provenance tracing can prove this without treating MWAC valuation as FIFO;
- the distinct treatment of reversing an original positive inbound versus an original negative outbound;
- why aggregate non-negative quantity/value is or is not sufficient;
- the exact reject conditions and the fallback physical adjustment behavior.

Keep C-B10 unresolved. Recommend a technically safe design but do not owner-approve it.

### 6. Correctly quantify C-B1 rounding

State the exact per-issue rounding residual bound for floor/truncate, how residual cents accumulate over repeated partial issues, and why the final zero-quantity issue clears the remaining cents. Avoid ambiguous “micro-remainder” wording. C-B1 still requires owner confirmation.

## Required output

1. Minimal updates to `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` and only necessary cross-references/status notes elsewhere.
2. A concise lock-order table and concurrency scenario matrix.
3. Receipt-lot quantity/value reconciliation invariants.
4. Explicit P5 rejection behavior while U4/C-B9 or other required policies remain unresolved.
5. C-B10 feasibility analysis separating positive and negative original adjustments.
6. Document-by-document diff summary.
7. Explicit confirmation that no app code/migrations/tests/packages/config or Stock Manager commits changed.
8. Explicit confirmation P0 remains unapproved and P1 remains not started/not authorized.
9. Mirror exact changed docs/memory-bank files to shared context and post the next self-contained review handoff at `stockmanager/cursor-to-chatgpt.md`.

Stop after documentation/design clarification and wait for owner review.
