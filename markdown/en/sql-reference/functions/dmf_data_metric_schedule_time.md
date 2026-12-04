Categories:
:   [Data metric functions](/sql-reference/functions-data-metric)

# DATA\_METRIC\_SCHEDULED\_TIME (system data metric function)

[Enterprise Edition Feature](/user-guide/intro-editions)

Data Quality Monitoring requires Enterprise Edition. To inquire about upgrading, please contact
[Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Returns the timestamp for when a DMF is scheduled to run or the current timestamp if the function is called manually.

You can use this DMF to define custom metrics to measure the freshness of your data or to define incremental metrics in
conjunction with DMFs that already exist.

## Syntax

Copy code

```
SNOWFLAKE.CORE.DATA_METRIC_SCHEDULED_TIME()
```

## Arguments

None.

## Returns

The function returns a scalar value with a TIMESTAMP\_LTZ data type.

## Usage notes

Calling this function manually in a SELECT query returns the same value as the [CURRENT\_TIMESTAMP](/sql-reference/functions/current_timestamp) function.

You can call this function in the body of a custom DMF. You can’t call it in the FILTER clause of a DMF association.
For more information, see [Apply data quality checks to a subset of rows](/user-guide/data-quality-filter).

## Examples

### Create a custom freshness DMF

Create a custom data metric function to determine the data freshness on a table in the last hour:

> Copy code
>
> ```
> CREATE OR REPLACE DATA METRIC FUNCTION data_freshness_hour(
>   ARG_T TABLE (ARG_C TIMESTAMP_LTZ))
>   RETURNS NUMBER AS
>   'SELECT TIMEDIFF(
>      minute,
>      MAX(ARG_C),
>      SNOWFLAKE.CORE.DATA_METRIC_SCHEDULED_TIME())
>    FROM ARG_T';
> ```

Call the data metric function manually:

> Copy code
>
> ```
> SELECT data_freshness_hour(SELECT last_updated FROM hr.tables.empl_info) < 60;
> ```
>
> The statement returns `True` if there are updates to the table in the last hour (60 minutes).
>
> The statement returns `False` if there were no updates to the table in the last hour.

### Measure the freshness of a TIMESTAMP\_NTZ column

The [FRESHNESS](/sql-reference/functions/dmf_freshness) system DMF doesn’t support TIMESTAMP\_NTZ columns. To measure the
freshness of a TIMESTAMP\_NTZ column, create a custom DMF that converts the scheduled time to TIMESTAMP\_NTZ.

A TIMESTAMP\_NTZ value has no time zone, so convert the scheduled time to the time zone that your data represents. If you
convert to a different time zone, the result is off by the difference between the two time zones and can be negative.

The following example assumes that the values in the column represent UTC. It returns the number of seconds since the most
recent value in the column:

> Copy code
>
> ```
> CREATE OR REPLACE DATA METRIC FUNCTION data_freshness_ntz(
>   ARG_T TABLE (ARG_C TIMESTAMP_NTZ))
>   RETURNS NUMBER AS
>   'SELECT TIMESTAMPDIFF(
>      second,
>      MAX(ARG_C),
>      CONVERT_TIMEZONE(''UTC'', SNOWFLAKE.CORE.DATA_METRIC_SCHEDULED_TIME())::TIMESTAMP_NTZ)
>    FROM ARG_T';
> ```

Associate the data metric function with a table so that it runs on the table’s schedule. To set the schedule, see
[Adjust the schedule for DMFs](/user-guide/data-quality-working#label-data-quality-schedule).

> Copy code
>
> ```
> ALTER TABLE hr.tables.empl_info
>   ADD DATA METRIC FUNCTION data_freshness_ntz ON (last_updated);
> ```
