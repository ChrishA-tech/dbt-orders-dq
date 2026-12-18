# dbt orders_dq (dbt-duckdb)
SQL transformation layer for the data-quality-monitoring project: staging (typing, flags, dedup) -> marts (star schema + root-cause view), with schema and singular tests.
Data is synthetic. Run: `pip install dbt-duckdb; dbt seed --profiles-dir .; dbt run --profiles-dir .; dbt test --profiles-dir .; dbt docs generate --profiles-dir .`

## Data source and retrieval
There is no live data source. The input is the committed synthetic seed
`seeds/raw_orders.csv` (50,500 rows), the same injected-problem orders feed used
by the data-quality-monitoring project. Retrieval is local only: `dbt seed`
loads the CSV into a DuckDB file (`orders.duckdb`, see `profiles.yml`); no
network call is made and the seed does not refresh itself. Results therefore
describe the synthetic feed, not a real orders system.

## Error handling
- Staging (`models/staging/stg_orders.sql`) types `order_date`, replaces a
  missing `country` with `UNKNOWN`, and flags rather than drops bad rows:
  `is_missing_amount` marks a null amount and `is_duplicate` marks every
  `order_id` after the earliest one.
- Duplicates are excluded from the marts but still counted in
  `dq_by_channel`, so the quality view sees the full feed.
- `dq_by_channel` guards its lift calculation with `nullif`, so a feed with no
  missing amounts yields a null lift instead of a divide-by-zero error.
- Schema tests in `models/schema.yml` fail the build on a null `order_id`, a
  channel outside web/app/store, a duplicate or null fact key, or a fact row
  whose channel or country key has no dimension row.
- Singular tests in `tests/` fail on any negative amount in `fct_orders` and
  if the store channel is not the top root cause of missing amounts.

## Error analysis and limitations
- Bad rows are flagged and tested, not quarantined or repaired: a missing
  amount or customer still reaches `fct_orders`, so downstream sums must
  filter on `is_missing_amount` themselves.
- A negative amount is only caught by the singular test after the marts are
  built; nothing in staging rejects it.
- Deduplication keeps the earliest `order_date` per `order_id` with no
  tie-breaker, so two rows with the same id and date keep an arbitrary one.
- The accepted channel list is hard-coded in the schema test; a new channel
  fails the build until the list is updated.
- There are no source freshness checks, because the seed is a static snapshot.

## How to run and test
```bash
pip install dbt-duckdb
dbt seed --profiles-dir .
dbt run --profiles-dir .
dbt test --profiles-dir .
dbt docs generate --profiles-dir .
```
`dbt build --profiles-dir .` runs seed, models and tests in one step, which is
what CI runs.
