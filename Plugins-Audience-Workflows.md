# Plugins: Audience Workflows

The audience plugin composes geo selection, approximate reach, deduplication, frequency capping, eligibility checks, and privacy-aware aggregation. It is designed for campaign and audience workflows where raw identity should stay server-side.

## Setup

Create a table with store locations:

```sh
cefas create-table \
  --table-name Stores \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
```

Seed items with a location map:

```sh
cefas put-item --table-name Stores --item '{
  "id":{"S":"s1"},
  "loc":{"M":{"lat":{"N":"-23.5510"},"lon":{"N":"-46.6340"}}}
}'
```

Create a geohash index:

```sh
cefas create-index \
  --table Stores \
  --name loc_geo \
  --type geohash \
  --config '{"field":"loc","precision":7}'
```

## Select an audience

```sh
cefas geo audience \
  --table Stores \
  --index loc_geo \
  --center "-23.5505,-46.6333" \
  --radius 2000m
```

The geohash plugin returns candidates from the center cell and neighboring cells. Haversine removes false positives at cell boundaries.

## Estimate reach

```sh
cefas cohort estimate \
  --table Stores \
  --field id
```

HyperLogLog estimates distinct reach without returning member identity.

## Dedup

```sh
cefas dedup put \
  --scope campaign-123 \
  --key USER#1 \
  --ttl 168h
```

The response is a boolean verdict. The stored dedup key does not round-trip to the caller as a list.

## Frequency cap

```sh
cefas freqcap check \
  --scope merchant-456 \
  --key USER#1 \
  --limit 3 \
  --window 168h
```

The plugin increments and checks the sliding window server-side.

## Privacy-aware aggregation

```sh
cefas aggregate \
  --table CampaignEvents \
  --group-by campaign_id,geohash5 \
  --metrics impressions,clicks,redemptions \
  --min-group-size 100
```

If any group is below the privacy floor, the operation fails instead of returning a partial small group.
