# System Patterns

## Architecture

Modular monolith (InterNACHI Modular) on Laravel 13 + Filament 5.

```
app/Support/BranchContext   # scoped request branch context
app/Support/Money           # Phase 2+ shared decimal money (planned)
app/Support/Accounting      # Phase 2 P7+ posting boundary (planned)
app-modules/core            # company settings
app-modules/branches        # branches + membership
app-modules/catalog         # products / variants / prices
app-modules/inventory       # StockLedger sole stock writer
app/Filament                # User resource (branch assignment); Users stay in app/
```

Phase 2 modules (planned, not implemented): `Suppliers`, `Purchasing`, then thin `Accounting`. See `docs/PHASE-2-PLAN.md`.

## Authorization

- Spatie roles/permissions + Filament Shield UI
- Laravel policies enforce backend access
- Custom permission: `branches.access-all`
- Phase 2: `purchasing.view-costs` independent of ordinary purchase access (backend, not Filament-only)
- Super admin uses role permissions (`define_via_gate` false) — avoid broad Gate::before

## Branch isolation

- Membership via `branch_user` (at most one `is_default` per user — app + PG partial unique index)
- Filament panel tenancy: tenant=`Branch`, slug=`code` (immutable), prefix `branch`
- Persistent tenant middleware syncs Filament tenant → `BranchContext` (never trust raw route params)
- `BranchContext` is scoped (not singleton); pure `canAccessBranch` requires active + membership/`branches.access-all`
- Operational transactions require explicit branch even with access-all
- Unscoped org Resources (`Branch`, `User`, Shield Role) still use policies + listing filters — unscoped ≠ public
- Eloquent scopes/Filament visibility are not sole security
- No-branch users: deny panel; recover via `branches:assign-user` / ops docs

## Module rules

- `Branches` → `Core` allowed; `Core` ↛ `Branches`
- `Catalog` → Core only; `Inventory` → Catalog + Branches; Inventory ↛ Purchasing
- `Purchasing` → Inventory, Suppliers, Accounting (payments/GL from P7+)
- Business logic in Actions; Filament is presentation
- Sync entities: bigint PK + non-null unique UUID via `HasUuid`
- Stock mutations: StockLedger only; purchase **confirm ≠ receive**
- Costing (approved 2026-12-26, not yet implemented): serialized specific identification; bulk MWAC per branch+variant; Inventory valuation owned by Inventory; Accounting posts via contracts only. Replay uses per-balance `valuation_seq`. Landed cents follow current receipt disposition. Costing-era locks follow one global order. Provenance lots trace quantity without making MWAC FIFO. Design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`
