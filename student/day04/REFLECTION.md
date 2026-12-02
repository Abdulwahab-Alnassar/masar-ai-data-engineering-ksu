# Day 4 reflection

## Question

A candidate contains 82 rows and fails validation because seven rows are invalid. What must happen before the remaining 75 rows can be approved?

## My first answer

Block the 82-row batch from downstream use. Keep it for diagnosis and record why each of the seven invalid rows was quarantined. Build a separate candidate from the other 75 rows, rerun the same validation rules, and promote that candidate after it passes.

## Evidence from my run

The actual GX and Delta run rejected the 82-row candidate, quarantined 7 rows and approved 75 rows after revalidation. See the [quality report](../results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json).

## What I corrected after discussion

Compared with the model answer on slide 20. No correction needed. Both answers require a new validation pass before approving the 75 rows.
