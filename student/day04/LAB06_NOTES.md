# Day 4 — Lab 06 quality evidence

UTC: 2026-12-02T14:00:34.228718+00:00 · Course checkout: `e26a34c7b618ad2638c2b7b54dca3504f027a137` · Dataset manifest SHA-256: `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`. Colab CPU, Python 3.12.13, Java 17, Spark 3.5.8.

Run `304517c9257c4020adf4798fe9880498` started from the corrected Day 3 Silver table. Great
Expectations checked the bounded trip snapshot, and the row policy classified
defects before promotion. Checkpoints wrote Data Docs for all three cases.

| Validation | Trip rows | GX success |
|---|---:|---|
| trusted | 75 | True |
| mixed | 82 | False |
| rechecked | 75 | True |

The candidate reconciled to 82 = 75 + 7. Seven rows went to a separate quarantine
table. The row rejection rate was 8.54%.
Observed reason counts: `INVALID_CITY` (1), `INVALID_DISTANCE` (1), `INVALID_DURATION` (1), `INVALID_FARE` (1), `INVALID_TIMESTAMP` (1), `MISSING_TRIP_ID` (1), `UNKNOWN_DRIVER` (1).

The rechecked candidate passed GX and the row policy. The approved 75 trips matched
the corrected Day 3 business-content hash and totaled SAR 1880.60.
The original Silver table remained available for recovery. The rejection evidence
stays associated with the original candidate.

Monitoring fields from the quality report:

- Scenario freshness: `{"as_of": "2026-06-04T03:04:00Z", "delivery": {"age_seconds": 240, "limit_seconds": 300, "status": "PASS"}, "source_event": {"age_seconds": 33540, "limit_seconds": 43200, "status": "PASS"}}`.
  These ages reference a teaching clock and represent event and delivery freshness.
- City distribution versus corrected Silver: `{"baseline_counts": {"Dammam": 25, "Jeddah": 25, "Riyadh": 25}, "current_counts": {"Dammam": 25, "Jeddah": 25, "Riyadh": 25}, "meaning": "Fixture-relative diagnostic; not statistical significance or real population drift.", "metric": "categorical_total_variation_distance", "status": "PASS", "threshold": 0.1, "value": 0.0}`.

[Quality and quarantine report](../results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json) · [Observed metrics](../results/day04/day04_metrics.json)
