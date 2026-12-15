# Grafana & Loki cheatsheet

> **Grafana** turns metrics, logs and traces into dashboards and alerts. **Loki** stores logs
> indexed only by labels (cheap), queried with LogQL. With Prometheus (and Tempo for traces)
> they make the open-source observability stack.

## Mental model

- **Grafana is a front-end**: data sources (Prometheus, Loki, Tempo, Postgres…) +
  dashboards + alerting. It stores no metrics itself.
- **Loki indexes labels, not log content.** Few, low-cardinality labels (`namespace`, `app`,
  `level`); the text is searched at query time. Think "Prometheus, but for logs".
- **Agents ship logs**: Grafana Alloy (successor of Promtail) or Fluent Bit tail container
  logs and attach Kubernetes labels.
- **Correlate**: the same labels on metrics and logs let you jump from a spike to the logs of
  that pod at that time. Trace IDs in logs link to traces.
- **Dashboards as code**: JSON provisioned from Git, not hand-edited in production.

## Install & verify

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install loki grafana/loki -n monitoring -f loki-values.yaml       # single-binary mode for small setups
helm upgrade --install alloy grafana/alloy -n monitoring -f alloy-values.yaml
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
logcli --addr=http://localhost:3100 labels                                       # Loki CLI
```

## LogQL essentials

| Query | What it gives |
|---|---|
| `{namespace="shop", app="api"}` | All logs of the stream(s) |
| `{app="api"} \|= "error"` | Lines containing "error" |
| `{app="api"} != "healthcheck"` | Exclude lines |
| `{app="api"} \|~ "timeout\|refused"` | Regex match |
| `{app="api"} \| json \| status >= 500` | Parse JSON, filter on a field |
| `{app="api"} \| logfmt \| duration > 1s` | Parse logfmt, filter |
| `{app="api"} \| json \| line_format "{{.method}} {{.path}} {{.status}}"` | Reformat output |
| `{app="nginx"} \| pattern "<ip> - - <_> \"<method> <path> <_>\" <status> <_>"` | Parse unstructured lines |
| `sum by (app) (rate({namespace="shop"} \|= "error" [5m]))` | Error lines/s per app (a metric) |
| `count_over_time({app="api"} \| json \| level="error" [1h])` | Errors in the last hour |
| `topk(5, sum by (path) (count_over_time({app="api"} \| json [15m])))` | Busiest paths |
| `quantile_over_time(0.95, {app="api"} \| json \| unwrap duration_ms [5m]) by (path)` | p95 from a numeric field |

Rule of thumb: **narrow with labels first** (`{…}`), then line filters (`|=`), and only then
parsers (`| json`). That order is what keeps queries fast.

## Grafana essentials

| Task | How |
|---|---|
| Template variables | Dashboard settings → Variables: `label_values(up, namespace)` (Prometheus), `label_values(app)` (Loki) |
| Use a variable | `{namespace="$namespace", app=~"$app"}` |
| Link metrics → logs | Panel → Data links / *Explore* split view with the same labels |
| Annotations | Mark deploys on graphs: query deploy events or push via API |
| Alerting | *Alerting → Alert rules*: query + condition + `for`, contact points, notification policies |
| Explore | Ad-hoc queries; split view to compare metrics and logs |

**Provision a dashboard and a data source from files**
```yaml
# provisioning/datasources/loki.yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    url: http://loki-gateway.monitoring.svc
    access: proxy
# provisioning/dashboards/default.yaml
apiVersion: 1
providers:
  - name: default
    folder: Shop
    type: file
    options: {path: /var/lib/grafana/dashboards}
```
With kube-prometheus-stack: a ConfigMap labelled `grafana_dashboard: "1"` is picked up
automatically.

## Recipes

**Structured logs from apps** (one JSON object per line, to stdout)
```json
{"ts":"2026-12-15T19:43:09Z","level":"error","msg":"payment failed","order_id":"…","trace_id":"…","duration_ms":120}
```
Keep `order_id` and `trace_id` as **fields, not labels** (high cardinality).

**Query logs from the terminal**
```bash
logcli query '{namespace="shop", app="orders"} |= "error"' --since=1h --limit=50
logcli query --tail '{app="gateway"}'
```

**API: create a deploy annotation**
```bash
curl -s -X POST -H "Authorization: Bearer $GRAFANA_TOKEN" -H 'Content-Type: application/json' \
  https://grafana.example.com/api/annotations -d '{"tags":["deploy","api"],"text":"api 1.4.2"}'
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `stream limit exceeded` / `too many streams` | High-cardinality labels (pod UID, request ID) | Drop them in the agent; keep them as log fields |
| No logs for a pod | Agent not on that node / NetworkPolicy to Loki | Agent DaemonSet status; allow egress to Loki |
| Query timeout | No label narrowing, long range | Add labels, shorten the range, line filter before `json` |
| `entry out of order` / too old | Clock skew or old logs | Fix NTP; check `reject_old_samples` |
| Dashboard empty after import | Data source UID differs | Use `${DS_PROMETHEUS}` inputs or re-map the data source |
| Grafana login loop behind proxy | `root_url` / cookie settings | Set `server.root_url`, `serve_from_sub_path` |

## Security & best practices

- **Logs contain secrets and personal data more often than you think**: redact at the
  source; drop or mask in the agent (`replace` stages); restrict who can query production logs.
- **SSO for Grafana**, viewer by default, editors per team folder; API tokens are service
  accounts with minimal roles.
- **Retention per tenant/namespace** to control cost and comply with data rules.
- **Dashboards and alerts in Git** (provisioning, Terraform provider, or Grafonnet).
- **Alert from Prometheus/Loki rules or Grafana alerting, not both** for the same thing.

## Gotchas

- Loki is not Elasticsearch: full-text search across huge ranges with no labels is slow by
  design.
- Labels added in a query (`| json`) aren't indexed; only stream labels make queries cheap.
- Grafana dashboard JSON from the UI embeds data source UIDs: templatize them before committing.
- Time zones: dashboards default to browser time; incident timelines should use UTC.
