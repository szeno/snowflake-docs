# Read and write text files with Snowpark Connect for Spark

Text reads and writes work the same in Snowpark Connect for Spark 1.51.0 and later as in 1.50.0 and earlier. Text options are translated into
the corresponding Snowflake [file format options](/sql-reference/sql/create-file-format) before Snowpark Connect for Spark executes
the operation. For behavior that applies to every format, such as paths, save modes, compression, and partitioned data, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io).

## Examples

PythonJavaScala

Copy code

```
df = spark.read.text("@my_stage/logs/")
docs = spark.read.option("wholetext", "true").text("@my_stage/docs/")

df.select("value").write.text("@my_stage/out/text/")
```

Copy code

```
Dataset<Row> df = spark.read().text("@my_stage/logs/");
Dataset<Row> docs = spark.read().option("wholetext", "true").text("@my_stage/docs/");

df.select("value").write().text("@my_stage/out/text/");
```

Copy code

```
val df = spark.read.text("@my_stage/logs/")
val docs = spark.read.option("wholetext", "true").text("@my_stage/docs/")

df.select("value").write.text("@my_stage/out/text/")
```

## Text options

The table shows the Snowflake counterpart of each option. Options that don’t have a Snowflake equivalent are ignored, and Snowpark Connect for Spark logs a warning for each unsupported option.

Text I/O uses a CSV file format internally with `FIELD_DELIMITER = NONE`.

| Spark option | Snowflake file format option | Notes |
| --- | --- | --- |
| `lineSep` / `linesep` | `RECORD_DELIMITER` | Default `\n`. Controls the line separator for both reads and writes. |
| `wholetext` | `RECORD_DELIMITER = NONE` | When `true`, each file is read as a single row. |
| `compression` | `COMPRESSION` | Default `auto` for reads, `NONE` for writes. |
| `recursiveFileLookup` | (see [Directory listing](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-recursive-file-lookup)) | Controls whether reads descend into nested subdirectories. Supported in 1.29.0+. Defaults to depth-0 listing, matching Apache Spark. |

Expand

Show lessSee more

Text writes always set `ESCAPE_UNENCLOSED_FIELD = NONE` and `FILE_EXTENSION = txt`. The DataFrame must
contain exactly one string column.
