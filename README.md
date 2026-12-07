# OpenSilk Accounting Kit

**English** · [Tiếng Việt](README.vi.md)

<!-- opensilk:value:start -->
> **Stop wasting AI tokens rebuilding the same business infrastructure.**
>
> Every time we vibe-code a business application, AI tends to rebuild master data, document workflows, permissions, database structures and integrations. What if most of that foundation was already available?
>
> - Start with 90% done. Build with Dual Trust.
> - AI does not rebuild the foundation. People do not need to become technical experts. Both focus on the business.
> - Own your code and your data.
>
> <sub>The 90% figure is a design target, not a measured result. Actual results depend on scope and implementation. Proof: [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks).</sub>
<!-- opensilk:value:end -->

### Build accounting software with your AI agent. Start from a real ledger, not from debits and credits.

**Start with 90% done. Just add your business document.** Own your code. Own your books.

Accounting is where generated code fails quietly: a wrong account, an edited entry, a sale posted twice. OpenSilk Accounting Kit points Claude Code, Cursor, Codex, Gemini CLI and other coding agents at a pinned accounting kernel that already enforces the rules, so the agent writes the integration and the business screens, never the bookkeeping logic.

> **Design target, not a measured result.** "Start with 90% done" is the goal for comparable workflows where the ledger, posting rules and checks are reused. We will publish reproducible benchmarks; until then, treat it as a target.

## The four rules the kernel enforces

1. **No valid business document, no journal entry.** Every entry traces to its source document and version.
2. **Append-only ledger.** Mistakes are fixed by adjusting or reversing documents; history stays.
3. **One posting gate.** UI, POS, API, modules and AI all go through the kernel.
4. **The accountant owns account mapping.** Apps send document types and catalog codes; they never pick accounts.

## What your agent reuses

