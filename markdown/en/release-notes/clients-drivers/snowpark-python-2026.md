# Snowpark Library for Python release notes for 2026

This article contains the release notes for the [Snowpark Library for Python](/developer-guide/snowpark/python/index), including the following when applicable:

- Behavior changes
- New features
- Customer-facing bug fixes

Snowflake uses semantic versioning for [Snowpark Library for Python](/developer-guide/snowpark/python/index) updates.

See [Snowpark Developer Guide for Python](/developer-guide/snowpark/python/index) for documentation.

## Version 1.60.0: Dec 9, 2026

### Snowpark Python API updates

#### New features

- `DataFrameReader.documents()` (Private Preview) reads with a schema now support `.heic` and `.heif` images.

#### Improvements

- Removed the experimental `Session.debug` API.
- The `DataFrameReader.documents()` (Private Preview) docstring now recommends raising the warehouse’s `MAX_CONCURRENCY_LEVEL` to read more documents at the same time, because a larger warehouse does not help throughput.
- Improved the `DataFrameReader.documents()` (Private Preview) docstring with more detailed descriptions and examples.

#### Bug fixes

- Fixed input validation in `DataFrameReader.jdbc` for incomplete partition options, invalid query timeouts, and missing required UDTF configuration. Package lists and pinned Snowpark versions are now preserved.
- Hardened credential handling in `DataFrameReader.jdbc`: credentials come from Snowflake secrets, unsupported connection syntax is rejected, and driver error details are suppressed. Fixed special-character escaping in generated Java.
- Fixed a bug in `DataFrameReader.jdbc` where `session_init_statement` and `query_timeout` were not applied during schema inference.
- Fixed `DataFrameReader.jdbc` compilation errors for special-character, keyword, and case-distinct column names, and function-signature length errors for wide tables.
- Fixed event table log collection with OpenTelemetry 1.46 and later, and logging calls that raised `TypeError` when another handler used the global OpenTelemetry logger provider.
- Fixed a bug where `DataFrameReader.documents()` (Private Preview) could not read files on an external stage, such as one on Amazon S3: every file failed with a “file not found” error.

### Snowpark local testing updates

#### Bug fixes

- Fixed a bug where `lag` and `lead` raised `ValueError` when the window was partitioned by more than one column, and where window functions over a `rows_between` frame returned wrong results with multiple partition columns.
- Fixed a bug where `SnowflakeFile` raised `AttributeError` on cleanup after its constructor failed, and accepted unsupported modes.
- Fixed a bug where the `%` operator returned the floor modulo instead of Snowflake’s truncated remainder for negative operands.

## Version 1.59.0: Dec 1, 2026

### Snowpark Python API updates

#### New features

- Added support for change-tracking reads with the `CHANGES` clause. `Session.table`, `DataFrameReader.table` and `Table` accept `changes` (`"default"` or `"append_only"`) together with the existing time travel arguments, and `end_statement`, `end_offset`, `end_timestamp` and `end_timestamp_type` to set the end of the changes (`END` clause). `DataFrameReader` options `changes`, `end_statement`, `end_offset`, `end_timestamp` and `end_timestamp_type` are supported as well. Added the column constants `METADATA_ACTION`, `METADATA_ISUPDATE` and `METADATA_ROW_ID` in `snowflake.snowpark.column` for the extra columns of such reads. These reads are not supported in local testing, and `Table.sample` is not supported on them.
- Added the `snowflake.snowpark.mcp` module (Private Preview) to build tools and servers for the Snowflake-managed MCP server in Python:
  - `mcp_tool` turns a Python function into a tool, with its argument schema built from the type hints and docstring. A function whose first parameter is a `Session` becomes a stored procedure; any other function becomes a UDF. Results, including DataFrames, are converted to JSON and kept under the MCP server’s response limit, and `ToolError` returns an error the model can act on. Deployed tools reject values outside an `enum` and nulls for arguments that don’t allow them, since the MCP server does not validate arguments, and return an `INVALID_ARGUMENTS` error. Other errors reach MCP clients as a generic message with an error ID and without the traceback, unless `mask_error_details=False`; the full error is logged with the same ID.
  - `Tool.from_procedure` and `Tool.from_function` turn existing procedures and UDFs, in any language, into tools.
  - `MCPServer` prints its specification (`to_yaml`), deploys it with its Python tools (`deploy`, which checks the definition first and has a `dry_run` option, with a suffix for dev and prod copies), calls deployed tools over a session (`call_tool`), and grants a role everything the tools need (`grant_usage`).
  - `Tool.builtin` adds the MCP server’s built-in tool types (such as Cortex Agent, Cortex Analyst and Cortex Search) to a server.
