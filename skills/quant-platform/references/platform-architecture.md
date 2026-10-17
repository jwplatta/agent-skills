# Quant Platform Architecture

Use this as a current design map, not as proof that every configured provider
or consumer is active. Confirm the relevant repository code, configuration,
and Compose profile before making deployment claims.

## Components and ownership

- **quant-infra** owns Docker Compose integration, environment-specific
  configuration, local runtime services, and observability wiring.
- **Tickrake** owns collection jobs, stream processing, compaction, local data
  files, and its transactional collection state. It writes completed local
  Parquet datasets and local logs. Its production database backend is
  PostgreSQL. AWS archival writes from Tickrake jobs are disabled; its separate
  MinIO intraday publishing path remains in use where configured.
- **schwab_rb** owns the Schwab API client and Schwab streaming client. It is
  used only for the Schwab integration; it is not a shared client for all data
  providers.
- **Tractatus** owns historical data access and the publisher that discovers
  eligible local Tickrake files, normalizes them, and appends them through the
  Glue-backed Iceberg table API. The publication ledger is tracked separately
  in PostgreSQL. Do not use direct Boto/S3 object writes as a substitute for
  Iceberg append.
- **Options Monitor** is the Streamlit trading-support dashboard. Its
  intraday path currently uses MinIO; use Tractatus as the supported interface
  for historical lakehouse data as that integration is wired. Confirm the
  exact client and cache path before assuming all dashboard history already
  flows through Tractatus.
- **MLflow** records backtest and model experiments, with PostgreSQL for its
  backend metadata and a separately configured artifact store.
- **PostgreSQL** is the production transactional store for Tickrake and the
  Tractatus publication ledger, and also backs MLflow and Grafana metadata.
- **SQLite is not globally retired.** Tickrake supports it as its local/default
  and development backend, and `schwab_rb` uses SQLite for local auth/account
  state. Tractatus can also use a local SQLite ledger by default. Production
  service configuration and ownership determine which database is active.
- **Observability** uses Alloy to ship local structured log files to Loki,
  Prometheus to scrape metrics, and Grafana to query logs/metrics and render
  operational dashboards.

## Independent data sources

Each provider is a separate upstream integration into Tickrake. Depending on
enabled jobs and credentials, sources can include Schwab, IBKR, Alpha Vantage,
SimFin, FRED/BLS, and financial news or calendar APIs. Schwab traffic goes
through `schwab_rb`; do not draw or describe other provider feeds as passing
through it. A source named in documentation or a sample config is not
necessarily enabled in the current production profile.

## Storage and data paths

1. Tickrake collects and compacts provider data into local files, primarily
   Parquet for historical datasets. Local files also hold logs and other
   scraped/intermediate data. Keep active write paths separate from consumer
   publication contracts.
2. Tractatus discovers eligible completed local files, normalizes them to
   canonical table schemas, and calls Iceberg append through the Glue catalog.
   AWS S3 stores the Iceberg data and metadata; Glue/Iceberg is the authoritative
   historical lakehouse and snapshot/catalog boundary.
3. The Tractatus PostgreSQL ledger records publication state. The ledger is not
   a second catalog and does not replace Iceberg snapshot membership. Verify
   ledger, S3, and Iceberg facts separately during recovery.
4. MinIO is a local S3-compatible intraday/publication or cache boundary. It is
   not a second authoritative lakehouse or a synchronized Glue catalog. Do not
   infer historical archive membership from MinIO contents.
5. Research and trading-support applications consume data through published
   interfaces. Do not couple consumers to Tickrake's private database or
   changing filesystem layout unless an explicit versioned contract requires
   it.

## Runtime and operational boundaries

- Compose profiles in quant-infra determine which services are deployed. A
  component's repository ownership does not imply that every environment runs
  it.
- Production is live. Inspect exact targets and effective configuration before
  operations; do not restart, stop, or recreate Tickrake jobs without explicit
  user approval.
- Distinguish intended architecture from current deployment wiring. In
  particular, validate the active Options Monitor historical source, provider
  jobs, and Tickrake output paths before changing contracts or reporting status.
