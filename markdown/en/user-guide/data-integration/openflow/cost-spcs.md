# Openflow Snowflake Deployment cost and scaling considerations

Feature — Generally Available

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), with some exceptions. They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

When running Openflow - Snowflake Deployment, you must be aware of the cost considerations associated with multiple Snowflake components, including, but not limited to, the following cost categories:

- Compute pool costs
- Snowpark Container Services infrastructure
- Data ingestion
- Telemetry data ingestion
- Other costs not explicitly mentioned in this topic

Using and scaling Openflow involves understanding these costs. The following sections describe Openflow costs in general, and provide a number of examples of scaling Openflow runtimes and associated costs.

## Openflow - Snowflake Deployment costs

When using Openflow - Snowflake Deployment, you can incur costs from multiple Snowflake components that
Openflow uses. These cost categories are described in the following sections.

However, your actual costs may vary based on your specific environment. See [Examples for calculating Openflow - Snowflake Deployment consumption](#label-openflow-spcs-consumption-examples) for examples of different
cost consumption scenarios.

### Openflow compute pool costs

Note

This cost category is shown as **Openflow Compute Snowflake** on your Snowflake bill.

The total costs for running Openflow are based on the number and types of instances used by [Snowpark Container Services compute pools](/developer-guide/snowpark-container-services/working-with-compute-pool) in your Snowflake account.

Openflow uses compute pools for two different purposes:

- Openflow Management Services (a compute pool whose name ends in `_CONTROL_POOL`)

  Openflow Management Services run as part of an Openflow deployment. They
  use a dedicated compute pool to manage the Openflow deployment. This compute pool begins running
  as soon as you create a deployment. It continues to run as long as the deployment is
  active. See [Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming) for how to identify this compute pool.

  Caution

  The compute pool associated with the Openflow Management Services continues to run and incurs costs, even if there are no runtimes running.
- Openflow runtimes

  Openflow uses compute pools to run the Openflow runtimes. The number of compute
  pools required and the number of nodes within each compute pool are scaled based on the
  number of runtimes that are currently running. Snowflake schedules multiple runtime pods per
  compute pool node, so the number of compute pool instances required is typically fewer than the
  total number of runtime nodes.

  When all runtimes associated with a compute pool are stopped, the compute pool associated
  with the runtimes is scaled down to 0 nodes. No costs are incurred for a runtime compute pool when it is not in use.

Credits are billed per second with a 60-second minimum. For information on the rate per Snowpark Container Services
Compute Instance Family per hour, see Table 1(f) (First Generation SPCS Instances) in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).

The following views in the [Account Usage](/sql-reference/account-usage) schema provide additional details on Openflow
compute costs:

- [METERING\_DAILY\_HISTORY](/sql-reference/account-usage/metering_daily_history)
- [METERING\_HISTORY](/sql-reference/account-usage/metering_history)

Compute pool costs related to Openflow appear under *SERVICE\_TYPE* as *OPENFLOW\_COMPUTE\_SNOWFLAKE*. In these rows,
*NAME* returns the name of the compute pool that incurred the cost and *ENTITY\_ID* returns the compute pool’s ID,
which lets you separate Openflow Management Services costs from runtime costs. See
[Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming) for what the compute pool name tells you about attributing costs to a
specific deployment.

Note

The [OPENFLOW\_USAGE\_HISTORY](/sql-reference/account-usage/openflow_usage_history) view currently does not
contain records for the *OPENFLOW\_COMPUTE\_SNOWFLAKE* service type. That view covers Openflow BYOC deployments only.

Per-runtime cost attribution isn’t available for Openflow Snowflake Deployments: runtimes of the same size within a
deployment share the same compute pool. Per-deployment attribution is possible in some cases; see
[Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming).

#### Compute pool naming and per-deployment attribution

Compute pool names follow the pattern `<cluster_name>_CONTROL_POOL`, `<cluster_name>_SMALL`,
`<cluster_name>_MEDIUM`, `<cluster_name>_LARGE`, or `<cluster_name>_RUNTIME`. The `<cluster_name>` portion depends on
when the deployment was created:

- Most existing deployments use the shared default cluster name `INTERNAL_OPENFLOW_0`, so their compute pools are
  named `INTERNAL_OPENFLOW_0_CONTROL_POOL`, `INTERNAL_OPENFLOW_0_SMALL`, `INTERNAL_OPENFLOW_0_MEDIUM`,
  `INTERNAL_OPENFLOW_0_LARGE`, and `INTERNAL_OPENFLOW_0_RUNTIME` (when present).
  **Every Openflow Snowflake Deployment in the account that uses the default cluster name shares these same
  compute pools.**
- Some deployments have a unique, generated cluster name that embeds an internal deployment identifier, for
  example `OPENFLOW_1234567890_SMALL` or `OPENFLOW_A1B2C3D4_E5F6_7890_ABCD_EF1234567890_SMALL`. Each such
  deployment has its own dedicated set of compute pools.

To find out which naming pattern applies to a deployment, check the *NAME* values that
[METERING\_HISTORY](/sql-reference/account-usage/metering_history) returns for *SERVICE\_TYPE* =
*OPENFLOW\_COMPUTE\_SNOWFLAKE*.

Note

Snowflake manages the compute pools that Openflow Snowflake Deployments use, and those compute pools aren’t
visible in your account. `SHOW COMPUTE POOLS` doesn’t return them, and you can’t operate on them directly. Their
names appear only in cost and usage data such as
[METERING\_HISTORY](/sql-reference/account-usage/metering_history).

