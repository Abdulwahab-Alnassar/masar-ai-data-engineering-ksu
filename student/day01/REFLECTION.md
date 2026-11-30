# Day 1 reflection

## Question

Bronze contains 144 trip receipt rows, but only 72 unique trip IDs. How many business trips do you have, and why should the raw receipt history be retained?

## My first answer

There are 72 business trips. The 144 Bronze rows are two deliveries of the same 72 trips (base_001 and replay_002), not 144 different trips. Keeping both raw deliveries preserves source provenance and an audit trail, supports replay and debugging, and lets Silver apply a deliberate business-key deduplication policy.

## Evidence from my run

Lab 01 observed 144 receipts and 72 distinct trip_id values, 6 drivers and 216 GPS events. Evidence: outputs/day01_bronze_3hbm9xz1/reports/bronze.json and outputs/day01_metrics.json.

## What I corrected after discussion

Compared with the model answer on slide 20. No correction needed. The run showed 144 Bronze receipts for 72 distinct trips, and the batch IDs and source metadata preserve the history of both deliveries.
