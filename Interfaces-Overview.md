# Interfaces Overview

Cefas DB exposes four main interfaces:

- CLI for operators and scripts.
- HTTP/JSON for simple clients and compatibility.
- gRPC for typed clients and streaming.
- SQL and PartiQL for query-oriented access.

The interfaces are different entry points into the same engine. A table created through the CLI can be queried through HTTP, read through gRPC, and inspected through SQL.

## CLI

The CLI binary is `cefas`. It groups the operational surface into table, item, query, plugin, and cluster commands:

```sh
cefas create-table ...
cefas put-item ...
cefas query ...
cefas execute-statement ...
```

The CLI also exposes Cefas DB-specific operations for plugins, cohorts, top-k, audience selection, backups, and cluster membership.

## HTTP

The HTTP API is useful for curl, simple integrations, and diagnostics. It exposes table, item, and query routes over JSON.

## gRPC

The gRPC API is the primary typed transport. The protobuf definition lives at `pkg/api/proto/cefas.proto`, and generated Go code lives beside it.

## SQL and PartiQL

The SQL layer parses and plans a useful subset of `SELECT`, `INSERT`, `UPDATE`, `DELETE`, conditions, scalar functions, and spatial/similarity predicates. PartiQL-style commands are exposed through `execute-statement`.

## Go client

The Go client package lives under `pkg/client`. It wraps gRPC calls and encodes the typed item model.
