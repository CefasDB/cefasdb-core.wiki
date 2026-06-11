# Get Started: Run In Kubernetes

The Kubernetes path packages Cefas DB as a StatefulSet-oriented deployment with stable identity and persistent storage. Use it when you want Cefas DB managed by the same control plane that manages the services using it.

## Chart location

The Helm chart lives under:

```text
deploy/helm/cefas/
```

Important files:

| File | Purpose |
| --- | --- |
| `Chart.yaml` | Chart metadata. |
| `values.yaml` | Default values for image, ports, storage, raft, and config. |
| `templates/statefulset.yaml` | Server pods, volumes, and command flags. |
| `templates/service.yaml` | Network identity for clients and peers. |
| `templates/configmap.yaml` | Runtime configuration. |

## Install

From the repository root:

```sh
helm upgrade --install cefas ./deploy/helm/cefas \
  --namespace cefas \
  --create-namespace
```

For a local cluster such as `kind` or `minikube`, make sure a default StorageClass exists. For production, set storage class, requested size, resource limits, and image tag explicitly in a values file.

## Connect

Port-forward the gRPC service for a quick test:

```sh
kubectl -n cefas port-forward svc/cefas 9090:9090
cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

In a real deployment, services inside the cluster should connect through the Kubernetes Service DNS name instead of port-forwarding.

## Storage

Kubernetes must provide persistent volumes for the data directory. Treat the volume as the durable database state for the pod. If a pod is rescheduled with its PVC intact, Cefas DB can reopen the local Pebble store and raft state.

## Operational checklist

- Pin the image tag. Do not run production on `latest`.
- Set resource requests and limits based on workload.
- Use persistent volumes with enough IOPS for write-heavy workloads.
- Configure identity and TLS before exposing the gRPC listener beyond a trusted network.
- Scrape metrics from the HTTP listener.
- Test backup and restore before storing production data.

## Where to go next

Read [Deployment Modes](Concepts-Deployment-Modes) for topology tradeoffs and [Operations Overview](Operations-Overview) for production runbooks.
