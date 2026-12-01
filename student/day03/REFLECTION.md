# Day 3 reflection

## Question

A fare was corrected from SAR 18 to SAR 23. If the same approved revision arrives again, should it become SAR 28? Explain why.

## My first answer

The fare stays at SAR 23.00. The merge stores the approved amount for SYN_T0001 at source revision 2. Receiving the same revision and payload again leaves that row unchanged. An older revision also cannot replace the approved value.

## Evidence from my run

PySpark read SAR 23.00 for SYN_T0001 and SAR 1880.60 across 75 Silver trips. The business-content hash was identical after the correction, identical replay and stale replay. See [transactions report](../results/day03/day01_bronze_3hbm9xz1/reports/day03_transactions.json).

## What I corrected after discussion

Compared with the model answer on slide 20. No correction needed. Both explanations treat SAR 23.00 as the approved value. The matching business-content hashes confirm that resending the correction leaves Silver unchanged.
