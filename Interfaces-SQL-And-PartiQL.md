# Interfaces: SQL And PartiQL

cefas includes a SQL parser, planner, and executor for operational queries. It is not intended to be a full relational database. It is a pragmatic query surface over the item model and index system.

## Supported statement families

- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`
- `RETURNING` on supported mutations
- PartiQL-style execution through `execute-statement`

## Predicates

Predicates can include key conditions, scalar comparisons, boolean composition, and supported functions.

Examples:

```sql
SELECT * FROM Users WHERE pk = 'USER#1'
SELECT * FROM Merchants WHERE levenshtein(name, 'habibs') <= 2
SELECT * FROM Stores WHERE haversine(loc, :center) <= 1500
```

## Update expressions

The DynamoDB-style update path can be translated into cefas SQL update behavior. This keeps compatibility with scripts that already speak AWS-style update expressions while letting the engine use one mutation path internally.

## Parameters

Parameters are represented as DynamoDB-style attribute values:

```sh
cefas execute-statement \
  --statement "SELECT * FROM Stores WHERE haversine(loc, :center) <= :radius" \
  --parameters '[{":center":{"M":{"lat":{"N":"-23.55"},"lon":{"N":"-46.63"}}}}, {":radius":{"N":"1500"}}]'
```

## Planner behavior

The planner tries to push work to the cheapest available source:

- Primary key lookup.
- Sort-key range.
- Built-in secondary index.
- Spatial index.
- Plugin candidate set.
- Table scan when no better path exists.

Use `cefas explain` to inspect the plan before assuming an index is active.
