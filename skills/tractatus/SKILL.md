---
name: tractatus
description: Use Tractatus (CLI and Python library) for historical and intraday market data access from the Iceberg lakehouse and MinIO cache, IBKR candle backfills, lakehouse catalog operations, research project scaffolding, and pure options/volatility analytics. Activate when a task reads market data in a research repo, runs `tractatus` CLI commands, queries Iceberg tables, or computes GEX/IV/OI/MA metrics with `tractatus`.
---

# Tractatus Skill

Use this skill when working with the `tractatus` Python library or `tractatus` CLI—either from a research study repository (such as `research`), an interactive session, or operational lakehouse workflows.

## When to use

- Querying historical or intraday market data (`options`, `candles`, `level_one_*`, `order_book`, `fundamentals`, `economic_events`) from the local Iceberg SQL lakehouse, AWS Glue Iceberg catalog, or `tractatus-lakehouse` MinIO cache
- Running `tractatus fetch candles` to backfill historical candles from TWS / IB Gateway into Iceberg
- Operating the Iceberg publishing and cache pipeline (`tractatus catalog ...`)
- Scaffolding or running a research study (`tractatus init research`, `tractatus verify`, `tractatus notebook`)
- Computing pure options, volatility, moving-average, open-interest, or gamma-exposure analytics via `tractatus.calc`

Do **not** use this skill to modify data-collection jobs in Tickrake (use `tickrake-cli` instead) or cross-repo Docker Compose services (use `quant-platform`).

---

## 1. Environment & Configuration

`tractatus` loads configuration from environment variables (and `.env` via `--env-file` or working-directory `.env`) layered on top of `~/.tractatus/config.toml`.

### Core environment variables

| Variable | Default | Purpose |
|---|---|---|
| `ICEBERG_CATALOG_TYPE` | `glue` | Set to `sql` for the local Postgres + MinIO Iceberg lakehouse, or `glue` for AWS Glue + S3 |
| `ICEBERG_DATABASE` | `tractatus` | Iceberg namespace (`GLUE_DATABASE` is accepted as fallback) |
| `ICEBERG_POSTGRES_URL` | *(required if `sql`)* | SQLAlchemy/Postgres URI for PyIceberg SQL catalog (e.g. `postgresql+psycopg2://user:pass@localhost:5432/tractatus`) |
| `MINIO_ICEBERG_BUCKET` | `tractatus-iceberg` | MinIO warehouse bucket when `ICEBERG_CATALOG_TYPE=sql` |
| `ICEBERG_BUCKET` | *(required if `glue`)* | AWS S3 warehouse bucket when `ICEBERG_CATALOG_TYPE=glue` |
| `MINIO_ENDPOINT` | `http://localhost:9000` | Local MinIO endpoint |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | — | MinIO credentials |
| `MINIO_LAKEHOUSE_BUCKET` / `MINIO_CACHE_BUCKET` | `tractatus-lakehouse` | Pre-exported Parquet cache bucket read by `CacheReader` |
| `MINIO_INTRADAY_BUCKET` / `MINIO_BUCKET` | `tickrake` | Live intraday staging bucket populated by Tickrake |
| `LEDGER_DATABASE_URL` | `~/.tractatus/catalog_ledger.db` | SQLite path or `postgresql://` URL for the publication ledger |
| `IBKR_HOST` / `IBKR_PORT` / `IBKR_CLIENT_ID` | `127.0.0.1` / `4002` / `1` | TWS or IB Gateway connection (`4002` = paper, `4001` = live Gateway) |
| `IBKR_PROVIDER` | `ibkr-paper` (if port `4002`) | Provider label written to `tractatus.candles` |

Always pass `--env-file /path/to/.env` right after `tractatus` if invoking the CLI outside a directory that contains `.env`:

```bash
uv run tractatus --env-file /path/to/.env catalog status
```

---

## 2. Python Data Access

Choose the reader that matches the dataset and storage tier:

