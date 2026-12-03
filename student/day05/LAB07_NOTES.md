# Day 5 · Lab 07 release and recovery

UTC 2026-12-03T12:01:13.592451+00:00 · Course checkout `38f4b159c8ac6346ca28dad460dbbde017fbbdfd` · Dataset manifest SHA-256 `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3` · Colab CPU, Python 3.12.13, Java 17, Spark 3.5.8.

Lab 07 read the quality-approved trip snapshot and distinct GPS events from Day 4.
The input hashes, paths and Delta versions are recorded in the manifest. The approved
snapshot contained 75 trips, and the event input
contained 217 records.

The first complete release was `cf6fb0d5e63346f7903d9e98d25196fe`. An injected failure then
stopped a candidate after `gold.zone_hourly_demand` was written. The previous
pointer stayed valid, its release could still be read, and the failed candidate had
no completed manifest. The new release `df375ef85bf44e6ba14c60bb64ef9f4c` had the same logical
hashes for all 8 tables.

The release pointer protects the supplied local reader. The tables have separate
Delta commits. This drill exercised recovery within the Colab Spark session.

[Recovery checks](../results/day05/day01_bronze_3hbm9xz1/reports/day05_recovery.json) · [Injected failure](../results/day05/day01_bronze_3hbm9xz1/reports/day05_failures/1652f7513dfd4125a083b4b1f4040892.json) · [Selected release manifest](../results/day05/day01_bronze_3hbm9xz1/mini_lakehouse/serving_releases/df375ef85bf44e6ba14c60bb64ef9f4c/release.json)
