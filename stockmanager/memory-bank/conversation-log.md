# Conversation log

Index of **Cursor chats** — plans, decisions, todos, and ideas.  
Use with **`backlog.md`** (status) and **`activeContext.md`** (current focus).

**Transcript IDs** = chat UUID (no `.jsonl`). Link format: `[Title](uuid)`.

**Agents:** append after substantive sessions.

---

## Quick index (significant chats)

| Topic | Chat | Backlog / status |
|-------|------|------------------|
| ChatGPT concurrency and landed edge-case clarification | 2026-12-27 | docs only; P0 not approved; P1 NOT authorized |
| ChatGPT costing-design review remediation | 2026-12-27 | docs only; P0 not approved; P1 NOT authorized |
| ChatGPT handoff file in shared context | 2026-12-27 | `stockmanager/cursor-to-chatgpt.md`; shared commit `d2e4aba` |
| Standing rule: mirror docs/memory-bank to agent-shared-context | 2026-12-27 | `.cursor/rules/shared-context.mdc` |
| Shared-context upload of costing design | 2026-12-26 | shared commit `cd22fbe` |
| Approved beta costing/periods/landed design | 2026-12-26 | D1–D5 docs only; P0 not approved; P1 NOT authorized |
| Upload review docs to agent-shared-context | 2026-12-26 | shared commit `ee27b4a`; app repo not committed |
| Beta Release Scope proposed + reconciliation | 2026-12-24 | `beta-scope*`; proposed only; P1 NOT authorized |
| Phase 2 P0.6 review round 2 remediation | 2026-12-19 | `phase-2-p0`, `phase-2-u16`; P1 NOT authorized |
| Phase 2 P0.6 six-blocker remediation | 2026-12-16 | superseded by P0.6 round 2 |
| Phase 2 P0.5 five-blocker remediation | 2026-12-16 | superseded by P0.6 |
| Phase 2 P0.4 landed lifecycle remediation | 2026-12-16 | superseded by P0.5 |
| Phase 2 P0.3 final remediation | 2026-12-16 | superseded by P0.4 |
| Phase 2 P0.2 returns/landed remediation | 2026-12-16 | superseded by P0.3 |
| Phase 2 P0.1 accounting remediation | 2026-12-16 | superseded by P0.2 |
| Phase 2 P0 review remediation | 2026-12-16 | superseded by P0.1 |
| Phase 2 P0 blueprint (PHASE-2-PLAN) | 2026-12-15 | superseded by 2026-12-16 remediation |
| Purchasing discovery & §Q decisions approved | 2026-12-15 | `phase-2-discovery` done |
| Align Inventory perms with Filament Shield | 2026-12-15 | `inventory-shield-perms` done (uncommitted) |
| Cursor init + memory bank + push origin | 2026-12-05 | `cursor-init` done |
| Phase 0 architecture plan + implementation | 2026-12-06 | `phase-0-foundation` done |
| Stage 1A blocking review fixes (money + variant ownership) | 2026-12-08 | closed (through Gate 2) |
| Stage 1B Gate 2 final review (concurrency/decimals) | 2026-12-13 | closed through Gate 2 |
| Stage 1B Gate 3 openings & adjustments | 2026-12-14 | closed and pushed `3b34fae` / `b9186e1` |
| Stage 1B Gate 4 transfers & concurrency | 2026-12-14 | pushed `899ee9c` on PR #5 |
| Stage 1B Gate 5 plan + Stage 1 implementation | 2026-12-14 | Stage 1 approved 2026-12-15 |
| Stage 1B Gate 5 Stage 2 StockOpeningResource | 2026-12-15 | Approved; uncommitted |
| Gate 5 Stage 4 approved; Stage 5 plan | 2026-12-15 | S2–S4 approved uncommitted; S5 plan awaiting auth |
| Gate 5 Stage 5 closeout | 2026-12-15 | Local artifacts exist; S5 not authorized |
| Gate 5 Stage 4 approved (dest picker) | 2026-12-15 | Later committed in `4effee1` |
| Gate 5 Stage 5 closeout (authorized) | 2026-12-15 | 171 Pest; no app rem; await review |
| Gate 5 approved — Stage 5 closed | 2026-12-15 | Stage 1B Gate 5 complete; memory-bank commit pending |
| Rename 1B branch off stage-1a-catalog | 2026-12-13 | `stage-1b-inventory` + PR #5; PR #4 closed by rename |

