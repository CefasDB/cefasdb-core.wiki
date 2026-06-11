# Concepts: Storage And Replication

Cefas DB uses Pebble as its embedded storage engine. Pebble is an LSM-tree, so write-heavy workloads are committed as ordered key-value batches and compacted in the background.

## Namespaces

The storage layer uses prefixes to separate logical data:

| Prefix | Contents |
| --- | --- |
| `cefas/catalog/<table>` | Table descriptor JSON. |
| `cefas/data/<table>/...` | Primary item records. |
| `cefas/gsi/<table>/<index>/...` | Global secondary index pointers. |
| `cefas/lsi/<table>/<index>/...` | Local secondary index pointers. |
| `cefas/spatial/<table>/<index>/...` | Geohash and Z-order index pointers. |
| `cefas/ttl/<table>/<ttlAttr>/...` | TTL bucket entries. |
| `cefas/admin/backups/<name>` | Backup metadata. |

Plugin-backed indexes own their internal format. Built-in v1 plugins mostly keep state in memory, with persistence seams documented in the plugin pages.

## Write batches

A write batch groups all changes for one operation. For a `PutItem`, the batch can contain:

- Primary item write.
- GSI pointer updates.
- LSI pointer updates.
- Spatial pointer updates.
- TTL bucket updates.
- Backup or stream metadata as needed.

The batch is the atomic unit. Either every key in the batch becomes visible or none of them do.

## Group commit

Single-node mode commits through the storage layer's group-commit path. Group commit amortizes sync and write overhead across concurrent producers. For latency-sensitive workloads, fsync behavior is configurable.

## Raft replication

When raft is attached, the storage write batch is replicated before it is applied. A majority of voters must agree on the log entry. The FSM then applies the batch to Pebble.

This changes durability and availability. A single-node write is durable to one disk. A raft write is durable to the majority of raft members.

## Multi-shard mode

Multi-shard mode partitions tables by key hash. Each shard can have its own raft group. This keeps per-shard ordering and replication while allowing more parallelism across partitions.

The important operational detail is that data placement follows the partition key. If the partition key is skewed, shard load is skewed.

## Backups and restore

Backups use Pebble checkpoint semantics and Cefas DB metadata to create named recovery points. Restore reads the backup and writes a new target table, preserving the source data without overwriting the original table by default.
