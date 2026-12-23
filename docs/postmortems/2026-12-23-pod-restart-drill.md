# Postmortem: pod restart alert drill (`AppPodRestarting`)

- **ID:** PM-001
- **Date:** 2026-12-23
- **Severity:** low (planned drill on the lab cluster, no real users)
- **Status:** closed
- **Related alert:** `AppPodRestarting` (warning)
- **Related runbook:** `docs/runbooks/pod-crash-loop.md`

## Summary

One app pod was restarted on purpose during the Week 10 monitoring check. The container of `secure-cloud-delivery-platform-79d6b64967-dpxrt` was killed twice with `sh -c 'kill 1'`. The kubelet restarted it both times, the pod showed `CrashLoopBackOff` during the backoff and returned to `Running` with 2 restarts. The `AppPodRestarting` alert fired (value `2.0306740740740743`) and pointed to the pod crash-loop runbook. The alert resolved after the 15-minute increase window rolled off.

## Impact

- Lab cluster `kind-flagship` only; no customers or real users.
- One of two replicas restarted twice. The second replica was not touched.
- No traffic measurement was taken during this drill. Service continuity during pod replacement is covered separately by the rolling update check in `docs/kubernetes.md` (80/80 requests returned 200).

## Timeline (relative to the first kill)

| Time | Event |
| :--- | :--- |
| T+0 | `kubectl exec -n secure-cloud <pod> -- sh -c 'kill 1'`; container exits, kubelet restarts it |
| T+0 | Second `kill 1`; pod briefly shows `CrashLoopBackOff`, then `Running` |
| T+2 min | `AppPodRestarting` becomes firing with value about 2.03 and `runbook_url` |
| T+17 min | Increase window drops to zero; alert returns to inactive |

## Root cause

Deliberate fault injection. The app container runs `uvicorn` as PID 1; killing PID 1 ends the container. The pod `restartPolicy: Always` makes the kubelet restart it. The restart backoff causes the short `CrashLoopBackOff` state.

## Detection

Prometheus rule `AppPodRestarting`: `increase(kube_pod_container_status_restarts_total{namespace="secure-cloud"}[15m]) > 1` for 2 minutes. The restarts come from kube-state-metrics, which is limited to pods and deployments.

## Resolution

No repair was needed; the kubelet restored the container. The drill confirmed that:

- the alert fires after two restarts and carries the runbook link;
- `kubectl get pods`, `kubectl describe pod` and `kubectl logs --previous` in the runbook show the restart evidence;
- the dashboard "Pod restarts (15 min)" panel shows the same value.

## Action items

| Action | Status |
| :--- | :--- |
| Record the firing alert and runbook link in `docs/monitoring.md` | done |
| Keep the 2-restarts-per-15-min threshold as the starting value; review after a week of data | open (review) |
| Add Alertmanager routing (chat or email) | out of scope for Weeks 9–12 |

## Lessons learned

- A single restart is not alerted on purpose; planned restarts and rolling updates stay silent.
- Killing PID 1 is a simple, safe way to test the restart path on `kind`.
- The alert stays active for the rest of the 15-minute window after the last restart; this is expected.
