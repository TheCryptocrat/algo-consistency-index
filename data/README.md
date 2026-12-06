# ACI data dictionary

What every published file of the Algo Consistency Index holds, in what units, and when each day's data is read. This page is generated from `data/README.md` with every print. How each number is computed, the validation record and every dated change are on the methodology page.

## Files

| File | What it holds | Updated |
|---|---|---|
| `aci_latest.json` | The newest print: headline readings and percentiles, Scoreboard, market layer, benchmark-relative and external-panel blocks, validation record | every print |
| `aci_history.csv` | One row per probe day from 2022-01-03: family readings, cost regime, market-layer drift, Scoreboard S, provenance flags | every print (see Revisions) |
| `status.json` | Health of the newest print: steps, data edges, lags, completeness, alerts | every print, also when a print fails |
| `external_panel_history.csv` | Collective2 external panel: daily standardised family return and member counts from 2022-01-03 | every print |
| `external_panel_revisions.csv` | One row per print from 2026-11-04: how far back the external panel's history changed | every print |
| `aci_history_pre_2026-11-05.csv` | The history as published before the revision of 2026-11-05 | kept, never updated |
| `aci_history_pre_2026-11-29.csv` | The history as published before the correction of 2026-11-29 | kept, never updated |
| `README.md`, `index.html` | This dictionary | with every print |

Every earlier version of every file is in the public repository's history: each print is one commit.

## When a day is read (the information boundary)

- **Broker day.** Every date is a broker day: New York time plus 7 hours, so a day closes at 17:00 New York. The history has weekday rows only.
- **The print** starts at 21:45 New York every day, weekends included, and is usually published within the hour. `status.json` gives its start and end (`last_print`).
- **The newest probe reading** (`readings_through`) is the last broker day on which all 17 probe symbols have ticks through the day's close. When the datafeed holds every symbol's last hour by 21:45 that is the print's own day; otherwise it is the day before, or earlier, and the missing day appears at a later print. On the prints from 2026-11-19 to 2026-12-03 the newest reading was the print's own broker day on 10 of 15 prints, one day behind on 4 and two days behind on 1. Each print's lag is in `status.json` (`lag_broker_days`), and days already computed on part of the basket are listed in `aci_latest.json` (`probe_index.pending_days`) until the rest arrives.
- **A published probe row is final.** A probe reading or cost value, once published, does not change when later data arrive (checked at 37 cut-off dates; methodology change log of 2026-11-29). The exceptions are dated data corrections and revisions, each with its size in the change log.
- **The newest market-layer row is provisional.** The drift columns of the newest day use breakout and mean-reversion follow-through over the next 12 hours, which the next broker day completes, so the newest row's `drift`, `drift_TB`, `drift_MR` and their 17-symbol twins change at the next print. Older rows do not.
- **The Scoreboard** uses closed broker days of the live accounts only; a trailing day on which too few accounts have reported is left out (`scoreboard.trailing_sparse_days_dropped`), and past rows can change when the account data source revises a past day.
- **The external panel's** history has weekday rows only (weekend equity changes compound into Monday); its last day is the last closed panel day with at least 5 members; panel label day D closes at 17:00 New York on D+1, and the last 10 weekdays are provisional (`external_panel.provisional_from`).

## Tick sources

- The probes and the market layer are computed from the ticks of 25 symbols; the probe basket is 17 of them.
- Up to 23:59:59 UTC on 30 November 2026 (1 December for the four US index CFDs, bitcoin, ether, CADJPY and CHFJPY) the ticks come from hand exports from Tick Data Suite, read up to a recorded point that is checked against a checksum every night. After that point they come from the Dukascopy datafeed, fetched three times a day. A later export replaces feed days only through a dated, measured revision in the methodology change log.
- From the 2026-12-04 print the feed is kept in the exports' convention: a tick whose bid and ask both equal the previous tick's is left out unless it is the first tick of its broker-clock minute. Checked on 710 of 710 complete November symbol-days: identical tick for tick.
- Bitcoin and ether are stamped an hour apart by the two sources on the US clock-change Sundays (the export's clock changes at 00:00 UTC, the feed's at 02:00 New York). The next such Sunday is 2027-03-14; it matters only if an export covering it replaces feed days.
- The datafeed is often one to two broker days behind on some symbols because the source throttles requests; `status.json` shows each symbol's last day (`tick_feed.symbols`).

## aci_history.csv

One row per weekday from 2022-01-03 through the newest complete day. Values are rounded to 4 decimals; an empty cell means no value that day.

