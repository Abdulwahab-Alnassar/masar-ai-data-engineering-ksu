# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

Silver stays at 75 trips. The late file repeats the same three trip_id values. The pipeline chooses one validated candidate per trip_id and merges by that key. Bronze can record the new delivery while Silver keeps one row per trip.

## Evidence from my run

PySpark read back 75 Silver trips totaling SAR 1875.60 and 150 Bronze receipts. dbt phases returned [72, 72, 75, 75]. See the Day 2 Silver and dbt reports.

## What I corrected after discussion

[Add a correction if needed, keeping your first answer.]
