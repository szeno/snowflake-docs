# Set up budgets for Cortex Sense

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use a custom budget to track the credits used to build and refresh a Cortex Sense object and receive notifications when projected spending exceeds a threshold. Apply a tag to the Cortex Sense object, then add that tag and its value to the budget.

A budget’s spending limit doesn’t automatically stop builds or refreshes. Plan a response to alerts alongside the budget setup. For the full cost model, including agent requests and evaluations, see [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls).

## Before you begin

You need an existing Cortex Sense object and roles with the following access. The Cortex Sense object owner and a cost administrator can complete different parts of the setup:

- **Create the budget:** `SNOWFLAKE.BUDGET_CREATOR`, `CREATE SNOWFLAKE.CORE.BUDGET` on the budget schema, and `USAGE` on its database and schema.
- **Create and apply the tag:** `CREATE TAG` on the tag schema, then `APPLY` on the tag and `OWNERSHIP` on the Cortex Sense object, or the account-level `APPLY TAG` privilege. You also need `USAGE` on the relevant databases and schemas. See [Tagging privileges](/user-guide/object-tagging/work#label-object-tagging-approaches).
- **Configure the budget:** the budget’s `ADMIN` instance role, `USAGE` on the budget and tag databases and schemas, and `APPLYBUDGET` on the tag.
- **Read spending history:** a budget instance role and `SNOWFLAKE.USAGE_VIEWER`, with `USAGE` on the budget’s database and schema.
- **Receive email:** verified Snowflake email addresses for the recipients. The budget’s recipient list is separate from the Cortex Sense object contact used for evaluation results.

For grants and role setup, see [Budgets roles and privileges](/user-guide/budgets#label-budgets-roles-and-privileges). Permission to build or query a Cortex Sense object doesn’t grant permission to manage its budget.

## Choose the budget scope

The following example tracks the Cortex Sense object `analytics.contexts."sales"` using the tag/value pair `sense_context = 'sales'`. It stores the budget and tag in an existing schema, `cost_mgmt.budgets`. Replace these names and the email address with your own values; preserve the Cortex Sense object name’s case and quoting.

Use a distinct tag/value pair to track one Cortex Sense object. To track several Cortex Sense objects together, apply the same pair to each. A budget also includes other supported resources with a matching tag/value pair, so check where the tag is used before relying on the total.

Apply the tag directly to the Cortex Sense object. The source tables, dashboards, and other inputs in its build scope are separate resources. A budget scoped to the Cortex Sense object tracks `CORTEX_SENSE` build and refresh usage; it doesn’t automatically include agent requests, evaluation workloads, data-query warehouses, or external-provider charges.

## 1. Create a monthly budget

Create the budget and set its monthly spending limit in credits. The following 1,000-credit limit is an example, not an estimate of a Cortex Sense object’s cost:

Copy code

```
CREATE SNOWFLAKE.CORE.BUDGET cost_mgmt.budgets.sales_sense_budget();

CALL cost_mgmt.budgets.sales_sense_budget!SET_SPENDING_LIMIT(1000);
```

Budgets use a calendar month in UTC. The limit applies to the combined spending of the resources in scope, rather than to each build. For first-month behavior and historical usage, see [Spending limit and time interval](/user-guide/budgets#spending-limit-and-time-interval).

## 2. Associate the Cortex Sense object with the budget

Create the tag and apply it to the Cortex Sense object:

Copy code

```
CREATE TAG cost_mgmt.budgets.sense_context;

ALTER CORTEX SENSE analytics.contexts."sales"
  SET TAG cost_mgmt.budgets.sense_context = 'sales';
```

Add the tag/value pair to the budget:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!SET_RESOURCE_TAGS(
  [
    [(SELECT SYSTEM$REFERENCE(
      'TAG', 'cost_mgmt.budgets.sense_context', 'SESSION', 'APPLYBUDGET'
    )), 'sales']
  ],
  'UNION'
);
```

`UNION` includes resources matching any listed tag/value pair. This example sets the tags for a new budget. To add a tag to an existing budget without replacing its tag configuration, use [ADD\_RESOURCE\_TAG](/sql-reference/classes/budget/methods/add_resource_tag).

The Cortex Sense object must exist before you can tag it. Budget setup doesn’t prevent an initial build from incurring charges. After setup, [check recorded spending](#label-cortex-sense-verify-budget) to confirm which usage appears in the budget.

After applying the tag, you can also use [Snowsight to create a custom budget](/user-guide/budgets/custom-budget#create-a-custom-budget), select the tag/value pair, and configure notifications.

## 3. Configure notifications

Set the verified email address that should receive notifications, then choose a threshold:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!SET_EMAIL_NOTIFICATIONS(
  'costadmin@example.com'
);

CALL cost_mgmt.budgets.sales_sense_budget!SET_NOTIFICATION_THRESHOLD(80);
```

With this configuration, notifications begin when Snowflake predicts spending will exceed 80% of the monthly limit. For the example budget, that is projected spending above 800 credits. This setting doesn’t wait for actual spending to reach 800 credits.

Without an explicit threshold, notifications begin when projected spending is more than 10% above the limit, equivalent to a threshold of 110. For notification frequency, optional email integrations, and other destinations, see [Notifications for budgets](/user-guide/budgets/notifications).

## 4. Choose a refresh interval

A budget refresh retrieves consumption data for spending calculations. Check the current interval:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!GET_REFRESH_TIER();
```

The default, `TIER_6H`, refreshes within up to 6.5 hours. If you need more frequent updates, select the one-hour tier:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!SET_REFRESH_TIER('TIER_1H');
```

The one-hour tier increases the budget’s own compute cost by a factor of 12 compared with the default. To return to the default, call the same method with `'TIER_6H'`. See [Budget refresh intervals](/user-guide/budgets#label-budgets-refresh-interval).

Budget refresh, tag propagation, and usage reporting have separate delays. A one-hour budget interval isn’t a promise that every charge or action appears within one hour. Spending can continue beyond a threshold before the budget detects it or a configured action runs.

## 5. Verify scope and spending

Check the budget configuration:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!GET_BUDGET_SCOPE();
```

Confirm that `resource_tags` contains the intended tag and value. An empty `resources` list is expected when you add only tags. `GET_LINKED_RESOURCES()` lists directly added resources and doesn’t verify tag-based scope.

Then inspect recorded spending:

Copy code

```
CALL cost_mgmt.budgets.sales_sense_budget!GET_SPENDING_HISTORY();
```

Look for `SERVICE_TYPE = 'CORTEX_SENSE'`. The scope result confirms the configuration; spending history confirms that usage has reached the budget. If the result is empty or differs from your usage query, [compare the same Cortex Sense object and reporting period](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-budget-spending).

## Respond to spending alerts

Agree with the Cortex Sense object owner on who should review spending alerts and when to act. For investigating an increase or adjusting scope or refresh frequency, follow [Manage recurring spending](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-refresh-spending).

For an action based on actual spending, configure [a custom budget action](/user-guide/budgets/custom-actions) with an `ACTUAL` threshold. Custom actions call an owner’s-rights stored procedure and can send an additional alert or record a spending event. They require separate setup and grants to the `SNOWFLAKE` application; setting an email threshold doesn’t configure them.

The [Cortex Agents resource-budget example](/user-guide/snowflake-cortex/cortex-agents-resource-budgets) revokes agent access through a custom procedure. Revoking query access to a Cortex Sense object doesn’t control its background builds. If a custom action changes access, plan how to restore it; [cycle-start actions](/user-guide/budgets/cycle-start-actions) can call a procedure when the next monthly budget period begins.

## Related guides

- [Understand costs and spending controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls)
- [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage)
- [Troubleshoot budget spending and notifications](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-budget-troubleshooting)