| Column | Meaning | Unit |
|---|---|---|
| `date` | Broker day | YYYY-MM-DD |
| `probe_TB`, `probe_MR`, `probe_SC` | Family probe index: the mean over the family's legs (recipe × symbol × side) of the two-year z-score of the leg's 20-day R per trade minus the random control's R per trade in the same exit geometry; hypothetical, costs included | z |
| `cost_regime` | 20-day mean cost of a random-control trade (published spread, raw-spread excess and commission) over its ATR-sized risk | R per trade |
| `drift` | Regime Drift: Mahalanobis distance of the 10-day mean of 14 standardised market-state features from their 2021–2024 reference, per symbol, averaged over the 25 market-layer symbols | distance |
| `drift_TB`, `drift_MR`, `drift_SC` | The same distance over each family's own subset of the features, on the 25-symbol average | distance |
| `drift17`, `drift_TB17`, `drift_MR17`, `drift_SC17` | The same four on the 17 probe symbols (the panel before 2026-10-27, kept for the live record) | distance |
| `scoreboard_S_TB`, `scoreboard_S_MR`, `scoreboard_S_SC` | Scoreboard S: percentile of the family's momentum M (the live accounts' 20-day mean standardised return over its block-bootstrap standard error) within the family's own history; empty on days the Scoreboard does not show (fewer than 5 active accounts, or an account day not yet complete) | 0–100 |
| `probe_n_symbols` | Probe symbols with a reading that day | count, of 17 |
| `probe_complete` | 1 when every probe symbol has a reading for every leg that day, else 0 | flag |

**Rows with `probe_complete` = 0.** 233 rows, all before 2026-11-05: 220 in 2022, while the basket was building its two-year history (183 days on 15 symbols, 23 on 16, 14 on 11 to 14), and 13 later rows on exchange holidays and short days (2024-12-25 and 2025-12-25 rest on ether alone) and on 2026-10-19 and 2026-10-21 (16 symbols, no GBPCHF ticks). They are published as computed and marked with hollow points on the chart. From the 2026-11-05 row a family reading is published only for a complete day, so every later row has `probe_complete` = 1.

## Revisions

- **Probe and cost columns:** final once published, except dated data corrections and revisions (methodology change log). The history as it stood before the two largest is kept in the `aci_history_pre_*.csv` files.
- **Market-layer columns:** the newest row is provisional (above). A data revision of the ticks moves the drift of the days it covers; each is dated in the change log.
- **Scoreboard columns:** can change on past rows when the live-account source revises a past day.
- **External panel:** the last 10 weekdays are provisional. Every revision is logged in `external_panel_revisions.csv`. A revision older than that window that moves a family's 20-day z by 0.05 or more, or changes a T1-external verdict, gets a dated change-log entry.

## aci_latest.json

| Field | Meaning |
|---|---|
| `methodology_version`, `live_since` | Methodology version; date of the first live print |
| `as_of` | When this print was built (New York time) |
| `status` | `live` |
| `readings_through`, `scoreboard_through` | Broker day of the headline probe readings; last broker day of the Scoreboard |
| `public_url` | The page |
| `probe_index` | Headline probe readings. `date`; `families.TB`, `.MR`, `.SC` with `reading_z` (z, 3 decimals), `percentile_2y` (share of the last 504 readings, the day's own included, that lie strictly below the day's reading, in %), `legs`, `trades_20d` and, for MR, a `caveat`; `cost_regime_R_per_trade`; `symbols` and `n_symbols` (basket and symbols with a reading), `complete`, `complete_rule`, `pending_days`, `reading_variant`, `label` |
| `scoreboard` | Live production accounts by family (coincident and lagging): `n_active`; `breadth` (share of active accounts with a positive net result over the last 5 business days); `mom_mean_z`, `mom_se` and `M` (20-day mean standardised return, its block-bootstrap standard error, and their ratio); `S` (percentile of M in the family's own history); `dd_load` (median across active accounts of the realised drawdown from peak, in units of a 20 % drawdown budget); `kill_count`, `kill_share` (accounts past their SPRT kill line); `accounts`, `date`, `S_history_days` and `S_note` (the history S is ranked in); also `headline_S`, `membership`, `tiers`, `trailing_sparse_days_dropped`, `dd_budget_placeholder` (true: the 20 % budget is a placeholder, not each account's own) and `sprt_calibration_fallback_accounts` (accounts whose kill line is calibrated on their own first 100 trades because no validation win rate and reward-to-risk is on record). A family with fewer than 5 active accounts is not shown |
| `pattern_integrity` | Market layer (descriptive): `reading_date`, `data_through` per symbol, `symbols`, `universe`, `features_z` (25-symbol mean z of each of the 14 features), `drift` and `drift_pct_vs_ref` (percentile against 2021–2024), `family_drift` and `family_drift_pct_vs_ref`, `what_moved` (three sentences), `weighting` (equal) |
| `nowcast`, `multipliers` | Not published (`published` is false), with the reason |
| `validation` | One line per pre-registered test; the full table is on the methodology page |
| `benchmark_relative` | alpha20 by family (descriptive): `reading_z`, `n_scored`, and with 5 or more accounts `median_acct_z20`, `median_alpha20`, `alpha20_p25`, `alpha20_p75`, `share_above_benchmark`; `date`, `definition`, `beta` (1.0, fixed) and `beta_fitted` (false), `window_business_days`, `min_days_active`, `label`, `note` |
| `external_panel` | Collective2 panel (descriptive, hypothetical model accounts): `date`, `members`, `families.TB/MR/SC/ALL` (`members`, `z20`, `percentile_2y`, or a `note`; `days_with_ge5_members`, `first_day_ge5_members`), `source`, `route` (daily equity), `commission_plan` (0 = the default plan), `embargo_days` (none), `label`, `note`, `definition`, `t1_external` (the pre-registered run: verdict, rho, interval, twin, shuffle 95th percentile, blocks, power) and `t1_external_update`, `attrition`, `tag_agreement`, `sensitivity_cohort2022`, `provisional_from` and `provisional_weekdays`, `revision_check`, `history_csv`, `revisions_csv` |
| `disclaimer` | Not investment advice |

