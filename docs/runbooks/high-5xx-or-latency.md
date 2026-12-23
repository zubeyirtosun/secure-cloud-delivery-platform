# Runbook: high 5xx error ratio or p95 latency

Alerts: `AppHighErrorRate` (warning), `AppHighLatencyP95` (warning).

## Symptoms

- `AppHighErrorRate`: 5xx ratio above 5% for 5 minutes.
- `AppHighLatencyP95`: p95 request duration above 300 ms for 5 minutes.
- Dashboard `scdp-overview`: "5xx error ratio (5m)" or "p95 request latency" panel.

## First checks

```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000        # http://127.0.0.1:3000
kubectl port-forward -n monitoring svc/prometheus 9090:9090     # http://127.0.0.1:9090
kubectl get pods -n secure-cloud
kubectl logs -n secure-cloud deploy/secure-cloud-delivery-platform --tail=100
git log --oneline -5
kubectl rollout history deployment/secure-cloud-delivery-platform -n secure-cloud
```

PromQL:

```promql
sum by (path, status) (rate(http_requests_total{namespace="secure-cloud"}[5m]))
histogram_quantile(0.95, sum by (le, path) (rate(http_request_duration_seconds_bucket{namespace="secure-cloud"}[5m])))
```

## Mitigation

- If a recent deploy caused it: `kubectl rollout undo deployment/secure-cloud-delivery-platform -n secure-cloud`.
- If CPU throttling is visible (limits are `250m`): raise `resources.limits.cpu` in `k8s/deployment.yaml` and apply.
- If one path is slow: find it with the by-path query, then reproduce locally with `curl -o /dev/null -s -w '%{time_total}\n' http://127.0.0.1:8080/<path>`.
- If 5xx follow readiness failures: check `/ready` and probe events with `kubectl describe pod -n secure-cloud <pod>`.

## Verify

- Dashboard: error ratio below 1%, p95 below 300 ms.
- Both alerts resolve after 5 minutes of normal values.
- `kubectl get pods -n secure-cloud` shows 2/2 ready.

## Notes

- The app has no route that returns 5xx except `/ready` during startup (503 before the lifespan finishes). A sustained 5xx ratio points to a deploy, probe or infrastructure problem first.
- Latency is measured by the `http_request_duration_seconds` histogram in the app middleware.
- Write a short postmortem if the alert lasted more than 30 minutes (policy in `docs/slo.md`). No real high-5xx or high-latency incident has occurred in the lab yet.
