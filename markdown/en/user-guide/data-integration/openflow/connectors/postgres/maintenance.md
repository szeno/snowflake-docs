# Openflow Connector for PostgreSQL Maintenance

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes important maintenance considerations and best practices for
maintaining the Openflow Connector for PostgreSQL when making changes to the source PostgreSQL database.
In addition, this topic describes how to restart table replication and reinstall the connector.

## Check the replication status of a table

Interim failures, such as connection errors or temporary source unavailability during a high-availability failover, do not prevent table replication. Replicated tables keep their current status and the connector retries on the next polling cycle. However, permanent failures, such as unsupported data types, prevent table replication.

To troubleshoot replication issues or verify that a table has been successfully removed from the replication flow, check the Table State Store:

1. In the Openflow runtime canvas, right-click a processor group and choose **Controller Services**. A table listing controller services displays.
2. Locate the row labeled **Table State Store**, click the **More** [![Three vertical dots indicating more options](/static/images/icons/vertical-more-icon.png)](/static/images/icons/vertical-more-icon.png) button on the right side of the row, and then choose **View State**.

A list of tables and their current states displays. Type in the search box to filter the list by table name. The possible states are:

- **NEW**: The table is scheduled for replication but replication hasn’t started.
- **SNAPSHOT\_REPLICATION**: The connector is copying existing data. This status displays until all records are stored in the destination table.
- **INCREMENTAL\_REPLICATION**: The connector is actively replicating changes. This status displays after snapshot replication ends and continues to display indefinitely until a table is either removed from replication or replication fails.
- **FAILED**: Replication has permanently stopped due to an error.

Note

The Openflow runtime canvas doesn’t display table status changes — only the current table status. However, table status changes are recorded in logs when they occur. Look for the following log message:

```
Replication state for table <database_name>.<schema_name>.<table_name> changed from <old_state> to <new_state>
```