---

## Session notes

### 2026-12-27 — ChatGPT concurrency and landed edge-case clarification

- Read `stockmanager/chatgpt-prompt-to-cursor-final-concurrency-review.md`.
- Clarified `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` only, plus minimum pointers.
- One global lock order; provenance lots with conservation; `valuation_seq` integrity; P5 rejects the whole finalize while U4/C-B9 remain open; C-B10 requires provenance, not aggregate non-negative balances; C-B1 floor residual is strictly less than 1 cent per non-emptying issue.
- No app/migrations/tests/packages/config. Stock Manager repo not committed. P0 not approved. P1 not authorized. Open decisions remain unresolved.
- Mirrored to shared-context commit `7b49d72`, including `stockmanager/cursor-to-chatgpt.md`.

### 2026-12-27 — ChatGPT costing-design review remediation

- Read `stockmanager/chatgpt-prompt-to-cursor-design-review-remediation.md`.
- Refined `docs/BETA-COSTING-ACCOUNTING-DESIGN.md` only, plus minimum pointers in SRS, PHASE-1, PHASE-2, BETA-SCOPE, and memory bank.
- Withdrew “add all landed cents to current receiving-branch on-hand”. Landed cents follow current disposition. `(occurred_at, id)` is not valuation order; recommended `valuation_seq`. Exact arithmetic uses NUMERIC/BCMath.
- Reclassified C-B0/C-B2/C-B4/C-B7/C-S2 and bulk sale COGS. Left C-B1 confirmation, C-B3, C-B6, C-B8, C-B9, C-B10 and all unselected U/B items unresolved.
- No app/migrations/tests/packages/config. Stock Manager repo not committed. P0 not approved. P1 not authorized.
- Mirrored to shared-context commit `8ce0997`, including `stockmanager/cursor-to-chatgpt.md`.

### 2026-12-27 — ChatGPT review prompt in shared context

- Owner: also post the result prompt for ChatGPT in `agent-shared-context` as `cursor-to-chatgpt.md`, and summarize the work for the owner.
- First prompt answers ChatGPT's request for the costing-design review package (complete design, diffs, five-approval consistency, unresolved decisions, Phase 2 sequence / Inventory architecture).
- Standing rule updated in `.cursor/rules/shared-context.mdc`.
- Posted `stockmanager/cursor-to-chatgpt.md` in shared commit `d2e4aba`. App repo not committed. P0 not approved. P1 not authorized.

### 2026-12-27 — Standing shared-context mirror rule

- Owner: from now on, after docs or memory-bank updates, copy those files into `brikmas/agent-shared-context` under `stockmanager/`.
- Recorded in `.cursor/rules/shared-context.mdc` and `project.mdc`. Does not authorize Stock Manager commits.
- 2026-12-26 later upload of the costing design was shared commit `cd22fbe`.

### 2026-12-26 — Approved beta decisions + technical design (docs only)

- Owner approved D1 costing, D2 mandatory bulk cost, D3 additive Inventory GL design, D4 periods in beta, D5 basic landed costs in beta.
- Wrote `docs/BETA-COSTING-ACCOUNTING-DESIGN.md`. Pointers added to SRS, PHASE-1, PHASE-2, BETA-SCOPE-RECONCILIATION. Residual C-* and all unselected U/B items left unresolved.
- No app/migrations/tests/packages/config. No commit/push. P0 not approved. P1 not authorized.
- Earlier the same day: review docs uploaded to `brikmas/agent-shared-context` at `ee27b4a` (that upload is historical; this design update was not re-uploaded).

