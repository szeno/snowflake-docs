# Read and write files with Snowpark Connect for Spark

With Snowpark Connect for Spark, you can read and write data in several file formats using the standard Spark DataFrame reader and writer APIs.
You can use internal stages, external stages, and cloud storage locations as sources and destinations. For how to configure stages
and cloud URIs, see [External data sources with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-external-data-sources).

This page describes Snowpark Connect for Spark 1.52.0 and later (including CSV, JSON, and XML changes introduced in 1.51.0, and Parquet
changes introduced in 1.52.0). For 1.50.0 and earlier, see
[Read and write files with Snowpark Connect for Spark 1.50.0 and earlier](/developer-guide/snowpark-connect/snowpark-connect-file-io-previous).

Each format has its own page with options and examples:

- [Read and write CSV files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-csv)
- [Read and write JSON files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-json)
- [Read XML files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-xml)
- [Read and write Parquet files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-parquet)
- [Read and write text files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-text)

## Supported formats

| Format | Read | Write |
| --- | --- | --- |
| CSV | Supported | Supported |
| JSON | Supported | Supported |
| Parquet | Supported | Supported |
| Text | Supported | Supported |
| XML | Supported | Not supported |
| Avro | Not supported | Not supported |
| ORC | Not supported | Not supported |

Expand

Show lessSee more

## Next generation file reader and writer (*Preview*)

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Snowpark Connect for Spark uses the next generation file reader and writer, which are designed to match Apache Spark behavior more
closely. They handle these operations:

- **CSV**: reads and writes (1.51.0 and later)
- **JSON**: reads and writes (1.51.0 and later)
- **XML**: reads (1.51.0 and later)
- **Parquet**: reads from external stages, and writes to both internal and external stages (1.52.0 and later)

Parquet reads from internal stages and local files, and all text reads and writes, continue to use the previous file
reader and writer. XML writes aren’t supported.

