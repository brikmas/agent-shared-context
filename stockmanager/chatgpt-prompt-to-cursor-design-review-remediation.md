# Cursor Prompt — Address ChatGPT Review Findings in Beta Costing Design

**Project:** Stock Manager  
**Task:** Documentation and technical-design refinement only  
**Source review:** `stockmanager/cursor-to-chatgpt.md` and `stockmanager/BETA-COSTING-ACCOUNTING-DESIGN.md`  
**Authorization:** No application implementation; P0 remains unapproved; P1 remains unauthorized.

## Objective

Refine the existing beta costing/accounting design in response to the independent review. Do not repeat the original D1–D5 documentation task. Focus only on the technical gaps and ambiguities listed below.

Read the current application-repository documents and the latest shared-context copies before editing. The application repository is the working source for documentation edits. After any docs or memory-bank changes, follow the standing rule to mirror exact copies to `brikmas/agent-shared-context/stockmanager/` and post a self-contained review prompt at `stockmanager/cursor-to-chatgpt.md`. Do not commit or push the Stock Manager application repository. Shared-context updates are allowed under the standing owner instruction.

## Mandatory authorization boundaries

- Do not implement code, migrations, models, services, Actions, Filament resources, tests, packages, dependencies, or configuration.
- Do not close or approve Gate P0.
- Do not start or authorize Gate P1.
- Do not commit or push the Stock Manager application repository.
- Do not mark any unapproved C/U/B decision as owner-approved.
- Where a policy needs owner input, state the exact decision and consequences; do not choose silently.

## Required design corrections and clarifications

### 1. Landed-cost capitalization under moving weighted average

The current design proposes adding all capitalized bulk landed-cost cents to the current on-hand value without changing quantity. This is incomplete if the received goods have, before landed-cost finalization:

- been partially transferred to another branch,
- remained in transit,
- been partially or fully sold/consumed,
- been written off or otherwise removed.

Show how the landed amount is attributed across the original receipt quantity and its current disposition. Explain how inventory value is updated at each current branch, how in-transit value is handled, and how any consumed portion is treated in COGS/expense/variance without rewriting immutable historical movements or journals.

If this is outside the supported basic beta workflow, define a safe enforceable restriction (not merely an operational note) and identify its impact. Do not assume purchases cannot be sold or transferred before landed-cost finalization unless the existing lifecycle enforces that.

Retain D5 and U16 Option A. Keep U4 and other unresolved decisions unresolved. Identify whether a new C-decision is required and assign a new identifier only if necessary.

### 2. Deterministic valuation-history ordering

The design currently says valuation history can be replayed in `(occurred_at, id)` order. Review whether that ordering is guaranteed to match the order in which concurrent transactions acquired the balance lock and applied valuation changes.

If it is not guaranteed, propose a deterministic per-balance valuation sequence/version assigned while holding the balance lock, or another demonstrably safe ordering mechanism. Explain how transfers touching two branch balances preserve deadlock safety and how replay/reconciliation uses the ordering. Do not rely on timestamps or sequence IDs unless their ordering guarantee is proven under PostgreSQL concurrency.

### 3. Exact arithmetic and overflow safety

The design uses integer cents and milli-units, including multiplication of inventory value by quantity. Specify the safe numeric representation and bounds for all intermediate products.

Do not assume signed 64-bit multiplication is safe merely because stored money is in cents. Consider PostgreSQL `NUMERIC`, BCMath/arbitrary-precision decimal strings, and the existing Laravel money boundary. Define where exact arithmetic occurs and how overflow, scale, and rounding are validated.

### 4. Separate technical design choices from owner policy decisions

Review the C-items and classify them correctly:

- C-B0 (where Inventory stores its valuation state) is primarily an Inventory-owned technical architecture choice. Recommend one approach with reasons; do not unnecessarily delegate a routine schema choice to the owner.
- C-B1 (partial outbound cent rounding) needs a deterministic algorithm and quantified consequences. Recommend one algorithm, explain why, and state whether owner approval is genuinely required as a financial policy.
- C-B2 (zero-quantity value reset) should be evaluated as a mathematical MWAC invariant, not left as an unexamined proposal.
- C-B4 (lock order) is an implementation/concurrency design choice; provide a concrete deadlock-safe recommendation.
- C-B5 (landed-cost capitalization into bulk valuation) must be reconciled with Section 1 above.
- C-B7 (transfer value freeze) should be treated as the necessary valuation consequence of moving stock between branch-specific averages, while any additional account/dimension policy remains separate.
- C-S2: specific identification for serialized IMEI devices implies that sale COGS uses the identified serial's carrying cost. Clarify this as a direct D1 design consequence, while keeping sales workflow authorization separate.
- Bulk sale COGS should likewise follow the approved branch/variant moving weighted average; do not label the costing method itself unresolved.

Keep actual owner-policy decisions unresolved where they genuinely are unresolved.

### 5. Supplier returns and receipt-layer reconciliation

Clarify the distinction between:
- commercial return value derived from the original receipt layer (Phase 2 supplier-ledger/AP waterfall), and
- inventory carrying value removed under branch/variant moving weighted average.

Specify the accounting reconciliation needed when these amounts differ. Identify any required variance role/account and keep CoA codes/mappings subject to U5 and relevant unresolved decisions. Do not silently post an unexplained difference or alter the approved supplier-ledger waterfall.

### 6. Inventory accounting correction semantics

Review the statement that an adjustment correction is simply a compensation adjustment at the current MWAC. Demonstrate how the resulting stock value and journal remain correct when the original adjustment's cost differs from the current average or when intervening stock movements occurred.

Distinguish:
- correcting an erroneous historical transaction,
- a new physical stock count/write-off,
- a transfer reversal while goods remain in transit.

Define a safe reversal/compensation design proposal that preserves append-only stock and journal history. Mark any unresolved accounting policy for owner approval.

### 7. Implementation dependency gates

Update the design's “must be settled before” lists with a precise separation:

- **Before P4 receiving implementation:** required Inventory valuation storage, deterministic inbound/outbound arithmetic, existing cost-less stock cutover/restriction, and concurrency/history guarantees.
- **Before P5 basic landed-cost implementation:** the landed-cost disposition treatment in Section 1, supported funding-source scope (U16 supplier-AP path versus U13/U17 restricted paths), eligible cost categories if required, and the interaction with MWAC.
- **Before P6 supplier returns:** C-B6 commercial-layer versus MWAC carrying-value treatment.
- **Before P7/period controls:** required CoA roles/mappings, period granularity/ownership, close/reopen authority, backdating and reversal-date policies.
- **Before B2-INVGL:** opening/adjustment/transfer role mappings, in-transit dimension policy, and atomic poster contract.

Do not change the approved Phase 2 order P1→P4→P5→P6→P7→B2-INVGL→P8→P9 without explicit owner approval. POS stays behind the accounting foundation.

## Required output

1. Update `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` and only the minimum cross-reference/status changes needed in SRS, Phase 1/2 plans, beta reconciliation, and memory bank.
2. Preserve D1–D5 as approved design decisions; preserve all other unresolved status unless separately approved.
3. Provide a concise decision register for all affected C-items: recommended technical choices, true owner decisions, implementation blockers, and rationale.
4. Provide a document-by-document diff summary.
5. Explicitly confirm no application code, migrations, tests, packages, dependencies, configuration, or Stock Manager commits were changed.
6. Explicitly confirm P0 remains unapproved and P1 remains not started/not authorized.
7. Mirror changed documents/memory-bank files to shared context and post the next self-contained ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md`.

Stop after documentation and design refinement. Wait for owner review; do not implement.
