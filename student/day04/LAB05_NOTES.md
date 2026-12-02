# Day 4 — Lab 05 streaming evidence

UTC: 2026-12-02T14:00:34.228718+00:00 · Course checkout: `e26a34c7b618ad2638c2b7b54dca3504f027a137` · Dataset manifest SHA-256: `20a7e45bed2980b9394c10e8532da3b9f40f614366bb2df26a88610253e768e3`. Colab CPU, Python 3.12.13, Java 17, Spark 3.5.8.

Run `ba2587d06b6e4a0abd9a494d0ddce859`, topic `masar-day04-ba2587d06b6e4a0abd9a494d0ddce859`. The producer sent supplied GPS
fixtures to a local Kafka broker. Spark consumed the messages into raw Delta and
built the distinct-event snapshot from the stored deliveries.

| Phase | Kafka receipts | Distinct event IDs |
|---|---:|---:|
| base | 216 | 216 |
| restart | 216 | 216 |
| replay | 218 | 216 |
| late | 219 | 217 |

The restart reused the same query identity, checkpoint and destination and created
a new execution ID. With no new publish, both counts stayed at 216. The replay
added two transport records with different offsets and the same event IDs. The
late event `SYN_E_LATE001` added one distinct event because its ID was new.

Kafka topic, partition and offset identify a transport record. `event_id` identifies
the business event. In the slide activity, identical payloads with the same `event_id`
at different offsets count as two deliveries and one distinct event. This matches the
activity answer on slide 10. All acknowledged offsets reconciled to the consumed data.
The checkpoint test exercised successive executions against the same broker.
After a new runtime, restore Day 3 and use a new topic and checkpoint for a full rerun.
Day 5 can read the saved Delta snapshots.

[Streaming phases, checkpoint and offset evidence](../results/day04/day01_bronze_3hbm9xz1/reports/day04_stream_latest.json)