### A. Iceberg Lakehouse (`IcebergStore` or PyIceberg)

Use `IcebergStore` from `tractatus.reader.iceberg_store` for filtered scans across any Iceberg table (`candles`, `options`, `level_one_equities`, `level_one_futures`, `level_one_options`, `order_book`, `fundamentals`, `economic_events`).

```python
from dotenv import load_dotenv
from tractatus.reader.config import ReaderConfig
from tractatus.reader.iceberg_store import IcebergStore

load_dotenv()  # Ensure ICEBERG_CATALOG_TYPE=sql, ICEBERG_POSTGRES_URL, MINIO_* are loaded

store = IcebergStore(ReaderConfig.load())

# Returns a pandas DataFrame (or use store.scan(...) for a PyArrow Table)
candles_df = store.scan_to_dataframe(
    "candles",
    row_filter=(
        "symbol == 'SPX' and interval == 'daily' "
        "and datetime >= '2026-01-01T00:00:00+00:00' "
        "and datetime < '2026-12-31T00:00:00+00:00'"
    ),
    selected_fields=("datetime", "open", "high", "low", "close", "volume", "provider"),
)
```

Key Iceberg schema notes:
- **`candles` intervals**: `1min`, `5min`, `1h`, `daily` (note: Iceberg uses `'daily'`, whereas legacy Tickrake CSVs used `'day'`). All `datetime` values are UTC `timestamptz`.
- **`options` partitions**: Partitioned by `(option_root, month(sampled_at))`. Always include `option_root == 'SPXW'` (or `'SPX'`, `'SPY'`, etc.) and a `sampled_at` bounds filter so PyIceberg prunes manifests cleanly.
- See [references/schemas_and_calc.md](references/schemas_and_calc.md) for all 8 Iceberg table schemas and partition keys.

### B. MinIO Parquet Cache & Live Intraday (`CacheReader`)

`CacheReader` reads pre-exported daily options Parquets from `tractatus-lakehouse` via DuckDB `httpfs` (zero local file downloads) and live intraday snapshots from the `tickrake` MinIO bucket.

```python
from datetime import date
from tractatus.reader import CacheReader

reader = CacheReader()

# 1. Discover historical option parquets (returns OptionSource with s3:// URI + ETag revision)
sources = reader.list_option_sources("SPXW", after=date(2026, 6, 1), before=date(2026, 6, 30))

# 2. Query s3:// URIs directly with a task-owned DuckDB connection (never share across threads)
with reader.query_connection() as conn:
    # Projected nearest-DTE chain at first sample >= 10:30 ET and closing sample:
    snap_df = reader.option_daily_snapshots(sources[0], target_dte=0, conn=conn)

    # Or custom SQL over one or more s3:// Parquet URIs:
    uri = reader.get_option_parquet("SPXW", date(2026, 6, 15))
    custom_df = conn.execute(
        "SELECT sampled_at, strike, contract_type, mark, delta, gamma, open_interest "
        "FROM read_parquet(?) WHERE expiration_date = '2026-06-15'",
        [uri],
    ).df()

# 3. Live intraday options from MinIO staging bucket
roots = reader.list_roots(provider="schwab")
expirations = reader.list_intraday_expirations("SPXW", provider="schwab")
latest_uris = reader.latest_snapshots("SPXW", start_exp=date(2026, 12, 16), end_exp=date(2026, 12, 20))
chain_df = reader.load_intraday_snapshot(next(iter(latest_uris.values())))
```

---

## 3. CLI Workflows

Prefer running via `uv run tractatus ...` inside a project virtual environment so dependencies (`ib_async`, `pyiceberg`, `duckdb`) match the project lockfile.

### Fetch historical candles from IBKR (`tractatus fetch candles`)

Connects directly to TWS or IB Gateway via `ib_async`, chunks the date range automatically, clamps/deduplicates timestamps against existing Iceberg data, and appends new bars to `tractatus.candles`.

