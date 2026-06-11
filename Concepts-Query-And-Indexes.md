# Concepts: Query And Indexes

Cefas DB has three query layers:

1. Primary-key and range access.
2. Built-in secondary and spatial indexes.
3. Plugin-backed candidate generation, distance operators, estimators, and top-k ranking.

## Primary access

Primary access is the cheapest path. `GetItem` resolves one key. `Query` can read a partition and optionally filter within it. Data modeling should start here: choose a partition key and sort key that make the most common read path direct.

## Built-in indexes

Global secondary indexes and local secondary indexes persist pointers alongside primary writes. They are part of the same write batch as the item mutation, so an acknowledged write and its built-in index entries move together.

Spatial indexes support geohash and Z-order access patterns for location-aware data. They narrow a search to cells or ranges before exact filtering.

## Plugin-backed indexes

Plugin-backed indexes are descriptors that route candidate generation to a registered plugin. Examples:

- `trigram` for fuzzy text candidate sets.
- `minhash` for set similarity.
- `simhash` for near duplicate detection.
- `vectorlsh` for approximate nearest neighbors.
- `geohash` for spatial candidates.
- `bloom`, `cbloom`, and `cuckoo` for membership tests.

The query planner can combine candidate generation with exact distance evaluation.

## Distance operators

Distance operators return a scalar where smaller is closer. That convention makes predicates consistent:

```sql
levenshtein(name, 'habibs') <= 2
cosine(embedding, :query) <= 0.25
haversine(loc, :center) <= 1500
```

Distance operators are plugins. They do not own storage. They evaluate typed values and can be paired with an index plugin that narrows the candidate set.

## Top-k

Top-k search ranks candidates by a distance expression:

```sh
cefas top-k \
  --table Documents \
  --by "cosine(embedding, :query)" \
  --k 20 \
  --query '{"L":[{"N":"0.1"},{"N":"0.2"}]}'
```

The best top-k plans use an index plugin to avoid scanning the full table, then apply the exact distance operator to rank survivors.

## Explain

`explain` prints the plan tree:

```sh
cefas explain --table Merchants --where "levenshtein(name, 'habibs') <= 2"
```

Use explain before adding an index, after adding an index, and after rebuilding an index. It is the fastest way to verify whether the planner can use the path you expect.
