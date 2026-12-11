# Using the data quality monitoring dashboard

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts that are Enterprise Edition (or higher).

To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

[Enterprise Edition Feature](/user-guide/intro-editions)

Data Quality Monitoring requires Enterprise Edition. To inquire about upgrading, please contact
[Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Use the data quality monitoring dashboard in Snowsight to spot unusual update gaps and row counts in the tables that feed
your reports and pipelines. Review passing and failing checks and investigate issues from the same page. A *monitor* is a data metric
function (DMF) associated with a data object. Your
[active roles](/user-guide/security-access-control-overview#label-access-control-overview-active-roles) determine which monitors
and results you can see.

## Get started

Before you begin

- Use an Enterprise Edition or higher account.
- Select a warehouse on which your role has [USAGE](/user-guide/security-access-control-privileges#label-warehouse-privileges).
- With the default grants, any account role can add system DMFs to supported objects it owns.

### Open the dashboard

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Governance & security** » **Data quality**.
3. Select a warehouse at the top of the page.

### Set up your first monitors

- If the **Bootstrap data monitoring** card appears at the top of **Overview**, select it to get recommendations from CoCo for
  freshness and volume checks. See [Bootstrap data monitoring](#label-dq-dashboard-bootstrap).
- To choose the scope yourself, turn on **Freshness** and **Volume** for a schema you own in
  [Quick setup](#label-dq-dashboard-monitored-schemas). For example, start with the schema that feeds a report you rely on.

For hourly monitors, Snowflake needs at least two weeks of measurements to
[train anomaly detection](/user-guide/data-quality-anomaly#label-data-quality-anomaly-training-period). While training runs, use
**Monitors** to confirm your checks are active. After training, select **Freshness anomalies** or **Volume anomalies** in **Results**
to see unusual update patterns or row counts. Select **Investigate** to open CoCo with the result details.

## Access control requirements

### View monitors

To see a monitor, use a role with `USAGE` on its database and schema, `SELECT` on the monitored table or view, and access to
the DMF. See [Access control for data quality](/user-guide/data-quality-access-control).

### View DMF results

Users inherit the `SNOWFLAKE.DATA_QUALITY_MONITORING_LOOKUP` application role through `PUBLIC` by default. To view DMF results,
your active roles also need `USAGE` on the database and schema, `SELECT` on the objects the check uses, and access to the DMF.
For more about the roles and privileges that control result visibility, see
[Viewing data quality results](/user-guide/data-quality-access-control#label-data-quality-access-control-view).

### Associate a DMF

To add a system DMF, switch to the role that owns the object before you [configure monitoring](#label-dq-dashboard-manage).

To associate a DMF with a table or view, the role that runs the DMF needs `EXECUTE DATA METRIC FUNCTION` on the account and `USAGE`
on the DMF. Account roles inherit the execution privilege through `SNOWFLAKE.PUBLIC` when the default grant is in effect.
`PUBLIC` also receives the `SNOWFLAKE.DATA_METRIC_USER` database role, which provides `USAGE` on system DMFs. See
[Default execution privilege](/release-notes/bcr-bundles/un-bundled/bcr-2471) and
[Default access to system DMFs](/release-notes/bcr-bundles/un-bundled/bcr-2155).

For other setups, see [custom DMF privileges](/user-guide/data-quality-access-control#label-data-quality-access-control-custom-dmf),
[running a DMF with another role](/user-guide/data-quality-access-control#label-data-quality-access-control-object-privilege), and
[schema-level access control](/user-guide/data-quality-schema-level#label-data-quality-schema-level-access).

### View external checks

To view external checks, use a role granted the `SNOWFLAKE.DATA_QUALITY_MONITORING_VIEWER` or
`SNOWFLAKE.DATA_QUALITY_MONITORING_ADMIN` application role. See
[DATA\_QUALITY\_MONITORING\_EXPECTATION\_STATUS](/sql-reference/local/data_quality_monitoring_expectation_status).

## Overview

The **Overview** tab summarizes the monitors and results you can see.

### Summary tiles

Three summary tiles show counts and percentages:

- **Healthy tables** shows the share of tables with results in the selected time range that met every configured expectation and
  had no detected anomalies.
- **Monitor status** shows the share of monitors that are active, along with counts of active and suspended monitors.
- **Results** shows the share of results without an unmet expectation or a detected anomaly in the selected time range.

Select a status or outcome tile in the **Monitors** or **Results** section to open the corresponding tab with that filter applied.
For example, select **Suspended** to see suspended monitors and their suspension reasons. Select **View all** to open the
corresponding tab without selecting a status or outcome.

### Bootstrap data monitoring

When the **Bootstrap data monitoring** card is available at the top of **Overview**, select it to open CoCo. CoCo suggests
freshness and volume monitoring for certified and frequently used schemas and tables. Review its proposed settings and the SQL
before approving any changes. The card requires access to [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

## Monitors

Select **Monitors** to see what is being checked, where the DMF was associated, and when it runs. Use search or filter by database,
schema, or association level. Select **Suspended** to narrow the list and check the **Suspension reason** column. To open the object’s
**Data Quality** tab, use the link in the **Manage** column. For object-level details, see [Monitoring data quality checks in Snowsight](/user-guide/data-quality-ui-monitor).

## Results

Select **Results** to review the latest evaluation for each monitor you can see. The tab includes both passing results and incidents.
Use search, the database and schema filters, or the metric filter to narrow the list.

### Filter by time range

Use **Time range** at the top of the dashboard to choose which results to include. The default is **Last 7 days**. You can also select
**Last 24 hours**, **Last 2 weeks**, **Last 1 month**, or **Last 3 months**. The selected range also applies to the result summaries on
**Overview** and the recent violations shown under **External quality checks**.

### Filter by outcome

Select an outcome tile to view only matching results:

- **Expectation met** or **Expectation not met** shows results that passed or failed a configured
  [expectation](/user-guide/data-quality-expectations).
- **No anomaly detected** shows results without a freshness or volume anomaly.
- **Volume anomalies** shows results where anomaly detection flagged the row count as outside the expected range.
- **Freshness anomalies** shows results where a freshness measurement fell outside the expected range. For more information,
  see [Detecting anomalies in data quality](/user-guide/data-quality-anomaly).

You can combine an expectation filter and an anomaly filter. For example, select **Expectation met** and **No anomaly detected** to
find results that passed the expectation and had no anomaly. Select the **Results** tile to clear the outcome filters.

### Investigate an incident

Select a result to review its details, such as the measured value, expectation, and measurement time. Select **Investigate** on a
failed expectation or anomaly to open CoCo with context for that result. For evaluation history for a specific object, see
[DATA\_QUALITY\_MONITORING\_RESULTS](/sql-reference/functions/data_quality_monitoring_results).

For example, if the table behind your daily orders report has a freshness anomaly, select **Investigate**. Ask CoCo to look for
failed or late upstream loads and identify downstream tables or reports that depend on the orders table.

To notify your team when a check fails, see
[Send notifications for failed quality checks](/user-guide/data-quality-notifications).

## Metric library

Use **Metric library** to find a data metric function before you add a monitor.

1. Select **System** to browse [Snowflake-provided metrics](/user-guide/data-quality-system-dmfs) or **Custom** to browse
   [custom metrics](/user-guide/data-quality-custom-dmfs) visible to your role.
2. Search by metric name or description. For system metrics, use **Level** and **Supported types** to see which metrics work on a
   table or on columns of a particular data type.
3. Select a metric to open **Metric details** and review its arguments and full description. For a system metric, select
   **View metric detail** next to an argument list to open that version of the function in the catalog.

## External quality checks

Use **External quality checks** to review [dbt test results](/user-guide/data-quality-dbt-test-ingestion#label-dbt-dq-view)
and checks from other external tools. The tab shows the latest status and violation counts for the selected time range.

For the required role, see [View external checks](#label-dq-dashboard-view-external-checks).

1. Search by check or dataset, or filter by **Metric producer**.
2. Select **Failed** or **Passing** to narrow the list. Select **All** to see both outcomes.
3. Select a check to open its definition and **Run history**. When available, use **View dataset** or **View lineage** to investigate the
   affected data.

To send metrics and checks from an external tool, see
[External data quality ingestion](/user-guide/data-quality-external-ingestion).

## Configure monitoring

Use Quick setup to add freshness and volume checks to schemas you own. Use Advanced setup to choose which objects and columns to
check and customize the monitoring.

### Quick setup for schema anomaly detection

On the initial setup page, select **Start monitoring** under **Schema anomaly detection**. To manage the same checks later, select
**Configure monitoring** » **Freshness and volume anomalies**. The **Manage anomaly detection** dialog lists the schemas you’re
monitoring.

Select **Freshness**, **Volume**, or both for the schemas you want to monitor. To start monitoring another schema, select
**Add schema**. To stop these checks for a schema, clear its selection. Review your changes before saving.

Snowflake can recommend schemas based on usage. The checks apply to eligible tables in the schemas you choose and use the schema’s
schedule, which defaults to every hour. Adjust the [schema schedule](/user-guide/data-quality-schema-level#label-data-quality-schema-schedule)
or [table schedule](/user-guide/data-quality-ui-setup#label-data-quality-ui-setup-schedule) to control
[serverless credit usage](/user-guide/data-quality-intro#label-data-quality-cost).

### Advanced setup for table and column quality

On the initial setup page, select **Choose table** under **Set up monitors**. From the dashboard, select
**Configure monitoring** » **Table and column quality**.

Choose a starting table and select the scope for your checks:

- **This table** adds checks to the starting table you own. Choose a table-level metric such as
  [row count](/sql-reference/functions/dmf_row_count) or a column-level metric such as
  [null count](/sql-reference/functions/dmf_null_count).
- **All tables in this schema** adds freshness and volume anomaly detection to eligible tables in a schema you own. See
  [Monitor the data quality of a schema](/user-guide/data-quality-schema-level).
- **Upstream and downstream** lets you select tables connected to the starting table. Configure table-level or column-level checks
  on the tables you own. See [Data Lineage](/user-guide/ui-snowsight-lineage).

Review your metrics and any [expectations](/user-guide/data-quality-expectations) before applying the changes. Monitors run on the
schedule that applies to each table. To change that schedule, see
[Adjust how often quality checks run](/user-guide/data-quality-ui-setup#label-data-quality-ui-setup-schedule).

## Limitations and considerations

- The dashboard shows data from one account at a time.
- By default, the **Results** tab loads up to 5,000 result rows for the selected time range. A **Truncated** badge indicates that
  only part of the results loaded and the displayed counts can be lower than the totals.
- A new monitor can appear before it has a result.
- Schema anomaly detection configured through Quick setup or **Manage anomaly detection** skips views, materialized views, and
  external tables. To monitor a view, set up checks on its
  [Data Quality tab](/user-guide/data-quality-ui-setup#label-data-quality-ui-setup-manual) or
  [associate a DMF in SQL](/user-guide/data-quality-working#label-dmf-associate). For a materialized view, use
  [ALTER VIEW](/sql-reference/sql/alter-view) to add a DMF to a column. You can’t add schemas owned by `SNOWFLAKE`.

For limits that apply to data metric functions, see [DMF limitations](/user-guide/data-quality-intro#label-data-quality-limitations).
