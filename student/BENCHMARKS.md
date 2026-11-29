# Benchmark evidence
## Measurement contract
Google Colab CPU, local storage, Spark 3.5.8.
Population: 72 logical trip rows in CSV and the initial Delta snapshot (version 0).
Original column hashes match; count and decimal fare sum match the independent oracle.
Query: count rows, count non-null fares, and sum fare_sar cast as decimal(12,2).
One warm-up and four measured repetitions per variant in balanced alternating order.
Timing includes query creation, planning, Spark action and collect; it excludes
session startup, ingestion and package installation.
No explicit Spark DataFrame cache; OS/JVM/metadata caches are uncontrolled.
## Observed values
```json
{
  "csv": {
    "samples_s": [
      0.4817281870000443,
      0.2863783359999843,
      0.21615869900006146,
      0.2152592800000548
    ],
    "median_s": 0.2512685175000229,
    "min_s": 0.2152592800000548,
    "max_s": 0.4817281870000443
  },
  "delta_v0": {
    "samples_s": [
      2.3244698080000035,
      1.7254772989999765,
      1.596640136000019,
      1.4607877910000298
    ],
    "median_s": 1.6610587174999978,
    "min_s": 1.4607877910000298,
    "max_s": 2.3244698080000035
  }
}
```
Aggregate: {"rows": 72, "nonnull_fares": 72, "fare_total": "1794.60"}.
See [benchmark report](results/day01/day01_bronze_3hbm9xz1/reports/benchmark.json) and the
[CSV](results/day01/day01_bronze_3hbm9xz1/reports/plans/csv.txt) / [Delta](results/day01/day01_bronze_3hbm9xz1/reports/plans/delta_v0.txt) plans.
The hypothetical cost model is separate: 1460.00 TU
always-on versus 185.0000 TU scheduled.
## Limits
This is a tiny synthetic, repeated-read, local CPU experiment.
Observed durations vary across runs. They do not establish cloud cost, production
scalability, cold-cache behavior or a guaranteed speed advantage.
