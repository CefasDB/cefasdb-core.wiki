# Operations: Observability

Cefas DB exposes logs, metrics, and tracing hooks. Use them together: logs explain what happened, metrics show whether it is still happening, and traces show where time was spent.

## Logs

The server logs startup configuration, listener setup, storage errors, raft events, and request-level failures. In containers, collect stdout and stderr with the platform log collector.

## Metrics

Metrics are served on the HTTP listener unless disabled. Prometheus configuration examples live under:

```text
deploy/prometheus/
```

Grafana dashboard examples live under:

```text
deploy/grafana/
```

Track at least:

- Request rate.
- Request latency.
- Error rate.
- Storage write latency.
- Storage read latency.
- Raft leader and replication health.
- Backup and restore outcomes.
- Process memory and file descriptors.

## Tracing

Tracing is configured with an OTLP/gRPC endpoint. Use it when request latency must be broken down across API handlers, storage, raft, and plugin behavior.

## Debug workflow

1. Identify the failing operation.
2. Check logs for direct errors.
3. Check metrics for saturation or spikes.
4. Use tracing to isolate slow layers.
5. Use `cefas explain` for query-specific issues.
6. Use `cefas cluster status` for raft or membership issues.
