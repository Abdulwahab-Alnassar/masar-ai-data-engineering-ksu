# Masar governance evidence

The dataset is the synthetic `MASAR_SMALL_V1` fixture under `data/masar-small-v1/`.
Its permitted purpose is this training project. The data owner approves purpose and
access, the operator investigates failed runs, the steward reviews rule changes and
quality exceptions, and consumers select approved snapshots.

The GPS path follows source filenames and SHA-256 hashes through producer
acknowledgments, topic/partition/offset, raw Delta, the Spark checkpoint and the
217-event snapshot. The trip path follows corrected Day 3 Silver through the
82-row quality candidate, quarantine and rechecked 75-row approved snapshot.
Day 5 uses the distinct events and approved trips. [Streaming lineage](results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json) · [Trip lineage](results/day04/day01_bronze_3hbm9xz1/reports/day04_quality_latest.json)

The local broker binds to loopback. Fixed synthetic inputs, separate attempt paths,
quality checks and recorded rejection reasons were exercised. For a multi-user design,
restrict Bronze identifiers and quarantine to authorized operators and stewards.
Provide downstream users with approved tables or aggregate BI results. Authentication,
TLS and access policies would need implementation and verification before using real data.

Keep the handoffs and GitHub reports through the course review. Kafka's broker log
retention and Delta's table history are independent settings. The handoff carries
the saved Delta tables, reports and checkpoint evidence. A running Kafka service and
its topic volume belong to their original runtime. A disposition request in a real
deployment would require the owner to identify all copies and follow the institution's
approved retention and erasure procedure.
