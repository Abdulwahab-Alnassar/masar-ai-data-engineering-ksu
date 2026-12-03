# Day 5 reflection

## Question

The BI fact table has 75 rows and the AI feature table has three. What does a row represent in each table, and were any trips lost?

## My first answer

All 75 trips are still in the BI fact table, where a row represents one trip. The AI table groups eligible historical observations by city, decision cutoff and prediction hour. Three feature rows describe three prediction contexts for this run. Their row count answers a different question from the trip count.

## Evidence from my run

The selected release contains 75 trip facts and 3 feature rows. I also verified 3 unknown future targets. [Serving report](../results/day05/day01_bronze_3hbm9xz1/reports/day05_serving_latest.json).

## What I corrected after discussion

The slide 20 answer agrees. I clarified that the feature row uses both the cutoff and the prediction hour as well as the city, and only eligible historical data contributes.
