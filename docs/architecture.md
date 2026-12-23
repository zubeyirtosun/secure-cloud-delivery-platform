# Architecture (Week 12)

This page shows how code moves from a pull request to a running service on the `kind` cluster, and how the service is observed, alerted and rolled back.

## Delivery and runtime overview

```mermaid
flowchart LR
    dev["Developer<br/>git push / pull request"] --> gh["GitHub Actions (ci.yml)"]

    subgraph ci["CI and security gates (5 parallel jobs)"]
        direction TB
        t["pytest<br/>unit tests"]
        g["Gitleaks<br/>secret scan (full history)"]
        s["Semgrep<br/>SAST"]
        tr["Trivy<br/>fs + Dockerfile + image"]
        z["OWASP ZAP baseline<br/>DAST"]
    end

    gh --> t & g & s & tr & z
    t & g & s & tr & z --> gate{"All jobs green?"}
    gate -- "no" --> stop["Change blocked<br/>(reports saved as artifacts)"]
    gate -- "yes" --> merge["Merge to main"]

    merge --> build["docker build<br/>secure-cloud-delivery-platform:0.2.0<br/>(multi-stage, non-root user app)"]
    build --> load["kind load docker-image<br/>cluster: kind-flagship"]
    load --> apply["kubectl apply -f k8s/<br/>rollout status"]

    subgraph cluster["kind cluster: kind-flagship"]
        direction TB

        subgraph nsapp["namespace secure-cloud"]
            direction LR
            svc["Service<br/>ClusterIP 80 -> 8000"]
            subgraph dep["Deployment (2 replicas, maxSurge 1 / maxUnavailable 0)"]
                p1["Pod app<br/>uid 999, read-only root,<br/>requests 50m/64Mi, limits 250m/128Mi,<br/>startup / readiness / liveness probes"]
                p2["Pod app<br/>(replica)"]
            end
            cm["ConfigMap app-config<br/>UVICORN_*"]
            sec["Secret app-secret<br/>(created with kubectl, not in git)"]
            np["NetworkPolicies<br/>default deny, DNS egress,<br/>labelled allow-list + monitoring"]
            svc --> p1 & p2
            cm -. envFrom .-> p1 & p2
            sec -. env .-> p1 & p2
            np -. controls .-> p1 & p2
        end

        subgraph nsmon["namespace monitoring"]
            prom["Prometheus v2.55.1<br/>scrape 15s, 5 alert rules"]
            graf["Grafana 11.3.0<br/>scdp-overview dashboard"]
            ksm["kube-state-metrics v2.14.0<br/>pods + deployments only"]
            graf --> prom
            prom --> ksm
        end
    end

    p1 & p2 -- "/metrics" --> prom
    prom -- "alerts with runbook_url" --> rb["docs/runbooks/<br/>pod-crash-loop<br/>high-5xx-or-latency<br/>failed-deploy-rollback"]
    rb --> pm["docs/postmortems/<br/>+ docs/adr/"]
    apply -. "rollback: kubectl rollout undo<br/>+ kubectl apply -f k8s/deployment.yaml" .-> dep
```

## Components

| Layer | Where | What it does |
| :--- | :--- | :--- |
| Application | `app/main.py` | FastAPI service with `/`, `/health`, `/ready`, `/metrics`; security headers; request counter and duration histogram. |
| Tests | `tests/test_main.py` | pytest tests for endpoints, headers and metrics. |
| Image | `Dockerfile` | Two-stage build, non-root user `app`, no `pip`/`setuptools` in the runtime stage, `HEALTHCHECK` on `/health`. |
| CI | `.github/workflows/ci.yml` | Five jobs (tests, Gitleaks, Semgrep, Trivy, ZAP baseline); actions pinned to SHAs; `permissions: contents: read`. |
| Kubernetes | `k8s/` | Namespace, ConfigMap, Secret example, Deployment (2 replicas, rolling update with `maxUnavailable: 0`, probes, limits, non-root and read-only), Service, four NetworkPolicies. |
| Monitoring | `monitoring/` | Kustomize stack: Prometheus, Grafana with provisioned datasource and `scdp-overview` dashboard, kube-state-metrics with narrow RBAC. |
| Service levels | `docs/slo.md` | SLIs, 30-day SLOs, error budget and the alert-to-runbook mapping. |
| Operations | `docs/runbooks/`, `docs/postmortems/`, `docs/adr/` | What to do when an alert fires, what happened in drills and the CI failure, and why the Terraform baseline and the CI/CD flow were built this way. |

## Request path

1. A client sends a request to the Service `secure-cloud-delivery-platform` on port 80 in namespace `secure-cloud`.
2. The Service sends it to one of the two app pods on port 8000.
3. The NetworkPolicy accepts traffic only from pods with `access=allowed` and from the `monitoring` namespace (Prometheus scrape). Everything else is dropped.
4. The middleware records the request in `http_requests_total` and `http_request_duration_seconds`, adds the security headers and calls the route.
5. Prometheus scrapes `/metrics` every 15 s. Alert rules evaluate error ratio, p95 latency, container restarts, scrape health and unavailable replicas.

## Failure and safety paths

| Situation | What protects the service | Where it is documented |
| :--- | :--- | :--- |
| A new pod cannot start (bad image, bad config) | `maxUnavailable: 0` keeps the old pods serving; rollback with `kubectl rollout undo`, then re-apply the manifest. | `docs/runbooks/failed-deploy-rollback.md`, PM-002 |
| A container crashes | kubelet restarts it; `AppPodRestarting` fires after more than one restart in 15 min; two replicas stay available. | `docs/runbooks/pod-crash-loop.md`, PM-001 |
| A request fails or slows down | `AppHighErrorRate` and `AppHighLatencyP95` link to the latency runbook. | `docs/runbooks/high-5xx-or-latency.md` |
| Prometheus cannot scrape the app | `AppTargetDown` fires after 2 min (critical); another replica still serves. | `docs/runbooks/pod-crash-loop.md` |
| A change contains a secret or vulnerable code | GitHub Actions blocks the change; reports are kept as artifacts. | `.github/workflows/ci.yml`, `docs/security-findings.md` |

## Trust boundaries and access

- The repo contains no real secrets. `k8s/secret.example.yaml` holds placeholders; `app-secret` and `grafana-admin` are created in the cluster with `kubectl`.
- The `secure-cloud` namespace starts from a default-deny NetworkPolicy and allows only DNS and labelled ingress/egress.
- Pods run as uid 999 with a read-only root filesystem, all capabilities dropped, no privilege escalation and no service account token.
- kube-state-metrics has a ClusterRole for `pods` and `deployments` only; no secrets, nodes or other objects.
- The separate `terraform-aws-secure-baseline` repository holds the AWS side of the same approach (VPC, least-privilege IAM, S3 remote state, OIDC plan role).

## Cost and cleanup

- Everything here runs locally on Docker and `kind`, or on GitHub-hosted runners. There are no cloud resources and no cost.
- To remove the lab cluster and local images:

```bash
kind delete cluster --name flagship
docker rmi secure-cloud-delivery-platform:0.2.0 secure-cloud-delivery-platform:ci
```

- To remove the AWS baseline from the other repository, run `terraform destroy` in `terraform-aws-secure-baseline` (see its `docs/runbook.md`). The state bucket and bootstrap OIDC resources stay.
