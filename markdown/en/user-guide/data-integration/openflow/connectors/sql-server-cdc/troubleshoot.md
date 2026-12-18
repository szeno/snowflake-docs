# Troubleshooting the Openflow Connector for SQL Server (CDC)

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

This topic describes how to troubleshoot common issues with the Openflow Connector for SQL Server (CDC).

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
| Journal table dropped | If the table is still within its Time Travel retention period, run `UNDROP TABLE <destination_database>.<destination_schema>.<journal_table>` before the table fails; otherwise, [restart table replication](/user-guide/data-integration/openflow/connectors/sql-server-cdc/maintenance#label-of-sql-server-cdc-restart-table-replication). |
| Journal stream dropped | [Restart table replication](/user-guide/data-integration/openflow/connectors/sql-server-cdc/maintenance#label-of-sql-server-cdc-restart-table-replication). |
| Grants revoked | Restore the execute-as role’s access before the table fails: `USAGE` on the destination database and schema, and ownership of the journal table and stream. The required privileges are listed in the **Snowflake account setup** section of the connector’s setup page. If the table has already failed, [restart table replication](/user-guide/data-integration/openflow/connectors/sql-server-cdc/maintenance#label-of-sql-server-cdc-restart-table-replication). |
| Table already `FAILED` | [Restart table replication](/user-guide/data-integration/openflow/connectors/sql-server-cdc/maintenance#label-of-sql-server-cdc-restart-table-replication). |

Expand

Show lessSee more

The table fails after the connector exhausts its retries, so act as soon as these errors appear.

Warning

Don’t recreate the stream manually. A recreated stream can lose changes or apply them twice.

Don’t purge connector queues to fix this issue. Use the connector’s [restart procedure](/user-guide/data-integration/openflow/connectors/sql-server-cdc/maintenance#label-of-sql-server-cdc-restart-table-replication) instead.
