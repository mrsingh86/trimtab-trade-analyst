# House rules — the ledger's conventions, verbatim

## Contents
- Grades and clocks
- The two tariff rates
- What the receipts include and exclude
- The de minimis convention
- Structural breaks in the record
- Withdrawn series, and the full current list
- The frozen AIS archive
- The two trade layers and why they are never divided
- Findings, corrections, disclosure
- The verbatim caveat strings

## Grades and clocks

Every series carries a **grade**:

- **observed** — own-recorded live from terrestrial AIS (the aisstream.io receiver
  network); the recording, timestamps and event derivation are the ledger's own.
- **reported** — counted and published by a named body (for the ledger: the US Census
  Bureau).
- **modelled** — derived by an algorithm, **never quotable as a measurement**.

Grades are never mixed silently.

Every series also carries a **clock**: *fast* = days, texture not conclusions ·
*medium* = months, needs corroboration · *slow* = years, safe to build on.

The single modelled quantity that agents reach for most is **TEU**, computed as gross
tonnage ÷ 11 (TT-007 Vessel registry). It is not a measurement and must not be quoted as
one. Containerised weight in tonnes (`tt008.us-gateways.import-weight`) is the measured
alternative.

## The two tariff rates

Verbatim from the ledger:

> Two different rates, and they are not interchangeable. The rate charged is duty divided by
> the part of the shipment that was taxed at all. The rate paid overall is duty divided by
> everything that came in, taxed or not. A duty-free shipment has nothing in the first
> number and drags down the second.

In the tools these are `rate_on_dutiable_pct` and `burden_pct`. Name which one you quoted,
every time. The gap between them is itself a finding — it measures **coverage**, the share
of goods that pay any duty at all. In 2017 more than half of every dollar of Chinese goods
entered duty-free; by mid-2025, seven cents did. The 2025 wave raised the rate *and* ended
the exemptions, and the second half of that sentence is missing from most accounts.
Published as `tt010.china.dutiable-share` and studied at `/atlas/china-coverage-collapse`.

## What the receipts include and exclude

Verbatim:

> These figures are the regular tariffs counted when each shipment cleared customs. They
> leave out anti-dumping and countervailing duties — extra duties aimed at one product from
> one country, decided case by case, tracked at tariff watch — and customs processing fees.
> Refunds ordered afterwards (like the 2026 court-ordered IEEPA refunds) are not subtracted.

If the user's real question is **landed cost**, this exclusion is material and must be
stated, not buried. AD/CVD orders can exceed the regular duty several times over on the
products they touch. Point to `/tariff-watch`.

## The de minimis convention

Verbatim:

> Parcels under $800 used to clear without a customs entry at all, so before the 2025 rule
> change they are simply absent from this record for China — a bookkeeping break, not a
> trade event.

> Those low-value parcels now clear under one catch-all code (999995), with their duty
> collected outside this series. We include them in the overall rate; excluding them raises
> recent China figures by roughly 1.2 points. **State the convention when quoting.**

The `describe_series` entry for `tt010.china.burden` states it as: *"Convention: includes
de minimis code 999995 (recorded at zero duty); excluding it raises recent China figures by
about 1.2 points."* Reuse that phrasing.

## Structural breaks in the record

- **2022 HS renumbering.** The international code list was renumbered in 2022, so a long
  series can jump at that boundary for bookkeeping reasons. Never read a 2021→2022 step as
  a trade event without checking.
- **De minimis, 2025.** As above — an absence that becomes a presence.
- **Census revisions.** Census revises prior months and **its own revision stamp is broken**
  (it returns 0 on every row the ledger holds). The mirror therefore detects restatements
  by comparison and archives the prior value before adopting the new one. This is why a
  retrieval date belongs in every citation.
- **Census country groupings.** Census ships overlapping groupings (APEC, OECD, Pacific
  Rim) in the same response as countries. Summing them overcounts roughly threefold. The
  ledger uses grand-total rows for totals and detail rows for country breakdowns.

## Withdrawn series

A series that cannot currently be trusted is **withdrawn**: its page stays up stating why,
and its data is not served. Withdrawn series return **409 with the reason and the finding
reference, not 404** — over MCP, an error payload with `error: "series_suspended"`,
`reason`, `finding`, `suspended_window`. *A correction is worth publishing.*

Currently withdrawn, with the reason to quote:

| Series | Reason |
|---|---|
| `tt001.us-gateways.anchor-wait` | SUPERSEDED — crew-set NavigationalStatus and the old state machine, both disproven 2026-07-30. The status field recorded 153 anchor events against 3,273 berth events because crews rarely set it. |
| `tt001.us-gateways.arrivals` | SUPERSEDED — same cause; the state machine split single calls into fragments on speed noise. |
| `tt001.us-gateways.berth-stay` | SUPERSEDED — same cause. |
| `tt008.commodity.containerisation-import` | COVERAGE INCOMPLETE — 2010–2023 backfill still loading; a 38%→63% apparent rise is indistinguishable from the loading artifact. |
| `tt008.gateway.containerisation-import` / `-export` | COVERAGE INCOMPLETE — same cause. |
| `tt008.commodity.unit-value-hs6` | COVERAGE INCOMPLETE — HS6 is fetched on demand, ~12.6× the rows of HS2; archive holds a single HS6 month for two ports. |
| `tt008.gateway.value-density-import` | LEVEL ONLY. Comparable across ports in a given month; its movement over time is a mix index wearing a price label. |
| `tt008.gateway.value-density-scissor` | MOVEMENT NOT YET INTERPRETABLE. The level is sound — every gateway imports goods worth more per kilo than it exports — but the 2.03→2.02→1.83 move is indistinguishable from a commodity-mix shift. Publishing the trend would revive the bias Census abandoned the method for in 1989. |
| `tt008.revisions.count` / `.lag-days` / `.magnitude` | NO OBSERVATIONS YET — 20,618 entries, all backfills, zero genuine restatements. A weekly re-sync of the last six months now runs each Friday. |
| `tt009.gateway.anchor-wait-hours` | RIGHT-CENSORED AND THIN — 44 of 206 calls anchored but had not berthed when the window closed, and those are the longest waits. Only 92 of 1,241 observed anchor hours (7%) verified as queueing. |
| `tt009.gateway.berth-hours` | WINDOW-CLIPPED — 34% of berth hours sit in stops reading the full archive length, where a genuine container call runs 12–48h. |
| `tt009.gateway.waiting-rate` | THREE OPEN BLOCKERS — right-censoring; no reconciliation against the World Bank CPPI annex; fleet-mix check unrun. |
| `tt009.gateway.calls` | Currently erroring rather than returning a clean suspension payload. Treat as not publishable. |

