# PostgreSQL cheatsheet

> The database most apps depend on. Ops needs to know how to connect, inspect, find what's
> slow or blocked, back up and restore, and lock it down.

## Mental model

- **Cluster → databases → schemas → tables.** One server ("cluster") hosts many databases;
  connections are to **one** database.
- **Roles** are users and groups at once; privileges are granted on databases, schemas,
  tables and sequences. Default privileges cover objects created later.
- **MVCC:** updates create new row versions; **VACUUM** (autovacuum) reclaims dead ones.
  Long transactions stop that cleanup, which leads to bloat.
- **WAL** (write-ahead log) gives durability, replication and point-in-time recovery.
- **Connections are processes**: each costs memory. Use a pooler (PgBouncer) for many clients.

## Install & verify

```bash
psql --version
psql "postgresql://user@host:5432/db?sslmode=require"
pg_isready -h host -p 5432 -U postgres -d postgres      # readiness check (scripts, probes)
docker run --rm -it postgres:18-alpine psql -h host -U postgres
```

## psql meta-commands

| Command | What it does |
|---|---|
| `\l` | Databases |
| `\c db` | Connect to another database |
| `\dn` / `\dt schema.*` / `\d+ table` | Schemas / tables / table detail (columns, indexes, size) |
| `\di` / `\dv` / `\df` | Indexes / views / functions |
| `\du` | Roles and attributes |
| `\dp table` | Privileges on a table |
| `\x auto` | Expanded output for wide rows |
| `\timing on` | Show query time |
| `\e` | Edit the query in `$EDITOR` |
| `\i file.sql` / `\o out.txt` | Run a file / send output to a file |
| `\copy t TO 'f.csv' CSV HEADER` | Client-side CSV export |
| `\conninfo` | Current connection details |
| `\q` | Quit |

Non-interactive: `psql -At -c 'select 1'` (`-A` unaligned, `-t` tuples only), `-v ON_ERROR_STOP=1 -f script.sql`.

## Everyday SQL for ops

| Query | What it answers |
|---|---|
| `select version();` | Server version |
| `select datname, pg_size_pretty(pg_database_size(datname)) from pg_database order by 2 desc;` | Database sizes |
| `select relname, pg_size_pretty(pg_total_relation_size(relid)) from pg_statio_user_tables order by pg_total_relation_size(relid) desc limit 10;` | Biggest tables (with indexes) |
| `select pid, usename, datname, state, now()-query_start as age, left(query,80) from pg_stat_activity where state <> 'idle' order by age desc;` | What's running, longest first |
| `select pid, pg_blocking_pids(pid) as blocked_by, left(query,60) from pg_stat_activity where cardinality(pg_blocking_pids(pid)) > 0;` | Who blocks whom |
| `select pg_cancel_backend(<pid>);` / `select pg_terminate_backend(<pid>);` | Cancel query / kill connection **⚠** |
| `select count(*), state from pg_stat_activity group by state;` | Connection usage |
| `show max_connections;` | Connection limit |
| `select relname, n_dead_tup, last_autovacuum from pg_stat_user_tables order by n_dead_tup desc limit 10;` | Vacuum health |
| `explain (analyze, buffers) select …;` | Real execution plan and timing |
| `select query, calls, mean_exec_time from pg_stat_statements order by total_exec_time desc limit 10;` | Most expensive queries (extension) |

## Recipes

**Create an app database with a least-privilege owner**
```sql
CREATE ROLE orders LOGIN PASSWORD '…';          -- prefer \password orders (not logged)
CREATE DATABASE orders OWNER orders;
REVOKE ALL ON DATABASE orders FROM PUBLIC;       -- other roles can't even connect
\c orders
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```
A read-only role for reporting:
```sql
CREATE ROLE reporting NOLOGIN;
GRANT CONNECT ON DATABASE orders TO reporting;
GRANT USAGE ON SCHEMA public TO reporting;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reporting;
ALTER DEFAULT PRIVILEGES FOR ROLE orders IN SCHEMA public GRANT SELECT ON TABLES TO reporting;
CREATE ROLE alice LOGIN PASSWORD '…' IN ROLE reporting;
```

**Backup and restore**
```bash
pg_dump -Fc -d orders -f orders.dump                       # custom format: compressed, selective restore
pg_restore -d orders_restored --no-owner -j 4 orders.dump  # parallel restore
pg_dumpall --globals-only > globals.sql                    # roles and tablespaces
pg_dump -d orders --schema-only > schema.sql
pg_basebackup -D /backup/base -Ft -z -P -U replicator      # physical backup (with WAL archiving → PITR)
```
**A backup you haven't restored is a hope, not a backup**: test restores on a schedule.

**Quoted identifiers (ORMs like EF Core keep PascalCase)**
```sql
select "Status", count(*) from orders group by 1;          -- unquoted Status → status → "column does not exist"
```

**In Kubernetes**
```bash
kubectl exec -it postgres-0 -- psql -U postgres -l
kubectl port-forward svc/postgres 5432:5432 & psql -h 127.0.0.1 -U postgres
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `FATAL: too many connections` | Leaking clients / no pooler | `pg_stat_activity` by app; PgBouncer; fix pool sizes |
| `password authentication failed` | Wrong password or `pg_hba.conf` method (scram vs md5) | Server log shows the reason; `ALTER ROLE … PASSWORD` |
| `no pg_hba.conf entry for host` | Client IP/db/user not allowed | Add a `hostssl` line; `select pg_reload_conf();` |
| Queries suddenly slow | Missing index, stale stats, bloat | `explain analyze`; `ANALYZE table;`; check dead tuples |
| Everything waits | Lock behind a long transaction / migration | Blocking query above; `idle in transaction` sessions |
| Disk filling | WAL retained (replication slot, failed archiving) or bloat | `select * from pg_replication_slots;`; check archiver |
| `column "x" does not exist` but it does | Case-sensitive quoted name | Quote it: `"Status"` |

## Security & best practices

- **One role per app, owning only its database**; no app uses the `postgres` superuser.
- **`scram-sha-256`** auth, `hostssl` (TLS) for network connections, `pg_hba.conf` as narrow
  as possible.
- **Never expose 5432 to the internet**: private network, NetworkPolicy, bastion/port-forward.
- **Backups encrypted, off-site, restore-tested**; PITR for production.
- **Migrations in CI/CD** (Flyway, EF migrations, Alembic), reviewed like code; avoid long
  locking migrations at peak (`CREATE INDEX CONCURRENTLY`).
- **Statement and idle timeouts** to protect against runaway sessions:
  `ALTER ROLE app SET statement_timeout = '30s'; … idle_in_transaction_session_timeout = '60s';`

## Gotchas

- Identifiers fold to lowercase unless quoted.
- `DELETE` doesn't shrink the table file; `VACUUM FULL` does, but locks the table **⚠**.
- `pg_dump` is consistent but doesn't include roles: also dump globals.
- Upgrading a major version needs `pg_upgrade` or dump/restore; the data directory isn't
  forward-compatible. (Official images ≥ 18 also moved the data path to `/var/lib/postgresql`.)
- `NOT IN (subquery)` with a NULL in the subquery returns nothing: use `NOT EXISTS`.
