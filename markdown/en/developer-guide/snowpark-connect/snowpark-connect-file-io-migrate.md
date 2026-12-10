# Upgrade Snowpark Connect for Spark file workloads to 1.52.0 (*Preview*)

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Snowpark Connect for Spark uses the next generation file reader and writer for CSV and JSON reads and writes and XML reads starting in
version 1.51.0, and adds Parquet reads (on external stages) and Parquet writes (on internal and external stages)
starting in version 1.52.0. Parquet reads from internal stages and local files, and all text reads and writes, don’t
change.

This topic lists the changes to validate when you upgrade an existing workload to 1.52.0, and shows how to update your
code. If you’re upgrading from 1.50.0 or earlier, review all sections. If you’re upgrading from 1.51.0, focus on the
Parquet changes. Many changes make results match Apache Spark more closely, but they can still change the schema, row
count, or values that your workload gets. For the current behavior, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io). For 1.50.0 and earlier behavior, see
[Read and write files with Snowpark Connect for Spark 1.50.0 and earlier](/developer-guide/snowpark-connect/snowpark-connect-file-io-previous).

## Before you upgrade

Run your CSV, JSON, XML, and Parquet reads and writes on 1.52.0 against representative data, and compare these results
with your current version:

- The full schema, including column names, column order, data types, and partition columns.
- The collected rows and row counts, not only `count()`.
- Null values compared with empty strings, especially in nested columns and in columns that use `nullValue`.
- Behavior for malformed input, corrupt files, zero-byte files, and the read `mode` you use.
- The options that you set. Several options that had no effect in earlier versions are applied, `pathGlobFilter` takes a
  glob instead of a regular expression, and some write options fall back to the previous file writer or are ignored.
- The files that your writes produce: their number, names, compression, physical column types, and layout.

## Changes for CSV, JSON, XML, and Parquet reads

### Partition columns aren’t added from directory names on CSV, JSON, and XML reads

For layouts such as `year=2024/month=1/`, 1.50.0 and earlier added `year` and `month` columns to CSV and JSON reads, and
also wrote partition columns inside the output files. Starting in 1.51.0 for CSV and JSON (and in 1.52.0 for Parquet),
`partitionBy` no longer writes partition columns inside the output files. Parquet reads still discover partition columns
from directory names (unless `recursiveFileLookup=true` or you read a leaf partition directory directly), while CSV,
JSON, and XML reads don’t add directory-only partition columns, so filters and joins on those columns fail with
`COLUMN_NOT_FOUND`.

To keep partition values on CSV, JSON, and XML reads, derive them from `input_file_name()`. See
[Deriving partition columns from file paths](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-partition-workaround).

### `pathGlobFilter` takes a glob, not a regular expression

In earlier versions (1.50.0 and earlier for CSV, JSON, and XML; 1.51.0 and earlier for Parquet), Snowpark Connect for Spark passed
`pathGlobFilter` to Snowflake as a regular expression. Under the next generation file reader (1.51.0 for CSV, JSON, and
XML; 1.52.0 for external-stage Parquet reads), the value is a glob pattern, as in Apache Spark. Regular expressions are
no longer supported and usually match no files, causing the read to fail. Internal-stage Parquet reads continue to use
the previous reader and still take a regular expression.

Copy code

```
# Earlier versions
df = spark.read.option("pathGlobFilter", r".*\.parquet").parquet("@my_ext_stage/data/")

# 1.52.0 (external stage)
df = spark.read.option("pathGlobFilter", "*.parquet").parquet("@my_ext_stage/data/")
```

### Repeated input paths are read once

For a directory that contains two rows, reading the path list `[A, A]` returned four rows in 1.50.0 and earlier and
returns two rows in 1.51.0. Reading `[A, A, A]` also returns two rows. This removes repeated paths, not duplicate
records within a file. Check code that builds path lists or that repeats inputs on purpose.

### Wildcard paths work on the next generation file reader

In 1.50.0 and earlier, wildcard paths such as `dir/*.csv` or `{a,b}.json` failed. In 1.52.0, wildcard paths (including
`*.csv`, `{a,b}.json`, and external-stage `*.parquet`) are expanded and read directly. You can also read a directory with
`pathGlobFilter`:

Copy code

```
df = spark.read.option("pathGlobFilter", "*.csv").csv("@my_stage/dir/")
```

