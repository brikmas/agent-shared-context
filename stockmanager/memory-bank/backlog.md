# Backlog — plans, todos, ideas

**Single source of truth** for pending work, future plans, and ideas discussed in Cursor chats.  
Agents: read this at session start (with `activeContext.md`). Update when we discuss plans, todos, or decisions — especially before ending a substantive session.

**Status keys:** `pending` | `in_progress` | `paused` | `done` | `cancelled` | `idea`

**Plan files** (detailed specs) live in **`.ai/plans/`** (gitignored) — linked below. This file is the **index + status**; plans hold implementation detail.

---

## How to update (agents)

1. **New plan or idea** → add a row under the right section; link Cursor plan file or chat if available.
2. **Todo completed** → set status `done`, add completion date, move to **Recently completed** if significant.
3. **Scope change** → edit the row; note the chat date in **Conversation log**.
4. **User says "update memory bank"** → review ALL memory-bank files; refresh this backlog from `activeContext.md` / `progress.md`.
5. **User says "add in todo"** → add a backlog row only; **do not** investigate or implement unless they ask separately.

---

## Pending — high priority

| ID | Item | Status | Notes / plan |
|----|------|--------|----------------|
| `phase-2-p0` | Phase 2 technical blueprint (PHASE-2-PLAN.md) | `in_progress` | 2026-12-19 — P0.6 review round 2 remediated; await re-review; **P1 NOT authorized** |
| `beta-scope` | Baseline Beta Release Scope (multi-branch beta) and reconcile Phase plans | `pending` | 2026-12-24 — reconciliation report [`docs/BETA-SCOPE-RECONCILIATION.md`](../../docs/BETA-SCOPE-RECONCILIATION.md); scope still pending owner approval; new decisions B1–B21 |
| `phase-3-blueprint` | Phase 3 blueprint: sales/POS, customers/AR, registers, sales returns, expenses, statements | `pending` | Recommended in report §4 (B3-BP), parallel to P1–P8; not authorized |
| `docs-commit` | Commit untracked `docs/PHASE-2-PLAN.md` + modified docs/memory bank | `pending` | Risk R9; needs owner commit authorization |
| `shared-context-mirror` | Mirror docs + memory-bank changes to `brikmas/agent-shared-context` | `done` | 2026-12-27 standing rule `.cursor/rules/shared-context.mdc` |
| `cursor-to-chatgpt` | Post ChatGPT review prompt at `stockmanager/cursor-to-chatgpt.md` after substantive design/docs work | `done` | 2026-12-27 concurrency clarification prompt posted; shared commit `7b49d72` |
| `beta-scope-thin-accounting` | Clarify "no temporary accounting" vs PHASE-2 decision #1 / Gate P7 "thin Accounting" wording | `pending` | Wording conflict, not necessarily design conflict |
| `beta-scope-cogs` | Inventory costing D1/D2 | `done` | 2026-12-26 owner-approved; design in BETA-COSTING-ACCOUNTING-DESIGN.md. Residual C-B* still pending |
| `beta-costing-residual` | Confirm remaining costing owner items C-B1/C-B3/C-B6/C-B9/C-B10; accept or replace recommended technical C-B0/C-B2/C-B4/C-B5/C-B7 | `pending` | Blocks P4/P5/P6 implementation; 2026-12-27 design refinement |
| `beta-design-review-remediation` | Address ChatGPT costing-design review findings | `done` | 2026-12-27 docs only; shared commit `8ce0997`; P0 not approved; P1 not authorized |
| `beta-concurrency-clarification` | Clarify lock order, provenance lots, P5 rejection, C-B10 feasibility, C-B1 residual bounds | `done` | 2026-12-27 docs only; shared commit `7b49d72`; P0 not approved; P1 not authorized |
| `beta-scope-inventory-gl` | Additive Inventory GL design D3 | `done` | 2026-12-26 design authorized; account roles C-A2/C-A3 + U5 still pending; implementation not authorized |
| `beta-periods` | Periods + closed-period protection D4 | `done` | 2026-12-26 in beta; C-P* policies still pending |
| `beta-landed` | Basic landed costs in beta D5 | `done` | 2026-12-26; funding/accounts/U13/U14/U17/U18 still pending |
| `beta-scope-tax` | Sales/purchase tax (U1) in or out of beta | `pending` | Not decided by 2026-12-26 approvals |
| `beta-scope-statements` | Define "essential financial statements" (Cash Flow in/out) | `pending` | Period close now in beta (D4); statement list still open |
| `beta-scope-open-decisions` | Map PHASE-2 U5/U9–U14/U17–U20 to beta restricted scope | `pending` | D5 did not approve those restricted paths |
| `phase-2-u16` | U16 owner decision: AP-funded excluded/deferred landed cents | `done` | Resolved 2026-12-19 — Option A (per PHASE-2-PLAN §2.3) |
| `phase-2-p1` | Suppliers module scaffold + schema | `pending` | Blocked on P0 approval + explicit implement auth |
| `phase-2-p2` | Supplier CRUD + opening balance (domain ledger) | `pending` | |
| `phase-2-p3` | Purchase documents draft/confirm + view-costs | `pending` | |
| `phase-2-p4` | Partial receiving + StockLedger purchase types | `pending` | Additive Inventory only |
| `phase-2-p5` | Landed costs | `pending` | |
| `phase-2-p6` | Supplier returns | `pending` | |
| `phase-2-p7` | Thin Accounting + GRNI/AP posting | `pending` | |
| `phase-2-p8` | Supplier payments + allocations | `pending` | |
| `phase-2-p9` | Purchasing/supplier reports + closeout | `pending` | |
| `stage-1b-gate5` | Filament inventory UI + final 1B quality | `done` | 2026-12-15 — Gate 5 closed; S1–S4 pushed; S5 approved |
| `stage-1b-gate5-s1` | Gate 5 Stage 1: read-only resources + policies | `done` | 2026-12-15 — Approved + committed `123ebc8` (pushed) |
| `stage-1b-gate5-s2` | Gate 5 Stage 2: StockOpeningResource | `done` | 2026-12-15 — In `4effee1` (pushed) |
| `stage-1b-gate5-s3` | Gate 5 Stage 3: StockAdjustmentResource | `done` | 2026-12-15 — In `4effee1` (pushed) |
| `stage-1b-gate5-s4` | Gate 5 Stage 4: StockTransferResource | `done` | 2026-12-15 — In `4effee1` (pushed) |
| `stage-1b-gate5-s5` | Gate 5 Stage 5: full quality + closeout | `done` | 2026-12-15 — Approved and closed; docs commit pending |
| `filament-resources` | Filament admin resources for stock entities | `done` | Gate 5 complete; Stage 1B frozen after memory-bank commit |
| `gate5-s4-access-all-inactive-picker` | Optional: inactive dest exclusion under access-all | `idea` | Non-blocking; membership path already covered |
| `admin-user` | Seed / document how to create first admin user | `pending` | |
| `catalog-inventory-demo-seed` | Catalog + Inventory demo seeders for local UI | `done` | 2026-12-15 — `CatalogDemoSeeder` + `InventoryDemoSeeder` |

