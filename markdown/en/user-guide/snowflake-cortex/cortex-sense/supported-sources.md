# Supported sources and formats

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Check which sources Cortex Sense can use and what it reads from each. Sense reads metadata, query patterns, and business documentation, including table definitions and query shapes.

Use the [Snowflake and document source list](#label-cortex-sense-snowflake-and-document-sources), [connector matrix](#label-cortex-sense-connector-support), or [file-format table](#label-cortex-sense-files-and-formats) to check your inputs. Then follow [Choose and connect knowledge sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources) to make them available to a build. A connector’s availability doesn’t mean Sense parses all of its content; the matrix identifies those differences.

## Snowflake and document sources

Cortex Sense uses source-specific logic for these inputs. Dedicated parsing for Streamlit apps, dbt projects, stage knowledge files, and supported BI content makes those sources particularly useful:

| Source | What Cortex Sense reads |
| --- | --- |
| Semantic views | Curated definitions, read directly. To change a definition, edit the semantic view. |
| Snowflake query history | Real dashboard executions and common query patterns. The Cortex Sense object contains anonymized and aggregated query metadata. |
| Table and column signals | Signals about how objects are used and which ones matter most. |
| Streamlit apps | Source files that reveal the tables, filters, and joins used by dashboards. |
| dbt projects | Grain, primary keys, lineage, and transformation logic. Provide a Horizon Catalog connector or a `manifest.json`. |
| Knowledge-base files on a stage | Articles and documents in plain text or Markdown. |
| Business Ontology | Approved terms and relationships from the ontology domain that the Cortex Sense object is bound to. See [Inspect and shape knowledge with Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology) for binding a domain, exporting concepts, and using ontology edits to shape Sense knowledge. |

Expand

Show lessSee more

Tags and table metadata also contribute to the working model and appear in the scope workflow. For other sources, anything you can represent as plain text or Markdown can be useful even without a dedicated connector.

## Horizon Catalog connectors

Horizon Catalog covers BI semantics and metric definitions, pipeline logic and lineage, and external schema metadata. For connector availability and setup, see the [Horizon Catalog connector guides](/user-guide/snowflake-horizon/connectors). The following matrix describes Cortex Sense coverage for the listed connectors, including those whose BI content Cortex Sense doesn’t read:

| Connector | Documented Cortex Sense coverage |
| --- | --- |
| [Tableau](/user-guide/snowflake-horizon/connectors/tableau) | Data sources, dashboards, sheets, and workbook parameters. |
| [Power BI](/user-guide/snowflake-horizon/connectors/powerbi) | Semantic models, including parsed DAX expressions, and the report pages and visuals built on them, including the fields each visual shows. |
| [Amazon QuickSight](/user-guide/snowflake-horizon/connectors/quicksight) | Connector listed; BI content isn’t read. |
| [Hex](/user-guide/snowflake-horizon/connectors/hex) | SQL cells in projects and the Snowflake tables those cells query. |
| [Looker](/user-guide/snowflake-horizon/connectors/looker) | Explores. |
| [Metabase](/user-guide/snowflake-horizon/connectors/metabase) | Connector listed; BI content isn’t read. |
| [Omni](/user-guide/snowflake-horizon/connectors/omni) | Semantic information from Omni. |
| [Salesforce Analytics](/user-guide/snowflake-horizon/connectors/salesforce-analytics) | Connector listed; Salesforce CRM Analytics content isn’t read. |
| [Sigma](/user-guide/snowflake-horizon/connectors/sigma) | Discovers data models that read your tables; doesn’t read the model contents. |
| [ThoughtSpot](/user-guide/snowflake-horizon/connectors/thoughtspot) | Connector listed; BI content isn’t read. |
| [dbt](/user-guide/snowflake-horizon/connectors/dbt) | Model definitions, transformation logic, and lineage. Provides the same usable context as `manifest.json`, with connector updates keeping collected knowledge current. |
| [Amazon Redshift](/user-guide/snowflake-horizon/connectors/amazon-redshift) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [BigQuery](/user-guide/snowflake-horizon/connectors/bigquery) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [Databricks](/user-guide/snowflake-horizon/connectors/databricks) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [IBM Db2](/user-guide/snowflake-horizon/connectors/db2) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [MySQL](/user-guide/snowflake-horizon/connectors/mysql) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [Oracle](/user-guide/snowflake-horizon/connectors/oracle) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [PostgreSQL](/user-guide/snowflake-horizon/connectors/postgres) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [Salesforce](/user-guide/snowflake-horizon/connectors/salesforce) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |
| [SQL Server](/user-guide/snowflake-horizon/connectors/sqlserver) | Table schemas, column definitions, and data types. See the query-history note later in this topic. |

Expand

Show lessSee more

For external warehouses and databases, schema metadata includes table schemas, column definitions, and data types. This context helps agents understand what data exists and how it is structured. Agents can query an external warehouse when they have the appropriate query tools and access; a metadata connector alone doesn’t establish that query connection.

For BI sources, Cortex Sense follows lineage in Horizon Context to find objects that read your tables. Snowflake recommends connecting Tableau, Power BI, and dbt when available because those sources tend to provide the largest accuracy gains.

## Query history

Cortex Sense currently uses only Snowflake query history. It doesn’t consume query history from external warehouse or database connectors, even if a connector collects it.

## Files and formats

Use the following file types and locations:

| File type | How to provide it | Status |
| --- | --- | --- |
| Plain text and Markdown | Knowledge-base files on a stage. | Supported. |
| Tableau workbooks: `.twb` and `.twbx` | Ask Snowflake CoCo to add the workbook file to scope. | Supported alternative to a connector. |
| Tableau data sources: `.tds` and `.tdsx` | Ask Snowflake CoCo to add the data source file to scope. | Supported alternative to a connector. |
| Power BI `.pbit` and `.pbix` | Files on a stage; ask Snowflake CoCo to add them to scope. | Semantic models are extracted. |
| dbt `manifest.json` | A stage path or a local path. CoCo uploads a local file to a stage. | Supported alternative to a connector. |
| PDF, Word, Excel, and PowerPoint | Not supported as knowledge-base files. | Unsupported in public preview. |
| Other formats | Contact your account team. | Confirm support before including the file. |

Expand

Show lessSee more

## Access to connector metadata

Initial discovery shows only connectors the builder can access. Connector `USAGE` is sufficient for scoping; `READ EXTERNAL METADATA` provides equivalent metadata visibility. Database and schema `USAGE` are also required. See [connector grants](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources#label-cortex-sense-connector-metadata-access).

Cortex Sense object readers can use knowledge already built from a connector through their Cortex Sense object grant, without a separate connector grant. Losing connector access later doesn’t remove that knowledge or cause rebuilds of the existing Cortex Sense object to fail. New connector objects continue to be included when they match a wildcard in the saved scope. See [connector access changes](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-connector-access-changes).

## Related guides

- [Choose and connect knowledge sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources)
- [Scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build)
