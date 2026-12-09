# Manage Apache Iceberg™ tables

Manage [Apache Iceberg™ tables](/user-guide/tables-iceberg) in Snowflake:

- [Query a table](#label-tables-iceberg-manage-query)
- [Use DML commands](#label-tables-iceberg-manage-dml)
- [Generate snapshots of DML changes](#label-tables-iceberg-generate-snapshots)
- [Use row-level deletes](#label-tables-iceberg-row-level-deletes)
- [Set a target file size](#label-tables-iceberg-target-file-size)
- [Table optimization for Snowflake-managed Iceberg tables](#label-tables-iceberg-configure-table-optimization-snowflake-managed)
- [Maintain tables that use an external catalog](#label-tables-iceberg-manage-external-catalog)
- [Refresh the table metadata](#label-tables-iceberg-refresh-metadata)
- [Retrieve storage metrics](#label-tables-iceberg-get-storage-metrics)
- [Set data compaction](#label-tables-iceberg-manage-set-data-compaction)
- [Use default values with Iceberg tables](#label-tables-iceberg-default-values)
- [Use row lineage with Iceberg tables](#label-tables-iceberg-row-lineage)
- [Migrate an Iceberg table to Azure Data Lake Storage](#label-iceberg-migrate-azure-dls)

You can also convert an Iceberg table that uses an external catalog into a table that uses Snowflake as the Iceberg catalog.
To learn more, see [Convert an Apache Iceberg™ table to use Snowflake as the catalog](/user-guide/tables-iceberg-conversion).

## Query a table

To query an Iceberg table, a user must be granted or inherit the following privileges:

- The USAGE privilege or any other privilege on the database and schema that contain the table
- The SELECT privilege on the table

You can query an Iceberg table using a SELECT statement. For example:

Copy code

```
SELECT col1, col2 FROM my_iceberg_table;
```

To query a named snapshot, use a version tag.
See [Time Travel for Apache Iceberg™ tables](/user-guide/tables-iceberg-time-travel).

Note

Along with Snowflake, you can also use an external query engine to query Iceberg tables. For more information,
see [Use an external query engine with Apache Iceberg™ tables](/user-guide/tables-iceberg-use-external-query-engine).

## Use DML commands

Iceberg tables that use Snowflake as the catalog support full [Data Manipulation Language (DML) commands](/sql-reference/sql-dml),
including the following:

- [INSERT](/sql-reference/sql/insert)
- [MERGE](/sql-reference/sql/merge)
- [UPDATE](/sql-reference/sql/update)
- [DELETE](/sql-reference/sql/delete)
- [TRUNCATE TABLE](/sql-reference/sql/truncate-table)

Snowflake-managed tables also support efficient bulk loading using features such as [COPY INTO <table>](/sql-reference/sql/copy-into-table)
and [Snowpipe](/user-guide/data-load-snowpipe-intro). For more information,
see [Load data into Apache Iceberg™ tables](/user-guide/tables-iceberg-load).

Note

- Snowflake also supports writing to externally managed Iceberg tables. For more information, see [Write support for externally managed Apache Iceberg™ tables](/user-guide/tables-iceberg-externally-managed-writes)
  and [Writing to externally managed Iceberg tables](/user-guide/tables-iceberg-externally-managed-writes#label-tables-iceberg-externally-managed-write-operations).
- For Snowflake-managed Iceberg tables, if a DML operation fails unexpectedly and rolls back, some Parquet files might get written to your
  external cloud storage but won’t be tracked or referenced by your Iceberg table metadata. These Parquet files are orphan files.

  For tables that use an external volume on Amazon S3, you can enable orphan file deletion to detect, tag, and optionally delete orphan files.
  For more information, see [Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).

  If you see a mismatch between storage usage for your
  external cloud storage and Snowflake, you might have orphan files in your external cloud storage. To see your storage usage for Snowflake,
  you can use the [TABLE\_STORAGE\_METRICS view](/sql-reference/info-schema/table_storage_metrics) or [TABLE\_STORAGE\_METRICS view](/sql-reference/account-usage/table_storage_metrics).
  If you see a mismatch, contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support) for assistance with determining whether you have orphan files and removing them.

### Example: Update a table

You can use [INSERT](/sql-reference/sql/insert) and [UPDATE](/sql-reference/sql/update) statements to modify Snowflake-managed Iceberg tables.

The following example inserts a new value into an Iceberg table named `store_sales`,
then updates the `cola` column to 1 if the value is currently -99.

Copy code

```
INSERT INTO store_sales VALUES (-99);

UPDATE store_sales
  SET cola = 1
  WHERE cola = -99;
```

## Generate snapshots of DML changes

For tables that use Snowflake as the catalog, Snowflake automatically generates the Iceberg metadata. Snowflake writes
the metadata to a folder named `metadata` on your external volume. To find the `metadata` folder,
see [Data and metadata directories](/user-guide/tables-iceberg-managing-external-volumes#label-tables-iceberg-configure-external-volume-base-location).

Alternatively, you can call the [SYSTEM$GET\_ICEBERG\_TABLE\_INFORMATION](/sql-reference/functions/system_get_iceberg_table_information) function to generate Iceberg metadata
for any new changes.

For tables that aren’t managed by Snowflake, the function returns information about the latest refreshed snapshot.

For example:

Copy code

```
SELECT SYSTEM$GET_ICEBERG_TABLE_INFORMATION('db1.schema1.it1');
```

Output:

```
+-----------------------------------------------------------------------------------------------------------+
| SYSTEM$GET_ICEBERG_TABLE_INFORMATION('DB1.SCHEMA1.IT1')                                                   |
|-----------------------------------------------------------------------------------------------------------|
| {"metadataLocation":"s3://mybucket/metadata/v1.metadata.json","status":"success"}                         |
+-----------------------------------------------------------------------------------------------------------+
```

## Use row-level deletes

Snowflake supports querying tables with row-level deletes and writing to tables by using row-level deletes.

### Query tables

Snowflake supports querying [externally managed Iceberg tables](/user-guide/tables-iceberg#label-tables-iceberg-catalog-integration) when you’ve configured
[row-level deletes](https://iceberg.apache.org/spec/#row-level-deletes) for update, delete, and merge operations.

To configure row-level deletes, see
[Write properties](https://iceberg.apache.org/docs/latest/configuration/#write-properties) in the Apache Iceberg documentation.

### Write to tables by using positional delete files

Note

- To use position row-level deletes, ensure that the Iceberg version for Iceberg tables is set to v2, which is the default. For
  more information, see [ICEBERG\_VERSION\_DEFAULT](/sql-reference/parameters#label-iceberg-version-default). If
  the Iceberg version is set to v3, the merge-on-read behavior in Snowflake is to use deletion vectors.

Snowflake supports position row-level deletes for writing to Iceberg tables stored on Amazon S3, Azure, or
Google Cloud. To control whether Snowflake uses merge-on-read or copy-on-write for DML operations, set the
[`ICEBERG_MERGE_ON_READ_BEHAVIOR`](#label-iceberg-merge-on-read-behavior) parameter at the account, database, schema, or table level.

### Write to tables by using deletion vectors

For more information about other Iceberg v3 features that Snowflake supports, see [Apache Iceberg™ tables: Support for Apache Iceberg™ v3](/user-guide/tables-iceberg-v3-specification-support).

To optimize row-level data
modifications, Snowflake supports deletion vectors for writing to externally managed and Snowflake-managed Iceberg tables stored on Amazon
S3, Azure, or
Google Cloud. With deletion vectors, Snowflake can perform “merge-on-read” (MOR) operations, which improve write performance
for the following DML statements:

- DELETE
- UPDATE
- MERGE

Snowflake achieves this performance by writing small vector files instead of rewriting large data files. For more information, see
[Deletion vectors](https://iceberg.apache.org/spec/#deletion-vectors) in the Apache Iceberg specification.

#### Enable deletion vectors

To enable deletion vectors, complete the following steps:

1. Set the default Iceberg version for Iceberg tables to v3 by following the instructions in [Configure the default Iceberg version](/user-guide/tables-iceberg-v3-specification-support#tables-iceberg-configuring-default-version).

   Note

   If the default Iceberg version for Iceberg tables is v2, Snowflake performs “merge-on-read” (MOR) operations by using
   positional delete files.
2. Confirm that the [`ICEBERG_MERGE_ON_READ_BEHAVIOR`](#label-iceberg-merge-on-read-behavior) parameter resolves to merge-on-read for the table.
   The default value `'AUTO'` enables merge-on-read for Snowflake-managed v3 tables and for externally managed tables, except
   Databricks Unity Catalog v2 tables, which use copy-on-write. To force
   merge-on-read regardless of format version or management mode, set the parameter to `'ENABLED'`.
3. To run DML operations in copy-on-write mode instead, set the parameter to `'DISABLED'`.

#### Usage notes for deletion vectors

- **Default behavior**

  - The system default for `ICEBERG_MERGE_ON_READ_BEHAVIOR` is `'AUTO'`, which enables merge-on-read for Snowflake-managed v3 tables
    and for externally managed tables, and uses copy-on-write for Snowflake-managed v2 tables and for Databricks Unity Catalog v2 tables.
    For details, see
    [ICEBERG\_MERGE\_ON\_READ\_BEHAVIOR parameter](#label-iceberg-merge-on-read-behavior).
- **Write method heuristics**

  - When `ICEBERG_MERGE_ON_READ_BEHAVIOR` resolves to merge-on-read, Snowflake uses heuristics to decide per-file whether to use merge-on-read or
    copy-on-write:
    - **Row count:** Snowflake only writes a deletion vector if fewer than ~5% of rows in a data file are deleted. If ≥5% are deleted, Snowflake
      rewrites the file by using copy-on-write.
    - **File size:** For Snowflake to write deletion vectors, the data file must be larger than approximately 1.6 MB.
- **Compatibility**

  - If you use compute engines that don’t yet support Iceberg v3 deletion vectors, set `ICEBERG_MERGE_ON_READ_BEHAVIOR` to `'DISABLED'` to enforce
    copy-on-write for all Snowflake writes.
  - Databricks Unity Catalog doesn’t support position deletes for Iceberg v2 tables. For Unity Catalog tables, merge-on-read
    requires Iceberg v3.
- **Parameter precedence**

  - Snowflake uses `ICEBERG_MERGE_ON_READ_BEHAVIOR` to choose the write method for Snowflake DML. When that parameter is `'AUTO'`,
    Snowflake can still fall back to the deprecated `ENABLE_ICEBERG_MERGE_ON_READ` parameter. Snowflake doesn’t read
    `write.delete.mode`, `write.update.mode`, or `write.merge.mode` directly from the table metadata when it plans DML.
    External writes through Snowflake Horizon Catalog can update `ICEBERG_MERGE_ON_READ_BEHAVIOR` by setting those properties.
    For Snowflake DML, `ICEBERG_MERGE_ON_READ_BEHAVIOR` is always the source of truth. For details, see
    [Write-mode property synchronization](#label-iceberg-merge-on-read-property-sync).

#### ICEBERG\_MERGE\_ON\_READ\_BEHAVIOR parameter

`ICEBERG_MERGE_ON_READ_BEHAVIOR` controls how Snowflake performs row-level updates (UPDATE, DELETE, MERGE) on Iceberg tables. The
parameter selects between merge-on-read (which writes Iceberg delete files alongside the data) and copy-on-write (which rewrites
entire data files).

You can set `ICEBERG_MERGE_ON_READ_BEHAVIOR` at the account, database, schema, or table level. The most specific setting wins:
a value set on a table overrides values inherited from the schema, database, or account.

The parameter accepts the following values (case-insensitive):

| Value | Description |
| --- | --- |
| `'AUTO'` | Snowflake selects merge-on-read or copy-on-write based on the table’s Iceberg format version and management mode. This is the default. For the matrix that Snowflake uses, see [Auto behavior](#label-iceberg-merge-on-read-behavior-auto) below. |
| `'ENABLED'` | Merge-on-read is enabled for all Iceberg tables to which this parameter applies, regardless of format version or management mode. |
| `'DISABLED'` | Merge-on-read is disabled for all Iceberg tables to which this parameter applies. All DML uses copy-on-write. |

Expand

Show lessSee more

##### Scope: Snowflake writes only

`ICEBERG_MERGE_ON_READ_BEHAVIOR` determines how Snowflake executes row-level DML (UPDATE, DELETE, and MERGE) that Snowflake issues.
It doesn’t change how an external engine executes its own writes.

External engines use these standard Iceberg write-mode properties for their own writes:

- `write.delete.mode`
- `write.update.mode`
- `write.merge.mode`

Each property accepts `copy-on-write` or `merge-on-read`. For details, see
[Write properties](https://iceberg.apache.org/docs/latest/configuration/#write-properties) in the Apache Iceberg documentation.

You can set the same properties from Snowflake with `TABLE_PROPERTIES`. Snowflake maps them to
`ICEBERG_MERGE_ON_READ_BEHAVIOR`. For the mapping, see [Iceberg table properties](/user-guide/tables-iceberg-table-properties).

Snowflake also publishes a table-level setting to those properties. On a Snowflake-managed table, writes from an external engine
through Snowflake Horizon Catalog can update `ICEBERG_MERGE_ON_READ_BEHAVIOR` by setting those properties. On an externally
managed table, a refresh can adopt properties that an external engine committed. Publishing these properties, or updating the
parameter from them, doesn’t override the format version or catalog-specific limits that still govern Snowflake
DML. For the mapping, see
[Write-mode property synchronization](#label-iceberg-merge-on-read-property-sync).

##### Write-mode property synchronization

Snowflake maps a table-level `ICEBERG_MERGE_ON_READ_BEHAVIOR` value to `write.delete.mode`, `write.update.mode`, and
`write.merge.mode` on both Snowflake-managed and externally managed tables. A value inherited from the account, database, or schema
isn’t published. Snowflake also doesn’t publish the deprecated `ENABLE_ICEBERG_MERGE_ON_READ` parameter to these properties.

**Externally managed tables**

For an externally managed table that supports catalog writes:

- Creating the table, or running `ALTER ICEBERG TABLE ... SET ICEBERG_MERGE_ON_READ_BEHAVIOR`, with an explicit `'ENABLED'` writes
  `merge-on-read` to all three properties. An explicit `'DISABLED'` writes `copy-on-write` to all three properties.
- `ALTER ICEBERG TABLE ... SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'AUTO'`, or `UNSET ICEBERG_MERGE_ON_READ_BEHAVIOR`, removes all
  three properties from the external catalog.
- If `CREATE ICEBERG TABLE` omits the parameter, Snowflake inherits the value for its own DML and doesn’t write that inherited
  value to the catalog.
- When Snowflake can’t write the external catalog, including on a read-only catalog-linked database, setting the parameter updates
  Snowflake only. Refresh can still read the external properties.

On `ALTER ICEBERG TABLE ... REFRESH`, Snowflake derives the table-level parameter from the external properties:

- If any of the three properties is `merge-on-read`, Snowflake sets the parameter to `'ENABLED'`.
- If every present property is `copy-on-write`, Snowflake sets the parameter to `'DISABLED'`.
- If none of the properties are present, Snowflake removes a table-level value other than `'AUTO'`, and the table inherits the
  parameter again. A table-level `'AUTO'` remains.
- If an external value isn’t `merge-on-read` or `copy-on-write`, refresh succeeds and leaves the Snowflake parameter unchanged.

A later `SET` to `'ENABLED'` or `'DISABLED'` replaces a mixed external configuration with the same value on all three properties.

Important

Snowflake must publish these properties to the catalog before refresh adopts them. If refresh adoption starts while the catalog
has no write-mode properties, refresh can clear a table-level `'ENABLED'` or `'DISABLED'` value.

**Snowflake-managed tables**

When Snowflake generates metadata for a Snowflake-managed table, it writes the three properties from the table-level parameter:

- `'ENABLED'` publishes `merge-on-read` on all three properties.
- `'DISABLED'` publishes `copy-on-write` on all three properties.
- `'AUTO'`, or no table-level value, omits the properties on the first metadata generation and removes them on a later generation.

`ALTER ICEBERG TABLE ... SET ICEBERG_MERGE_ON_READ_BEHAVIOR` or `UNSET ICEBERG_MERGE_ON_READ_BEHAVIOR` schedules that metadata
generation.

Writes from an external engine through Snowflake Horizon Catalog can update the table-level parameter by setting those properties:

- If any of the three properties is `merge-on-read`, Snowflake sets the table-level parameter to `'ENABLED'`.
- If every present property is `copy-on-write`, Snowflake sets the table-level parameter to `'DISABLED'`.
- If none of the properties are present, Snowflake removes a table-level value other than `'AUTO'`.

The next metadata generation rewrites all three properties from the updated parameter value, so a mixed external configuration
becomes uniform.

For a Snowflake-managed table that generates Delta metadata, those writes don’t set the parameter to `'ENABLED'` and don’t clear an
existing table-level value while merge-on-read is blocked for that table.

##### Auto behavior

When `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'AUTO'` (the default), Snowflake chooses merge-on-read or copy-on-write based on the table’s Iceberg
format version and whether the table is Snowflake-managed or externally managed:

| Iceberg format version | Snowflake-managed Iceberg table | Externally managed Iceberg table |
| --- | --- | --- |
| **v2** | Copy-on-write | Merge-on-read, except Databricks Unity Catalog tables, which use copy-on-write |
| **v3** | Merge-on-read | Merge-on-read |

Expand

Show lessSee more

Databricks Unity Catalog doesn’t support Iceberg v2 position delete files or equality delete files. It supports row-level deletes
only through Iceberg v3 deletion vectors. If you write DELETE, UPDATE, or MERGE statements against a Unity Catalog table that uses
v2, Snowflake uses copy-on-write. To use merge-on-read with Unity Catalog, use an Iceberg v3 table.

This matrix is chosen so that `'AUTO'` is safe by default for the most common interoperability scenarios. In particular, `'AUTO'`
keeps Snowflake-managed v2 tables on copy-on-write so that external readers that don’t yet support v2 positional delete files
continue to work without changes.

To enable merge-on-read for Snowflake-managed v2 tables, set `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED'` explicitly on the account,
database, schema, or table.

##### Examples

Set the default for an entire account:

Copy code

```
ALTER ACCOUNT SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED';
```

Set the default for a database, with table-level overrides:

Copy code

```
ALTER DATABASE my_lake SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'AUTO';

ALTER ICEBERG TABLE my_lake.public.events
  SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED';

ALTER ICEBERG TABLE my_lake.public.regulated_table
  SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED';
```

Inspect the effective value:

Copy code

```
SHOW PARAMETERS LIKE 'ICEBERG_MERGE_ON_READ_BEHAVIOR'
  IN TABLE my_lake.public.events;
```

Reset to the inherited default:

Copy code

```
ALTER ICEBERG TABLE my_lake.public.events
  UNSET ICEBERG_MERGE_ON_READ_BEHAVIOR;
```

#### Deprecated: ENABLE\_ICEBERG\_MERGE\_ON\_READ

Warning

`ENABLE_ICEBERG_MERGE_ON_READ` is deprecated. It can still be set for backward compatibility on workloads that haven’t yet migrated to
[`ICEBERG_MERGE_ON_READ_BEHAVIOR`](#label-iceberg-merge-on-read-behavior). After an object moves to `ICEBERG_MERGE_ON_READ_BEHAVIOR`,
you should no longer use `ENABLE_ICEBERG_MERGE_ON_READ`. In a future release, setting `ENABLE_ICEBERG_MERGE_ON_READ` returns a user error.

Existing settings of `ENABLE_ICEBERG_MERGE_ON_READ` continue to be honored on objects that haven’t yet adopted the new parameter, so no
immediate change is required while you migrate.

If you haven’t set `ICEBERG_MERGE_ON_READ_BEHAVIOR` on an object (that is, it’s at the default `'AUTO'`), Snowflake falls back to the legacy
`ENABLE_ICEBERG_MERGE_ON_READ` setting. The combined effective behavior is:

| `ICEBERG_MERGE_ON_READ_BEHAVIOR` | `ENABLE_ICEBERG_MERGE_ON_READ = TRUE` | `ENABLE_ICEBERG_MERGE_ON_READ = FALSE` |
| --- | --- | --- |
| `'AUTO'` (default) | Use the [auto matrix](#label-iceberg-merge-on-read-behavior-auto) | Merge-on-read disabled |
| `'ENABLED'` | Merge-on-read enabled | Merge-on-read enabled |
| `'DISABLED'` | Merge-on-read disabled | Merge-on-read disabled |

Expand

Show lessSee more

When `ICEBERG_MERGE_ON_READ_BEHAVIOR` is set to `'ENABLED'` or `'DISABLED'`, the legacy `ENABLE_ICEBERG_MERGE_ON_READ` value is ignored.

Important

Setting `ENABLE_ICEBERG_MERGE_ON_READ = TRUE` does **not** enable merge-on-read for Snowflake-managed v2 Iceberg tables. When `ICEBERG_MERGE_ON_READ_BEHAVIOR` is at its default (`'AUTO'`), that setting routes through the [auto matrix](#label-iceberg-merge-on-read-behavior-auto), which keeps Snowflake-managed v2 tables on copy-on-write regardless of `ENABLE_ICEBERG_MERGE_ON_READ`. To enable merge-on-read for Snowflake-managed v2 tables, set `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED'` explicitly.

##### Migration guidance

The recommended migration is:

| If you previously set… | …replace it with |
| --- | --- |
| `ENABLE_ICEBERG_MERGE_ON_READ = TRUE` to opt **into** merge-on-read | `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED'` |
| `ENABLE_ICEBERG_MERGE_ON_READ = FALSE` to opt **out of** merge-on-read | `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'` |
| No setting (relying on the default) | Leave at the default. `ICEBERG_MERGE_ON_READ_BEHAVIOR = 'AUTO'` is automatically applied and selects safe per-table-type defaults. |

Expand

Show lessSee more

For example:

Copy code

```
-- Before
ALTER ICEBERG TABLE my_lake.public.events
  SET ENABLE_ICEBERG_MERGE_ON_READ = TRUE;

-- After
ALTER ICEBERG TABLE my_lake.public.events
  UNSET ENABLE_ICEBERG_MERGE_ON_READ;

ALTER ICEBERG TABLE my_lake.public.events
  SET ICEBERG_MERGE_ON_READ_BEHAVIOR = 'ENABLED';
```

### Copy-on-write vs. merge-on-read

Iceberg provides two modes for configuring how compute engines handle row-level operations for externally
managed tables. Snowflake supports both of these modes.

The following table describes when you might want to use each mode:

| Mode | Description |
| --- | --- |
| Copy-on-write (default) | This mode prioritizes read time and affects write speed.  When you perform an update, delete, or merge operation, your compute engine rewrites the entire affected Parquet data file. This can result in slow writes, especially if you have large data files, but doesn’t impact read time.  This is the default mode. |
| Merge-on-read | This mode prioritizes write speed and slightly affects read time.  When you perform an update, delete, or merge operation, your compute engine creates a delete file that contains information about only the changed rows.  When you read from a table, your query engine merges delete files with data files. Merging can increase read time. However, you can optimize read performance by scheduling regular compaction and table maintenance. |

Expand

Show lessSee more

For more information about row-level changes for Iceberg, see [Row-level deletes](https://iceberg.apache.org/spec/#row-level-deletes) in the
Apache Iceberg documentation.

### Considerations and limitations

Consider the following information when you use row-level deletes with Iceberg tables:

- Snowflake supports [position deletes](https://iceberg.apache.org/spec/#position-delete-files) only for v2 Iceberg tables, and
  [deletion vectors](https://iceberg.apache.org/spec/#deletion-vectors) for v3 Iceberg tables.
- Snowflake only supports position deletes with externally managed Iceberg tables.
- Databricks Unity Catalog doesn’t support position deletes for Iceberg v2 tables. It supports only deletion vectors for Iceberg v3 tables.
- For the best read performance when you use row-level deletes, perform regular compaction and table maintenance to remove old delete files. For
  information, see [Maintain tables that use an external catalog](/user-guide/tables-iceberg-manage#label-tables-iceberg-manage-external-catalog).
- Excessive position deletes, especially dangling position deletes, might prevent table creation and refresh operations.
  To avoid this issue, perform table maintenance to remove extra position deletes.

  The table maintenance method to use depends on your external Iceberg engine. For example, you can use the `rewrite_data_files` method
  for Spark with the `delete-file-threshold` or `rewrite-all` options. For more information, see
  [rewrite\_data\_files](https://iceberg.apache.org/docs/latest/spark-procedures/#rewrite_data_files) in the Apache Iceberg™ documentation.

## Set a target file size

To improve query performance for external Iceberg engines such as
Spark or Trino, you can configure a target file size for both Snowflake-managed and
[externally managed Iceberg tables with write support](/user-guide/tables-iceberg-externally-managed-writes). You can either set a
specific size (16MB, 32MB, 64MB, or 128MB), or use the AUTO option. AUTO works differently, depending on the table type:

- Snowflake-managed tables: AUTO specifies that Snowflake should choose the file size for the table based on table characteristics
  such as size, DML patterns, ingestion workload, and clustering configuration. Snowflake automatically
  adjusts the file size, starting at 16 MB, for better read and write performance in Snowflake.
- Externally managed tables: AUTO specifies that Snowflake should aggressively scale to a larger file size.

You can set the target file size when you create an Iceberg table, or run the ALTER ICEBERG TABLE command
to change the target file size for an existing Iceberg table.
Snowflake attempts to maintain file sizes close to the target size when writing Parquet files for a table.

After you set a target file size, Snowflake immediately starts to create larger files for new Data Manipulation Language (DML) operations.
Snowflake’s table maintenance operations asynchronously change the existing table files according to the target file size.

For both Snowflake-managed and externally managed Iceberg tables, setting `TARGET_FILE_SIZE` to `16MB`, `32MB`, `64MB`, or `128MB` at the table level writes that size, in bytes, to the `write.target-file-size-bytes` property in the Iceberg metadata.
Setting `TARGET_FILE_SIZE` to `AUTO` removes `write.target-file-size-bytes` from that metadata.
For a Snowflake-managed table, Snowflake applies the change in the next `metadata.json` file it generates.

The following example uses TARGET\_FILE\_SIZE to set a target file size of 128 MB for a Snowflake-managed table:

Copy code

```
CREATE ICEBERG TABLE my_iceberg_table (col1 INT)
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'my_external_volume'
  BASE_LOCATION = 'my_iceberg_table'
  TARGET_FILE_SIZE = '128MB';
```

Alternatively, use [ALTER ICEBERG TABLE](/sql-reference/sql/alter-iceberg-table) to set the TARGET\_FILE\_SIZE property for an existing table:

Copy code

```
ALTER ICEBERG TABLE my_iceberg_table
  SET TARGET_FILE_SIZE = '32MB';
```

To check the value of the TARGET\_FILE\_SIZE property for a table, use the [SHOW PARAMETERS](/sql-reference/sql/show-parameters) command:

Copy code

```
SHOW PARAMETERS LIKE 'target_file_size' FOR my_iceberg_table;
```

## Table optimization for Snowflake-managed Iceberg tables

Table optimization automatically performs maintenance to improve the performance and reduce the storage costs of your Snowflake-managed Iceberg tables.

Note

- For Snowflake-managed Iceberg tables that use an external volume on Amazon S3 that you own, you can enable orphan file deletion. For more information, see
  [Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).

  For other tables, if you see a mismatch between storage usage for your
  external cloud storage and Snowflake, you might have orphan files in your external cloud storage. To see your storage usage for Snowflake,
  you can use the [TABLE\_STORAGE\_METRICS view](/sql-reference/info-schema/table_storage_metrics) or [TABLE\_STORAGE\_METRICS view](/sql-reference/account-usage/table_storage_metrics).
  If you see a mismatch, contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support) for assistance with determining whether you have orphan files and removing them.
- To improve query performance, you can also set a target file size. For more information, see [Set a target file size](#label-tables-iceberg-target-file-size).

Snowflake supports the Iceberg table optimization features summarized in the following table:

| Feature | Improves query performance | Reduces storage costs | Notes |
| --- | --- | --- | --- |
| [Automatic Clustering](#label-tables-iceberg-configure-table-optimization-snowflake-managed-automatic-clustering) [1] | ✔ | ✔ | - Billed. - Disabled by default. |
| [Data compaction](#label-tables-iceberg-configure-table-optimization-snowflake-managed-data-compaction) | ✔ | ✔ | - Billable. [2] - Enabled by default. |
| [Manifest compaction](#label-tables-iceberg-configure-table-optimization-snowflake-managed-manifest-compaction) | ✔ | ✔ | - No cost. - Enabled automatically; you can’t disable it. |
| [Snapshot expiry](#label-tables-iceberg-configure-table-optimization-snowflake-managed-snapshot-expiry) | ✔ | ✔ | - No cost. - Enabled automatically; you can’t disable it. |
| [Orphan file deletion](#label-tables-iceberg-configure-table-optimization-snowflake-managed-orphan-file-deletion) (Preview) |  | ✔ | - No cost. Billable when generally available. [3] - Disabled by default. Requires enablement by Snowflake Support and an opt-in. - External volumes on Amazon S3 only. |

Expand

Show lessSee more

[1] Unlike the other table optimization features, Automatic Clustering is billed separately as a standalone feature.

[2] For Iceberg tables that use Snowflake storage (`EXTERNAL_VOLUME = SNOWFLAKE_MANAGED`), data compaction is bundled when only Snowflake writes to the table. For details, see [Storage optimization cost](/user-guide/tables-iceberg-internal-storage#label-tables-iceberg-internal-storage-optimization-cost).

[3] Snowflake doesn’t bill for orphan file deletion until the feature is generally available. Your cloud storage provider charges you for the requests that Snowflake makes against your bucket during each run, such as list, get, and tag requests.

### Automatic Clustering

Automatic Clustering reorganizes data within files or partitions based on frequently queried columns. The file size for Iceberg tables is
based on your clustering configuration, unless you set a target file size. If you do, the file size is the
specific size you set. For more information, see [Set a target file size](#label-tables-iceberg-target-file-size).

To set Automatic Clustering,
specify the CLUSTER BY parameter when you create a Snowflake-managed Iceberg table or modify an existing table. For more information, see:

- [CREATE ICEBERG TABLE (Snowflake as the Iceberg catalog)](/sql-reference/sql/create-iceberg-table-snowflake)
- [ALTER ICEBERG TABLE](/sql-reference/sql/alter-iceberg-table)

For more information about Automatic Clustering, see [Automatic Clustering](/user-guide/tables-auto-reclustering).

### Data compaction

Data compaction combines small files into larger, more efficient files to manage storage, maintain an optimal file size, and improve query
performance.

In most cases, data compaction doesn’t have a significant effect on compute costs, but if these costs are a concern, you
can disable compaction. For example, you might want to disable compaction on a table if you rarely query it. To disable or enable data
compaction, see [Set data compaction](#label-tables-iceberg-manage-set-data-compaction).

Note

- To query data compaction jobs for Iceberg tables, see [ICEBERG\_STORAGE\_OPTIMIZATION\_HISTORY view](/sql-reference/account-usage/iceberg_storage_optimization_history).
  This view includes the number of credits that are billed for data compaction.
- For Iceberg tables that use Snowflake storage (`EXTERNAL_VOLUME = SNOWFLAKE_MANAGED`), data compaction is bundled
  for tables that are written only by Snowflake. For details, see
  [Storage optimization cost](/user-guide/tables-iceberg-internal-storage#label-tables-iceberg-internal-storage-optimization-cost).
- If you have [Automatic Clustering](/user-guide/tables-auto-reclustering) enabled, clustering performs data compaction on the table. This is
  true, regardless of whether data compaction is enabled or disabled on the table.
- You also have the option to set a target file size. For more information, see
  [Set a target file size](#label-tables-iceberg-target-file-size).

### Manifest compaction

Manifest compaction optimizes the metadata layer by reorganizing and combining smaller manifest files. This compaction reduces metadata
overhead and improves query performance.

This feature is enabled automatically and you can’t disable it.

### Snapshot expiry

Snapshot expiry systematically deletes old snapshots and their unique data and metadata files from the table’s history. This deletion is
based on predefined retention policies.

This feature is enabled automatically and you can’t disable it.

### Orphan file deletion

[Preview Feature — Open](/release-notes/preview-features)

Available in all commercial Amazon Web Services (AWS) regions. Requires enablement.

Orphan file deletion finds files in your table’s storage location that no table version references, such as files left behind by a
failed DML operation. Snowflake tags these orphan files and, if you choose, deletes them after a cooling period. Removing orphan files
reduces your cloud storage costs.

Orphan file deletion supports Snowflake-managed Iceberg tables that use an external volume on Amazon S3 that you own. It’s disabled by
default. To enable it, see [Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion).

## Maintain tables that use an external catalog

Snowflake doesn’t perform maintenance operations on externally managed Iceberg tables. You must use your own
external Iceberg engine to perform maintenance operations such as:

- Expiring snapshots
- Removing old metadata files
- Compacting data files

Important

To keep your Iceberg table in sync with external changes, it’s important to align your Snowflake refresh schedule with table maintenance.
[Refresh the table](#label-tables-iceberg-refresh-metadata) each time you perform a maintenance operation.

To learn about maintenance for Iceberg tables that aren’t managed by Snowflake,
see [Maintenance](https://iceberg.apache.org/docs/latest/maintenance/) in the Apache Iceberg documentation.

## Refresh the table metadata

When you use an external Iceberg catalog, you can refresh the table metadata using the [ALTER ICEBERG TABLE … REFRESH](/sql-reference/sql/alter-iceberg-table-refresh) command.
Refreshing the table metadata synchronizes the metadata with the most recent table changes.

Note

We recommend setting up [automated refresh](/user-guide/tables-iceberg-auto-refresh) for supported externally managed tables.

### Refresh the metadata for a table

The following example manually refreshes the metadata for a table that uses an external catalog (for example, AWS Glue or Delta).
Refreshing the table keeps the table in sync with any changes that have occurred in the remote catalog.

With this type of Iceberg table, you don’t specify a metadata file path in the command.

Copy code

```
ALTER ICEBERG TABLE my_iceberg_table REFRESH;
```

To keep a table updated automatically, you can set up [automated refresh](/user-guide/tables-iceberg-auto-refresh).
Use the [ALTER ICEBERG TABLE](/sql-reference/sql/alter-iceberg-table) command.

For example:

Copy code

```
ALTER ICEBERG TABLE my_iceberg_table SET AUTO_REFRESH = TRUE;
```

### Refresh the metadata for a table created from Iceberg files

The following example manually refreshes a table created from *Iceberg metadata files* in an external cloud storage location,
specifying the relative path to a metadata file without the leading forward slash (`/`).
The metadata file defines the data in the table after refreshing.

Copy code

```
ALTER ICEBERG TABLE my_iceberg_table REFRESH 'metadata/v1.metadata.json';
```

## Retrieve storage metrics

Snowflake doesn’t bill your account for Snowflake-managed Iceberg table storage costs. However, you can track how much storage a
Snowflake-managed Iceberg table occupies by querying the TABLE\_STORAGE\_METRICS and TABLES views in the
[Snowflake Information Schema](/sql-reference/info-schema) or [Account Usage](/sql-reference/account-usage) schema.

The following example query joins the ACCOUNT\_USAGE.TABLE\_STORAGE\_METRICS view with the ACCOUNT\_USAGE.TABLES view, filtering on
the TABLES.IS\_ICEBERG column.

Copy code

```
SELECT metrics.* FROM
  snowflake.account_usage.table_storage_metrics metrics
  INNER JOIN snowflake.account_usage.tables tables
  ON (
    metrics.id = tables.table_id
    AND metrics.table_schema_id = tables.table_schema_id
    AND metrics.table_catalog_id = tables.table_catalog_id
  )
  WHERE tables.is_iceberg='YES';
```

## Set data compaction

You can set data compaction on Snowflake-managed Iceberg tables when you create a database, schema, or table, or run the ALTER command to
change the setting for an existing database, schema, or table. You can also set data compaction at the account level by using the [ALTER ACCOUNT](/sql-reference/sql/alter-account)
command. For more information about data compaction, see [Data compaction](#label-tables-iceberg-configure-table-optimization-snowflake-managed-data-compaction).

The following example uses ENABLE\_DATA\_COMPACTION to disable data compaction for a Snowflake-managed table:

Copy code

```
CREATE ICEBERG TABLE my_iceberg_table (col1 INT)
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'my_external_volume'
  BASE_LOCATION = 'my_iceberg_table'
  ENABLE_DATA_COMPACTION = FALSE;
```

Alternatively, use [ALTER ICEBERG TABLE](/sql-reference/sql/alter-iceberg-table) to disable it for an existing table.

Copy code

```
ALTER ICEBERG TABLE my_iceberg_table
  SET ENABLE_DATA_COMPACTION = FALSE;
```

For more information, see:

- [ENABLE\_DATA\_COMPACTION](/sql-reference/parameters#label-enable-data-compaction)
- [ALTER ACCOUNT](/sql-reference/sql/alter-account)
- [CREATE DATABASE](/sql-reference/sql/create-database)
- [ALTER DATABASE](/sql-reference/sql/alter-database)
- [CREATE SCHEMA](/sql-reference/sql/create-schema)
- [ALTER SCHEMA](/sql-reference/sql/alter-schema)
- [CREATE ICEBERG TABLE (Snowflake as the Iceberg catalog)](/sql-reference/sql/create-iceberg-table-snowflake)
- [ALTER ICEBERG TABLE](/sql-reference/sql/alter-iceberg-table)

## Use default values with Iceberg tables

Iceberg v3 tables support initial and write default values for columns. Snowflake-managed v3 tables also support expression defaults,
such as `CURRENT_DATE()`, sequences, and identity columns. For more information, see [Use default values with Apache Iceberg™ tables](/user-guide/tables-iceberg-default-values).

## Use row lineage with Iceberg tables

For more information about other Iceberg v3 features that Snowflake supports, see [Apache Iceberg™ tables: Support for Apache Iceberg™ v3](/user-guide/tables-iceberg-v3-specification-support).

Snowflake supports the row lineage feature for Apache Iceberg™ tables. With this feature,
the following columns are automatically written by Snowflake to an Iceberg table:

- `_row_id`
- `_last_updated_sequence_number`

This feature lets
query engines reliably match the same row across snapshots and detect row-level changes. For more information,
see [Row lineage](https://iceberg.apache.org/spec/#row-lineage).

This feature is supported with both Snowflake-managed
and externally managed Iceberg tables.

Important

To use row lineage with Iceberg tables, the tables must conform to v3 of the Apache Iceberg™ table specification.
For instructions on how to configure the Iceberg version for tables, see [Configure the default Iceberg version](/user-guide/tables-iceberg-v3-specification-support#tables-iceberg-configuring-default-version).

### Considerations and limitations for row lineage

Row lineage is supported in streams with the following considerations:

- Append-only streams and standard streams are supported on Snowflake-managed Iceberg v3 tables.
- Insert-only streams and standard streams are supported on externally managed Iceberg v3 tables.

  - To have standard streams produce the correct results, the external engine must write to Iceberg v3 tables with respect to the Iceberg v3
    specification. Specifically, newly inserted rows should have `_row_id=NULL`. Rows that are copied during copy-on-write should maintain the `_row_id`.
  - MAX\_DATA\_EXTENSION\_TIME\_IN\_DAYS doesn’t work on externally managed Iceberg v3 tables.
- When DMLs are committed over multi-statement transactions, append-only streams on Iceberg v3 tables have different semantics compared to Iceberg v2 tables:

  - On Iceberg v2, for append-only streams, if a row is added and then deleted in a multi-statement transaction, this row is considered an
    insertion.
  - On Iceberg v3, for append-only streams, this row isn’t treated as an insertion.

These considerations and limitations apply to row lineage, which is a feature from Iceberg v3. For a list of considerations and limitations
that apply to all Iceberg v3 tables, see [Iceberg v3 considerations and limitations](/user-guide/tables-iceberg-v3-specification-support#iceberg-v3-considerations-limitations).

## Migrate an Iceberg table to Azure Data Lake Storage

This section shows you how to migrate an existing Iceberg table from Blob Storage to Data Lake Storage in Azure.

Note

If you haven’t created your table yet, you can create your table in Data Lake Storage by using a catalog integration with vended credentials or
by configuring an external volume that uses Data Lake Storage.

You might want to perform
this migration so that the table is interoperable with remote catalogs that are only configured to use Data Lake Storage
in Azure. For more information, see [Enable interoperability with remote catalogs that use Data Lake Storage](/user-guide/tables-iceberg-configure-external-volume-azure#label-tables-iceberg-configure-external-volume-azure-catalog-compatibility).

To migrate an Iceberg table to Azure Data Lake Storage, follow these steps:

1. Configure a new external volume that is connected to Data Lake Storage.

   To configure this external volume, for the STORAGE\_BASE\_URL parameter, specify a URL that points to the `dfs.core.windows.net` endpoint. For more information, see
   [Configure an external volume for Azure](/user-guide/tables-iceberg-configure-external-volume-azure).

   Copy code

   ```
   CREATE EXTERNAL VOLUME exvoldfs
     STORAGE_LOCATIONS =
    (
      (
        NAME = 'my-azure-northeurope'
        STORAGE_PROVIDER = 'AZURE'
        STORAGE_BASE_URL = 'azure://exampleacct.dfs.core.windows.net/my_container_northeurope/'
        AZURE_TENANT_ID = 'a123b4c5-1234-123a-a12b-1a23b45678c9'
      )
    );
   ```
2. Create an external stage for loading data from your existing table in Blob Storage.

   To create this external stage, for the URL parameter, specify the base location for your table that is stored in Blob Storage, such as
   `azure://myaccount.blob.core.windows.net/container/my_iceberg_table.<randomId>`. For more information, see [CREATE STAGE](/sql-reference/sql/create-stage).
3. Recreate your table in Data Lake Storage by creating a new table in Data Lake Storage and loading this table with the data from your table
   in Blob Storage. For examples, see the following sections:

   - [Example: Load Iceberg-compatible Parquet files](/user-guide/tables-iceberg-load#label-tables-iceberg-load-add-files-copy-example)
   - [Example: Load Iceberg-compatible Parquet files into the table created with INFER\_SCHEMA function](/user-guide/tables-iceberg-load#label-tables-iceberg-load-infer-schema-example)

   Important

   - When you create your table in Data Lake Storage, you must specify the name of your external volume that is connected to Data Lake Storage.
     To specify this external volume, use the EXTERNAL\_VOLUME parameter of your CREATE ICEBERG
     TABLE statement.
   - When you load data from your table in Blob Storage into your Iceberg table in Data lake Storage, you must
     specify the name of your external stage that references the data files for your table in Blob Storage. To specify this external
     stage, use the FROM … parameter of your COPY INTO statement.
