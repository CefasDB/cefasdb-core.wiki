# Operations: Backup And Restore

Backups are named recovery points. They let operators checkpoint one or more tables and restore a source table into a target table name.

## Create a backup

```sh
cefas create-backup \
  --backup-name nightly \
  --table-name Users
```

Multiple tables can be included when the command supports repeated table names.

## List backups

```sh
cefas list-backups
```

The response includes backup names and metadata needed to identify recovery points.

## Restore a table

```sh
cefas restore-table-from-backup \
  --backup-name nightly \
  --source-table-name Users \
  --target-table-name Users_restored
```

Restoring into a new target table is safer than overwriting a live table. Verify the restored data before cutting application traffic over.

## Runbook

1. Confirm the source table and backup name.
2. Restore into a new target table.
3. Describe the restored table.
4. Query known keys.
5. Run application-level verification.
6. Switch traffic or export only after verification.

## Backup policy

Choose backup frequency based on recovery point objective. Store backups on durable storage and test restore regularly. A backup that has never been restored is not a proven backup.
