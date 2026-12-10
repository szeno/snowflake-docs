# Exploring usage with the Consumption tab

The **Consumption** tab in Snowsight shows where Snowflake usage went. It gathers usage that is otherwise spread across services, units, and accounts onto one page, so you can narrow a total down to the service, resource, or object that explains it.

Use this tab to investigate. To cap spend or to be alerted when usage is unusual, use [Monitor credit usage with budgets](/user-guide/budgets), [Working with resource monitors](/user-guide/resource-monitors), and [Introduction to cost anomalies](/user-guide/cost-anomalies). Investigation stays separate from those limits, so you can explore here without changing them.

## Open the Consumption tab

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. Switch to a role with [access to cost-related features](/user-guide/cost-access-control).
3. In the navigation menu, select **Admin** » **Cost management**.
4. Select a warehouse to use to view the usage data. Snowflake recommends using an XS warehouse for this purpose. The tab doesn’t load until you select a warehouse that your role can use.
5. Select the **Consumption** tab.

By default, the tab shows the **Compute** measure, grouped by **Service**, for the **Last 7 days**. When you select the **Data transfer** measure, the default grouping is **Region**.

## How the tab is organized

The controls panel on the right groups the controls into three areas, in this order:

| Area | Controls | What you set |
| --- | --- | --- |
| **View** | **Measure**, **Group by** | The unit usage is counted in, and how the result is split. |
| **Scope** | **Time range**, **Time zone**, **Account** | The time window and the account. |
| Filters | **Services**, **Tags**, **Resources** (**Objects** for Storage), **Region** (Data transfer) | The slice of usage to keep. |

Expand

Show lessSee more

**Scope** and the filters decide which usage is included. **Group by** decides how that usage is explained. **Measure** sits above both, because it sets the unit everything is counted in.

The page has three areas, and they stay in sync. When you change a control, the headline, the chart, and the table all update together. The areas are:

| Area | What it shows |
| --- | --- |
| Usage chart (top) | The total for the current measure and the trend over time. |
| Breakdown table (middle) | One row per item in the current grouping, with the amount for the current measure. |
| Controls panel (right) | **View**, **Scope**, and the filters. These reshape the whole page. |

Expand

Show lessSee more

## Measure

A Snowflake bill mixes units that can’t be added together. Warehouse credits, AI credits, tebibyte-months of storage, and tebibytes of data transfer are different units. **Measure** picks one unit for the entire page. The headline total, the trend chart, and the amount column all switch to match. The measures are:

