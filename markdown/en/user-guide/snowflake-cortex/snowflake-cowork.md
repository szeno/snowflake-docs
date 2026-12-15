# Overview of Snowflake CoWork

Snowflake CoWork is a ready-to-use agentic application with an intuitive, conversational interface
that helps business users discover and act on deep insights. It lets users interact with their
structured and unstructured enterprise data using natural language. Snowflake CoWork uses
AI-powered “data agents” to:

- Understand questions
- Perform analysis
- Generate trusted insights
- Take action

It bridges the gap between valuable enterprise data and the people who need it, empowering users
to move beyond stale dashboards and rigid reports. Users are empowered to find answers independently,
reducing their reliance on data teams. Insights are trustworthy with full traceability, while
respecting Snowflake’s robust security and governance policies.

## Key capabilities

Business users are often stuck navigating stale dashboards that can’t keep up with their questions
and waiting on data teams for answers. Snowflake CoWork solves this with the following capabilities:

- **Natural language interaction**: An intuitive, conversational interface allows users to ask
  questions using natural language and receive deep insights.
- **Unified data access**: Analyzes both structured and unstructured data from enterprise sources.
- **Deep, trustworthy insights**: Breaks down questions and chooses the best tools to deliver
  accurate, actionable insights. Provides traceability to source data
  and queries, while “Verified Answers” allow data teams to add trusted responses.
