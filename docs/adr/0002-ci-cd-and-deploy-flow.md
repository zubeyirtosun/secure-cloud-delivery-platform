# ADR-002: CI/CD and deploy flow for the flagship service

- **Status:** Accepted
- **Date:** 2026-12-23
- **Project:** `secure-cloud-delivery-platform`
- **Related docs:** `docs/security-findings.md`, `docs/cve-triage.md`, `docs/kubernetes.md`, `docs/monitoring.md`, `docs/postmortems/2026-12-23-ci-run-1-failures.md`

## Context

The flagship is a small FastAPI service in a private GitHub repository. The goal is to show a secure delivery path on a free stack:

- every change runs tests and security gates before merge;
- the container image is non-root, small and scanned;
- the service runs on a local `kind` cluster with probes, limits and NetworkPolicies;
- alerts link to runbooks and a rollback is possible and tested.

The AWS account has no EKS, registry or paid runners; GitHub-hosted runners and local Docker/kind are free.

## Decision

1. **CI on GitHub Actions (`ci.yml`):** every push to `main` and every pull request runs five independent jobs: `test` (pytest), `secret-scan` (Gitleaks, full history), `sast` (Semgrep, `p/python` + `p/secrets`), `container-scan` (Trivy on filesystem, Dockerfile and image), `dast` (OWASP ZAP baseline against a local uvicorn). A red job blocks the change. Reports are uploaded as artifacts.
2. **Supply-chain hygiene:** third-party actions are pinned to commit SHAs, scanner images to fixed version tags, workflow permissions are `contents: read`, and checkout does not persist credentials.
3. **Mirror pipeline in Jenkins:** the same gates run in Jenkins (`devsecops/Jenkinsfile` in `zubeyirtosun/Automated-Vulnerability-Scan`) as separate stages with archived reports and a triage summary. GitHub Actions is the main path for the flagship; Jenkins shows the same idea on a self-hosted tool.
4. **Image:** multi-stage `Dockerfile`, non-root user `app`, read-only root filesystem in Kubernetes, `pip`/`setuptools` removed after the CVE triage, `HEALTHCHECK` on `/health`. Images are tagged by version (`0.1.0`, `0.2.0`) and loaded into `kind` with `kind load docker-image`.
5. **Deploy:** manual and explicit: build, load into `kind`, `kubectl apply -f k8s/...`, wait for `kubectl rollout status`. The Deployment uses 2 replicas and `RollingUpdate` with `maxSurge: 1`, `maxUnavailable: 0`; probes and limits are in `k8s/deployment.yaml`.
6. **Rollback:** `kubectl rollout undo deployment/secure-cloud-delivery-platform -n secure-cloud`, then re-apply `k8s/deployment.yaml` so the manifest stays the source of truth.
7. **Monitoring coupling:** Prometheus rules in `monitoring/` carry a `runbook_url`; each rule maps to one file in `docs/runbooks/`. SLIs and SLOs are in `docs/slo.md`.

## Alternatives considered

| Alternative | Why not chosen |
| :--- | :--- |
| One CI job with all checks | Slow and unclear; one failure hides the other results. Separate jobs show which gate failed and let them run in parallel. |
| Build and push the image to GHCR from CI | Needs registry credentials or `packages: write` and a pull secret in `kind`; deferred. The current pipeline builds the image for scanning only. |
| GitOps with ArgoCD | Skill I already have in another project; on `kind` a manual apply is enough for a lab and keeps the flow visible. Out of scope for the MVP. |
| Helm chart | One service and one environment; plain manifests are easier to read. Out of scope. |
| Latest tag and `imagePullPolicy: Always` | Tags are reproducible; version tags plus `IfNotPresent` work offline in `kind`. |
| Alerting only on availability | A stuck rollout can keep old pods available; `kubectl rollout status` and the `Progressing` condition are part of the deploy check. |

## Consequences

- **Positive:** security gates proven with a seeded-secret pull request (Gitleaks and Trivy secret scan red, other jobs green); first real CI failure (PM-003) fixed by matching local and CI commands; rollback drill (PM-002) kept 5/5 requests at 200 and restored `0.2.0`; alert drill (PM-001) fired `AppPodRestarting`.
- **Negative:** deploy is not automated from CI yet; there is no registry push; no Alertmanager routing; Prometheus storage is an emptyDir with 6 h retention; the rollback does not update the last-applied annotation, so the manifest must be re-applied.
- **Follow-ups (out of scope for Weeks 9–12):** push the image to GHCR and deploy from CI, add Alertmanager, add a rollout-progress alert, store Prometheus data on a volume.
