# CoCo CLI bundled skills

CoCo CLI includes a set of built-in skills that cover common Snowflake workflows. You don’t need to install or configure anything to use them; they’re available in every session.

To invoke a skill, describe what you want to do and CoCo automatically loads the appropriate skill. You can also invoke a skill by name using the `/skill` command.

For community-contributed skills that extend this catalog, see
[Snowflake-Labs/coco-skills](https://github.com/Snowflake-Labs/coco-skills). Those skills aren’t
installed by default; to add them, see [CoCo CLI extensibility](/user-guide/cortex-code/extensibility).

## Getting started

### `cortex-code-guide`

Complete reference guide for CoCo CLI: all commands, sessions, MCP integration, keyboard shortcuts, and configuration options.

Ways to use it:

- Learn all available slash commands, keyboard shortcuts, and operational modes
- Configure MCP servers, manage Snowflake connections, and set up integrations
- Understand how to resume sessions, manage context, and use file references with @

## SQL

### `sql-author`

Write or fix Snowflake SQL by inspecting the real schema and validating the final statement before presenting it. CoCo loads this skill for tasks that read, write, fix, run, or debug Snowflake SQL.

This skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli), [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop), and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

Ways to use it:

- Write a new query after checking table structure, column names, and types in your account
- Fix a failing statement, such as an invalid identifier, type mismatch, or object-not-found error, while preserving the original result shape
- Compile-validate the final SQL before you run it, and diagnose privilege errors instead of rewriting the query