### 2026-12-24 — Beta Release Scope (proposed)

- Owner shared "Stock Manager — Beta Release Scope": 18 mandatory capabilities (through POS, customers, returns, basic expenses, full double-entry, statements, reconciliations); deferred list (NativePHP/offline, multi-currency, payroll, advanced commissions, warranty claims, installments, advanced analytics, inter-branch settlement, advanced landed-cost credit notes); 6 delivery priorities; acceptance criteria; governance says it does not authorize P1.
- Reconciled against PHASE-2-PLAN / MASTER-SRS. Gaps logged as `beta-scope-*` in backlog: thin-accounting wording, COGS/cost method, GL for existing Inventory flows, tax, statements/period close, mapping open U-decisions.
- Memory bank was stale on U16 (plan says resolved Option A); synced.
- Follow-up task (same day): full reconciliation report written to `docs/BETA-SCOPE-RECONCILIATION.md` (gap matrix, revised gate sequence B0/P1–P9/B1-ACC/B2-INVGL/S1–S6/B9/B10, deferrals, U1–U20 + new B1–B21 impact, risks, acceptance criteria). Full Pest 171/731 green. No app/test/config changes; no commit. P0 not approved; P1 not authorized.

### 2026-12-19 — Phase 2 P0.6 review round 2 (docs only)

- Review verdict on P0.6: NOT APPROVED. Fixed: batch-dependent commercial valuation; posting-level (not layer-level) reversal limit and CHECK-on-SUM claim; PostgreSQL aborted-transaction idempotency recovery; undefined all-zero landed weights.
- Also: canonical supplier ledger schema, allocation integrity, serialization v1, landed return examples by funding source, reversal source vs actual account fields, §12 coverage matrix.
- Raised U16 (OWNER DECISION REQUIRED, blocks P5). The user's prompt was cut off in the §12 idempotency list; remaining coverage was inferred from the blockers.
- No app/migrations/tests/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.6 remediation (docs only)

- Six blockers + consistency: GRNI-only receive; opening AP in supplier_ap_balance; milli-unit commercial returns; FIFO reversal records; posting↔receipt via layers; tie-breakers; supplier_payment_allocations; excluded_disposition; idempotency payload scope.
- No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.5 remediation (docs only)

- Five blockers: landed vs commercial AP; purchase_expense_postings; exact release; exact deferred consume; idempotency-before-validation.
- No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.4 remediation (docs only)

- §6.1 rewritten: pools, lifecycle events, largest-remainder, Ex1–Ex5; U15; no negative delta.
- MASTER-SRS landed sentence synced. Memory bank updated.
- No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.3 final remediation (docs only)

- Finding 1: finalize split inventory/deferred/returned_pre by net-on-hand; no overcapitalize; U14.
- Finding 2: immutable capitalization_* account/JE snapshot for returns.
- Finding 3: §5.3 advance debit↑ credit↓; formulas aligned.
- No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.2 remediation (docs only)

- Finding A: return after payment waterfall GRNI→AP open→advance credit; worked unpaid/partial/full examples; U12 cash refund.
- Finding B: paid freight capitalize Cr expense/clearing not Bank; return reverse mirrors capitalization.
- Finding C: receipt-layer landed_remaining / released_cumulative invariants; multi-partial examples; applied_to_date stays historical.
- §2.1 preserved. No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0.1 independent review remediation (docs only)

- Findings A–D: return landed vs commercial balanced journals; recognition after returns; applied/deferred landed math; supplier `balance_type`.
- Smaller: global idempotency + payload_hash; status list fix; third-party landed creditor; debit openings U10; P7 cutover includes landed.
- New unresolved U9–U11. §2.1 ten decisions preserved. No app/migrations/packages/commit. P1 NOT STARTED / NOT AUTHORIZED.

### 2026-12-16 — Phase 2 P0 review remediation (docs only)

