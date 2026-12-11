# Choose and connect knowledge sources

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

A Cortex Sense object’s scope defines the knowledge Cortex Sense includes. That knowledge can come from objects already in Snowflake, external tools connected through Horizon Catalog, or files you provide directly. This guide helps you choose useful sources and make them available before refining the scope.

If your sources are ready, continue to [Scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build). If you’re following the getting started guide, return to [Select your scope](/user-guide/snowflake-cortex/cortex-sense/get-started#label-cortex-sense-choose-sources) after setup.

## Choose sources for your questions

Start with the sources your team already uses to answer the questions in your domain. For net sales, that could be a semantic view, the dbt model that applies returns, and the dashboard used to check the total. Snowflake recommends Tableau, Power BI, and dbt when available because customers tend to get the largest accuracy gains from those sources.

BI tools and dbt contain metric definitions, filters, relationships, and transformation logic that explain how your organization uses its data. Connect those sources early when they’re available, then select the parts relevant to your domain. You can also start with sources already in Snowflake.

![Animated example of Cortex Sense combining a business definition from Power BI with semantic-view metrics to answer a question.](/static/images/user-guide/cortex-sense/knowledge-to-answers.webp)

In this example, a Power BI definition adds business meaning to metrics from a semantic view. Include sources that explain how your team interprets the data.

A perfectly curated data layer isn’t required. Sense can learn from noisy Snowflake query history, although higher-quality inputs generally need less tuning. Select sources that contribute to the intended questions rather than expanding scope simply because more sources are available.

## Make your sources available

Follow the sections that apply to your sources. You can use sources already in Snowflake, external connectors, and files together in the same Cortex Sense object.

### 1. Use sources already in Snowflake

For sources already in Snowflake, such as semantic views, query history, table and column signals, and Streamlit apps, you can generally go straight to [selecting scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build), provided your builder role can access the metadata Cortex Sense reads. No external connector setup or file upload is needed for these sources.

### 2. Connect external tools through Horizon Catalog

Horizon Catalog connectors are part of [Horizon Context](/user-guide/snowflake-horizon/horizon-context). You set up a connector once, and Cortex Sense reads the metadata it collects.

Check the [Cortex Sense source matrix](/user-guide/snowflake-cortex/cortex-sense/supported-sources#label-cortex-sense-connector-support) for what Sense reads from each listed connector. For example, Sigma data models can be discovered without their contents being read. Use the maintained [Horizon Catalog connector guides](/user-guide/snowflake-horizon/connectors) for connector availability and setup.

For dbt, choose the connector when you want collected metadata to stay current as the manifest changes; it supplies the same usable context as `manifest.json`.

For permission to create a connector, see [Metadata access control](/user-guide/snowflake-horizon/connectors/access-control).

An administrator opens **Catalog > Connections** in Snowsight, selects the tool, and follows its setup guide. Horizon Catalog collects metadata, lineage, and popularity data. By default, only the connector’s owning role can see that metadata, so grant the builder role access before discovery.

#### Grant access to connector metadata

For initial discovery and scoping, the builder role needs `USAGE` on the connector’s database and schema, plus `USAGE` or `READ EXTERNAL METADATA` on the connector. Connector `USAGE` is sufficient; both connector privileges provide the same metadata visibility. The following example uses `READ EXTERNAL METADATA` to grant access to every connector in the default `CONNECTORS.METADATA` schema, including future connectors:

Copy code

```
GRANT USAGE ON DATABASE CONNECTORS TO ROLE <builder_role>;
GRANT USAGE ON SCHEMA CONNECTORS.METADATA TO ROLE <builder_role>;
GRANT READ EXTERNAL METADATA ON ALL METADATA CONNECTORS IN SCHEMA CONNECTORS.METADATA
  TO ROLE <builder_role>;
GRANT READ EXTERNAL METADATA ON FUTURE METADATA CONNECTORS IN SCHEMA CONNECTORS.METADATA
  TO ROLE <builder_role>;
```

These grants expose the metadata a connector collects. They don’t expose stored credentials or grant access to the external tool itself.

Before scoping, run the following as the builder role and check that every expected connector is listed:

Copy code

```
SHOW METADATA CONNECTORS;
```

Initial discovery uses the builder’s permissions. A connector the builder can’t access won’t appear and can’t be selected through discovery. The Cortex Sense object can be built from the sources that are discovered and selected.

For access to connector-derived knowledge after a build, see [what happens when connector access changes](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-connector-access-changes). Cortex Sense object access doesn’t grant access to the underlying data or external tool.

### 3. Provide files directly

For other knowledge, provide plain text or Markdown, even if there isn’t a dedicated connector.

If you don’t use a connector for a source, check [Files and formats](/user-guide/snowflake-cortex/cortex-sense/supported-sources#label-cortex-sense-files-and-formats) for supported formats, file locations, and limitations.

Then provide a supported file directly, such as a Tableau workbook or data source file, and ask Snowflake CoCo to include it in scope.

## Select scope and build

Once the sources are available and the builder can access them, choose which objects belong in the Cortex Sense object. A connection makes knowledge available; the scope determines what the build includes.

For connected tools, ask Snowflake CoCo to include relevant objects in scope, such as the Weekly Sales Overview workbook from Tableau. They appear marked `(via Horizon Context)`. A configured connector doesn’t automatically add every connected object to your domain. At build time, Sense reads metadata for the selected objects, without reading data rows from the external tool. CoCo and Cortex Agents then use that context when answering questions.

- **Following the getting started guide:** [continue with scope selection](/user-guide/snowflake-cortex/cortex-sense/get-started#label-cortex-sense-choose-sources).
- **Need the detailed workflow:** [scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build).
- **Checking a particular source:** use the [source and format reference](/user-guide/snowflake-cortex/cortex-sense/supported-sources).

## Update sources later

After connecting or staging a new source, [change the existing Cortex Sense object’s scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope) to include it. That guide also covers removing sources and when scope changes take effect. To incorporate changes to a source already in scope, [refresh or rebuild the Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date).
