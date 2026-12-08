# Validating Data from Teradata

This page covers Teradata-specific setup for [Data validation](./data-validation). For workflow and Worker field definitions, see [Data validation configuration reference](../manual-migration/data-validation-configuration-reference). For SnowConvert AI CLI commands, see [Manual Migration: Data validation](../manual-migration/data-validation).

## Prerequisites

Before you validate Teradata data, make sure the following are in place:

- **Teradata connectivity on Workers**: Same as data migration. Prefer **`teradatasql`** when available; otherwise set **`odbc_driver`** to the exact registered driver name. Optional **`dbc_name`**, port **1025** by default, optional **`authentication`** (TD2, LDAP, KRB5).
- **HASH\_MD5 UDF (required for L3 row fingerprinting)**: See [HASH\_MD5 UDF](#hash_md5-udf) below.
- **L3 object storage (Recommended)**: Use **WRITE\_NOS** (`extraction.strategy: write_nos`) so signatures land on S3, Azure Blob, or GCS (`write_nos_location_scheme` `/s3/`, `/az/`, or `/gs/`), with the same Worker `write_nos_*` TOML and Snowflake external stage as migration. Schema and metrics validation still read Teradata over SQL. **`tbuild`** isn’t required for validation. See [Object storage backends](../manual-migration/data-validation-configuration-reference#l3-extraction-object-storage) and [External stage and storage integration](./required-privileges#external-stage-and-storage-integration).

## HASH\_MD5 UDF

Teradata does not provide a built-in SQL function that Cloud Data Validation can use for row fingerprinting. Instead, validation generates SQL that calls a custom user-defined function named **`HASH_MD5`**.

### What HASH\_MD5 does

**`HASH_MD5`** is a C language UDF you install on Teradata. Row-level validation uses it to fingerprint each source row and compares the result against a matching hash on the Snowflake target. Schema and metrics validation don’t use it.

### Where the UDF must be installed

| Requirement | Detail |
| --- | --- |
| **Function name** | **`HASH_MD5`** by default. Set **`hashMd5Function`** to call a function in another database |
| **Database** | Same database as **`[connections.source.teradata].database`** in the Worker TOML, unless `hashMd5Function` names the database |
| **Name qualification** | Without `hashMd5Function`, generated SQL calls **`HASH_MD5(...)`** without a database prefix |
| **Multiple source databases** | Install the UDF once and set `hashMd5Function`, or install it in **each** Teradata database used as a Worker source database |

Expand

Show lessSee more

When the Worker connects, Teradata uses the **`database`** value in Worker TOML as the session default. Unqualified **`HASH_MD5`** resolves only in that database.

To use one installation for every source database, set **`hashMd5Function`** at the top level of the validation workflow to `DATABASE.FUNCTION`:

Copy code

```
hashMd5Function: DV_UDFS.HASH_MD5
```

The value is a function name, or a database and a function name. Teradata has no schemas, so a name with more than two parts is rejected. `hashMd5Function` is a workflow-level setting; a table entry can’t set it. It applies only to Teradata sources, and a workflow for another source is rejected. A migration workflow that uses [`adoption`](../manual-migration/data-migration-configuration-reference#adopting-an-existing-target) with `check: row` accepts the same setting.

### How to install HASH\_MD5 on Teradata

Installation is a **one-time DBA task** on your Teradata system:

1. Download the [MD5 message digest UDF](https://downloads.teradata.com/download/extensibility/md5-message-digest-udf) from Teradata Downloads.
2. Following the instructions in the download, install the UDF as **`HASH_MD5`**. Run the install as a Teradata user with privileges to **`CREATE FUNCTION`** (or **`REPLACE FUNCTION`**) in each database listed in your Worker TOML **`database`** field.
3. Grant **`EXECUTE FUNCTION`** on **`HASH_MD5`** to the Teradata user account the validation Worker uses to connect.

If you validate tables in more than one Teradata database, either set `hashMd5Function` to the database where you installed the UDF, or repeat installation in every database the Workers connect to.

### Verify HASH\_MD5 before running L3 validation

Connect as the Worker user (or any user with **`EXECUTE FUNCTION`** on the UDF) and run:

Copy code

```
DATABASE your_validation_db;
SELECT HASH_MD5('test');
```

A successful call returns an MD5 hex string. If the call fails, the UDF is likely missing from the session’s default database. Reinstall it there and retry.

Optional catalog check (replace the database name):

Copy code

```
SELECT DatabaseName, FunctionName
FROM DBC.FunctionsV
WHERE FunctionName = 'HASH_MD5'
  AND DatabaseName = 'YOUR_VALIDATION_DB';
```

**Prompt:**

Copy code

```
Help me verify that HASH_MD5 is installed in the Teradata database my Worker connects to
```

## Connectivity

Validation Workers reuse the same `[connections.source.teradata]` TOML as data migration.

**Worker TOML example:**

Copy code

```
[connections.source.teradata]
host = "teradata.example.com"
port = 1025
database = "MY_DB"
username = "your_username"
password = "your_password"
# L3 prerequisite: install HASH_MD5 in MY_DB (see HASH_MD5 UDF section)
```

| Topic | Data migration (load) | Cloud Data Validation |
| --- | --- | --- |
| **Purpose** | Move data with `regular`, `write_nos`, or `tpt` | Compare live Teradata tables/views to Snowflake with schema, metrics, and row-level validation |
| **`write_nos_*` TOML** | Required when strategy is `write_nos` | Required only when validation sets `extraction.strategy: write_nos` for L3 signatures |
| **`tbuild` / TTU** | Required for `tpt` migration tasks | **Not** required for validation (DV does not use a `tpt` strategy; use `regular` or `write_nos`) |

Expand

Show lessSee more

## Validation levels and Teradata behavior

**Schema validation on views:** Teradata views support the same L1 comparison as tables, including column name, data type, precision, scale, length, nullability, and ordinal position. AIM DMV retrieves view metadata from `DBC.ColumnsQV`.

If Queryable View Column Information (QVCI) isn’t available, AIM DMV falls back to `HELP COLUMN` and compares only column names and data types. This fallback occurs when a `DBC.ColumnsQV` query returns error `9719`, is denied, or yields incomplete metadata. The workflow logs a `WARNING` with `EVALUATION_CRITERIA="QVCI_METADATA"`.

Grant the Worker source user `SELECT` on `DBC.ColumnsQV` to enable full view metadata. See [Teradata source privileges](./required-privileges#teradata).

**Metrics validation:** Full support for tables. Full support for views.

**Row validation:** Requires the [**HASH\_MD5 UDF**](#hash_md5-udf). Use **`indexColumnList`** for row alignment. Set **`columnNamesToPartitionBy`** and **`targetPartitionSizeMb`** or **`targetPartitionSizeRows`** on wide tables.

**Example validation workflow excerpt:**

Copy code

```
sourcePlatform: teradata
targetPlatform: Snowflake
targetDatabase: MY_DATABASE
validationConfiguration:
  schemaValidation: true
  metricsValidation: true
  rowValidation: true
  maxFailedRowsNumber: 1000
  earlyStoppingForRowHashing: true
comparisonConfiguration:
  tolerance: 0.001
tables:
  - fullyQualifiedName: my_database.sales_transactions
    targetSchema: PUBLIC
    targetName: SALES_TRANSACTIONS
    indexColumnList:
      - TRANSACTION_ID
    columnNamesToPartitionBy:
      - TRANSACTION_ID
    targetPartitionSizeMb: 200
views:
  - fullyQualifiedName: my_database.sales_summary_view
    targetSchema: PUBLIC
    targetName: SALES_SUMMARY_VIEW
    indexColumnList:
      - ID
    targetPartitionSizeRows: 50000
```

## Character set handling

Teradata stores character columns under a server character set. **Latin** and **Unicode** columns validate directly. **Non-Latin character sets** — for example `KANJISJIS`, `KANJI1`, and `GRAPHIC` — are translated to Unicode with Teradata’s `<charset>_TO_UNICODE` translation before AIM DMV fingerprints a row for L3 (row-level) validation.

Some byte sequences in a non-Latin column have no Unicode equivalent. The **`onUntranslatable`** setting controls what happens then:

| `onUntranslatable` | Behavior |
| --- | --- |
| `"substitute"` (default) | Each untranslatable character is replaced with the Unicode replacement character **U+FFFD**, via Teradata’s `TRANSLATE(... WITH ERROR)`, so translation — and therefore row hashing and comparison — proceeds. The same substitution is applied on both sides, so validation still reports a meaningful result. |
| `"fail"` | The affected validation task fails instead of substituting, surfacing that the column holds characters that can’t be represented in Unicode. Use it when you’d rather stop and inspect than compare substituted values. |

Expand

Show lessSee more

Set it under `validationConfiguration`, globally or per table (a per-table value overrides the global one):

Copy code

```
validationConfiguration:
  onUntranslatable: substitute   # or: fail
```

`onUntranslatable` affects only non-Latin Teradata source columns; Latin and Unicode columns are unaffected. Schema (L1) and metrics (L2) validation don’t translate character data, so the setting applies to L3 row-level validation. For the property entry, see [Data validation configuration reference](../manual-migration/data-validation-configuration-reference#validation-configuration).

## Data type mappings

During validation comparisons, these Teradata source types map automatically to Snowflake types:

| Teradata type | Snowflake target type | Supported for validation | Notes |
| --- | --- | --- | --- |
| BYTEINT, SMALLINT, INTEGER, BIGINT | NUMBER | Yes |  |
| NUMERIC, NUMBER, DECIMAL | NUMBER | Yes |  |
| FLOAT, REAL, DOUBLE PRECISION | FLOAT | Yes |  |
| DATE | DATE | Yes |  |
| TIME | TIME | Yes |  |
| TIME WITH TIME ZONE | TIME | Yes |  |
| TIMESTAMP | TIMESTAMP\_NTZ | Yes |  |
| TIMESTAMP WITH TIME ZONE | TIMESTAMP\_TZ | Yes |  |
| CHAR, VARCHAR | VARCHAR | Yes |  |
| BOOLEAN |  | No |  |
| CLOB | VARCHAR | Yes | L2 compares minimum, maximum, and total character length, and counts of empty and `NULL` values. It doesn’t compare content. L3 compares content only when `includeLobColumnsInRowValidation` is `true`. See [LOB columns in L3](../manual-migration/data-validation-configuration-reference#lob-columns-in-l3) |
| BLOB | BINARY | Yes | L2 compares minimum, maximum, and total length in bytes, and counts of empty and `NULL` values. It doesn’t compare content. L3 compares content as hexadecimal text only when `includeLobColumnsInRowValidation` is `true`. |
| BYTE, VARBYTE |  | No |  |
| JSON, XML |  | No |  |
| ST\_GEOMETRY |  | No |  |
| INTERVAL types | INTERVAL | Yes | Native `INTERVAL` comparison by default. See [INTERVAL data type handling](../manual-migration/data-validation-configuration-reference#interval-data-type-handling). |
| PERIOD types | PERIOD or VARCHAR | Yes | Native Snowflake `PERIOD` by default. Set `periodHandling: "varchar"` when the table was migrated as `VARCHAR`. See [PERIOD data type handling](../manual-migration/data-validation-configuration-reference#period-data-type-handling). |
| ARRAY |  | No |  |
| LONG VARCHAR, GRAPHIC, VARGRAPHIC, UNICODE types | VARCHAR | Partial | Row-level and metrics validation not supported |

Expand

Show lessSee more

Use `comparisonConfiguration.typeMappingFilePath` to supply a custom mapping file when needed.

## Platform-specific considerations

- **Starting validation**: Ask the agent to generate a validation workflow with the depth you need (schema validation, metrics validation, and row-level validation, per table).

  **Prompt:**

  Copy code

  ```
  Run cloud data validation for my Teradata tables, with schema and metrics validation on all tables and row-level validation on sales_transactions
  ```
- **After `tpt` or `write_nos` migrations**: Schema and metrics still read Teradata over SQL. For L3, reuse **WRITE\_NOS** with the same external stage and Worker `write_nos_*` settings as migration. Ensure Teradata objects you validate are reachable and match the validation workflow names.
- **L3 cost control**: Enable **`earlyStoppingForRowHashing`** and tune **`maxFailedRowsNumber`** per table to avoid scanning partitions on a table that has clearly failed.
- **Partitioning**: Use **`columnNamesToPartitionBy`** so wide tables don’t time out on metrics and row-level validation scans.

  **Prompt:**

  Copy code

  ```
  Partition the sales_transactions table by TRANSACTION_ID for validation
  ```
- **Anti-locking**: AIM DMV adds `LOCKING ROW FOR ACCESS` automatically on every Teradata source scan. No configuration is required. See [Anti-locking and query modifiers](../manual-migration/data-validation-configuration-reference#anti-locking-and-query-modifiers).
- **AIM for Virtualization tables**: If the migration used `targetProfile: "aimv"`, set the same value in the validation workflow so schema and row-level validation accept the types those tables use. See [Validating AIM for Virtualization tables](../manual-migration/data-validation-configuration-reference#aim-for-virtualization-target-profile).

## Related content

- [Data validation](./data-validation)
- [Data validation configuration reference](../manual-migration/data-validation-configuration-reference)
- [Migrating Data from Teradata](./migrate-teradata)
- [Apache Iceberg™ tables (spec v2 and v3)](./iceberg)
- [Manual Migration: Data validation](../manual-migration/data-validation)
