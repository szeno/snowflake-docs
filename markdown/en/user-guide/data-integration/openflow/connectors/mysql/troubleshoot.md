# Troubleshooting the Openflow Connector for MySQL

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes how to troubleshoot common issues with the Openflow Connector for MySQL.

## Every column is dropped and re-added after a schema change

On runtimes earlier than [Runtime Extensions 2026.11.10.8](/user-guide/data-integration/openflow/version-history#label-runtime-extensions-2026-11-10-8), when Object Identifier Resolution is case-sensitive and the `QUOTED_IDENTIFIERS_IGNORE_CASE` parameter is `TRUE` for the connector’s session, the connector can’t match the uppercase column names that Snowflake reports. It treats every source column as missing and every stored column as removed, and runs a rename-and-re-add cycle on the destination table.

**Solution**

Upgrade the runtime to Runtime Extensions 2026.11.10.8 or later. For more information, see [Manage Openflow](/user-guide/data-integration/openflow/manage).

## The connector fails when reading a DML event

The connector fails on the first DML event that contains a partial row image, and stops
replicating all tables. This happens even though `SHOW VARIABLES LIKE 'binlog_row_image'`
returns `FULL`.

When you change `binlog_row_image` on a running server without restarting it, for example with
`SET GLOBAL`, `SET PERSIST`, or a server parameter change on a managed service, existing connections and the
replication applier keep the old value and continue to write partial (`MINIMAL` or `NOBLOB`) row images to the binary log:

- On a replica with `log_replica_updates` set to `ON`, replication keeps writing row images
  with the old value until you restart replication or the server. The replica reports `FULL`,
  but the binary log that the connector reads still contains partial row images.
- On a primary, new connections use the new value, but connections that were opened before the
  change keep the old value. Applications with long-lived connections, such as connection pools,
  continue to write partial row images.

**Solution**

1. Set `binlog_row_image` to `FULL` persistently, so that the value survives a restart. For example,
   use `SET PERSIST`, set it in the MySQL option file, or set it in the server parameters of your
   managed service.
   A value set only with `SET GLOBAL` reverts at the next restart.
2. Restart the MySQL server so that everything that writes to the binary log uses `FULL`.

If you can’t restart the server, make sure that the value is persisted as described in step 1, and then do the following:

- On a replica, restart replication so that it picks up the new value.
- On a primary, reconnect or restart the applications whose connections were opened before
  you changed the value.

Important

Changing the setting doesn’t affect the events that are already in the binary log. To resume
replication, replace the connector with a new instance that starts from a fresh snapshot. Don’t
use the procedure for reinstalling the connector, because it resumes from the failing event. For
more information, see
[Recover the connector after changing](#label-mysql-recover-connector-binlog-row-image).

## Recover the connector after changing `binlog_row_image`

After everything that writes to the binary log uses `FULL`, replace the connector with a new
instance and reingest all tables:

1. Stop the existing connector.
2. Create a new instance of the connector. Don’t import a flow definition exported with component
   state, because the connector would resume from the failing event.
3. Make sure that the `Ingestion Type` parameter is set to `full`, which is the default, so that the
   connector takes a full snapshot of each table before it switches to incremental replication.
   If the parameter is set to `incremental`, the connector doesn’t snapshot the tables and replicates only the
   changes made after the starting position.
4. Make sure that the `Starting Binlog Position` parameter is set to `Latest`, which is the default.
   If you set it to `Earliest`, the connector reads the events with partial row images again and fails.
5. Start the new connector.

You don’t need to drop the destination tables. The new instance re-snapshots each table in place, which
preserves the destination table object along with dependent objects such as streams. Before it loads
the fresh snapshot, the connector saves a copy of the previous contents in an archive table named
`<destination_table>_ARCHIVE_<timestamp>`, which you can drop after you confirm that the
re-snapshot completed. For more information, see
[Restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication).

The journal tables of the old connector remain in Snowflake. To remove them, see
[Reclaim journal table storage](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-reclaim-journal-table-storage).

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
| Journal table dropped | If the table is still within its Time Travel retention period, run `UNDROP TABLE <destination_database>.<destination_schema>.<journal_table>` before the table fails; otherwise, [restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication). |
| Journal stream dropped | [Restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication). |
| Grants revoked | Restore the execute-as role’s access before the table fails: `USAGE` on the destination database and schema, and ownership of the journal table and stream. The required privileges are listed in the **Snowflake account setup** section of the connector’s setup page. If the table has already failed, [restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication). |
| Table already `FAILED` | [Restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication). |

Expand

Show lessSee more

The table fails after the connector exhausts its retries, so act as soon as these errors appear.

Warning

Don’t recreate the stream manually. A recreated stream can lose changes or apply them twice.

Don’t purge connector queues to fix this issue. Use the connector’s [restart procedure](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication) instead.

## Changes were skipped after a compressed transaction

Some changes committed right after a highly compressible transaction are missing from the
destination table. Before Runtime Extensions version `2026.12.8.14`, the connector could skip these
changes when it was tracking by binary log position and the MySQL source had
`binlog_transaction_compression` set to `ON`.

A highly compressible transaction is one whose compressed binary log entry takes up fewer bytes
than the number of binary log events it contains. This is typically a large transaction that
repeats similar changes, such as updating the same rows many times.

This doesn’t happen when the connector tracks by GTID. For how the connector chooses, see
[Openflow Connector for MySQL: GTID-based replication](/user-guide/data-integration/openflow/connectors/mysql/gtid).

**Solution**

1. Upgrade the runtime to the latest release. The fix is included in Runtime Extensions version
   `2026.12.8.14` and later. It applies to both gen 1 and gen 2 connectors when the runtime is
   upgraded, so you don’t need to upgrade the connector. For the procedure, see
   [Upgrade a runtime](/user-guide/data-integration/openflow/manage#label-openflow-upgrading-a-runtime).

   Upgrade before you recover the tables. Without the fix, the connector can skip changes again,
   including during a re-read. Upgrading doesn’t bring back changes that were already skipped.
2. Recover each affected table:

   - If the source still has the binary logs from that time, re-read them. See
     [Recover a table using incremental-only mode](/user-guide/data-integration/openflow/connectors/mysql/incremental-replication#label-of-mysql-recover-table-incremental-only).
     That procedure sets `Ingestion Type` to `incremental` and `Starting Binlog Position` to
     `Earliest`.
   - If the source has already removed those binary logs, reload the table. See
     [Restart table replication](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-of-mysql-restart-table-replication).
