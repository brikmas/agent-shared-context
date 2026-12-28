# Cursor Prompt — Correct C-B10 Compensation Feasibility Under MWAC

**Project:** Stock Manager  
**Task:** Narrow documentation/design correction only  
**Source:** ChatGPT independent review of the 2026-12-27 concurrency clarification in stockmanager/cursor-to-chatgpt.md  
**Authorization:** No implementation. Gate P0 remains unapproved. Gate P1 remains not started and unauthorized.

## Objective

Correct the C-B10 exact-compensation feasibility rule. The current design incorrectly treats a fully unconsumed FIFO provenance lot as proof that the original inbound value remains available for exact reversal. Under moving weighted-average costing, an outbound issue consumes value from the pooled balance proportionally, even if FIFO quantity provenance says that a particular inbound lot's quantity remains untouched.

Read the current application-repository source documents first. Update the authoritative design and only necessary cross-references. Then mirror exact copies to shared context and publish the next self-contained handoff at stockmanager/cursor-to-chatgpt.md.

## Authorization boundaries

- Documentation/design only: no application code, migrations, tests, packages, dependencies, configuration, or Stock Manager commits.
- Do not approve P0 or authorize/start P1.
- Keep C-B10 unresolved. A technical recommendation is not owner approval.
- Preserve D1–D5 and U16 Option A.
- Do not change the approved Phase 2 sequence, Stage 1B acceptance, or StockLedger sole-writer boundary.

## Required analysis

### 1. Demonstrate the MWAC/provenance distinction

Use and explain this example:

1. Opening 10 units at 10 cents = 100 cents.
2. Positive adjustment 10 units at 20 cents = 200 cents.
3. Balance becomes 20 units / 300 cents / 15 cents average.
4. Issue 5 units at MWAC = 75 cents.
5. FIFO provenance may show the positive-adjustment lot still has all 10 units, but the outbound issue removed pooled MWAC value that includes a proportional contribution from that inbound.

Show why subtracting the original 10 units and 200 cents would leave 5 units / 25 cents, despite the original opening quantity having been 10 units / 100 cents. Explain why FIFO lot quantity alone cannot prove exact original value remains.

### 2. Redesign positive-inbound compensation feasibility

Evaluate at least these alternatives:

- **Conservative event-history restriction:** exact reverse is allowed only if no subsequent outbound valuation event has consumed value from the same branch/variant balance since the original inbound. Define treatment of later inbound events, landed value-only events, transfers, write-offs, sales, and adjustments.
- **MWAC contribution attribution:** maintain a separate exact contribution ledger that allocates every outbound MWAC value reduction proportionally across prior inbound contributions, with deterministic cents/rounding and reconciliation. Explain schema/locking/replay complexity and prove it does not change operational MWAC into FIFO.
- Any other approach, with proof and trade-offs.

Recommend the safest design. Do not claim exact reversal is feasible merely because a provenance lot remains physically on hand or the aggregate balance stays non-negative.

### 3. Analyze negative-outbound compensation separately

The existing proposal says an original negative adjustment can be reversed if its consumed provenance quantity remains unrestored. Evaluate whether that is sufficient to prove the original frozen MWAC value can safely be restored after subsequent inbound/outbound events.

Separate:
- quantity provenance / restoration status;
- the frozen value removed by the original outbound;
- whether later movements make exact compensation misleading or economically inconsistent.

Recommend exact rejection conditions. If the only safe approach is stricter than the current proposal, state it clearly.

### 4. Define a conservative reject-and-replace rule

Where exact compensation cannot be proven:
- reject historical exact compensation without changing stock or journal;
- require a new physical-count adjustment/write-off with current MWAC and a reason;
- preserve append-only movement/journal history;
- never rewrite previous COGS or historical movement values;
- state the effect on the original erroneous document and audit trail.

Keep C-B10 unresolved for owner confirmation.

### 5. Review related statements for consistency

Check and update only where needed:
- §2.4 compensation table and example;
- §1.8 provenance-lot role and its explicit limitation (quantity trace is not MWAC value provenance);
- §1.6 B2-INVGL dependency;
- acceptance criterion 14;
- C-B10 decision register and any cross-reference in Phase 1/2/reconciliation/memory bank.

Ensure the new rule does not contradict valuation_seq, transfer value freeze, supplier-return valuation, or the global lock hierarchy.

## Required output

1. Revised C-B10 design with separate positive-inbound and negative-outbound analysis.
2. A worked MWAC example proving why FIFO quantity provenance is insufficient.
3. Explicit conservative feasibility predicates and reject conditions.
4. Document-by-document change summary.
5. Explicit confirmation no code/migrations/tests/packages/config or Stock Manager commits changed.
6. Explicit confirmation P0 remains unapproved and P1 remains not started/not authorized.
7. Mirror exact changed files to shared context and publish the next self-contained ChatGPT review handoff at stockmanager/cursor-to-chatgpt.md.

Stop after documentation/design correction and wait for owner review.
