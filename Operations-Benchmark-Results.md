# Operations: Benchmark Results

This page records reproducible local benchmark results for Cefas DB. The goal is to separate functional smoke tests from sustained load evidence and to make every result traceable to a command, deployment mode, and workload shape.

## Test environment

The results below were captured on June 10, 2026 on a local development machine running Docker Desktop. The cluster tests used three Cefas DB server containers in raft mode, each with its own persistent Docker volume.

Original container VM snapshot:

```text
Architecture: arm64
CPUs: 16
Memory: 7.653 GiB
Deployment: Docker Compose, 3 raft voters
Client path: local gRPC over localhost port mappings
```

The storage-profile comparison below also includes a later run on the same machine after Docker Desktop memory was raised to about 63.42 GiB.

These numbers are local benchmark results, not a hosted-service SLA. They are useful for validating the engine path, raft replication path, client behavior, and the shape of tail latency under controlled local pressure.

## Load tester

The benchmark client uses the Go gRPC client directly. It supports:

- Leader discovery across multiple gRPC endpoints.
- Batched writes through `BatchWriteItem`.
- Point reads through `GetItem`.
- Fixed-volume runs.
- Duration-based runs.
- Optional target rates for soak tests.
- Latency sampling for long-running workloads.
- JSON summary output.

The main flags used by these tests were:

```text
-addrs localhost:9191,localhost:9192,localhost:9193
-batch-size <items-per-write-rpc>
-workers <write-workers>
-read-workers <read-workers>
-payload-bytes <payload-size>
-write-duration <duration>
-read-duration <duration>
-write-rate <items-per-second>
-read-rate <reads-per-second>
-json-output <path>
```

## Single-node direct gRPC baseline

The first direct gRPC test was run against a single local Cefas DB server. It used one table, 1,000,000 writes, 200,000 point reads, batch writes of 500 items, 64 write workers, and 64 read workers.

Result:

```text
write units:      1,000,000
write RPCs:       2,000
write elapsed:    4.93s
write throughput: 202,830 items/s
write errors:     0
write p50:        114.974ms
write p95:        405.899ms
write p99:        459.007ms

read units:       200,000
read elapsed:     2.026s
read throughput:  98,709 reads/s
read errors:      0
read p50:         611us
read p95:         1.044ms
read p99:         1.285ms
read found:       200,000/200,000
```

Conclusion: the direct gRPC path removes the CLI subprocess overhead and exposes a much stronger engine baseline. Reads were especially strong, with sub-millisecond p50 and low millisecond p99 in the baseline run.

## Three-node raft cluster bulk run

The three-node raft cluster test used Docker Compose with three raft voters. The load tester discovered the current leader and wrote through that node. The workload used 2,000,000 writes, 500,000 point reads, batch writes of 500 items, 64 write workers, 64 read workers, and a 256-byte payload attribute.

Result:

```text
write units:      2,000,000
write RPCs:       4,000
write elapsed:    21.55s
write throughput: 92,809 items/s
write errors:     0
write p50:        270.691ms
write p95:        705.782ms
write p99:        1.175971s

read units:       500,000
read elapsed:     7.822s
read throughput:  63,919 reads/s
read errors:      0
read p50:         907us
read p95:         1.513ms
read p99:         3.385ms
read found:       500,000/500,000
```

Follower read validation:

```text
n1 follower read throughput: 52,857 reads/s, found 100,000/100,000
n3 follower read throughput: 53,995 reads/s, found 100,000/100,000
```

Conclusion: with raft replication enabled, Cefas DB sustained a high write rate and still served low-latency point reads. The write p99 reflects batch RPC latency, not per-item latency; each write RPC in this run carried 500 items.

## Failover validation

The current leader was stopped, the remaining nodes elected a new leader, and the client then ran a smaller write/read workload against the surviving cluster.

Result:

