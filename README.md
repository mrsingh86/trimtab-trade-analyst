# trimtab-trade-analyst

An agent skill for the **Trimtab US Trade Ledger** — the open instrument for what US
importers actually paid at the border.

The ledger is free, CC BY 4.0, and needs no API key. This skill is the method that turns it
from fifteen endpoints into an analyst: which tool to reach for, which conventions bind a
number, and which questions to refuse.

## What it covers

- **Tariff receipts, 2017→present.** Monthly duty collected, dutiable value and consumption
  value by origin and commodity, reconciled against US Treasury customs receipts.
- **The rulebook.** Current HTS base rates, plus Section 301 / 232 / IEEPA measures in
  force with Federal Register citations and mirrors.
- **Classification.** Plain-language product → HTS candidates; CBP CROSS rulings with the
  precedent graph (what each ruling modifies or revokes).
- **Trade flows.** US Census port-level containerised imports by origin, commodity and
  gateway across eight US container ports.
- **Ships.** A frozen, disclosed 2026 AIS archive of berthings, anchorings and departures.
- **Pre-registered studies.** Twenty event studies of US trade shocks 2018–2026 —
  including the nulls and the one hypothesis that failed.

## Install

**Claude Code / Claude Desktop**

```bash
git clone https://github.com/trimtabist/trimtab-trade-analyst.git \
  ~/.claude/skills/trimtab-trade-analyst
```

Or via the plugin marketplace:

```
/plugin marketplace add trimtabist/trimtab-trade-analyst
/plugin install trimtab-trade-analyst@trimtab
```

**Connect the data** (the skill is the method; the ledger is the data)

- Claude: [one-click connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Trimtab%20Ledger&connectorUrl=https%3A%2F%2Ftrimtabist.com%2Fmcp)
- ChatGPT: [Trimtab Ledger GPT](https://chatgpt.com/g/g-6a754f33d0288191bbdf2a2d5bb33c6b-trimtab-us-trade-ledger)
- Anything else: `POST https://trimtabist.com/mcp`, JSON-RPC 2.0, no key.
  REST at `/api/*`, spec at `/openapi.json`.

**Other harnesses** — paste [AGENTS.md](AGENTS.md) into your system prompt. It is the same
rules compressed to ~330 words.

## Why a skill and not just tool descriptions

The tools return honest data. The skill stops an agent from dishonestly summarising it.
Three specifics it prevents:

- **Adding up the stickers.** Chapter 99 is where the trade war keeps its overlays. On
  upholstered seating from China they nominally run +34% to +100%, eight of them at once.
  They do not add. The receipts say 41.1% on dutiable value. No arithmetic on the schedule
  reproduces that, and the ledger has a ruled study saying so.
- **Quoting one rate as "the" rate.** Duty ÷ taxed value and duty ÷ all value are different
  numbers with different meanings, and the gap between them is itself the story of the 2025
  wave — which raised rates *and* ended the exemptions.
- **Routing around a withdrawal.** Twelve series are currently withdrawn with published
  reasons. An agent that quietly reaches for a neighbouring series has undone the point of
  publishing the reason.

## Structure

```
trimtab-trade-analyst/
├── SKILL.md                      # workflows, 10 hard rules, citation, catechism, 3 examples
├── AGENTS.md                     # ~330-word system-prompt pack for non-skill harnesses
└── references/
    ├── tools.md                  # all 15 tools, every parameter and response field
    ├── house-rules.md            # conventions verbatim, withdrawn-series table, findings
    └── worked-examples.md        # extended transcripts, Event Atlas index, failure modes
```

## Provenance

Data: **CC BY 4.0**, Trimtab US Trade Ledger. Every series ships its own citation string at
`/series/{slug}` and a `.metadata.json`. Corrections are published with the size of the
error; retraction is a public, reasoned status, never deletion.

Published by [Mrigank Singh](https://mriganksingh.ai), who runs an India–US freight
forwarder — an economic interest stated rather than buried. Findings that flatter that
business get more scrutiny before publication, not less.

Skill text CC BY 4.0. Corrections: mrigank@trimtabist.com