- Added `get_external_secret_json` to `snowflake.snowpark.secrets` (Private Preview) to read an external secret from AWS, Azure, or GCP. It returns JSON text with the secret value under the `value` key.

#### Improvements

- UDFs, UDTFs, UDAFs and stored procedures registered from a free-threaded Python build (for example 3.14t) now default to the matching free-threaded `RUNTIME_VERSION` (`3.14t`) instead of the GIL runtime (`3.14`). The default artifact repository is looked up for the free-threaded version as well. Requirements that pin `python=3.14` (or `python=3.14t`) still select that runtime from either build.
  - The account must support the `3.14t` runtime; otherwise registration fails with the server’s error, like any other unsupported runtime.
  - Packages must come from an artifact repository such as PyPI. Anaconda packages, including an Anaconda default artifact repository set on the account, database or schema, are not supported on `3.14t`.
  - Packages that are not free-threading safe, such as pandas 2.x, lxml and pyodbc, fail to load, and packages without free-threaded (`cp314t`) wheels, such as oracledb, fail to install. As a result, `DataFrameReader.xml` with the `rowTag` option, the `xpath` functions, and `DataFrameReader.dbapi` UDTF ingestion for SQL Server and Oracle are not supported from a free-threaded client.
  - `DataFrame.to_polars` does not work on a free-threaded client, because polars has no free-threaded build.
  - On a free-threaded client, the `pandas` extra installs pandas 2.x, which re-enables the GIL when imported; install pandas 3 instead. The `opentelemetry` extra fails to install because grpcio has no free-threaded build; install `opentelemetry-api`, `opentelemetry-sdk`, `opentelemetry-exporter-otlp-proto-http` and `requests` instead.
- `DataFrameReader.schema()` now also accepts a DDL string such as `"id INT, name STRING"`, which is converted to a `StructType` with Snowflake data types and identifier rules, like the names passed to `StructField`: a double-quoted name is case-sensitive, and an unquoted name is case-insensitive, except that JSON, Parquet and XML reads match it exactly as written.
- Type strings now accept the Snowflake type synonyms `TINYINT`, `CHAR` and `CHARACTER` (with an optional length), `DEC`, `REAL`, `FLOAT4` and `FLOAT8`, and `COMMENT '...'`.
- `trace_sql_errors_to_dataframe` of `Session.debug` (Experimental) now maps a SQL compilation error to the single DataFrame operation that caused it when the SQL simplifier merges several operations into one query.
- `trace_sql_errors_to_dataframe` of `Session.debug` (Experimental) now maps SQL compilation errors that have no line number to the DataFrame operations that caused them, using up to 32 extra describe attempts on failure.

#### Bug fixes

- Fixed a bug where `DataFrameReader.dbapi` with `fetch_with_process=False` could hang instead of raising when uploading the fetched data failed while fetch threads were still running.
- Fixed a bug where `Table.sample` and seeded `DataFrame.stat.sample_by` ignored time travel and Iceberg incremental reads and sampled the current table. For Iceberg incremental reads, `seed` and `SYSTEM`/`BLOCK` sampling are now ignored with a warning.
- Fixed a bug where `Table.sample` and seeded `DataFrame.stat.sample_by` on a table embedded `seed` into the SQL without validating it. A `seed` that is not an integer between 0 and 2147483647 now raises `ValueError`.
- Fixed a bug where `DataFrameReader.table` failed when a time travel reader option was set to `None`, e.g. `option("time_travel_mode", None)` together with `option("as-of-timestamp", ...)`. Time travel options set to `None` are now treated as unset.
- Fixed a bug where `trace_sql_errors_to_dataframe` of `Session.debug` (Experimental) removed empty lines inside string literals of raw SQL, which changed query results.
- Fixed a bug in `DataFrameReader.jdbc` where a `query` that contained string literals, backslashes or newlines failed with a SQL compilation error during schema inference.
- Fixed a bug in `DataFrameReader.jdbc` where reading failed when `DEFAULT_DDL_COLLATION` was set.
- Fixed a bug in `DataFrameReader.jdbc` where a read with many partitions failed with `This connection has been closed`.
- Fixed a bug in `DataFrameReader.jdbc` where JDBC connections were not closed when ingestion failed or a stream was closed before exhaustion.

## Version 1.58.0: Nov 19, 2026

### Snowpark Python API updates

#### New features

- `DataFrameReader.documents()` (private preview) reads with a `schema` or a `prompt` now return the `AI_COMPLETE` token usage of each document in the `INPUT_TOKENS` and `OUTPUT_TOKENS` columns. A schema field can no longer have the same name as one of these columns.

