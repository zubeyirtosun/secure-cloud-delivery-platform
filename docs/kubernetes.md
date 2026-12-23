# Kubernetes on kind (Week 9)

The service runs in a local `kind` cluster (`kind v0.33.0`, Kubernetes v1.37.0). The manifests are in `k8s/`.

## What is deployed

| Object | Name | Purpose |
| :--- | :--- | :--- |
| Namespace | `secure-cloud` | Isolates the app objects. |
| Deployment | `secure-cloud-delivery-platform` | 2 replicas, `RollingUpdate` with `maxSurge: 1` and `maxUnavailable: 0`. |
| Service | `secure-cloud-delivery-platform` | ClusterIP, port 80 to container port 8000 (`http`). |
| ConfigMap | `app-config` | Uvicorn settings: `UVICORN_HOST`, `UVICORN_PORT`, `UVICORN_LOG_LEVEL`, `UVICORN_WORKERS`. |
| Secret | `app-secret` | Example only (`k8s/secret.example.yaml`); the real value is created with `kubectl create secret` and is not committed. |
| NetworkPolicy | `default-deny-all` | Denies all ingress and egress in the namespace. |
| NetworkPolicy | `allow-dns-egress` | Allows DNS (port 53) to `kube-system` only. |
| NetworkPolicy | `allow-app-ingress` | Allows port 8000 on app pods from pods labelled `access=allowed` and from the `monitoring` namespace (Prometheus scrape, added in Week 10). |
| NetworkPolicy | `allow-client-egress` | Allows `access=allowed` pods to reach the app on port 8000. |

## Pod hardening and probes

| Setting | Value |
| :--- | :--- |
| User / group | `999` (`app`), `runAsNonRoot: true` |
| Privileges | `allowPrivilegeEscalation: false`, all capabilities dropped, `seccompProfile: RuntimeDefault` |
| Filesystem | `readOnlyRootFilesystem: true`, writable `/tmp` emptyDir only |
| Service account token | `automountServiceAccountToken: false` |
| Startup probe | `GET /health` on `http`, period 2s, failure threshold 15 |
| Readiness probe | `GET /ready` on `http`, period 5s, timeout 2s, failure threshold 3 |
| Liveness probe | `GET /health` on `http`, period 10s, timeout 2s, failure threshold 3 |
| Requests | `cpu: 50m`, `memory: 64Mi` |
| Limits | `cpu: 250m`, `memory: 128Mi` |

## Apply

```bash
docker build -t secure-cloud-delivery-platform:0.2.0 .
kind create cluster --name flagship
kind load docker-image secure-cloud-delivery-platform:0.2.0 --name flagship
kubectl apply -f k8s/namespace.yaml -f k8s/configmap.yaml -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/networkpolicy.yaml
kubectl create secret generic app-secret -n secure-cloud --from-literal=API_KEY="$(openssl rand -hex 16)" --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud
```

For a quick local check:

```bash
kubectl port-forward -n secure-cloud svc/secure-cloud-delivery-platform 8080:80
curl http://127.0.0.1:8080/ready
```

## Evidence (recorded 2026-12-23)

### Rollout and objects

```text
$ kubectl get deploy,svc,netpol,cm,secret -n secure-cloud
NAME                                             READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/secure-cloud-delivery-platform   2/2     2            2           103s

NAME                                     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)
service/secure-cloud-delivery-platform   ClusterIP   10.96.189.134   <none>        80/TCP

NAME                                                  POD-SELECTOR
networkpolicy.networking.k8s.io/allow-app-ingress     app.kubernetes.io/name=secure-cloud-delivery-platform
networkpolicy.networking.k8s.io/allow-client-egress   access=allowed
networkpolicy.networking.k8s.io/allow-dns-egress      <none>
networkpolicy.networking.k8s.io/default-deny-all      <none>

NAME                         DATA
configmap/app-config         4
secret/app-secret            Opaque   1
```

Endpoints: `10.244.0.9:8000,10.244.0.10:8000`. Pods run as `uid=999(app) gid=999(app)`.

### ConfigMap values inside the pod

```text
$ kubectl exec -n secure-cloud deploy/secure-cloud-delivery-platform -- env | grep ^UVICORN
UVICORN_LOG_LEVEL=info
UVICORN_PORT=8000
UVICORN_WORKERS=1
UVICORN_HOST=0.0.0.0
```

### NetworkPolicy test

Two `curlimages/curl:8.10.1` pods in the `secure-cloud` namespace:

| Pod | Label | Request | Result |
| :--- | :--- | :--- | :--- |
| `curl-allowed` | `access=allowed` | `GET http://secure-cloud-delivery-platform.secure-cloud.svc.cluster.local/ready` | `200 {"status":"ready"}` |
| `curl-denied` | none | same URL | `curl: (28) Connection timed out after 5002 milliseconds` |
| `curl-denied` | none | `GET http://10.244.0.5:8000/ready` (pod IP) | `curl: (28) Connection timed out after 5002 milliseconds` |

The `kind` default CNI enforced the policies in this cluster. Week 10 added the `monitoring` namespace as an allowed ingress source so Prometheus can scrape `/metrics` on port 8000.

### Rolling update with no failed requests

```bash
# From curl-allowed: 80 requests to /ready, every 0.25 s, while restarting the Deployment
kubectl rollout restart deployment/secure-cloud-delivery-platform -n secure-cloud
kubectl rollout status deployment/secure-cloud-delivery-platform -n secure-cloud
```

```text
Waiting for deployment "secure-cloud-delivery-platform" rollout to finish: 1 out of 2 new replicas have been updated...
Waiting for deployment "secure-cloud-delivery-platform" rollout to finish: 1 old replicas are pending termination...
deployment "secure-cloud-delivery-platform" successfully rolled out

$ sort /tmp/rollout_codes.txt | uniq -c
     80 200

$ kubectl get rs -n secure-cloud
NAME                                        DESIRED   CURRENT   READY   AGE
secure-cloud-delivery-platform-774578f88f   0         0         0       88s
secure-cloud-delivery-platform-85f9fdbb96   2         2         2       31s

$ kubectl rollout history deployment/secure-cloud-delivery-platform -n secure-cloud
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

## Notes

- The image is loaded into the cluster with `kind load docker-image`, so `imagePullPolicy: IfNotPresent` is enough for the local tag.
- `secret.example.yaml` is a placeholder. Real secret values stay out of git.
- The app reads the ConfigMap through `envFrom`; `UVICORN_*` variables replace the flags from the Dockerfile `CMD` (the Deployment sets `args`).
