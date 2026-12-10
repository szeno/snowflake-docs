# Read and write JSON files with Snowpark Connect for Spark

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

In Snowpark Connect for Spark 1.51.0 and later, JSON reads and writes apply `.option()` settings with Apache Spark semantics. For
behavior that applies to every format, such as paths, save modes, compression, and partitioned data, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io).

## Examples

PythonJavaScala

Copy code

```
df = spark.read.json("@my_stage/events/")
docs = spark.read.option("multiLine", "true").json("@my_stage/documents/")

df.write.json("@my_stage/out/json/")
```

Copy code

```
Dataset<Row> df = spark.read().json("@my_stage/events/");
Dataset<Row> docs = spark.read().option("multiLine", "true").json("@my_stage/documents/");

df.write().json("@my_stage/out/json/");
```

Copy code

```
val df = spark.read.json("@my_stage/events/")
val docs = spark.read.option("multiLine", "true").json("@my_stage/documents/")

df.write.json("@my_stage/out/json/")
```

## JSON options

Reader options that Snowpark Connect for Spark doesn’t recognize are ignored without a warning. Unrecognized JSON writer options
(including `nullValue`) are ignored with a server warning.

| Spark option | Notes |
| --- | --- |
| `multiLine` | Default `false`. When `true`, the reader handles files that contain a JSON array at the top level or a JSON document that spans multiple lines. |
| `dateFormat` | Java datetime pattern, for example `dd/MM/yyyy`. Snowflake format tokens such as `DD/MM/YYYY` raise an error with an explicit `DATE` schema or on write. Schema inference reads date strings as `STRING` even when `dateFormat` is set; provide an explicit `DATE` schema to parse dates. |
| `timestampFormat` | Java datetime pattern, for example `dd/MM/yyyy HH:mm:ss`. With an explicit `TimestampType` schema, Snowflake format tokens such as `DD/MM/YYYY HH24:MI:SS` return null without an error; during schema inference they raise an error. |
| `encoding` | Default `UTF-8`. Encodings other than UTF-8 require `lineSep`. |
| `mode` | Default `PERMISSIVE`. Controls error handling on read: `PERMISSIVE`, `DROPMALFORMED`, or `FAILFAST`, as in Apache Spark. In `PERMISSIVE` mode, malformed records are stored in the `_corrupt_record` column when that column is in the schema. |
| `dropFieldIfAllNull` | When `true`, fields that are null in every sampled row are dropped from the inferred schema. |
| `samplingRatio` | Fraction of rows to sample when inferring the schema. `rowsToInferSchema` isn’t supported for JSON and raises an error; use `samplingRatio` instead. |
| `pathGlobFilter` | Filters which files to read, using a glob pattern such as `*.json`. Regular expressions aren’t supported. |
| `recursiveFileLookup` | Controls whether reads descend into nested subdirectories. Defaults to depth-0 listing, matching Apache Spark. See [Directory listing](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-recursive-file-lookup). |
| `compression` | See [Compression](/developer-guide/snowpark-connect/snowpark-connect-file-io#compression). |

Expand

Show lessSee more

JSON writes apply `compression`, `dateFormat`, `timestampFormat`, and `ignoreNullFields`, as in Apache Spark. The default
timestamp write format is `yyyy-MM-dd'T'HH:mm:ss.SSSXXX`. `nullValue` is ignored with a warning on JSON writes.

## Read a large JSON file in parallel

Snowpark Connect for Spark can split a single large JSON file into chunks and read them in parallel. The file must be uncompressed
(`compression` set to `none`) or BZ2-compressed, and `multiLine` must be `false` (the default):

PythonJavaScala

Copy code

```
df = spark.read.option("compression", "none") \
    .json("@my_stage/large_file.jsonl")

# BZ2-compressed NDJSON also reads in parallel
df = spark.read.option("compression", "bz2") \
    .json("@my_stage/large_file.jsonl.bz2")
```

Copy code

```
Dataset<Row> df = spark.read().json("@my_stage/large_file.jsonl");

// BZ2-compressed NDJSON also reads in parallel
Dataset<Row> df = spark.read().option("compression", "bz2")
    .json("@my_stage/large_file.jsonl.bz2");
```

Copy code

```
val df = spark.read.json("@my_stage/large_file.jsonl")

// BZ2-compressed NDJSON also reads in parallel
val df = spark.read.option("compression", "bz2")
  .json("@my_stage/large_file.jsonl.bz2")
```

## Differences from Apache Spark

- **Hive-style partition discovery isn’t supported**: Partition columns in `key=value/` directory names aren’t added to
  the DataFrame, and filtering on them fails with `COLUMN_NOT_FOUND`. Because Snowpark Connect for Spark also excludes partition
  columns from written JSON files, reading back partitioned JSON files drops those columns unless you derive them from
  `input_file_name()`. See
  [Deriving partition columns from file paths](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-partition-workaround).
- **`NullType` becomes `StringType`**: A field explicitly declared as `NullType` is returned as `StringType`.
- **`from_json` and `schema_of_json` options**: `from_json` ignores options such as `dateFormat`, `timestampFormat`,
  and `mode`, and `schema_of_json` raises an error when options are supplied.

For cross-format differences, see
[Differences from Apache Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-spark-differences).