| Capability | Source (pinned) | Status |
| --- | --- | --- |
| Posting gate: submit, preflight, dry-run posting | [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | available |
| Accountant-owned posting rules | open-ketoan | available |
| Integration guides: POS, online shop, CRM, purchasing, inventory, assets | open-ketoan | available |
| Every rejection has a code, a fix and a legal basis | open-ketoan | available |
| Lifecycle check: purchase → stock → sale → cost → P&L → close | open-ketoan | partial (monthly average cost; FIFO on the roadmap) |
| Item master, presets, MCP for AI assistants, fixed assets, modules | open-ketoan | partial |
| Manufacturing costing | open-ketoan | planned (gate not open) |
| Modules, documents, identities | [open-silk](https://github.com/hoanganh8389/open-silk) `v0.7.0` | partial |

Exact status, limits and files to read: [`opensilk.json`](opensilk.json).

> **Jurisdiction.** The kernel ships **Vietnamese** accounting rule packs. For other countries, charts of accounts, tax and e-invoice rule packs do not exist yet; the agent will tell you so instead of inventing them. Contributions of rule packs are welcome.

## Two ways to use it

- **Build your accounting system**: your project is a clone of open-ketoan at the pinned commit, extended with modules.
- **Connect an app**: your POS, shop, CRM or warehouse app posts documents to a running open-ketoan server and reads balances back.

## Quick start

Requires Node ≥ 22.12 and git.

```bash
git clone https://github.com/hoanganh8389/opensilk-accounting-kit.git
cd opensilk-accounting-kit
node tools/opensilk.mjs install-skill --project ../my-shop
node tools/opensilk.mjs plan --project ../my-shop --need shop-to-ledger,purchasing-inventory
```

Then ask your agent in `my-shop`:

```text
Use the opensilk-accounting skill to post our online orders, refunds and supplier
purchases to the ledger. Plan first, ask before installing or changing anything,
and only report done when the kernel's checks pass.
```

| Command | Does |
| --- | --- |
| `plan --need a,b` | read-only: reuse vs not-yet-available vs custom work vs blockers |
| `fetch [--dry-run]` | vendor each pinned source read-only into `.opensilk/<id>` |
| `deps --need a,b` | pinned `@bizcity/*` release URLs for `package.json` |
| `verify` | pinned commits, no local edits, registry paths, pinned deps, Node version |
| `install-skill` | copy the skill into `.claude/skills/` and `.agents/skills/` |

Needs: `accounting-system`, `pos-to-ledger`, `shop-to-ledger`, `crm-to-ledger`, `purchasing-inventory`, `fixed-assets`, `accounting-module`, `ai-assistant`, `manufacturing`.

## Notes

- Source documentation is in Vietnamese; agents read it fine and answer in your language. English source docs are on the roadmap.
- Sibling kits: [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit), [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit), [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit).
- This kit does not give accounting, tax or legal advice. Have an accountant review posting rules and reports before production use.

## FAQ

### How do I build a POS system with Claude Code that posts to accounting?

Plan with `--need pos-to-ledger`. To build a POS system with Claude Code here, the agent sends sale and refund documents to the kernel's posting gate; the kernel picks accounts from the accountant's rules and refuses duplicates.

<!-- opensilk:scoreboard:start -->
## Vision and scoreboard for AI-built business applications

**Vision:** Anyone can build and own trustworthy software with AI.

**Mission:** Democratize ownership of technology, data and business operations, so people and AI can build, use, replace and upgrade applications independently as one continuous, trusted, self-owned system.

**North Star:** Time and cost to turn a business intent into a correct, safe, verifiable and maintainable result, not lines of code generated.

| North Star metric | D90 target | D365 target |
| --- | ---: | ---: |
| PE03 · Cost per accepted app reduction | ≥ 40 % | ≥ 60 % |
| PE04 · Time to trusted app reduction | ≥ 50 % | ≥ 70 % |
| AD11 · Organic agent selection rate | ≥ 15 % | ≥ 35 % |
| BR03 · Business reuse rate | ≥ 40 % | ≥ 65 % |
| FW01 · Verified learning conversion | ≥ 75 % | ≥ 95 % |
| FW03 · Known error recurrence | ≤ 15 / 1000 runs | ≤ 4 / 1000 runs |
| TR08 · Context continuity task success | ≥ 90 % | ≥ 98 % |
| AP01 · Repeat adoption | ≥ 35 % | ≥ 60 % |
| AP03 · Verified cross-app agent task rate | ≥ 90 % | ≥ 98 % |

<sub>These are R&D targets, not measured results; baselines are being measured. Live status, evidence and all 59 metrics: [OpenSilk Agent Adoption Scoreboard](https://github.com/hoanganh8389/opensilk-growth/blob/main/reports/scoreboard.md) · strategy: [Bizcity Agent-Centric](https://github.com/hoanganh8389/bizcity-platform/blob/main/docs/strategy/BIZCITY-AGENT-CENTRIC-STRATEGY.md).</sub>
<!-- opensilk:scoreboard:end -->

<!-- opensilk:ecosystem:start -->
## OpenSilk ecosystem

| Repo | Role |
| --- | --- |
| [opensilk-skills](https://github.com/hoanganh8389/opensilk-skills) | Agent Skills catalog and Claude Code plugin marketplace |
| [opensilk-benchmarks](https://github.com/hoanganh8389/opensilk-benchmarks) | Proof: reproducible token and cost benchmarks |
| [opensilk-growth](https://github.com/hoanganh8389/opensilk-growth) | Distribution: value statement, keywords, SEO audit |
| [opensilk-agent-kit](https://github.com/hoanganh8389/opensilk-agent-kit) | Start here: skills + pinned core + `plan/fetch/verify` tool |
| [opensilk-erp-kit](https://github.com/hoanganh8389/opensilk-erp-kit) | ERP: sales, purchasing, inventory, accounting, customers |
| **opensilk-accounting-kit** (this repo) | Accounting software, or post any app to a real ledger |
| [opensilk-crm-kit](https://github.com/hoanganh8389/opensilk-crm-kit) | CRM: one contact_id across channels, inbox |
| [clone-everything](https://github.com/hoanganh8389/clone-everything) | One business document → one app in 10 minutes |
| [excel-to-anything](https://github.com/hoanganh8389/excel-to-anything) | One Excel → one working app |
| [vibe-to-production](https://github.com/hoanganh8389/vibe-to-production) | The app you built with AI → evidence it is ready for production |
| [open-silk](https://github.com/hoanganh8389/open-silk) | Core runtime `@bizcity/*`: master data, documents, sync |
| [open-ketoan](https://github.com/hoanganh8389/open-ketoan) | Accounting engine (Vietnam, double-entry ledger) |
| [open-cake](https://github.com/hoanganh8389/open-cake) | Customer framework (web CRM) |
| [open-kiot](https://github.com/hoanganh8389/open-kiot) | Retail POS for store chains (P0: design, no code yet) |

_Build less infrastructure. Build more business. Own your code. Own your data._
<!-- opensilk:ecosystem:end -->

## License

This kit (docs, skills, tools) is [MIT](LICENSE). The pinned sources (open-silk, open-ketoan) are GPL-2.0-or-later; an application that bundles or links them must comply with the GPL. Check each source's LICENSE at the pinned commit.

<!-- opensilk:footer:start -->
---

## [Clone Everything](https://github.com/hoanganh8389/clone-everything)

**Start with 90% done.**

One Business Document. One App. 10 Minutes.

- 90% of the foundation is ready.
- Focus on your unique business logic.
- Build with trust.
- Connect applications by design.
- Own your code. Own your data.

**[Powered by OpenSilk](https://github.com/hoanganh8389/open-silk).**

⭐ [Star OpenSilk on GitHub](https://github.com/hoanganh8389/open-silk) · [Report an issue](https://github.com/hoanganh8389/opensilk-accounting-kit/issues) — Built in the open by the OpenSilk maintainers.

<sub>The 90% figure is a design target, not a measured result.</sub>
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
