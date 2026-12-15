# Docker Compose cheatsheet

> Define and run multi-container apps with one YAML file: the fastest way to get a whole
> stack (apps + databases + brokers) running on a laptop or a CI runner.

## Mental model

- **One project = one `compose.yaml`**, named after its folder (or `-p` / `name:`). Each
  `service` becomes one or more containers named `<project>-<service>-<n>`.
- **Compose makes a network per project**; services reach each other **by service name**
  (`postgres:5432`).
- **`depends_on` only orders startup.** It waits for *healthy* only with
  `condition: service_healthy` and a `healthcheck`.
- **Variables** come from the shell and from `.env` next to the file. `${VAR:?msg}` makes a
  missing value an error.
- **Profiles** keep optional services (tunnels, admin UIs, test tools) off by default.

## Install & verify

```bash
docker compose version        # v2 plugin ("docker compose", not "docker-compose")
docker compose config         # the fully resolved file: variables filled, errors shown
```

## Everyday commands

| Command | What it does |
|---|---|
| `docker compose up -d` | Create and start everything in the background |
| `docker compose up -d --build` | Rebuild images first |
| `docker compose up -d --wait` | …and block until healthchecks pass (great in CI) |
| `docker compose up -d api` | Start one service (and its dependencies) |
| `docker compose ps` | State and health of each service |
| `docker compose logs -f --tail 100 api` | Follow one service's logs |
| `docker compose exec api sh` | Shell in a running service |
| `docker compose run --rm api pytest` | One-off container from the service definition |
| `docker compose build --pull api` | Rebuild, pulling newer bases |
| `docker compose pull` | Pull newer images |
| `docker compose restart api` | Restart (doesn't re-read config) |
| `docker compose up -d --force-recreate api` | Recreate with new config/env |
| `docker compose stop` / `start` | Stop / start, keep containers |
| `docker compose down` | Remove containers and networks |
| `docker compose down -v` | **⚠** …and named volumes (deletes data) |
| `docker compose --profile tunnel up -d` | Include services of a profile |
| `docker compose -f compose.yaml -f compose.prod.yaml config` | Merge override files |
| `docker compose top` / `stats` | Processes / resources |

## A solid service definition

```yaml
name: shop
services:
  api:
    build:
      context: ./api
    image: shop/api:local
    env_file: .env
    environment:
      DB_URL: postgres://api:${API_DB_PASSWORD:?set it in .env}@postgres:5432/api
    ports:
      - "127.0.0.1:8080:8080"        # local only, not every interface
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://127.0.0.1:8080/health"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s
    read_only: true
    tmpfs: [/tmp]
    user: "10001:10001"
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped
    networks: [edge, data]

  postgres:
    image: postgres:18-alpine
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?}
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
    networks: [data]

networks:
  edge: {}
  data:
    internal: true            # no route to the internet from this network

volumes:
  pgdata: {}
```

## Recipes

**CI: bring up, test, always tear down**
```bash
docker compose up -d --build --wait
trap 'docker compose logs --no-color > compose.log; docker compose down -v' EXIT
./scripts/e2e.sh
```

**Run a one-shot job after a dependency is ready**
```yaml
  migrate:
    image: shop/api:local
    command: ["python", "-m", "migrate"]
    depends_on: {postgres: {condition: service_healthy}}
    restart: "no"
  api:
    depends_on: {migrate: {condition: service_completed_successfully}}
```

**Hot reload in development (Compose watch)**
```yaml
    develop:
      watch:
        - action: sync
          path: ./api/src
          target: /app/src
        - action: rebuild
          path: ./api/requirements.txt
```
```bash
docker compose watch
```

**Reset one service's data**
```bash
docker compose rm -sf postgres && docker volume rm shop_pgdata && docker compose up -d postgres
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| App starts before the DB is ready | `depends_on` without a condition | Add a `healthcheck` + `condition: service_healthy`, and retry in code |
| `variable is not set` warnings, empty values | Missing in `.env` / shell | `docker compose config`; use `${VAR:?}` to fail loudly |
| Config change ignored | `restart` doesn't recreate | `up -d` (detects changes) or `--force-recreate` |
| `port is already allocated` | Another stack or process uses it | `ss -ltnp`; change the host port |
| Can't resolve another service | Different networks or projects | Put both on a shared network |
| Old code running | Image not rebuilt | `up -d --build` |
| `unhealthy` forever | Healthcheck tool missing in image | Use a tool the image has (`wget`, `pg_isready`, a tiny script) |

## Security & best practices

- **Keep `.env` out of Git**; commit `.env.example` with placeholders.
- **Bind published ports to `127.0.0.1`** unless they truly need to be public.
- **`internal: true` networks** for databases and brokers.
- Use the **same hardening as production**: non-root, `read_only`, `cap_drop: [ALL]`,
  `no-new-privileges`, memory limits. Then problems show up locally, not in the cluster.
- **Pin image versions** (or digests); avoid `latest`.
- Compose is for **dev, CI and small single-host setups**. Use an orchestrator for HA.

## Gotchas

- In YAML, `on`, `yes` and `no` are booleans in YAML 1.1 tools: quote them.
- `"8080:80"`: quote port mappings (a value like `22:22` can be read as a base-60 number).
- `docker compose down -v` deletes named volumes, which means your database.
- `env_file:` values go to the container; `.env` values go to **Compose interpolation**.
  They are different things.
- Container names change if you rename the folder (project name).
