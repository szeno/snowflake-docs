# Custom data metric functions

[Enterprise Edition Feature](/user-guide/intro-editions)

Data Quality Monitoring requires Enterprise Edition. To inquire about upgrading, please contact
[Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

If there isn’t a [system data quality metric function (DMF)](/user-guide/data-quality-system-dmfs) that can perform your data quality
checks, then you can use the [CREATE DATA METRIC FUNCTION](/sql-reference/sql/create-data-metric-function) command to create your own DMF.

## Create a custom DMF

The following examples demonstrate how to use the [CREATE DATA METRIC FUNCTION](/sql-reference/sql/create-data-metric-function) command to create a custom DMF.

To use the scheduled evaluation time in the body of a custom DMF, for example to define a custom freshness metric, call
[DATA\_METRIC\_SCHEDULED\_TIME](/sql-reference/functions/dmf_data_metric_schedule_time). The body of a DMF must be
deterministic, so it can’t call functions such as CURRENT\_TIMESTAMP, CURRENT\_DATE, or SYSDATE. If it does, the
[CREATE DATA METRIC FUNCTION](/sql-reference/sql/create-data-metric-function) command fails with an error such as
`Data metric function body cannot refer to the non-deterministic function 'CURRENT_TIMESTAMP'`. For an example, see
[Example: Measuring data freshness against the scheduled evaluation time](/user-guide/data-quality-custom-dmfs#label-data-quality-create-dmf-example-freshness).

Example: User-defined DMF with single table argument

> Create a DMF that calls the [COUNT](/sql-reference/functions/count) function to return the total number of rows that
> have positive numbers in three columns of the table:
>
> Copy code
>
> ```
> CREATE OR REPLACE DATA METRIC FUNCTION governance.dmfs.count_positive_numbers(
>   arg_t TABLE(
>     arg_c1 NUMBER,
>     arg_c2 NUMBER,
>     arg_c3 NUMBER
>   )
> )
> RETURNS NUMBER
> AS
> $$
>   SELECT
>     COUNT(*)
>   FROM arg_t
>   WHERE
>     arg_c1>0
>     AND arg_c2>0
>     AND arg_c3>0
> $$;
> ```

Example: Using multiple table arguments to perform referential checks
:   A user-defined DMF can have more than one argument that accepts a table. When you add the DMF to a table, that table is used as the first
    argument. If there is an additional argument that accepts a table, you must also specify the fully qualified name of the second table. This
    capability simplifies referential integrity, matching and comparison, or conditional checking across different datasets.

    Suppose you want to validate referential integrity as defined by a primary key/foreign key relationship. In this case, you can create a
    DMF to validate that all records in a source table have corresponding records in the referenced table. The following user-defined DMF
    returns the number of records where the value of a column in one table does not have a corresponding value in the column of another table:

    Copy code

    ```
    CREATE OR REPLACE DATA METRIC FUNCTION governance.dmfs.referential_check(
      arg_t1 TABLE (arg_c1 INT), arg_t2 TABLE (arg_c2 INT))
    RETURNS NUMBER AS
     'SELECT COUNT(*) FROM arg_t1
      WHERE arg_c1 NOT IN (SELECT arg_c2 FROM arg_t2)';
    ```

    Now suppose you want to check whether every order, as identified by its `sp_id`, in the `salesorders` table maps back to an `sp_id`
    in the `salespeople` table. You can add the DMF to the `salesorders` table while specifying the `salespeople` table as the other
    table argument.

    Copy code

    ```
    ALTER TABLE salesorders
      ADD DATA METRIC FUNCTION governance.dmfs.referential_check
        ON (sp_id, TABLE (my_db.sch1.salespeople(sp_id)));
    ```

    The output returns the number of rows in the `salesorders` table that have a value in the `sp_id` column that doesn’t appear in the
    `sp_id` column of the `salespeople` table. A value greater than 0 indicates that there are `sp_id` values in `salesorders` that
    don’t map to records in `salespeople`.

Example: Measuring data freshness against the scheduled evaluation time
:   A custom freshness DMF compares the most recent timestamp in a column with the time that the DMF is scheduled to run.
    Use [DATA\_METRIC\_SCHEDULED\_TIME](/sql-reference/functions/dmf_data_metric_schedule_time) for the scheduled time.
    If the DMF runs later than its scheduled time, the result is still measured from the scheduled time.

    The following DMF returns the number of seconds between the most recent value in a TIMESTAMP\_LTZ column and the
    scheduled evaluation time:

    Copy code

    ```
    CREATE OR REPLACE DATA METRIC FUNCTION governance.dmfs.freshness_seconds(
      ARG_T TABLE (ARG_C TIMESTAMP_LTZ))
    RETURNS NUMBER AS
     'SELECT TIMESTAMPDIFF(
        second,
        MAX(ARG_C),
        SNOWFLAKE.CORE.DATA_METRIC_SCHEDULED_TIME())
      FROM ARG_T';
    ```

    Associate the DMF with the `last_updated` column of the `orders` table:

    Copy code

    ```
    ALTER TABLE orders
      ADD DATA METRIC FUNCTION governance.dmfs.freshness_seconds
        ON (last_updated);
    ```

    For a TIMESTAMP\_NTZ column, see the example in
    [DATA\_METRIC\_SCHEDULED\_TIME](/sql-reference/functions/dmf_data_metric_schedule_time).

## Test a custom DMF

You can execute a custom DMF manually in order to test it before associating it with one or more tables. For more information, see
[Call a DMF manually](/user-guide/data-quality-working#label-data-quality-call).

## Secure the custom DMF

You can use the ALTER FUNCTION command to make a DMF secure. For more information about what it means for a function to be secure, see
[Protecting Sensitive Information with Secure UDFs and Stored Procedures](/developer-guide/secure-udf-procedure).

Copy code

```
ALTER FUNCTION governance.dmfs.count_positive_numbers(
 TABLE(
   NUMBER,
   NUMBER,
   NUMBER
))
SET SECURE;
```

## View the properties of a DMF

Describe the DMF to view its properties:

Copy code

```
DESC FUNCTION governance.dmfs.count_positive_numbers(
  TABLE(
    NUMBER, NUMBER, NUMBER
  )
);
```

```
+-----------+---------------------------------------------------------------------+
| property  | value                                                               |
+-----------+---------------------------------------------------------------------+
| signature | (ARG_T TABLE(ARG_C1 NUMBER, ARG_C2 NUMBER, ARG_C3 NUMBER))          |
| returns   | NUMBER(38,0)                                                        |
| language  | SQL                                                                 |
| body      | SELECT COUNT(*) FROM arg_t WHERE arg_c1>0 AND arg_c2>0 AND arg_c3>0 |
+-----------+---------------------------------------------------------------------+
```

## Set a tag on a custom DMF

Use the [ALTER FUNCTION](/sql-reference/sql/alter-function) command to set a tag on a DMF:

Copy code

```
ALTER FUNCTION governance.dmfs.count_positive_numbers(
  TABLE(NUMBER, NUMBER, NUMBER))
  SET TAG governance.tags.quality = 'counts';
```

## Drop a custom DMF

You can use the [DROP FUNCTION](/sql-reference/sql/drop-function) command to remove a custom data metric function from the system.

Note

You cannot drop a custom DMF from the system while it is still associated with a table or view. Use the [DATA\_METRIC\_FUNCTION\_REFERENCES](/sql-reference/functions/data_metric_function_references) function to identify the tables and views that have a data metric function set on them.

For information about removing DMF associations from a table or view, see [Drop a DMF from an object](/user-guide/data-quality-working#label-dmf-drop-dmf-object).

Drop a custom DMF from the system:

Copy code

```
DROP FUNCTION governance.dmfs.count_positive_numbers(
  TABLE(
    NUMBER, NUMBER, NUMBER
  )
);
```