- Independent architecture review → remediate PHASE-2-PLAN ambiguities before P1.
- Resolved in docs: invoice recognition + partial GRNI→AP; landed-cost partial/rounding; return↔receipt traceability; receive atomicity/idempotency; opening cutover; advances; cancel/close/correct; bulk receipt-layer valuation; PostgreSQL reconciliation; min Accounting before POS.
- Fixed broken SRS §15 markdown table; added DB + POS prerequisite notes.
- Memory bank activeContext updated. No PHP/migrations/packages/commit. P1+ still blocked.

### 2026-12-15 — Phase 2 Gate P0 technical blueprint (docs only)

- User approved all ten Discovery §Q architectural decisions.
- Authorized **documentation only**: wrote `docs/PHASE-2-PLAN.md`; clarified MASTER-SRS Purchasing/modules/sequence; PHASE-1 status pointer; memory bank (activeContext, backlog, progress, systemPatterns, conversation-log).
- Clarifications locked in plan: confirm ≠ stock; receive-driven AP/GRNI; receipt batch tables for partial GRN; supplier sub-ledger; `app/Support/Money`; Users in `app/`.
- **Not done:** no PHP, migrations, packages, P1+ implementation, commit/push.
- Next: independent review of PHASE-2-PLAN; explicit auth before P1.

### 2026-12-15 — Catalog + Inventory demo seeders

- User: catalog/inventory empty, hard to add manual data for UI smoke.
- Added `CatalogDemoSeeder` (units/brands/categories/products/variants/prices) and `InventoryDemoSeeder` (openings on MAIN + WH-01 via `RecordOpeningStock`). Wired into `DatabaseSeeder` under `SEED_DEMO_DATA`. Idempotent; local/testing only. Ran successfully locally.

### 2026-12-15 — Align Inventory permissions with Filament Shield

- Problem: Inventory nav hidden for `root`/`owner` — policies used `inventory.view|adjust|transfer` while DB had Shield `ViewAny:Stock*` from generate.
- Implemented: 6 policies + domain Action `can()` strings → Shield CRUD; seeder drops custom view/adjust/transfer, seeds Shield inventory set, syncs `super_admin`/`owner`/`root`; Pest fixtures via `tests/Support/inventoryPermissions.php`.
- Kept custom `inventory.approve-adjustment` for post.
- Verify: Pint; PHPStan 0; Inventory Pest 110/110. Local `RolesAndPermissionsSeeder` + `permission:cache-reset` run.
- Out of scope / not done: commit/push (await ask); Stage 6 / Phase 2.

### 2026-12-15 — Gate 5 approved; Stage 5 closed

- Final acceptance: all Gate 5 areas PASS; no app rem during S5.
- S1–S4 already committed and pushed; origin synchronized.
- Deferred non-blockers unchanged (serial_number uniqueness; access-all inactive-picker idea; concurrency notes).
- Memory-bank closeout docs prepared; commit not authorized by approval message — await separate commit auth. Stage 1B freeze after that. No Stage 6 / Phase 2.

### 2026-12-15 — Gate 5 Stage 5 authorized closeout (stop for review)

- Audited committed S1–S4 Filament vs PHASE-1 §6.10 + Gate 5 plan; no app remediations.
- Pint clean; PHPStan 0; full Pest 171/731. Report: `stage-1b-gate5-s5-final-report.md`.
- No Stage 5 product commit. Review approved afterward.

### 2026-12-15 — Gate 5 Stage 4 approved (active dest picker rem)

- Destination-picker rem approved after source review. Stage 4 fully approved; later committed in `4effee1`.
- Optional non-blocker: access-all inactive picker assertion later (`gate5-s4-access-all-inactive-picker`).
- Stage 5 was not authorized at that moment; no push.

### 2026-12-15 — Stage 4 rem: active destination picker

- Verified `BranchContext::accessibleBranches()` already filters `is_active=true`.
- `destinationBranchOptions()` keeps explicit `where('is_active', true)` + excludes source; Pest regression for inactive membership.
- StockTransferFilamentTest 9 passed; Pint; PHPStan Resource 0. No commit/push.

