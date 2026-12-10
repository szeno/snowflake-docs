# Ingest dbt test results into Snowflake

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

With the [dbt connector](/user-guide/snowflake-horizon/connectors/dbt) for Snowflake Horizon Catalog, Snowflake
collects test results from your dbt project and displays them alongside data metric function (DMF) results in
Snowflake’s native [data quality monitoring](/user-guide/data-quality-intro). You can then see data quality across native
and dbt checks in one place.

After the dbt connector processes artifacts containing test results, Snowflake writes the results to the data quality
monitoring event table. The results then appear on the data quality monitoring dashboard in Snowsight and in the
data quality monitoring views.

## How it works

A dbt project defines [data tests](https://docs.getdbt.com/docs/build/data-tests), such as `not_null`, `unique`,
`accepted_values`, and custom tests. When your dbt project builds, it produces run artifacts that include the test
results. The dbt connector reads those artifacts and maps the results into the Snowflake data quality model, so you can
monitor dbt test outcomes next to native DMF results.

## Set up the dbt connector

To collect dbt test results, set up the dbt connector and attach it to your data source. For setup instructions and the
required privileges, see the [dbt connector](/user-guide/snowflake-horizon/connectors/dbt) guides. The artifacts must
include test results. For dbt Core, upload `run_results.json` and refresh the artifacts as described in the
[dbt Core guide](/user-guide/snowflake-horizon/connectors/dbt/dbt-core).

## View dbt test results

Snowflake stores ingested dbt test results in the data quality monitoring event table for your account, alongside native
DMF results. In the data quality monitoring views, rows from external sources such as dbt include the following columns:

- `EXTERNAL_DATA_QUALITY_CONTEXT`: A JSON object with additional context from the result. This column is `NULL` for
  native DMF results.
- `METRIC_PRODUCER`: The tool that produced the result.

### View results in Snowsight

dbt test outcomes appear on the data quality monitoring dashboard alongside native DMF results. For more information
about opening the dashboard and the roles required to view results, see
[Using the data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard).

### Query results with SQL

A dbt test produces a pass or fail outcome, so Snowflake records each dbt test result as an *assertion* in the
`SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_EXPECTATION_STATUS` view. Each assertion row has the following
characteristics:

- The `EXPECTATION_VIOLATED` column is `TRUE` when the test failed.
- Details such as the test name, the affected column, severity, and the expected and actual values are stored in the
  row’s columns and in `EXTERNAL_DATA_QUALITY_CONTEXT`.

To query dbt assertion results, run the following statement:

Copy code

```
SELECT
    measurement_time,
    table_name,
    metric_name,
    expectation_violated,
    metric_producer,
    external_data_quality_context
FROM SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_EXPECTATION_STATUS
WHERE external_data_quality_context IS NOT NULL
  AND metric_producer = 'dbt'
ORDER BY measurement_time DESC;
```

Numeric quality *metrics*, such as row counts and per-column null or distinct counts, are written to the
`SNOWFLAKE.LOCAL.DATA_QUALITY_MONITORING_RESULTS` view instead. Because dbt tests are reported as pass or fail
assertions, look for dbt test results in the `DATA_QUALITY_MONITORING_EXPECTATION_STATUS` view.

For a full description of these views and the `EXTERNAL_DATA_QUALITY_CONTEXT` fields, see
[View external data quality results](/user-guide/data-quality-external-ingestion#label-external-dq-view).

## Considerations

- Collection is asynchronous and isn’t triggered by a dbt build. Snowflake ingests dbt test results the next time it
  processes the connector’s artifacts, so results don’t appear immediately after a dbt build.
- Only dbt tests are ingested as data quality results. dbt output that isn’t a test, such as model-run statistics, isn’t
  ingested.

## Related information

- [dbt connector for Horizon Catalog](/user-guide/snowflake-horizon/connectors/dbt)
- [Introduction to data quality checks](/user-guide/data-quality-intro)
- [Using the data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard)
