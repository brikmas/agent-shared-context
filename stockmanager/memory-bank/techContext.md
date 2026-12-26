# Technical Context

## Stack

| Layer | Technology |
|--------|------------|
| Runtime | PHP ^8.3 (Herd 8.4) |
| Framework | Laravel 13.x |
| Admin | Filament 5.x |
| Modules | internachi/modular 3.x |
| Permissions | spatie/laravel-permission 8.x + filament-shield 4.x |
| Queues | Horizon 5.x |
| Tests | Pest 4.x |
| Static analysis | Larastan 3.x / PHPStan 2.4 |
| Style | Pint |
| Official DB | **PostgreSQL only** |
| Test DB | PostgreSQL `stockmanager_testing` (isolated; never the app DB) |

## Key paths

- Plan: `docs/IMPLEMENTATION-PLAN.md`
- Phase 1: `docs/PHASE-1-PLAN.md` (closed)
- Phase 2: `docs/PHASE-2-PLAN.md` (P0 blueprint; P1+ not authorized)
- Beta costing / periods / Inventory GL design: `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` (docs only; refined and concurrency-clarified 2026-12-27)
- Review mirror: GitHub `brikmas/agent-shared-context` → `stockmanager/` (docs), `stockmanager/memory-bank/`, and `stockmanager/cursor-to-chatgpt.md`
- SRS: `docs/MASTER-SRS.md`
- Modules: `app-modules/core`, `branches`, `catalog`, `inventory`
- Branch context: `app/Support/BranchContext`
- Planned Phase 2: `app/Support/Money`, `app/Support/Accounting`; modules Suppliers, Purchasing, Accounting

## Demo seed credentials

Only when `APP_ENV` is `local` or `testing` and `SEED_DEMO_DATA=true`:

- `owner@stockmanager.test` / `password` (owner + access-all)
- `cashier@stockmanager.test` / `password` (panel_user, Main branch only)

`DatabaseSeeder` also calls `CatalogDemoSeeder` + `InventoryDemoSeeder` (idempotent; local/testing only):

- Catalog: units PCS/BOX, brands Samsung/Generic, categories, bulk accessories + serialized Galaxy A15 variants with prices
- Inventory: opening stock on `MAIN` and `WH-01` via `RecordOpeningStock` (balances + serials)

Standalone: `php artisan db:seed --class=CatalogDemoSeeder` then `--class=InventoryDemoSeeder` (requires company/branches + roles first).

These seeders refuse to run outside local/testing.
