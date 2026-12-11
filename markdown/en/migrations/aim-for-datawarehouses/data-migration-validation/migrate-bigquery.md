# Migrating Data from Google BigQuery

This page covers Google BigQuery-specific setup for [Data migration](./data-migration). For workflow and Worker field definitions, see [Data migration configuration reference](../manual-migration/data-migration-configuration-reference).

## Prerequisites

- **Worker client**: The Worker image includes the `google-cloud-bigquery` client. You don’t install an ODBC or JDBC driver.
- **Authentication**: A Google Cloud service-account key file, or Application Default Credentials on the Worker host. On Snowpark Container Services, only a service-account key works, and it is passed as a Snowflake secret. See [Google BigQuery](../manual-migration/manual-spcs-worker-setup#google-bigquery).
- **Worker on Snowpark Container Services**: `scai data worker setup` creates the BigQuery Worker service from a connection added with `scai connection add-bigquery --auth service-account`. It refuses Application Default Credentials, because the container has no metadata server to read them from. It reads the service-account key file, refuses a file that isn’t a `service_account` key or is larger than 64 KiB, and stores the key base64-encoded in a Snowflake secret that the service mounts as `BIGQUERY_CREDENTIALS_JSON_BASE64`. A deployed Worker bound to another Google Cloud project is refused: rerun with `--yes` to drop and recreate it, or pass `--service-name` to create a separate Worker. To create the service by hand instead, see [Google BigQuery](../manual-migration/manual-spcs-worker-setup#google-bigquery).
- **Network**: The Worker must reach the BigQuery API. A Worker on Snowpark Container Services needs an external access integration that allows the BigQuery hosts. See [Deploying workers](./deploy-workers).
- **Privileges**: Read access on the dataset and permission to run query jobs in the billing project. `export_data` also needs write access to the GCS prefix. See [Google BigQuery](./required-privileges#google-bigquery).

## Authentication

The Worker authenticates to BigQuery in one of two ways:

| Method | How to configure it | When to use it |
| --- | --- | --- |
| Service-account key | Set `credentials_file` to the path of a service-account JSON key (`"type": "service_account"`). | Any Worker. It is the only method that works on Snowpark Container Services, where you pass the key as a Snowflake secret. |
| Application Default Credentials | Omit `credentials_file`. The Google client then looks for credentials on the Worker host, for example through `GOOGLE_APPLICATION_CREDENTIALS` or `gcloud auth application-default login`. | A Worker on your own host that already has Google credentials. |

Expand

Show lessSee more

Either identity needs the IAM roles in [Google BigQuery](./required-privileges#google-bigquery): read access on the dataset and permission to run query jobs in `project_id`. `export_data` also needs write access to the GCS prefix.

## Connectivity and extraction

`project_id` is the Google Cloud project that runs the query jobs and is billed for them. `dataset` is the default dataset. `location` is the BigQuery job location, and defaults to `US`. Set it to the location of the dataset you read.

Copy code

```
[connections.source.bigquery]
project_id = "my-gcp-project"
dataset = "sales"
location = "US"
credentials_file = "/secrets/bigquery-sa.json"
```

When `credentials_file` is omitted, the Worker uses Application Default Credentials. Set `query_labels` (`"name=value;name2=value2"`) to tag every query job so you can find the migration’s jobs in `INFORMATION_SCHEMA.JOBS`. Set `maximum_bytes_billed` to a positive number of bytes to cap every query job: BigQuery fails a job that would read more than that, instead of running it. Use it as a safety net against a full scan of a large table. It is a Worker TOML key only, with no container environment variable.

In the workflow, `source.databaseName` is the project and `source.schemaName` is the dataset. The `source` block also accepts `projectName` and `datasetName` as aliases of `databaseName` and `schemaName`:

Copy code

```
source:
  projectName: my-gcp-project
  datasetName: sales
  tableName: customers
```

AIM DMV accepts two extraction strategies:

| Strategy | When to use |
| --- | --- |
| `regular` | Default when the workflow omits a strategy. The Worker runs the query through the BigQuery API, writes Parquet locally, and uploads it to a Snowflake internal stage. Doesn’t need GCS. |
| `export_data` | Recommended for large tables when you have a GCS bucket and a Snowflake external stage on the same prefix. BigQuery `EXPORT DATA` writes Parquet to GCS, and Snowflake loads it from the external stage. The rows don’t pass through the Worker. |

Expand

Show lessSee more

BigQuery doesn’t support `cloud_direct`.

**Workflow example:**

Copy code

```
tables:
  - source:
      databaseName: my-gcp-project
      schemaName: sales
      tableName: customers
    target:
      databaseName: TARGET_DB
      schemaName: PUBLIC
      tableName: CUSTOMERS
    columnNamesToPartitionBy:
      - customer_id
```

### Using EXPORT DATA

Add the GCS bucket to the Worker connection:

Copy code

```
[connections.source.bigquery]
project_id = "my-gcp-project"
dataset = "sales"
location = "US"
credentials_file = "/secrets/bigquery-sa.json"
export_data_gcs_bucket = "my-migration-bucket"
export_data_gcs_prefix = "bigquery-exports"
```

| Property | Description |
| --- | --- |
| `export_data_gcs_bucket` | Required for `export_data`. GCS bucket, without `gs://`. |
| `export_data_gcs_prefix` | Optional. Path prefix inside the bucket. |
| `export_data_file_format` | Optional. `parquet` (default) or `csv`. |
| `export_data_overwrite` | Optional. Defaults to `true`, so a rerun replaces earlier files under the same path. |

Expand

Show lessSee more

Then point the workflow at a Snowflake external stage whose URL covers that bucket and prefix:

Copy code

```
extraction:
  strategy: export_data
  externalStage: TARGET_DB.PUBLIC.GCS_EXPORT_STAGE
```

You can also name the bucket and prefix in the workflow, with these top-level keys:

| Property | Description |
| --- | --- |
| `exportDataGcsBucket` | BigQuery only. GCS bucket, without `gs://`, that `EXPORT DATA` writes to. |
| `exportDataGcsPrefix` | BigQuery only. Optional path inside `exportDataGcsBucket`. Don’t include `gs://`. Leading and trailing slashes are stripped. When omitted, files land under the bucket root plus the relative path. Needs `exportDataGcsBucket`. |

Expand

Show lessSee more

For example:

Copy code

```
exportDataGcsBucket: my-migration-bucket
exportDataGcsPrefix: bigquery-exports
```

`scai data migrate generate-config` writes these keys when you pass `--export-data-gcs-bucket` and, optionally, `--export-data-gcs-prefix`. On a source other than BigQuery, either option fails with error `DMG0054`. `--export-data-gcs-prefix` without `--export-data-gcs-bucket` fails with error `DMG0055`. When `scai data migrate start` runs the Worker on your own host, it copies the keys into `export_data_gcs_bucket` and `export_data_gcs_prefix` in the Worker’s `[connections.source.bigquery]` section, replacing the values there. A Worker on Snowpark Container Services doesn’t read them from the workflow: set `EXPORT_DATA_GCS_BUCKET` and `EXPORT_DATA_GCS_PREFIX` in its service specification. See [Google BigQuery](../manual-migration/manual-spcs-worker-setup#google-bigquery).

`scai data doctor` fails when a workflow uses `export_data` and names no bucket, either as `exportDataGcsBucket` in the workflow or as `export_data_gcs_bucket` in the Worker configuration. Without it, the extraction task fails after the workflow has started. The check reads the bucket name only, so it doesn’t prove the service account can write to the bucket.

The identity that runs the BigQuery job needs `storage.objects.create` and `storage.objects.delete` on the prefix. The Snowflake GCS service account from `DESC STORAGE INTEGRATION` needs access to the same prefix, with the roles listed in the page linked below. Stage URLs often use `gcs://` while the Worker uses `gs://`. Both refer to the same bucket. See [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam).

### Set up the GCS bucket and external stage

`export_data` needs four things to line up: the bucket and prefix the Worker writes to, the URL of the Snowflake external stage, the `STORAGE_ALLOWED_LOCATIONS` of the storage integration behind that stage, and the `externalStage` the workflow names. Two different Google identities touch the bucket:

| Identity | Used by | Needs |
| --- | --- | --- |
| The BigQuery service account (the Worker’s `credentials_file`) | `EXPORT DATA` writes | Create objects under the prefix |
| The Snowflake GCS service account that `DESC STORAGE INTEGRATION` returns | `LIST @stage` and the load | `storage.buckets.get`, `storage.objects.get`, `storage.objects.list`, and `storage.objects.delete`, for example `roles/storage.objectAdmin`. See [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam) |

Expand

Show lessSee more

1. **Create the bucket.** Reserve a prefix for migration data, such as `data-migration/bigquery/`. The Worker writes under `<prefix>/task_results/workflows/<workflow_id>/`.

   Copy code

   ```
   gcloud storage buckets create gs://my-migrations-bucket \
     --project=my-gcp-project \
     --location=US \
     --uniform-bucket-level-access
   ```
2. **Let the BigQuery service account write.** The same account also needs `roles/bigquery.jobUser` and read access to the source dataset.

   Copy code

   ```
   gcloud storage buckets add-iam-policy-binding gs://my-migrations-bucket \
     --member="serviceAccount:bigquery-migration-export@my-gcp-project.iam.gserviceaccount.com" \
     --role="roles/storage.objectCreator"
   ```

   `EXPORT DATA` replaces earlier files under the same path when `export_data_overwrite` is `true`. That is the default, and it also needs `storage.objects.delete`. See [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam).
3. **Create the storage integration and the external stage in Snowflake.** The integration’s allowed location and the stage URL both cover the prefix the Worker writes to:

   Copy code

   ```
   CREATE OR REPLACE STORAGE INTEGRATION gcs_migration_int
     TYPE = EXTERNAL_STAGE
     STORAGE_PROVIDER = 'GCS'
     ENABLED = TRUE
     STORAGE_ALLOWED_LOCATIONS = ('gcs://my-migrations-bucket/data-migration/bigquery/');

   CREATE OR REPLACE FILE FORMAT TARGET_DB.PUBLIC.PARQUET_FF TYPE = PARQUET;

   CREATE OR REPLACE STAGE TARGET_DB.PUBLIC.GCS_EXPORT_STAGE
     STORAGE_INTEGRATION = gcs_migration_int
     URL = 'gcs://my-migrations-bucket/data-migration/bigquery/'
     FILE_FORMAT = TARGET_DB.PUBLIC.PARQUET_FF;

   GRANT USAGE ON INTEGRATION gcs_migration_int TO ROLE <migration_role>;
   ```
4. **Let Snowflake read the bucket.** Run `DESC STORAGE INTEGRATION gcs_migration_int;` and copy `STORAGE_GCS_SERVICE_ACCOUNT`. Grant that account access to the bucket, with the roles in [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam), for example:

   Copy code

   ```
   gcloud storage buckets add-iam-policy-binding gs://my-migrations-bucket \
     --member="serviceAccount:<STORAGE_GCS_SERVICE_ACCOUNT>" \
     --role="roles/storage.objectAdmin"
   ```
5. **Point the Worker and the workflow at the same location.** In the Worker, set `export_data_gcs_bucket = "my-migrations-bucket"` and `export_data_gcs_prefix = "data-migration/bigquery"`. In the workflow, set `extraction.strategy: export_data` and `extraction.externalStage: TARGET_DB.PUBLIC.GCS_EXPORT_STAGE`.

After the first table extracts, run `LIST @TARGET_DB.PUBLIC.GCS_EXPORT_STAGE;`. You should see Parquet files under `task_results/workflows/`.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `LIST @stage` fails with a 403 on `storage.objects.list` | The Snowflake service account has no access on the bucket | Grant it the roles in [Google Cloud Storage](./required-privileges#l3-extraction-gcs-iam) |
| `EXPORT DATA` fails with a permission error | The BigQuery service account can’t create or delete objects under the prefix | Grant `storage.objectCreator`, plus delete access when `export_data_overwrite` is `true` |
| The stage lists no files after a successful export | The bucket or prefix differs between the Worker, the stage URL, and `STORAGE_ALLOWED_LOCATIONS` | Make the three match |
| A Snowflake error about the integration | The migration role lacks `USAGE` on the integration | `GRANT USAGE ON INTEGRATION gcs_migration_int TO ROLE <migration_role>` |

Expand

Show lessSee more

### Identifiers

BigQuery identifiers are case-preserving. Quoted identifiers use backticks. The fully qualified name is `project.dataset.table`.

A `whereClauseCriteria` value is BigQuery SQL, written against the stored names:

Copy code

```
whereClauseCriteria: 'order_date >= DATE "2024-01-01"'
```

### Partition keys

Use a monotonic integer key, or a date or timestamp with a narrow range. Omitting `columnNamesToPartitionBy` extracts the table as one partition.

If the key is omitted and inference runs, AIM DMV picks, in order: the clustering columns, the primary-key constraint columns, then the first non-Boolean column.

These types can’t be a partition key, because BigQuery can’t sort them: `ARRAY`, `STRUCT`, `JSON`, and `GEOGRAPHY`.

#### Partition keys and bytes billed

On-demand BigQuery bills every byte a query reads. A range filter on the partition key (`WHERE key BETWEEN ...`) only reduces that bill when BigQuery can prune on that column. When it can’t, each of the N partition queries scans the whole table, and you pay for N full scans.

AIM DMV checks the table’s metadata before it splits the extract. It keeps the range partitions when the first partition key is one of these:

- The column the table is partitioned on.
- The first clustering column.

Otherwise it extracts the table as one unit, with one `EXPORT DATA` or one query, and logs a warning. Data validation applies the same rule to its L2 and L3 partitions. See [Validating Data from Google BigQuery](./validate-bigquery). So `columnNamesToPartitionBy` on a column that the table isn’t partitioned or clustered on doesn’t speed up the extract, and it doesn’t multiply the cost either. A pseudo-column such as `_PARTITIONTIME` can’t be a partition key, so name a real column. To extract a large table in parallel, recreate it with `PARTITION BY` or `CLUSTER BY` on that column first.

### Incremental sync

Google BigQuery supports [incremental sync](../manual-migration/data-migration-configuration-reference#synchronizationstrategy-model) with both the `watermark` and `checksum` strategies.

The default checksum fingerprints each row with `FARM_FINGERPRINT` and combines the fingerprints with `BIT_XOR`. Two identical rows cancel each other out, so adding or removing a pair of duplicate rows isn’t detected. For tables that can hold duplicate rows, use a watermark column or a custom `checksumExpression`. See [Changes a checksum may not detect](../manual-migration/data-migration-configuration-reference#changes-a-checksum-may-not-detect).

### Iceberg targets

You can land BigQuery tables in **Apache Iceberg™** tables on Snowflake. Set `target.tableType` to `"iceberg"` and supply `target.icebergConfig`. Iceberg targets require the `export_data` extraction strategy with Parquet output. Set `exportDataGcsBucket` (and `exportDataGcsPrefix` when you use one) on the workflow, and point `extraction.externalStage` at `gcs://<exportDataGcsBucket>/<exportDataGcsPrefix>/`. Spec v2 compatible, spec v3 compatible, and spec v3 native profiles are supported, with `loadMode: ADD_FILES_COPY` or `FULL_INGEST`. On spec v3 native, `TIMESTAMP` and `DATETIME` become `TIMESTAMP_NTZ(6)`. See [Apache Iceberg™ tables (spec v2 and v3)](./iceberg).

## Data type mappings

When `NUMERIC` or `DECIMAL` has a precision, the target is `NUMBER` with that precision and scale. When `STRING(n)` or `BYTES(n)` has a length, the target keeps that length.

| BigQuery type | Snowflake type | Supported for migration | Notes |
| --- | --- | --- | --- |
| `INT64`, `INT`, `INTEGER`, `SMALLINT`, `BIGINT`, `TINYINT`, `BYTEINT` | `INT` | Yes |  |
| `NUMERIC`, `DECIMAL` | `NUMBER(p,s)` | Yes |  |
| `BIGNUMERIC`, `BIGDECIMAL` | `DECFLOAT` or `NUMBER(p,s)` | Yes | A bare `BIGNUMERIC` becomes `DECFLOAT`. `BIGNUMERIC(p,s)` becomes `NUMBER(p,s)`, with precision clamped to 38. Extracted as text, so no digits are lost in transit |
| `FLOAT64` | `FLOAT` | Yes |  |
| `BOOL` | `BOOLEAN` | Yes |  |
| `STRING` | `VARCHAR` | Yes | `STRING(n)` becomes `VARCHAR(n)` |
| `BYTES` | `BINARY` | Yes | `BYTES(n)` becomes `BINARY(n)` |
| `DATE` | `DATE` | Yes |  |
| `TIME` | `TIME` | Yes |  |
| `DATETIME` | `TIMESTAMP_NTZ` | Yes | Extracted as ISO 8601 text with microseconds |
| `TIMESTAMP` | `TIMESTAMP_TZ` | Yes | Extracted as ISO 8601 text in UTC with microseconds |
| `JSON` | `VARIANT` | Yes | Extracted as JSON text |
| `STRUCT` | `VARIANT` | Yes | Extracted as JSON text |
| `ARRAY` | `ARRAY` | Yes | Extracted as JSON text |
| `GEOGRAPHY` | `GEOGRAPHY` | Yes | Extracted as WKT |
| `INTERVAL` | `INTERVAL DAY TO SECOND` or `VARCHAR` | Yes | Follows `intervalHandling`. With `"interval"` (the default), the value becomes `INTERVAL DAY TO SECOND`, and the year and month fields fold into days as 30-day months. With `"varchar"`, it is extracted as the canonical interval text (`Y-M D H:M:S[.F]`). The text can exceed 30 characters, so the target is unbounded |
| `RANGE<DATE>`, `RANGE<DATETIME>`, `RANGE<TIMESTAMP>` | `VARCHAR` | Yes | Extracted as text in the form `[start, end)` |

Expand

Show lessSee more

`ARRAY` and `STRUCT` values are extracted as JSON text, and an `INT64` above 2^53 stays a JSON number, so it keeps every digit. When the value holds a `NUMERIC` or `BIGNUMERIC`, that decimal is written as a JSON string, so it keeps every digit too. A `NULL` array arrives as `[]`.

Before a run, `scai data doctor` reads the catalog and fails when a table has a bare `BIGNUMERIC` or `BIGDECIMAL` column. A bare declaration maps to `DECFLOAT`, which keeps 38 significant digits, so a 76-digit value loses the rest. Declare the column as `BIGNUMERIC(p,s)` within the Snowflake `NUMBER` limits (precision up to 38, scale up to 37), or set an explicit target type.

A BigQuery `INTERVAL` can mix year-month and day-time fields. The default `"interval"` keeps a native interval column but loses calendar-accurate year-month precision, so choose `"varchar"` when you need the original text. See [INTERVAL data type handling](../manual-migration/data-migration-configuration-reference#interval-data-type-handling). An Apache Iceberg™ target stores `INTERVAL` as `VARCHAR` whatever `intervalHandling` says.

To keep a different target type, set `columnTypeMappings` or a `customColumnTransforms` target type in the workflow. A type you choose wins over the `DECFLOAT` default for `BIGNUMERIC`.

## Platform-specific considerations

- The Worker uses the pre-installed `google-cloud-bigquery` client. No ODBC install.
- Authenticate with a service-account key or Application Default Credentials. On Snowpark Container Services, use the base64 secret `BIGQUERY_CREDENTIALS_JSON_BASE64`.
- On Snowpark Container Services the Worker builds `[connections.source.bigquery]` from environment variables. See [Worker container: Google BigQuery](../manual-migration/data-migration-configuration-reference#worker-container-bigquery).
- `regular` is the default extract. Use `export_data` when a GCS bucket and a matching external stage are available. `cloud_direct` isn’t supported.
- Query jobs run and are billed in `project_id`.
- `ARRAY`, `STRUCT`, `JSON`, and `GEOGRAPHY` can’t be the partition column.
- `INTERVAL` follows `intervalHandling`. The default folds the year and month fields into days.
- A bare `BIGNUMERIC` lands in `DECFLOAT`, and `scai data doctor` flags it before the run.
- A partition key splits the extract only when it is the table’s partitioning column or first clustering column. See [Partition keys and bytes billed](#partitions-and-bytes-billed).
- `export_data` needs the GCS bucket and external stage set up first. See [Set up the GCS bucket and external stage](#export-data-gcs-setup).
- Checksum sync doesn’t detect a change that adds or removes a pair of identical rows.
- **Anti-locking**: BigQuery reads don’t take locks, so no hint is added.

**Prompt:**

Copy code

```
Set up Google BigQuery data migration for my project, and use export_data with my GCS bucket and external stage
```

## Related content

- [Data migration](./data-migration)
- [Validating Data from Google BigQuery](./validate-bigquery)
- [Required privileges](./required-privileges#google-bigquery)
- [Deploying workers](./deploy-workers)
- [BigQuery translation reference](../code-conversion/translation-references/bigquery/README)
- [Manual Migration: Data migration](../manual-migration/data-migration)
