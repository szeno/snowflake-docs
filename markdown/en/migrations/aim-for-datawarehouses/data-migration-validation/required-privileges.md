# Required privileges

AIM DMV needs privileges in two places: your Snowflake account (the target) and [each source platform it reads from](#source-platform-privileges). This page lists both, so you can share the Snowflake grants with your account administrator and the source grants with your source platform’s database administrator, and request the access up front.

On the Snowflake side, grant the privileges once to a dedicated role, then use that role for the Orchestrator and Worker connections in your `config.toml` or `connections.toml`. See [Connecting to Snowflake with a PAT](./overview#connecting-to-snowflake-with-a-pat) for how those connections authenticate. For the source side, see [Source platform privileges](#source-platform-privileges).

Note

The Snowflake AIM Agent for Data Warehouses and the SnowConvert AI CLI create most Snowflake objects for you at runtime (schemas, stages, pipes, file formats, and stored procedures). The connection role still needs the privileges below so it can create and operate those objects.

## Where AIM DMV needs access

In Snowflake, a workflow touches three main areas, plus a few optional ones depending on how you deploy and where migrated data lands.

| Area | Object | Purpose |
| --- | --- | --- |
| Metadata database | `SNOWCONVERT_AI` (default) | Task queue, workflow state, migration and validation metadata, internal stage, and stored procedures. |
| Target database | User-specified | Where migrated tables are created and loaded. |
| Warehouse | User-specified | Runs `COPY INTO`, `MERGE`, DDL, and metadata queries. |
| External stage (optional) | Storage integration and stage | Loading from S3, Azure Blob, or GCS instead of an internal stage. |
| Iceberg target (optional) | External volume and catalog integration | Migrating into Iceberg tables. |
| SPCS deployment (optional) | Secret and external access integration | Running Workers in Snowpark Container Services. |

Expand

Show lessSee more

On the source side, Workers connect to each source platform to read table metadata and data. Those grants are platform-specific: see [Source platform privileges](#source-platform-privileges).

## Metadata database privileges

By default AIM DMV stores workflow and result metadata in the `SNOWCONVERT_AI` database, across the `DATA_MIGRATION`, `DATA_VALIDATION`, `COMMON`, and `TEMP` schemas. For what each schema holds, see [The SNOWCONVERT\_AI database](./snowconvert-ai-database).

If you let the Orchestrator create the database on startup, the role needs `CREATE DATABASE` on the account. If your account requires the database to be pre-created, an administrator creates it and grants `USAGE` and `CREATE SCHEMA` on it instead.

Copy code

```
-- Database level
GRANT USAGE ON DATABASE SNOWCONVERT_AI TO ROLE <migration_role>;
GRANT CREATE SCHEMA ON DATABASE SNOWCONVERT_AI TO ROLE <migration_role>;

-- Schema level (grant after the first run creates the schemas,
-- or pre-create the schemas and grant before the first run)
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.DATA_VALIDATION TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.COMMON TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;

-- Future objects, so dynamically created tables, pipes, and procedures stay accessible
GRANT ALL PRIVILEGES ON FUTURE TABLES IN SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON FUTURE TABLES IN SCHEMA SNOWCONVERT_AI.DATA_VALIDATION TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON FUTURE TABLES IN SCHEMA SNOWCONVERT_AI.COMMON TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON FUTURE TABLES IN SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
GRANT ALL PRIVILEGES ON FUTURE PROCEDURES IN SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;

-- Internal stage used for task results
GRANT READ, WRITE ON STAGE SNOWCONVERT_AI.DATA_MIGRATION.TASK_RESULTS TO ROLE <migration_role>;
```

### Granular alternative

If `ALL PRIVILEGES` is too broad for your account’s policies, grant the specific object-creation and DML privileges the schemas need instead. Repeat the pattern for `DATA_VALIDATION`, `COMMON`, and `TEMP`, keeping the object types relevant to each schema (for example, `TEMP` needs `CREATE PIPE`, `CREATE STAGE`, and `CREATE TABLE` for validation result ingestion).

Copy code

```
GRANT USAGE ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT CREATE TABLE ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT CREATE STAGE ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT CREATE PIPE ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT CREATE PROCEDURE ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT CREATE FILE FORMAT ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;
GRANT USAGE ON ALL PROCEDURES IN SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE <migration_role>;

-- TEMP schema (data validation result ingestion)
GRANT CREATE PIPE ON SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
GRANT CREATE STAGE ON SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
GRANT CREATE TABLE ON SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
```

## Target database privileges

The target database and schema are where migrated tables are created and loaded.

Copy code

```
-- Database level
GRANT USAGE ON DATABASE <target_db> TO ROLE <migration_role>;
GRANT CREATE SCHEMA ON DATABASE <target_db> TO ROLE <migration_role>;

-- Schema level
GRANT USAGE ON SCHEMA <target_db>.<target_schema> TO ROLE <migration_role>;
GRANT CREATE TABLE ON SCHEMA <target_db>.<target_schema> TO ROLE <migration_role>;

-- Table-level DML for COPY INTO, MERGE, DELETE, and TRUNCATE during migration
GRANT SELECT, INSERT, UPDATE, DELETE, TRUNCATE ON ALL TABLES IN SCHEMA <target_db>.<target_schema> TO ROLE <migration_role>;
GRANT SELECT, INSERT, UPDATE, DELETE, TRUNCATE ON FUTURE TABLES IN SCHEMA <target_db>.<target_schema> TO ROLE <migration_role>;
```

These privileges cover the operations AIM DMV performs on the target during a workflow:

| Operation | SQL issued | Why |
| --- | --- | --- |
| Create target tables | `CREATE TABLE IF NOT EXISTS <table> (...)` | Auto-creates tables from the source schema. |
| Load data | `COPY INTO <table> FROM @stage/...` | Bulk loads from Parquet or CSV. |
| Upsert and dedup | `MERGE INTO <table>` and `DELETE FROM <table>` | Watermark sync and incremental deduplication. |
| Preflight schema | `CREATE TRANSIENT SCHEMA IF NOT EXISTS PREFLIGHT_<id>` | Bounded dry run before the real load. |
| Preflight tables | `CREATE TRANSIENT TABLE IF NOT EXISTS PREFLIGHT_<id>.<copy> LIKE <tgt>` | Copies the structure of the real target, which must already exist. |
| Preflight cleanup | `DROP SCHEMA IF EXISTS PREFLIGHT_<id> CASCADE` | Removes the transient schema after the workflow. |
| Staging tables | `CREATE OR REPLACE TRANSIENT TABLE <stg> LIKE <tgt>` | Intermediate staging for upserts. |
| Staging cleanup | `DROP TABLE IF EXISTS <staging_table>` | Removes the staging table after the merge. |
| Schema introspection | `SELECT ... FROM INFORMATION_SCHEMA.TABLES` or `COLUMNS` | Validates the target structure. |

Expand

Show lessSee more

## Warehouse privileges

Copy code

```
GRANT USAGE ON WAREHOUSE <warehouse_name> TO ROLE <migration_role>;
GRANT OPERATE ON WAREHOUSE <warehouse_name> TO ROLE <migration_role>;
GRANT MONITOR ON WAREHOUSE <warehouse_name> TO ROLE <migration_role>;
```

| Privilege | Reason |
| --- | --- |
| `USAGE` | Executes queries (`COPY INTO`, `MERGE`, DDL, and metadata reads). |
| `OPERATE` | Resumes the warehouse if it auto-suspends. |
| `MONITOR` | Reads query history for task tracking. |

Expand

Show lessSee more

## Optional privileges

Grant these only when your deployment or target uses the corresponding feature.

### External stage and storage integration

Required when you load from external cloud storage (S3, Azure Blob, or GCS) instead of Snowflake’s internal stage, including native L3 signature extracts (`unload`, `write_nos`, `dbms_cloud`, `cet_as`, `export_data`) and `cloud_direct`. PostgreSQL L3 uses `regular` with Worker COPY into the internal `TASK_RESULTS` stage, and IBM DB2 `regular` lands on that same internal stage, so those paths don’t need these grants.

Copy code

```
GRANT USAGE ON INTEGRATION <storage_integration_name> TO ROLE <migration_role>;
GRANT USAGE ON STAGE <db>.<schema>.<external_stage> TO ROLE <migration_role>;
GRANT READ, WRITE ON STAGE <db>.<schema>.<external_stage> TO ROLE <migration_role>;
```

`USAGE` and `READ`/`WRITE` on the Snowflake stage aren’t enough. The source **writer** identity and the Snowflake **storage integration** also need access on the same bucket, container, or prefix. This section is the grant list for that access. For which L3 strategy lands on which store, see [Object storage backends](../manual-migration/data-validation-configuration-reference#l3-extraction-object-storage).

#### Amazon S3

When files land on **Amazon S3**, two identities need access to the same bucket and prefix: the **writer** (Redshift, Oracle, Teradata, or the Worker for `cloud_direct`) and the **Snowflake storage integration** that reads the files through `externalStage`. These actions don’t apply to Azure Blob or GCS prefixes.

The Snowflake integration role needs `s3:GetBucketLocation`, `s3:GetObject`, `s3:GetObjectVersion`, `s3:ListBucket`, and `s3:DeleteObject`. See [Configure a Snowflake storage integration for Amazon S3](/user-guide/data-load-s3-config-storage-integration#label-s3-storage-integration-required-actions).

Writer IAM (the identity that creates the Parquet objects) depends on the strategy:

| `extraction.strategy` | Writer identity | Required S3 actions on the prefix |
| --- | --- | --- |
| `unload` | Redshift cluster IAM role (`unload_iam_role_arn`). The role must trust `redshift.amazonaws.com`. | `s3:PutObject`, `s3:DeleteObject`, `s3:AbortMultipartUpload`, `s3:ListBucket`, `s3:GetBucketLocation` |
| `dbms_cloud` | IAM user or role stored in the Oracle `DBMS_CLOUD` credential | `s3:PutObject`, `s3:GetObject`, `s3:ListBucket` |
| `write_nos` (S3 location) | Identity Teradata NOS uses (`write_nos_function_mapping`, authorization object, or access keys) | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListBucket`, `s3:GetBucketLocation` |
| `cloud_direct` | Worker credentials for `[connections.target.s3]` (`profile_name` or the host’s default AWS credentials) | `s3:PutObject`, `s3:AbortMultipartUpload`, `s3:ListBucket`, `s3:GetBucketLocation` |

Expand

Show lessSee more

`cet_as` and `export_data` don’t use S3. `regular` doesn’t use a customer object-store bucket.

#### Azure Blob Storage

When files land on **Azure Blob Storage**, two identities need access to the same container and prefix: the **writer** (SQL Server or Synapse CETAS, Teradata NOS, Oracle `DBMS_CLOUD`, or the Worker for `cloud_direct`) and the **Snowflake storage integration** that reads the files through `externalStage`.

Grant the Snowflake Azure service principal **Storage Blob Data Contributor** on the storage account or container. After you create the integration, consent the `AZURE_CONSENT_URL` and assign the role to the app name from `DESC STORAGE INTEGRATION`. See [Configure an Azure container for loading data](/user-guide/data-load-azure-config#label-configuring-azure-storage-integration).

Writer access depends on the strategy:

| `extraction.strategy` | Writer identity | Required Azure access on the container |
| --- | --- | --- |
| `cet_as` | Identity behind the SQL Server or Synapse `DATABASE SCOPED CREDENTIAL` used by the external data source | **Storage Blob Data Contributor** (CETAS writes Parquet) |
| `write_nos` with `/az/` | Identity Teradata NOS uses | Write, create, and list blobs on the container |
| `dbms_cloud` to an Azure URI | Credential stored in Oracle `DBMS_CLOUD` | Write (and read, if the credential also lists objects) on that URI |
| `cloud_direct` | Worker credentials for `[connections.target.blob]` (connection string, account key, SAS token, or default credential) | **Storage Blob Data Contributor**, or a SAS token with Write, Create, and List |

Expand

Show lessSee more

If you use a SAS token instead of a storage integration, include Read, List, Write, Add, Create, and Permanent Delete. See the SAS option on [Configure an Azure container for loading data](/user-guide/data-load-azure-config).

#### Google Cloud Storage

When files land on **Google Cloud Storage**, two identities need access to the same bucket and prefix: the **writer** (Teradata NOS, BigQuery `EXPORT DATA`, Oracle `DBMS_CLOUD`, or the Worker for `cloud_direct`) and the **Snowflake GCS service account** from `DESC STORAGE INTEGRATION` (`STORAGE_GCS_SERVICE_ACCOUNT`).

Grant `storage.buckets.get`, `storage.objects.get`, `storage.objects.list`, and `storage.objects.delete` (for example `roles/storage.objectAdmin`). See [Configure an integration for Google Cloud Storage](/user-guide/data-load-gcs-config).

Writer IAM depends on the strategy:

| `extraction.strategy` | Writer identity | Required GCS access on the prefix |
| --- | --- | --- |
| `write_nos` with `/gs/` | Identity Teradata NOS uses | Create (and typically get/list) objects |
| `export_data` | BigQuery job identity (`EXPORT DATA`). See [Google BigQuery](#google-bigquery). | `storage.objects.create` and `storage.objects.delete` |
| `dbms_cloud` to a GCS URI | Credential stored in Oracle `DBMS_CLOUD` | Create objects on that URI |
| `cloud_direct` | Worker credentials for `[connections.target.gcs]` (`credential_file_path` or Application Default Credentials) | `storage.objects.create` (and `storage.objects.delete` to replace earlier files) |

Expand

Show lessSee more

Stage URLs often use `gcs://` while Worker TOML uses `gs://`. Treat those as the same bucket.

### Iceberg table targets

Required when you migrate into Iceberg tables.

Copy code

```
GRANT CREATE ICEBERG TABLE ON SCHEMA <target_db>.<target_schema> TO ROLE <migration_role>;
GRANT USAGE ON EXTERNAL VOLUME <external_volume_name> TO ROLE <migration_role>;
GRANT USAGE ON INTEGRATION <catalog_integration_name> TO ROLE <migration_role>;
```

The Iceberg strategy you choose determines which additional privileges apply:

| Strategy | Additional privileges |
| --- | --- |
| `catalog_link` | `USAGE` on the catalog integration. |
| `convert_to_managed` | `USAGE` on the catalog integration, plus `OWNERSHIP` or `ALTER` on the Iceberg table. |
| `copy_files` | `USAGE` on the source data stage. |

Expand

Show lessSee more

### Snowpipe monitoring

AIM DMV creates and drops Snowpipes in the `TEMP` schema to ingest data-validation results. `CREATE PIPE` on `TEMP` (granted above) covers creation. To also monitor pipe status, add:

Copy code

```
GRANT MONITOR ON ALL PIPES IN SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
GRANT MONITOR ON FUTURE PIPES IN SCHEMA SNOWCONVERT_AI.TEMP TO ROLE <migration_role>;
```

### Workers on Snowpark Container Services

Required when you run Workers in SPCS, which reads source credentials from a secret and reaches the source system through an external access integration. For the full SPCS setup, see [Deploying workers](./deploy-workers).

A Worker created with `scai data worker setup --dcp` also needs privileges on the Data Connectivity Proxy. Creating the proxy requires `CREATE DATA CONNECTIVITY PROXY` on the account, or the `ACCOUNTADMIN` role. Reusing one requires `USAGE` on the proxy. Creating the proxy’s integration, and adding an integration to a shared proxy, requires `CREATE INTEGRATION` on the account. Issuing certificates and minting the bootstrap token require `OWNERSHIP` of the proxy. See [Reach a private source with Data Connectivity Proxy](./deploy-workers#reach-a-private-source-with-data-connectivity-proxy).

Copy code

```
-- Source credential secret mounted into the Worker service
GRANT READ ON SECRET <db>.<schema>.<secret_name> TO ROLE <migration_role>;

-- External access integration for network egress to the source database
GRANT USAGE ON INTEGRATION <eai_name> TO ROLE <migration_role>;
```

Grant `READ` on every other secret bound into the Worker service too, such as an Azure `cloud_direct` credential or a Teradata token. For which Worker variables are secrets, see [Environment variables](../manual-migration/data-migration-configuration-reference#environment-variables).

## Quick-start role setup

Copy this script and replace the placeholders (`<wh>`, `<target_db>`, `<target_schema>`, `<migration_user>`, and the optional integrations) for your environment. Uncomment the external stage and Iceberg sections only if you use them.

Copy code

```
-- 1. Create a dedicated role
CREATE ROLE IF NOT EXISTS DMV_MIGRATION_ROLE;

-- 2. Warehouse
GRANT USAGE, OPERATE, MONITOR ON WAREHOUSE <wh> TO ROLE DMV_MIGRATION_ROLE;

-- 3. Metadata database
GRANT USAGE, CREATE SCHEMA ON DATABASE SNOWCONVERT_AI TO ROLE DMV_MIGRATION_ROLE;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.DATA_MIGRATION TO ROLE DMV_MIGRATION_ROLE;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.DATA_VALIDATION TO ROLE DMV_MIGRATION_ROLE;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.COMMON TO ROLE DMV_MIGRATION_ROLE;
GRANT ALL PRIVILEGES ON SCHEMA SNOWCONVERT_AI.TEMP TO ROLE DMV_MIGRATION_ROLE;

-- 4. Target database
GRANT USAGE, CREATE SCHEMA ON DATABASE <target_db> TO ROLE DMV_MIGRATION_ROLE;
GRANT ALL PRIVILEGES ON SCHEMA <target_db>.<target_schema> TO ROLE DMV_MIGRATION_ROLE;
GRANT SELECT, INSERT, UPDATE, DELETE, TRUNCATE ON FUTURE TABLES IN SCHEMA <target_db>.<target_schema> TO ROLE DMV_MIGRATION_ROLE;

-- 5. External stage integration (optional)
-- GRANT USAGE ON INTEGRATION <storage_integration> TO ROLE DMV_MIGRATION_ROLE;
-- GRANT USAGE ON STAGE <db>.<schema>.<external_stage> TO ROLE DMV_MIGRATION_ROLE;
-- GRANT READ, WRITE ON STAGE <db>.<schema>.<external_stage> TO ROLE DMV_MIGRATION_ROLE;

-- 6. Iceberg target (optional)
-- GRANT CREATE ICEBERG TABLE ON SCHEMA <target_db>.<target_schema> TO ROLE DMV_MIGRATION_ROLE;
-- GRANT USAGE ON EXTERNAL VOLUME <external_volume> TO ROLE DMV_MIGRATION_ROLE;
-- GRANT USAGE ON INTEGRATION <catalog_integration> TO ROLE DMV_MIGRATION_ROLE;

-- 7. Assign the role to the connection user
GRANT ROLE DMV_MIGRATION_ROLE TO USER <migration_user>;
ALTER USER <migration_user> SET DEFAULT_ROLE = DMV_MIGRATION_ROLE;
```

## Objects created at runtime

AIM DMV creates objects as workflows run. This is why the metadata and target grants include `FUTURE` objects: without them, the role can’t operate objects it creates after the initial grant.

| Object | Location | Lifecycle |
| --- | --- | --- |
| `TASK_QUEUE`, `WORKFLOW`, `TABLE_METADATA`, `PARTITION_METADATA`, `SCHEMA_MIGRATION` | `SNOWCONVERT_AI.DATA_MIGRATION` | Persistent. |
| `TASK_RESULTS` (internal stage) | `SNOWCONVERT_AI.DATA_MIGRATION` | Persistent. |
| `PARQUET_FILE_FORMAT`, `CSV_FILE_FORMAT`, and stored procedures | `SNOWCONVERT_AI.DATA_MIGRATION` | Persistent. |
| Validation result Snowpipes | `SNOWCONVERT_AI.TEMP` | Per-workflow, auto-cleaned. |
| Target tables | `<target_db>.<target_schema>` | Persistent. |
| `PREFLIGHT_<id>` schema | `<target_db>` | Per-workflow, dropped when the workflow ends unless `preflightKeepSchema` is `true`. See [Preflight: a bounded dry run](../manual-migration/data-migration-configuration-reference#preflight-bounded-dry-run). |
| Transient staging tables | `<target_db>.<target_schema>` | Per-partition, auto-dropped. |
| Staged intermediate files | `TASK_RESULTS` stage, and external stages used by server-side extraction | Per-workflow, governed by `cleanUpTransientResources`. See [Cleaning up transient resources](../manual-migration/data-migration-configuration-reference#cleaning-up-transient-resources). |

Expand

Show lessSee more

If a workflow fails or is canceled, its staged files stay behind when `cleanUpTransientResources` is `on-success` (the default). That’s deliberate, so you can inspect them. Set the property to `always` when you’d rather not accumulate them.

## Customizing metadata database and schema names

You can change the default metadata database and schema names with environment variables on the Orchestrator. If you override any of these, adjust the `GRANT` statements above to reference your custom names.

| Environment variable | Default | Controls |
| --- | --- | --- |
| `CUSTOM_SNOWFLAKE_DATABASE_FOR_METADATA` | `SNOWCONVERT_AI` | Metadata database name. |
| `CUSTOM_SNOWFLAKE_SCHEMA_FOR_DATA_MIGRATION_METADATA` | `DATA_MIGRATION` | Migration schema name. |
| `CUSTOM_SNOWFLAKE_SCHEMA_FOR_DATA_VALIDATION_METADATA` | `DATA_VALIDATION` | Validation schema name. |
| `CUSTOM_SNOWFLAKE_SCHEMA_FOR_COMMON_METADATA` | `COMMON` | Common schema name. |
| `CUSTOM_SNOWFLAKE_SCHEMA_FOR_TEMP_METADATA` | `TEMP` | Temp and pipe schema name. |

Expand

Show lessSee more

Workers need matching values in their own configuration, because they read these locations from Worker TOML rather than from the Orchestrator’s environment. The SPCS Worker image builds that TOML from the same environment variables, and `scai data worker setup` sets them. See [Matching metadata locations between the Orchestrator and Workers](../manual-migration/data-migration-configuration-reference#matching-metadata-locations).

For every other environment variable the Orchestrator and Workers read, including metadata storage mode, task retries, secret resolution, and Teradata TPT selection, see [Environment variables](../manual-migration/data-migration-configuration-reference#environment-variables).

## Source platform privileges

AIM DMV Workers connect to your source platform to read table metadata, infer keys, estimate sizes, and extract data. Grant the privileges below to the source database user the Workers connect as (the user configured in `connections.source.<platform>`). Share this section with your source platform’s database administrator.

The requirements differ by platform, but the pattern is the same everywhere: read access to the tables being migrated, plus visibility into the platform’s system catalog. Row-level data validation (L3) sometimes needs an extra hashing privilege. Native L3 extracts that write Parquet to object storage also need the [cloud storage IAM](#external-stage-and-storage-integration) on the writer identity and the Snowflake storage integration.

The following table summarizes the requirements. Each platform’s grants and details follow.

| Platform | Primary requirement | Catalog access | Data validation (L3) extra |
| --- | --- | --- | --- |
| Oracle | `SELECT` on source tables | Automatic (`ALL_*` views) | `EXECUTE ON DBMS_CRYPTO` (LOB columns only); `DBMS_CLOUD` plus object-store IAM when using `dbms_cloud` |
| SQL Server | `SELECT` on source schema and `VIEW DATABASE STATE` | `VIEW DEFINITION` | CETAS needs `CREATE EXTERNAL TABLE` and Azure Blob writer access |
| Azure Synapse | Same as SQL Server | Same as SQL Server | CETAS needs `CREATE EXTERNAL TABLE` and Azure Blob writer access |
| Amazon Redshift | `SELECT` on source tables and `USAGE` on schema | Automatic (`information_schema`) | `UNLOAD` needs S3 IAM on the cluster role (`unload_iam_role_arn`) |
| Teradata | `SELECT` on source database and `SELECT` on `DBC` | Explicit `SELECT` on `DBC.*V` views | `HASH_MD5` UDF and `EXECUTE FUNCTION`; `WRITE_NOS` plus object-store IAM |
| Google BigQuery | `roles/bigquery.dataViewer` on the dataset and `bigquery.jobs.create` on the project | Automatic (`INFORMATION_SCHEMA`) | `export_data` needs GCS writer access (`storage.objects.create` and `storage.objects.delete`) |
| PostgreSQL | `SELECT` on source tables and `USAGE` on schema | Automatic (`pg_catalog`, `information_schema`) | Recommended extract is COPY (`regular`); no extra SQL grant |
| IBM DB2 | `SELECT` on source tables and views | Automatic (`SYSCAT` views and `SYSIBM.SYSDUMMY1` are readable by `PUBLIC` by default) | `regular` needs no extra SQL grant. `cloud_direct` needs the [external stage grants](#external-stage-and-storage-integration) |

Expand

Show lessSee more

### Oracle

AIM DMV connects to Oracle to extract table metadata, infer keys, and read data. It queries Oracle’s `ALL_*` dictionary views rather than the `DBA_*` views, so the connected user only needs visibility into the objects granted to it.

#### Dictionary views queried

| View | Purpose |
| --- | --- |
| `ALL_TAB_COLUMNS` | Column metadata (name, data type, precision, scale, nullability, ordinal). |
| `ALL_TABLES` | Table existence check. `NUM_ROWS` isn’t relied on; `COUNT(*)` is used instead. |
| `ALL_OBJECTS` | Object type detection (table compared to view). |
| `ALL_CONSTRAINTS` | Primary key (`P`), unique (`U`), and foreign key (`R`) constraint discovery. |
| `ALL_CONS_COLUMNS` | Constraint column membership and ordering. |
| `USER_SEGMENTS` | Table size estimation, only when the owner matches the session user. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Run as SYS, SYSTEM, or a DBA-privileged user.
-- Replace <source_user> with the Oracle user the Workers connect as.
-- Replace <source_schema> and <table_name> with the objects being migrated.

-- Read access to the tables being migrated
GRANT SELECT ON <source_schema>.<table_name> TO <source_user>;

-- Data validation (L3) with LOB columns (CLOB, NCLOB, BLOB)
GRANT EXECUTE ON DBMS_CRYPTO TO <source_user>;

-- DBMS_CLOUD-based extraction (Oracle Cloud), optional
-- GRANT EXECUTE ON DBMS_CLOUD TO <source_user>;
-- GRANT CREATE CREDENTIAL TO <source_user>;
```

The `ALL_*` dictionary views need no explicit grant. They automatically show any object the user can `SELECT` from.

#### Key points

- The `DBA_*` views aren’t required. AIM DMV uses only `ALL_*` views, which show the objects the user can access.
- `SELECT` on the source tables is the primary requirement. The `ALL_*` views populate automatically once the user has object access.
- `USER_SEGMENTS` is used for size estimation when the table owner matches the connected user. For cross-schema tables, size defaults to 0 and partitioning falls back to `COUNT(*)`.
- `COUNT(*)` runs on each source table for accurate row counts (used for partitioning), which requires `SELECT` on the table.

#### Queries executed on source tables

| Operation | Query | Privilege needed |
| --- | --- | --- |
| Row count (metadata) | `SELECT COUNT(*) FROM <owner>.<table>` | `SELECT` on table |
| Schema discovery | `SELECT ... FROM ALL_TAB_COLUMNS WHERE owner = ... AND table_name = ...` | Automatic with `SELECT` on the object |
| Object type detection | `SELECT ... FROM ALL_OBJECTS WHERE owner = ... AND object_name = ...` | Automatic |
| Primary key inference | `SELECT ... FROM ALL_CONSTRAINTS JOIN ALL_CONS_COLUMNS ... WHERE constraint_type = 'P'` | Automatic |
| Unique key inference | Same as above with `constraint_type = 'U'` | Automatic |
| Foreign key discovery | Same as above with `constraint_type = 'R'` | Automatic |
| Table size | `SELECT ... FROM USER_SEGMENTS WHERE segment_name = ...` | Own schema only; otherwise returns 0 |
| Data extraction | `SELECT <columns> FROM <owner>.<table> [WHERE ...]` | `SELECT` on table |
| L3 row hashing (validation) | `SELECT RAWTOHEX(DBMS_CRYPTO.HASH(col, 2)) ...` | `SELECT` and `EXECUTE ON DBMS_CRYPTO` (LOBs only) |

Expand

Show lessSee more

#### Data validation requirements

For L3 row validation with LOB columns:

| Requirement | Detail |
| --- | --- |
| `EXECUTE ON DBMS_CRYPTO` | Required only for tables with `CLOB`, `NCLOB`, or `BLOB` columns. |
| Purpose | Hashes the full LOB content on the source for row-level comparison. |
| Without the grant | Row-level validation fails for LOB columns. |
| Non-LOB tables | Don’t need this grant. |

Expand

Show lessSee more

#### Identifier handling

AIM DMV maps workflow JSON names to Oracle data-dictionary spelling:

- Unquoted names (all-upper or all-lower in the workflow JSON) become uppercase in catalog queries.
- Mixed-case or quoted names keep their exact spelling in catalog filters.

If `ALL_TAB_COLUMNS` returns no rows for a table, verify that the schema and table names match Oracle’s dictionary casing.

#### Connection methods

| Method | Config keys | Notes |
| --- | --- | --- |
| EZ Connect (thin mode) | `host`, `port`, `service_name` | Default; no Oracle Client needed. |
| TNS alias | `tns_alias`, `tns_admin` | Uses `tnsnames.ora`. |
| Oracle Wallet (ATP/ADW) | `wallet_directory`, `wallet_password` | For Autonomous Database. |
| Thick mode (legacy) | `oracle_thick_mode = true` | For 10g password verifiers. |
| ODBC fallback | `odbc_driver` | Only when the `oracledb` package isn’t installed. |

Expand

Show lessSee more

#### Quick-start grants

Copy code

```
-- Minimal grants for a full-schema Oracle migration.
-- Run as a DBA or the schema owner with GRANT OPTION.

-- Grant SELECT on every table in the source schema
BEGIN
  FOR t IN (SELECT table_name FROM all_tables WHERE owner = '<source_schema>') LOOP
    EXECUTE IMMEDIATE 'GRANT SELECT ON <source_schema>.' || t.table_name || ' TO <source_user>';
  END LOOP;
END;
/

-- For L3 validation with LOB columns
GRANT EXECUTE ON DBMS_CRYPTO TO <source_user>;
```

### SQL Server

#### System views queried

| View or object | Purpose |
| --- | --- |
| `INFORMATION_SCHEMA.COLUMNS` | Column metadata (name, data type, precision, scale, nullability, ordinal). |
| `sys.tables` | Table existence and metadata joins. |
| `sys.schemas` | Schema name resolution. |
| `sys.indexes` | Index metadata for key inference (clustered, unique). |
| `sys.index_columns` | Index column membership. |
| `sys.partitions` | Row count (`SUM(p.rows)`). |
| `sys.allocation_units` | Table size (`SUM(total_pages)`). |
| `sys.objects` | Object type detection (table compared to view). |
| `sys.columns` | Column metadata (user-defined types, vector metadata). |
| `sys.types` | User-defined type resolution. |
| `information_schema.table_constraints` | Primary key constraint discovery. |
| `information_schema.key_column_usage` | Constraint column membership. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Replace <source_user> with the login or user the Workers connect as.
-- Replace <source_db> and <source_schema> with the source objects.

USE <source_db>;

-- Read access to the tables being migrated
GRANT SELECT ON SCHEMA::<source_schema> TO <source_user>;

-- System catalog access for metadata queries
GRANT VIEW DEFINITION ON SCHEMA::<source_schema> TO <source_user>;

-- Row count and size (sys.partitions, sys.allocation_units)
GRANT VIEW DATABASE STATE TO <source_user>;

-- Alternative: db_datareader includes SELECT on all tables plus catalog access
-- ALTER ROLE db_datareader ADD MEMBER <source_user>;

-- CETAS extraction, optional
GRANT CREATE EXTERNAL TABLE TO <source_user>;
GRANT ALTER ON SCHEMA::<source_schema> TO <source_user>;
```

#### Key points

- `VIEW DEFINITION` is needed for `sys.indexes`, `sys.index_columns`, `sys.columns`, and `sys.types` to be visible for the schema.
- `VIEW DATABASE STATE` enables access to `sys.dm_db_partition_stats` and `sys.allocation_units` for row count and size.
- `INFORMATION_SCHEMA` views are visible to any user with `SELECT` on the underlying objects.
- The connection is database-scoped. Azure SQL Database doesn’t support `USE` statements, so set the database in the connection string.
- CETAS extraction also requires access to pre-created external data source and Parquet external file format objects. Azure SQL Database doesn’t support CETAS; use `cloud_direct` instead.

#### Operations performed

| Operation | Query | Privilege |
| --- | --- | --- |
| Row count and size | `SELECT SUM(p.rows), SUM(a.total_pages) FROM sys.tables JOIN sys.partitions ...` | `VIEW DATABASE STATE` |
| Schema discovery | `SELECT ... FROM INFORMATION_SCHEMA.COLUMNS` | `SELECT` on table |
| Object type | `SELECT ... FROM sys.objects JOIN sys.schemas WHERE type IN ('U','V')` | `VIEW DEFINITION` |
| Key inference | `SELECT ... FROM sys.indexes JOIN sys.index_columns ...` | `VIEW DEFINITION` |
| Data extraction | `SELECT <columns> FROM [schema].[table] ...` | `SELECT` on table |
| CETAS extraction | `CREATE EXTERNAL TABLE ... AS SELECT ...` | `CREATE EXTERNAL TABLE`, `ALTER` on the source CETAS export schema, and access to the external data source and file format |
| L3 row hashing (validation) | `SELECT HASHBYTES('MD5', ...) FROM ...` | `SELECT` on table |

Expand

Show lessSee more

### Azure Synapse

Azure Synapse (Dedicated SQL Pool and Serverless SQL Pool) uses the same T-SQL system views as SQL Server, but connects through its own `connections.source.azure_synapse` configuration. Apply the SQL Server grants above, with these differences:

- Dedicated Pool: same as SQL Server, using `sys.indexes`, `sys.index_columns`, and `INFORMATION_SCHEMA.COLUMNS`.
- Serverless Pool: `INFORMATION_SCHEMA.COLUMNS` is used for schema discovery, and `sys` views can have limited availability.
- CETAS extraction (optional): when you use the `CREATE EXTERNAL TABLE AS SELECT` extraction strategy, the user also needs the grants below, plus access to pre-created external data source and external file format objects.

Copy code

```
GRANT CREATE EXTERNAL TABLE TO <source_user>;
GRANT ALTER ON SCHEMA::<source_schema> TO <source_user>;
```

### Amazon Redshift

#### System views queried

| View | Purpose |
| --- | --- |
| `SVV_TABLE_INFO` | Row count (`tbl_rows`) and table size (`size`, in MB). |
| `information_schema.columns` | Column metadata (name, data type, precision, scale, nullability, ordinal). |
| `information_schema.tables` | Object type detection (table compared to view). |
| `information_schema.table_constraints` | Primary key constraint discovery. |
| `information_schema.key_column_usage` | Constraint column membership. |
| `SVV_EXTERNAL_COLUMNS` | Schema for external (Spectrum or Iceberg) tables. |
| `SVV_EXTERNAL_TABLES` | Detection of external tables. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Replace <source_user> with the Redshift user the Workers connect as.
-- Replace <source_schema> with the schema being migrated.

-- Read access to the tables being migrated
GRANT USAGE ON SCHEMA <source_schema> TO <source_user>;
GRANT SELECT ON ALL TABLES IN SCHEMA <source_schema> TO <source_user>;

-- External tables (Spectrum or Iceberg)
GRANT USAGE ON SCHEMA <external_schema> TO <source_user>;
GRANT SELECT ON ALL TABLES IN SCHEMA <external_schema> TO <source_user>;
```

#### Key points

- `SVV_TABLE_INFO` shows only the tables the user owns, or all tables for a superuser. If the row count returns NULL, AIM DMV falls back to `COUNT(*)`.
- `information_schema` views are visible when the user has `SELECT` on the underlying tables.
- `UNLOAD` to S3 requires `SELECT` on the source table. Redshift grants `UNLOAD` implicitly with `SELECT`. The cluster IAM role (`unload_iam_role_arn`) still needs the [Amazon S3](#amazon-s3) writer actions on the unload prefix.
- External tables (Spectrum or Iceberg) use `SVV_EXTERNAL_COLUMNS` and `SVV_EXTERNAL_TABLES`, and require `USAGE` on the external schema.

### Teradata

#### System views queried

| View or command | Purpose |
| --- | --- |
| `DBC.TablesV` | Object type detection (table compared to view, via `TableKind`). |
| `DBC.ColumnsV` | Column metadata (name, data type, precision, nullability). |
| `DBC.ColumnsQV` | Full view column metadata for L1 schema validation. |
| `DBC.TableStatsV` | Row count (`RowCount` from collected statistics). |
| `DBC.TableSizeV` | Table size (`CurrentPerm`, in bytes). |
| `DBC.Indices` | Primary and unique index discovery for key inference. |
| `HELP COLUMN <table>` | Basic view column metadata when `DBC.ColumnsQV` isn’t available. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Replace <source_user> with the Teradata user the Workers connect as.
-- Replace <source_db> with the source database.

-- Read access to the tables being migrated
GRANT SELECT ON <source_db> TO <source_user>;

-- DBC dictionary access for metadata queries
GRANT SELECT ON DBC.TablesV TO <source_user>;
GRANT SELECT ON DBC.ColumnsV TO <source_user>;
GRANT SELECT ON DBC.ColumnsQV TO <source_user>;
GRANT SELECT ON DBC.TableStatsV TO <source_user>;
GRANT SELECT ON DBC.TableSizeV TO <source_user>;
GRANT SELECT ON DBC.Indices TO <source_user>;

-- Data validation (L3): HASH_MD5 UDF, installed in the same database as
-- connections.source.teradata.database
GRANT EXECUTE FUNCTION ON <source_db>.HASH_MD5 TO <source_user>;

-- WRITE_NOS extraction to S3, Azure, or GCS, optional
-- GRANT EXECUTE ON SYSLIB.WRITE_NOS TO <source_user>;
```

#### Key points

- `DBC` views require explicit `SELECT` grants on Teradata, unlike Oracle’s `ALL_*` views.
- `DBC.TableStatsV.RowCount` depends on collected statistics. If it’s stale or NULL, AIM DMV falls back to `COUNT(*)`.
- `HASH_MD5` isn’t a built-in function. A DBA must install it in the same database the Worker uses as its default, or row-level validation fails.
- `DBC.ColumnsQV` provides full metadata for view schema validation. If it’s unavailable, AIM DMV falls back to `HELP COLUMN` and compares only column names and data types.
- Teradata identifiers are case-insensitive by default; AIM DMV normalizes them to the `DBC` spelling.

#### Data validation requirements

| Requirement | Detail |
| --- | --- |
| `HASH_MD5` UDF | Must exist in the Worker’s default database; used for L3 row-hash validation. |
| `EXECUTE FUNCTION` privilege | Granted on the `HASH_MD5` UDF. |
| Not built-in | A DBA must install the `HASH_MD5` UDF before row-level validation can run. |

Expand

Show lessSee more

### Google BigQuery

BigQuery uses IAM roles rather than SQL `GRANT` statements. Grant the following to the service account the Workers connect as: read access on the dataset, and permission to run query jobs in the project set by `project_id`.

#### System views queried

| View | Purpose |
| --- | --- |
| `INFORMATION_SCHEMA.COLUMNS` | Column metadata (name, data type, ordinal, nullability). |
| `INFORMATION_SCHEMA.TABLES` | Object type detection and table existence. |
| `INFORMATION_SCHEMA.TABLE_CONSTRAINTS` | Primary key discovery. |
| `INFORMATION_SCHEMA.KEY_COLUMN_USAGE` | Constraint column membership. |
| `__TABLES__` | Row count and size estimation. |

Expand

Show lessSee more

#### Required IAM permissions

```
# Option A: predefined roles (recommended)
roles/bigquery.dataViewer    # On the dataset: read tables and metadata
roles/bigquery.jobUser       # On the project: run query jobs

# Option B: granular permissions
bigquery.tables.get          # Table metadata
bigquery.tables.getData      # Read table data (extraction)
bigquery.tables.list         # List tables in the dataset
bigquery.jobs.create         # Run queries (COUNT(*), extraction, EXPORT DATA)

# For export_data (BigQuery EXPORT DATA to GCS)
storage.objects.create       # Write Parquet files under the export prefix
storage.objects.delete       # Overwrite earlier export files under that prefix
```

#### Key points

- BigQuery uses IAM rather than SQL `GRANT` statements.
- `roles/bigquery.dataViewer` alone doesn’t let the service account run queries. Also grant `bigquery.jobs.create`, for example through `roles/bigquery.jobUser` on the project.
- `export_data` needs `storage.objects.create` and `storage.objects.delete` on the GCS bucket and prefix that `EXPORT DATA` writes to. The Snowflake GCS service account from `DESC STORAGE INTEGRATION` also needs access to that prefix, with the roles listed in [Google Cloud Storage](#l3-extraction-gcs-iam).
- `regular` extraction needs no GCS access. The Worker reads rows through the BigQuery API and uploads them to the internal stage.
- `INFORMATION_SCHEMA` is scoped to the dataset (`project.dataset.INFORMATION_SCHEMA.COLUMNS`).
- BigQuery’s `INFORMATION_SCHEMA.COLUMNS` doesn’t expose `numeric_precision` or `numeric_scale` natively; AIM DMV derives them by parsing `data_type`.

### PostgreSQL

#### System views queried

| View | Purpose |
| --- | --- |
| `information_schema.columns` | Column metadata (name, data type, precision, scale, nullability, ordinal). |
| `information_schema.tables` | Object type detection (table compared to view). |
| `information_schema.table_constraints` | Primary key constraint discovery. |
| `information_schema.key_column_usage` | Constraint column membership. |
| `pg_catalog.pg_class` | Object type detection and table metadata. |
| `pg_catalog.pg_namespace` | Schema resolution. |
| `pg_catalog.pg_index` | Index-based key inference. |
| `pg_catalog.pg_attribute` | Index column membership. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Replace <source_user> with the PostgreSQL user the Workers connect as.
-- Replace <source_schema> with the schema being migrated.

-- Read access to the tables being migrated
GRANT USAGE ON SCHEMA <source_schema> TO <source_user>;
GRANT SELECT ON ALL TABLES IN SCHEMA <source_schema> TO <source_user>;

-- Read access to tables created later in the schema
ALTER DEFAULT PRIVILEGES IN SCHEMA <source_schema>
    GRANT SELECT ON TABLES TO <source_user>;
```

#### Key points

- `pg_catalog` views are readable by all PostgreSQL users by default, so they need no explicit grant.
- `information_schema` shows the objects the user can access, the same as Oracle’s `ALL_*` behavior.
- `USAGE` on the schema is required before any object within it is accessible.
- Row count uses `COUNT(*)`, because PostgreSQL doesn’t keep a reliable pre-computed row count.
- PostgreSQL folds unquoted identifiers to lowercase, the opposite of Oracle; AIM DMV normalizes accordingly.
- Recommended L3 extract is **regular** with Worker COPY (`use_copy = true`). That uses the same `SELECT` grants and the internal `TASK_RESULTS` stage. It doesn’t need an external stage or object-store IAM.

### IBM DB2

AIM DMV connects to IBM DB2 for Linux, UNIX, and Windows to read table metadata, infer keys, and extract data. The connected user needs `SELECT` on every table or view being migrated or validated.

#### Catalog views queried

| View | Purpose |
| --- | --- |
| `SYSCAT.TABLES` | Table metadata and size estimate. Row count uses `COUNT(*)`. |
| `SYSCAT.COLUMNS` | Column metadata (name, data type, nullability, and ordinal position). |
| `SYSCAT.INDEXES` | Primary, unique, and non-unique index discovery. |
| `SYSCAT.INDEXCOLUSE` | Index column membership. Index `INCLUDE` columns aren’t part of the key. |
| `SYSIBM.SYSDUMMY1` | Connectivity check. |

Expand

Show lessSee more

#### Required grants

Copy code

```
-- Replace <source_user> with the DB2 user the Workers connect as.
-- Replace MYSCHEMA with the schema being migrated.

GRANT SELECT ON TABLE MYSCHEMA.CUSTOMERS TO USER <source_user>;
```

Repeat the `GRANT` for each table or view in the workflow. To cover a schema, grant `SELECT` on the tables in that schema to the Worker user.

#### Key points

- On LUW, `SYSCAT.TABLES`, `SYSCAT.COLUMNS`, `SYSCAT.INDEXES`, `SYSCAT.INDEXCOLUSE`, and `SYSIBM.SYSDUMMY1` are readable by `PUBLIC` by default, so they usually need no extra grant.
- `regular` extraction and `regular` L3 use those `SELECT` grants and the internal stage. They don’t need an external stage.
- `cloud_direct` uses the same source `SELECT` grants and also needs the [external stage and storage integration](#external-stage-and-storage-integration) grants, because the Worker writes Parquet to object storage.
- Unquoted identifiers are folded to uppercase.

## Related content

- [Data Migration & Validation overview](./overview)
- [The SNOWCONVERT\_AI database](./snowconvert-ai-database)
- [Deploying workers](./deploy-workers)
- [Data migration](./data-migration)
- [Data validation](./data-validation)
- [L3 extraction](../manual-migration/data-validation-configuration-reference#l3-extraction)
- [How AIM DMV handles your data with AI](./ai-and-data-handling)