#### Improvements

- `to_timestamp`, `to_char` and `to_varchar`, `to_binary`, and `try_to_binary` now accept the format as a `Column` or as a literal `str`. `to_binary` and `try_to_binary` now pass an empty-string format to Snowflake instead of silently ignoring it.

#### Bug fixes

- Fixed a bug where `to_binary` and `try_to_binary` raised a `TypeError` when the format was a `Column`.
- Fixed a bug where `DataFrameReader.documents()` (private preview) reads with a schema rejected `.jpg`, `.jpeg`, `.png`, `.gif`, and `.webp` images with a “file type is not supported” error.

### Snowpark local testing updates

#### Bug fixes

- Fixed a bug where `to_binary` in local testing treated an empty-string format as `HEX` and failed with an unclear error for an unknown format, instead of raising an invalid binary format error as Snowflake does.

## Version 1.57.0: Nov 12, 2026

### Snowpark Python API updates

#### New features

- Added `Session.semantic_view()` (public preview) to query a semantic view. Pass the semantic view name and any of `dimensions`, `metrics`, `facts`, and `where`; the method returns a `DataFrame`.
- Added `Session.debug` (experimental) to turn debug features on and off for each session, using `session.debug.set(...)` or `session.debug.enable_<feature>()` and `session.debug.disable_<feature>()`. The features are:

  - `eager_schema_validation`: Validates the schema of a DataFrame when it is created, so that an invalid operation fails at the line that defines it.
  - `trace_sql_errors_to_dataframe`: Maps a SQL compilation error to the Python lines of the DataFrame operations that generated the failing SQL.
  - `dataframe_trace_on_error`: Adds the most recent DataFrame operations of a failed DataFrame to the error.

  `snowflake.snowpark.context.configure_development_features` now mirrors `Session.debug` and applies to every session.
- Added support for the following functions in `functions.py`:

  - `try_to_boolean`
  - `try_to_date`
  - `try_to_decfloat`
  - `try_to_decimal` (with the aliases `try_to_number` and `try_to_numeric`)
  - `try_to_double`
  - `try_to_time`
  - `try_to_timestamp`
  - `try_to_timestamp_ltz`
  - `try_to_timestamp_ntz`
  - `try_to_timestamp_tz`

#### Improvements

- The debug features of `Session.debug` (experimental) and `snowflake.snowpark.context.configure_development_features` (experimental) no longer depend on AST collection and no longer change the AST collection setting.
- `DataFrameReader.documents()` (private preview) no longer accepts the `parse_mode`, `row_boundary`, and `extract_images` options. A read without a `schema` or `prompt` now always parses each file with `AI_PARSE_DOCUMENT` in `LAYOUT` mode and returns one row per file.
- `snowflake.snowpark.context.configure_development_features` now changes only the features that are passed explicitly and keeps the others. Calling it without arguments disables all features.

#### Bug fixes

- Fixed a bug where `Session.debug` (experimental) reported incorrect debug information when Snowpark was imported through a symbolic link.
- Fixed a bug where `trace_sql_errors_to_dataframe` of `Session.debug` (experimental) reported an incorrect Python source position when CTE optimization was enabled.
- Fixed a bug where `trace_sql_errors_to_dataframe` of `Session.debug` (experimental) reported extra Python source lines when the failing DataFrame operation wrapped earlier operations in a subquery.
- Fixed a bug that caused invalid identifier errors when `Session.reduce_describe_query_enabled` was turned on and `DataFrame.group_by` was used on a case-sensitive quoted column.
- Fixed a bug where importing Snowpark failed if the `requests` package was not installed. Event table telemetry now treats `requests` as an optional dependency of the `opentelemetry` extra.
- Fixed a bug where `DataFrameReader.documents()` reads with a schema failed on every file in accounts that return structured types in the native Arrow format (for example, with `ENABLE_STRUCTURED_TYPES_NATIVE_ARROW_FORMAT` set).
- Fixed a bug where `DataFrameReader.documents()` reads with a schema failed on every file, instead of falling back to the next model, when `AI_COMPLETE` reported the first model as unavailable (`Model "<name>" is unavailable`).
- Fixed a bug where a UDF, UDTF, or stored procedure with an imported module in `packages` failed with `TypeError` on a non-Anaconda artifact repository, such as PyPI. The module is now pinned to its local version, as `Session.add_packages` does. This also fixes `snowflake.snowpark.dataframe.map` with `vectorized=True` on such a repository when `packages` is not given.
- Fixed a bug where `trace_sql_errors_to_dataframe` of `Session.debug` (experimental) reported no Python source position for errors in a non-SELECT statement passed to `Session.sql()`.