```text
new leader:       n3
write units:      100,000
write elapsed:    412ms
write throughput: 242,772 items/s
write errors:     0
write p50:        29.483ms
write p95:        50.120ms
write p99:        52.528ms

read units:       10,000
read throughput:  48,242 reads/s
read errors:      0
read p50:         619us
read p95:         1.042ms
read p99:         1.335ms
read found:       10,000/10,000
```

Conclusion: the cluster accepted writes after leader loss and preserved read correctness for the tested keyspace.

## Controlled soak test

The controlled soak test ran for ten minutes total: five minutes of writes followed by five minutes of reads. It intentionally used target rates rather than maximum pressure so the run could verify sustained stability without turning the test into only disk saturation.

Workload:

```text
cluster:             3 raft voters
table:               ClusterSoak5m_20260610
write duration:      5m
read duration:       5m
write target rate:   10,000 items/s
read target rate:    20,000 reads/s
batch size:          250
write workers:       32
read workers:        64
payload bytes:       64
latency sample rate: 1 sample per 20 RPCs
```

Write result:

```text
write units:      3,000,000
write RPCs:       12,000
write elapsed:    300.001s
write throughput: 9,999.96 items/s
write errors:     0
write p50:        6.811ms
write p95:        10.687ms
write p99:        13.920ms
write max:        25.694ms
```

Read result:

```text
read units:       6,000,000
read RPCs:        6,000,000
read elapsed:     300.026s
read throughput:  19,998.26 reads/s
read errors:      0
read found:       6,000,000/6,000,000
read p50:         270us
read p95:         453us
read p99:         665us
read max:         6.807ms
```

Post-soak validation:

```text
read units:       10,000
read throughput:  9,991 reads/s
read errors:      0
read found:       10,000/10,000
read p50:         206us
read p95:         337us
read p99:         1.828ms
```

The JSON report for this run was written locally as:

```text
/tmp/cefas-bench/soak_5m_20260610.json
```

Conclusion: the controlled soak passed cleanly. Cefas DB sustained the target write and read rates for the full duration, returned every sampled key, and kept read tail latency below 1 ms p99 during the read phase.

## Storage profile comparison

The storage profile tests were run after adding explicit Pebble tuning profiles, LSM backpressure, raft/data store separation, admin compaction, and load-test scripts. The workload used a three-node raft cluster, 64 write workers, 64 read workers, 500-item write batches, and a 256-byte payload attribute.

The two practical scenarios are:

| Scenario | Docker memory | Profile | Outcome |
| --- | ---: | --- | --- |
| Portable local default | 7.653 GiB | `balanced` | Completed full bulk and 30-minute soak. |
| Performance workstation | 63.42 GiB | `write-heavy` | Completed full bulk and 30-minute soak with better write latency. |

The failed case was also useful: with only 7.653 GiB available to Docker, `write-heavy` completed the bulk phase but the third raft node was OOM-killed during snapshot pressure in the soak phase. The error was environmental memory pressure, not a data correctness failure; the bulk phase had zero write/read errors and found all 500,000 keys.

### Balanced profile on Docker Desktop memory defaults

Command shape:

```sh
STORAGE_PROFILE=balanced \
PROJECT=cefas-loadtest-balanced-013 \
RESET_CLUSTER=1 \
RESULT_DIR=/tmp/cefas-bench/load-balanced-0.1.3-20260610T164320Z \
scripts/bench_cluster.sh
```

Bulk result:

```text
write units:      2,000,000
write elapsed:    9.528s
write throughput: 209,900 items/s
write errors:     0
write p50:        146.717ms
write p95:        207.670ms
write p99:        258.980ms

read units:       500,000
read elapsed:     7.627s
read throughput:  65,559 reads/s
read errors:      0
read p50:         934us
read p95:         1.482ms
read p99:         1.968ms
read found:       500,000/500,000
```

Soak result:

