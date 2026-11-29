# Day 1 — Lab 01 evidence notes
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
The setup, Drive/workspace, source inspection, business-key comparison and Bronze cells
in day01/STUDENT.ipynb were executed. Spark wrote and read actual Delta tables.
## Evidence and interpretation
- [Source inspection](../results/day01/day01_bronze_3hbm9xz1/reports/source_inspection.json)
- [Bronze readback](../results/day01/day01_bronze_3hbm9xz1/reports/bronze.json)
- Observed metrics: {"bronze_trip_receipts": 144, "drivers": 6, "gps_events": 216, "unique_trips": 72}
- driver_id has 6 distinct values; trip_id has 72.
  A driver can perform several trips, so trip_id is the business key.
- Grain in Bronze: one received row per delivery, with _source_file,
  _source_sha256, _batch_id and _ingested_at. Ingestion time is not trip event time.
- 10 city labels would change under trim-and-title normalization.
  Example observed: ('SYN_T0007', ' riyadh ', 'Riyadh'). Raw strings were kept unchanged.
- All Bronze report checks passed: {"base_csv_columns_are_strings": true, "business_trip_count_unchanged": true, "expected_totals": true, "initial_snapshot_retained": true, "payloads_and_source_hashes_preserved": true, "real_delta_files_present": true, "two_trip_deliveries": true}.
  This verifies the fixed fixture and readback, not real-world business accuracy.
## Rerun and recovery
The intentional replay used a different batch ID: 72 initial trip rows became
144 receipts while 72 distinct trips remained. Drivers and GPS counts stayed 6 and 216.
The verification also checks the initial 72-row Delta snapshot and original payloads.
No second independent full run or distributed exactly-once test is claimed.
The notebook reuses a successful Bronze workspace; save_day creates the continuation archive.
## Decision and next step
Retain all raw deliveries in Bronze and deduplicate business trips in Silver on Day 2.
Potential risks (not observed incidents): a repeated batch being ingested twice, schema
changes, and unauthorized access to location data in a real deployment.
A source hash detects changed bytes, not data accuracy or privacy compliance.
## Daily question
See [REFLECTION.md](REFLECTION.md).