- **Built-in visualization**: Instantly generates and customizes charts to help visualize trends
  and patterns, with clear explanations about how each chart was created. The agent determines
  whether data is best shown as a chart or table based on the query type. Trends and comparisons
  render as visualizations, while detailed lookups return tables. Snowflake CoWork supports
  most [Vega-Lite](https://vega.github.io/vega-lite/examples/) chart types, including
  area charts, heatmaps, box plots, dual-axis and layered charts, faceted small-multiple charts,
  error bars, and text annotations, in addition to bar, line, pie, and scatter charts. For
  geographic results, it can also draw interactive maps (preview) of latitude and longitude points, H3
  hexagons, and `GEOGRAPHY` or `GEOMETRY` shapes. Users can customize Vega-Lite chart preferences
  through agent instructions, including default chart types, colors, and formatting rules. For
  more information, see [Customize charts in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/chart-customization)
  and [Geospatial maps in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/maps).
- **Artifacts**: Save charts, tables, and maps to revisit an analysis, or share a conversation as a snapshot. For these workflows, see [Chart and Thread artifacts in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/artifacts). For the common artifact types, ownership, and sharing model, see [Snowflake Artifacts](/user-guide/snowflake-artifacts).
- **Automations**: Turn a one-time report into a recurring one that re-runs your question with fresh data and emails you the results. Set up and manage automations conversationally or from the **Automations** tab. For more information, see [Automations in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/automations).
- **User skills**: Codify a repeatable workflow once, then reuse it explicitly with `/` or from the Skills menus, or implicitly when your conversation matches the skill. Create skills conversationally, from the **+** menu (**Create new**), or by uploading a skill folder. For more information, see [User skills in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/user-skills).
- **Document generation**: Turn analysis into PDF documents, Word documents, PowerPoint presentations, and HTML reports you can view inline. Upload a PowerPoint template to match your organization’s style, or customize behavior with a user or agent skill. Requires the [code execution tool](/user-guide/snowflake-cortex/cortex-agents-code-execution-tool) on the associated agent. For more information, see [Document generation in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/document-generation).
- **Seamless governance**: Automatically inherits and respects all existing Snowflake data governance
  controls, including row-access policies and column-level security.
- **Full administrative control**: Administrators can use existing identity providers to give teams
  access only to Snowflake CoWork, making sure users only interact with the data experiences built
  for them.

### Snowflake mobile app

The Snowflake mobile app is available on iOS, including iPad, and on Android. It includes Snowflake CoWork and, for CoCo users, CoCo. Android support is in Public Preview. Snowflake CoWork on iOS is generally available.

On mobile, Snowflake CoWork supports chat, agents, file and image attachments, voice input, citations, and role and warehouse selection. For CoCo on mobile, including what isn’t supported, see [Use CoCo on mobile](/user-guide/cortex-code/cortex-code-snowsight#label-use-coco-on-mobile).

#### Get the app

Download the app from the [App Store](https://apps.apple.com/us/app/snowflake-cowork/id6755540372) or [Google Play](https://play.google.com/store/apps/details?id=com.snowflake.ai).

#### Sign in

Enter your account identifier and sign in the same way you do in Snowsight, including SSO. You can also scan the sign-in QR code in Snowsight.

#### Who sees what

The app shows the same products that you have on the web. Installing the app doesn’t grant new access.

| If you have this on web | You see this in the app |
| --- | --- |
| Snowflake CoWork only | Snowflake CoWork |
| CoCo only | CoCo |
| CoCo and a Snowflake CoWork object set up for you | Both |

Expand

Show lessSee more

If you see both, switch between them from the dropdown at the top of the side menu.

#### Sessions

Chats and CoCo sessions are stored with your account, so they also appear in Snowsight. Signing out of the app clears locally cached chats, artifacts, and credentials from the device.

#### For administrators

Access follows the same access you have on the web. Existing roles, row access policies, and column-level security apply the same way they do in Snowsight. Billing uses the same consumption model as other Snowflake CoWork and CoCo surfaces. There’s no separate charge for mobile. To turn off CoCo on mobile for an account, contact Snowflake Support. You can also manage installs through your mobile device management (MDM) tool.

### Additional UI options

Snowflake CoWork offers the following additional options for users from the UI:

#### User memory

User memory lets Snowflake CoWork remember preferences you ask it to save and use them in later
conversations. For example, you can ask, “Remember that I prefer concise answers.” User memory
applies only to interactions in Snowflake CoWork, not to direct calls to agents through the
[Cortex Agent API](/user-guide/snowflake-cortex/cortex-agents-rest-api).

In preview, agents can also learn preferences implicitly, without you asking them to remember. See
[Implicit user memory in Snowflake CoWork](/user-guide/snowflake-cortex/snowflake-cowork/user-memory).

To turn off user memory for yourself, open **Settings** > **Memories** in Snowflake CoWork and
turn off **Reference saved memories**. This setting applies only to your user and doesn’t delete
existing saved memories.

##### Turn off memory for an account or a user

An account administrator can turn off memory for the whole account or for individual users with the
[ENABLE\_AGENT\_MEMORY](/sql-reference/parameters#label-enable-agent-memory) parameter. This one parameter controls memory in
both CoCo and Snowflake CoWork. The default value is `TRUE`.

To turn off memory for all users in the account, run the following command:

Copy code

```
ALTER ACCOUNT SET ENABLE_AGENT_MEMORY = FALSE;
```

To turn off memory for one user, run the following command:

Copy code

```
ALTER USER jsmith SET ENABLE_AGENT_MEMORY = FALSE;
```

To turn memory back on, unset the parameter:

Copy code

```
ALTER ACCOUNT UNSET ENABLE_AGENT_MEMORY;
ALTER USER jsmith UNSET ENABLE_AGENT_MEMORY;
```

Note the following behavior:

- If the parameter is `FALSE` for the account or for the user, memory is off for that user. Setting the parameter to
  `TRUE` for a user doesn’t turn on memory when the parameter is `FALSE` for the account.
- When memory is off, the agent doesn’t save new memories and doesn’t use existing memories.
- Turning off memory doesn’t delete existing memories. When memory is turned back on, the agent can use them again.
- Users can still turn off memory for themselves with their own memory settings. Those settings can’t turn on memory
  when the parameter is `FALSE`.

#### Deep Research

Deep Research is an investigation mode for complex, open-ended questions that require multi-step
reasoning across your data. Instead of returning a single result, Snowflake CoWork decomposes the
question into multiple sub-investigations, runs them in parallel across your structured and
unstructured data, and synthesizes the findings into a structured report. Every claim in the
report is traced back to its source data and queries, so you can verify the reasoning and share
results with confidence.

Reach for Deep Research when you need to understand why something happened, when the answer likely
spans multiple tables or domains, or when you want a citable report you can hand to stakeholders.
Examples include questions like “Why has forecast accuracy been declining, and what’s driving the
variance?” or “Which customer segments show early churn signals, and what do they share?” For
specific lookups, quick metrics, or interactive follow-ups, the standard chat experience is faster
and better suited.

To start an investigation, select the **+** button in the message bar and choose **Deep Research**.
Investigations can take up to 10 minutes to complete. When the report is ready, it stays in context
for the rest of the thread, so follow-up questions such as “break that down by region” run as
standard chat turns without restarting the research.

If the agent has [web search](/user-guide/snowflake-cortex/cortex-agents-manage#label-cortex-agents-web-search)
enabled, Deep Research also researches the web as part of an investigation, alongside your data,
and cites web sources in the report. The web research runs separately from the data analysis and
has no access to your data. Without web search, investigations use only your data.

Deep Research compared to extended thinking

Deep Research and extended thinking solve different problems and can be used together. Extended
thinking is internal reasoning: the agent thinks harder on a single answer, validating SQL logic,
joins, and access controls before execution against the same tools and data. Deep Research is
agentic exploration: the agent runs an autonomous loop that cross-references structured tables,
unstructured data in stages, and external context to explain the *why* behind the numbers. You can
enable extended thinking during a Deep Research investigation to combine deeper reasoning with
wider exploration.

#### Extended thinking

By default, Snowflake CoWork agents balance speed and quality when answering questions.

If users have a complex question or want the agent to explore more options, they can enable
extended thinking in the chat window. With extended thinking, the agent will be more thorough, but
the process might take more time and use more tokens. This setting remains selected.

#### Zero-setup file upload

Snowflake CoWork supports uploading files directly in the chat interface to provide more
context for the agent. The agent can use the content of the files to answer questions and provide
insights.

When you upload a file, it is automatically saved in your user stage. The file is accessible within the same thread. Documents are automatically cleaned up when threads are deleted, either by the thread delete API or after the thread TTL (time to live) expires.

Snowflake CoWork supports the following file types for zero-setup file upload:

- Documents: `.pdf`, `.txt`, `.md`, `.docx`, `.doc`
- Spreadsheets: `.xlsx`, `.xls`, `.csv`
- Presentations: `.pptx`
- Code and data: `.json`
- Images: `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.bmp`, `.tiff`, `.tif`, `.webp`, `.heic`, `.heif`

Each file must be less than 50 MB, and users can upload up to 5 files.

If the document requires complex processing, the user’s default warehouse might be used to run
Snowpark code for the agent to better analyze and process the data.

Important

Uploaded documents are stored on a personal stage and treated as customer data, following the same data governance and access controls as other Snowflake data. Account administrators have standard access based on existing permissions.

## How it works

Snowflake CoWork combines multiple tools with the following architecture:

[![Describes the architecture of %sf-intelligence%, including the Cortex Agent API, the orchestrator, and the tools.](/static/images/snowflake-intelligence-architecture.png)](/static/images/snowflake-intelligence-architecture.png)

When a user asks a question in Snowflake CoWork, Cortex Agents turn
natural language into governed actions and answers. An interaction with Snowflake CoWork
follows this workflow:

1. **User input**: A user submits a natural language question. For example, “How are Q4 sales trending?”
2. **Cortex Agent API**: The question is routed to the [Cortex Agent API](/user-guide/snowflake-cortex/cortex-agents-rest-api), which powers Snowflake CoWork.
   Agents are AI models that can be connected to one or more semantic views, semantic models, Cortex
   search services, and tools. Agents reason through tasks, choose the right tools, deliver results
   in natural language, and take actions on your behalf. You can create, update, and deploy these
   high-quality agents directly inside your Snowflake environment. Agents integrate
   directly with Snowflake CoWork. For more information, see [Cortex Agents](/user-guide/snowflake-cortex/cortex-agents).
3. **Orchestration**: An LLM (the orchestrator) interprets intent, selects the right tools, and
   plans the sequence of actions. It may use one tool, chain several together, or decide that
   the question is out of scope.
4. **Tool execution**: Runs the tools selected by the orchestrator and returns results. You can
   integrate tools to give Snowflake CoWork access to structured and unstructured data, as well
   as existing functions and procedures. Cortex Agents support the following tool types:

   - **Cortex Analyst**: Create SQL queries from natural language, then run these queries on your
     semantic views for structured data with [Cortex Analyst](/user-guide/snowflake-cortex/cortex-analyst). Semantic views address the mismatch between how business
     users describe data and how it’s stored in database schemas. With semantic views, you can
     define business metrics and model business entities and their relationships. Cortex Agents
     use these semantic views to enhance data-driven decisions and provide consistent business
     definitions across enterprise applications. For more information, see
     [Overview of semantic views](/user-guide/views-semantic/overview).
   - **Cortex Search**: Search through your unstructured data to return relevant document text with [Cortex Search](/user-guide/snowflake-cortex/cortex-search/cortex-search-overview).
   - **Custom Tools**: Execute user-defined functions or stored procedures to perform actions.
5. **Reflection and response**: The orchestrator reviews and refines results, then generates
   the final answer, including summaries, tables, or charts, in the Snowflake CoWork UI.

## Cost considerations

To monitor spend for a Snowflake CoWork object and act when that spend crosses a threshold, use [resource budgets](/user-guide/snowflake-cortex/snowflake-cowork/cowork-resource-budgets). To enforce per-user credit limits for individual users, and optionally block users who reach their AI quota, use [per-user quotas](/user-guide/budgets/per-user-quotas).

## Legal notices

Where your configuration of Snowflake CoWork uses a model provided on the
[Model and Service Flow-down Terms](https://www.snowflake.com/en/legal/optional-offerings/offering-specific-terms/ai-features/open-source-model-flow-down-terms/),
your use of that model is further subject to the terms for that model on that page.

The data classification of inputs and outputs is as set forth in the following table.

| Input data classification | Output data classification | Designation |
| --- | --- | --- |
| Usage Data | Customer Data | Covered AI Features [[1]](#footnote-1) |

Expand

Show lessSee more

[1]
Represents the defined term used in the AI Terms and Acceptable Use Policy.

For additional information, refer to [Snowflake AI and ML](/guides-overview-ai-features).