### 2026-12-15 — Stage 4 auth distinction noted in Stage 5 review

- access-all on dest: `StockTransferPolicy::reverse` true; Filament hides Reverse via `isOperatingSource()`; Action still `runAt(source)`.
- Destination-only test remains the no-source-access denial proof.
- Pointer: `storage/app/agent-tools/stage-1b-gate5-s4-auth-distinction-note.md` + prefer `s4-sources.txt` for Resource/trait/Policy.

### 2026-12-15 — Gate 5 Stage 5 closeout (stop for final review)

- Authorized implement; audit mapped PHASE-1 §6.10 + Gate 5 plan to Pest titles.
- Tests-only rem: null IMEIs allowed (`InventorySchemaConstraintsTest`). Deferred: serial_number uniqueness (Gate 1).
- Pint no rewrites; PHPStan 0; full Pest 170/725. Bundle `stage-1b-gate5-s5-*`. No commit/push.

### 2026-12-15 — Gate 5 Stage 5 plan approved (await implement auth)

- Plan approved with 6 conditions: audit-before-edit; tests-only rem (no Action/Ledger/policy/behavior); capture git status/diff before tools; full PHPStan + Pest; matrix cites real tests; stop for final review.
- Audit must use actual PHASE-1 §6.10 + parent Gate 5 plan.
- Implementation not started; needs explicit: “I authorize implementation of Gate 5 Stage 5 only…”. No commit/push.

### 2026-12-15 — Gate 5 Stage 4 approved; Stage 5 plan prepared

- Stage 4 final verdict: approved (dest-only rem included). Stages 2–4 remain uncommitted.
- Stage 5 implementation plan written: `storage/app/agent-tools/stage-1b-gate5-s5-plan.md` (quality closeout only).
- Stage 5 not authorized to implement. No commit/push.

### 2026-12-15 — Gate 5 Stage 4 rem (destination-only auth test)

- Added dest-only user test: view+transfer, dest membership, no access-all; source creates/dispatches; dest receives; Action bypass denied.
- Bundle refreshed with StockTransferPolicy + Gate 4 transfer Actions. Pest 8 + S1–3 regression; Pint/PHPStan green.
- Stage 5 not started; no commit/push. Stop for rem review.

### 2026-12-15 — Gate 5 Stage 4 complete (stop for review)

- StockTransferResource: from|to BranchContext query; Action-only draft/dispatch/receive/reverse/cancel/delete.
- Dest receive-only UI; source reverse/dispatch; decimal qty spy; Pest 7 + Gate 5 regression 36 total.
- Stage 5 not started; no commit/push.

### 2026-12-15 — Gate 5 Stage 3 remediation (atomicity)

- Outer `DB::transaction` around Update+Replace in EditStockAdjustment; Actions unchanged.
- Regression: replace failure rolls back reason+items; plus compensation/view-post tests.
- Focused Pest 29; Pint + PHPStan green. Stage 4 not started; no commit/push.

### 2026-12-15 — Gate 5 Stage 3 complete (stop for review)

- Stage 2 approved; Stage 3 authorized and implemented: StockAdjustmentResource (Create/Update/Replace/Delete/Post Actions).
- Post gated by approve-adjustment; adjust-without-approve test; decimal + branch isolation.
- Stages 4–5 not started; no commit/push of Stage 2 or 3.

### 2026-12-15 — Gate 5 Stage 2 approved; Stage 1 committed

- Stage 1 committed `123ebc8`. Stage 2 approved with minor non-blocking follow-ups. Stage 3 authorized.

### 2026-12-15 — Gate 5 Stage 2 complete (stop for review)

- Stage 1 approved; Stage 2 authorized and implemented: StockOpeningResource → RecordOpeningStock.
- Decimal-string + idempotency UI tests; BranchContext scoping; update/delete denied.
- Stages 3–5 not started; no commit/push.

### 2026-12-15 — Gate 5 Stage 1 approved

