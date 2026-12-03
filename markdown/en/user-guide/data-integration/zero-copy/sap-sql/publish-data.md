# Publish data from Snowflake to SAP® BDC Connect for Snowflake

Note

The [`manage-zerocopy-sapbdc`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-manage-zerocopy-sapbdc) skill manages the end-to-end lifecycle of the SAP and Snowflake Zero-Copy Integration and connector: creating connectors, consuming data products from SAP® BDC, publishing Snowflake data to SAP® BDC, analyzing shared data, and troubleshooting issues, all through a conversational, step-by-step workflow. This skill is bundled with Cortex Code (CoCo), and you can use it to automate the steps in this topic.

This topic describes how to publish Snowflake data back to SAP® BDC Connect for Snowflake by
creating a share, granting access to databases, schemas, and tables, and
associating the share with a Zero-Copy connector.

The connector must be in the `CONNECTED` state and have share back enabled
before you associate a share. See [Set up the SAP® BDC Connect for Snowflake Zero-Copy connector](/user-guide/data-integration/zero-copy/sap-sql/setup) for details.

## Enable share back

Before publishing data to SAP® BDC Connect for Snowflake, enable share back on the connector with
[ALTER ZEROCOPY CONNECTOR … SET](/sql-reference/sql/alter-zerocopy-connector):

Copy code

```
ALTER ZEROCOPY CONNECTOR IF EXISTS my_db.my_schema.my_sap_connector
  SET SHARE_BACK = TRUE;
```

The connector must be in the `CONNECTED` state. Setting `SHARE_BACK = FALSE` removes every share from the connector.

Note

The role used to create the share must have the `CREATE SHARE` privilege
on the account. For the full list of required privileges, see
[SAP® BDC Connect for Snowflake Zero-Copy connector: Security and privileges](/user-guide/data-integration/zero-copy/sap-sql/security).

## Grant access to Snowflake objects

To publish Snowflake data to SAP® BDC Connect for Snowflake, you first create a Snowflake share and
grant access to the databases, schemas, and tables you want to publish. For
more information about creating and managing shares, see
[CREATE SHARE](/sql-reference/sql/create-share).

Each table that you publish must meet the following requirements:

