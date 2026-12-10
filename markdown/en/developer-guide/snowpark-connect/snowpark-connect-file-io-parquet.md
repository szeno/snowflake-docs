# Read and write Parquet files with Snowpark Connect for Spark

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

In Snowpark Connect for Spark 1.52.0 and later, Parquet reads from external stages and Parquet writes to both internal and external
stages apply Apache Spark semantics. Structured columns (`ARRAY`, `MAP`, `STRUCT`) are stored as native Parquet `LIST`,
`MAP`, and `GROUP` fields rather than JSON text, and primitive types use Spark physical types (such as `INT32` and
`INT64`) with Spark footer metadata.

Parquet reads from internal stages and local files use the previous file reader, which widens `INT`, `SMALLINT`, and
`TINYINT` to `BIGINT` and `FLOAT` to `DOUBLE`, and expects a regular expression for `pathGlobFilter`. For behavior that
applies to every format, such as paths, save modes, compression, and partitioned data, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io).

## Examples

PythonJavaScala

Copy code

```
df = spark.read.parquet("@my_ext_stage/warehouse/")

df.write.mode("overwrite").partitionBy("year", "month").parquet("@my_ext_stage/out/partitioned/")
```

Copy code

```
Dataset<Row> df = spark.read().parquet("@my_ext_stage/warehouse/");

df.write().mode("overwrite").partitionBy("year", "month").parquet("@my_ext_stage/out/partitioned/");
```

Copy code

```
val df = spark.read.parquet("@my_ext_stage/warehouse/")

df.write.mode("overwrite").partitionBy("year", "month").parquet("@my_ext_stage/out/partitioned/")
```

## Parquet options

On external stages, Parquet read options that you set with `.option()` are applied with Apache Spark semantics. Unknown
reader options are ignored with a warning; unknown writer options (including `nullValue`) are ignored without an error.

| Spark option | Notes |
| --- | --- |
| `pathGlobFilter` | Filters which files to read. On external stages, takes a glob pattern such as `*.parquet` (regular expressions aren’t supported). On internal stages, uses the previous reader and takes a Snowflake regular expression such as `.*\.parquet`. |
| `compression` | Reads auto-detect `SNAPPY`, `GZIP`, `ZSTD`, `LZ4`, `BROTLI`, `LZO`, and `NONE`. Writes default to `SNAPPY` and support `snappy`, `gzip`, `zstd`, `lz4`, `lz4_raw`, and `none`/`uncompressed` (`lzo` falls back to the previous file writer; `brotli` isn’t supported). In Python, pass compression via `.parquet(path, compression=...)`, `.format("parquet").option("compression", ...).save(path)`, or `spark.sql.parquet.compression.codec` rather than `.option("compression", ...).parquet(path)`. See [Compression](/developer-guide/snowpark-connect/snowpark-connect-file-io#compression). |
| `mergeSchema` | When `true` (or when `spark.sql.parquet.mergeSchema` is `true`), merges schemas across multiple Parquet files. Merged column order can differ from Apache Spark. |
| `maxRecordsPerFile` | Write only (also configurable with `spark.sql.files.maxRecordsPerFile`). Caps the number of rows written to each output Parquet file. |
| `recursiveFileLookup` | Controls whether reads descend into nested subdirectories. Defaults to depth-0 listing, matching Apache Spark. See [Directory listing](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-recursive-file-lookup). |

Expand

Show lessSee more

Setting `single`, `snowflake_max_file_size`, `bucketBy`, `sortBy`, or `compression="lzo"` on a Parquet write falls back
to the previous file writer, which stores structured columns as JSON strings, writes integers as `DECIMAL(38, 0)`,
omits Spark footer metadata, writes partition columns into the files, and doesn’t detect existing files in `error` or
`ignore` save modes.

## Differences from Apache Spark

- **Corrupt and zero-byte files can be skipped**: On external stages, with an explicit schema or when a valid file sorts
  before a corrupt file during schema inference, Snowpark Connect for Spark skips nonempty corrupt Parquet files even when
  `ignoreCorruptFiles=false`, and skips zero-byte `.parquet` files beside valid files (where Apache Spark 3.5 fails).
  Conversely, if a corrupt file sorts first during schema inference, inference fails even when `ignoreCorruptFiles=true`.
- **Legacy calendar rebasing isn’t supported**: `datetimeRebaseModeInRead` and `int96RebaseModeInRead` aren’t honored
  as in Apache Spark; historical `DATE` and `INT96` values can shift (for example, `1001-01-07` instead of
  `1001-01-01`) without raising `READ_ANCIENT_DATETIME` in `EXCEPTION` mode.
- **`parquet.field.id` and `basePath` aren’t supported**: Columns are matched by name rather than `parquet.field.id`
  (reading renamed columns with field-ID options returns nulls, and duplicate field IDs fail). On partitioned reads,
  `basePath` is ignored when reading a partition subdirectory directly, omitting partition columns above that
  subdirectory so queries that reference them fail with `COLUMN_NOT_FOUND`.
- **Unsupported types and metadata**: Parquet maps with `STRUCT` keys, Spark interval columns, custom Spark footer
  schema metadata, and the hidden `_metadata.row_index` column aren’t supported.
- **`FLOAT` comparisons and `DECIMAL(38, 38)`**: `FLOAT` filters compare at double precision rather than 32-bit float
  precision, so equality and boundary filters on extreme values (for example, `col = 3.4028235E38`) can return no rows
  or include boundary rows that Apache Spark excludes. Reading `DECIMAL(38, 38)` fails where Apache Spark returns decimal
  values.

For cross-format differences, see
[Differences from Apache Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-spark-differences).