#### Dependency updates

- The `[pandas]` install extra now declares `pandas` and `pyarrow` directly instead of through `snowflake-connector-python[pandas]`. The version bounds are unchanged.

### Snowpark local testing updates

#### Bug fixes

- Fixed a bug where a column lost its name when it was copied or filtered.
- Fixed a bug where arithmetic on columns with NULL values returned an extra row when it followed a `filter`.
- Fixed a bug where `Column.isin` on a datetime column did not match any value when the given subquery also contained NULL or a value that cannot be parsed as a timestamp.
- Fixed a bug where `dateadd` with the `year`, `quarter`, or `month` part raised an error instead of returning NULL for a NULL date.
- Fixed a bug where `Session.create_dataframe` raised `OverflowError` for a pandas DataFrame with a datetime column outside the nanosecond range (for example, year 3000).
- Fixed a bug where `DataFrame.pivot` raised `TypeError` when an aggregated value came from `date_part` with the `week`, `weekiso`, or `yearofweekiso` part and a pivot cell was empty.
- Fixed a bug where `DataFrameReader.csv` accepted a string or a number for `SKIP_BLANK_LINES` and treated it as true. It now raises an error unless the value is `True` or `False`, as Snowflake does.
- Fixed a bug where `DataFrameReader.csv` read strings such as `NA` and `null` as `NaN` in a column of a type that it does not convert, such as `VariantType`.
- Fixed a bug where `Column.try_cast` to `TimeType` failed instead of returning NULL for invalid input.
- Fixed a bug where `Column.try_cast` to `DoubleType` returned NaN instead of NULL for invalid input.

## Version 1.56.0: Oct 29, 2026

### Snowpark Python API updates

#### New features

- Added `DataFrameReader.documents()` (private preview) to read staged documents into DataFrames. Provide a schema to extract structured fields, or omit it to return parsed document content. Schema-based reads also return an `EXTRACTION_SCORES` column with model-reported scores from 0 to 1 for each top-level field. The reader can process a single file or a document directory, automatically configures token limits, and splits long documents across model calls. It also parallelizes processing across documents, and isolates single-file failures so that other documents in the directory can continue processing.

#### Improvements

- Eager schema validation (`context.configure_development_features(enable_eager_schema_validation=True)`) now raises errors for invalid column references in `DataFrame.filter` and `DataFrame.sort` when the DataFrame is created.

#### Bug fixes

- Fixed a bug where the DataFrame trace and missing-object information were missing from errors raised during DataFrame creation when debuggability features are enabled by `context.configure_development_features`.
- Fixed a bug where `Session.client_telemetry` failed to obtain a workload identity authentication token when using the universal driver connector.

## Version 1.55.3: Oct 21, 2026

### Snowpark Python API updates {#label-snowpark-python-1553-api}

#### Improvements {#label-snowpark-python-1553-api-improvements}

- Removed the `experimental` tag from `DataFrame.to_polars()`.
- `DataFrame.to_polars()` now uses `transport="parquet"` by default instead of `transport="arrow"`.

#### Bug fixes {#label-snowpark-python-1553-api-bug-fixes}

- Fixed a bug where `DataFrameReader.jdbc` (PrPr) timed out on slow external data sources. The source query is now executed lazily.

### Snowpark pandas API updates {#label-snowpark-python-1553-pandas}

#### Bug fixes {#label-snowpark-python-1553-pandas-bug-fixes}

- Fixed a bug where `Index.to_pandas()` returned an integer `Index` whose width (for example, `int8` or `int32`) depended on the integer width that the server returned, instead of the `int64` type that Snowpark pandas uses for all integer types. This fix also affects `Index.astype` to any integer type.

## Version 1.55.2: Oct 13, 2026

### Improvements {#label-snowpark-python-1552-improvements}

- Added support for `cloudpickle` 3.1.2, in addition to previously supported versions.

### Bug fixes {#label-snowpark-python-1552-bug-fixes}

- Fixed a bug where a nested UDxF registered inside a stored procedure inherited inaccessible app-package stage paths from the procedure’s `IMPORTS` clause.

## Version 1.55.1: Oct 05, 2026

### Bug fixes {#label-snowpark-python-1551-bug-fixes}

- Fixed a bug where `pandas_udf` with an explicit `packages` list omitted pandas when using a non-conda artifact repository, such as PyPI, which is the default for Python 3.14.
- Fixed a bug where `Session.write_pandas` raised a connector error instead of the Snowpark table-does-not-exist message when the target table was missing and `auto_create_table=False`.
- Fixed a bug where `ai_extract` routed `FILE`-type inputs to the `TEXT` overload when `scores` or `config` were also supplied.
- Fixed the schema expression for nullable `FILE` columns.