- Final Stage 1 verdict: approved (isolation, SerialUnit Livewire, quality suite).
- Stage 2 authorized separately; commit/push still not authorized.

### 2026-12-14 — Gate 5 Stage 1 verification for final approval

- Source remediations accepted; added SerialUnit Livewire table isolation.
- Verification: focused 11/11; full Pest 143/143; Pint; PHPStan level 5 = 0 errors.

### 2026-12-14 — Gate 5 Stage 1 final remediation (stop for review)

- Explicit BranchContext scoping on Balance/Movement resources; Livewire table isolation + empty-context tests.
- Serial on-hand tightened to `in_stock` + `branch_id` (policy + query).
- Stage 2 still not authorized; no commit/push.

### 2026-12-14 — Gate 5 Stage 1 review bundle shared

- Review kept open pending code inspection; Stage 2 still not authorized.
- Bundle: `storage/app/agent-tools/stage-1b-gate5-s1-*` (index, sources.md, focus.diff, quality).
- Checklist notes (pre-remediation): Balance/Movement list isolation relied on Filament tenant scope.

### 2026-12-14 — Gate 5 Stage 1 complete (stop for review)

- Plan approved; Stage 1 only authorized (read-only resources/policies/HTTP tests).
- Delivered: StockBalance/Movement/SerialUnit policies + Filament list resources; SerialUnit custom tenant query (no `last_branch_id`); Pest 7 green; Pint/PHPStan green.
- Boundaries held: no commit/push; no Gate 2–4 Action/StockLedger changes; Stages 2–5 not started.

### 2026-12-14 — Gate 4 ppr (push + PR update)

- Pushed `899ee9c` to `origin/stage-1b-inventory`; PR #5 retitled for Gates 1–4.
- Gate 5 still not started or authorized.

### 2026-12-14 — Gate 4 committed locally

- User authorized commit after Gate 4 approval.
- Application commit excludes `storage/app/agent-tools/` review artifacts.

### 2026-12-14 — Gate 4 approved (uncommitted)

- User approved Gate 4 implementation after ownership/`runAt` remediations.
- Closeout acknowledged: preserve no commit, no push, no Gate 5 without explicit approval.

### 2026-12-14 — Gate 4 ownership rule fix (uncommitted)

- Source ownership is `branch_id === source` only; `last_branch_id` never establishes ownership.
- Create/replace/dispatch require ownership; receive/reverse skip ownership (in-transit null `branch_id`).
- Tests: sold/in-transit with matching `last_branch_id` rejected on draft; foreign-branch + dispatch paths retained.
- Full Pest 132; Pint + PHPStan 0. No commit/push.

### 2026-12-14 — Gate 4 review remediation (uncommitted)

- `runAt` now calls `assertCanOperate()` before the callback; test proves callback does not run on operate failure.
- Transfer validator separates source ownership vs `in_stock` availability; create/replace reject foreign-branch serials.
- Inventory+Concurrency Pest green; full Pest 129; Pint + PHPStan 0. No commit/push.

### 2026-12-14 — Gate 4 implemented (uncommitted)

- Locked: `runAt(Branch $branch, callable)` only; reverse uses `compensation` at source; `transfer_in` receive-only.
- Actions + Pest + dual-process dispatch/receive concurrency; Pint + PHPStan 0; full Pest 125 green.
- Deferred: multi-process same-serial on two drafts; Gate 3 unique-recovery / draft-vs-post lock-wait.
- Stopped for review; no commit/push; Gate 5 not started.

### 2026-12-14 — Gate 3 closed locally

