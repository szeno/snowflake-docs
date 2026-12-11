# Scope and build a Cortex Sense object

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Define the scope to choose what knowledge goes into a Cortex Sense object. You can include Snowflake sources alongside external metadata brought in through Horizon Catalog connectors. Connecting a tool makes its metadata available for selection; it doesn’t automatically include every connected object in the Cortex Sense object.

Start with the business questions the Cortex Sense object should answer. For “What were net sales last quarter?”, include the sources that explain the metric, relevant transactions, and reporting period. Review the proposed selection, refine it, and confirm the build when the scope matches your intended domain.

![Animated illustration of a scope being reviewed and used to build a Cortex Sense knowledge graph.](/static/images/user-guide/cortex-sense/create-and-index.webp)

This illustration shows scope guiding a background build. CoCo manages the scope file for you; keeping a copy of `scope.yaml` is optional and can help you recreate the Cortex Sense object later.

Follow this guide to choose scope, build, and check an answer. For a shorter first-time walkthrough, use [Getting started](/user-guide/snowflake-cortex/cortex-sense/get-started).

For an existing Cortex Sense object, jump to [change the scope](#label-cortex-sense-change-scope), [save scope for future recreation](#label-cortex-sense-save-scope), [retry a failed build](#label-cortex-sense-cancel-or-retry-build), or the [CLI tab reference](#label-cortex-sense-cli-tab-reference).

## Before you begin

Use an account with [Cortex Sense access](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits#label-cortex-sense-account-eligibility) and a role with `SNOWFLAKE.CORTEX_SENSE_BUILDER`. Only `ACCOUNTADMIN` can grant that database role. The builder role also needs access to the metadata it reads. See [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership).

Open your preferred Snowflake CoCo surface and confirm that its active account and role match the account and builder role you want to use.

CLI connection settings

Open `/settings` and point both **Inference Connection** and **SQL Connection** at that account and role.

During setup, CoCo asks which database and schema to use for the Cortex Sense object. Choose the location deliberately; see [Where a Cortex Sense object is stored](/user-guide/snowflake-cortex/cortex-sense/manage-objects#label-cortex-sense-context-location).

Before discovery, [connect any external knowledge sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources) and verify the builder can read their metadata. You can start with Snowflake sources alone and add others later.

## Describe the business domain

Choose the entry point for your CoCo surface:

| Client | Start a build |
| --- | --- |
| CoCo CLI | Type `/sense`, choose **+ Start a new Cortex Sense object**, and follow the prompts. |
| [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop) | Open `/sense` to begin setup. |
| CoCo in Snowsight | Use the `/context-builder` skill to build, manage, and query Cortex Sense objects. |

Expand

Show lessSee more

Snowsight currently provides a skill-based workflow without a dedicated Sense UI. See [client availability](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits#label-cortex-sense-entry-points) for details. The source-selection decisions apply across all three surfaces; CLI-specific controls are identified where they appear.

Describe the domain and the questions you want it to support. For example:

```
I want a Cortex Sense object for sales that can answer "What were net sales last quarter?"
Help me find the sources that define net sales, how returns are handled,
and the reporting calendar we use.
```

Use your own business question and source names. CoCo proposes sources available in your account; review them against the goal before starting the build.

## Review the proposed scope

CoCo scans the account and proposes sources for you to review. This CLI example shows a proposed sales scope; review the same source choices in your chosen surface:

```
Domain — sales · proposed from a fresh scan
────────────────────────────────────────────────────────
Tables               SALES.CORE.* (~40)
                     ORDERS, ORDER_ITEMS, PRODUCTS, CUSTOMERS, …
                     SALES.ANALYTICS.* (~17)
Dashboards           2 Streamlit apps
                     REVENUE_DASHBOARD · SELLER_PERFORMANCE
External dashboards  Tableau (via Horizon Context) · 3 workbooks
Semantic views       REVENUE_SV, DELIVERY_SV
Tags                 CERTIFICATION_STATUS (2 in scope)
────────────────────────────────────────────────────────
type to refine — or: help · deeper · looks good
```

For the net sales question, check that the selected sources explain the sales amount, treatment of returns, and reporting period. Include the sales dbt project or trusted dashboard if it supplies those definitions.

Refine the selection in plain language. For example:

- Include the `MARKETING.LEADS` schema.
- Exclude staging and test objects.
- Include the Weekly Sales Overview workbook from Tableau.
- Include the sales dbt project.

Objects discovered through a connected tool appear marked `(via Horizon Context)`, because Horizon Catalog connectors are part of [Horizon Context](/user-guide/snowflake-horizon/horizon-context). Connect the tool and grant metadata access before scoping so those objects can be discovered. Connectors the builder can’t access won’t appear in initial discovery.

CoCo also asks about inputs it can’t detect, such as a dbt path or business documentation. Answer what’s useful and skip the rest. You can add more inputs later.

Check dependencies as well as the main sources. Dependencies outside scope stay excluded, so add one explicitly if the Cortex Sense object needs it to explain the question.

Cortex Sense records these choices in an internal `scope.yaml` file. You can build and manage Cortex Sense objects without handling the file; [saving it for future recreation is optional](#label-cortex-sense-save-scope).

## Build and inspect the Cortex Sense object

Indexing starts only after you confirm the scope:

```
> looks good
```

The build runs in the background and takes a few hours. While it runs, prepare questions to test and use `/context-builder` to submit facts you already know. For example:

```
ARR lives in ANALYTICS.MARTS.FACT_ARR.
```

For the initial build described here, the completed Cortex Sense object is live for the role that built it. It is stored as a `CORTEX SENSE` object, such as `<database>.<schema>."sales"`. No separate activation step is required to make that initial Cortex Sense object live. In CLI and Desktop, the **Activate** tab configures serving skills and agent connections. See [Ask and check a first question](#label-cortex-sense-ask-first-question) for the querying path on each surface.

For later rebuilds, the previous Cortex Sense object stays active during the build. When an [evaluation gate](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) is enabled, review the results and manually decide whether to publish the replacement.

## Check the build and Cortex Sense object

Inspect the Cortex Sense object’s build status and per-source progress before asking questions.

- **CLI or Desktop:** open `/sense`, select the Cortex Sense object, and inspect **Overview**.
- **Snowsight:** open `/context-builder`, identify the Cortex Sense object, and ask for its build status and source results.

CLI shortcut

Use `/sense <name>` to open a Cortex Sense object directly.

If an expected connector is missing, check the [initial discovery permissions](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources#label-cortex-sense-connector-metadata-access) and selected scope. A completed build is the starting point for checking answer quality.

## Ask and check a first question

Once the initial build is complete, use the Cortex Sense object to ask the question you started with. In CLI or Desktop, [prepare the Cortex Sense object’s serving skill](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco#label-cortex-sense-serving-skill) and follow its setup instructions. In Snowsight, use `/context-builder` and identify the Cortex Sense object.

For the sales Cortex Sense object, ask:

```
What were net sales last quarter?
```

Compare the result with a trusted sales report for the same period. Check that the answer uses your intended definition of net sales, treatment of returns, and reporting calendar. Ask for the supporting sources; [Inspect citations and verify answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations) explains how to investigate a difference.

## Save your scope for future recreation (optional)

Cortex Sense records the scope in an internal `scope.yaml` file. You can ask CoCo for this file whenever you want a saved description of what your Cortex Sense object is built from. Keeping a copy is entirely optional; you can build and manage Cortex Sense objects through CoCo without handling the file yourself.

A saved scope is useful if you want to recreate the Cortex Sense object from scratch later:

1. Ask CoCo for the Cortex Sense object’s `scope.yaml` file.
2. Save a copy. You can keep versions in your own Git repository to track changes to the scope over time.
3. When you want to recreate the Cortex Sense object, give CoCo the saved file and ask it to build a new Cortex Sense object starting from that scope.

The normal source-access and build requirements still apply. The file gives CoCo the starting scope for the new build.

## Change the scope later

Ask CoCo to review the sources selected for the existing Cortex Sense object, then add missing sources or change the selection. In CLI or Desktop, open `/sense` and review **Scope**. In Snowsight, use `/context-builder` and identify the Cortex Sense object whose scope you want to update. You can connect a tool after the first build and add its objects at that point.

Include rules apply again on rebuild: new objects that match a rule are added automatically, deleted source objects are removed, and dependencies outside scope stay excluded. Accepted feedback is preserved. Review broad rules when the domain changes so they continue to describe the sources you intend to include.

Connector wildcards and named dashboards behave differently as new objects arrive; see [When connector access changes](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-connector-access-changes). Ask CoCo to review the inclusion rules in the saved scope. You don’t need to edit `scope.yaml` yourself.

A running build keeps its starting scope. Scope changes are incorporated into the next build; scope exclusions also take effect immediately for queries. The next scheduled refresh reads the latest scope and inputs, skipping costly processing for unchanged inputs. You can also request a [manual rebuild](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-rebuild-after-changes). When an evaluation gate is enabled, the previous Cortex Sense object stays active until you publish the replacement.

If you keep a scope file for future recreation, ask CoCo for the updated file after refining the scope and save the version you want to retain.

## Retry a failed build

If a build fails, fix the reported source or access issue, then ask CoCo to rebuild the Cortex Sense object. See [build troubleshooting](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-build-running-or-failed).

## CLI tab reference

Open the Cortex Sense object with `/sense`. Use `Tab` to move between tabs and `?` to list the keys.

The CLI view has five tabs:

| Tab | What it shows |
| --- | --- |
| **Overview** | Build state, evaluation score, records waiting, and who has access. |
| **Scope** | Everything the object reads, grouped by kind. Exclusions appear under the rule they narrow. |
| **Inbox** | Feedback submitted to the Cortex Sense object and conflicting definitions that Cortex Sense found. `1` shows **Pending** and `2` shows **Resolved**; on feedback, `A` approves, `E` edits, and `X` rejects or removes. See [Review the Inbox and resolve conflicts](/user-guide/snowflake-cortex/cortex-sense/review-inbox). |
| **Accuracy** | `1` opens **Compare** to compare agent evaluations; `2` opens **Eval gate** to manage an existing gate. [Gate setup](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-setup) uses the `context-builder` skill. `Lift` is accuracy minus the pre-context baseline. |
| **Activate** | Options for using the Cortex Sense object in an agent or a CoCo serving skill. |

Expand

Show lessSee more

## Next steps

[Ask questions](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco), [add the Cortex Sense object to an agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent), [evaluate quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality), or [grant another role access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-grant-context-access).

After building and trying the Cortex Sense object, [choose a refresh schedule](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh) to keep it current and [understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls), including connector costs.