### `input_file_name()` returns the fully qualified stage path

With `snowpark.populateFileMetadata=true`, 1.50.0 and earlier returned a path relative to the stage, such as
`data/file.csv`, for CSV and JSON reads and an empty string for XML reads. In 1.51.0, CSV, JSON, and XML reads return the
fully qualified stage path, such as `@my_db.my_schema.my_stage/data/file.csv`. Parquet reads still return the relative
path. Check audit columns, routing based on file names, and lineage calculations that parse the path.

To get the path relative to the stage, remove the stage prefix:

Copy code

```
from pyspark.sql.functions import input_file_name, regexp_replace

df = df.withColumn("source_file", regexp_replace(input_file_name(), r"^@[^/]+/", ""))
```

### Options follow Apache Spark semantics

In 1.50.0 and earlier, CSV and JSON options were translated into Snowflake file format options. In 1.51.0, they’re
applied with Apache Spark semantics. Options that had no effect are applied, and some Snowflake-specific values no
longer work:

- **Date and timestamp formats**: Use Java datetime patterns. Snowflake tokens such as `DD/MM/YYYY` raise an error for
  CSV `dateFormat`, for JSON `dateFormat` with an explicit `DATE` schema, for writes, and for `timestampFormat` during
  schema inference. With an explicit `TimestampType` schema, Snowflake `timestampFormat` tokens such as
  `DD/MM/YYYY HH24:MI:SS` return null without an error on both CSV and JSON reads.

  Copy code

  ```
  # 1.50.0 and earlier (JSON accepted Snowflake tokens)
  df = spark.read.option("timestampFormat", "DD/MM/YYYY HH24:MI:SS").json("@my_stage/events/")

  # 1.51.0 and later
  df = spark.read.option("timestampFormat", "dd/MM/yyyy HH:mm:ss").json("@my_stage/events/")
  ```
- **`rowsToInferSchema`**: Not supported. JSON reads raise an error, and CSV and XML reads ignore the option without a
  warning. Use `samplingRatio`, or supply an explicit schema. `samplingRatio` isn’t a row-count equivalent, so compare
  the inferred schema on representative data.

  Copy code

  ```
  # 1.50.0 and earlier
  df = spark.read.option("rowsToInferSchema", "1000").json("@my_stage/events/")

  # 1.51.0
  df = spark.read.option("samplingRatio", "0.1").json("@my_stage/events/")
  ```
- **Unknown options**: Unknown reader options are ignored without a warning on CSV, JSON, and XML reads, and logged
  with a warning on external-stage Parquet reads. In 1.50.0 and earlier, Snowpark Connect for Spark logged a warning for every format.
- **`mode`**: `PERMISSIVE`, `DROPMALFORMED`, and `FAILFAST` behave as in Apache Spark. `FAILFAST` raises a Spark
  malformed-record error (for CSV, `MALFORMED_RECORD_IN_PARSING`) instead of a Snowflake `ON_ERROR` error. Update error
  handlers that match the error text.

## CSV read changes

**Null values and quotes**:

- `\N` is read as the literal string `\N` instead of null. If your files use `\N` for null values, set
  `.option("nullValue", "\\N")`.
- A quoted empty field (`""`) is read as null instead of an empty string.
- A doubled quote inside a quoted field (`"say ""hi"""`) is unescaped only when you set `.option("escape", "\"")`.
  In 1.50.0 and earlier, it was unescaped by default.

**Whitespace trimming**: `ignoreLeadingWhiteSpace` and `ignoreTrailingWhiteSpace` each trim only their own side. In
1.50.0 and earlier, either option trimmed both sides. To keep the earlier behavior, set both options to `true`.

**Schema inference**:

- Integer columns are inferred as `IntegerType` instead of `LongType`, and an explicit `IntegerType` stays `int`.
- Values such as `y` and `n` stay strings instead of being inferred as `BOOLEAN`.
- Multi-file reads with `header=true` merge the columns by name even when `inferSchema` isn’t set.
- When files in a read have different headers, Snowpark Connect for Spark returns the union of the columns, with nulls where a column
  is absent. In 1.50.0 and earlier, it kept one file’s header and could return nulls for values in columns with other
  names. Column order can also differ between repeated reads when inferred columns tie for position. Select the columns
  you need by name instead of relying on `SELECT *` or position.