## status.json

| Field | Meaning |
|---|---|
| `generated_et` | When the file was written (New York time) |
| `last_print` | `date`, `started_et`, `finished_et`, `status` (ok or failed), `failed_step`, `exit_code`, `steps` (name, seconds, result), `consequence` |
| `last_closed_broker_day` | The broker date most recently closed (17:00 New York) when the print ran |
| `published` | Edges of the numbers on the page: `as_of`, `readings_through`, `scoreboard_through`, `market_layer_through`, `external_panel_as_of`, `provisional_from`. After a failed print these are the previous print's |
| `lag_broker_days` | `readings`, `scoreboard`, `market_layer`: broker weekdays behind `last_closed_broker_day` |
| `probe_completeness` | `date`, `n_symbols`, `of`, `complete`, `pending_days` |
| `tick_feed` | `snapshot_through`, `snapshot_written_et`, per symbol `through`, `lag_broker_days`, `in_probe_basket`; `symbols_lagging_over_2_broker_days`; `last_feed_run` |
| `external_panel` | `as_of`, `provisional_from`, `alive_members`, `refreshed`, `stale_not_refreshed`, `pull_finished_utc` |
| `alerts` | This print's alert events (`event`, `family`, `detail`) |

## external_panel_history.csv

| Column | Meaning | Unit |
|---|---|---|
| `date` | Panel label day (closes 17:00 New York on the next day) | YYYY-MM-DD |
| `TB`, `MR`, `SC`, `ALL` | Equal-weight mean of the members' standardised daily return (each strategy's return over its own trailing 120-day standard deviation, clipped at ±6); empty with fewer than 5 members | z |
| `n_TB`, `n_MR`, `n_SC`, `n_ALL` | Members with a return that day | count |

## external_panel_revisions.csv

One row per print: `print_date`, `print_time`, `base_print` (the print compared with); row counts (`rows_old`, `rows_new`, `rows_added`, `rows_removed`, `rows_revised`, `rows_member_count_changed`) and `oldest_revised_date`; the largest change of a daily family value (`max_abs_change_TB`, `max_abs_change_MR`, `max_abs_change_SC`, `max_abs_change_ALL`); the provisional window (`provisional_from`, `window_published`) and `rows_revised_before_window`; the largest move of each family's 20-day z, in all and from rows older than the window (`max_abs_z20_change_*`, `max_abs_z20_change_from_older_rows_*`); `t1_verdict_changed`, `entry_rule_met` and `method_entry` (1 when a dated change-log entry was written).

## Not published

Account-level data, account logins, strategy names and ids, trade lists and tick data.

## Conventions

- z: standard deviations. R: profit or loss in multiples of a trade's initial risk. Percentiles in %.
- Probe results are hypothetical: frozen textbook recipes replayed on historical ticks with published costs. They are not investment performance.
- Nothing here is a forecast or a sizing instruction; the validation record says why.
