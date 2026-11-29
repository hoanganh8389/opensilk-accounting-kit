# Examples

Real requests and the commands an agent runs for them with the OpenSilk Accounting Kit. Run from the kit folder; `../my-app` is your project.

## POS to ledger

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need pos-to-ledger
```

Then in `my-app`:

```text
Use the opensilk-accounting skill to post every POS sale and refund to the ledger exactly once. Plan first, ask before installing anything, and report done only when the kernel checks pass.
```

## Online shop + purchases

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need shop-to-ledger,purchasing-inventory
```

Then in `my-app`:

```text
Use the opensilk-accounting skill to post our online orders, refunds and supplier purchases to the ledger, with cost of goods from stock.
```

## Accounting system for a small company

```bash
node tools/opensilk.mjs install-skill --project ../my-app
node tools/opensilk.mjs plan --project ../my-app --need accounting-system
```

Then in `my-app`:

```text
Use the opensilk-accounting skill to set up bookkeeping for a 20-person trading company. Show me what the kernel already does and what we must configure.
```

## What to expect

1. A plan: what is reused (with status), what is not available yet, what will be written for you, blockers.
2. A request for approval before `fetch`, dependency installs or any change.
3. Only the files the plan lists are read from the vendored sources.
4. `verify` and your tests at the end.