```text
write duration:   15m
write units:      13,500,000
write throughput: 14,999.97 items/s
write errors:     0
write p50:        17.125ms
write p95:        27.144ms
write p99:        41.636ms

read duration:    15m
read units:       18,000,000
read throughput:  19,996.97 reads/s
read errors:      0
read p50:         287us
read p95:         702us
read p99:         2.160ms
read found:       18,000,000/18,000,000
```

Final memory snapshot:

```text
n1:     528.9 MiB
n2:     1.621 GiB
n3:     1.141 GiB
leader: n2
```

Conclusion: `balanced` is the right portable default. It completed the sustained benchmark under the local Docker memory budget and kept read latency low.

### Write-heavy profile with a 64 GiB Docker VM

Command shape:

```sh
STORAGE_PROFILE=write-heavy \
PROJECT=cefas-loadtest-writeheavy-64g \
RESET_CLUSTER=1 \
RESULT_DIR=/tmp/cefas-bench/load-writeheavy-64g-0.1.3-20260610T180514Z \
scripts/bench_cluster.sh
```

Bulk result:

```text
write units:      2,000,000
write elapsed:    8.739s
write throughput: 228,855 items/s
write errors:     0
write p50:        134.849ms
write p95:        189.938ms
write p99:        231.759ms

read units:       500,000
read elapsed:     7.442s
read throughput:  67,183 reads/s
read errors:      0
read p50:         925us
read p95:         1.417ms
read p99:         1.731ms
read found:       500,000/500,000
```

Soak result:

```text
write duration:   15m
write units:      13,500,000
write throughput: 14,999.97 items/s
write errors:     0
write p50:        15.480ms
write p95:        20.760ms
write p99:        38.888ms

read duration:    15m
read units:       17,999,999
read throughput:  19,997.01 reads/s
read errors:      0
read p50:         273us
read p95:         900us
read p99:         1.364ms
read found:       17,999,999/17,999,999
```

Final memory snapshot:

```text
n1:     2.590 GiB
n2:     2.651 GiB
n3:     4.436 GiB
leader: n3
```

Conclusion: `write-heavy` is the faster ingest profile when Docker has enough memory. In this run it improved bulk write throughput and reduced sustained write p95 compared with `balanced`, while keeping all nodes alive.

### Operational choice

Use `balanced` when:

- The cluster must run on default Docker Desktop memory limits.
- The run is a developer smoke, CI-like check, or portable reproduction.
- Stability matters more than maximum ingest throughput.

Use `write-heavy` when:

- Docker or the target host has enough memory for larger Pebble caches and memtables.
- The workload is sustained ingest or benchmark-oriented.
- Resource monitoring is available for memory, compaction, snapshots, and raft health.

## Overall conclusion

The current implementation is no longer just passing smoke tests. It has early evidence of a strong operational database core:

- Direct gRPC single-node writes exceeded 200,000 items/s in a short maximum-pressure run.
- A three-node raft cluster sustained more than 200,000 replicated write items/s in the latest bulk profile runs.
- A controlled raft soak sustained 15,000 writes/s and about 20,000 reads/s for thirty minutes total with zero client-visible errors.
- Point reads remained consistently low-latency in both bulk and soak tests.
- Follower reads returned the expected data after raft replication.
- The cluster accepted new writes after manual leader loss and re-election.

The strongest result is read stability: point reads remained sub-millisecond at p50 and p99 in the controlled soak. The highest-pressure replicated write test also showed strong throughput, but its p99 must be interpreted as batch RPC latency because each write RPC represented hundreds of items.

The next benchmark milestones are:

- One-hour and eight-hour soak runs.
- Mixed read/write workloads running at the same time.
- Runs with `-fsync` enabled.
- Larger payload sizes and larger table cardinality.
- Compaction and snapshot pressure tracking.
- Remote-client tests instead of loopback-only clients.
- Resource charts for CPU, memory, disk writes, and raft replication lag.
