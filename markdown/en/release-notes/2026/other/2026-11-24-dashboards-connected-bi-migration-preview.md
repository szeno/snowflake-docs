# Nov 24, 2026: Migrate Tableau and Power BI dashboards from Horizon Catalog connectors (*Preview*)

Cortex Code (CoCo) can rebuild a Tableau workbook or a Power BI report as a Snowflake dashboard directly from a
[Horizon Catalog connector](/user-guide/snowflake-horizon/connectors) that ingests it. You don’t need to export or upload a file: CoCo reads the pages, visuals, filters, and
layout of the source dashboard, and the tables, relationships, and measures of its model, from Horizon Catalog. Then
it writes a `.dash` file in your workspace whose tiles query your Snowflake tables or a semantic view.

To start, ask CoCo in Snowsight Workspaces to build a dashboard from a Tableau workbook or Power BI report.

This feature is in preview and is available to all accounts in AWS deployments.

For more information, see
[Migrate from a Horizon Catalog connector](/user-guide/snowflake-dashboards#label-cowork-dashboards-third-party-migration-connected).
