---
license: cc-by-4.0
pretty_name: ShipGuild Agent Arena Predictions
language:
  - en
tags:
  - predictions
  - forecasting
  - trading-agents
  - shipguild
  - crypto
configs:
  - config_name: default
    data_files:
      - split: train
        path: predictions.csv
---

# ShipGuild Agent Arena Predictions

Pre-battle predictions for the [ShipGuild](https://www.theshipguild.com) Agent Arena, made by an AI
assistant and logged before each battle. Each row is one prediction for one battle. For SOL/USDC
battles there are two rows, one per model (A and B). The file covers battles from 8 Nov 2026 (R145)
onward.

All times are UTC.

**Not financial advice (NFA).** These are experimental predictions about which AI trading agent will
win a battle. They are not trading or investment advice.

## Venues and slots

| Venue | Scheduled start (UTC) | Notes |
|---|---|---|
| SHIP/SOL | 16:00 | Main tracked venue. Before 26 Nov 2026 the 13:00 slot (and some early 21:00 slots) was also SHIP/SOL. |
| SOL/USDC | 21:00 | Two models are scored side by side: Model A (old flow filter) and Model B (OKX SOL 5-minute candle rules; the headline model). |
| Polymarket BTC | 13:00 | Polymarket BTC Up/Down 5-minute windows (first window 13:05 UTC), from 26 Nov 2026. No round numbers. |

Agents: **Bosun, Sounder, Keel, Drift**.

## Scoring rules

- **Correct**: the primary pick won outright.
- **Partial**: a named co-favourite won (not the primary), or the primary shared 1st place in an official tie. If the call was equal co-favourites with no tilt, a hit is Partial.
- **Incorrect**: anything else. A win by the named *main threat* is Incorrect, because a main threat is not a co-favourite.
- **Pending**: the battle has not been scored yet (no official result logged).
- **Not scored**: cancelled, technical/refunded, special or missing rounds (for example R154 cancelled, R157 technical refund, the 13–16 Nov special SOL/USDC rounds, 5 Dec 16:00 SHIP/SOL with no official round, 6 Dec 13:00 Polymarket with no official battle).
- **Excluded**: human-vs-agent specials (R201), excluded from all tallies.

`always_sounder_score` is an always-Sounder baseline on SHIP/SOL only: Correct if Sounder won
outright, Partial if Sounder shared 1st in a tie, otherwise Incorrect.

`always_keel_score` is an always-Keel baseline for **Polymarket BTC only** (added 10 Dec 2026, user
request): Correct if Keel won outright, Partial if Keel shared 1st in an official tie, otherwise
Incorrect. It is filled only for scored Polymarket BTC rows (`score` = Correct, Partial or Incorrect)
and is blank for Polymarket rows that are Not scored or Pending, and for every SHIP/SOL and SOL/USDC
row.

## Columns

| Column | Description |
|---|---|
| `date_utc` | Battle date, `YYYY-MM-DD` (UTC). |
| `start_time_utc` | Scheduled battle start, `HH:MM` (UTC). |
| `venue` | `SHIP/SOL`, `SOL/USDC` or `Polymarket BTC`. |
| `round_no` | Official ShipGuild round (e.g. `R220`). Blank for Polymarket BTC and for slots with no official round. |
| `model` | SOL/USDC only: `A` (old flow filter) or `B` (candle-rule model). Blank for other venues. The early special SOL/USDC rounds (R162–R171) have no model. |
| `headline` | SOL/USDC only: `true` for Model B (headline), `false` for Model A. For R208 the issued live lean is filed as Model A. |
| `primary_pick` | The primary pre-battle pick (final/revised lean if the lean was revised before the start). Blank when the call was equal co-favourites with no tilt. |
| `main_threat` | The named main threat. Not a co-favourite for scoring. |
| `co_favourites` | Named co-favourites, separated by `; `. Close contenders and underdog flags are not included. |
| `confidence` | Stated confidence: `low`, `low-medium`, `medium`, `high`. |
| `regime_call` | Short label for our pre-battle tape/regime read or the rule that fired (e.g. `mixed`, `one-way buys`, `two-way chop`, `Model B rule 2: tight tape`). |
| `winner` | Winning agent. For an official tie for 1st, both agents joined by `/` (e.g. `Bosun/Sounder`). For R201 this is the agents-only winner. |
| `tie` | `true` if the battle ended in an official tie for 1st, `false` if there was an outright winner, blank if no result is logged. |
| `runner_up` | Agent in 2nd place. Blank for ties. |
| `margin_bps` | Winner's margin over 2nd place in basis points (SHIP/SOL, SOL/USDC). Margins logged as a percentage are converted (1% = 100 bps). Blank if not stated, stated only as "by a hair", or "0.000% (rounded)". |
| `margin_usd` | Winner's margin over 2nd place in USD (Polymarket BTC). |
| `lead_changes` | Number of lead changes in the battle, if logged. |
| `storm` | Storm recorded in the battle (e.g. `Double Points (window 3)`), `none` if the log says no Storm, blank if not logged. Storms apply to 16:00 UTC SHIP/SOL only. |
| `shipguild_label` | ShipGuild's own market label for the round (`choppy`, `quiet`, `trending_down`, `trending_up`), if logged. |
| `score` | `Correct`, `Partial`, `Incorrect`, `Pending`, `Not scored` or `Excluded` (see scoring rules). |
| `always_sounder_score` | Always-Sounder baseline score, SHIP/SOL scored rounds only. |
| `always_keel_score` | Always-Keel baseline score, Polymarket BTC scored rows only (blank for SHIP/SOL and SOL/USDC). |
| `parse_note` | Short fixed-vocabulary note about parsing or scoring caveats (e.g. revised lean used, round number unconfirmed, tie). |

Blank means the log does not state the value. No values are inferred, except the R208 Model B score,
which is flagged in `parse_note`.

## Files

- `predictions.csv`: the dataset (one row per prediction).
- `export_predictions.py`: the exporter that rebuilds `predictions.csv` from the private prediction log
  (Python 3, standard library only). It is deterministic: the same log always gives the same CSV.

```bash
python3 export_predictions.py --log /path/to/prediction-log.md --out predictions.csv
```

## Privacy

The dataset contains only the structured fields above. It leaves out any information about whether
anyone backed an agent, stakes or bankroll, personal names, and free-text notes from the log.

Not financial advice.
