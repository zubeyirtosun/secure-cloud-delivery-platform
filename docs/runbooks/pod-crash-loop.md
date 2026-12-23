# Runbook: pod crash loop or restarts

Alerts: `AppPodRestarting` (warning), `AppTargetDown` (critical).

## Symptoms

- `kubectl get pods -n secure-cloud` shows increasing `RESTARTS` or `CrashLoopBackOff`.
- Prometheus: `AppPodRestarting` (more than 1 restart in 15 min) or `AppTargetDown` (scrape fails for 2 min).

## First checks

```bash
kubectl get pods -n secure-cloud -o wide
kubectl describe pod -n secure-cloud <pod>        # Last State, Exit Code, Events
kubectl logs -n secure-cloud <pod> --previous     # logs of the crashed container
kubectl logs -n secure-cloud deploy/secure-cloud-delivery-platform --tail=50
kubectl describe node flagship-control-plane | grep -A5 Conditions
```

## Common causes and fixes

| Symptom | Likely cause | Action |
| :--- | :--- | :--- |
| Crash loop right after a change | Bad image or config | `kubectl rollout undo deployment/secure-cloud-delivery-platform -n secure-cloud` |
| Exit code 137, reason OOMKilled | Memory limit (128Mi) too low | Raise `resources.limits.memory` in `k8s/deployment.yaml`, apply |
| Permission or read-only error | App writes outside `/tmp` | Fix the code or mount an emptyDir for that path |
| Probe failures | Wrong port or path, slow start | Check probe events in `kubectl describe pod`; adjust probes |
| Node NotReady | kind or Docker problem | `docker ps`, `kubectl get nodes`; restart the cluster only as a last resort |

## Verify

- `kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud`
- `kubectl get pods -n secure-cloud`: 2/2 Running, restarts stay flat.
- Prometheus target is up; `AppPodRestarting` resolves after the 15-minute window.
- Dashboard: "Pod restarts (15 min)" back to 0.

## Notes

- `maxUnavailable: 0` keeps the second replica serving if one pod crashes.
- If both replicas fail, restore the last known good image with `kubectl rollout undo`.
- Write a short postmortem if the alert lasted more than 30 minutes (policy in `docs/slo.md`).
- Drill record: `docs/postmortems/2026-12-23-pod-restart-drill.md` (two injected restarts, `AppPodRestarting` firing at about 2.03).
