# Day 2 reflection

## Question

Silver contains 75 trips after three late arrivals. If you deliver the same late file again, should Silver contain 78 trips? Explain the key used by your pipeline.

## My first answer

Silver stays at 75 trips. The late file repeats the same three trip_id values. The pipeline chooses one validated candidate per trip_id and merges by that key. Bronze can record the new delivery while Silver keeps one row per trip.

## Evidence from my run

PySpark read back 75 Silver trips totaling SAR 1875.60 and 150 Bronze receipts. dbt phases returned [72, 72, 75, 75]. See the Day 2 Silver and dbt reports.

## What I corrected after discussion

Compared with the model answer on slide 20. No correction needed. When the late file was delivered under a new batch ID, Bronze increased from 147 to 150 receipts. Silver stayed at 75 trips because the replay carried the same `trip_id` values and the same trip data.
