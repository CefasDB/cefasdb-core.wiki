# Get Started: Overview

This section is for readers who want cefas running before they study internals. By the end of the section you can start a single node, create a table, write an item, query it, run the server in Docker, run a small replicated topology with Docker Compose, and understand how the Helm chart maps those same concepts onto Kubernetes.

cefas ships as two Go binaries:

- `cefas-server`, the database process.
- `cefas`, the CLI that talks to the server over gRPC and exposes DynamoDB-like commands plus plugin operations.

The topology changes how cefas is operated, not how the data model works. A local process, a Docker container, a three-node Compose cluster, and a Kubernetes StatefulSet all expose the same table, item, query, plugin, backup, and cluster concepts.

## What you will know after this section

You will know how to build from source. The repository uses Go 1.25 and keeps the server under `cmd/cefas-server` and the CLI under `cmd/cefas-cli`. The fastest developer build is:

```sh
go build -o cefas-server ./cmd/cefas-server
go build -o cefas ./cmd/cefas-cli
```

You will know which ports matter. The HTTP API defaults to `:8080`. The gRPC API is enabled with `-grpc`, commonly `:9090`. Raft is enabled with `-raft-bind`, and multi-raft deployments use a shared mux listener with `-mux`. Metrics are served on the HTTP listener unless disabled.

You will know the first table workflow. A table has a partition key and an optional sort key. Items are DynamoDB-style attribute maps. The CLI mirrors the AWS DynamoDB shape for common commands, so the mental model carries over from `aws dynamodb` scripts.

You will know where data lives. In single-node mode cefas stores table metadata, items, secondary indexes, TTL state, backups, and raft state under the configured data directory. Docker and Kubernetes deployments must mount that directory on persistent storage if data should survive process or node restarts.

You will know which deployment mode fits the current task. Local binary is best for development. Single Docker is best for demos and local integration. Docker Compose is the smallest useful replicated lab. Kubernetes is the production-oriented path when you need managed restarts, persistent volumes, service discovery, and operational policy.

## Reading order

Read [Run Locally](Get-Started-Run-Locally) first. It introduces the data model and CLI without Docker or raft.

Read [Run In Docker](Get-Started-Run-In-Docker) next if you need a container image. It focuses on volume mounts and server flags.

Read [Run With Docker Compose](Get-Started-Run-With-Docker-Compose) when you want raft behavior and leader failover on a laptop.

Read [Run In Kubernetes](Get-Started-Run-In-Kubernetes) when you need the Helm chart and production-shaped configuration.

## Prerequisites

For local development you need a Unix-like shell, Go 1.25 or newer, and optionally `jq` for readable JSON examples.

For Docker you need a working Docker daemon.

For Docker Compose you need Docker Compose v2 and enough disk for multiple data directories.

For Kubernetes you need `kubectl`, Helm 3, and a cluster that can provision persistent volumes.
