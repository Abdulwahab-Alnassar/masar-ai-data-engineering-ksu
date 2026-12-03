# Architecture decision log
## Decision
Use a layered Mini-Lakehouse with Delta tables and separate compute/storage.
Spark runs in the Colab CPU runtime. Active Delta writes use runtime-local storage;
completed handoff archives are copied to Drive. GitHub holds code and readable evidence.
Bronze retains raw deliveries. Silver standardizes and deduplicates trips. Gold serves BI and AI outputs.

| Architecture | Fit for the transport data |
|:--|:--|
| Data warehouse | Curated tables suit reporting. Raw CSV/JSON receipts and replay would need an ingestion or archive layer. |
| File-based data lake | Raw files are easy to retain. The pipeline would need to manage typed tables, revisions and recovery separately. |
| Delta Lakehouse | Raw ingestion and typed tables share a storage layer, with versioned corrections and recovery for the serving pipeline. |
## Reason and evidence
The transport sources include CSV records and raw GPS JSON. Delta adds transactional
table history and readback while preserving the original delivery values.
Our Bronze check observed 144 receipts but
72 unique trips: receipt identity and business identity differ.
See [Bronze evidence](results/day01/day01_bronze_3hbm9xz1/reports/bronze.json).
Scheduled compute fits the illustrative two-hour/day workload.
Assumptions: {"always_on_extra_monthly": "0", "cores": "4", "days": "30", "hours_per_day": "24", "price_per_core_hour": "0.50", "scheduled_extra_monthly": "30", "startup_hours_per_day": "0.25", "storage_gib": "100", "storage_price_per_gib_month": "0.20", "work_hours_per_day": "2"}.
Calculated totals: always-on 1460.00 TU,
scheduled 185.0000 TU.
See [cost model](results/day01/day01_bronze_3hbm9xz1/reports/cost_model_result.json).
## Consequences
More layers and Delta metadata add complexity. Raw replay history increases storage but
supports audit and recovery. Each table has its own transaction; three feeds are not one atomic write.
Reconsider scheduling for continuous availability or workloads near/above
23.25 hours/day. Provider cost and production
sizing were not measured. The sources are synthetic; real GPS data would require
restricted access, a justified purpose and a retention policy.

## Day 2 Silver merge
Use one validated candidate per trip_id and merge on that key. Include late arrivals using their ingestion time while keeping the local trip date for reporting. Native readback found 150 receipts and 75 business trips after replay. See the [Silver report](results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json).
