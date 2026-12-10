# Read and write CSV files with Snowpark Connect for Spark

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

In Snowpark Connect for Spark 1.51.0 and later, CSV reads and writes apply `.option()` settings with Apache Spark semantics. For
behavior that applies to every format, such as paths, save modes, compression, and partitioned data, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io).

## Examples

PythonJavaScala

Copy code

```
df = (
    spark.read.option("header", "true")
    .option("inferSchema", "true")
    .csv("@my_stage/data/")
)

df.write.option("header", "true").csv("@my_stage/out/csv/")
```

Copy code

```
Dataset<Row> df = spark.read()
    .option("header", "true")
    .option("inferSchema", "true")
    .csv("@my_stage/data/");

df.write().option("header", "true").csv("@my_stage/out/csv/");
```

Copy code

```
val df = spark.read
  .option("header", "true")
  .option("inferSchema", "true")
  .csv("@my_stage/data/")

df.write.option("header", "true").csv("@my_stage/out/csv/")
```

## CSV options

Reader options that Snowpark Connect for Spark doesn’t recognize are ignored without a warning. Unrecognized CSV writer options are
ignored with a server warning.

| Spark option | Notes |
| --- | --- |
| `sep` / `delimiter` | Default `,`. `delimiter` is an alias for `sep`. A single backslash isn’t allowed as the delimiter; pass two backslashes (`"\\\\"` in Python) instead. |
| `header` | When `true`, the reader uses column names from the first row. When writing, controls whether a header row is written. |
| `quote` | Default `"`. An empty value turns off quoting. A doubled quote (`""`) inside a quoted field is unescaped only when `escape` is set to `"`. On write, values that contain the delimiter are enclosed in quotes, and embedded quotes are escaped with `\`. |
| `escape` | Default `\`. A single `\` and `\\` behave the same. |
| `nullValue` | Default `""`. Empty fields, quoted or unquoted, are read as null, and null values are written as empty fields. `\N` is read as the literal string `\N` unless you set `nullValue` to `\N`. |
| `lineSep` | Default `\n`. The default also handles `\r\n` line endings on read. |
| `encoding` / `charset` | Default `UTF-8`. `charset` is an alias for `encoding`. |
| `multiLine` | Default `false`. Set to `true` to read quoted fields that contain line breaks. |
| `dateFormat` | Java datetime pattern, for example `dd/MM/yyyy`. Snowflake format tokens such as `DD/MM/YYYY` aren’t supported and raise an error. See [Date and timestamp formats](/developer-guide/snowpark-connect/snowpark-connect-file-io#date-and-timestamp-formats). |
| `timestampFormat` | Java datetime pattern, as for `dateFormat`. With an explicit `TimestampType` schema, Snowflake format tokens such as `DD/MM/YYYY HH24:MI:SS` return null without an error; during schema inference they raise an error. The default write format is `yyyy-MM-dd'T'HH:mm:ss.SSSXXX` (for example, `2025-01-09T15:04:05.123-08:00`). |
| `compression` | See [Compression](/developer-guide/snowpark-connect/snowpark-connect-file-io#compression). |
| `inferSchema` | Default `false` (read only). When `false`, all columns are read as strings. |
| `samplingRatio` | Default `1.0`. Fraction of rows to sample when `inferSchema` is `true`. `rowsToInferSchema` isn’t supported and is ignored without a warning; use `samplingRatio` instead. |
| `rowsToInferSchema` | Not supported. The option is ignored without a warning. Use `samplingRatio` instead. |
| `mode` | Default `PERMISSIVE`. Controls error handling on read: `PERMISSIVE`, `DROPMALFORMED`, or `FAILFAST`, as in Apache Spark. In `PERMISSIVE` mode, malformed rows are stored in the `_corrupt_record` column when that column is in the schema. |
| `ignoreLeadingWhiteSpace` / `ignoreTrailingWhiteSpace` | Each option trims whitespace from its own side only. |
| `mergeSchema` | When `true`, Snowpark Connect for Spark produces a union schema across files. New columns across files become nullable. Type widening (for example, `INT` to `STRING`) is supported. Multi-file reads with `header = true` produce a union schema whether or not `mergeSchema` or `inferSchema` is set. |
| `pathGlobFilter` | Filters which files to read, using a glob pattern such as `*.csv`. Regular expressions aren’t supported. |
| `recursiveFileLookup` | Controls whether reads descend into nested subdirectories. Defaults to depth-0 listing, matching Apache Spark. See [Directory listing](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-recursive-file-lookup). |

Expand

Show lessSee more

CSV reads treat backslashes in unquoted fields as literal characters, fill missing trailing fields with null, drop
extra fields, and skip blank lines.

## Read a large CSV file in parallel

Snowpark Connect for Spark can split a single large CSV file into chunks and read them in parallel. The file must be uncompressed
(`compression` set to `none`) and `multiLine` must be `false` (the default):

PythonJavaScala

Copy code

```
df = spark.read.format("csv") \
    .option("compression", "none") \
    .load("@my_stage/large_file.csv")
```

Copy code

```
Dataset<Row> df = spark.read().format("csv")
    .option("compression", "none")
    .load("@my_stage/large_file.csv");
```

Copy code

```
val df = spark.read.format("csv")
  .option("compression", "none")
  .load("@my_stage/large_file.csv")
```

## Differences from Apache Spark

- **Hive-style partition discovery isn’t supported**: Partition columns in `key=value/` directory names aren’t added to
  the DataFrame, and filtering on them fails with `COLUMN_NOT_FOUND`. Because Snowpark Connect for Spark also excludes partition
  columns from written CSV files, reading back partitioned CSV files drops those columns unless you derive them from
  `input_file_name()`. See
  [Deriving partition columns from file paths](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-partition-workaround).
- **Files with different headers are merged by name**: Multi-file reads with `header=true` and differing headers return
  the union of column names with nulls where a column is absent, rather than aligning columns by position as Apache
  Spark does. Column order can vary when inferred columns tie for position, so select columns by name.

For cross-format differences, see
[Differences from Apache Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-spark-differences).