- It’s an Iceberg V3 or later table. Set `ICEBERG_VERSION = 3` when you create the table, or set
  `ICEBERG_VERSION_DEFAULT = 3` on the database or schema. For more information, see [ICEBERG\_VERSION](/sql-reference/parameters#label-iceberg-version) and
  [ICEBERG\_VERSION\_DEFAULT](/sql-reference/parameters#label-iceberg-version-default).
- It uses Snowflake as the Iceberg catalog
  ([Snowflake-managed Iceberg tables](/user-guide/tables-iceberg#label-tables-iceberg-snowflake-as-catalog)), with `CATALOG = 'SNOWFLAKE'`.
  For more information, see [CREATE ICEBERG TABLE (Snowflake as the Iceberg catalog)](/sql-reference/sql/create-iceberg-table-snowflake).
- It uses Snowflake storage (`EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'`). This is the default for Snowflake-managed
  Iceberg tables unless your account, database, or schema sets a different default external volume. For more
  information, see [Snowflake storage for Apache Iceberg™ tables](/user-guide/tables-iceberg-internal-storage).
- It uses copy-on-write (`ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'`). For more information, see
  [Use row-level deletes](/user-guide/tables-iceberg-manage#label-tables-iceberg-row-level-deletes).
- It uses the `COMPATIBLE` storage serialization policy (`STORAGE_SERIALIZATION_POLICY = 'COMPATIBLE'`), so that
  SAP® BDC Connect for Snowflake can read the published data. The storage serialization policy of a table is fixed when you create the
  table. For more information, see [STORAGE\_SERIALIZATION\_POLICY](/sql-reference/parameters#label-storage-serialization-policy).

The database and each shared schema must also use copy-on-write and the `COMPATIBLE` storage serialization policy.
Granting the database or a schema to the share fails otherwise. Snowflake recommends using a dedicated database for each
data product and setting these properties on the database, so that its schemas and tables inherit them.

A share that you associate with a connector can contain only `USAGE` on databases and schemas and `SELECT` on Iceberg
tables and dynamic Iceberg tables. Views, standard Snowflake tables, future grants, and grants on all objects in a
schema or database (`ON ALL ...`) aren’t supported. Sharing back tables of a catalog-linked database isn’t supported.

To create a database with the required settings, use [CREATE DATABASE](/sql-reference/sql/create-database). To
update an existing database, use [ALTER DATABASE](/sql-reference/sql/alter-database). Changing the storage
serialization policy of an existing database applies only to tables that you create afterwards:

Copy code

```
-- New database
CREATE DATABASE my_publish_db
  ICEBERG_VERSION_DEFAULT = 3
  CATALOG = 'SNOWFLAKE'
  ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'
  STORAGE_SERIALIZATION_POLICY = 'COMPATIBLE';

-- Existing database
ALTER DATABASE my_publish_db SET
  ICEBERG_VERSION_DEFAULT = 3
  CATALOG = 'SNOWFLAKE'
  ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'
  STORAGE_SERIALIZATION_POLICY = 'COMPATIBLE';
```

You can also specify the properties explicitly when you create each table:

Copy code

```
CREATE ICEBERG TABLE my_publish_db.my_schema.my_iceberg_table (
  id STRING PRIMARY KEY,
  name STRING,
  value NUMBER(38,0)
)
  ICEBERG_VERSION = 3
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'
  ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'
  STORAGE_SERIALIZATION_POLICY = 'COMPATIBLE';
```

Note

SAP® BDC Connect for Snowflake requires a key for each entity in the CSN document. Define a primary key on each Iceberg table that you publish, and mark the same columns as the key (`"key": true`) in the CSN document when you publish the data product. In the preceding example, `id` is the primary key.

You can also publish a dynamic Iceberg table. The other requirements are the
same as for the Iceberg tables described earlier. To create one, use
[CREATE DYNAMIC ICEBERG TABLE](/sql-reference/sql/create-dynamic-table#label-create-dt-iceberg-syntax),
then add the primary key with
[ALTER DYNAMIC TABLE](/sql-reference/sql/alter-dynamic-table):

Copy code

```
CREATE DYNAMIC ICEBERG TABLE my_publish_db.my_schema.my_dynamic_table
  TARGET_LAG = '20 minutes'
  WAREHOUSE = my_warehouse
  ICEBERG_VERSION = 3
  CATALOG = 'SNOWFLAKE'
  EXTERNAL_VOLUME = 'SNOWFLAKE_MANAGED'
  ICEBERG_MERGE_ON_READ_BEHAVIOR = 'DISABLED'
  STORAGE_SERIALIZATION_POLICY = 'COMPATIBLE'
  AS
    SELECT id, name, value
      FROM my_publish_db.my_schema.my_iceberg_table;

ALTER DYNAMIC TABLE my_publish_db.my_schema.my_dynamic_table
  ADD PRIMARY KEY (id);
```

Both Iceberg tables and dynamic Iceberg tables can be permanent or transient. To
create either one as a transient table, add `TRANSIENT` to the statement, as in
`CREATE TRANSIENT ICEBERG TABLE` or `CREATE TRANSIENT DYNAMIC ICEBERG TABLE`.
For the difference between the two table types, see
[Transient Tables](/user-guide/tables-temp-transient#label-table-type-transient).

To confirm that a table carries a primary key before you publish it, use
[SHOW PRIMARY KEYS](/sql-reference/sql/show-primary-keys). It returns one row for
each primary key column:

Copy code

```
SHOW PRIMARY KEYS IN TABLE my_publish_db.my_schema.my_iceberg_table;

SHOW PRIMARY KEYS IN TABLE my_publish_db.my_schema.my_dynamic_table;
```

### Create a share

To create a share, the role must have the `CREATE SHARE` privilege on the
account. For the full list of required privileges, see [SAP® BDC Connect for Snowflake Zero-Copy connector: Security and privileges](/user-guide/data-integration/zero-copy/sap-sql/security).

Create a share using [CREATE SHARE](/sql-reference/sql/create-share):

Copy code

```
CREATE SHARE IF NOT EXISTS my_share;
```

### Grant access to the share

Grant `USAGE` on the database:

Copy code

```
GRANT USAGE ON DATABASE my_publish_db TO SHARE my_share;
```

Grant `USAGE` on the schema:

Copy code

```
GRANT USAGE ON SCHEMA my_publish_db.my_schema TO SHARE my_share;
```

Grant `SELECT` on a specific table:

Copy code

```
GRANT SELECT ON TABLE my_publish_db.my_schema.my_iceberg_table TO SHARE my_share;
```

`GRANT SELECT ON TABLE` works for every supported table type. You can also use
`GRANT SELECT ON ICEBERG TABLE`, and for a dynamic Iceberg table,
`GRANT SELECT ON DYNAMIC TABLE`.

### Associate the share with the connector

After granting access, associate the share with the Zero-Copy connector by using
[ALTER ZEROCOPY CONNECTOR … ADD SHARE](/sql-reference/sql/alter-zerocopy-connector):

Copy code

```
ALTER ZEROCOPY CONNECTOR my_db.my_schema.my_sap_connector
  ADD SHARE my_share;
```

This requires the `USAGE` privilege on the connector and the `OWNERSHIP` privilege on the share, and share back must be
enabled. While a share is associated with a connector, adding consumer accounts to it, attaching it to a listing, and
dropping it aren’t supported.

To view the shares associated with a Zero-Copy connector, use
[DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector):

Copy code

```
DESC ZEROCOPY CONNECTOR my_db.my_schema.my_sap_connector;
```

## Revoke access

To disassociate a share from the Zero-Copy connector:

Copy code

```
ALTER ZEROCOPY CONNECTOR my_db.my_schema.my_sap_connector
  REMOVE SHARE my_share;
```

Note

Unpublishing a data product isn’t supported. Removing a share from a published data product, or turning off share
back, doesn’t unpublish it.

To revoke access to a previously granted object from the share:

Copy code

```
REVOKE USAGE ON DATABASE my_publish_db FROM SHARE my_share;

REVOKE USAGE ON SCHEMA my_publish_db.my_schema FROM SHARE my_share;

REVOKE SELECT ON TABLE my_publish_db.my_schema.my_iceberg_table FROM SHARE my_share;
```

## Publish a data product to SAP® BDC Connect for Snowflake

After granting access to Snowflake objects, publish the data product to SAP® BDC by calling
[SYSTEM$SAP\_PUBLISH\_DATA\_PRODUCT](/sql-reference/functions/system_sap_publish_data_product). This makes the data product discoverable and accessible
from the SAP® BDC side. The function requires the `OPERATE` privilege on the connector. The connector must have share
back enabled, the share must be associated with the connector, and at least one table must be granted to the share.

Copy code

```
SELECT SYSTEM$SAP_PUBLISH_DATA_PRODUCT(
  '<connector_name>',
  '<snowflake_share_name>',
  '<description_json>',
  '<csn_json>'
);
```

The arguments are the connector, the Snowflake share (which is also the name of the share on the SAP® BDC side), a
JSON object with the `title`, `shortDescription`, and `description` of the data product, and the SAP® Core Schema
Notation (CSN) document that describes the published tables. You provide the CSN; SAP® BDC validates it and returns an
error if it rejects it. For details, see [SYSTEM$SAP\_PUBLISH\_DATA\_PRODUCT](/sql-reference/functions/system_sap_publish_data_product).

The element types in the CSN must match the Iceberg types of the published columns. For example, a column declared as
`INT` or `INTEGER` is stored as Iceberg `int` (`cds.Integer`), `BIGINT` as `long` (`cds.Integer64`), and `NUMBER(p,s)`
as `decimal(p,s)` (`cds.Decimal` with the same precision and scale). For how Snowflake types map to Iceberg types, see
[Data types for Apache Iceberg™ tables](/user-guide/tables-iceberg-data-types).

Pass the JSON arguments as [dollar-quoted string constants](/sql-reference/data-types-text#label-dollar-quoted-string-constants)
so that quotes in descriptions don’t end the string. For example:

Copy code

```
SELECT SYSTEM$SAP_PUBLISH_DATA_PRODUCT(
  'my_db.my_schema.my_sap_connector',
  'my_share',
  $${
    "title": "Airline Data Product",
    "shortDescription": "Airline dimension data from Snowflake.",
    "description": "Contains airline identifiers and attributes published from Snowflake to SAP BDC."
  }$$,
  $${
    "csnInteropEffective": "1.0",
    "$version": "2.0",
    "i18n": {},
    "meta": {
      "creator": "Snowflake CSN Interop Generator - Minimal",
      "flavor": "inferred"
    },
    "definitions": {
      "MY_SCHEMA": { "kind": "context" },
      "MY_SCHEMA.MY_TABLE": {
        "kind": "entity",
        "elements": {
          "ID": {
            "type": "cds.String",
            "key": true,
            "notNull": true
          },
          "NAME": {
            "type": "cds.String"
          },
          "VALUE": {
            "type": "cds.Decimal",
            "precision": 38,
            "scale": 0
          }
        }
      }
    }
  }$$
);
```

An unquoted share name resolves in uppercase. If the function doesn’t find the connector or the share, check the case of
the names. For more information, see [Identifier requirements](/sql-reference/identifiers-syntax).

## After you publish

A successful result means that SAP® BDC accepted the request. SAP® BDC completes the publication in the background, so
check the result in SAP® Business Data Cloud. SAP® BDC connects to your Snowflake account to read the shared tables, so a
network policy that blocks it makes the publication fail.

Snowflake doesn’t send changes to the shared tables’ definitions to SAP® BDC, and SAP® BDC might reject a data product
whose tables changed after publication, for example a changed column type or nullability. If you change a published
table, update the CSN and call `SYSTEM$SAP_PUBLISH_DATA_PRODUCT` again with the same share. Calling the function again
also updates the title and descriptions of the data product.
