# Operations: Configuration

Configuration controls storage paths, HTTP and gRPC listeners, raft, identity, metrics, tracing, and TLS.

## Common server flags

| Flag | Purpose |
| --- | --- |
| `-data` | Pebble data directory. |
| `-http` | HTTP listen address. |
| `-grpc` | gRPC listen address. |
| `-fsync` | Fsync on commit. |
| `-config` | YAML config file. |
| `-metrics-disabled` | Disable metrics endpoint. |
| `-tracing-endpoint` | OTLP/gRPC collector endpoint. |

## Storage profile flags

Storage profiles set Pebble defaults for local cache, memtable, compaction, L0, bytes-per-sync, and WAL bytes-per-sync behavior.

| Flag | Environment | Purpose |
| --- | --- | --- |
| `-storage-profile` | `CEFAS_STORAGE_PROFILE` | Select `default`, `balanced`, or `write-heavy`. |
| `-raft-storage-profile` | `CEFAS_RAFT_STORAGE_PROFILE` | Select the profile for the separate raft log/stable store. |
| `-storage-backpressure` | `CEFAS_STORAGE_BACKPRESSURE_ENABLED` | Enable LSM-metric based write backpressure. |
| `-storage-backpressure-reject-critical` | `CEFAS_STORAGE_BACKPRESSURE_REJECT_CRITICAL` | Reject writes when the storage pressure state is critical. |

The Docker Compose cluster uses `balanced` by default because it is stable under common Docker Desktop memory limits. For performance runs on machines with a larger Docker VM memory allocation, opt into `write-heavy`:

```sh
STORAGE_PROFILE=write-heavy \
docker compose -p cefas-cluster -f deploy/docker-compose.cluster.yml up --build -d
```

Use `balanced` for portable local development and repeatable CI-like checks. Use `write-heavy` for sustained ingest benchmarks when the host has enough memory for larger Pebble caches and memtables.

## Raft flags

| Flag | Purpose |
| --- | --- |
| `-raft-bind` | Raft TCP bind address. |
| `-raft-id` | Stable raft server ID. |
| `-raft-path` | Raft state path. |
| `-raft-bootstrap` | Bootstrap a new cluster. |
| `-raft-peers` | Comma-separated `id=addr` peers. |
| `-raft-http-peers` | Comma-separated peer HTTP URLs. |

## Multi-raft flags

| Flag | Purpose |
| --- | --- |
| `-shards` | Number of shards. |
| `-mux` | Shared mux transport address. |

## Identity flags

| Flag | Purpose |
| --- | --- |
| `-identity-jwks-url` | JWKS endpoint. |
| `-identity-issuer` | Expected issuer. |
| `-identity-audience` | Expected audience. |
| `-identity-clock-skew` | Allowed clock skew. |

## TLS flags

| Flag | Purpose |
| --- | --- |
| `-tls-cert` | gRPC TLS certificate. |
| `-tls-key` | gRPC TLS private key. |
| `-mtls-ca` | Client CA bundle for mTLS. |

## Config advice

Keep local commands explicit. Keep production config declarative. Avoid relying on implicit defaults for data paths, identity, TLS, and raft membership.
