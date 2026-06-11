# Concepts Overview

Cefas DB is a high-performance NoSQL key-value and document database server. It accepts table, item, query, plugin, backup, and cluster operations over HTTP and gRPC; persists them in an embedded Pebble LSM tree; optionally replicates writes through raft; and exposes specialized query behavior through a plugin registry.

The simplest useful sentence is this: Cefas DB stores typed document items in partition-keyed tables, adds SQL and PartiQL query surfaces, and lets plugins supply indexes, distance functions, estimators, and audience workflows without coupling those plugins to engine internals.

## What this section covers

[Architecture Overview](Concepts-Architecture-Overview) shows the full request path: CLI or SDK, gRPC handler, catalog, storage, planner, plugin registry, raft, metrics, and tracing.

[Data Model](Concepts-Data-Model) explains tables, partition keys, sort keys, attribute maps, conditions, TTL, backups, and streams.

[Storage And Replication](Concepts-Storage-And-Replication) explains how Pebble stores catalog and item keys, how write batches are committed, how raft wraps writes, and how multi-shard deployments distribute ownership.

[Query And Indexes](Concepts-Query-And-Indexes) explains built-in secondary indexes, spatial indexes, plugin-backed indexes, distance operators, candidate sets, top-k search, explain plans, and query planning.

[Deployment Modes](Concepts-Deployment-Modes) compares local, Docker, Compose, raft, multi-raft, and Kubernetes topologies.

[Authentication And Authorization](Concepts-Authentication-And-Authorization) covers bearer-token validation, identity provider configuration, and per-operation scopes.

## What Cefas DB is not

Cefas DB is not a broker. It does not model topics, consumer groups, or offsets. It is not an analytics warehouse. It is designed for operational workloads where an application needs low-latency primary-key access, conditional mutation, secondary lookup, spatial matching, or similarity search close to the write path.

Cefas DB is also not a plugin marketplace. Built-in plugins compile into the server. The plugin boundary exists to keep specialized logic out of the storage engine, not to load arbitrary untrusted code at runtime.

## The core vocabulary

**Table** means a named collection of items with a key schema.

**Item** means a map of attribute names to typed attribute values.

**Partition key** means the required key component used for identity and distribution.

**Sort key** means the optional second key component used for ordered ranges within a partition.

**Index** means either a built-in GSI/LSI/spatial index or a plugin-backed index descriptor.

**Plugin** means a Go implementation of an index, distance, estimator, or audience interface registered in-process.

**Raft** means the optional consensus layer used to replicate write batches.

**Shard** means a partition of the keyspace owned by a manager and optionally replicated by its own raft group.
