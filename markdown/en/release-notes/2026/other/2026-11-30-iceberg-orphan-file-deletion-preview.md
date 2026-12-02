# Nov 30, 2026: Orphan file deletion for Snowflake-managed Apache Iceberg™ tables (*Preview*)

With this release, we are pleased to announce the preview of orphan file deletion for Snowflake-managed Apache Iceberg™ tables that use an
external volume on Amazon S3. Snowflake detects files in your table storage that no table references, tags them, and, if you choose,
deletes them after a configurable cooling period. By default, Snowflake only tags the files.

To use orphan file deletion, contact Snowflake Support to enable the feature for your account. Before you opt in by setting
`ENABLE_MANAGED_ICEBERG_ORPHAN_FILE_DELETION`, enable versioning on your S3 buckets and grant the object tagging and versioning
permissions to your external volumes. You can monitor detected files in the new
ICEBERG\_ORPHAN\_FILE\_CANDIDATES\_HISTORY and ICEBERG\_ORPHAN\_FILE\_DETECTION\_HISTORY Account Usage views.

For more information, see [Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).