**Delimiters**: A single backslash isn’t allowed as the delimiter. Pass two backslashes instead:
`.option("sep", "\\\\")` in Python.

**Comments, malformed rows, and parser limits**:

- With the `comment` option set, comment lines are skipped. In 1.50.0 and earlier, they were returned as rows. Remove
  any filtering that you added to drop comment lines.
- In a tested `DROPMALFORMED` read, 1.50.0 and earlier collected four rows, and 1.51.0 collects zero, as Apache Spark
  does.
- With `maxCharsPerColumn` set, the limit is enforced and an oversized uncompressed field fails the read. For that
  oversized-field failure, setting `ignoreCorruptFiles=true` (as a reader option or via
  `spark.sql.files.ignoreCorruptFiles`) skips the failing file when `inferSchema=false` or an explicit schema is
  provided, but still fails during schema inference when `inferSchema=true`. Other kinds of file corruption (such as
  corrupt gzip files) can behave differently, so validate them separately.

**Options that were ignored are applied**: `charToEscapeQuoteEscaping`, `unescapedQuoteHandling`, `locale` (for
decimals), `timestampNTZFormat`, `enableDateTimeParsingFallback`, `maxColumns`, and `samplingRatio`. Under
`unescapedQuoteHandling="RAISE_ERROR"`, an unescaped quote inside a quoted field raises `QueryExecutionException`
(a subclass of `SparkConnectGrpcException`) even in `PERMISSIVE` mode, so review error handlers that match on exact
exception types. Review jobs that set any of these options: earlier runs might have succeeded only because the options
were ignored.

## JSON read changes

**Schema inference**:

- Signed 64-bit integers are inferred as `LongType` instead of `DecimalType`.
- Arrays stay arrays instead of becoming strings, and strings that look like booleans stay strings.
- Date strings are inferred as `STRING` instead of `DATE` unless you declare a `DATE` column in an explicit schema.
- Files with different fields are merged by name. In a tested read, 1.50.0 and earlier failed with an invalid identifier
  error.
- The extra null row that some `multiLine=true` reads returned in 1.50.0 and earlier doesn’t appear.

**Field names that differ only in case**: Under `caseSensitive=false`, case collisions across multiple files or within
a single JSON object (such as `name` and `NAME`) now raise `COLUMN_ALREADY_EXISTS`, matching Apache Spark; when
differing-case keys appear on separate rows of the same file, only one casing is kept in the schema and values from the
other casing read as null. In 1.50.0 and earlier, Snowpark Connect for Spark merged them into fewer columns. Normalize field names or
set `caseSensitive=true` if you want separate case-sensitive columns.

**Comments**: With `allowComments=true`, `/* */` and `//` comments are skipped. In 1.50.0 and earlier, the option was
ignored. In testing, a file that returned three rows in 1.50.0 returns two in 1.51.0.

**Options that were ignored are applied**: `locale`, `timestampNTZFormat`, `enableDateTimeParsingFallback`,
`allowNonNumericNumbers`, and `samplingRatio`. They can change timestamp values, `NaN` and `Infinity` parsing, and
inferred schemas.

## XML read changes

**Empty and missing elements**:

- Empty string elements such as `<a></a>` and `<a/>` are read as `''` instead of null, because `nullValue` has no
  default. To read them as null, set `.option("nullValue", "")` or `.option("treatEmptyValuesAsNulls", "true")`.
- A missing nested element returns null instead of a struct whose fields are all null, or an array with one null
  element (`[NULL]`). `isNull()` filters, counts, and `size()` results on nested columns can change.

**Invalid values follow the read mode**: With an explicit schema, a value that can’t be converted (for example, `abc`
for an integer) failed the whole read in 1.50.0 and earlier with `100071 Failed to cast variant value`, in every mode.
In 1.51.0, `PERMISSIVE` returns the row with that field set to null and the raw record in the corrupt record column,
`DROPMALFORMED` drops the row, and `FAILFAST` fails the read. Fields declared `NOT NULL` are reported as nullable.

**String columns that contain child elements return XML text**: When a field declared as `StringType` contains child
elements, 1.50.0 and earlier returned JSON, such as `{"x":"1"}`. 1.51.0 returns the element’s inner XML. Calls to
`from_json` or `get_json_object` on those columns stop working. Declare a struct schema instead:

Copy code

