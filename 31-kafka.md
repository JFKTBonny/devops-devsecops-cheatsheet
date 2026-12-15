# Apache Kafka cheatsheet

> A distributed, durable event log. Producers append events to topics; consumer groups read
> them at their own pace. Ops work is mostly topics, consumer lag and broker health.

## Mental model

- **Topic → partitions → ordered, immutable log of records.** Ordering is guaranteed **only
  within a partition**; records with the same **key** go to the same partition.
- **Consumer group** = a set of consumers sharing a topic: each partition is read by exactly
  one member. More consumers than partitions means idle consumers.
- **Offsets** = position per partition per group, committed by consumers. **Lag** = latest
  offset − committed offset: the key health metric.
- **Retention is by time/size, not by consumption**: reading doesn't delete. Compacted topics
  keep the latest value per key.
- **KRaft mode** (no ZooKeeper, the only mode in Kafka 4.x): controllers keep metadata via
  Raft; brokers serve data.
- **Replication**: `replication.factor` copies, `min.insync.replicas` + producer `acks=all`
  for durability.

## Install & verify

```bash
# CLI scripts ship with Kafka: /opt/kafka/bin/*.sh (apache/kafka image)
kafka-topics.sh --version
kafka-broker-api-versions.sh --bootstrap-server kafka:9092 | head -3
kubectl exec -it kafka-0 -- /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --list
```
Add `--command-config client.properties` to any command for TLS/SASL clusters.

## Everyday commands

### Topics
| Command | What it does |
|---|---|
| `kafka-topics.sh --bootstrap-server $B --list` | List topics |
| `kafka-topics.sh --bootstrap-server $B --describe --topic orders.events` | Partitions, leaders, replicas, ISR |
| `kafka-topics.sh --bootstrap-server $B --create --if-not-exists --topic orders.events --partitions 3 --replication-factor 3` | Create (idempotent) |
| `kafka-topics.sh --bootstrap-server $B --alter --topic orders.events --partitions 6` | Add partitions (**⚠** changes key → partition mapping) |
| `kafka-topics.sh --bootstrap-server $B --delete --topic old` | **⚠** Delete |
| `kafka-topics.sh --bootstrap-server $B --describe --under-replicated-partitions` | Replication problems |
| `kafka-configs.sh --bootstrap-server $B --describe --entity-type topics --entity-name orders.events` | Topic config overrides |
| `kafka-configs.sh --bootstrap-server $B --alter --entity-type topics --entity-name orders.events --add-config retention.ms=604800000` | Change retention (7 days) |

### Consumer groups
| Command | What it does |
|---|---|
| `kafka-consumer-groups.sh --bootstrap-server $B --list` | Groups |
| `kafka-consumer-groups.sh --bootstrap-server $B --describe --group inventory` | Per partition: current offset, end offset, **LAG**, owner |
| `… --describe --group inventory --members` | Members and how many partitions each has |
| `… --describe --group inventory --state` | Group state (Stable, Rebalancing, Empty) |
| `… --group inventory --reset-offsets --to-earliest --topic orders.events --dry-run` | Preview an offset reset |
| `… --reset-offsets --to-datetime 2026-12-15T00:00:00.000 --execute` | Replay from a time (**group must be stopped**) |
| `… --reset-offsets --shift-by -100 --execute` | Go back 100 records |
| `… --delete --group old-group` | Delete a group |

### Produce & consume
| Command | What it does |
|---|---|
| `kafka-console-consumer.sh --bootstrap-server $B --topic orders.events --from-beginning --max-messages 5` | Read a few records |
| `… --property print.key=true --property print.timestamp=true --property print.partition=true` | Show metadata |
| `… --group debug-$(whoami)` | Consume as a (throwaway) group |
| `kafka-console-producer.sh --bootstrap-server $B --topic test --property parse.key=true --property key.separator=:` | Produce `key:value` lines |
| `kafka-get-offsets.sh --bootstrap-server $B --topic orders.events` | End offsets per partition |

