# SLIs, SLOs and alerts (Week 10)

The service exposes Prometheus metrics on `/metrics`: `http_requests_total` (counter) and `http_request_duration_seconds` (histogram), plus standard Python process metrics. Prometheus scrapes the app every 15 s; kube-state-metrics provides pod restart and Deployment availability metrics.

- Dashboard: `monitoring/grafana/dashboards/secure-cloud-delivery-platform.json` (uid `scdp-overview`, Grafana `http://127.0.0.1:3000` after port-forward).
- Rules: `monitoring/prometheus/rules/app-alerts.yaml`.
- Runbooks: `docs/runbooks/`.

## SLIs

| SLI | Definition | PromQL |
| :--- | :--- | :--- |
| Availability | Share of requests that are not 5xx (1 h window) | `sum(rate(http_requests_total{namespace="secure-cloud", status!~"5.."}[1h])) / sum(rate(http_requests_total{namespace="secure-cloud"}[1h]))` |
| Error ratio | Share of 5xx responses (5 min window) | `sum(rate(http_requests_total{namespace="secure-cloud", status=~"5.."}[5m])) / sum(rate(http_requests_total{namespace="secure-cloud"}[5m]))` |
| Latency | p95 request duration (5 min window) | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{namespace="secure-cloud"}[5m])))` |
| Restarts | Container restarts in the last 15 min | `sum(increase(kube_pod_container_status_restarts_total{namespace="secure-cloud"}[15m]))` |
| Scrape health | `up` for the app target | `up{job="secure-cloud-delivery-platform"}` |

## SLOs (30-day rolling window)

| SLO | Target | Error budget |
| :--- | :--- | :--- |
| Availability | 99.5% of requests without 5xx | 0.5% = about 3 h 39 min per 30 days |
| Latency | p95 below 300 ms | 5% of 5-minute windows may exceed 300 ms |
| Restarts | At most 1 container restart per 15 min | Alert after 2 restarts |
| Scrape health | Target up all the time | No budget; alert after 2 min down |

The lab cluster runs two replicas with `maxUnavailable: 0`, so a rolling restart keeps the service available (see `docs/kubernetes.md`).

## Alert rules and runbooks

| Alert | Condition | Severity | Runbook |
| :--- | :--- | :--- | :--- |
| `AppHighErrorRate` | 5xx ratio > 5% for 5 min | warning | `docs/runbooks/high-5xx-or-latency.md` |
| `AppHighLatencyP95` | p95 > 300 ms for 5 min | warning | `docs/runbooks/high-5xx-or-latency.md` |
| `AppPodRestarting` | More than 1 restart in 15 min (for 2 min) | warning | `docs/runbooks/pod-crash-loop.md` |
| `AppTargetDown` | `up == 0` for 2 min | critical | `docs/runbooks/pod-crash-loop.md` |
| `AppDeploymentUnavailable` | Unavailable replicas > 0 for 5 min | warning | `docs/runbooks/failed-deploy-rollback.md` |

Every rule has a `runbook_url` annotation that points to its file in this repository.

## Error budget policy

- If the 30-day availability budget is exhausted: freeze non-urgent changes, prioritise reliability fixes, and review the incidents that consumed the budget.
- A firing alert needs a postmortem when it lasted more than 30 minutes or affected real users.
- The thresholds are starting values for the lab. Revisit them after a week of data.
- Postmortems are in `docs/postmortems/`; architecture decisions are in `docs/adr/`.
