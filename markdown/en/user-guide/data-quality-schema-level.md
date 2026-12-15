# Monitor the data quality of a schema

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

When a data metric function (DMF) is associated with a table or view, the DMF runs at regular intervals and returns a value that provides
insights into data quality.

To add freshness and volume anomaly detection to a schema you own in Snowsight, use
[Quick setup](/user-guide/data-quality-centralized-dashboard#label-dq-dashboard-monitored-schemas).

In SQL, you can use a single statement to associate the same DMF with supported objects in a schema.
Session temporary tables are not associated after the behavior change described in
[Schema-level data metric functions skip session temporary tables](/release-notes/bcr-bundles/un-bundled/bcr-snow-4184064). You can associate the following system DMFs at the schema level:

- [ROW\_COUNT](/sql-reference/functions/dmf_row_count) — Use to return information about the volume of data in objects within the
  schema.
- [FRESHNESS](/sql-reference/functions/dmf_freshness) — Use to return information about the frequency with which objects in the
  schema are being updated.
- [TABLE\_SIZE\_BYTES](/sql-reference/functions/dmf_table_size_bytes) — Use to return the logical size, in bytes, of tables within
  the schema. This DMF applies only to tables and doesn’t support anomaly detection.

When you associate ROW\_COUNT or FRESHNESS at the schema level, you can specify that you want Snowflake to determine whether
[anomalies](/user-guide/data-quality-anomaly) exist in the volume or freshness of a table or view over time.

The following example shows how to enable anomaly detection for the association between the ROW\_COUNT DMF and every object in the
`my_schema` schema:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    ANOMALY_DETECTION = TRUE;
```

Snowflake trains the anomaly detection algorithm and then automatically starts identifying anomalies in the volume of tables and views in
the `my_schema` schema.

## Add a DMF to a schema

When you associate a DMF with a schema, Snowflake creates associations for the supported objects in the schema.
Snowflake does not associate the DMF with session temporary tables. Transient tables are associated unless you exclude them
with `EXCLUDE_TABLE_TYPES`. `'TRANSIENT'` matches the table type that [SHOW TABLES](/sql-reference/sql/show-tables)
reports as `kind`, not only tables created with the `TRANSIENT` keyword.

### Syntax

Use the following syntax to add a DMF to a schema.

Copy code

```
ALTER SCHEMA <name>
  ADD DATA METRIC FUNCTION { SNOWFLAKE.CORE.ROW_COUNT | SNOWFLAKE.CORE.FRESHNESS } ON ()
    [ ANOMALY_DETECTION = { TRUE | FALSE } ]
    [ EXCLUDE_TABLE_TYPES = ( '<object_type>' [ , '<object_type>' ... ] ) ]
```

For `TABLE_SIZE_BYTES`, use this syntax:

Copy code

```
ALTER SCHEMA <name>
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.TABLE_SIZE_BYTES ON ()
    [ EXCLUDE_TABLE_TYPES = ( '<object_type>' [ , '<object_type>' ... ] ) ]
```

#### Arguments

`{ SNOWFLAKE.CORE.ROW_COUNT | SNOWFLAKE.CORE.FRESHNESS } ON ()`
:   Associates the selected system DMF with supported objects within the schema. Possible values are
    [SNOWFLAKE.CORE.ROW\_COUNT](/sql-reference/functions/dmf_row_count) and
    [SNOWFLAKE.CORE.FRESHNESS](/sql-reference/functions/dmf_freshness).

`SNOWFLAKE.CORE.TABLE_SIZE_BYTES ON ()`
:   Associates [TABLE\_SIZE\_BYTES](/sql-reference/functions/dmf_table_size_bytes) with tables in the schema. This DMF doesn’t support
    anomaly detection.

`ANOMALY_DETECTION = { TRUE | FALSE }`
:   If TRUE, Snowflake uses an algorithm to detect anomalies in the values returned by the DMF. Snowflake detects anomalies in each object,
    not for the entire schema.

    Default: FALSE

`EXCLUDE_TABLE_TYPES = ( 'object_type', 'object_type' ... )`
:   Excludes all objects of the specified type; Snowflake doesn’t create associations between the DMF and those objects.

    Object types:

    - `'DYNAMIC_TABLE'`
    - `'EVENT_TABLE'`
    - `'EXTERNAL_TABLE'`
    - `'ICEBERG_TABLE'`
    - `'MATERIALIZED_VIEW'`
    - `'TABLE'`
    - `'VIEW'`

    Table permanence (these objects still have domain `TABLE`):

    - `'TRANSIENT'` — tables whose type is `TRANSIENT`. That includes `CREATE TRANSIENT TABLE` and tables created in a
      [transient schema or database](/user-guide/tables-temp-transient) (those tables are transient even if you omit the
      `TRANSIENT` keyword). Session temporary tables are not treated as `'TRANSIENT'`.

    Snowflake never associates a schema-level DMF with session temporary tables (`CREATE TEMPORARY TABLE`). You don’t need to list
    `'TEMPORARY'` in `EXCLUDE_TABLE_TYPES`. For the behavior change that introduced this skip, see
    [Schema-level data metric functions skip session temporary tables](/release-notes/bcr-bundles/un-bundled/bcr-snow-4184064).

    `'TABLE'` excludes all tables of domain TABLE, including transient tables. To skip only transient tables and keep monitoring
    permanent tables, specify `'TRANSIENT'`, not `'TABLE'`.

    Permanent staging tables that are neither temporary nor transient can’t be excluded by type. Put them in a different schema, or
    [override the DMF association at the object level](#label-dmf-bulk-override).

    To exclude a specific object, not all objects of a certain type, you can
    [override the DMF association at the object level](#label-dmf-bulk-override).

### Examples

Associate the FRESHNESS DMF with all objects in a schema:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.FRESHNESS ON ();
```

Associate TABLE\_SIZE\_BYTES with all tables in a schema:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.TABLE_SIZE_BYTES ON ();
```

Associate the ROW\_COUNT DMF with all objects in a schema and enable anomaly detection for those associations:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    ANOMALY_DETECTION = TRUE;
```

Associate the ROW\_COUNT DMF with tables within a schema, but don’t associate it with views and materialized views:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    EXCLUDE_TABLE_TYPES=('VIEW', 'MATERIALIZED_VIEW');
```

Associate the ROW\_COUNT DMF with objects in a schema, but don’t associate it with transient tables:

Copy code

```
ALTER SCHEMA my_schema
  ADD DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    EXCLUDE_TABLE_TYPES = ('TRANSIENT');
```

## Overriding settings at the object level

When you add a DMF at the schema level, Snowflake creates an object-level association between every object in the schema and the DMF. You
can override this association at the object level if you want to change how the DMF runs on the object.

Suppose that you enabled anomaly detection when you added the ROW\_COUNT DMF to `my_schema`. If you don’t want Snowflake to detect
anomalies in the table `my_schema.employees`, then run the following command:

Copy code

```
ALTER TABLE employees
  MODIFY DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    SET ANOMALY_DETECTION = FALSE;
```

You can also remove the association from a specific object if you want to stop running the DMF. For example, if you wanted to stop the
ROW\_COUNT DMF from running on the `my_schema.employees` table, run the following command:

Copy code

```
ALTER TABLE employees
  DROP DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ();
```

You can also override the schema-level schedule to change how often a DMF runs for a particular object. For information about setting the
schedule at the object level, see [Adjust the schedule for DMFs](/user-guide/data-quality-working#label-data-quality-schedule).

## Adjusting the run schedule

By default, the data metric schedule for a schema is 60 minutes; the DMF runs on each object in the schema every hour. You can change this
default at the schema level or you can override it at the object level.

Use the following command to control how often DMFs run on objects in a schema:

Copy code

```
ALTER SCHEMA <name> SET DATA_METRIC_SCHEDULE = '<schedule>';
```

The possible values for `schedule` are the same at the schema level as they are at the object level. To view the possible values,
see [ALTER TABLE … SET DATA\_METRIC\_SCHEDULE](/sql-reference/sql/alter-table#label-alter-table-data-metric-function-action).

The schedule you set at the schema level controls how often the DMF runs on every object unless you override it for specific tables or
views. For information about setting the schedule at the object level, see [Adjust the schedule for DMFs](/user-guide/data-quality-working#label-data-quality-schedule).

## Suspending DMFs

The syntax for suspending and resuming a DMF associated at the schema level is the same as the syntax for table-level associations. For
example, to suspend the ROW\_COUNT DMF that is associated with schema `my_schema`, run the following command:

Copy code

```
ALTER SCHEMA my_schema
  MODIFY DATA METRIC FUNCTION SNOWFLAKE.CORE.ROW_COUNT ON ()
    SUSPEND;
```

## Determining which associations were set at the schema level

You can use the following view and function to determine which objects are associated with a DMF:

- [DATA\_METRIC\_FUNCTION\_REFERENCES](/sql-reference/account-usage/data_metric_function_references) view in the ACCOUNT\_USAGE schema.
- [DATA\_METRIC\_FUNCTION\_REFERENCES](/sql-reference/functions/data_metric_function_references) table function.

The view and the output of the function contain a column `level`, which has the following possible values:

- `TABLE` — Someone associated the DMF with the object directly.
- `SCHEMA` — Someone added the DMF to the schema, which created the association between the object and the DMF.

## Tracking schema-level associations

You can call the [DATA\_METRIC\_FUNCTION\_REFERENCES](/sql-reference/functions/data_metric_function_references) function to determine which DMFs were added to a
schema. For example, to see which DMFs were added to the `db1.my_schema` schema, run the following command:

Copy code

```
SELECT *
  FROM TABLE(
    INFORMATION_SCHEMA.DATA_METRIC_FUNCTION_REFERENCES(
      REF_ENTITY_NAME => 'db1.my_schema',
      REF_ENTITY_DOMAIN => 'schema'
    )
  );
```

## Access control requirements

To add a DMF to a schema, you must have the following access control privileges and roles:

- OWNERSHIP on the schema.
- `MANAGE DATA QUALITY` on the schema, its database, or the account. The schema owner satisfies this privilege for the schema. Snowflake doesn’t record a separate grant for the owner. See [Data quality: MANAGE DATA QUALITY implied by database and schema ownership](/release-notes/bcr-bundles/un-bundled/bcr-2472).
- `EXECUTE DATA METRIC FUNCTION` on the account. Snowflake grants this privilege to `SNOWFLAKE.PUBLIC`, so account roles inherit it unless an administrator opts out of or revokes the grant. See [Data quality: EXECUTE DATA METRIC FUNCTION granted to SNOWFLAKE.PUBLIC by default](/release-notes/bcr-bundles/un-bundled/bcr-2471).
- SNOWFLAKE.DATA\_METRIC\_USER database role.

To successfully run the DMF on an object in the schema, the object owner must have the same privileges that are needed to associate the DMF
with the object. For a list of these privileges, see [Access control requirements](/user-guide/data-quality-access-control#label-data-quality-access-control-common-tasks).

When you add or resume a schema-level DMF association, both the current role and the schema owner role must have `EXECUTE DATA METRIC FUNCTION` on the account. The schema owner must retain this privilege for background evaluation, in addition to satisfying `MANAGE DATA QUALITY`. Schema ownership doesn’t replace the `EXECUTE DATA METRIC FUNCTION` requirement.

If an administrator opted out of or revoked the default grant, ensure that both roles have an effective `EXECUTE DATA METRIC FUNCTION` grant. Snowflake skips new tables when materializing schema-level associations if the schema owner lacks the required privileges.

## Considerations and limitations

- The FRESHNESS DMF requires a column argument for views and external tables. As a result, if you add the FRESHNESS DMF to a schema,
  Snowflake skips views and external tables when associating the DMF with objects in the schema.
- You can’t set a trigger-based schedule at the schema level.
- Snowflake does not associate schema-level DMFs with session temporary tables. For details, see
  [Schema-level data metric functions skip session temporary tables](/release-notes/bcr-bundles/un-bundled/bcr-snow-4184064).