### Documentation {#label-snowpark-python-1551-documentation}

- Updated `ai_redact(..., mode="detect")` and `DataFrame.ai.redact(..., mode="detect")` to document that detect mode returns an `ARRAY` of span objects, not an `OBJECT` with a `spans` field.

## Version 1.55.0: Sep 10, 2026

### Snowpark Python API updates {#label-snowpark-python-1550-api}

#### New features {#label-snowpark-python-1550-api-new-features}

- Added `DataFrame.to_polars()` to convert a Snowpark DataFrame to a Polars DataFrame. The method supports an optional `transport="parquet"` mode for large workloads where data transfer accounts for most of the execution time.
- Added interval type support for Python UDFs and stored procedures. Use `datetime.timedelta` as the type annotation for day-time interval (`DayTimeIntervalType`) parameters and return values, and `YearMonthInterval` (a type annotation sentinel from `snowflake.snowpark.types`) for year-month interval (`YearMonthIntervalType`) parameters and return values.
- Added support for a `table_properties` key in the `iceberg_config` dictionary of `DataFrameWriter.save_as_table`. This key generates a `TABLE_PROPERTIES = ('k'='v', ...)` clause when creating an Apache Iceberg™ table with `CREATE TABLE` or `CREATE TABLE AS SELECT`.

#### Bug fixes {#label-snowpark-python-1550-api-bug-fixes}

- Fixed a bug where registering a UDF, UDTF, or stored procedure with an integer optional argument failed with `SQL compilation error: invalid default argument expression`. Integer defaults were generated with a redundant `:: INT` cast, but a parameter default accepts only a constant expression. The redundant cast is no longer generated.

#### Documentation {#label-snowpark-python-1550-api-documentation}

- Documented the JSON Schema `response_format` structure for `ai_extract` and `DataFrame.ai.extract`.

### Snowpark pandas API updates {#label-snowpark-python-1550-pandas}

#### Bug fixes {#label-snowpark-python-1550-pandas-bug-fixes}

- Fixed a bug where referencing `modin.pandas` inside a Snowpark pandas `apply()` function raised a `ModuleNotFoundError`.

## Version 1.54.0: Jul 29, 2026

### New features {#label-snowpark-python-1540-new-features}

- Added the `ai_count_tokens` function to `snowflake.snowpark.functions` to estimate token counts for AI function calls.
- Added the `ai_multi_embed` function to `snowflake.snowpark.functions` to generate multimodal embeddings from text, images, audio, or video files.
- Added the `ai_redact` function to `snowflake.snowpark.functions` to detect and redact personally identifiable information (PII) from text.
- Added the `DataFrame.ai.multi_embed` method to generate multimodal embeddings via the DataFrame API.
- Added the `DataFrame.ai.redact` method to detect and redact PII from text columns via the DataFrame API.
- Added the `DataFrame.ai.translate` method to translate text columns between languages via the DataFrame API.

### Improvements {#label-snowpark-python-1540-improvements}

- Removed the `experimental` tag from all AI SQL functions in `DataFrameAIFunctions` (`complete`, `filter`, `agg`, `classify`, `similarity`, `sentiment`, `embed`, `summarize_agg`, `transcribe`, `parse_document`, `extract`, `count_tokens`, `split_text_markdown_header`, `split_text_recursive_character`) and `RelationalGroupedDataFrame.ai_agg`.
- Updated `DataFrame.ai.count_tokens` to match the standalone `ai_count_tokens` function: `function_name` is now the required first parameter, and `model` is optional. This method also adds `options` and `return_error_details` parameters.

### Bug fixes {#label-snowpark-python-1540-bug-fixes}

- Fixed a bug where `DataFrame.ai.count_tokens` called the deprecated `SNOWFLAKE.CORTEX.COUNT_TOKENS` function instead of the `AI_COUNT_TOKENS` SQL function. Token counts may differ slightly due to the updated tokenizer.
- Reverted the change introduced in 1.53.0 that eliminated unnecessary `SELECT *` from joins, which was causing performance regressions. This has no functional impact.

## Version 1.53.1: Jul 14, 2026

No user-facing changes in this release.

## Version 1.53.0: Jul 09, 2026

### New features {#label-snowpark-python-1530-new-features}

- Added the `udf_init_once` decorator in `snowflake.snowpark.functions` for marking functions to be executed once during pre-fork initialization on Snowflake workers, matching the server-side `_snowflake.udf_init_once` API.

