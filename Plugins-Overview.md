# Plugins Overview

Cefas DB plugins are in-process Go implementations registered against `plugin.Default`. They provide specialized behavior without coupling that behavior to the storage engine.

## Plugin kinds

| Kind | Used for |
| --- | --- |
| Index | Candidate generation, membership tests, search indexes. |
| Distance | Scalar similarity or distance evaluation. |
| Estimator | Approximate aggregates such as cardinality or frequency. |
| Audience | Composite ads workflows such as geo select, dedup, frequency cap, and privacy aggregation. |

## Why plugins exist

Search and similarity features evolve faster than the database kernel. A geohash selector, a trigram inverted index, and a Count-Min Sketch have different state, configuration, and evaluation behavior. Putting all of that directly into storage would make the core hard to reason about.

The plugin boundary keeps the kernel narrow. Core code defines stable interfaces and data structures. Plugins implement those interfaces.

## Built-in families

Membership and approximate set plugins:

- `bloom`
- `cbloom`
- `cuckoo`
- `hll`
- `cms`

Search and similarity indexes:

- `radix`
- `trigram`
- `minhash`
- `simhash`
- `vectorlsh`
- `geohash`
- `roaring`

Distance operators:

- `hamming`
- `levenshtein`
- `damerau`
- `jaro_winkler`
- `jaccard`
- `cosine`
- `euclidean`
- `manhattan`
- `haversine`

Audience workflows:

- Geo radius selection.
- Approximate reach estimation.
- Dedup with TTL.
- Sliding-window frequency cap.
- Privacy-aware aggregation.
- Composite eligibility.

## Reading order

Read [Core Boundaries](Plugins-Core-Boundaries) first if you will change code. Read [Index Examples](Plugins-Index-Examples) if you will use plugins from the CLI. Read [Plugin Authoring](Plugins-Authoring) if you will add a new plugin.
