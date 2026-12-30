# Masar Mini-Lakehouse

An end-to-end mini-lakehouse for synthetic transport data. It turns trip files and Kafka GPS events into traceable, validated data products for BI and AI.

**Abdulwahab Alnassar** · Modern Data Engineering for AI Systems · SDAIA Academy / King Saud University

[![Open the complete Masar project in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/Masar_Project.ipynb)

[Technical write-up](student/PROJECT_README.md) · [Rubric evidence](student/PROJECT_README.md#rubric-evidence) · [Run in Colab](#run-in-colab)

![Masar results from all five days. The BI release reconciled 75 trips totaling SAR 1,880.60 and 217 distinct GPS events from 219 Kafka receipts. The release verified eight tables and eight CSV exports. Three future targets are unobserved.](docs/media/masar-run-evidence.png)

## Project overview

Masar addresses a fictional transport company's data reliability problem: repeated trip deliveries, late GPS events, invalid records, and fare corrections can otherwise make BI reports inconsistent. The project builds a reproducible five-day pipeline with **PySpark, Delta Lake, dbt, Kafka, and Great Expectations**, from raw ingestion to verified BI tables and point-in-time AI features.

## Key results

| Scenario | Observed result | Run evidence |
|---|---|---|
| Bronze replay | **144 raw trip receipts** preserved two deliveries of **72 trips**, with source hashes retained. | [Bronze report](student/results/day01/day01_bronze_3hbm9xz1/reports/bronze.json) |
| Silver and dbt | Three late trips increased the trusted population from **72 to 75**. Native dbt verified base, rerun, late-arrival and late-replay results. | [Silver report](student/results/day02/day01_bronze_3hbm9xz1/reports/day02_silver.json) · [dbt run](student/results/day02/dbt_validation_kutbca7p/reports/dbt_attempt.json) |
| Kafka restart and replay | Restarting from the same checkpoint held both counts at 216. Replay added two deliveries without adding event IDs. One late event brought the final counts to **219 receipts and 217 distinct events**. | [Streaming report](student/results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json) |
| Quality gate | Great Expectations rejected the **82-row batch**. The row policy quarantined **7** records with reasons, and the remaining **75** passed a separate validation. | [Quality report](student/results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json) |
| Fare correction | Delta Lake recorded an approved fare change from **SAR 18.00 to SAR 23.00**. The approved snapshot kept the same 75 corrected trips and totaled **SAR 1,880.60**. | [Delta transactions](student/results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json) |
| Gold recovery and serving | A failed candidate left the prior release readable. The recovery matched all eight table hashes, and serving verified **8 CSV exports**, **75 facts** and **3 unobserved future targets**. | [Recovery](student/results/day05/day01_bronze_3hbm9xz1/reports/day05_recovery.json) · [Serving report](student/results/day05/day01_bronze_3hbm9xz1/reports/day05_serving_latest.json) |

## Technical pipeline

```mermaid
flowchart TD
    T["Trip and driver files"] --> B["Bronze · raw Delta receipts"]
    B --> S["Silver · typing, deduplication and dbt"]
    S --> V["Quality gate · Great Expectations"]
    V -->|Invalid rows| Q["Quarantine"]
    V -->|Approved snapshot| G["Gold · verified release"]
    P["GPS events"] --> K["Kafka"]
    K --> C["Spark streaming · checkpoint"]
    C --> D["Distinct GPS events"]
    D --> G
    G --> BI["BI facts and dimensions"]
    G --> AI["Point-in-time AI features"]
```

The release verifies source provenance, late-arrival handling, business keys, quarantine decisions and recovery. It uses a fixed synthetic course dataset; production-scale performance and downstream model accuracy are outside the measured scope.

## Lab evidence

| Day | What the project added | Notes and reflection |
|:--|:--|:--|
| 1 | Bronze ingestion, source evidence and scan comparison | [Ingestion](student/day01/LAB01_NOTES.md) · [Scan](student/day01/LAB02_NOTES.md) · [Reflection](student/day01/REFLECTION.md) |
| 2 | Typed Silver, late arrivals and native dbt validation | [Silver and dbt](student/day02/LAB03_NOTES.md) · [Reflection](student/day02/REFLECTION.md) |
| 3 | Delta corrections, constraints and recovery drill | [Transactions and recovery](student/day03/LAB04_NOTES.md) · [Reflection](student/day03/REFLECTION.md) |
| 4 | Kafka streaming, a quality gate and governance | [Streaming](student/day04/LAB05_NOTES.md) · [Quality](student/day04/LAB06_NOTES.md) · [Reflection](student/day04/REFLECTION.md) |
| 5 | Gold data products, BI, AI features and release recovery | [Release recovery](student/day05/LAB07_NOTES.md) · [BI and AI](student/day05/LAB08_NOTES.md) · [Reflection](student/day05/REFLECTION.md) |

[Pipeline architecture](student/PROJECT_README.md#pipeline-architecture) · [Eight CSV exports](student/PROJECT_README.md#gold-bi-and-ai-delivery) · [Dataset and limits](student/PROJECT_README.md#dataset-and-limits)

## Repository structure

| Path | Contents |
|---|---|
| [Masar_Project.ipynb](Masar_Project.ipynb) | Main notebook: the complete five-day student implementation and captured outputs. |
| [student/](student/) | Technical write-up, lab evidence, decisions and run results. |
| [docs/media/](docs/media/) | Project results preview. |
| [data/](data/) | Synthetic transport fixtures and data dictionary. |
| [day01/](day01/) – [day05/](day05/) | Original daily course materials, labs and reference workflows. |
| [day02/dbt/](day02/dbt/) | Native dbt transformations and data tests. |
| [assessment/](assessment/) · [project/](project/) | Course rubric and project brief. |
| [docs/](docs/) · [environment/](environment/) | Runtime setup, course documentation and environment configuration. |

## Run in Colab

Open [Masar_Project.ipynb](Masar_Project.ipynb) in [Google Colab](https://colab.research.google.com/github/Abdulwahab-Alnassar/masar-ai-data-engineering-ksu/blob/main/Masar_Project.ipynb). All five days are sections in this notebook. For a fresh run, select a new CPU runtime with Python 3.12 and run from the top. Each section verifies and reuses the previous day's workspace. The last section saves the evidence and handoff archives.


[Runtime setup](docs/SETUP.md) · [GitHub and Drive workflow](docs/GIT_WORKFLOW.md)

## Course materials

Developed as part of **Modern Data Engineering for AI Systems (SDA-DSC-214)** at [SDAIA Academy](https://github.com/SDAIAAcademy), using course materials by **Meaad Al-Marri**. #SDAIAAcademy

[Learning portal](https://almiyead-rgb.github.io/masar-ai-data-engineering-ksu/) · [Course repository](https://github.com/almiyead-rgb/masar-ai-data-engineering-ksu) · [Original Masar materials](https://github.com/almiyead-rgb/masar-modern-data-engineering) · [Project brief](project/README.md) · [Rubric](assessment/RUBRIC.md) · [Submission guide](project/SUBMISSION.md)
