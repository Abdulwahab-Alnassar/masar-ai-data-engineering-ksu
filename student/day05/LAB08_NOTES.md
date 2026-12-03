# Day 5 · Lab 08 BI reconciliation and historical features

UTC 2026-12-03T12:01:13.592451+00:00 · Course checkout `38f4b159c8ac6346ca28dad460dbbde017fbbdfd` · Dataset manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` · Colab CPU, Python 3.12.13, Java 17, Spark 3.5.8.

Lab 08 read the eight pinned tables from release `df375ef85bf44e6ba14c60bb64ef9f4c` and
verified all 8 CSV files on readback. The Spark SQL summary
reconciled to 75 trips and SAR 1880.60. The
fact table keeps one row per trip. Aggregating GPS by trip before joining preserved
the fare grain, and the fact's GPS counts sum to 217.

| City proxy | Trips | Fare in SAR |
|:--|--:|--:|
| Z_DAMMAM | 25 | 670.40 |
| Z_JEDDAH | 25 | 625.20 |
| Z_RIYADH | 25 | 585.00 |

The historical feature table has one row per city, cutoff and prediction hour.
At the cutoff `2026-06-04T03:05:00Z`, completed trip counts for the three feature
rows were `[8, 8, 8]` in CSV order. The three target counts are null with
`UNOBSERVED` status. Empty target fields in the CSV represent unknown future counts.

For the slide activity, I would use completed trips from the past 24 hours whose
source data was available by the decision cutoff. The actual count in the next hour
belongs in the future label table. This agrees with slide 10.

[BI and AI checks](../results/day05/day01_bronze_3hbm9xz1/reports/day05_serving_latest.json) · [Feature CSV](../results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/ai_zone_hourly_features.csv) · [Label CSV](../results/day05/day01_bronze_3hbm9xz1/reports/serving/f044294213f04dc2973ab92792539414/ai_zone_hourly_labels.csv)
