# Tractatus Iceberg Schemas & Calc Reference

## Registered Iceberg Tables (`tractatus.<table_name>`)

All `timestamptz` columns are stored in UTC.

### 1. `candles`
- **Partitions**: `identity(interval)`
- **Sort keys**: `provider`, `datetime`
- **Intervals**: `'1min'`, `'5min'`, `'1h'`, `'daily'` (legacy backfills may contain `'10min'`, `'30min'`, `'day'`)
- **Columns**:
  `symbol` (string), `interval` (string), `datetime` (timestamptz), `open` (double), `high` (double), `low` (double), `close` (double), `volume` (long), `provider` (string)

### 2. `options`
- **Partitions**: `identity(option_root)`, `month(sampled_at)`
- **Sort keys**: `sampled_at`, `expiration_date`, `strike`, `contract_type`, `symbol`
- **Columns**:
  `contract_type` (`'CALL'`/`'PUT'`), `symbol`, `description`, `strike` (double), `expiration_date` (date), `open`, `high`, `low`, `close`, `mark`, `bid`, `bid_size` (long), `ask`, `ask_size` (long), `last`, `last_size`, `open_interest`, `total_volume`, `transactions` (long), `delta`, `gamma`, `theta`, `vega`, `rho`, `volatility`, `theoretical_volatility`, `theoretical_option_value`, `intrinsic_value`, `extrinsic_value`, `underlying_price`, `sampled_at` (timestamptz), `trade_at` (timestamptz), `quote_at` (timestamptz), `time_value`, `net_change`, `percent_change`, `settlement_type`, `exercise_type`, `expiration_type`, `multiplier`, `non_standard` (bool), `sample_quality` (`'degraded'` or null), `quality_flags` (comma-separated flags: `greeks_sentinel`, `theoretical_sentinel`, `ohlc_missing`), `option_root` (e.g. `'SPXW'`, `'SPY'`), `underlying_symbol`, `provider`, `sample_date` (`YYYY-MM-DD` string)

### 3. `level_one_equities`, `level_one_futures`, `level_one_options`
- **Partitions**: `month(sample_date)`
- **Sort keys**: `provider`, `received_at`, `quote_time`, `trade_time`
- **Common core columns**:
  `received_at` (timestamptz), `symbol`, `service` (`LEVELONE_EQUITIES` / `LEVELONE_FUTURES` / `LEVELONE_OPTIONS`), `quote_time` (timestamptz), `trade_time` (timestamptz), `bid`, `ask`, `last`, `mark`, `bid_size`, `ask_size`, `volume`, `sample_date` (date), `provider`, `extra_json`
- `level_one_options` additionally includes `option_root`, `underlying`, `strike`, `contract_type`, `expiration_year`/`month`/`day`, `days_to_expiration`, `delta`, `gamma`, `theta`, `vega`, `rho`, `volatility`, `open_interest`, `underlying_price`.

### 4. `order_book`
- **Partitions**: `month(sample_date)`
- **Sort keys**: `provider`, `received_at`, `book_time`
- **Columns**:
  `received_at` (timestamptz), `symbol`, `service`, `book_time` (timestamptz), `sample_date` (date), `bids` (nested list of `{price, size, num_orders, venues: [{venue, size, sequence_id}]}`), `asks` (same struct list), `provider`

### 5. `fundamentals`
- **Partitions**: `month(sample_date)`
- **Sort keys**: `provider`, `sample_date`, `symbol`
- **Key columns**:
  `symbol`, `sample_date` (date), `asset_type`, `exchange`, `pe_ratio`, `peg_ratio`, `pb_ratio`, `eps_ttm`, `market_cap`, `shares_outstanding`, `dividend_yield`, `beta`, `high_52`, `low_52`, `last_earnings_date` (timestamptz), `sampled_at` (timestamptz), `provider`

### 6. `economic_events`
- **Partitions**: `month(event_datetime)`
- **Sort keys**: `event_datetime`, `event_name`
- **Columns**:
  `event_datetime` (timestamptz), `event_name`, `category`, `source`, `actual` (double), `estimate` (double), `previous` (double), `unit`, `symbol`, `company_name`, `time_of_day`, `release_id` (long), `series_id`, `sampled_at` (timestamptz)

---

## MinIO Cache Key Layout (`tractatus-lakehouse`)

When `tractatus catalog publish --cache` or `tractatus catalog cache --table <name>` runs, Parquet artifacts are written at:

- **Options**: `options/{provider}/{YYYY}/{MM}/{DD}/{option_root}_samples_{YYYY-MM-DD}.parquet`
- **Candles**: `candles/{provider}/{interval}/{symbol}.parquet`
- **Level One / Order Book**: `{table_name}/{provider}/{YYYY}/{MM}/{DD}/{symbol}.parquet`
- **Fundamentals**: `fundamentals/{provider}/{YYYY}/{MM}/{DD}.parquet`

---

## `tractatus.calc` Quick Reference

- **`tractatus.calc.gex`**
  - `net_gex_by_strike(opts, spot, strike_range=300.0)` — Net gamma exposure per strike within `±strike_range` of `spot`.
  - `net_gex_by_price(opts, spot, snap_time=None, price_range=300.0)` — Re-valued aggregate net GEX curve across candidate underlying prices.
  - `find_zero_gamma_level(prices, gex)` — Interpolated price where `gex` crosses zero.
  - `find_raw_wall_strikes(opts, spot, strike_range=300.0)` / `find_aggregate_wall_strikes(opts, spot, ...)` / `find_top_aggregate_gamma_strikes(opts, spot, ...)` / `find_decision_zones(opts, spot, ...)` — Call/put gamma walls and regime decision zones.
- **`tractatus.calc.vol`**
  - `realized_vol(prices, window, periods_per_year=252)` — Annualized realized volatility series.
  - `iv_rv_spread(iv, rv)` — Implied minus realized volatility spread series.
  - `expected_move(spot, vix9d_close)` — Daily/weekly expected move tuple derived from `VIX9D`.
  - `compute_risk_reversal(opts, expiry=None)` — Put/call risk-reversal skew (`RiskReversalResult`).
  - `vix_spx_correlation(spx, vix)` — Spot/volatility correlation from SPX and VIX candle DataFrames.
- **`tractatus.calc.ma`**
  - `sma(series, window)` — Simple moving average over `window`.
  - `validate_windows(fast, slow)` — Validates fast/slow MA window ordering.
  - `vwap_session(candles)` / `vwap_weekly(candles)` — Session-anchored and week-anchored `(vwap, std)` bands from OHLCV candles.
- **`tractatus.calc.oi` & `tractatus.calc.oi_zscore`**
  - `build_oi_matrix(...)` — Strike × expiration open-interest surface.
  - `build_oi_bucket_stats(...)` / `compute_oi_zscore_matrix(...)` — Standardized OI z-scores.
- **`tractatus.calc.fixed_strike_vol` & `tractatus.calc.iv_zscore`**
  - `build_iv_matrix(...)` — Strike × expiration implied-volatility surface.
  - `build_bucket_stats(...)` / `compute_zscore_matrix(...)` — Moneyness/DTE bucketed IV z-scores.
