# Monitoring on kind (Week 10)

Prometheus, Grafana and kube-state-metrics run in the `monitoring` namespace on the `kind-flagship` cluster. Manifests and provisioning live in `monitoring/`; apply with `kubectl apply -k monitoring/`.

## Components

| Component | Image | Port | Purpose |
| :--- | :--- | :--- | :--- |
| Prometheus | `prom/prometheus:v2.55.1` | 9090 | Scrapes the app (`/metrics`), Prometheus itself and kube-state-metrics; evaluates alert rules. |
| Grafana | `grafana/grafana:11.3.0` | 3000 | Provisioned Prometheus datasource and the `scdp-overview` dashboard. |
| kube-state-metrics | `registry.k8s.io/kube-state-metrics/kube-state-metrics:v2.14.0` | 8080 | Pod restart and Deployment availability metrics. `--resources=pods,deployments`; RBAC is limited to those two resources. |

The app Deployment now runs image `secure-cloud-delivery-platform:0.2.0` (the `http_request_duration_seconds` histogram was added in `app/main.py`). The `secure-cloud` NetworkPolicy `allow-app-ingress` also allows the `monitoring` namespace to scrape port 8000.

## Install

```bash
docker build -t secure-cloud-delivery-platform:0.2.0 .
kind load docker-image secure-cloud-delivery-platform:0.2.0 --name flagship
kubectl apply -f k8s/deployment.yaml -f k8s/networkpolicy.yaml
kubectl apply -k monitoring/
kubectl create secret generic grafana-admin -n monitoring \
  --from-literal=admin-password="$(openssl rand -hex 12)" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/prometheus deployment/grafana deployment/kube-state-metrics -n monitoring
```

Open the UIs with port-forward:

```bash
kubectl port-forward -n monitoring svc/grafana 3000:3000       # http://127.0.0.1:3000, user admin
kubectl port-forward -n monitoring svc/prometheus 9090:9090    # http://127.0.0.1:9090
```

The Grafana admin password is in the `grafana-admin` Secret (`kubectl get secret grafana-admin -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d`). It is generated locally and is not in git.

## Checks (recorded 2026-12-23)

### Rule and config validation

```text
$ promtool check config /etc/prometheus/prometheus.yml
 SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax

Checking /etc/prometheus/rules/app-alerts.yaml
  SUCCESS: 5 rules found
```

### Pods

```text
$ kubectl get pods -n monitoring
NAME                                  READY   STATUS    RESTARTS   AGE
grafana-59cfc898bb-bp5xv              1/1     Running   0          6m42s
kube-state-metrics-578bbbcd9d-krxkz   1/1     Running   0          3m46s
prometheus-6fbc657659-xlcnk           1/1     Running   0          6m42s

$ kubectl get pods -n secure-cloud
NAME                                              READY   STATUS    RESTARTS       AGE
secure-cloud-delivery-platform-79d6b64967-dpxrt   1/1     Running   2 (3m2s ago)   6m35s
secure-cloud-delivery-platform-79d6b64967-jg9xs   1/1     Running   0              6m41s
```

### Prometheus targets and rules

```text
$ curl -s http://127.0.0.1:19090/api/v1/targets
kube-state-metrics             up
prometheus                     up
secure-cloud-delivery-platform up

$ curl -s http://127.0.0.1:19090/api/v1/rules
AppHighErrorRate inactive ok
AppHighLatencyP95 inactive ok
AppPodRestarting inactive ok
AppTargetDown inactive ok
AppDeploymentUnavailable inactive ok
```

App metrics after a small traffic run (25 loops over `/`, `/health`, `/ready`, `/metrics`, `/missing`):

```text
http_request_duration_seconds_count by path: /health 32, /ready 40, /metrics 16, / 7
kube_pod_container_status_restarts_total (secure-cloud): 0
```

### Firing alert test (injected restarts)

The container of `secure-cloud-delivery-platform-79d6b64967-dpxrt` was killed twice with `sh -c 'kill 1'`; kubelet restarted it both times (the pod briefly showed `CrashLoopBackOff` during the backoff, then returned to `Running` with 2 restarts).

```text
AppPodRestarting firing ok 2.0306740740740743
alert: AppPodRestarting  state: firing  severity: warning
runbook_url: https://github.com/zubeyirtosun/secure-cloud-delivery-platform/blob/main/docs/runbooks/pod-crash-loop.md
```

### Grafana

```text
$ curl -s http://127.0.0.1:13000/api/health
{"database": "ok", "version": "11.3.0", ...}

$ curl -s -u admin:<password> 'http://127.0.0.1:13000/api/search?query=SLI'
scdp-overview | Secure Cloud Delivery Platform - SLI overview | dash-db

$ curl -s -u admin:<password> 'http://127.0.0.1:13000/api/dashboards/uid/scdp-overview'
dashboard: Secure Cloud Delivery Platform - SLI overview | panels: 8

$ curl -s -u admin:<password> 'http://127.0.0.1:13000/api/datasources'
Prometheus prometheus http://prometheus.monitoring.svc.cluster.local:9090
```

## Dashboard panels

1. Availability (non-5xx, 1 h) against the 99.5% SLO.
2. 5xx error ratio (5 min) with a red threshold at 5%.
3. Pod restarts (15 min).
4. Scrape target up.
5. Request rate by status.
6. p95 request latency (5 min).
7. Request rate by path.
8. Container restarts by pod.

## Drills (recorded 2026-12-23)

- **Pod restart (PM-001):** two `kill 1` calls on one pod container; `AppPodRestarting` fired (value 2.03) with the runbook link. Details: `docs/postmortems/2026-12-23-pod-restart-drill.md`.
- **Failed deploy and rollback (PM-002):** image set to `secure-cloud-delivery-platform:9.9.9-broken`; new pod `ImagePullBackOff`, old pods stayed `1/1 Running`, Deployment `2/2` available, 5/5 requests to `/ready` returned `200`; `kubectl rollout undo` restored `0.2.0` and rollout succeeded. `AppDeploymentUnavailable` stayed inactive because available replicas never dropped. Details: `docs/postmortems/2026-12-23-failed-deploy-rollback-drill.md`.

## Notes

- Prometheus stores data in an emptyDir with 6 h retention; this is a lab setup, not production storage.
- kube-state-metrics runs with `--resources=pods,deployments`; its ClusterRole grants list/watch on only those two resources (no secrets, nodes or cluster-scoped objects).
- The `AppPodRestarting` alert stays active for 15 minutes after the injected restarts, then resolves when the increase window drops to zero.
- No Alertmanager is deployed. Alerts are visible in the Prometheus UI and API; routing to chat or email is out of scope for this week.
