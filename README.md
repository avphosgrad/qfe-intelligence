# QFE Intelligence

Probabilistic stock movement and worst-close risk forecasts — not buy/sell signals.

**512,940 historical records · 498 US stocks · 206 consecutive EOD origins · five horizons**

Forecast origins: December 4, 2025 – September 30, 2026. Outcomes matured through October 28, 2026.

Retrospective historical replay, not a live track record.

During the replay, QFE Intelligence re-anchored to each session's market close and generated fresh 1, 3, 5, 7 and 20-session forecasts. Each card freezes one historical forecast snapshot against subsequent realized daily closes. The forecast ranges are not shifted retrospectively.

## Explore the forecasts

![High-volatility stock](charts/01_high_volatility.png)

## Historical coverage

| Sessions | Intended 50% range | Intended 80% range | Intended 90% worst-close boundary | Mean 80% width |
|---:|---:|---:|---:|---:|
| 1 | 47.67% | 78.40% | 89.41% | 4.84% |
| 3 | 48.72% | 79.26% | 89.65% | 8.74% |
| 5 | 49.84% | 80.35% | 90.36% | 11.61% |
| 7 | 50.71% | 81.32% | 91.17% | 14.10% |
| 20 | 49.76% | 80.71% | 91.83% | 25.01% |

Each forecast origin receives equal weight; eligible stocks within each origin receive equal weight.

### Continuation-period results

Fitted parameters were locked before the 206-origin replay. During the interrupted evaluation, 98 scored origins and 20 pending-origin diagnostics were inspected before continuation.

Across the final 88 previously uninspected origins (May 27 – September 30, 2026):

| Horizon | 80% terminal range coverage | 90% worst-close coverage |
|---|---:|---:|
| 5 sessions | 81.80% | 91.03% |
| 20 sessions | 84.46% | 94.10% |

This is a retrospective continuation split, not an independently audited prospective holdout.

**Evaluation basis:** The public dataset and coverage table use economic total returns across all 512,940 records. The supporting performance review also discusses clean-window stored-dollar evaluation. These are distinct scoring bases and should not be directly conflated.

Exactly 465,290 records (90.71%) have no recorded corporate action within the forecast window.

Coverage alone is not evidence of trading profitability, directional skill or superiority over other forecasting systems.

## Download and inspect




- [Five charted examples — 25 records](data/sample_forecasts.csv) · [JSON](data/sample_forecasts.json)
- [Eight flagship stocks — 8,240 records](data/flagship_8_stocks_206d.csv) · [JSON](data/flagship_8_stocks_206d.json)
- [Complete 498-stock dataset — 512,940 records](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/all_498_stocks_206d.csv.gz) · [JSONL](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/all_498_stocks_206d.jsonl.gz)
- [Data dictionary](DATA_DICTIONARY.md) · [Limitations](LIMITATIONS.md) · [Usage terms](USAGE_TERMS.md) · [SHA-256 checksums](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/SHA256SUMS.txt)
- [Performance review (PDF)](evidence/QFE_Public_Performance_Review.pdf)

## More actual examples

The five graphics are deliberately selected historical snapshots illustrating different forecast conditions, including a substantial forecast miss.

### Calm stock

![Calm stock](charts/02_calm_stock.png)

### Holding-period downside

![Holding-period downside](charts/03_holding_period_downside.png)

### Strong upside movement

![Strong upside movement](charts/04_upside_movement.png)

### Honest forecast miss

![Honest forecast miss](charts/05_forecast_miss.png)

## Interpretation and key limitations

Forecast intervals describe terminal economic returns at each of five horizons. Chart shading interpolates endpoint quantiles and does not represent simultaneous daily-path coverage.

Worst-close boundaries describe the minimum daily closing return relative to the forecast origin, including the origin itself. They are not intraday stop-loss levels, guaranteed floors or conventional peak-to-trough drawdowns.

The hypothetical $10,000 position is a normalized economic-return illustration, not an executable market quote.

Session-over-session range-width changes compare the same stock and forecast horizon against the previous forecast origin.

### Known weaknesses

- **Formal qualification verdict: FAIL.** Eight stressed-tail qualification rules failed, concerning conservative over-prediction of severe downside and downside-touch events during stressed markets.
- **Catalyst sensitivity:** Five-session 80% range coverage fell to 69.65% in elevated estimated catalyst-risk windows. This estimate is a proxy, not a confirmed earnings or corporate-event calendar.
- **Volatility sensitivity:** Coverage deteriorated for the most volatile stocks.
- **Benchmarks:** The historical evaluation included daily HAR, GJR-GARCH and a historical local-volatility baseline. No comparison against options-implied volatility has been established.
- **Non-directional scope:** No demonstrated directional advantage or trading-profit edge.
- **Statistical dependence:** Overlapping horizons and cross-stock correlation mean the records are not independent observations.
- **Daily closing basis:** Intraday high and low prices are outside the forecast scope.

See [Limitations](LIMITATIONS.md) for further details.

## Feedback

Inspect any ticker, examine forecast calibration or identify failure cases using the downloadable records.

Feedback on practical risk-management usefulness, benchmark comparisons and missing capabilities is welcome through GitHub Issues or Discussions.
