# Redis cheatsheet

> In-memory data store for caching, sessions, rate limits, queues and pub/sub. Fast and
> simple, until it runs out of memory or someone runs `KEYS *` in production.

## Mental model

- **Everything lives in RAM**; persistence (RDB snapshots and/or the AOF log) is optional
  and is how data survives a restart.
- **Single-threaded command execution**: one slow command (`KEYS *`, a huge `SMEMBERS`)
  blocks every client.
- **Data types:** strings, hashes, lists, sets, sorted sets, streams, plus TTLs on any key.
- **`maxmemory` + eviction policy** decide what happens when memory is full: evict
  (cache) or refuse writes (`noeviction`, for data you can't lose).
- **Auth**: a password (`requirepass`) or ACL users with command/key permissions (Redis 6+).

## Install & verify

```bash
redis-cli --version
redis-cli -h host -p 6379 --user app --pass "$REDIS_PASSWORD" ping          # PONG
redis-cli -u "redis://:$REDIS_PASSWORD@host:6379/0" ping
REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli -h host ping                      # password via env: not in ps
```

## Everyday commands

| Command | What it does |
|---|---|
| `PING` | Liveness |
| `INFO server` / `memory` / `clients` / `stats` / `persistence` / `replication` | Server state by section |
| `DBSIZE` | Keys in the current DB |
| `SCAN 0 MATCH sess:* COUNT 100` | Iterate keys safely (never `KEYS *` in prod) |
| `TYPE key` / `TTL key` / `OBJECT ENCODING key` | Type / seconds to live / internal encoding |
| `MEMORY USAGE key` | Bytes used by a key |
| `GET` / `SET key val EX 3600 NX` | String; set with TTL only if absent (lock/idempotency) |
| `HGETALL` / `HSET` | Hash |
| `EXPIRE key 600` / `PERSIST key` | Set / remove a TTL |
| `DEL key` / `UNLINK key` | Delete (UNLINK frees memory in the background) |
| `CLIENT LIST` / `CLIENT KILL ID <id>` | Connections / kill one |
| `SLOWLOG GET 10` | Slowest recent commands |
| `CONFIG SET latency-monitor-threshold 100` then `LATENCY DOCTOR` | Latency analysis (off until a threshold in ms is set) |
| `CONFIG GET maxmemory*` | Read config |
| `MONITOR` | Every command live **⚠** (heavy; debug only, briefly) |

### From the shell
| Command | What it does |
|---|---|
| `redis-cli --scan --pattern 'sess:*' \| head` | Scan keys from the shell |
| `redis-cli --bigkeys` / `--memkeys` | Find the largest keys (sampling) |
| `redis-cli --latency` / `--latency-history` | Measure latency |
| `redis-cli --stat` | Rolling stats every second |
| `redis-cli -r 100 -i 1 INFO clients` | Repeat a command |

## Recipes

**Delete keys by pattern safely**
```bash
redis-cli --scan --pattern 'cache:product:*' | xargs -r -n 500 redis-cli UNLINK
```

**Production-ish server flags**
```bash
redis-server --requirepass "$REDIS_PASSWORD" \
  --appendonly yes --appendfsync everysec \
  --maxmemory 256mb --maxmemory-policy allkeys-lru \
  --rename-command FLUSHALL "" --rename-command CONFIG ""      # or restrict via ACLs
```

**ACL user for an app: only its keys, no dangerous commands**
```
ACL SETUSER gateway on >strongpassword ~sess:* ~cart:* +@all -@dangerous
ACL SETUSER default off                       # disable the passwordless default user
ACL LIST
ACL WHOAMI
```

**Rate limiter (fixed window)**
```
INCR rl:login:203.0.113.10
EXPIRE rl:login:203.0.113.10 60 NX           # Redis 7: set TTL only on the first hit
```

**In Kubernetes**
```bash
kubectl exec -it redis-0 -- sh -c 'redis-cli -a "$REDIS_PASSWORD" --no-auth-warning INFO memory | grep used_memory_human'
```

## Choosing an eviction policy

| Policy | Use when |
|---|---|
| `noeviction` | Data must not be dropped (queues, primary data): writes fail when full |
| `allkeys-lru` / `allkeys-lfu` | Pure cache: evict least recently / frequently used |
| `volatile-lru` / `volatile-ttl` | Mixed: evict only keys with a TTL |

Sessions: `allkeys-lru` logs users out under memory pressure, while `noeviction` breaks
logins when full. Size memory so neither happens, and alert on `used_memory` approaching
`maxmemory`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `OOM command not allowed when used memory > 'maxmemory'` | Full with `noeviction` | More memory, TTLs, or an eviction policy |
| `NOAUTH Authentication required` | Client sent no password | Fix the URL (`redis://:pass@host`) |
| `WRONGPASS` | Wrong user/password | `ACL LIST`; check which user the client uses |
| Latency spikes | Slow commands, big keys, fork for RDB/AOF rewrite, swap | `SLOWLOG`, `--bigkeys`, `INFO persistence`; no swap |
| `MISCONF … unable to persist on disk` | Disk full / permissions for RDB | Fix disk; check `dir` permissions |
| Memory higher than data | Fragmentation | `INFO memory` (`mem_fragmentation_ratio`); `activedefrag yes` |
| Data lost after restart | No persistence configured | AOF (`appendonly yes`) and/or RDB snapshots |

## Security & best practices

- **Never expose Redis to the internet**; bind to private interfaces, NetworkPolicy allowing
  only its clients, `protected-mode yes`.
- **Auth always**: ACL users per app with key patterns, `default` user disabled.
- **TLS** (`tls-port`) when traffic crosses untrusted networks.
- **Disable or restrict dangerous commands** (`FLUSHALL`, `CONFIG`, `DEBUG`, `KEYS`) via ACLs.
- **Run as non-root with a read-only root FS**; only `/data` writable.
- **Don't store secrets in plain values** unless you must; sessions should hold IDs, not
  credentials.

## Gotchas

- `KEYS *` and `FLUSHALL` on a big instance can freeze it for seconds or more.
- `SELECT 1` (multiple DBs) isn't supported in Redis Cluster; prefer key prefixes.
- AOF `everysec` can lose up to ~1 s of writes on a crash.
- `EXPIRE` is reset by `SET` without `KEEPTTL`.
- Replication is asynchronous: a failover can lose recent writes.
