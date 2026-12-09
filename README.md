# QFE Intelligence

Probabilistic stock movement and holding-period risk forecasts — not buy/sell signals.

**512,940 historical forecast records · 498 US equities · 206 consecutive market-close origins · 5 forecast horizons**

QFE Intelligence estimates:

- **Terminal return ranges:** 50% and 80% probability intervals.
- **Threshold movement probabilities:** Moves beyond +5% or −5% over 1–7 sessions, and +10% or −10% over 20 sessions.
- **Holding-period worst-close risk:** Expected worst close and an intended 90% worst-close boundary relative to entry.

Forecast horizons: **1, 3, 5, 7 and 20 trading sessions.**

Forecast origins span December 4, 2025 – September 30, 2026, with outcomes matured through October 28, 2026.

This is a retrospective historical replay, not a live trading track record. The engine re-anchors to each session's market close and generates fresh five-horizon forecasts. Each example below freezes a historical forecast snapshot against subsequent realized daily closes.

## Example forecast card

<p align="center">
  <a href="charts/01_high_volatility.png">
    <img src="charts/01_high_volatility.png" alt="TSLA high-volatility forecast" width="560">
  </a>
</p>

## Historical coverage

| Horizon | 50% range coverage | 80% range coverage | 90% worst-close coverage | Mean 80% range width |
|---:|---:|---:|---:|---:|
| 1 session | 47.67% | 78.40% | 89.41% | 4.84% |
| 3 sessions | 48.72% | 79.26% | 89.65% | 8.74% |
| 5 sessions | 49.84% | 80.35% | 90.36% | 11.61% |
| 7 sessions | 50.71% | 81.32% | 91.17% | 14.10% |
| 20 sessions | 49.76% | 80.71% | 91.83% | 25.01% |

Each forecast origin receives equal weight, with eligible stocks equally weighted within each origin.

### Continuation-period evaluation

Model parameters were locked before the 206-origin replay. During evaluation, 98 scored origins and 20 pending-origin diagnostics were inspected before the run continued.

Across the final 88 previously uninspected origins, spanning May 27 – September 30, 2026:

| Horizon | 80% terminal range coverage | 90% worst-close coverage |
|---:|---:|---:|
| 5 sessions | 81.80% | 91.03% |
| 20 sessions | 84.46% | 94.10% |

This is a retrospective continuation split, not an independent prospective holdout.

**Evaluation basis:** The public dataset and tables above use economic total returns across all 512,940 records. Of these, 465,290 records (90.71%) have no recorded corporate action within the forecast window.

The supporting performance review also reports clean-window stored-dollar hit rates. These are distinct scoring bases and should not be conflated.

Coverage alone is not evidence of trading profitability, directional skill or superiority over other forecasting systems.

## Download and explore

| Dataset | Records | Downloads |
|---|---:|---|
| Quick preview — 5 charted examples | 25 | [CSV](data/sample_forecasts.csv) · [JSON](data/sample_forecasts.json) |
| Flagship subset — 8 stocks | 8,240 | [CSV](data/flagship_8_stocks_206d.csv) · [JSON](data/flagship_8_stocks_206d.json) |
| Complete dataset — 498 stocks | 512,940 | [CSV.GZ](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/all_498_stocks_206d.csv.gz) · [JSONL.GZ](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/all_498_stocks_206d.jsonl.gz) |

[Full Release v1.0](https://github.com/avphosgrad/qfe-intelligence/releases/tag/v1.0) · [SHA-256 Checksums](https://github.com/avphosgrad/qfe-intelligence/releases/download/v1.0/SHA256SUMS.txt)

### Documentation and evidence

- [Performance Review (PDF)](evidence/QFE_Public_Performance_Review.pdf)
- [Data Dictionary](DATA_DICTIONARY.md)
- [Limitations](LIMITATIONS.md)
- [Usage Terms](USAGE_TERMS.md)

## More forecast examples

Four deliberately selected historical snapshots illustrating different market conditions, including a substantial forecast miss.

Click any chart to inspect it at full resolution.

<table>
  <tr>
    <td align="center" width="50%">
      <strong>Calm stock — AAPL</strong><br>
      <a href="charts/02_calm_stock.png">
        <img src="charts/02_calm_stock.png" alt="AAPL calm stock forecast" width="420">
      </a>
    </td>
    <td align="center" width="50%">
      <strong>Holding-period downside — NVDA</strong><br>
      <a href="charts/03_holding_period_downside.png">
        <img src="charts/03_holding_period_downside.png" alt="NVDA holding-period downside forecast" width="420">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>Strong upside movement — LLY</strong><br>
      <a href="charts/04_upside_movement.png">
        <img src="charts/04_upside_movement.png" alt="LLY upside movement forecast" width="420">
      </a>
    </td>
    <td align="center" width="50%">
      <strong>Forecast miss — MSFT</strong><br>
      <a href="charts/05_forecast_miss.png">
        <img src="charts/05_forecast_miss.png" alt="MSFT forecast miss" width="420">
      </a>
    </td>
  </tr>
</table>

## Interpretation

- **Terminal intervals, not daily path bands:** Forecast intervals describe terminal economic returns at each horizon. Chart shading interpolates endpoint quantiles and does not represent simultaneous daily-path coverage.
- **Closing losses relative to entry:** Worst-close boundaries measure the minimum daily closing return relative to the forecast origin, including the origin itself. They are not intraday stop-loss levels, guaranteed floors or peak-to-trough drawdowns.
- **Hypothetical position scale:** The $10,000 position is a normalized economic-return illustration, not an executable market quote.
- **Session-over-session width change:** Range-width changes compare the same stock and horizon against the previous forecast origin.

## Known weaknesses

- **Formal qualification verdict — FAIL:** Eight strict stressed-tail rules failed due to conservative over-prediction of severe downside and downside-touch events during stressed markets.
- **Catalyst sensitivity:** Five-session 80% range coverage fell to 69.65% in elevated estimated catalyst-risk windows. This is a proxy, not a confirmed earnings or corporate-event calendar.
- **Volatility sensitivity:** Coverage deteriorated for the most volatile stocks.
- **Benchmarks:** Historical evaluation included standalone daily HAR, GJR-GARCH and a historical local-volatility baseline. No options-implied volatility benchmark has been established.
- **No demonstrated trading edge:** Directional advantage and trading profitability have not been established.
- **Dependent observations:** Overlapping horizons and cross-stock correlation mean the 512,940 records are not independent observations.
- **Daily closing basis only:** Intraday highs and lows are outside forecast scope.

See [LIMITATIONS.md](LIMITATIONS.md) for the complete limitations.

## Contact and feedback

Independent evaluation, technical criticism, research collaborations and commercial inquiries are welcome.

Explore individual stocks, investigate calibration across different regimes and report edge cases using the downloadable records.

- [GitHub Discussions — Questions, feedback and collaborations](https://github.com/avphosgrad/qfe-intelligence/discussions)
- [GitHub Issues — Data and documentation issues](https://github.com/avphosgrad/qfe-intelligence/issues)

Forecasts are provided for informational and research purposes. They do not constitute investment advice or guarantees of future performance.
