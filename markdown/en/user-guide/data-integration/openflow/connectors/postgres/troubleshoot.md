# Troubleshooting the Openflow Connector for PostgreSQL

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes how to troubleshoot common issues with the Openflow Connector for PostgreSQL.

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

To recover, follow the gen 1 or gen 2 procedure in [Upgrade with re-snapshotting tables](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-postgres-upgrade-resnapshot). In place of the step that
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
| `all replication slots are in use` | The source has reached `max_replication_slots`. Slots left behind by removed connectors still count toward this limit. Drop any slot that no connector uses, as described in [Stop or delete the connector](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-postgres-stop-delete-connector). If every slot is in use, increase `max_replication_slots`. See [Review server settings](/user-guide/data-integration/openflow/connectors/postgres/setup#label-postgres-review-server-settings). |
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

## Every column is dropped and re-added after a schema change

On runtimes earlier than [Runtime Extensions 2026.11.10.8](/user-guide/data-integration/openflow/version-history#label-runtime-extensions-2026-11-10-8), when Object Identifier Resolution is case-sensitive and the `QUOTED_IDENTIFIERS_IGNORE_CASE` parameter is `TRUE` for the connector’s session, the connector can’t match the uppercase column names that Snowflake reports. It treats every source column as missing and every stored column as removed, and runs a rename-and-re-add cycle on the destination table.

**Solution**

Upgrade the runtime to Runtime Extensions 2026.11.10.8 or later. For more information, see [Manage Openflow](/user-guide/data-integration/openflow/manage).

## Journal table or stream dropped or not accessible

A journal table or stream can become unavailable if it was dropped, if a required grant was removed, or if the connector can’t access it for another reason. When this happens, the affected table stops replicating.

You can view the connector log, for both gen 1 and gen 2 connectors, in either of these places:

- The [Openflow Connectors Dashboard](/user-guide/data-integration/openflow/connectors-dashboard): select [![More options](/static/images/icons/vertical-more-icon.png)](/static/images/icons/vertical-more-icon.png) » **View Details** for the connector, and then select the **Issues** tab.
- The Openflow event table. For more information, see [Logs](/user-guide/data-integration/openflow/monitor#label-openflow-logs).

Symptoms include the following:

- The connector log shows merge errors `091901` (“Base table ‘…’ dropped, cannot read from stream ‘…’”) or `002003`.
- The connector log shows Snowpipe Streaming `Failed to open Channel` errors with `ERR_TABLE_DOES_NOT_EXIST_NOT_AUTHORIZED`.
- Other tables on the same connector can stop updating while the connector retries the failed object.
- The affected table eventually enters the `FAILED` state with failure reason `4005` or `4024`.

To check whether a journal object is missing or inaccessible:

1. Find the connector’s execute-as role. In the Openflow UI, navigate to **View Details** for your runtime.
2. Run the following commands as a role that can see all objects in the schema, for example the schema owner. If you run them as the execute-as role and its grants were revoked, the commands return no rows, which looks the same as a dropped object.

   Copy code

   ```
   SHOW TABLES LIKE '<source_table_name>_JOURNAL_%' IN SCHEMA <destination_database>.<destination_schema>;
   SHOW STREAMS LIKE '<source_table_name>_JOURNAL_%_STREAM' IN SCHEMA <destination_database>.<destination_schema>;
   ```

   Journal tables use the naming pattern `<source_table_name>_JOURNAL_<timestamp>_<schema_generation>`, and each journal stream uses the journal table name followed by `_STREAM`.
3. If the objects exist, check whether grants on them were changed or revoked. Run the following commands and verify that the execute-as role has `USAGE` on the destination database and schema, and that it still owns the journal table and stream. If ownership was transferred to another role, transfer it back to the execute-as role.

   Copy code

   ```
   SHOW GRANTS ON DATABASE <destination_database>;
   SHOW GRANTS ON SCHEMA <destination_database>.<destination_schema>;
   SHOW GRANTS ON TABLE <destination_database>.<destination_schema>.<journal_table>;
   SHOW GRANTS ON STREAM <destination_database>.<destination_schema>.<journal_stream>;
   ```

Use the following recovery actions:

| Case | Recovery |
| --- | --- |
| Journal table dropped | If the table is still within its Time Travel retention period, run `UNDROP TABLE <destination_database>.<destination_schema>.<journal_table>` before the table fails; otherwise, [restart table replication](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-of-postgres-restart-table-replication). |
| Journal stream dropped | [Restart table replication](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-of-postgres-restart-table-replication). |
| Grants revoked | Restore the execute-as role’s access before the table fails: `USAGE` on the destination database and schema, and ownership of the journal table and stream. The required privileges are listed in the **Snowflake account setup** section of the connector’s setup page. If the table has already failed, [restart table replication](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-of-postgres-restart-table-replication). |
| Table already `FAILED` | [Restart table replication](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-of-postgres-restart-table-replication). |

Expand

Show lessSee more

The table fails after the connector exhausts its retries, so act as soon as these errors appear.

Warning

Don’t recreate the stream manually. A recreated stream can lose changes or apply them twice.

Don’t purge connector queues to fix this issue. Use the connector’s [restart procedure](/user-guide/data-integration/openflow/connectors/postgres/maintenance#label-of-postgres-restart-table-replication) instead.
