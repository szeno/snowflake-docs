# Read XML files with Snowpark Connect for Spark

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

In Snowpark Connect for Spark 1.51.0 and later, XML reads apply `.option()` settings with Apache Spark semantics. XML writes aren’t
supported. Read XML with `.format("xml")`, and set `rowTag` to the element that wraps each row. For behavior that
applies to every format, such as paths, save modes, compression, and partitioned data, see
[Read and write files with Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io).

## Examples

PythonJavaScala

Copy code

```
# Infer the schema
df = spark.read.format("xml").option("rowTag", "record").load("@my_stage/exports/")

# Provide an explicit schema
df = spark.read.format("xml").option("rowTag", "record").schema(schema).load("@my_stage/exports/")
```

Copy code

```
Dataset<Row> df = spark.read().format("xml").option("rowTag", "record").load("@my_stage/exports/");

Dataset<Row> typed = spark.read().format("xml")
    .option("rowTag", "record")
    .schema(mySchema)
    .load("@my_stage/exports/");
```

Copy code

```
val df = spark.read.format("xml").option("rowTag", "record").load("@my_stage/exports/")

val typed = spark.read.format("xml")
  .option("rowTag", "record")
  .schema(mySchema)
  .load("@my_stage/exports/")
```

## XML options

Reader options that Snowpark Connect for Spark doesn’t recognize are ignored without a warning. XML reads support compressed files such as `.xml.gz`.

XML supports schema inference. If no schema is provided, Snowpark Connect for Spark infers the schema from the data by reading
the files and merging field types across all input. XML options are applied with Apache Spark semantics.

| Spark option | Notes |
| --- | --- |
| `rowTag` | Specifies the XML element that maps to a DataFrame row. Defaults to `ROW` if not set. If `rowTag` doesn’t match an element in your data, the read returns no rows. |
| `inferSchema` | Default `true`. When a user schema is provided, Snowpark Connect for Spark forces `inferSchema=false` to keep the read single-pass. |
| `samplingRatio` | Default `1.0`. Fraction of rows to sample when inferring the schema. |
| `mode` | Default `PERMISSIVE`. Controls error handling: `PERMISSIVE`, `DROPMALFORMED`, or `FAILFAST`. Values that can’t be converted to the specified schema type, and rows that fail `rowValidationXSDPath` validation, are handled according to the mode, as in Apache Spark. |
| `columnNameOfCorruptRecord` | Default `_corrupt_record`. Column name used to store malformed rows in `PERMISSIVE` mode. |
| `attributePrefix` | Default `_`. Prefix added to XML attribute names in the DataFrame schema. Can’t equal `valueTag`. |
| `valueTag` | Default `_VALUE`. Tag name for the text content of mixed-content elements. Can’t be empty. |
| `encoding` | Default `UTF-8`. |
| `excludeAttribute` | Default `false`. When `true`, attributes aren’t included in the DataFrame. |
| `ignoreSurroundingSpaces` | Default `false`. When `true`, whitespace around values is trimmed. |
| `ignoreNamespace` | Default `false`. When `true`, namespace prefixes are removed from element names. For namespace-prefixed row tags, set `rowTag` to the prefixed name (for example, `p:item`). |
| `nullValue` | String value to interpret as null. There’s no default, so empty elements are read as empty strings. Set `nullValue` to `""` to read them as null. |
| `pathGlobFilter` | Filters which files to read, using a glob pattern such as `*.xml`. Regular expressions aren’t supported. |
| `recursiveFileLookup` | Controls whether reads descend into nested subdirectories. Defaults to depth-0 listing, matching Apache Spark. See [Directory listing](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-recursive-file-lookup). |
| `rowValidationXSDPath` | Path to an XSD file on a stage (for example, `@my_stage/schema.xsd`) to validate each XML row against. Local XSD files are automatically uploaded to the stage. Rows that fail validation are handled according to the `mode` setting. |

Expand

Show lessSee more

## Read a large XML file in parallel

Snowpark Connect for Spark can split a single large XML file into chunks and read them in parallel. Parallel reads are enabled by
default:

PythonJavaScala

Copy code

```
df = spark.read.format("xml") \
    .option("rowTag", "record") \
    .load("@my_stage/large_export.xml")
```

Copy code

```
Dataset<Row> df = spark.read().format("xml")
    .option("rowTag", "record")
    .load("@my_stage/large_export.xml");
```

Copy code

```
val df = spark.read.format("xml")
  .option("rowTag", "record")
  .load("@my_stage/large_export.xml")
```

## Differences from Apache Spark

- **Hive-style partition discovery isn’t supported**: Files under `key=value/` directories are read, but partition
  columns aren’t added from directory names. See
  [Deriving partition columns from file paths](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-partition-workaround).
- **Fields declared `NOT NULL` are relaxed**: With an explicit schema, a non-nullable field that receives an unparseable
  value is returned as null and reported as nullable, where `spark-xml` fails the read. Use `FAILFAST` mode or explicit
  checks for strict validation.

For cross-format differences, see
[Differences from Apache Spark](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-spark-differences).
