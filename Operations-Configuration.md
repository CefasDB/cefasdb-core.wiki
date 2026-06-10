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