If you’re upgrading an existing workload from 1.51.0 or earlier, see
[Upgrade Snowpark Connect for Spark file workloads to 1.52.0 (Preview)](/developer-guide/snowpark-connect/snowpark-connect-file-io-migrate). For workloads that you migrate from other Spark platforms, see
[Differences from Apache Spark](#label-snowpark-connect-file-io-spark-differences).

## Reading data

Use the standard Spark `read` API with format short-hands or `.format()`. Paths can be Snowflake stage notation
(for example, `@my_stage/path/`), cloud URIs configured for your account, or local file paths on the machine
where Snowpark Connect for Spark is running. Chain `.option()` calls to control format behavior.

PythonJavaScala

Copy code

```
# Read from a Snowflake stage
df = spark.read.csv("@my_stage/data/")
df = spark.read.json("@my_stage/events/")
df = spark.read.parquet("@my_stage/warehouse/")
df = spark.read.text("@my_stage/logs/")

# Read from a local file
df = spark.read.csv("/tmp/local_data.csv")

# XML supports schema inference, or you can provide an explicit schema.
# Set rowTag to the element that wraps each row.
df = spark.read.format("xml").option("rowTag", "record").load("@my_stage/exports/")
df = spark.read.format("xml").option("rowTag", "record").schema(schema).load("@my_stage/exports/")

# Set format options
df = (
    spark.read.option("header", "true")
    .option("delimiter", ";")
    .option("dateFormat", "yyyy-MM-dd")
    .csv("@my_stage/data/")
)

# Apply an explicit schema
df = spark.read.schema(my_schema).csv("@my_stage/data/")
```

Copy code

```
// Read from a Snowflake stage
Dataset<Row> df = spark.read().csv("@my_stage/data/");
Dataset<Row> df = spark.read().json("@my_stage/events/");
Dataset<Row> df = spark.read().parquet("@my_stage/warehouse/");
Dataset<Row> df = spark.read().text("@my_stage/logs/");

// XML uses .format("xml")
Dataset<Row> df = spark.read().format("xml").option("rowTag", "record").load("@my_stage/exports/");
Dataset<Row> df = spark.read().format("xml")
    .option("rowTag", "record")
    .schema(mySchema)
    .load("@my_stage/exports/");

// Set format options
Dataset<Row> df = spark.read()
    .option("header", "true")
    .option("delimiter", ";")
    .option("dateFormat", "yyyy-MM-dd")
    .csv("@my_stage/data/");

// Apply an explicit schema
Dataset<Row> df = spark.read().schema(mySchema).csv("@my_stage/data/");
```

Copy code

```
// Read from a Snowflake stage
val df = spark.read.csv("@my_stage/data/")
val df = spark.read.json("@my_stage/events/")
val df = spark.read.parquet("@my_stage/warehouse/")
val df = spark.read.text("@my_stage/logs/")

// XML uses .format("xml")
val df = spark.read.format("xml").option("rowTag", "record").load("@my_stage/exports/")
val df = spark.read.format("xml")
  .option("rowTag", "record")
  .schema(mySchema)
  .load("@my_stage/exports/")

// Set format options
val df = spark.read
  .option("header", "true")
  .option("delimiter", ";")
  .option("dateFormat", "yyyy-MM-dd")
  .csv("@my_stage/data/")

// Apply an explicit schema
val df = spark.read.schema(mySchema).csv("@my_stage/data/")
```

## Using `input_file_name()` on file reads

Spark’s [`input_file_name()`](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.input_file_name.html)
function returns the path of the file that produced each row. In Snowpark Connect for Spark, file metadata isn’t populated by default. Set
`snowpark.populateFileMetadata` to `true` on the read to enable `input_file_name()` for CSV, JSON, Parquet, and XML file
reads via `DataFrameReader`. Text reads don’t support `input_file_name()`.

If you omit this option, `input_file_name()` returns an empty string for every row rather than raising an error.

The returned path depends on the format:

- **CSV, JSON, and XML**: the fully qualified stage path, for example `@my_db.my_schema.my_stage/data/file.csv`.
- **Parquet**: the path relative to the stage (from `METADATA$FILENAME`), for example `data/file.parquet`.

Both forms differ from Spark’s full URI form (for example, `s3://bucket/path/file.csv`).

Enabling file metadata on multi-file paths can increase read cost compared with bulk reads that don’t need per-row filenames.

PythonJavaScala

Copy code

```
from pyspark.sql.functions import input_file_name

df = (
    spark.read
    .option("snowpark.populateFileMetadata", "true")
    .option("header", "true")
    .csv("@my_stage/data/")
)
df.select("*", input_file_name()).show()
```

Copy code

```
import static org.apache.spark.sql.functions.col;
import static org.apache.spark.sql.functions.input_file_name;

Dataset<Row> df = spark.read()
    .option("snowpark.populateFileMetadata", "true")
    .option("header", "true")
    .csv("@my_stage/data/");
df.select(col("*"), input_file_name()).show();
```

Copy code

```
import org.apache.spark.sql.functions._

val df = spark.read
  .option("snowpark.populateFileMetadata", "true")
  .option("header", "true")
  .csv("@my_stage/data/")
df.withColumn("source_file", input_file_name()).show()
```

## Reading files with SQL identifiers

In addition to the `DataFrameReader` API, you can read files directly from SQL using Spark’s format-prefix
identifier syntax with `spark.sql()`:

PythonJavaScala

Copy code

```
spark.sql("SELECT * FROM parquet.`@my_stage/sales/`").show()

spark.sql("SELECT count(*) FROM csv.`@my_stage/raw/orders.csv`").show()

spark.sql("""
  SELECT user_id, event_type
  FROM   json.`@my_stage/events/2025/01/`
  WHERE  event_type IN ('click', 'view')
""").show()

spark.sql("SELECT value FROM text.`@my_stage/logs/access.log`").show()
```

Copy code

```
spark.sql("SELECT * FROM parquet.`@my_stage/sales/`").show();

spark.sql("SELECT count(*) FROM csv.`@my_stage/raw/orders.csv`").show();

spark.sql("SELECT value FROM text.`@my_stage/logs/access.log`").show();
```

Copy code

```
spark.sql("SELECT * FROM parquet.`@my_stage/sales/`").show()

spark.sql("SELECT count(*) FROM csv.`@my_stage/raw/orders.csv`").show()

spark.sql("SELECT value FROM text.`@my_stage/logs/access.log`").show()
```

Supported prefixes: `csv.`…`` , `json.`... ``, `parquet.`…`` , `text.`... ``.

The path inside the backticks is treated the same as it would be by `spark.read.<format>(path)`.
Snowflake stage paths (`@stage/...`), cloud URIs, and local paths all work. Default format options
apply (no header for CSV, automatic schema inference, and so on). If you need non-default options,
use `spark.read` instead because the SQL identifier form doesn’t accept per-call options.

You can combine these file reads with the rest of your SQL: joins, aggregations, CTEs, and subqueries
all work on top of them.

## Writing data

Use the DataFrame `write` API with the same format short-hands.

PythonJavaScala

Copy code

```
df.write.csv("@my_stage/out/csv/")
df.write.json("@my_stage/out/json/")
df.write.parquet("@my_stage/out/parquet/")
df.write.text("@my_stage/out/text/")
```

Copy code

```
df.write().csv("@my_stage/out/csv/");
df.write().json("@my_stage/out/json/");
df.write().parquet("@my_stage/out/parquet/");
df.write().text("@my_stage/out/text/");
```

Copy code

```
df.write.csv("@my_stage/out/csv/")
df.write.json("@my_stage/out/json/")
df.write.parquet("@my_stage/out/parquet/")
df.write.text("@my_stage/out/text/")
```

## Reading from and writing to Snowflake tables

You can treat Snowflake tables as Spark DataFrame sources and sinks.

PythonJavaScala

Copy code

```
# Read
df = spark.read.table("my_database.my_schema.my_table")
df = spark.table("my_table")

# Write
df.write.saveAsTable("my_database.my_schema.my_table")
df.write.mode("overwrite").saveAsTable("my_table")
```

Copy code

```
// Read
Dataset<Row> df = spark.read().table("my_database.my_schema.my_table");
Dataset<Row> df = spark.table("my_table");

// Write
df.write().saveAsTable("my_database.my_schema.my_table");
df.write().mode("overwrite").saveAsTable("my_table");
```

Copy code

```
// Read
val df = spark.read.table("my_database.my_schema.my_table")
val df = spark.table("my_table")

// Write
df.write.saveAsTable("my_database.my_schema.my_table")
df.write.mode("overwrite").saveAsTable("my_table")
```

## Save modes

Set `mode` on the writer to control how writes interact with existing data. Not all modes are available for every
format or destination type.

PythonJavaScala

Copy code

```
df.write.mode("overwrite").parquet("@my_stage/out/")
```

Copy code

```
df.write().mode("overwrite").parquet("@my_stage/out/");
```

Copy code

```
df.write.mode("overwrite").parquet("@my_stage/out/")
```

| Mode | Spark name | Behavior in Snowpark Connect for Spark |
| --- | --- | --- |
| Error if exists | `error` | Default. For table writes, fails if the table already exists. For CSV, JSON, and Parquet file writes, fails with `PATH_ALREADY_EXISTS` if the target path already contains files. For text file writes (or when a CSV, JSON, or Parquet write falls back to the previous file writer), existing files aren’t detected, and new files are added alongside existing ones (the same behavior as `append`). The `errorifexists` alias isn’t supported. Use `error` instead. |
| Overwrite | `overwrite` | Removes existing files at the target path before writing. For table writes, replaces the table. |
| Append | `append` | Adds new files alongside existing ones. Each write adds a unique ID to its filenames to avoid conflicts. |
| Ignore | `ignore` | For table writes, and for CSV, JSON, and Parquet file writes, skips the write if the target already exists or already contains files. If a Parquet write falls back to the previous file writer, existing files aren’t detected and new files are added. Text file writes raise an error for this mode. |

Expand

Show lessSee more

## Controlling output file count and size

By default, Snowflake decides how to split your output into files. For CSV, JSON, and Parquet writes, `coalesce(1)` and
`repartition(n)` are ignored; for Parquet writes, you can cap rows per output file with `maxRecordsPerFile` (or
`spark.sql.files.maxRecordsPerFile`). For text writes, you can control file count and size with `coalesce(1)`, `single`,
and `snowflake_max_file_size`.

### `coalesce(1)` for a single output file

For text writes, the Spark idiom for producing one output file is honored:

PythonJavaScala

Copy code

```
df.coalesce(1).write.text("@my_stage/single_output/")
```

Copy code

```
df.coalesce(1).write().text("@my_stage/single_output/");
```

Copy code

```
df.coalesce(1).write.text("@my_stage/single_output/")
```

When `coalesce(1)` is used without `partitionBy` on a text write, Snowpark Connect for Spark routes the write into a single
Snowflake file. For CSV, JSON, and Parquet writes, `coalesce(1)` is ignored, and a large write can produce more than
one file.

### `repartition(n)` and output file count

`repartition(n)` doesn’t control the number of output files for non-partitioned writes. Snowflake determines
the file count:

PythonJavaScala

Copy code

```
df.repartition(8).write.parquet("@my_stage/8way_output/")
```

Copy code

```
df.repartition(8).write().parquet("@my_stage/8way_output/");
```

Copy code

```
df.repartition(8).write.parquet("@my_stage/8way_output/")
```

When you combine `repartition(n)` with `partitionBy`, the per-partition directory layout takes precedence and Snowflake
controls the file count inside each `col=value/` directory.

### `single` and `snowflake_max_file_size` write options

Snowpark Connect for Spark provides two additional write options for explicit control over output layout. They are native options on
text writes. CSV, JSON, and Parquet writes also accept them, but setting either option falls back to the previous file
writer, which disables `error` file-existence detection (and `ignore` file-existence detection for Parquet), reverts
Parquet structured columns to JSON strings and integers to `DECIMAL(38, 0)`, writes partition columns into the files,
and ignores JSON `dateFormat` and `timestampFormat`.

| Option | Description |
| --- | --- |
| `single` | Set to `true` to force a single output file regardless of how many input partitions the DataFrame has. Equivalent to `coalesce(1)` for non-partitioned text writes. Ignored when used with `partitionBy`. |
| `snowflake_max_file_size` | Maximum size in bytes per output file. Values below 1 MB (1048576) are treated as 1 MB. Larger values reduce the file count; smaller values produce more files. When single-file behavior is active and this option isn’t set, Snowpark Connect for Spark defaults the cap to 1 GB. With `single` set to `true`, the write fails if the output exceeds this size. |

Expand

Show lessSee more

PythonJavaScala

Copy code

```
df.write \
    .option("single", "true") \
    .option("snowflake_max_file_size", str(256 * 1024 * 1024)) \
    .text("@my_stage/sized_output/")
```

Copy code

```
df.write()
    .option("single", "true")
    .option("snowflake_max_file_size", String.valueOf(256 * 1024 * 1024))
    .text("@my_stage/sized_output/");
```

Copy code

```
df.write
  .option("single", "true")
  .option("snowflake_max_file_size", (256 * 1024 * 1024).toString)
  .text("@my_stage/sized_output/")
```

## Compression

Set compression through `.option("compression", "<codec>")` (for Parquet writes in Python, see the note below). For
writes, the default is `NONE` for CSV, JSON, and text, and `SNAPPY` for Parquet. For reads, compression is auto-detected
when not specified; for `BROTLI` and `RAW_DEFLATE` CSV, JSON, and text files, set `compression` explicitly.

For best performance, use splittable compression formats such as `BZ2` (or `SNAPPY` for Parquet). Splittable formats
allow Snowflake to decompress and process file chunks in parallel, which is significantly faster for large files than
non-splittable formats like `GZIP`.

For CSV and JSON writes, use Spark codec names (`bzip2`, not `bz2`) to stay on the next generation writer; passing
`bz2`, `zstd`, `brotli`, or `raw_deflate` falls back to the previous file writer. CSV writes also accept `snappy` and
`lz4`, but CSV reads can’t read those codecs back. For Parquet writes, `snappy`, `gzip`, `zstd`, `lz4`, `lz4_raw`, and
`none`/`uncompressed` run on the next generation writer, while `lzo` falls back to the previous file writer and `brotli`
isn’t supported. For text, Snowpark Connect for Spark normalizes codec names: `UNCOMPRESSED` becomes `NONE`, and `BZIP2` becomes `BZ2`.
Compression can also be inferred from file extensions (`.gz`, `.bz2`, `.snappy`, `.deflate`).

Note

In Python, calling `df.write.option("compression", "gzip").parquet(path)` silently writes `SNAPPY` because PySpark
Connect’s `.parquet()` method resets `compression` to `None` when the keyword argument is omitted. Pass the codec with
`df.write.parquet(path, compression="gzip")`, `df.write.format("parquet").option("compression", "gzip").save(path)`, or
`spark.conf.set("spark.sql.parquet.compression.codec", "gzip")`.

| CSV / JSON | Text | Parquet |
| --- | --- | --- |
| GZIP, BZIP2, DEFLATE, NONE/UNCOMPRESSED (next generation writes; BZ2, ZSTD, BROTLI, RAW\_DEFLATE fall back to the previous writer); GZIP, BZ2, BROTLI, ZSTD, DEFLATE, RAW\_DEFLATE, NONE (reads) | GZIP, BZ2, BROTLI, ZSTD, DEFLATE, RAW\_DEFLATE, NONE | SNAPPY (default), GZIP, ZSTD, LZ4, LZ4\_RAW, NONE/UNCOMPRESSED (next generation writes; LZO falls back to the previous writer); SNAPPY, GZIP, ZSTD, LZ4, BROTLI, LZO, NONE (reads, auto-detected) |

Expand

Show lessSee more

XML reads support compressed files such as `.xml.gz`.

## Parallel file reads

### Multiple files

When you read from a directory or pass a list of file paths, Snowpark Connect for Spark reads the files in
parallel automatically. No additional configuration is required.

PythonJavaScala

Copy code

```
# Read all files in a directory in parallel
df = spark.read.parquet("@my_stage/data/")

# Read a specific list of files in parallel
df = spark.read.parquet(
    "@my_stage/data/part-001.parquet",
    "@my_stage/data/part-002.parquet",
    "@my_stage/data/part-003.parquet",
)
```

Copy code

```
// Read all files in a directory in parallel
Dataset<Row> df = spark.read().parquet("@my_stage/data/");

// Read a specific list of files in parallel
Dataset<Row> df = spark.read().parquet(
    "@my_stage/data/part-001.parquet",
    "@my_stage/data/part-002.parquet",
    "@my_stage/data/part-003.parquet"
);
```

Copy code

```
// Read all files in a directory in parallel
val df = spark.read.parquet("@my_stage/data/")

// Read a specific list of files in parallel
val df = spark.read.parquet(
  "@my_stage/data/part-001.parquet",
  "@my_stage/data/part-002.parquet",
  "@my_stage/data/part-003.parquet"
)
```

### Single large file

Snowpark Connect for Spark can also split a single large CSV, JSON, or XML file into chunks and read them in parallel, so one large
file doesn’t become a bottleneck. For the requirements for each format, see
[Read a large CSV file in parallel](/developer-guide/snowpark-connect/snowpark-connect-file-io-csv#label-snowpark-connect-file-io-csv-parallel),
[Read a large JSON file in parallel](/developer-guide/snowpark-connect/snowpark-connect-file-io-json#label-snowpark-connect-file-io-json-parallel), and
[Read a large XML file in parallel](/developer-guide/snowpark-connect/snowpark-connect-file-io-xml#label-snowpark-connect-file-io-xml-parallel).

## Automatic exclusion of metadata files

When you read from a directory, Snowpark Connect for Spark automatically skips files that Spark also skips, so you
don’t have to filter them out manually:

| Excluded pattern | Reason |
| --- | --- |
| `_SUCCESS` | Spark write-completion marker |
| `_metadata`, `_common_metadata` | Parquet metadata sidecars |
| `.DS_Store`, other `.*` files | macOS and hidden files |
| Any file starting with `_` or `.` | General Hadoop convention |

Expand

Show lessSee more

This exclusion applies to CSV, JSON, Parquet, and XML reads at any directory depth, including inside
partition subdirectories (for example, `year=2025/_SUCCESS` is skipped). Files ending in `.crc` aren’t excluded
unless their names start with `_` or `.`. Remove them from the read path or exclude them with `pathGlobFilter` (for
example, `*.csv`).

Snowpark Connect for Spark also anchors read paths so that files outside your requested prefix are never picked up.
For example, reading from `@stage/sales/` won’t accidentally include files from `@stage/sales_archive/`.

`pathGlobFilter` doesn’t override automatic exclusion on CSV, JSON, XML, or external-stage Parquet reads: files whose
names start with `_` or `.` are always skipped, even if the pattern matches them. (On internal-stage Parquet reads, which
use the previous reader, an explicit regular expression that matches a leading `_` can include that file.)

## Directory listing (recursiveFileLookup)

Starting in version 1.29.0, Snowpark Connect for Spark supports the Spark `recursiveFileLookup` DataFrameReader option for
`csv`, `json`, `parquet`, `text`, and `xml` reads. The option controls whether reads descend into nested
subdirectories when you pass a directory path.

- `true`: list data files recursively under the read path. Hive-style partition discovery is skipped.
- `false`: list only direct children of the read path (depth-0). Files under Hive-style partition directories
  (`key=value/`) are still read. For Parquet reads, partition values are also discovered from the directory names and
  added as columns. CSV, JSON, and XML reads don’t add directory-only partition columns. See
  [Partitioned data](#partitioned-data).

When you omit `recursiveFileLookup`, Snowpark Connect for Spark lists only direct children of the read path (depth-0), matching
Apache Spark 3.5. Earlier versions, starting with 1.29.0, listed files recursively by default.

If your workloads read nested data under a directory root that is not Hive-partitioned, set the option to `true`:

Copy code

```
df = spark.read.option("recursiveFileLookup", "true").csv("@my_stage/sales/")
```

For more details about the default change, see
[Directory listing (recursiveFileLookup)](/developer-guide/snowpark-connect/snowpark-connect-compatibility#label-snowpark-connect-compatibility-directory-listing)
in the compatibility guide.

## Format-specific options

CSV, JSON, XML, and external-stage Parquet options that you set through `.option()` are applied with Apache Spark
semantics. Text options and internal-stage Parquet read options are translated into Snowflake
[file format options](/sql-reference/sql/create-file-format) before Snowpark Connect for Spark executes the read or write operation.
For the options for each format, see the format’s page:

- [Read and write CSV files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-csv)
- [Read and write JSON files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-json)
- [Read XML files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-xml)
- [Read and write Parquet files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-parquet)
- [Read and write text files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io-text)

### Snowpark Connect read options

These options are specific to Snowpark Connect for Spark and aren’t part of open-source Spark. They apply across CSV, JSON, Parquet, and
XML `DataFrameReader` reads. See [Using `input_file_name()` on file reads](#using-input_file_name-on-file-reads) for usage
details.

| Spark option | Default | Notes |
| --- | --- | --- |
| `snowpark.populateFileMetadata` | `false` | Set to `true` to enable `input_file_name()` on CSV, JSON, Parquet, and XML reads. |

Expand

Show lessSee more

## Date and timestamp formats

For CSV and JSON reads and writes, set `dateFormat` and `timestampFormat` to Java datetime patterns, as in Apache Spark.
Snowflake format tokens such as `DD/MM/YYYY` aren’t supported: they raise an error for CSV `dateFormat`, for JSON
`dateFormat` with an explicit `DATE` schema, for writes, and for `timestampFormat` during schema inference; with an
explicit `TimestampType` schema, Snowflake `timestampFormat` tokens such as `DD/MM/YYYY HH24:MI:SS` return null without
an error on both CSV and JSON reads.

The following table shows common patterns and their output for the timestamp `2025-01-09 15:04:05.123456` in the
`America/Los_Angeles` time zone:

| Pattern | Meaning | Output |
| --- | --- | --- |
| `yyyy` | Four-digit year | `2025` |
| `yy` | Two-digit year | `25` |
| `MM` | Zero-padded month | `01` |
| `MMM` | Abbreviated month name | `Jan` |
| `dd` | Zero-padded day of month | `09` |
| `d` | Day of month, not padded | `9` |
| `EEEE` | Full day name (writes only; reads that use `EEEE` raise an error) | `Thursday` |
| `HH` | 24-hour clock (00-23) | `15` |
| `hh` | 12-hour clock (01-12) | `03` |
| `h` | 12-hour clock, not padded | `3` |
| `mm` | Minutes | `04` |
| `ss` | Seconds | `05` |
| `SSS` | Fractional seconds (milliseconds) | `123` |
| `SSSSSS` | Fractional seconds (microseconds) | `123456` |
| `a` | AM/PM marker | `PM` |
| `Z` | Time zone offset without a colon | `-0800` |
| `XXX` / `xxx` | Time zone offset with a colon | `-08:00` |

Expand

Show lessSee more

When you don’t set `timestampFormat`, CSV and JSON writes use Spark’s default, `yyyy-MM-dd'T'HH:mm:ss.SSSXXX` (for
example, `2025-01-09T15:04:05.123-08:00`).

## Partitioned data

Snowpark Connect for Spark supports Hive-style `col=value/` directory layouts for Parquet reads and writes, and for CSV and JSON
writes.

Note

CSV, JSON, and XML reads don’t support Hive-style partition discovery: files under `col=value/` directories are read,
but partition columns aren’t added from directory names. Because Snowpark Connect for Spark writes partition columns only in the
directory names (matching Apache Spark), reading back partitioned CSV or JSON files written by Snowpark Connect for Spark omits the
partition columns unless you derive them from `input_file_name()`. See
[Deriving partition columns from file paths](#label-snowpark-connect-file-io-partition-workaround).

### Writing partitioned data

Use the standard `partitionBy(...)` API. As in Apache Spark, Snowpark Connect for Spark produces a `col=value/` directory tree and
excludes the partition columns from the written data files themselves (unless the write falls back to the previous file
writer):

PythonJavaScala

Copy code

```
df.write.partitionBy("year", "month").parquet("@my_stage/out/partitioned/")
```

Copy code

```
df.write().partitionBy("year", "month").parquet("@my_stage/out/partitioned/");
```

Copy code

```
df.write.partitionBy("year", "month").parquet("@my_stage/out/partitioned/")
```

`null` and empty string (`""`) values in a partition column are written under the `__HIVE_DEFAULT_PARTITION__` directory
segment.

### Reading partitioned data

For Parquet, point the reader at the partitioned root directory and Snowpark Connect for Spark discovers partition columns from the
`col=value/` directory names automatically (unless `recursiveFileLookup` is set to `true`):

PythonJavaScala

Copy code

```
df = spark.read.parquet("@my_stage/out/partitioned/")
df.printSchema()

# Read a specific partition directly by path (returns only data columns inside the file)
jan = spark.read.parquet("@my_stage/out/partitioned/year=2025/month=1/")

# Read all partitions and filter on a partition column
all_rows = spark.read.parquet("@my_stage/out/partitioned/")
recent = all_rows.filter(all_rows["year"] == 2025)
recent.show()
```

Copy code

```
Dataset<Row> df = spark.read().parquet("@my_stage/out/partitioned/");
df.printSchema();

// Read a specific partition directly by path (returns only data columns inside the file)
Dataset<Row> jan = spark.read().parquet("@my_stage/out/partitioned/year=2025/month=1/");

// Read all partitions and filter on a partition column
Dataset<Row> all = spark.read().parquet("@my_stage/out/partitioned/");
Dataset<Row> recent = all.filter(col("year").equalTo(2025));
recent.show();
```

Copy code

```
val df = spark.read.parquet("@my_stage/out/partitioned/")
df.printSchema()

// Read a specific partition directly by path (returns only data columns inside the file)
val jan = spark.read.parquet("@my_stage/out/partitioned/year=2025/month=1/")

// Read all partitions and filter on a partition column
val all = spark.read.parquet("@my_stage/out/partitioned/")
val recent = all.filter($"year" === 2025)
recent.show()
```

For Parquet reads, `basePath` isn’t honored when you read a partition subdirectory directly, and reading a leaf
partition directory returns only the columns stored inside the data files.

#### Deriving partition columns from file paths

For partitioned CSV, JSON, and XML data whose partition values exist only in `col=value/` directory names, enable file
metadata and extract the values from `input_file_name()`:

Copy code

```
from pyspark.sql.functions import input_file_name, regexp_extract

df = (
    spark.read
    .option("header", "true")
    .option("snowpark.populateFileMetadata", "true")
    .csv("@my_stage/sales/")
    .withColumn("year", regexp_extract(input_file_name(), r"year=(\d+)", 1).cast("int"))
)
```

Important

Filters on partition columns don’t reduce the number of files read. Snowpark Connect for Spark reads all files in
the directory subtree and applies filters after loading.

### Dynamic partition overwrite

When writing partitioned data to a stage, you can overwrite only the partitions that appear in the current
DataFrame instead of deleting all existing data. Set the `spark.sql.sources.partitionOverwriteMode` session
configuration to `dynamic`:

PythonJavaScala

Copy code

```
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")

df.write.mode("overwrite") \
    .partitionBy("year", "month") \
    .parquet("@my_stage/out/partitioned/")
```

Copy code

```
spark.conf().set("spark.sql.sources.partitionOverwriteMode", "dynamic");

df.write().mode("overwrite")
    .partitionBy("year", "month")
    .parquet("@my_stage/out/partitioned/");
```

Copy code

```
spark.conf.set("spark.sql.sources.partitionOverwriteMode", "dynamic")

df.write.mode("overwrite")
  .partitionBy("year", "month")
  .parquet("@my_stage/out/partitioned/")
```

This removes only the partition subdirectories that match the DataFrame. See
[Snowpark Connect for Spark properties](/developer-guide/snowpark-connect/snowpark-connect-parameters) for more on this configuration property.

Note

The `.option("overwrite-mode", "dynamic")` writer option is supported only for
Iceberg table writes. For stage-based file writes, use the session configuration shown in the previous example.

## Differences from Apache Spark

The following file I/O differences apply across formats compared with Apache Spark 3.5. For format-specific differences,
see [CSV](/developer-guide/snowpark-connect/snowpark-connect-file-io-csv#label-snowpark-connect-spark-differences-csv),
[JSON](/developer-guide/snowpark-connect/snowpark-connect-file-io-json#label-snowpark-connect-spark-differences-json),
[XML](/developer-guide/snowpark-connect/snowpark-connect-file-io-xml#label-snowpark-connect-spark-differences-xml), and
[Parquet](/developer-guide/snowpark-connect/snowpark-connect-file-io-parquet#label-snowpark-connect-spark-differences-parquet).
For differences that aren’t specific to file I/O, see
[Snowpark Connect for Spark known differences from Apache Spark](/developer-guide/snowpark-connect/snowpark-connect-limitations).

- **No `_SUCCESS` marker**: File writes don’t create a `_SUCCESS` marker file.
- **`bucketBy` and `sortBy` are ignored**: For table writes, no error is raised and the table is written without
  bucketing or sorting. For file writes, Snowpark Connect for Spark falls back to the previous file writer and writes unbucketed,
  unsorted files (Apache Spark rejects `bucketBy` and `sortBy` on file writes).
- **Repeated input paths are read once**: Passing the same path multiple times in a read (for example, `[A, A]`) reads
  that directory once instead of duplicating its rows.
- **No Structured Streaming file sources**: `readStream` and `writeStream` with file sources aren’t supported.
