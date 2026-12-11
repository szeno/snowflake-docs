# Data validation configuration reference

This page documents the **validation workflow YAML** and shared **Worker TOML** settings for AIM DMV data validation. For platform-specific prerequisites, connectivity, and data type mappings, see the per-platform pages linked from [Data validation](../data-migration-validation/data-validation).

Tip

If you use the Snowflake AIM Agent for Data Warehouses instead of hand-editing these files, see [Data validation advanced configuration](../data-migration-validation/data-validation-advanced-configuration) for common scenarios and the prompts that generate and adjust this configuration for you.

For SnowConvert AI CLI commands that generate and submit validation workflows, see [Data validation](./data-validation).

Note

Property names in this file are **camelCase** (for example `sourcePlatform`, `fullyQualifiedName`, `validationConfiguration`). This is the format `scai data validate generate-config` produces and `scai data validate start` reads. Keys that don’t match — including snake\_case spellings such as `source_platform` — are **rejected**: the workflow fails validation with an invalid-schema error that names the unrecognized key. When in doubt, generate the file with `scai data validate generate-config` and edit from there.

## Validation workflow file overview

Validation is driven by a single YAML workflow file. Key sections:

| Section | Purpose |
| --- | --- |
| `sourcePlatform` / `targetPlatform` | Source dialect and target (defaults to Snowflake) |
| `validationConfiguration` | Global L1/L2/L3 toggles, thresholds, early stopping, accepted transformations |
| `comparisonConfiguration` | Numeric `tolerance` and `relativeTolerance`, and optional type mapping file |
| `acceptedTransformations` | Global rules for expected source-to-target value pairs (optional) |
| `databaseMappings` / `schemaMappings` | Source-to-target name maps |
| `tables` | Tables to validate, with optional per-table overrides |
| `views` | Same shape as `tables`, for view validation |
| `objects` | Same shape as `tables`, with optional `objectType`; omitting the type triggers runtime detection |

Expand

Show lessSee more

