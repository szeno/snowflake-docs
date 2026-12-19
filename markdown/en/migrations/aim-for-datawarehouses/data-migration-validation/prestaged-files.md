# Loading files you extracted yourself

Some teams already export their tables to a bucket with their own tools. With the `prestaged` extraction strategy, AIM DMV loads those files into native Snowflake tables. It doesn’t read the source. For each table, it lists the files under your external stage, infers their schema, creates the target table when it doesn’t exist, and runs `COPY INTO`.

AIM DMV runs no extraction for a `prestaged` table. The workflow still names a source platform, and each table still names its `source` database, schema and table, because AIM DMV identifies the table by them.

## Before you begin

1. Export each table to its own prefix in your bucket as Parquet files.
2. Create a [storage integration](https://docs.snowflake.com/en/user-guide/data-load-s3-config-storage-integration) and an [external stage](https://docs.snowflake.com/en/sql-reference/sql/create-stage) over the bucket. AIM DMV doesn’t create them. It only checks that the stage exists.
3. Grant the migration role `USAGE` on the stage, and make sure the role can run `DESC STAGE` and `LIST` on it. AIM DMV reads the stage’s `URL` to find each table’s files.

Copy code

```
CREATE STAGE LANDING_DB.RAW.S3_EXPORT_STAGE
  URL = 's3://my-bucket/'
  STORAGE_INTEGRATION = my_s3_integration;
```

## Lay out the files

Put each table’s files under one prefix, and write a ready marker last:

```
s3://my-bucket/exports/2026-11-17/orders/
    part-0000.parquet
    part-0001.parquet
    region=eu/part-0002.parquet     # files in sub-prefixes load too
    _SUCCESS                        # or manifest.json, written last
```

- **Data files** are Parquet (`.parquet` or `.parq`, optionally gzip-compressed). Every data file under the prefix, including files in sub-prefixes, loads in one `COPY INTO`.
- **The ready marker** is a file named `_SUCCESS` or `manifest.json` at the top level of the prefix. Write it after every data file is complete. Until it’s there, the table’s load fails with an error that tells you to add it, so AIM DMV never loads a half-written export. A marker in a sub-prefix, such as `region=eu/_SUCCESS`, doesn’t count.
- AIM DMV doesn’t read the contents of `manifest.json`. It only marks the files as ready.
- A prefix that has a marker and no data files completes the table with 0 rows.
- AIM DMV never deletes your files. Its cleanup removes only the folders it writes itself, which is why your `path` can’t be under `task_results/` or `identity_state/`.

## Configure the workflow

Set `extraction.strategy` to `prestaged` and `extraction.externalStage` to your stage, on `defaultTableConfiguration` so every table inherits them, or on a single table. Set `extraction.path` when a table’s files aren’t under a prefix named after the source table.

| Field | Required | Description |
| --- | --- | --- |
| `strategy` | Yes | `"prestaged"`. |
| `externalStage` | Yes | The external stage over your bucket, as `@DATABASE.SCHEMA.STAGE`. |
| `path` | No | The prefix under the stage that holds the table’s files. Defaults to the source table name, so the files are read from `<stage>/<tableName>/`. The path can’t be the stage root, can’t start with `task_results/` or `identity_state/` (folders AIM DMV writes to and removes on its stages), and can’t contain whitespace, quotes, backslashes or semicolons. If the source table name contains any of those characters, such as `Order Details` or a quoted `"Orders"`, you must set `path`. |

Expand

Show lessSee more

The following workflow loads `customers` from `@LANDING_DB.RAW.S3_EXPORT_STAGE/customers/` and `orders` from a dated export prefix:

Copy code

```
sourcePlatform: sqlserver
defaultTableConfiguration:
  source:
    databaseName: sales
    schemaName: dbo
  target:
    databaseName: TARGET_DB
    schemaName: SALES
  extraction:
    strategy: prestaged
    externalStage: "@LANDING_DB.RAW.S3_EXPORT_STAGE"
tables:
  - source:
      tableName: customers
    target:
      tableName: CUSTOMERS
  - source:
      tableName: orders
    target:
      tableName: ORDERS
    extraction:
      path: exports/2026-11-17/orders/
```

To load only some tables from files and extract the rest from the source, set `prestaged` on those tables only:

Copy code

```
tables:
  - source:
      tableName: orders
    target:
      tableName: ORDERS
    extraction:
      strategy: prestaged
      externalStage: "@LANDING_DB.RAW.S3_EXPORT_STAGE"
      path: exports/orders/
```

Starting a migration that includes `prestaged` tables isn’t available from `scai data migrate start` yet. Support for launching it from `scai` is coming in a later release.

## Choose the target types

AIM DMV infers the schema from the Parquet files with `INFER_SCHEMA`. It reads the first 1000 data files in path order, so every file of a table should share one schema. When the target table doesn’t exist, AIM DMV creates it with the inferred Snowflake types.

To use other types, create the target table before you run the migration. The load then casts the files’ columns to the table’s columns. `columnNameMappings` and `excludeSourceColumns` work as for any other table.

## Limitations

A `prestaged` table can’t set options that need the source. Each of the following fails workflow validation when the migration starts:

- `synchronization` other than `none`
- `loading.strategy: snowpipe`
- `columnTypeMappings` (there are no source types; create the target table instead)
- `whereClauseCriteria`
- `continueIdentityColumns`
- `loadSegmentation`
- `escapeBcpTerminators`
- `replacePartitions`
- `ignoreTargetCheckConstraints`

A workflow with `preflight: true` can’t include a `prestaged` table either.

Also:

- Only Parquet files are supported. A prefix with CSV or other data files fails with an error.
- Only native Snowflake targets are supported. A `prestaged` table with an Apache Iceberg™ target fails workflow validation; for those, set `sourceDataStage` instead. See [Apache Iceberg™ tables](./iceberg).
- The table loads as a single partition.
- Data validation doesn’t support the `prestaged` strategy.
- Each migration loads what is in the bucket when it starts. AIM DMV doesn’t watch the bucket for new files.

## Related content

- [Extraction strategies](../manual-migration/data-migration-configuration-reference#extraction-strategies)
- [Data migration](./data-migration)
- [Required privileges](./required-privileges)
- [Apache Iceberg™ tables](./iceberg)
