# Extended worked examples and the Event Atlas index

## Contents
- Example 4: verifying a claim someone else made
- Example 5: sourcing shift, two instruments
- Example 6: the question that has no answer here
- The Event Atlas — every study and verdict
- Failure modes seen in the wild

## Example 4 — verifying a claim someone else made

**User:** "A consultant's deck says Indian container port calls collapsed 45% in 2025. Is
that real?"

```
check_agreement({})
```

Returns CHK-001, comparing `tt002.india.container-calls` against `tt005.india.us-imports`
by correlation. `latest`: `passed: false`, `statistic: 0.233`,
`detail: "r = 0.233 over 24 shared months (2024-07 → 2026-06); threshold 0.5."`
`consequence`: `tt002.india.container-calls` suspended from `2025-03-01`, reason
*"Contradicted by TT-005: US imports from India rose while this series shows a 49%
collapse. Goods cannot reach the US without leaving India."*, finding **F-001**.

```
trade_query({origin: "India", months: 24})
```
to show the physical trade the claim contradicts.

**Correct answer:**

> The collapse is in the instrument, not in the trade. Trimtab suspended that series from
> March 2025 under finding F-001, after a cross-check against US customs records failed:
> correlation of 0.233 over 24 shared months against a 0.5 threshold. US imports from India
> were flat to up across exactly the window the series shows falling 49%, and goods cannot
> reach the United States without leaving India.
>
> One caveat that would rescue both instruments: if Indian container exports to
> destinations *other than* the US fell ~40% while US-bound trade held. That needs EU or
> intra-Asia import statistics, which this rack does not hold — so it stays an open
> alternative, not a rebuttal.
>
> Trimtab US Trade Ledger, finding F-001 (trimtabist.com/trust/findings/f-001), check
> CHK-001 as of 2026-08-08, retrieved 2026-08-09.

The move to learn: **`check_agreement` before you defend or attack a third-party series.**

## Example 5 — a sourcing shift, two instruments

**User:** "Did the China tariffs actually push furniture sourcing to Vietnam?"

```
event_studies({slug: "list3-tariff-diversion"})     # the registered 2019 finding
tariff_burden({origin: "China", commodity: "furniture", months: 24})
tariff_burden({origin: "Vietnam", commodity: "furniture", months: 24})
trade_query({origin: "China", commodity: "furniture", months: 24})
trade_query({origin: "Vietnam", commodity: "furniture", months: 24})
```

Real figures from the burden call for China furniture: January 2026 burden 42.64%, June
2026 burden 28.61% on `duty_usd` of $268,133,237 against `consumption_value_usd` of
$937,227,020, with `rate_on_dutiable_pct` 30.33%.

**Structure the answer as:** the registered hypothesis → what the receipts say each side
paid → what the tonnage did → the caveat that the two layers are different nets → the
falsification the study itself names.

Do **not** compute "duty saved by switching" — that would divide TT-010 nationwide duty
into TT-008 containerised value (violates R8), and it would ignore AD/CVD, which lands
hard on furniture.

## Example 6 — the question that has no answer here

**User:** "What'll the China rate be in September?"

There is no forecast series and no forecasting instrument. The correct answer names what
*is* knowable: measures currently in force with their effective dates from
`tariff_lookup`, the daily Federal Register trail at `/tariff-watch`, and the ruled study
`ieepa-melted-232-survived` — which found that in the 2026 retreat the IEEPA tariffs melted
while the Section 232 tariffs did not. That is a structural fact about which authority is
durable, offered instead of a number.

> I can tell you what is in force and which authorities have proved durable. I can't tell
> you September's rate — the ledger is a record, not a forecast, and it holds no predictive
> series.

## The Event Atlas — every study and verdict

Call `event_studies()` with no slug for the live list. As of retrieval:

| Slug | Window | Verdict |
|---|---|---|
| `covid-two-phase` | 2020-02 → 2021-06 | CONFIRMED |
| `list3-tariff-diversion` | 2018-07 → 2019-12 | CONFIRMED |
| `india-tariff-suppression` | 2025-08 → 2026-05 | CONFIRMED — STRONGER THAN REGISTERED |
| `ila-strike-daily` | 2024-09-24 → 2024-10-11 | CONFIRMED AT DAILY GRAIN |
| `hidden-queue` | 2020-10 → 2022-06 | MECHANISM FOUND — RICHER THAN REGISTERED |
| `freight-collapse-2022` | 2022-05 → 2023-04 | CONFIRMED |
| `covid-queue-formation` | 2020-06 → 2021-02 | CONFIRMED |
| `red-sea-null` | 2023-12 → 2024-05 | **NULL — PUBLISHED AS SUCH** |
| `big-ship-divide` | 2018 → 2024, 65,921 terminal calls | CONFIRMED — SHARPER THAN REGISTERED |
| `24-7-ports-test` | 2018-19 vs 2023-24 | **NULL — THE POLICY LEFT NO TRACE** |
| `shrinking-chinese-invoice` | pre/post 2025, 15.7M HS6 records | CONFIRMED — MECHANISM OPEN |
| `vanished-hundred-billion` | 2024-06 → 2026-05 | CONFIRMED — IT IS PRICE, AND IT IS CHINA |
| `berth-hours-track-imports` | 2018-01 → 2024-12, 672 zone-months | MECHANISM + ONE EXCLUSION |
| `india-gsp-2019` | 2019-01 → 2019-12 | CONFIRMED |
| `tariff-wall` | 2017-01 → 2026-06 | CONFIRMED — WITH A TWIST |
| `laptop-exodus` | 2025-01 → 2026-06 | CONFIRMED |
| `ieepa-melted-232-survived` | 2024-01 → 2026-06 | CONFIRMED |
| `dodge-premium-methods` | 2024-01 → 2026-06 | **HYPOTHESIS FAILED — PUBLISHED AS A METHODS LESSON** |
| `china-coverage-collapse` | 2017-06 → 2026-06 | CONFIRMED |
| `rulebook-versus-receipts` | 2026-06, China, six test codes | CONFIRMED — METHODS RULING |

Three of these are the ones agents most need and least expect:

- **`rulebook-versus-receipts`** — the methods ruling behind hard rule R2. No arithmetic on
  the schedule reproduces the receipts. Cite it whenever a user wants the stickers added up.
- **`dodge-premium-methods`** — a hypothesis the publisher wanted to be true, published as
  failed, with the metric that produced the false positive named. Cite it when someone
  offers a unit-value "dodge premium" as evidence.
- **`red-sea-null`** — a widely assumed effect that does not appear in the record. East
  Coast share held 56–59% flat through the disruption. The arrival-timing channel remains
  open and needs a lag design, not a share design.

Studies can be redrawn live: call `trade_query` with the relevant origin/commodity and plot
to its `visualization_brief`.

## Failure modes seen in the wild

| Failure | What it looks like | Fix |
|---|---|---|
| Sticker arithmetic | "Chinese furniture faces a 159% tariff" | R2 — report receipts; measures do not add |
| Rate laundering | "China pays 30%" with no rate named | R1 — name dutiable vs burden |
| Silent substitution | Waiting-rate withdrawn, so quoting berth-hours instead | R6 — both are withdrawn; report the reason |
| False liveness | "Currently 2 ships at anchor in Savannah" | R7 — "as last observed 2026-08-06T14:57Z" |
| Cross-layer ratio | "Effective duty = TT-010 duty ÷ TT-008 value" | R8 — different nets, never divided |
| Modelled as measured | "1.2m TEU through Savannah" | R5 — TEU is GT ÷ 11, not a measurement |
| Stale citation | Quoting a figure from a prior session | Call the tool; Census revises |
| Ruling absence as proof | "No CBP ruling exists on this" | Only 14% have full text; a miss proves nothing |
| Path trust | Taking `hs_search` hierarchy at face value | Cross-check with `rulings_search` subjects |