```
from pyspark.sql.types import StructType, StructField, StringType

schema = StructType([
    StructField("id", StringType()),
    StructField("detail", StructType([StructField("x", StringType())])),
])
df = spark.read.format("xml").option("rowTag", "record").schema(schema).load("@my_stage/exports/")
```

**Options that were ignored are applied**: `dateFormat`, `timestampFormat`, `timestampNTZFormat`,
`treatEmptyValuesAsNulls`, `wildcardColName`, `excludeAttribute`, and `ignoreSurroundingSpaces`. For example, with
`ignoreSurroundingSpaces=true`, `" 5 "` is trimmed and inferred as a number. With `ignoreNamespace=true` and a prefixed
`rowTag` such as `p:item`, columns are returned without prefixes and with their values. In 1.50.0 and earlier, those
columns were null.

**Reads that failed return results**: 1.50.0 and earlier failed on `.xml.gz` files, on a `rowTag` that matched no
element, and on a directory with no XML file. 1.51.0 reads the compressed file and returns an empty DataFrame in the
other cases. If your pipeline used those failures to detect missing input, check row counts explicitly.

**Hidden files are skipped**: `.xml` files whose names start with `_` or `.` are skipped, as for the other formats.

## Parquet read and write changes (1.52.0)

Starting in version 1.52.0, Parquet reads from external stages and Parquet writes to both internal and external stages
use the next generation file reader and writer. Parquet reads from internal stages and local files continue to use the
previous reader. In addition to the shared `pathGlobFilter` change earlier on this page, validate these Parquet-specific
changes:

**Corrupt Parquet files can be skipped instead of failing the read.**
On external stages, with an explicit schema or when a valid Parquet file sorts before a corrupt file during schema
inference, 1.52.0 silently skips the nonempty corrupt file and returns only the valid rows, even when
`ignoreCorruptFiles=false`. In 1.51.0 and earlier, the read failed. (If the corrupt file sorts first during schema
inference, 1.52.0 still fails even with `ignoreCorruptFiles=true`.) Validate file completeness and expected row counts
independently if your workload requires failing on any corrupt input.

**Zero-byte Parquet files are skipped on external stages.**
When a zero-byte Parquet file appears beside a valid one on an external stage, 1.51.0 and earlier failed with a
file-too-short error. In 1.52.0, the empty file is skipped and the valid rows are returned. If your pipeline used that
failure as an upstream completeness signal, check for empty files explicitly.

**Timestamp UTC-adjustment mismatches raise an error.**
1.51.0 and earlier accepted tested files whose Parquet `isAdjustedToUTC=true` annotation didn’t match an explicit
`TimestampNTZType` schema. 1.52.0 rejects that mismatch, matching Apache Spark. Check explicit timestamp schemas against
each file’s annotation and intended time zone semantics. Genuine `TIMESTAMP_NTZ` values match between versions.

**`DECIMAL(38, 38)` and decimal scale mismatches raise an error.**
In tested `DECIMAL(38, 38)` schema inference cases, 1.51.0 and earlier returned an unexpected wrapped schema with
all-null values, while 1.52.0 raises an error. Reading a `DECIMAL(5, 2)` file with an explicit `DECIMAL(10, 3)` schema
also raises an error where 1.51.0 and earlier rescaled, while same-scale precision widening (such as `DECIMAL(5, 2)` to
`DECIMAL(10, 2)`) succeeds.

**Parquet writes store native Spark physical types and exclude partition columns from files.**

- Structured columns (`ARRAY`, `MAP`, `STRUCT`) are stored physically as native Parquet `LIST`, `MAP`, and `GROUP`
  fields instead of JSON text, and primitive integers are stored as `INT32`/`INT64` instead of `DECIMAL(38, 0)`, with
  Spark footer metadata. Downstream readers that parsed complex columns as JSON strings must read them as native nested
  Parquet types instead.
- `partitionBy` no longer writes partition columns inside the Parquet files themselves (matching Apache Spark). Reading
  the partitioned root directory still recovers the partition columns from `col=value/` directory names, but reading a
  single leaf partition directory directly (for example, `year=2025/month=1/`) no longer includes `year` or `month`.
- `mode("error")` (the default) now fails with `PATH_ALREADY_EXISTS` when the target path already contains files, and
  `mode("ignore")` skips the write, instead of appending new files.