For `CREATE FUNCTION` or `CREATE PROCEDURE` with `LANGUAGE PYTHON`, CoCo also loads [`snowpark-python`](#label-bundled-skill-snowpark-python) for the Python handler.

## Development and applications

### `developing-with-streamlit-in-snowflake`

Create, edit, debug, and style Streamlit in Snowflake apps: including custom CSS theming, custom components, and packaged component development.

Ways to use it:

- Build a data exploration app with interactive filters, Snowpark queries, and Altair charts
- Apply Snowflake brand CSS theming and custom colors to beautify an existing app
- Create a packaged custom component with HTML/JS for reuse across multiple Streamlit apps

### `tableau-to-streamlit-in-snowflake`

Convert a Tableau workbook or data source file (`.twb`, `.twbx`, `.tds`, or `.tdsx`) into a Streamlit in Snowflake app. For a workbook, the app has one page for each Tableau dashboard that you include. The skill translates the workbook’s calculations into Snowflake SQL and maps its filters, parameters, and actions to Streamlit widgets and chart selections. CoCo loads this skill when you ask it to convert or migrate a Tableau dashboard to a Streamlit app, when you give it a Tableau workbook file and ask for a dashboard, or when you ask it to connect a converted app to real Snowflake data.

Before you start, you need a Tableau workbook or data source file, a query warehouse, a compute pool, and a role that can create the app in your target schema. Screenshots and data exports can’t replace the file, because they don’t contain its calculations or structure. In CoCo CLI and CoCo Desktop, you also need Python 3.11 or later and, to deploy the app, either Snowflake CLI version 3.14 or later or [uv](https://docs.astral.sh/uv/). To use real data, the source tables must be in Snowflake, in the same account as the app.

This preview skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli) version 1.2.33 or later, [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop) version 1.23.1 or later, and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight). It uses [`sql-author`](#label-bundled-skill-sql-author) for Snowflake SQL. For the app code, it uses `developing-with-streamlit-in-snowflake` in CoCo CLI and CoCo Desktop, or `streamlit-in-workspaces` in CoCo in Snowsight.

Ways to use it:

- Preview a Tableau workbook as a Streamlit app on synthetic data, iterate on the UI, and then switch the same app to your Snowflake tables
- Build the app code for specific dashboards or worksheets against tables that you name, without accessing Snowflake, and deploy the app yourself
- Inventory a folder of workbooks to compare their calculations, shared fields, and data source connections before you migrate

CoCo asks for your approval before it queries real tables, deploys the app, or grants roles access to the app. Roles that you give access to the synthetic preview keep that access when the app switches to real data, so share the preview only with roles that are allowed to see the real data. To create semantic views from Tableau files instead, use [`agent-studio`](#label-bundled-skill-agent-studio).

For more information, see [Convert Tableau workbooks to Streamlit in Snowflake apps with CoCo](/developer-guide/streamlit/migrations-and-upgrades/tableau-to-streamlit).

### `snowflake-notebooks`

Create and edit Workspace notebooks (.ipynb files) in Snowflake: Snowpark Python cells, SQL cells, data analysis, and debugging.

Ways to use it:

- Create a new notebook for exploratory data analysis combining SQL and Snowpark Python cells
- Upload and deploy an existing Jupyter notebook to the Snowflake Workspace
- Debug a failing notebook cell and fix Snowpark session initialization issues

### `snowflake-workspace`

Administer Snowflake Workspaces and move files in and out of them: create, alter, drop, and rename workspaces; upload, download, list, remove, and copy files with `cortex ws`; grant and revoke access to share a workspace; publish changes to a shared workspace with `ALTER WORKSPACE ... COMMIT`; recover content from dropped users; set up replication; and audit workspaces across an account.

CoCo loads this skill when your prompt mentions workspaces, references `snow://workspace/...` URIs, or references `USER$` schemas, `DEFAULT$` (My Workspace), or `ALTER WORKSPACE`. To work with notebooks inside a workspace, CoCo uses [`snowflake-notebooks`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-snowflake-notebooks).

Before you use it, keep these points in mind:

- File operations run through the `cortex ws` CLI and use `DB.SCHEMA.WS:/path` syntax. Paths must start with `/`.
- For shared (non-`USER$`) workspaces, run `ALTER WORKSPACE ... COMMIT` after an upload so that others can see the files.
- Running `cortex ws rm` on a shared workspace is irreversible.
- You can create Git-backed workspaces only in Snowsight (**Projects** » **Workspaces** » **From Git repository**). You can’t share them, and neither SQL nor the CLI can report whether a workspace is Git-backed.

Ways to use it:

- Upload and download files between your local machine and a workspace with `cortex ws`
- Grant a role access to a shared workspace
- Recover files from a dropped user’s workspace

### `snowflake-apps`

Scaffold, build, test, and deploy [Snowflake App Runtime](/developer-guide/snowflake-app-runtime/about-snowflake-app-runtime) apps: Next.js projects with Snowflake data access, local testing, and `snow app deploy`. This skill is bundled with [CoCo CLI](/user-guide/cortex-code/cortex-code-cli) and CoCo Desktop.

Ways to use it:

- **CoCo CLI:** invoke with `$snowflake-apps` followed by a description of the app you want to build
- **CoCo Desktop:** type `/` in chat and select **snowflake-apps** (see [Skills in CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop/skills#label-cortex-code-desktop-skills) for other ways to invoke skills)
- Build a warehouse monitor or internal operations dashboard backed by live Snowflake tables
- Iterate locally, then deploy to a running Application Service with a Snowflake-authenticated URL

## Compute or warehouse

### `warehouse`

Information, recommendations, and analysis for Gen1, Gen2, or [Adaptive warehouses](/user-guide/warehouses-adaptive): compare compute options, get sizing and conversion guidance, review warehouse properties, and check availability and eligibility for your region and account.

Ways to use it:

- Compare Gen1, Gen2, and Adaptive warehouses to understand the right compute option for your workload
- Modify warehouse properties such as size, type, and scaling settings
- Get recommendations for optimal Adaptive warehouse settings based on your workload

### `snowflake-interactive`

Create and manage [Interactive Warehouses](/user-guide/interactive) for low-latency, high-concurrency workloads: sub-second dashboards, API backends, and agentic queries.
Interactive warehouses work on any table type: standard, Iceberg, dynamic, hybrid, and interactive tables.

Ways to use it:

- Get started with interactive analytics and choose the right path: zero-copy queries on existing tables or purpose-built interactive tables
- Create static or dynamic interactive tables with optimal clustering keys and TARGET\_LAG settings
- Create and configure interactive warehouses, associate tables, and set up a fallback warehouse for mixed workloads
- Diagnose interactive query timeouts, cache warming issues, and fallback warehouse behavior

### `interactive-benchmark`

Benchmark any SQL query on an interactive warehouse under realistic concurrent load.
The skill deploys a FastAPI server and a [Locust](https://locust.io) load generator to
[Snowpark Container Services](/developer-guide/snowpark-container-services/overview), then
runs iterative load tests to determine whether the query meets a target latency.

Ways to use it:

- Benchmark a query against an interactive warehouse to measure latency under concurrent users
- Validate that an interactive warehouse setup can handle production-level concurrency before going live
- Automatically scale out or scale up the interactive warehouse until the latency target is met, or report that it can’t be reached
- Generate an HTML benchmark report with percentile charts, bottleneck diagnosis, and optimization recommendations

### `workload-performance-analysis`

Analyze SQL query performance via ACCOUNT\_USAGE: spilling, partition pruning, cache hit rates, clustering key recommendations, SOS and QAS eligibility, and the impact of Snowflake Optima.

Ways to use it:

- Identify queries with excessive disk spilling and get concrete fix recommendations
- Analyze partition pruning ratios and suggest better clustering keys for large tables
- Find queries eligible for Search Optimization Service or Query Acceleration Service
- Summarize what Snowflake Optima did for your account: partitions pruned, tables maintained by Optima Clustering, and queries optimized by Optima Planning

For Snowsight entry points, example prompts, and prerequisites, see
[Analyze Workload Performance with CoCo](/user-guide/analyze-workload-performance-coco).

### `deploy-to-spcs`

Deploy containerized applications to Snowpark Container Services (SPCS): push images to Snowflake registry, create services, configure networking and access.

Ways to use it:

- Package and deploy a Python ML inference service as an SPCS service endpoint
- Push a Docker image to the Snowflake container registry and launch a running service
- Grant role-based access to an SPCS service endpoint for secure consumer access

## Data engineering and pipelines

### `openflow`

Openflow (NiFi-based) data integration: deploy and configure connectors, diagnose flow failures, and build custom ingestion pipelines into Snowflake.

Ways to use it:

- Deploy a Google Drive to Snowflake CDC connector using Openflow connector templates
- Diagnose a failing NiFi flow by inspecting processor state, logs, and back-pressure
- Build a custom REST API-to-Snowflake ingestion flow with configurable parameters

### `openflow-observability`

Diagnose and troubleshoot Snowflake Openflow connector, runtime, and deployment issues by analyzing the event table to find the root cause, then get guided remediation you can apply in your Openflow UI, runtime, or Snowflake account.

Ways to use it:

- Diagnose an unhealthy connector or a stuck runtime by scanning event-table logs and error patterns for the root cause
- Investigate CDC replication failures such as FAILED tables or WAL/binlog lag and get step-by-step recovery guidance
- Troubleshoot network and external access integration errors, or runtime out-of-memory and crash issues, that surface as connector failures

### `dynamic-tables`

Work with Snowflake Dynamic Tables: create incremental pipelines, optimize target lag, monitor refresh health, and troubleshoot failures.

Ways to use it:

- Convert a scheduled Task pipeline to a Dynamic Table DAG for simpler, declarative maintenance
- Debug a Dynamic Table stuck in UPSTREAM\_FAILED state and restore it to healthy
- Set optimal target lag and clustering keys for a high-frequency downstream reporting table

### `dbt-projects-on-snowflake`

Manage dbt projects deployed as native Snowflake objects via the `snow dbt` CLI: not standard dbt workflows. Covers deploy, execute, schedule, and document.

Ways to use it:

- Deploy a dbt project as a Snowflake object and schedule it with a Snowflake Task
- Execute a deployed dbt project and inspect run status via EXECUTE DBT PROJECT
- Generate documentation and lineage for a deployed dbt project from within Snowflake

### `dcm`

Database Change Management: create, audit, and debug DCM projects for infrastructure-as-code database schema and role management.

Ways to use it:

- Initialize a new DCM project with DEFINE TABLE, DEFINE SCHEMA, and three-tier role patterns
- Deploy schema changes across dev, staging, and production environments via manifest
- Audit an existing DCM project for drift, misconfigurations, or missing role grants

### `ci-cd`

Set up automated Snowflake deploys with CI/CD pipelines and OIDC authentication on GitHub Actions, GitLab CI, or Azure DevOps. Cortex Code loads this skill when you want to automate deploys, deploy on push or pull request merge, validate on pull request or merge request, configure pipeline authentication, or allow CI runners through a network policy. The skill defaults to OIDC `WORKLOAD_IDENTITY` on a `TYPE = SERVICE` user, so you need a role such as USERADMIN or ACCOUNTADMIN to create that user. It asks for your approval before it creates the user, changes network or authentication policies, or pushes pipeline files.

Ways to use it:

- Set up a GitHub Actions workflow that deploys to Snowflake with OIDC
- Validate merge requests in a GitLab CI pipeline before they merge
- Allow GitHub-hosted runners through a network policy by using the `SNOWFLAKE.NETWORK_SECURITY.GITHUBACTIONS_GLOBAL` managed rule

### `iceberg`

Manage Apache Iceberg tables in Snowflake: catalog integrations (Glue, Unity Catalog, Polaris), external volumes, auto-refresh, and write support.

Ways to use it:

- Create a catalog integration with AWS Glue IRC and query external Iceberg tables from Snowflake
- Set up an S3 external volume and create Iceberg tables with ALLOW\_WRITES enabled
- Diagnose and fix auto-refresh failures or stale data on Iceberg tables

### `delta-sharing`

Consume Delta Shares in Horizon Catalog: create Delta Sharing catalog integrations (bearer token, OIDC, or OAuth), bring shared Delta tables into a read-only catalog-linked database, and verify and troubleshoot the connection.

Ways to use it:

- Create a Delta Sharing catalog integration from a recipient credential file and connect to a remote Delta Sharing server
- Bring shared Delta tables into a read-only catalog-linked database and query them as Iceberg tables in Snowflake
- Verify a catalog integration and diagnose connection, authentication, or vended-credential errors

### `snowflake-postgres`

Manage Snowflake Postgres instances: create, suspend, resume, reset credentials, configure network policies, and perform health checks.

Ways to use it:

- Create a new Snowflake Postgres instance and retrieve connection credentials
- Diagnose connectivity issues with an existing instance using health check diagnostics
- Reset credentials and update the network policy allowlist for a Postgres instance

### `snowflake-tasks`

Snowflake Tasks: create scheduled and triggered tasks, build task graphs (DAGs), manage task lifecycle (suspend, resume, modify), monitor execution history, and troubleshoot failures including auto-suspended tasks and owner-role privilege issues.

Ways to use it:

- Create a CRON or interval task that aggregates data on a schedule, or a triggered task that runs only when new data arrives
- Build a multi-step pipeline as a task graph with parent-child dependencies, fan-out and fan-in patterns, and finalizer tasks
- Diagnose issues with tasks: for example, diagnose an auto-suspended task, or a task that runs interactively but fails when run by the scheduler, by inspecting `TASK_HISTORY` and owner-role privileges

### `copy-load`

Load files into a Snowflake table once with `COPY INTO`. CoCo detects the format of your files, creates or reuses a file format with options that match your data, infers or reuses the target table, and runs `COPY INTO` on your warehouse. CoCo waits for your approval before each statement that creates or changes objects or loads data, in every approval mode.

CoCo loads this skill when you ask for a one-time or bulk load, or for `COPY INTO`. If you name files or a location but don’t say whether the load is one-time or continuous, CoCo asks first. If the load is continuous, CoCo uses the [`snowpipe`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-snowpipe) skill instead.

Before you start, you need at least one file at the source, a warehouse, and a role with the privileges for the objects that CoCo creates or uses. For the full list, see the [prerequisites for bulk loading with CoCo](/user-guide/data-load-bulk-coco#label-bulk-coco-prerequisites).

This skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli), [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop), and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

Ways to use it:

- Load files from a stage or a cloud storage path into a new or existing table
- Upload files from your computer and load them (CoCo CLI and CoCo Desktop)
- Load files into a Snowflake-managed Iceberg table

For more information, see [Bulk load files with CoCo](/user-guide/data-load-bulk-coco).

### `snowpipe`

Set up Snowpipe auto-ingest so files in cloud storage load continuously as they arrive. CoCo samples the files and reuses compatible objects. Depending on the setup option you choose, CoCo then creates the storage integration, stage, file format, table, pipe, and cloud notifications for you, generates deployment files for your team, or does some of each.

CoCo loads this skill when you ask to load files from cloud storage continuously as they arrive, to create a pipe, to generate Terraform or other deployment files for a Snowpipe pipeline or its cloud notifications, or to find out why an existing pipe isn’t loading new files. If you name files or a location but don’t say whether the load is one-time or continuous, CoCo asks first. If the load is one-time, CoCo uses the [`copy-load`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-copy-load) skill instead.

Before you start, you need a cloud storage location or an existing external stage with sample files, a warehouse for setup queries, and a role with the privileges for the objects that CoCo creates or uses. Depending on the setup option, you also need access to authorize the cloud setup, or help from your cloud administrator. For the full list, see the [prerequisites for continuous file ingestion with CoCo](/user-guide/data-load-snowpipe-auto-coco#label-snowpipe-coco-prerequisites).

This skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli), [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop), and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

Ways to use it:

- Continuously ingest files from an Amazon S3, Azure Blob Storage, or Google Cloud Storage path
- Reuse an existing external stage and storage integration
- Generate Terraform for the complete pipeline, or deployment files for your cloud team to set up notifications
- Find out why an existing pipe isn’t loading new files, and fix missing or incorrect notifications

For more information, see [Set up continuous file ingestion with CoCo](/user-guide/data-load-snowpipe-auto-coco).

### `snowpipe-streaming`

Set up, troubleshoot, monitor, optimize, and migrate Snowpipe Streaming pipelines on the high-performance architecture, which uses PIPE objects and the Python SDK (primary) or Java SDK.

Ways to use it:

- Set up a low-latency streaming pipeline with the Python SDK, including PIPE creation, channel configuration, and key-pair, PAT, or OAuth authentication
- Troubleshoot a failing channel by diagnosing offset gaps, row errors, and ingestion stalls, and run a pipeline health check
- Monitor channel health, throughput, and ingestion cost, or tune the pipeline for lower latency and higher throughput
- Migrate a classic Snowpipe Streaming pipeline to the high-performance architecture

### `integrations`

Create and manage all Snowflake integration types: API, catalog, external access, notification, security, and storage integrations.

Ways to use it:

- Create an external access integration to allow UDFs to call external REST APIs
- Set up a notification integration to send pipeline alerts via email or Slack
- Configure a storage integration with S3, Azure Blob, or GCS for external stage access

### `manage-zerocopy-sapbdc`

Manage the zero-copy connector for bidirectional, no-copy data sharing between SAP® Business Data Cloud (BDC) and Snowflake: SAP data products become queryable in Snowflake as catalog-linked databases, and Snowflake databases can be published back to SAP BDC as data products. The skill provides five workflows from a single menu: create a connector, consume, publish, analyze, and troubleshoot.

Ways to use it:

- Create a new zero-copy connector and enroll it with SAP BDC
- Consume SAP BDC data products by mounting them as catalog-linked databases
- Publish a Snowflake database back to SAP BDC as a data product
- Explore, query, and join data from mounted SAP data products
- Troubleshoot and fix connector, catalog-linked database (CLD), and publishing issues

For more information, see [About Snowflake and SAP® Zero-Copy Integration](/user-guide/data-integration/zero-copy/about-sap-snowflake).

### `manage-zerocopy-salesforce`

Manage the zero-copy connector for no-copy data sharing from Salesforce Data Cloud to Snowflake: Salesforce Data Cloud data lake objects (DLOs), data model objects (DMOs), and calculated insight objects (CIOs) become queryable in Snowflake as catalog-linked databases. The skill provides five workflows from a single menu: create a connector, consume, analyze, migrate from v1 to v2, and troubleshoot.

Ways to use it:

- Set up a Salesforce zero-copy connector and enroll it with Salesforce Data Cloud
- Consume Data Cloud shares by mounting them as catalog-linked databases
- Explore, query, and analyze DLO, DMO, and CIO data
- Migrate an existing v1 connector to v2
- Troubleshoot connector and catalog-linked database issues

Prerequisites: the `CREATE DATABASE` privilege on the account, the `CREATE ZEROCOPY CONNECTOR` privilege on the schema, and a Salesforce Data Cloud administrator to complete the enrollment handshake.

For more information, see [About Salesforce Data Cloud and Snowflake](/user-guide/data-integration/zero-copy/about-salesforce-datacloud).

## Analytics and dashboards

### `dashboard`

Create and modify interactive Snowflake dashboards with charts, KPI widgets, tables, and markdown: including adding, editing, and fixing widgets.

Ways to use it:

- Build a sales performance dashboard combining multiple charts and KPI summary cards
- Create an executive summary view merging data from multiple Snowflake tables
- Add a new chart widget to an existing dashboard without disturbing other tiles
- Migrate a Tableau workbook or Power BI report to a Snowflake dashboard, from an exported file or, in preview, from a
  [Horizon Catalog connector](/user-guide/snowflake-horizon/connectors) without exporting a file

For more information about migrating dashboards, see [Migrating dashboards from third-party BI tools](/user-guide/snowflake-dashboards#label-cowork-dashboards-third-party-migration).

### `bi-migration`

Plan and run a migration of BI content from Tableau, Power BI, or Looker to Snowflake. The skill builds the semantic layer first, as one or more semantic views (it can reuse an existing semantic view on the same tables, with your approval), and then the dashboards and Cortex Agents that read from it, so every dashboard and agent shares the same definitions. It uses [`agent-studio`](#label-bundled-skill-agent-studio) for semantic views and agents, and [`dashboard`](#label-bundled-skill-dashboard) for dashboards.

Ways to use it:

- Migrate Tableau, Power BI, or Looker content that a [Horizon Catalog connector](/user-guide/snowflake-horizon/connectors) ingests, without exporting files, or migrate Tableau or Power BI content from exported files. A Looker dashboard is rebuilt on a semantic view of its explore, not copied tile by tile
- Decide what to migrate first by ranking dashboards by how often they query Snowflake
- Build a semantic view from a BI model, and then rebuild its dashboards, create an agent, or both
- Help you check the migrated numbers against the source dashboard

This preview skill is available in [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight). To rebuild a single dashboard without planning a migration, use [`dashboard`](#label-bundled-skill-dashboard).

### `search-optimization`

Create and configure Cortex Search Services: build search pipelines from documents on a stage, process them into searchable tables, and deploy Cortex Search.

Ways to use it:

- Build a document Q&A search service over PDFs and text files stored on a Snowflake stage
- Ingest Google Docs, DOCX, audio, or video files into a searchable Cortex Search Service
- Update an existing Cortex Search Service with new documents without rebuilding from scratch

### `ai-readiness-score`

Score your Snowflake account’s AI readiness: consumption-ready (CR) table coverage, semantic view coverage and quality, demand coverage, and composite AI readiness: with a self-contained HTML report and gap-specific improvement recommendations.

Ways to use it:

- Measure how much of your query traffic lands on well-modeled, consumption-ready tables and get a ranked list of schemas to prioritize
- Check semantic view coverage across your CR tables and identify the highest-read tables that are missing semantic views
- Score existing semantic views on a 9-point quality scale and get actionable recommendations for missing signals (primary keys, metrics, verified queries, and so on)
- Invoke with `/ai-readiness-score` in CoCo CLI or in the CoCo UI in Snowsight; in Snowsight, you must have a Workspace open

### `suggest-sv-materializations`

Recommend [semantic view materializations](/user-guide/views-semantic/materializations) that speed up slow semantic view queries. CoCo analyzes your query history or a Snowflake dashboard, checks which metrics can be materialized, and proposes ADD MATERIALIZATION statements for you to review. CoCo doesn’t create materializations or change your semantic views without your approval.

Ways to use it:

- Find the semantic views with the slowest queries in a warehouse, for a user or role, or across your account, and get up to three ranked materialization candidates for each one
- Speed up the tiles in a Snowflake dashboard with narrow materializations that the tiles share
- Find out why a query doesn’t use an existing materialization

For more information, see [Getting materialization recommendations with CoCo](/user-guide/views-semantic/materializations#label-semantic-views-materializing-coco).

### `multi-account-search-and-query`

Answer questions that span several accounts in your Snowflake organization. CoCo finds the relevant tables across your accounts, checks which ones you can query, then queries each account and combines the results. CoCo loads this skill when a question covers more than one account, or asks which accounts you have or can query. This skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli) and [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop).

To query another account, CoCo needs a connection to it in your `~/.snowflake/connections.toml` file. CoCo only works with accounts in the same organization as your current connection. The first time you use the skill, CoCo offers to walk you through choosing which accounts to include.

Ways to use it:

- Compare a metric, such as revenue or order volume, across the accounts in your organization
- Find which of your accounts hold data on a topic, or list the accounts that you can query
- Ask a table’s owner for access when you can’t query it, or approve a request for a table in your account, which grants the requester’s role `SELECT` on all tables in its database

## Snowpark development

### `snowpark-python`

Deploy Snowpark Python workloads to Snowflake: UDFs, UDAFs, UDTFs, and stored procedures using the `snow snowpark` CLI.

Ways to use it:

- Deploy a Python UDF for custom text processing callable directly from Snowflake SQL
- Create and register a Python stored procedure for complex multi-step ETL logic
- Build and deploy a UDTF (table function) for row-by-row data transformation at scale

### `snowpark-connect`

Migrate and validate PySpark workloads to run natively on Snowflake using Snowpark Connect: compatibility analysis and output validation.

Ways to use it:

- Assess a PySpark codebase for Snowpark Connect compatibility and migration effort
- Migrate a PySpark ETL pipeline to run natively on Snowflake compute
- Validate that migrated Spark workloads produce identical outputs to the original PySpark jobs

## AI and machine learning

### `agent-studio`

Create, manage, edit, debug, delete, and chat with Cortex Agents (including multi-tool agents combining Cortex Search and Analyst); create and manage semantic views for Cortex Analyst with VQR suggestions, verified queries, metrics, dimensions, and filters; test, evaluate, and publish agents; generate datasets; and audit quality.

Ways to use it:

- Create a natural language Q&A agent grounded in your Snowflake data warehouse using semantic views
- Build semantic views for Cortex Analyst with verified query representations, metrics, and dimensions
- Test agents by sending questions and debugging tool configuration issues
- Generate evaluation datasets from production queries and measure agent accuracy
- Import Tableau or Power BI files to automatically create semantic views
- Audit agent configurations and semantic view quality scores
- Deploy multi-tool agents combining Cortex Search, Analyst, and custom tools
- Connect agents to Snowflake Intelligence (CoWork) for end-user access

### `document-intelligence`

Use Snowflake Cortex AI functions for text and document processing: classification, entity extraction, sentiment analysis, translation, embedding, OCR, and document parsing.

Ways to use it:

- Extract structured fields from unstructured invoice PDFs stored on a Snowflake stage
- Classify and sentiment-score customer support tickets at scale using AI\_CLASSIFY and AI\_SENTIMENT
- Translate multilingual product reviews and summarize them at scale

### `ai-functions-pipeline-builder`

Turn a plain-language request into a Snowflake-native pipeline across structured and unstructured data: documents and files on a stage plus your warehouse tables. It builds an incremental pipeline on dynamic tables with Cortex AI functions, keeping outputs fresh as new files land.

Ways to use it:

- **Enterprise Search**: turn a mixed document library into AI-ready, governed knowledge for grounded search and RAG
- **Structured Extraction**: automate business documents into a clean, queryable dataset, with human review where confidence is low, then trends and recommended actions
- **Research & Analytics**: turn an unfamiliar document collection into corpus-level themes, trends, outliers, and cited cross-document answers
- **Customer 360**: unify warehouse tables and customer documents into one record per account, with risk scoring, triage lanes, and executive rollups
- **Custom pipeline**: when no template fits, compose block lanes from a shared palette or define new blocks, so the builder generalizes beyond the templates

### `cortex-ai-function-studio`

Build, evaluate, and optimize custom AI functions powered by Snowflake Cortex AI Complete, and recommend the right built-in AI function for your task, with SQL drafted from live docs and validated before you run it.

Ways to use it:

- Create a custom AI function that classifies support tickets, extracts structured fields, or applies domain-specific scoring logic using AI\_COMPLETE
- Evaluate a custom AI function against labeled test data and compare models side-by-side to find the best cost-quality tradeoff
- Optimize a custom AI function automatically: tuning the prompt, SQL pre/post-processing, and model selection to improve accuracy and reduce cost
- Get guided to the right built-in AI function for your task (AI\_CLASSIFY, AI\_EXTRACT, AI\_SENTIMENT, AI\_TRANSLATE, and more), with SQL drafted from live docs and validated before you run it

### `machine-learning`

End-to-end ML workflows: model training, Model Registry, feature engineering, time-series forecasting, anomaly detection, and GPU-accelerated jobs.

Ways to use it:

- Train a churn prediction model with Snowpark ML and register it in the Snowflake Model Registry
- Run a GPU-enabled deep learning training job on Snowflake compute via ML Jobs
- Deploy a registered model for batch inference directly within Snowflake SQL

## Data quality and observability

### `data-quality`

Monitor data quality using Data Metric Functions (DMFs): table comparisons, dataset popularity tracking, SLA alerting, and quality dashboards.

Ways to use it:

- Set up freshness and row count monitors on critical pipeline tables with SLA alerts
- Compare source and target tables after a migration to validate data integrity
- Detect sudden drops in row counts or spikes in null rates before they reach reports

### `lineage`

Analyze data lineage in Snowflake: downstream impact analysis, upstream source tracing, column-level lineage, and root cause debugging.

Ways to use it:

- Trace which downstream tables and dashboards break if a source table schema changes
- Find the upstream origin of a specific column in a complex reporting table
- Investigate unexpected metric values by tracing the full lineage back to the source

### `error-tables-ops`

Assess, enable, monitor, and manage Error Tables (DML error logging) across your account: which tables have errors, storage usage, and cleanup.

Ways to use it:

- Identify which tables should have error logging enabled and set it up in bulk
- Analyze DML errors such as NOT NULL violations, string truncation, and constraint failures
- Monitor error table storage and retention, and clean up old error records

### `alert`

Manage Snowflake alerts end to end: create, alter, suspend, resume, and troubleshoot alerts when conditions misfire, actions fail, or notifications are not delivered.

Ways to use it:

- Create a new alert to monitor pipeline health and trigger an action when thresholds are breached
- Set up all recommended alert templates for a product (for example, Openflow) to manage alerts in bulk
- Modify, suspend, or resume an existing alert as operational requirements change
- Diagnose why an alert is firing unexpectedly, failing with `ACTION_FAILED`, or not sending notifications

For more information, see [Alerts](/user-guide/alerts).

### `notification`

Work with Snowflake notifications across integration setup, content formatting, and delivery for email and webhook endpoints such as Slack, Teams, and PagerDuty.

Ways to use it:

- Create or manage notification integrations for email and webhook destinations
- Format alert output or query results into message payloads suitable for each destination
- Send notifications through `SYSTEM$SEND_SNOWFLAKE_NOTIFICATION` and validate delivery behavior

For more information, see [About notifications](/user-guide/notifications/about-notifications).

### `event-table`

Manage event tables and telemetry configuration: view current setup, modify log or trace levels, and query telemetry records to investigate product behavior and failures.

Ways to use it:

- Check which event table and telemetry levels are currently configured in your account
- Configure or update event table associations and logging, tracing, or metrics levels
- Query event table data to investigate telemetry for dynamic tables, tasks, Snowpark, or Openflow workloads

For more information, see [Logging, tracing, and metrics overview](/developer-guide/logging-tracing/logging-tracing-overview).

## Trusted data assets

These skills form a certification loop around the built-in system tag `SNOWFLAKE.TAGS.CERTIFICATION_STATUS = 'CERTIFIED'`: find candidates, apply certification, and consume certified data.

### `recommend-object`

Scores and ranks candidate Snowflake objects on trust signals to identify the most authoritative source for a given question.

Ways to use it:

- Rank candidate tables for a business question (for example, which ARR table to trust) and surface the top certification-ready object
- Score objects against freshness, service-role ownership, semantic view backing, and downstream dashboard usage
- Hand off the top candidate to `certify-object` after reviewing scores

### `certify-object`

Applies `SNOWFLAKE.TAGS.CERTIFICATION_STATUS = 'CERTIFIED'` to a confirmed table or view, with permission checks and immediate verification.

Ways to use it:

- Certify a specific table or view as the authoritative source after confirming the fully qualified name
- Verify the tag was applied with `SYSTEM$GET_TAG` immediately after certification
- Surface the exact grant SQL when permission to apply `SNOWFLAKE.TAGS.CERTIFICATION_STATUS` is missing

### `certified-data-product-discovery`

Answers a data question using only certified (or best available) Snowflake objects: searches via Snowscope, classifies results, and executes SQL.

Ways to use it:

- Answer a business question from certified data only and run SQL against accessible certified objects
- List certified tables for a topic before writing SQL, and warn when a selected object is uncertified
- Route Discover-Not-Access (DNA) objects through the request-access workflow instead of ad-hoc grants

## Horizon Catalog connectors

### `metadata-connections`

Explain, inspect, and troubleshoot [Horizon Catalog connectors](/user-guide/snowflake-horizon/connectors) (preview), which bring metadata and lineage from external BI tools, databases, and pipeline tools, such as Power BI, Tableau, dbt, and Databricks, into Horizon Catalog. CoCo loads this skill when you ask how to connect an external tool to Horizon Catalog, which connectors are supported, what privileges a connection needs, how to list your metadata connections, or why a connection isn’t ingesting metadata.

This skill is read-only. It doesn’t create, change, or delete connections, and it doesn’t handle connection credentials. You create and manage connections in Snowsight, under **Catalog** » **Connections**. To list connections from SQL, CoCo runs `SHOW METADATA CONNECTORS`, which returns only the connections that your current role can see. To see connections, your role needs the privileges described in [Metadata access control](/user-guide/snowflake-horizon/connectors/access-control).

Ways to use it:

- Find out which connectors are available and what each one needs before you add a connection in Snowsight
- List the metadata connections that your role can see, and check which privileges a role needs to create or use a connection
- Diagnose a connection that isn’t ingesting metadata, or a **Connections** page that doesn’t appear in Snowsight

To trace lineage after a connection ingests metadata, such as finding what feeds a Power BI dashboard, CoCo uses [`lineage`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-lineage).

## Data governance and security

### `access-troubleshooter`

Debug Snowflake access control errors: analyze the privileges a statement requires, find roles that are authorized to run it, create least-privilege roles, and grant missing privileges to resolve authorization failures.

Ways to use it:

- Troubleshoot an “Insufficient privileges” or “access denied” error and get a breakdown of exactly which privileges are missing
- Analyze the privileges a DDL or DML statement requires, and check whether a specific role is authorized to run it
- Get least-privilege role recommendations that unblock a user or team while preserving access boundaries

### `data-governance`

Implement data governance: dynamic masking, row access policies, automated PII classification, GDPR/CCPA compliance tagging, and access auditing.

Ways to use it:

- Auto-classify PII columns across an entire schema using SYSTEM$CLASSIFY
- Apply dynamic masking policies so non-privileged roles see only redacted values
- Audit who accessed sensitive tables in the last 30 days using ACCESS\_HISTORY

### `network-security`

Recommend, evaluate, and migrate Snowflake network policies: including SaaS-managed rules, hybrid policies, and access history-based recommendations.

Ways to use it:

- Generate network policy recommendations based on 90 days of account access history
- Evaluate a candidate policy before deployment to avoid accidentally locking out users
- Migrate existing custom network policies to use Snowflake-managed SaaS IP rules

### `trust-center`

Use Snowflake Trust Center: review security findings, manage scanners, check CIS benchmarks, enable Threat Intelligence, and track remediations.

Ways to use it:

- Run a full security scan and review critical findings against CIS benchmark controls
- Enable Threat Intelligence scanner to detect compromised credentials or anomalous logins
- Remediate a high-severity finding, document the resolution, and track it to closure

### `key-and-secret-management`

Manage Tri-Secret Secure, customer-managed keys (CMK/BYOK), key rotation schedules, and periodic data rekeying for compliance.

Ways to use it:

- Activate a customer-managed encryption key (CMK) to enable Tri-Secret Secure
- Rotate an existing CMK and audit the full key change history for compliance records
- Enable periodic data rekeying to meet regulatory encryption refresh requirements

### `manage-authentication-policy`

Manage Snowflake authentication policies: the account-level and user-level controls that govern how users authenticate and which clients and methods they’re allowed to use.

Ways to use it:

- Create, alter, view, attach, detach, or drop an authentication policy
- Restrict authentication methods or client types: for example, enforce MFA, configure PAT expiry, require a minimum driver version, or limit workload identity federation
- Get a recommended starting-point set of policies, tailored to your account’s recent login history

### `ingress-policy`

Create, attach, and inspect Snowflake ingress policies: account-level and user-level controls that admit or block requests based on combined context such as network, client or application, authentication method, geolocation, PrivateLink ID, and endpoint path.

Ways to use it:

- Create an allowlist, blocklist, or combined policy by answering guided questions: for example, allow only SSO logins from approved countries, or block requests from a specific client application
- Block requests to Snowflake-hosted or custom MCP server endpoints unless they come from an approved network
- Attach a policy to a user or to the whole account, and check which ingress policy currently applies to the account or to a specific user
- Understand how an ingress policy differs from a network or authentication policy, and how Snowflake decides whether to admit a request

This skill is available in [CoCo CLI](/user-guide/cortex-code/cortex-code-cli), [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop), and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

For required privileges and more information, see [Ingress policies](/user-guide/ingress-policies).

### `guardrails-guide`

Guide you through the `/guardrails` panel and Restricted Session Scope (RSS), which limits the SQL and roles that the agent can use in a session. Cortex Code loads this skill when you ask to create, apply, or remove an RSS scope, or to restrict the agent’s SQL or roles. It also loads when a SQL error contains “Restricted session scope”.

Scopes are objects in your `USER$<USERNAME>.RSS` schema. You activate a scope mid-session through the `/guardrails` panel.

Ways to use it:

- Create a named RSS scope in your `USER$<USERNAME>.RSS` schema
- Activate a scope mid-session, or remove one while keeping your session variables and temporary tables
- Start Cortex Code with the `--sql-read-only` option, which applies a `SNOWFLAKE$DATA_READ_WITH_AI` scope
- Start Cortex Code with the `--with-restricted-session-scope=<name>` option to apply an existing scope

### `intent-driven-governance`

Run [Intent-Driven Governance](/user-guide/intent-driven-governance) (preview): describe the governance outcome you want in plain language, and the skill walks you through it in reviewable stages. You see the scope, the proposed governance spec, and the exact SQL before anything changes, and nothing runs until you explicitly approve it.

Cortex Code loads this skill only when you ask for Intent-Driven Governance by name (for example, “intent-driven governance” or “IDG”). It doesn’t load for general governance, classification, or policy questions.

Ways to use it:

- Find and protect sensitive data in a limited scope, such as a single database, schema, or table: for example, “Use intent-driven governance to identify and protect sensitive data in `CUSTOMER_DATA`”
- Review the governance spec, exact SQL, and prechecks before approving, or stop at review without executing anything
- Run a read-only drift review against your latest approved baseline
- Start a restore review from a committed version, which generates new SQL for you to approve

A role with access to the objects in scope can review governance and prepare a change. Applying changes requires the privileges for the requested controls. If the active role lacks them, the skill keeps the review package for an authorized administrator and doesn’t apply a partial change.

### `business-ontology`

Preview Feature  — Private

This skill is available only to accounts where Snowflake has enabled Business Ontology. To request access, contact your Snowflake account team.

Create and manage Business Ontology nodes, domains, relationships, and Snowflake object representations, individually or by bulk import with AI extraction. The skill also registers stage files as ontology sources and builds Cortex Agents that use the ontology.

CoCo loads this skill when you ask to create a glossary term or ontology node, add a domain, define a relationship, associate a table with a term, import an ontology from a file, dbt manifest, or semantic views, promote a Cortex Sense context to the ontology, find drift between the ontology and semantic views, register an ontology source, list drafts or terms pending review, or build an agent that uses the ontology or add the ontology to an existing agent.

Before the skill runs, it checks that Business Ontology is enabled on your account. If the check fails, contact your account administrator. You also need privileges on the ontology domain (OWNERSHIP, MODIFY, SUGGEST, or READ, depending on the operation). Creating a domain requires the CREATE ONTOLOGY DOMAIN privilege.

The skill can also change Snowflake objects and existing ontology content. It asks before each change:

- After you bind a node to columns or semantic views, it offers to copy the node’s description into their comments. It doesn’t replace an existing comment without asking. This requires APPLY COMMENT, MODIFY, or OWNERSHIP on each object.
- It can delete or rename domains, nodes, relationships, and representations. Deleting a domain also deletes its nodes and requires OWNERSHIP of the domain. Renaming a domain recreates it under the new name, so its nodes get new IDs.

Ways to use it:

- Create a glossary term or ontology node and define its relationships to other nodes
- Associate a table or column with an ontology term, or import an ontology from a file, dbt manifest, or semantic views
- Build a Cortex Agent that uses the ontology, or review drafts and terms that are pending review

## Data sharing and marketplace

### `sharing`

Router for Snowflake sharing and collaboration: compare Secure Data Sharing, Declarative Sharing, Native Apps, and Data Clean Rooms, then hand off to the matching skill, or generate RBAC grants for same-account access.

Ways to use it:

- Decide between Secure Data Sharing, Declarative Sharing, Native Apps, and Data Clean Rooms when the right construct isn’t obvious from the request
- Compare the four sharing constructs side by side: zero-copy live access, packaged data products, consumer-side apps, and multi-party clean rooms
- Generate RBAC grants for same-account access between roles without a share or listing

### `data-sharing`

Snowflake Secure Data Sharing and listings: create data products and listings from Snowflake tables and views or from external storage in S3, Azure, or GCS (including open table formats), target the right consumer, and mitigate any issues.

Ways to use it:

- Create a listing or data product from one or more Snowflake tables or views and target an external customer or another account in your organization
- Create a listing from external storage in S3, Azure, or GCS (including open table formats) by choosing an ingestion path before publishing
- Troubleshoot failed grants and listing access for shares and listings, including permission denied and missing-object errors

### `listing-observability`

Providers monitor, troubleshoot, analyze, audit, and attribute costs for listings they publish. Consumers check refresh history and assess data staleness for listings they consume.

Ways to use it:

- **Provider (monitor and troubleshoot):** Monitor replication and refresh health across target clouds; troubleshoot auto-fulfillment failures
- **Provider (analyze consumption):** Analyze which consumers query which objects, with column-level access statistics
- **Provider (audit listing status):** Audit listing state, target accounts, resharing, and refresh schedule
- **Consumer (check and assess freshness):** Check when a consumed listing last refreshed and assess whether shared data is stale

### `internal-marketplace-org-listing`

Create and publish [organizational listings](/user-guide/collaboration/listings/organizational/org-listing-create) to share data products with other accounts in your Snowflake organization through the Internal Marketplace: create the share, generate the listing manifest, and publish the listing. CoCo loads this skill when you ask to share with other accounts or to publish a data product to the Internal Marketplace. For same-account sharing between roles, CoCo uses `GRANT` statements instead. This skill is bundled with [CoCo CLI](/user-guide/cortex-code/cortex-code-cli), CoCo Desktop, and [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

To use this skill, your account must belong to a Snowflake organization that has an `ORGADMIN` role. Your role needs the `CREATE SHARE` and `CREATE ORGANIZATION LISTING` privileges on the account, and the `USAGE` privilege with `GRANT OPTION` on the database and schema that you share. If you target accounts in other regions, your role also needs the `MANAGE LISTING AUTO FULFILLMENT` privilege so that CoCo can configure auto-fulfillment.

Ways to use it:

- Share tables, views, semantic views, or Cortex Agents with all accounts or with specific accounts and roles in your organization
- Generate a listing title, description, data dictionary, and SQL usage examples from the objects you choose, and review the manifest before CoCo creates the listing
- Set up discovery and access targets, request-and-approve workflows, and cross-region auto-fulfillment for a data product

### `ai-data-share`

Make a listing or data share AI-ready by automatically creating a semantic view from shared tables and deploying a Cortex Agent connected to it.

Ways to use it:

- Create a semantic view and Cortex Agent for a Marketplace listing so consumers can query shared data conversationally
- Turn an existing data share into an AI-ready product with auto-generated semantic models and agent orchestration
- Resolve a listing or share, inspect its objects, and build a complete data agent end-to-end without manual SQL

### `attach-ai-products-to-share`

Attach AI products (semantic views, Cortex Agents, Cortex Search Services) to Snowflake shares with correct grant ordering and dependency resolution.

Ways to use it:

- Grant a semantic view and its underlying tables to a share in the correct order so consumers can use Cortex Analyst
- Attach a Cortex Agent and all of its tool dependencies (semantic views, search services) to an outbound share
- Add a Cortex Search Service (Cortex Knowledge Extension) to a share for consumer RAG workflows

### `data-cleanrooms`

Work with Snowflake Data Clean Rooms: set up collaborations, run audience overlap analysis, and activate matched segments without exposing raw PII.

Ways to use it:

- Set up a clean room with a partner to analyze overlapping customer segments securely
- Run audience overlap analysis to find shared customers without sharing raw data
- Activate and export a matched audience segment for a targeted marketing campaign

### `declarative-sharing`

Declaratively share data products across Snowflake accounts using application packages with versioning: for Internal Marketplace and cross-account distribution.

Ways to use it:

- Share a curated dataset with another Snowflake account via the Internal Marketplace
- Publish a versioned data product with controlled access tiers for different consumers
- Create an application package for cross-region data distribution with release channels

### `native-app-consumer`

Install and configure Snowflake Native Apps as a consumer: grant privileges, approve specifications, configure references, and manage installed apps.

Ways to use it:

- Install a partner Native App from the Snowflake Marketplace into your account
- Grant required database privileges and configure references for a newly installed app
- Approve an app specification and set up data access bindings for the application

### `native-app-provider`

Build Snowflake Native Apps: create packages, write manifest files, setup scripts, manage versioning, release channels, and publish to the Marketplace.

Ways to use it:

- Create an app package with a manifest.yml and setup.sql script from scratch
- Add a new app version, register a patch, and push it through a release channel
- Publish a Native App to the Snowflake Marketplace with a consumer-facing listing

### `marketplace-provider`

End-to-end guidance for Snowflake Marketplace providers: listing type guidance, create and manage listings, configure pricing plans and offers for paid listings, make listings Cortex AI Ready, troubleshooting, provider success, and more.

Ways to use it:

- Get started as a provider with privilege checks, profile creation, and a step-by-step guide to getting listed on the Marketplace
- Create and manage listings, configure pricing plans and offers, and submit for Snowflake review
- Troubleshoot provider issues, evaluate how to make your listing AI Ready, and query data sharing usage views with natural language

### `marketplace-search`

Search the Snowflake Marketplace or your Internal Marketplace for data products, apps, and other listings that match a data or product need, then surface the matching listings so you can inspect or install them.

Ways to use it:

- Discover products that may be helpful for the work you are currently doing
- Find products for a topic such as weather, demographics, or credit card transactions across the Snowflake Marketplace and your Internal Marketplace
- Discover a listing for working with a third-party data source such as Salesforce, HubSpot, or Stripe before building a custom integration

### `get-marketplace-listing-details`

Present detailed information about a single Snowflake Marketplace listing and explain why it’s useful given your existing Snowflake data.

Ways to use it:

- Get an overview of one listing by title or global name, including provider, coverage, refresh rate, certifications, and pricing
- Understand why a product may be helpful for the work you are currently doing
- Generate runnable SQL examples for a data listing, joined against tables you already have where possible

### `marketplace-listing-catalog-query`

Answer catalog-wide questions about listings on the Snowflake Marketplace by running SQL against the [AVAILABLE\_LISTINGS](/sql-reference/functions/available_listings) Information Schema table function, and export listings to a CSV file, a JSON file, or a Snowflake table. Cortex Code loads this skill when you ask for counts, percentages, or breakdowns across the catalog, filter listings by attributes that search doesn’t express (such as region availability, refresh frequency, auto-fulfillment, compliance badges, or Cortex Knowledge Extensions), or ask to export listings, including listings returned earlier by [`marketplace-search`](/user-guide/cortex-code/bundled-skills#label-bundled-skill-marketplace-search).

Ways to use it:

- Count and break down listings on the Snowflake Marketplace by category, product type, access type, provider, or compliance badge
- Find listings published or updated within a specific time window, or filter by data refresh frequency, region availability, or auto-fulfillment
- Export matching listings, or listings returned earlier in the conversation, to a CSV or JSON file, or save them to a Snowflake table (Cortex Code confirms the table name before creating or replacing a table)
- Generate snapshot and diff queries to detect newly published listings in scheduled tasks or alerts

## Platform and cost management

### `cost-intelligence`

Analyze Snowflake costs end-to-end: credits, budgets, warehouse costs, serverless services, anomaly detection, and cost breakdowns by team or department.

Ways to use it:

- Identify the top 5 most expensive warehouses and right-size them for cost savings
- Set up budget alerts and detect unexpected cost spikes before they escalate
- Generate a chargeback report breaking down Cortex AI, storage, and compute costs by team

### `storage-lifecycle-policy`

Create, manage, and monitor [storage lifecycle policies](/user-guide/data-lifecycle). Expiration policies delete rows. Archival policies move rows to the COOL tier (minimum 90-day archive period) or the COLD tier (minimum 180-day archive period, AWS and GCP only), and then expire them after `ARCHIVE_FOR_DAYS`. The skill also attaches policies to tables, monitors policy execution, retrieves archived data with `CREATE TABLE ... FROM ARCHIVE OF`, and finds candidate tables to reduce storage costs. For syntax details, see [CREATE STORAGE LIFECYCLE POLICY](/sql-reference/sql/create-storage-lifecycle-policy).

Cortex Code loads this skill when you ask about storage lifecycle, lifecycle policies, archiving or expiring data, the COOL or COLD tier, data retention, or storage cost optimization.

Prerequisites: To find candidate tables, the skill uses the `cost-intelligence` cost insights procedure, which requires the `APP_USAGE_VIEWER` or `APP_USAGE_ADMIN` application role. If you don’t have the role, the skill falls back to creating the policy directly.

Ways to use it:

- Create an expiration policy for rows older than 365 days and attach it to a table
- Archive data to the COLD tier for 180 days, and then expire it
- Retrieve archived data with `FROM ARCHIVE OF`
- Find large tables that are good candidates for a lifecycle policy

### `organization-management`

Manage a Snowflake organization: accounts, org users, org-wide spending analysis, security posture, MFA readiness, and ORGANIZATION\_USAGE views.

To invoke this skill, type `/organization-management` in Cortex Code, then describe what you want to analyze.

Ways to use it:

- Get a 30-day executive summary of all org accounts including costs, usage, and reliability
- Review the org-wide security posture: MFA adoption, login failures, and auth settings
- Analyze cross-account credit and storage spending trends for a quarterly business review

### `automation`

Schedule recurring Cortex Code runs as Snowflake AGENT TASKs through the `cortex automation` command. Runs are unattended, execute in a Snowflake-managed sandbox as the user who created them, and don’t need a warehouse. Cortex Code loads this skill when you ask for daily, hourly, weekday, or weekly scheduled runs, recurring reports, unattended or cron-style jobs, run history for an automation, or restricted SQL permissions for an automation.

To invoke this skill, type `/automation` in Cortex Code, then describe the schedule and the task.

Prerequisites:

- Your role must have the EXECUTE AGENT TASK account privilege. This privilege is granted to the PUBLIC role by default, unless an administrator has revoked it. For more information, see [Snowflake CoWork Automations: EXECUTE AGENT TASK privilege granted to PUBLIC by default](/release-notes/bcr-bundles/un-bundled/bcr-2349).
- Runs have no local filesystem and no local MCP servers. Access to services such as Jira, Slack, Gmail, and Google Drive comes from attached Snowflake-managed MCP connectors.

Ways to use it:

- Schedule a daily report that runs every weekday morning
- Attach an MCP connector, such as Slack or Jira, so a run can post results or read tickets
- Check the run history of an existing automation
- Restrict the SQL permissions of a run (read-only by default)

For more information, see [CoCo automations in CLI, Snowsight, and Desktop](/user-guide/cortex-code/cortex-code-automations).

## Migration and assessment

### `migration-guide`

Migrate databases, SQL, stored procedures, DDL, and ETL or integration workloads to Snowflake. After you approve, the skill installs the managed Snowflake migrations plugin (Snowflake AIM for Data Warehouses, with SnowConvert-based conversion) by using `cortex plugin install`, and then hands off to the `snowflake-migration:migration` skill.

Cortex Code loads this skill when you:

- Ask for the Snowflake equivalent of non-Snowflake SQL, such as T-SQL, Oracle PL/SQL, or MySQL
- Want to decommission, replatform, or modernize a legacy warehouse or ETL stack
- Ask to convert source code to Snowflake, or mention keywords such as migrate, SnowConvert, SSIS, Informatica, or Redshift

Prerequisites:

- `git` is installed and available on your `PATH`, because the plugin is cloned during installation.
- You approve the plugin installation when prompted.

Ways to use it:

- Install the Snowflake migrations plugin, run `/plugin reload`, and then say “migrate” to start a migration
- Convert SQL Server, Oracle, or MySQL code and stored procedures to Snowflake SQL
- Plan the move of a legacy ETL stack, such as SSIS or Informatica workloads, to Snowflake

### `snowconvert-assessment`

Analyze SQL Server (or other warehouse) to Snowflake migration projects using SnowConvert assessment reports: waves, exclusions, dynamic SQL.

Ways to use it:

- Parse a SnowConvert assessment report to identify high-risk objects and conversion blockers
- Plan deployment waves based on object complexity scores and inter-object dependencies
- Analyze dynamic SQL patterns that require manual conversion effort and estimate scope

## Skill development

### `skill-development`

Create, document, and audit skills for CoCo: define triggers, structure multi-step workflows, write sub-skills, and test behavior.

Ways to use it:

- Build a new custom skill from scratch with a SKILL.md, frontmatter, and sub-skill structure
- Audit an existing skill for missing trigger keywords, incomplete workflows, or gaps
- Capture a successful CoCo session workflow and convert it into a reusable team skill

## Airflow plugin skills

The Airflow plugin is a separate install that extends CoCo with skills for building, testing, and managing Apache Airflow pipelines on Astro. These skills are available only when the plugin is active. The plugin covers four domains:

### Environment setup

#### `setting-up-astro-project`

Initialize and configure Astro/Airflow projects: set up folder structure, install providers, configure connections, variables, and secrets.

Ways to use it:

- Create a new Astro project with the correct folder structure and required provider packages
- Configure Snowflake, S3, and dbt connections in a freshly initialized Airflow project
- Set up Airflow variables and secrets management for a production-ready pipeline project

#### `managing-astro-local-env`

Manage your local Airflow environment with Astro CLI: start, stop, restart services, view component logs, and troubleshoot broken containers.

Ways to use it:

- Start the local Airflow environment and verify all services (scheduler, webserver) are healthy
- View scheduler and triggerer logs to diagnose a broken local environment
- Reset a corrupted local Airflow environment by cleaning containers and volumes

#### `init`

Initialize schema discovery for your Airflow/Astro project: generates `.astro/warehouse.md` with full table metadata for accurate SQL authoring.

Ways to use it:

- Run schema discovery on a new project to enable table-aware, accurate SQL generation
- Refresh the warehouse metadata file after schema changes or new tables are added
- Set up initial project metadata so agents can write SQL without guessing column names

### DAG authoring and testing

#### `airflow`

Manage Apache Airflow deployments: list, test, run, and debug DAGs, view task-level logs, inspect connections and variables, and check system health.

Ways to use it:

- List all DAGs in your Airflow deployment and check their current status and last run
- Trigger a specific DAG run and monitor task-level execution logs in real time
- Diagnose a broken Airflow connection and validate environment variables are set correctly

#### `authoring-dags`

Write Airflow DAGs following best practices: design patterns, naming conventions, task structure, retry logic, and dependency management.

Ways to use it:

- Create a new daily ETL DAG with proper retry policies, SLA settings, and alerting hooks
- Refactor a monolithic DAG into smaller, testable task groups
- Implement sensor-based upstream dependencies between decoupled pipelines

#### `testing-dags`

Complex DAG testing workflows with iterative debugging and fixing cycles: for multi-step test-debug-fix loops.

Ways to use it:

- Test a DAG end-to-end and automatically fix any failures that occur
- Run a full pipeline test suite and diagnose root causes of failing tasks
- Validate a new DAG against production data before deploying it

#### `debugging-dags`

Comprehensive DAG failure diagnosis and root cause analysis: structured investigation and prevention recommendations.

Ways to use it:

- Diagnose and fix a complex pipeline failure with full root cause analysis
- Investigate why a DAG is intermittently failing and recommend prevention strategies
- Analyze task retry patterns and identify flaky operators

#### `migrating-airflow-2-to-3`

Guide for migrating Apache Airflow 2.x projects to Airflow 3.x: breaking changes, compatibility fixes, and modernization.

Ways to use it:

- Assess an Airflow 2.x project for breaking changes before upgrading to Airflow 3
- Fix deprecated API usages and update DAG code for Airflow 3 compatibility
- Modernize scheduling, triggers, and dataset dependencies for Airflow 3

### Data operations

#### `cosmos-dbt-core`

Turn a dbt Core project into an Airflow DAG or TaskGroup using Astronomer Cosmos.

Ways to use it:

- Convert a dbt Core project into an Airflow DAG using Cosmos with ExecutionMode.LOCAL
- Configure Cosmos to run dbt models as individual Airflow tasks with dependency mapping
- Set up a Cosmos-based pipeline that runs dbt tests after each model transformation

#### `cosmos-dbt-fusion`

Run a dbt Fusion project with Astronomer Cosmos: Cosmos 1.11+ for Fusion on Snowflake/Databricks with ExecutionMode.LOCAL.

Ways to use it:

- Configure Cosmos to use the dbt Fusion engine on a Snowflake warehouse
- Set up a dbt Fusion pipeline as an Airflow TaskGroup with Cosmos 1.11+
- Migrate from dbt Core to dbt Fusion within an existing Cosmos-based DAG

#### `checking-freshness`

Quick data freshness checks: verify when tables were last updated and whether data is stale before use.

Ways to use it:

- Check if a set of source tables are fresh before kicking off a downstream pipeline
- Verify data currency for a reporting table before an executive dashboard runs
- Detect stale data conditions in a pipeline and trigger a refresh alert

#### `analyzing-data`

Query data warehouses and answer business questions: SQL generation, metrics, trends, and data lookups.

Ways to use it:

- Answer “how many customers used feature X last month?” with generated SQL
- Produce a trend analysis of pipeline run times over the past 30 days
- Look up counts, metrics, or segment breakdowns from warehouse tables

#### `profiling-tables`

Deep-dive data profiling for a specific table: statistics, data quality indicators, and structural content analysis.

Ways to use it:

- Profile a new source table to understand its cardinality, nullability, and value distributions
- Check for data quality issues in a table before building transformations on top of it
- Generate a statistical summary of a fact table for documentation or stakeholder review

### Lineage and observability

#### `annotating-task-lineage`

Annotate Airflow tasks with data lineage using inlets and outlets for OpenLineage tracking.

Ways to use it:

- Add lineage metadata to a custom operator that reads from S3 and writes to Snowflake
- Specify input/output datasets for tasks to enable lineage visibility in Marquez or Atlan
- Instrument a DAG with inlets/outlets to enable column-level lineage extraction

#### `creating-openlineage-extractors`

Create custom OpenLineage extractors for Airflow operators that lack built-in extraction support.

Ways to use it:

- Write a custom extractor for a third-party operator to capture its input/output datasets
- Implement column-level lineage extraction for a complex SQL transformation operator
- Build an extractor for a custom internal operator to enable full lineage tracing

#### `tracing-upstream-lineage`

Trace upstream data lineage: find where data comes from, what sources feed a table, and understand data origins.

Ways to use it:

- Find all upstream sources that feed into a reporting table
- Trace which raw tables and transformations a specific column passed through
- Identify which external data sources flow into a high-priority metric

#### `tracing-downstream-lineage`

Trace downstream data lineage and impact analysis: find what depends on a table and assess the risk of changes.

Ways to use it:

- Find all downstream tables, dashboards, and pipelines that depend on a source table
- Assess the blast radius before renaming or dropping a column in a core table
- Generate a change impact report for a planned schema migration
