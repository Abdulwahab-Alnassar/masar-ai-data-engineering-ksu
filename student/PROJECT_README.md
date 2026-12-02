# My Masar Mini-Lakehouse project
**Abdulwahab Alnassar — Day 4 checkpoint**
## Course credit
Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)**,
using course materials by **Meaad Al-Marri**.
[SDAIA Academy](https://github.com/SDAIAAcademy). #SDAIAAcademy
Based on [the course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu)
and [original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering).
## Business problem
Repeated deliveries can inflate trip counts. Late trips and fare corrections can make reports disagree.
The project preserves source history and will build trusted reporting and AI/BI data products.
## Architecture
Sources → Bronze → Silver → Gold.
Spark and Delta power Bronze and Silver. dbt organizes the Silver models, tests and lineage.
Kafka and Spark ingest event receipts. Great Expectations and row rules gate trip promotion.
Compute runs in Colab; Drive holds continuation archives; GitHub holds code and evidence.
## How to run
Open [Day 1](../day01/STUDENT.ipynb) in Colab and save a personal Drive copy.
Select CPU runtime 2026.07 (Python 3.12), then run the cells in order.
Course code used: e5d3d6977e9ae159b2df23e6d41625fd1029131f. Actual environment details are in [Lab 01 notes](day01/LAB01_NOTES.md).
Keep MyDrive/Masar_Project/day01_handoff.zip. Restore it before continuing in a fresh Day 2 session.
Continue with [Day 2](../day02/STUDENT.ipynb). Restore `MyDrive/Masar_Project/day02_handoff.zip` before running
[Day 3](../day03/STUDENT.ipynb) in a fresh session. For [Day 4](../day04/STUDENT.ipynb), use `MyDrive/Masar_Project/day03_handoff.zip`. The final notebook is [Day 5](../day05/STUDENT.ipynb). Restore `MyDrive/Masar_Project/day04_handoff.zip` first.
## My observed results
| Stage | Observed result | Evidence |
|---|---|---|
| Bronze | 144 receipts, 72 unique trips, 6 drivers, 216 GPS events | [Report](results/day01/day01_bronze_3hbm9xz1/reports/bronze.json) |
| Local scan | Equal 72-row inputs and matching fare aggregates | [Report](results/day01/day01_bronze_3hbm9xz1/reports/benchmark.json) |
| Silver | 75 trips, SAR 1875.60; 150 receipts after replay | [Report](results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json) |
| dbt | [72, 72, 75, 75] trips across four passing phases | [Report](results/day02/dbt_validation_kutbca7p/reports/dbt_attempt.json) |
| Delta correction | 75 trips, SAR 1880.60; corrected fare SAR 23.00 | [Transactions](results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json) |
| Recovery tests | 75 → 74 → 75 rows on a copy; VACUUM dry run | [Maintenance](results/day03/day01_bronze_3hbm9xz1/reports/day03_maintenance_latest.json) |
| Kafka streaming | 219 receipts, 217 distinct events | [Report](results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json) |
| GX quality gate | 82 rejected as a batch, 7 quarantined, 75 revalidated and approved | [Report](results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json) |
| AI/BI | Upcoming lab | Day 5 |
## Daily reflections
[Day 1 reflection](day01/REFLECTION.md) · [Day 2 reflection](day02/REFLECTION.md) · [Day 3 reflection](day03/REFLECTION.md) · [Day 4 reflection](day04/REFLECTION.md)
## Governance and limitations
Only the supplied synthetic dataset is used. Raw source values and hashes are retained.
No real GPS/customer data, credentials or tokens are included in this submission.
Production access and retention controls remain design considerations, not implemented controls.
No production-scale or trained-model accuracy claim is made.
## Version
Repository: https://github.com/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu
Branch: main. Use GitHub history to identify the latest submission commit.
