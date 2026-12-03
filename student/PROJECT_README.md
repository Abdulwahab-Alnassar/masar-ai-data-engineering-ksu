# Masar Mini-Lakehouse · Project write-up

**Abdulwahab Alnassar** · Days 1–5 executed in Google Colab

[Repository overview](../README.md) · [Observed results](#observed-results) · [Rubric evidence](#rubric-evidence) · [Resume in Colab](#reproduce-or-resume)

## Business problem

A transport company receives trip files, driver records and GPS events at different times. Repeated files can inflate trip counts, late records can leave older reports incomplete, and a fare correction can change a previously published total. Masar preserves the incoming records and their provenance, matches deliveries to business keys, and validates the resulting trip snapshot before approval.

## Pipeline architecture

```mermaid
flowchart TD
    Files["Trip and driver files"] --> Bronze["Bronze · raw Delta receipts"]
    Bronze --> Silver["Silver · typed and deduplicated trips"]
    Silver --> Gate["Quality gate · Great Expectations and row rules"]
    Gate -->|Invalid rows| Quarantine["Quarantine with reasons"]
    Gate -->|Revalidated| Approved["Approved trip snapshot"]
    GPS["GPS event fixtures"] --> Kafka["Kafka · topic, partition and offset"]
    Kafka --> Stream["Spark · checkpoint and raw Delta"]
    Stream --> Events["Distinct GPS events by event_id"]
    Approved --> Gold["Gold release · BI and AI products"]
    Events --> Gold
```

- **PySpark and Delta Lake** store raw deliveries, produce typed tables, and record the fare correction and recovery checks.
- **dbt** stages source data and tests Silver transformations through base, rerun, late-arrival and late-replay runs.
- **Kafka and Spark Structured Streaming** reconcile producer acknowledgments with consumed offsets, restart from the existing checkpoint, and build the event snapshot.
- **Great Expectations and row rules** record validation decisions, quarantine bad records with reasons, and revalidate a fresh candidate before promotion.
- **Colab, Drive and GitHub** carry the workflow. Delta writes run on Colab's local disk, Drive holds cumulative recovery archives, and GitHub holds code and inspectable reports.

[Architecture decisions](DECISIONS.md) · [Benchmark notes](BENCHMARKS.md) · [Governance](GOVERNANCE.md)

## Observed results

| Stage | Observed result | Run evidence |
|:--|:--|:--|
| Bronze ingestion | 144 trip receipts captured 72 unique trips, with 6 drivers and 216 GPS events. | [Source and Bronze report](results/day01/day01_bronze_3hbm9xz1/reports/bronze.json) |
| Scan comparison | Both layouts scanned a 72-row input and returned matching fare aggregates. | [Benchmark report](results/day01/day01_bronze_3hbm9xz1/reports/benchmark.json) |
| Silver transforms | 150 trip receipts after replay resolved to 75 trusted trips totaling SAR 1,875.60. | [Silver report](results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json) |
| Native dbt | All four phases passed with 72, 72, 75 and 75 trip rows. | [dbt report](results/day02/dbt_validation_kutbca7p/reports/dbt_attempt.json) |
| Delta correction and recovery | The fare for `SYN_T0001` changed from SAR 18.00 to SAR 23.00. The corrected total was SAR 1,880.60. The recovery copy went from 75 to 74 and back to 75 rows, with a VACUUM dry run. | [Transactions](results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json) · [Maintenance](results/day03/day01_bronze_3hbm9xz1/reports/day03_maintenance_latest.json) |
| Streaming | The four phases yielded 216, 216, 218 and 219 receipts, and 216, 216, 216 and 217 event IDs. | [Checkpoint and offset report](results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json) |
| Quality gate | Rejected 82 rows as a batch, quarantined 7 and approved 75 after revalidation. The approved business-data hash matched corrected Day 3 Silver. | [Validation and quarantine report](results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json) · [Metrics](results/day04/day04_metrics.json) |

[Day 1 reflection](day01/REFLECTION.md) · [Day 2 reflection](day02/REFLECTION.md) · [Day 3 reflection](day03/REFLECTION.md) · [Day 4 reflection](day04/REFLECTION.md) · [Day 5 reflection](day05/REFLECTION.md)

## Gold, BI and AI delivery

The validated release reconciled **75 trips**, **SAR 1,880.60** and **217 distinct GPS events**. The BI fact table holds one row per trip. GPS events were aggregated by trip before joining to preserve the fare totals.

| City | Trips | Fare total (SAR) |
|:--|--:|--:|
| Riyadh | 25 | 585.00 |
| Jeddah | 25 | 625.20 |
| Dammam | 25 | 670.40 |
| **Total** | **75** | **1,880.60** |

The AI inputs use data available at the **06:05 Riyadh time** decision cutoff on June 4, 2026. Each city had eight eligible completed trips in the preceding 24 hours. The three future counts for the 07:00 prediction hour remain null with an `UNOBSERVED` status.

The recovery drill preserved the previous release after a deliberate failure and matched all eight table hashes on rebuild.

| Product | Rows | Export |
|:--|--:|:--|
| `ai.zone_hourly_features` | 3 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/ai_zone_hourly_features.csv) |
| `ai.zone_hourly_labels` | 3 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/ai_zone_hourly_labels.csv) |
| `bi.dim_date` | 3 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/bi_dim_date.csv) |
| `bi.dim_driver` | 6 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/bi_dim_driver.csv) |
| `bi.dim_zone` | 3 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/bi_dim_zone.csv) |
| `bi.fact_trips` | 75 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/bi_fact_trips.csv) |
| `gold.driver_daily` | 18 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/gold_driver_daily.csv) |
| `gold.zone_hourly_demand` | 75 | [CSV](results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/gold_zone_hourly_demand.csv) |

