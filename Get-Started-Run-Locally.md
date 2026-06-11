# Get Started: Run Locally

This page starts a single Cefas DB node on a laptop and exercises the table and item lifecycle. It is the best first run because it keeps every moving part visible: one process, one data directory, one HTTP listener, and one gRPC listener.

## Build the binaries

From the repository root:

```sh
go build -o cefas-server ./cmd/cefas-server
go build -o cefas ./cmd/cefas-cli
```

The server binary is `cmd/cefas-server/main.go`. The CLI entry point is `cmd/cefas-cli/main.go`, and the root command is registered in `cmd/cefas-cli/cmd/root.go`.

## Start a single node

```sh
rm -rf ./cefas-data
./cefas-server \
  -data ./cefas-data \
  -http :8080 \
  -grpc :9090
```

The server creates the data directory if it does not exist. HTTP requests go to `localhost:8080`. CLI commands use gRPC, so the examples below point the CLI at `127.0.0.1:9090` and mark the connection plaintext with `--insecure`.

## Create a table

```sh
./cefas --endpoint 127.0.0.1:9090 --insecure create-table \
  --table-name Users \
  --attribute-definitions AttributeName=pk,AttributeType=S \
  --attribute-definitions AttributeName=sk,AttributeType=S \
  --key-schema AttributeName=pk,KeyType=HASH \
  --key-schema AttributeName=sk,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST
```

Cefas DB accepts `--billing-mode` as an ignored compatibility flag for existing command scripts. The engine is self-hosted and does not bill by request.

## Write and read an item

```sh
./cefas --endpoint 127.0.0.1:9090 --insecure put-item \
  --table-name Users \
  --item '{"pk":{"S":"USER#1"},"sk":{"S":"PROFILE"},"name":{"S":"Ova"},"city":{"S":"Santos"}}'

./cefas --endpoint 127.0.0.1:9090 --insecure get-item \
  --table-name Users \
  --key '{"pk":{"S":"USER#1"},"sk":{"S":"PROFILE"}}'
```

The wire shape is a typed attribute map. Strings are `{ "S": "..." }`, numbers are `{ "N": "..." }`, maps are `{ "M": { ... } }`, and lists are `{ "L": [ ... ] }`.

## Query and scan

Use `query` when you know the partition key or have a predicate the planner can route. Use `scan` when you deliberately want to stream the table.

```sh
./cefas --endpoint 127.0.0.1:9090 --insecure query \
  --table-name Users \
  --where "pk = 'USER#1'"

./cefas --endpoint 127.0.0.1:9090 --insecure scan \
  --table-name Users
```

## Stop and restart

Stop the server with `Ctrl-C`, then restart it with the same `-data` path. The table and item still exist because they were persisted under `./cefas-data`.

```sh
./cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

If you delete `./cefas-data`, you reset the local node.

## Next steps

Read [Interfaces CLI](Interfaces-CLI) for the full command list. Read [Data Model](Concepts-Data-Model) before designing a schema. Read [Query And Indexes](Concepts-Query-And-Indexes) before adding secondary, spatial, or plugin-backed indexes.
