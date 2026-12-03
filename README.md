# Masar Mini-Lakehouse

An end-to-end mini-lakehouse for synthetic transport data. It turns trip files and Kafka GPS events into traceable, validated data products for BI and AI.

**Abdulwahab Alnassar** · Modern Data Engineering for AI Systems · SDAIA Academy / King Saud University

[![Open the executed Day 5 notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day05/STUDENT.ipynb)

[Technical write-up](student/PROJECT_README.md) · [Rubric evidence](student/PROJECT_README.md#rubric-evidence) · [Run in Colab](#run-in-colab)

![Masar results from all five days. The BI release reconciled 75 trips totaling SAR 1,880.60 and 217 distinct GPS events from 219 Kafka receipts. The release verified eight tables and eight CSV exports. Three future targets are unobserved.](docs/media/masar-run-evidence.png)

## Key results

| Scenario | Observed result | Run evidence |
|---|---|---|
| Bronze replay | **144 raw trip receipts** preserved two deliveries of **72 trips**, with source hashes retained. | [Bronze report](student/results/day01/day01_bronze_3hbm9xz1/reports/bronze.json) |
| Silver and dbt | Three late trips increased the trusted population from **72 to 75**. Native dbt verified base, rerun, late-arrival and late-replay results. | [Silver report](student/results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json) · [dbt run](student/results/day02/dbt_validation_kutbca7p/reports/dbt_attempt.json) |
| Kafka restart and replay | Restarting from the same checkpoint held both counts at 216. Replay added two deliveries without adding event IDs. One late event brought the final counts to **219 receipts and 217 distinct events**. | [Streaming report](student/results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json) |
| Quality gate | Great Expectations rejected the **82-row batch**. The row policy quarantined **7** records with reasons, and the remaining **75** passed a separate validation. | [Quality report](student/results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json) |
| Fare correction | Delta Lake recorded an approved fare change from **SAR 18.00 to SAR 23.00**. The approved snapshot kept the same 75 corrected trips and totaled **SAR 1,880.60**. | [Delta transactions](student/results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json) |
| Gold recovery and serving | A failed candidate left the prior release readable. The recovery matched all eight table hashes, and serving verified **8 CSV exports**, **75 facts** and **3 unobserved future targets**. | [Recovery](student/results/day05/day01_bronze_3hbm9xz1/reports/day05_recovery.json) · [Serving report](student/results/day05/day01_bronze_3hbm9xz1/reports/day05_serving_latest.json) |

## Lab evidence

| Day | What the project added | Notebook | Notes and reflection |
|:--|:--|:--|:--|
| 1 | Bronze ingestion, source evidence and scan comparison | [Executed notebook](day01/STUDENT.ipynb) · [Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day01/STUDENT.ipynb) | [Ingestion](student/day01/LAB01_NOTES.md) · [Scan](student/day01/LAB02_NOTES.md) · [Reflection](student/day01/REFLECTION.md) |
| 2 | Typed Silver, late arrivals and native dbt validation | [Executed notebook](day02/STUDENT.ipynb) · [Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day02/STUDENT.ipynb) | [Silver and dbt](student/day02/LAB03_NOTES.md) · [Reflection](student/day02/REFLECTION.md) |
| 3 | Delta corrections, constraints and recovery drill | [Executed notebook](day03/STUDENT.ipynb) · [Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day03/STUDENT.ipynb) | [Transactions and recovery](student/day03/LAB04_NOTES.md) · [Reflection](student/day03/REFLECTION.md) |
| 4 | Kafka streaming, a quality gate and governance | [Executed notebook](day04/STUDENT.ipynb) · [Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day04/STUDENT.ipynb) | [Streaming](student/day04/LAB05_NOTES.md) · [Quality](student/day04/LAB06_NOTES.md) · [Reflection](student/day04/REFLECTION.md) |
| 5 | Gold data products, BI, AI features and release recovery | [Executed notebook](day05/STUDENT.ipynb) · [Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/day05/STUDENT.ipynb) | [Release recovery](student/day05/LAB07_NOTES.md) · [BI and AI](student/day05/LAB08_NOTES.md) · [Reflection](student/day05/REFLECTION.md) |

[Pipeline architecture](student/PROJECT_README.md#pipeline-architecture) · [Eight CSV exports](student/PROJECT_README.md#gold-bi-and-ai-delivery) · [Dataset and limits](student/PROJECT_README.md#dataset-and-limits)

## Run in Colab

1. Start with Day 1 for a fresh run. Open the notebook in Colab and save a personal copy to Google Drive.
2. Select a CPU runtime with Python 3.12. The setup cell checks the Java and package versions.
3. Starting with Day 2, restore the previous day's handoff from `MyDrive/Masar_Project/`. Day 5 resumes from `day04_handoff.zip`.
4. Run the cells in order and save the executed notebook, evidence ZIP and next handoff.

[Runtime setup](docs/SETUP.md) · [GitHub and Drive workflow](docs/GIT_WORKFLOW.md)

## Course materials

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)** at [SDAIA Academy](https://github.com/SDAIAAcademy), using course materials by **Meaad Al-Marri**. #SDAIAAcademy

[Learning portal](https://almiyead-rgb.github.io/masar-ai-data-engineering-ksu/) · [Course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering) · [Project brief](project/README.md) · [Rubric](assessment/RUBRIC.md) · [Submission guide](project/SUBMISSION.md)
