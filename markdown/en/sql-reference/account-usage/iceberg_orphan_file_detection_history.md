Schema:
:   [ACCOUNT\_USAGE](/sql-reference/account-usage#label-account-usage-views)

# ICEBERG\_ORPHAN\_FILE\_DETECTION\_HISTORY view

Use this Account Usage view to query the orphan file detection runs for Snowflake-managed Apache Iceberg™ tables in your account within
the last 365 days (1 year). Each row represents one detection run, with summary statistics for that run.

Note

This view contains data only if you enabled orphan file deletion for your account. For more information, see
[Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| EVENT\_TIMESTAMP | TIMESTAMP\_LTZ | Time of the detection run. |
| ORPHAN\_FILE\_COUNT | NUMBER | Number of orphan file candidates that the run identified. |
| TABLES\_WITH\_ORPHANS | NUMBER | Number of clone groups that have at least one orphan file candidate in the run. A table and its clones count as one. |
| TOTAL\_ORPHAN\_FILE\_SIZE\_BYTES | NUMBER | Total size, in bytes, of the orphan file candidates that the run identified. |

Expand

Show lessSee more

## Usage notes

- To see the individual files in a run, query the [ICEBERG\_ORPHAN\_FILE\_CANDIDATES\_HISTORY view](/sql-reference/account-usage/iceberg_orphan_file_candidates_history) view and
  join on EVENT\_TIMESTAMP.
- The view contains data for the last 365 days.
- The USAGE\_VIEWER role is granted the SELECT privilege on this view. For more information, see
  [SNOWFLAKE database roles](/sql-reference/snowflake-db-roles).