- `coalesce(1)` is ignored on Parquet writes; a large write can produce more than one file. Use `maxRecordsPerFile` to
  cap rows per file. Setting `single`, `snowflake_max_file_size`, `bucketBy`, `sortBy`, or `compression="lzo"` falls
  back to the previous file writer (reverting to legacy physical types and save modes).
- Parquet writes now honor `snappy`, `gzip`, `zstd`, `lz4`, `lz4_raw`, and `none`/`uncompressed` (in Python, pass the
  codec via `.parquet(path, compression=...)`, `.format("parquet").option("compression", ...).save(path)`, or
  `spark.sql.parquet.compression.codec`).

**Native nested Parquet inputs and previously missing nested values can change results.**

- Tested files with native nested Parquet `LIST`, `STRUCT`, and `MAP` types that failed in 1.51.0 and earlier now read
  as typed arrays, structs, and maps on external stages.
- In tested cases where 1.51.0 and earlier dropped a populated sibling field when another nested field was null, or
  returned nulls for case-insensitive nested-field matching (reading `s.F` as `s.f`), 1.52.0 preserves the values.
  Counts, filters, and aggregates on those fields can change because earlier missing values are now returned.

## CSV, JSON, and Parquet write changes

### Options that fall back to the previous file writer

On CSV, JSON, and Parquet writes, `bucketBy`, `sortBy`, `single`, `snowflake_max_file_size`, and legacy-only compression
codecs (`bz2`, `zstd`, `brotli`, and `raw_deflate` for CSV/JSON; `lzo` for Parquet) don’t run on the next generation
writer. Instead, Snowpark Connect for Spark automatically falls back to the previous file writer, which:

- Ignores `bucketBy` and `sortBy` without bucketing or sorting.
- Disables `error` (`PATH_ALREADY_EXISTS`) existing-file detection (and `ignore` detection on Parquet), appending new
  files instead.
- Reverts Parquet structured columns to JSON strings, writes integers as `DECIMAL(38, 0)`, omits Spark footer metadata,
  and writes partition columns into the output files.
- Ignores JSON `dateFormat` and `timestampFormat`.

Remove `bucketBy`, `sortBy`, `single`, and `snowflake_max_file_size` from CSV, JSON, and Parquet writes (and use Spark
codec names such as `bzip2` instead of `bz2`) so your writes stay on the next generation writer. `partitionBy` runs on
the next generation writer and excludes partition columns from the output files.

### `coalesce(1)`, `repartition(n)`, and `snowflake.repartition.for.writes` are ignored

`coalesce(1)`, `repartition(n)`, and `snowflake.repartition.for.writes` don’t control the number of output files for
CSV, JSON, and Parquet writes, so a large write can produce more than one file. Make downstream readers read the whole
directory rather than expecting a specific file count. For Parquet, you can cap rows per file with `maxRecordsPerFile`.
To write a single file natively without falling back to the previous writer, write text instead.

Copy code

```
# 1.50.0 and earlier
df.write.option("single", "true").csv("@my_stage/out/report/")

# 1.51.0 and later: remove the option and read the whole directory downstream
df.write.csv("@my_stage/out/report/")
```

### Compression codecs on the next generation writer

CSV and JSON next generation writes use `gzip`, `bzip2`, `deflate`, and `none` (or `uncompressed`). Passing `bz2`,
`zstd`, `brotli`, or `raw_deflate` falls back to the previous file writer. CSV writes also accept `snappy` and `lz4`,
but CSV reads can’t read those codecs back.

Copy code

```
# 1.50.0 and earlier (falls back to previous writer in 1.51.0+)
df.write.option("compression", "bz2").csv("@my_stage/out/")

# 1.51.0 and later (uses next generation writer)
df.write.option("compression", "bzip2").csv("@my_stage/out/")
```

### Save modes detect existing files

- `error` (the default) fails with `PATH_ALREADY_EXISTS` when the target path already contains files (for CSV and JSON
  in 1.51.0 and later, and for Parquet in 1.52.0 and later). In earlier versions, the write added files alongside the
  existing ones. To keep that behavior, set `mode("append")`.
- `ignore` skips the write when the target path already contains files. In 1.50.0 and earlier, `ignore` raised an error
  for CSV and JSON and appended files for Parquet.

### Output format follows Apache Spark

