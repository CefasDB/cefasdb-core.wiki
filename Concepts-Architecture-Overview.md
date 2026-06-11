# Concepts: Architecture Overview

Cefas DB is structured as a set of narrow layers. The transport layer accepts requests. The catalog describes tables. The storage layer commits items and indexes. The query planner chooses operators. The plugin registry supplies specialized behavior. Raft and multi-raft wrap the write path when replication is enabled.

```mermaid
flowchart LR
  subgraph Clients
    CLI[cefas CLI]
    SDK[Go client]
    HTTP[HTTP clients]
  end

  subgraph Server[cefas-server]
    API[pkg/api gRPC and HTTP]
    Catalog[internal/catalog]
    Storage[internal/storage Pebble]
    Planner[pkg/core/query]
    Registry[pkg/plugin registry]
    Raft[internal/raft]
    Cluster[internal/cluster]
    Metrics[internal/metrics]
    Tracing[internal/tracing]
  end

  subgraph Plugins
    Index[Index plugins]
    Distance[Distance plugins]
    Estimator[Estimator plugins]
    Audience[Audience plugin]
  end

  CLI --> SDK --> API
  HTTP --> API
  API --> Catalog
  API --> Storage
  API --> Planner
  API --> Registry
  Storage --> Raft
  Storage --> Cluster
  Planner --> Registry
  Registry --> Index
  Registry --> Distance
  Registry --> Estimator
  Registry --> Audience
  API --> Metrics
  API --> Tracing
```

## Write lifecycle

```mermaid
sequenceDiagram
  participant Client
  participant API as gRPC/HTTP handler
  participant Catalog
  participant Storage
  participant Raft
  participant Plugins

  Client->>API: PutItem / UpdateItem / DeleteItem
  API->>Catalog: load table descriptor
  API->>Storage: validate key, condition, and mutation
  Storage->>Raft: replicate batch when raft is attached
  Raft-->>Storage: majority-applied batch
  Storage->>Plugins: update index hooks
  API-->>Client: response
```

The important invariant is that the table mutation and built-in index mutation are part of the same storage batch. A committed write cannot update the primary record without updating the built-in indexes that describe it.

## Read lifecycle

```mermaid
sequenceDiagram
  participant Client
  participant API
  participant Planner
  participant Registry
  participant Index
  participant Storage

  Client->>API: Query / Scan / ExecuteStatement / TopK
  API->>Planner: parse and plan predicate
  Planner->>Registry: resolve plugin operators
  Planner->>Index: candidate set when available
  Planner->>Storage: primary or index-backed reads
  API-->>Client: rows or streamed items
```

Reads prefer the cheapest available route. A primary-key lookup is direct. A partition query is range-oriented. A secondary index query follows pointers. A plugin-backed query can ask a plugin for candidates before applying exact filters.

## Why the layers are separate

The storage engine should not know how Levenshtein distance works. The audience plugin should not know how Pebble encodes primary keys. The HTTP API should not know the in-memory representation of a trigram index. That separation is the point of `pkg/core` and `pkg/plugin`.

Import-graph tests enforce the boundary. If plugin code imports engine internals, tests fail. If core code imports concrete plugins, tests fail. This makes it possible to add search and audience behavior without turning the database kernel into a pile of feature-specific branches.
