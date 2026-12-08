# Migrating Data from Teradata

This page covers Teradata-specific setup for [Data migration](./data-migration). For workflow and Worker field definitions, see [Data migration configuration reference](../manual-migration/data-migration-configuration-reference). For SnowConvert AI CLI commands, see [Manual Migration: Data migration](../manual-migration/data-migration).

## Prerequisites

Before you migrate data from Teradata, make sure the following are in place:

- **Teradata connectivity on Workers**: Install **`teradatasql`** (preferred, pure Python) or register a Teradata ODBC driver on each Worker host. Default gateway port is **1025** unless your site uses another.
- **Teradata Tools and Utilities (for TPT)**: A Worker uses TPT only when **`tbuild`** is on `PATH` or set through **`TPT_TBUILD_EXECUTABLE`**. The SPCS Worker image doesn’t include `tbuild`, so TPT never runs on SPCS. See [Teradata TPT selection](../manual-migration/data-migration-configuration-reference#teradata-tpt-selection).
- **NOS / WRITE\_NOS (for `write_nos`)**: Teradata **NOS / WRITE\_NOS** must be enabled on the source system, and you need cloud storage credentials aligned with your Snowflake external stage.
- **Snowflake external stage (for `write_nos`)**: Create an external stage whose URL matches the bucket or container Teradata writes to.

## Connectivity and extraction strategies

Teradata supports three extraction strategies. Pick **one** per table (or inherit from `defaultTableConfiguration.extraction`).

| Strategy | Workflow `extraction.externalStage` | Snowflake stage | Worker requirements |
| --- | --- | --- | --- |
| **`write_nos`** (recommended when prerequisites are met) | **Required** (same bucket/container Teradata writes to) | **External** stage | `write_nos_*` TOML fields; Teradata NOS enabled. Use for **all** tables once cloud storage and the external stage are set up. |
| **`regular`** | Omit | Internal migration stage | `teradatasql` or Teradata ODBC; optional `odbc_driver`, `dbc_name`, `authentication`. Use when volume is genuinely small, or when WRITE\_NOS prerequisites aren’t available yet. |
| **`tpt`** | Omit | Internal migration stage (same as `regular`) | Legacy alias for `regular`. The Worker uses TPT only when **`tbuild`** is on `PATH` or set through **`TPT_TBUILD_EXECUTABLE`**, which is never the case on SPCS. |

Expand

Show lessSee more

### `regular`: partitioned SQL extraction

The Worker runs **partitioned `SELECT`** streams through **`teradatasql`** (preferred) or **`pyodbc`** with a registered Teradata ODBC driver. Data is converted to Parquet and uploaded to the Snowflake internal migration stage.

**Authentication:** TD2 (default), LDAP, or KRB5 via optional `authentication` in Worker TOML.

**Worker TOML example (standard authentication):**

Copy code

```
[connections.source.teradata]
host = "teradata.example.com"
port = 1025
database = "MY_DB"
username = "your_username"
password = "your_password"
# odbc_driver = "Teradata Database ODBC Driver 17.20"  # when not using teradatasql
# dbc_name = "TDPID_ALIAS"
# authentication = "LDAP"
```

**Workflow YAML (default: omit `extraction` block):**

Copy code

```
tables:
  - source:
      databaseName: MY_DB
      schemaName: sales
      tableName: orders
    target:
      databaseName: TARGET_DB
      schemaName: sales
      tableName: orders
    columnNamesToPartitionBy:
      - order_id
```

**Prompt (when cloud storage isn’t ready yet, or volume is genuinely small):**

Copy code

```
Set up Teradata data migration for my project with regular extraction, including the Worker connection
```

### `write_nos`: server-side export to object storage

Teradata writes Parquet directly to **S3, Azure Blob, or GCS**. Fixed output settings: FORMAT PARQUET, COMPRESSION SNAPPY, MAXOBJECTSIZE 16MB, OVERWRITE FALSE.

**Worker TOML example:**

Copy code

```
[connections.source.teradata]
host = "teradata.example.com"
port = 1025
database = "MY_DB"
username = "your_username"
password = "your_password"
write_nos_location_scheme = "/az/"                    # /s3/, /az/, or /gs/
write_nos_location_host = "myaccount.blob.core.windows.net"
write_nos_location_container = "td-nos-exports"
write_nos_function_mapping = "nos_util.WRITE_NOS_FM"  # recommended credential mode
```

**Workflow YAML:**

Copy code

```
    extraction:
      strategy: write_nos
      externalStage: TARGET_DB.SALES.MY_CLOUD_STAGE
```

Credential modes (choose **exactly one**): `write_nos_function_mapping` (recommended), `write_nos_authorization_name`, or `write_nos_access_id` plus `write_nos_access_key`.

Grant Teradata NOS and the Snowflake storage integration the matching store in [External stage and storage integration](./required-privileges#external-stage-and-storage-integration).

**Prompt:**

Copy code

```
Set up Teradata data migration using write_nos extraction for all tables and help me create the matching Snowflake external stage
```

### `tpt`: Teradata Parallel Transporter on the Worker

The Worker generates a **TPT EXPORT** job, runs **`tbuild`**, converts delimited output to Parquet, then uploads like **`regular`**. Optional tuning: `tpt_delimiter` (default ASCII file separator U+001C), `tpt_max_sessions` (default `4`).

**Worker TOML example:**

Copy code

```
[connections.source.teradata]
host = "teradata.example.com"
port = 1025
database = "MY_DB"
username = "your_username"
password = "your_password"
tpt_delimiter = "|"
tpt_max_sessions = 8
```

**Workflow YAML:**

Copy code

```
    extraction:
      strategy: tpt
```

**Prompt:**

Copy code

```
Use tpt extraction for the ORDERS table
```

`tpt` is a legacy alias for **`regular`**: both run the same way. Under either value, the Worker uses TPT when `tbuild` is available, unless you set **`use_tpt_for_bulk = false`** in Worker TOML, and otherwise extracts through `teradatasql`. SPCS Workers always use `teradatasql` because the image doesn’t include `tbuild`. See [Teradata TPT selection](../manual-migration/data-migration-configuration-reference#teradata-tpt-selection).

## Data type mappings

These mappings are applied automatically during migration type conversion:

| Teradata type | Snowflake target type | Supported for migration | Notes |
| --- | --- | --- | --- |
| BYTEINT, SMALLINT, INTEGER, BIGINT | NUMBER | Yes |  |
| NUMERIC, NUMBER, DECIMAL | NUMBER | Yes |  |
| FLOAT, REAL, DOUBLE PRECISION | FLOAT | Yes |  |
| DATE | DATE | Yes |  |
| TIME | TIME | Yes |  |
| TIME WITH TIME ZONE | TIME | Yes | TZ offset dropped; local time preserved |
| TIMESTAMP | TIMESTAMP\_NTZ | Yes |  |
| TIMESTAMP WITH TIME ZONE | TIMESTAMP\_TZ | Yes |  |
| CHAR, VARCHAR | VARCHAR | Yes |  |
| CLOB | TEXT | Yes | LOB; max 2GB. See [Large values](#large-values). |
| BYTE, VARBYTE, BLOB | BINARY | Yes | LOB; max 2GB for BLOB. See [Large values](#large-values). |
| JSON, XML | VARIANT | Yes |  |
| ST\_GEOMETRY | GEOGRAPHY | Yes |  |
| BOOLEAN | BOOLEAN | Yes |  |
| INTERVAL types (YEAR, DAY, HOUR, and so on) | INTERVAL | Yes | Native `INTERVAL` by default. See [INTERVAL data type handling](../manual-migration/data-migration-configuration-reference#interval-data-type-handling). |
| PERIOD(DATE), PERIOD(TIME), PERIOD(TIMESTAMP), and TIME ZONE variants | VARCHAR | Yes | Stored as a text representation |
| ARRAY | ARRAY | Yes |  |
| LONG VARCHAR, GRAPHIC, VARGRAPHIC, CHAR/VARCHAR UNICODE | VARCHAR | Yes |  |

Expand

Show lessSee more

### Large values

AIM DMV never truncates a value to fit an extraction limit. When a value is too long for the extraction strategy, the table fails and the error names the column and the longest value:

- **`write_nos`** exports `CLOB`, `JSON`, and `XML` values up to 1,000,000 characters, and `BLOB` values up to 8,000,000 bytes. Before it exports a table with a column declared larger than that, AIM DMV measures the column’s longest value. If a value is over the limit, the table fails with `cannot be extracted without truncating values`. Extract that table with `regular` and `use_tpt_for_bulk = false` in Worker TOML, which reads these values whole through `teradatasql`. On a Worker where `tbuild` is available, `regular` otherwise uses TPT, which has the smaller limit below.
- **TPT** casts every column to `VARCHAR`, sharing 60,000 characters across the table’s columns, with at most 8,000 for each. If a value doesn’t fit, the extraction fails with `TPT export would truncate values`. Extract that table without TPT (set `use_tpt_for_bulk = false` in Worker TOML), or with fewer columns.

## Character set handling

Columns in **Latin** and **Unicode** character sets migrate as they are. Columns in **non-Latin character sets** (`KANJISJIS`, `KANJI1`, and `GRAPHIC`) are translated to Unicode during extraction, with every extraction strategy.

Some byte sequences in a non-Latin column have no Unicode equivalent. The **`onUntranslatable`** setting controls what happens then:

| `onUntranslatable` | Behavior |
| --- | --- |
| `"substitute"` (default) | Each untranslatable character is replaced with the Unicode replacement character **U+FFFD**, and the table loads. The affected values in Snowflake differ from the source. |
| `"fail"` | The table’s extraction fails with Teradata error 6706 (untranslatable character). Use it when you’d rather stop and inspect the data than load substituted values. |

Expand

Show lessSee more

Set it under `defaultTableConfiguration` for every table, or on a table entry to override the default for that table:

Copy code

```
{
  "defaultTableConfiguration": {
    "onUntranslatable": "substitute"
  },
  "tables": [
    {
      "source": { "databaseName": "ecommerce", "tableName": "audit_log" },
      "target": { "databaseName": "TARGET_DB", "schemaName": "ECOMMERCE", "tableName": "AUDIT_LOG" },
      "onUntranslatable": "fail"
    }
  ]
}
```

The values are case-sensitive. `onUntranslatable` doesn’t apply to `CLOB` or `LONG VARCHAR` columns. To control the same behavior during validation, see [Character set handling](./validate-teradata#character-set-handling) in the Teradata validation guide.

## Platform-specific considerations

- **Server-side export (`write_nos`)**: Prefer **`write_nos`** for all tables when Teradata NOS and a Snowflake external stage aligned with the target bucket or container are in place. Use **`regular`** or **`tpt`** when volume is genuinely small, or when WRITE\_NOS prerequisites aren’t set up yet.
- **Worker parallelism**: Teradata systems are often CPU and BYNET sensitive. Keep Worker parallelism moderate and coordinate with your DBA.
- **Anti-locking**: AIM DMV adds `LOCKING ROW FOR ACCESS` automatically on every Teradata source scan. No configuration is required. See [Anti-locking and query modifiers](../manual-migration/data-migration-configuration-reference#anti-locking-and-query-modifiers).
- **AIM for Virtualization tables**: To load into tables that AIM for Virtualization already created, set `targetProfile: "aimv"` in the migration workflow. The migration then loads into the existing tables without creating them, and writes `INTERVAL` and unbounded `NUMBER` values in the types those tables use. See [Loading into AIM for Virtualization tables](../manual-migration/data-migration-configuration-reference#aim-for-virtualization-target-profile).

## Related content

- [Data migration](./data-migration)
- [Data migration configuration reference](../manual-migration/data-migration-configuration-reference)
- [Apache Iceberg™ tables (spec v2 and v3)](./iceberg)
- [Validating Data from Teradata](./validate-teradata)
