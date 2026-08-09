# Trimtab tool reference — all 15

## Contents
- Access and fallbacks
- Tariffs and classification (4 tools)
- Trade flows (1 tool)
- Studies (1 tool)
- Registry and provenance (5 tools)
- Ships, frozen archive (4 tools)
- Response fields that carry obligations
- Known rough edges

## Access and fallbacks

MCP: `POST https://trimtabist.com/mcp`, JSON-RPC 2.0, no API key, no auth header.
Accept header must allow `application/json, text/event-stream`.

```bash
curl -sS -X POST https://trimtabist.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"tariff_lookup","arguments":{"hs":"9401.61","origin":"China"}}}'
```

REST mirror, plain GET, same data, no key: `/api/trade`, `/api/tariff`,
`/api/tariff-lookup`, `/api/hs-search`, `/api/rulings`, `/api/studies`.
Spec: `/openapi.json`. Bulk: `/series/{slug}.csv` and `/series/{slug}.metadata.json`.

Gateway zone ids, used by several tools:
`us_la_longbeach`, `us_ny_nj`, `us_savannah`, `us_houston`, `us_charleston`,
`us_norfolk`, `us_oakland`, `us_seattle_tacoma`.

## Tariffs and classification

### `hs_search(product, limit?)`
Plain-language product → candidate HTS codes. Searches all 29,845 lines of the current
schedule with full hierarchy. `limit` default 8, max 20.
Returns per candidate: `htsno`, `description_path`, `mfn_rate`, `match`,
`cbp_rulings_on_code`.
`cbp_rulings_on_code` is a confidence signal — a code with many rulings is well-trodden.
**Always verify the candidate with `rulings_search` before quoting a rate against it.**

### `tariff_lookup(hs, origin?)` — the workhorse
`hs` required, 2–10 digits, dots optional. Returns in one call:
- `schedule_revision` — e.g. `2026HTSRev15`. Quote it; the schedule moves.
- `base_rate_lines[]` — `htsno`, `description`, `mfn`, `rate_type`. MFN general rate,
  before any overlay.
- `measures_in_force[]` (only when `origin` given) — `chapter99`, `addon_pct`, `scope`,
  `title`, `evidence`, `federal_register`, `federal_register_mirror`, `first_published`,
  `effective_dates`. **Never sum `addon_pct`.**
  `evidence: "cited"` means the Federal Register document is mirrored;
  `"in the schedule, citation not yet mirrored here"` means the measure exists but the
  citation is not yet held — say so rather than implying a citation.
  The FR mirror exists because the official site gates readers behind a human check.
- `receipts_reality` — `hs6`, `origin`, `last_months[]` with `rate_on_dutiable_pct` and
  `burden_pct`. **This is the answer.** The rest is context.
- `caveats[]`, `see_also[]`, `disclaimer`, `cite`.

### `tariff_burden(origin?, commodity?, months?)`
Paid-rate history, national level, 2017→present. `months` default 24, **max 114**.
`origin` accepts a country name or `"all"`. `commodity` accepts an HS2 chapter name
(furniture, plastics, toys…) or a 2- or 6-digit HS code.
Per month: `consumption_value_usd`, `dutiable_value_usd`, `duty_usd`,
`rate_on_dutiable_pct`, `burden_pct`. Plus `latest` and `window_change`.
`window_change` gives you the honest framing of a move (from-month, to-month, both burdens)
without you computing a percentage change on percentages.

### `rulings_search(query, limit?)`
CBP CROSS classification rulings, 2017→present. `query` = HS code or keywords.
`limit` default 8, max 25.
Returns `corpus_rulings` (8,561), `text_coverage` (1,219 with full text — **14%**),
`coverage_note`, and per ruling: `ruling`, `date`, `collection`, `subject`,
`classified_codes[]`, `modifies[]`, `revokes[]`, `revoked_by[]`, `document`.
**Keyword search only reaches rulings with mirrored full text. A miss is never proof no
ruling exists.** Code search reaches the whole corpus. The precedent graph
(`modifies` / `revokes` / `revoked_by`) is the part general web search cannot give you —
use it to check whether a ruling still stands.

## Trade flows

### `trade_query(origin?, commodity?, gateway?, months?, share_draft?)`
The trade cube: monthly containerised import weight (kg) and customs value (USD) through
the 8 gateways. US Census port-level records, mirrored and revision-tracked, 2017→present;
HS6 detail from 2024 only. `months` default 24, **max 60**.
Returns `query` (echoing resolved `level`: HS2 or HS6), `series[]` with `month`,
`weight_kg`, `value_usd`, `usd_per_kg` — plus:
- `voice` — the house prose style for the answer. Follow it.
- `visualization_brief` — `form`, `palette` (`background #14120F`, `text #EDE7DD`,
  `muted #918879`, `accent_line #E0713F`, `grid #302A23`), `typography` (serif title,
  monospace ticks and final-value label), and style rules: dark ground, zero baseline,
  2px accent line, recessive grid, one measure per chart, **never a dual axis**.
- `share_draft: true` adds a ready-to-post social template. Off by default; opt in only
  when the user wants something to publish.

Declared customs values **exclude the duties themselves** — the ledger's own suggested
caveat clause.

## Studies

