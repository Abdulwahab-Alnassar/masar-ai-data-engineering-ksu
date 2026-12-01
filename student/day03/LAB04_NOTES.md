# Day 3 — Lab 04 evidence notes

## Identity

Run date (UTC): 2026-12-01T15:14:44.741227+00:00. Course checkout: `02c4076c9768ec308174c8189701a93357788b08`.
Dataset: `MASAR_SMALL_V1`, manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`.
Google Colab CPU with Python 3.12.13, Java 17
and Spark 3.5.8. Resumed the Day 2 Silver Delta table from
`day02_handoff.zip` in workspace `outputs/day01_bronze_3hbm9xz1`.

## Lab 04a — transaction and history

- Spark read back 75 Silver trips totaling SAR 1880.60.
  The approved revision changed `SYN_T0001` from SAR 18.00 to SAR 23.00.
- The identical replay and the stale delivery preserved the corrected business-content hash.
  Delta versions for correction, replay and stale replay were 2,
  3 and 4. The source revision orders inputs for one trip;
  the Delta version identifies a table snapshot.
- The same-revision probe with a different value was rejected before MERGE. The mixed
  negative-fare batch also failed the constraint check on an isolated copy. The
  committed copy kept the same row count, schema, version and business-content hash.
- Time travel read Delta version 1 and matched the
  original Day 2 rows, including the old SAR 18.00 fare. The current Silver table retained
  its corrected value.

[Transactions and constraint evidence](../results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json)

## Lab 04b — maintenance on separate copies

- The unexpected surcharge column was rejected. An explicitly approved schema merge
  then yielded 75 trips, 74
  null surcharges and 1 populated surcharge of SAR 2.00.
- OPTIMIZE changed the compaction copy from 4 files to
  1. The business values matched before and after.
- Recovery went 75 → 74 → 75 rows.
  RESTORE created version 2 after delete version
  1. This recovered the prior rows on the copy.
- VACUUM ran as a preview with 168 hours of retention and
  deleted 0 files. Corrected Silver was unchanged
  throughout these maintenance experiments.

[Maintenance and recovery evidence](../results/day03/day01_bronze_3hbm9xz1/reports/day03_maintenance_latest.json) · [Metrics](../results/day03/day03_metrics.json) · [Reflection](REFLECTION.md)
