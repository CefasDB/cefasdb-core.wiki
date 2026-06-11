# Operations Overview

Operating Cefas DB means managing data directories, configuration, identity, backups, metrics, logs, traces, raft membership, benchmark evidence, and upgrades. The database is a single binary, but production safety comes from the surrounding discipline.

## Operational baseline

- Pin binary or image versions.
- Use persistent storage for the data directory.
- Enable authentication outside trusted development networks.
- Scrape metrics.
- Keep logs centralized.
- Test backup and restore.
- Test restart and failover behavior.
- Document the active deployment mode.
- Keep benchmark results tied to reproducible commands and deployment shape.

## Data directory

The data directory contains the durable database state. In Docker and Kubernetes it must be mounted on persistent storage. In raft mode, raft state also needs stable storage.

## Config sources

Cefas DB accepts flags, environment variables, and YAML config. The practical order is:

1. Use config files for stable environment-level settings.
2. Use environment variables for deployment-time injection.
3. Use flags for local development and explicit overrides.

## Incident triage

Start with:

```sh
cefas cluster status
cefas list-tables
cefas describe-table --table-name <table>
```

Then check:

- Server logs.
- Metrics endpoint.
- Disk capacity and I/O latency.
- Raft leader and peer health.
- Backup availability.
- Auth errors and token issuer/audience mismatch.

## Related pages

Read [Configuration](Operations-Configuration), [Backup And Restore](Operations-Backup-And-Restore), [Observability](Operations-Observability), [Benchmark Results](Operations-Benchmark-Results), and [Security And Privacy](Operations-Security-And-Privacy).