### Bug fixes {#label-snowpark-python-1530-bug-fixes}

- Fixed a bug where stage paths and file format names that contain single quotes were not consistently escaped when generating SQL, which could produce malformed statements. This affects `INFER_SCHEMA` (used by `DataFrameReader.csv`/`json`/`parquet`/`orc`/`avro`) and `COPY FILES` (used by `FileOperation.copy_files`).
- Fixed a bug where single quotes and backslashes in stage/file paths were not correctly escaped when generating `COPY INTO` / `PUT` / `GET` SQL, which could produce malformed statements. This affects `DataFrame.write.csv`/`copy_into_location` and the Snowpark-pandas `DataFrame.to_csv` stage path.
- Fixed a bug where column names containing quote characters returned by an external database were not correctly escaped when generating the `SELECT` query for `DataFrameReader.dbapi`, which could produce malformed SQL. Embedded quote characters in identifiers are now doubled (backticks for Databricks/MySQL, double quotes for Oracle/PostgreSQL/SQL Server).
- Fixed a bug where the destination passed to `DataFrameWriter.copy_into_location` (and `csv`/`json`/`parquet`/`save`) was embedded into the generated `COPY INTO` statement without quoting, which could produce malformed SQL for locations containing single quotes. The location is now consistently quoted and escaped, and a string that merely starts and ends with a single quote but contains unescaped interior quotes is no longer treated as an already-quoted literal; it is fully escaped so it stays a single SQL string literal.
- Fixed a bug where UDF default argument values reconstructed from a source file in `register_from_file` were evaluated with `eval()`; they are now evaluated only against the documented set of supported default-value types, and unsupported expressions are ignored.
- Fixed a bug where `object_name`, `object_domain`, or `object_version` values containing single quotes or backslashes in `session.lineage.trace()` caused incorrect SQL generation. These values are now properly escaped before being embedded in the `SYSTEM$DGQL` call.
- Fixed a bug where single quotes and backslashes in `comment` (`create_or_replace_view` / dynamic table / `save_as_table`), collation specs (`Column.collate`), VARIANT/OBJECT subfield keys (`Column[...]`), and `DataFrame`/`Session.flatten` paths were not correctly escaped when generating SQL, which could produce malformed statements. Backslash sequences (for example, `\t`, `\n`) in these values are now applied literally rather than interpreted.
- Fixed a bug where string values in the AI functions (`ai_extract`, `ai_classify`, `ai_similarity`, `ai_parse_document`, `ai_transcribe`, `ai_complete`) configuration and `response_format` were not correctly escaped when generating the SQL object literal, which could produce malformed statements when a value contained single quotes or backslashes (for example, an apostrophe in a natural-language question).

### Dependency updates {#label-snowpark-python-1530-dependency-updates}

- Lifted `protobuf` restriction for Python 3.14 from `==5.29.3` to `>=5.29.3,<6.34`.
- Capped `pandas` to `<3.0.0` for the `[pandas]` install extra, as Snowpark Python pandas-related features may not be fully compatible with pandas 3.0 or later.

## Version 1.52.0: Jun 10, 2026

### New features {#label-snowpark-python-1520-new-features}

- Added `get_wif_token` to `snowflake.snowpark.secrets` for workload identity federation tokens on the Snowflake server (not available in SPCS file-based secret environments).

### Bug fixes {#label-snowpark-python-1520-bug-fixes}

- Fixed a bug where copying a `DataFrame` via `copy.copy()` lost post-aggregate state, causing subsequent `.limit()` or `.sort()` to generate incorrect SQL.
- Fixed a bug where calling `DataFrame.alias()` twice on the same DataFrame (for example, for a self-join) caused both aliases to share the same internal column-mapping dictionary. This made `col("R", "col")` resolve to the same column as `col("L", "col")`, producing incorrect join conditions and filter expressions.
- Fixed a bug where `cloudpickle` could not be resolved when registering a Python stored procedure or UDF with `runtime_version='3.13'`.

### Improvements {#label-snowpark-python-1520-improvements}

- Improved CTE optimization to deduplicate identical subtrees in self-joins, which were previously emitted as repeated subqueries.
- Reduced the size of generated query text for repeated join operations.

### Deprecations {#label-snowpark-python-1520-deprecations}

- Removed support for Python 3.9.

## Version 1.51.1: May 28, 2026

### Documentation {#label-snowpark-python-1511-documentation}

- Clarified that the JDBC driver JAR referenced via `udtf_configs.imports` in `DataFrameReader.jdbc()` must be downloaded from the database vendor and uploaded to a Snowflake stage.

## Version 1.51.0: May 18, 2026

