# CoCo in Snowsight

Feature — Generally Available

Available to all Commercial (non-Gov), FedRAMP (Moderate and High), DoD, and KSA sovereign accounts.

CoCo in Snowsight isn’t currently available for accounts in the Azure East US (Virginia) `eastus` region, even with cross-region inference enabled.

## Overview

Snowflake CoCo provides an agentic experience across several functional areas within Snowsight. It is designed to assist data analysts,
engineers, and administrators with tasks such as SQL development, data exploration, and account management. It’s integrated directly into
Snowsight and includes features such as diff views for reviewing suggested changes.

CoCo uses intelligent orchestration to plan and execute multi-step tasks based on your request. In addition, it selects internal tools and relevant
context from your Snowflake environment to complete the task, ensuring that each response is accurate.

The assistant follows an agentic workflow and interprets your intent, creates a plan of action, and executes the steps while maintaining context
across the session.

CoCo understands roles, privileges, schemas, and SQL syntax, and applies Snowflake best practices when it is generating or modifying code.

To use CoCo in Snowsight, follow these steps:

1. Select the CoCo icon [![Cortex Code icon](/static/images/cortex-code/cortex-code-icon.png)](/static/images/cortex-code/cortex-code-icon.png) in the lower-right corner. The CoCo panel opens on the right side of Snowsight.
2. In the message box, type in your question and then select the send icon or press `Enter` to submit it. CoCo provides a response in the panel.

   If the response from CoCo includes SQL statements, you can execute the statements or copy them to your clipboard.

### Provide feedback on responses

