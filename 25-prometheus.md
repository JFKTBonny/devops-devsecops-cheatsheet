# Prometheus & PromQL cheatsheet

> Pull-based metrics and alerting: Prometheus scrapes `/metrics` endpoints, stores time
> series, and evaluates alert rules. PromQL is how you ask it questions.

## Mental model

- **Time series = metric name + labels → timestamped values.**
  `http_requests_total{service="api", code="500"}`.
- **Four metric types:**

  | Type | Meaning |
  |---|---|
  | **counter** | Only goes up: always use it with `rate()` |
  | **gauge** | Goes up and down (memory, queue length) |
  | **histogram** | Bucketed observations → quantiles with `histogram_quantile` |
  | **summary** | Client-side quantiles: can't be aggregated across instances |

- **Pull model:** Prometheus scrapes targets found by service discovery (Kubernetes pods,
  ServiceMonitors with the Prometheus Operator).
- **Alertmanager** receives firing alerts and handles grouping, silencing, inhibition and
  routing (Slack, PagerDuty, email).
- **Label cardinality is the cost.** Never put user IDs, emails or full URLs in labels.

## Install & verify

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl -n monitoring port-forward svc/monitoring-kube-prometheus-prometheus 9090
promtool check config prometheus.yml
promtool check rules rules/*.yml
```

## PromQL essentials

| Query | What it gives |
|---|---|
| `up` | 1/0 per target: is the scrape working? |
| `up == 0` | Targets down |
| `rate(http_requests_total[5m])` | Per-second request rate, averaged over 5 min |
| `sum by (service) (rate(http_requests_total[5m]))` | Requests/s per service |
| `sum(rate(http_requests_total{code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))` | Error ratio |
| `histogram_quantile(0.95, sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))` | p95 latency per service |
| `increase(orders_created_total[1h])` | How many in the last hour |
| `irate(x[1m])` | Instant rate: spiky, for fast-moving graphs only |
| `avg_over_time(queue_depth[10m])` / `max_over_time` | Smooth or peak a gauge |
| `topk(5, sum by (pod) (rate(container_cpu_usage_seconds_total[5m])))` | Top 5 CPU pods |
| `container_memory_working_set_bytes / on(pod, container) kube_pod_container_resource_limits{resource="memory"}` | Memory vs limit |
| `absent(up{job="api"})` | Alert when a target vanishes entirely |
| `predict_linear(node_filesystem_avail_bytes[6h], 24*3600) < 0` | Disk full within 24 h |
| `changes(kube_pod_container_status_restarts_total[1h]) > 3` | Crash-looping |
| `x offset 1w` | Same metric a week ago (comparisons) |

| Operator | Use |
|---|---|
| `by (l)` / `without (l)` | Keep / drop labels in aggregation |
| `on (l)` / `ignoring (l)` + `group_left` | Join series with different label sets |
| `=~ "5.."`, `!~` | Regex label matchers |
| `bool` | Comparison returning 0/1 instead of filtering |

## Alerting rules

```yaml
groups:
  - name: api.rules
    rules:
      - record: service:http_requests:rate5m              # recording rule: precompute expensive queries
        expr: sum by (service) (rate(http_requests_total[5m]))

      - alert: HighErrorRate
        expr: |
          sum by (service) (rate(http_requests_total{code=~"5.."}[5m]))
            / sum by (service) (rate(http_requests_total[5m])) > 0.05
        for: 10m                                          # must hold 10 min: no flapping pages
        labels: {severity: page}
        annotations:
          summary: "{{ $labels.service }}: {{ $value | humanizePercentage }} errors"
          runbook_url: https://runbooks.example.com/high-error-rate
```

Test rules like code:
```bash
promtool test rules tests/api_test.yml
```

## Recipes

**Scrape a Kubernetes app (Prometheus Operator)**
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata: {name: api, labels: {release: monitoring}}     # must match the operator's selector
spec:
  selector: {matchLabels: {app: api}}
  endpoints: [{port: http, path: /metrics, interval: 30s}]
```
Remember the NetworkPolicy: allow ingress from the Prometheus namespace to the metrics port.

**Instrument the four golden signals** in the app: request rate, errors, latency histogram,
saturation (queue depth, pool usage). Name metrics `<namespace>_<what>_<unit>_total`.

**Ask the HTTP API from scripts**
```bash
curl -sG http://localhost:9090/api/v1/query --data-urlencode 'query=up{job="api"}' | jq '.data.result'
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.health!="up") | {scrapeUrl, lastError}'
```

**Silence alerts during maintenance**
```bash
amtool silence add alertname=HighErrorRate service=api --duration=2h --comment="deploy" --alertmanager.url=http://localhost:9093
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Target `DOWN` | Network, wrong port/path, NetworkPolicy | `/targets` page → `lastError` |
| ServiceMonitor ignored | Labels don't match the operator's `serviceMonitorSelector` | Match `release:` label; check the namespace selector |
| `rate()` jumps or is negative-looking | Counter reset handling with a small window | Window ≥ 4× scrape interval |
| Memory/disk explode | High-cardinality labels | `topk(10, count by (__name__)({__name__=~".+"}))`; drop labels with relabeling |
| Alert never fires | `for:` too long / expression returns nothing | Run the expr in the UI; check `absent()` cases |
| Gaps in graphs | Scrape timeouts | Raise `scrape_timeout`; make `/metrics` faster |

## Security & best practices

- **Alert on symptoms users feel** (error rate, latency, saturation), with SLOs, not on every
  CPU spike. Every alert links to a runbook.
- **Protect `/metrics` and the Prometheus UI**: they leak internal details. Use
  NetworkPolicies and auth at the proxy.
- **No secrets or personal data in labels.**
- **Retention and remote storage** (Thanos/Mimir) for long-term data and HA.
- **Rules in Git, tested with `promtool`** in CI.

## Gotchas

- Never `rate()` a gauge, and never graph a raw counter.
- `sum(rate())` ✅, `rate(sum())` ❌: rate first, then aggregate.
- Histograms: aggregate **buckets** by `le` before `histogram_quantile`.
- Staleness: a series disappears 5 min after its last sample, so absence ≠ zero.
