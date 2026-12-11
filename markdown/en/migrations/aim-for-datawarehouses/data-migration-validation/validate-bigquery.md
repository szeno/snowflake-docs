# Validating Data from Google BigQuery

This page covers Google BigQuery-specific setup for [Data validation](./data-validation). For workflow field definitions, see [Data validation configuration reference](../manual-migration/data-validation-configuration-reference).

## Prerequisites

- **Worker client**: Same pre-installed `google-cloud-bigquery` client as [Migrating Data from Google BigQuery](./migrate-bigquery). You don’t install an ODBC or JDBC driver.
- **Authentication**: A service-account key file or Application Default Credentials, the same as migration.
- **Worker path**: Google BigQuery validation runs on the Worker. It doesn’t use the local in-process validation engine. Asking for it fails before validation starts with error `DVL0008`, which points you to the Worker.
- **Live BigQuery access** for L1 and L2. Schema and metrics validation always run SQL against BigQuery.
- **L3 object storage (Recommended)**: Use **EXPORT DATA** (`extraction.strategy: export_data`) so signatures land on **GCS**, with the same Worker `export_data_*` TOML and Snowflake external stage as migration. To create the bucket, the storage integration, and the stage, see [Set up the GCS bucket and external stage](./migrate-bigquery#export-data-gcs-setup). See [Object storage backends](../manual-migration/data-validation-configuration-reference#l3-extraction-object-storage) and [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam).
- **Privileges**: Read access on the dataset and `bigquery.jobs.create` in the billing project. See [Google BigQuery](./required-privileges#google-bigquery).

## Connectivity

Reuse `[connections.source.bigquery]` Worker TOML from data migration:

Copy code

```
[connections.source.bigquery]
project_id = "my-gcp-project"
dataset = "sales"
location = "US"
credentials_file = "/secrets/bigquery-sa.json"
export_data_gcs_bucket = "my-migration-bucket"
export_data_gcs_prefix = "bigquery-validation"
```

Set `sourcePlatform: bigquery` in the validation workflow YAML.

Row validation supports `export_data` and `regular`. With a GCS bucket, prefer `export_data` and set `extraction.externalStage` to a stage on the same prefix. Without a bucket, `regular` extracts the signatures through the Worker to the internal stage. `cloud_direct` isn’t supported. See [L3 extraction](../manual-migration/data-validation-configuration-reference#l3-extraction).

**Example workflow excerpt:**

Copy code

```
sourcePlatform: bigquery
targetDatabase: TARGET_DB
schemaMappings:
  sales: PUBLIC
validationConfiguration:
  schemaValidation: true
  metricsValidation: true
  rowValidation: false
  extraction:
    strategy: export_data
    externalStage: TARGET_DB.PUBLIC.GCS_EXPORT_STAGE
tables:
  - fullyQualifiedName: sales.customers
    columnNamesToPartitionBy:
      - customer_id
  - fullyQualifiedName: sales.orders
    columnNamesToPartitionBy:
      - order_id
    validationConfiguration:
      rowValidation: true
```

## Data type mappings

The target types are the same as [Migrating Data from Google BigQuery](./migrate-bigquery#data-type-mappings). L3 compares each value in a canonical text form, so the notes below describe how a value has to match.

| BigQuery type | Snowflake type | Supported for validation | Notes |
| --- | --- | --- | --- |
| `INT64` and its aliases | `INT` | Yes |  |
| `NUMERIC`, `DECIMAL` | `NUMBER(p,s)` | Yes | Compared at the column’s scale |
| `BIGNUMERIC`, `BIGDECIMAL` | `DECFLOAT` or `NUMBER(p,s)` | Yes | A `DECFLOAT` target is compared as exact decimal text. A value past 38 digits is a mismatch. Precision above 38 or scale above 37 is an L1 warning, not a failure |
| `FLOAT64` | `FLOAT` | Yes | Compared as the IEEE-754 value. A difference that survives in the binary value is a mismatch |
| `BOOL` | `BOOLEAN` | Yes |  |
| `STRING` | `VARCHAR` | Yes |  |
| `BYTES` | `BINARY` | Yes | Compared as uppercase hex |
| `DATE` | `DATE` | Yes |  |
| `TIME` | `TIME` | Yes | Compared at the fractional precision both sides keep |
| `DATETIME` | `TIMESTAMP_NTZ` | Yes |  |
| `TIMESTAMP` | `TIMESTAMP_TZ` | Yes | Compared as the UTC instant |
| `JSON`, `STRUCT`, `ARRAY` | `VARIANT`, `ARRAY` | Yes | Compared as JSON text with object keys sorted, so key order doesn’t cause a mismatch |
| `GEOGRAPHY` | `GEOGRAPHY` | Yes | Compared as WKT, with spacing differences between BigQuery and Snowflake removed |
| `INTERVAL` | `INTERVAL DAY TO SECOND` or `VARCHAR` | Yes | Follows `intervalHandling`, which must match the value the table was migrated with. `"interval"` (the default) compares as a native interval, and `"varchar"` compares as text |
| `RANGE<DATE>`, `RANGE<DATETIME>`, `RANGE<TIMESTAMP>` | `VARCHAR` | Yes | Compared as the `[start, end)` text |

Expand

Show lessSee more

Numeric values with more than 28 integer digits can’t be rendered in the shared comparison format and report as a mismatch. This limit applies to every source platform.

## Validation levels

| Level | Google BigQuery behavior |
| --- | --- |
| L1 schema | Compares the mapped Snowflake type. BigQuery doesn’t expose numeric precision and scale as columns, so AIM DMV parses them from the declared type. |
| L2 metrics | Column metrics for every mapped type, including `JSON`, `STRUCT`, `ARRAY`, `GEOGRAPHY`, and `INTERVAL`. |
| L3 rows | Supported, including hybrid mode: a row hash, then cell drill-down only where the hash mismatches. `FLOAT64` uses IEEE-754. A `DECFLOAT` target uses exact decimal text. |

Expand

Show lessSee more

## Platform-specific considerations

- Reuse the same `[connections.source.bigquery]` Worker block as migration.
- Use the same `intervalHandling` as the migration for each table with an `INTERVAL` column. A mismatch gives false `MISMATCH` results. See [INTERVAL data type handling](../manual-migration/data-validation-configuration-reference#interval-data-type-handling).
- Set `sourcePlatform: bigquery`.
- Schema, metrics, and row validation are all available. Ask for row validation per table.
- Prefer `export_data` for row validation when a GCS bucket and a matching external stage exist. Otherwise use `regular`.
- Tables, table clones, and table snapshots validate as tables. Views and materialized views validate as views, so supply their keys as described in [Keys for source views](../manual-migration/data-validation-configuration-reference#keys-for-source-views). Temporary tables aren’t in the dataset, so they’re treated as missing, and external tables aren’t supported. See [How catalog kinds are classified](../manual-migration/data-validation-configuration-reference#how-catalog-kinds-are-classified).
- Validation queries run and are billed in `project_id`. The L2 and L3 partitions follow the same rule as migration: they split the table only when the first partition key is the table’s partitioning column or its first clustering column, and otherwise run as one unit, so validation doesn’t repeat a full scan for every partition. See [Partition keys and bytes billed](./migrate-bigquery#partitions-and-bytes-billed). To cap what a query can read, set `maximum_bytes_billed` in the Worker block. Set `location` in the Worker block to the location of the dataset.
- BigQuery doesn’t enforce primary key or unique constraints. The columns in `indexColumnList` align rows between the source and the target for L3, so confirm they are unique in the source. Rows that share a key can’t be aligned reliably.
- Before a run, `scai data doctor` fails when a table has a bare `BIGNUMERIC` or `BIGDECIMAL` column, because it maps to `DECFLOAT`, which keeps 38 significant digits. Declare `BIGNUMERIC(p,s)` within the Snowflake `NUMBER` limits, or set an explicit target type.
- **Apache Iceberg™ targets**: Schema, metrics, and row validation run on tables migrated to Iceberg. Declare the same `tableType` and `icebergConfig` profile the migration used. Row validation compares timestamps and other values as `EXPORT DATA` wrote them, so a `VARCHAR` timestamp column compares as ISO text with six fractional digits. See [Validating spec v2 and spec v3 tables](./iceberg#validating-spec-v2-and-spec-v3-tables).
- **Anti-locking**: BigQuery reads don’t take locks, so no hint is added.

**Prompt:**

Copy code

```
Run cloud data validation for my BigQuery tables, with schema and metrics validation on all tables and row-level validation on orders using export_data
```

## Related content

- [Data validation](./data-validation)
- [Migrating Data from Google BigQuery](./migrate-bigquery)
- [Required privileges](./required-privileges#google-bigquery)
- [BigQuery translation reference](../code-conversion/translation-references/bigquery/README)
- [Manual Migration: Data validation](../manual-migration/data-validation)
