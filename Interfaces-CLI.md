# Interfaces: CLI

The `cefas` CLI is the operational surface for local development, scripting, plugin inspection, backup and restore, and cluster administration.

Global flags:

| Flag | Purpose |
| --- | --- |
| `--config` | Config file path. |
| `--profile` | Named profile. |
| `--endpoint` | gRPC endpoint host:port. |
| `--token` | Bearer token. |
| `--token-file` | File containing bearer token. |
| `--ca` | TLS CA bundle. |
| `--insecure` | Use plaintext gRPC. |
| `--output` | `json`, `table`, or `text`. |
| `--timeout` | Per-call timeout. |

## Table management

```sh
cefas list-tables
cefas describe-table --table-name Users
cefas create-table --table-name Users ...
cefas delete-table --table-name Users
cefas update-time-to-live --table-name Users ...
cefas describe-time-to-live --table-name Users
```

## Item operations

```sh
cefas put-item --table-name Users --item '{...}'
cefas get-item --table-name Users --key '{...}'
cefas update-item --table-name Users --key '{...}' --update-expression "SET #n = :v"
cefas delete-item --table-name Users --key '{...}'
```

## Query operations

```sh
cefas query --table-name Users --where "pk = 'USER#1'"
cefas scan --table-name Users
cefas execute-statement --statement "SELECT * FROM Users WHERE pk = 'USER#1'"
```

## Batch and transaction operations

```sh
cefas batch-get-item --request-items '{...}'
cefas batch-write-item --request-items '{...}'
cefas transact-get-items --transact-items '[...]'
cefas transact-write-items --transact-items '[...]'
```

## Plugin and query planning operations

```sh
cefas list-plugins
cefas describe-plugin --name trigram
cefas create-index --table Merchants --name merchant_name_trigram --type trigram --field name
cefas explain --table Merchants --where "levenshtein(name, 'habibs') <= 2"
cefas top-k --table Documents --by "cosine(embedding, :query)" --k 20 --query '{...}'
```

## Audience operations

```sh
cefas geo audience --table Stores --center "-23.9608,-46.3336" --radius 1500m
cefas dedup put --scope campaign-123 --key USER#1 --ttl 168h
cefas freqcap check --scope merchant-456 --key USER#1 --limit 3 --window 168h
cefas aggregate --table CampaignEvents --group-by campaign_id --metrics impressions --min-group-size 100
```

## Backup and cluster operations

```sh
cefas create-backup --backup-name nightly --table-name Users
cefas list-backups
cefas restore-table-from-backup --backup-name nightly --source-table-name Users --target-table-name Users_restored
cefas cluster status
cefas cluster add-voter --id node-b --addr 10.0.0.2:9001
cefas cluster remove-server --id node-b
```