You can rate a CoCo response with thumbs-up or thumbs-down and optionally add a comment. That rating is product feedback to Snowflake. Prompt traces for CoCo are stored in `SNOWFLAKE.LOCAL.AI_OBSERVABILITY_EVENTS`; the rating isn’t, because it goes to Snowflake rather than into account monitoring data. For how this differs from Cortex Agent feedback, see [Product feedback](/user-guide/cortex-code/observability#label-coco-product-feedback).

### Restrict a chat

Use a [Restricted Session Scope](/user-guide/restricted-session-scope) (RSS) to reduce what CoCo can
do in the current chat. You can apply Adaptive RSS, read-only access, or restrict the chat to selected
roles. An RSS only narrows the privileges available through your roles and any
administrator-enforced scope.

To restrict the current chat:

1. In the CoCo panel, select **+**, then **Restrict this chat**.
2. Select **Adaptive** (*Preview*) to start the chat on account-wide data read without
   picking a named scope. Writes outside that ceiling ask before they run. See
   [Adaptive RSS in CoCo (Preview)](/user-guide/adaptive-restricted-session-scope). Or select read-only access or restrict the
   chat to selected roles.
3. Review and apply the restriction. The chat displays the active restriction.

After an RSS is active, you can switch to another RSS, but you can’t remove or relax the
restriction in the current chat. Start a new chat to run without the user-managed RSS.

Adaptive RSS (*Preview*) is the exception: you can turn it off from
**Restrict this chat** (**Turn off Adaptive**), reset the chat’s scope to data
read (**Reset to data-read**), or widen it by allowing a statement for the rest
of the session. See [Adaptive RSS in CoCo (Preview)](/user-guide/adaptive-restricted-session-scope).

For RSS behavior, role inheritance details, and instructions for other CoCo clients, see
[Restrict a CoCo chat](/user-guide/restricted-session-scope#label-agent-rss-user-managed).

### Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to access CoCo must have either
`SNOWFLAKE.CORTEX_USER` or `SNOWFLAKE.CORTEX_AGENT_USER`. Until
[BCR-2445](/release-notes/bcr-bundles/un-bundled/bcr-2445) reaches your account, that role must
also have `SNOWFLAKE.COPILOT_USER`:

| Database Role | Notes |
| --- | --- |
| SNOWFLAKE.COPILOT\_USER | Required until [BCR-2445](/release-notes/bcr-bundles/un-bundled/bcr-2445) reaches your account. After the change, this role has no effect on access to CoCo. |
| SNOWFLAKE.CORTEX\_USER **or** SNOWFLAKE.CORTEX\_AGENT\_USER | At least one of these database roles is required. SNOWFLAKE.CORTEX\_AGENT\_USER is a least-privilege alternative to SNOWFLAKE.CORTEX\_USER that enables CoCo’s agentic workflows by granting access to the Cortex Agents API, without granting access to other Cortex features. |

Expand

Show lessSee more

For instructions on granting database roles, see [GRANT DATABASE ROLE](/sql-reference/sql/grant-database-role).

For general information about roles and access control, see [Overview of Access Control](/user-guide/security-access-control-overview).

Note

On self-service [trial accounts](/user-guide/admin-trial-account), AI features are disabled by default.
To enable them, an account administrator must
[add a credit card to the account](/user-guide/admin-trial-account#label-trial-account-ai-features).
Adding a credit card doesn’t upgrade the trial to a paid account or end the trial period.

### Manage availability

Access to CoCo in Snowsight requires both a qualifying database role and a non-zero daily credit
limit. Administrators can restrict access through either mechanism.

To restrict access by role, use `SNOWFLAKE.CORTEX_USER` or `SNOWFLAKE.CORTEX_AGENT_USER`.
`SNOWFLAKE.CORTEX_USER` is granted to the `PUBLIC` role by default, so every user in the account has
it. Revoke both Cortex database roles from `PUBLIC`, then grant one of them only to the roles that
need access. Until [BCR-2445](/release-notes/bcr-bundles/un-bundled/bcr-2445) reaches your account,
those roles also need `SNOWFLAKE.COPILOT_USER`. After the change, granting or revoking
`SNOWFLAKE.COPILOT_USER` has no effect on access to CoCo.

To turn CoCo in Snowsight off for the entire account, set the account-level daily credit limit
to `0`:

Copy code

```
ALTER ACCOUNT SET CORTEX_CODE_SNOWSIGHT_DAILY_EST_CREDIT_LIMIT_PER_USER = 0;
```

A user-level value takes precedence over the account-level value, so you can block the account and
then allow individual users:

Copy code

```
ALTER ACCOUNT SET CORTEX_CODE_SNOWSIGHT_DAILY_EST_CREDIT_LIMIT_PER_USER = 0;
ALTER USER power_user SET CORTEX_CODE_SNOWSIGHT_DAILY_EST_CREDIT_LIMIT_PER_USER = 20;
```

For more information about the credit limit parameters and further examples, see
[Daily credit usage limits for CoCo](/user-guide/cortex-code/credit-usage-limit). For other ways to control spend, see
[Cost controls for CoCo](/user-guide/cortex-code/cost-controls).

## Use cases and benefits

CoCo in Snowsight acts as an intelligent agent, helping you work more efficiently by translating natural language
instructions into executable actions. By maintaining awareness of your workspace context and Snowflake account configuration, it assists with development, exploration, and
administration tasks without requiring you to leave Snowsight.

CoCo supports the following key functional areas within Snowsight:

### Agentic coding in Workspaces

CoCo operates as a conversational coding assistant integrated within Workspaces. It supports interactive code generation, modification,
review, and explanation.

- **Code generation and development:** Generate SQL queries, create new files, and construct logic for data pipelines and analytics workflows.
- **Code modification and optimization:** Refine SQL directly in a workspace, identify logic or syntax errors, and suggest optimizations for performance, readability, or cost.
- **Change review:** Preview AI-suggested changes using a diff view before applying them. The diff view highlights insertions and deletions, allowing users to maintain control over their code.
- **Code explanation:** Request an explanation of existing SQL to assist with understanding or collaboration.
- **Ask follow-up questions:** Continue the conversation by asking clarifying questions or requesting further analysis on generated code or results.
- **Inline catalog context:** Type `@` in the message box to trigger a real-time search for catalog objects (such as tables, schemas, and views) and add them as context for your prompt.
- **Quick actions from highlighted SQL:** In a SQL file, highlight text to open quick actions such as **Quick Edit**, **Format**, **Add to Chat**, and **Explain**.
- **Fix SQL errors:** If a SQL statement fails, use the **Fix** button in the results grid to get suggested fixes for the error.
- **AI-powered code suggestions:** As you type in a SQL file or a Notebook SQL cell, Cortex Code displays context-aware inline suggestions to improve development speed and accuracy.

### AI code suggestions

CoCo provides intelligent, context-aware inline code suggestions for SQL in Snowflake. As you type in a SQL file or a Notebook SQL cell, CoCo predicts
and suggests the next portion of your SQL statement, displayed as gray text at your cursor position.

CoCo uses your query history, the content of the current workspace, table schemas, and the last few executed queries from the current
workspace to match your working pattern and generate suggestions.

Suggestions are triggered automatically after you briefly pause while typing, or immediately after you accept a previous suggestion.

When interacting with a suggestion, you can perform the following actions:

- To accept a suggestion, press `Tab`.
- To dismiss a suggestion, press `Esc`, `Delete`, or `Backspace`, or continue typing.

When catalog suggestions appear alongside an inline suggestion, press `Tab` to accept the inline suggestion, or press the
down arrow and then `Enter` to select a catalog option instead.

Note

AI code suggestions can occasionally be incorrect or not match your intent. If a suggestion is not relevant, dismiss it and continue typing to
provide more context.

To configure AI code suggestions, follow these steps:

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Projects** » **Workspaces**.
3. From a SQL file, select the **Settings** icon in the upper-right corner.
4. Select **User preferences**.
5. To disable AI code suggestions, turn off the **AI code suggestions** toggle.
6. To switch the acceptance keybinding between `Tab` and `Shift` + `Enter`, turn on or off the **Use Tab for AI code suggestions** toggle.
7. Select **Close**.

### Intelligent product and documentation discovery

CoCo uses context from Snowflake Horizon Catalog and official Snowflake documentation to help you discover data products and reference information without leaving your workspace.

- **Natural language schema search:** Locate database objects, such as tables and columns, using plain language queries without needing to know exact object names.
- **Integrated Q&A:** Retrieve answers about Snowflake features, SQL syntax, or best practices based on official documentation.
- **Snowflake Marketplace discovery:** Search the public Snowflake Marketplace to find third-party data products, Native Apps, and AI services published by external providers. Use this when you want to evaluate or acquire data and applications from outside your organization.
- **Internal Marketplace discovery:** Discover organizational listings that are shared privately between accounts within your organization through the Internal Marketplace. Use this to find internal data products, Native Apps, and analytics assets curated by teams in your own company.

When available, responses can include relevant context such as tags, masking policies, and lineage to help you validate the data assets you discover.

### Simplified account administration

CoCo supports account administration by providing contextual information about governance, security, and cost management.

- **Governance and security:** Retrieve information about user and role access, data ownership, and tables containing personally identifiable information (PII).
- **Cost management:** Query account usage and credit consumption, and identify high-cost warehouses or queries. For information about managing CoCo usage and setting credit limits, see [Cost controls for CoCo](/user-guide/cortex-code/credit-usage-limit).

## Supported models and regions

CoCo can use the Cortex large language models your role has access to, including Claude,
OpenAI GPT, Gemini, and Grok models. New models are added as they’re released, so instead of a
fixed list, CoCo shows you the models that are currently available to you. That in-product list is
authoritative. For the release stage of each model in CoCo and the regions the models run in, see
[Model availability](/user-guide/snowflake-cortex/model-availability).

You can pick a specific model, or one of these Auto options that choose a model for you:

- **Auto**: Snowflake selects the model.
- **Auto Intelligent**: Favors the most capable models. Highest quality, highest cost.
- **Auto Efficient**: Routes each step of a task to a model based on how complex it is. Routine
  steps use lower-cost models, and harder steps can use more capable models. The router chooses from
  most of the models in the model picker, limited to the models that you can use. For the models that
  CoCo supports, see
  [Model availability](/user-guide/snowflake-cortex/model-availability#label-cortex-model-availability-by-product).
  Requests are billed at the selected model’s rate plus a routing fee. See
  [Auto Efficient billing](/user-guide/cortex-code/cortex-code#label-cortex-code-auto-efficient-billing).

Two things determine which models you can choose:

- **Model access:** the models granted to your active role. Snowflake Cortex controls model access
  with role-based access control (RBAC). A user with the `ACCOUNTADMIN` role grants a per-model
  application role, or `CORTEX-MODEL-ROLE-ALL` for all current and future models, to each role that
  needs it. By default, users inherit access to all models through the
  [`SNOWFLAKE.PUBLIC` bootstrap grant](/user-guide/snowflake-cortex/governance-and-availability/model-access-control#label-cortex-model-role-all-bootstrap).
  To list the models your active role can use, run
  `SHOW CORTEX BASE MODELS IN SCHEMA SNOWFLAKE.MODELS`. For more information, see
  [SHOW CORTEX BASE MODELS](/sql-reference/sql/show-cortex-base-models). For how to restrict model access, see
  [Model access control](/user-guide/snowflake-cortex/governance-and-availability/model-access-control#label-cortex-llm-access-control).
- **Regional availability:** whether the model runs in your account’s region, or is reachable
  through cross-region inference. For per-model regions, see
  [Function availability by region](/user-guide/snowflake-cortex/aisql-regional-availability#label-cortex-llm-availability). If a
  model isn’t available in your region, a user with the
  `ACCOUNTADMIN` role must enable [cross-region inference](/user-guide/snowflake-cortex/cross-region-inference).

### View or change the active model

The model selector is at the lower right of the message box, next to the send button. It shows the name of the active model and, for models that support it, the active effort level.

To see which model CoCo is using or to switch models, open the model selector. The menu lists the Auto options (**Auto**, **Auto Intelligent**, and **Auto Efficient**) first, each with a short description, followed by one entry for each model family. Older versions of each family are under **Other models**.

Select an option from the menu to change the model.

Account administrators can configure a default model for all users in the account. For instructions, see [Configure default model settings](/user-guide/cortex-code/configure-model-settings).

For the database roles a user needs to access CoCo, see [Access control requirements](#label-cortex-code-snowsight-access-control).

### Change the effort level

For some models, such as Claude Opus 5, you can choose how much reasoning the model does before it responds. Higher effort can produce better results on complex tasks, but responses take longer.

To change the effort level:

1. Open the model selector.
2. Select **Effort**.
3. Select **Low**, **Medium**, or **High**.

The selector shows the active effort level next to the model name. If you don’t choose a level, CoCo uses the model’s default.

Not every option lets you choose a level:

- For Auto options, the **Effort** row shows **Automatically set**.
- For models where the provider sets the effort level, the **Effort** row shows **Set by the provider for this model**.

CoCo saves your effort level for each chat, along with the selected model. You can also choose an effort level from the message box on the Snowsight home page. That choice applies to the chat that opens in the CoCo panel.

## Web search

An `ACCOUNTADMIN` must enable web search at the account level before CoCo can use it. This setting also enables web search for Cortex Agents and Snowflake CoWork. To enable it:

1. Navigate to **AI/ML > Agents**.
2. Select **Settings**.
3. Select the toggle next to **Web search** to enable the feature, as shown below.

![CoCo web search toggle](/static/images/cortex-code/enable-websearch.png)

Snowflake will process your inputs according to the [Snowflake Privacy Notice](https://www.snowflake.com/en/legal/privacy/privacy-policy/#2) (§2).
Web search may not be used for the purpose of redistributing or creating a competing web search service.

## Example prompts

You can interact with CoCo using natural language prompts. In your prompts, provide the context needed to generate accurate results (for
example, the database, schema, and the objects you want to work with). For the most reliable results across environments, use fully qualified object names.

The following examples show typical ways to request code generation, optimization, and administrative insights.

**Access and permissions**

| Use case | Example prompt |
| --- | --- |
| Access discovery | “What databases do I have access to?” |
| Security auditing | “Find all tables that have PII in them.” |

Expand

Show lessSee more

**Data discovery**

| Use case | Example prompt |
| --- | --- |
| Tag discovery | “List every table tagged PII = TRUE in ANALYTICS\_DB.” |
| Lineage and tagging | “Show the lineage from RAW\_DB.ORDERS to downstream dashboards.” |
| Metadata search | “Where can I find tables related to customer churn and subscription status?” |
| Snowflake Marketplace discovery | “Find listings on Snowflake Marketplace that provide weather data for North America.” |
| Internal Marketplace discovery | “Show me organizational listings from the Internal Marketplace that contain customer sales data.” |

Expand

Show lessSee more

**SQL development and optimization**

| Use case | Example prompt |
| --- | --- |
| Logic explanation | “What does this SQL script do?” |
| Generation | “Write a query for top 10 customers by revenue and a 7-day moving average.” |
| Query refinement | “Update the top performers query to show the top 100.” |
| Performance optimization | “Explain why this query is slow and optimize it.” |
| Data synthesis | “Generate synthetic data for 30 days of sales for an e-commerce site in the SAMPLESDATA.SALES table.” |

Expand

Show lessSee more

**Infrastructure and cost management**

| Use case | Example prompt |
| --- | --- |
| Resource monitoring | “Which 5 service types are using the most credits? Show me a visualization and how to reduce costs.” |

Expand

Show lessSee more

**Machine learning and engineering pipelines**

| Use case | Example prompt |
| --- | --- |
| Notebooks (EDA and machine learning) | “Build me a notebook for a customer churn prediction use case using pandas for data handling, matplotlib and seaborn for EDA and visualization, and scikit-learn for preprocessing, model training (logistic regression and a tree-based model), evaluation, and interpretation, with clear markdown explaining business impact and results.” |
| Deep learning | “Create a new notebook and build a CNN for the MNIST dataset.” |
| Pipeline engineering | “Create a dbt project to transform raw sales data.” |
| One-time file load | “Load the CSV files on @RAW\_DB.PUBLIC.ORDERS\_STAGE into a new table ORDERS. This is a one-time load.” |
| Continuous file ingestion | “Continuously ingest data from s3://my-bucket/events/ into RAW\_DB.PUBLIC.EVENTS.” |

Expand

Show lessSee more

**Semantic model integration (Cortex Analyst)**

| Use case | Example prompt |
| --- | --- |
| Semantic queries | “Use the @models/revenue.yaml semantic model to answer ‘What was revenue last month?’” |
| Model debugging | “Identify errors in my semantic model at @models/revenue.yaml” |

Expand

Show lessSee more

## Security and access

CoCo operates within your Snowflake account’s existing authentication and role-based access controls (RBAC). It does not store or
modify your credentials and only performs actions permitted by the active role.

CoCo starts a session using your active role in Snowsight, the role you select in the user
menu in the lower-left corner. If you need to perform actions that require a different
role, you can ask CoCo to change roles during the session (for example, “switch to the SYSADMIN role”).

Note

If CoCo returns a permissions error, verify that your active role has the required privileges. Switch
to a role that has those privileges in the user menu, or ask CoCo to use a specific role for the
current session.

## CoCo in Workspaces

You can access CoCo through the assistant panel integrated into Snowsight. CoCo processes requests in the context of
the active code or environment, or general Snowflake knowledge.

To use the CoCo agent in Workspaces:

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Projects** » **Workspaces**.
3. Open a workspace containing the relevant file (for example, an existing SQL file).
4. Select the **CoCo** icon at the bottom-right of the workspace.
5. Enter a prompt or ask a question using natural language. Type `@` to search for and add catalog objects (such as tables, schemas, or views) as inline context. See [Example prompts](#label-cortex-code-example-prompts) for ideas.
6. Review the output. CoCo provides an answer, suggested code, or a modified query.
7. For coding tasks, CoCo may display a comparison view highlighting insertions and deletions. Review the suggested changes and apply them directly to the script.
8. Use subsequent prompts to refine the code, convert the file to a different object type (like a notebook or semantic view), or integrate advanced functions like AI SQL.

### Customize CoCo in Workspaces with AGENTS.md and Agent Skills

[AGENTS.md](http://Agents.md) is a simple, open format for guiding coding agents.

Create an AGENTS.md file to provide persistent instructions that CoCo will automatically include in every conversation. Copy it to
the root directory of your workspace for personalized instructions that apply to conversations with CoCo about your project.

## Skills

Skills extend CoCo with specialized capabilities that can be invoked by typing `/` in the message box.

### Built-in skills

Snowflake provides built-in skills that are available from any page in Snowsight. Type `/` to see and select from the available skills. The list of built-in skills evolves as feature teams add new skills to Snowsight.

### Personal skills

You can create your own skills in a workspace to tailor CoCo to your specific workflows.

To add a personal skill, use any of the following options in the workspace:

- **Upload Skill File(s)**
- **Upload Skill Folder(s)**
- **+ Create Skill**

Personal skills are stored in the `.snowflake/cortex/skills` directory of the workspace and can be invoked by typing `/` in the message box.

Note

Personal skills can only be accessed from the workspace where they were created. They are not available when using a different workspace or when outside of a workspace.

To learn more, including how to share skills, see [Skills and Plugins](/user-guide/cortex-code/cortex-code-snowsight/skills-and-plugins).

## CoCo in Notebooks

Leveraging CoCo helps you explore data, write and edit queries and code, visualize insights, and explain results seamlessly in
[Notebooks in Workspaces](/user-guide/ui-snowsight/notebooks-in-workspaces/notebooks-in-workspaces-overview), accelerating end-to-end data science and machine learning development.

CoCo in Notebooks can:

- Create and manage notebooks in the Workspaces directory
- Add, remove, and reorder SQL, Python, and Markdown cells
- Edit code using up-to-date pre-installed packages and proper notebook syntax (for example, cell referencing)
- Generate code for visualizing data using matplotlib, seaborn, plotly, and altair
- Run an entire notebook or specific cells

Try out these [example prompts](#label-cortex-code-example-prompts).

## CoCo agent for dbt Projects on Snowflake

CoCo supports transformation workflows that span the full dbt lifecycle:

- Explore raw source data and infer relationships
- Scaffold staging and intermediate models
- Build multi-model DAGs and metrics
- Add data quality tests and incremental logic
- Run dbt commands
- Generate and maintain project documentation
- Inspect the files of deployed dbt project objects for exploration and debugging

Using natural language prompts, the CoCo agent helps you explore data, author dbt models, add tests, optimize performance, and generate
documentation through iterative feedback.

It reduces day-to-day data engineering work by automating boilerplate SQL, dependency management, testing, and documentation, while preserving
control over project structure and logic.

### Example prompts for dbt Projects

The CoCo agent supports both new and experienced dbt users. New users can explore newly onboarded Bronze-layer data, infer schemas, and
scaffold staging models to establish a clean foundation. Experienced users can build complex data marts with incremental fact models, robust
testing, and auto-generated documentation, while iterating quickly through validation cycles.

The following scenarios illustrate common ways to use CoCo with dbt Projects.

| Use case | Context | Example prompt |
| --- | --- | --- |
| Explore sources | Understand raw data schemas and relationships before modeling. | “List all source tables in the bronze layer and summarize key columns, data types, and likely primary keys. Propose staging models for each source.” |
| Prototyping | Creating multi-model logic and DAGs. | “Create models to compute daily profitability by truck and location. Generate the DAG and propose dependencies.” |
| Data Quality | Adding tests to `schema.yml`. | “Add not\_null and accepted\_values tests to key dimensions. Suggest uniqueness tests for IDs based on inferred keys.” |
| Incremental Logic | Optimizing model performance. | “Convert the main fact model to an incremental model partitioned by order\_date, with merge behavior for late-arriving data.” |
| Documentation | Reducing maintenance overhead. | “Generate docs for the project and draft descriptions for new models and key columns based on source context.” |

Expand

Show lessSee more

## CoCo, Snowflake CoWork, and legacy Copilot

While CoCo supports a broad range of coding and administrative tasks, it is distinct from standalone coding agents and other specialized
AI systems within Snowflake.

The following table summarizes key differences between CoCo, Snowflake CoWork, and the [legacy Copilot experience](/user-guide/snowflake-copilot).

| Feature | CoCo | Snowflake CoWork | Snowflake Copilot (legacy) |
| --- | --- | --- | --- |
| Use case | Supports development and operational workflows in Snowflake, including authoring SQL, exploring data assets, and performing administrative tasks. | Provides a natural language interface for asking complex questions about data and receiving analysis-focused responses. | Previous iteration of CoCo for documentation help and basic SQL assistance. |
| Primary integration | Integrated directly into Snowsight and Workspaces. Provides context-aware assistance within the active workspace. | Accessed through the Snowflake CoWork UI and Cortex Agents API, enabling natural language interaction for insights and recommendations. | Separate copilot for SQL and UI assistance. |
| Scope of tasks | Supports SQL authoring, data exploration, documentation search, and account administration. | Focuses on question answering, data insights, and analysis-driven responses. | Limited SQL and UI assistance. |
| Key capabilities | Generates and modifies SQL code, reviews changes using a diff view, and explains existing code. | Analyzes data, generates summaries, and assists with natural language interactions. | Contextual SQL suggestions and limited help features. |
| Design focus | Provides a unified AI interface across coding, documentation, and administrative workflows. | Delivers conversational insights and query assistance for data understanding. | Deprecated in favor of CoCo. |

Expand

Show lessSee more

## Use CoCo on mobile

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

CoCo is available as a mode in the Snowflake mobile app on iOS and Android, so you can keep
working on CoCo sessions away from your laptop. For download, sign-in, and what the app shows, see
[Snowflake mobile app](/user-guide/snowflake-cortex/snowflake-cowork#label-snowflake-mobile-app).

If you previously installed the standalone Snowflake CoCo app, delete it and install Snowflake.

The following aren’t supported on mobile:

- MCP server connections
- Remote Control

## Legal notices

Where your configuration of Cortex Code uses a model provided on the
[Model and Service Pass-Through Terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/ai-features/model-pass-through-terms/),
your use of that model is further subject to the terms for that model on that page.

The data classification of inputs and outputs are as set forth in the following table.

| Input data classification | Output data classification | Designation |
| --- | --- | --- |
| Usage Data | Customer Data | Covered AI Features [[1]](#footnote-1) |

Expand

Show lessSee more

[1]
Represents the defined term used in the AI Terms and Acceptable Use Policy.

For additional information, refer to [Snowflake AI and ML](/guides-overview-ai-features).
