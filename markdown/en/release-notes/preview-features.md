# Preview features

Preview features have been implemented and tested in Snowflake; however, full usability and corner-case handling may not be complete yet.
We do not guarantee the use of these features against defects that may produce unexpected or undesired results. Additionally, we may change
the behavior of features while they are in preview. If we change the behavior of a preview feature, we do our best to notify users before
making the change, but we do not guarantee to always pre-announce changes.

In addition, preview features can be disabled, enabled, or viewed for an entire account.
See [Managing access to all preview features](#label-preview-feature-management), on this page, for details.

Attention

Preview features are provided primarily for evaluation and testing purposes. They should not be used in production systems or with
production data.

For more details about the usage of preview features, see the Snowflake
[Preview Terms of Service](https://www.snowflake.com/legal/preview-terms-of-service/).

## Preview availability

Availability is determined on a per-feature basis:

Open:
:   Most preview features are *Open*, meaning they are enabled by default for all accounts and, therefore, openly available for use.

On Request:
:   Some preview features are provided *On Request*, particularly in the early stages of the preview period. To request access to these
    features for your account, you must contact Snowflake.

Closed:
:   Some preview features are *Closed*, meaning they’re available only to a limited, invitation-only set of accounts. Closed features are a
    form of private preview that Snowflake tracks on this page because they’re far enough along to list publicly; most private preview
    features aren’t listed here at all. See the note below for how to find out about private preview features in general.

Note

The **Features currently in preview** table below lists Public Preview features (*Open* and *On Request*), along with a small number of
*Closed* features that are far enough along to be tracked here. Snowflake doesn’t publish a central list of Private Preview features.
Private preview features are made available to selected accounts individually, so to find out whether a specific feature is in private
preview or to request access to one, contact your Snowflake account team.

Some preview features are available only in certain [Snowflake editions](/user-guide/intro-editions) or in specific
[cloud platforms](/user-guide/intro-cloud-platforms) or [regions](/user-guide/intro-regions).

## Features currently in preview

The following features are currently available for preview, listed roughly in the order in which they were introduced:

| Feature | Availability | Introduced | Additional reading | Notes |
| --- | --- | --- | --- | --- |
| Adaptive RSS in Snowflake CoCo | Open | December 2026 | [Adaptive RSS in CoCo (Preview)](/user-guide/adaptive-restricted-session-scope) | Restrict SQL in a CoCo chat in Snowsight to account-wide data read without choosing a named Restricted Session Scope first, and grow that scope only when you approve a write. |
| OpenAI GPT-6.3 Astra model | Open | December 2026 | [Model availability for Snowflake Cortex AI](/user-guide/snowflake-cortex/model-availability) | Use `openai-gpt-6.3-astra` in AI Functions, Cortex Inference, Cortex Agents, Snowflake CoWork, and Snowflake CoCo. |
| DeepSeek V4.1 Flash 1214 model | Open | December 2026 | [Model availability for Snowflake Cortex AI](/user-guide/snowflake-cortex/model-availability), [Cortex REST API](/user-guide/snowflake-cortex/cortex-rest-api) | Use `deepseek-v4.1-flash-1214` in Cortex Inference with cross-region inference set to `ANY_REGION`, `AWS_GLOBAL`, or `AWS_US`. |
| Implicit user memory in Snowflake CoWork | Open | December 2026 | [Implicit user memory in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/user-memory) | Agents in Snowflake CoWork can learn durable preferences, corrections, and context from your conversations without being asked to remember them. |
| CoCo observability reader role | Open | December 2026 | [Query CoCo events across your account](/user-guide/cortex-code/observability#label-coco-observability-reader), [Usage notes for SNOWFLAKE COCO](/sql-reference/functions/get_ai_observability_events-snowflake-local#label-get-ai-observability-events-coco) | Grant the `AI_OBSERVABILITY_COCO_READER` application role to let a role query CoCo events from all users in your account with GET\_AI\_OBSERVABILITY\_EVENTS and the `SNOWFLAKE COCO` type, without access to the event table. |
| Native availability of Snowflake Data Clean Rooms | Open | December 2026 | [Native availability of Snowflake Data Clean Rooms](/user-guide/cleanrooms/native/overview) | Create, join, and manage Data Clean Rooms collaborations and offerings as Snowflake objects with native SQL commands and standard Snowflake privileges, without installing the Snowflake Data Clean Rooms app. |
| Caller’s-rights semantic views | Open | December 2026 | [Caller’s-rights semantic views](/user-guide/views-semantic/callers-rights) | Use `EXECUTE AS CALLER` (or `execute_as: CALLER` in YAML) to authorize access to a semantic view’s underlying tables and functions as the querying role instead of the view owner. |
| Cortex Sense | Open | December 2026 | [Cortex Sense](/user-guide/snowflake-cortex/cortex-sense) | Build a shared business context from semantic views, Snowflake query history, dbt models, dashboards, and business documentation, and use it in Snowflake CoCo and Cortex Agents. Rolling out to all accounts; rollout completes by January 15, 2027. |
| Template providers in collaboration specifications | Open | December 2026 | [`template\_providers: owner\_only` (\*Optional\*)](/user-guide/cleanrooms/spec-collaboration#label-dcr-collaboration-template-providers) | Set `template_providers: owner_only` in a Collaboration Data Clean Rooms collaboration specification so that only the collaboration owner can add templates after the collaboration is created. |
| External data quality ingestion | Open | December 2026 | [External data quality ingestion](/user-guide/data-quality-external-ingestion) [Ingest dbt test results into Snowflake](/user-guide/data-quality-dbt-test-ingestion) | Ingest external data quality results using OpenLineage or the dbt connector for Horizon Catalog. |
| Business Ontology | Open | December 2026 | [Business Ontology](/user-guide/snowflake-horizon/business-ontology) | Define governed business terms, metrics, and relationships in Horizon Catalog, and bind them to the data that implements them. Rolling out in phases. |
| Snowflake App Runtime in Snowflake Native Apps | Open | December 2026 | [Add Snowflake App Runtime to a Snowflake Native App (Preview)](/developer-guide/native-apps/native-apps-snowflake-app-runtime) | Package a serverless Snowflake App Runtime app with a Snowflake Native App and distribute it to consumers in other supported regions. |
| Violation actions for data quality checks | Open | December 2026 | [Trigger actions when a data quality check fails](/user-guide/data-quality-actions), [Run a task when a data quality check fails](/user-guide/data-quality-actions-run-task), [Skip downstream dynamic table refreshes when a data quality check fails](/user-guide/data-quality-skip-downstream-refresh) | Automatically run a task or skip downstream dynamic table refreshes when a data metric function detects a data quality issue. |
| Free-threaded Python 3.14t runtime for UDFs and procedures | Open | December 2026 | [Free-threaded Python for UDFs and procedures](/developer-guide/udf/python/udf-python-free-threading#label-udf-python-free-threading) | Run Python UDFs, UDTFs, UDAFs, and stored procedures on the free-threaded Python 3.14t runtime, where handler code runs as parallel threads in one shared process. |
| Moonshot AI Kimi K3.1 Pro model | Open | December 2026 | [Model availability for Snowflake Cortex AI](/user-guide/snowflake-cortex/model-availability) | Use `kimi-k3.1-pro` in AI Functions and Cortex Inference with cross-region inference set to `ANY_REGION` or `AZURE_GLOBAL`. |
| [Cortex Agents for Slack](/user-guide/snowflake-cortex/cortex-agents-slack-integration) | Open | December 2026 | [Cortex Agents for Slack](/user-guide/snowflake-cortex/cortex-agents-slack-integration) | Install the Snowflake app in Slack from Snowsight, then ask questions of your Snowflake data in direct messages and channels with CoWork or CoCo. Requests run as the Snowflake user who signs in. |
| Z.ai GLM 5.4 model | Open | December 2026 | [Model availability for Snowflake Cortex AI](/user-guide/snowflake-cortex/model-availability) | Use `glm-5.4` in Cortex Inference with cross-region inference set to `AWS_US`, `AWS_GLOBAL`, or `ANY_REGION`. |
| [Snowflake mobile app: CoCo and Android](/user-guide/snowflake-cortex/snowflake-cowork#label-snowflake-mobile-app) | Open | November 2026 | [Snowflake mobile app](/user-guide/snowflake-cortex/snowflake-cowork#label-snowflake-mobile-app), [Use CoCo on mobile](/user-guide/cortex-code/cortex-code-snowsight#label-use-coco-on-mobile) | CoCo is a mode in the Snowflake mobile app on iOS and Android. Android support for the app is in preview. Snowflake CoWork on iOS is generally available. |
| Inline DCM (`EXECUTE DCM`) | Open | November 2026 | [Inline DCM](/user-guide/dcm-projects/dcm-projects-inline) | Plan or deploy DCM definitions written inline in a SQL statement, without a DCM Project object, manifest, or deployment history. |
| HTTP rules for external access integrations | Open | December 2026 | [HTTP rules](/user-guide/http-rules), [CREATE HTTP RULE](/sql-reference/sql/create-http-rule) | Allow outgoing requests from Cortex Code cloud sandboxes by destination, method, and path. |
| Next generation file reader and writer for Snowpark Connect for Spark | Open | November 2026 (Snowpark Connect for Spark 1.51.0) | [Next generation file reader and writer (\*Preview\*)](/developer-guide/snowpark-connect/snowpark-connect-file-io#label-snowpark-connect-file-io-next-gen-reader) | CSV and JSON reads and writes and XML reads in Snowpark Connect for Spark 1.51.0 and later; Parquet reads from external stages and Parquet writes in Snowpark Connect for Spark 1.52.0 and later. |
| Snowflake Decision with AI\_COMPLETE | Open | November 2026 | [Cortex AI Functions: Snowflake Decision](/user-guide/snowflake-cortex/snowflake-decision) | Use the `snowflake-decision` model with AI\_COMPLETE to classify, score, and assess content against typed questions, with probabilities and confidence values for each answer. Requires cross-region inference set to `AWS_US`, `AWS_GLOBAL`, or `ANY_REGION`. |
| Semantic View Autopilot import from Horizon Catalog connectors | Open | November 2026 | [Create a semantic view from a Horizon Catalog connector](/user-guide/views-semantic/autopilot#label-semantic-view-autopilot-connected-bi) | Create a semantic view from a model that a Horizon Catalog connector ingests, without exporting a file. |
| Semantic View Autopilot import from connected dashboards | Open | December 2026 | [Create a semantic view from a connected dashboard](/user-guide/views-semantic/autopilot#label-semantic-view-autopilot-connected-dashboards) | Create a semantic view from a Sigma, Metabase, ThoughtSpot, Hex, Amazon QuickSight, or CRM Analytics dashboard that a Horizon Catalog connector ingests. |
| Snowflake Dashboards migration from Horizon Catalog connectors | Open | November 2026 | [Migrate from a Horizon Catalog connector](/user-guide/snowflake-dashboards#label-cowork-dashboards-third-party-migration-connected) | Rebuild a Tableau workbook or Power BI report as a Snowflake dashboard from a Horizon Catalog connector, without exporting a file. |
| AI\_EXTRACT citations | Open | November 2026 | [Extract information with citations](/user-guide/snowflake-cortex/document-extraction#label-ai-extract-extract-with-citations), [Citations](/sql-reference/functions/ai_extract#label-ai-extract-citations) | Request source citations for values extracted by AI\_EXTRACT. Document citations return page numbers and bounding boxes. Text citations return start and end offsets in the input text. |
| Snowflake App Runtime on serverless compute | Open | November 2026 | [Serverless compute for Snowflake App Runtime](/developer-guide/snowflake-app-runtime/serverless) | Opt in per app. Managed compute remains the default. |
| Snowflake App Runtime restrict users to apps only | Open | December 2026 | [Restrict users to apps only](/developer-guide/snowflake-app-runtime/serverless#label-snowflake-app-runtime-serverless-restrict-users-to-apps) | Set `ALLOWED_INTERFACES` to `APPS` to restrict a user to App Runtime apps. |
| Develop Snowflake App Runtime apps in Workspaces | Open | November 2026 | [Develop Snowflake App Runtime apps in Snowsight Workspaces](/developer-guide/snowflake-app-runtime/workspaces) | Preview a running app inside Snowsight Workspaces. |
| Horizontal scaling for Snowflake App Runtime serverless apps | Open | December 2026 | [Scale a serverless app](/developer-guide/snowflake-app-runtime/scale-and-suspend#label-snowflake-app-runtime-scale-serverless-instances) | Scale a serverless app out to more than one instance with `min_instances` and `max_instances`. |
| Orphan file deletion for Snowflake-managed Apache Iceberg™ tables | Open | November 2026 | [Orphan file deletion for Snowflake-managed Iceberg tables](/user-guide/tables-iceberg-orphan-file-deletion) | Detect, tag, and optionally delete orphan files in the external storage of Snowflake-managed Iceberg tables on Amazon S3. Requires feature enablement by Snowflake Support. |
| Convert Tableau workbooks to Streamlit in Snowflake apps with CoCo | Open | November 2026 | [Convert Tableau workbooks to Streamlit in Snowflake apps with CoCo](/developer-guide/streamlit/migrations-and-upgrades/tableau-to-streamlit) | Use the bundled `tableau-to-streamlit-in-snowflake` skill in CoCo CLI, CoCo Desktop, or CoCo in Snowsight to convert a Tableau workbook into a Streamlit in Snowflake app, preview it on synthetic data, and then switch it to your Snowflake tables. |
| Many-to-many relationships in semantic views | Open | November 2026 | [Modeling many-to-many relationships](/user-guide/views-semantic/sql#label-semantic-views-many-to-many) | Model many-to-many relationships between logical tables, either through a bridge table or directly, without double-counting metric values. |
| Composable semantic views | Open | December 2026 | [Composable semantic views](/user-guide/views-semantic/composable-semantic-views) | Use the `IMPORTS` clause to build a semantic view from the facts, dimensions, and metrics of other semantic views. |
| Multiple tag-based row access policies | Open | November 2026 | [Combine multiple tag-based row access policies (\*Preview\*)](/user-guide/tag-based-row-access-policies#label-tag-based-rap-multiple) | Apply multiple tag-based row access policies to the same table or view. Combine policies with `AND` by default, or with `OR` by specifying `PERMISSIVE`. |
| [Node.js Driver 4.x](/release-notes/clients-drivers/nodejs-2026#label-nodejs-rn-4-0-0-beta-0) | Open | November 2026 | [Version 4.0.0-beta.0 (November 12, 2026)](/release-notes/clients-drivers/nodejs-2026#label-nodejs-rn-4-0-0-beta-0) | Public preview of the Snowflake Node.js Driver built on the Universal Core. The first preview build is `4.0.0-beta.0`, published as `snowflake-sdk` with the npm `beta` tag. Install it with `npm install snowflake-sdk@beta`. Node.js Driver 3.x is unchanged. |
| ALTER APPLICATION PACKAGE … DROP PATCH | Open | December 2026 | [ALTER APPLICATION PACKAGE … DROP PATCH](/sql-reference/sql/alter-application-package-drop-patch) | Drop a patch from a Snowflake Native Apps package version by using `ALTER APPLICATION PACKAGE &lt;package_name&gt; DROP PATCH &lt;patch_id&gt; FOR VERSION &lt;version_name&gt;`. |
| INTEGRATIONS view in ACCOUNT\_USAGE and ORGANIZATION\_USAGE | Open | November 2026 | [ACCOUNT\_USAGE.INTEGRATIONS](/sql-reference/account-usage/integrations), [ORGANIZATION\_USAGE.INTEGRATIONS](/sql-reference/organization-usage/integrations) | Query metadata and configuration details for API, catalog, external access, notification, security, and storage integrations in your account or across your organization. |
| Multi-agent orchestration in CoWork | Open | November 2026 | [About multi-agent orchestration in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/about-cowork-profiles), [Set up an agent router in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/set-up-cowork-profile-routing) | Route each question to the specialist agent best suited to answer it through an agent router. Accounts that need more than one agent router for governance can use profiles. |
| Geospatial maps in Snowflake CoWork | Open | November 2026 | [Geospatial maps in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/maps) | Plot latitude and longitude points, H3 hexagons, and `GEOGRAPHY` or `GEOMETRY` shapes as interactive maps in Snowflake CoWork. Save, refresh, and share query-backed maps as artifacts. The Cortex Agents Run API streams maps on the `response.map` channel. Maps use a dedicated map specification, not Vega-Lite chart customization. |
| Map charts in Workspaces | Open | November 2026 | [Map charts](/user-guide/ui-snowsight/workspaces-working#label-workspaces-map-charts) | Plot latitude and longitude points, H3 hexagons, and `GEOGRAPHY` or `GEOMETRY` shapes as interactive map charts from query results in Snowsight Workspaces. Map charts aren’t available for tiles in Snowflake Dashboards. |
| Cortex Agents agent router | Open | November 2026 | [Route questions between agents with the agent router](/user-guide/snowflake-cortex/cortex-agents-router) | Create an agent with an `agent_router` tool that routes each question to one of the agents you list as its subagents, and call it with the Cortex Agents Run API or DATA\_AGENT\_RUN. |
| Organization Command Center organization users and user groups | Open | November 2026 | [Organization Command Center](/user-guide/organization-hub-command-center), [Organization users and user groups](/user-guide/organization-hub-command-center-users) | From the organization account, create organization users and organization user groups, assign users to groups, and make those groups visible to member accounts in Command Center. |
| HTML reports | Open | November 2026 | [HTML reports (Preview)](/user-guide/ui-snowsight/reports) | Create and publish HTML reports from Workspaces, CoCo Desktop, or Snowflake CoWork, then share them within your account. |
| Initializing shared state once in Python UDFs and Model Registry | Open | November 2026 | [Initializing shared state once in Python UDFs](/developer-guide/udf/python/udf-python-init-once#label-udf-python-init-once), [Loading large models once in a warehouse](/developer-guide/snowflake-ml/model-registry/overview#label-snowpark-model-registry-model-init-once) | Load ML models and other large objects once and share them across worker processes, using `@udf_init_once` in Python UDFs or the `model_init_once` option in Model Registry. |
| Artifacts in CoCo Desktop | Open | November 2026 | [Create and share an artifact from CoCo Desktop](/user-guide/snowflake-artifacts-create-share#label-snowflake-artifacts-create-coco) | Publish the HTML reports and Markdown files that CoCo Desktop writes as artifacts in your Snowflake account, then browse, favorite, and share them from the **Artifacts** page in CoCo Desktop. |
| Snowflake CoCo for Microsoft Excel | Open | November 2026 | [Snowflake CoCo for Microsoft Excel](/user-guide/cortex-code/cortex-code-excel-integration) | Query, analyze, and refresh live Snowflake data with natural language in a CoCo pane inside Microsoft Excel, and call `CORTEX` functions in cells. |
| Snowflake CoCo for Google Sheets | Open | November 2026 | [Snowflake CoCo for Google Sheets](/user-guide/cortex-code/cortex-code-sheets-integration) | Query, analyze, format, and refresh live Snowflake data with natural language in a CoCo pane inside Google Sheets. |
| Auto mode in Snowflake CoCo | Open | November 2026 | [Auto mode in Cortex Code CLI](/user-guide/cortex-code/security#label-cortex-code-cli-auto-mode), [Auto mode in Cortex Code Desktop](/user-guide/cortex-code/cortex-code-desktop/permission-modes#label-cortex-code-desktop-auto-mode), [Auto mode in Cortex Code Snowsight](/user-guide/cortex-code/cortex-code-snowsight/coco-mode#label-coco-mode-auto-mode) | Run routine CoCo actions without a prompt, and get asked only when an action looks risky or doesn’t match your intent. Available in CoCo CLI, CoCo Desktop, and CoCo in Snowsight. |
| Remote MCP servers on Snowflake Marketplace | Open | November 2026 | [Access remote MCP servers on the Snowflake Marketplace](/collaboration/consumer-listings-access#label-access-remote-mcp-servers) | Find remote MCP servers on Snowflake Marketplace, enable them for your account through Cortex AI Gateway, and use them in Cortex Code. |
| AI Governance | Open | November 2026 | [AI Governance](/user-guide/ai-governance) | Govern and audit Cortex Code and Cortex Agent usage across your account from a single Snowsight page. |
| CoCo Admin in Snowsight | Open | October 2026 | [Enable and manage Cortex Code for your account](/user-guide/cortex-code/cortex-code-admin) | Enable and manage Cortex Code from Snowsight: configure cross-region inference, grant user and model access, and monitor adoption. |
| Organization Trust Center Configuration in Command Center | Open | October 2026 | [Organization Trust Center Configuration](/user-guide/organization-hub-command-center-trust-center) | Set organization-wide Trust Center scanner package and scanner defaults, schedules, and notifications for member accounts from Command Center in Organization Hub. |
| Autopilot for sensitive data classification | Open | October 2026 | [Autopilot](/user-guide/classify-intro#label-classify-autopilot) | Let Snowflake manage classification timing, reclassification schedules, and minimum object age to optimize performance and cost. |
| Bring-your-own model for AI\_COMPLETE | Open | October 2026 | [Bring-your-own model for AI\_COMPLETE](/developer-guide/snowflake-ml/inference/spcs-ai-complete) | Use `AI_COMPLETE` with a text generation or vision-language model deployed as a Snowpark Container Services model inference service. |
| Bring-your-own model for AI\_EMBED | Open | October 2026 | [Bring-your-own model for AI\_EMBED](/developer-guide/snowflake-ml/inference/spcs-ai-embed) | Use `AI_EMBED` with a sentence-transformer model deployed as a Snowpark Container Services model inference service. Text input only. |
| Parquet Direct | Open | October 2026 | [Parquet Direct](/user-guide/tables-iceberg-parquet-direct) | Query Apache Parquet™ files in your data lake in place by using read-only Apache Iceberg™ tables, with schema inference, Hive partition inference, and event-driven auto-refresh. |
| Horizon Catalog connectors | Open | October 2026 | [Horizon Catalog connectors](/user-guide/snowflake-horizon/connectors) | Connect Horizon Catalog to external databases, BI tools, and pipeline tools, and curate descriptions with the APPLY COMMENT privilege. |
| Column comment propagation | Open | October 2026 | [Column comment propagation](/user-guide/comment-propagation) | Copy a column comment to downstream columns that read the column unchanged. Propagation stops where values are transformed, combined, or aggregated. |
| Z.ai GLM 5.3 model | Open | October 2026 | [Models and regional availability for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-regional-availability), [Model availability](/user-guide/snowflake-cortex/cortex-rest-api#label-cortex-complete-llm-model-availability), [Cortex Agents](/user-guide/snowflake-cortex/cortex-agents) | Use `glm-5.3` in AI Functions, Cortex Inference, Cortex Agents, Snowflake CoWork, and Snowflake CoCo with cross-region inference set to `AWS_US`, `AWS_GLOBAL`, or `ANY_REGION`. |
| Kimi K3 model | Open | October 2026 | [Models and regional availability for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-regional-availability), [Model availability](/user-guide/snowflake-cortex/cortex-rest-api#label-cortex-complete-llm-model-availability) | Use `kimi-k3` in AI Functions and the Cortex REST API with cross-region inference set to `AWS_GLOBAL` or `ANY_REGION`. |
| Enforce CoCo policy with MDM | Open | October 2026 | [Enforce CoCo policy with MDM](/user-guide/cortex-code/mdm-policy) | Deliver CoCo account, authentication, and minimum version controls through an MDM profile (Jamf, Intune, or Group Policy) or `managed-settings.json` so that standard users can’t change or remove them. |
| [Core Arrow data handling for the Python connector](/developer-guide/python-connector/python-connector-example#label-python-connector-core-arrow) | Open | October 2026 | [{/ preview-transition-waiver: Public preview section for usecorearrow. No…](/developer-guide/python-connector/python-connector-example#label-python-connector-core-arrow) | Set `use_core_arrow` to `True` to fetch query results with the Universal Core Arrow converter. |
| [Agentic Marketplace Discovery](/collaboration/marketplace-agentic-search) | Open | October 2026 | [Agentic Marketplace Discovery](/collaboration/marketplace-agentic-search) | Discover public Marketplace listings with CoCo on the Discover page, and continue the conversation as you evaluate products in Snowsight. |
| [ML Jobs with Code Bundles](/developer-guide/code-bundles/ml-code-bundles) (`type: ml`) | Open | September 2026 | [Run ML Jobs with Code Bundles](/developer-guide/code-bundles/ml-code-bundles) | Package a workload as a Code Bundle and run it as a Snowflake ML Job on a compute pool with `EXECUTE CODE BUNDLE`, in the Snowflake Container Runtime, instead of submitting it with the `snowflake-ml-python` job APIs. |
| OpenAI GPT-6 Sol and Luna models | Open | September 2026 | [Model availability](/user-guide/snowflake-cortex/cortex-rest-api#label-cortex-complete-llm-model-availability) | Use `openai-gpt-6-sol` and `openai-gpt-6-luna` in the Cortex REST API with cross-region inference set to `AWS_US`, `AWS_GLOBAL`, or `ANY_REGION`. |
| Account posture reporting in the Trust Center | Open | September 2026 | [Review account posture](/user-guide/trust-center/using-the-trust-center#label-trust-center-account-posture) | Review scanning status, open findings, and at-risk entities for your account over a selected period on the Trust Center Overview tab, and generate a PDF posture report covering scanner enablement, configuration changes, and violation and detection activity. |
| External secret providers | Open | September 2026 | [External secret providers](/user-guide/external-secret-providers), [Use external secret providers with Openflow](/user-guide/data-integration/openflow/security/external-secret-providers) | Access secrets from AWS Secrets Manager, Azure Key Vault, or Google Cloud Secret Manager through Snowflake and expose them as parameters for Openflow connectors. |
| Responses API in the Cortex REST API | Open | October 2026 | [Responses API reference](/user-guide/snowflake-cortex/cortex-rest-api#label-cortex-rest-api-responses-reference), [Inference with Cortex AI Gateway](/user-guide/snowflake-cortex/cortex-ai-gateway/inference) | Call OpenAI models through the OpenAI-compatible Responses API endpoint (`/v1/responses`) on the Cortex REST API and the Cortex AI Gateway. |
| [Cortex Agents Compact API](/user-guide/snowflake-cortex/cortex-agents-compact) | Open | September 2026 | [Cortex Agents Compact API](/user-guide/snowflake-cortex/cortex-agents-compact) | Summarize conversation history and use the compact representation in subsequent Cortex Agent requests to reduce token consumption and stay within the model context window. |
| Horizon Catalog Explorer UI | Open | September 2026 | [Explore and manage database objects in Snowsight](/user-guide/ui-snowsight-data) | Browse Snowflake objects in the Horizon Catalog Explorer, which replaces Database Explorer and adds a persistent navigation tree, breadcrumbs, and unified object detail pages. |
| Tools in CoCo in Snowsight and Cortex Agents | Open | December 2026 | [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client) | Use MCP servers that an administrator enables in Tools in CoCo in Snowsight and in Cortex Agents, including Snowflake CoWork. |
| Trace analytics for Cortex AI Gateway | Open | November 2026 | [Trace analytics for Cortex AI Gateway](/user-guide/snowflake-cortex/cortex-ai-gateway/observability/trace-analytics) | Chart model usage, reliability, MCP tool calls, and sessions from the gateway’s trace table in Snowsight. |
| Iceberg Scan Plan API in Snowflake Horizon Catalog | Open | September 2026 | [Enforce data protection policies on Apache Iceberg™ tables from external query engines](/user-guide/tables-iceberg-query-using-external-query-engine-snowflake-horizon-enforce-access-policies) | Enforce data protection policies on Apache Iceberg tables queried from external engines through Snowflake Horizon Catalog. |
| [SAS Migration](/migrations/aim-for-datawarehouses/sas-migration) | Open | September 2026 | [Snowflake AIM Agent for Data Warehouses - SAS Migration](/migrations/aim-for-datawarehouses/sas-migration) | AI-assisted assessment and code conversion for migrating SAS workloads to Snowflake, available through the Snowflake AIM Agent for Data Warehouses. |
| [Second generation Openflow](/user-guide/data-integration/openflow/gen2/index) | Open | August 2026 | [Second generation Openflow objects and interfaces](/user-guide/data-integration/openflow/gen2/index) | Gen 2 Openflow connector configuration (the setup wizard, SQL/stage-based configuration, and standard RBAC on connector objects) is in Public Preview. Gen 2 deployment and runtime SQL objects are generally available on AWS, Azure, and GCP. Supported connectors at Public Preview: PostgreSQL CDC, MySQL/MariaDB CDC. Migrating a gen 1 connector to one of these gen 2 connectors is covered by this preview. |
| Remote Development with the Snowflake Extension for Visual Studio Code | Open | August 2026 | [Remote Development with the Snowflake Extension for Visual Studio Code](/user-guide/vscode-ext-remote-development) | Connect to a Snowflake-backed remote development environment from Visual Studio Code or Cursor to run notebooks, SQL, scripts, terminals, Git, and Cortex Code on Snowflake-managed compute. |
| Preset tables in clean room templates | Open | August 2026 | [Preset tables](/user-guide/cleanrooms/custom-templates#label-dcr-template-preset-tables) | Preset a specific dataset in a Collaboration Data Clean Rooms template with a `preset_tables` block, so the template always reads that dataset and the analysis runner doesn’t supply it at run time. |
| Anomaly monitors for cost anomalies | Open | August 2026 | [Anomaly monitors](/user-guide/cost-anomalies#label-cost-anomaly-monitors) | Define a custom cost anomaly detection scope using object tags and account-level service types, so you can monitor a business unit, cost center, or project instead of a whole account. Manage monitors in Snowsight or with new ANOMALY\_INSIGHTS class methods. |
| DCM Projects extensions | Open | August 2026 | [Supported entities in DCM Projects](/user-guide/dcm-projects/dcm-projects-supported-entities), [Create and deploy DCM Projects](/user-guide/dcm-projects/dcm-projects-use), [Manage deployed DCM Projects](/user-guide/dcm-projects/dcm-projects-manage), [Collaboration and CI/CD for DCM Projects](/user-guide/dcm-projects/dcm-projects-cicd), [DCM Projects for data pipelines](/user-guide/dcm-projects/dcm-projects-pipelines) | - [`ATTACH TAG`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-attach-tag): Declaratively assign Snowflake object tags to DCM Projects-managed entities; DCM Projects reconciles declared tag assignments on every deployment. - [DCM Projects `TEST` and `PREVIEW` commands](/user-guide/dcm-projects/dcm-projects-pipelines): Test data quality expectations attached to managed objects, and return sample rows from tables, views, or dynamic tables defined in a DCM project before or after deployment. - [`DEFINE STREAMLIT`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-object-type-streamlit): Declaratively manage Streamlit apps, their infrastructure, and access control in DCM Projects definition files. (September 2026) - [`ATTACH MASKING POLICY`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-attach-masking-policy): Declaratively assign masking policies to columns in tables, Iceberg tables, views, or dynamic tables. (September 2026) - [`ATTACH ROW ACCESS POLICY`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-attach-row-access-policy): Declaratively assign row access policies to tables, Iceberg tables, views, or dynamic tables. (October 2026) - [Unmanage system functions](/user-guide/dcm-projects/dcm-projects-manage#label-dcm-projects-unmanage): Remove entities, grants, and data metric function attachments from a DCM project without dropping, revoking, or detaching them, using [SYSTEM$UNMANAGE\_ENTITY\_FROM\_DCM\_PROJECT](/sql-reference/functions/system_unmanage_entity_from_dcm_project) or [SYSTEM$UNMANAGE\_FROM\_DCM\_PROJECT](/sql-reference/functions/system_unmanage_from_dcm_project). (October 2026) - [`DEFINE SECRET`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-object-type-secret): Declaratively manage secrets in DCM Projects definition files, with sensitive values supplied through environment secrets instead of written into the files. (October 2026) - [Environment variables and secrets](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-env-vars-and-secrets): Declare environment variables and secrets in the DCM project manifest and reference them in definition files, with secret values masked in changesets, deployment history, and logs. (October 2026) - [`DEFINE TASK GRAPH`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-object-type-task-graph): Declaratively manage a task graph and its member tasks in DCM Projects definition files. (October 2026) - [PLAN privilege](/user-guide/dcm-projects/dcm-projects-use#label-dcm-projects-plan-privilege): Grant a role the ability to run PLAN and PLAN DELTA on a DCM project without OWNERSHIP. (November 2026) - [`DEFINE API INTEGRATION`, `DEFINE EXTERNAL ACCESS INTEGRATION`, and `DEFINE STORAGE INTEGRATION`](/user-guide/dcm-projects/dcm-projects-supported-entities#label-dcm-projects-object-type-integrations): Declaratively manage API integrations, external access integrations, and storage integrations in DCM Projects definition files. (December 2026) |
| Workday Live Data Query for Snowflake | On Request | August 2026 | [About Workday Live Data Query for Snowflake](/user-guide/data-integration/zero-copy/about-workday-ldq) | Query Workday business data in real time from a Snowflake Notebook through a Python connector, with no ETL or data replication. In preview for Snowflake and Early Adopter for Workday; contact your Workday account representative to request access. |
| Intent-Driven Governance | Open | August 2026 | [Intent-Driven Governance](/user-guide/intent-driven-governance) | Use Snowflake CoCo to assess governance controls, classify sensitive data, review proposed tags and protections, and approve generated SQL before changes are applied. |
| AI Agents in the Trust Center AI Security tab | Open | August 2026 | [Using the Trust Center](/user-guide/trust-center/using-the-trust-center) | View a list of all Cortex Agents directly in the Trust Center AI Security tab, with filtering by category and per-agent details. Use it to inventory and investigate agents that fall outside your governance policy. |
| FOCUS\_COST\_USAGE\_V1\_3 view | Open | July 2026 | [FOCUS\_COST\_USAGE\_V1\_3 view](/sql-reference/billing/focus_cost_usage_v1_3) | Query FOCUS v1.3-compliant cost and usage data from the `SNOWFLAKE.BILLING` schema for invoice reconciliation, cost allocation, and FinOps reporting. |
| AI\_EXTRACT and AI\_PARSE\_DOCUMENT support for client-side encrypted stages and network-restricted accounts | Open | July 2026 | [AI\_EXTRACT](/sql-reference/functions/ai_extract), [Parsing documents with AI\_PARSE\_DOCUMENT](/user-guide/snowflake-cortex/parse-document) | Use AI\_EXTRACT and AI\_PARSE\_DOCUMENT with client-side encrypted stages and in accounts that use PrivateLink or other network policies that restrict public network access to stages. |
| SAML2 JIT user provisioning | Closed | July 2026 | [SAML2 JIT user provisioning](/LIMITEDACCESS/security/saml2-jit-user-provisioning) | Automatically create Snowflake user accounts when a user authenticates through a SAML2 security integration for the first time. |
| Custom configurations for Trust Center scanners | Open | July 2026 | [Configure custom settings for a scanner](/user-guide/trust-center/using-the-trust-center#label-trust-center-configure-scanner-custom-config) | Tune scanner behavior by setting custom configurations that adjust thresholds, lookback windows, or other scanner logic (such as allowlists), reducing false positives while keeping scanners enabled. |
| Cortex Agent tool evaluation metrics (TSA and TEA) | Open | June 2026 | [Tool selection and execution metrics ground truth](/user-guide/snowflake-cortex/cortex-agents-evaluations#label-cortex-agent-evaluation-tool-metrics) | Evaluate how your agent uses tools with the tool selection accuracy and tool execution accuracy metrics for Cortex Agent evaluations. |
| Open Semantic Interchange (OSI) YAML format for semantic views | Open | June 2026 | [SYSTEM$CREATE\_SEMANTIC\_VIEW\_FROM\_OSI\_YAML](/sql-reference/stored-procedures/system_create_semantic_view_from_osi_yaml) | Create and export semantic views using the open-standard OSI YAML format for interoperability with external AI and BI tools. |
| Operational query improvements for hybrid tables | Open | June 2026 | [Performance improvements for operational queries on hybrid tables](/user-guide/hybrid-tables-operational-query-performance) | Automatic performance improvements for operational queries on hybrid tables that do point operations or select or modify a small number of rows. Enable it by setting `ENABLE_USE_STABLE_PATH = TRUE` on a warehouse. |
| OIDC federated authentication | Open | July 2026 | [Configuring OpenID Connect (OIDC) federated authentication](/user-guide/admin-security-fed-auth-oidc), [CREATE SECURITY INTEGRATION (OIDC)](/sql-reference/sql/create-security-integration-oidc) | Configure OpenID Connect (OIDC) security integrations for federated SSO with Google or Microsoft as a managed provider, or any custom OIDC-compliant identity provider. |
| Openflow Connector for MongoDB | Open | June 2026 | [About the Openflow Connector for MongoDB](/user-guide/data-integration/openflow/connectors/mongodb/about) | The Openflow Connector for MongoDB enables CDC replication of MongoDB collections into Snowflake using change streams; supports initial snapshot load and incremental sync. |
| Openflow Connector for Shopify | Open | June 2026 | [About the Openflow Connector for Shopify](/user-guide/data-integration/openflow/connectors/shopify/about) | Replicates Shopify store data using the Admin GraphQL API; supports bulk load, incremental sync, and delete detection. |
| Openflow Connector for Jira Cloud: Agile flow | Open | May 2026 | [Set up the Atlassian Jira Cloud (Agile) flow](/user-guide/data-integration/openflow/connectors/jira-cloud/setup-agile) | The Atlassian Jira Cloud (Agile) flow ingests boards, sprints, and board mappings from Jira Cloud. |
| DCR Agent | Open | May 2026 | [Snowflake Data Clean Rooms Agent](/user-guide/cleanrooms/dcr-agent) | Conversational interface in Snowflake CoWork for running approved Collaboration Data Clean Rooms analyses. |
| Sensitive Data Entitlement report | Open | May 2026 | [Sensitive Data Entitlement report](/user-guide/classify-ui-trust-center#label-classify-trust-center-entitlement-report) | Generate a report that lists the users, roles, and privileges that grant access to tables containing sensitive data classified by the Trust Center. |
| Cortex Search auto-suspend | Open | May 2026 |  | Automatically suspend and resume serving compute for a Cortex Search Service after a period of query inactivity to reduce costs on idle services. |
| CUSTOM\_INCREMENTAL refresh mode for dynamic tables | Open | May 2026 | [Custom incrementalization](/user-guide/dynamic-tables/custom-incrementalization) | Define custom MERGE or INSERT refresh logic for dynamic tables when standard refresh modes don’t support your transformation pattern. |
| Create tags in Snowsight (Tags & policies) | Open | April 2026 | [Work with object tags](/user-guide/object-tagging/work) | Create tags in Snowsight and use an expanded **Tags & policies** dashboard for tagging coverage across more object types. |
| Visualization policies for chart customization in Snowflake CoWork | Open | April 2026 | [Visualization policies for chart customization in Snowflake CoWork](/user-guide/snowflake-cortex/cortex-agents-viz-policies) |  |
| Apache Iceberg™ tables: Support for the Azure Data Lake Storage Gen2 with external volumes | Open | March 2026 | [Configure an external volume for Azure](/user-guide/tables-iceberg-configure-external-volume-azure) |  |
| Chart customization in Snowflake CoWork | Open | March 2026 | [Customize charts in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/chart-customization) |  |
| Level of detail (LOD) expressions in semantic views | Open | November 2026 | [Defining level of detail (LOD) metrics](/user-guide/views-semantic/sql#label-semantic-views-lod) |  |
| Supported Java and Scala APIs for Snowpark Connect | Open | March 2026 | [DataFrame support for Snowpark Connect for Spark](/developer-guide/snowpark-connect/snowpark-connect-dataframe-support) |  |
| Exporting a semantic view to a Tableau Data Source (TDS) file | Open | March 2026 | [Exporting a semantic view to a Tableau Data Source (TDS) file](/user-guide/views-semantic/sql#label-semantic-views-export-tableau) |  |
| pg\_lake extension for Snowflake Postgres | Open | March 2026 | [pg\_lake](/user-guide/snowflake-postgres/postgres-pg_lake) |  |
| Custom runtime images for Notebooks | Open | May 2026 | [Use custom runtime images in Notebooks](/developer-guide/snowflake-ml/custom-runtime-images#label-custom-runtime-images-notebooks) |  |
| Share Cortex Agents | Open | April 2026 | [Share Cortex agents](/user-guide/snowflake-cortex/cortex-agents-sharing) |  |
| Using the Snowpark Python JDBC | Open | January 2026 | [Using the Snowpark Python JDBC](/developer-guide/snowpark/python/snowpark-jdbc#label-snowpark-jdbc) |  |
| Openflow Connector for Google Drive without domain-wide delegation | Open | January 2026 | [Set up the Openflow Connector for Google Drive without domain-wide delegation (Preview)](/user-guide/data-integration/openflow/connectors/google-drive/setup-simple-ingest) | Ingests Google Drive files without ACLs and without domain-wide delegation. Covers Google Drive (Simple Ingest, No Domain-wide authority, no ACLs) and Google Drive (Cortex Connect, No Domain-wide authority, no ACLs). The service account accesses the Shared Drive through direct membership. |
| Optimize an existing semantic view or model with verified queries | Open | December 2025 | [Optimize an existing semantic view or model with verified queries](/user-guide/snowflake-cortex/cortex-analyst/analyst-optimization) |  |
| Import machine learning models from external services | Open | November 2025 | [Import and deploy models from an external service](/developer-guide/snowflake-ml/model-registry/snowsight-ui#label-model-import-external) |  |
| Cortex Analyst Routing Mode | Open | November 2025 | [Routing Mode for Cortex Analyst](/user-guide/snowflake-cortex/cortex-analyst/cortex-analyst-routing-mode) |  |
| Data quality anomaly detection | Open | November 2025 | [Detecting anomalies in data quality](/user-guide/data-quality-anomaly) |  |
| Executing Scala code using Snowpark Connect for Spark | Open | November 2025 | [Run Scala code from your client](/developer-guide/snowpark-connect/snowpark-connect-workloads-jupyter#label-snowpark-connect-run-scala-code) |  |
| Listings in government regions can be shared on the internal marketplace | Open | October 2025 | [About organizational listings](/user-guide/collaboration/listings/organizational/org-listing-about) |  |
| Use organization user groups with organizational listings | Open | October 2025 | [Use organization user groups with organizational listings](/user-guide/collaboration/listings/organizational/org-listings-org-user-groups) |  |
| Make database objects discoverable in Universal Search | Open | October 2025 | [Make database objects discoverable in Universal Search](/user-guide/ui-snowsight/object-visibility-universal-search) |  |
| SnowConvert AI - ETL Migration | Open | October 2025 | [ETL Migration](/migrations/snowconvert-docs/general/user-guide/etl-migration-replatform) | Public preview feature for migrating SSIS packages to dbt projects on Snowflake. |
| Data quality monitoring dashboard | Open | July 2026 | [Using the data quality monitoring dashboard](/user-guide/data-quality-centralized-dashboard) | Data quality monitoring dashboard in Snowsight for Enterprise Edition (or higher) accounts. Users see monitors and results according to their role privileges. |
| Data quality in Snowsight | Open | September 2025 | - [Monitoring data quality checks in Snowsight](/user-guide/data-quality-ui-monitor) - [Use data profiling to understand your data](/user-guide/data-quality-profile) |  |
| Gap-filling time-series data | Open | September 2025 | [RESAMPLE](/sql-reference/constructs/resample) |  |
| Manage integrations using Snowsight | Open | June 2025 | [Managing integrations in Snowsight](/user-guide/ui-snowsight-integrations) |  |
| Preconfigured Notebook runtimes | Open | June 2025 | [Create a notebook](/user-guide/ui-snowsight/notebooks-create) |  |
| Automated refresh and auto-ingest pipes for internal named stages | Open | April 2025 | - [CREATE STAGE](/sql-reference/sql/create-stage) - [CREATE PIPE](/sql-reference/sql/create-pipe) - [Automated directory table refreshes for internal stages](/user-guide/data-load-dirtables-auto#label-refreshing-directory-tables-automatically-internal-stages) | Currently available for Snowflake accounts hosted on AWS. |
| CREATE OR ALTER <OBJECT> | Open | December 2024 | - [CREATE OR ALTER EXTERNAL FUNCTION](/sql-reference/sql/create-external-function#label-create-or-alter-external-function-syntax) - [CREATE OR ALTER FUNCTION (Snowpark Container Services)](/sql-reference/sql/create-function-spcs#label-create-or-alter-function-spcs-syntax) - [CREATE OR ALTER SECRET](/sql-reference/sql/create-secret#label-create-or-alter-secret-syntax) - [CREATE OR ALTER API INTEGRATION](/sql-reference/sql/create-api-integration#label-create-or-alter-api-integration-syntax) - [CREATE OR ALTER EXTERNAL ACCESS INTEGRATION](/sql-reference/sql/create-external-access-integration#label-create-or-alter-external-access-integration-syntax) - [CREATE OR ALTER STORAGE INTEGRATION](/sql-reference/sql/create-storage-integration#label-create-or-alter-storage-integration-syntax) | Additional commands that create an object if it doesn’t exist, or alter it according to the object definition. |
| Snowflake Connector for SharePoint | Open | November 2024 | [About the Snowflake Connector for SharePoint](/connectors/unstructured-data-connectors/sharepoint/about) |  |
| Resource constraints for Snowpark-optimized warehouses | Open | September 2024 | [Snowpark-optimized warehouses](/user-guide/warehouses-snowpark-optimized) |  |
| Snowflake Connector for PostgreSQL | Open | July 2024 | [About the Snowflake Connector for PostgreSQL](/connectors/postgres6/about) |  |
| Snowflake Connector for MySQL | Open | July 2024 | [About the Snowflake Connector for MySQL](/connectors/mysql6/about) |  |
| VS Code extension | Open | July 2024 | [Edit the Snowflake `connections.toml` file](/user-guide/vscode-ext#label-edit-toml) |  |
| EXECUTE IMMEDIATE FROM template file | Open | May 2024 | [EXECUTE IMMEDIATE FROM](/sql-reference/sql/execute-immediate-from) | Execute a template file using the Jinja2 templating language. |
| Snowflake Connector for Google Analytics Raw Data | Open | January 2024 | [Snowflake Connector for Google Analytics Raw Data](/connectors/google/gard/gard-connector-about) |  |
| Snowflake Connector for Google Analytics Aggregate Data | Open | January 2024 | [Snowflake Connector for Google Analytics Aggregate Data](/connectors/google/gaad/gaad-connector-about) |  |
| CREATE OR ALTER VERSIONED SCHEMA | Open | April 2023 | [CREATE OR ALTER VERSIONED SCHEMA](/sql-reference/sql/create-versioned-schema) | Creates a versioned schema for an application instance if it doesn’t exist, or alters it according to the definition. Only supported in the Native Apps Framework. |
| Snowflake ML - FileSystem and FileSet | Open | N/A | [Load and write data](/developer-guide/snowflake-ml/load-data) | This feature is currently supported, but will not be made generally available. |
| External table support for Delta Lake | Open | February 2022 | [Introduction to external tables](/user-guide/tables-external-intro) |  |

Expand

Show lessSee more

## Managing access to all preview features

Snowflake provides the ability for account administrators to manage access to
preview features at the account level.

- Account administrators can enable or disable access to preview features for their entire Snowflake account.
  Additionally, account administrators can check whether all preview features are enabled or disabled.
- This setting affects all users and all preview features (including private preview features) within the account.
- By default, access to all preview features is enabled for most accounts.

Caution

Before disabling or enabling preview features for your account, please review
the associated documentation for a complete list of limitations and other information.

The following limitations apply to enabling and disabling preview feature access:

- Applies to both private and open preview features.
- This is an all-or-nothing setting that affects all users and all previews within an account.
- Any user in the account who is using a preview feature will lose access to that feature immediately after SYSTEM$DISABLE\_PREVIEW\_ACCESS is executed.
- Snowflake Marketplace products, which are managed separately through [IMPORTED PRIVILEGES](/user-guide/data-exchange-marketplace-privileges), are not covered as part of this capability.
- Client-side libraries (such as Snowpark API) are not covered as part of this capability.

### Checking the status of preview features in your account

To check whether preview features are enabled in your account, call the [SYSTEM$GET\_PREVIEW\_ACCESS\_STATUS](/sql-reference/functions/system_get_preview_access_status) function.

For example:

Copy code

```
SELECT SYSTEM$GET_PREVIEW_ACCESS_STATUS();
```

Which returns:

```
+-------------------------------------------------------+
| SYSTEM$GET_PREVIEW_ACCESS_STATUS()                    |
+-------------------------------------------------------+
| Preview access is [ENABLED|DISABLED] for this account |
+-------------------------------------------------------+
```

Indicating the current state of preview features for the account.

### Enabling preview features in your account

To enable preview features for your account, call the [SYSTEM$ENABLE\_PREVIEW\_ACCESS](/sql-reference/functions/system_enable_preview_access) function.

For example:

Copy code

```
SELECT SYSTEM$ENABLE_PREVIEW_ACCESS();
```

Which returns:

```
+---------------------------------------------------------------+
| SELECT SYSTEM$ENABLE_PREVIEW_ACCESS();                        |
+---------------------------------------------------------------+
| Preview access has been successfully enabled for this account |
+---------------------------------------------------------------+
```

### Disabling preview features in your account

To disable preview features for your account, call the [SYSTEM$DISABLE\_PREVIEW\_ACCESS](/sql-reference/functions/system_disable_preview_access) function.

Caution

Caution should be exercised when disabling preview features.
All preview features, including both public and private, are disabled when you call SYSTEM$DISABLE\_PREVIEW\_ACCESS.
Private preview features cannot be enabled by calling SYSTEM$ENABLE\_PREVIEW\_ACCESS.

Copy code

```
SELECT SYSTEM$DISABLE_PREVIEW_ACCESS();
```

Which returns:

```
+----------------------------------------------------------------+
| SYSTEM$DISABLE_PREVIEW_ACCESS()                                |
+----------------------------------------------------------------+
| Preview access has been successfully disabled for this account |
+----------------------------------------------------------------+
```
