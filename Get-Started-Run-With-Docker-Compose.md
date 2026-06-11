# Get Started: Run With Docker Compose

Docker Compose is the smallest useful way to observe a replicated Cefas DB deployment. It lets you run multiple `cefas-server` processes, persistent volumes, raft listeners, and a client-facing endpoint on a single machine.

## Start from the repository compose file

The repository keeps a single-node observability Compose template at `deploy/docker-compose.yml`.

```sh
docker compose -f deploy/docker-compose.yml up --build
```

For the three-node raft cluster used by local load tests, use `deploy/docker-compose.cluster.yml`:

```sh
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml down -v
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml up --build -d
```

Default host endpoints:

```text
n1 HTTP: localhost:18081  gRPC: localhost:9191
n2 HTTP: localhost:18082  gRPC: localhost:9192
n3 HTTP: localhost:18083  gRPC: localhost:9193
```

The exact service names may change as the chart evolves, but the topology is stable: each node needs its own data directory, HTTP listener, gRPC listener, raft identity, raft bind address, and peer list.

## Storage profiles for Compose

The cluster Compose file supports storage profiles through `STORAGE_PROFILE`.

Use the default `balanced` profile when Docker Desktop has its usual local memory limit, or when the goal is a stable developer cluster:

```sh
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml up --build -d
```

Use `write-heavy` when the Docker VM has enough memory allocated for larger Pebble caches and memtables:

```sh
STORAGE_PROFILE=write-heavy \
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml up --build -d
```

On a local Docker Desktop VM with about 7.65 GiB available, `write-heavy` can run the bulk test but may OOM a follower during raft snapshot pressure. With Docker Desktop increased to about 64 GiB, the same `write-heavy` workload completed the full 30-minute benchmark with all three nodes alive.

Keep `balanced` as the portable default. Treat `write-heavy` as an opt-in performance profile for larger local machines or production-like test hosts.

Host ports can be changed without editing the file:

```sh
CEFAS_NODE1_GRPC_PORT=29491 \
CEFAS_NODE2_GRPC_PORT=29492 \
CEFAS_NODE3_GRPC_PORT=29493 \
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml up --build -d
```

## What Compose demonstrates

Compose demonstrates three production concerns that a single process cannot:

1. **Membership**: every node has a stable raft ID.
2. **Replication**: writes go through raft before they are acknowledged.
3. **Failure behavior**: if the leader exits, a remaining quorum can elect a new leader.

The same storage engine applies underneath raft. Raft changes when a write is acknowledged; it does not change table or item semantics.

## Client behavior

The CLI talks to gRPC. If a node is not leader for a write path, the server can return enough information for the caller or proxy layer to retry against the leader. Reads are served locally unless a future consistency mode requires leader routing.

```sh
cefas --endpoint 127.0.0.1:9090 --insecure cluster status
cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

## Failover exercise

1. Create a table and write an item.
2. Stop the leader container.
3. Wait for a new leader.
4. Read the item from another node.
5. Restart the old leader and verify it catches up.

The point of the exercise is not just uptime. It proves the storage layer applies replicated batches through the raft FSM and that committed writes survive a process failure.

## When to move beyond Compose

Compose is a lab, not an orchestrator. Use it to understand the topology and reproduce bugs. Use Kubernetes or another scheduler when you need node placement, volume lifecycle, service discovery, restart policy, and operational controls.
