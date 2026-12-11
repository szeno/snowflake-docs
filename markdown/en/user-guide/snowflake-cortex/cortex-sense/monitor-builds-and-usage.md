# Monitor builds and usage

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use Snowflake CoCo to check build and evaluation status, and Snowflake usage views to inspect recorded charges. These answer different questions: a usage row shows billed work, while build and gate results tell you whether a Cortex Sense object is ready to use.

For the billing model and the choices that affect spending, start with [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls). To inspect an existing Cortex Sense object or charge, choose a task from the following table:

| I want to… | Where to look |
| --- | --- |
| Check a build or refresh | [Inspect build status and source results in CoCo](#label-cortex-sense-build-and-evaluation-status). |
| Review a failed gate evaluation | [Inspect the gate result in CoCo](#label-cortex-sense-build-and-evaluation-status) and review the result email. |
| See overall Sense spend | [View spend in Snowsight](#label-cortex-sense-spend-in-snowsight) or [query usage totals](#label-cortex-sense-overall-spend). |
| Check spending against a budget | [Compare budget spending with Sense usage](#label-cortex-sense-budget-spending). |
| Attribute credits to a Cortex Sense object, build, or model | [Find Cortex Sense object totals](#label-cortex-sense-cost-per-context), then [inspect a build](#label-cortex-sense-inspect-a-build). |
| Understand why build usage is labeled `INFERENCE` | [Distinguish build usage from query usage](#label-cortex-sense-build-vs-query-usage). |
| Measure agent or CoCo request usage | [Inspect agent and CoCo usage](#label-cortex-sense-agent-and-coco-usage). |

Expand

Show lessSee more

## Check build and evaluation status

Identify the Cortex Sense object you want to inspect, then check its build status and source results. If it uses an evaluation gate, check its results and confirm that the rebuilt version was published; completing an evaluation doesn’t publish the version automatically.

- **CLI or Desktop:** open `/sense` and select the Cortex Sense object. Use **Overview** for build status and source results. For gate results, use the [gate management entry point](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-management) supported by your client, or ask the `context-builder` skill.
- **Snowsight:** open `/context-builder`, identify the Cortex Sense object, and ask for its build status, source results, or evaluation gate result.

CLI shortcut

Use `/sense <name>` to open the Cortex Sense object directly.

While a rebuilt Cortex Sense object awaits publication, the previous Cortex Sense object remains active and refreshes continue. Cortex Sense sends one email per version when its evaluation result is ready; reruns don’t send another email. Email goes to the Cortex Sense object’s Cortex Sense contact, including one inherited from its schema or database, or to the account’s `ACCOUNTADMIN` users if no contact is found. See [notifications](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-notifications) and [evaluation recovery](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-failed-gate).

For a build that is still running or has failed, use [build troubleshooting](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-build-running-or-failed) to inspect the reported issue or retry a failed build. Billing records alone don’t establish that the replacement was published.

## Distinguish build usage from query usage

`CORTEX_SENSE_USAGE_HISTORY` reports model work used to build and refresh Cortex Sense objects. A row with `CONSUMPTION_TYPE = 'INFERENCE'` records model inference performed during that work, including an initial build. Its size or position in a result doesn’t make it an agent query charge.

A Sense lookup made by an agent or CoCo has no separate Sense query charge outside regular input token use for that agent or CoCo. The agent or CoCo service records its request usage separately. Use [agent and CoCo usage](#label-cortex-sense-agent-and-coco-usage) to investigate those costs alongside the Sense build charges.

## View spend in Snowsight

You can view Cortex Sense spending in Snowsight’s new Consumption experience.

1. In Snowsight, open the **Consumption** page.
2. Use the toggle on the right side of the page to enable the new experience.
3. Choose the reporting period and filter the service type to **CORTEX SENSE**.

## Query overall Sense spend

For hourly totals, query [METERING\_HISTORY](/sql-reference/account-usage/metering_history) with `SERVICE_TYPE = 'CORTEX_SENSE'`. For daily totals, use [METERING\_DAILY\_HISTORY](/sql-reference/account-usage/metering_daily_history) with the same filter.

## Find the cost of each Cortex Sense object

Start with totals by Cortex Sense object to identify where credits are being spent, then inspect individual builds for the Cortex Sense object you want to investigate.

Use `SNOWFLAKE.ACCOUNT_USAGE.CORTEX_SENSE_USAGE_HISTORY` for build and refresh detail. Your role needs access through the `SNOWFLAKE.USAGE_VIEWER` or `SNOWFLAKE.USAGE_ADMIN` database role. Permission to query a Cortex Sense object doesn’t by itself grant access to account usage.

The view retains 12 months of history and can lag by up to four hours. Rows are grouped by hour, Cortex Sense object, build, model, consumption type, inference region, user, and role. The current hour can change as usage arrives.

This query lists Cortex Sense objects and their Sense credits over the last 30 days:

Copy code

```
SELECT
  CORTEX_SENSE_ID,
  CORTEX_SENSE_NAME,
  METADATA:database_name::VARCHAR AS DATABASE_NAME,
  METADATA:schema_name::VARCHAR AS SCHEMA_NAME,
  COUNT(DISTINCT BUILD_ID) AS BUILDS,
  SUM(TOKEN_CREDITS) AS CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_SENSE_USAGE_HISTORY
WHERE USAGE_HOUR >= DATEADD('day', -30, CURRENT_TIMESTAMP())
GROUP BY 1, 2, 3, 4
ORDER BY CREDITS DESC;
```

The result lists the Cortex Sense objects with the highest Sense credits first, alongside the distinct builds visible in the reporting window. Find the object by its `CORTEX_SENSE_NAME`, database, and schema, then use its `CORTEX_SENSE_ID` in the next query to distinguish it from objects with the same name in other schemas.

## Inspect a build

Replace `<context_id>` with the ID of the Cortex Sense object you want to inspect. If you don’t have the ID, use the [Cortex Sense object totals query](#label-cortex-sense-cost-per-context) to find it. This query groups the last 30 days of usage by build, model, and consumption type:

Copy code

```
SELECT
  BUILD_ID,
  MODEL_NAME,
  CONSUMPTION_TYPE,
  MIN(START_TIME) AS FIRST_METERED_CALL,
  MAX(END_TIME) AS LAST_METERED_CALL,
  SUM(TOKENS) AS TOKENS,
  SUM(TOKEN_CREDITS) AS CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_SENSE_USAGE_HISTORY
WHERE CORTEX_SENSE_ID = <context_id>
  AND USAGE_HOUR >= DATEADD('day', -30, CURRENT_TIMESTAMP())
GROUP BY 1, 2, 3
ORDER BY FIRST_METERED_CALL DESC, CREDITS DESC;
```

A build can produce multiple rows across hours, models, and consumption types. Use `BUILD_ID` to group the rows belonging to one run, then sum their `TOKEN_CREDITS` to get its recorded credits within the reporting window. The first or largest row isn’t a reliable measure of the initial build’s cost. If usage rose after a scope change, compare the build counts, tokens, and model mix.

A reporting window can omit part of a build. Extend the window to include all of its metered calls before treating the sum as the complete recorded credits for that build. The timestamps describe metered calls, not the build’s full wall-clock duration.

There is no field distinguishing an initial build from a refresh. The earliest build in the available history is only the earliest **billed build you can see**. Builds outside the available history or your query window won’t be included.

## Interpret the metrics

Use these fields to move from a spending total to the work that produced it:

| Field | Use it for |
| --- | --- |
| `USAGE_HOUR` | Aligning hourly usage and reporting windows. |
| `CORTEX_SENSE_ID`, `BUILD_ID` | Identifying the Cortex Sense object and build. |
| `MODEL_NAME` | Comparing model contributions to usage. |
| `CONSUMPTION_TYPE` | Identifying the model operation performed during building, such as `INFERENCE`. |
| `TOKEN_CREDITS`, `TOKENS` | Total credits and tokens for the row. |
| `TOKENS_GRANULAR`, `CREDITS_GRANULAR` | Input, output, cache-read, and cache-write breakdowns. |
| `METADATA` | Database, schema, user, role, inference region, and model-call count. Some attribution fields can be null. |

Expand

Show lessSee more

`CORTEX_SENSE_USAGE_HISTORY` breaks down the same Sense charges summarized in `METERING_HISTORY`. **Don’t add the two totals together.** To reconcile them, use the same period and match `USAGE_HOUR` to `START_TIME` and `CORTEX_SENSE_ID` to `ENTITY_ID`, with the metering service filter applied. Allow for each view’s latency.

## Compare budget spending with Sense usage

After [setting up a budget](/user-guide/snowflake-cortex/cortex-sense/resource-budgets), compare its spending history with the Sense usage view for the same Cortex Sense objects and UTC reporting period. The budget reports spending by service and day; the usage view helps you identify the Cortex Sense objects and builds behind those totals.

The following example checks December 2026. Replace the dates, budget name, and `<context_id>` with the month and Cortex Sense object you want to inspect. Use the [Cortex Sense object totals query](#label-cortex-sense-cost-per-context) to find the object by name, database, and schema, then copy its ID. Filtering only by name can combine Cortex Sense objects with the same name in different schemas.

Copy code

```
SET budget_month_start = '2026-12-01 00:00:00 +00:00'::TIMESTAMP_TZ;
SET budget_month_end = '2027-01-01 00:00:00 +00:00'::TIMESTAMP_TZ;

CALL cost_mgmt.budgets.sales_sense_budget!GET_SPENDING_HISTORY(
  TIME_LOWER_BOUND => $budget_month_start,
  TIME_UPPER_BOUND => $budget_month_end
);
```

Compare the `CORTEX_SENSE` credits in the result with the same period in the usage view:

Copy code

```
SELECT
  CORTEX_SENSE_ID,
  CONSUMPTION_TYPE,
  SUM(TOKEN_CREDITS) AS CREDITS
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_SENSE_USAGE_HISTORY
WHERE CORTEX_SENSE_ID = <context_id>
  AND USAGE_HOUR >= $budget_month_start
  AND USAGE_HOUR < $budget_month_end
GROUP BY 1, 2;
```

Sum the consumption types for the Cortex Sense object total. `INFERENCE` and `EMBEDDING` describe model operations during builds and refreshes, rather than separate agent requests. If the budget includes multiple Cortex Sense objects, include all of their IDs in the usage query. A matching tag on another resource can also add spending to the budget, so compare the `CORTEX_SENSE` service rows rather than the entire budget total.

Allow for tag propagation, budget refresh, and the usage view’s reporting delay before comparing recent records. Tag-based budgets can backfill usage for the current month; directly added resources follow different first-month rules. See [Spending limit and time interval](/user-guide/budgets#spending-limit-and-time-interval) and inspect the actual reporting window before expecting totals to match.

Budget spending and `CORTEX_SENSE_USAGE_HISTORY` describe the same Sense charges at different levels of detail. Don’t add their totals together. For missing rows or notifications, see [budget troubleshooting](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-budget-troubleshooting).

## Inspect agent and CoCo usage

Use the usage records for the service that answered the question. They describe request consumption separately from the model work used to build the Cortex Sense object. The following views record usage for each workload:

| Workload | Where to inspect usage |
| --- | --- |
| Sense builds and refreshes | `SNOWFLAKE.ACCOUNT_USAGE.CORTEX_SENSE_USAGE_HISTORY`; use the [Cortex Sense object and build queries](#label-cortex-sense-cost-per-context) earlier in this topic. |
| Cortex Agents and CoCo | [CORTEX\_AGENT\_USAGE\_HISTORY](/sql-reference/account-usage/cortex_agent_usage_history). |
| CoWork | [SNOWFLAKE\_COWORK\_USAGE\_HISTORY](/sql-reference/account-usage/snowflake_cowork_usage_history_view). |

Expand

Show lessSee more

Cortex Agent traces can show when the Sense tool was called and its latency. Customer-visible request usage doesn’t isolate the tokens or credits attributable to that tool. Comparing agents on the same questions measures the overall difference in request usage, not a separate per-tool charge.

The [AI cost management and governance guide](/user-guide/snowflake-cortex/ai-func-cost-management) covers other service-specific views. Check each view’s scope before combining records so you don’t count the same work twice.

## Monitor across accounts

For organization reporting, use `SNOWFLAKE.ORGANIZATION_USAGE.CORTEX_SENSE_USAGE_HISTORY`. It adds account information and is a premium Organization Usage view, available through the `ORGANIZATION_USAGE_VIEWER` database role. Keep account identity alongside `CORTEX_SENSE_ID`, because Cortex Sense object IDs are local to an account. The earlier examples use Account Usage for a single account.

## Investigate missing or unexpected usage

- **An external source still looks stale:** check the connector collection and Sense refresh separately. Connectors collect metadata every 24 hours; each Sense refresh uses what is available. A faster Sense schedule doesn’t speed up collection. See [refresh schedules](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh).
- **Recent build has no rows:** allow for the four-hour reporting delay, then check the account, role, Cortex Sense object ID, and time window.
- **Credits increased:** compare build counts, scope changes, models, and tokens. Check evaluation and consuming-service charges separately.
- **User or role is blank:** attribution can be unavailable for system processing, and role fields can be empty. Use the Cortex Sense object and build IDs; a blank attribution field doesn’t mean the usage is unbilled. These billing fields don’t provide a complete record of who created a Cortex Sense object.
- **A query has no Sense usage row:** the Sense lookup itself has no separate query charge. Inspect the agent or CoCo usage instead.

For unresolved discrepancies, provide your account team with the Cortex Sense object ID, build ID, time window, and relevant results. See [Troubleshoot Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/troubleshoot).

## Related guides

- [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls)
- [Keep a Cortex Sense object up to date](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date)
- [Evaluate answer quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality)
