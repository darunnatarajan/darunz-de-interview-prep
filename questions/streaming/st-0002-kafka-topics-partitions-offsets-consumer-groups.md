---
id: st-0002
title: "Kafka basics: topics, partitions, offsets, consumer groups and ordering"
topic: streaming/kafka
level: [1-3y, 3-5y]
difficulty: medium
roles: [data-engineer, streaming-engineer, big-data-engineer]
rounds: [screening, scenario]
platforms: [kafka]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Kafka basics: topics, partitions, offsets, consumer groups and ordering

## Question

Explain Kafka's core ideas: topic, partition, offset, consumer group and replication. Does Kafka guarantee message order? How would you make sure all events for one order are processed in sequence?

## 30-second answer

A topic is a named log of events, split into partitions so it can scale. Each message in a partition gets an increasing number called the offset. Consumers in the same consumer group share the partitions, and each partition is read by only one consumer in the group, which tracks its position by committing offsets. Each partition is copied to several brokers (replication), with one leader and followers. Kafka keeps order only inside a partition, not across the whole topic. So I use the order id as the message key: the same key always goes to the same partition, and all events for that order stay in sequence.

## Full answer

**The building blocks**

| Term | What it is | Food delivery example |
|---|---|---|
| Broker | A Kafka server. A cluster has several. | 3 brokers in Mumbai region |
| Topic | A named, append-only log of events | `order-events` |
| Partition | One ordered slice of a topic; the unit of parallelism | `order-events` has 12 partitions |
| Offset | Position of a message inside one partition, increasing by 1 | partition 4, offset 98123 |
| Key | Optional value used to pick the partition | `order_id` |
| Producer | App that writes messages | Order service |
| Consumer group | A set of consumers that share the work of reading a topic | `delivery-eta-service` |
| Replication factor | Number of copies of each partition | 3 |

**How partitions and keys work**

- With a key, the default partitioner hashes the key to pick a partition. Same key, same partition (as long as the partition count does not change).
- Without a key, messages are spread across partitions for balance, so there is no useful order.
- Adding partitions later changes which partition a key maps to, so ordering per key can break during the change. Plan the partition count up front.

**Consumer groups and offsets**

- Inside one group, each partition is assigned to exactly one consumer. A consumer can own several partitions.
- So the useful number of consumers in a group is at most the number of partitions. With 12 partitions, a 13th consumer sits idle.
- Different groups read the same topic independently. The ETA service and the analytics loader each get every message.
- A consumer commits the offset it has processed. Committed offsets are stored by Kafka in an internal topic (`__consumer_offsets`). After a crash or rebalance, the new owner starts from the last committed offset.
- Consumer lag = latest offset in the partition minus the committed offset. Rising lag means consumers are falling behind.
- Messages are not deleted when read. They stay until the retention time or size limit, so a group can rewind and replay.

**Replication**

- Each partition has one leader replica, which handles reads and writes, and follower replicas on other brokers.
- Followers that are caught up form the in-sync replica set (ISR).
- With producer `acks=all`, a write is acknowledged only after all in-sync replicas have it. With topic setting `min.insync.replicas=2` and replication factor 3, the topic survives one broker failure without losing acknowledged writes.
- If the leader fails, an in-sync follower becomes the new leader.
- Since Kafka 4.0, Kafka runs only in KRaft mode: cluster metadata is managed by Kafka's own controllers, and ZooKeeper is no longer used.

**Ordering, step by step**

1. Order is guaranteed only within one partition.
2. Pick a key that matches what must stay in order: `order_id` for order status events, `upi_txn_id` or `account_id` for payment events.
3. Keep producer retries safe for ordering: use the idempotent producer (on by default in recent Kafka versions), which stops retries from creating duplicates or reordering within a partition.
4. On the consumer side, process one partition's messages in order. If you hand messages to a thread pool, you can lose the order again.

Producer example with the confluent-kafka Python client (not run here):

```python
import json
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": "broker1:9092,broker2:9092,broker3:9092",
    "acks": "all",
    "enable.idempotence": True,
})

event = {"order_id": "ORD-1001", "status": "PICKED_UP", "city": "Chennai"}

producer.produce(
    topic="order-events",
    key=event["order_id"],            # same order -> same partition -> in order
    value=json.dumps(event),
)
producer.flush()
```

Creating a topic and checking lag with the Kafka CLI tools (not run here):

```bash
kafka-topics.sh --bootstrap-server broker1:9092 --create \
  --topic order-events --partitions 12 --replication-factor 3

kafka-consumer-groups.sh --bootstrap-server broker1:9092 \
  --describe --group delivery-eta-service
```

**Choosing the partition count.** Base it on the target throughput and the number of consumers you want to run in parallel, with room to grow. Too few partitions limits parallelism. Very many partitions add overhead on brokers and slow down recovery.

Docs: https://kafka.apache.org/blog/2025/03/18/apache-kafka-4.0.0-release-announcement/

## Follow-ups they ask

- **What happens when a consumer in the group dies?** The group rebalances: its partitions move to the other consumers, which continue from the last committed offsets. Messages processed but not committed are read again, so processing should be idempotent.
- **Auto commit vs manual commit?** Auto commit commits on a timer, so a crash can skip or repeat messages. Manual commit after processing gives at-least-once delivery, which is the usual choice for pipelines.
- **One key is very hot (a big restaurant chain). What now?** That partition becomes a hotspot. Options: a more detailed key (`restaurant_id` plus `order_id`) if strict per-restaurant order is not needed, or splitting the hot key with a suffix and merging downstream.
- **How long does Kafka keep data?** Per topic, by time (`retention.ms`) or size. Log compaction is another mode: Kafka keeps at least the latest value per key, useful for "current state" topics such as customer profiles.
- **Can two consumers in the same group read the same partition?** Not in a classic consumer group. Kafka 4.0 added share groups (queue-style consumption) as early access, which work differently.

## Common mistakes

- Saying Kafka guarantees order across the whole topic.
- Running more consumers than partitions and expecting more speed.
- Sending events without a key and then expecting per-order sequence.
- Increasing partitions on a live keyed topic without thinking about key-to-partition mapping.
- Thinking a message is removed once a consumer reads it.

## Related questions

- [Batch vs micro-batch vs real-time streaming](st-0001-batch-vs-micro-batch-vs-real-time.md)
- [Exactly-once in streaming: idempotent sinks, checkpoints and transactions](st-0005-exactly-once-streaming-idempotent-sinks-transactions.md)
- [Pub/Sub basics and how it compares to Kafka](../gcp/gcp-0004-pubsub-basics-vs-kafka.md)
- [Change data capture methods](../etl-elt-pipelines/etl-0003-change-data-capture-methods.md)

---

**Darunz** · Darun N · Chennai