### Bug fixes {#label-snowpark-python-1510-bug-fixes}

- Fixed a bug where `AsyncJob.result("no_result")` sometimes silently returned without raising an error for failed queries.
- Fixed a bug where `INTERVAL YEAR TO MONTH` values with zero months were displayed incorrectly (for example, `INTERVAL '0-4' YEAR TO MONTH` instead of `INTERVAL '4-0' YEAR TO MONTH`) when using `snowflake-connector-python>=4.3.0`.

### Improvements {#label-snowpark-python-1510-improvements}

- When `Session.reduce_describe_query_enabled` is enabled, fewer DESCRIBE queries are issued when the outer query only projects or renames columns from an inner subquery whose column types are already known.

## Version 1.50.1: May 06, 2026

### Bug fixes {#label-snowpark-python-1501-bug-fixes}

- Fixed a bug where using parameter bindings for `CALL` queries issued through `session.sql` would raise an error.
- Fixed a bug where `StringType` columns from Iceberg tables were not recognized as max-size strings.
- Improved the `FileNotFoundError` message raised when `INFER_SCHEMA` returns zero rows so it also points to file format options (`PARSE_HEADER`, `SKIP_HEADER`, `ON_ERROR=CONTINUE`) that can silently filter everything out, instead of only suggesting a missing path.

## Version 1.50.0: Apr 23, 2026

### New features {#label-snowpark-python-1500-new-features}

- Added `artifact_repository` support to `udtf_configs` in `session.read.dbapi()`, enabling users to specify a custom artifact repository (for example, PyPI) for packages used by the internal UDTF during distributed ingestion.

### Bug fixes {#label-snowpark-python-1500-bug-fixes}

- Fixed a bug where the `TRY_CAST` reader option was ignored when calling `DataFrameReader.schema().csv()`.
- Fixed a bug where `event_table_telemetry` was using incorrect resource attributes.
- Fixed a bug where `value_contains_null` was not propagated for `MapType` in `_as_nested` function.
- Fixed a bug where CTE optimization incorrectly deduplicated subtrees containing non-deterministic data generation functions (for example, `uuid_string()`).
- Fixed a bug where vectorized UDFs using non-Anaconda package repositories did not specify the pandas package by default.

### Snowpark pandas API updates {#label-snowpark-python-1500-pandas}

#### Dependency updates {#label-snowpark-python-1500-pandas-dependency-updates}

- Updated the supported `pandas` versions to <=2.4 (was previously <=2.3.1).

## Version 1.49.0: Apr 13, 2026

### New features {#label-snowpark-python-1490-new-features}

- Allow a user-specified schema when reading Parquet files from a stage.

### Improvements {#label-snowpark-python-1490-improvements}

- Restored the following query improvements that were reverted in 1.47.0 due to bugs:
  - Reduced the size of queries generated by certain `DataFrame.join` operations.
  - Removed redundant aliases in generated queries (for example, `SELECT "A" AS "A"` is now always simplified to `SELECT "A"`).
- Removed warning that `DataFrameReader.dbapi` feature was in private preview.

### Bug fixes {#label-snowpark-python-1490-bug-fixes}

- Fixed a bug where `Session.create_dataframe` raised `TypeError` when a `StringType` column was given a non-string Python value (for example, `int`, `float`, `bool`, `Decimal`) for a small local relation (below the array bind threshold); `VALUES` SQL generation now coerces these types to string literals, consistent with the large-data bind-parameter path.
- Fixed a bug where `DataFrame.approxQuantile` did not accept a `Column` for the `col` parameter.

### Snowpark Local Testing updates {#label-snowpark-python-1490-local-testing}

#### Bug fixes {#label-snowpark-python-1490-local-testing-bug-fixes}

- Fixed a bug where `concat` produced extra NaN rows and mismatched values after a `filter` operation in local testing.
- Fixed a bug where `dense_rank()` would fail with `ValueError` on NULL partition values.
- Fixed a bug where `collect()` raised `KeyError` after `save_as_table(column_order="name")` when the source DataFrame omitted columns with types `VariantType`, `MapType`, or `ArrayType` that were present in the target table schema in local testing.

## Version 1.48.1: Mar 31, 2026

### Bug fixes {#label-snowpark-python-1481-bug-fixes}

- Fixed a bug where chained `DataFrame.filter()` calls with raw SQL text containing `OR` produced incorrect results.
- Fixed a Snowflake platform compatibility issue where `concat(lit('"'), ...)` could lose the leading quote through chained set-operation plans.
- Fixed a bug for XML schema inference session resolution in Spark-compatible mode.

## Version 1.48.0: Mar 23, 2026

