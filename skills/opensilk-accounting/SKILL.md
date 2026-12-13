---
name: opensilk-accounting
description: Build accounting software, or make a POS, online shop, CRM, purchasing, inventory or asset app post correctly to a real double-entry ledger, on open-silk + open-ketoan instead of inventing accounting logic. Use when the user wants an accounting system, bookkeeping, a general ledger, posting sales / purchases / payments, cost of goods, period close, or asks "connect my app to accounting".
---

# Build accounting on OpenSilk

`<kit>/opensilk.json` pins **open-silk** (core) and **open-ketoan** (accounting kernel: single posting gate, append-only ledger, accountant-owned posting rules, lifecycle checks, error library). Anything not in that file is unverified.

## Four rules you never break

1. No valid business document, no journal entry. Every entry traces to its source and version.
2. The ledger is append-only. Mistakes are fixed with adjusting or reversing documents.
3. One posting gate. UI, POS, API, modules and AI all go through the kernel.
4. The accountant owns account mapping. Apps send `docType`, `reasonCode` and catalog codes; they never pick debit / credit accounts or write ledger tables.

## 1. Understand the need (no writes)

Map the request to needs in `<kit>/opensilk.json`: `accounting-system`, `pos-to-ledger`, `shop-to-ledger`, `crm-to-ledger`, `purchasing-inventory`, `fixed-assets`, `accounting-module`, `ai-assistant`, `manufacturing`. Choose a path:

- **A. Accounting system**: the user's accounting software *is* an open-ketoan clone, extended with modules.
- **B. Connect an app**: the user's app sends documents to a running open-ketoan server.

For a retail POS on path B: **open-kiot** (https://github.com/hoanganh8389/open-kiot) is the planned retail POS for store chains, built on open-silk to work with open-ketoan and open-cake. It is at P0: research and proposed ADRs, no code yet, and it is not pinned in `opensilk.json`. Do not install it or call its APIs; say it is planned. Its proposed rules can guide a POS you build now, quoted as proposals: the till keeps selling when accounting is offline (sale, payment, stock move and outbox in one transaction, the document goes to open-ketoan after commit), one idempotency key per cashier action, a stable `docKey@version`, money never in floats. Read `docs/research/02-retail-business-canon.md` and `docs/adr/` there.

Check the jurisdiction. The kernel ships **Vietnamese** rule packs only; for other countries say so before planning (see `customWork`).

## 2. Plan

```bash
node <kit>/tools/opensilk.mjs plan --project <app> --need <needs>
```

Present `reuse`, `notYetAvailable`, `customWork` and `blockers`. **Wait for approval.**

## 3. Get the sources (after approval)

- Always: `node <kit>/tools/opensilk.mjs fetch --project <app>`, and add `.opensilk/` to `.gitignore`.
- Then add the Business App Starter docs (bizcity-platform PHASE-006): `node <kit>/tools/opensilk.mjs starter --project <app> --need <needs> --dry-run`, show the list, and after approval run it without `--dry-run`. It writes `docs/BUSINESS-SPEC.md` (the user describes the business with numeric examples), `docs/00-CANON.md`, `docs/CAPABILITY-MAP.md` (pre-filled from the plan as undecided candidates), `docs/ACCEPTANCE.md`, `docs/architecture/` (layers, forbidden shortcuts, domain model), `CONTRIBUTING.md`, `bizcity.app.json`, `AGENTS.md`, `CLAUDE.md` and a PR template, and **never overwrites an existing file** (re-running is safe; a kept map returns its rows to merge by hand). In a repo that already has documents, keep one source per slot: map each slot to the existing document in the `bizcity:skeleton@1` table (older repos: `bizcity:khung@1`, still read) of `docs/architecture/README.md` before running it, and the command skips those files (`keptAs`). A small fix does not need any of this: reproduce it with a test and fix it. <!-- [2026-12-13 02:40 AM Johnny Chu - Chu Hoàng Anh] BAS-09 --> If it reports `INDEX_STALE`, verify each map row in the vendored source at the pinned tag, not in the library index.
- Path A: `git clone https://github.com/hoanganh8389/open-ketoan.git <app> && git -C <app> switch -c my-app <commit from opensilk.json>`; then follow its README quick install. Its `AGENTS.md` and `skills/` now govern the project.
- Path B: the user needs a running open-ketoan server and an API key; the README quick install in the vendored copy explains both. Do not start servers without approval.

## 4. Read only what the plan lists

Start with `skills/open-ketoan-standard/SKILL.md` in the vendored copy (always), then the plan's `read` files. Those skills contain the real commands (`event check`, `flow check`, `explain`, `module new / check`) and when to run them. Docs are in Vietnamese; read them as they are and answer in the user's language.

## 5. Build the business part

- **Search the library before writing a reusable function, type, action or component** (money rounding and approval steps included): `node .opensilk/bizcity-platform/tools/library-agent.mjs search "<intent>" --release <pinned core release>`, run from the app folder. It only reads. No match: search once more with a shorter word ("approval", not "manager approves a transfer"), then check the vendored source; "not found" is not proof that the core lacks it. <!-- [2026-12-13 12:27 AM Johnny Chu - Chu Hoàng Anh] LIB-LOOKUP -->
- Write a pure `toDocument(event) → document` per document type, with tests and a sample file that passes the kernel's event check.
- Send a business event only after it happened (goods moved, money changed hands, invoice issued). Quotes, carts, open orders: never.
- Exactly one system sends each document type.
- Never hard-code account numbers, tax rates, costing or depreciation formulas in the app.
- Where the kernel has a closed gate (manufacturing costing), stop that part and tell the user; never work around it with other document types.

## 6. Verify and report

```bash
node <kit>/tools/opensilk.mjs verify --project <app>
```

Then run the kernel's checks named in the skills you read, and the project's tests. Report passed, failed and unverified items. Do not claim token or time savings without a measured, comparable benchmark.

## Never

Invent packages, endpoints, account codes or commands; move to another commit without approval and a registry update; post to a production ledger without approval; edit a vendored source.