- **Timestamps**: The default CSV and JSON timestamp format is `yyyy-MM-dd'T'HH:mm:ss.SSSXXX` (for example,
  `2025-01-09T15:04:05.123-08:00`) instead of `yyyy-MM-dd HH:mm:ss.SSSSSS`. To keep the earlier format, set
  `.option("timestampFormat", "yyyy-MM-dd HH:mm:ss.SSSSSS")`.
- **Date patterns**: Single-letter patterns such as `d` write unpadded values (`9` instead of `09`), and `EEEE` writes
  the full day name (`Thursday` instead of `Thu`).
- **JSON `dateFormat` and `timestampFormat`**: These options are applied (unless the write falls back to the previous
  writer). In 1.50.0 and earlier, they were ignored.
- **JSON `nullValue` and unknown writer options**: Ignored with a server warning on CSV and JSON writes, and ignored
  silently on Parquet writes.
- **CSV null values and quotes**: Null values are written as empty fields instead of `\N`. Values that contain the
  delimiter are enclosed in quotes, and embedded quotes are escaped with `\`.

### Partitioned write changes (1.52.0)

Partitioned writes (`partitionBy`) now run on the next generation writer for CSV, JSON, and Parquet and change output
paths, file naming, validation, and read-back behavior compared with earlier versions:

- **Spark-style file names**: Output files use Spark-style names (for example, `part-00000-<id>.c000.snappy.parquet`)
  instead of `data_<query_id>_...`. Update any downstream jobs that parse or filter by the previous file name pattern.
- **Directory escaping, empty strings, and key casing**: Partition directory values are URL-escaped as in Apache Spark
  (for example, `x=y` becomes `x%3Dy`, `a/b` becomes `a%2Fb` instead of creating a nested directory, and colons in
  timestamps become `%3A`). Empty string (`""`) partition values are written under `__HIVE_DEFAULT_PARTITION__` along
  with `null`. Directory key casing follows the column name passed to `partitionBy(...)` (for example,
  `partitionBy("mystr")` writes `mystr=...` even if the DataFrame column is `MyStr`), and float and timestamp partition
  values can format differently than before.
- **Read-back behavior**: Partition columns are no longer written inside the output files. Partitioned CSV and JSON
  output doesn’t recover partition columns on read (see
  [Deriving partition columns from file paths](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-partition-workaround)).
  On Parquet read-back, URL-escaped directory values remain literal (for example, `a%2Fb` rather than `a/b`), and `DATE`
  and `TIMESTAMP` partition columns are read back as `STRING`.
- **Rejected partition column types**: Partitioning by `VARIANT`, `TIME`, `GEOGRAPHY`, `GEOMETRY`, or `VECTOR` columns
  is now rejected (`Cannot use <type> for partition column`).
- **Privilege for `FLOAT` and `DOUBLE` partition columns**: Partitioning by `FLOAT` or `DOUBLE` columns requires the
  `CREATE FUNCTION` privilege in the target schema.
- **Validation and dynamic overwrite safety**: `spark.sql.sources.partitionOverwriteMode` is validated on every write
  (invalid values raise an error even on non-partitioned writes), symlinked local write targets raise an error, and
  dynamic partition overwrite preserves existing partition data if a write fails.
- **Partitioned CSV and JSON options**: Partitioned CSV and JSON writes now support `mode("ignore")`, and partitioned
  JSON writes honor `encoding` and `lineSep`.

## Files written by earlier versions

JSON files that Snowpark Connect for Spark 1.50.0 or earlier wrote can read back differently in 1.51.0:

- **Null array elements**: Earlier versions could write an array that contains a null element as `["c",undefined,"d"]`
  instead of valid JSON `["c",null,"d"]`. 1.51.0 rejects that record, as Apache Spark does: in a `PERMISSIVE` read,
  every data field in the record becomes null, and the raw text appears in the `_corrupt_record` column. Regenerate the
  files. Don’t replace `undefined` with a text substitution, because the same text can appear inside JSON strings.
- **Timestamps**: Earlier versions could write timestamps as RFC 822 strings. With an explicit `timestamp` or
  `timestamp_ntz` schema, 1.51.0 and later read them as null. Inspect the timestamp strings in your files and
  regenerate the files, or set a matching `timestampFormat` (patterns using `EEE` also require
  `spark.sql.legacy.timeParserPolicy=LEGACY`).

Validate both cases with files from your workload before you upgrade.
