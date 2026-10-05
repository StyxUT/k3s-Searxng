# SearXNG

SearXNG runs in the `default` namespace on `k3s-worker-02`, the approved
internet-egress worker. It uses the existing `synology-k8s-pv02` claim for
`/etc/searxng` and Valkey data at `/data`. Back up the corresponding
`searxng/etc/searxng` and `searxng/redis/data` subdirectories.

## Access

- Direct HTTP: `http://k3s-worker-02.home:30689`
- Configured base URL: `https://searxng.styxut.net`
- Internal Valkey: `searxng-redis.default.svc:6379` (ClusterIP only)

The pfSense HAProxy backend targets `k3s-worker-02.home:30689` and uses a TCP
health check because SearXNG's HTTP limiter may return 429 to a probe without
forwarded-client headers. The limiter trusts the pfSense Services address
`192.168.50.1/32`; the NodePort Service uses `externalTrafficPolicy: Local` to
preserve that proxy source address. Keep these settings aligned if the workload
or proxy path changes. Direct requests from automated clients may be rate
limited; use the HTTPS URL for normal access.

## Secret

`searxng-secret` contains the `SEARXNG_SECRET` key. A generated local Secret
manifest is ignored by Git. To replace it, edit `searxng-secret.local.yaml`
and apply it with `kubectl apply -f searxng-secret.local.yaml`. The committed
`searxng-secret.example.yaml` is a placeholder only; never apply it unchanged.

## Operations

```sh
kubectl apply -k .
kubectl rollout status deployment/searxng --timeout=180s
kubectl get pods,svc,endpoints -l app=searxng -o wide
```

Images are pinned to immutable digests in the private registry. The SearXNG
container requires outbound internet for its metasearch engines; only this
workload is placed on the designated egress worker. Valkey remains internal.