```bash
uv run tractatus fetch candles \
  --symbol SPX \
  --freq daily \
  --start-date 2025-01-01 \
  --end-date 2026-12-16 \
  --verbose
```

- **Supported `--freq` values**: `1min`, `5min`, `1h`, `daily`.
- **Index routing**: `SPX`, `VIX`, `VIX9D`, `VIX1D`, `XSP`, `NDX`, `RUT`, and `COR1M` automatically resolve to IBKR `Index` contracts on their native exchanges (`CBOE`, `NASDAQ`, `RUSSELL`); all other symbols resolve to `Stock(symbol, "SMART", "USD")`.
- **IB Gateway requirement**: `ib-async >= 3.0` requires **IB Gateway / TWS 10.51+** (server version ≥ 226). If `connectAsync` fails with `server version 225 is older than 226`, launch IB Gateway 10.51+ (Latest standalone channel, e.g. `IB Gateway 10.54.app`) rather than 10.49/10.50.

### Iceberg catalog & cache management (`tractatus catalog`)

```bash
# Initialize local SQL catalog tables + MinIO bucket (requires ICEBERG_CATALOG_TYPE=sql)
uv run tractatus catalog init-local

# Create missing tables in the configured catalog (Glue or SQL)
uv run tractatus catalog setup

# Two-step staging -> Iceberg publication pipeline
uv run tractatus catalog discover --table options --provider schwab --after 2026-12-01 --before 2026-12-16 -v
uv run tractatus catalog publish --table options --provider schwab --after 2026-12-01 --before 2026-12-16 --cache -v

# Check ledger publication status
uv run tractatus catalog status --table options

# Export Iceberg data into tractatus-lakehouse MinIO Parquet cache
uv run tractatus catalog cache --table candles --provider ibkr-paper --interval daily
uv run tractatus catalog cache status --table candles

# Maintenance: expire old snapshots
uv run tractatus catalog expire-snapshots --table candles

# Destructive operations (prompt for confirmation unless --yes)
uv run tractatus catalog reset --table options --after 2026-12-15 --before 2026-12-16
uv run tractatus catalog purge --table candles
```

### Research project lifecycle

```bash
# Scaffold a reproducible research repo with pyproject.toml, MLflow, and pytest
uv run tractatus init research --name my-study

# Inside a research study repo:
uv run tractatus config show --effective
uv run tractatus verify
uv run tractatus notebook
```

### Upgrading `tractatus` in a consumer repo

When `tractatus` is installed as a git dependency in another project:

```bash
uv lock --upgrade-package tractatus && uv sync
# Or link a local editable checkout during active development:
uv add --editable /Users/jplatta/repos/tractatus
```

---

## 4. Pure Analytics (`tractatus.calc`)

All modules under `tractatus.calc` are pure functions (DataFrames/arrays in → DataFrames/scalars out, zero I/O or UI dependencies):

- `tractatus.calc.gex`: `net_gex_by_strike`, `net_gex_by_price`, `find_zero_gamma_level`, `find_raw_wall_strikes`, `find_aggregate_wall_strikes`, `find_top_aggregate_gamma_strikes`, `find_decision_zones`
- `tractatus.calc.gex_term_structure`: `compute_gex_term_structure`
- `tractatus.calc.vol`: `realized_vol`, `iv_rv_spread`, `expected_move`, `compute_risk_reversal`, `vix_spx_correlation`
- `tractatus.calc.ma`: `sma`, `vwap_session`, `vwap_weekly`, `validate_windows`
- `tractatus.calc.oi` & `tractatus.calc.oi_zscore`: `build_oi_matrix`, `build_oi_bucket_stats`, `compute_oi_zscore_matrix`
- `tractatus.calc.fixed_strike_vol` & `tractatus.calc.iv_zscore`: `build_iv_matrix`, `build_bucket_stats`, `compute_zscore_matrix`

See [references/schemas_and_calc.md](references/schemas_and_calc.md) for detailed signatures and input column expectations.
