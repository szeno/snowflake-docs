# Dec 14, 2026: Significant improvements to the data quality dashboard public preview

The data quality monitoring dashboard in Snowsight is now open to all users in Enterprise Edition or higher accounts as part
of the existing public preview.

## Key improvements

1. **Updated dashboard.** Check monitor status on **Monitors**, filter passing results and incidents by time range and outcome on
   **Results**, and browse metrics in **Metric library**. External data quality ingestion is now in public preview. Use
   **External quality checks** to review [dbt test results](/user-guide/data-quality-dbt-test-ingestion#label-dbt-dq-view) and
   checks sent by other tools through [OpenLineage](/user-guide/data-quality-external-ingestion).
2. **New setup workflows.** Use Quick setup to add freshness and volume anomaly detection across a schema. Use Advanced setup to
   add system or custom metrics to tables or columns, including tables connected by lineage. See
   [Configure monitoring](/user-guide/data-quality-centralized-dashboard#label-dq-dashboard-manage).
3. **Simpler setup privileges.** With the default grants, any account role can add system data metric functions (DMFs), such as
   freshness and volume checks, to supported objects it owns. Role-based access control determines which monitors and results each user can see.
   See [Access control for data quality](/user-guide/data-quality-access-control).
4. **Lower freshness multiplier.** When the billing update reaches your account, the credit multiplier for scheduled
   [FRESHNESS](/sql-reference/functions/dmf_freshness) checks configured without a column on eligible tables drops from 2.0 to
   0.9, matching [ROW\_COUNT](/sql-reference/functions/dmf_row_count). The reduced rate also applies to checks inherited from
   a schema-level association.

For more information, see [Using the data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard).
