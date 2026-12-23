# secure-cloud-delivery-platform

[![CI](https://github.com/zubeyirtosun/secure-cloud-delivery-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/zubeyirtosun/secure-cloud-delivery-platform/actions/workflows/ci.yml)

A small, production-style delivery example: a FastAPI service with a five-gate GitHub Actions security pipeline, a non-root container image, Kubernetes manifests on `kind` (probes, limits, NetworkPolicies, rolling updates), Prometheus/Grafana monitoring with SLI/SLO alert rules, and operational documents (runbooks, postmortems, ADRs).

## Status

Week 8: CI pipeline with pytest, Gitleaks (secret scan), Semgrep (SAST), Trivy (dependencies, Dockerfile and image) and OWASP ZAP baseline (DAST); CVE triage report and remediation tracker; fixes from the triage (`pip`/`setuptools` removed from the runtime image, `HEALTHCHECK` added). The Jenkins vulnerability scanner project (`zubeyirtosun/Automated-Vulnerability-Scan`) adds the same DevSecOps stages in Jenkins (`devsecops/Jenkinsfile`).

Week 9: Kubernetes manifests on `kind` (`k8s/`): Deployment with 2 replicas, `RollingUpdate` (`maxSurge: 1`, `maxUnavailable: 0`), startup/readiness/liveness probes, requests and limits, non-root and read-only container settings, ConfigMap for uvicorn settings, Service, and default-deny NetworkPolicies with a labelled allow-list. Evidence is in `docs/kubernetes.md`.

Week 10: monitoring on `kind` (`monitoring/`): Prometheus (scrapes the app `/metrics`), Grafana (provisioned `scdp-overview` dashboard) and kube-state-metrics (least privilege: pods and deployments only). The app now exposes `http_request_duration_seconds`; five alert rules cover error ratio, p95 latency, container restarts, scrape target down and unavailable replicas, each linked to a runbook. SLIs/SLOs are in `docs/slo.md`; setup and recorded checks are in `docs/monitoring.md`.

Week 11: incident documents: three runbooks (reviewed; pod restart and failed deploy link to their drills), three postmortems in `docs/postmortems/` (pod restart drill, failed deploy/rollback drill, first CI run failure) and two ADRs in `docs/adr/` (Terraform VPC/IAM baseline, CI/CD and deploy flow). The rollback drill changed the image to a missing tag, kept 2/2 old pods serving (5/5 requests 200) and rolled back to `0.2.0`.

Week 12: architecture diagram (`docs/architecture.md`), demo screenshots (`docs/screenshots/`), README quick start and cost/cleanup sections, public release.

> Public repository. No real secrets are committed: the `app-secret` and `grafana-admin` Secrets are created in the cluster with `kubectl` and stay out of git.

## Demo

Grafana `scdp-overview` dashboard on the `kind` cluster with recorded traffic (availability, 5xx ratio, restarts, scrape target, request rate by status and path, p95 latency):

![Grafana dashboard](docs/screenshots/grafana-dashboard.png)

FastAPI Swagger UI served by the app pod (through `kubectl port-forward`):

![Swagger UI](docs/screenshots/app-docs.png)

Architecture and data flow (Mermaid): [`docs/architecture.md`](docs/architecture.md).

## Endpoints

| Path | Purpose | Response |
| :--- | :--- | :--- |
| `/` | Service info | `200 {"service": "secure-cloud-delivery-platform", "docs": "/docs"}` |
| `/health` | Liveness: the process is running | `200 {"status": "ok"}` |
| `/ready` | Readiness: the app finished startup and can serve traffic | `200 {"status": "ready"}` or `503 {"status": "not ready"}` |
| `/metrics` | Prometheus metrics in text format (includes `http_requests_total` and `http_request_duration_seconds`) | `200` text/plain |

Every response also sends `X-Content-Type-Options: nosniff`, `Cross-Origin-Resource-Policy: same-origin` and `Cache-Control: no-store`.

## Run locally

Requirements: Python 3.12.

```bash
python -m venv .venv
source .venv/Scripts/activate   # Git Bash on Windows
pip install -r requirements-dev.txt
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the interactive API docs.

## Tests

```bash
pytest
```

## Run in Docker

```bash
docker build -t secure-cloud-delivery-platform:0.2.0 .
docker run --rm -p 8000:8000 secure-cloud-delivery-platform:0.2.0
```

The image uses two stages (dependencies are built in a builder stage), runs as the non-root user `app`, removes `pip` and `setuptools` from the runtime stage, and defines a `HEALTHCHECK` that calls `/health`.

## CI and security checks

Every push to `main` and every pull request runs `.github/workflows/ci.yml`:

| Job | Tool | What it checks | Fails when |
| :--- | :--- | :--- | :--- |
| Unit tests | pytest | endpoints and security headers | a test fails |
| Secret scan | Gitleaks | full git history for committed secrets | a secret is found |
| SAST | Semgrep (`p/python`, `p/secrets`) | insecure code patterns and hardcoded secrets | any finding |
| Vulnerability scan | Trivy | Python dependencies, Dockerfile misconfiguration and the container image | HIGH or CRITICAL finding with a fix available |
| DAST | OWASP ZAP baseline | the running app: headers and common web weaknesses | a ZAP FAIL rule alerts |

Reports (JSON, SARIF, HTML) are uploaded as workflow artifacts. Third-party actions are pinned to a commit SHA and scanner images to a fixed version. `permissions` is limited to `contents: read`. The ZAP rule policy is in `.github/zap-rules.tsv`; findings and fixes are recorded in `docs/security-findings.md`. The CVE triage report is in `docs/cve-triage.md` and the remediation tracker in `docs/remediation-tracker.csv`.

### Run the checks locally

```bash
# Secret scan
docker run --rm -v "$PWD:/repo" ghcr.io/gitleaks/gitleaks:v8.30.1 git --redact --verbose /repo

# SAST
docker run --rm -v "$PWD:/src" -w /src semgrep/semgrep:1.190.0 \
  semgrep scan --config p/python --config p/secrets --error --metrics=off .

# Image scan
docker build -t secure-cloud-delivery-platform:ci .
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.70.0 \
  image --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed \
  --exit-code 1 secure-cloud-delivery-platform:ci
```

## Run on Kubernetes (kind)

```bash
docker build -t secure-cloud-delivery-platform:0.2.0 .
kind create cluster --name flagship
kind load docker-image secure-cloud-delivery-platform:0.2.0 --name flagship
kubectl apply -f k8s/namespace.yaml -f k8s/configmap.yaml -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/networkpolicy.yaml
kubectl create secret generic app-secret -n secure-cloud --from-literal=API_KEY="$(openssl rand -hex 16)" --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud
kubectl port-forward -n secure-cloud svc/secure-cloud-delivery-platform 8080:80

# Monitoring stack (Week 10)
kubectl apply -k monitoring/
kubectl create secret generic grafana-admin -n monitoring --from-literal=admin-password="$(openssl rand -hex 12)" --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/prometheus deployment/grafana deployment/kube-state-metrics -n monitoring
kubectl port-forward -n monitoring svc/grafana 3000:3000
kubectl port-forward -n monitoring svc/prometheus 9090:9090
```

The `k8s/` folder holds the Namespace, ConfigMap, Deployment, Service, NetworkPolicies and an example Secret (`secret.example.yaml`, placeholder only). The recorded checks (probes, limits, NetworkPolicy allow/deny, rolling update with zero failed requests) are in `docs/kubernetes.md`.

## Monitoring (kind)

`monitoring/` (applied with `kubectl apply -k monitoring/`) runs Prometheus, Grafana and kube-state-metrics in the `monitoring` namespace. The `secure-cloud` NetworkPolicy also allows the `monitoring` namespace to scrape port 8000. Grafana opens on `http://127.0.0.1:3000` (user `admin`, password in the `grafana-admin` Secret) with the provisioned `scdp-overview` dashboard.

| Alert | Condition | Runbook |
| :--- | :--- | :--- |
| `AppHighErrorRate` | 5xx ratio > 5% for 5 min | `docs/runbooks/high-5xx-or-latency.md` |
| `AppHighLatencyP95` | p95 > 300 ms for 5 min | `docs/runbooks/high-5xx-or-latency.md` |
| `AppPodRestarting` | > 1 restart in 15 min | `docs/runbooks/pod-crash-loop.md` |
| `AppTargetDown` | scrape target down for 2 min | `docs/runbooks/pod-crash-loop.md` |
| `AppDeploymentUnavailable` | unavailable replicas > 0 for 5 min | `docs/runbooks/failed-deploy-rollback.md` |

SLIs, SLOs and the error budget policy are in `docs/slo.md`. Setup and recorded checks (targets, rules, firing-alert test, Grafana API) are in `docs/monitoring.md`.

## Incident documents

| Postmortem | Topic | Related runbook |
| :--- | :--- | :--- |
| `docs/postmortems/2026-12-23-pod-restart-drill.md` | Two injected container restarts; `AppPodRestarting` fired at about 2.03 | `docs/runbooks/pod-crash-loop.md` |
| `docs/postmortems/2026-12-23-failed-deploy-rollback-drill.md` | Broken image tag; old pods stayed available; rollback to `0.2.0` | `docs/runbooks/failed-deploy-rollback.md` |
| `docs/postmortems/2026-12-23-ci-run-1-failures.md` | First CI run red: pytest import path and Semgrep report permission | CI workflow |

ADRs: `docs/adr/0001-terraform-vpc-iam-baseline.md` and `docs/adr/0002-ci-cd-and-deploy-flow.md`.

## Project layout

- `k8s/`: Kubernetes manifests (Namespace, ConfigMap, Secret example, Deployment, Service, NetworkPolicies).
- `monitoring/`: Prometheus, Grafana and kube-state-metrics manifests, provisioning, alert rules and dashboard JSON (kustomize).
- `docs/architecture.md`: architecture diagram (Mermaid), components and failure/safety paths.
- `docs/screenshots/`: Grafana dashboard and Swagger UI screenshots.
- `docs/kubernetes.md`: kind setup and recorded kubectl evidence.
- `docs/slo.md`: SLIs, SLOs, alert-to-runbook mapping and error budget policy.
- `docs/monitoring.md`: monitoring stack setup and recorded checks.
- `docs/runbooks/`: runbooks for pod crash loops, high 5xx/latency and failed deploys.
- `docs/postmortems/`: three short postmortems (drills and a real CI failure).
- `docs/adr/`: architecture decision records (Terraform baseline; CI/CD and deploy flow).
- `app/main.py`: FastAPI app, security headers, request metrics middleware (counter and duration histogram) and the endpoints.
- `tests/test_main.py`: pytest tests for the endpoints and headers.
- `requirements.txt`: runtime packages. `requirements-dev.txt`: test packages.
- `Dockerfile`: multi-stage image, non-root user.
- `.github/workflows/ci.yml`: CI pipeline (tests and security checks). `.github/zap-rules.tsv`: ZAP rule policy.
- `docs/security-findings.md`: security findings, fixes and the seeded-secret check.
- `docs/cve-triage.md` / `docs/remediation-tracker.csv`: CVE triage report and remediation tracking.
- `.dockerignore` / `.gitignore`: files kept out of the image and out of git.

## Verification summary

| Check | Result |
| :--- | :--- |
| Unit tests | 6 passed (pytest, in Docker) |
| CI pipeline | 5/5 jobs green; seeded-secret pull request made Gitleaks and Trivy secret scan fail as expected |
| Containers | Non-root `app` user, `whoami` -> `app`; Trivy image: 214 findings, 0 fixable; 53 unfixed HIGH tracked as accepted risk |
| ZAP baseline | 0 FAIL, 0 WARN, 67 PASS after adding security headers |
| Kubernetes | 2/2 pods, uid 999, NetworkPolicy allowed 200 / denied timeout, rolling restart 80/80 requests 200 |
| Alert rules | 5 rules valid (`promtool`), targets up, `AppPodRestarting` fired on 2 injected restarts |
| Rollback drill | Broken image tag left old pods serving (5/5 requests 200); rollback restored `0.2.0` |

## Cost and cleanup

Everything runs locally (Python, Docker and `kind`) and on GitHub-hosted runners. There are no cloud resources and no cost.

To remove the local lab cluster and images:

```bash
kind delete cluster --name flagship
docker rmi secure-cloud-delivery-platform:0.2.0 secure-cloud-delivery-platform:ci
```

The AWS side of the same approach lives in `terraform-aws-secure-baseline` (VPC, least-privilege IAM, S3 remote state, OIDC plan role). Run `terraform destroy` there after a lab; the state bucket and bootstrap OIDC resources stay.

## Next steps

- Roadmap complete (Weeks 0–12). Possible follow-ups: push the image to GHCR and deploy from CI, add Alertmanager routing, add a rollout-progress alert, store Prometheus data on a persistent volume.
