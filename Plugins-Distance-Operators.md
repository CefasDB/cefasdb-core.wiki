# Plugins: Distance Operators

Distance plugins return a scalar where smaller means closer. This lets every operator fit the same predicate shape:

```sql
operator(left, right) <= threshold
```

## Operator table

| Operator | Inputs | Typical use |
| --- | --- | --- |
| `hamming` | Equal-length strings or binary | SimHash post-filtering. |
| `levenshtein` | String vs string | Fuzzy text matching. |
| `damerau` | String vs string | Fuzzy text with adjacent transpositions. |
| `jaro_winkler` | String vs string | Names and short labels. |
| `jaccard` | Sets or shingled strings | Tag or set similarity. |
| `cosine` | Numeric vectors | Embeddings. |
| `euclidean` | Numeric vectors | Spatial or vector distance. |
| `manhattan` | Numeric vectors | L1 vector distance. |
| `haversine` | `{lat, lon}` maps | Earth distance in meters. |

## Query examples

```sh
cefas query \
  --table-name Merchants \
  --where "levenshtein(name, 'habibs') <= 2"
```

```sh
cefas top-k \
  --table Documents \
  --by "cosine(embedding, :query)" \
  --k 20 \
  --query '{"L":[{"N":"0.1"},{"N":"0.2"},{"N":"0.3"}]}'
```

```sh
cefas geo audience \
  --table Stores \
  --center "-23.9608,-46.3336" \
  --radius 1500m
```

## Choosing an operator

Use edit distance for strings where typos matter. Use Jaro-Winkler for names. Use Jaccard for sets. Use cosine for normalized embeddings. Use Haversine for latitude and longitude.

At scale, pair distance operators with an index plugin. A trigram index can narrow candidates before Levenshtein. Vector LSH can narrow candidates before cosine. Geohash can narrow candidates before Haversine.