---

## Pending — plans (linked)

| ID | Plan | Status | Plan file |
|----|------|--------|-----------|
| `phase-2-plan` | Phase 2 Purchasing & supplier ledgers | `in_progress` | [`docs/PHASE-2-PLAN.md`](../../docs/PHASE-2-PLAN.md) (P0) |

---

## Ideas / future (not scheduled)

| ID | Idea | Status | Notes |
|----|------|--------|-------|
| `concurrency-status-marker` | Worker completion/status file for clearer concurrency failure diagnostics | `done` | Applied 2026-12-13 (test-only) |
| `truncate-db-name-guard` | Assert configured DB name is test DB before TRUNCATE | `done` | Applied 2026-12-13; expects `stockmanager_testing` |
| `multi-warehouse` | Multi-location / warehouse stock | `idea` | |
| `stock-alerts` | Low-stock alerts / notifications | `idea` | |

---

## Watch / known gaps

| ID | Item | Status | Notes |
|----|------|--------|-------|
| `horizon-redis` | Confirm Redis + Horizon for non-local envs | `pending` | `.env.example` uses `QUEUE_CONNECTION=database` |

---

## In progress (workspace)

| ID | Item | Status | Notes |
|----|------|--------|-------|
| `phase-2-p0` | PHASE-2-PLAN blueprint + SRS/memory sync | `in_progress` | Docs only; no app code |

---

## Recently completed

| ID | Item | Completed | Notes |
|----|------|-----------|-------|
| `phase-2-discovery` | Purchasing discovery & architecture report; §Q decisions approved | 2026-12-15 | Locked into PHASE-2-PLAN |
| `inventory-shield-perms` | Align Inventory policies/Actions/seeder/tests to Filament Shield | 2026-12-15 | Keep `inventory.approve-adjustment`; 110 Inventory Pest; uncommitted |
| `stage-1b-gate4` | Stock transfers and concurrency | 2026-12-14 | Pushed `899ee9c` on PR #5; Gate 5 not started |
| `stage-1b-gate3` | Opening stock and adjustments | 2026-12-14 | Closed and pushed `3b34fae` / `b9186e1` |
| `closed-through-gate2` | All stages through 1B Gate 2 closed by user | 2026-12-13 | Phase 0 → 0.5 → 1A → 1B G1–G2 |
| `stage-1b-gate2` | StockLedger Gate 2 closed | 2026-12-13 | Branch `stage-1b-inventory` / PR #5 (PR #4 closed on rename) |
| `stage-1b-gate2-impl` | StockLedger + DecimalString + concurrency tests | 2026-12-13 | Commits `a806318` / `39cbdaa` |
| `stage-1b-gate1` | Inventory scaffold + migrations | 2026-12-13 | Commit `7f13b0f` |
| `stage-1a-catalog` | Catalog module + review fixes | 2026-12-13 | Closed with prior stages through Gate 2 |
| `phase-0.5-tenancy` | Filament branch tenancy | 2026-12-13 | Closed with prior stages through Gate 2 |
| `phase-0-foundation` | Modular Core/Branches, Shield, BranchContext, tests | 2026-12-06 | See IMPLEMENTATION-PLAN.md |
| `cursor-init` | Init Cursor + memory bank; gitignore; push origin | 2026-12-05 | |