Published and fit: `tt001.us-gateways.cargo-worked`, `tt005.india.us-imports`,
`tt008.us-gateways.import-weight`, `tt010.china.burden`, `tt010.china.dutiable-share`,
`tt010.china.rate-on-dutiable`, `tt010.national.duty`.

**Always re-check with `list_instruments` or `describe_series` — this table is a snapshot,
and series are lifted as their blockers clear.**

## The frozen AIS archive

Verbatim from the `coverage` field:

> LIVE RECORDING RETIRED 2026-08-08: the aisstream.io-fed live recorder proved too
> unreliable to serve as an instrument (multi-day upstream outages) and was retired rather
> than served as false liveness. The recorded archive is frozen and disclosed:
> 2026-07-26T14:44Z to 2026-08-06T14:57Z, 79,583 events, 8 US container gateways (gap
> 2026-07-26T17:20Z→2026-07-27T12:16Z, disclosed). Live tools return last-observed state
> from the frozen archive with honest timestamps. The ship-tracking instrument of record is
> the public NOAA/USCG AIS archive (2018→, historical), which underlies all published
> studies.

Method notes worth carrying into answers:

- Mooring is detected from **position spread, not the crew-set status flag**. A ship at
  anchor swings through a wide arc; a berthed ship is held by mooring lines.
- Tugs and ferries are excluded by hull characteristics — both fooled earlier filters.
- AIS type codes cannot distinguish a container ship from a bulker; terminal geofences can.
  Hence `container(likely)`.
- Durations are **left-censored** by observation start — lower bounds, not measurements.
- Mid-ocean is not covered. Eight US gateway zones, plus Indian ports recorded with little
  or no terrestrial coverage.

## The two trade layers

Verbatim:

> Scope: goods cleared into the US market — by sea, air and land, nationwide. A wider net
> than the sea-container figures elsewhere on this site, which is why the two are never
> divided into each other.

TT-008 port ledger = containerised sea cargo, 8 gateways, port of unlading verified
(landlocked ports report zero vessel weight).
TT-010 duty receipts = all modes, nationwide, imports for consumption.

Do not compute an effective tariff rate by dividing TT-010 duty into TT-008 value. Do not
present gateway trade as US total trade.

## Findings, corrections, disclosure

**F-001** — IMF PortWatch's Indian port-call series is unfit for publication from March
2025. The 40–49% collapse it reports between mid-2025 and March 2026 did not happen in the
physical trade; US customs declarations show imports from India flat to strongly up across
the same window, and goods cannot reach the United States without leaving India.
*Falsified by:* evidence that Indian container exports to non-US destinations fell ~40%
while US-bound trade held up — which would make both instruments right, and requires a
third source the rack does not yet hold.

Corrections are published **with the size of the error**. Retraction is a public, reasoned
status — never deletion.

Disclosure, verbatim:

> Published by Mrigank Singh, who runs an India–US freight forwarder. That is an economic
> interest in this subject, stated here rather than buried: findings that flatter that
> business get more scrutiny before publication, not less.

State it on India-corridor and freight-forwarding answers.

## The verbatim caveat strings

These arrive in `caveats[]` on tariff responses. Weave the binding one into a clause;
do not staple all six.

1. "These figures are the regular tariffs counted when each shipment cleared customs. They leave out anti-dumping and countervailing duties — extra duties aimed at one product from one country, decided case by case, tracked at tariff watch — and customs processing fees. Refunds ordered afterwards (like the 2026 court-ordered IEEPA refunds) are not subtracted."
2. "Two different rates, and they are not interchangeable. The rate charged is duty divided by the part of the shipment that was taxed at all. The rate paid overall is duty divided by everything that came in, taxed or not. A duty-free shipment has nothing in the first number and drags down the second."
3. "Parcels under $800 used to clear without a customs entry at all, so before the 2025 rule change they are simply absent from this record for China — a bookkeeping break, not a trade event."
4. "The international code list was renumbered in 2022, so a long series can jump at that boundary for bookkeeping reasons."
5. "Scope: goods cleared into the US market — by sea, air and land, nationwide. A wider net than the sea-container figures elsewhere on this site, which is why the two are never divided into each other."
6. "Those low-value parcels now clear under one catch-all code (999995), with their duty collected outside this series. We include them in the overall rate; excluding them raises recent China figures by roughly 1.2 points. State the convention when quoting."

And the standing disclaimer:

> "Statutory information as published, plus measured receipts. NOT customs or legal advice;
> classification and duty liability are determined at entry — verify with a licensed broker
> or CBP."
