# Data dictionary

All `_pct` values are percentages (5 means 5%, not 0.05); width is in percentage points. Economic total returns include adjustment effects. Missing data are blank in CSV and null in JSON; boolean fields are True/False in CSV and true/false in JSON. JSON separates forecast fields from outcome fields. Returns, risk and range percentages are published to four decimal places. Movement probabilities are published to two decimal places. Normalized USD position values are derived from the published four-decimal returns to the cent: USD 10,000 + 100 × return percentage. JSON numeric values may omit insignificant trailing zeros. All scoring flags are computed before display rounding; tiny rounding differences may produce apparent boundary disagreements. Coverage is calculated by horizon and eligibility, averaging daily stock coverage equally across origins, not by blindly averaging all rows.

| Field | Meaning |
|---|---|
| `schema_version` | Public export schema version. |
| `engine` | Selected forecast engine: QFE Intelligence. |
| `forecast_date` | Origin trading session (market close). Historical replay, not actual contemporaneous publication. |
| `ticker` | Stock identifier in the fixed cohort. |
| `horizon_sessions` | Trading sessions from origin close: 1, 3, 5, 7 or 20. |
| `maturity_date` | Locked terminal trading session. |
| `return_basis` | Economic total-return percentages, including adjustment effects. |
| `normalized_position_start_usd` | Hypothetical starting position of USD 10,000. |
| `median_return_pct` | Median terminal simple return recovered from saved full-precision price median / origin anchor; the source median uses float64 accumulation. |
| `range_50_low_pct` | 25th percentile terminal economic simple return. |
| `range_50_high_pct` | 75th percentile terminal economic simple return. |
| `range_80_low_pct` | 10th percentile terminal economic simple return. |
| `range_80_high_pct` | 90th percentile terminal economic simple return. |
| `range_80_width_pct` | Upper minus lower 80% bound, in percentage points. |
| `range_80_width_change_pct` | 100 × (current unrounded width / previous origin same-stock same-horizon unrounded width − 1). Null when unavailable or previous width is nonpositive. |
| `position_80_low_usd` | Normalized position at the lower 80% terminal bound. |
| `position_80_high_usd` | Normalized position at the upper 80% terminal bound. |
| `prob_gain_gt_5pct` | Probability terminal return is strictly greater than +5%; null for 20 sessions. |
| `prob_loss_gt_5pct` | Probability terminal return is strictly less than −5%; null for 20 sessions. |
| `prob_gain_gt_10pct` | Probability terminal return is strictly greater than +10%; null for 1–7 sessions. |
| `prob_loss_gt_10pct` | Probability terminal return is strictly less than −10%; null for 1–7 sessions. |
| `mean_gain_if_up_pct` | Mean simple return conditional on a strictly positive terminal return. |
| `mean_loss_if_down_pct` | Signed negative mean simple return conditional on a strictly negative terminal return. |
| `expected_worst_close_pct` | Mean of the minimum daily closing return from origin (including zero). Non-positive. |
| `worst_close_90_pct` | Signed lower boundary for the minimum daily closing return from origin; intended 90% coverage. Retained forecast percentile in simple-return space. |
| `annualized_vol_pct` | Annualized standard deviation of terminal cumulative log returns, scaled by sqrt(252/horizon). Not a daily realized-volatility prediction. |
| `estimated_catalyst_risk_flag` | True when saved estimated horizon catalyst probability is at least 20%; false otherwise; null if unknown. This 20% display threshold follows the original 5D high-catalyst group; other horizons are descriptive. Not a confirmed event. |
| `outcome_available` | Valid matched economic returns retained across the entire horizon for an issued forecast. |
| `scoring_eligible` | Matched forecast with all valid daily closing returns across the horizon; not clean-dollar eligibility. |
| `missing_reason` | Explanation for unavailable forecast or matched outcome; blank when applicable data are available. |
| `corporate_action_in_window` | Dividend or split recorded during the future horizon, excluding origin; null if window coverage unknown. False in 465,290 of 512,940 records (90.71%). |
| `realized_return_pct` | 100 × expm1(sum of valid future adjusted daily log returns). |
| `realized_position_usd` | Normalized position after the realized terminal return. |
| `actual_worst_close_pct` | 100 × expm1(min(0, minimum cumulative future adjusted daily log return)). |
| `inside_50_range` | Inclusive original-precision 50% terminal quantile comparison; null if ineligible. |
| `inside_80_range` | Inclusive original-precision 80% terminal quantile comparison; null if ineligible. |
| `within_worst_close_90` | Reconstructed inclusive original-precision worst-close boundary comparison, reconciled to per-origin official log-space scorer; null if ineligible. |