[Product grains and keys](../day05/DATA_PRODUCTS.md) · [Release manifest](results/day05/day01_bronze_3hbm9xz1/mini_lakehouse/serving_releases/df375ef85bf44e6ba14c60bb64ef9f4c/release.json) · [Recovery](results/day05/day01_bronze_3hbm9xz1/reports/day05_recovery.json) · [BI and AI reconciliation](results/day05/day01_bronze_3hbm9xz1/reports/day05_serving_latest.json)

## Reproduce or resume

Use Google Colab's CPU runtime with Python 3.12 and Java 17. Start with a personal copy and run the setup cell to confirm the environment. The starting course checkout recorded on Day 1 was `e5d3d6977e9ae159b2df23e6d41625fd1029131f`. [Environment evidence](day01/LAB01_NOTES.md) · [Setup guide](../docs/SETUP.md)

| Notebook | Archive to restore in a fresh session |
|:--|:--|
| [Day 1 · Bronze and scans](../day01/STUDENT.ipynb) | Start with the supplied dataset |
| [Day 2 · Silver and dbt](../day02/STUDENT.ipynb) | `day01_handoff.zip` |
| [Day 3 · Delta transactions](../day03/STUDENT.ipynb) | `day02_handoff.zip` |
| [Day 4 · Streaming and quality](../day04/STUDENT.ipynb) | `day03_handoff.zip` |
| [Day 5 · Gold and delivery](../day05/STUDENT.ipynb) | `day04_handoff.zip` |

The archives live under `MyDrive/Masar_Project/`. On Day 5, the notebook restored the Day 4 archive into a separate workspace, then restored the final archive into a fresh folder and verified the selected release manifest and eight CSV hashes. [Save and resume workflow](../docs/GIT_WORKFLOW.md)

## Rubric evidence

| Assessment criterion | Evidence to inspect |
|:--|:--|
| Business problem, architecture and cost | [Pipeline architecture](#pipeline-architecture) · [Architecture and cost decision](DECISIONS.md) · [Scan measurements](BENCHMARKS.md) |
| Bronze, ELT, Silver and dbt | [Source checks and Bronze](day01/LAB01_NOTES.md) · [Silver, late arrivals and dbt](day02/LAB03_NOTES.md) |
| Delta reliability and corrections | [Rejected write, revision handling and history](day03/LAB04_NOTES.md) |
| Event ingestion | [Kafka offsets, checkpoint restart and late events](day04/LAB05_NOTES.md) |
| Quality, observability and governance | [Quality gate and quarantine](day04/LAB06_NOTES.md) · [Ownership, access, lineage and retention](GOVERNANCE.md) |
| Gold, AI and BI consumers | [Product grains and keys](../day05/DATA_PRODUCTS.md) · [BI reconciliation and AI features](day05/LAB08_NOTES.md) |
| Integration and reproducibility | [Run order and archives](#reproduce-or-resume) · [Release recovery drill](day05/LAB07_NOTES.md) |
| Five daily answers | [Day 1](day01/REFLECTION.md) · [Day 2](day02/REFLECTION.md) · [Day 3](day03/REFLECTION.md) · [Day 4](day04/REFLECTION.md) · [Day 5](day05/REFLECTION.md) |

[Official project rubric](../assessment/RUBRIC.md) · [Submission guide](../project/SUBMISSION.md)

## Dataset and limits

`MASAR_SMALL_V1` is the course's fixed synthetic transport dataset. The observed checks cover data integrity, recovery and event handling for that scenario. Production access and retention policies are described in the governance notes. Performance at scale and model accuracy are outside the measured scope. [Data dictionary](../data/DICTIONARY.md) · [Governance observations](GOVERNANCE.md)

## Course credit

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**, using course materials by **Meaad Al-Marri**. [SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy

My implementation connects the five Colab runs through verified handoffs and records the reconciliation from raw receipts through the final BI and AI exports.

Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) and [the original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).