If a permanent failure prevents table replication, remove the table from replication. After you address the problem that caused the failure, you can add the table back to replication. For more information, see [Restart table replication](#label-of-postgres-restart-table-replication).

To monitor the replication status of tables with metrics, see [Monitor the Openflow Connector for PostgreSQL](/user-guide/data-integration/openflow/connectors/postgres/monitor).

## Restart table replication

Restart replication for a table when it’s in a FAILED state or when you want to reload it
from scratch. The connector re-snapshots the table in place, so you don’t need to drop the
destination table. The steps depend on your connector generation; see
[Openflow gen 1 and gen 2](/user-guide/data-integration/openflow/gen2/openflow-generations).

### Gen 2

Requires Runtime Extensions version `2026.9.29.2` or later.

1. On **Installed Connectors**, open the menu for the connector and select **View details**.
2. Select **Reload tables**, select the tables to reload, and then select **Reload selected tables**.
3. To check progress, on **View details**, select **Reload tables** again and look at the **Status**
   column. The status of each reloaded table moves from **New** to **Snapshot** and then to
   **Incremental**. Select **Cancel** to close the dialog without reloading.

### Gen 1

Requires Runtime Extensions version `2026.6.18.9` or later and connector version `0.55.0`
or later. On earlier versions, re-snapshotting a table that already exists in Snowflake fails
instead of reloading in place. Upgrade Runtime Extensions first, and then upgrade the
connector flow.

To restart replication for a gen 1 connector, remove the tables from replication and then
add them back:

A table in a FAILED state (for example, due to a missing primary key or an unsupported schema change) does not restart automatically. If one or more tables enter a FAILED state or you need to restart replication from scratch, use the following procedure to remove and re-add the table or tables to replication.

Note

If the failure was caused by an issue in the source table such as a missing primary key, resolve that issue in the source database before continuing.

1. Remove the table or tables from replication, using one of the following methods:

   - Add the tables to the **Re-snapshot Table Exclusions** parameter to temporarily exclude them from replication. This approach is convenient when the tables are matched by an **Included Table Regex** that you don’t want to change.
   - In the **Ingestion Parameters** context, either remove the tables from **Included Table Names** or modify the **Included Table Regex** so the tables are no longer matched.
2. Verify the tables have been removed:

   1. In the Openflow runtime canvas, right-click a processor group and choose **Controller Services**.
   2. In the table listing controller services, locate the **Table State Store** row, click the three vertical dots on the right side of the row, then choose **View State**.

   Important

   You must wait until the state of each table is fully removed from this list before proceeding. Don’t continue until this configuration change has completed.
3. Wait until all queues in the connector are empty before you re-add the tables. When all FlowFiles have been processed, the **Queued** value on the connector’s processor group becomes zero.

   Warning

   Don’t re-add the tables while change events that were captured before you removed them are still queued. When you re-add a table, the connector loads the new snapshot in append-only mode, so any leftover change event that merges into the table after the re-snapshot might create duplicate rows in the destination table.
4. Re-add the tables by reversing the change you made in the first step: either remove the tables from **Re-snapshot Table Exclusions**, or add them back to **Included Table Names** or **Included Table Regex**.

   You do not need to drop the destination tables first. The connector re-snapshots each table in place: it makes a zero-copy [clone](/sql-reference/sql/create-clone) of the current destination table to an archive table named `<destination_table>_ARCHIVE_<timestamp>`, clears the destination table, and then loads the fresh snapshot into the same destination table. Because the destination table object is preserved, dependent objects such as streams remain attached and continue to work.

   The archive table retains a copy of the destination table’s contents from immediately before the reload, as a safeguard. The connector does not read from or write to it again, so you can drop it at any time once the backup is no longer needed, typically after you confirm that the re-snapshot completed and the destination data is correct.
5. Verify the restart: Check the **Table State Store** using the instructions given previously. The state of each table should appear with the status NEW, then transition to SNAPSHOT\_REPLICATION, and finally to INCREMENTAL\_REPLICATION.

## Replicate values larger than 16 MB

By default, the connector replicates individual values up to 16 MB. To replicate larger values, set **Oversized Value Strategy** to **Prune Row**. **Prune Row** follows the Snowpipe Streaming limits for data types and rows and doesn’t use the per-value limit. For details, see [Oversized values](/user-guide/data-integration/openflow/connectors/postgres/about#label-postgres-oversized-values).

Most accounts support **Prune Row** without any extra configuration. If your account was intentionally configured to stay on earlier Snowpipe Streaming limits, contact Snowflake Support before you switch.

Important

The 128 MB limit applies in two ways: it’s both the maximum size of a single value and the maximum total size of a row. The connector adds metadata columns to every replicated row (`_SNOWFLAKE_UPDATED_AT`, `_SNOWFLAKE_INSERTED_AT`, `_SNOWFLAKE_DELETED`) that count toward the per-row limit, along with all other columns in the row. As a result, a single value can’t reach the full 128 MB in practice when the row includes other data.

Note

In Snowflake, the maximum size for `BINARY` is **64 MB** (`BINARY(67108864)`), even with **Prune Row** enabled. Only `VARCHAR`, `VARIANT`, `ARRAY`, and `OBJECT` columns can hold up to 128 MB.

### Revert a raised per-value limit

If you raised **Oversized Value Limit** to `128 MB` on a gen 1 connector, revert it before you upgrade the connector. Connectors that use **Prune Row** don’t need this customization, so they upgrade without extra steps.

1. Set **Oversized Value Strategy** to **Prune Row**. For details, see [PostgreSQL Destination Parameters](/user-guide/data-integration/openflow/connectors/postgres/setup#label-of-postgres-destination-parameters).
2. Reset **Oversized Value Limit** to `16 MB` on both of the following processors:

   - **Fetch Table Rows** (in the **Snapshot Load** group)
   - **Read PostgreSQL CDC Stream** (in the **Incremental Load** group)

   For each processor:

   1. Locate the processor in the flow. On the connector canvas, you can use the search box in the top-right corner to find processors by name.
   2. Right-click the processor and select **Configure**.
   3. Open the **Properties** tab.
   4. Set **Oversized Value Limit** to `16 MB`.
   5. Apply the change.

### Performance considerations

Replicating large values increases the amount of data that the connector loads into memory and moves through the flow, which raises the load on both the runtime and the warehouse. Size the runtime and warehouse accordingly.

During both snapshot and incremental replication, the queue in front of the **Upload Rows via Snowpipe Streaming 2** processor can fill with FlowFiles and trigger back pressure, which consumes a large amount of runtime disk space. For larger tables, use a Large runtime to provide additional storage. For guidance on choosing a size, see [Runtime sizing](/user-guide/data-integration/openflow/connectors/cdc-runtime-sizing#label-openflow-cdc-runtime-sizing).

#### Snapshot replication

With the Standard snapshot fetch strategy, the product of `fetchSize * rowSize * concurrentQueries` can’t exceed the heap size of the NiFi runtime, where:

- `fetchSize` is the number of rows fetched per query, set on the **Fetch Table Rows** processor (default: 100).
- `rowSize` is the size of a single row being fetched.
- `concurrentQueries` is the number of tables snapshotted at once, set by **Concurrent Snapshot Queries** (default: 2).

With the Adaptive strategy, which is the default, the connector limits the number of rows per fetch on its own. For more information, see [Choose a snapshot fetch strategy](#label-of-postgres-snapshot-fetch-strategy).

The memory requirement applies even when **Oversized Value Strategy** is set to **Set Null** or **Prune Row**, because the connector must load each oversized value into memory before it can replace the value with `NULL` or prune it.

If the source database contains many densely packed oversized values, consider excluding the affected column from replication before you start the snapshot. For example, if a column contains 1 GB values, loading even nine rows (~9 GB) can exhaust the heap and cause an out-of-memory error on a Medium runtime.

To speed up snapshot replication, you can increase the number of channels that the **Upload Rows via Snowpipe Streaming 2** processor uses. The number of channels is set by the processor’s **Channel Group** property, which defaults to `${chunk.index:isEmpty():ifElse('1', ${chunk.index:mod(8)})}`.

To increase the number of channels:

1. Locate the **Upload Rows via Snowpipe Streaming 2** processor in the flow.
2. Stop the processor. You must stop the processor before you can change its properties.
3. Right-click the processor and select **Configure**.
4. Open the **Properties** tab.
5. In the **Channel Group** property, increase the value `8` in the expression. For example, change `8` to `16` to double the number of channels.
6. Apply the change.
7. Start the processor.

Warning

While a snapshot replication is in progress, only increase the number of channels. Decreasing the number of channels during an active snapshot can cause data loss.

#### Incremental replication

When the source produces frequent changes to rows that contain large values, you might need a Large warehouse. With smaller warehouses, replicating many 8 MB rows can cause an out-of-memory error. By contrast, replicating 128 MB rows with continuous merges completes without warehouse errors, because the connector streams the data file by file through the **Upload Rows via Snowpipe Streaming 2** processor and the merge processes it gradually.

## Choose a snapshot fetch strategy

During snapshot replication, the connector copies the existing rows of each table from PostgreSQL to Snowflake. It reads the rows in batches, and the snapshot fetch strategy controls how many rows each request to PostgreSQL returns. This number affects both memory use and speed:

- If requests return too many rows, a table with wide rows can use more memory than the runtime has, and the runtime restarts with an out-of-memory error. When the number of rows is fixed, the connector retries with the same number and can fail repeatedly.
- If requests return too few rows, the snapshot needs many round trips to the source database, which slows it down, especially when the source database is far from the runtime.

You can choose between two strategies:

- **Adaptive** (default): The connector sets the number of rows for each table based on the rows that the table returns. It starts with requests of 10 rows and increases the number of rows per request as the snapshot of the table progresses. The number of rows is limited by **Max Fetch Bytes** divided by the size of the largest row that the connector has read from the table so far. As a result, tables with wide rows get fewer rows per request, which protects the runtime from running out of memory, and tables with narrow rows get more rows per request, which makes the snapshot faster. After a runtime restart, the connector starts again from 10 rows, so it doesn’t repeat the request size that caused an out-of-memory error. Adaptive needs no tuning.
- **Standard**: Every request returns a fixed number of rows (100), regardless of the row width.

To change the strategy, set the **Snapshot Fetch Strategy** parameter. For more information, see [Gen 2 parameters](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-gen2-parameters) for gen 2 and [PostgreSQL Ingestion Parameters](/user-guide/data-integration/openflow/connectors/postgres/setup#label-of-postgres-ingestion-parameters) for gen 1.

### Compare the strategies

The strategies differ in memory use and in speed.

For memory use, Standard returns the same number of rows for every table, so the memory that a request needs grows with the row width. A number that works for narrow rows can exhaust a Small or Medium runtime on a table with wide rows. Adaptive limits the memory for one request by **Max Fetch Bytes**, so memory use doesn’t grow with the row width.

For speed, each request is a round trip to the source database, and every round trip takes time, especially when the source database is far from the runtime. Standard reads rows at a steady rate from the first row to the last. Adaptive starts more slowly, and then reads much faster after the number of rows per request has grown.

![A line chart of rows read from one table over time. Standard is a straight line because it reads at a constant rate. Adaptive starts more slowly while the number of rows per request grows, and then reads much faster and overtakes Standard. Smaller tables finish sooner with Standard. Larger tables finish sooner with Adaptive.](/static/images/openflow/openflow-postgres-snapshot-fetch-strategies.svg)

As a result, Standard finishes smaller tables sooner, because Adaptive is still ramping up when the table ends. Adaptive finishes larger tables sooner, and the difference grows with the size of the table. With the default settings, narrow rows, and a source database that has high network latency, Adaptive becomes faster for tables of more than roughly 2 million rows. The actual size depends on the row width, the network latency, and **Max Fetch Bytes**. For example, with wide rows or a low **Max Fetch Bytes**, Adaptive can’t increase the number of rows per request as far, so it becomes faster only for larger tables. Use this number as a starting point and not as a threshold.

Keep Adaptive when:

- Your tables have wide rows, or row widths vary between tables. Adaptive limits each request by the size of the largest row, which protects the runtime from running out of memory without lowering the number of rows for every table.
- Your largest tables have millions of rows. Adaptive needs far fewer round trips for these tables, which matters most when the source database is far from the runtime.

Use Standard when:

- Most of your rows are in smaller tables, such as many small tables. The ramp-up never pays off for these tables.
- Your rows are narrow and you want requests of a constant, predictable size. For the memory this requires, see [Snapshot replication](#label-of-postgres-snapshot-replication-memory).

### Adjust Max Fetch Bytes

With Adaptive, **Max Fetch Bytes** (default 10 MB) is the approximate amount of data that one request for one table can load into memory. Each concurrent snapshot query can use up to this amount. To change it, set the **Max Fetch Bytes** parameter, which is available only when **Snapshot Fetch Strategy** is Adaptive.

If Adaptive stays at a small number of rows per request, raise **Max Fetch Bytes** on a larger runtime. If snapshots still run out of memory, lower it or use a larger runtime.

Keep the following in mind when you adjust it:

- The connector measures row size before **Set Null** or **Prune Row** replace oversized values, so one oversized value keeps the number of rows per request low for the rest of that table’s snapshot.
- The limit is based on rows that the connector has already read, so an unusually wide row can still use more memory than **Max Fetch Bytes** for that one request.
- After a runtime restart, the number of rows per request starts again at 10 for every table and then increases again.
- If other connectors run on the same runtime, they share its memory with the snapshot queries of this connector. In that case, lower **Max Fetch Bytes** so that the memory used by all concurrent snapshot queries of all the connectors stays within what the runtime has available. For more information, see .

## Enable error logging on an existing schema

When you set the **Error Handling Strategy** parameter to **Log Errors and Continue**, the connector enables error logging automatically only on tables that it creates afterward. Tables that the connector created earlier don’t capture rejected rows until you turn on error logging for them. For more information about the error-handling strategies, see [Error handling for invalid rows](/user-guide/data-integration/openflow/connectors/postgres/about#label-postgres-error-handling).

Because the connector stores journal tables in the same schema as the destination tables, you can turn on error logging for a whole destination schema at once. Run the following stored procedure once per destination schema. Replace `my_database` with your destination database and `my_schema` with the destination schema.

Note

The schema name is passed as a quoted identifier (for example, `'"my_schema"'`) so it matches the exact, case-sensitive name that the connector created. For more information about how the connector names destination schemas, see [PostgreSQL Destination Parameters](/user-guide/data-integration/openflow/connectors/postgres/setup#label-of-postgres-destination-parameters).

Copy code

```
USE DATABASE my_database;

WITH enable_error_logging AS PROCEDURE (schema_name STRING)
RETURNS STRING
LANGUAGE SQL
AS
$$
DECLARE
  tables RESULTSET;
  table_count NUMBER DEFAULT 0;
BEGIN
  SHOW TABLES IN SCHEMA IDENTIFIER(:schema_name);

  -- Assign AFTER SHOW TABLES so LAST_QUERY_ID() refers to that result
  tables := (
    SELECT "database_name", "schema_name", "name"
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
    WHERE "kind" = 'TABLE'
  );

  FOR t IN tables DO
    -- Double-quote each identifier so names with special characters are handled safely
    EXECUTE IMMEDIATE
      'ALTER TABLE "' || REPLACE(t."database_name", '"', '""') || '".' ||
      '"'             || REPLACE(t."schema_name",   '"', '""') || '".' ||
      '"'             || REPLACE(t."name",          '"', '""') || '" ' ||
      'SET ERROR_LOGGING = TRUE';

    table_count := table_count + 1;
  END FOR;

  RETURN 'Enabled ERROR_LOGGING on ' || table_count || ' table(s) in schema ' || :schema_name;
END;
$$
CALL enable_error_logging('"my_schema"');
```

### Verify that error logging is enabled

To confirm that error logging is enabled on every table in a schema, run the following procedure. It reports how many tables have error logging enabled and how many don’t.

Copy code

```
USE DATABASE my_database;

WITH verify_error_logging AS PROCEDURE (schema_name STRING)
RETURNS STRING
LANGUAGE SQL
AS
$$
DECLARE
  tables RESULTSET;
  probe RESULTSET;
  total_tables          NUMBER DEFAULT 0;
  logging_enabled       NUMBER DEFAULT 0;
  disabled_or_invisible NUMBER DEFAULT 0;
BEGIN
  SHOW TABLES IN SCHEMA IDENTIFIER(:schema_name);

  -- Assign AFTER SHOW TABLES so LAST_QUERY_ID() refers to that result
  tables := (
    SELECT "database_name", "schema_name", "name"
    FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
    WHERE "kind" = 'TABLE'
  );

  FOR t IN tables DO
    total_tables := total_tables + 1;

    -- Probe ERROR_TABLE(): it succeeds only when error logging is enabled and visible
    BEGIN
      probe := (
        EXECUTE IMMEDIATE
          'SELECT 1 FROM ERROR_TABLE(' ||
          '"' || REPLACE(t."database_name", '"', '""') || '".' ||
          '"' || REPLACE(t."schema_name",   '"', '""') || '".' ||
          '"' || REPLACE(t."name",          '"', '""') || '"' ||
          ') LIMIT 1'
      );
      logging_enabled := logging_enabled + 1;
    EXCEPTION
      WHEN STATEMENT_ERROR THEN
        disabled_or_invisible := disabled_or_invisible + 1;
    END;
  END FOR;

  RETURN 'schema='                                  || :schema_name ||
         ', total_tables='                          || total_tables ||
         ', error_logging_enabled='                 || logging_enabled ||
         ', error_logging_disabled_or_not_visible=' || disabled_or_invisible;
END;
$$
CALL verify_error_logging('"my_schema"');
```

## Upgrading PostgreSQL

How you handle the connector during a PostgreSQL upgrade depends on whether you’re upgrading to the next minor or major version.

Minor version upgrades

- Are data-safe.
- Require no special treatment.
- Require stopping the connector for the duration of the upgrade to avoid reporting connectivity issues.
- Continue replicating, after the upgrade, with no data loss.

Major version upgrades

- Drop replication slots, including the one that the connector uses, when you upgrade from PostgreSQL 16 or an earlier version. Upgrades from PostgreSQL 17 preserve replication slots. For more information, see [PostgreSQL 17 and later versions upgrades](#label-postgres-upgrade-note).
- Always require dropping replication slots on Amazon Aurora, including on PostgreSQL 17 and later. Aurora doesn’t start a major version upgrade while a logical replication slot exists.
- When the replication slot is dropped, require either re-snapshotting all tables or stopping all writes to the source database for the whole upgrade. For more information, see [Upgrade with re-snapshotting tables](#label-postgres-upgrade-resnapshot) and [Upgrade without re-snapshotting tables](#label-postgres-upgrade-incremental-only).

To perform a minor version upgrade, do the following:

1. Stop the connector:
   - Gen 2: On the **Installed Connectors** tab, open the connector’s menu and select **Stop**. For other ways to stop a connector, see [Start and stop data movement](/user-guide/data-integration/openflow/gen2/manage-connector-lifecycle#label-openflow-connector-lifecycle-start-stop).
   - Gen 1: Stop all Processors and Controller Services in the connector.
2. Upgrade PostgreSQL.
3. Start the connector:
   - Gen 2: On the **Installed Connectors** tab, open the connector’s menu and select **Start**.
   - Gen 1: Enable all Controller Services, and then start the connector’s process group. For more information, see [Run the flow](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-run-the-flow).

To perform a major version upgrade, follow one of the procedures in the following sections. Both approaches work with gen 1 and gen 2 connectors. A gen 2 connector always has to be reinstalled and configured again. A gen 1 connector doesn’t need to be reinstalled.

### Upgrade with re-snapshotting tables

This approach works even if writes to the source database continue during the upgrade because the connector re-snapshots every table after the upgrade.

You don’t need to drop or rename the destination tables. The connector re-snapshots each table in place, which preserves the destination table object along with dependent objects such as streams. Before it loads the fresh snapshot, the connector saves a copy of the previous contents in an archive table named `<destination_table>_ARCHIVE_<timestamp>`, which you can drop once you’ve confirmed that the re-snapshot completed. For more information, see [Restart table replication](#label-of-postgres-restart-table-replication).

#### Gen 2

To upgrade with a gen 2 connector, do the following:

1. Note the connector’s current configuration, including the source connection settings and the tables that it replicates. You need these values to configure the new connector.
2. Remove the connector by stopping, deleting, and then dropping it. For instructions, see [Remove a connector](/user-guide/data-integration/openflow/gen2/manage-connector-lifecycle#label-openflow-connector-lifecycle-remove).
3. Upgrade PostgreSQL.
4. Install a new instance of the connector and configure it with the setup wizard or SQL, using the values that you noted earlier and the same destination database and schema. For more information, see [Set up the Openflow Connector for PostgreSQL](/user-guide/data-integration/openflow/connectors/postgres/setup).
5. Start the connector. It creates a new replication slot and re-snapshots every table.

#### Gen 1

To upgrade with a gen 1 connector, do the following:

1. Remove all tables from replication in the connector by clearing the **Included Table Names** and **Included Table Regex** parameters.
2. Wait until all queues in the connector are empty.
3. Stop the connector, including all Processors and Controller Services.
4. Clear the state of the CDC processor:
   1. Open the **Incremental Load** group in the connector.
   2. Right-click the top Processor in the group, **Read PostgreSQL CDC Stream**, and select **View state**.
   3. Click **Clear state**.
   4. Click **Close**.
5. Upgrade PostgreSQL.
6. Restart the connector. A new replication slot is created.
7. Re-add all tables to the **Included Table Names** or **Included Table Regex** parameters.

### Upgrade without re-snapshotting tables

If no writes reach the source database for the whole duration of the upgrade, you can keep the data that the connector already replicated and continue with incremental replication only.

Warning

No writes of any kind, whether DML or DDL, can reach the replicated database from the moment you stop writes until all tables are back in incremental replication. The new replication slot starts at the current write-ahead log position, so any change made during that window is lost and there’s no way to recover it without a new snapshot.

The order of the first steps matters: stop writes to the source database, wait until the connector processes all remaining changes, and only then remove tables from replication or remove a gen 2 connector. The connector discards FlowFiles for tables that it no longer replicates, so removing tables earlier causes data gaps. For more information about when the connector discards FlowFiles, see [Start and stop data movement](/user-guide/data-integration/openflow/gen2/manage-connector-lifecycle#label-openflow-connector-lifecycle-start-stop).

#### Gen 2

To upgrade with a gen 2 connector without re-snapshotting tables, do the following:

1. Note the connector’s current configuration, including the source connection settings and the tables that it replicates. You need these values to configure the new connector.
2. Stop all writes to the source database, and keep them stopped for the rest of this procedure.
3. Wait until all queues in the connector are empty, so that every change captured before writes stopped is merged into the destination tables. To see the queues, on the **Installed Connectors** tab, open the connector’s menu and select **View canvas**. When all FlowFiles have been processed, the **Queued** value on the connector’s process group becomes zero. If you changed the **Merge Task Schedule CRON** parameter, the queues aren’t emptied until the next scheduled run. To empty them sooner, set the parameter to `* * * * * ?`. For more information about the read-only canvas, see [Verify ingestion (dashboard, destination database, read-only canvas)](/user-guide/data-integration/openflow/gen2/setup-connector-wizard#label-openflow-connector-wizard-verify-flow).
4. Remove the connector by stopping, deleting, and then dropping it. For instructions, see [Remove a connector](/user-guide/data-integration/openflow/gen2/manage-connector-lifecycle#label-openflow-connector-lifecycle-remove).
5. Upgrade PostgreSQL.
6. Install a new instance of the connector and configure it with the setup wizard or SQL, using the values that you noted earlier and the same destination database and schema. In the **Migration** step, set **Ingestion Type** so that tables go straight to incremental replication. For more information, see [Gen 2 parameters](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-gen2-parameters).
7. Start the connector. It creates a new replication slot, and the tables bypass the snapshot phase and replicate incrementally into the existing destination tables.
8. On the connector’s details page in the [Openflow Connectors Dashboard](/user-guide/data-integration/openflow/connectors-dashboard), confirm that every table reaches the **Incremental Replication** phase.
9. Resume writes to the source database.
10. Set **Ingestion Type** back to its default and apply the change, so that tables you add later still get a snapshot.

#### Gen 1

To upgrade with a gen 1 connector without re-snapshotting tables, do the following:

1. Stop all writes to the source database, and keep them stopped for the rest of this procedure.
2. Wait until all queues in the connector are empty, so that every change captured before writes stopped is merged into the destination tables. If you changed the **Merge Task Schedule CRON** parameter, the queues aren’t emptied until the next scheduled run. To empty them sooner, set the parameter to `* * * * * ?`.
3. Remove all tables from replication in the connector by clearing the **Included Table Names** and **Included Table Regex** parameters.
4. Confirm that the state of the **Table State Store** controller service no longer lists any tables. For instructions on viewing table state, see [Check the replication status of a table](#label-of-postgres-check-table-replication-status).
5. Stop the connector, including all Processors and Controller Services.
6. Clear the state of the CDC processor:
   1. Open the **Incremental Load** group in the connector.
   2. Right-click the top Processor in the group, **Read PostgreSQL CDC Stream**, and select **View state**.
   3. Click **Clear state**.
   4. Click **Close**.
7. Upgrade PostgreSQL.
8. In the `PostgreSQL Ingestion Parameters` context, set the `Ingestion Type` parameter to `incremental`. For more information, see [Openflow Connector for PostgreSQL: Set up incremental replication without snapshots](/user-guide/data-integration/openflow/connectors/postgres/incremental-replication).
9. Restart the connector. A new replication slot is created.
10. Re-add all tables to the **Included Table Names** or **Included Table Regex** parameters. The tables bypass the snapshot phase and replicate incrementally into the existing destination tables.
11. Confirm that every table reaches the status INCREMENTAL\_REPLICATION in the **Table State Store** controller service. For instructions on viewing table state, see [Check the replication status of a table](#label-of-postgres-check-table-replication-status).
12. Resume writes to the source database.
13. Set the `Ingestion Type` parameter back to `full`, so that tables you add later still get a snapshot.

### PostgreSQL 17 and later versions upgrades

PostgreSQL 17 improved upgrading such that it no longer requires dropping replication slots when upgrading to later versions such as 17.1 » 18.0.
Upgrading to PostgreSQL 17.0 or later from prior versions (16 and earlier) drops replication slots and should be treated as a major upgrade.
This improvement doesn’t apply to Amazon Aurora, where every major version upgrade requires dropping replication slots.
Future versions of PostgreSQL may also improve the upgrade process further.

If the connector is using failover slot support, ensure the slot is caught up and not conflicting before starting the upgrade. See [Additional step when running pg\_upgrade](/user-guide/data-integration/openflow/connectors/postgres/failover#label-postgres-failover-pg-upgrade).

## Reclaim journal table storage

Journal tables hold every change to a replicated table. The connector never drops them. It reads each
journal through an append-only stream on top of it until all of the journal’s changes are merged. To
reclaim storage, you can:

- Truncate all journal tables at any time.
- Drop the journal tables of source tables that were removed from replication, together with their
  streams.
- Drop older-generation journal tables of actively replicated source tables once all their changes
  have been merged into the destination table.

Important

For actively replicated source tables, don’t drop journal streams, and don’t drop a journal table
while its stream exists. Doing so disrupts ingestion for that table, and you might need to restart
table replication to recover.

Each journal table has a stream with the same name, followed by `_STREAM`. An older-generation
journal table is fully merged when its stream no longer exists, because the connector drops that
stream after merging the journal’s last changes.

To check which journal streams still exist for a table, for example `orders`:

Copy code

```
SHOW STREAMS LIKE 'ORDERS_JOURNAL_%' IN SCHEMA <destination_database>.<destination_schema>;
```

To drop a removed table’s journal and its stream:

Copy code

```
DROP STREAM IF EXISTS <destination_database>.<destination_schema>.<journal_table_name>_STREAM;
DROP TABLE IF EXISTS <destination_database>.<destination_schema>.<journal_table_name>;
```

For example, if your connector is set to actively replicate source table `orders`, and you have
earlier removed table `customers` from replication, you might have the following journal tables. In
this case you can drop both `customers` journal tables and their streams. You can drop
`ORDERS_JOURNAL_1782136437_1` once its stream `ORDERS_JOURNAL_1782136437_1_STREAM` no longer exists.
Don’t drop `ORDERS_JOURNAL_1782136437_2`.

```
CUSTOMERS_JOURNAL_1782136401_1
CUSTOMERS_JOURNAL_1782136401_2
ORDERS_JOURNAL_1782136437_1
ORDERS_JOURNAL_1782136437_2
```

With case-insensitive **Object Identifier Resolution**, the default for gen 2 connectors, these names
are uppercase. With case-sensitive resolution, the default for gen 1 connectors, the names keep
their source case, so you must enclose them in double quotes in SQL, for example
`"orders_JOURNAL_1782136437_2"`.

## Stop or delete the connector

When stopping or removing the connector, you have to consider the [replication slot](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS) that the connector uses.

The connector creates its own replication slot with a name starting with
`snowflake_connector_` followed by a random suffix. As the connector reads the replication stream,
it advances the slot, so that PostgreSQL can trim its WAL log and free up disk space.

When the connector is paused, the slot isn’t advanced, and changes to the source database keep increasing the WAL
log size. Keep any pause within the 72-hour WAL window described in
,
especially on high-traffic databases. If PostgreSQL removes WAL the slot still needs, the affected
tables require a full reload.

The connector never drops its replication slot, even when you stop, terminate, or remove the connector by any means.
To free the slot, drop it manually on the source database:

Copy code

```
SELECT pg_drop_replication_slot('<slot_name>');
```

If you have multiple connector instances replicating from the same PostgreSQL database,
each instance will create its own uniquely named replication slot. When dropping a replication slot manually, make sure
it’s the right one. To find the slot that a connector uses, see [Recover from an invalidated replication slot](#label-postgres-recover-invalidated-slot).

## Recover from an invalidated replication slot

PostgreSQL invalidates a replication slot when the slot falls so far behind that the WAL it still needs exceeds
`max_slot_wal_keep_size`. The error message is similar to
`This slot has been invalidated because it exceeded the maximum reserved size`. After a slot is invalidated, PostgreSQL
has removed WAL that the connector hasn’t read yet, so the connector can’t resume from that slot, and the changes in the
removed WAL can’t be recovered. You must drop the slot and re-snapshot every table.

To check the state of the connector’s slot, run the following query on the source database. The `invalidation_reason`
column is available in PostgreSQL 17 and later. On PostgreSQL 16 and earlier, remove it from the query.

Copy code

```
SELECT slot_name, active, wal_status, invalidation_reason
  FROM pg_replication_slots
  WHERE slot_name = '<slot_name>';
```

Replace `<slot_name>` with the name of the slot that this connector uses:

- If you set **Replication Slot Name** when you configured the connector, use that value.
- Otherwise, the connector created a slot named `snowflake_connector_` followed by a random suffix. To find the name,
  view the state of the processor that reads the replication stream:

  1. Open the connector’s canvas:
     - **Gen 2**: On the **Installed Connectors** tab, find your connector, open its menu, and select **View canvas**.
     - **Gen 1**: Open the runtime canvas, and then double-click the connector’s process group.
  2. Double-click the **Incremental Load** process group to open it.
  3. Right-click the **Read PostgreSQL CDC Stream** processor at the beginning of the flow, and then select
     **View state**.
  4. Copy the value of the `replication.slot.name` key. This is the slot name.

Don’t identify the slot by the `snowflake_connector_` prefix alone. Every connector that replicates from the source
database has a slot with this prefix, and old slots can remain from connectors that were removed. A connector
can also leave its own earlier slot behind: it creates a new slot when its processor state is cleared or when
you set **Replication Slot Name** to a different name. Use the slot name from the processor state. If no other connector uses an old slot, drop it so that
PostgreSQL can free the WAL that the slot retains.

A `wal_status` of `lost` means that the slot is invalidated.

Before you start the recovery, find and record the slot name as described earlier. For gen 2, you can’t view the
connector’s canvas after you remove the connector.

To recover, follow the gen 1 or gen 2 procedure in [Upgrade with re-snapshotting tables](#label-postgres-upgrade-resnapshot). In place of the step that
upgrades PostgreSQL, drop the invalidated slot on the source database:

Copy code

```
SELECT pg_drop_replication_slot('<slot_name>');
```

Make sure that you drop the slot that this connector instance uses. When the connector starts again, it creates a new
replication slot and re-snapshots each table in place.

Note

Don’t only drop the slot and restart the same connector. The **Read PostgreSQL CDC Stream** processor keeps the slot
name in its state, so the connector tries to reuse the dropped slot and fails with an error similar to
`replication slot "<slot_name>" does not exist`. The procedure clears this state: gen 2 replaces the connector, and
gen 1 clears the processor’s state.

To make invalidation less likely, size `max_slot_wal_keep_size` for the WAL retention window described in
[Review server settings](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-review-server-settings), and keep any connector pause within that window.

## Troubleshoot WAL sender and replication slot errors

The **Read PostgreSQL CDC Stream** processor reports the following errors from PostgreSQL. The exact wording can vary
by PostgreSQL version.

| Error message | Cause and resolution |
| --- | --- |
| `permission denied to start WAL sender` (PostgreSQL 16 and later) or `must be superuser or replication role to start walsender` (PostgreSQL 15 and earlier) | The connector’s database user doesn’t have the `REPLICATION` attribute. On Amazon RDS or Amazon Aurora, grant `rds_replication` instead. See [Source database setup](/user-guide/data-integration/openflow/connectors/postgres/setup#source-database-setup) and [Openflow Connector for PostgreSQL: Security](/user-guide/data-integration/openflow/connectors/postgres/security). After you correct the user, restart the connector. |
| `number of requested standby connections exceeds max_wal_senders (currently <n>)` | All WAL sender processes are in use. This can happen even when only one connector replicates from the source. See [WAL sender limit reached](#label-postgres-wal-sender-limit). |
| `all replication slots are in use` | The source has reached `max_replication_slots`. Slots left behind by removed connectors still count toward this limit. Drop any slot that no connector uses, as described in [Stop or delete the connector](#label-postgres-stop-delete-connector). If every slot is in use, increase `max_replication_slots`. See [Review server settings](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-review-server-settings). |
| `This slot has been invalidated because it exceeded the maximum reserved size` | The slot fell too far behind, and PostgreSQL removed WAL that the connector still needed. See [Recover from an invalidated replication slot](#label-postgres-recover-invalidated-slot). |

Expand

Show lessSee more

### WAL sender limit reached

A single connector that keeps failing can exhaust WAL senders. When the connector disconnects, PostgreSQL can keep
the old WAL sender process running until `wal_sender_timeout` (60 seconds by default) expires. If the connector
reconnects and fails repeatedly before then, each attempt starts a new WAL sender process until the source reaches
`max_wal_senders`.

1. Check whether the connector is healthy. In the
   [Openflow Connectors Dashboard](/user-guide/data-integration/openflow/connectors-dashboard), open the connector’s
   details and review the **Issues** tab. If the connector repeatedly fails with a different error before this one,
   fix that error first. The limit error clears after PostgreSQL stops the old WAL sender processes. For an unhealthy
   connector, you can also select **Troubleshoot** to get a root cause analysis.
2. If the connector is healthy, check how many WAL senders are in use on the source database:

   Copy code

   ```
   SELECT application_name, client_addr, state
     FROM pg_stat_replication;
   ```
3. If the connector instances and other replication clients that share the source need more WAL senders, increase
   `max_wal_senders`. See [Review server settings](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-review-server-settings).

## Reinstall the connector

This section describes how to reinstall the connector.
It covers situations where the new connector is installed in the same runtime, or where it is moved to a new runtime.
Reinstall is often used in conjunction with [Incremental replication without snapshots](/user-guide/data-integration/openflow/connectors/postgres/incremental-replication).

Warning

For the connector to be able to continue replicating from the same CDC stream position where it stopped before reinstallation,
the source database must retain the WAL long enough to cover the time between when the old connector stops and the new connector starts.
Snowflake recommends retaining at least 72 hours of WAL for that interval. If `max_slot_wal_keep_size` is set, size it for the same window.
Ensure the `max_wal_size` parameter of the PostgreSQL server is high enough, depending on your traffic, and keep the reinstallation time to a minimum.
For more information, see .

### Prerequisites

Review and note connector parameter context values.
If you’re reinstalling the connector in the same runtime, you can reuse the existing context.
If the new instance will be located in a different runtime, you will have to re-enter all parameters.

To reinstall the connector:

1. Finish processing all in-flight FlowFiles in the existing connector, and then stop the connector.

   1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
   2. In the navigation menu, select **Ingestion** » **Openflow**.
   3. Select **Launch Openflow**.
   4. In the **Openflow** pane select the **Runtimes** tab.
   5. Select the runtime containing the connector.
   6. Select the connector.
   7. Stop the topmost processor **Set Tables for Replication** in the **Snapshot Load** group.
   8. Stop the topmost processor **Read PostgreSQL CDC Stream** in the **Incremental Load** group.
   9. If you changed the value of the **Merge Task Schedule CRON** parameter, return it to `* * * * * ?`. Otherwise, queues won’t be emptied until the next scheduled run.

      Wait until all FlowFiles in the connector have been processed, and all queues are empty.
      When all FlowFiles have been processed, the **Queued** value on the connector’s processor group becomes zero.
      If there are any items left in the original connector’s queues, there may be data gaps when the new connector starts.
   10. Stop all Processors and Controller Services in the connector.
2. Find and copy the name of the replication slot used by the original connector,
   by viewing the state of the topmost processor in the `Incremental Load` group with name `Read PostgreSQL CDC Stream`.
   The replication slot name is stored under the key `replication.slot.name`.
   Copy the value of the key to a text editor.
3. Create a new instance of the connector. If you’re using the same runtime as the original connector, you can choose to keep the existing parameter contexts, and reuse the settings.

   Caution

   The existing connector can remain in the runtime and doesn’t interfere with the new instance, as long as it remains stopped.
4. If you’re installing into a different runtime, or you deleted the previous parameter contexts, enter all the configuration settings into the new parameter contexts,
   including the table names and patterns as described in [Set up the Openflow Connector for PostgreSQL](/user-guide/data-integration/openflow/connectors/postgres/setup).
5. Open the `PostgreSQL Ingestion Parameters` context, and set `Ingestion Type` parameter to `incremental`.
   For more information, see [Enable incremental replication without snapshots](/user-guide/data-integration/openflow/connectors/postgres/incremental-replication#label-postgres-incremental-replication).
6. Open the `PostgreSQL Source Parameters` context, and set the `Replication Slot Name` parameter to the value you copied earlier.
7. Start the new connector.

### Usage notes

The new connector will use the same existing destination tables that were created by the original connector, but will create new journal tables.

## Troubleshooting

### Every column is dropped and re-added after a schema change

On runtimes earlier than [Runtime Extensions 2026.11.10.8](/user-guide/data-integration/openflow/version-history#label-runtime-extensions-2026-11-10-8), when Object Identifier Resolution is case-sensitive and the `QUOTED_IDENTIFIERS_IGNORE_CASE` parameter is `TRUE` for the connector’s session, the connector can’t match the uppercase column names that Snowflake reports. It treats every source column as missing and every stored column as removed, and runs a rename-and-re-add cycle on the destination table.

**Solution**

Upgrade the runtime to Runtime Extensions 2026.11.10.8 or later. For more information, see [Manage Openflow](/user-guide/data-integration/openflow/manage).