## Top-level object

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `sourcePlatform` | `String` | Yes | Source dialect: `sqlserver`, `azure_synapse`, `azure_synapse_serverless`, `redshift`, `teradata`, `oracle`, `postgresql`, `db2`, `bigquery`, or `snowflake`. |
| `targetPlatform` | `String` |  | Defaults to `Snowflake`. |
| `targetDatabase` | `String` |  | Default target database for tables that don’t specify one. |
| `affinity` | `String` |  | Optional affinity tag that routes this workflow’s tasks to matching Workers. Same matching rules as migration; see [Affinity](./data-migration-configuration-reference#affinity). |
| `validationConfiguration` | `Object` |  | Global validation levels and options. |
| `comparisonConfiguration` | `Object` |  | Numeric tolerances and optional type mapping file. See [Comparison configuration](#comparison-configuration). |
| `acceptedTransformations` | `Array` |  | Global accepted-transformation rules. Merged with per-table rules. |
| `databaseMappings` | `Object` |  | Map of source database names to Snowflake database names. |
| `schemaMappings` | `Object` |  | Map of source schema names to Snowflake schema names. |
| `tables` | `Array` | See note | Table entries to validate. Every entry is validated as a `TABLE`; an `objectType` key on the entry is ignored. |
| `views` | `Array` | See note | View entries using the same shape as `tables`. Every entry is validated as a `VIEW`; an `objectType` key on the entry is ignored. |
| `objects` | `Array` | See note | Entries using the same shape as `tables`, plus an optional `objectType` (`TABLE` or `VIEW`). Omitting `objectType` resolves the type at runtime against the source catalog and the target Snowflake catalog. See [Objects with runtime type detection](#objects-with-runtime-type-detection). |
| `targetPartitionSizeRows` | `Integer` |  | Desired rows per partition. Mutually exclusive with `targetPartitionSizeMb`. |
| `targetPartitionSizeMb` | `Integer` |  | Desired MB per partition. Default is 200 MB when both are omitted. |
| `samplingThresholdRows` | `Integer` |  | Row count at which partition boundary discovery samples the table instead of sorting all of it. Defaults to 100,000,000. See [Partition boundary sampling](#partition-boundary-sampling). |
| `samplingTargetRows` | `Integer` |  | Rows kept in that sample. Defaults to 20,000,000. |
| `useSnowpipeForResults` | `Boolean` |  | When `true` (default), L2/L3 results from Worker-based workflows are ingested via Snowpipe. Snowflake-to-Snowflake workflows ignore this flag and never use Snowpipe. Set it to `false` when the workflow has [accepted transformations](#accepted-transformations); the Snowpipe results path is rejected for them. |
| `queryModifiers` | `QueryModifiers` |  | Optional SQL hints for source queries. Default is unset (no hints). See [Anti-locking and query modifiers](#anti-locking-and-query-modifiers). |
| `intervalHandling` | `String` (`"interval"`, `"varchar"`) |  | How `INTERVAL` columns are compared. Defaults to `"interval"`, matching the target’s native interval type. See [INTERVAL data type handling](#interval-data-type-handling). |
| `targetProfile` | `String` (`"aimv"`) |  | Teradata only. Set `"aimv"` when the targets are tables that AIM for Virtualization created and the migration used `targetProfile: "aimv"`. Case-insensitive. See [Validating AIM for Virtualization tables](#aim-for-virtualization-target-profile). |
| `periodHandling` | `String` (`"period"`, `"varchar"`) |  | Teradata only. How `PERIOD` columns are compared. Defaults to `"period"`. See [PERIOD data type handling](#period-data-type-handling). |
| `hashMd5Function` | `String` |  | Teradata only. The `HASH_MD5` UDF that row validation calls, as `FUNCTION` or `DATABASE.FUNCTION`, so one installation serves every source database. When omitted, `HASH_MD5` resolves in the Worker’s default database. Workflow level only. See [Validating Data from Teradata](../data-migration-validation/validate-teradata). |
| `validationCustomNormalizationRules` | `Array` |  | Preferred, granular normalization overrides by data type, column, or column pattern. See [Customizing normalization and metrics](#customizing-normalization-and-metrics). |
| `validationCustomNormalizations` | `Object` |  | Legacy, workflow-wide overrides for L2/L3 normalization SQL templates, keyed only by data type. See [Customizing normalization and metrics](#customizing-normalization-and-metrics). |
| `validationCustomMetrics` | `Object` |  | Workflow-wide overrides for L2 metric definitions, by data type, by individual source column, or for every source column that matches a rule. See [Custom metrics](#custom-metrics-validationcustommetrics). |
| `validationCustomTypes` | `Object` |  | Workflow-wide overrides for L1 source data type name mapping. See [Customizing normalization and metrics](#customizing-normalization-and-metrics). |
| `validationCustomTypeRules` | `Array` |  | Per-column L1 type overrides, for columns deliberately migrated to a different type. See [Per-column L1 type overrides](#per-column-l1-type-overrides). |
| `defaultTableConfiguration` | `Object` |  | Shared defaults inherited by every table, view, and object entry. Per-entry properties override them, and a nested `synchronization` block is merged field by field. See [Incremental validation](#incremental-validation). |
| `synchronization` | `SynchronizationStrategy` |  | Enables incremental validation, which re-validates only changed partitions. Usually set once under `defaultTableConfiguration`. See [Incremental validation](#incremental-validation). |
| `cleanUpTransientResources` | `String` (`"never"`, `"on-success"`, `"always"`) |  | When to delete this workflow’s intermediate stage files under the validation `TASK_RESULTS` stage. Defaults to `"on-success"`. Underscores are accepted, so `on_success` also works. Set `"never"` to keep the files while debugging. See [Cleaning up transient resources](./data-migration-configuration-reference#cleaning-up-transient-resources). |
| `revalidationRecheckSchema` | `Boolean` |  | Applies only to [re-validation](../data-migration-validation/data-validation#re-validating-what-failed). When `true`, a table whose schema validation failed is re-validated from the start, so L1 runs again. When `false` (default), re-validation reuses the parent workflow’s partitions and re-runs only the failed data partitions, so L1 isn’t checked again. See [Re-validation](#re-validation). |

Expand

Show lessSee more

`tables`, `views`, and `objects` are each individually optional, but the workflow must define **at least one** entry across the three.

### Objects with runtime type detection

The top-level `objects` array is an alternative to `tables` and `views` that lets you list objects without committing to a type. Each entry uses the same shape as a `tables` or `views` entry, plus an optional `objectType`:

- When `objectType` is `TABLE` or `VIEW` (case-insensitive), the entry behaves exactly like the corresponding `tables` or `views` entry. Any other value is rejected when the workflow is created.
- When `objectType` is omitted, AIM DMV reads the object’s type from the source catalog and from the target Snowflake catalog before L1 runs, and checks the pair. See [Source and target object types](#source-and-target-object-types) for which pairs continue and which stop. A stopped object doesn’t affect the other objects in the workflow.

`objectType` is honored only on `objects` entries. On a `tables` or `views` entry, the section decides the type and an `objectType` key is ignored, so `objectType: VIEW` inside `tables` still validates the entry as a table. To validate a view, list it under `views`, or under `objects` with `objectType: VIEW` or no `objectType`.

`tables`, `views`, and `objects` can be combined freely in the same workflow.

## Source and target object types

AIM DMV validates tables and views. It reads each object’s type from the source catalog and from the target Snowflake catalog, and classifies each side as `TABLE`, `VIEW`, or unsupported. An object that the catalog lookup doesn’t find is treated as missing. AIM DMV doesn’t check table subtypes: an object is supported when its catalog kind maps to `TABLE` or `VIEW` in [How catalog kinds are classified](#how-catalog-kinds-are-classified), and unsupported otherwise.

### Supported pairings

The source and target types decide whether validation continues:

| Source | Target | Result |
| --- | --- | --- |
| Table | Table | Validation continues. L1 records the object type as `SUCCESS`. |
| View | View | Validation continues. L1 records the object type as `SUCCESS`. |
| View | Table | Validation continues. L1 records the object type as `WARNING` with the comment “Source view materialized as a Snowflake table.” A warning doesn’t fail L1, so L2 and L3 run when they’re enabled. |
| Table | View | Not supported. The object doesn’t reach L2 or L3. |
| Missing or unsupported | Any | Not supported. The object doesn’t reach L2 or L3. |
| Any | Missing or unsupported | Not supported. The object doesn’t reach L2 or L3. |

Expand

Show lessSee more

Where an unsupported pairing stops depends on how the entry is declared:

- **`objects` entry without `objectType`:** the type check runs before L1, so the object stops before L1, L2, or L3 run. The task error names the problem, for example “Source object type TABLE does not match target object type VIEW”, or “Source object ‘…’ is missing or is not a table or view”.
- **`tables` or `views` entry, or `objects` entry with `objectType`:** L1 runs and records the object type comparison as `FAILURE` (“Source table compared with a Snowflake view.”, or a comment that names the missing or unsupported side). L2 and L3 don’t run for that object, even when `continueOnFailure` is `true`. If the object doesn’t exist at all, the L1 metadata query returns no rows and the object fails with a [SchemaError](#schemaerror).

Validation always queries the source with the source type. A source view keeps the view catalog path even when its Snowflake counterpart is a table.

### Keys for source views

Automatic partition and index key inference reads table catalog metadata, so it applies only to objects whose source type is `TABLE`. A source object classified as `VIEW`, including every materialized view in [How catalog kinds are classified](#how-catalog-kinds-are-classified), needs its keys supplied:

- `columnNamesToPartitionBy` when L2 or L3 is enabled.
- `indexColumnList` when L3 is enabled, plus `targetIndexColumnList` when the target column names differ.

Set the keys on the entry or in `defaultTableConfiguration`. Keys stored for the same source object by an earlier workflow also count. Without them, the object fails with “Cannot automatically infer partition key for view ‘…’” (or `index key`), and the message asks you to specify the key in the workflow configuration. See [Automatic partition and index key selection](#automatic-partition-and-index-key-selection).

### How catalog kinds are classified

Each platform’s catalog kinds map to `TABLE` or `VIEW` as follows. Snowflake rows apply both to a Snowflake source and to every target lookup. Any kind not listed is unsupported.

| Platform | Catalog | Classified as `TABLE` | Classified as `VIEW` |
| --- | --- | --- | --- |
| SQL Server, Azure Synapse | `sys.objects.type` | `U` | `V`, including indexed views |
| Amazon Redshift | `information_schema.tables.table_type` | `BASE TABLE` | `VIEW` |
| PostgreSQL | `pg_class.relkind` | `r` (table), `p` (partitioned table) | `v` (view), `m` (materialized view) |
| Oracle | `ALL_OBJECTS.object_type` | `TABLE` | `VIEW`, `MATERIALIZED VIEW` |
| Teradata | `DBC.TablesV.TableKind` | `T` (table), `Q` (queue table) | `V` |
| Snowflake | `INFORMATION_SCHEMA.TABLES.TABLE_TYPE` | `BASE TABLE`, `LOCAL TEMPORARY` | `VIEW`, `MATERIALIZED VIEW` |
| Google BigQuery | `INFORMATION_SCHEMA.TABLES.table_type` | `BASE TABLE`, `CLONE` (table clone), `SNAPSHOT` (table snapshot) | `VIEW`, `MATERIALIZED VIEW` |
| IBM DB2 | `SYSCAT.TABLES.TYPE` | `T` (table), `G` (created global temporary table) | `V` (view), `S` (materialized query table) |

Expand

Show lessSee more

A Snowflake secure view reports `VIEW` and a secure materialized view reports `MATERIALIZED VIEW`, so both count as views. Because the target lookup uses the same mapping, a Snowflake materialized view as the target counts as a view: a source view validated against it is the view-to-view pairing, and a source table validated against it is the unsupported table-to-view pairing.

### Dynamic tables

Snowflake reports a dynamic table as `BASE TABLE`, so AIM DMV validates it exactly like a table. There’s no separate dynamic-table check. A source table validated against a dynamic table is the table-to-table pairing; a source view validated against a dynamic table is the view-to-table pairing, which records the L1 warning and continues to L2 and L3 when they’re enabled. For the end-to-end setup, including the required keys and waiting for the dynamic table to refresh, see [Validating a view against a dynamic table](../data-migration-validation/data-validation-advanced-configuration#validating-a-view-against-a-dynamic-table).

The following entry validates a SQL Server view against a dynamic table with a different name. The source is a view, so it supplies every key explicitly:

Copy code

```
sourcePlatform: sqlserver
validationConfiguration:
  schemaValidation: true
  metricsValidation: true
  rowValidation: true
views:
  - fullyQualifiedName: SALES.dbo.ORDER_TOTALS
    targetDatabase: SALES
    targetSchema: DBO
    targetName: ORDER_TOTALS_DT
    columnNamesToPartitionBy:
      - ORDER_ID
    indexColumnList:
      - ORDER_ID
    targetIndexColumnList:
      - ORDER_ID
```

Other Snowflake table kinds, such as dynamic Apache Iceberg™ tables and interactive tables, aren’t checked by name either. They validate only when Snowflake `INFORMATION_SCHEMA.TABLES` reports them as `BASE TABLE` or `VIEW`; any other `TABLE_TYPE` is unsupported. For Snowflake-managed Iceberg tables that AIM DMV migrated, declare the Iceberg profile on the validation workflow as described in [Validating spec v2 and spec v3 tables](../data-migration-validation/iceberg#validating-spec-v2-and-spec-v3-tables).

This section describes validation only. Data migration doesn’t load data into a dynamic table; see [Views and dynamic tables in migration](./data-migration-configuration-reference#views-and-dynamic-tables-in-migration).

### Objects that aren’t supported

AIM DMV can’t validate the following objects:

- Snowflake external tables (`EXTERNAL TABLE`), and any other catalog kind not listed in [How catalog kinds are classified](#how-catalog-kinds-are-classified).
- Teradata tables without a primary index and without partitioning (`TableKind` `O`). That kind isn’t classified as a table, so even a `tables` entry for one fails the L1 object type check.
- Google BigQuery external tables (`EXTERNAL`).
- Session-scoped temporary objects. The catalog lookup runs in its own session against the configured database and schema, so it doesn’t find objects that exist only in another session or in a session-private schema. Such an object is treated as missing, even though you can query it from the session that created it:
  - SQL Server and Azure Synapse local temporary tables (`#name`) aren’t rows of type `U` in the user database’s `sys.objects`. A global temporary table that the lookup finds as type `U` is a table.
  - Amazon Redshift temporary tables live in a session-specific schema, not the schema the lookup searches.
  - PostgreSQL temporary tables live in a `pg_temp_N` schema, not the schema the lookup searches.
  - Oracle private temporary tables aren’t in `ALL_OBJECTS`. Global temporary tables are listed as `TABLE`.
  - Teradata volatile tables aren’t in `DBC.TablesV`.
  - Google BigQuery temporary tables exist only inside the script that creates them, not in the dataset.
  - IBM DB2 declared global temporary tables aren’t in `SYSCAT.TABLES`. Created global temporary tables (`TYPE = 'G'`) are tables.

Snowflake temporary tables are session-scoped too. The lookup classifies `LOCAL TEMPORARY` as a table, but it can only classify a temporary table that’s visible to the lookup’s own session.

## Validation configuration

When `validationConfiguration` is omitted, defaults are: schema validation and metrics validation **enabled**; row validation **disabled**; when L3 is enabled, Worker-based workflows fingerprint each partition with MD5 row hashes and drill into individual cells on mismatches (Snowflake-to-Snowflake L3 uses SQL set-difference instead; see [Validating Data from Snowflake](../data-migration-validation/validate-snowflake)); `maxFailedRowsNumber` defaults to **1000**; `earlyStoppingForCellByCellComparison` defaults to **`true`**; `earlyStoppingForRowHashing` defaults to **`false`**.

| Property | Type | Description |
| --- | --- | --- |
| `schemaValidation` | `Boolean` | Level 1: schema and column consistency checks. |
| `metricsValidation` | `Boolean` | Level 2: statistical metrics comparison. |
| `rowValidation` | `Boolean` | Level 3: row fingerprinting and cell drill-down on mismatches. |
| `rowValidationMode` | `String` | Only `"hybrid"`, the default, is accepted. `"row"` and `"cell"` are deprecated and rejected when the workflow is created. |
| `includeLobColumnsInRowValidation` | `Boolean` | When `true`, L3 compares source LOB columns too (default `false`). See [LOB columns in L3](#lob-columns-in-l3). |
| `continueOnFailure` | `Boolean` | Whether to continue to the next validation level after a failure. |
| `maxFailedRowsNumber` | `Integer` | Cap on failed rows reported for L3 per partition and early-stop threshold (default **1000**). |
| `excludeMetrics` | `Boolean` | When `true`, skips the overflow-prone `sum` aggregate, and any custom `avg` or `stddev` metric (default `false`). |
| `includeCountDistinct` | `Boolean` | When `true`, adds the distinct-count L2 metric (default `false`). See [L2 distinct count](#l2-distinct-count). |
| `applyMetricColumnModifier` | `Boolean` | When `true` (default), applies a platform overflow guard to aggregate metrics such as `sum`. |
| `maxColumnsPerMetricsBatch` | `Integer` | Columns per L2 metrics query (default **50**). See [Wide tables](#wide-tables). |
| `earlyStoppingForRowHashing` | `Boolean` | When `true`, stops remaining row-hash partitions once `maxFailedRowsNumber` mismatches are ingested (default `false`). |
| `earlyStoppingForCellByCellComparison` | `Boolean` | When `true`, stops remaining cell drill-down partitions once `maxFailedRowsNumber` mismatches are ingested (default `true`). |
| `earlyStopCheckIntervalMinutes` | `Integer` | Poll interval when either early-stop flag is enabled (default **5**). |
| `earlyStopCheckIntervalSeconds` | `Integer` | Alternative poll interval in seconds. Mutually exclusive with `earlyStopCheckIntervalMinutes`. Rounded up to whole minutes. See [Early stopping](#early-stopping). |
| `textComparisonMode` | `String` (`"logical"`, `"raw"`) | How L3 compares text columns. `"logical"` (default) normalizes text before comparing; `"raw"` compares the stored bytes of source and target text, ignoring trailing spaces. `"raw"` applies to Teradata, Amazon Redshift, SQL Server, Azure Synapse, IBM DB2, and Snowflake sources. On other sources, text is always compared logically. |
| `onUntranslatable` | `String` (`"substitute"`, `"fail"`) | Teradata only. How untranslatable characters in non-Latin Teradata character sets (for example `KANJISJIS`, `GRAPHIC`) are handled when the source is translated to Unicode for L3 row hashing. `"substitute"` (default) replaces each untranslatable character so comparison proceeds; `"fail"` fails the affected task instead. Set globally or per table. See [Character set handling](../data-migration-validation/validate-teradata#character-set-handling). |
| `acceptedTransformations` | `Array` | Rules merged with workflow-root and per-table rules. |
| `extraction` | `Object` | Optional. How L3 signature extracts leave the source. Same `strategy` and `externalStage` values as [data migration extraction](./data-migration-configuration-reference#extractionstrategy-model). See [L3 extraction](#l3-extraction). |
| `rowChecksumGate` | `String` (`"auto"`, `"on"`, `"off"`) | Whether L3 first compares a checksum of each key range before it extracts row signatures. `"off"` (default) always extracts signatures; `"auto"` gates tables with at least 100,000,000 target rows; `"on"` gates every non-empty table. Set globally or per table. Amazon Redshift, SQL Server, and PostgreSQL sources with a Snowflake target only. See [Row checksum gate](#row-checksum-gate). |
| `rowChecksumBisection` | `Object` | Optional. How the row checksum gate narrows a mismatch to the key ranges that differ. See [Bisection settings](#row-checksum-bisection). |

Expand

Show lessSee more

### Early stopping

How early stopping checks the mismatch count depends on how results are loaded:

- **Snowpipe (`useSnowpipeForResults: true`, the default).** A poll task checks the ingested mismatch count on every tick and skips the remaining partitions once it reaches `maxFailedRowsNumber`. The interval sets the tick, and the Snowflake task queue rounds it up to whole minutes, so `earlyStopCheckIntervalSeconds: 90` polls every 2 minutes. The same tick also refreshes the results pipe, so a longer interval also delays when results are ingested.
- **`COPY INTO` (`useSnowpipeForResults: false`).** Results are loaded before each check, so early stopping runs inline after each batch. The interval doesn’t apply.

### L3 extraction

When `rowValidation` is enabled on a **Worker-based** (non-Snowflake) source, AIM DMV extracts source-side signature Parquet (primary-key columns plus a row MD5) and compares it in Snowflake. The optional `validationConfiguration.extraction` block chooses the **transport**, using the same strategy names as data migration. Snowflake-to-Snowflake L3 does not use this block; see [Validating Data from Snowflake](../data-migration-validation/validate-snowflake).

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `strategy` | `String` |  | Same values as migration: `regular`, `unload`, `write_nos`, `dbms_cloud`, `cet_as`, `export_data`, or `cloud_direct`. Must be supported for the workflow `sourcePlatform`. Recommended: **UNLOAD** (Redshift), **WRITE\_NOS** (Teradata), **DBMS\_CLOUD** (Oracle), **CETAS** (SQL Server / Synapse), **EXPORT DATA** ([BigQuery](../data-migration-validation/validate-bigquery)), **regular** (PostgreSQL, `use_copy = true`), or **`cloud_direct`** for IBM DB2 when an object store and external stage are available (`regular` otherwise). |
| `externalStage` | `String` | See description | Required when `strategy` writes to object storage (`unload`, `write_nos`, `dbms_cloud`, `cet_as`, `export_data`, `cloud_direct`). Fully qualified Snowflake external stage covering the same object-store prefix the Worker or source export writes to. |

Expand

Show lessSee more

`extraction` accepts only `strategy` and `externalStage`. Any other key, such as `storageBackend`, is rejected when the workflow is created.

Defaults:

- When the source has a native export, that export is the recommended L3 extract: **UNLOAD** (Redshift), **WRITE\_NOS** (Teradata), **DBMS\_CLOUD** (Oracle), **CETAS** (SQL Server / Synapse), **EXPORT DATA** ([BigQuery](../data-migration-validation/validate-bigquery)), or **regular** (PostgreSQL, `use_copy = true`). For object-store natives, set `strategy` and `externalStage` to match. For **IBM DB2**, prefer **`cloud_direct`** when an object store and external stage are available, and use **`regular`** otherwise.
- Omit `extraction`, or set `strategy: regular`, to pull the signature query through the Worker over the source connection and land files on the internal validation stage (`TASK_RESULTS`).
- Object-store strategies reuse the same Worker TOML credentials and Snowflake external stage you already set up for migration of that source.

Workflow create fails when:

- `strategy` is not supported for the source platform (for example `write_nos` on Redshift).
- An object-store strategy is set without `externalStage`.

Copy code

```
validationConfiguration:
  schemaValidation: true
  metricsValidation: true
  rowValidation: true
  extraction:
    strategy: unload
    externalStage: MY_DB.PUBLIC.MY_REDSHIFT_STAGE
```

See [Choosing an L3 extraction strategy](../data-migration-validation/data-validation-advanced-configuration#choosing-an-l3-extraction-strategy) and the per-platform validation pages for Worker prerequisites.

#### Object storage backends

When the source has a native export, that export is the recommended L3 extract. Object-store natives land signatures on a Snowflake external stage instead of the internal validation `TASK_RESULTS` stage. The **store** depends on the source and strategy, not only Amazon S3:

| `extraction.strategy` | Recommended for | Typical landing store |
| --- | --- | --- |
| `unload` (**UNLOAD**) | Amazon Redshift | Amazon S3 |
| `write_nos` (**WRITE\_NOS**) | Teradata | Amazon S3, Azure Blob, or GCS (`write_nos_location_scheme` `/s3/`, `/az/`, or `/gs/`) |
| `dbms_cloud` (**DBMS\_CLOUD**) | Oracle | The object store in `dbms_cloud_file_uri_prefix` (often S3; any store `DBMS_CLOUD` and your Snowflake stage both support) |
| `cet_as` (**CETAS**) | SQL Server / Azure Synapse | Azure Blob |
| `export_data` (**EXPORT DATA**) | [BigQuery](../data-migration-validation/validate-bigquery) | GCS |
| `regular` (**COPY**) | PostgreSQL (`use_copy = true`) | Internal validation stage (`TASK_RESULTS`) |
| `cloud_direct` | IBM DB2, when an object store and external stage are available | Amazon S3, GCS, or Azure Blob |
| `regular` | IBM DB2, when no object store is configured | Internal validation stage (`TASK_RESULTS`) |

Expand

Show lessSee more

Reuse the same Worker TOML and `externalStage` as migration for that source. Snowflake stage grants and object-store IAM (S3, Azure Blob, GCS) are listed once on [Required privileges: External stage and storage integration](../data-migration-validation/required-privileges#external-stage-and-storage-integration).

### Row checksum gate

On a large table, extracting row signatures for every partition is the slowest part of L3, even when source and target match. The row checksum gate checks first: each side computes a row count and a checksum of its rows per key range. Ranges that match are valid without signature extraction. Ranges that differ are split into smaller ranges and checked again, and L3 extracts signatures only for the ranges that still differ.

#### Supported platforms

| Source | Target | Row checksum gate |
| --- | --- | --- |
| Amazon Redshift | Snowflake | Supported |
| SQL Server | Snowflake | Supported |
| PostgreSQL | Snowflake | Supported |
| All other sources, including Teradata, Oracle, IBM DB2, Azure Synapse, BigQuery, and Snowflake | Snowflake | Not supported. `rowChecksumGate` is accepted, but L3 extracts row signatures as if it were `off`. |

Expand

Show lessSee more

Set `rowChecksumGate` in `validationConfiguration`, or in a table’s own `validationConfiguration` to override it for that table:

| Value | Behavior |
| --- | --- |
| `off` | Default. L3 extracts row signatures for every partition. |
| `auto` | The gate runs when the target table holds at least 100,000,000 rows. Tables with [accepted transformations](#accepted-transformations), or with source numbers that L3 can’t compare exactly, aren’t gated, because their checksums can’t match. |
| `on` | The gate runs on every non-empty table. |

Expand

Show lessSee more

The gate runs only when all of the following are true. Otherwise the table is validated as if the gate were off:

- `rowValidation` is `true`, and the table has index columns on both sides.
- It’s a full validation. Incremental validation and re-validation don’t use the gate.
- The source and target are a [supported pair](#row-checksum-gate-platforms).

If a checksum query fails, the table fails with an execution error. It doesn’t fall back to full L3.

A table is split into key ranges by its partition columns (`columnNamesToPartitionBy`, configured or inferred). A table with no partition column is checked as one range, and a mismatch runs L3 on the whole table.

#### Bisection settings

`rowChecksumBisection` tunes how the gate splits ranges that differ. Every key is optional:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `initialBisectionPartitions` | `Integer` | Sized from the target table | Number of key ranges in the first check, at least `1`. Two more ranges are added for source keys below and above the target’s key range. When omitted, each range holds at most about 250,000,000 rows, 50 GB, or 5,000,000,000 cells (rows times columns). |
| `bisectionFactor` | `Integer` | `4` | How many smaller ranges each differing range is split into. At least `2`. |
| `maxBisectionCycles` | `Integer` | No limit | How many times a differing range can be split again. Past the limit, L3 checks the range. `0` never splits. |
| `bisectionEarlyStopping` | `Boolean` | `true` | When `true`, the first differing range of a cycle skips the cycle’s checks that haven’t started. Skipped ranges are reported as not checked, and the table is invalid. Set `false` to check every range. |

Expand

Show lessSee more

A differing range stops being split, and L3 checks it, once it holds no more rows than the L3 partition size (`targetPartitionSizeRows`, default 5,000,000). A table tracks at most 2,000 ranges; once it reaches that, the remaining differing ranges go to L3 without being split.

A table’s own `rowChecksumBisection` block replaces the workflow’s block entirely; keys it omits take their defaults, not the workflow’s values. Any other key fails the workflow.

Copy code

```
validationConfiguration:
  rowValidation: true
  rowChecksumGate: auto
  rowChecksumBisection:
    bisectionFactor: 8
    maxBisectionCycles: 3
    bisectionEarlyStopping: false
```

### Validation levels and result codes

**Schema validation (L1)** compares table name, column names, ordinal position, data types, character length, numeric precision and scale, fractional-second scale, nullability, and row count. Results use `SUCCESS`, `WARNING` (treated as a pass), or `FAILURE`.

**Metrics validation (L2)** compares row count and per-column aggregates that vary by column type: for example minimum, maximum, and sum for numbers, counts of positive, negative, and zero values for floating-point numbers, minimum, maximum, and total length and the count of empty values for text and binary values, and counts of true and false values for Booleans. Every type also counts `NULL` values. Distinct count is added only when [`includeCountDistinct`](#l2-distinct-count) is `true`. Numeric comparisons honor `comparisonConfiguration.tolerance` (default `0.001`) and `relativeTolerance`; see [Comparison configuration](#comparison-configuration). Results use `SUCCESS`, `WARNING`, or `FAILURE`.

**Row validation (L3)** on Worker-based (non-Snowflake) workflows fingerprints each partition with MD5 row hashes, then drills into individual cells on mismatches. Snowflake-to-Snowflake L3 compares rows with SQL set-difference in the warehouse. Row-level `RESULT` values include:

| Result | Meaning |
| --- | --- |
| `MISMATCH` | The row matches on the index columns on both sides, but one or more compared values differ. |
| `POSSIBLE_MISMATCH` | A provisional `MISMATCH` recorded while the table has [accepted transformations](#accepted-transformations) configured. Reconciled before the workflow completes: rows matching an accepted rule are cleared, and the rest become `MISMATCH`. |
| `NOT_FOUND_TARGET` | The row exists on the **source** but has no matching row on the **target** (missing from the target). |
| `NOT_FOUND_SOURCE` | The row exists on the **target** but has no matching row on the **source** (extra row on the target). |
| `DUPLICATE_SOURCE` | The index-column key appears more than once on the **source** side. |
| `DUPLICATE_TARGET` | The index-column key appears more than once on the **target** side. |
| `DUPLICATE_BOTH_SIDES` | The index-column key is duplicated on **both** the source and the target. |
| `CHECKSUM_MISMATCH` | The row checksum gate found a key range that differs, and L3 didn’t compare it row by row (for example, the target holds no rows in the range). `SOURCE_INDEX_VALUES` holds the range, both row counts, and the reason. |
| `CHECKSUM_NOT_CHECKED` | The row checksum gate skipped this key range because another range in the same cycle differed first (`bisectionEarlyStopping`). |

Expand

Show lessSee more

Tables with `CHECKSUM_MISMATCH` or `CHECKSUM_NOT_CHECKED` ranges report missing, extra and mismatched row counts as a lower bound.

Task-level failures are recorded in `DATA_VALIDATION_ERROR`, distinct from row-level `MISMATCH` results. The error message for each failed task begins with one of the [error codes](#data-validation-error-codes) below.

### L2 distinct count

L2 skips the distinct-count metric unless `includeCountDistinct` is `true`. It’s off by default because it’s the most expensive L2 metric on large tables. The setting doesn’t change the other L2 metrics or L3.

Set `includeCountDistinct` in any of these places. The most specific setting wins:

1. `validationConfiguration.includeCountDistinct` on a table entry, or under `defaultTableConfiguration.validationConfiguration`.
2. `includeCountDistinct` directly on a table entry, or on `defaultTableConfiguration`. A table entry beats `defaultTableConfiguration` at the same level.
3. The global `validationConfiguration.includeCountDistinct`.
4. The default, `false`.

Because a nested `validationConfiguration` key beats a key set directly on the entry, `defaultTableConfiguration.validationConfiguration.includeCountDistinct: true` still turns the metric on for a table that sets `includeCountDistinct: false` directly. To turn it off for that table, set `validationConfiguration.includeCountDistinct: false` on the table.

Copy code

```
validationConfiguration:
  metricsValidation: true
  includeCountDistinct: true
tables:
  - fullyQualifiedName: db.dbo.big_fact
    validationConfiguration:
      includeCountDistinct: false
  # Inherits includeCountDistinct: true.
  - fullyQualifiedName: db.dbo.orders
```

### How L3 compares values

Three rules decide what L3 reports as a `MISMATCH` and what it never sees.

#### LOB columns in L3

By default, L3 leaves source LOB columns out of the row hash and the cell drill-down, on both sides. L1 still checks them. L2 coverage depends on the platform’s metric templates: Oracle `CLOB`, `NCLOB`, and `BLOB` get only a null count; IBM DB2, Teradata, and SQL Server get length metrics. A difference inside a LOB value therefore never shows up as an L3 mismatch. Each excluded LOB column gets one `SKIPPED` row in the L3 results. The left-out types are:

| Source | LOB types |
| --- | --- |
| SQL Server | `TEXT`, `NTEXT`, `IMAGE` |
| Oracle | `CLOB`, `NCLOB`, `BLOB` |
| Teradata | `BLOB`, `CLOB` |
| IBM DB2 | `CLOB`, `DBCLOB`, `NCLOB`, `BLOB` |

Expand

Show lessSee more

An index column is never left out. To hash LOB columns too, set `includeLobColumnsInRowValidation: true` in the global `validationConfiguration` or in a table’s `validationConfiguration`. Hashing every LOB value is slow on large tables.

#### FLOAT values

L3 compares floating-point columns by their exact IEEE-754 bits. Any bit difference between source and target is a `MISMATCH`, even when the two values print the same. `comparisonConfiguration.tolerance` applies to L2 metrics only, not to L3.

#### Text and collation

On SQL Server, Azure Synapse, Oracle, Google BigQuery, PostgreSQL, Amazon Redshift, and Teradata sources, validation compares and orders text by its binary value and ignores the column’s collation. Values that a case-insensitive or accent-insensitive collation treats as equal, such as `abc` and `ABC`, are different values to validation.

### Wide tables

On tables with many columns, a single L2 query that computes every column’s metrics can exhaust source temporary space, for example Oracle `ORA-01652`. Two settings split the work by column:

| Property | Default | Where | What it limits |
| --- | --- | --- | --- |
| `maxColumnsPerMetricsBatch` | 50 | Global `validationConfiguration`, `defaultTableConfiguration`, or a table entry | Columns per L2 metrics query, on both source and target. Lower it to fix temporary space errors. |
| `maxColumnsPerCellBatch` | 50 | `defaultTableConfiguration` or a table entry | Columns per in-memory comparison batch on the Worker during L3 cell drill-down. The source query stays whole, so it doesn’t reduce source temporary space. |

Expand

Show lessSee more

A table value wins over `defaultTableConfiguration`, which wins over the global value. The batch size is read when the workflow is created, so resetting a failed task keeps the old size. Change the setting and start a new workflow for the affected tables. Smaller batches mean more queries; 10 to 20 is a good first value for tables with a few hundred columns.

Copy code

```
tables:
  - fullyQualifiedName: HR.WIDE_EVENTS
    maxColumnsPerMetricsBatch: 10
```

## Data validation error codes

When a validation run fails, AIM DMV classifies the failure into one of six error codes and shows it in the job’s error message:

Copy code

```
Data Validation failed (<ErrorCode>): <message>
```

The message keeps the text of the underlying error. For example, it shows the database’s “Invalid object name” text rather than a generic “Failed to execute query”.

How the code is chosen:

- **The root cause decides.** If a step fails because of a deeper error, the deeper error sets the code. For example, a schema query that fails because the connection dropped is reported as `ConnectionError`, not `SchemaError`.
- **Several tables fail.** If a run stops because several tables hit fatal errors, it reports the code of the first table that failed. The message lists every failed table.
- **Mismatches are not errors.** A table whose data does not match is reported as a failed validation in the results, not under any of these codes. These codes mean the validation could not run.

| Error code | Summary |
| --- | --- |
| `ConnectionError` | Could not connect to, or authenticate with, the source or Snowflake. |
| `SchemaError` | An object the validation needs doesn’t exist, or the user can’t see it. |
| `TimeoutError` | A query was cancelled, or ran longer than a timeout allowed. |
| `DataError` | The data itself prevented the validation (for example, a value that can’t be converted or computed). |
| `ConfigError` | The validation configuration, or the local environment it runs in, is invalid. |
| `InternalError` | The error didn’t match any of the other categories. |

Expand

Show lessSee more

### ConnectionError

AIM DMV could not connect to, or authenticate with, the source or Snowflake.

Typical causes:

- The host, port or DNS name is wrong or unreachable, the connection was refused, or the network dropped it.
- The user name, password or account is wrong. This covers SQLSTATE class `08` (connection exception), class `28` (invalid authorization), Snowflake `390100` (incorrect username or password) and Teradata `8017`.
- Snowflake `250001`: the client could not connect to the Snowflake backend.
- Teradata `444` and `446`: the driver could not obtain a connection, or failed to connect.
- The connection failed too many times in a row. The message says so: “Maximum consecutive connection failures (N) exceeded”.

What to check:

- Check the host, port, credentials and account identifier.
- Check that firewalls, VPN and network policies allow the connection from this machine.
- If the failures come and go, check whether the source is under heavy load or limits concurrent sessions.

### SchemaError

An object that the validation needs does not exist, or the user cannot see it.

Typical causes:

- A table or view is missing on either side. This covers SQLSTATE `42S02`, PostgreSQL and Redshift `42P01`, Snowflake `002003` and `002043`, and Teradata `3807`.
- A column is missing or misnamed: SQLSTATE `42S22`, `42703`, Snowflake `000904` (invalid identifier), or Teradata `3810`.
- A database or schema name is wrong: SQLSTATE `3D000`, `3F000`, or Teradata `3802`.
- The user does not have privileges on the object. Snowflake reports a missing object and an unauthorized one with the same error, `002003`.
- The source catalog returned no usable column data types. A common cause is an object configured as a table when it is a view.

What to check:

- Check that the object has been deployed to Snowflake and that its data has been migrated.
- Check the database, schema and object names and how they are cased. Check any column mappings too.
- Grant the validation user access to the object on both sides.
- For views, check that the entry is under `views` or `objects`, not `tables`. An `objectType` key inside `tables` is ignored. See [Source and target object types](#source-and-target-object-types).

### TimeoutError

A query was cancelled, or ran longer than a timeout allowed.

Typical causes:

- ODBC timeouts: SQLSTATE `HYT00` (timeout expired) and `HYT01` (connection timeout expired).
- SQLSTATE `57014`: the query was cancelled or hit a statement timeout.
- Snowflake `000630`: the statement reached its timeout. Snowflake `000604`: SQL execution was cancelled.

What to check:

- Look at Snowflake’s [`STATEMENT_TIMEOUT_IN_SECONDS`](/sql-reference/parameters#label-statement-timeout-in-seconds) for the user and warehouse, and at the source’s query timeout.
- Check whether the warehouse is queuing queries, or whether the source is overloaded.
- For large tables, consider a larger warehouse, fewer tables in parallel, or splitting the validation.

### DataError

The validation could not run because of the data itself, such as a value the database could not convert or compute.

Typical causes:

- SQLSTATE class `22` (data exception). Examples are a numeric overflow, an invalid date, or a string that cannot be cast.
- SQLSTATE class `23` (integrity constraint violation).
- A metrics, row or cell validation step raised an error while computing or comparing its results.

What to check:

- Look in the message for the table and column, and find the values that fail. Overflow in aggregates over very large numeric columns is a common cause; see [`excludeMetrics` and `applyMetricColumnModifier`](#validation-configuration) to skip or guard overflow-prone aggregates.
- Check that the column data types match between the source and Snowflake.

### ConfigError

The validation configuration, or the local environment it runs in, is invalid.

Typical causes:

- A required setting is missing or invalid. For example, row validation needs index columns.
- The configuration file is not valid YAML, or a value has the wrong type.
- A file or directory is missing, or cannot be read.
- A required database driver is not installed. The message names the missing module, for example “No module named ‘pyodbc’”.
- The source platform is not supported for Data Validation.

What to check:

- Look for the setting or file that the message names.
- Check that the source platform’s ODBC driver or Python driver is installed.
- If the message points at AIM DMV’s own Python environment, reinstall or update SnowConvert AI.

### InternalError

The error did not match any of the categories above. Some causes are an unexpected database error, such as a syntax error in a generated query, and a defect in Data Validation itself.

What to check:

- Retry the run once, in case the error was transient.
- If it fails again, collect the job log and the full error message, and contact Snowflake support.

## Comparison configuration

| Property | Type | Description |
| --- | --- | --- |
| `tolerance` | `Number` | Absolute tolerance for L2 numeric metric comparisons. A pair passes when `ABS(source - target) <= tolerance`. Defaults to `0.001` when neither tolerance is set. |
| `relativeTolerance` | `Number` | Relative tolerance for L2 numeric metric comparisons, as a fraction (`0.001` is 0.1%). A pair passes when `ABS(source - target) / ABS(target) <= relativeTolerance`. A non-zero source can’t pass this check when the target is `0`. No default. |
| `typeMappingFilePath` | `String` | Optional path to a custom type mapping file. |

Expand

Show lessSee more

When both tolerances are set, a pair passes if either check passes. When only `relativeTolerance` is set, no default absolute tolerance applies. Neither tolerance applies to L3 cell comparison.

## Accepted transformations

Accepted transformations allowlist specific source-to-target value pairs so AIM DMV does not report them as L3 mismatches. See [Accepted transformations](../data-migration-validation/data-validation#accepted-transformations) for the end-to-end flow and `POSSIBLE_MISMATCH` lifecycle.

Accepted transformations require `useSnowpipeForResults: false` on Worker-based workflows. `useSnowpipeForResults` defaults to `true`, and a table with accepted transformations on the Snowpipe results path fails workflow creation with “Accepted transformations combined with the Snowpipe results path is not supported for table …”. The Snowpipe results path has no per-partition signal that results have finished loading, so cell drill-down can’t safely continue past the first result window. Rows still marked `POSSIBLE_MISMATCH` would then be reconciled away as if an accepted rule explained them. Snowflake-to-Snowflake workflows never use Snowpipe and don’t need the setting.

Rules can appear at three levels (unioned per table):

1. Workflow root (`acceptedTransformations`)
2. Global `validationConfiguration.acceptedTransformations`
3. Per-table `acceptedTransformations` or nested `validationConfiguration.acceptedTransformations`

Each rule object:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `column` | `String` | One of `column` or `columnPattern` | Exact source column name (case-insensitive). |
| `columnPattern` | `String` | One of `column` or `columnPattern` | Regex tested against the source column name. |
| `sourceValue` | `String` or `null` | Yes | Expected source value. Use `null` to represent SQL NULL. |
| `targetValue` | `String` or `null` | Yes | Expected target value after migration. |

Expand

Show lessSee more

Example:

Copy code

```
useSnowpipeForResults: false
validationConfiguration:
  rowValidation: true
acceptedTransformations:
  - column: status
    sourceValue: "ACTIVE"
    targetValue: "1"
  - columnPattern: "^flag_"
    sourceValue: null
    targetValue: "false"
tables:
  - fullyQualifiedName: MYDB.MYSCHEMA.MYTABLE
    acceptedTransformations:
      - column: code
        sourceValue: "Y"
        targetValue: "YES"
```

## Per-table and per-view entry

### Property naming and aliases

Some per-entry properties accept more than one spelling. Use the documented camelCase name in new workflows; the other spellings are kept for compatibility with existing files.

| Concept | Documented name | Also accepted |
| --- | --- | --- |
| Source row filter | `sourceWhereClause` | `whereClause` (legacy) |
| Target row filter | `targetWhereClause` | — |
| L3 index columns (source) | `indexColumnList` | `index_column_list` |
| L3 index columns (target) | `targetIndexColumnList` | `target_index_column_list` |
| Partition columns | `columnNamesToPartitionBy` | — |
| Rows per partition | `targetPartitionSizeRows` | — |
| MB per partition | `targetPartitionSizeMb` | — |

Expand

Show lessSee more

Only the spellings listed above are recognized. Any other key — including snake\_case forms not shown here, such as `where_clause` or `column_names_to_partition_by` — is rejected when the workflow is created, and the error names the unrecognized key.

Three rules apply:

- **Set both WHERE clauses or neither.** Filtering one side only means you’re comparing different row subsets on source and target, which almost always reports mismatches.
- **Don’t combine `sourceWhereClause` with the legacy `whereClause`** on the same entry. The workflow is rejected when it loads.
- **camelCase wins** if an entry supplies both `indexColumnList` and its `index_column_list` alias (the same applies to `targetIndexColumnList`).

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `fullyQualifiedName` | `String` | Yes | Source object name (format depends on platform). |
| `useColumnSelectionAsExcludeList` | `Boolean` |  | Default `false`. |
| `columnSelectionList` | `String[]` |  | Columns to include or exclude (literals and/or Python regex). |
| `targetName` | `String` |  | Target object name override. |
| `targetDatabase` | `String` |  | Per-table target database override. |
| `targetSchema` | `String` |  | Per-table target schema override. |
| `sourceWhereClause` | `String` |  | Filter applied to **source** rows, in the source dialect. Pair it with `targetWhereClause`. See [Property naming and aliases](#property-naming-and-aliases) and [Filtering compared rows](#filtering-compared-rows). |
| `targetWhereClause` | `String` |  | Filter applied to **target** rows, in Snowflake SQL. Pair it with `sourceWhereClause`. |
| `indexColumnList` | `String[]` |  | Columns used to align rows on the source (required for L3). Can be omitted and inferred automatically. See [Automatic partition and index key selection](#automatic-partition-and-index-key-selection). |
| `targetIndexColumnList` | `String[]` |  | Columns used to align rows on the target. |
| `columnMappings` | `Object` |  | Map of source column name to target column name. |
| `objectType` | `String` |  | `TABLE` or `VIEW` (case-insensitive); any other value is rejected. Honored only on `objects` entries, where omitting it triggers runtime type detection. Ignored on `tables` and `views` entries, which are always validated as tables and views respectively. See [Objects with runtime type detection](#objects-with-runtime-type-detection). |
| `columnNamesToPartitionBy` | `String[]` |  | Columns for range-based partitioning during L2/L3. Can be omitted and inferred automatically. See [Automatic partition and index key selection](#automatic-partition-and-index-key-selection). |
| `targetPartitionSizeRows` | `Integer` |  | Per-table rows per partition override. |
| `targetPartitionSizeMb` | `Integer` |  | Per-table MB per partition override. |
| `samplingThresholdRows` | `Integer` |  | Per-table override of the workflow-level `samplingThresholdRows`. See [Partition boundary sampling](#partition-boundary-sampling). |
| `samplingTargetRows` | `Integer` |  | Per-table override of the workflow-level `samplingTargetRows`. |
| `partitionByDate` | `String` (`"year"`, `"month"`, `"day"`) |  | Grain for calendar-aligned partitions. Validation checks the grain and requires exactly one column in `columnNamesToPartitionBy`, then ignores the field when it plans partitions. See [Partitioning](#partitioning). |
| `partitionBoundaries` | `Array` |  | Split points that decide where the table is partitioned for L2 and L3, instead of `NTILE` on the target. Same rules as in data migration; give both workflows the same list to validate the migrated ranges. Set it on a table entry, not under `defaultTableConfiguration`. See [User-defined partition boundaries](./data-migration-configuration-reference#user-defined-partition-boundaries). |
| `maxColumnsPerMetricsBatch` | `Integer` |  | Per-table override of the global `maxColumnsPerMetricsBatch`. See [Wide tables](#wide-tables). |
| `maxColumnsPerCellBatch` | `Integer` |  | Columns per L3 cell comparison batch on the Worker (default 50). See [Wide tables](#wide-tables). |
| `tableType` | `String` (`"native"`, `"iceberg"`) |  | Set `"iceberg"` when the target is an Iceberg table, so L1 expects Iceberg types. See [Validating spec v2 and spec v3 tables](../data-migration-validation/iceberg#validating-spec-v2-and-spec-v3-tables). |
| `icebergConfig` | `Object` |  | The Iceberg profile (`icebergSpec`, `storageMode`, `loadMode`) the table was migrated with. Used with `tableType: "iceberg"`. |
| `maxFailedRowsNumber` | `Integer` |  | Overrides the global L3 cap for this object. |
| `acceptedTransformations` | `Array` |  | Per-table accepted-transformation rules. |
| `validationConfiguration` | `Object` |  | Nested overrides for this object only. |
| `queryModifiers` | `QueryModifiers` |  | Optional SQL hints for source queries on this object. Default is unset (no hints). See [Anti-locking and query modifiers](#anti-locking-and-query-modifiers). |
| `excludeMetrics` | `Boolean` |  | Per-table override for `excludeMetrics`. |
| `includeCountDistinct` | `Boolean` |  | Per-table override for `includeCountDistinct`. A `validationConfiguration.includeCountDistinct` on the same entry wins. See [L2 distinct count](#l2-distinct-count). |
| `applyMetricColumnModifier` | `Boolean` |  | Per-table override for `applyMetricColumnModifier`. |
| `intervalHandling` | `String` (`"interval"`, `"varchar"`) |  | Per-table override of the workflow-level `intervalHandling` setting. See [INTERVAL data type handling](#interval-data-type-handling). |
| `targetProfile` | `String` (`"aimv"`) |  | Teradata only. Per-table override of the workflow-level `targetProfile` setting. See [Validating AIM for Virtualization tables](#aim-for-virtualization-target-profile). |
| `periodHandling` | `String` (`"period"`, `"varchar"`) |  | Per-table override of the workflow-level `periodHandling` setting. See [PERIOD data type handling](#period-data-type-handling). |
| `validationCustomNormalizationRules` | `Array` |  | Per-table normalization overrides. Take precedence over workflow-level rules for matching columns. See [Customizing normalization and metrics](#customizing-normalization-and-metrics). |
| `synchronization` | `SynchronizationStrategy` |  | Per-table incremental validation strategy. Overrides `defaultTableConfiguration.synchronization` field by field. See [Incremental validation](#incremental-validation). |

Expand

Show lessSee more

Physical Snowflake target names for tables, schemas, and columns are resolved from Snowflake catalog metadata, so there’s no setting to switch identifier case handling. If a target object was created with a quoted, mixed-case name, spell its stored case in `targetName`, `targetDatabase`, or `targetSchema`. The `isCaseSensitive` property is no longer supported; remove it from existing workflow files, because it’s rejected like any other unrecognized key.

### Filtering compared rows

`sourceWhereClause` and `targetWhereClause` limit which rows take part in validation. Each filter is stored per side and **AND-composed** with the partition range predicate when L2 and L3 run, so a filter never widens a partition’s scope. Source-side SQL is written in the source dialect, while target-side SQL goes through column mapping and identifier folding before it runs on Snowflake.

Copy code

```
tables:
  - fullyQualifiedName: MYDB.dbo.ORDERS
    targetName: ORDERS
    sourceWhereClause: "STATUS = 'ACTIVE'"
    targetWhereClause: "STATUS = 'ACTIVE'"
    indexColumnList:
      - ORDER_ID
```

A `targetWhereClause` that filters out every row is **not** treated as an empty target table: partition sizing continues against the filtered count. A genuinely empty target behaves differently, running L1 if enabled and skipping L2 and L3 with an explanatory failure row.

When a table uses [incremental validation](#incremental-validation), neither filter is applied while detecting change. Change probes read partition boundaries only. The filters apply when L2 and L3 run on a partition that changed.

### Column filtering with regex patterns

Each entry in `columnSelectionList` is matched against every column name:

- **Literal** — plain string (for example `LOAD_DATE`), matched case-insensitively
- **Regex** — entry wrapped in single quotes with `r"..."` inside (for example `'r".*_TS"'`), matched case-insensitively

| `useColumnSelectionAsExcludeList` | Behavior |
| --- | --- |
| `false` (default) | **Include mode** — only matched columns are validated |
| `true` | **Exclude mode** — all columns except matched ones are validated |

Expand

Show lessSee more

An exclude list that matches every column fails the table at L1 with “Column exclusion list for `<table>` excludes every column. Leave at least one column to validate.”

Don’t put an index or primary-key column in `columnSelectionList` with exclude mode just to skip an L2 aggregate. That exclusion is rejected for index columns and would break L3 row pairing. To remove one L2 metric on a key column while keeping L1 and L3, use a [column-scoped custom metric](#column-scoped-custom-metrics) instead.

## Partitioning

When `columnNamesToPartitionBy` is set, the Orchestrator splits the table into range-based partitions:

1. Compute target rows-per-partition from `targetPartitionSizeRows` or `targetPartitionSizeMb` (default 200 MB).
2. Apply internal caps for safe infrastructure bounds.
3. Derive partition count as `ceil(row_count / effective_rows_per_partition)`.

Validation checks `partitionByDate` (`year`, `month`, or `day`) and requires exactly one column in `columnNamesToPartitionBy`. It doesn’t use the grain to plan partitions; it uses `NTILE` on the target instead. A table migrated with date-part partitioning therefore gets different validation partitions than migration partitions. See the [Data migration configuration reference](./data-migration-configuration-reference).

### Partition boundary sampling

To find partition boundaries, AIM DMV sorts the partition key. On a table whose estimated row count is at or above `samplingThresholdRows` (default 100,000,000), it sorts a random sample of about `samplingTargetRows` rows (default 20,000,000) instead of the whole table. Sampling only places the boundaries. L2 and L3 still read every row in each partition. Set both properties at the workflow root, in `defaultTableConfiguration`, or on a table entry.

### Automatic partition and index key selection

When `columnNamesToPartitionBy` or `indexColumnList` is omitted for a table that needs metrics or row validation, AIM DMV infers keys automatically from source catalog metadata:

- **Partition key**: clustered, sort, or distribution key columns when available, otherwise a unique index, otherwise the first non-boolean schema column as a last resort.
- **Index key** (for L3 row alignment): the declared primary key, otherwise the first unique index as a fallback.

On Google BigQuery, the partition key comes from the table’s clustering columns when it has any. BigQuery doesn’t enforce primary key or unique constraints, so a declared primary key that supplies the inferred index key isn’t verified to be unique. When L3 row alignment matters, set `indexColumnList` to columns that you know are unique.

Inferred keys are cached per source table and reused by later workflows. A manually specified `columnNamesToPartitionBy` or `indexColumnList` always takes precedence. Views can’t be inferred; set these explicitly for every source object classified as a view, including materialized views (see [Keys for source views](#keys-for-source-views)). Prefer a partition key that matches the underlying tables plus a `sourceWhereClause` to limit the scan. See [Validating views](../data-migration-validation/data-validation-advanced-configuration#validating-views).

Each partition key must be a **real, physical column name**. Persisted computed columns (SQL Server) and virtual columns (Oracle) qualify. Bare SQL expressions, pseudo-columns (for example Oracle `ROWID`, `ROWNUM`, or `ORA_ROWSCN`), and hidden system columns are **not** valid: AIM DMV quotes partition key names as identifiers, so those values won’t resolve. To partition on a derived value, add a persisted or virtual computed column on the source and reference that column name.

Index keys deserve particular attention when you enable L3. They’re what lets AIM DMV pair a source row with its target row, so they need to identify rows uniquely: a non-unique index key produces `DUPLICATE_SOURCE` and `DUPLICATE_TARGET` results rather than useful comparisons. Set `targetIndexColumnList` as well whenever the target column names differ from the source, for example after a `columnNameMappings` rename during migration.

## Incremental validation

By default, every validation run compares every partition of every table. **Incremental validation** detects which partitions changed since the last run and re-validates only those, which cuts cost and runtime when you validate large tables again. Each run is a validation command that you invoke. AIM DMV doesn’t schedule runs; see [Running validation on a schedule](../data-migration-validation/data-validation-advanced-configuration#running-validation-on-a-schedule).

Incremental validation uses the same `synchronization` block as [incremental sync](./data-migration-configuration-reference#synchronizationstrategy-model) in data migration, but it’s **read-only**: nothing is written to the target, and no rows are moved or reconciled.

### SynchronizationStrategy model

| Property | Type | Description |
| --- | --- | --- |
| `strategy` | `String` (`"none"`, `"watermark"`, `"checksum"`) | `none` (default) validates every partition on every run. `watermark` and `checksum` enable incremental validation. |
| `watermarkColumn` | `String` | Required when `strategy` is `watermark`. AIM DMV compares `MAX(column)` per partition against the stored baseline, so the column must be monotonically increasing. |
| `checksumExpression` | `String` | Optional when `strategy` is `checksum`. A SQL aggregate that replaces the default per-partition hash, for example `MAX(ORA_ROWSCN)`. Must not contain a semicolon. |

Expand

Show lessSee more

Note

`trackModifications` and `trackDeletions` are not supported for Data Validation.

### Prerequisites

- The table must be **partitioned**. Set `columnNamesToPartitionBy`, or let AIM DMV infer it. Change detection works per partition, so an unpartitioned table has nothing to skip.
- At least one **prior full validation** must have completed, to establish baseline metadata in `PARTITION_METADATA.SYNCHRONIZATION_DATA`. The first run with `synchronization` configured still validates everything.

### What happens on each run

| Run | Behavior |
| --- | --- |
| First run | Full pipeline: L1, partition discovery, then L2 and L3 at the levels you enabled. Baselines are stored per partition. |
| Later runs | L1 is skipped and its column metadata is reused. A change-detection task per partition compares the current probe against the baseline. Unchanged partitions skip L2 and L3; changed partitions are validated at the currently enabled levels. |

Expand

Show lessSee more

Unchanged partitions report **Not validated** rather than a pass. That’s expected on an incremental run, not a failure.

Warning

An incremental run needs the **same L1, L2, and L3 toggles** as the run that established the baseline. If you change which levels are enabled, run a full validation (`strategy: none`) once to re-establish baseline metadata before returning to incremental runs.

Change-detection probes read partition boundaries only. `sourceWhereClause` and `targetWhereClause` aren’t applied while detecting change; they’re applied when L2 and L3 run on a partition that was found to have changed.

Because change detection relies on the same hashing as migration checksums, review [Changes a checksum may not detect](./data-migration-configuration-reference#changes-a-checksum-may-not-detect) before using `strategy: checksum`. Columns excluded from the hash won’t trigger re-validation of their partition.

### Example

Copy code

```
sourcePlatform: sqlserver
targetDatabase: MY_DB
defaultTableConfiguration:
  columnNamesToPartitionBy:
    - ID
  synchronization:
    strategy: checksum
tables:
  # Inherits the checksum strategy and the partition column.
  - fullyQualifiedName: MYDB.dbo.CUSTOMERS
  # Overrides both: partition on ORDER_ID, detect change by watermark.
  - fullyQualifiedName: MYDB.dbo.ORDERS
    columnNamesToPartitionBy:
      - ORDER_ID
    synchronization:
      strategy: watermark
      watermarkColumn: UPDATED_AT
  # Opts out: always validate in full, despite the global default.
  - fullyQualifiedName: MYDB.dbo.LOOKUP_CODES
    synchronization:
      strategy: none
```

## Anti-locking and query modifiers

Anti-locking hints are **off by default** and work the same way as in migration: they apply to source queries only and can be set in Worker TOML, at the workflow root (`queryModifiers`), in `defaultTableConfiguration`, or on a table or view. Each later level overrides the earlier ones property by property with non-null values: Worker TOML, then the workflow root, then `defaultTableConfiguration`, then per-table or per-view. See [Anti-locking and query modifiers](./data-migration-configuration-reference#anti-locking-and-query-modifiers) for per-platform behavior and configuration.

The validation-specific consideration: `WITH (NOLOCK)` and similar read-uncommitted hints allow dirty reads that can produce false `MISMATCH` results. The impact is usually stronger at row-level validation (byte-exact hashing) than at metrics validation (aggregates compared within tolerance). Enable these hints only when source locking is actually blocking your workflow, ideally against a low-write window.

For BigQuery, modifiers apply to customer-table row, cell, column-metrics, and row-count scans, but not to catalog-only queries against `INFORMATION_SCHEMA` or `__TABLES__`. In a mixed metadata query, the inner customer-table `COUNT(*)` scan uses modifiers and the outer catalog query doesn’t.

## INTERVAL data type handling

`intervalHandling` controls how `INTERVAL` columns are compared, and should match the value used for the same table during migration. Neither setting is universally better: `"interval"` compares as a native Snowflake `INTERVAL` (on PostgreSQL and Google BigQuery, mixed year-month and day-time values were already folded into `INTERVAL DAY TO SECOND` during migration), and `"varchar"` compares as text when migration preserved the original interval text. See [INTERVAL columns and intervalHandling](../data-migration-validation/migrate-postgresql#interval-columns-and-intervalhandling) for the PostgreSQL tradeoff.

| Value | Behavior |
| --- | --- |
| `"interval"` (default) | Compare the column as a native Snowflake `INTERVAL` value against the normalized source interval text. |
| `"varchar"` | Compare the column as text, matching a table migrated with `intervalHandling: "varchar"`. |

Expand

Show lessSee more

Set `intervalHandling` at the workflow root or on a per-table entry. See [INTERVAL data type handling](./data-migration-configuration-reference#interval-data-type-handling) in the Data migration configuration reference for how values are extracted and cast during migration.

Note

Comparing an `INTERVAL` column with the wrong `intervalHandling` value (mismatched with how it was migrated) produces false `MISMATCH` results, because the two sides are normalized differently.

## PERIOD data type handling

Teradata `PERIOD` columns are validated. `periodHandling` tells validation how the column was migrated, and should match the value used for the same table during migration:

| Value | Behavior |
| --- | --- |
| `"period"` (default) | Compare against a native Snowflake `PERIOD` column. |
| `"varchar"` | Compare against a sized `VARCHAR` column that holds the `begin*end` text, matching a table migrated with `periodHandling: "varchar"`. |

Expand

Show lessSee more

Set `periodHandling` at the workflow root, under `defaultTableConfiguration`, or on a per-table entry. A per-table value wins over the workflow root. The setting applies only to Teradata sources.

## Validating AIM for Virtualization tables

If you migrated Teradata tables into tables that AIM for Virtualization created, using `targetProfile: "aimv"` (see [Loading into AIM for Virtualization tables](./data-migration-configuration-reference#aim-for-virtualization-target-profile)), set the same `targetProfile` on the validation workflow. Set it at the workflow root, under `defaultTableConfiguration`, or on an individual table; a per-table value wins. Nothing checks that the migration and validation workflows use the same value, so set it on both.

With `targetProfile: "aimv"` set:

- **Schema validation (L1)** accepts `NUMBER` targets for source `INTERVAL` columns and `FLOAT` targets for source `NUMBER` columns with no declared precision.
- **Row-level validation (L3)** compares `INTERVAL` columns in the same units the migration wrote (total months or total microseconds) and compares `FLOAT` values the way the migration wrote them.
- **Metrics validation (L2)** can’t compare `INTERVAL` columns: the source metrics measure interval values and the target metrics measure numbers. Turn metrics validation off for tables with `INTERVAL` columns by setting `metricsValidation: false` in that table’s `validationConfiguration`. L1 and L3 still check them.

Copy code

```
targetProfile: aimv
tables:
  - fullyQualifiedName: SALES_DB.orders
    targetDatabase: TARGET_DB
    targetSchema: PUBLIC
    targetName: ORDERS
  - fullyQualifiedName: SALES_DB.contract_terms   # has INTERVAL columns
    targetDatabase: TARGET_DB
    targetSchema: PUBLIC
    targetName: CONTRACT_TERMS
    validationConfiguration:
      metricsValidation: false
```

Setting `targetProfile` on a workflow whose source isn’t Teradata is rejected.

## Customizing normalization and metrics

AIM DMV ships built-in normalization and metric templates per platform and data type. The keys below override those defaults so benign formatting differences (for example a platform-specific type such as Teradata `PERIOD`) don’t show up as L3 mismatches. Built-in templates compare floating-point values by exact bits; see [FLOAT values](#l3-float-values). Set these in the validation workflow file, not in Worker TOML.

### Custom normalization rules (`validationCustomNormalizationRules`)

`validationCustomNormalizationRules` is the preferred way to override normalization. Unlike the legacy `validationCustomNormalizations` key (still supported, see below), rules can target a specific **column** or **column name pattern**, not only a data type, and can be scoped to the workflow root or to an individual table.

Each rule:

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `dataType` | `String` | Exactly one selector: a data type, `column`, or `columnPattern` | Applies the rule to every column of this source data type. Requires `sourceExpression`. |
| `sourceDataType` | `String` | Exactly one selector | Same as `dataType`. If you set both, they must name the same type. |
| `targetDataType` | `String` | Exactly one selector | Applies `targetExpression` to target columns of this Snowflake type. Requires `targetExpression`. `"*"` must be paired with `sourceDataType`; the pair is the one data-type selector, and `"*"` means the target type that the workflow’s data type mapping produces for `sourceDataType`. Quote `"*"` in YAML. |
| `column` | `String` | Exactly one selector | Applies the rule to one exact column name. |
| `columnPattern` | `String` | Exactly one selector | Applies the rule to column names matching this regex. |
| `sourceExpression` | `String` | At least one of `sourceExpression`, `targetExpression` | SQL template in the **source** dialect. Use the `{{ col_name }}` placeholder for the column reference. |
| `targetExpression` | `String` | At least one of `sourceExpression`, `targetExpression` | SQL template in **Snowflake** SQL. Use the `{{ col_name }}` placeholder for the column reference. |

Expand

Show lessSee more

A rule with a source data type, both expressions, and no `targetDataType` behaves like `targetDataType: "*"`.

The mapped target type is matched under the name the Snowflake catalog stores for it. For example, a `VARCHAR` source rule with both expressions normalizes Snowflake `TEXT` columns, and a `DECIMAL` rule normalizes `NUMBER` columns. A rule with only `sourceExpression` leaves the target column unchanged.

When more than one rule could match the same column, AIM DMV ranks by selector, then by scope. `column` beats `columnPattern`, which beats a data type (`dataType`, `sourceDataType`, `targetDataType`, including `targetDataType: "*"`). Within the same selector, a table-level rule beats a workflow-level (global) rule. The order is: table `column`, workflow `column`, table `columnPattern`, workflow `columnPattern`, table data type, workflow data type, then the built-in template for that platform and type. A workflow `column` rule therefore beats a table `columnPattern` or data-type rule.

Copy code

```
validationCustomNormalizationRules:
  - dataType: FLOAT
    sourceExpression: "TRIM(CAST({{ col_name }} AS VARCHAR(100)))"
    targetExpression: "TRIM(TO_VARCHAR({{ col_name }}))"
  - column: AMT
    sourceExpression: "TRIM(CAST({{ col_name }} AS VARCHAR(50)))"
  - columnPattern: "^GEO_"
    sourceExpression: "ST_AsText({{ col_name }})"
    targetExpression: "TO_VARCHAR({{ col_name }})"
tables:
  - fullyQualifiedName: MYDB.MYSCHEMA.MYTABLE
    validationCustomNormalizationRules:
      - column: LEGACY_FLAG
        sourceExpression: "TRIM(CAST({{ col_name }} AS VARCHAR(10)))"
        targetExpression: "TRIM(TO_VARCHAR({{ col_name }}))"
```

Use custom normalization rules when a benign, predictable formatting difference (not a real data problem) would otherwise show up as an L3 mismatch, and you want the fix scoped to one column, one naming pattern, or one table rather than every column of a data type.

### Custom normalization (`validationCustomNormalizations`, legacy)

Normalization is the SQL AIM DMV wraps around each column so source and target values compare in a canonical form (consistent date, number, or string formatting) for L2 metrics and L3 hashing. This key is global-only and keyed by data type; prefer [`validationCustomNormalizationRules`](#custom-normalization-rules) for new workflows, especially when you need per-column or per-table control. When both are present for the same column, the granular rule wins.

| Property | Type | Description |
| --- | --- | --- |
| `source` | `Array` | Overrides applied on the source platform side. |
| `target` | `Array` | Overrides applied on the Snowflake target side. |

Expand

Show lessSee more

Each array entry is a single-key map of **data type → SQL template**. Keys are data types (uppercased), not column names. Use the `"{{ col_name }}"` placeholder for the column reference.

An override for a data type **replaces** the built-in template for that type; other types are unchanged.

Copy code

```
validationCustomNormalizations:
  source:
    - BIGINT: "TRIM(TO_CHAR(\"{{ col_name }}\", '999990.000000000000000000'))"
    - DECIMAL: "TRIM(TO_CHAR(\"{{ col_name }}\", '999990.000000000000000000'))"
  target:
    - NUMBER: "TO_CHAR(\"{{ col_name }}\", 'FM999990.000000000000000000')"
```

### Custom metrics (`validationCustomMetrics`)

L2 metrics are chosen by column data type. A `DEFAULT` set applies to types without a specific entry. You can also override or remove metrics for one source column, or for every source column that matches a rule, without dropping those columns from schema (L1) or row (L3) validation.

| Property | Type | Description |
| --- | --- | --- |
| `source` | `Array` | Metric overrides on the source platform side. Accepts datatype-scoped, column-scoped and match-scoped entries. |
| `target` | `Array` | Metric overrides on the Snowflake target side. Datatype-scoped entries only; column-scoped and match-scoped entries aren’t allowed here. |

Expand

Show lessSee more

Each array entry must set **exactly one** of `datatype`, `column`, or `match`:

| Field | Type | Description |
| --- | --- | --- |
| `datatype` | `String` | Source or target data type (uppercased). Datatype-scoped entry. |
| `column` | `String` | Source-qualified column: `{table.fullyQualifiedName}.{columnName}`. Column-scoped entry; allowed only under `source`. |
| `match` | `Object` | Rule that selects every source column it matches, in every table of the workflow. Match-scoped entry; allowed only under `source`. See [Match-scoped custom metrics](#match-scoped-custom-metrics). |
| `metrics` | `Array` | Metric definitions for that type or column. |
| `replaceAll` | `Boolean` | Datatype-scoped only. When `true`, removes all built-in metrics for the type before applying the listed metrics (default `false`). Not valid on column-scoped or match-scoped entries. |

Expand

Show lessSee more

Each metric definition:

| Field | Type | Description |
| --- | --- | --- |
| `name` | `String` | Metric name (for example `count`, `sum`, `min`, `max`, `avg`, `stddev`). On column-scoped and match-scoped entries, `"*"` removes every L2 metric for the selected columns; it can’t have a `metricQuery`. |
| `metricQuery` | `String` | SQL aggregate using `"{{ col_name }}"`. Omit the field, or leave it null or empty, to **remove** that metric from the built-in set. |
| `metricReturnDatatype` | `String` | Data type used to normalize the metric result. |
| `metricColumnModifier` | `String` | Optional overflow guard override for this metric. |

Expand

Show lessSee more

Control which metrics run with these related settings:

| Setting | Default | Purpose |
| --- | --- | --- |
| `metricsValidation` | `true` | Enable or disable L2 entirely (global or per table). |
| `excludeMetrics` | `false` | Skip the overflow-prone `sum` aggregate, and any custom `avg` or `stddev` metric. |
| `includeCountDistinct` | `false` | Add the distinct-count metric. See [L2 distinct count](#l2-distinct-count). |
| `applyMetricColumnModifier` | `true` | Apply platform overflow guards to aggregate metrics. |
| `comparisonConfiguration.tolerance` | `0.001` | Absolute threshold for **numeric** L2 metric comparison only. |
| `comparisonConfiguration.relativeTolerance` | unset | Relative threshold, as a fraction, for **numeric** L2 metric comparison only. A pair passes if either threshold passes. |

Expand

Show lessSee more

Datatype-scoped example:

Copy code

```
validationCustomMetrics:
  source:
    - datatype: BIT
      replaceAll: false
      metrics:
        - name: sum
          metricQuery: "SUM(\"{{ col_name }}\")"
          metricReturnDatatype: NUMBER
        - name: stddev_pop
          metricQuery: "STDDEV_POP(\"{{ col_name }}\")"
          metricReturnDatatype: FLOAT
  target: []
```

#### Column-scoped custom metrics

Use a `column` selector under `validationCustomMetrics.source` to override or remove L2 metrics for one source column. The override also applies to the mapped target column when you set `columnMappings`. Column-scoped entries may target index or primary-key columns; those columns stay in L1 and L3.

The `column` value must match the table entry’s `fullyQualifiedName` plus the source column name. Omit `metricQuery` (or leave it empty) to remove a named metric.

Don’t use `columnSelectionList` with exclude mode on an index or primary-key column for this purpose. That path is rejected for index columns and would break L3. See [Column filtering with regex patterns](#column-filtering-with-regex-patterns).

Example: skip the length `sum` on a VARCHAR primary key while keeping `min`/`max` and L1/L3 on that key:

Copy code

```
validationConfiguration:
  metricsValidation: true
  schemaValidation: true
  rowValidation: true
validationCustomMetrics:
  source:
    - column: public.orders_pk_metrics.order_id
      metrics:
        - name: sum
  target: []
tables:
  - fullyQualifiedName: public.orders_pk_metrics
    indexColumnList: [order_id]
    targetIndexColumnList: [ORDER_ID]
```

#### Match-scoped custom metrics

Use a `match` selector under `validationCustomMetrics.source` to apply one override to a set of columns without listing each column. The rule is checked against every table in the workflow, using source column names and source data types. Like column-scoped entries, the override also applies to the mapped target column, and matched columns stay in L1 and L3. Columns the rule doesn’t match keep their L2 metrics.

| Field | Type | Description |
| --- | --- | --- |
| `role` | `String` | `index` matches the table’s index columns: those in `indexColumnList`, or the keys AIM DMV infers when you omit it (see [Automatic partition and index key selection](#automatic-partition-and-index-key-selection)). Index keys are inferred only when row validation (L3) is on, so when you turn L3 off, set `indexColumnList` explicitly or `role: index` matches nothing. Omit `role` to match columns regardless of role. |
| `dataTypeFamily` | `Array` | Matches columns whose source data type belongs to one of the listed families. |
| `notDataTypeFamily` | `Array` | Matches columns whose source data type belongs to none of the listed families. |

Expand

Show lessSee more

Set at least one field. When you set more than one, a column must satisfy all of them. A list can’t be empty, and the same family can’t appear in both `dataTypeFamily` and `notDataTypeFamily`. A rule that matches no columns isn’t an error.

Data type families group source types so that one rule works across source platforms. Values are lowercase:

| Family | Includes, for example |
| --- | --- |
| `numeric` | `INTEGER`, `BIGINT`, `SMALLINT`, `TINYINT`, `DECIMAL`, `NUMBER`, `NUMERIC`, `FLOAT`, `DOUBLE`, `REAL`, `MONEY` |
| `text` | `CHAR`, `VARCHAR`, `NVARCHAR`, `VARCHAR2`, `STRING`, `TEXT`, `CLOB` |
| `binary` | `BINARY`, `VARBINARY`, `BLOB`, `BYTEA`, `RAW`, `VARBYTE`, `IMAGE` |
| `temporal` | `DATE`, `TIME`, `TIMESTAMP` and its variants, `DATETIME`, `DATETIME2`, `DATETIMEOFFSET`, `INTERVAL` |
| `boolean` | `BOOLEAN`, `BOOL`, `BIT` |
| `other` | Any other type, for example `XML`, `JSON`, `VARIANT`, `UUID`, `UNIQUEIDENTIFIER`, `GEOGRAPHY` |

Expand

Show lessSee more

When more than one entry applies to the same column, the most specific one wins: a `column` entry replaces any `match` entries for that column, and `column` and `match` entries both take precedence over `datatype` entries. When several `match` entries apply to one column, their metrics combine; for a metric named in more than one, the later entry wins.

The validation log records, for each table, which columns a `match` entry removed metrics from.

Example: skip L2 on every primary-key column that isn’t numeric, while numeric keys keep their L2 metrics and all keys stay in L1 and L3:

Copy code

```
validationConfiguration:
  metricsValidation: true
  schemaValidation: true
  rowValidation: true
validationCustomMetrics:
  source:
    - match:
        role: index
        notDataTypeFamily: [numeric]
      metrics:
        - name: "*"
  target: []
```

Note

Match-scoped entries need an Orchestrator and Workers that support them. An older version rejects the entry with “Exactly one of ‘datatype’ or ‘column’ is required”. Update them with `scai data orchestrator update` and `scai data worker update`, or use column-scoped entries instead.

### L1 type mapping overrides (`validationCustomTypes`)

`validationCustomTypes` overrides how source data type names map for **L1 schema comparison**. This is distinct from normalization (L2/L3).

| Property | Type | Description |
| --- | --- | --- |
| `source` | `Array` | List of single-key maps, each from an original source type name to the normalized type name. |

Expand

Show lessSee more

Example:

Copy code

```
validationCustomTypes:
  source:
    - "PERIOD(DATE)": "VARCHAR(40)"
```

### Per-column L1 type overrides (`validationCustomTypeRules`)

Where `validationCustomTypes` remaps a type name everywhere it appears, `validationCustomTypeRules` overrides the **expected target type for one column**. Use it when a single column was deliberately migrated to a different type than the default mapping would produce.

| Property | Type | Required | Description |
| --- | --- | --- | --- |
| `column` | `String` | Exactly one of `column` or `columnPattern` | Source column name. |
| `columnPattern` | `String` | Exactly one of `column` or `columnPattern` | Regex tested against the source column name. |
| `sourceType` | `String` | Yes | Type on the source. |
| `targetType` | `String` | Yes | Type expected on the target. |

Expand

Show lessSee more

Copy code

```
validationCustomTypeRules:
  - column: GEO_COL
    sourceType: GEOGRAPHY
    targetType: VARIANT
```

A rule affects only the L1 **`DATA_TYPE`** criterion. The other L1 criteria (`CHARACTER_MAXIMUM_LENGTH`, `NUMERIC_PRECISION`, and `NUMERIC_SCALE`) still report the genuine metadata difference, because a type rule doesn’t claim those match.

A type rule also doesn’t change how values compare. When the two sides hold the same information in different types, pair the rule with a [custom normalization rule](#custom-normalization-rules) so L3 sees equal values.

Note

L3 row validation requires schema validation. The workflow is rejected if you set `schemaValidation: false` while relying on them.

Set these rules at the workflow root or on an individual table entry. Per-table rules win for matching columns.

## Re-validation

By default, a re-validation child workflow reuses the parent’s `PARTITION_METADATA`, skips schema re-checks, and re-runs only failing L2 or L3 partitions. If partition metadata isn’t available, AIM DMV runs the full pipeline.

Set `revalidationRecheckSchema: true` to force schema re-checks and the full pipeline for schema-failed tables:

Copy code

```
revalidationRecheckSchema: true
```

This setting is required to retry a schema-only failure when all data partitions passed. The SCAI CLI sets it when you run `scai data validate revalidate <WORKFLOW_NAME> --recheck-schema`. The migration plugin exposes the same behavior as `validate_data(mode="revalidate", recheck_schema=true)`.

## SnowConvert AI CLI YAML compatibility

`scai data validate create-workflow` submits the workflow file as written. The Orchestrator validates it first and rejects any key it doesn’t recognize, so use the documented field names:

| YAML field | Behavior |
| --- | --- |
| `partitionColumn`, `targetRowsPerPartition`, `targetMbPerPartition` | Rejected. Use `columnNamesToPartitionBy`, `targetPartitionSizeRows`, and `targetPartitionSizeMb`. |
| `chunkNumber` | Rejected. Use `targetPartitionSizeRows` or `targetPartitionSizeMb`. |
| `rowValidationMode` | The CLI rejects the deprecated `row` and `cell` values. Hybrid is the only runtime path. |

Expand

Show lessSee more

## Worker configuration

Workers reuse the same TOML format as Data Migration. See [Data migration configuration reference](./data-migration-configuration-reference#worker-configuration) for the full property list, including custom extraction plugin setup, [supported vaults](./data-migration-configuration-reference#supported-vaults), and [environment variables](./data-migration-configuration-reference#environment-variables).

Validation objects such as the results stage and file format live in the validation metadata schema. When you override its name, the Worker’s `[application].snowflake_schema_for_data_validation_metadata` key must match the Orchestrator’s `CUSTOM_SNOWFLAKE_SCHEMA_FOR_DATA_VALIDATION_METADATA`. See [Matching metadata locations between the Orchestrator and Workers](./data-migration-configuration-reference#matching-metadata-locations).

Workers that execute external-source validation tasks must have the validation runtime available. Snowflake-to-Snowflake validation doesn’t use a Worker. The `[connections.source.*]` section matches the source platform documented on each [Validating Data from …](../data-migration-validation/data-validation) page.

## Observability

Validation metadata lives under `SNOWCONVERT_AI.DATA_VALIDATION` by default. Filter queries by `WORKFLOW_ID`. See [The SNOWCONVERT\_AI database](../data-migration-validation/snowconvert-ai-database) for tables, views, workflow management procedures, and sample queries.

## Related content

- [Data validation](../data-migration-validation/data-validation)
- [Data validation advanced configuration](../data-migration-validation/data-validation-advanced-configuration)
- [Data migration configuration reference](./data-migration-configuration-reference)
- [The SNOWCONVERT\_AI database](../data-migration-validation/snowconvert-ai-database)
- [Data validation (CLI)](./data-validation)
