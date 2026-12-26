# Progress

## What works (closed through Stage 1B Gate 5)

- Laravel 13 + Filament 5 admin + Horizon + Boost
- InterNACHI Modular: Core, Branches, Catalog, Inventory
- Spatie Permission 8 + Filament Shield 4
- Company settings + branches + branch_user; scoped BranchContext + policies
- Phase 0.5 Filament branch tenancy (`/admin/branch/{code}/...`)
- Stage 1A Catalog: products, variants, prices (decimal-string money boundary)
- Stage 1B Gate 1: inventory schema, append-only `stock_movements`, serials/balances
- Stage 1B Gate 2: `StockLedger` sole writer, `DecimalString`/BCMath, reconciliation + multi-process concurrency tests with DB guards
- Stage 1B Gate 3: opening stock + draft/post adjustments
- Stage 1B Gate 4: transfers draft/dispatch/receive/reverse; `runAt(Branch)`; ownership vs availability split; concurrency races
- Stage 1B Gate 5: Filament Inventory UI + quality closeout
- Pest Feature/Architecture/Integration/Concurrency green against PostgreSQL
- Larastan level 5 clean (inventory in `phpstan.neon`); CI uses PostgreSQL only

## Phase 2 documentation (Gate P0)

- Discovery & Architecture Report reviewed; §Q decisions **all approved**
- [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md) written; through **P0.6 review round 2** (cumulative commercial valuation; layer-scoped FIFO reversal; PostgreSQL-safe idempotency; zero-weight override; canonical ledger/allocation/serialization; U16 raised)
- Master SRS clarifications kept in sync
- 2026-12-26: beta costing / Inventory GL / periods / landed-in-beta design written; P0 still not approved
- 2026-12-27: design refined for ChatGPT review findings (disposition, valuation order, arithmetic, corrections); P0 still not approved
- 2026-12-27: concurrency, provenance-lot, P5 rejection, compensation, and rounding clarifications written; P0 still not approved
- **Gate P1 not started / not authorized**

## What's left to build

- Phase 2 Gates P1–P9 after P0 approval + explicit implement authorization
- Commit Shield inventory permission alignment when authorized
- Optional: access-all inactive destination-picker Pest assertion
- Activitylog; NativePHP / offline (deferred)

## Current status

**Stage 1B frozen.** Phase 2 at **P0 review**. Beta costing design documented 2026-12-26, refined 2026-12-27, and concurrency-clarified the same day. No Purchasing/Suppliers/Accounting code yet.

## Known issues / deferred (non-blocking)

- Multi-process: same serial claimed by two different draft transfers under concurrent dispatch (ledger serial locks + ownership/`in_stock` revalidation mitigate; not dual-process proven).
- Gate 3 follow-ups: opening UniqueConstraint recovery with incompatible payloads; draft replace vs post lock-wait.
- Explicit StockLedger Pest cases for zero qty / excess decimal precision are thin (enforced in `DecimalString`; schema covers qty ≠ 0).
- SIGKILL before worker status write cannot provide detailed failure text (parent still reports process exit + last status).
- PHASE-2 unresolved: tax, credit limits, over-receipt tolerance, sold-unit landed-cost COGS, CoA seed codes, openings after go-live (see PHASE-2-PLAN §2.3).
