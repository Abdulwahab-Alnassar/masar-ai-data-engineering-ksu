# Day 2 — Lab 03 evidence notes

## Identity

Run date (UTC): 2026-11-30T14:59:29.213554+00:00. Course checkout: `6178dc864aacdcb12378bd34cecc792701ac2439`.
Dataset: `MASAR_SMALL_V1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
Google Colab CPU with Python 3.12.13, Java 17
and Spark 3.5.8. The Bronze workspace was recovered from the Day 1 handoff.

## Stage and validate

Staging counts: `{'stg_drivers': 6, 'stg_gps': 216, 'stg_trips': 144}`.
See the [staging report](../results/day02/day01_bronze_3hbm9xz1/reports/day02_staging_latest.json).
The typed records preserve receipt grain. City labels are standardized, fares use decimal
values, and trip dates follow the local Asia/Riyadh start date. A driver can serve many trips,
so `trip_id` identifies the business record. Driver uniqueness and relationships are checked
before enrichment. Conflicting same-revision values must be resolved before merging.
GPS events use their own grain. Joining all GPS events into a fare report would multiply fares.

## Silver scenarios

| Scenario | Bronze receipts | Silver trips | Delta version |
|---|---:|---:|---:|
| base_and_replay | 144 | 72 | 0 |
| same_input_rerun | 144 | 72 | 0 |
| late_batch | 147 | 75 | 1 |
| same_batch_retry | 147 | 75 | 1 |
| intentional_redelivery | 150 | 75 | 1 |

[Native Silver report](../results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json) · [PySpark reconciliation](../results/day02/day02_metrics.json)

The PySpark reconciliation returned 75 unique trips and
SAR 1875.60. The local date counts were `{'2026-06-01': 27, '2026-06-02': 24, '2026-06-03': 24}`.
The three late trips added SAR 81.00 to the June 1 trip cohort. Their arrival clock is
separate from their business date. Retrying the same batch preserved both counts.
Delivering identical late trip keys under a new batch added three Bronze receipts
and preserved Silver business content. The native report checked the full rows.

## dbt models and tests

| Phase | Trips | Fares (SAR) |
|---|---:|---:|
| base | 72 | 1794.60 |
| rerun | 72 | 1794.60 |
| late | 75 | 1875.60 |
| late_replay | 75 | 1875.60 |

The [native dbt report](../results/day02/dbt_validation_kutbca7p/reports/dbt_attempt.json) records PASSED_DBT_NATIVE.
The documentation catalog covered 6 models and
3 sources. The full handoff retains the generated
index, catalog and manifest together in the dbt documentation target.

`source()` connects the staging models to Bronze tables. `ref()` links the typed
trips/drivers to candidates, then to incremental Silver and the city/day mart.
GPS staging is tested separately. The dbt runner performed source freshness
checks and model tests in its own Spark workspace. The three-day lookback
uses ingestion time, which allows recent deliveries of older trips.

## Rerun and next step

Retain both handoffs. The Day 2 handoff preserves the validated Silver table and
the separate dbt evidence for the next lab. Review the [daily reflection](REFLECTION.md).
