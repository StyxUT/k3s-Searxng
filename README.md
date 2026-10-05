# SearXNG

SearXNG runs in the `default` namespace on `k3s-worker-02`, the approved
internet-egress worker. It uses the existing `synology-k8s-pv02` claim for
`/etc/searxng` and Valkey data at `/data`. Back up the corresponding
`searxng/etc/searxng` and `searxng/redis/data` subdirectories.

## Access

- Direct HTTP: `http://k3s-worker-02.home:30689`
- Configured base URL: `https://searxng.styxut.net`
- Internal Valkey: `searxng-redis.default.svc:6379` (ClusterIP only)

The NodePort is the direct backend/fallback for HTTPS proxying. Verify the
HAProxy backend target separately if the hostname is already configured.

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
