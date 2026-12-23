# Runbook: failed deploy or rollback

Alert: `AppDeploymentUnavailable` (warning).

## Symptoms

- `kubectl get deployment -n secure-cloud` shows fewer available replicas than desired.
- `kubectl rollout status` stalls or fails.
- Prometheus: `AppDeploymentUnavailable` (unavailable replicas above 0 for 5 minutes).

## First checks

```bash
kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud
kubectl get rs -n secure-cloud
kubectl describe deployment secure-cloud-delivery-platform -n secure-cloud
kubectl get pods -n secure-cloud -l app.kubernetes.io/name=secure-cloud-delivery-platform
kubectl logs -n secure-cloud <new-pod> --previous
```

## Rollback

```bash
kubectl rollout undo deployment/secure-cloud-delivery-platform -n secure-cloud
kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud
kubectl get pods -n secure-cloud
```

`maxUnavailable: 0` keeps the old pods serving while new pods start, so a broken new pod takes no traffic.

After the rollback, re-apply the manifest so the Deployment matches the file and the last-applied annotation is current:

```bash
kubectl apply -f k8s/deployment.yaml
```

`kubectl rollout undo` prints a warning when the Deployment was created with `kubectl apply`: it does not update `kubectl.kubernetes.io/last-applied-configuration`.

A stuck rollout keeps the old pods available, so `AppDeploymentUnavailable` may stay inactive. Check `kubectl rollout status` and the Deployment `Progressing` condition too. The default progress deadline is 600 s.

Drill record: `docs/postmortems/2026-12-23-failed-deploy-rollback-drill.md`.

## Common causes

| Cause | Fix |
| :--- | :--- |
| Image tag not loaded into kind | `kind load docker-image secure-cloud-delivery-platform:<tag> --name flagship` |
| Missing ConfigMap or Secret | `kubectl get cm,secret -n secure-cloud`; re-apply `k8s/` or create the Secret |
| Wrong probe path or port | Fix `k8s/deployment.yaml`, apply |
| Read-only root filesystem error | Mount an emptyDir for the path or fix the app |
| Image pull error | Check the tag and `imagePullPolicy: IfNotPresent`; load the image with `kind load docker-image secure-cloud-delivery-platform:<tag> --name flagship` |

## Verify

- `kubectl rollout status` succeeds and `kubectl get deployment -n secure-cloud` shows 2/2 available.
- `kubectl rollout history deployment/secure-cloud-delivery-platform -n secure-cloud` shows the revision in use.
- `AppDeploymentUnavailable` resolves after 5 minutes of available replicas.
- Dashboard: "Availability" and "Scrape target up" are green.
