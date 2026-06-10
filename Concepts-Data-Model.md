# Concepts: Data Model

cefas models operational data as tables containing DynamoDB-style items. Each table has a key schema, optional indexes, optional TTL configuration, and optional plugin-backed descriptors.

## Tables

A table descriptor includes:

- Table name.
- Partition key name.
- Optional sort key name.
- Global secondary index descriptors.
- Local secondary index descriptors.
- Spatial index descriptors.
- TTL configuration.
- Plugin-backed index descriptors.

The table descriptor is persisted in the catalog. API handlers load the descriptor before validating keys, conditions, index routing, or TTL behavior.

## Items

An item is a map from attribute name to typed value. The supported attribute family follows DynamoDB conventions:

| Type | Meaning |
| --- | --- |
| `S` | String |
| `N` | Number encoded as a string |
| `B` | Binary |
| `BOOL` | Boolean |
| `NULL` | Null marker |
| `SS`, `NS`, `BS` | String, number, and binary sets |
| `L` | List |
| `M` | Map |

The CLI accepts JSON in this shape. The Go SDK uses generated protobuf types and helper codecs.

## Primary key

Every table has a partition key. A table may also have a sort key. The pair identifies a single item.

Good partition keys distribute writes across the keyspace and support the most common lookup path. Good sort keys encode range semantics: timestamp, version, event ID, account-local sequence, or another ordered value.

## Conditional writes

Conditional writes evaluate a predicate against the existing item before applying a mutation. They are used for optimistic concurrency, insert-if-absent, compare-and-set, and safe deletes.

Examples:

```sql
attribute_not_exists(pk)
version = :expected
status IN ('pending', 'active')
```

The condition evaluator lives under `pkg/core/condition` and the storage layer applies it before committing the batch.

## TTL

TTL lets a table nominate an attribute containing an expiration timestamp. The engine indexes TTL buckets and a reaper can remove expired items without scanning the full table. TTL is not a hard real-time deadline; it is a cleanup contract.

Use TTL for session records, temporary campaign state, dedup windows, and short-lived operational records.

## Streams

The stream abstraction under `pkg/core/stream` represents change events. It is the seam for change-data-capture behavior and for plugin/index hooks that need to observe mutations.

## Backups

Backups are named checkpoints. They can cover one or more tables and are tracked under the admin backup namespace. Restore can recreate a table from a backup into a target table name.
