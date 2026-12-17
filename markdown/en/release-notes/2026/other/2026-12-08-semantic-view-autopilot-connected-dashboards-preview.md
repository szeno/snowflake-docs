# Dec 8, 2026: Semantic View Autopilot import from connected dashboards (*Preview*)

Semantic View Autopilot can create a semantic view from a supported BI dashboard that a Horizon Catalog connector
ingests:

- For Sigma, Metabase, ThoughtSpot, and Hex dashboards, Autopilot imports tables and columns and proposes metrics from
  SQL aggregates such as `SUM(ORDERS.PRICE)`. It checks the metrics against the chart’s grouped results on your
  warehouse using the chart’s filters. Autopilot keeps only metrics that pass the check and can add the joins they use
  as relationships. It doesn’t carry the chart’s filters into the imported metrics.
- For Amazon QuickSight and CRM Analytics dashboards, Autopilot imports the Snowflake tables and columns that lineage
  links to the charts. It doesn’t import relationships or metrics.

To start an import, open Semantic View Autopilot, select **Connected BI tools**, and then select a dashboard.

This feature is in preview and is available to all accounts in AWS and Azure deployments.

For more information, see
[Create a semantic view from a connected dashboard](/user-guide/views-semantic/autopilot#label-semantic-view-autopilot-connected-dashboards).
