# Get Started: Run In Docker

The Docker path runs the same `cefas-server` binary inside a minimal image. Use it when you want a disposable integration target or when a service needs a local database dependency without building Go locally.

## Build the image

The repository keeps its Dockerfile at `deploy/Dockerfile`.

```sh
docker build -f deploy/Dockerfile -t cefas:local .
```

The build stage compiles `./cmd/cefas-server`. The runtime image runs as a non-root user and exposes HTTP and gRPC ports.

## Start a container

```sh
docker volume create cefas-data

docker run --rm --name cefas \
  -p 8080:8080 \
  -p 9090:9090 \
  -v cefas-data:/var/lib/cefas \
  cefas:local \
  -data /var/lib/cefas \
  -http :8080 \
  -grpc :9090
```

The important part is the volume mount. Without it, data is removed with the container.

## Connect with the CLI

From the host:

```sh
cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

If the CLI is not installed globally, build it from source:

```sh
go build -o cefas ./cmd/cefas-cli
./cefas --endpoint 127.0.0.1:9090 --insecure list-tables
```

## Health and logs

The server logs to stdout and stderr. In Docker, read them with:

```sh
docker logs -f cefas
```

Metrics are exposed on the HTTP listener unless disabled. If Prometheus is scraping the container directly, scrape the mapped HTTP port.

## When to use this mode

Single-container Docker is suitable for demos, local development, integration tests, and small non-critical environments. It is not high availability. If the machine or volume is lost, the data is lost. For replication behavior, read [Run With Docker Compose](Get-Started-Run-With-Docker-Compose).