### `event_studies(slug?)`
Omit `slug` to list all pre-registered studies with verdicts. With a slug, returns
`title`, `type`, `window`, `verdict`, `url`, `pre_registration`, `what_the_record_shows`,
`falsification`, `chart_hint`.
Slugs include: `hidden-queue`, `red-sea-null`, `india-tariff-suppression`,
`covid-two-phase`, `list3-tariff-diversion`, `ila-strike-daily`, `freight-collapse-2022`,
`covid-queue-formation`, `big-ship-divide`, `24-7-ports-test`,
`shrinking-chinese-invoice`, `vanished-hundred-billion`, `berth-hours-track-imports`,
`india-gsp-2019`, `tariff-wall`, `laptop-exodus`, `ieepa-melted-232-survived`,
`dodge-premium-methods`, `china-coverage-collapse`, `rulebook-versus-receipts`.
Run against 7 years of NOAA/USCG AIS (174,440 vessel stays) and Census port records.
Verdicts of `NULL` and `HYPOTHESIS FAILED` are published deliberately. Quote them.

## Registry and provenance

### `list_instruments(include_suspended?)`
Every instrument and series with grade and trust state. `include_suspended` default true.
Instruments: TT-001 gateway watch (observed, fast), TT-005 customs mirror (reported,
medium), TT-007 vessel registry (reported, slow), TT-008 port ledger (reported, medium),
TT-009 berth queueing (observed, fast), TT-010 duty receipts (reported, medium).

### `describe_series(series)`
**The citation source.** Returns `slug`, `name`, `unit`, `grade`, `horizon`,
`description` (which states the series' own convention), `citation` (the authored citation
string — use it verbatim), `covers.from/.to`, `instrument{}` with source and source_url,
`trust{status, date}`, `publishable_ranges[]`, `attribution`, `note`.
Check `trust.status == "fit"` before quoting.

### `query_series(series, from?, to?, limit?)`
Periods and values. `from`/`to` accept `YYYY-MM` or `YYYY-MM-DD`. `limit` default 2000.
Suspended periods are withheld and counted, never silently dropped. A fully-suspended span
returns `error: "series_suspended"` with `reason`, `finding`, `suspended_window`.

### `check_agreement(series?)`
Recorded cross-instrument checks, their `method`, `description`, `latest{ran_at, passed,
statistic, detail}` and `consequence[]` — the series suspended, from when, why, and the
finding id. Omit `series` for all checks.

### `search_series(query)`
Plain-language search across names, descriptions, instruments and units.

## Ships — frozen archive

Window `2026-07-26T14:44Z → 2026-08-06T14:57Z`. 79,583 events. Disclosed gap
`2026-07-26T17:20Z → 2026-07-27T12:16Z`. Live recording retired 2026-08-08.
Every response carries a `freshness` block (`latest_observation_utc`, `data_age_seconds`,
`data_age_human`, `is_live`) and a `coverage` string. **Read them. `is_live` is `false`.**

### `gateway_conditions(gateway?)`
`at_berth{total, by_class}`, `at_anchor{total, by_class}`, `container_terminals{}`,
`anchored_vessels[]` with `since` and the left-censoring note. Omit `gateway` for all eight.
Vessel classes include `container`, `container(likely)`, `bulk/general(likely)`,
`tug/service`, `passenger`, `other` — AIS type codes cannot distinguish a container ship
from a bulker; terminal geofences can, which is why `(likely)` appears.

### `vessel_status(query)`
Name (partial, case-insensitive) or MMSI. Position, physical state (underway / anchored /
moored) **detected from movement physics, not the crew-set status flag**, gateway zone,
terminal if berthed.

### `has_vessel_berthed(query, since_hours?)`
`since_hours` default 72. Returns `berthed` boolean and `events[]` with `vessel`, `at`,
`gateway`, `terminal`, `queue_wait_min` (often `null`). Arrival truth independent of
carrier milestone codes — this is its point.

### `recent_events(gateway?, type?, hours?, limit?)`
Event types: `ZONE_ENTER`, `ZONE_LEAVE`, `ANCHOR_START`, `ANCHOR_END`, `BERTH_START`,
`BERTH_END`, `DEPARTED`. `hours` default 24, `limit` default 50, cap 200.

## Response fields that carry obligations

| Field | Obligation |
|---|---|
| `caveats[]` | At least the binding one goes into the answer, woven as a clause |
| `disclaimer` | Product-specific answers must carry the not-legal-advice point |
| `cite` / `citation` | Use verbatim; do not paraphrase a citation string |
| `voice` | Write the answer in that register |
| `visualization_brief` | If charting, obey palette, form and typography exactly |
| `freshness.is_live` | If `false`, past tense and a timestamp — no "currently" |
| `coverage` / `coverage_note` | Disclose the limit before the number lands |
| `trust.status` | Anything but `fit` means do not quote |
| `note` on a vessel duration | "lower bound", "left-censored" — say so |
| `evidence` on a measure | `cited` vs citation-not-mirrored are different claims |

## Known rough edges

- `hs_search.description_path` can assemble a misleading hierarchy (9401.61 candidates have
  been seen carrying a motor-vehicle-seating path when the rulings on the code are all
  furniture seating). Cross-check with `rulings_search` before relying on the path.
- Some AIS tools take tens of seconds on a cold call. Allow a generous timeout; do not
  retry into a duplicate.
- A withdrawn series normally returns a clean `series_suspended` payload. One series
  (`tt009.gateway.calls`) currently returns a raw database error instead. Treat any error
  on a series as "not publishable" and report the withdrawal reason from
  `list_instruments` or `describe_series`.
