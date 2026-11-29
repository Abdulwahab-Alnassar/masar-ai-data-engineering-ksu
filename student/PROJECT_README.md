# My Masar Mini-Lakehouse project
**Abdulwahab Alnassar — Day 1 checkpoint**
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
Spark processes data, Delta provides versioned tables, and subsequent course days add
dbt transformations, Kafka event ingestion and Great Expectations quality checks.
Compute runs in Colab; Drive holds continuation archives; GitHub holds code and evidence.
## How to run
Open [Day 1](../day01/STUDENT.ipynb) in Colab and save a personal Drive copy.
Select CPU runtime 2026.07 (Python 3.12), then run the cells in order.
Course code used: e5d3d6977e9ae159b2df23e6d41625fd1029131f. Actual environment details are in [Lab 01 notes](day01/LAB01_NOTES.md).
Keep MyDrive/Masar_Project/day01_handoff.zip. Restore it before continuing in a fresh Day 2 session.
Later course notebooks: [Day 2](../day02/STUDENT.ipynb), [Day 3](../day03/STUDENT.ipynb),
[Day 4](../day04/STUDENT.ipynb), [Day 5](../day05/STUDENT.ipynb). These later days are not completed yet.
## My observed results
| Stage | Observed result | Evidence |
|---|---|---|
| Bronze | 144 receipts, 72 unique trips, 6 drivers, 216 GPS events | [Report](results/day01/day01_bronze_3hbm9xz1/reports/bronze.json) |
| Local scan | Equal 72-row inputs and matching fare aggregates | [Report](results/day01/day01_bronze_3hbm9xz1/reports/benchmark.json) |
| Silver/dbt, Delta correction, streaming/quality, AI/BI | Scheduled for Days 2–5; not executed | No completion claim |
## Daily reflections
[Day 1 reflection](day01/REFLECTION.md). Days 2–5 will be added after their labs.
## Governance and limitations
Only the supplied synthetic dataset is used. Raw source values and hashes are retained.
No real GPS/customer data, credentials or tokens are included in this submission.
Production access and retention controls remain design considerations, not implemented controls.
No production-scale or trained-model accuracy claim is made.
## Version
Repository: https://github.com/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu
Branch: main. Use GitHub history to identify this Day 1 submission commit.
