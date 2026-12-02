Schema:
:   [ACCOUNT\_USAGE](/sql-reference/account-usage#label-account-usage-views)

# ICEBERG\_ORPHAN\_FILE\_CANDIDATES\_HISTORY view

Use this Account Usage view to query the orphan file candidates that Snowflake detected for Snowflake-managed Apache Iceberg™ tables in
your account within the last 365 days (1 year). Each row represents one orphan file candidate that was detected in one detection run,
along with the latest action that Snowflake took on the file.

Note

This view contains data only if you enabled orphan file deletion for your account. For more information, see
[Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).

## Columns

| Column name | Data type | Description |
| --- | --- | --- |
| EVENT\_TIMESTAMP | TIMESTAMP\_LTZ | Time of the detection run that found the file. Matches EVENT\_TIMESTAMP for the run in the [ICEBERG\_ORPHAN\_FILE\_DETECTION\_HISTORY view](/sql-reference/account-usage/iceberg_orphan_file_detection_history) view. |
| CLONE\_GROUP\_ID | NUMBER | Identifier of the clone group that the file belongs to. A table and its clones share the same storage and the same clone group. |
| TABLE\_NAME | VARCHAR | Name of the table that is the source of the clone group. |
| SCHEMA\_ID | NUMBER | Internal, system-generated identifier of the schema that contains the table. |
| SCHEMA\_NAME | VARCHAR | Name of the schema that contains the table. |
| DATABASE\_ID | NUMBER | Internal, system-generated identifier of the database that contains the table. |
| DATABASE\_NAME | VARCHAR | Name of the database that contains the table. |
| FILE\_PATH | VARCHAR | Full cloud storage path of the orphan file. |
| FILE\_SIZE\_BYTES | NUMBER | Size of the file in bytes. |
| FILE\_LAST\_MODIFIED\_TIME | TIMESTAMP\_LTZ | Time that the file was last modified in cloud storage. |
| LISTING\_RUN\_START\_TIME | TIMESTAMP\_LTZ | Start time of the storage listing in which Snowflake observed the file. |
| STATUS | VARCHAR | Latest action that Snowflake took on the file. Possible values:   - `REPORTED`: Snowflake detected the file as an orphan file candidate and hasn’t taken any action yet. - `TAGGED`: Snowflake tagged the file. If the account action is `DELETE`, Snowflake deletes the file after the cooling period. - `DELETION_SCHEDULED`: The file’s cooling period has ended, and the file is ready for deletion. Snowflake deletes the file asynchronously. - `SKIPPED`: Snowflake won’t delete the file. See the MESSAGE column for the reason. |
| MESSAGE | VARCHAR | Reason that Snowflake skipped the file. NULL unless STATUS is `SKIPPED`. Possible values:   - `FILE_REFERENCED`: A table still references the file. - `OFD_TAG_NOT_FOUND`: The orphan file tag is no longer on the file. For example, another job in your storage removed the tag or overwrote the file. - `FILE_NOT_FOUND`: The file no longer exists in cloud storage. - `TABLE_NOT_FOUND`: The table that the file belonged to no longer exists, for example because it was dropped. |
| STATUS\_TIME | TIMESTAMP\_LTZ | Time that the file reached its current status. NULL when STATUS is `REPORTED`. |

Expand

Show lessSee more

## Usage notes

- STATUS, MESSAGE, and STATUS\_TIME describe the latest action on the file, not the action in a specific run. If Snowflake detected
  the same file in more than one run, every row for the file shows the same values for these columns.
- To see the detection run that found a file, join this view with the [ICEBERG\_ORPHAN\_FILE\_DETECTION\_HISTORY view](/sql-reference/account-usage/iceberg_orphan_file_detection_history) view on EVENT\_TIMESTAMP.
- The view contains data for the last 365 days.
- The USAGE\_VIEWER role is granted the SELECT privilege on this view. For more information, see
  [SNOWFLAKE database roles](/sql-reference/snowflake-db-roles).
