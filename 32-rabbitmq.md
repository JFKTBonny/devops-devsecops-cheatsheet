# RabbitMQ cheatsheet

> A message broker for work queues, request/reply and routing. Producers publish to
> **exchanges**; **bindings** route messages to **queues**; consumers ack what they've
> processed. Ops work is queue depth, unacked messages, connections and node health.

## Mental model

- **Exchange → binding → queue.** Exchange types:

  | Type | Routes to |
  |---|---|
  | `direct` | Queues whose binding key equals the routing key |
  | `topic` | Pattern match on the routing key (`orders.*`, `#`) |
  | `fanout` | Every bound queue |
  | `headers` | Queues matching on header values |

- **Acks decide delivery.** A message stays *unacked* until the consumer acks it; if the
  consumer dies, it is redelivered. That makes delivery at-least-once, so consumers must be
  idempotent.
- **Prefetch (QoS)** caps unacked messages per consumer, and is the key fairness/throughput knob.
- **Quorum queues** (Raft-replicated) are the durable default for anything important;
  classic queues are for transient work; streams are for replayable logs.
- **Virtual hosts** isolate exchanges/queues/permissions, like namespaces.
- **Dead-letter exchanges (DLX)** catch rejected, expired or over-delivered messages.

## Install & verify

```bash
docker run -d --name rmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management    # UI on :15672
rabbitmq-diagnostics -q ping
rabbitmq-diagnostics -q status
rabbitmq-diagnostics -q check_port_connectivity
rabbitmq-diagnostics -q check_local_alarms       # memory/disk alarms block publishers
```

## Everyday commands

### Inspect (`rabbitmqctl`, on a node)
| Command | What it does |
|---|---|
| `rabbitmqctl list_vhosts` | Virtual hosts |
| `rabbitmqctl -p shop list_queues name type messages_ready messages_unacknowledged consumers` | Queue depth, unacked, consumers |
| `rabbitmqctl -p shop list_exchanges name type` | Exchanges |
| `rabbitmqctl -p shop list_bindings` | Exchange → queue routes |
| `rabbitmqctl list_connections user peer_host state` | Connections |
| `rabbitmqctl list_consumers -p shop` | Consumers and their prefetch |
| `rabbitmqctl list_users` / `list_permissions -p shop` | Users / permissions |
| `rabbitmqctl cluster_status` | Cluster members, partitions, alarms |
| `rabbitmq-queues quorum_status <queue> --vhost shop` | Quorum queue members and leader |

### Change
| Command | What it does |
|---|---|
| `rabbitmqctl add_vhost shop` | Create a vhost |
| `rabbitmqctl add_user orders '<password>'` | Create a user (prefer reading the password from a file/prompt) |
| `rabbitmqctl set_permissions -p shop orders '^orders\..*' '^(orders\..*\|payment\.request)$' '^payment\.result$'` | configure / write / read regexes |
| `rabbitmqctl set_user_tags admin administrator` | UI admin |
| `rabbitmqctl delete_user guest` | Remove the default user |
| `rabbitmqctl -p shop purge_queue payment.request` | **⚠** Drop all ready messages |
| `rabbitmqctl -p shop set_policy DLX '^payment\.' '{"dead-letter-exchange":"dlx"}' --apply-to queues` | Policy: DLX for matching queues |
| `rabbitmqctl -p shop set_policy TTL '^tmp\.' '{"message-ttl":60000}' --apply-to queues` | Message TTL |

### HTTP API (management plugin)
```bash
curl -su admin:$PASS http://localhost:15672/api/overview | jq '.queue_totals'
curl -su admin:$PASS "http://localhost:15672/api/queues/shop" | jq -r '.[] | "\(.name) ready=\(.messages_ready) unacked=\(.messages_unacknowledged) consumers=\(.consumers)"'
```

## Recipes

**Declare a durable work queue with a dead-letter queue** (usually done by the app at startup)
```
exchange  payments      (direct, durable)
queue     payment.request (quorum, x-dead-letter-exchange=payments.dlx, x-delivery-limit=5)
binding   payments --payment.request--> payment.request
exchange  payments.dlx  (fanout)  → queue payment.request.dlq
```
Poison messages go to the DLQ after 5 attempts instead of looping forever.

**Consumer settings that behave well**
- Manual acks, ack **after** the work is committed.
- `prefetch` 10–50 for fast work, 1 for long jobs.
- On a transient failure, `nack` with requeue (bounded by `x-delivery-limit`); on a permanent
  failure, reject without requeue so it goes to the DLQ.
- Reconnect with back-off; declare topology idempotently on (re)connect.

**Move messages from a DLQ back after a fix**: use the shovel plugin (`rabbitmq-plugins enable
rabbitmq_shovel rabbitmq_shovel_management`), or the UI's *Move messages* on the DLQ.

**In Kubernetes**
```bash
kubectl exec rabbitmq-0 -- rabbitmqctl -p shop list_queues name messages_ready messages_unacknowledged consumers
kubectl port-forward svc/rabbitmq 15672:15672        # management UI
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Publishers block / time out | Memory or disk **alarm** | `check_local_alarms`; free disk, raise `disk_free_limit`/memory watermark carefully |
| `messages_ready` growing | Consumers too slow, crashed, or absent | Check `consumers`; scale consumers; look for errors |
| `messages_unacknowledged` high | Consumer stuck or not acking | Consumer logs; prefetch too high; missing ack |
| Same message processed again and again | Nack + requeue loop | `x-delivery-limit` + DLX |
| `ACCESS_REFUSED` | Permissions regex or vhost wrong | `list_permissions -p <vhost>` |
| `NOT_FOUND - no queue` | Topology not declared yet | Declare on startup, idempotently |
| Node won't join the cluster | Erlang cookie mismatch / hostname | Same `.erlang.cookie`; stable hostnames (StatefulSet) |
| Image env vars ignored or broken | `RABBITMQ_*` injected by Kubernetes service links | `enableServiceLinks: false` |

## Security & best practices

- **Delete or disable `guest`** (it's limited to localhost by default anyway); one user per app,
  **per-vhost permissions** limited by regex to the exchanges/queues it uses.
- **TLS** on 5671 for clients across networks; management UI behind SSO/VPN, never public.
- **NetworkPolicies**: only producers/consumers reach 5672; only admins reach 15672.
- **Quorum queues + publisher confirms** for messages you can't lose.
- **Monitor** queue depth, unacked, consumer count, alarms (Prometheus plugin
  `rabbitmq_prometheus` on :15692).
- **Idempotent consumers** (dedupe on a message ID or a unique constraint).

## Gotchas

- A queue with no consumers keeps growing until a memory/disk alarm blocks **every** publisher.
- Auto-ack (`no_ack`) loses messages when consumers crash.
- Queue arguments (type, DLX set via `x-` args) can't be changed after creation: use
  **policies** for anything you might change.
- `purge_queue` deletes ready messages only, not unacked ones.
- Classic mirrored queues were removed in RabbitMQ 4: use quorum queues.