| Measure | What it covers | When to use it |
| --- | --- | --- |
| **Currency (symbol)** | All usage, including data transfer and fees. | You’re reconciling against the invoice or talking to finance. Uses your organization’s currency symbol. See [Credits and currency](#label-cost-consumption-currency). |
| **Compute (Platform credits)** | Warehouses, serverless features, and cloud services only. | You’re chasing a warehouse or pipeline cost. |
| **AI Compute (AI credits)** | Cortex AI functions, agents, and Cortex Search only. | You’re tracking Cortex and AI adoption and cost. Available for the current account only. |
| **Storage (TiB-Months)** | Table, archive, hybrid, and Postgres storage only. | You’re managing data footprint, not compute. |
| **Data transfer (TiB)** | Transfer usage by region, type, or account. | You’re investigating egress or cross-region cost. |

Expand

Show lessSee more

Because the page uses one unit at a time, the totals for a measure are comparable across groups. Switching measures is how you separate the distinct stories in one bill, such as fast-growing AI spend and flat warehouse spend.

Storage works differently from the other measures. Its headline is the average storage over the time range, in TiB-Months, so it isn’t a sum of the amounts in the table.

When you select **AI Compute (AI credits)**, the **Account** control switches to the current account.

## Credits and currency

You can view usage in credits, storage (TiB-Months), or data transfer (TiB) with any role that can open Cost management. Viewing usage in **Currency (symbol)** requires access to organization billing.

Dollar amounts depend on your contract rates. The tab treats credits as a first-class unit so you can still understand consumption when you can’t see pricing. If currency amounts aren’t available, switch **Measure** to a credit or usage unit.

To view costs in currency, you must be signed in to the [organization account](/user-guide/organization-accounts) or an [ORGADMIN-enabled account](/user-guide/organization-administrators#label-enabling-orgadmin-role-for-account), and your role must be allowed to see organization billing. For the roles that grant that access, see [Viewing a currency as the unit of measure](/user-guide/cost-access-control#label-cost-access-control-currency).

Note

Customers who signed a contract through a Snowflake reseller can’t see the price of a credit or usage in a currency.

## Group by

A total tells you how much was used. **Group by** splits that total into rows and chart series along the dimension you choose. The groupings you can choose depend on the measure and on the account you select:

| Measure | Account scope | Organization scope (**All accounts**) |
| --- | --- | --- |
| **Currency** | **Service** | **Account** |
| **Compute** | **Service**, **Resource**, **Credit type** | **Account**, **Credit type**, **Resource** |
| **AI Compute** | **Service**, **Resource**, **User** | Not supported |
| **Storage** | **Object**, **Storage type** | **Object**, **Storage type**, **Account** |
| **Data transfer** | **Region**, **Type** | **Account** |

Expand

Show lessSee more

You can group usage by **Account** only when you select **All accounts**.

The groupings answer the following questions:

| Group by | Question it answers | Typical use |
| --- | --- | --- |
| **Service category** | Which high-level bucket? | A handful of buckets show you where to look next, before you group by **Service**. |
| **Service** | Which specific service? | The default for most measures. Pinpoints the exact service, such as automatic clustering or Snowpipe. |
| **Resource** | Which object? | Finds the specific warehouse or other resource behind a service. Shown as **Warehouse** when you select a warehouse. |
| **User** | Who used it? | Attribution and chargeback for AI usage. |
| **Credit type** | Which kind of credit? | Splits compute credits by the type of credit consumed. |
| **Object**, **Storage type** | Which object or kind of storage? | Finds the database or other object behind storage, or splits storage by type. |
| **Region**, **Type** | Where, and what kind of transfer? | Investigates cross-region or cross-cloud transfer. |
| **Account** | Which account? | Comparing accounts, or rolling usage up across an organization. Available only when you select **All accounts**. |

Expand

Show lessSee more

For example, group **AI Compute** usage by **Service** to find the most expensive Cortex service, and then group by **User** to see who used it. Your filters stay in place when you change the grouping.

Compute usage for **All accounts** covers warehouse metering only.

## Scope

In a multi-account organization, the same question has a different answer for each account. **Scope** sets the time window and the account.

**Time range.** **Last 7 days**, **Last 30 days**, **Last 3 months**, or **Custom**.

**Time zone.** You can select a time zone for the **Compute** measure, and for the **AI Compute** and **Data transfer** measures on the current account. Other sources are aggregated by day and use UTC. For example, the **Currency** measure and the **Storage** measure always use UTC.

**Account.** A single account, or **All accounts** for the whole organization. The **Account** control is available from the organization account or an ORGADMIN-enabled account. Otherwise the tab shows the current account only. See [Access control for cost management](/user-guide/cost-access-control).

## Filters

Filters shrink the usage the page is drawn from. They don’t change the unit or the grouping. Filters stack, and they combine with **Measure**, **Scope**, and **Group by**. The filters are:

| Filter | Keeps only | Example |
| --- | --- | --- |
| **Services** | Selected services. | Isolate one Cortex service. |
| **Tags** | Items with the selected tag values. | Only the production environment. |
| **Resources** (**Objects** for Storage) | Selected resources or objects. | One warehouse under investigation. |
| **Region** | Selected regions. | One destination region for egress. Available for the **Data transfer** measure only. |

Expand

Show lessSee more

Keep the following limits in mind:

- The **Storage** measure doesn’t support the **Services** filter.
- Storage **Tags** are available for the current account only.
- **Objects** isn’t supported when you select **All accounts**.
- For **Compute** at the organization level, **Services** is fixed to warehouse metering.
- A filter that can’t apply to the current measure shows **Not tracked in currency** or **Not available for this measure**.

For example, **AI Compute (AI credits)**, grouped by **User**, filtered to one service, over the last 30 days, is a per-user AI chargeback for that service. Filters change what is counted. **Measure** and **Group by** change how it is counted and shown.

## Usage chart

Above the chart, you choose how the trend is drawn.

**Time grain.** **Hourly**, **Daily**, **Weekly**, or **Monthly**. **Hourly** is available for the **Compute** measure only, for ranges of 3 days or less. **Weekly** requires a full week in the time range, and **Monthly** requires a full month. A coarser grain smooths daily spikes so a trend is easier to see.

**Chart.** **Line** compares the shape of each group over time. **Stacked bar** shows how the groups add up to each period’s total.

The legend shows the top groups by usage and rolls the rest into a single **Other (count)** entry, so a few large drivers aren’t buried under many small ones.

## Breakdown table

The table is the detailed counterpart to the chart. Its heading shows how many items the grouping has, such as “Top 10 of 44 services” or “8 services”, so you can see how long the tail is. The first column shows the item that each row represents, such as **Service type**, and an amount column shows the total in the selected measure. The amount column label always matches the measure, for example **Credits used** or **Total spend**. Other columns, such as **Service category** or **Resource kind**, vary by view.

Every column is sortable. Sort by the amount to rank the largest items.

## Drill into a row

Select a row to drill into the next view for that item. For example, selecting an account row opens that account’s view grouped by **Service**, **Storage type**, or **Region**, depending on the measure. The current measure, scope, and filters come with you, so the unit doesn’t change in the middle of an investigation.

## Views

A useful investigation is a specific combination of measure, grouping, scope, and filters. Views save that combination so you can reopen it or send it to someone else.

- **Save view** and **Save as new view** store the current setup under **My views**.
- **Set as default view** makes the tab open on the view you use most.
- **Discard changes** drops unsaved edits and returns to the saved setup.
- **Copy link to view** produces a URL that reopens the tab with the same configuration, so the recipient can keep drilling from where you stopped.

## Examples

### Find what drove a cost increase

1. Set **Measure** to **Compute (Platform credits)**.
2. Set **Time range** to the period in question.
3. Keep **Group by** set to **Service**, and sort the table by the amount to find the largest service.
4. In the **Resources** section, select the resource you want to look at, or set **Group by** to **Resource** or **Credit type**, until the cause is in front of you.

### See AI spend by user

1. Set **Measure** to **AI Compute (AI credits)**. The page becomes an AI report for the current account.
2. Set **Group by** to **User**.
3. Optionally, in the **Services** section, select one Cortex service.

You now have a per-user AI chargeback for that service.

### Compare one account with the organization

1. Set **Account** to the account you care about, and note the total.
2. Switch **Account** to **All accounts**. The tab shows one combined total.
3. Set **Group by** to **Account** to see the account next to its peers.

**All accounts** is available from the organization account or an ORGADMIN-enabled account. **Group by** **Account** is supported only when you select **All accounts**. The **AI Compute** measure isn’t supported at the organization level. See [Scope](#label-cost-consumption-scope).

## Usage notes

Keep the following in mind when you use the **Consumption** tab:

- It can take up to 72 hours for cost information to become available in Snowsight.
- You can select a time zone for some measures. Data from sources that are aggregated by day is shown in the UTC time zone. See [Scope](#label-cost-consumption-scope).
- Compute costs don’t include queries executed on a warehouse by the SYSTEM user as part of a user-defined [task](/user-guide/tasks-intro).