### KRaft & cluster
| Command | What it does |
|---|---|
| `kafka-storage.sh random-uuid` | New cluster ID |
| `kafka-storage.sh format -t <id> -c server.properties` | Format storage for KRaft (once) |
| `kafka-metadata-quorum.sh --bootstrap-server $B describe --status` | Controller quorum health |
| `kafka-log-dirs.sh --bootstrap-server $B --describe` | Disk usage per partition |

## Recipes

**Is a consumer healthy?**
```bash
kafka-consumer-groups.sh --bootstrap-server $B --describe --group inventory --members
#   #PARTITIONS 0 for every member  → it joined but owns nothing (e.g. joined before the topic existed)
kafka-consumer-groups.sh --bootstrap-server $B --describe --group inventory
#   LAG growing                     → consumers too slow / stuck / crashing
```

**Create topics declaratively at deploy time** (Job / init step)
```bash
kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists \
  --topic orders.events --partitions 3 --replication-factor 3 \
  --config min.insync.replicas=2 --config retention.ms=604800000
```
Disable `auto.create.topics.enable` on brokers so typos don't create topics.

**Replay events for one consumer group**
```bash
kubectl scale deploy/catalog --replicas=0                       # stop the group first
kafka-consumer-groups.sh --bootstrap-server $B --group catalog --topic orders.events --reset-offsets --to-earliest --execute
kubectl scale deploy/catalog --replicas=2
```
Only safe if consumers are **idempotent**: they'll see every event again.

**Durable producer settings**: `acks=all`, `enable.idempotence=true`, retries on, plus topic
`min.insync.replicas=2` with replication factor 3.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Consumers connected but nothing consumed | 0 partitions assigned (joined before the topic existed, or more consumers than partitions) | `--describe --members`; restart after creating the topic, or code that waits for the topic |
| Lag grows steadily | Consumers too slow / errors / poison message | Scale up to the partition count; check logs; dead-letter topic |
| Constant rebalancing | Processing exceeds `max.poll.interval.ms`, unstable pods | Smaller `max.poll.records`, faster processing, static membership |
| `LEADER_NOT_AVAILABLE` / `UNKNOWN_TOPIC_OR_PARTITION` | Topic missing or leader election | Create the topic; check `--under-replicated-partitions` |
| Clients connect, then fail to the "wrong" host | `advertised.listeners` not reachable by clients | Advertise a name clients can resolve (Service DNS) |
| `NOT_ENOUGH_REPLICAS` | ISR below `min.insync.replicas` | Bring brokers back; check disks/network |
| Disk full | Retention too long / large messages | Lower `retention.ms`/`retention.bytes`; `kafka-log-dirs.sh` |
| Container env vars break the config | Kubernetes service links inject `KAFKA_*` vars | `enableServiceLinks: false` |

## Security & best practices

- **TLS + SASL (SCRAM or mTLS)** for clients, **ACLs** per principal and topic:
  `kafka-acls.sh --add --allow-principal User:orders --operation Write --topic orders.events`.
- **Never expose brokers publicly**; NetworkPolicies so only producers/consumers reach 9092.
- **Replication factor 3, `min.insync.replicas=2`, `acks=all`** for anything important.
- **Schemas** (Schema Registry, Avro/Protobuf/JSON Schema) and versioned event types: a
  producer change shouldn't break consumers.
- **Idempotent consumers** (dedupe on event ID): delivery is at-least-once.
- **Monitor lag, under-replicated partitions, ISR shrinks, disk** (Prometheus JMX exporter
  or Kafka Exporter).

## Gotchas

- Adding partitions breaks key ordering guarantees for existing keys.
- Deleting a topic is asynchronous; recreating it immediately can fail or race.
- Console consumers with no `--group` create random groups that pile up.
- Retention deletes whole **segments**, so data can stay a bit longer than `retention.ms`.
- A slow consumer doesn't slow producers: lag just grows until retention deletes unread data.
