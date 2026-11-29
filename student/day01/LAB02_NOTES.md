# Day 1 — Lab 02 evidence notes
## Identity
Run date (UTC): 2026-11-29T19:38:53.704061+00:00

Course commit: e5d3d6977e9ae159b2df23e6d41625fd1029131f

Dataset: MASAR_SMALL_V1; manifest SHA256: 20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3

Environment: Google Colab CPU, runtime 2026.07, local runtime storage; the actual dependency versions are recorded below.

{
  "scope": "DEPENDENCY_PREFLIGHT_ONLY",
  "python": "3.12.13",
  "java": "openjdk version \"17.0.19\" 2026-04-21",
  "java_major": 17,
  "packages": {
    "pyspark": {
      "required": "3.5.8",
      "observed": "3.5.8"
    },
    "delta-spark": {
      "required": "3.3.3",
      "observed": "3.3.3"
    },
    "py4j": {
      "required": "0.10.9.9",
      "observed": "0.10.9.9"
    },
    "dbt-core": {
      "required": "1.9.8",
      "observed": "1.9.8"
    },
    "dbt-spark": {
      "required": "1.9.1",
      "observed": "1.9.1"
    },
    "great-expectations": {
      "required": "1.7.0",
      "observed": "1.7.0"
    },
    "pandas": {
      "required": "2.2.3",
      "observed": "2.2.3"
    },
    "kafka-python": {
      "required": "2.2.15",
      "observed": "2.2.15"
    }
  },
  "status": "DEPENDENCIES_PRESENT_ENGINE_NOT_TESTED",
  "issues": [],
  "engine_executed": false,
  "java_home": "/usr/lib/jvm/java-17-openjdk-amd64",
  "colab_runtime_candidate": "2026.07",
  "meaning": "Dependencies checked only. Run the labs to produce execution evidence.",
  "readiness": {
    "python_supported": true,
    "java_17_selected": true,
    "all_direct_package_pins_match": true,
    "fixed_dataset_available": true,
    "next_step": "Execute today's notebook cells. Package readiness does not prove any lab has run."
  }
}
## What ran
The cost_report and native Spark benchmark cells in day01/STUDENT.ipynb.
One warm-up and four measured repetitions per format, in alternating order.
## Evidence and interpretation
- [Benchmark](../results/day01/day01_bronze_3hbm9xz1/reports/benchmark.json)
- [Cost model](../results/day01/day01_bronze_3hbm9xz1/reports/cost_model_result.json)
- [CSV plan](../results/day01/day01_bronze_3hbm9xz1/reports/plans/csv.txt) and [Delta plan](../results/day01/day01_bronze_3hbm9xz1/reports/plans/delta_v0.txt)
- Equal input: CSV and Delta version 0, each 72 rows, with identical original-column payload hashes.
- Aggregate checked against independent Decimal arithmetic:
  {"fare_total": "1794.60", "nonnull_fares": 72, "rows": 72}.
- Actual seconds: {"csv": {"max_s": 0.4817281870000443, "median_s": 0.2512685175000229, "min_s": 0.2152592800000548, "samples_s": [0.4817281870000443, 0.2863783359999843, 0.21615869900006146, 0.2152592800000548]}, "delta_v0": {"max_s": 2.3244698080000035, "median_s": 1.6610587174999978, "min_s": 1.4607877910000298, "samples_s": [2.3244698080000035, 1.7254772989999765, 1.596640136000019, 1.4607877910000298]}}.
- The plans show file scans and aggregate operations; they are not elapsed-time measurements.
## Rerun and recovery
Four timed samples per format follow warm-up. No explicit DataFrame cache is used;
OS/JVM/Delta metadata caches are uncontrolled. This is not a cold-cache experiment.
The final archive preserves the workspace and reports for Day 2.
## Decision and next step
Use scheduled compute for the stated two-hour daily workload: always-on
1460.00 TU versus scheduled 185.0000 TU.
TU are hypothetical teaching units, not money or cloud quotations.
The break-even workload is 23.25 hours/day;
at 23.75 hours/day scheduled compute can cost more.
The tiny local sample cannot establish a universal CSV/Delta speed ranking or production scalability.
## Daily question
See [REFLECTION.md](REFLECTION.md).
