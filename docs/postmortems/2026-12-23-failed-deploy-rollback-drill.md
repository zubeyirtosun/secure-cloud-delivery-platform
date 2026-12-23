# Postmortem: failed deploy and rollback drill

- **ID:** PM-002
- **Date:** 2026-12-23
- **Severity:** low (planned drill on the lab cluster, no real users)
- **Status:** closed
- **Related alert:** `AppDeploymentUnavailable` (warning)
- **Related runbook:** `docs/runbooks/failed-deploy-rollback.md`

## Summary

To test the rollback path, the Deployment image was changed to a tag that does not exist: `secure-cloud-delivery-platform:9.9.9-broken`. The new pod went to `ImagePullBackOff`; the two old pods stayed `Running` and the Deployment kept `2/2` available because `maxUnavailable: 0`. Five requests to `/ready` during the bad rollout all returned `200`. `kubectl rollout undo` restored image `0.2.0` and the rollout completed successfully.

## Impact

- Lab cluster `kind-flagship` only; no real users.
- No failed requests were observed (5/5 `200` during the bad rollout).
- One extra ReplicaSet with a non-ready pod existed briefly and was removed by the rollback.

## Timeline (relative to the image change)

| Time | Event |
| :--- | :--- |
| T+0 | `kubectl set image deployment/secure-cloud-delivery-platform app=secure-cloud-delivery-platform:9.9.9-broken -n secure-cloud` |
| T+3 s | Port-forward to the Service ready; 5 requests to `/ready` over 5 s all return `200` |
| T+14 s | New pod `0/1 ImagePullBackOff`; old pods `1/1 Running`; Deployment `2/2` available |
| T+24 s | Events: `Failed to pull image ... pull access denied, repository does not exist` |
| T+24 s | `kubectl rollout undo`; new ReplicaSet scaled to 0, old ReplicaSet back to 2; image `0.2.0` |
| T+30 s | `kubectl rollout status` reports success; `2/2` pods `Running` |

## Root cause

Planned fault: the tag `9.9.9-broken` was never built or loaded into `kind`. The image came from Docker Hub instead, where it does not exist and the pull was denied.

## Detection

The rollout did not fail on its own within the drill window. `kubectl rollout status` would report a stuck rollout, and the `Progressing=False` condition with `ProgressDeadlineExceeded` appears only after the default 600 s deadline. `AppDeploymentUnavailable` did not fire because available replicas never dropped below desired: the old pods kept serving. This alert measures availability, not rollout progress.

## Resolution

`kubectl rollout undo deployment/secure-cloud-delivery-platform -n secure-cloud` returned the Deployment to the previous revision. `kubectl rollout status` succeeded and both pods were `Running`.

## Follow-up found during the drill

- `kubectl rollout undo` updates the pod template, but it does not update the `kubectl.kubernetes.io/last-applied-configuration` annotation (kubectl prints a warning). The manifest must be re-applied or the next `kubectl apply` may show an unexpected diff. The runbook now says to run `kubectl apply -f k8s/deployment.yaml` after the rollback.
- With `maxUnavailable: 0`, a broken new pod takes no traffic, so an availability alert may stay silent while a rollout is stuck. Check `kubectl rollout status` and the Deployment `Progressing` condition as well.

## Action items

| Action | Status |
| :--- | :--- |
| Add the `kubectl apply` note and the stuck-rollout check to `docs/runbooks/failed-deploy-rollback.md` | done |
| Record the drill in `docs/monitoring.md` | done |
| Consider a "rollout not progressing" alert | open (not needed for the lab MVP) |

## Lessons learned

- `maxUnavailable: 0` plus two replicas protected the service during a broken deploy.
- `imagePullPolicy: IfNotPresent` needs the image loaded into `kind` (`kind load docker-image`), otherwise the kubelet tries Docker Hub.
- Rollback is fast (`kubectl rollout undo`), but the manifest stays the source of truth and must be re-applied.
