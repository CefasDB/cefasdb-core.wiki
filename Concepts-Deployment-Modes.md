# Concepts: Deployment Modes

Cefas DB can run in several topologies. The API is stable across them; the difference is durability, failure behavior, and operational complexity.

## Local binary

Run `cefas-server` directly on a developer machine. This is best for development and debugging because logs, flags, data files, and binaries are all local.

Use this mode when:

- You are learning Cefas DB.
- You are debugging a CLI or SDK workflow.
- You want a disposable local database.

Do not use it when a process or machine failure must be transparent.

## Single Docker container

Docker packages the server and its runtime environment. It is useful for integration tests and demos.

Use this mode when:

- You want repeatable local setup.
- Another service needs Cefas DB as a local dependency.
- You want to test image packaging.

Mount the data directory on a volume if the data should survive container removal.

## Raft cluster

Raft replicates writes across members and acknowledges only after a majority has the entry. This is the first high-availability topology.

Use this mode when:

- One process or host can fail without losing acknowledged writes.
- Operators can provide stable node IDs and network addresses.
- Write latency can include raft coordination.

## Multi-raft sharding

Multi-raft partitions the keyspace across independent raft groups. It is intended for scale-out write throughput and failure-domain isolation.

Use this mode when:

- One raft group is not enough throughput.
- Partition-key distribution is understood.
- Operational automation can manage multiple shard groups.

## Kubernetes

Kubernetes wraps the server in StatefulSets, Services, ConfigMaps, Secrets, and PersistentVolumeClaims.

Use this mode when:

- You already operate workloads on Kubernetes.
- You need managed restarts and declarative config.
- You can provision persistent storage and monitor the pods.

## Choosing a mode

Start with the simplest mode that proves the workload. Move to Docker when packaging matters. Move to raft when availability matters. Move to Kubernetes when operations and scheduling matter. Move to multi-raft when throughput and data placement matter.
