# Decision guide for dynamic tables

Use this guide to choose the right approach for your data pipeline: dynamic tables, streams and tasks,
or materialized views.

## Decision table

| Scenario | Dynamic tables | Streams and tasks | Materialized views |
| --- | --- | --- | --- |
| SQL-based pipeline with joins or aggregations | **Preferred** | Possible | No (single table only) |
| Multi-step declarative pipeline (bronze/silver/gold) | **Preferred** | Possible | No |
| Incremental processing of changed data | **Preferred** (declarative) | Possible (procedural; you write the MERGE logic) | No |
| Single-table query acceleration | Possible | Possible | **Preferred** |
| Procedural logic (stored procedures, IF/ELSE, loops) | No | **Preferred** | No |
| MERGE or complex upsert patterns | **Preferred** for a single MERGE or INSERT statement ([custom incremental dynamic table](/user-guide/dynamic-tables/custom-incrementalization)) | **Preferred** for multi-statement logic | No |
| External function calls or API integrations | No | **Preferred** | No |
| Always-current data with no lag | No (minimum TARGET\_LAG setting is 1 minute) | Possible (tasks run on a schedule; not zero-lag) | **Preferred** |
| Transparent query acceleration (optimizer rewrites queries to use the precomputed result) | No | No | **Preferred** |
| Custom scheduling or strict orchestration control | Possible (with `SCHEDULER = DISABLE`, your orchestrator triggers each refresh; refreshes don’t cascade, and CRON isn’t supported. See [SCHEDULER = DISABLE vs. SUSPEND](/user-guide/dynamic-tables/manage#label-dynamic-tables-manage-disable-vs-suspend).) | **Preferred** (CRON schedules) | No |
| Pipeline that calls AI functions and must avoid repeated calls | **Preferred** (custom incremental dynamic table; see [Use AI functions in dynamic tables](/user-guide/dynamic-tables/ai-functions)) | Possible | No |
| Pipeline using UDFs or UDTFs | Possible (scalar UDFs, including VOLATILE UDFs in the top-level SELECT list only. UDTFs are supported in lateral joins but force full refresh. See [Supported queries for dynamic tables](/user-guide/dynamic-tables/supported-queries).) | **Preferred** | No |
| Pipeline managed as code (dbt, [DCM projects](/user-guide/dcm-projects/dcm-projects-overview), CI/CD) | **Preferred** (declarative `CREATE OR ALTER DYNAMIC TABLE`; see [Use dynamic tables in dbt](/user-guide/dynamic-tables/dbt)) | Possible | Possible |
| Output in Apache Iceberg™ format for other engines | **Preferred** ([dynamic Iceberg table](/user-guide/dynamic-tables/create-iceberg)) | Possible | No |
| Expire or archive old rows in the output | **Preferred** ([storage lifecycle policy](/user-guide/dynamic-tables/storage-lifecycle-policies)) | Possible | No |
| Skip downstream refreshes when a data quality check fails | Possible (Preview; see [Skip downstream dynamic table refreshes when a data quality check fails](/user-guide/data-quality-skip-downstream-refresh)) | Possible | No |

Expand

Show lessSee more

## If you need X, use Y

Use the following guidance to match your requirements to the right approach.

### If you need a declarative SQL pipeline, use dynamic tables

Dynamic tables let you define the result you want as a SELECT statement. Snowflake handles refresh timing,
dependency ordering, and incremental processing. You don’t need to write procedural code, manage streams, or
build a pipeline of tasks.

This is the recommended approach for new multi-table SQL pipelines in Snowflake, especially
pipelines with joins, aggregations, or window functions.

For most incremental workloads, use the
[ADAPTIVE refresh mode](/user-guide/dynamic-tables/refresh-modes#label-dynamic-tables-refresh-adaptive).

### If you need procedural logic or custom orchestration, use streams and tasks

Streams and tasks give you full control over the pipeline logic. Use them when your pipeline needs
stored procedures, multi-statement transactions, external function calls, custom retry logic, or explicit
scheduling with CRON expressions. If you only need an external orchestrator to control refresh timing,
create dynamic tables with `SCHEDULER = DISABLE` instead; see
[Orchestrator-managed dynamic tables (SCHEDULER = DISABLE)](/user-guide/dynamic-tables/migrate-streams-tasks#label-dynamic-tables-migrate-scheduler-disable).
For more information, see [Introduction to streams](/user-guide/streams-intro) and [Introduction to tasks](/user-guide/tasks-intro).

### If your pipeline calls AI functions, use a custom incremental dynamic table

AI function calls may cost significantly more than most SQL operations. For more information, see
[Cost considerations for Cortex AI Functions](/user-guide/snowflake-cortex/aisql-cost). For a dynamic table that calls
[AI functions](/user-guide/snowflake-cortex/aisql), set `REFRESH_MODE = CUSTOM_INCREMENTAL` and call the
function from a `MERGE INTO SELF` or `INSERT INTO SELF` refresh statement. Snowflake then calls the function
only for new rows and for rows whose AI input changed. For examples and guidelines, see
[Use AI functions in dynamic tables](/user-guide/dynamic-tables/ai-functions).

### If you need single-table query acceleration, use materialized views

Materialized views accelerate repeated queries against a single base table. The query optimizer automatically
rewrites queries to use the materialized view, and the data is always current. Use materialized views when
your goal is read performance, not building a data pipeline. For more information, see
[Working with Materialized Views](/user-guide/views-materialized).

If you need low-latency, high-concurrency reads on a pipeline’s output, use a dynamic table and query it
from an [interactive warehouse](/user-guide/interactive#label-interactive-when-should-i-use-them) instead of a materialized view.

## Example: streams and tasks vs. dynamic tables

The following side-by-side comparison shows how the same definition (extracting names from raw JSON data)
looks with each approach. The dynamic table version replaces the stream, task, and MERGE logic with a single
SELECT statement.

### Streams and tasks approach

1. Create a landing table.
2. Create a stream on the landing table.
3. Create a target table.
4. Create a task with MERGE logic to process stream records.
5. Resume the task.

### Dynamic table approach

1. Create a landing table.
2. Create a dynamic table with the SELECT that defines the result.

| Streams and tasks | Dynamic tables |
| --- | --- |
| Copy code  ``` -- Create a landing table to store -- raw JSON data. CREATE OR REPLACE TABLE raw   (var VARIANT);  -- Create a stream to capture inserts -- to the landing table. CREATE OR REPLACE STREAM rawstream1   ON TABLE raw;  -- Create a table that stores the -- names of office visitors from the -- raw data. CREATE OR REPLACE TABLE names   (id INT,    first_name STRING,    last_name STRING);  -- Create a task that inserts new name -- records from the rawstream1 stream -- into the names table. -- Run the task every minute when -- the stream contains records. CREATE OR REPLACE TASK raw_to_names   WAREHOUSE = transform_wh   SCHEDULE = '1 minute'   WHEN     SYSTEM$STREAM_HAS_DATA('rawstream1')   AS     MERGE INTO names n       USING (         SELECT var:id id, var:fname fname,                var:lname lname,                metadata$action,                metadata$isupdate           FROM rawstream1       ) r1 ON n.id = TO_NUMBER(r1.id)       WHEN MATCHED         AND metadata$action = 'DELETE'         AND NOT metadata$isupdate THEN           DELETE       WHEN MATCHED         AND metadata$action = 'INSERT' THEN         UPDATE SET n.first_name = r1.fname,                    n.last_name = r1.lname       WHEN NOT MATCHED         AND metadata$action = 'INSERT' THEN         INSERT (id, first_name, last_name)           VALUES (r1.id, r1.fname, r1.lname);  -- Start the task. ALTER TASK raw_to_names RESUME; ``` | Copy code  ``` -- Create a landing table to store -- raw JSON data. CREATE OR REPLACE TABLE raw   (var VARIANT);  -- Create a dynamic table containing -- the names of office visitors from -- the raw data. -- Keep the data within 1 minute of -- the base table. CREATE OR REPLACE DYNAMIC TABLE dt_visitors   TARGET_LAG = '1 minute'   WAREHOUSE = transform_wh   REFRESH_MODE = ADAPTIVE   AS     SELECT       var:id::int id,       var:fname::string first_name,       var:lname::string last_name     FROM raw; ``` |

Expand

Show lessSee more

The dynamic table approach replaces four objects and MERGE logic with a single SELECT definition.

## When NOT to use dynamic tables

Don’t use dynamic tables when your pipeline has any of the following requirements. Use streams and tasks
or materialized views instead, as noted.

### You need DML on the output table

A SELECT-based dynamic table without a frozen region doesn’t accept INSERT, UPDATE, DELETE, MERGE, TRUNCATE TABLE, or INSERT
OVERWRITE statements. For the statements that a dynamic table with a [frozen region](/user-guide/dynamic-tables/frozen-regions)
or a [custom incremental dynamic table](/user-guide/dynamic-tables/custom-incrementalization) accepts, see
[Insert, update, and delete rows in dynamic tables](/user-guide/dynamic-tables/insert-update-delete-rows).

If your pipeline must change rows outside a frozen region and a custom incremental dynamic table can’t meet the
requirement, use streams and tasks with a standard table. Deleting personal data, such as for a GDPR erasure request,
doesn’t by itself require streams and tasks; see
[Delete personal data for an erasure request](/user-guide/dynamic-tables/insert-update-delete-rows#label-dynamic-tables-row-changes-erasure).

### You need stored procedures or external functions

The dynamic table definition can’t call stored procedures, external functions, or tasks. If your pipeline
requires procedural logic, conditional branching, or external API calls, use streams and tasks.

### You need sub-minute data freshness

The minimum target lag for a dynamic table is 1 minute. If you need always-current data with no lag,
use materialized views. If you need sub-minute freshness with custom logic, use streams and tasks.

### You need MERGE or complex upsert patterns

The definition of a SELECT-based dynamic table is a declarative query, so it can’t be a `MERGE` statement. If you can express
your logic as a single `MERGE` or `INSERT` statement, use a
[custom incremental dynamic table](/user-guide/dynamic-tables/custom-incrementalization). If your pipeline relies on
multi-statement upsert logic, use streams and tasks.

### You need surrogate key generation

Dynamic tables don’t support sequence functions (SEQ1, SEQ2), UUID\_STRING, or RANDOM() in incremental
refresh. For a SELECT-based dynamic table, AUTO resolves when you create the table: to ADAPTIVE only when the
definition supports incremental refresh and Snowflake expects incremental refresh to be more cost- and time-effective than full refresh.
Otherwise, AUTO resolves to FULL. A definition that uses these functions therefore gets a full refresh; see
[AUTO refresh](/user-guide/dynamic-tables/refresh-modes#label-dynamic-tables-refresh-auto). If your pipeline generates surrogate keys with
these functions, use streams and tasks. VOLATILE scalar UDFs are supported in incremental refresh
only in the top-level SELECT list. APPROX\_COUNT\_DISTINCT, APPROX\_PERCENTILE, and APPROX\_TOP\_K
support incremental refresh only in the SELECT clause.

Timestamp functions like CURRENT\_TIMESTAMP are supported in WHERE/HAVING/QUALIFY clauses. See [supported queries](/user-guide/dynamic-tables/supported-queries#label-dynamic-tables-intro-supported-nondeterministic-functions) for the full matrix.

### You need schema evolution without reinitialization

Changing the SELECT text of a dynamic table (for example, adding a column to the SELECT) reinitializes the
dynamic table, including when you use CREATE OR ALTER DYNAMIC TABLE. Property changes such as TARGET\_LAG or
WAREHOUSE don’t. To check a change before you apply it, use EXPLAIN CHANGES; see
[Check whether a change reinitializes your dynamic table](/user-guide/dynamic-tables/predict-refresh#label-dynamic-tables-predict-refresh-reinit). For the full
list of triggers, see [What triggers reinitialization](/user-guide/dynamic-tables/modify#label-dynamic-tables-evolving-reinitialization-triggers).

The following options let a dynamic table evolve without reprocessing all of its data:

- `SELECT *` definitions: Many base table column changes refresh incrementally instead of reinitializing; see [SELECT \* for automatic schema evolution](/user-guide/dynamic-tables/modify#label-dynamic-tables-evolving-select-star).
- Custom incremental dynamic tables: When you change the `REFRESH USING` statement, the next refresh
  continues from the last successful refresh instead of reprocessing all data; see [Custom incrementalization](/user-guide/dynamic-tables/custom-incrementalization).
- Frozen regions (`FROZEN WHERE`): When you change the SELECT text, Snowflake reinitializes only the active region.
  The frozen region isn’t reinitialized; see [Frozen regions and backfill](/user-guide/dynamic-tables/frozen-regions).

If your pipeline requires frequent schema changes without reprocessing all data and none of these options
fits, use streams and tasks with ALTER TABLE.

### Your definition is a simple single-table query

If you only need to accelerate a query against a single base table without joins, a materialized view
is more efficient. The query optimizer automatically rewrites queries to use the materialized view, which
doesn’t happen with dynamic tables.

Key limitations

- A single account can hold a maximum of 50,000 dynamic tables.
- Most dynamic tables don’t accept INSERT, UPDATE, DELETE, MERGE, TRUNCATE TABLE, or INSERT OVERWRITE statements. For the exceptions, see [Insert, update, and delete rows in dynamic tables](/user-guide/dynamic-tables/insert-update-delete-rows).
- You can’t create a temporary dynamic table.
- Dynamic tables don’t support base objects that include directory tables, external tables, streams, or materialized views. Supported base objects include Snowflake-managed and externally managed Iceberg tables and [Delta Direct tables](/user-guide/tables-iceberg-delta-direct); see [Supported queries for dynamic tables](/user-guide/dynamic-tables/supported-queries).
- Frozen region predicates have restrictions on supported expressions. For details, see [Frozen regions and backfill](/user-guide/dynamic-tables/frozen-regions).
- After failover, dynamic Iceberg tables and dynamic tables with Iceberg base tables reinitialize instead of continuing incremental refresh. For details, see [Continuing incremental refresh after failover](/user-guide/dynamic-tables/replication#label-continue-incremental-refresh-eligibility).

For the full list of limitations, see [CREATE DYNAMIC TABLE](/sql-reference/sql/create-dynamic-table).

## What’s next

After choosing your approach:

- To create your first dynamic table, see [Create a dynamic table](/user-guide/dynamic-tables/create).
- To understand how refresh modes work, see [Dynamic table refresh modes](/user-guide/dynamic-tables/refresh-modes).
- To set up a multi-table pipeline, see [Set the target lag for a dynamic table](/user-guide/dynamic-tables/target-lag).
- To find and fix common problems in existing dynamic tables, see [Dynamic Tables Insights](/user-guide/dynamic-tables/insights).
- To feed incremental refreshes from base tables that you reload with INSERT OVERWRITE, see
  [Optimize input data for dynamic tables](/user-guide/dynamic-tables/input-data-optimization).
- To run refreshes with a specific user’s privileges, see [Dynamic table access control](/user-guide/dynamic-tables/privileges).
- For queries supported in dynamic table definitions, see [Supported queries for dynamic tables](/user-guide/dynamic-tables/supported-queries).
- If your pipeline calls AI functions, see [Use AI functions in dynamic tables](/user-guide/dynamic-tables/ai-functions).
- To move an existing streams and tasks pipeline to dynamic tables, see [Migrate from streams and tasks to dynamic tables](/user-guide/dynamic-tables/migrate-streams-tasks).
- If you chose streams and tasks, see [Introduction to streams](/user-guide/streams-intro) and [Introduction to tasks](/user-guide/tasks-intro).
- If you chose materialized views, see [Working with Materialized Views](/user-guide/views-materialized).
