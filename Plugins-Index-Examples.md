# Plugins: Index Examples

This page shows the built-in index and estimator plugins with CLI examples. Assume `cefas-server` is running and the CLI can reach it.

## Bloom filter

Use `bloom` for membership checks where false positives are acceptable and deletes are not required.

```sh
cefas create-index \
  --table Users \
  --name email_bloom \
  --type bloom \
  --config '{"field":"email","m":16384,"k":6}'
```

## Counting Bloom filter

Use `cbloom` when membership checks need delete support.

```sh
cefas create-index \
  --table Sessions \
  --name session_cbloom \
  --type cbloom \
  --config '{"field":"session_id","m":4096,"k":5,"width":4}'
```

## Cuckoo filter

Use `cuckoo` for membership checks with deletes and compact fingerprints.

```sh
cefas create-index \
  --table Orders \
  --name order_cuckoo \
  --type cuckoo \
  --config '{"field":"order_id","buckets":2048,"fingerprint_bits":12}'
```

## Roaring bitmap

Use `roaring` for cohorts over numeric or stable integer-like identifiers.

```sh
cefas cohort create \
  --table Users \
  --cohort high_value \
  --field user_id \
  --where "spend >= :floor" \
  --binds '{":floor":{"N":"1000"}}'
```

## HyperLogLog

Use `hll` for approximate distinct counts.

```sh
cefas cohort estimate --table Events --field user_id
```

## Count-Min Sketch

Use `cms` for approximate frequency estimates. It is useful when exact counters are too expensive or too large.

## Radix

Use `radix` for prefix search and autocomplete-style access.

```sh
cefas create-index \
  --table Cities \
  --name name_prefix \
  --type radix \
  --config '{"field":"name"}'
```

## Trigram

Use `trigram` for fuzzy text candidate generation.

```sh
cefas create-index \
  --table Merchants \
  --name merchant_name_trigram \
  --type trigram \
  --field name

cefas query \
  --table-name Merchants \
  --where "levenshtein(name, 'habibs') <= 2"
```

## MinHash

Use `minhash` for set similarity.

```sh
cefas create-index \
  --table Users \
  --name tag_sim \
  --type minhash \
  --config '{"field":"tags","k":128,"r":8}'
```

## SimHash

Use `simhash` for near-duplicate text or document detection.

```sh
cefas create-index \
  --table Docs \
  --name dedupe \
  --type simhash \
  --config '{"field":"body","prefix_bits":16,"max_radius":3}'
```

## Vector LSH

Use `vectorlsh` for approximate vector candidate generation.

```sh
cefas create-index \
  --table Documents \
  --name emb_lsh \
  --type vectorlsh \
  --config '{"field":"embedding","dim":768,"sketches":8,"bits_per_sketch":12}'
```

## Geohash

Use `geohash` for spatial candidate generation.

```sh
cefas create-index \
  --table Stores \
  --name loc_geo \
  --type geohash \
  --config '{"field":"loc","precision":7}'
```
