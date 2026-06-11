# Interfaces: HTTP And gRPC

Cefas DB exposes both HTTP/JSON and gRPC. HTTP is useful for simple clients and diagnostics. gRPC is the main typed API and the transport used by the CLI and Go client.

## HTTP

The HTTP listener is configured with `-http`, defaulting to `:8080`.

Common local pattern:

```sh
cefas-server -data ./cefas-data -http :8080 -grpc :9090
```

Example table creation over HTTP:

```sh
curl -X POST localhost:8080/v1/tables \
  -d '{"name":"events","keySchema":{"pk":"user_id","sk":"ts"}}'
```

Example write:

```sh
curl -X POST localhost:8080/v1/PutItem \
  -d '{"table":"events","item":{"user_id":{"S":"alice"},"ts":{"N":"100"},"event":{"S":"login"}}}'
```

## gRPC

The gRPC listener is enabled with `-grpc`.

The protobuf definition lives at:

```text
pkg/api/proto/cefas.proto
```

The Go client wraps generated gRPC calls under:

```text
pkg/client
```

## TLS and auth

For development, clients commonly use plaintext:

```sh
cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

For production, configure TLS and bearer-token authentication. Use `--ca`, `--token`, or `--token-file` from the CLI as needed.

## Streaming

Some operations can stream result rows. The CLI can buffer streams into a single response with `--no-stream` when scripts need one JSON value instead of a stream.
