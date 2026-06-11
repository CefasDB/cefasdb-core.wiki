# Cefas DB

Cefas DB is a high-performance NoSQL key-value and document database written in Go. It is designed for predictable millisecond-class access, horizontal scale, and a small operational footprint while giving teams direct control over deployment, storage, replication, and extensions.

The engine combines primary-key access, typed document attributes, SQL and PartiQL-style querying, geospatial indexes, similarity search, plugin-backed indexes, raft replication, backup and restore, and a CLI built around table, item, query, plugin, and cluster operations.

The project is intentionally split into a small core and a broad plugin surface. The core owns tables, items, conditional writes, TTL, streams, secondary index lifecycle, query planning, storage, replication, and API transport. Plugins own specialized search and ads-workflow behavior: bloom filters, trigram text search, vector LSH, geohash, HyperLogLog, Count-Min Sketch, distance operators, deduplication, frequency caps, and privacy-aware aggregation.

## Read by section

The wiki is organized into five sections. Each section starts with an overview page and then moves into focused pages that can be read independently.

The [Get Started](Get-Started-Overview) section shows how to build and run Cefas DB locally, in Docker, with Docker Compose, and on Kubernetes. Start there if you want a server process running before reading internals.

The [Concepts and Architecture](Concepts-Overview) section explains the data model, storage layout, query planner, indexing model, replication path, deployment modes, and security model. Read it before deciding how Cefas DB should fit into an application or platform.

The [Plugins](Plugins-Overview) section documents the plugin boundary and every built-in plugin family. It covers how to write a plugin, how the import graph is enforced, how index plugins are configured, and how audience workflows are composed.

The [Interfaces](Interfaces-Overview) section covers the CLI, SQL and PartiQL surface, HTTP and gRPC APIs, and the Go client package. Read it when integrating Cefas DB from another process.

The [Operations](Operations-Overview) section covers configuration, backup and restore, observability, benchmark results, security, privacy, and production runbooks.

## Quick paths

| Intent | Start here |
| --- | --- |
| I want to run Cefas DB on my laptop | [Run Locally](Get-Started-Run-Locally) |
| I want a one-container server | [Run In Docker](Get-Started-Run-In-Docker) |
| I want a local multi-node cluster | [Run With Docker Compose](Get-Started-Run-With-Docker-Compose) |
| I want Kubernetes manifests | [Run In Kubernetes](Get-Started-Run-In-Kubernetes) |
| I want the architecture in one pass | [Architecture Overview](Concepts-Architecture-Overview) |
| I want to model data | [Data Model](Concepts-Data-Model) |
| I want query and index behavior | [Query And Indexes](Concepts-Query-And-Indexes) |
| I want to author a plugin | [Plugin Authoring](Plugins-Authoring) |
| I want CLI commands | [CLI](Interfaces-CLI) |
| I want backup and restore | [Backup And Restore](Operations-Backup-And-Restore) |
| I want benchmark evidence | [Benchmark Results](Operations-Benchmark-Results) |
| I want ads audience privacy details | [Security And Privacy](Operations-Security-And-Privacy) |

## Source code and issues

The source code lives at [github.com/osvaldoandrade/cefas](https://github.com/osvaldoandrade/cefas). Issues and pull requests are tracked there. The repository intentionally does not keep long-form documentation in `docs/`; the GitHub Wiki is the canonical documentation surface.