When every Openflow Snowflake Deployment in an account uses the default cluster name, you can split *management*
(`CONTROL_POOL`) costs from *runtime* (`SMALL`/`MEDIUM`/`LARGE`/`RUNTIME`) costs, but you can’t attribute credits to a
specific deployment, because the pools are shared. When a deployment has a unique generated cluster name, you can
additionally group `METERING_HISTORY` rows by that cluster-name prefix to attribute credits to that deployment; see
[Query: Openflow compute credit consumption per deployment](#label-openflow-spcs-cost-openflow-per-deployment-query).

Snowflake doesn’t currently provide a documented `SHOW` command or Account Usage view that maps a generated
cluster name back to the deployment name that created it. Contact Snowflake Support if you need that mapping.

For more information on compute costs in Snowflake, see [Exploring compute cost](/user-guide/cost-exploring-compute).

#### Viewing Openflow compute costs in Snowsight

To view Openflow compute costs in [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in):

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. Switch to a role with [access to cost and usage data](/user-guide/cost-access-control).
3. In the navigation menu, select **Admin** » **Cost management**.
4. Select a warehouse to use to view the usage data.
5. Select **Consumption**.
6. From **Measure**, select **Compute (Platform credits)**.
7. Set **Group by** to **Service**, and look for **Openflow Compute Snowflake**.

#### Query: Daily Openflow compute credit consumption

The following query returns daily credit consumption for Openflow compute over the last 30 days. Because
[METERING\_DAILY\_HISTORY](/sql-reference/account-usage/metering_daily_history) aggregates by *SERVICE\_TYPE*, this
returns one total per day for all Openflow Snowflake Deployment compute in the account; it doesn’t break out
individual compute pools or deployments. Use the hourly queries that follow for that level of detail.

Copy code

```
SELECT TO_DATE(usage_date) AS date,
  service_type,
  SUM(credits_used) AS credits_used
FROM snowflake.account_usage.metering_daily_history
WHERE service_type = 'OPENFLOW_COMPUTE_SNOWFLAKE'
  AND usage_date >= DATEADD(month, -1, CURRENT_TIMESTAMP())
GROUP BY 1, 2
ORDER BY 1 DESC;
```

#### Query: Hourly Openflow compute credit consumption by compute pool

The following query returns hourly credit consumption for Openflow compute, including the compute pool name and
ID. Use *NAME* to separate management (`_CONTROL_POOL`) costs from runtime pool costs, and to identify peak-usage
periods:

Copy code

```
SELECT start_time,
  name,
  entity_id,
  service_type,
  credits_used_compute
FROM snowflake.account_usage.metering_history
WHERE service_type = 'OPENFLOW_COMPUTE_SNOWFLAKE'
  AND start_time >= DATEADD(month, -1, CURRENT_TIMESTAMP())
ORDER BY start_time DESC;
```

#### Query: Openflow compute credit consumption per deployment

The following query groups Openflow compute credit consumption by `cluster_name`, the shared prefix of each
compute pool’s *NAME* (everything before the trailing `_CONTROL_POOL`, `_SMALL`, `_MEDIUM`, `_LARGE`, or `_RUNTIME`):

Copy code

```
SELECT
  REGEXP_REPLACE(name, '_(CONTROL_POOL|SMALL|MEDIUM|LARGE|RUNTIME)$', '') AS cluster_name,
  SUM(credits_used_compute) AS credits_used
FROM snowflake.account_usage.metering_history
WHERE service_type = 'OPENFLOW_COMPUTE_SNOWFLAKE'
  AND start_time >= DATEADD(month, -1, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY 2 DESC;
```

If every row for the account returns the same `cluster_name` (for example, `INTERNAL_OPENFLOW_0`), every Openflow
Snowflake Deployment in the account shares the same compute pools and this query can’t separate their costs.
Distinct `cluster_name` values identify separate deployments; see
[Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming).

#### Track a gen 2 deployment with a tag and a custom budget

For gen 2 deployments, you can monitor Openflow compute usage by tagging the deployment and adding that tag to a
[custom budget](/user-guide/budgets/custom-budget). The following example uses a Snowflake deployment and assumes that you already
[created the custom budget](/user-guide/budgets/custom-budget#label-create-custom-budget-sql) `my_budget` in
`budgets_db.budgets_schema` and
[granted the `budget_admin` role access to it](/user-guide/budgets/custom-budget#label-custom-budgets-admin-role).

To set a tag on a deployment, you need the global `APPLY TAG` privilege, or the `APPLY` privilege on the tag. If you use the
`APPLY` privilege on the tag, you also need `USAGE` on the database and schema that contain the tag, and, for an existing
deployment, `OWNERSHIP` on the deployment. For more information, see [CREATE OPENFLOW DEPLOYMENT](/sql-reference/sql/create-openflow-deployment) and
[ALTER OPENFLOW DEPLOYMENT](/sql-reference/sql/alter-openflow-deployment).

Note

For a Snowflake deployment, the budget tracks the compute pools that Openflow tags on behalf of the deployment.
Deployments that share the default cluster name also share compute pools, so a budget can’t isolate the credits for one
of them. For more information, see [Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming).

1. Create a tag and a deployment that has the tag. To tag an existing deployment instead, use
   [ALTER OPENFLOW DEPLOYMENT … SET TAG](/sql-reference/sql/alter-openflow-deployment).

   Copy code

   ```
   CREATE TAG cost_mgmt_db.tags.cost_center;

   CREATE OPENFLOW DEPLOYMENT my_deployment
     DEPLOYMENT_TYPE = SNOWFLAKE
     WITH TAG (cost_mgmt_db.tags.cost_center = 'finance');
   ```
2. Enable the `budget_admin` role to reference the tag:

   Copy code

   ```
   GRANT USAGE ON DATABASE cost_mgmt_db TO ROLE budget_admin;
   GRANT USAGE ON SCHEMA cost_mgmt_db.tags TO ROLE budget_admin;
   GRANT APPLYBUDGET ON TAG cost_mgmt_db.tags.cost_center TO ROLE budget_admin;
   ```
3. Add the tag and value to the budget:

   Copy code

   ```
   USE ROLE budget_admin;

   CALL budgets_db.budgets_schema.my_budget!ADD_RESOURCE_TAG(
     (SELECT SYSTEM$REFERENCE('TAG',
       'cost_mgmt_db.tags.cost_center',
       'SESSION',
       'applybudget')),
     'finance');
   ```
4. Verify that the deployment has the tag and that the budget tracks the deployment:

   Copy code

   ```
   SELECT *
   FROM TABLE(cost_mgmt_db.INFORMATION_SCHEMA.TAG_REFERENCES('my_deployment', 'OPENFLOW DEPLOYMENT'));

   SELECT SYSTEM$SHOW_BUDGETS_FOR_RESOURCE('openflow_deployment', 'my_deployment');
   ```

   The second statement returns the budgets that track the deployment, for example
   `[BUDGETS_DB.BUDGETS_SCHEMA.MY_BUDGET]`.

After you add the tag, the budget doesn’t show usage for the deployment until the next
[budget refresh](/user-guide/budgets#label-budgets-refresh-interval). To see usage
sooner, call the budget’s [REFRESH\_USAGE](/sql-reference/classes/budget/methods/refresh_usage) method. Credit usage
appears in the [METERING\_HISTORY view](/sql-reference/account-usage/metering_history) under the
*OPENFLOW\_COMPUTE\_SNOWFLAKE* service type for a Snowflake deployment, or *OPENFLOW\_COMPUTE\_BYOC* for a BYOC deployment.

To see every object that carries the tag, including the objects that Openflow tagged on behalf of the deployment, query
the [TAG\_REFERENCES view](/sql-reference/account-usage/tag_references) in the `ACCOUNT_USAGE` schema. For the expected
latency, see the [usage notes](/sql-reference/account-usage/tag_references#label-tag-references-usage-notes-acctuse)
for the view.

Copy code

```
SELECT tag_name, tag_value, domain, object_name, apply_method
  FROM snowflake.account_usage.tag_references
  WHERE tag_name = 'COST_CENTER'
    AND tag_value = 'finance';
```

The query filters on the tag name (`COST_CENTER`) and the tag value (`finance`) that you set in step 1 for the deployment
named `my_deployment`. For a Snowflake deployment with a dedicated set of compute pools, it returns rows like the
following:

| TAG\_NAME | TAG\_VALUE | DOMAIN | OBJECT\_NAME | APPLY\_METHOD |
| --- | --- | --- | --- | --- |
| COST\_CENTER | finance | OPENFLOW DEPLOYMENT | MY\_DEPLOYMENT | MANUAL |
| COST\_CENTER | finance | COMPUTE POOL | OPENFLOW\_11409162549\_CONTROL\_POOL | OPENFLOW |
| COST\_CENTER | finance | COMPUTE POOL | OPENFLOW\_11409162549\_SMALL | OPENFLOW |
| COST\_CENTER | finance | COMPUTE POOL | OPENFLOW\_11409162549\_MEDIUM | OPENFLOW |
| COST\_CENTER | finance | COMPUTE POOL | OPENFLOW\_11409162549\_LARGE | OPENFLOW |
| COST\_CENTER | finance | COMPUTE POOL | OPENFLOW\_11409162549\_RUNTIME | OPENFLOW |

Expand

Show lessSee more

In this example:

- The *TAG\_NAME* and *TAG\_VALUE* columns show the tag that you set on the deployment (`COST_CENTER` = `finance`).
  Openflow applies the same tag and value to the deployment’s compute pools.
- The *OBJECT\_NAME* of the *OPENFLOW DEPLOYMENT* row is the deployment name (`MY_DEPLOYMENT`).
- The compute pool names embed the deployment’s generated cluster name, `OPENFLOW_11409162549`. The number
  `11409162549` is an example of the internal deployment identifier that Snowflake generates. You don’t choose it, and
  your value differs. For more information, see [Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming).
- The *APPLY\_METHOD* column shows *MANUAL* for the tag that you set, and *OPENFLOW* for the tags that Openflow applied
  to the deployment’s compute pools.

A deployment that uses the shared default cluster name shows pool names such as `INTERNAL_OPENFLOW_0_SMALL` instead.

You can also track a BYOC deployment (`DEPLOYMENT_TYPE = BYOC`) this way. Openflow applies the deployment’s tag to the
deployment’s runtimes, and Snowflake meters BYOC usage per runtime. The budget tracks only the Snowflake credits that
appear under the *OPENFLOW\_COMPUTE\_BYOC* service type. It doesn’t track the infrastructure costs that your cloud provider
bills you for. For more information, see [Openflow BYOC cost and scaling considerations](/user-guide/data-integration/openflow/cost-byoc).

### Snowpark Container Services infrastructure costs

In addition to compute pool costs, there are costs associated with additional Snowpark Container Services infrastructure, including storage and data transfer.

For additional information, see [Snowpark Container Services costs](/developer-guide/snowpark-container-services/accounts-orgs-usage-views).

### Data ingestion costs

Costs are incurred when loading data into Snowflake using services such as Snowpipe or Snowpipe Streaming. These costs are based on the volume of data ingested.

Note

These costs appear on your Snowflake bill under their respective ingestion service line items (for example, **Pipe** for Snowpipe or **Snowpipe Streaming** for Snowpipe Streaming).

Additionally, some connectors may require a warehouse and will incur warehouse costs. For example, database CDC connectors require a warehouse for both the
initial snapshots and ongoing incremental Change Data Capture (CDC).

### Telemetry data ingestion costs

Note

This cost category is shown as **Telemetry Data Ingest** on your Snowflake bill.

When using an event table to store telemetry data for Openflow, Snowflake charges
for sending logs and metrics to Openflow deployments. There are also charges for
sending runtime telemetry data to your event table within Snowflake.

The rate for credits per GB of telemetry data is specified in Table 5 in the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).
This item is referred to as Telemetry Data Ingest.

## Reducing Openflow credit consumption

The following strategies can help you lower your Openflow credit consumption.

### Suspend idle runtimes

If you have runtimes that are not actively in use, suspend them. Suspending a runtime
stops credit consumption for the associated runtime compute pool. When a runtime is suspended, its compute pool
scales down to 0 nodes and no longer incurs charges.

### Choose the smallest runtime type that meets your workload

Each runtime type maps to a different compute pool instance family with different per-hour credit rates.
A Small runtime (S1, S2, or S3) uses a CPU\_X64\_S instance, a Medium runtime (M4 or M6) uses CPU\_X64\_SL, and a Large runtime (L8) uses CPU\_X64\_L.
Size tiers also change how many runtime pods fit on one node. See [How runtime pods are packed onto compute pool workers](#label-openflow-spcs-runtime-packing).
Selecting the smallest runtime type that satisfies your workload’s CPU and memory requirements avoids paying for
unused capacity. See [the runtime-to-compute-pool mapping](#label-openflow-spcs-scaling-overview) for details.

### Set appropriate maximum node limits

Openflow scales compute pool nodes based on CPU consumption, up to the maximum node setting you specify
during runtime creation. Setting a lower maximum node limit caps how much a runtime can scale out, which directly
limits your peak compute cost. Evaluate your workload’s actual scaling needs and avoid setting the maximum higher
than necessary.

### Minimize the number of active deployments

The Openflow Management Services compute pool runs continuously as long as the deployment is active, even
if no runtimes are running. Each deployment incurs this fixed cost (1 CPU\_X64\_S instance). If you have
multiple deployments that could be consolidated, reducing the number of active deployments eliminates
redundant management pool charges.

### Manage telemetry data volume

Snowflake charges per GB of telemetry data ingested into your event table. If your runtimes generate
high volumes of logs and metrics, consider adjusting your telemetry configuration to reduce the volume
of data sent to the event table. The per-GB rate is specified in Table 5 of the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).

### Right-size warehouses for CDC connectors

Database CDC connectors require a warehouse for both initial snapshots and ongoing incremental Change Data
Capture. Choose an appropriately sized warehouse to avoid over-provisioning compute for these operations.

## Openflow - Snowflake Deployment costs associated with runtimes and scaling behavior

How you choose to configure and scale runtimes is important for managing costs effectively. Openflow supports different runtime types, each with its own scaling characteristics and associated costs.

### Mapping runtimes to Snowflake compute pools

The runtime type you choose determines the runtime pods that are scheduled on the associated compute pool. Using a larger runtime type will result in a larger compute pool being used, which will incur higher costs.

Each runtime type has size tiers that set the vCPUs and memory of the runtime pod. The runtime sizes and their scaling behavior are described in the following table:

| Runtime type | Size tier | vCPUs | Memory (GB) | Snowflake Compute Pool instance family | Snowflake Compute Pool | Instance Family - vCPUs | Instance Family - memory (GB) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Small | S1 | 1 | 4 | CPU\_X64\_S | INTERNAL\_OPENFLOW\_0\_SMALL | 4 | 16 |
| Small | S2 | 2 | 8 | CPU\_X64\_S | INTERNAL\_OPENFLOW\_0\_SMALL | 4 | 16 |
| Small | S3 | 3 | 12 | CPU\_X64\_S | INTERNAL\_OPENFLOW\_0\_SMALL | 4 | 16 |
| Medium | M4 | 4 | 16 | CPU\_X64\_SL | INTERNAL\_OPENFLOW\_0\_MEDIUM | 16 | 64 |
| Medium | M6 | 6 | 24 | CPU\_X64\_SL | INTERNAL\_OPENFLOW\_0\_MEDIUM | 16 | 64 |
| Large | L8 | 8 | 33 | CPU\_X64\_L | INTERNAL\_OPENFLOW\_0\_LARGE | 32 | 128 |

Expand

Show lessSee more

The JVM heap available to each runtime pod is approximately 60% of the pod’s memory. The remaining
memory is available for direct memory, thread stacks, metaspace, and other non-heap use.

The `INTERNAL_OPENFLOW_0_*` names shown here are the default; some deployments have a different, unique compute
pool name instead. See [Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming) for the full naming pattern.

### How runtime pods are packed onto compute pool workers

Runtime pods are bin-packed onto the nodes (workers) of the compute pool. Because you pay for each
running compute pool node, not for each runtime, the number of runtimes that fit on one node affects cost.
Packing depends on the size tier:

- **M6:** Each M6 runtime pod occupies a full CPU\_X64\_SL worker (1:1). N M6 runtimes use N CPU\_X64\_SL nodes.
- **L8:** Up to three L8 runtime pods can share a CPU\_X64\_L worker under optimal packing. N L8 runtimes use as few as ceil(N/3) CPU\_X64\_L nodes.
- **S1:** Up to three S1 runtime pods can share a CPU\_X64\_S worker.
- **S2:** One S2 runtime pod per CPU\_X64\_S worker. An S2 pod and an S1 pod can share one worker.
- **S3:** One S3 runtime pod per CPU\_X64\_S worker.
- **M4:** Up to three M4 runtime pods can share a CPU\_X64\_SL worker.

Packing isn’t guaranteed. The scheduler might place pods on separate workers, so treat the
per-worker counts as the best case when you estimate cost.

On Azure, Small runtimes (S1, S2, and S3) pack one pod per CPU\_X64\_S worker. Each runtime pod needs four
disk volumes, and the Azure instance type used for CPU\_X64\_S supports seven.

#### Example: M6 compared with L8

The following example compares the best-case compute pool node counts for the same number of runtimes.
Multiply the node count by the hourly rate for the instance family in Table 1(f) (First Generation SPCS Instances) of the
[Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf).

| Runtimes | M6: CPU\_X64\_SL nodes | L8: CPU\_X64\_L nodes (best case) |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 3 | 1 |
| 6 | 6 | 2 |
| 7 | 7 | 3 |

Expand

Show lessSee more

The CPU\_X64\_L rate is higher than the CPU\_X64\_SL rate, so one L8 runtime costs more than one M6 runtime.
Because L8 runtimes share workers, the cost crosses over when you run enough runtimes. At 3 or more runtimes,
the L8 nodes can cost less than the same number of M6 nodes.

Openflow scales the underlying Snowflake Compute Pools when additional compute pool
nodes need to be scheduled, based on CPU consumption, up to the maximum node count specified during runtime creation.

Compute pools are configured with a minimum size of 0 nodes and a maximum of 50 nodes. The required size is dynamically adjusted depending on the CPU and memory
requirements of the runtimes.

If there are no resource demands, for example, if the runtime is not running, a compute pool scales down to 0 nodes after 600 seconds (10 minutes).

| Runtime | Activity | Snowflake costs | Cloud costs |
| --- | --- | --- | --- |
| No runtimes | None | Openflow Control Pool x 1 node = 1 CPU\_X64\_S instance-hour | None |
| 1 small runtime (1 vCPU) (min=1 max=2) | Active for 1 hour.  Runtime does not scale to 2. | Openflow Control Pool x 1 node + Small Openflow Compute Pool (CPU\_X64\_S) x 1 node = 2 CPU\_X64\_S instance-hours | None |
| 2 small runtimes (1 vCPU) (min/max=2). 1 large runtime (8 vCPU) (min/max=10). | Small: 4 nodes active for 1 hour. Large: 10 nodes active for 1 hour. | Openflow Control Pool x 1 node + Small Openflow Compute Pool (CPU\_X64\_S) x 2 nodes + Large Openflow Compute Pool (CPU\_X64\_L) x 4 nodes = 3 CPU\_X64\_S instance-hours + 4 CPU\_X64\_L instance-hours | None |
| 1 medium (4 vCPU) (min=1 max=2) | First 20 minutes: 1 node is running. After 20 minutes: scales to 2 nodes. After 40 minutes: scales back to 1 node. Total: 1 hour. | Openflow Control Pool x 1 node + Medium Openflow Compute Pool (CPU\_X64\_SL) x 1 node = 1 CPU\_X64\_S instance-hour + 1 CPU\_X64\_SL instance-hour | None |
| 1 medium (4 vCPU) (min/max=2) | First 30 minutes: 2 nodes running. Suspends after the first 30 minutes. | Openflow Control Pool x 1 node + Medium Openflow Compute Pool (CPU\_X64\_SL) x 1 node x 1/2 hour = 1 CPU\_X64\_S instance-hour + 1/2 CPU\_X64\_SL instance-hour | None |

Expand

Show lessSee more

### Examples for calculating Openflow - Snowflake Deployment consumption

The following examples use the default compute pool names (`INTERNAL_OPENFLOW_0_*`). If your deployment has a
generated cluster name instead, the same math applies to your `<cluster_name>_*` pools; see
[Compute pool naming and per-deployment attribution](#label-openflow-spcs-compute-pool-naming).

You created an Openflow Snowflake Deployment and have not created any runtimes.
:   - The INTERNAL\_OPENFLOW\_0\_CONTROL\_POOL Compute Pool is running with one CPU\_X64\_S instance
    - Total Openflow consumption = 1 CPU\_X64\_S instance-hour

You created one small runtime with Min Nodes = 1 and Max Nodes = 2. Runtime stays at 1 node for 1 hour.
:   - The INTERNAL\_OPENFLOW\_0\_CONTROL\_POOL Compute Pool is running with 1 CPU\_X64\_S instance
    - The INTERNAL\_OPENFLOW\_0\_SMALL Compute Pool is running with 1 CPU\_X64\_S instance
    - Total Openflow consumption = 2 CPU\_X64\_S instance-hours

You created two small runtimes with min/max of two nodes each, and one large runtime with min/max of 10 nodes. These Runtimes are active for one hour.
:   - The INTERNAL\_OPENFLOW\_0\_CONTROL\_POOL Compute Pool is running with 1 CPU\_X64\_S instance

      - Two small runtimes at two nodes = INTERNAL\_OPENFLOW\_0\_SMALL Compute Pool is running with 2 CPU\_X64\_S instances = 2 CPU\_X64\_S instance-hours
      - One large runtime at 10 nodes = INTERNAL\_OPENFLOW\_0\_LARGE Compute Pool is running with 4 CPU\_X64\_L instances = 4 CPU\_X64\_L instance-hours
    - Total Openflow consumption = 3 CPU\_X64\_S instance-hours + 4 CPU\_X64\_L instance-hours

You created one medium runtime with one node. After 20 minutes, it scales to two nodes. After 20 minutes, it scales back down to one node and runs for another 20 minutes.
:   - The INTERNAL\_OPENFLOW\_0\_CONTROL\_POOL Compute Pool is running with 1 CPU\_X64\_S instance
    - One medium runtime scaling up to two nodes = INTERNAL\_OPENFLOW\_0\_MEDIUM Compute Pool is running with 1 CPU\_X64\_SL instance = 1 CPU\_X64\_SL instance-hour
    - Total Openflow consumption = 1 CPU\_X64\_S instance-hour + 1 CPU\_X64\_SL instance-hour

You created one medium runtime with two nodes, then suspended it after 30 minutes.
:   - The INTERNAL\_OPENFLOW\_0\_CONTROL\_POOL Compute Pool is running with 1 CPU\_X64\_S instance
    - One medium runtime at one node = INTERNAL\_OPENFLOW\_0\_MEDIUM Compute Pool is running with 1 CPU\_X64\_SL instance
    - 30 minutes = 1/2 hour
    - Total Openflow consumption = 1 CPU\_X64\_S instance-hour + 1/2 CPU\_X64\_SL instance-hour