### New features {#label-snowpark-python-1480-new-features}

- Added support for DIRECTED JOIN.
- Added support for the `INCLUDE_METADATA` copy option in `DataFrame.copy_into_table`, allowing users to include file metadata columns in the target table.

### Bug fixes {#label-snowpark-python-1480-bug-fixes}

- Fixed a bug in `Session.client_telemetry` where traces did not include a Snowflake-style trace ID.
- Fixed a bug where saving a Snowpark DataFrame into an Iceberg table in overwrite mode raised an error because `StringType` was saved with the wrong length.
- Fixed a bug in `ai_complete` where `model_parameters` and `response_format` values containing single quotes would generate malformed SQL.
- Fixed a bug in `DataFrameReader.xml()` where reading XML with a custom schema whose field names contain colons (for example, `px:name`) raised a `SnowparkColumnException`.
- Fixed a bug in `Session.read.json` that caused SQL compilation errors when `INFER_SCHEMA` was set to True and the `USE_RELAXED_TYPES` field of `INFER_SCHEMA_OPTIONS` was also set to True.
- Fixed a bug where passing a DataFrame created from a SQL `SET` command to Streamlit’s `st.write` method would raise an exception.
- Fixed a bug where the account-level default artifact repository setting was not reflected in creation of stored procedures/UDFs.

### Improvements {#label-snowpark-python-1480-improvements}

- Use internal describe to get return type when executing a stored procedure.

## Version 1.47.0: Mar 05, 2026

### New features {#label-snowpark-python-1470-new-features}

- Added support for the `array_union_agg` function in the `snowflake.snowpark.functions` module.

### Bug fixes {#label-snowpark-python-1470-bug-fixes}

- Fixed a bug where `Session.udf.register_from_file` did not properly process the `strict` and `secure` parameters.
- Fixed a bug where an error was raised on a string value in a `DecimalType` column when creating a DataFrame with small data (< array binding threshold).
- Reverted the following improvements introduced in 1.46.0 as they caused unintended breaking changes in some query patterns:
  - Reduced the size of queries generated by certain `DataFrame.join` operations.
  - Removed redundant aliases in generated queries (for example, `SELECT "A" AS "A"` is now always simplified to `SELECT "A"`).

## Version 1.46.0: Feb 25, 2026

### New features {#label-snowpark-python-1460-new-features}

- Added support for the `DECFLOAT` data type that allows users to represent decimal numbers exactly with 38 digits of precision and a dynamic base-10 exponent.
- Added support for the `DEFAULT_PYTHON_ARTIFACT_REPOSITORY` parameter that allows users to configure the default artifact repository at the account, database, and schema level.

### Bug fixes {#label-snowpark-python-1460-bug-fixes}

- Fixed a bug where `cloudpickle` was not automatically added to the package list when using `artifact_repository` with custom packages, causing `ModuleNotFoundError` at runtime.
- Fixed a bug when reading XML with a custom schema that resulted in element attributes being included when a column was not of the `StructType` type.
- Fixed a bug where `Session.udf.register_from_file` did not properly process the `strict` and `secure` parameters.

### Improvements {#label-snowpark-python-1460-improvements}

- Reduced the size of queries generated by certain `DataFrame.join` operations.
- Removed redundant aliases in generated queries (for example, `SELECT "A" AS "A"` is now always simplified to `SELECT "A"`).

## Version 1.45.0: Jan 26, 2026

### New features {#label-snowpark-python-1450-new-features}

- Allow user input schema when reading an XML file on a stage.
- Added support for the following functions in `functions.py`:

  - `hex_decode_string`
  - `jarowinkler_similarity`
  - `parse_url`
  - `regexp_instr`
  - `regexp_like`
  - `regexp_substr`
  - `regexp_substr_all`
  - `rtrimmed_length`
  - `space`
  - `split_part`
- Added the `preserve_parameter_names` flag to stored procedure, UDF, UDTF, and UDAF creation.

### Bug fixes {#label-snowpark-python-1450-bug-fixes}

- Fixed a bug where `opentelemetry` was not correctly imported when using `Session.client_telemetry.enable_event_table_telemetry_collection`.

### Improvements {#label-snowpark-python-1450-improvements}

- `snowflake.snowpark.context.configure_development_features` is effective for multiple sessions including newly created sessions after the configuration. There is no longer a duplicate experimental warning.
- Removed the experimental warning from `DataFrame.to_arrow` and `DataFrame.to_arrow_batches`.
- When both `Session.reduce_describe_query_enabled` and `Session.cte_optimization_enabled` are enabled, fewer `DESCRIBE` queries are issued when resolving a table schema.