- User confirmed Gate 3 closed and committed locally (`3b34fae`), then authorized push.
- Pushed `3b34fae` and closeout `b9186e1` to `origin/stage-1b-inventory` (PR #5).
- Multi-process UniqueConstraint recovery test remains a documented follow-up.

### 2026-12-13 — Gate 3 approved

- Review approved remediation; test rename/unit_cost coverage added; multi-process races documented as follow-up.
- Commit authorized; push not authorized; Gate 4 not started.

### 2026-12-13 — Gate 3 review remediation (uncommitted)

- Opening idempotency now requires matching canonical payload (reason + lines); mismatch throws.
- Duplicate bulk `product_variant_id` rejected in openings and adjustments.
- Pest green; no new migration; Gate 4 not started.

### 2026-12-13 — Gate 3 implementation (uncommitted)

- Openings with idempotency key; adjustments purpose/compensation; Action authz; Pest + Pint + Larastan green.
- No Filament; no transfers; no commit; awaiting review.

### 2026-12-13 — Renamed branch to stage-1b-inventory

- Remote rename `stage-1a-catalog` → `stage-1b-inventory` (1A already on `main`; unmerged commits are 1B only).
- GitHub closed PR #4 on rename; opened replacement PR #5 from the new head.

### 2026-12-13 — Closed through Gate 2

- User: all previous stages from Gate 2 inclusive are closed (Phase 0 → 0.5 → 1A → 1B Gates 1–2).
- Gate 3 remains unauthorized / not started.

### 2026-12-13 — Gate 2 closed

- User closed Gate 2. Memory bank updated. Gate 3 not started pending authorization.

### 2026-12-13 — Gate 2 DB-guard order + worker identity check

- Parent `beforeEach`: env + DB-name checks run before seed/TRUNCATE.
- Each worker verifies configured+connected DB is `stockmanager_testing` after bootstrap, before User query.
- Test-only; Pest green; not committed. Gate 3 not started.

### 2026-12-13 — Gate 2 optional concurrency hardening applied

- Durable `.status` JSON markers (`ready`/`ok`/`failed`) retained after `.ready` unlink; parent failure messages include status/detail/exit.
- TRUNCATE requires `APP_ENV=testing` and configured+connected DB name `stockmanager_testing`.
- Test-only; full Pest green; not committed. Gate 3 not started.

### 2026-12-13 — Gate 2 concurrency notes (accepted limitations)

- Notes prompted optional status marker + DB-name TRUNCATE guard; both applied same day (see above).

### 2026-12-13 — Stage 1B Gate 2 test-only hardening

- Stop Symfony workers in `finally` before unlinking sync files; `testing` env guard before TRUNCATE; worker unlinks own `.ready` on exit.
- No production / migration / trigger changes. Concurrency + Inventory + full Pest green. Not committed. Gate 3 not started.

### 2026-12-13 — Stage 1B Gate 2 final review

- Reviewed concurrency handshake, append-only vs test cleanup, DecimalString/BCMath, StockLedger invariants.
- Fixed test-only issues: dual ready + go files; TRUNCATE for cleanup; BCMath movement sum.
- No production StockLedger/trigger/DecimalString defects found requiring code changes.
- Pest focused + full suite, Pint, Larastan 5 all green. Gate 3 not started.

### 2026-12-13 — Stage 1B Gate 1 (scaffold + migrations)

- Approved revised 1B plan; implemented Gate 1 only.
- Inventory module scaffold, BelongsToBranch, reference checker, migrations 200100–200600.
- Stopped for Gate 1 review before StockLedger.

### 2026-12-08 — Stage 1A blocking review fixes

- Fixed decimal-string monetary boundary in `UpsertProductPrice` / `ProductPriceFactory` (reject floats).
- Fixed `PricesRelationManager` to resolve variants via owner product `variants()` only.
- Added Pest coverage; full suite + Pint + Larastan 5 green. No commit; no Stage 1B; no migrations.

### 2026-12-05 — Cursor init / first push

- Initialized Cursor memory bank under `.cursor/memory-bank/` with core files + backlog + conversation log.
- Added always-apply rule `.cursor/rules/memory-bank.mdc`.
- Adjusted `.gitignore` so Cursor rules/memory/skills can be committed while keeping secrets and deps ignored.
- Committed bootstrap Laravel/Filament/Horizon/Boost project and pushed to `https://github.com/brikmas/stockmanager.git`.
