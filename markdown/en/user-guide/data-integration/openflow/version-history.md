# Snowflake Openflow version history

This topic provides version history for [Snowflake Openflow](/user-guide/data-integration/openflow/about).

To apply the latest updates to your deployment, runtimes, or connectors, see [Manage Openflow](/user-guide/data-integration/openflow/manage).

Show entries for:DeploymentRuntime / ConnectorControl Plane

## December 17, 2026

### Runtime Server 2026.12.17.11

- Applied security patches and dependency upgrades.
- Connector upgrades: Fixed connector upgrades that run a pre-upgrade flow. The pre-upgrade flow now sees properties that the new connector version no longer declares, and those properties are kept if the pre-upgrade flow fails to install. The active configuration is now loaded only when a pre-upgrade flow is installed, so connectors without one are no longer compared against mismatched configuration during the update.
- Connector upgrades: Fixed an issue where upgrading a runtime from a version earlier than `2026.11.20.20` to `2026.12.11.13` could put gen 2 connectors into `UPDATE_FAILED`, with an error such as `<Property> cannot be changed after the connector has been started`, even though the setting had not been changed. During the upgrade, the connector configuration could be read with default values instead of the saved values for settings that cannot change after the connector starts. Upgrades now keep the saved configuration and the connector continues running. If a connector is already in `UPDATE_FAILED` for this reason, contact Snowflake Support.

## December 11, 2026

### Runtime Server 2026.12.11.13 + Runtime Extensions 2026.12.11.15

- Applied security patches and dependency upgrades.

## December 10, 2026

### Runtime Server 2026.12.10.17

- Applied security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.99.0.
- Added the ability to drain process groups from the canvas.

### Runtime Extensions 2026.12.10.14

- Salesforce (GA): Fixed empty values of non-nillable text fields, such as formula or auto-number fields, being written as the text “null” instead of NULL.
- Salesforce (GA): Fixed Salesforce formula views failing the query when a formula divides by zero. They now return NULL.
- CDC PostgreSQL (GA): Fixed snapshot pagination failing on tables with `jsonb` primary key columns.
- CDC SQL Server (GA): Fixed a table schema change that was pending during a restart being missed. The SQL Server CDC processor now rebuilds its schema-change detection from SQL Server’s CDC DDL history when it starts.
- CDC SQL Server (GA): Changed SQL Server CDC capture to commit its progress only after a capture batch completes, roll back uncommitted changes on failure, and re-emit table DDL on retry, so snapshots and changes don’t proceed without a durable starting LSN or schema event.
- CDC SQL Server (GA): Added `MicrosoftSQLServerConnectionService`, with a bundled Microsoft SQL Server JDBC driver, for connecting to SQL Server with TLS.
- Veeva Vault (Public Preview): Fixed Number fields with decimal places being truncated to whole numbers. They are now created in Snowflake with the scale declared in Vault. This requires the Veeva Vault Client Service to be configured on Unpack Veeva Vault Archive. Tables created before this change keep their existing column types and must be recreated to load decimal values.

#### Gen 2 Connectors

- CDC MySQL, CDC PostgreSQL (Public Preview), CDC SQL Server (Private Preview): Changed connectors to retry failed Snowflake and source database operations for about 72 hours. Earlier settings often retried errors effectively indefinitely, which could block replication.
- CDC MySQL, CDC PostgreSQL (Public Preview), CDC SQL Server (Private Preview): Changed migration of a gen 1 connector whose Parameter Contexts inherit more than one level deep to fail with a clear error instead of silently dropping parameters. For SQL Server, if the required connection or destination parameters are only below the first inherited level, the flow is not offered for migration.
- CDC MySQL, CDC PostgreSQL (Public Preview): Reduced redundant merge queries while the connectors work through a large change backlog.
- CDC MySQL, CDC PostgreSQL (Public Preview): Improved connector setup. The table and column selection panels no longer shrink below a usable width in narrow windows, the RegEx table selection step shows the pattern above the preview, and field helper and error messages are spaced consistently below their fields.
- CDC SQL Server (Private Preview): Improved connector setup. The table and column selection panels no longer shrink below a usable width in narrow windows, and field helper and error messages are spaced consistently below their fields.
- SharePoint (Private Preview): Improved connector setup. The Replication details step shows the step name provided by the connector, long dialog titles no longer stretch the dialog, and field helper and error messages are spaced consistently below their fields.

#### Gen 1 Connectors

- CDC MySQL 0.68.0 (GA): Added a Merge Strategy parameter (`BASE` or `ADAPTIVE`) for the journal merge. The default `BASE` keeps the previous behavior.
- Oracle Embedded License 0.59.0, Oracle Embedded License Public Sector 0.59.0, Oracle Independent License 0.58.0 (GA): Changed Fetch Rows by ROWID Range to discard snapshot work for tables that are no longer replicating, instead of continuing to fetch their rows.
- Google Drive No Cortex 0.26.0, Google Drive No Cortex No DWD 0.8.0, Unstructured Google Drive CDC 0.32.0, Unstructured Google Drive CDC No DWD 0.9.0 (GA): Changed file deletion to remove a file’s staged objects by file ID prefix instead of a stage-wide pattern, so Snowflake no longer lists the whole stage on each delete.
- Unstructured Box CDC 0.26.0, Unstructured Box To Stage No Cortex 0.23.0 (Public Preview): Changed file deletion and renaming to remove a file’s staged objects by file ID prefix instead of a stage-wide pattern, so Snowflake no longer lists the whole stage on each delete or rename.
- Shopify 0.5.0 (Public Preview): Fixed failures while staging or writing Shopify data silently stopping the staging group. Each failure now raises an ERROR bulletin and the batch is dropped so processing continues.
- Veeva Vault 0.11.0 (Public Preview): Fixed Number fields being truncated to whole numbers. Unpack Veeva Vault Archive now uses the Veeva Vault Client Service, so Number fields are created with the scale declared in Vault. Tables created before this change keep their existing column types and must be recreated to load decimal values.

## December 9, 2026

### Control Plane Core 0.144.0

- BYOC Deployment upgrades that fail during preflight checks are now retried automatically.
- Fixed an issue that caused deprovisioning some Gen 2 BYOC Deployments to fail.
- Security patches and dependency upgrades.

### Control Plane UI 0.104.0

- Form field hints and error messages no longer overlap the next field.
- Security patches and dependency upgrades.

### Data Plane Service 0.144.0

- Improved reliability of connector updates and Runtime resume.
- Fixed an issue that caused connectors to fail to start with a missing-secret error after a Runtime restart.
- Fixed an issue that caused Runtime create and update operations to fail on transient connection errors.
- Fixed an issue that prevented resizing some Runtimes to a different size.
- Security patches and dependency upgrades.

### Data Plane UI 0.33.0

- Form field hints and error messages no longer overlap the next field.
- Security patches and dependency upgrades.

### Runtime Operator 0.90.0

- Fixed an issue that occasionally caused Runtime starts to fail, timing out resume and upgrade operations.
- Security patches and dependency upgrades.

### Ingress Controller 2026.12.9-13

- Improved resilience of unauthenticated Openflow Endpoints, so a failing endpoint no longer affects other endpoints.
- Security patches and dependency upgrades.

### Openflow Token Refresher 1.25.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.63.0

- Fixed an issue where an interrupted Deployment update could leave the Deployment unable to recover.
- Fixed an issue that caused gaps in Runtime telemetry for some Deployments.
- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.83.0

- Running `./upgrade.sh` without arguments no longer starts a deployment upgrade. The command reports whether an upgrade is available and directs you to start the upgrade from the Openflow UI.
- New and existing BYOC Deployments are upgraded to Amazon EKS 1.37.
- Underused Runtime nodes are now scaled down more readily, reducing infrastructure cost.
- Improved resilience of unauthenticated Openflow Endpoints.
- Fixed an issue that caused infrastructure updates to fail for Deployments with custom ingress security groups.
- Security patches and dependency upgrades.

## December 8, 2026

### Runtime Server 2026.12.8.2

- Applied security patches and dependency upgrades.
- Observability: Fixed runtime metric export staying stuck after a telemetry collector outage until the runtime was restarted. Queued metrics are now sent one snapshot at a time, oldest first.

### Runtime Extensions 2026.12.8.14

- Snowflake: Fixed runtime out-of-memory failures when `PutSnowflakeInternalStageFile` uploads large files to an internal stage on Azure deployments.
- CDC Databases: Fixed journal merge processors getting stuck polling a Snowflake query whose result had expired after a long runtime stop. They now submit a new merge instead.
- CDC Databases: Fixed database CDC connectors stopping processing table removals when several removal requests for the same table were queued at once.
- CDC Databases: Fixed merge queries using the reduced journal read failing with error `300005` after growing far beyond the input size, when a batch contained primary key changes that swapped keys back and forth.
- CDC MySQL (GA): Fixed an issue where the MySQL connector skipped changes committed after a highly compressible transaction and didn’t advance its saved position. This occurred when binary log transaction compression was enabled and positions were tracked by binlog file and position. The upgrade doesn’t recover changes skipped by earlier versions; re-read or re-snapshot affected tables.
- CDC SQL Server (GA): Fixed an issue where a table that uses a logical key stopped replicating when its key column was excluded in Replication Columns.
- CDC SQL Server (GA): Added a warning bulletin when a capture instance rotation adds columns. It names the table, the added columns, and the window in which updates that changed only those columns may not have been captured.
- MongoDB (Public Preview): Changed MongoDB change streams to filter out changes to untracked collections on the source server, and to update the filter as tracked collections change.
- MongoDB (Public Preview): Changed `CaptureChangeMongoDB` to mark replicating collections `FAILED` and restart the stream at the current cluster time when it can no longer resume from the saved change stream position. Remove those collections from replication and add them again to re-snapshot them. When authentication, deployment, or pipeline configuration prevents the change stream, the processor keeps its position, logs an error on every trigger, and stops reading until it is restarted.
- Salesforce (GA): Changed blob field values larger than the maximum supported size to be ingested as empty values with a logged warning, instead of failing ingestion of the whole batch. Raised the default maximum blob field size from 50 MB to 64 MB, the Snowflake limit for `BINARY` columns.
- Microsoft Dataverse (GA): Fixed Money and Decimal column values being rounded, which could shift values by several cents. They are now replicated with full double precision. Values already replicated are only corrected when the row next changes in Dataverse; run a full reload of the affected tables to correct all existing data.
- Shopify (Public Preview): Fixed incremental syncs of Shopify inventory items marking inventory levels as deleted, or dropping their updates, when different inventory items had levels at the same location. To restore affected rows, reset the inventory items object.

#### Gen 2 Connectors

- CDC MySQL (Public Preview): Added a Merge Strategy tuning property. Adaptive (preview) reduces merge query compile time and elapsed time. The default stays Base merge, so existing connectors are unchanged.
- CDC MySQL, CDC PostgreSQL (Public Preview): Changed source database connection failures while listing tables to be logged as warnings and retried, instead of being treated as failures.
- CDC SQL Server (Private Preview): Added a Merge Strategy tuning option. Adaptive (preview) runs more efficient merge queries that read the journal stream once, reducing merge costs. The default remains Base merge.
- CDC SQL Server (Private Preview): Fixed re-snapshots of physically partitioned tables omitting rows that were mistaken for previously loaded data.
- CDC SQL Server (Private Preview): Fixed Verify Config on the Replication Table Schema step checking the wrong capture mode. It could report “There are no tables” for a database with only Change Data Capture tables, or pass for a database with only Change Tracking tables when Change Data Capture was selected. It now checks for tables eligible for the selected Capture Mode, and the error names that mode.
- CDC SQL Server (Private Preview): Clarified the wizard’s key requirements and what happens when a selected table lacks a usable key.
- CDC Oracle (Private Preview): Changed new Oracle connectors to default the Error Handling Strategy to Log Errors and Continue, so a row rejected by Snowflake no longer stops replication for the table. Existing connectors keep their configured value.

#### Gen 1 Connectors

- CDC SQL Server 0.67.0, SQL Server CDC 0.61.0 (GA): Fixed re-snapshots of partitioned tables into the same destination table silently skipping rows. Each snapshot now uses its own Snowpipe Streaming channels.
- CDC SQL Server 0.67.0, SQL Server CDC 0.61.0 (GA): Increased retries for processors that connect to Snowflake or the source database, so they ride out an outage of up to 72 hours.
- Oracle Embedded License 0.58.0, Oracle Embedded License Public Sector 0.58.0, Oracle Independent License 0.57.0 (GA): Added a Merge Strategy parameter (`BASE` or `ADAPTIVE`) for the journal merge. The default `BASE` keeps the previous behavior.
- Oracle Embedded License 0.58.0, Oracle Embedded License Public Sector 0.58.0, Oracle Independent License 0.57.0 (GA): Increased retries for processors that connect to Snowflake or the source database, so they ride out an outage of up to 72 hours.
- CDC MySQL 0.67.0, CDC PostgreSQL 0.76.0 (GA): Increased retries for processors that connect to Snowflake or the source database, so they ride out an outage of up to 72 hours.
- MongoDB 0.32.0 (Public Preview): Increased retries for processors that connect to Snowflake or the source database, so they ride out an outage of up to 72 hours.
- Jira Core 0.19.0 (GA): Added an optional `ISSUE_LINK` table, enabled through Enabled Tables, that replicates links between issues (blocks, relates to, duplicates, clones). Enabling it on an already ingested project only covers issues updated afterwards.
- Jira Core 0.19.0 (GA): Fixed an issue where the connector skipped issue updates that Jira hadn’t yet indexed for search at the start of a run. Previously they stayed stale in Snowflake until the issue was edited again.
- Salesforce Bulk API 1.22.0 (GA): Raised blob size limits from 50 MB to 64 MB, the Snowflake `BINARY` limit, so blob values up to 64 MB once base64-encoded no longer fail the page.
- Shopify 0.4.0 (Public Preview): Fixed incremental syncs of inventory items marking inventory levels as deleted, or dropping their updates, when different inventory items had levels at the same location. To restore affected rows, reset the inventory items object.
- Veeva Vault 0.9.0 (Private Preview): Added authentication to Veeva Vault with Snowflake Workload Identity Federation through a Microsoft Entra ID application, without using a password.

## December 3, 2026

### Runtime Server 2026.12.3.10

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.12.3.10

- **Behavior change:** Hazelcast: Removed the Hazelcast controller services (`EmbeddedHazelcastCacheManager`, `ExternalHazelcastCacheManager`, and `HazelcastMapCacheClient`), deprecated in Apache NiFi, from the Openflow runtime. Flows using them must be migrated to another map cache implementation before upgrading.
- Veeva Vault (Private Preview): Added authentication to Veeva Vault without a stored password, using Snowflake Workload Identity Federation through a Microsoft Entra ID application trusted by a Vault OAuth 2.0 / OpenID Connect profile. Related connector changes will come in a future release.
- CDC PostgreSQL (GA): Added `PostgreSQLConnectionService`, with a bundled PostgreSQL JDBC driver, for connecting to PostgreSQL servers with TLS. Related connector changes will come in a future release.
- CDC PostgreSQL (GA): Fixed the PostgreSQL connector failing a table when a `DATE` column holds a year of 1000000 or later (up to PostgreSQL’s maximum, 5874897-12-31). These values are replaced with 9999-12-31, the same as other dates after Snowflake’s maximum.
- CDC MySQL (GA): Fixed a memory leak in `CaptureChangeMySQL`, which registered a new JDBC driver on every connection and never released it.
- BigQuery (Public Preview): Fixed active read streams not being closed when their read sessions expire.

#### Gen 2 Connectors

- CDC SQL Server (Private Preview): Fixed SQL Server connectors failing to snapshot partitioned tables when the configured Snowflake user has no default role.

#### Gen 1 Connectors

- CDC SQL Server 0.66.0, SQL Server CDC 0.60.0 (GA): Fixed SQL Server connectors failing to snapshot partitioned tables when the configured Snowflake user has no default role.

## December 2, 2026

### Control Plane Core 0.143.0

- Fixed an issue where an in-place SPCS cluster upgrade that ran longer than expected marked the deployment as failed although nothing had failed.
- Security patches and dependency upgrades.

### Data Plane Service 0.143.0

- Fixed an issue where a runtime that was actively sending data to Snowflake could be auto-suspended as idle.
- Security patches and dependency upgrades.

### Runtime Operator 0.89.0

- Improved runtime availability during node maintenance: multi-replica runtimes now prefer to be spread across existing infrastructure nodes, when possible.

### Ingress Controller 2026.11.20-2

- Fixed Openflow runtime login failures for customers whose proxy puts the end user’s IP in `X-Forwarded-For`.

### Control Plane UI 0.103.0

- Dialog headers now handle long data plane, runtime, and parameter context names without overflowing.
- Security patches and dependency upgrades.

### Data Plane UI 0.32.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.62.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.82.0

- Fixed an intermittent issue where creating or upgrading a deployment could fail while waiting for the Let’s Encrypt ingress certificate.
- Improved reliability of agent upgrades.
- Security patches and dependency upgrades.

## December 1, 2026

### Runtime Server 2026.12.1.10

- Applied security patches and dependency upgrades.
- Observability: Exported the Failed Merge Queries and merge retries metrics to customer event tables, so they can be used to alert on database merge failures.
- Upgraded the Runtime UI to version 0.98.0.

### Runtime Extensions 2026.12.1.14

- **Behavior change:** Schema Evolution: Changed CDC schema updates to treat a destination `BINARY` column and an incoming `TEXT` or `VARCHAR` column as incompatible. With Alter Column Type Strategy set to Fail, schema evolution now fails before the merge instead of repeatedly retrying a merge that fails with “Can not convert parameter”. A table already in that state is not recovered by the upgrade alone: upgrade the runtime, then re-snapshot the affected table.
- Observability: Changed merge reschedule, unknown-status, and deferred-poll log messages to show the configured Merge Query Retry Count as the retry limit, and reschedule and terminal failure messages to include the Snowflake error code. A failed merge whose FlowFile is routed to invalid is now logged as a warning with the error code and message.
- CDC SQL Server / Oracle (GA): Enabled the multi-database merge processors to use the Adaptive placeholder merge strategy.
- CDC SQL Server (GA): Fixed Verify failing the “CDC - jobs configured” step on Azure SQL Database. It now checks the database’s own CDC capture and cleanup job configuration.
- **Behavior change:** CDC MySQL (GA): Changed the MySQL connector to choose between GTID and binlog position tracking on its own, and removed the Position Tracking Mode property from `CaptureChangeMySQL`. It tracks by GTID when the source is MySQL with `gtid_mode=ON` and `replica_preserve_commit_order=ON`, and by binlog position otherwise, and checks again at every reconnect.
- CDC MySQL (GA): Switching position tracking in either direction starts a new schema generation for every table. After the upgrade, a connector on a qualifying source switches to GTID tracking soon after it reconnects, at the latest at the start of the next binary log file. Already processed changes are now recognized by GTID whenever GTIDs are available, so changes in a binary log file larger than 4 GB are no longer skipped, and a switch no longer repeats a finished re-read when Starting Binlog Position is left at Earliest.
- CDC MySQL (GA): Added `MariaDBConnectionService`, with a bundled MariaDB JDBC driver, for connecting to MySQL servers with TLS. When SSL Mode is set to Disabled, it allows public key retrieval.
- CDC Oracle (GA): Changed verification of the Oracle CDC processor to report when the XStream outbound server’s connect user does not match the user the processor connects as, or when the database is not in `ARCHIVELOG` mode. When a verification step cannot read a dictionary view (`ORA-00942`), the message now includes a hint on which grant to add.
- Salesforce (GA): Changed the connector to report an exhausted org API request quota with a clear error message and to retry transient concurrency-limit errors instead of failing immediately. Rate-limit (429) and server (5xx) errors returned when checking a Bulk API job status are now routed to `comms.failure` instead of `failure`.
- BigQuery (Public Preview): Changed the connector to retry a table when BigQuery returns a transient job backend error, or when reading a table’s primary keys is interrupted, instead of leaving the table unreplicated. Read session creation, primary key fetch, and stream progress are now logged for each table.
- Meta Ads (Public Preview): Changed the connector to retry transient Meta API errors, such as “Application request limit reached”, with increasing delays instead of failing report creation on the first attempt. Report status checks that hit a transient error are retried instead of being routed to the error path.
- Jira Cloud Core (GA): Changed Jira custom number fields to be created as `DECFLOAT` columns, so fractional values such as 0.5 are preserved instead of being rounded. Existing columns are not changed; tools that read the new columns need `DECFLOAT` support.
- Jira Cloud Core (GA): Added two properties to `SearchJiraJQL`, Search Index Lag and Search Overlap, that let incremental searches by Min Updated and Max Updated tolerate Jira search indexing delays. Both default to 0, which keeps the current behavior.
- Jira Cloud Core (GA): Added an Acquire If Available update strategy to `UpdateJiraIngestionState` that marks an ingestion `IN_PROGRESS` for the given Run ID only when no other run holds it, and reports the outcome in the `jira.ingestionState.updated` attribute.
- Jira Cloud (GA): Changed the deprecated Jira Cloud connector with Forge app connection to retry an issue page when Jira intermittently rejects an email lookup, instead of dropping the page. Stopping a Jira or Confluence connector right after Atlassian rate-limits it no longer hangs for about 5 minutes.
- Snowpipe Streaming: Corrected the batch status determined for multiple file fragments in Snowpipe Streaming 2, so row errors are preserved across batch polling.
- Snowflake: Changed the Snowflake Workload Identity Token Provider so that a new secret or audience takes effect as soon as the service is re-enabled, instead of after the previously issued token expires.
- CDC Oracle (Private Preview): Updated the Oracle CDC connector to ship with Oracle JDBC driver and Instant Client 23.26.4 (previously 23.8), picking up upstream Oracle driver fixes.

#### Gen 2 Connectors

- CDC Oracle (Private Preview): Added the gen 2 Oracle CDC connector, configured through connector properties, with Embedded License, Public Sector, and Independent License flavors.
- CDC SQL Server (Private Preview): Fixed replication where an `UPDATE` that changed the value of a logical key, or of the unique key of a table without a primary key, left the old key’s row active in the destination.
- CDC MySQL, CDC PostgreSQL (Public Preview): Fixed journal table creation parameters for Iceberg storage. Standard storage behavior is unchanged.
- CDC PostgreSQL (Public Preview): Added Snapshot Fetch Strategy (default Adaptive) and Max Fetch Bytes (default 10 MB) to tuning. Adaptive grows the snapshot fetch size instead of always using 100 rows. New connectors, running connectors upgraded to this runtime, and gen 1 connectors migrated without an explicit Snapshot Fetch Strategy use Adaptive, even if a snapshot is in progress.
- CDC PostgreSQL (Public Preview): Changed migration of a gen 1 connector to gen 2 to carry its Merge Strategy over to the Merge Strategy tuning step.

#### Gen 1 Connectors

- Oracle Embedded License 0.57.0, Oracle Embedded License Public Sector 0.57.0, Oracle Independent License 0.56.0 (GA): Fixed Oracle CDC and snapshot connections blocking indefinitely when the network path is silently dropped. Read Oracle CDC Stream now uses a 5 minute Read Timeout, and the snapshot connection pool uses TCP keepalive, so a dropped connection fails and reconnects.
- Oracle Embedded License 0.57.0, Oracle Embedded License Public Sector 0.57.0, Oracle Independent License 0.56.0 (GA): Changed the Oracle connection pool to allow 5 seconds to open a session, so runtime upgrades no longer leave a Timeout waiting for idle object error bulletin.
- Oracle Embedded License 0.57.0, Oracle Embedded License Public Sector 0.57.0, Oracle Independent License 0.56.0, CDC MySQL 0.66.0, CDC PostgreSQL 0.75.0, Salesforce 1.21.0 (GA): Fixed journal table creation parameters for Iceberg storage. Standard storage behavior is unchanged.
- Oracle Embedded License 0.57.0, Oracle Embedded License Public Sector 0.57.0, Oracle Independent License 0.56.0, CDC MySQL 0.66.0, CDC PostgreSQL 0.75.0, CDC SQL Server 0.65.0, SQL Server CDC 0.59.0 (GA): Changed Snowflake streaming destinations to set Source Timestamp from the earliest committed source change timestamp, so end-to-end latency is measured from when the change was committed in the source database.
- MongoDB 0.31.0 (Public Preview): Changed Snowflake streaming destinations to set Source Timestamp from the earliest committed source change timestamp, so end-to-end latency is measured from when the change was committed in the source database.
- CDC PostgreSQL 0.75.0 (GA): Added a Snapshot Fetch Strategy parameter (default `ADAPTIVE`) and a Max Fetch Bytes parameter (default 10 MB) on the snapshot read. Adaptive grows the snapshot fetch size instead of always using a fixed Fetch Size, matching gen 2 connectors.
- CDC MySQL 0.66.0 (GA): Changed the snapshot Fetch Size default from 100 to 1, keeping driver memory use to a single row without reducing snapshot throughput.
- Salesforce 1.21.0 (GA): Added a Snowflake Connection Strategy parameter (`STANDARD` or `PRIVATE_CONNECTIVITY`, default `STANDARD`), so deployments can reach Snowflake over private connectivity.
- Jira Core 0.18.0 (GA): Fixed an issue where two triggers for the same key could both start an ingestion run, causing the first run’s completion to be refused. Each run now starts only when it atomically acquires the ingestion state.
- Dataverse 0.34.0 (GA): Separated overlapping connections on the connector flow canvas so its relationships are easier to read.

## November 20, 2026

### Runtime Server 2026.11.20.20

- Fixed cluster connection creation for runtimes in government regions with FIPS enabled.

## November 19, 2026

### Runtime Server 2026.11.19.2

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.11.19.8

- **Behavior change:** CDC SQL Server: Removed the single-database SQL Server connector. After the upgrade, its flows stop replicating and fail with `Unsupported database product: Microsoft SQL Server`. Before upgrading, move to the Openflow Connector for SQL Server, which replicates one or more databases. For more information, see [About Openflow Connector for SQL Server](/user-guide/data-integration/openflow/connectors/sql-server/about).
- CDC Databases (GA): Fixed an issue where an initial snapshot could be marked complete with rows missing when the read of its last batch ended early. Before completing a snapshot, the connector now confirms that no rows remain up to the last row present when the snapshot started, and continues the snapshot otherwise.
- CDC SQL Server (GA): Fixed snapshot loads leaving long-running queries on the source database when a batch ends early, for example on tables with large text or binary values.
- CDC SQL Server (GA): Fixed a database failover, such as an Availability Group role change, permanently failing tables with “change tracking is not enabled” while change tracking is still enabled. The connector now retries for up to 15 minutes before reporting the table as failed.
- CDC SQL Server (GA): Fixed negative commit-to-capture and commit-to-merge latency metrics reported by the Change Tracking connector on instances whose local timezone is not UTC.
- CDC Oracle (GA): Fixed an issue where the connector could get stuck in a reconnect loop with error `ORA-26876` (invalid processed low-watermark) after a pause in change delivery in the middle of a large transaction.
- CDC MySQL (GA): Changed how `CaptureChangeMySQL` adopts GTID tracking. On a fresh start it uses `@gtid_purged` when Starting Binlog Position is Earliest and `@gtid_executed` when Latest; when a running connector switches from binlog tracking, it uses the union of `@gtid_purged` and the first retained `PREVIOUS_GTIDS` event.
- Snowpipe Streaming: Fixed publishers with Offset Tracking Resolution set to Disabled sending an offset token that was not greater than the channel’s last token. Previously, a clock behind the committed token could mark a batch as committed too early.
- Snowflake Schema: Added an Update Type property to `UpdateSnowflakeSchema`. The default, Create Schema If Not Exists, keeps the current behavior; Create Schema routes FlowFiles to a new `schema exists` relationship when the schema already exists.

#### Gen 2 Connectors

- CDC MySQL, CDC PostgreSQL (Public Preview): Changed table resnapshots to truncate the destination table before its schema is evolved. Previously, reconciling the destination schema could fail when a nullable column became non-nullable (for example after a primary key change) and existing rows held null values.
- CDC PostgreSQL (Public Preview): Changed the connector to discard orphaned FlowFiles before it starts: FlowFiles for tables that were removed from replication, whose replication failed, or that belong to an earlier snapshot of the table.
- CDC MySQL (Public Preview): Changed `CaptureChangeMySQL` to start logging GTID positions as soon as they appear in the binary log, while continuing to use binlog positions for tracking and deduplication as long as it remains configured for binary log mode.
- SharePoint (Private Preview): Fixed the connector granting search access on restricted folders to every member of the site’s Microsoft 365 group. A folder restricted to specific people is now visible only to those people and the group’s owners. Folders ingested before this fix keep their previous permissions until refreshed; contact Snowflake Support for a one-time refresh.
- SharePoint (Private Preview): Fixed a document whose file is deleted in SharePoint shortly after it changes, before the connector has fetched the change, staying searchable. It is now removed from the destination together with its permissions.

#### Gen 1 Connectors

- CDC PostgreSQL 0.73.0 (GA): Fixed table resnapshots getting stuck in Reconcile Destination Schema when a column changes from nullable to non-nullable while the destination table still holds null values, which commonly happens after a source primary key change. The destination table is now truncated before its schema is evolved.
- CDC PostgreSQL 0.73.0 (GA): Added a Merge Strategy parameter to choose the SQL strategy used to merge journal rows into destination tables: `BASE` (default) or `ADAPTIVE`.
- CDC MySQL 0.64.0, CDC SQL Server CT 0.64.0, SQL Server CDC 0.58.0, Oracle Embedded License 0.55.0, Oracle Embedded License Public Sector 0.55.0, Oracle Independent License 0.54.0 (GA): Fixed table resnapshots getting stuck in Reconcile Destination Schema when a column changes from nullable to non-nullable while the destination table still holds null values, which commonly happens after a source primary key change. The destination table is now truncated before its schema is evolved.
- Kafka High Performance 0.7.0, Kinesis High Performance 0.6.0 (GA): Changed the Source Timestamp property to default to the Kafka or Kinesis record timestamp, so end-to-end latency is measured from when the record was written to the stream.
- Salesforce 1.19.0 (GA): Changed the connector to no longer delete completed Bulk jobs, so job metadata remains available in the Salesforce administration console. Salesforce automatically cleans up this data after 7 days.

### Control Plane UI 0.102.0

- Security patches and dependency upgrades.

### Data Plane UI 0.31.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.60.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.81.0

- Security patches and dependency upgrades.

### Control Plane Core 0.142.0

- Improved reliability of runtime lifecycle operations.
- Snowflake to Kafka connectors are deprecated and hidden from the connector gallery.
- Fixed an issue where a Gen 2 connector or runtime operation that stopped responding could stay in progress indefinitely and block other operations on the same deployment.
- Security patches and dependency upgrades.

### Data Plane Service 0.142.0

- Fixed an issue where resuming a runtime after a failed update did not apply its configured thread count.
- Security patches and dependency upgrades.

### Control Plane UI 0.101.0

- Security patches and dependency upgrades.

### Data Plane UI 0.30.0

- Security patches and dependency upgrades.

### Runtime Operator 0.88.0

- Fixed an issue where a runtime could lose a node when a scale-down was cancelled and then followed by another scale-down.
- Security patches and dependency upgrades.

### Ingress Controller 2026.11.18-18

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.59.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.80.0

- Openflow now keeps EKS add-ons (vpc-cni, aws-ebs-csi-driver, kube-proxy) current on install and deployment upgrade.
- Security patches and dependency upgrades.

## November 18, 2026

### Runtime Server 2026.11.18.16

- Applied security patches and dependency upgrades.

### Control Plane Core 0.141.1

- Fixed an issue that caused medium and large runtimes to fail to start in U.S. government regions.

### Data Plane Service 0.141.1

- Fixed an issue that caused medium and large runtimes to fail to start in U.S. government regions.

### SPCS Data Plane Agent 1.58.1

- Fixed an issue that caused medium and large runtimes to fail to start in U.S. government regions.

## November 17, 2026

### Runtime Server 2026.11.17.2

- Applied security patches and dependency upgrades.
- Upgraded the Runtime UI to version `0.97.0`:
  - Parameter providers: Fixed long context names in the Fetch parameters dialog squeezing the sensitivity table to an unreadable width.

### Runtime Extensions 2026.11.17.2

- Salesforce (GA): Fixed the Bulk API connector initial load for objects for which Salesforce rejects the oldest-record lookup with `OPERATION_TOO_LARGE`. The connector now determines the starting point of the load with smaller bounded queries instead.
- Shopify (Public Preview): Fixed fields whose sub-selection contains `shopMoney` below the first level (for example `transactions { amountSet { shopMoney { ... } } }` or `taxLines { priceSet { shopMoney { ... } } }`) being created as `NUMBER` columns, which caused these records to be rejected during ingestion. They are now created as `VARIANT` columns. Aliased or parameterized `{ id }` fields in object definition overrides also get a `<KEY>_ID` column holding the numeric ID. Existing tables created with the old `NUMBER` type must be recreated to pick up the change. An alias written with whitespace before the colon (`alias : field`) is now recognized as an alias, so its column is typed `VARIANT` instead of being inferred from the name. Existing tables keep their current column type.
- CDC SQL Server (GA): Fixed a table that keeps failing stopping the other tables from replicating. The table is now retried with a growing delay while the other tables continue. With CDC, a table that has two capture instances with the same start LSN no longer blocks replication of every table. If the table has not started replicating, it is marked as failed with a message explaining that this is not supported and how to resolve it. If it is already replicating, an error is reported and the table resumes on its own once the extra capture instance is dropped.
- CDC MySQL (GA): Changed `CaptureChangeMySQL` to continue logging binary log positions after switching to GTID mode, while using the GTID for tracking and removing duplicates. Both position checkpoints are visible in the processor’s state. Failing over to a different node while in GTID mode resets the binary log positions.
- CDC Databases: Changed Multi-Database Fetch Rows By Row Id to skip the source query and route the task to `invalid` when Table State Service is set and the table is no longer replicating.
- CDC Databases: Added a Prune Row option to Oversized Value Strategy. A non-key value that exceeds the Snowflake limit for its type, or that is large enough to push the row over the new Max Serialized Row Size limit (default 128 MB, range 1 KB to 1 GB), is pruned and the rest of the row continues. Replication keys are never pruned.
- Jira Cloud (GA for Core, Public Preview for Agile): Changed Jira processors to retry transient network errors when looking up the Jira site on start.
- Jira Cloud Core (GA): Changed `FetchJiraFields` to write the `jira.fields.fetchedAt` attribute, so the connector no longer misses values of newly created custom fields on issues edited shortly after the field list was cached. The field list is now written once per fetch instead of once per project, which reduces the volume of rows written to the `FIELD` journal table.
- Snowpipe Streaming: Added a Source Timestamp property to `PublishSnowpipeStreaming` and `PublishChangeDataSnowpipeStreaming`. Each insert request now carries the earliest source timestamp among its FlowFiles, defaulting to the FlowFile lineage start date, so end-to-end ingestion latency can be measured.

#### Gen 2 Connectors

- CDC MySQL, CDC PostgreSQL (Public Preview), CDC SQL Server (Private Preview): Added the Prune Row option for oversized values to the Destination details step. A non-key value that would make Snowpipe Streaming ingestion fail is pruned and the rest of the row is published.

#### Gen 1 Connectors

- Jira Cloud Core 0.16.0 (GA): Fixed values of newly created custom fields being missed. The field list is now written to the `FIELD` table once per fetch instead of once per project, and the search window now ends at the field list fetch time.
- MongoDB 0.30.0 (Public Preview): Changed Merge Journal to Destination to drop journal FlowFiles for collections that are no longer replicating instead of trying to merge them.

## November 16, 2026

### Control Plane Core 0.141.0

- Fixed an issue where the Installed connectors page’s “View gen 2 connectors” showed no connectors.
- Fixed an issue where runtimes could be left out of the runtime list for accounts with many BYOC runtimes.
- Fixed an issue where uninstalling a BYOC deployment failed if the uninstall began while the deployment was creating, provisioning or upgrading.
- Fixed sign-in redirects for Snowflake deployments after an organization or account rename.
- Scaling a runtime without changing its node tier no longer restarts its pods.
- Security patches and dependency upgrades.

### Data Plane Service 0.141.0

- Runtime creates retry instead of failing when an async workflow task dispatch is lost.
- Security patches and dependency upgrades.

### Control Plane UI 0.100.0

- The Create Deployment wizard defaults to Snowflake (SPCS) when available.
- Selecting a connector on the Installed connectors page keeps the runtime filter.
- Security patches and dependency upgrades.

### Data Plane UI 0.29.0

- Security patches and dependency upgrades.

### Runtime Operator 0.87.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.11.12-18

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.58.0

- Fixed an issue where a Deployment upgrade can get stuck due to a bootstrapping failure that does not return the proper exit code on failure.
- Security patches and dependency upgrades.

### Openflow Token Refresher 1.24.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.79.0

- Deferred AMI upgrades on EKS worker nodes until you trigger a deployment upgrade, minimizing disruptions to a running deployment.
- `update-account.sh` updates the Control Plane and telemetry URLs after an organization or account rename, including for PrivateLink.
- Reduced overall background CPU utilization on the agent host during periods when no resource drift has occurred.
- Security patches and dependency upgrades.

## November 12, 2026

### Runtime Server 2026.11.12.16

- Applied security patches and dependency upgrades.
- Upgraded the Runtime UI to version `0.96.0`.

### Runtime Extensions 2026.11.12.17

- Flow Versioning: Fixed the GitLab Flow Registry Client following renames when listing flow versions.
- Flow Versioning: Added a rebase handler for connection backpressure, FlowFile expiration, and prioritizer changes.
- Salesforce (GA): Changed formula views to translate formula fields that reference fields across several relationships (for example `Case.Contact.LastName` or `CreatedBy.Profile.Name`) and through polymorphic relationships such as `Owner:User.Email`, instead of exposing them as NULL, when all referenced objects are replicated.
- Salesforce (GA): Added ingestion of archived versions of Knowledge articles (`IsLatestVersion = false`) to the Bulk API connector, including translations and the content of their file fields, for Knowledge objects listed in the Special Objects Filter. When a new version of an article is published, the previous version is updated to Archived on the next run. To retrieve archived versions missed before this release, perform a full reload of the Knowledge object. Deleted articles are visible on the parent `__ka` object (`IsDeleted = true`) rather than on the `__kav` rows.
- Salesforce (GA): Added a Query Submission Time Offset setting (30 seconds to 1 hour, default 30 seconds) that controls how far behind the query submission time each incremental query ends. Increasing it captures records that become visible in Salesforce some time after they were modified, at the cost of delaying retrieval of the most recent changes by the same amount.
- CDC PostgreSQL - Adaptive Merge Strategy (Preview): Renamed the Adaptive option of Placeholder Merge Strategy in Merge Snowflake Journal Table to Adaptive (preview). It now always uses the improved merge queries: a single journal read for tables with up to 10 columns, and the adaptive merge with `MAX_BY` deduplication for wider tables. Flows already set to Adaptive keep that setting and switch to the new behavior. The Snowflake managed option of both merge strategy properties is now labelled Snowflake managed (experimental); its behavior is unchanged.
- CDC SQL Server CT (GA): Fixed tables using Change Tracking being failed when the database reports an older change tracking version during an Always On failover. The processor keeps replicating the table, retries with backoff, and logs a warning. If the warning keeps appearing, the connection may point at a secondary replica or the database may have been restored from an older backup; in that case remove the table from replication and add it back.
- CDC SQL Server CT (GA): Fixed tables with composite primary keys re-reading the same rows on every run when one change tracking version contains more changes than Max Batch Size. Previously replication of such a table could stall and write duplicate rows to the journal.

#### Gen 2 Connectors

- CDC PostgreSQL (Public Preview): Added Merge Strategy to the Tuning step, with Base merge (the default) and Adaptive (preview). The choice applies to merges that run after the change.
- CDC PostgreSQL, CDC MySQL (Public Preview): Changed table selection so that tables that are not in the configured publication are shown as disabled, with the reason. Saved table selections that can no longer be replicated are removed with a banner that explains why, and column filters for removed tables are flagged before you save. The Regex Preview button and several small visual issues are also fixed.
- CDC SQL Server (Private Preview): Fixed the setup wizard so that changing Capture Mode between CDC and Change Tracking updates which steps are shown immediately, without first saving the table step.
- SharePoint (Private Preview): Updated the connector UI to `0.7.0`. Checkbox focus outlines are no longer clipped in list rows, the property editor resize handle keeps the resize cursor, and connector Controller Service handling is more robust for unreadable services and Advanced UI navigation.

#### Gen 1 Connectors

- Salesforce Bulk API 1.18.0 (GA): Fixed full loads of objects whose timestamp field cannot drive a merge (for example objects in the Special Objects Filter without a timestamp field, or Bulk API objects using `CreatedDate` with Incremental Offload disabled) appending a full copy on every run, which duplicated rows. These full loads now replace the destination table content.
- Google Ads 0.16.0 (Public Preview): Fixed a failed chunk dropping the run’s shared temporary table while other chunks were still writing to it, so one transient error no longer fails the whole run and leaves it waiting 6 hours before being discarded. A failed run now fails once and drops its temporary table once.
- Google Ads 0.16.0 (Public Preview): Changed the destination table name to be controlled by a single attribute, `google.ads.destination.table`, set in the Save Temporary Table Name As Attribute processor of the Fill Temporary Table group. The default name is unchanged (`<resource>_<account id>`); override only that attribute to ingest into a differently named table. Change a custom destination table name only when no Google Ads data is queued in the flow.
- Microsoft Dataverse 0.33.0 (GA): Fixed the connector stopping replication of all tables when one table fails with a permanent error such as an HTTP 400 response. The affected table is now suspended while the other tables keep replicating, and a suspended table can be resumed from its saved position without re-ingesting it. See the connector documentation for the resume procedure.
- Jira Cloud (Core) 0.15.0 (GA): Added the `FIELD_OPTION` table to the connector flow. The table maps custom field select option IDs to their names and is enabled by default.
- Oracle (embedded license) 0.54.0, Oracle (embedded license, public sector) 0.54.0, Oracle (independent license) 0.53.0 (GA): Changed journal handling so that journal FlowFiles for tables that are no longer replicating (for example a table that failed or was removed from replication) are discarded instead of staying queued in front of the journal merge.

## November 10, 2026

### Runtime Server 2026.11.10.22

- Applied security patches and dependency upgrades.
- Snowflake Stage Transfers: Uploads and downloads to S3-backed Snowflake stages now use the stage endpoint returned by Snowflake, supporting FIPS and sovereign cloud S3 endpoints instead of always targeting the public AWS S3 hostname.

### Runtime Extensions 2026.11.10.8

- Snowflake: Fixed `UpdateSnowflakeDatabase` and `UpdateSnowflakeTable` with Alter Table failing when the Snowflake `QUOTED_IDENTIFIERS_IGNORE_CASE` parameter is enabled.
- CDC Databases (GA): Changed how the database CDC connectors handle an unavailable Snowflake warehouse (for example a resource monitor quota was reached, the connector role has no `USAGE` on the warehouse, or the warehouse is suspended with auto-resume off). The connectors now hold new merges for all tables and retry one merge every 2 minutes, instead of retrying every table every few seconds. This greatly reduces cloud-services credit usage during warehouse outages. Merges resume automatically once the warehouse is available, and tables are marked as failed only after Merge Query Retry Count retries (10,000 by default, about 14 days). Other merge errors are retried as before.
- CDC MySQL (GA): Fixed MySQL and MariaDB snapshots skipping or repeating rows when a `BIGINT` or `BIGINT UNSIGNED` replication key is larger than `2^53`, including a snapshot that was already in progress.
- CDC PostgreSQL (GA): Changed `ListTableNames` and `FetchSourceTableSchema` to check the connecting user’s privileges and return a table only when the user has `USAGE` on its schema and can `SELECT` at least one of its columns.
- CDC SQL Server CT (GA): Fixed Change Tracking capture so that a cycle is committed only when it completes. Previously, a failed or rolled-back cycle could lose a schema change event, so later changes were emitted without the corresponding DDL. The schema change is now re-emitted on the next cycle.
- CDC Oracle (GA): Added a Read Timeout property (default 5 minutes) to “Read Oracle CDC Stream” that bounds how long the processor waits for data on an open Oracle connection before failing and reconnecting, instead of waiting indefinitely. Existing flows pick up the 5-minute default automatically; set it to 0 to restore the previous unbounded behavior. Easy Connect XStream Out Server URLs are now converted to a full TNS connect descriptor, so the provenance transit URI for change events shows the descriptor form (for example `oracle:oci:@(DESCRIPTION=...)`).
- Jira Cloud (Core) (GA): Added the `FIELD_OPTION` table, which maps custom field select option IDs to their names so `ISSUE` columns can be decoded with a join. It contains only options that appear on ingested issues.
- Jira Cloud (legacy): Added a deprecation warning, shown when the Atlassian Jira Cloud connector starts, that points to the Atlassian Jira Cloud (Core) connector and its migration guide.

#### Gen 2 Connectors

- CDC MySQL (Public Preview): Exposed JDBC connect and read timeouts. The defaults match the MariaDB driver, so existing connections keep their current behavior.
- CDC SQL Server (Private Preview): Changed the default `Error Handling Strategy` to `Log Errors and Continue`. Existing gen 2 connectors that never saved an explicit value switch to `Log Errors and Continue` on upgrade; connectors that explicitly selected `Fail Table` keep `Fail Table`. Rows that Snowflake rejects during ingest are recorded in the table error records instead of failing the table, unless `Fail Table` is selected.
- CDC SQL Server (Private Preview): Updated the setup wizard to link to the SQL Server gen 2 Change Tracking and CDC prerequisite documentation.

#### Gen 1 Connectors

- MySQL 0.62.0, PostgreSQL 0.71.0, SQL Server CT 0.62.0, SQL Server CDC 0.56.0 (GA): Changed journal handling so that journal FlowFiles for tables that are no longer replicating (for example a table that failed or was removed from replication) are discarded instead of staying queued in front of the journal merge.
- Jira Cloud (legacy) 0.24.0 (GA): Marked the connector as deprecated. The canvas shows a label pointing to the Jira Cloud (Core) connector.

## November 9, 2026

### AWS Data Plane Agent 1.77.3

- Fixed an issue that prevented runtime and platform logs from reaching event tables after upgrading to 1.77.0.
- Security patches and dependency upgrades.

## November 5, 2026

### Runtime Server 2026.11.5.2

- Applied security patches and dependency upgrades.
- Upgraded the Runtime UI to version `0.95.0`.

### Runtime Extensions 2026.11.5.2

- Snowflake: Trimmed leading and trailing whitespace, such as a trailing newline from a paste, from the Snowflake warehouse, database, schema, and role before they are used. Validation is unchanged, so existing flows remain valid after upgrading.
- Snowflake Parameter Provider: Added the optional External Secret Tag Key property. When set, only external secrets carrying that tag key are listed and fetched, which makes fetching parameters fast when the external secret integration can see many secrets.
- CDC PostgreSQL (GA): Changed how composite column types are resolved: the type is now looked up together with its schema name. As a result, a composite whose name matches a built-in type, such as a composite named `money`, is now replicated as text instead of as that built-in type. After upgrading, the connector emits a one-time DDL event for each table that already replicates a composite column. Destination columns and values for other composites are unchanged, and replication continues.
- CDC Oracle (GA): Changed `CaptureChangeOracle` verification to fail when a replicating table is not covered by both DML and DDL rules in the XStream capture rule set. The check is skipped if the connect user lacks `SELECT` on `DBA_XSTREAM_RULES`.
- Jira Cloud (Core) (GA): Added support for exclusions in the Project Keys Filter: prefix a project key with `-` (for example `-HR, -LEGAL`) to ingest every project except the excluded ones, including projects created later.
- Jira Cloud (Core) (GA): Added the optional `Created After` parameter to ingest only issues created on or after a given date.
- Jira Cloud (Core) (GA): Fixed deleted issues being missed when a single sync window contains more audit records than the configured page size.
- Jira Cloud (Agile) (Public Preview): Skipped boards that Jira lists but will not open, so the remaining boards still replicate.
- Jira Cloud: Fixed Jira connectors failing on a connection dropped while reading a Jira response; the request is now routed to retry.

#### Gen 2 Connectors

- CDC MySQL and PostgreSQL (Public Preview): Fixed a table reset leaving the stateless process group stopped; the connector now stops and starts the whole flow so all process groups restart when the reset completes.

#### Gen 1 Connectors

- Jira Cloud (Core) 0.14.0 (GA): Added support for exclusions in the Project Keys Filter: prefix a project key with `-` to ingest every project except the excluded ones, including projects created later.
- Jira Cloud (Core) 0.14.0 (GA): Added the optional `Created After` ingestion parameter to ingest only issues created on or after that date. Leaving it unset keeps the current behavior.
- MySQL 0.61.0, PostgreSQL 0.70.0, SQL Server CT 0.61.0, SQL Server CDC 0.55.0, Oracle (Embedded License) 0.53.0, Oracle (Independent License) 0.52.0, Oracle (Embedded License, Public Sector) 0.53.0 (GA): Changed snapshot handling so a failure while fetching a source table schema is retried with backoff for up to about three days, after which the table is marked as failed (the same as a table that is not found) instead of retrying indefinitely.

## November 4, 2026

### Control Plane Core 0.140.0

- Runtimes in Snowflake Deployments that can’t create or resume due to insufficient cloud capacity now show this in the failure message.
- Fixed intermittent runtime creation failures due to a background update on the Deployment occurring at the same time.
- Fixed migration being blocked for runtimes that no longer report a Runtime Gateway version.
- Security patches and dependency upgrades.

### Data Plane Service 0.140.0

- Fixed crashes in runtimes using the Oracle CDC connector.
- Runtimes in Snowflake Deployments that can’t create or resume due to insufficient cloud capacity now show this in the failure message.
- Security patches and dependency upgrades.

### Control Plane UI 0.99.0

- Added View connectors and Go to canvas buttons to Gen 2 runtime rows, so installed connectors are one click away.

### Runtime Operator 0.86.0

- Runtime scale-down now waits for the cluster to be ready, no longer hangs on a stuck node, and reports its progress.
- Security patches and dependency upgrades.

### Ingress Controller 2026.11.2-19

- Requests now get a retryable error instead of an auth failure when Snowflake is briefly unreachable.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.57.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.77.0

- Deployment updates no longer make unnecessary image-pull secret and ingress certificate changes on every run, reducing overall CPU usage on the Agent host.
- Fixed encrypted EBS volumes failing to attach on deployments using a customer-managed KMS key.
- Agent upgrades now use an updated Snowflake CLI version.
- Security patches and dependency upgrades.

### Openflow Token Refresher 1.23.0

- Security patches and dependency upgrades.

## November 3, 2026

### Runtime Server 2026.11.3.2

- Applied security patches and dependency upgrades.
- Scheduling: Corrected CRON scheduling to execute only once after Daylight Saving Time changes.
- Clustering: Prevented decommissioning a node when it is the only connected node.

### Runtime Extensions 2026.11.3.2

- Kafka: Added support for hex-encoded Kafka keys in PublishKafka.
- Flow Versioning: Fixed the Bitbucket flow registry client failing to commit large flows to Bitbucket Cloud.
- Flow Versioning: Changed the GitLab flow registry client to use the file’s last commit to determine the latest version.

#### Gen 2 Connectors

N/A

#### Gen 1 Connectors

N/A

## October 30, 2026

### Control Plane Core 0.139.2

- Fixed an issue that could prevent connectors with queued data from being terminated or deleted.

## October 29, 2026

### Control Plane Core 0.139.1

- Fixed an issue in Control Plane UI where creating a runtime was blocked for customers using a database with more than 100 schemas.
- Security patches and dependency upgrades.

## October 27, 2026

### Runtime Server 2026.10.27.2

- Applied security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.94.0.
- Runtime reliability: Improved Kubernetes client trust-store handling for leader election and state management.

### Runtime Extensions 2026.10.27.11

- SQL Server Change Tracking (GA): Added replication of hidden period columns from temporal tables. Use a column filter to exclude them if they should not land in Snowflake.
- Jira Cloud Core (GA): Fixed table creation failures for custom fields whose names map to Snowflake reserved column names, such as “Current Date”. These fields are ingested into a column named `<NAME>__<FIELD_ID>`, for example `CURRENT_DATE__CUSTOMFIELD_10123`.
- Google Drive (GA): Fixed ingestion of native Google Docs and Slides for which Google Drive does not report a file size. Previously these files were silently skipped.
- Jira Cloud Core (GA): Fixed ingestion becoming stuck after a connector flow upgrade when older FlowFiles were still queued.
- Salesforce (GA): Updated processors to automatically select `EventDate` as the incremental timestamp field for Real-Time Event Monitoring objects such as `LoginEvent`, which previously failed because Salesforce does not allow filtering these objects on `CreatedDate`.
- Database CDC connectors: Changed the Table State Service to report itself as invalid on Openflow runtimes running more than one node, preventing Database Change Data Capture connectors from running on a runtime they do not support.
- SQL Server (GA): Fixed snapshot and cursor-based replication failing with “Error converting data type nvarchar to numeric” for tables whose primary key (or replication key) is a `NUMERIC`, `DECIMAL`, `MONEY`, or `SMALLMONEY` column holding zero or very small values. Affected tables resume automatically after upgrade.
- Record processing: Added `ConfluentDynamoDBEventReader` to convert DynamoDB-typed JSON documents in Confluent event envelopes into nested records, allowing downstream record processing and schema inference without a separate flattening layer.

#### Gen 2 Connectors

- CDC MySQL and PostgreSQL (Public Preview): Changed snapshot reads to stop when a table is removed from replication, avoiding unnecessary source-database load and delays to other snapshots.
- SharePoint (Private Preview): Fixed the connector to pick up permission changes, including access granted or revoked on a file or folder, for files that were already ingested. Previously these changes were not reflected until the file was created again.
- CDC MySQL (Public Preview): Changed the `CaptureChangeMySQL` processor, working in binlog tracking mode, to always reconnect at transaction boundaries. Events processed before reconnecting continue to be skipped. This fixed missing table-map errors when transactions contained several DDL statements and the processor reconnected after partial processing.
- CDC MySQL and PostgreSQL (Public Preview): Made Iceberg destination tables generally available and removed preview labels from the settings.
- CDC MySQL and PostgreSQL (Public Preview), CDC SQL Server (Private Preview): Added Verify configuration to the Replication columns step, including preferred, fallback and raw column-filter modes.
- CDC MySQL and PostgreSQL (Public Preview), CDC SQL Server and SharePoint (Private Preview): Added the ability for connector wizards to refresh available secrets without leaving the current step or losing the selected value. Refresh failures are shown beside the initiating field.
- SharePoint (Private Preview): Improved discovery and destination-configuration failures to display actionable messages based on API error codes rather than generic errors or backend diagnostic details.
- SharePoint (Private Preview): Changed saving of Source settings to invalidate cached discovery results, so Replication details reloads with the current configuration instead of showing stale sites and files.

#### Gen 1 Connectors

- Jira Cloud Core 0.12.0 (GA): Changed failed incremental ingestions to rewind their checkpoint and retry the failed window on the next schedule instead of advancing past records that did not reach Snowflake. Upgrade the runtime before upgrading the connector flow.
- MongoDB 0.29.0 (Public Preview): Increased the time allowed for journal creation to two minutes, reducing replication failures caused by cancellation during table and stream creation.
- CDC MySQL 0.60.0, CDC PostgreSQL 0.69.0, Oracle embedded license 0.52.0, Oracle public-sector embedded license 0.52.0, Oracle independent license 0.51.0, CDC SQL Server multidatabase 0.54.0, SQL Server Change Tracking multidatabase 0.60.0 (GA): Increased the time allowed for journal creation to two minutes, reducing replication failures caused by cancellation during table and stream creation.
- CDC MySQL 0.60.0, CDC PostgreSQL 0.69.0, Oracle embedded license 0.52.0, Oracle public-sector embedded license 0.52.0, Oracle independent license 0.51.0, CDC SQL Server multidatabase 0.54.0, SQL Server Change Tracking multidatabase 0.60.0 (GA): Changed removal of a table during its snapshot to stop further source reads for that table, avoiding unnecessary database load and delays to other snapshots.
- CDC MySQL 0.60.0, CDC PostgreSQL 0.69.0, Oracle embedded license 0.52.0, Oracle public-sector embedded license 0.52.0, Oracle independent license 0.51.0, CDC SQL Server multidatabase 0.54.0, SQL Server Change Tracking multidatabase 0.60.0 (GA): Made Iceberg destination tables generally available and removed preview labels from the storage-format and Iceberg-version settings.

### Runtime Operator 0.85.0

- Security patches and dependency upgrades.

### Control Plane Core 0.139.0

- Fixed an issue where idle runtimes with connectors are not auto-suspended, causing runtimes with no activity to remain running.
- Fixed an issue with Deployment migration where a Gen 1 Deployment display name could be rejected when attempting to restore it.
- Improved reliability by fixing transient failures reaching Global Services caused by idle pooled connections timing out on the server side.
- Security patches and dependency upgrades.

### Data Plane Service 0.139.0

- Improved runtime failure messages to show the underlying reason why the requested operation failed.
- Fixed deployment upgrade timeouts that could occur when the runtime operator scaled down the cluster mid-upgrade. The connected-node wait now tracks live replica count instead of a stale snapshot.
- Fixed an issue where existing BYOC runtimes kept using the old Snowflake account URL after an account URL change. Runtimes now automatically refresh their Snowflake host and account environment when the account URL is updated.
- Security patches and dependency upgrades.

### Control Plane UI 0.98.0

- Oracle connector tiles now collapse into one Gen 1 and one Gen 2 tile, with a licensing dialog for embedded, public sector, and BYOL licenses.
- Improved search input clear button accessibility.
- Security patches and dependency upgrades.

### Data Plane UI 0.28.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.10.23-19

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.56.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.74.0

- Fixed an issue where host-log telemetry delivery could stop after agent upgrades when the collector image was evicted from cache and registry credentials had expired.
- Security patches and dependency upgrades.

## October 22, 2026

### Runtime Server 2026.10.22.2

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.10.22.2

- Schema Inference: Fixed an issue where nested arrays were not preserved when choosing a `CHOICE` sub-type.
- Schema Inference: Fixed exponential schema inference time for deeply nested records.
- Record processing: Fixed an issue where nested JSON arrays could arrive in Snowflake as Java object-reference strings such as `[[Ljava.lang.Object;@65335376` when processing records with ambiguous inferred types. Nested arrays are now preserved, and schema inference is faster for deeply nested records.
- CDC PostgreSQL (GA): When the runtime cannot write or commit a batch of change events, the connector no longer saves the advanced WAL position. It reconnects and reads those events again from the last saved position, so change events are no longer skipped after a storage failure. Events in an interrupted batch may be delivered more than once, and a storage failure while writing a schema change no longer marks the affected table as failed.
- Microsoft Dataverse (GA): Fixed an issue where configuration problems with the table filter were not reported. The connector now logs an error on every table listing run when a table named in the Tables Filter is not found or does not have change tracking enabled, when a regular expression filter matches no tables, when no table filter is set, or when a table’s schema cannot be read. These errors appear in the Connectors Dashboard Issues view and mark the connector unhealthy until the configuration is fixed.
- Google Ads (Public Preview): `GetGoogleAdsReport` no longer records a changed report definition when the report returned no data, so the destination table is still created on a later run instead of failing with a “table does not exist” error.
- Google Ads (Public Preview): Fixed duplicate rows when Batch Ingestion Mode is set to `BATCHED` and an incremental run spans more than one batch.

#### Gen 2 Connectors

N/A

#### Gen 1 Connectors

- CDC SQL Server (change data capture) 0.53.0 (GA): Removed the Snowpipe Streaming version switch and the Snowpipe Streaming v1 upload path in **Perform Snapshot Load** and **Incremental Load**. The upgrade is rejected if any removed queue still contains FlowFiles. Before upgrading, stop `Switch Snowpipe Streaming Version` in both process groups, leave the rest running, and wait until the connections leaving `Switch Snowpipe Streaming Version`, `Upload Rows via Snowpipe Streaming`, `Update Failure Reason With SNOWPIPE_UPLOAD_FAILED`, and `Exit Switch Snowpipe Streaming Version` are empty. FlowFiles waiting in front of `Switch Snowpipe Streaming Version` continue after the upgrade.
- Google Ads 0.13.0 (Public Preview): Fixed an issue where ingestion stalled for several hours when the data fetched for a single report in one run exceeded 1 GB, and the report was never written to the destination table. Such reports now load normally.
- Google Ads 0.13.0 (Public Preview): The destination table is now created if missing before an incremental run deletes outdated data. Previously, every following run could fail with SQL error `002003` until the processor state was cleared.
- Box Metadata 0.14.0, Unstructured Box CDC 0.25.0, Unstructured Box to Stage (no Cortex) 0.22.0 (Public Preview): Fixed an issue where comma-separated File Extensions To Ingest and folder ID filters did not ignore spaces around each entry. Previously, a value such as `pdf, docx, xlsx` matched only `pdf` and other file types were silently skipped.
- Google Drive (no Cortex) 0.25.0, Google Drive (no Cortex, no DWD) 0.7.0, Unstructured Google Drive CDC 0.31.0, Unstructured Google Drive CDC (no DWD) 0.8.0 (GA): Fixed an issue where comma-separated File Extensions To Ingest values did not ignore spaces around each entry. Previously, a value such as `pdf, docx, xlsx` matched only `pdf` and other file types were silently skipped.
- Unstructured SharePoint CDC 0.31.0, Unstructured SharePoint CDC (no ACL) 0.15.0, Unstructured SharePoint to Stage (no Cortex) 0.28.0, Unstructured SharePoint to Stage (no Cortex, no ACL) 0.11.0 (GA): Fixed an issue where comma-separated File Extensions To Ingest values did not ignore spaces around each entry. Previously, a value such as `pdf, docx, xlsx` matched only `pdf` and other file types were silently skipped.
- Kafka High Performance 0.6.0 (GA): Set the metric resolution to source and destination, with the Kafka topic as the source name, so source and destination metrics can be shown together.
- Kinesis High Performance 0.5.0 (GA): Set the metric resolution to source and destination, with the Kinesis stream name as the source name, so source and destination metrics can be shown together.

## October 20, 2026

### Runtime Server 2026.10.20.2

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.10.20.12

- CDC SQL Server: Added a Source setting to the gen 2 connector for reading source tables under snapshot isolation. The setting applies to snapshot and change tracking reads as appropriate for the selected capture mode and is disabled by default.
- Salesforce: Fixed an issue where a formula that Snowflake cannot run prevented the whole formula view of an object from being created. Only that formula now appears as an empty (`NULL`) column, with a column comment starting with `SNOWFLAKE_COMPILE_ERROR` and a warning naming the field and reason.
- Salesforce: Fixed an issue where formula views were not created when formulas did arithmetic on date or date/time fields. Number formulas are now rounded to the decimal places configured in Salesforce, date/time subtraction now counts partial days, and formulas that Snowflake cannot calculate appear as empty columns instead of preventing the view from being created.
- Salesforce: Fixed an issue where formula fields that contain comments appeared as empty columns in formula views, and added support for the `TIMEVALUE`, `MFLOOR`, and `MCEILING` functions. Unsupported functions are now reported clearly instead of as a syntax error, and `FLOOR` and `CEILING` now round negative numbers as Salesforce does.
- Salesforce: Fixed an issue where formula views were not created when the Destination Database or Destination Schema was configured in lowercase.
- LinkedIn Ads: Updated the connector to LinkedIn Marketing API version 202610. Since October 16, 2026, every report run failed with `Requested version 20250301 is not active` (HTTP 426) because LinkedIn retired the previous version. After upgrading, reports load again and data missed during the outage is fetched automatically on the next run, so do not change the report’s start date, metrics, pivots, or facets to recover.
- CDC Oracle: Fixed an issue where source tables with no primary or unique key produced a malformed `MERGE` that was retried indefinitely without the table ever being marked failed. These tables now fail cleanly.
- CDC PostgreSQL: Fixed an issue where `CaptureChangePostgreSQL` did not yield on errors that cause a reconnect. The processor now yields for 90 seconds, letting PostgreSQL drop the dormant `walsender` process left by the broken connection.
- CDC PostgreSQL: Increased the threshold for treating a replication stream as silent from 10 minutes to 6 hours, avoiding disconnects on instances running large transactions.
- CDC PostgreSQL: The gen 2 connector wizard now reports when all replication slots are in use before the connector is deployed, and accepts an existing compatible slot for that connector.
- CDC MySQL: Tagged GTIDs (MySQL 8.3 and later) are now replicated instead of stopping replication.
- CDC MySQL: With GTID position tracking, the connector now retries when it cannot read or save its starting position on first start. Previously it could re-read all retained binary log history instead of starting from the latest position.
- CDC Databases: CDC processors now consistently log permanent replication failures, such as failed tables, invalid configuration, and unrecoverable source errors, at `ERROR` instead of `WARN`.

### Connectors 2026.10.20.12

- Salesforce Bulk API 1.17.0: Fixed an issue where, with Object Identifier Resolution set to case-sensitive and a lowercase Destination Schema, Snowpipe Streaming wrote to the upper-cased schema while tables were created in the lowercase schema. The flow now references the resolved schema consistently.
- CDC SQL Server (change data capture) 0.52.0: Added the Error Handling Strategy to the change data capture connector. **Fail Table** (default) marks the table failed when Snowflake rejects a row; **Log Errors and Continue** skips invalid rows and keeps replicating.
- CDC SQL Server (change data capture) 0.52.0: Captured changes now carry the minimum commit time per FlowFile, enabling commit-latency metrics for the connector.
- CDC SQL Server (change tracking) 0.59.0: Removed the Snowpipe Streaming version switch and the Snowpipe Streaming v1 upload path, so only Snowpipe Streaming v2 is used. The upgrade is rejected if any removed queue still contains FlowFiles. Before upgrading, stop `Switch Snowpipe Streaming Version` in **Perform Snapshot Load** and **Incremental Load** and wait for the queues after it to empty.

### Control Plane Core 0.137.0

- Openflow Endpoints is now generally available. External systems can push data into Openflow over a stable HTTPS URL, covering webhooks, OpenTelemetry, app events, and logs.
- Fixed an issue where scheduled connectors could remain stopped indefinitely when the last status report expired before the scheduled resume time, or when a manual stop permanently blocked future scheduled resumes.
- Deployment upgrade errors now surface the actual error instead of a generic unknown error message.

### Data Plane Service 0.137.0

- Fixed an issue where a runtime upgrade could time out if horizontal pod autoscaling reduced the replica count mid-upgrade, because the upgrade workflow waited for a stale target node count that could never be reached.
- Fixed an issue where scheduled connectors could remain stopped indefinitely when the last status report expired before the scheduled resume time, or when a manual stop permanently blocked future scheduled resumes.

### Control Plane UI 0.96.0

- Added multi-database CDC connector UI.
- Dependent properties are now hidden on connector details pages for a cleaner view.
- The Installed Connectors page now supports name and runtime filters.
- Stateless Process Groups can now buffer FlowFile content in memory.
- Troubleshooting mode is now required for empty queue and clear state operations.
- Clearing component state now requires confirmation.

### Data Plane UI 0.26.0

- Security patches and dependency upgrades.

### Runtime Operator 0.83.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.70.0

- Fixed a provisioning failure that misconfigured the network load balancer when a create operation retried after an initial timeout or failure.
- Fixed token refresh cronjob permissions to allow it to run regularly in the background and provide redundant image pull secret refresh.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.53.0

- Security patches and dependency upgrades.

## October 15, 2026

### Runtime Server 2026.10.15.2

- Applied security patches and dependency upgrades.
- Runtime UI: Upgraded the Runtime UI to version 0.93.0.

### Runtime Extensions 2026.10.15.8

- CDC MySQL: Fixed an issue where the MySQL connector could stop capturing changes for some tables, without reporting an error, after the source MySQL server was restarted.
- CDC SQL Server: Fixed an issue where SQL Server CDC tables that include a `TIMESTAMP` / `ROWVERSION` column failed when incremental replication started after the snapshot. The column is now replicated as `TEXT` during both the snapshot and incremental replication, as documented.
- CDC Databases: Fixed an issue where stopping a database connector could fail a merge retry that was already in progress.
- CDC Oracle: Fixed capture status and position lookups when multiple XStream outbound servers share the same capture.
- CDC Oracle: When an `UPDATE` changes a logical-key value but the change record lacks the before-image of every logical-key column, the table is now marked `FAILED` instead of replicating the change, which prevents duplicate active rows in the destination. With a complete before-image, the old row is soft-deleted and the new row is inserted.
- SharePoint: Limited stage cleanup to the affected document or extracted-image directory, reducing cleanup work on large stages.
- MongoDB: Added two timestamps to each captured DML FlowFile, as epoch milliseconds in UTC: the earliest source commit time of the changes, and the time the connector first read an event in that FlowFile.
- CDC SQL Server: Added the earliest source commit timestamp of the rows each SQL Server CDC DML FlowFile carries.
- Veeva Vault: Fixed an issue where schema evolution tried to drop the `NOT NULL` constraint on primary key columns.

### Connectors 2026.10.15.1

- CDC SQL Server (change tracking) 0.58.0: Changed tables to fail when the SQL Server change tracking retention limit is exceeded, instead of continuing after the required change records are no longer available.
- CDC SQL Server (change tracking) 0.58.0 and CDC SQL Server (change data capture) 0.51.0: The journal table now inherits the destination database collation, so a destination database with a case-insensitive (`en-ci`) default collation replicates case-insensitive source primary keys correctly.
- CDC SQL Server (change data capture) 0.51.0 and MongoDB 0.28.0: Added ingested-record counts and commit-to-capture, capture-to-journal, and commit-to-merge latency metrics for the gen 1 connectors.
- Jira Core 0.10.0: Applied the Merge Interval to audit deletes, snapshot objects, and users, reducing unnecessary Snowflake warehouse wake-ups. Snapshot and user runs no longer remain `IN_PROGRESS` while waiting for the interval.
- SharePoint 0.29.0, SharePoint (no ACL) 0.13.0, SharePoint to Stage (no Cortex) 0.26.0, and SharePoint to Stage (no Cortex, no ACL) 0.9.0: Changed stage cleanup to remove a deleted item’s files by its item-ID prefix instead of scanning the whole stage, reducing cleanup work on large stages. Removed the unused `Use Legacy Removal Pattern` parameter. Drain existing cleanup queues before upgrading.

## October 13, 2026

### Runtime Server 2026.10.13.2

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.10.13.2

- CDC MySQL: With GTID tracking enabled, changes to the source server UUID in the binary log no longer trigger journal rotations.
- Snowpipe Streaming: Added an opt-in Destination metric resolution for reporting rows sent, uncompressed bytes sent, and last ingestion time by destination database, schema, and pipe.
- EvaluateXPath: Added configurable XML entity-size limits to override JVM defaults included since Java 24.
- Protobuf: Fixed schema parsing failures during message-name resolution when Confluent Protobuf schemas contain custom options.

### Connectors 2026.10.13.1

- Oracle Embedded License 0.51.0, Oracle Embedded License Public Sector 0.51.0, Oracle Independent License 0.50.0: Added ingested-record counts and commit-to-capture, capture-to-journal, and commit-to-merge latency metrics. Table-level metrics distinguish the source database, schema, and table.
- Veeva Vault 0.8.0: Fixed CSV parsing failures when field values end with a backslash, which could block initial loads. The connector now uses RFC 4180 CSV parsing and preserves backslashes as literal values.

## October 12, 2026

### Runtime Server 2026.10.12.12

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.10.12.8

- Iceberg: Added binary, fixed, UUID, and geospatial value conversion to `PutIcebergRecord`.
- CDC PostgreSQL: Fixed an issue where replication stopped and logged “checking permissions is not supported” errors every second on Java 24 or later with PostgreSQL JDBC driver 42.7.5 or earlier, after the replication connection failed or went idle. Replication now reconnects automatically.
- CDC PostgreSQL: Reconnected a dropped replication stream before snapshotting newly added tables, instead of failing and leaving those tables stuck.
- CDC PostgreSQL: Fixed snapshot load failures on February 29 of a BC year. BC dates keep their day. BC timestamps become `0001-01-01 00:00:00`, the earliest timestamp Snowflake supports.
- Google Ads: Honored the wait time Google’s API returns when a developer token’s or account’s request quota is exhausted, across scheduling, configuration verification, and ingestion, instead of retrying every few seconds or, on a CRON or long-interval schedule, every run. This prevents repeatedly hitting the rate limit and deepening quota exhaustion.
- CDC Databases: Improved replication efficiency for single- and multi-database connectors by reducing redundant merge operations and clearing queued work already covered by an ongoing merge.

### Connectors 2026.10.12.8

- CDC SQL Server 0.57.0: Added ingested-record counts and commit-to-capture, commit-to-merge, and capture-to-journal latency metrics for the SQL Server change tracking gen 1 connector. Table-level metrics distinguish the source database, schema, and table.

## October 9, 2026

### Runtime Server 2026.10.9.8

- Applied security patches and dependency upgrades.
- Gen 2 Connector configuration: Ensured connector settings automatically updated during an upgrade are saved and retained. This fixes potential upgrade failures seen in previous versions.
- Gen 2 Connector configuration: New properties that have default values are no longer required when configuring gen 2 connectors using SQL and config.json
- Gen 2 Connector configuration: Removed outdated settings that the connector no longer uses when saving its configuration.
- Asset references: Fixed an error that prevented saving connector settings when a referenced resource had not yet been selected.

## October 8, 2026

### Data Plane Service 0.136.1

- Connectors that fail to start, stop, or delete during workflow recovery now report a failed state instead of staying stuck in a transitional state, so they can be acted on again.

### AWS Data Plane Agent 1.69.2

- Fixed an issue that caused deployment upgrades from recent versions to fail.

## October 6, 2026

### Runtime Server 2026.10.6.13

- Applied security patches and dependency upgrades.
- Added support for configuring in-memory FlowFile processing in Process Groups that use the Stateless engine.
- Upgraded the Runtime UI to version 0.92.0:
  - Added confirmation before clearing all component state or a single state entry.
  - Added optional in-memory FlowFile content limits to Edit Process Group for Stateless Process Groups.

### Runtime Extensions 2026.10.6.14

- CDC PostgreSQL: Added remaining source and snapshot work reporting, including the last time the connector was caught up.
- CDC PostgreSQL: Added record throughput and capture, processing, and end-to-end latency metrics for replicated tables in the gen 2 connector.
- CDC MySQL: Added record throughput and capture, processing, and end-to-end latency metrics for replicated tables in the gen 2 connector.
- CDC Oracle: Added XStream capture health checks after attach on a two-minute cadence. If capture isn’t enabled, the processor surfaces an actionable error instead of stalling silently. Insufficient monitoring privileges disable only the health check.
- CDC SQL Server: Added the earliest source commit timestamp per captured DML batch and a configuration-verification permission check.
- CDC PostgreSQL: Added configurable source JDBC connect and read timeouts, defaulting to 10 and 30 seconds respectively. A value of 0 disables either timeout; the read timeout does not apply to the WAL replication connection.
- CDC Databases: Logged retryable I/O errors at `WARN` instead of `ERROR`.
- CDC MySQL: Prevented failed writes or commits from advancing the saved replication position. The connector reconnects and rereads from the last saved position instead of silently skipping changes. Interrupted batches might be delivered more than once, and schema-change storage failures no longer mark the table failed.
- CDC MySQL and PostgreSQL: Kept each table locked until the enrich session commits, preventing out-of-order or duplicated journal entries.
- CDC Databases: Prevented internal DDL housekeeping rows from reaching Snowflake-managed or adaptive merge destinations after source schema changes. Affected tables could enter `FAILED` with Snowflake error 100072.
- CDC SQL Server: Fixed mutable configuration changes on running connectors failing with `UPDATE_FAILED`.

### Connectors 2026.10.6.1

- CDC MySQL 0.59.0:
  - Added latency and throughput metrics to the gen 1 connector flow.
- CDC PostgreSQL 0.67.0:
  - Added connector-level maximum commit-to-merge latency reporting.

## October 5, 2026

### Control Plane Core 0.136.0

- Endpoint management in Gen 2 Deployments now uses deployment-level role-based access control instead of a legacy security integration authorization.
- Gen 2 Deployments can now be terminated even when there are Runtimes in unhealthy states present.
- Forward connector task failure reasons to GS for improved diagnostics.
- Security patches and dependency upgrades.

### Data Plane Service 0.136.0

- Security patches and dependency upgrades.

### Control Plane UI 0.95.0

- Retire connector Terms of Service gating.
- Security patches and dependency upgrades.

### Data Plane UI 0.25.0

- Show endpoint permission check failures and support retry.
- Retire connector Terms of Service gating.
- Security patches and dependency upgrades.

### Runtime Operator 0.82.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.10.1-23

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.52.0

- Improved reliability of Deployment provisioning and upgrades.
- Security patches and dependency upgrades.

### Openflow Token Refresher 1.21.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.69.0

- Reduced overall CPU utilization on the EC2 Agent host.
- Improved reliability of Deployment provisioning and upgrades.
- Security patches and dependency upgrades.

## October 1, 2026

### Runtime Server 2026.10.1.11

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.10.1.13

- SQL Server: Added support for Microsoft Entra access token authentication for Azure SQL Server in DBCP services.
- Protobuf: Added a record writer for Protobuf messages.
- Snowpipe Streaming: Reduced unnecessary framework triggering of PublishSnowpipeStreaming processors when checking channel status.
- Salesforce: Added support for incremental loading of objects that use `EventDate` or `Timestamp` as their timestamp field.
- Snowflake Parameter Provider: Skipped individual native secrets that can’t be read and continued fetching the remaining secrets. Configuration verification now reports how many secrets were listed and how many values were fetched successfully.
- CDC SQL Server: Fixed catalog queries failing with a collation conflict (error 468) when an Azure SQL Database uses a different catalog collation than the database data collation. Change data capture could stop with error 468 while loading a table’s capture-instance schema.

### Connectors 2026.10.1.11

- SQL Server CT 0.55.0:
  - Removed the Private Preview connector events publishing (Table Consolidation, now discontinued) from the SQL Server Change Tracking flow, including the `Connector Events Table FQN` parameter. Change Tracking snapshot and incremental behavior is unchanged.

## September 29, 2026

### Runtime Server 2026.9.29.2

- Security patches and dependency upgrades.
- Monitoring: Restored component status history for connector-managed flows so status history is available through the runtime API and UI.
- Connector assets: Asset upload and download now handle spaces and other special characters consistently in Snowflake stage paths and cloud object URLs.
- Upgraded the Runtime UI to version 0.91.0.

### Runtime Extensions 2026.9.29.11

- Protobuf: Fixed compilation of Confluent Protobuf schemas containing implicit custom options.
- LinkedIn Ads: Split daily historical backfills into smaller windows to avoid LinkedIn’s 15,000-element response cap.
- CDC SQL Server CT: Read retention settings from each source database directly, avoiding failures when catalog metadata visibility prevents instance-wide database-name resolution.
- Snowpipe Streaming: Deprecated `PutSnowpipeStreaming` SSv1. Existing flows continue to run, but new integrations should use `PublishSnowpipeStreaming` SSv2.
- CDC PostgreSQL: Detected dead replication connections and reconnected instead of remaining indefinitely attached to an unusable connection.
- CDC Oracle: Prevented rows from being silently skipped when recoverable connection errors occur during capture, and reconnected cleanly after mid-batch schema lookup failures.
- CDC SQL Server: Preserved replicated tables during transient empty listings caused by maintenance or failover, preventing later object-exists failures.
- CDC SQL Server: Connector verification on Snowflake-hosted runtimes now accepts valid JDBC URLs containing semicolon-delimited SQL Server properties.
- CDC SQL Server CT: When retention has purged the stored bookmark, Ignore mode skips the unsatisfiable change query and retries later instead of waiting for a socket timeout.
- CDC PostgreSQL and MySQL: Migrating from gen 1 to gen 2 now preserves the configured Iceberg table version and warns when a database-default configuration cannot be preserved exactly.
- CDC PostgreSQL and MySQL: Added the single-database connector API used to reset an individual table for replication.
- Snowflake processors: Cache expiration settings for schema creation and table metadata now accept values up to seven days. Defaults are unchanged.

### Connectors 2026.9.29.11

- BigQuery 0.11.0: Prevented incremental replication from deleting journal tables while Snowpipe Streaming still has queued records, avoiding a permanently stalled connector after a merge timeout.
- LinkedIn Ads 0.16.0: Replaced destructive date-range deletion and reinsertion with a merge, so a truncated report cannot remove previously loaded rows absent from the response.
- Box 0.21.0: Populated `DOC_METADATA.CREATED_ON` and `MODIFIED_ON` correctly instead of leaving them null because of timestamp parsing differences.
- Oracle embedded 0.50.0, public-sector 0.50.0, and independent 0.49.0: Added optional commit-journal ingestion containing Oracle CDC commit positions and timestamps.
- Google Drive 0.24.0, 0.6.0, 0.30.0, and 0.7.0: Removed empty role buckets from document user permission arrays, preventing empty identities from being treated as document viewers.

## September 25, 2026

### Control Plane Core 0.134.0

- Fixed an issue creating Gen 2 Runtimes where the user’s privileges were not properly evaluated when determining the available target Deployments.
- Security patches and dependency upgrades.

### Data Plane Service 0.134.0

- Fixed a race condition where deleting a connector with a missing NiFi flow could fail.
- Security patches and dependency upgrades.

### Control Plane UI 0.93.0

- Improved runtime listing layout with better column spacing.
- Security patches and dependency upgrades.

### Data Plane UI 0.24.0

- Disabled endpoint routes now redirect to a clear feature-access error page instead of showing a blank screen.
- Security patches and dependency upgrades.

### Runtime Operator 0.79.0

- Improved TLS security — runtime TLS now uses PEM certificates directly instead of JKS keystores, simplifying certificate management and improving FIPS compliance.
- Security patches and dependency upgrades.

### Ingress Controller 2026.9.23-20

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.50.0

- Improved telemetry collection efficiency with tiered collectors based on node instance type.
- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.67.0

- Reduced overall compute usage by the EC2 agent to avoid unnecessary costs imposed by AWS when compute budget can become exhausted. This included reducing how often agent reconciler runs in the background and improving kubernetes manifest handling.
- Security patches and dependency upgrades.

## September 24, 2026

### Runtime Server 2026.9.24.2

- Applied security patches and dependency upgrades.

### Runtime Extensions 2026.9.24.2

- CDC PostgreSQL: Passed each FlowFile through the merge step immediately so journal-table merge scheduling is controlled by the downstream merge processor instead of being delayed until a later cron invocation.
- CDC Oracle: Added a client-side ROWID chunking strategy for read-only databases and very large bigfile tablespaces where Oracle’s parallel-execute chunking procedure cannot be used.
- Schema evolution: When a removed non-nullable column is renamed, dropped the `NOT NULL` constraint so later inserts and merges don’t fail with `NULL result in a non-nullable column`.
- CDC MySQL and PostgreSQL: Blocked gen 1 to gen 2 migration until Re-snapshot Table Exclusions is blank. Permanently excluded tables must be removed from Included Table Names or Included Table Regex.
- Google Ads: Updated Google Ads API version in GetGoogleAdsReport from v22 to v25.

## September 22, 2026

### Runtime Server 2026.9.22.16

- Security patches and dependency upgrades.
- Added a virtual-thread processor scheduling strategy.
- Gen 2 connectors: Added connector backlog support status reporting.

### Runtime Extensions 2026.9.22.2

- Azure databases: Added an Azure Entra database password provider for connecting to flexible PostgreSQL and MySQL instances by using workload identity federation.
- SharePoint gen 2: Added clear verification errors when the destination database or schema doesn’t exist or isn’t visible to the configured role. Verification now checks required database and schema privileges, and the warehouse dropdown lists warehouses the role can use.
- SharePoint gen 2: Prevented reuse of old batch IDs after reinstalling against an existing destination by waiting for destination setup and batch-counter seeding before ingestion. Leading and trailing spaces in connector configuration fields are ignored.
- CDC PostgreSQL: Closed database connections when replication fails to start or stop.
- CDC databases: Added logging that reports which journal stream series still exist when the expected series is missing. Streams from a different series aren’t consumed.
- CDC SQL Server CT: Prevented changes committed during Change Tracking reads from being skipped permanently.
- CDC Oracle: Added the `metrics.cdc.capture.committed.timestamp.min` FlowFile attribute with the earliest source commit timestamp represented in the output after the corresponding commit is observed.
- CDC databases and Table Consolidation: Kept in-flight merge polls visible during restart recovery to prevent overlapping merges for the same table.
- CDC SQL Server: Added cursor-based capture for sources where Change Tracking or CDC is unavailable. The capture uses a configured watermark column with seekback and an optional recency ceiling, but doesn’t capture hard deletes or updates that don’t advance the watermark.
- SharePoint gen 2: Added browsing for Microsoft Graph sites, libraries, folders, files, and pages, and listing of Snowflake destination databases and schemas from the connector UI.

## September 18, 2026

### AWS Data Plane Agent `1.66.1`

- Fixed an issue that caused deployment upgrade to fail for BYOC deployments 1.60.0 and newer.

## September 17, 2026

### Runtime Server 2026.9.17.2

- Security patches and dependency upgrades.
- Private connectivity: Restored user-context authentication for Guided Wizard requests now that custom-credential Private Link requests are supported.
- Upgraded the Runtime UI to version 0.90.0:
  - Component State: Converted the state listing to a virtual-scroll table with consistent scrolling and column alignment.
  - Component State: Disabled single-entry clearing when only a partial state listing is available, while preserving whole-state clearing.
  - CDC PostgreSQL and MySQL: Replaced the single-line logical-key JSON field with a multi-line JSON editor that validates syntax before verification.
  - Connector configuration: Hid dependency-gated steps from Summary and details when those steps weren’t shown in the wizard.
  - Flow versioning: Added a rebase workflow for updating a versioned flow without discarding local changes.
  - Flow operations: Added a `Stop sources` action that stops new data entering a group while allowing in-flight data to finish.
  - SharePoint: Added explicit drive-level replication selection and persisted selected sites, drives, pages, and folders in the guided wizard.
  - SharePoint: Added expandable previews for included pages and files in replication details.

### Runtime Extensions 2026.9.17.7

- CDC PostgreSQL: Expanded partition trees during publication validation so selecting a published partitioned parent or leaf no longer produces a false “not in publication” error.
- External secrets: Added Google Cloud Secret Manager support to the Snowflake parameter provider.
- CDC SQL Server: Added a gen 2 connector supporting Change Tracking and Change Data Capture.
- Salesforce: Added a guarded recovery watermark for replaying incremental ingestion from an earlier timestamp. Replaying can produce duplicate records; forward timestamps are rejected to prevent skipped data.
- SharePoint: Combined the file and group ingestion schedules into one setting while preserving existing configured cadence. If the previous values differed, the file-ingestion value takes precedence.
- SharePoint: Corrected staged source-file removal after processing and Publish Delete.
- CDC SQL Server: Ensured re-added tables create a fresh journal and stream instead of remaining stalled by stale schema state.
- CDC MySQL: Rejected unsupported tagged GTID transactions with guidance to use binlog-based tracking.

### Connectors 2026.9.17.1

- Google Drive 0.23.0 / 0.5.0 / 0.29.0 / 0.6.0:
  - Prevented files from being permanently skipped after interrupted downstream writes by deferring duplicate-hash persistence and retrying transient Snowflake operations.

## September 16, 2026

### Runtime Server 2026.9.15.2

- Security patches and dependency upgrades.
- Gen 2 connectors: Allowed connectors to stop while components are starting or enabling.
- Auto-scaling: Gave processors a bounded grace period to stop cleanly during node offload before forced termination.
- Gen 2 connectors: Invalidated cached Secrets Manager values when starting a connector, making it easier to refresh values after secret rotation.

### Runtime Extensions 2026.9.15.21

- JMS: Ensured orderly shutdown of active and idle JMS workers during scale-down events.
- CDC MySQL: Added support for re-reading the binary log when GTID position tracking is enabled.
- CDC MySQL: Fell back to binlog position tracking when the replica does not preserve commit order, because GTID checkpoints are unsafe when replicated transactions reach the binary log out of commit order.
- CDC MySQL: Removed the Experimental label from GTID position tracking mode.
- CDC MySQL: Fixed journal generation after a primary changes without a schema change while the connector remains connected to a replica.
- Jira Core: Populated project lead and description, project-version driver, and approver fields that could previously remain empty because required Jira Cloud expansion parameters were omitted. Customers might have seen `LEAD_ID` return `NULL` for every project.
- CDC Databases: Continued collecting remaining DML for a table already selected for merge when the concurrent-merge limit is reached. Schema-change FlowFiles are not held back by that limit.
- CDC SQL Server: In cursor capture mode, table listing no longer performs Change Tracking checks or reports Change Tracking guidance in missing-table warnings.
- Table Consolidation: Added a configurable concurrent-merge limit, defaulting to 125, and reported merge-query and affected-row counters.
- CDC PostgreSQL: Added an opt-in Legacy Compatibility Mode that uppercases destination column names and maps PostgreSQL `timestamptz` columns to `TIMESTAMP_TZ`. Use it when migrating from the legacy PostgreSQL connector, and do not change it after the gen 2 connector starts.
- Snowpipe Streaming: Added Durable Stage Location handling for Elastic Channels.

### Connectors 2026.9.15.1

- Oracle Embedded License Public Sector 0.49.0:
  - Made journal-table creation stateless and serialized it per node to prevent setup from overlapping with Snowpipe Streaming writes.

### Control Plane Core `0.133.0`

- Deployment upgrade is now triggerable from Control Plane for BYOC Deployments
- Connector configuration parameters now refresh automatically when a connector’s version changes, eliminating the need to reload the page to see updated parameter options after an upgrade
- Runtime and connector display names containing special characters (e.g. parentheses, quotes) are now handled correctly
- Fixed a case where creation of multiple Snowflake Deployments at exactly the same time could lead to a failure
- Security patches and dependency upgrades

### Control Plane UI `0.92.0`

- Connector install dialogs now explain why certain runtime versions are filtered out (e.g. incompatible version constraints), giving users actionable context rather than an unexplained empty list
- Schema lookup in connector configuration now uses the query-parameter API, improving reliability and reducing failures on accounts with large schema counts
- Gen 2 connector, runtime, and deployment names are now validated as valid Snowflake identifiers in real time as you type, surfacing naming errors before submission
- Fixed a UI state issue where the “saving” spinner on deployment listings would remain stuck after a mutation completed successfully
- Security patches and dependency upgrades

### Data Plane Service `0.133.0`

- Diagnostic bundles now recover and include a Runtime’s flow file even when a Runtime’s pods are unhealthy
- Security patches and dependency upgrades

### Data Plane UI `0.23.0`

- Security patches and dependency upgrades

### Runtime Operator `0.77.0`

- Security patches and dependency upgrades

### Ingress Controller `2026.9.9-18`

- Security patches and dependency upgrades

### Openflow Token Refresher `1.20.0`

- Security patches and dependency upgrades

### AWS Data Plane Agent `1.66.0`

- Security patches and dependency upgrades

### SPCS Data Plane Agent `1.49.0`

- Security patches and dependency upgrades

## September 11, 2026

### SPCS Data Plane Agent 1.47.2

- Fixed issue with Openflow using DCP for a subset of customers who experienced errors with workload identity and egress for newly created runtimes.
- Security patches and dependency upgrades.

## September 10, 2026

### Runtime Server 2026.9.10.2

- Security patches and dependency upgrades.
- Gen 2 connectors: Included property defaults during connector configuration verification.
- Fixed automatic reloading of symlinked security stores, specifically in Kubernetes-based deployments when certificates are rotated.
- Upgraded the Runtime UI to version 0.89.0.

### Runtime Extensions 2026.9.10.9

- Iceberg: Improved PutIcebergRecord processor support for complex types and timestamps.
- SharePoint: Introduced the SharePoint gen 2 connector in Private Preview.
- Oracle CDC: Prevented spurious errors when a recoverable Oracle connection reset occurs while adjusting the billing counter, processing new tables, or validating a license. The connector now reconnects on the next trigger.
- MongoDB: Limited snapshot output FlowFiles to a configurable target size, reducing repeated Snowpipe Streaming failures when collections contain large documents.
- Snowflake Parameter Provider: Continued loading accessible AWS Secrets Manager and Azure Key Vault secrets when the runtime role cannot access other secrets in the same integration. Verification now reports listed and fetched secret counts and fails when no parameters are retrievable.
- CDC SQL Server: Added support for `DBCPConnectionPoolLookup` with one connection pool per database for Azure SQL Database singleton replication and validated change tracking retention for databases that begin replicating later.

### Connectors 2026.9.10.1

- Oracle Embedded License 0.49.0:
  - Added a clone, truncate, and archive re-snapshot workflow that creates a unique snapshot table before replacing the destination table.
- Oracle Embedded License Public Sector 0.48.0:
  - Added a clone, truncate, and archive re-snapshot workflow that creates a unique snapshot table before replacing the destination table.
- Oracle Independent License 0.48.0:
  - Added a clone, truncate, and archive re-snapshot workflow that creates a unique snapshot table before replacing the destination table.
- Table Consolidation 0.8.0:
  - Added support for configurable row lineage columns and clustering, and created destination streams next to their destination tables.

## September 8, 2026

### AWS Data Plane Agent 1.64.1

- Added support for AWS Tags with colon-space (“: “) values
- Fixed intermittent timeouts of the cluster telemetry Helm release by raising its timeout from the 5-minute default to 7 minutes.
- Added Helm release cleanup logic to the cluster bootstrap step to prevent failures from attempting to reuse a release name that was still in use.

### Runtime Server 2026.9.8.2

- Security patches and dependency upgrades.

### Runtime Extensions 2026.9.8.2

- Databases: Added a Database Password Provider for Google Cloud SQL IAM database authentication. This allows the use of GCP IAM authentication in the CDC PostgreSQL connector when connecting to Google Cloud SQL for PostgreSQL instances.
- Jira Core: Prevented a custom field named `Updated` from interfering with incremental issue updates.
- Table Consolidation: Used the destination stream identity supplied by the flow, allowing destination change streams to reside next to their destination tables.
- CDC Databases, MongoDB, and Snowflake: Logged automatically retried connectivity and infrastructure issues as warnings instead of errors.
- CDC MySQL: Removed the false-positive warning `Ignoring a commit position with no server UUID` during connector startup.
- Table Consolidation: After a restart, looked up each destination table’s primary key once from Snowflake instead of persisting primary keys in processor state.
- Table Consolidation: Added optional custom row lineage columns sourced from a Snowflake configuration table. When the property is empty or no rows match, the existing `ROW_LINEAGE` behavior remains unchanged.

### Connectors 2026.9.8.1

- CDC SQL Server CT 0.54.0:
  - Restored the configured destination database after provisioning connector-events objects for Table Consolidation so subsequent snapshot objects are created in the correct database and replication does not stall.
- BigQuery 0.10.0:
  - Preserved microsecond precision for BigQuery `TIMESTAMP` values instead of truncating them to milliseconds.

## September 7, 2026

### Runtime Server 2026.9.5.13

- Security patches and dependency upgrades.
- Allowed existing flows containing legacy and/or invalid parameter names to load.

### Runtime Extensions 2026.9.5.13

- CDC MySQL: Fixed GTID restart tracking so stopping `CaptureChangeMySQL` cannot permanently skip transactions that were queued but not yet processed.
- Snowpipe Streaming: Logged DNS resolution failures from `PublishSnowpipeStreaming` at the error level.
- CDC Oracle: Added a warning and incremented the `Unsupported LOB Events Ignored` counter for unsupported partial LOB operations, including the source table and replication keys so operators can identify affected rows. Partial LOB operations continued to be unsupported.

### Connectors 2026.9.5.12

- Oracle Embedded License 0.48.0:
  - Configured the Oracle connection pool to present the client certificate from the configured wallet, enabling mutual TLS for snapshot and schema operations.
- Oracle Embedded License Public Sector 0.47.0:
  - Configured the Oracle connection pool to present the client certificate from the configured wallet, enabling mutual TLS for snapshot and schema operations.
- Oracle Independent License 0.47.0:
  - Configured the Oracle connection pool to present the client certificate from the configured wallet, enabling mutual TLS for snapshot and schema operations.
- CDC PostgreSQL 0.66.0:
  - Separated changes committed while a snapshot is running into a snapshot change log and compacted them by primary key before merging, preventing duplicate destination rows and preserving values needed for TOAST updates.
- Table Consolidation 0.7.0:
  - Gated merge events until provisioning DDL commits so a merge cannot run before its destination stream exists.
  - Ran Consolidate Table Data with four concurrent tasks so independent consolidated tables can merge in parallel.

## September 4, 2026

### Control Plane Core 0.131.0

- Removed the Public Preview label from the Jira Cloud (Core) connector in the connector catalog, following its move to general availability.
- Gen2 CDC MySQL and PostgreSQL: These connectors now require Runtime Extensions 2026.8.25.11 or later.
- Fixed a rare issue affecting Openflow when a Snowflake account was dropped and then recreated with the same name.
- Improved control plane responsiveness when listing runtimes, particularly on accounts with many runtimes.
- Security patches and dependency upgrades.

### Data Plane Service 0.131.0

- Increased timeouts for long-running runtime operations, improving success rates on larger runtimes.
- Security patches and dependency upgrades.

### Control Plane UI 0.90.0

- Added a Connector library tab to the connector catalog.
- SharePoint: Added file type filters to the connector setup wizard.
- Security patches and dependency upgrades.

### Data Plane UI 0.22.0

- SharePoint: Added file type filters to the connector setup wizard.
- Updated Connector library tab naming.
- Security patches and dependency upgrades.

### Runtime Operator 0.76.0

- Improved runtime startup times by copying connector extensions in parallel.
- Security patches and dependency upgrades.

### Ingress Controller 2026.9.3-0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.47.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.63.1

- Fixed deployment agent out-of-memory failures during large infrastructure operations. These failures could interrupt deployment creation or deletion and leave deployment state inconsistent.
- Deployment deletion is now cleaner, faster, and more reliable, addressing several conditions that could block or complicate teardown.
- Security patches and dependency upgrades.

## September 3, 2026

### Runtime Server 2026.9.3.2

- Security patches and dependency upgrades.

### Runtime Extensions 2026.9.3.12

- CDC SQL Server: The connector no longer stops discovering tables across the source instance when one CDC-enabled database cannot be read. The unreadable database is reported as unavailable and skipped while discovery continues for the others.
- CDC Oracle: Adds mutual TLS support for thin JDBC connections by presenting the client certificate from the configured Oracle wallet.
- CDC Oracle: The CaptureChangeOracle processor can keep table schemas in memory when `OPENFLOW_ORACLE_CDC_CONNECTOR_STATE_STORAGE` is set to `IN_MEMORY`. Existing deployments retain the default NiFi-state behavior.
- Gen 2 CDC MySQL and PostgreSQL: Changes the default merge schedule to once every minute, matching the existing gen 1 connector behavior.

### Connectors 2026.9.3.1

- Jira Core 0.9.0:
  - Orders duplicate Jira issue updates by the `UPDATED` timestamp so the replicated issue table retains the newest values instead of an arbitrary stale version.
- Oracle Embedded License 0.47.0:
  - Wires the `Concurrent Snapshot Queries` parameter to row-ID snapshot fetching so customers can control snapshot concurrency without editing the flow.
- Oracle Embedded License Public Sector 0.46.0:
  - Wires the `Concurrent Snapshot Queries` parameter to row-ID snapshot fetching so customers can control snapshot concurrency without editing the flow.
- Oracle Independent License 0.46.0:
  - Wires the `Concurrent Snapshot Queries` parameter to row-ID snapshot fetching so customers can control snapshot concurrency without editing the flow.
- SQL Server CDC 0.50.0:
  - Adds clone, truncate, and archive re-snapshot handling when the destination table already exists.
- SQL Server CT 0.53.0:
  - Adds clone, truncate, and archive re-snapshot handling when the destination table already exists.

## September 1, 2026

### Runtime Server 2026.9.1.2

- Security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.88.0.
  - Gen2 Database CDC: Preserves column-filter configurations that the wizard cannot model by providing a validated raw JSON editor instead of silently dropping or reformatting them.
  - Gen2 Database CDC migration: Re-evaluates destination authentication visibility after migration and waits for the result before allowing the wizard to advance.
- Gen2 connector configuration: Distinguishes missing connector configuration and asset files from transient Snowflake stage failures, and retries transient stage operations instead of silently returning an empty configuration.
- GCP deployments: Enables internal connector stage uploads and downloads through bucket-scoped GCS endpoints, avoiding connector `START_FAILED` errors caused by inaccessible public GCS endpoints.
- Fixed clustered Parameter Context updates when adding provider-backed inheritance.

### Runtime Extensions 2026.9.1.15

- CDC MySQL: Fixed automatic migration from binlog-file position tracking to GTID tracking when the source has purged older binary logs. If purged history cannot be verified safely, migration is deferred and replication continues using binlog positions.
- Gen2 CDC MySQL and PostgreSQL: Connectors now add Snowflake primary key metadata when creating destination tables for source tables with primary keys, except when user-defined logical keys are used.
- Gen2 CDC MySQL and PostgreSQL: Connectors now start correctly on runtimes with a custom NAR installed. Previously, a newly created connector could have an empty flow that could not start.
- CDC Databases: Merge scheduling no longer starts an additional small merge for data queued after the scheduled merge boundary, reducing unexpected warehouse activity and credit consumption.
- Gen2 CDC MySQL and PostgreSQL: After migrating a connector that uses `KEY_PAIR` authentication to a managed-token runtime, `KEY_PAIR` remains selectable so the private key can be re-entered. Switching to `SNOWFLAKE_MANAGED` hides the `KEY_PAIR`-only fields on the next configuration fetch.
- CDC SQL Server: Publishes each table’s committed capture position independently and only after the corresponding NiFi session commits. State publication retries without advancing capture, preventing stale durable positions and missed changes when local-state persistence is delayed or temporarily unavailable.

### Connectors 2026.9.1.1

- Jira Core 0.8.0:
  - Consolidates duplicated per-endpoint ingestion paths into shared run-scoped processing, reducing flow complexity while isolating concurrent ingestion runs.
  - Advances the audit-deletes checkpoint from the latest deletion timestamp fetched instead of the current time, preventing deletion events from being skipped.
- Table Consolidation 0.4.0:
  - Groups consolidated SQL Server tables by resolved source schema and table so equivalent tables from multiple source databases land in one consolidated table with source lineage.
  - Reconciles consolidated table schemas additively when source tables differ, adding missing columns without dropping existing columns so rows from every source can be merged safely.
- Google Drive No Cortex/DWD 0.22.0, No Cortex/No DWD 0.4.0, Cortex/DWD 0.28.0, Cortex/No DWD 0.5.0:
  - Preserves connector ID sequences across runtime restarts, preventing sequence resets and resulting ID conflicts.

## August 28, 2026

### Runtime Operator 0.75.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.8.25-18

- Security patches and dependency upgrades.

### Control Plane Core 0.130.0

- Diagnostic bundle generation is now more reliable — transient failures are automatically retried rather than requiring manual intervention.
- Security patches and dependency upgrades.

### Data Plane Service 0.130.0

- Fixed an issue where connectors were incorrectly shown as idle when activity data was temporarily unavailable.
- Security patches and dependency upgrades.

### Control Plane UI 0.89.0

- Security patches and dependency upgrades.

### Data Plane UI 0.21.0

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.19.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.62.0

- Improved deployment reliability across several common failure scenarios, including slow IAM propagation, certificate drift after upgrades, and Terraform state inconsistencies with custom ingress rules.
- Deployments now automatically recover from membership ring issues that could previously cause stuck or degraded runtime states.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.46.0

- Security patches and dependency upgrades.

## August 25, 2026

### Runtime Server 2026.8.24.20

- Security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.87.0.
  - Database CDC: Shows the backend-provided failure reason for failed tables in the Reload tables dialog.
  - Connector migration: Gates the Gen1-to-Gen2 Migrate wizard step with the migration runtime setting.
  - Connector migration: Keeps migration discoverable and shows unmet prerequisites when migration is blocked.
  - Connector wizard: Displays stored false values correctly in Boolean toggles and immediately refreshes dependent steps and properties.
  - Connector installation: Adds an in-context prompt that users can copy into CoCo when installing a Gen2 connector.
  - Connector migration: Clarifies why a flow cannot be migrated and simplifies post-migration success feedback.
  - Preserves unsaved Parameter Context changes when navigating to an inherited Parameter Context.
- Connector migration: Records the source Gen1 process group when migration completes, enabling connector-scoped alerts to be migrated to the Gen2 connector.
- Runtime storage and recovery: Caps local-state write-ahead journals at 1 GB to limit disk growth and improve recovery under sustained updates.
- Applies auto-termination changes when a versioned-flow update disconnects a previously connected relationship.
- Validates versioned Parameter names and allows invalid Parameters to be removed.
- Corrects partition-rebalancing lifecycle handling.
- Reloads parameter-driven Connector method classpaths when parameters change.

### Runtime Extensions 2026.8.25.11

- Kafka: Adds FlowFile grouping strategy support to Kafka consumption.
- Table Consolidation: Backfills a table’s existing rows as soon as consolidation is enabled when that table has already reached incremental replication, instead of requiring a subsequent merge.
- CDC PostgreSQL: Fixes CTID snapshots for rows updated during the snapshot. Earlier versions could produce rows with duplicate primary keys under specific PostgreSQL storage conditions.
- CDC Databases: Preserves the earliest commit timestamp during journal compaction so end-to-end replication latency remains accurate.
- CDC PostgreSQL Gen2: Adds a Logical key configuration wizard step for declaring key columns on tables without a primary key or overriding the default key. Configured logical keys cause CDC updates to use MERGE instead of INSERT, preventing duplicate rows.
- MongoDB: Adds opt-in replication of change events larger than 16 MiB on MongoDB 6.0.9 and later. Amazon DocumentDB does not support this mode.
- CDC MySQL Gen2: Adds a Table key configuration wizard step for declaring key columns on tables without a primary key or overriding the default key. Configured logical keys cause CDC updates to use MERGE instead of INSERT, preventing duplicate rows.
- CDC PostgreSQL: Replicates incremental changes for tables and columns with non-ASCII names. Previously, the snapshot succeeded but subsequent inserts, updates, and deletes were silently omitted.
- Snowpipe Streaming: Removes the deprecated `PutSnowpipeStreaming2` processor in favor of `PublishSnowpipeStreaming`.
- CDC PostgreSQL: Prevents connector validation from hanging on the table schema step by removing publication-table validation from that flow-building path.
- CDC MySQL and CDC PostgreSQL: Resolves Execute As Role in every flow-building path, allowing connectors to start correctly after exiting troubleshooting mode.
- Table Consolidation: Groups consolidated rows by source schema and table, allowing the same logical table across tenant databases to be consolidated together while keeping different source schemas separate. This applies to the preview Table Consolidation feature.
- CDC MySQL: Adds an Error Handling Strategy for rows rejected by Snowflake. The default records rejected rows and continues valid-row replication; `Fail Table` stops that table on the first rejected row.
- CDC SQL Server: Retries table listing when SQL Server reports a transient deadlock instead of routing immediately to failure, preventing replication from stalling when connectors enumerate the same source databases concurrently.
- BigQuery: Preserves microsecond precision for TIMESTAMP values ingested by `FetchBigQueryStream` with a Record Writer instead of truncating them to milliseconds.
- CDC PostgreSQL: `SplitPostgreSQLTable` no longer reports an error when it starts against an older PostgreSQL database. If a table is actually split against an unsupported source, that FlowFile is routed to `invalid`. The processor requires PostgreSQL 13 or higher.
- Salesforce Bulk API: Uses a soft target of 500,000 records and subdivides dense query windows before job submission. Subdivision stops at a minimum 24-hour window, so the target is not a hard limit.
- Snowpipe Streaming: Processes a large change-data FlowFile separately when adding it to an existing batch would exceed the configured batch target.

### Connectors 2026.8.25.1

- CDC MySQL 0.58.0: Removes a duplicated failure processor, adjusts queue backpressure, and adds destination primary-key metadata for source tables with real primary keys.
- Oracle Embedded License 0.46.0: Uses `CountTableRows` during snapshot planning and adds destination primary-key metadata for source tables with real primary keys.
- Oracle Embedded License Public Sector 0.45.0: Uses `CountTableRows` during snapshot planning and adds destination primary-key metadata for source tables with real primary keys.
- Oracle Independent License 0.45.0: Uses `CountTableRows` during snapshot planning and adds destination primary-key metadata for source tables with real primary keys.
- CDC PostgreSQL 0.64.0: Uses `CountTableRows` for CTID snapshot planning and adds destination primary-key metadata for source tables with real primary keys.
- CDC SQL Server CDC 0.49.0: Adds destination primary-key metadata for source tables with real primary keys.
- CDC SQL Server CT 0.51.0: Backfills tables that were already in incremental replication when Table Consolidation is enabled.
- Table Consolidation 0.2.0: Backfills tables that were already in incremental replication when consolidation is enabled.

## August 20, 2026

### Control Plane Core 0.129.0

- Security patches and dependency upgrades.
- Tightened permissions on runtime diagnostic bundle download: OWNERSHIP privilege is now required.
- DB CDC connectors can now be deployed on small runtimes with Snowpipe Streaming v2 enabled.
- Fixed a rare issue where a Runtime restart could show success before all pods were healthy.

### Data Plane Service 0.129.0

- Security patches and dependency upgrades.
- Fixed a rare issue where a Runtime restart could show success before all pods were healthy.

### Control Plane UI 0.88.0

- Security patches and dependency upgrades.
- Fixed keyboard usability for searchable select controls with grouped options.

### Runtime Operator 0.74.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.8.18-17

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.45.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.61.0

- Security patches and dependency upgrades.
- Added support for upgrading deployments from the Openflow UI.
- Fixed an intermittent deployment creation failure caused by IAM role availability
  delays due to eventual consistency.
- Fixed a rare deployment deletion failure that occurred when Custom Resource
  Definitions (CRDs) were absent at destroy time.

## August 18, 2026

### Runtime Server 2026.8.18.9

- Security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.86.0.
  - Prompted users to save or discard unsaved edits before navigating to an inherited Parameter Context, preventing silent loss of configuration changes.

### Runtime Extensions 2026.8.18.9

- Databases: Added a `CountTableRows` processor that counts rows in a SQL table and stores the result in a configured FlowFile attribute.
- Salesforce: Selected the latest staged snapshot for each Salesforce record during deduplication, preventing stale values from being merged when staging contains multiple snapshots.
- CDC SQL Server: Fixed a rare data-loss window where a captured batch could be silently skipped if the destination commit failed after the batch was read.
- Snowflake: Added an opt-in stream-existence cache to `UpdateSnowflakeStream`, avoiding a redundant DDL statement per FlowFile when using `Create Stream If Not Exists`.

### Connectors 2026.8.18.1

- MongoDB 0.27.0: Used a 60-second Snowpipe Streaming offset-tracking timeout to reduce transient polling failures while data continues flowing.
- CDC MySQL 0.57.0: Used a 60-second Snowpipe Streaming offset-tracking timeout to reduce transient polling failures while data continues flowing.
- Oracle Embedded License 0.45.0: Increased the default snapshot fetch size from 100 to 5,000 rows and used a 60-second offset-tracking timeout.
- Oracle Embedded License Public Sector 0.44.0: Increased the default snapshot fetch size from 100 to 5,000 rows and used a 60-second offset-tracking timeout.
- Oracle Independent License 0.44.0: Increased the default snapshot fetch size from 100 to 5,000 rows and used a 60-second offset-tracking timeout.
- CDC PostgreSQL 0.62.0: Used a 60-second Snowpipe Streaming offset-tracking timeout to reduce transient polling failures while data continues flowing.
- CDC SQL Server 0.48.0: Used a 60-second Snowpipe Streaming offset-tracking timeout to reduce transient polling failures while data continues flowing.
- SQL Server CT 0.49.0: Added optional connector-event publishing for table consolidation and used a 60-second offset-tracking timeout.
- Table Consolidation 0.1.0: Added a flow that consumes connector events and merges snapshot and CDC rows into consolidated destination tables.

## August 13, 2026

### Runtime Extensions 2026.8.17.9

- Oracle CDC: Restored merge performance for tables with user-defined logical keys by reverting to plain equality for key comparison, fixing a full-target-table-scan regression.
- Salesforce: Failed Bulk jobs now included Salesforce’s failure reason in the processor bulletin, making job failures diagnosable without inspecting Salesforce separately.
- CDC PostgreSQL: Added an Error Handling Strategy for rows Snowflake rejects during ingestion. The default `Log Errors and Continue` strategy records rejected rows in the table’s error table while valid rows continue replicating; `Fail Table` stops replication for that table on the first rejected row.
- CDC MySQL and PostgreSQL: Used a 60-second Snowpipe Streaming offset-tracking timeout to reduce transient, self-healing `Polling Failed after 30000 ms` errors while data continues flowing.

### Runtime Server 2026.8.13.16

- Security patches and dependency upgrades.

### Runtime Extensions 2026.8.13.17

- Openflow connectors: Fixed Gen 2 connector configuration for quoted connector names so `DESCRIBE CONNECTOR` no longer adds a second pair of quotes and reports the connector as missing or unauthorized.
- CDC Iceberg: Created integer columns as `LONG` so source integer widening does not require an unsupported Iceberg type change and 64-bit values are represented safely.
- CDC Gen 2 connectors: Connector configuration verification now reports the actual Snowflake error when an External Access Integration cannot be evaluated, instead of incorrectly reporting that no egress Network Rule allows access to the source endpoint.
- CDC MySQL: `CaptureChangeMySQL` can now be switched from Binlog Position to GTID position tracking without losing or replaying events. The connector completes the switch automatically at the next binlog rotation; no manual state cleanup or re-snapshot is required.
- CDC SQL Server: Fixed a rare data-loss window where a Change Tracking batch could be silently skipped if the destination commit failed after the batch was read.
- CDC SQL Server: Snapshot loads of tables with very large rows no longer risk filling runtime disk. Batches stop at a bounded data volume and subsequent batches resume from the exact remaining rows without configuration changes.
- CDC SQL Server: Drains large single-version Change Tracking batches with `Max Batch Size = -1` using one bounded query without an unnecessary sort, reducing `tempdb` pressure during bulk updates.
- CDC PostgreSQL: Fixed replication of large hour-based `INTERVAL` values so Snowflake receives correct ISO-8601 duration strings instead of corrupted negative values.
- Jira: Jira connector record fingerprints now use SHA-256 instead of MD5. Existing records may receive a one-time update after upgrading.

### Connectors 2026.8.13.7

- Veeva Vault 0.7.0: Clarified Direct Data audit-log and ingestion-mode parameter descriptions.
- Salesforce 1.14.0: Removed downstream back pressure after batched Snowpipe Streaming publishing to prevent the Salesforce connector from deadlocking when Snowpipe Streaming errors occur.

## August 11, 2026

### Runtime Server 2026.8.11.2

- Security patches and dependency upgrades.
- Moved from Java 21 to Java 25.
- Upgraded the Runtime UI to version 0.85.0.

### Runtime Extensions 2026.8.11.10

- CDC SQL Server: Added `Max Batch Size = -1` to disable Change Tracking pagination, reducing repeated `CHANGETABLE` evaluation for large backlogs. Enabling `Use Snapshot Isolation` is recommended when using this mode.
- CDC SQL Server: Prevented brief source outages during Azure SQL Managed Instance maintenance or similar failover windows from removing all tables from replication; empty database discovery now retries.
- CDC Oracle: Added multi-PDB replication for users granted `SET CONTAINER`, while preserving existing single-PDB behavior otherwise.
- Salesforce: Formula views now return typed NULL values for formulas referencing unreplicated relationship lookup fields instead of failing view creation.
- CDC SQL Server: Fixed a concurrency race that could cause Change Tracking to silently skip changes for idle tables.

### Connectors 2026.8.11.1

- Dataverse 0.32.0: Added an `Include Formatted Values` parameter so ingestion can include display-friendly formatted values while preserving the original raw values.
- Dataverse 0.32.0: Fixed incorrect `_SNOWFLAKE_ID` values by copying the resolved primary-key value instead of the primary-key field name.
- Salesforce 1.13.0: Special objects now use `queryAll` to ingest archived Task and Event records and soft-deleted records. Existing objects require a connector state reset and full reload to retrieve historical records.
- Salesforce 1.13.0: Retained failed Bulk API query jobs so they remain available for troubleshooting.

## August 6, 2026

### Runtime Server 2026.8.6.2

- Security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.84.0.
  - Flow Designer: Fixed the load-balance icon rendering outside the connection label box when a connection is actively load-balancing.
  - Flow Designer: Fixed validation-error and comment tooltips closing before the cursor reaches them on the Controller Services, Reporting Tasks, Parameter Providers, and Connectors listings, so users can move onto the tooltip and scroll the full text.

### Runtime Extensions 2026.8.6.2

- Added external assertion (`client_assertion_type` and `client_assertion`) support to `JWTBearerOAuth2AccessTokenProvider` for OAuth2 JWT bearer flows. This unblocks scenarios where Snowflake Workload Identity Federation is used in Openflow to authenticate against services running in AWS while identities are managed in Microsoft Entra.
- Snowflake Connection Service: No longer returns `COPY INTO` result metadata by default. Configure the dynamic property `enableCopyResultSet=true` to opt in to `COPY INTO` result metadata.
- Salesforce: `QuerySFDCObject` can now use Salesforce `queryAll` to retrieve archived Task and Event records and soft-deleted records. Direct processor usage is supported in this release; standard connector-flow wiring ships separately.
- CDC PostgreSQL: Emits a WARN bulletin after creating a replication slot on PostgreSQL 17+ if `synchronized_standby_slots` is not configured on the primary while standbys are connected, or if the created slot unexpectedly lacks `failover=true`. Standalone deployments do not trigger the warning.
- CDC Oracle: Added support for Oracle multi-PDB table listing on AWS RDS Multi-Tenant by routing `MultiDatabaseListTableNames` across multiple Oracle Pluggable Databases when `MultiPdbOracleConnectionPool` from the separately installed Oracle via DMS NAR is configured.
- Oracle via DMS: Introduced a standalone installable `runtime-oracle-dms-processors-nar` with `ProcessChangeFromOracleDMS` and `MultiPdbOracleConnectionPool` for Oracle-to-DMS-to-MSK-to-Openflow pipelines. This NAR requires separate installation and is not shipped in the standard runtime image.
- CDC MySQL: Reads source `TIMESTAMP` values as `LocalDateTime` instead of through the server-timezone-dependent JDBC timestamp path, preventing shifted values in Snowflake snapshots from non-UTC MySQL servers.
- CDC SQL Server: Preserves the original per-row time zone offset of `datetimeoffset` columns when writing to Snowflake `TIMESTAMP_TZ`, instead of converting them to UTC. Values replicated before this change remain in UTC; re-snapshot the table to correct historical rows.
- Dataverse: Microsoft Dataverse table ingestion can now optionally include display-friendly formatted values for choice, status, lookup, currency, and date fields in the `_DATAVERSE_FORMATTED_VALUES` object while preserving the original raw values.
- CDC SQL Server: Logs a repeated WARN with manual remediation SQL when capture-instance rotation is blocked by a missing or non-executable `sf_openflow_cdc_enable_table` or `sf_openflow_cdc_disable_table` wrapper procedure, instead of failing the incremental run.

### Connectors 2026.8.6.1

- CDC MySQL 0.56.0: Set `connectionTimeZone=UTC` and `forceConnectionTimeZoneToSession=true` as JDBC dynamic properties in the connector flow so snapshot timestamps are normalized to UTC regardless of the MySQL server configuration.
- Workday 0.15.0: Fixed intermittent column and data misalignment in Workday RaaS ingestion caused by the API returning fields in non-deterministic order. The `INSERT` now uses column-name matching (`UNION ALL BY NAME`) instead of positional `SELECT *`, preventing data from landing in the wrong columns.

## August 4, 2026

### Runtime Server 2026.8.4.2

- Security patches and dependency upgrades.

### Runtime Extensions 2026.8.4.8

- CDC SQL Server: Fixed a rare data-loss condition where, under concurrent writes and multi-threaded processing, some committed change rows could be skipped. Change reads are now bounded by the committed log watermark so every committed change is captured.
- CDC SQL Server: Fixed an issue where data committed shortly before a schema change could be silently dropped when the connector rotated to a new capture instance.
- CDC SQL Server: Fixed O(n^2) change-table drain performance by making keyset pagination seekable. Users with large or busy tables may have seen steadily increasing end-to-end CDC lag as the change table grew.
- CDC SQL Server: Fixed an issue where lifting a column exclusion filter did not restore the column in downstream replication without restarting the processor.
- CDC SQL Server: Fixed an issue where re-adding a table after schema changes while it was excluded from replication could fail with a data continuity gap.
- CDC SQL Server: The connector now emits an actionable WARN bulletin with manual CDC guidance when automatic capture-instance rotation fails.
- CDC Oracle: Tables replicated with a user-defined logical key whose key columns contain NULLs now merge correctly — updates and deletes match NULL-valued keys instead of missing them.
- CDC Oracle: Tables replicated with a user-defined logical key whose key columns contain NULLs no longer force those columns to NOT NULL in the destination, allowing such rows to load.
- Snowflake: Connectors using the placeholders\_snowflake\_managed merge strategy now use a single-pass journal read for tables with 10 or fewer changed columns, reducing merge compilation time and eliminating a class of internal query errors.
- CDC PostgreSQL: The connector now emits a WARN bulletin when a replication slot is created against a PostgreSQL 17+ standby, indicating that the slot was created without the failover flag and will need to be recreated if the primary fails over.
- CDC Databases: Removed a noisy WARN bulletin that CDC Merge processors could emit when a parameter has not yet been rolled out to a deployment.
- Amazon Ads: The connector now honors Amazon’s rate-limit (HTTP 429) responses. Report status checks that are rate-limited are retried instead of failing, preventing in-progress reports from being abandoned during transient rate limiting.
- MongoDB: Added StandardDocumentDB Service with initial support for connecting to Amazon DocumentDB using an Access Key.

### Connectors 2026.8.4.1

- Salesforce: Removed backpressure before WaitForBulkJobs processor. Backpressure may have caused issues in the gate releasing mechanism that is in place for cost optimization of the warehouse usage when running the merge queries.
- Jira: Standard merge path now takes the \_SNOWFLAKE\_HASH column into account, preventing unnecessary updates when only hash differs.
- Salesforce: Added parameter to enable detailed per-object record operation metrics (created, updated, deleted) for the merge query.

## August 11, 2026

### Control Plane Core 0.128.0

- Security patches and dependency upgrades.

### Data Plane Service 0.128.0

- Security patches and dependency upgrades.

### Control Plane UI 0.87.0

- Security patches and dependency upgrades.

### Data Plane UI 0.20.0

- Security patches and dependency upgrades.

### Runtime Operator 0.73.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.8.10-2

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.44.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.60.0

- A requested Deployment upgrade now triggers as soon as possible instead of
  waiting up to 10 minutes.
- Fixed issues that occasionally cause Deployment upgrades and teardowns to fail.
- Security patches and dependency upgrades.

## August 3, 2026

### Control Plane Core 0.127.0

- Security patches and dependency upgrades.

### Data Plane Service 0.127.0

- Fixed an issue causing false Upgrade Failed results when resizing a multi-node Runtime.
- Security patches and dependency upgrades.

### Control Plane UI 0.86.0

- Fixed textareas sometimes displaying as a single line.
- Security patches and dependency upgrades.

### Runtime Operator 0.72.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.7.29.14

- Security patches and dependency upgrades.

### Ingress Controller 2026.7.29-14

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.18.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.43.0

- Improved diagnostic bundle to include runtime certificate and truststore metadata.
- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.59.0

- Fixed a permission issue that caused upgrade failures for deployments using a custom Ingress.
- Improved security group configuration for BYOC Custom Ingress.
- Improved diagnostic bundle to include runtime certificate and truststore metadata.
- Added support for optional recursive DNS nameservers in cert-manager configurations.
- Security patches and dependency upgrades.

## July 30, 2026

### Runtime Server 2026.7.30.2

- Security patches and dependency upgrades.
- Applied `autoResumeState` when scheduling Controller Services so recovery mode can enable controller services.

### Runtime Extensions 2026.7.30.2

- Snowflake: Exposed COPY INTO result metadata through an opt-in connection property and allowed ExecuteSQLStatement to write query result sets as FlowFile content.
- Jira: Added ingestion-completion marker FlowFiles on the `last.page` relationship so Jira connector flows can reliably detect successful completion, including empty result sets.

### Connectors 2026.7.30.1

- Amazon Ads: Fixed incremental ingestion so overlapping report windows delete prior rows before inserting refreshed data, preventing duplicate rows from accumulating.

## July 29, 2026

### Runtime Extensions 2026.7.29.18

- CDC Databases: Added a Max-by aggregate merge strategy for tables without primary-key changes, reducing Snowflake merge compilation time on wide tables by using MAX\_BY aggregation instead of per-column window functions.
- CDC Databases: Fixed runtime restart delays where Table State Services could delay controller-service enablement, causing connector flow synchronization failures after upgrades or restarts.
- CDC PostgreSQL: Accounted for PostgreSQL TOAST data when splitting snapshot reads into CTID chunks, preventing oversized chunks from running for minutes on wide tables with large text or binary columns.

## July 28, 2026

### Runtime Server 2026.7.28.2

- Security patches and dependency upgrades.
- Upgraded the Runtime UI to version 0.83.0.
- Handled migration-created Controller Services as environmental changes in Versioned Flows.

### Runtime Extensions 2026.7.28.12

- CDC SQL Server (CDC): Uses the committed database watermark for idle checkpoints to prevent potential data loss when no changes are flowing.
- CDC Oracle: Allows schema-fetch connection errors to recover gracefully instead of stalling the connector indefinitely.
- Jira Cloud: Skips boards that Jira’s API cannot serve (HTTP 422) instead of failing the entire sync.
- Salesforce: Translates the string + operator as SQL concatenation and resolves cross-object formula operand types from the destination schema.
- CDC Databases: Adaptive insert-only fast path that bypasses MERGE and uses direct INSERT when a batch contains only inserts, improving throughput.
- CDC SQL Server: Exposes replication.key.source property so Change Tracking connectors can derive destination PK metadata from the source.
- CDC SQL Server: Supports tables without primary keys using logical key configuration and unique-key fallback strategy.
- CDC MySQL: GTID position encoding enabling fine-grained deduplication to prevent duplicate rows after restarts.
- CDC MySQL: Server UUID failover detection that automatically detects replica promotion and adjusts replication position.
- CDC MySQL: GTID availability detection that selects binlog or GTID-based replication automatically from the first connection.
- Corrected paging for Branches in BitBucket Flow Registry Client.

### Connectors 2026.7.28.1

- CDC SQL Server (CDC): Wires the Table Key Configuration Service into the connector so customers can declare a logical replication key.
- CDC Oracle, MySQL, & SQL Server: Adds configurable Error Handling Strategy parameter allowing invalid rows to be logged and skipped instead of failing the table.

## July 24, 2026

### Data Plane Service 0.125.1

- Fixed an issue where changing the minimum or maximum number of nodes for a Runtime would incorrectly mark it as “Update Failed” when it actually succeeded.

### AWS Data Plane Agent 1.55.1

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.40.1

- Security patches and dependency upgrades.

## July 23, 2026

### Runtime Server 2026.7.23.7

- Upgraded the Runtime UI to version 0.82.0:
  - Fixed create endpoint target form field alignment issues.
  - Sanitized route and query-derived segments in NiFi API URLs to prevent path injection.
  - Included eventId in provenance lineage requests.
  - Addressed security findings: log injection via unvalidated URL params, StoreDevtools exposed in production builds, and sensitive data in error telemetry.
  - Fixed textareas clamped to one line under Angular Material 21.

### Runtime Extensions 2026.7.23.16

- CDC SQL Server: Downgraded transient source-connection failure logs from ERROR to a descriptive WARN with the attached root cause, reducing alert noise during brief network interruptions.
- CDC MySQL: Added support for MariaDB legacy column types that were previously unrecognized during replication.
- CDC Databases (multi-database): Fixed an issue where the Table State Store could run incorrectly on multi-node environments.
- CDC Oracle: Switched ResultSet column access from name-based to index-based lookup to avoid ambiguous column errors.
- Security patches and dependency upgrades.

### Connectors 2026.7.23.1

- Salesforce Bulk API: Added an “Iceberg Version” parameter to the connector flow, allowing users to select Iceberg version 2 or 3 when using Iceberg as the table storage format.

## July 22, 2026

### Control Plane Core 0.125.0

- Enabled Oracle PubSec Connector for eligible accounts.
- Promoted SQL Server CDC to GA.
- Security patches and dependency upgrades.

### Control Plane UI 0.85.0

- Security patches and dependency upgrades.

### Data Plane UI 0.19.0

- Fix alignment in Create Endpoint Target form.
- Enhancements and usability improvements for Gen 2 Connectors and Runtimes (Private Preview).

### AWS Data Plane Agent 1.55.0

- Hardened the Terraform state S3 bucket (`byoc-tf-state-{key}-{Region}`) on every reconcile: enforces AES256 default encryption, blocks public access, and applies a restrictive bucket policy that denies non-TLS access. The agent’s Terraform-managed IAM policy is updated automatically on upgrade to grant the required S3 actions (`s3:PutEncryptionConfiguration`, `s3:PutBucketPublicAccessBlock`, `s3:PutBucketPolicy`, and their Get/Delete counterparts).

  **Note:** If your AWS account is governed by an AWS Organizations Service Control Policy (SCP) that explicitly denies `s3:PutEncryptionConfiguration`, `s3:PutBucketPublicAccessBlock`, or `s3:PutBucketPolicy` on the state bucket, the upgrade will fail with a 403 AccessDenied error. An SCP explicit deny overrides IAM allows, so you must add a scoped SCP exception for the Openflow agent role `openflow-agent-role-{key}` on the state bucket resource (or an equivalent SCP exception) before upgrading to 1.55.0.
- Fixed intermittent installation failures in regions with slower IAM propagation, preventing AccessDenied errors on secretsmanager:GetRandomPassword during fresh installs.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.40.0

- Security patches and dependency upgrades.

### Runtime Operator 0.69.0

- Fixed an issue that prevented updates for multi-node Runtimes using custom NARs.

### Data Plane Service 0.125.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.7.22-0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.7.22-0

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.17.0

- Security patches and dependency upgrades.

## July 20, 2026

### Control Plane Core 0.124.0

- Fixed case where a Snowflake Deployment can get stuck in UPGRADING state.
- Fixed issue where a Snowflake Deployment won’t heal from Upgrade Failed to Active if its version already matches the latest available version.
- Fixed case where a Runtime in Upgrade Failed state doesn’t refresh its upgrade available flag if a new version is released.
- Renamed SQL Server connector to SQL Server CT.
- Security patches and dependency upgrades.

### Data Plane Service 0.124.0

- Improved Runtime Upgrade reliability by waiting for NiFi cluster connected nodes before creating Snowflake Connection Service during the upgrade.
- Security patches and dependency upgrades.

### Control Plane UI 0.84.0

- Conditional recovery mode option for Upgrade and Resume dialogs.
- Security patches and dependency upgrades.

### Data Plane UI 0.18.0

- Security patches and dependency upgrades.

### Runtime Operator 0.68.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.7.14.19

- Security patches and dependency upgrades.

### Ingress Controller 2026.7.17-19

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.16.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.39.0

- Fixed race condition during upgrade readiness checks to improve reliability of Deployment upgrade.
- Reduced agent heartbeat frequency from 30 seconds to 1 minute to reduce load and align with AWS agent frequency.
- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.54.0

- Refreshed diagnostic bundle script to capture the latest components including Openflow Ingress Controller.
- Supported Agent Host OS refresh during upgrade flow.
- Security patches and dependency upgrades.

## July 21, 2026

### Runtime Server 2026.7.21.8

- Security patches and dependency upgrades.
- Increased the CDC metrics cardinality limit from 50,000 to 75,000 time-series entries, preventing metric ingestion failures for customers with high numbers of replicated tables.
- Upgraded the Runtime UI to version 0.81.0:
  - Adds support for creating a new branch directly from the UI when saving a flow version via Flow Registry Clients.
  - Adds a Flow Version Diff View in the change-version dialog, letting users compare what changed between two flow versions before upgrading.

### Runtime Extensions 2026.7.21.11

- Snowflake: The Snowflake Parameter Provider can now resolve external secrets stored in Azure Key Vault via a Snowflake security integration, in addition to the existing AWS Secrets Manager support.
- CDC SQL Server CT: Fixes a bug where the primary-key cursor value for one table could leak into a different table’s Change Tracking position query. When the leaking table had a bigint primary key and the target table had an int key, the connector would bind an out-of-range value into an integer predicate and fail with SQL Server error 8115 (“Arithmetic overflow error converting expression to data type int”), causing affected tables to be permanently marked FAILED.
- CDC SQL Server CDC: Fixes an infinite retry loop triggered when a SQL Server CDC column undergoes an incompatible type change applied via a CDC disable → ALTER COLUMN → re-enable cycle. The connector now detects the schema change, emits a DDL event with the new column definition, and resumes replication.
- CDC Databases: Tables that fail replication permanently (for example, tables missing a primary key) now remain in the FAILED state and are no longer inadvertently re-queued for snapshot replication by concurrent processors.
- CDC SQL Server & Oracle: Batches multiple table-state removal operations into a single write during cleanup, reducing state I/O overhead when many tables are removed at once.
- Salesforce: Adds a new FetchSFDCBlobContent processor that resolves Salesforce URL sentinels in blob fields (such as Attachment.Body and ContentVersion.VersionData) by calling the Salesforce content endpoint and replacing each sentinel with base64-encoded binary content.
- Salesforce: Extends the formula view to support chained formula fields — formula fields that reference other formula fields, including cross-object chains.
- Salesforce: Formula view columns that could not be translated now include the original Salesforce formula expression in their failure comment, making it easier to understand which construct was unsupported.

### Connectors 2026.7.21.1

- CDC MySQL, CDC PostgreSQL, CDC SQL Server, and Oracle: Adds an “Iceberg Version” parameter to database connector flows. When using Iceberg as the table storage format, users can now select Iceberg version 2 or 3.
- Salesforce Bulk API: Adds support for capturing and ingesting binary blob fields (such as Attachment.Body and ContentVersion.VersionData) from Salesforce objects.
- Atlassian Jira Core: Adds four lookup tables (STATUS, PRIORITY, RESOLUTION, and ISSUE\_TYPE) alongside the existing ISSUE fact table, containing human-readable names for the numeric IDs previously stored on ISSUE. This unblocks customers who need to join Jira reference data to issue records.

## July 16, 2026

### Runtime Server 2026.7.16.2

- Security patches and dependency upgrades.

### Runtime Extensions 2026.7.16.14

- CDC SQL Server: Verifies at startup that the required CDC wrapper stored procedures exist and the configured role has `EXECUTE` permission, providing actionable errors instead of runtime failures.
- CDC SQL Server: Hardened SQL Server CDC enable and disable wrapper scripts to work correctly in Azure singleton configurations.
- Jira: Fixed the default field value in `FetchJiraResolutions` so the correct field is selected on first run without manual configuration.
- CDC PostgreSQL: Stopped setting the `failover` flag on replication slots on standby servers where that flag is not permitted, preventing slot creation failures.
- CDC MySQL, CDC PostgreSQL: Verifies at startup that the execute-as role has write permission on the destination database, surfacing access issues before replication begins.
- Snowflake Processors: Added an Iceberg Version property to `UpdateSnowflakeTable` to control which Iceberg format version is written.
- CDC SQL Server: Detects when the SQL Server CDC retention purge removes unconsumed records and triggers an inventory refresh to recover automatically.
- Snowpipe Streaming: Changed HTTP 429 and 503 throttling responses from error to info level, reducing alert noise during normal Snowflake backpressure.
- CDC PostgreSQL: Disconnects the replication stream on SQL exception, preventing the connector from hanging on a broken connection.

### Connectors 2026.7.16.1

- CDC MySQL, CDC PostgreSQL, CDC SQL Server, CDC Oracle: Changed the default merge schedule from once per hour to once per minute for all database connectors, reducing data latency with default settings.
- CDC MySQL, CDC PostgreSQL: Removed the “Schedule Warehouse” processor step from MySQL and PostgreSQL connector flows, simplifying the pipeline.
- CDC PostgreSQL: Added a Dead Letter Queue (DLQ) to the PostgreSQL CDC connector, routing failed records to a separate queue instead of blocking replication.
- Salesforce: Fixed view creation for Salesforce formula fields with cross-object references that previously caused incorrect or failed view generation.

## July 14, 2026

### Runtime Server 2026.7.14.2

- Security patches and dependency upgrades.
- Fixed a load-balanced connection desynchronizing socket after an in-flight transaction was unregistered.
- Added Flow Registry Client Synchronization Interval property.

### Runtime Extensions 2026.7.14.2

- Salesforce — Fixed formula view compilation failures that occurred when a formula field references a non-replicated column or related object.
- Salesforce — Fixed incorrect SQL generated by the ISBLANK and BLANKVALUE operators for DATE, TIMESTAMP, and numeric formula fields.
- CDC Oracle — Fixed an issue where CaptureChangeOracle stalled after encountering invalid log positions following a node restart.
- CDC Oracle — Isolated per-table schema conversion failures in CaptureChangeOracle so that an error on one table no longer halts incremental ingestion for all other tables.

### Connectors 2026.7.14.1

- Salesforce — Fixed jobs not being marked as FAILED when the Salesforce Bulk API is unreachable during result retrieval.
- Salesforce — Split large outbound FlowFiles into bounded chunks to prevent oversized Snowpipe Streaming v2 fragments during replication.

## July 9, 2026

### Runtime Server 2026.7.9.19

- Security patches and dependency upgrades.
- Fixed a flow synchronization failure that occurred when a Parameter Provider-backed Parameter Context contained a parameter not flagged as provided.

### Runtime Extensions 2026.7.9.19

- CDC Databases — Reconciled single-database and multi-database TableStateChangeReason handling. As a result, some error codes between 4025 and 4035 might indicate different failure reasons than they did before.
- CDC PostgreSQL — Added support for PostgreSQL 17+ major-version upgrades and failovers.
- CDC Databases (multi-database) — Added a configurable merge schedule to the multi-database journal merge processor.
- CDC Databases — Added merge schedule configuration to the MergeSnowflakeJournalTable processor.
- CDC Oracle — Oracle’s unbounded NUMBER type is now mapped to DECFLOAT.

### Connectors 2026.7.9.18

- Salesforce — Added Snowflake Managed Iceberg table format support to the Salesforce Bulk API connector (preview).
- BigQuery — Improved column selection for the BigQuery journal.

## July 7, 2026

### Control Plane Core 0.122.0

- Fixed automatic upgrades of Snowflake Deployments prematurely transitioning to Active
  while an upgrade is still progressing.
- Fixed automatic upgrades of Snowflake Deployments incorrectly moving to Not Reporting state
  instead of Upgrade Failed when the Deployment is unhealthy.
- Security patches and dependency upgrades.

## July 6, 2026

### Runtime Server 2026.7.6.18

- Security patches and dependency upgrades.
- Newly added Controller Services are now enabled automatically when you upgrade a version-controlled flow.

### Runtime Extensions 2026.7.6.18

- Kinesis — Fixed a lingering rename lock that could remain after an error in ConsumeKinesis.
- CDC SQL Server — Large partitioned tables can now be snapshotted partition by partition, so initial loads run faster and a failure affects only one partition.
- CDC SQL Server — Snapshot fetch automatically uses a partition-aware strategy when partition information is available.
- CDC SQL Server — Snapshot completion tracking is now configurable (count- or marker-based) to support partition-aware loading.
- CDC SQL Server — Transient Change Tracking errors are now retried before a table is marked failed, avoiding manual re-snapshots.
- CDC PostgreSQL — Re-snapshotting a table that already exists in Snowflake now refreshes it in place instead of failing.
- CDC PostgreSQL and Oracle — Dates with years outside Snowflake’s supported range are now adjusted to the nearest valid value instead of failing the load.
- CDC Oracle — Fixed a slow schema-discovery query on databases with very large numbers of tables.
- CDC Databases — Added a Snowflake-managed option that automatically selects the best merge strategy per table based on its column count.
- Dataverse — Restored the last-page indicator on the Fetch Microsoft Dataverse Table processor.

### Connectors 2026.7.6.17

- CDC SQL Server — Connector flows now use partition-aware snapshot loading for faster initial loads of large partitioned tables.
- Oracle — Added an Oracle connector variant for public-sector deployments (embedded license).
- Salesforce — Migrated the Salesforce Bulk API connector to the newer, more reliable ingestion path (Snowpipe Streaming v2).
- CDC MySQL, Oracle, and PostgreSQL — Tuned connection pool sizing to prevent connection exhaustion during snapshots.

## June 30, 2026

### Control Plane Core 0.121.1

- Fixed an issue causing Runtime deletion failures in some old AWS deployments.

### Runtime Operator 0.65.0

- Fixed an issue that blocked Runtime upgrades when a scaling-down cluster node reconnected to the
  cluster before being fully stopped.
- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.51.0

- Fixed an issue that blocked upgrades of older BYOC deployments due to conflicts with the
  metrics server deployment.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.36.0

- Improved resource utilization for high telemetry use cases.

### Runtime Server 2026.6.30.15

- Security patches and dependency upgrades.
- Gen 2 Connectors: You can now use secrets stored in AWS Secrets Manager (through Snowflake) for connector credentials.

### Runtime Extensions 2026.6.30.15

- CDC MySQL — You can now tell the MySQL connector which column(s) uniquely identify each row, so change capture works on tables that don’t have a primary key.
- Shopify — Added a new sign-in option (client-credentials / custom app) for connecting to Shopify.
- CDC SQL Server — When the connector hits a SQL Server error it can’t retry, it now records clearer details so you can understand why ingestion stopped.
- CDC Databases — Large rows are now compressed as they are read, lowering memory use and improving performance when capturing wide tables.
- CDC Oracle — Fixed a problem where checking an Oracle connection could fail because the database driver wasn’t loaded; validation now works reliably.
- CDC PostgreSQL — You can now tell the PostgreSQL connector which column(s) uniquely identify each row, so change capture works on tables without a primary key.
- Snowpipe Streaming — Added support for Elastic Channels, which scale automatically to handle higher streaming volumes.
- Snowpipe Streaming — Compressed (zstd) input is now detected and handled automatically, so no extra setup is needed.
- CDC Databases — When capturing from multiple databases, you can now choose how changes are merged into Snowflake (Snowflake-managed or adaptive).

### Connectors 2026.6.30.15

- CDC MySQL and PostgreSQL — Connector flows now support user-declared keys end to end, so you can capture changes from tables without a primary key.
- Shopify — Connector flow now supports the new client-credentials sign-in option.
- CDC Oracle — Fixed setup so the tracking-table creation step runs in the right order, avoiding occasional setup failures.
- CDC Oracle — Made the connector faster by increasing parallelism and tuning how data is fetched.

## June 29, 2026

### Runtime Server 2026.6.29.22

- Fixed an issue that prevented Runtimes on versions 2026.6.22 - 2026.6.25 from scaling down properly.

## June 26, 2026

### Control Plane Core 0.121.0

- Oracle CDC connector with an upfront payment option is now available in the connector catalog (Private Preview).
- MongoDB connector is now available in the connector catalog (Public Preview).
- Force-delete support for Gen 2 connectors: operators can now terminate connectors stuck in a failed state
  via a force flag on the delete API, triggering a full NiFi queue drain and purge before resource removal.
- Security patches and dependency upgrades.

### Control Plane UI 0.83.0

- New connector troubleshooting states and task types are now recognized and surfaced in the UI.
- “Go to Observability” shortcut from the connector listing navigates directly to Snowsight monitoring.
- Fixed an issue where the Snowsight deep-link URL was malformed on accounts whose account URL carries
  the SPA hash prefix.
- “Add” button renamed to “Install” in the Select Runtime connector dialog for clarity.
- Security patches and dependency upgrades.

### Data Plane Service 0.121.0

- Enabled Gen 2 connector troubleshooting workflow using NiFi troubleshooting mode.
- Connector deletion now purges NiFi queues and drains active processing before removing resources.
- Improved support for installing Gen 1 connectors for users with many roles.
- Security patches and dependency upgrades.

### Data Plane UI 0.17.0

- Security patches and dependency upgrades.

### Runtime Operator 0.64.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.6.25.18

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.50.0

- Fixed an issue where a deployment upgrade that eventually succeeds would prematurely report an
  upgrade failure due to transient AWS API errors during the EKS upgrade process.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.35.0

- Security patches and dependency upgrades.

## June 25, 2026

### Runtime Server 2026.6.25.16

- Security patches and dependency upgrades.

### Runtime Extensions 2026.6.25.16

- CDC MySQL, CDC PostgreSQL: Fixed a silent data-loss issue where re-running an initial snapshot could reuse a stale streaming channel and skip rows; snapshot channels are now uniquely identified per run.
- CDC MySQL: Fixed a crash where an empty binary JSON value in the MySQL binlog permanently failed the entire table; the connector now maps empty binary JSON values to NULL and continues replication.
- CDC Databases: Removed spurious schema-checksum error log entries that appeared after a source table was dropped.

### Connectors 2026.6.25.16

- SharePoint: Made page-splitting during OCR of multi-page documents a configurable parameter on the SharePoint connectors.
- SharePoint: Added chunk size and chunk overlap parameters to the SharePoint Cortex AI connectors for controlling how document text is segmented before embedding, enabling tuning for RAG and vector-search retrieval quality.
- CDC PostgreSQL: Added a CTID-based snapshot strategy for PostgreSQL 14+ that enables faster initial snapshots on large tables and tables without a primary key.
- CDC MySQL: Snapshots against an existing Snowflake table now archive the table as a zero-copy clone, then truncate and reload in place instead of failing, preserving attached Snowflake streams so CDC resumes automatically after the snapshot.

## June 23, 2026

### Runtime Server 2026.6.23.15

- Security patches and dependency upgrades.

### Runtime Extensions 2026.6.23.15

- Added Hex header encoding option to `ConsumeKafka`.
- Jira: Adds `FetchJiraIssueTypes`, `FetchJiraPriorities`, `FetchJiraResolutions`, and `FetchJiraStatuses`
  processors for looking up Jira metadata dictionaries in flows.
- CDC SQL Server: Fixes tables being permanently evicted to `FAILED` during SQL Server Multi-AZ/AG failover
  by marking inaccessible databases as `UNAVAILABLE` instead of dropping them.
- CDC Oracle: Fixes list-tables and license-validation queries to be compatible with Oracle 11.2.0.4.
- CDC PostgreSQL: Adjusts partition size limits, timeout settings, and query generation in
  `SplitPostgreSQLTable` and `FetchRowsByCtid`.
- CDC SQL Server: Fixes a permanent arithmetic overflow (8115) when computing the last-row commit time
  by executing the timestamp lookup in a separate standalone query.
- CDC Databases (multi-database): Fixes an out-of-memory error in snapshot by deferring catalog restore
  until after the ResultSet is fully consumed.
- Snowpipe Streaming: Fixes `ALTER TABLE` statements in `UpdateSnowflakeTable` being routed to
  “table exists”; they are now correctly routed to “failure”.
- CDC Oracle: Fixes license validation to look up historical database IDs so connectors remain valid
  after a database migration.
- CDC PostgreSQL: Adds `SplitPostgreSQLTable` and `FetchRowsByCtid` processors enabling CTID-based
  parallel table snapshot.
- CDC PostgreSQL and CDC MySQL 2nd Gen: Connector verification only attaches error messages to a field
  when the error is directly caused by that field.

### Connectors 2026.6.23.15

- CDC PostgreSQL: Adds a group-snapshot-by-primary-key step to the connector flow.
- CDC PostgreSQL: Adds clone-and-truncate snapshot promotion strategy to the connector flow.

## June 18, 2026

### Runtime Extensions 2026.6.18.9

- Snowpipe Streaming: Added per-batch error and invalid row counts as FlowFile attributes in
  Snowpipe Streaming v2 processors, allowing downstream flows to react to partial delivery
  failures.
- CDC Oracle (multi-database): Added support for Oracle 11.2.0.4 by handling the absence of
  the `USER_GENERATED` column in `ALL_TAB_COLS` when listing columns for replication.
- CDC Databases: Added rows-inserted and rows-updated counters to MergeSnowflakeJournal
  processors so throughput metrics are visible per processor.
- CDC SQL Server (multi-database): Fixed slow keyset pagination scans on busy change tables
  by aligning the CDC query ordering with the SQL Server clustered index key order.
- CDC Databases: Fixed missing failure reasons for clone-and-truncate snapshot promotion
  failures. `SCHEMA_RECONCILE_FAILED`, `CLONE_TO_ARCHIVE_FAILED`, and
  `TRUNCATE_DESTINATION_FAILED` are now correctly persisted in the table state.
- Jira: Fixed column names for Jira custom fields whose display names start with a digit;
  the leading digit was previously dropped from the resulting column name.
- CDC Oracle (multi-database): Reduced the XStream batch acknowledgment interval to improve
  progress tracking speed and allow faster detach during pauses.
- CDC SQL Server: Reduced memory overhead when replicating binary column types (`binary`,
  `varbinary`, `image`, `hierarchyid`) by avoiding large intermediate allocations during
  JSON serialization.

### Connectors 2026.6.18.9

- CDC SQL Server (multi-database): Added Iceberg table storage format support to the SQL
  Server multi-database CDC connector, enabling Iceberg-format destination tables.

## June 17, 2026

### Control Plane Core 0.120.0

- Added support for upgrading runtimes in Recovery Mode, which skips automatically starting
  the flow when it is preventing the runtime from fully upgrading.
- Security patches and dependency upgrades.

### Control Plane UI 0.82.0

- Introduced Gen 2 indicators and filters throughout the UI to differentiate between Gen 1
  and Gen 2 resources.
- Added Recovery Mode option during the Upgrade Runtime action.
- Fixed manage access dialog privilege label wrapping and row misalignment.
- Updated text for disabled Deployment options to “Not available”.
- Filtered out non-Gen 2 Runtimes when installing Gen 2 Connectors.
- Security patches and dependency upgrades.

### Data Plane Service 0.120.0

- Added support for upgrading runtimes in Recovery Mode, which skips automatically starting
  the flow when it is preventing the runtime from fully upgrading.
- Security patches and dependency upgrades.

### Runtime Operator 0.63.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.6.12.19

- Security patches and dependency upgrades.

### Ingress Controller 2026.6.11-13

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.15.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.49.0

- Improved diagnostics bundle to include directory walk and system service status.
- Increased metrics support for CDC Connectors with large numbers of tables in replication.
- Upgraded Openflow BYOC to use the latest AWS EKS 1.36.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.34.0

- Security patches and dependency upgrades.

## June 16, 2026

### Runtime Server 2026.6.16.13

- Upgraded the Openflow UI frontend from 0.76.0 to 0.78.0. Notable improvements include:
  - Added the ability to run, stop, and change the run status of individual components via the
    context menu in connector troubleshooting mode.
  - Added support for upgrading connectors in recovery mode from the runtime canvas.
  - Added a “View Documentation” action for processors directly from the connector canvas.
  - Enabled editing component configuration from the canvas configure dialogs.
  - Added support for dragging a connection endpoint to a new destination processor.
  - Added “Go to Source” and “Go to Destination” navigation actions for connections on the canvas.
  - Added access to Processor Advanced custom UI in connector troubleshooting mode.
  - Fixed canvas SVG transform producing `scale(Infinity)` when two components are placed at the
    same position, causing them to overlap.
  - Fixed an issue preventing deselection of a currently selected component.

### Runtime Extensions 2026.6.16.10

- SharePoint: Added optional extended metadata fetching, allowing additional SharePoint item
  properties to be included in the data extracted by the connector.
- CDC MySQL, CDC PostgreSQL: Capped the number of concurrent queries at 8 to prevent resource
  exhaustion under heavy load.
- CDC Oracle: Fixed a CaptureChangeOracle processor failure during connection verification when
  SSL is enabled.
- CDC MongoDB: Fixed a snapshot and CDC ID mismatch for MongoDB Date and Binary BSON types that
  could cause data inconsistencies.
- CDC Databases: Fixed a stray SQL comma in the JOURNAL\_CHANGES CTE generated when all payload
  columns are primary key columns, preventing merge query failures.
- CDC PostgreSQL: Added validation in the Summary setup step to ensure all configured tables
  exist in the PostgreSQL publication.
- CDC PostgreSQL: Added WAL level validation during connector setup with clearer error messages
  when the replication level is insufficient.
- CDC MySQL: Added a TableStorageFormat configuration option to the Gen 2 MySQL Connector for
  controlling the destination table storage format.

### Connectors 2026.6.16.9

- CDC PostgreSQL, CDC MySQL, CDC Oracle, CDC SQL Server: Updated snapshot channel groups to use
  the `table.state.created` event, improving snapshot lifecycle reliability.
- CDC Oracle — Adds a TableStorageFormat configuration option to the Oracle Connector for
  controlling destination table storage format. This adds support for snowflake managed catalog
  iceberg destination.

## June 12, 2026

### Runtime Server 2026.6.12.19

- Security patches and dependency upgrades.

### Runtime Extensions 2026.6.12.19

- CDC MySQL: Added a configurable Destination Schema Strategy, allowing users to control how
  source schemas map to Snowflake destination schemas (for example, use only the source schema
  name, add a prefix or suffix, or apply a custom pattern), matching the capability already
  available in the CDC PostgreSQL connector.
- Snowpipe Streaming: Fixed spurious “Invalid Rows” warnings and incorrect routing of FlowFiles
  to the INVALID relationship caused by the error count not being initialized from the streaming
  channel when creating a status placeholder.
- CDC PostgreSQL: Improved cron schedule validation error messages to be accurate and
  user-friendly, and added support for cron macros such as @hourly and @daily.

### Connectors 2026.6.12.17

- MongoDB: Removed the separate AddSnowflakeSpecificColumns processor from the Snapshot flow,
  integrating that behavior directly into FetchMongoDBConnectionSnapshot for improved performance.

## June 11, 2026

### Runtime Server 2026.6.11.18

- Security patches and dependency upgrades.

### Runtime Extensions 2026.6.11.18

- Jira: Reduced memory consumption in all Jira processors by streaming API responses rather
  than loading entire paginated results into memory at once.
- Shopify: Applied code-review fixes and cleanup to the Shopify connector, including
  improvements to schema derivation, rate-limit handling, and sync state management.
- MongoDB CDC: Added record metadata fields to the FetchMongoDBCollectionSnapshot processor
  output, including source information such as namespace, timestamp, and operation type.
- Snowpipe Streaming: Fixed an incorrect date conversion caused by Julian calendar arithmetic
  in the Snowflake type converter, ensuring dates are consistently handled using the proleptic
  Gregorian calendar.

### Connectors 2026.6.11.16

- Excel: Added a staging table step to Excel (S3 and SharePoint) connector flows, enabling
  more reliable data loading before the final merge into the target table.
- MongoDB: Migrated the MongoDB connector to Snowpipe Streaming v2 and removed the deprecated
  “Merge into Bigger” feature flag.
- MongoDB CDC: Enabled the WaitForSnapshotCompletion processor in both snapshot and incremental
  flow phases, improving coordination when a snapshot must complete before incremental
  processing begins.
- CDC SQL Server (multi-database): Set the ListDatabaseTables processor output data format to
  Grouped, fixing an inconsistency with the expected connector behavior.
- Google Drive: Added automatic retry logic for transient Google Drive API failures, reducing
  connector errors caused by intermittent API unavailability.

## June 9, 2026

### Runtime Server 2026.6.9.14

- Security patches and dependency upgrades.

### Runtime Extensions 2026.6.9.17

- CDC PostgreSQL: Added a Destination Schema Strategy option, giving users control over
  how source database schemas map to Snowflake destination schemas (for example, use only
  the schema name, prefix with the database name, or apply a fixed custom name), matching
  the capability available in the MySQL CDC connector.
- CDC Databases: Added a `table.state.created` timestamp attribute to FlowFiles produced
  when a new table is added to CDC replication state, enabling downstream processors to
  distinguish newly-tracked tables and supporting stable Snowpipe Streaming channel naming
  across table removal and re-add operations.
- Security patches and dependency upgrades.

### Connectors 2026.6.9.9

- CDC Oracle and SQL Server: Flattened Oracle (embedded and independent license) and SQL
  Server multi-database connector flows to simplify the flow structure and remove obsolete
  parameters.

## June 4, 2026

### Runtime Server 2026.6.4.18

- Security patches and dependency upgrades.
- Fixed date conversion for consistent use of the Proleptic Gregorian Calendar.
- Added a size limit to the Standard Content Viewer.
- Upgraded the UI frontend to version 0.76.0:
  - Added support for import/export of flow definitions including component state.

### Runtime Extensions 2026.6.4.18

- Added Parsing Strategy to `JsonTreeReader` and `JsonPathReader` with a Lenient
  option.
- CDC MySQL: Introduced the initial MySQL CDC Connector based on the same
  architecture as the PostgreSQL CDC connector.
- Shopify: Introduced a new Shopify source connector.
- CDC Databases: Added a `SNOWFLAKE_MANAGED` merge strategy for the FULL journal
  type (`ReducedJournalRead` mode), reducing compile time and bytes scanned.
- CDC Oracle and SQL Server: Flattened DML record structure to skip the Enrich
  processor, simplifying the pipeline.
- CDC Databases: Added aggregate table status metrics reporting so operators can
  monitor the health of multiple CDC tables in one view.
- CDC MongoDB: Migrated to `DirectJsonRecordWriter`, improving record writing
  performance and consistency.
- Snowpipe Streaming: Deprecated the legacy `PutSnowpipeStreaming2` processor in
  favor of `PublishSnowpipeStreaming`.
- CDC Databases: Increased fetch size in `MultiDatabaseListTableNames` to improve
  performance when listing a large number of tables.
- CDC Databases: Ported sub-chunk part counting to `WaitForSnapshotCompletion`,
  improving snapshot progress tracking.
- Dataverse: Refactored pagination loop for more efficient flow file handling.
- SharePoint: Fixed a `NullPointerException` in `FetchSharepointFile` when the
  `Retry-After` response header is absent.
- CDC Databases: Fixed error handling in `getConnection()` within
  `MergeSnowflakeJournalTable` to prevent silent failures.
- CDC SQL Server: Added graceful handling of Change Tracking expiration for
  inactive databases, preventing pipeline failures.
- CDC SQL Server: Added proper non-retryable exception handling to prevent CDC
  tables from being stuck in an error loop.
- CDC Oracle: Excluded index-organized table segments from Oracle table listing to
  prevent spurious tables from appearing in the connector.
- CDC Databases: Added missing query status handling in explicit response
  processing to prevent unhandled state transitions.

### Connectors 2026.6.4.15

- Shopify: Added versioned flows for the new Shopify source connector.
- Dataverse: Tables are now moved to a FAILED status when an error does not
  recover, preventing silent data loss and alerting operators to problems.
- Dataverse: Improved merge scheduling by adding a `GateFlowFile` processor to
  handle scheduling, reducing unnecessary flow file releases.

## May 22, 2026

### Runtime Extensions 2026.5.22.12

- CDC SQL Server: Added configurable properties to control which metrics are
  logged during change tracking capture.
- Snowpipe Streaming: Fixed a `NoClassDefFoundError` when using HTTP/HTTPS
  proxies or Azure internal stages by restoring Netty proxy classes to the
  Snowflake JDBC NAR.
- CDC MySQL: Added Iceberg type override support with unsigned integer handling
  and proper bit-width mapping for MySQL source columns.
- Snowflake: Added a Snowflake Provenance Reporting Task that streams Openflow
  provenance events to Snowflake via Snowpipe Streaming v2.
- Snowpipe Streaming: Reduced log message size for PutSnowpipeStreaming failures
  by logging FlowFile IDs instead of full object references.
- CDC PostgreSQL: Added proper Iceberg type mapping for PostgreSQL integer types
  using bit-width and temporal precision fields.
- CDC Databases: Added bitWidth and temporalPrecision fields to Column for
  improved schema fingerprinting (v2) without affecting existing v1 connectors.

## May 21, 2026

### Runtime Server 2026.5.21.15

- Security patches and dependency upgrades.

### Runtime Extensions 2026.5.21.16

- CDC Oracle: Adds support for multiple databases in Oracle CDC connector.
- CDC Databases: Adds an adaptive placeholder merge strategy that optimizes
  merge query performance by reducing journal reads.
- CDC SQL Server: Throws a permanent failure when the change tracking version
  expires due to retention, providing a clear error and marking the table as
  failed.
- Salesforce: Allows currency fields to be treated as float type in the
  Salesforce describe object operation.
- Snowpipe Streaming: Adds wait time information to retry log messages for
  better troubleshooting.
- All connectors: Fixes managed authentication for BYOC deployments in the
  Snowflake Connection Service.

### Connectors 2026.5.21.15

- Dataverse: Increases max retry attempts on the Dataverse API to improve
  resilience.
- Jira: Fixes the handling of deleted issues in the Jira Core connector.
- CDC SQL Server: Adds parameters for Metrics Enabled, Max Batch Size, and Read
  Timeout.
- MongoDB: Changes Schema Access Strategy to infer schema in the MongoDB
  connector.
- CDC Oracle: Strips table selection criteria attributes for Oracle connectors to
  fix upgrade issues.

## May 20, 2026

### Control Plane Core 0.116.1

- Improved reliability of Deployment and Runtime actions.
- Security patches and dependency upgrades.

### Data Plane Service 0.116.0

- Fixed rare case of Runtime Upgrade Failure determination happening too soon
  while the upgrade is still processing.
- Security patches and dependency upgrades.

### Control Plane UI 0.81.0

- Changed “Snowflake Role” label to “Execute as role” terminology.
- Fixed hint for runtimes in the connector install dialog.
- Fixed error not shown when querying for the listing of Connectors.
- Preserve original route when user is redirected to authenticate.
- Fixed issue preventing the link in the hint from opening in connector install
  dialog.
- Security patches and dependency upgrades.

### Data Plane UI 0.16.0

- Security patches and dependency upgrades.

### AWS Data Plane Agent 1.44.0

- Fixed internal certificate renewal process for Openflow Ingress Controller.
  All customers running BYOC Deployments 1.31.2 - 1.42.0 should upgrade before
  June 15, 2026.
- Improved upgrade reliability by fixing an IAM issue with
  “DescribeAddonVersions” that temporarily marked deployments as “Upgrade
  Failed” before automatically recovering.
- Fixed redaction of sensitive values in telemetry to allow Key values from the
  LogAttributes processor to pass through as-is.
- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.30.0

- Improved upgrade reliability by identifying unhealthy PostgreSQL deployment
  blocking the upgrade process.
- Security patches and dependency upgrades.

### Runtime Operator 0.61.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.5.13.18

- Security patches and dependency upgrades.

### Openflow Ingress Controller 2026.5.13-18

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.12.0

- Security patches and dependency upgrades.

## May 19, 2026

### Runtime Server 2026.5.19.16

- Increased the web request timeout from the default to 5 minutes, preventing
  timeout errors when the runtime is under heavy load or processing large
  configuration changes.
- Fixed connector flow URI pattern matching in cluster response merging that
  could cause incorrect flow resolution when multiple connectors share similar
  URI patterns.
- Fixed an issue where adding parameters to a Parameter Context with multiple
  suffixed variants incorrectly applied changes to the wrong context during flow
  upgrades.
- Enabled parameter value expressions to reference parameters defined in
  inherited parameter contexts.

### Runtime Extensions 2026.5.19.17

- CDC SQL Server (CT): When a Change Tracking query fails for a specific table,
  the connector now applies a backoff delay to that individual table instead of
  failing the entire connector run, and includes the table name in the error
  message for easier troubleshooting.
- CDC SQL Server: Fixed a race condition where removing a table from replication
  and re-adding it before the next scheduler cycle caused the table to silently
  stop being processed until a full connector restart.
- CDC SQL Server (CDC): Proactively detects source-table schema changes (DDL) by
  polling cdc.ddl\_history, and detects when CDC is disabled mid-replication;
  affected tables are now moved to FAILED state instead of looping indefinitely
  on transient errors or producing rows against a stale schema.
- CDC SQL Server (CT): Adds the table name to the error message when change
  tracking is found to be disabled on a table, making it clear which table needs
  attention.
- CDC MySQL: Adds defensive type validation during binary log parsing to prevent
  corrupted records when a MySQL column returns an unexpected data type (for example,
  after an undetected schema change).
- Snowpipe Streaming: Fixed URI path segment encoding so that database, schema,
  or table names containing special characters (spaces, hyphens, mixed case) no
  longer cause channel-open failures; uses RFC 3986 compliant encoding instead
  of URL form encoding.
- Snowpipe Streaming: Added detailed error logging (including FlowFile
  attributes and exception details) immediately before routing records to the
  FAILURE relationship, improving diagnostics when ingestion errors occur.
- CDC Oracle: Treats database connection reset exceptions as warnings instead of
  errors; the connection is rarely used (once daily for license checks and
  schema fetches), is often stale, and the connector recovers automatically on
  the next cycle — this prevents false “Unhealthy” status on the connector
  dashboard.
- CDC Databases: Added a dedicated SCHEMA\_NOT\_FOUND failure reason when a source
  table disappears or its schema cannot be fetched after retries are exhausted,
  providing operators with a clear indication of why a table stopped replicating
  instead of a generic error.
- SharePoint: Fixed handling of HTTP 410 (Gone) errors when the SharePoint delta
  link expires, and added additional logging around delta link resolution to
  help troubleshoot synchronization issues with large document libraries.
- CDC SQL Server: Improved snapshot performance for partitioned tables by placing
  the partition column first in the ORDER BY and keyset WHERE clauses, enabling
  SQL Server partition elimination during keyset pagination and significantly
  reducing query execution time for large partitioned tables.

### Connectors 2026.5.19.16

- CDC Oracle & SQL Server (CDC): Added a stale-streams filter parameter that
  automatically excludes journal streams nearing their staleness threshold from
  CDC processing, preventing failures when streams expire during long-running
  replication cycles.
- SharePoint: Added an auto re-sync parameter to all SharePoint CDC connector
  variants that automatically re-synchronizes the full document library when the
  delta link expires or becomes invalid, instead of requiring manual
  intervention.
- CDC Databases: Fixed a connection leak where some connections were not routed
  through Private Link; ensures all database connections from the connector
  (including internal health-check and metadata queries) go through the
  configured private link endpoint.
- CDC Oracle & SQL Server: Adopted the enhanced
  MultiDatabaseWaitForSnapshotCompletion processor in incremental-only mode,
  which provides better coordination between snapshot and incremental phases and
  reduces the window where tables can miss changes during the transition.
- CDC Oracle: Added an Oversized Value Strategy parameter to Oracle connectors,
  allowing operators to choose how to handle column values that exceed
  Snowflake’s maximum column size (truncate, route to failure, or skip the
  column).
- MongoDB: Strips internal collection selection criteria attributes from
  FlowFile metadata before sending to Snowflake, preventing unnecessary
  attribute pollution in the destination.
- MongoDB: Improved failure reason reporting to distinguish between different
  types of ingestion errors (schema mismatch, connection timeout, authentication
  failure) for better operator visibility.

## May 14, 2026

### Runtime Server 2026.5.14.16

- Added support for loading asset configurations when connectors are created via
  SQL.

### Runtime Extensions 2026.5.14.16

- CDC SQL Server (CT version): Added source commit time, row count, and per-cycle
  phase instrumentation for SQL Server Change Tracking.
- Dataverse: Added FAILED table status tracking and a processor for managing table
  ingestion state.
- Added GateFlowFile processor for flow control.
- CDC Databases: Made the CDC schema registry resilient to TableSchema class
  changes, preventing failures on connector upgrades.
- CDC Databases: Fixed NullPointerException on dynamic-property initialization in
  RouteOnSnowflakeParameter processors.
- CDC SQL Server: Fixed keyset pagination failures by properly casting
  int/smallint/tinyint primary key placeholders.
- Kafka: Refactored Kafka3ConnectionService to use SSLContextProvider for cleaner
  SSL handling and possibility to use PEM-based authentication.
- AWS: Added Token Request Endpoint property to AwsRdsIamDatabasePasswordProvider
  for custom STS endpoints.

### Connectors 2026.5.14.16

- CDC Oracle: Added Concurrent Snapshot Queries parameter to allow parallel
  snapshot fetching.
- CDC Oracle: Adjusted Oracle connector flows to comply with FlowFile size limits.
- CDC MySQL, PostgreSQL, SQL Server: Removed tables listing FlowFile attributes to
  reduce pressure on Provenance Repository when syncing thousands of tables.
- CDC MongoDB: Improved stream staleness prevention to reduce unnecessary restarts.

## May 12, 2026

### Runtime Server 2026.5.12.16

- Fixed potential corruption with modify-after-write on Local State Provider.
- Flow import/export with stateful components state.

### Runtime Extensions 2026.5.12.16

- Snowpipe Streaming: Added PrivateLink support to Snowpipe Streaming v2
  processors.
- CDC Databases: Added STALE\_AFTER flow-file attribute to
  GetSnowflakeJournalStreams and MultiDatabaseGetSnowflakeJournalStreams for
  stream staleness monitoring.
- CDC Databases (multi-database): Added Incremental strategy to
  MultiDatabaseWaitForSnapshotCompletion processor.
- CDC SQL Server: Widened CdcStreamPosition to BigInteger to support 10-byte
  SQL Server Log Sequence Numbers.
- CDC Oracle: Reduced the number of row ID ranges generated by
  SplitOracleTable to improve snapshot performance.
- CDC Oracle: Added oversized value support to FetchRowsByRowId processor.
- Dataverse: Fixed backpressure on success queue deadlocking
  FetchMicrosoftDataverseTable by only listing idle tables during long
  snapshots.
- CDC PostgreSQL: Changed publication verification fall-through outcome from
  FAILED to SKIPPED to prevent false failures.

### Connectors 2026.5.12.16

- CDC MySQL, PostgreSQL, SQL Server: Added filter for streams nearing
  staleness within 7 days.
- CDC MySQL: Replaced WaitForTableState processor with enhanced version in
  Incremental flow.
- MongoDB: Added object identifier resolution.

## May 8, 2026

### Runtime Server 2026.5.8.5

- CDC SQL Server: INFO-level logging for MultiDatabaseCaptureChangeSqlServer are
  now captured in the event table.
- Fixed Repository Record creation for S2S and Load-Balanced Connections.

### Runtime Extensions 2026.5.8.8

- CDC PostgreSQL: Added Table Storage Format (Standard/Iceberg) option to the
  Postgres CDC connector wizard.
- CDC SQL Server: Added logging for CT query performance tracking if Metrics
  Enabled property is set to true.
- Dataverse: Enabled reingestion of all tables by allowing empty Tables Filter
  Value.
- Dataverse: Added ability to drop individual table state records for selective
  reingestion.
- CDC SQL Server: Reports capture metrics on empty fetches for better
  observability.
- CDC PostgreSQL: Separated replication and non-replication connections to
  prevent connection pool exhaustion.
- Snowpipe Streaming: Fixed GCS object transfer on SPCS for Snowpipe Streaming
  v2.
- CDC SQL Server: Added FlowFile size limit to MultiDatabaseFetchRowsByRowId to
  prevent memory issues.
- BigQuery: Automatically retries on transient gRPC exceptions instead of
  failing the flow.
- BigQuery: Fixed case-insensitive database merge query failures.

### Connectors 2026.5.7.18

- Jira: Fixed duplicate issues when project has changed.
- CDC SQL Server: Bumped concurrent tasks to 2 on MultiDatabaseEnrichCdcStream
  for improved throughput.
- CDC SQL Server: Added Concurrent Select Queries parameter for incremental
  loads in multi-database mode.

## May 5, 2026

### Control Plane Core 0.114.0

- Updated SQL Server connector CDC preview documentation link.
- Replaced legacy Jira connector with Core and Agile versions.
- Fixed intermittent issue with the available Deployment list missing some
  Deployment options when creating a new Runtime.
- Security patches and dependency upgrades.

### Data Plane Service 0.113.0

- Improved reliability of Runtime Upgrade by handling a case where the Runtime
  StatefulSet is stuck waiting on unhealthy pods prior to upgrade.
- Security patches and dependency upgrades.

### Control Plane UI 0.80.0

- Upgraded to Stellar 0.31.3 for consistency across Snowflake products.

### AWS Data Plane Agent 1.42.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.28.0

- Security patches and dependency upgrades.

### Runtime Operator 0.59.0

- Improved reliability of Runtime scale down by disallowing a node to reconnect
  to the cluster while waiting on decommissioning.
- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.5.1.10

- Security patches and dependency upgrades.

### Openflow Ingress Controller 2026.5.1-10

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.11.0

- Security patches and dependency upgrades.

### Runtime Server 2026.5.5.17

- Fixed handling of PROPERTY\_PARAMETERIZATION\_REMOVED as a local change during
  versioned Process Group upgrades.
- Fixed lineage start index tracking in Session.create().

### Runtime Extensions 2026.5.5.19

- CDC Oracle: Added support for user-declared logical keys, allowing custom
  replication key columns instead of relying on auto-detected primary keys.
- CDC Databases (multi-DB): Prioritized newly added tables in the table
  scheduler so they begin replicating sooner.
- Veeva Vault: Switched to STREAM-based change tracking in
  MergeVeevaVaultStagingTable for more efficient incremental processing.
- CDC SQL Server: Fixed an off-by-one error at the LATEST starting position
  that could cause the first change event to be missed.

### Connectors 2026.5.5.16

- CDC Oracle: Added logical-key (user-declared) Oracle connector flows.
- CDC PostgreSQL: Added Iceberg table support for PostgreSQL CDC connector.
- Veeva Vault: Set Offset Tracking Resolution to DISABLED for
  PublishSnowpipeStreaming in Veeva Vault connector.
- CDC MySQL: Switched to Snowflake journal record structure for MySQL Capture
  processor.
- Salesforce Bulk API: Added Object Identifier Resolution parameter to Describe
  SFDC Object processors.
- Confluence: Switched to documentId as the stage file name to prevent duplicate
  pages on connector restart.
- BigQuery: Improved BigQuery incremental failure handling.

## May 1, 2026

### Runtime Server 2026.5.1.1

- Fixed node offload handling for Processors like PublishSnowpipeStreaming and
  MergeContent that create and manage multiple process sessions.
- Added metrics collection for Jira Processors.

### Runtime Extensions 2026.5.1.1

- Added support for Iceberg Tables to UpdateSnowflakeTable Processor.
- Improved merge handling in MergeVeevaVaultStagingTable Processor.
- Added DML Record Structure property to CaptureChangeMySQL Processor.

## April 28, 2026

### AWS Data Plane Agent 1.41.0

- Enabled logs from the Openflow Agent in your Snowflake Event Table,
  improving support and reducing triage time for support cases.
- Fixed an upgrade issue for older deployments that use Custom Ingress with
  multiple Custom Ingress Security Groups.
- Improved support for adding observability agents in the EKS cluster
  alongside Openflow services.
- Security patches and dependency upgrades.

### Runtime Server 2026.4.28.17

- Security patches and dependency upgrades.

### Runtime Extensions 2026.4.28.15

- CDC PostgreSQL: Added configuration verification to CaptureChangePostgreSQL.
- CDC Databases: Added SNOWFLAKE\_OPENFLOW application tag to CDC Merge queries.
- CDC Google BigQuery: Added support for up to 7 days of history for CDC with
  Google BigQuery.
- CDC Oracle: Improved Oracle table splitting performance.

## April 24, 2026

### Runtime Server 2026.4.24.16

- Excluded Parameter Description from Flow Version change determination.
- Added configurable Content Claim Truncation to FileSystemRepository.
- Added Registered Flow ID Version Path to MDC Attributes.
- Preserved prioritizer order in Git flow Registry serialization.

### Runtime Extensions 2026.4.24.16

- CDC SQL Server: Added CDC-based change capture processor as an alternative to Change Tracking.
- CDC SQL Server: Added Snapshot Isolation support for consistent reads during change capture and table snapshots.
- Jira v2: Added Agile components including boards, board configuration, board projects, board sprints, and filters.
- CDC Oracle: Added Oversized Values handling, allowing truncation or rejection of values exceeding a configurable size limit.
- CDC Databases: Added Incremental strategy to WaitForSnapshotCompletion so high-traffic tables no longer block other tables.
- Veeva: Added connector and components to sync data from Veeva Vault.
- CDC SQL Server: Fixed empty-string primary key handling where CAST caused infinite retry loops during keyset pagination.
- CDC Databases (multi-DB): Fixed journal stream prefix collision bug where tables sharing the same bare name were incorrectly matched.
- Dataverse: Fixed deadlock in FetchMicrosoftDataverseTable where a table stuck in FETCHING state after a non-retryable error would never recover.
- Snowpipe Streaming: Fixed MergeSnowflakeJournalTable incorrectly handling failed merge queries, causing silent data loss.

### Connectors 2026.4.24.16

- Jira: Added Jira v2 core connector with improved entity coverage, custom fields, user groups, worklogs, issue relations, and project filtering.
- Jira: Added Jira Agile connector for boards, sprints, sprint-to-board, and sprint-to-issue ingestion.
- CDC MySQL & PostgreSQL: Added destination schema mapping support for routing source schemas to custom Snowflake destination schemas.
- CDC SQL Server: Added multi-database CDC connector flow definition using Change Data Capture mode.
- CDC PostgreSQL: Switched to flattened DML record output, approximately doubling ingestion throughput.
- CDC PostgreSQL: Replaced WaitForTableState with WaitForSnapshotCompletion in incremental mode to reduce unnecessary queuing during snapshot phases.
- CDC Databases: Fixed scheduling stuck issue for connectors with more than 10,000 tables by increasing backpressure queue limit.
- Dataverse: Replaced PutSQL with ExecuteSQL for merge step, simplified flow, and added automatic cleanup of deprecated columns.
- Veeva: Added connector and components to sync data from Veeva Vault.
- CDC PostgreSQL: Reverted UpdateTableState property changes that could cause data loss during snapshot with concurrent channels.

## April 17, 2026

### AWS Data Plane Agent 1.38.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.27.0

- Security patches and dependency upgrades.

### Control Plane Core 0.111.0

- Security patches and dependency upgrades.
- Improved performance when listing and interacting with Deployments and Runtimes.
- HubSpot connector is now available in public preview.

### Data Plane Service 0.110.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.4.14-17

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.4.14.17

- Security patches and dependency upgrades.

### Openflow Token Refresher 1.10.0

- Security patches and dependency upgrades.

### Control Plane UI 0.78.0

- Security patches and dependency upgrades.

### Data Plane UI 0.15.0

- Security patches and dependency upgrades.

## April 16, 2026

### Runtime Extensions 2026.4.16.18

- CDC Oracle: Auto-detects UNIQUE key constraints as replication keys when no
  primary key is defined.
- CDC SQL Server: Fixed `sysname` columns causing infinite schema-mismatch
  loop.
- CDC SQL Server: Fixed duplicate DDL emission for unchanged tables by
  disambiguating `EARLIEST` position.
- CDC Databases: Made `CdcSchemaRegistry` resilient to internal
  `TableSchema` class changes during upgrades.
- Removed preview labels from UpdateSnowflake\* processors.

### Connectors 2026.4.16.16

- CDC MySQL: Added Oversized Value Strategy parameter.
- Dataverse: Fixed inability to change type of \_SNOWFLAKE\_DELETED column.
- CDC SQL Server: Increased incremental load batch size to 100K rows.

## April 14, 2026

### Runtime Server 2026.4.14.16

- Fixed local change detection for versioned flows when updating a property that
  was not set previously.
- Runtime UI: Allows users to resume a suspended runtime in recovery mode.

### Runtime Extensions 2026.4.14.16

- Jira (Atlassian): Added Jira v2 core components including new processors for
  ingesting comments, changelogs, deleted issues, projects, permissions, users,
  worklogs, and other Jira entities.
- CDC Databases: Introduced a configurable Oversized Value Limit property
  (default 16 MB) on CDC and snapshot processors.
- CDC Oracle: Removed unnecessary Oracle database privileges from configuration
  scripts.
- Snowpipe Streaming: Removed Preview tags from PublishSnowpipeStreaming
  processors, marking them as generally available.

### Connectors 2026.4.14.15

- Kafka: Disabled flow-file-based offset tracking to prevent data loss during
  downscaling.
- Kafka: Added a new high-performance Kafka connector flow with
  PublishSnowpipeStreaming.
- CDC Oracle and SQL Server: Exposed table exclusion parameter for multi-database
  connectors.
- CDC Oracle: Added Snowpipe Streaming v2 routing with automatic v1 fallback.
- Salesforce: Explicitly set warehouse in MERGE pre-query to prevent failures
  when no default warehouse is configured.

## April 13, 2026

### AWS Data Plane Agent 1.37.0

- Improved custom ingress to simultaneously support load balancer security
  groups managed by both Openflow and deployment-specific configurations.
- Removed duplicate ingress rules for default custom ingress security group.

## April 10, 2026

### AWS Data Plane Agent 1.36.0

- Security patches and dependency upgrades.
- Improved resiliency of new Deployments and upgrades related to how AWS IAM
  permissions are created and refreshed.
- Improved cost efficiency of telemetry by removing unused or low-value metrics from being
  exported to Event Tables.

### SPCS Data Plane Agent 1.26.0

- Security patches and dependency upgrades.
- Improved cost efficiency of telemetry by removing unused or low-value metrics from being
  exported to Event Tables.

### Control Plane Core 0.109.1

- Security patches and dependency upgrades.
- Oracle Embedded License Connector added to Featured Connectors.

### Data Plane Service 0.109.0

- Security patches and dependency upgrades.

### Ingress Controller 2026.4.7

- Security patches and dependency upgrades.

### Runtime Operator 0.58.0

- Security patches and dependency upgrades.

### Control Plane UI 0.77.0

- Added third-party icons for Atlassian, Salesforce, and Microsoft SQL Server
  connector cards.
- Added support for resuming suspended Runtimes in recovery mode.
- Hide gateway version in Runtime upgrade dialog when appropriate.
- Improved warnings and guidance when users lack permissions to create a
  Deployment.
- Improved Connector installation process to no longer wait for available
  Runtimes to load before opening the dialog.

### Data Plane UI 0.14.0

- Security patches and dependency upgrades.

## April 9, 2026

### Runtime Server 2026.4.9.16

- Fixed Parameter and Parameter Context descriptions being lost during versioned
  flow upgrades.
- Fixed record path functions (`toBytes`, `toDate`, `toString`, and
  `format`) to return the correct types.
- Snowpipe Streaming: Exports metrics from `PublishChangeDataSnowpipeStreaming`
  to the event table for better observability.

### Runtime Extensions 2026.4.9.16

- CDC SQL Server: Improved error visibility during connection setup by fixing
  exception masking in `CatalogHelper` and unifying `setCatalog` usage.
- CDC SQL Server and Oracle: Switched to `DirectJsonRecordWriter` for storing
  change data as JSON in VARIANT columns, improving Snowflake ingestion
  efficiency.
- CDC MySQL: Fixed composite primary key column ordering by reading from
  `KEY_COLUMN_USAGE`, ensuring correct row identification during snapshot.

### Connectors 2026.4.9.15

- Dataverse: Updated merge journal process to include `SNOWFLAKE_ID` in the
  Dataverse schema.
- Box, Confluence, Google Drive, SharePoint, and Slack: Fixed Cortex-enabled
  connectors to preserve existing CORTEX SEARCH SERVICE configuration instead of
  overwriting it.
- CDC MySQL, PostgreSQL, Oracle, and SQL Server: Increased run duration on
  CPU-bound processors in incremental flows to reduce backpressure.
- CDC Oracle: Added staleness prevention to keep pipelines active during periods
  of low data volume.

## April 7, 2026

### Runtime Extensions 2026.4.7.16

- Kafka: Fixed duplicate message delivery in ConsumeKafka when consumers rejoin a
  consumer group during rebalance.
- CDC MySQL: Fixed data corruption when a MySQL server restart reassigns table IDs to
  different tables, preventing stale schema mappings from causing type mismatch errors
  during data ingestion.
- CDC Oracle: Fixed Oracle XStream CDC failing to read the LCR version when the XStream
  outbound server is configured on a different database instance (PDB vs CDB).
- CDC Databases: Reduced unnecessary Snowpipe Streaming query retries by penalizing the
  MergeSnowflakeJournalTable processor when no new data is available or the connection is
  disconnected, improving throughput.
- CDC SQL Server: Added table draining to ensure tables with large change backlogs are
  fully consumed before the connector moves to the next table.

### Connectors 2026.4.7.16

- CDC MySQL and PostgreSQL: Added a `Re-snapshot Table Exclusions` parameter to allow
  specific tables to be excluded from replication, enabling re-snapshotting use cases.

## April 6, 2026

### AWS Data Plane Agent 1.34.0

- Improved deployment upgrade time for customers with many Runtimes.
- Improved speed and reliability of upgrades from Openflow Deployments running EKS 1.32 to EKS 1.35.

## April 2, 2026

### Runtime Server 2026.4.2.16

- Increased the CDC connector metrics table row limit for observability dashboards from 30,000 to 40,000.
- Fixed inherited Parameter Context synchronization on versioned Process Group upgrades when new parameters are added.
- Fixed the provenance repository to honor the configured maximum attribute character size when reading entries.
- Fixed component bundle resolution and rollback behavior on versioned flow changes.
- Updated to Runtime UI 0.70.0.

### Runtime Extensions 2026.4.2.16

- Added Google Cloud Storage Provider for Iceberg.
- Fixed empty Private Key check for PGP Secret Key.
- CDC Databases: Added a new `MultiDatabaseGetSnowflakeJournalStreams` processor that supports multi-source CDC replication by mapping 3-part source table names (database + schema + table) to Snowflake destination schemas using a configurable naming pattern.
- CDC PostgreSQL: Added a “Flatten DML Records” option to `CaptureChangePostgreSQL` that writes change events in the final flat format at capture time, eliminating the intermediate file read-and-rewrite step in `EnrichCdcStream` and reducing disk I/O.
- Snowpipe Streaming 2: Added a “Destination Type” property to `PublishSnowpipeStreaming` that allows users to target either a named Pipe or a Table directly, with automatic migration to preserve existing Pipe-based configurations.
- CDC Databases: Added an “Excluded Comma Separated Source Table Names” property to `ListTableNames` (and its multi-database equivalent) that lets users exclude specific tables from replication.
- BigQuery: Fixed a property migration bug in `CreateReadSession` that caused incorrect processor configuration when upgrading from older flow versions.
- CDC PostgreSQL: Fixed `FetchTableSnapshot` failures on tables containing `bytea` columns by using a more compatible JDBC method to read binary data.
- CDC Databases: Updated the `DESTINATION_SCHEMA_NAME_PATTERN` placeholders from `{database}`, `{schema}` to `${source.database.name}`, `${source.schema.name}`, and `${source.table.name}`. A fixed schema name is now valid (the validator constraint requiring at least one placeholder has been removed).
- All connectors: Added a `Validation Mode` property to the `SetAttributesValidatingReferences` processor, allowing configuration of how attribute reference validation is enforced.

### Connectors 2026.4.2.16

- BigQuery: Reduced the concurrency of parallel streaming jobs (PSS) to prevent resource contention issues.
- SharePoint: Fixed a file removal pattern bug for customers with the `ENABLE_FIX_209969` account parameter set to false, where the pattern would fail to match and remove processed files.
- BigQuery: Prevented CDC and view ingestion from starting when the required temporary dataset parameter is not configured, avoiding accidental table failures.
- CDC MySQL, PostgreSQL, and SQL Server: Configured the source database connection pool with validation-on-borrow and periodic eviction of idle connections, preventing misleading “connection reset” errors caused by stale connections being reused after a server-side timeout.
- Dataverse: Added a `_SNOWFLAKE_ID` column to replicated records by mapping the source primary key, allowing downstream consumers to uniquely identify each record in Snowflake.
- CDC SQL Server, MySQL, and PostgreSQL: Added the new stream staleness prevention mechanism to the connector.
- Jira: Fixed an incorrect merge query in the Jira connector.

## April 1, 2026

### AWS Data Plane Agent 1.33.0

- Upgraded to AWS EKS 1.35.
- Added the EKS kube-proxy add-on for automated, managed upgrades of networking components.
- Improved auto-healing when EKS node groups are down or offline for extended periods.
- Improved cost efficiency of telemetry collection by ignoring low-value metrics.

## March 31, 2026

### AWS Data Plane Agent 1.31.3

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.24.1

- Security patches and dependency upgrades.

### Control Plane Core 0.108.2

- Security patches and dependency upgrades.
- Fixed Oracle Connector License syncing for accounts with renamed organizations.

### Data Plane Service 0.108.2

- Security patches and dependency upgrades.

## March 30, 2026

### Runtime Server 2026.3.27.21

- Added `isValidDate` and `isValidInstant` Expression Language functions.
- Fixed inherited parameter context preservation during `KEEP_EXISTING` versioned flow deployment.
- **Behavior change:** When upgrading a running versioned flow to a new version, new components added in the new version are automatically started.

### Runtime Extensions 2026.3.27.21

- AWS: Fixed AWS connection pool shutdown on EKS with STS credential refresh.
- Google Drive: Reverted to correct default scopes in Google Drive components, with a new property to use the Google Cloud Platform scope when using Workload Identity Federation with impersonation.
- Kinesis: Handled `ResourceNotFoundException` in `ConsumeKinesis` when shards are not found or removed.
- Oracle: Added support for LCR positions V1 and separate connection and XStream attach, adding support for 12.1 and 12.0.
- Dataverse: Unknown Dataverse attribute types fall back to STRING.
- Salesforce: Fixed Salesforce formula field translation producing invalid SQL for date arithmetic.
- Snowflake: Fixed `PublishSnowpipeStreaming` skipping FlowFiles after pipe recreation due to a stale offset.
- Dataverse: Added a parameter to configure maximum fetched column size in `FetchMicrosoftDataverseTable`.
- Dataverse: Added table-level removal to the Dataverse connector.
- Snowflake: Fixed Workload Identity Federation token header format for Snowpipe Streaming 2.

### Connectors 2026.3.26.19

- CDC database connectors: Added metrics collection for observability dashboards.
- CDC SQL Server: Switched from Snowpipe Streaming v1 to v2.

## March 27, 2026

### AWS Data Plane Agent 1.31.2

- Replaced Ingress-Nginx with Openflow Ingress Controller.
- Switched TLS certificate validation for Snowflake managed ingress from HTTP-01 to DNS-01. This introduces new network requirements for BYOC deployments using Snowflake managed ingress. For more information, see [Set up Openflow - BYOC](/user-guide/data-integration/openflow/setup-openflow-byoc#prerequisites-for-byo-vpc-existing-vpc).
- Fixed an issue with load balancer security group rules when multiple deployments share the same private security group.
- Security patches and dependency upgrades.
- Improved support for adding many Runtimes to a Deployment at once.
- Removed the need for ingress on port 80. All Deployment and Runtime ingress uses port 443.

### SPCS Data Plane Agent 1.24.0

- Security patches and dependency upgrades.

### Control Plane Core 0.108.0

- Security patches and dependency upgrades.
- Improved handling for users with large sets of roles when they need to provide this list of roles for creating and managing resources.
- Salesforce Bulk API connector is now generally available (GA).

### Control Plane UI 0.74.0

- Upgraded to Stellar 0.28.0.
- The Create Runtime and EAIs dialog can open while EAIs are still loading.

### Data Plane Service 0.108.0

- Security patches and dependency upgrades.

### Openflow Runtime Gateway 2026.3.25.14

- Security patches and dependency upgrades.

## March 24, 2026

### Runtime Server 2026.3.24.18

- Improved layout of vertical space in the Runtime UI for longer lists of tables and schemas.

### Runtime Extensions 2026.3.24.20

- SQL Server: CDC components are now generally available (GA).
- Oracle: Fixed `TIMESTAMPTZ` mapping for named time zones.
- Added processors to support Snowpipe Streaming v2 in CDC database connectors.
- Improved `UpdateSnowflakeTable` caching and query batching for better performance.

### Connectors 2026.3.24.18

- CDC database connectors: Added metrics collection for observability dashboards.
- MySQL: Switched CDC connector from Snowpipe Streaming v1 to v2.
- PostgreSQL: Switched CDC connector from Snowpipe Streaming v1 to v2.
- Salesforce: Salesforce Bulk API connector is now generally available (GA) and includes a parameter to control warehouse cost optimization.

## March 20, 2026

### Control Plane Core 0.107.1

- Improved role picker for users with a large number of available roles.

### Runtime Server 2026.3.19.18

- Fixed Content Repository defragmentation.
- Improved reloading behavior for Scripted Record Reader and Writer processors.

### Runtime Extensions 2026.3.19.20

- PostgreSQL and MySQL: Set explicit field sizes for `VARCHAR` and `BINARY` columns to support larger values.
- PostgreSQL: Fixed cursor-based fetching by disabling `autoCommit` to prevent out-of-memory errors on large rows.
- Salesforce: Salesforce Bulk API components are now generally available (GA).
- Salesforce: Fixed Salesforce Upsert Lookup failing when field values contain a `+` sign.
- SQL Server: Improved handling of source database failover to prevent table sync failures.
- SQL Server: Improved snapshot performance for clustered and partitioned tables.

### Connectors 2026.3.19.15

- Dataverse: Added Table State Service to the Dataverse connector flow.
- Oracle: Parallelized Snowpipe Streaming v1 snapshot by primary key for improved performance.
- Slack: Added option to ignore channels from historical load in the Slack connector.

## March 17, 2026

### AWS Data Plane Agent 1.30.0

- Added support for recovering a deployment after Snowflake organization or account rename via an `update-account.sh` script.
- Improved Runtime metrics collection for larger data flows and Connectors handling large numbers of tables.
- Preparing for dedicated Openflow Ingress Controller to replace Nginx for BYOC runtime traffic.
- Added memory limiter and metrics routing in the OTEL collector for stability and separate pipelines.
- Security patches and dependency upgrades, including OTEL Collector 0.146.1.

### SPCS Data Plane Agent 1.23.0

- Improved Runtime metrics collection for larger data flows and Connectors handling large numbers of tables.
- Security patches and dependency upgrades.

### Control Plane UI 0.73.0

- Upgraded to Stellar icons.
- Fixed a condition that could have prevented the splash screen from hiding when an unhandled error occurs.

### Control Plane Core 0.107.0

- Reliability improvements for Deployments when an account or organization is renamed.

### Data Plane Service 0.107.0

- Security patches and dependency upgrades.

### Runtime Operator 0.57.0

- Security patches and dependency upgrades.

### Openflow Ingress Controller 2026.3.16-17

- Security patches and dependency upgrades.
- Preparing for replacement of Nginx as the ingress controller for BYOC runtime traffic.

### Runtime Server 2026.3.17.13

- New Runtime UI 0.68.0.
- Fixed splash screen which may stay visible under specific conditions.
- Improved content viewer to improve MIME type support.
- Track Content and truncate large resource claims in FileSystemRepository.
- Performance improvements for OpenTelemetry data collection.

### Runtime Extensions 2026.3.17.13

- Updated log configuration to capture INFO level logs for DescribeSFDCObject processor.
- Added Session Header handling to Snowpipe Streaming 2.
- Reduced default batch size and handle query timeout for SQL Server table name fetching.
- Kinesis: Significantly improved the `ConsumeKinesis` processor, removing use of the Kinesis Client Library.
- MySQL: Fixed `NullPointerException` in `CaptureChangeMySQL.disconnectBinlogClient` when `tableMapStore` is `null`.
- MySQL: Added TLS support for JDBC in `CaptureChangeMySQL`.
- SQL Server: Fixed `VARCHAR/NVARCHAR` sorting issue that may cause duplicate rows during batched paging.
- SQL Server: Reduced default batch size and improved query timeout handling table name fetching.
- Added `MultiDatabaseRouteOnSnowflakeParameter` and `MultiDatabaseExitRouteOnSnowflakeParameter` processors.
- Added `GetActiveSnowflakeStreams` processor for stream staleness prevention.

## March 13, 2026

### Control Plane Core 0.106.0

- Oracle connector is now generally available (GA).
- Registered preview of new PostgreSQL CDC SOM connector in the control plane catalog.
- Added data plane configuration options for CDC Snowpipe Streaming v2 rollout across MySQL, PostgreSQL, SQL Server, and Oracle connectors.

## March 12, 2026

### Runtime Server 2026.3.12.13

- Fixed 409 Conflict in Azure DevOps and Bitbucket flow registry clients for multiple Flows with shared branch.
- Fixed Flow Comparison showing changes for nested child components when using nesting flow versioning.

### Runtime Extensions 2026.3.12.15

- Iceberg: Added Storage Class to S3FileIOProvider.
- Salesforce: Use FQN database/schema for Salesforce Merge queries.
- Salesforce: Improved Salesforce formula parsing and logging.
- Salesforce: Fixed ListSFDCObjects becoming invalid after upgrade with dynamic relationships.
- MySQL: Escalate binlog communication failure log from WARN to ERROR.

### Connectors 2026.3.12.15

- Salesforce: Use FQN database/schema for Salesforce Merge queries.
- Salesforce: Do not emit bulletin on suspend warehouse attempts.

## March 11, 2026

### Runtime Server 2026.3.10.21

- New Runtime UI 0.67.0.
- Fixed flicker of overlapping connection warning in connector canvas.
- Aligned reusable canvas renderers for borders around PGs and RPGs.
- Fixed support for floating point numbers in connection flow file expiration.
- Restored special treatment of trigger serially processors (no concurrent tasks).

### Runtime Extensions 2026.3.10.20

- AWS Secrets Manager Parameter Provider now supports plain text secrets.
- ListS3: Fixed V1 pagination failing when delimiter is not set, which caused an infinite loop.
- MultiDatabaseFetchTableSnapshot: Added FlowFile size limiting.
- Slack: ConsumeSlackHistory now has an option to ignore channels from historical load.
- MySQL: Fixed PutSnowpipeStreaming storing JSON in VARIANT columns as strings by directly writing JSON records in CaptureChangeMySQL.
- Dataverse: Added `SNOWFLAKE_ID` column to the schema.
- Snowpipe Streaming: Improved channel error handling in PublishSnowpipeStreaming.
- Snowpipe Streaming v2: Fixed error when streaming `timestamp_tz` with seconds in offset.
- CDC Databases: Fixed tables transitioning to FAILED during snapshot load by adding buffer for lineageStartDate comparison.

### Connectors 2026.3.10.20

- CDC SQL Server: Added Oversized Value Strategy parameter.
- Salesforce Bulk API: Added initial support for formulas.
- Salesforce Bulk API: Warehouse suspension now occurs immediately after all merge queries are executed.

## March 6, 2026

### Runtime Extensions 2026.3.6.12

- UpdateSnowflakeView: Added support for raw SQL.
- PostgreSQL: Fixed PutSnowpipeStreaming storing JSON in VARIANT columns as strings by directly writing JSON records in CaptureChangePostgreSQL and FetchTableSnapshot.
- HubSpot: Added missing CRM object types and fixed API compatibility.
- CDC Oracle: Fixed partitioned tables support during snapshot.
- Snowpipe Streaming v1: Fixed empty FlowFile handling in PutSnowpipeStreaming when configured to use exactly-once delivery.

## March 5, 2026

### AWS Data Plane Agent 1.26.0

- Security patches and dependency upgrades.

### SPCS Data Plane Agent 1.20.0

- Security patches and dependency upgrades.
- Added per-connector error metrics, improving speed and reliability of the Openflow Observability dashboard.

### Control Plane UI 0.72.0

- Introduced a Connector listing for managing Connector Snowflake Objects (hidden by a feature flag until verified and ready).
- Updated the Connector installation process for Connector Snowflake Objects (hidden by a feature flag until verified and ready).
- Added MongoDB Connector Definition icon.
- Updated the Oracle Connector terms dialog to account for the new independent (BYOL) Oracle connector.
- Updated the user-facing action for “Rename” to “Set display name”.

### Control Plane Core 0.105.0

- Snowflake deployments can now heal from `UPGRADE_FAILED` state if they report a healthy status and version.
- Added MongoDB connector flow.
- Added support for `OPENFLOW_INGRESS_NAME` parameter when creating the URL to access Snowflake Deployments.

### Data Plane Service 0.105.0

- **Behavior change:** Runtime Python processor properties are now set based on Runtime node size (Small: disabled, Medium: <=2, Large: <=4).
- Security patches and dependency upgrades.

### Runtime Operator 0.56.0

- **Behavior change:** Python processors are now disabled by default to improve Runtime stability. Python processor usage is controlled by Runtime size (Small: disallowed, Medium: <=2, Large: <=4).
- Security patches and dependency upgrades.

## March 3, 2026

### AWS Data Plane Agent 1.25.0

- Reduced downtime for Openflow Runtimes when upgrading the AMI for BYOC Deployments.
- Added support for upcoming EKS 1.35 upgrade, though BYOC is still using EKS 1.34.

### Runtime Server 2026.3.4.15

- Expression Language: Added `compactDelimitedList()` and `trimDelimitedList()` functions.
- New Runtime UI 0.66.0.
- Hidden environmental changes in show/revert local changes.
- Connections now avoid overlapping, and warnings are shown for existing overlaps.

### Runtime Extensions 2026.3.4.16

- Snowpipe Streaming: Added optional Role property.
- CDC Databases: Fixed JSON column filtering in incremental load.
- CDC Databases: Fixed `clearSession()` removing already-transferred FlowFiles in FetchTableSnapshot.
- CDC Databases: Fixed `SEEN_AT` value being interpreted as seconds instead of milliseconds in incremental mode.
- CDC Databases: Minimized the risk of filling up the waiting queue in EnforceOrder processor.
- CDC Databases: Added “Oversized Value Strategy” to MultiDatabaseFetchTableSnapshot.
- CDC Oracle: Fixed verification in CaptureChangeOracle.
- CDC SQL Server: Added “Oversized Value Strategy” to MultiDatabaseCaptureChangeSqlServer processor.
- CDC SQL Server: Fixed DESC primary key handling in MultidatabaseFetchTableSnapshot.
- Salesforce: Fixed two bulletins in SubmitQueryJob for non-supported objects.
- Snowpipe Streaming: Added “Disabled” option for Offset Token Resolution in PublishSnowpipeStreaming.
- Snowpipe Streaming: Added channel error message on invalid rows log.

### Connectors 2026.3.4.15

- Added customer-facing metrics for MySQL connectors.
- Added customer-facing metrics for PostgreSQL connectors.
- Added customer-facing metrics for Oracle connectors.
- Confluence: Fixed user emails with quotes breaking the connector.
- Salesforce Bulk API: Added WaitForBulkJobs for warehouse usage cost optimization.

## February 26, 2026

### AWS Data Plane Agent 1.24.0

- Improved upgrade speed and reliability from EKS 1.32 to 1.34, fixing the temporary “Upgrade Failed” status for BYOC and BYO-VPC deployments.

### Runtime Server 2026.2.26.15

- Expression Language: Added `unique()` function for removing duplicates from delimited strings.

### Runtime Extensions 2026.2.26.16

- CDC Oracle: Added configurable starting position in CaptureChangeOracle to control where CDC begins reading.
- CDC Oracle: Added SSL/TLS connection support for CaptureChangeOracle.
- CDC Oracle: Removed preview tags from multi-database Oracle CDC processors (now generally available).
- CDC SQL Server: Fixed ChangeTrackingPosition parsing.
- CDC Databases: Removed stale entries from IncrementGroupAttribute processor to prevent unbounded state growth.
- Salesforce Bulk API: Fixed Merge Query failing when containing reserved keywords.
- Salesforce Bulk API: Moved row deduplication in the Merge Query to fix an error and remove the need for the pre-SQL query DELETE.
- Salesforce: Populated `sErrorMessage` when duplicate error occurs in `UpsertSFDCObjects` processor.

### Connectors 2026.2.26.15

- CDC Oracle: Added SSL/TLS connection support in Oracle connector.
- CDC Oracle: Added schema name mapping in Oracle connector.
- CDC Oracle: Parameterized starting position properties in Oracle connector.
- CDC Oracle: Fixed missing log in concurrent snapshot.
- Salesforce Bulk API: Ignore changes on not null constraints to prevent ingestion failures.

## February 25, 2026

### Runtime Server 2026.2.24.16

- Security patches and dependency upgrades.
- Improved observability for Connectors and custom groovy scripts.

### Runtime Extensions 2026.2.24.20

- Salesforce Bulk API: Added SubmitDeleteJob processor to delete data using Bulk API.
- Snowpipe Streaming: Added PublishSnowpipeStreaming processor.
- CDC SQL Server: MultiDatabaseCaptureChangeSqlServer now has parameterized concurrency level.
- CDC Oracle: Fixed CaptureChangeOracle processor blocking during license validation.
- CDC Oracle: Added source state verification in CaptureChangeOracle to detect source database issues.
- CDC PostgreSQL: Added support for enum primary key in PostgreSQL.
- CDC PostgreSQL: Map PostgreSQL `DOUBLE PRECISION` and `MONEY` types to `RecordFieldType.DOUBLE`.
- Snowpipe Streaming v2: Added Snowflake Managed Authentication to PutSnowpipeStreaming2.
- CDC PostgreSQL: Added Password Provider support to CaptureChangePostgreSQL, which gives support for AWS IAM Authentication with AWS RDS.

### Connectors 2026.2.24.20

- Salesforce Bulk API: Added `CLUSTER BY ("ID")` on table creation for better query performance.
- Salesforce Bulk API: Disabled NOT NULL constraints on Alter Table processors to prevent ingestion failures.
- Salesforce Bulk API: Added description for ‘Enable Journal Tables’ parameter.
- Slack: Connector performance optimizations.
- CDC SQL Server: Fixed EnforceOrder processor being triggered every second instead of on flow file arrival.

## February 20, 2026

### AWS Data Plane Agent 1.23.0

- Fixed CloudFormation template formatting that could cause false drift detection by Terraform.
- Fixed a rare issue with custom ingress and PrivateLink where EKS control plane nodes couldn’t communicate with worker nodes.

### Control Plane UI 0.70.0

- Runtime diagnostic bundles are now sorted consistently.

### Control Plane Core 0.104.0

- Deployments and runtimes remain accessible after an organization or account name change.
- Removed the temporary restriction that limited Snowflake deployment upgrades to deployment owners whose active role matched the deployment owner role.

### Data Plane Service 0.104.0

- Deployments and runtimes remain accessible after an organization or account name change.

### Runtime Server 2026.2.19.16

- Fixed an issue where the flow version changed unexpectedly when the flow contains a ghosted parameter provider.
- New Runtime UI 0.65.0.
- The provenance lineage view now displays the component type alongside the event type.
- Diagnostic bundles are now sorted and ordered consistently.

### Runtime Extensions 2026.2.19.20

- Azure: Added support for Azure federated identity credentials.
- Google Ads: GetGoogleAdsReport now supports batch ingestion with configurable date range batching.
- CDC Oracle: Fixed ALTER TABLE parsing for integer-type columns (INT, SMALLINT, INTEGER, DEC, DECIMAL, NUMERIC) that incorrectly defaulted the scale to 19 instead of 0 when precision wasn’t specified.
- Fixed S3 processors using the global endpoint for `us-east-1`.
- Fixed an error in DBCPConnectionPool when a dynamic property has a null value.
- Kafka: ConsumeKafka now includes a `kafka.timestamp` attribute on FlowFiles emitted with the `Record` processing strategy.
- Kinesis: ConsumeKinesis now supports a `Demarcator` processing strategy.
- Snowpipe Streaming v1: PutSnowpipeStreaming now includes a `Binary Encoding Format` property for HEX binary string data.
- CDC SQL Server: MultiDatabaseCaptureChangeSqlServer now uses dynamic backoff when there are no new changes.
- CDC Multi-Database: MultiDatabaseFetchTableSnapshot can now run multiple select statements concurrently.
- CDC SQL Server: Fixed an ingestion failure when a table is re-added with a different schema.
- CDC Oracle: Fixed handling of license changes in a duplicated database.
- CDC Databases: Improved error handling for DML operations in the EnrichCdcStream and MultiDatabaseEnrichCdcStream processors.
- SharePoint: Fixed file path decoding for folders containing percent signs.
- CDC Databases: Warnings are now logged when oversized values are set to null, making it easier to identify data truncation.
- CDC Databases: Added a `CLEARING_FLOWFILE_FAILED` failure reason for table state tracking.
- **Behavior change:** Removed the Vectara, Pinecone, RAG evaluation, Milvus, and Cohere bundles.

### Connectors 2026.2.19.20

- CDC Oracle: The default snapshot fetching strategy is now `CONCURRENT_BY_ROWID` instead of `SEQUENTIAL_BY_PRIMARY_KEY`, improving snapshot performance.
- CDC SQL Server: Added customer-facing metrics for the SQL Server multi-database connector.
- Slack: Thread broadcast replies are now filtered from Slack collection to prevent duplicate messages.
- Salesforce Bulk API: The staging table is now truncated instead of deleted, preventing channel invalidation errors with Snowpipe Streaming.
- Salesforce Bulk API: Object filters are no longer case-sensitive.
- Salesforce Bulk API: Merge queries are no longer executed when no data has been captured.
- Salesforce Bulk API: Added an `Enable Journal Tables` parameter (default: false) that creates a `JOURNAL_Object` table where data changes are appended.
- CDC SQL Server: Snapshots now use multiple channels per table to improve throughput.
- CDC PostgreSQL: The oversized value strategy is now configurable in the PostgreSQL connector.

## February 13, 2026

### AWS Data Plane Agent 1.20.0

- Fixed an upgrade issue for older BYOC deployments where permissions failures occurred for tags on IAM OpenID Connect providers.
- BYOC deployments now more clearly report their `Upgrading` status.

## February 11, 2026

### Control Plane Core 0.102.0

- BYOC deployments now automatically restore access to runtimes when their AWS load balancers are recreated with a new DNS.
- Improved upgrade reliability for deployments and runtimes.

### Openflow Runtime Gateway 2026.2.10.21

- Fixed connector installation failures in Snowflake deployments with PrivateLink enabled.

### AWS Data Plane Agent 1.19.0

- Fixed an upgrade issue for older BYOC deployments caused by an `eks:ListTagsForResource` permissions failure.

### Runtime Server 2026.2.10.18

- Python: Fixed an issue where NAR deletion could block indefinitely while a Python processor was initializing.
- Fixed Parameter Provider version fallback when importing a flow.
- Fixed Parameter Context binding for new process groups during version upgrades.

### Runtime Extensions 2026.2.11.9

- Kafka: Fixed an issue where ConsumeKafka could create duplicate messages during a consumer group rebalance.
- Parquet: Fixed a ParquetReader error (`ClassCastException`) for `java.time` logical types.
- MongoDB: Added components for the upcoming private preview of the MongoDB CDC connector.
- Slack: Fixed duplicate messages caused by thread broadcast replies.
- MySQL: Added an oversized data property to the CaptureChangeMySQL processor.
- MySQL & PostgreSQL: Fixed FetchTableSnapshot incorrectly flagging interim FlowFiles as the final snapshot.
- MySQL & PostgreSQL: You can now configure how values larger than 16 MB are handled when they exceed the supported limit.
- Confluence Data Center: Added support for the export page permission.

### Connectors 2026.2.10.18

- Box: Removed the concurrency limit on stage inserts, improving overall performance.
- MultiDB MS SQL Server: Added schema name mapping.

## February 6, 2026

### Runtime Operator 0.54.0

- Fixed asset synchronization in runtimes when parameter providers are used.

### AWS Data Plane Agent 1.18.0

- Fixed an issue where migrating secrets during an upgrade caused failures for AWS deployments between versions 0.55.0 and 1.1.0.

## February 4, 2026

### Runtime Server 2026.2.3.19

- Python: Fixed an issue where imported properties couldn’t be used as `PropertyDependency` parameters in Python processors.
- Records: Added timestamp truncation support in the RecordPath DSL.
- New Runtime UI 0.64.0.

### Runtime Extensions 2026.2.4.10

- Iceberg: Added `Endpoint URL` and `Path Style Access` properties to the S3 FileIO Iceberg Provider.
- Avro: Added a `Fast Reader Enabled` property to the Avro Reader.
- CDC Databases: MultiDatabaseFetchTableSnapshot now numbers outgoing FlowFiles with a 1-based `chunk.index` attribute.
- CDC Databases: The EnrichCdcStream and MultiDatabaseEnrichCdcStream processors now write `min(seenAt)` to FlowFile attributes.
- CDC Databases: FlowFile attributes now include the number of rows inserted and updated during journal merge.
- CDC Oracle: Oracle DML/DDL FlowFiles now include index attributes, consistent with other CDC database components.
- CDC MySQL: Fixed replication failures for zero-date datetime values (such as 0000-00-00) by aligning snapshot and CDC mapping.
- Salesforce Bulk API: Base64 fields (Blobs) are now automatically skipped for synced objects because this type isn’t supported by the Bulk API.

### Connectors 2026.2.3.18

- Kafka: New Kafka to Snowflake connector with Kafka OAuth authentication support.
- CDC Databases: Non-CDC processors in CDC connectors now include a table state change reason.
- Salesforce Bulk API: Reduced the default `Max Batch Size` in PutSnowpipeStreaming to lower memory pressure for records with large fields.
- Salesforce Bulk API: Added a parameter to disable incremental offloading, allowing full object syncs each execution to account for formula fields.
- Salesforce Bulk API: Added support for non-Bulk API compatible objects such as Knowledge data.

## February 3, 2026

### Control Plane Core 0.101.2

- Temporarily restricting Snowflake deployment upgrades to users whose active role matches the deployment owner role until a related issue is resolved.

## February 2, 2026

### Control Plane Core 0.101.1

- Temporarily limiting Snowflake deployment upgrades to the deployment owner while an issue preventing roles with `OPERATE` privilege from upgrading is resolved.

## January 30, 2026

### Control Plane UI 0.69.0

- Fixed an issue where some actions weren’t reevaluated on the current page after an active role change.
- BYOC deployments running the latest version now show their current status while processing actions like creating, upgrading, and deleting, including reporting failures when they occur.
- Added a `Download validator` button to the deployment creation dialog.

### Control Plane Core 0.101.0

- Fixed an issue where Snowflake deployments briefly showed a `Not Healthy` status while creating, just before becoming active.
- BYOC deployments running the latest version now show their current status while processing actions like creating, upgrading, and deleting, including reporting failures when they occur.
- Improved the logic for showing the Private Link option when creating SPCS deployments to avoid failures when the option isn’t fully supported.
- Added an API to generate and download CloudFormation templates for BYOC and BYO-VPC validators.

### Data Plane Service 0.101.0

- Fixed runtime creation on newly active Snowflake deployments. Previously, the latest available runtime versions weren’t always used.

### AWS Data Plane Agent 1.16.0

- Snowflake-hosted container images are now pulled directly from Snowflake registries into the deployment EC2 agent host and EKS cluster. Upgrade existing Openflow runtimes to switch entirely to Snowflake-hosted images.
- The agent now reports its current status to Openflow while processing user-requested actions, so it can be reflected in the Control Plane UI.
- Security patches and dependency upgrades.
- Added quick validation tools for BYOC and BYO-VPC deployments that report common errors to resolve before installing a full Openflow cluster.
- Improved reliability of deployment upgrades by automatically resolving issues where services were blocked from starting.
- Improved reliability of deleting deployments that had been upgraded multiple times.

### Runtime Server 2026.1.29.22

- Upgraded JDK to 21.0.10.
- Upgraded Apache NiFi API to 2.6.0, adding support for the `Record Gauge` method in ProcessSession.

### Runtime Extensions 2026.1.29.23

- Added the UpdateGauge processor with configurable `Gauge Name` and `Gauge Value` recording.
- Improved JSON Schema validation in GenerateJSON to address potential edge cases for nested fields.
- Added the PutIcebergRecord processor and Iceberg REST Catalog controller services, supporting both AWS and Azure storage FileIO providers.
- Deprecated the PutIcebergTable processor in favor of PutIcebergRecord.

## January 23, 2026

### Runtime Server 2026.1.22.19

- Resolved an issue where simultaneous commits to a Git-based Flow Registry Client could cause one user’s changes to overwrite another’s.
- New Runtime UI 0.63.0.

### Runtime Extensions 2026.1.22.19

- Salesforce Bulk API: Fixed an edge case where the initial snapshot might not create the destination table as expected.
- BigQuery: Processor properties now reference FlowFile attributes, making it easier to understand component behavior.
- Snowpipe Streaming v2: PutSnowpipeStreaming2 now tracks request IDs and automatically terminates empty relationships.
- CDC SQL Server: You can now set a maximum FlowFile size in CaptureChangeSQLServer.
- Jira: Components now include a verification feature to confirm that your configuration is correct.
- Confluence: Components now include a verification feature to confirm that your configuration is correct.

## January 21, 2026

### Runtime Server 2026.1.20.19

- You can now configure custom SSL certificates in GitHub and GitLab Flow Registry Clients.

### Runtime Extensions 2026.1.20.21

- Enhanced PerformSnowflakeCortexOCR with page splitting and filtering features.
- BigQuery: Fixed time travel timestamp handling in TriggerBigQueryCdcOnState processor.
- Jira: Better handling of API rate limiting.
- CDC Oracle: You can now set a maximum FlowFile size in CaptureChangeOracle.
- CDC MySQL: Added logging in CaptureChangeMysql processor to log the retention period for binlog on start.
- Confluence: The connector can now ingest file attachments and embedded images.
- CDC MySQL and PostgreSQL: FetchTableSnapshot now includes partition chunk attributes to enable multi-channel streaming.

### Connectors 2026.1.20.18

- All Connectors: The default Snowflake Authentication Strategy is now SNOWFLAKE\_MANAGED, a token-based method that works in both SPCS and BYOC deployments.
- Salesforce Bulk API: Added new parameter, Initial Load Chunking. This option lets you split large initial data loads into time-based chunks (MONTHLY, QUARTERLY, YEARLY) to avoid timeouts and API limits.

  When set, the initial data load is split into multiple jobs based on the interval. On the first run for an object, the connector queries Salesforce to find the oldest record and uses that as the starting point. Each subsequent job queries the next time chunk until caught up to the current time.

  Once caught up, the processor continues with normal incremental offload behavior.
- Oracle: Initial snapshot loads can now run with multiple concurrent threads for faster performance.
- SharePoint: The connector now logs when it encounters and processes empty files.
- Confluence: A new connector version is available that does not fetch access control lists (ACLs).

## January 16, 2026

### Runtime Server 2026.1.15.20

- New Runtime UI 0.62.0.
- The copy button in the Bulletin tooltip has been moved so it’s always visible.

### Runtime Extensions 2026.1.15.20

- SQL: Added support for Pre-Queries and Post-Queries in PutDatabaseRecord processor.
- CDC PostgreSQL: You can now set a maximum FlowFile size in CaptureChangePostgreSQL.
- CDC PostgreSQL and MySQL: FlowFiles now include start.row.index and last.row.index attributes.
- CDC MySQL: CaptureChangeMySQL now reads the event position from the header instead of from the binlog client.
- CDC Connectors: Splitting FetchTableSnapshot output FlowFiles into chunks of MAX\_OUTPUT\_FLOWFILE\_SIZE size.
- Snowpipe Streaming: PutSnowpipeStreaming2 now has dedicated handling for empty FlowFiles.
- Salesforce Bulk API: Added support for Objects without SystemModStamp field.
- Salesforce Bulk API: You can now configure how the initial snapshot is split into time-based chunks.

### Connectors 2026.1.15.18

- Salesforce Bulk API: Added support for Objects with Tracking History enabled.
- Salesforce Bulk API: Added support for Objects without SystemModStamp field.
- CDC Connectors: Clearer log messages when a table enters a failed replication state.
- Google Ads: New “Login Customer ID” parameter lets you specify which manager account (MCC) to fetch reports for.
- Dataverse: The COPY GRANTS option is now applied to destination tables.

## January 15, 2026

### AWS Data Plane Agent 1.15.0

- Resolved an issue where some IAM policies were not deleted when a Deployment was deleted.

## January 14, 2026

### Runtime Server 2026.1.13.18

- Resolved an issue with how validation was triggered when Flow Registry Clients were configured.

### Runtime Extensions 2026.1.13.19

- Google Ads: The connector now works with manager accounts and their subaccounts.
- Oracle: Added new processors designed to accelerate initial snapshot loads.
- Snowpipe Streaming: PutSnowpipeStreaming2 now includes a counter for each destination.
- SQL: PutDatabaseRecord now uses setBytes binding for BINARY SQL types.

### Connectors 2026.1.13.16

- Slack: Improved handling of file attachments with Slack messages.
- Unstructured Connectors: Resolved Null Pointer Exceptions that occurred when parameters were left empty.
- Google Drive: You can now specify multiple folders by using a comma-separated list in the “Folder Name” parameter.
- Google Drive: New Simple Ingest and Cortex connectors that don’t require domain-wide delegation.
- Streaming Destination Modules: PutSnowpipeStreaming now limits channel concurrency for streaming destinations.

## January 12, 2026

### Control Plane UI 0.68.0

- You no longer need OWNERSHIP privilege on the Snowflake Role when configuring BYOC and SPCS Runtimes.
- You no longer need CREATE USER privilege to create a BYOC Runtime.
- **Behavior change:** Starting with AWS Data Plane Agent 0.37.0, you must specify a Snowflake Role when creating a Runtime.

## January 8, 2026

### Control Plane UI 0.67.0

- The Deployment details dialog now correctly shows Private Link and End User Auth over Private Link settings.
- The SAP connector card now displays an updated icon.
- The Runtime and Deployment details dialogs now display the SQL name when available.
- The Create Runtime dialog now requires a Snowflake role. It no longer requires CREATE USER privilege.

### Data Plane Service 0.98.0

- The system now polls less frequently for new Runtime versions, reducing query costs.
- Runtime Upgrades are now more reliable because all related components are discovered and upgraded together.

### AWS Data Plane Agent 1.13.0

- Resolved an upgrade failure affecting older Deployments that pulled helm charts from AWS OCI Repository.

### SPCS Data Plane Agent 1.11.0

- The deployment creation sequence has been optimized to reduce wait time.

## January 6, 2026

### Runtime Server 2026.1.5.14

- When you clear bulletins on a process group, bulletins for its scoped controller services are also cleared.
- Registry Clients no longer log confusing WARN messages when you commit the first version of a flow.

### Runtime Extensions 2026.1.5.19

- Oracle: Archive logs are now properly removed even when database traffic isn’t captured by XStream Out server.
- JIRA: Resolved a resource leak triggered by certain HTTP error codes and improved log messages.
- Azure components: Fixed NoClassDefFoundError: io/netty/handler/codec/quic/Quic.
- Kafka: The verification process is improved and now returns information about the Kafka Connection Controller Service.
- MS SQL Server: Database names with special characters are now properly quoted when available tables are fetched.

### Connectors 2026.1.5.13

- All Database CDC Connectors: The snapshot completion log now shows the correct total number of rows ingested.
- All Unstructured Connectors: The Cortex service name parameter is now correctly applied to documents.
- MySQL & PostgreSQL: You can now configure concurrency settings for Snapshot loads.
- JIRA: Performance is improved by reducing small FlowFiles and batching data sent via Snowpipe Streaming.
- Google Drive: Inserts via Snowpipe Streaming can now run in parallel instead of sequentially.

## December 19, 2025

### Runtime Oracle Extensions 2025.12.19.8

- Fixed an issue validating Oracle licenses that prevented the OracleCapture processor from starting.
- Improved change detection for large schemas.

## December 17, 2025

### Runtime Server 2025.12.16.19

- Improved how invalid controller services are handled when you enable or disable them.
- Included Registry Clients in the Runtime documentation.

### Runtime Extensions 2025.12.16.19

- PostgreSQL: Fixed ordering of composite key columns.

### Connectors 2025.12.16.19

- Salesforce Bulk API: Added a new parameter to control case sensitivity for object identifiers created in Snowflake. By default, column names remain case sensitive for backward compatibility. This default may change at public preview or general availability.
- Confluence Data Center: New connector to integrate with Confluence Data Center edition.

## December 16, 2025

### AWS Data Plane Agent 1.12.0

- Fixed an issue where BYOC deployment upgrades failed due to a mismatch between the machine image and Kubernetes cluster versions.
- Fixed an issue where BYOC deployment upgrades failed with the error message “OCI Registry Login Failed”.

## December 11, 2025

### Control Plane Core 0.95.0

- Fixed an issue where the Runtime Run As Role couldn’t be set for roles containing Snowflake-restricted characters, such as hyphens.

### Runtime Server 2025.12.11.21

- Improved behavior when enabling controller services that are invalid and shouldn’t be enabled.
- New Runtime UI 0.59.0.
- Registry clients now support property verification.

### Runtime Extensions 2025.12.11.21

- AWS Secrets Manager: Parameter Provider now considers non-string values as valid parameters.
- RenameRecordField processor now properly handles multiple records per FlowFile.
- Kinesis: Fixed an issue where the ConsumeKinesis processor throttled new records even when buffers were empty.
- Snowflake: Added a default network timeout to the Snowflake Connection Service.
- Confluence: Fixed handling of page deletion.
- Confluence Data Center: Fixed the HTTP response decoder for the client.
- MySQL: Improved logging for table mapping when consuming binlog events.
- CDC Databases Connectors: Observability dashboards now display the failure reason when a table’s replication status changes to failed.

### Connectors 2025.12.11.18

- SQL Server: Exposed new parameters (Re-read Tables in State and Starting Change Tracking Position) for starting position.
- Oracle: Set CASE\_INSENSITIVE as the default for created Snowflake objects.
- Jira: Added support for App Forge authentication method.
- Confluence: Added support for App Forge authentication method.
- Oracle: Fixed missing service name in XStream URL in default parameter values.
- Oracle: Added support for internationalization.
- Unstructured Connectors: Added a parameter to specify the Cortex Search Service name.
- Slack Connectors: Added a parameter to control whether user names are resolved.

## December 9, 2025

### Control Plane Core 0.94.0

- Added support for accessing and using Openflow with an organization or account that has been renamed.

## December 8, 2025

### AWS Data Plane Agent 1.11.0

- Fixed issue upgrading older deployments with non-critical “inconsistent result after apply” error message.

## December 5, 2025

### Runtime Server 2025.12.4.19

- New Runtime UI 0.58.0.
- Added new action to clear bulletins.
- Improved error handling when launching the Status History dialog.

### Runtime Extensions 2025.12.4.19

- Kinesis: Fixed checkpoint committed records in ConsumeKinesis that could previously cause data loss.
- PostgreSQL: Fixed issue where CaptureChangePostgreSQL ignored events when data was loaded via COPY FROM STDIN.

### Connectors 2025.12.4.17

- CDC SQL Server MultiDB: Added and exposed support for case sensitivity for created Snowflake objects.

## December 3, 2025

### AWS Data Plane Agent 1.10.0

- Added support for encrypting EBS volumes across the entire Openflow Deployment.

### SPCS Data Plane Agent 1.9.0

- Snowflake Deployments encountering internal certificate authority mismatch issues are now auto-healed on upgrade.

### Control Plane Core 0.93.0

- Retained visibility and use of resources when an account name or organization is changed.
- Improved resource utilization efficiency for Small size runtimes in Snowflake Deployments, allowing 3 runtime pods per node instead of 2.
- Added Manage endpoints action for SPCS deployments (requires account parameter).
- Improved external access integration (EAI) list to only show those EAIs the user has access to when creating a runtime in a Snowflake Deployment.

### Data Plane Service 0.93.0

- Improved resiliency of automatic diagnostic bundling and cleanup behavior when a runtime fails to create.
- Added management capabilities for Openflow endpoints in a deployment accessible via new API methods.
- Extended wait time for runtime upgrade failures in SPCS deployments to avoid premature timeout and failure.

### Control Plane UI 0.65.0

- Added Manage endpoints action for SPCS deployments (requires account parameter).

### Data Plane UI 0.11.0

- Added Openflow endpoints management view for SPCS deployments (requires account parameter).

### Openflow Ingress Controller 2025.12.2-17

- Added support for routing to Openflow endpoints attached to Openflow runtimes.
- Fixed client IP address forwarding when evaluating Snowflake privileges for Openflow runtimes.
- Fixed request header propagation to support deployments with Private Link enabled.

### Runtime Server 2025.12.3.16

- Added support for discovering listen ports from Openflow runtime processors to provide users as available targets for Openflow endpoints.
- Controller Services: Fixed validation and enabling that could take too long and cause the runtime to not start.

### Runtime Extensions 2025.12.3.16

- Kinesis: Introduced Shared Throughput consumer in ConsumeKinesis and removed concurrency limits in the HTTP client.
- Kafka: Added support for specifying custom SASL Extensions.
- EventHub: Added support for OAuth authentication in EventHub processors.
- AWS RDS: Added support for AWS RDS IAM Authentication in the DBCP Connection Pool to access databases over JDBC.
- Listen\* Processors (Examples: ListenHTTP, HandleHttpRequest, ListenOTLP): Added support for new ListenComponent and ListenPortDefinition NiFi APIs to allow discovery of listen ports for use with Openflow endpoints.
- OpenflowRuntimeSSLContextProvider: Added new control service for use with Listen\* Processors to integrate with Openflow endpoints.
- Oracle: Fixed handling of case sensitivity on column names when using lower casing.
- Oracle: Fixed support for internationalization.
- MySQL: Fixed filtering of Azure-specific system tables.
- BigQuery: Added new components for the Google BigQuery Change Data Capture (CDC) connector.
- SQL Server: Added ability to choose the starting position when reading the stream.
- Confluence Data Center: Improved support for Audit Records ingestion.
- Confluence: Improved performance to retrieve Confluence page IDs.
- Confluence: Added support for Forge App authentication method.
- Google Drive: Improved recursive listing efficiency when listing the content of a drive.
- Slack: Fixed fetching information of users for large workspaces with a large number of users.

### Connectors 2025.12.3.15

- Google Drive: Fixed potential NullPointerException when Google Drive Folder parameter is not set.
- Slack: Added check to verify files have content before uploading to Snowflake.
- CDC PostgreSQL: Increased backpressure settings to better support large number of synced tables.
- Dataverse: Improved the query for the deletes in the Journal Table.

## December 2, 2025

### Control Plane Core 0.92.0

- Fixed a thread contention issue in Snowflake Deployments that could cause some Runtime actions triggered from Control Plane to time out and fail.

### Data Plane Service 0.92.0

- Fixed a thread contention issue in Snowflake Deployments that could cause some Runtime actions triggered from Control Plane to time out and fail.

### Openflow Ingress Controller 2025.11.20-18

- Added support for Programmatic Access Token authentication and authorization.

### Openflow Runtime Gateway 2025.11.19.22

- Added support for Programmatic Access Token authentication and authorization.

## November 21, 2025

### AWS Data Plane Agent 1.8.0

- Restores support for private Openflow BYOC Deployments by removing all dependencies on URLs outside of Snowflake and AWS, addressing an issue introduced in 1.6.0

### Control Plane Core 0.91.0

- Fixed a rare issue that prevented a Runtime from being activated after it had been suspended

### Data Plane Service 0.91.0

- Fixed an issue causing connector installations to fail on new Runtimes when bulletins are present

## November 20, 2025

### Runtime Server 2025.11.20.20

- Improved visibility of Runtime operations with new metrics for Connectors

### Runtime Extensions 2025.11.20.19

- New components to interact with SAP Business Data Cloud and mapping of CSNs into Snowflake Semantic Views
- CDC MySQL - Improved reliability by clearing out the table map prior to CDC reconnects
- CDC Databases - Fixed a potential deadlock issue with MergeSnowflakeJournalTable when “poll query result” is cleared during operation
- CDC MariaDB - Added support for MariaDB in the MySQL components
- CDC PostgreSQL - Added support for primary keys of type `numeric`

### Connectors 2025.11.20.17

- CDC Databases - Adjusted backpressure thresholds on some connections when processing a lot of data
- Salesforce - Gracefully handle scenarios where we insert duplicate rows in the staging table
- CDC Databases - Exposed parameter to enable private connectivity in the PutSnowpipeStreaming processor for data ingest
- CDC PostgreSQL - Adjusted yield duration on CaptureChangePostgreSQL to not overuse replication connections

## November 19, 2025

### Runtime Extensions 2025.11.18.22

- SQL Server - Performance improvement in Snapshot query
- Dataverse - Schemas are no longer filtered when no column filtering value is provided
- Telemetry - “Bytes Received” is now available for many Snowflake processors after fixing the file size for provenance events
- Azure components - Fix ConsumeAzureEventHub by excluding netty-codec-http3 dependency
- Google Cloud - Added support for Workload Identity Federation
- Azure Blob Storage - Added support for uploading files larger than 200 GB

### Connectors 2025.11.18.17

- Google Ads - Set the new Authentication Strategy property of the GCP Credentials Controller Service
- Multi Database SQL Server - Fix `source.table.fqn` value handling
- Salesforce - Add logging for successful sync operations to ease monitoring via the events table

### AWS Data Plane Agent 1.6.0

- Improves security by removing unused inbound ports on Load Balancers configured for “Custom Ingress.” You can further limit access with your own Security Group for these Openflow Deployments.
- Improves security and eased configuration of Runtimes with an optional Deployment-level IAM Role to securely access AWS resources like RDS, MSK, Kinesis, and S3. You can now attach IAM Policies to Openflow’s “NodeInstanceRole” that are granted to all Runtimes in that Openflow Deployment.
- Upgrades EKS Cluster from 1.32 to 1.34 for long-term maintenance and security patching
- Resolves an issue where restarting some EC2 nodes frequently caused the Openflow Deployment to freeze
- Security patches and upgrades to third party libraries

### SPCS Data Plane Agent 1.4.0

- A missing event table will no longer cause failure when creating an Openflow Snowflake Deployment.
- Fixed certificate based issues accessing Runtimes and deploying Connectors into Deployments older than 60 days
- Security patches and upgrades to third party libraries

### Control Plane UI 0.64.0

- Adding support for the new Cleaning Up Runtime state
- Adding support for terms accepted trial not started or active trial

### Control Plane Core 0.90.0

- If a Runtime fails to create, it will automatically generate a diagnostics bundle and clean up any partially created resources in the cluster.

### Data Plane Service 0.90.0

- If a Runtime fails to create, it will automatically generate a diagnostics bundle and clean up any partially created resources in the cluster.

### Openflow Ingress Controller 2025.11.12-18

- Security patches and upgrades to third party libraries

## November 15, 2025

### Runtime Extensions 2025.11.16.2

- Improved reliability for high volume deployments by relocating state tracking for replication position and journal versioning in CDC Connectors

## November 14, 2025

### Runtime Server 2025.11.14.17

- Easier debugging with an updated Bulletin Board that can expand stack traces
- Fixed bug when rendering Documentation for extensions that lack tags
- Viewing component state now supports showing 5,000 local entries and 5,000 cluster entries, up from 500 each

### Runtime Extensions 2025.11.14.17

- Reduced costs by removing the validation query in the Snowflake Connection Service

### Connectors 2025.11.14.14

- Google Drive and Google Sheet - Set the new Authentication Strategy property of the GCP Credentials Controller Service

## November 13, 2025

### Runtime Extensions 2025.11.13.19

- Added support for Web Identity authentication to AWS MSK IAM Connection Service in Kafka components
- Added support for Web Identity authentication to AWS Credentials Controller Service for all AWS components
- Added Flow Registry Client support for Bitbucket Data Center edition
- Fixed Worker ID generation in ConsumeKinesis and added provenance data
- Added support for nested paths in HashiCorpVaultParameterProvider
- Dataverse - Added retry-after mechanism
- Added Snowflake Secrets Parameter Provider
- CDC Database Connectors - Improved reliability and performance on state management
- JIRA - Enriched issues with email addresses
- HubSpot - Fixed handling of 414 error code responses while fetching objects

### Connectors 2025.11.12.21

- Dataverse - Add Column JSON Filtering parameter
- PostgreSQL - Added FIFO FlowFile prioritizer on queues in Postgres Snapshot Load
- MySQL - Expose parameter for the starting position of the replication
- Dataverse - Added updated\_at and deleted columns
- Salesforce - Switched the CSV Reader to RFC 4180
- Salesforce - Fixed configuration to capture soft deletes

## October 31, 2025

### AWS Data Plane Agent 1.1.0

- Security patches and upgrades to third party libraries

### SPCS Data Plane Agent 1.1.0

- Security patches and upgrades to third party libraries

### Control Plane Core 0.88.0

- Enable Openflow Oracle Connector in Snowflake Deployments

### Data Plane Service 0.88.0

- Security patches and upgrades to third party libraries

### Runtime Operator 0.45.0

- Security patches and upgrades to third party libraries

### Runtime Extensions 2025.10.31.13

- Improved reliability of high volume CDC Connectors

## October 30, 2025

### Runtime Extensions 2025.10.30.21

- CDC Database Connectors - New components for multi-databases support are now included in the runtime image
- JIRA - Added support for Forge App authentication method
- New OAuth2 controller service to get Snowflake issued JWTs for Workload Identity Federation

### Connectors 2025.10.30.20

- PostgreSQL - Added First In First Out (FIFO) connection prioritizer in PostgreSQL Snapshot load
- CDC Database Connectors - Disabled load balancing in the incremental flow to ensure single node processing of the data
- Dataverse - Added parameter for the new JSON Column Filtering property

## October 29, 2025

### Runtime Server 2025.10.28.18

- Fixed bug in Summary table formatting Process Group task time

### Runtime Extensions 2025.10.28.20

- Kinesis - Support Output Strategy property in ConsumeKinesis processor
- Kinesis - Added the new Kinesis components leveraging the latest AWS client library
- SQL Server - Added support for multiple databases
- MySQL - Added the possibility to specify the binlog starting position for reading the CDC stream
- PostgreSQL - Added support for negative scale in numeric types
- SQL Server - Improved the ordering of the ORDER BY clause
- Snowpipe Streaming - Improved Input Buffer Handling in PutSnowpipeStreaming2
- PostgreSQL - Improved performances in FetchTableSnapshot on large tables with composite primary key
- MySQL - Fixed incorrectly replicated DATEs pre 1582-10-15 (Julian calendar)

### Connectors 2025.10.28.9

- Oracle - support for multiple logical databases
- MySQL, PostgreSQL, SQL Server - no longer writing the unused avro.schema FlowFile attribute
- Jira - support for fetching Worklogs

## October 28, 2025

### AWS Data Plane Agent 0.61.0

- Security patches and upgrades to third party libraries

## October 27, 2025

### Control Plane UI 0.63.0

- Security patches and upgrades to third party libraries

## October 24, 2025

### Control Plane Core 0.86.0

- Fixed issue where a user can’t log into Openflow if their most recently selected active role was revoked.
- Disable creating a Snowflake Deployment if the user’s role is not granted CREATE COMPUTE POOL privilege.

### Control Plane UI 0.62.0

- Improved display for Upgrade Failed, Inactive, and Activate Failed states
- Always show the current “Run As” role even if it’s not in the current user’s set of account roles
- Fixed issue with “Run As” role validation in Create Runtime dialog

## October 23, 2025

### Runtime Server 2025.10.23.16

- Bulletin icons now reflect the severity of the message
- Parameters can now be edited by double clicking on the row in the Parameter Context
- Included state of system diagnostics API call in the loading skeleton and spinner in the Cluster Listing
- Improved awareness of errors through the global banner when extension types fail to load
- Updated styling for unset, blank, empty styles throughout the Runtime UI

### Runtime Extensions 2025.10.23.11

- Fixed incorrect handling of Drop Table actions in UpdateSnowflakeTable processor
- Oracle - Improved performance by moving metadata generation in FetchSnapshot processor
- Oracle - Fixed handling of column filters DDL
- Dataverse - Added optional configuration to filter columns being fetched
- Cortex - Improved error message when there is an issue calling Cortex in PromptSnowflakeCortex processor
- MySQL - Fixed the filtering out of the “user” table
- Salesforce Data Cloud - Added support for detecting deletions of Data Shares and linked Objects in the shares
- MySQL - Fixed skipping compressed transaction DDLs and DMLs spanning over the transaction
- JIRA - Enrich Jira Worklogs processor
- Confluence - Support for Confluence Data Center edition
- Added Offset Tracking Resolution to PutSnowpipeStreaming2 processor
- Sharepoint - Fixed pagination handling when listing more than 200 items
- Salesforce - Added optional lookup key in UpsertSFDCObjects processor allowing user to specify a field other than ID for retrieving the record to upsert

### Connectors 2025.10.22.17

- Excel - Added missing SPCS related configuration options
- HubSpot - Added support for new object types: Notes, Orders and Carts
- Salesforce - Added missing configuration for authentication strategy for usage of the connector in Openflow Snowflake Deployments
- PostgreSQL - Migrated the connector to standard identifiers for better management of case sensitivity on object naming
- Oracle - Removed the addition of Snowflake Specific Columns to leverage FetchSnapshot processor instead and improve performances
- Sharepoint - New Simple Ingest connector that does not fetch the ACLs associated to the data
- Salesforce - Added support for specifying the object fields that should be included/excluded when retrieving the data

## October 20, 2025

### Control Plane Core 0.84.1

- Released Control Plane Core version 0.84.1.

## October 17, 2025

### AWS Data Plane Agent 0.60.0

- Fixed certificate issues that blocked access to runtimes and connector deployments in deployments older than 60 days.

### Control Plane Core 0.84.0

- Fixed input validation issues when filtering in role selection menus.
- Fixed an issue where links to runtimes were shown to users without access privileges.
- Fixed an issue where users with only USAGE privilege on a runtime couldn’t create connectors in that runtime.
- Fixed an issue for users accessing Openflow over PrivateLink with a network policy enforcing the VPCE ID.
- Added support for suspending and activating runtimes in Snowflake deployments.
- Snowflake deployments now display their current version immediately after creation is initiated.

### Control Plane UI 0.60.0

- Warns users before navigating to a deployment or runtime where VPN connectivity may be required when using custom ingress.
- Keeps the selection panel open for multi-select components after a selection is made.
- Enforces user permissions for viewing the runtime canvas and hides links if permissions are missing.
- Improves setup experience by considering total counts of runtimes and deployments, not just those in the ACTIVE state.
- Makes the Snowflake role optional when creating a runtime in a BYOC deployment.
- Improves text overflow handling for connector cards.

### Openflow Ingress Controller 2025.10.16-17

- Fixed an issue that prevented access to runtimes over PrivateLink.
- Fixed an issue where a new runtime couldn’t be accessed if its name matched that of a previously deleted runtime.

## October 15, 2025

### Runtime Extensions 2025.10.14.22

- Added Snowflake Managed Authentication Strategy to SnowflakeConnectionService and PutSnowpipeStreaming.

### Runtime Oracle Extensions 2025.10.14.22

- Improved snapshot query performance by correcting ORDER BY column sorting.

### Runtime Server 2025.10.14.12

- Fixed missing Process Group identifier information in Processor and Controller Service log records.

## October 08, 2025

### AWS Data Plane Agent 0.59.0

- Added support for workarounds when using self-managed certificates in AWS.
- Fixed issues that caused BYOC deployment upgrades to get stuck with invalid image references and job cleanup.
- Restored support for adding customer-managed IAM policies to Openflow’s IAM roles.

## October 03, 2025

### Connectors 2025.9.30.17

- Updated the Dataverse connector to set empty collation for the Dataverse journal table.

### Runtime Extensions 2025.10.2.19

- Added better support for case sensitivity on Snowflake objects in `MergeSnowflakeJournalTable`.
- Improved HubSpot pagination handling when retrieving more than 10,000 records.
- Unstructured Processing - `PerformSnowflakeCortexOCR` now uses the `AI_PARSE_DOCUMENT` function instead of `PARSE_DOCUMENT`.
- Added better support for case sensitivity on Snowflake objects in PutSnowpipeStreaming.
- PostgreSQL - Fixed unsigned handling of type OIDs in the CaptureChangePostgreSQL processor.

### Runtime Server 2025.9.30.19

- New Runtime UI 0.53.0.
- Fixed a regression that prevented tabbed dialogs from remembering the previously active tab.
- Fixed balto icon regressions and selected radio button display issues.
- Fixed an issue where Parameter Context update requests weren’t deleted when users canceled the request.
- Fixed an issue that caused double scroll bars to appear in the asset upload dialog.
- Fixed an issue where the selected asset count could get out of sync.

## September 26, 2025

### AWS Data Plane Agent 0.52.0

- Improved efficiency of private IP addresses used by EKS cluster nodes, reducing the total number required for scaling out to many Runtime nodes.
- Fixed issue with Runtime logs that incorrectly redacted some component IDs.

### Connectors 2025.9.25.17

- Confluence connector - Better failure handling and retries when facing API rate limits.

### Control Plane Core 0.80.0

- Support for deploying Oracle Runtime Extensions to Runtimes in BYOC Deployments for PrPr customers who have accepted the Terms of Service.
- Fixed an issue where Snowflake deployment moved into an active state prematurely during an upgrade.
- Fixed a rare issue where Snowflake deployment deletions could get stuck and need manual intervention.

### Control Plane UI 0.57.0

- Introduced new deployment upgrade dialog that shows the version mapping.

### Data Plane Service 0.80.0

- Support for deploying Oracle Runtime Extensions to Runtimes in BYOC Deployments for PrPr customers who have accepted the Terms of Service.

### Runtime Extensions 2025.9.25.19

- CDC database connectors: Removed Record Reader from MergeSnowflakeJournalTable processor.
- All connectors log the Query ID whenever a connector executes a query in Snowflake.

### Runtime Oracle Extensions 2025.9.23.19

- PrPr release of Oracle Extension for Openflow Runtimes.

### Runtime Server 2025.9.25.19

- Improved the Openflow Connectors upgrade user experience.

## September 23, 2025

### Connectors 2025.9.23.17

- PostgreSQL connector now includes a new parameter so you can set the replication slot name.
- The PostgreSQL, MySQL, and SQL Server connectors now support column names that include special characters.

### Runtime Extensions 2025.9.23.19

- Added compression to rows added using the Insert Rows method through PutSnowpipeStreaming2.
- MySQL: Added support for compressed bin log events.
- Added new processors, UpdateSnowflakeSchema and UpdateSnowflakeStream, to better manage object lifecycles and support case sensitivity.
- HubSpot: Added support for new “Notes,” “Orders,” and “Carts” object types.
- Slack: Fixed Null Pointer Exception when trying to verify the configuration of ConsumeSlackConservations processor.

### Runtime Server 2025.9.23.19

- Using latest Apache NiFi 2.6.0 release.
- Improved the flow upgrade user experience by improving Flow Differences Filters to handle renameProperty, removeProperty, and createControllerService.
- New Runtime UI 0.52.0.
- Fixed bug allowing default values for dynamic properties.
- Improved the performance of the searchable select used in the Property combo editor.

## September 19, 2025

### AWS Data Plane Agent 0.50.0

- Openflow now supports VPCs with DHCP Option Sets, making it easier to connect to private data sources.
- You can now secure Openflow deployments with PrivateLink, while still allowing browser-based authentication to runtimes without PrivateLink.
- Fixed an issue during upgrades where IAM inline policies failed by exceeding maximum character limits.

### Control Plane Core 0.78.0

- Improved error messages for Snowflake deployment failures to show the root causes.
- Fixed a case where BYOC deployment ends up in Not Healthy state but can’t be deleted from Openflow Control Plane.

### Control Plane UI 0.55.0

- Removed unnecessary title on **Runtime and Deployment state** columns.

### Openflow Runtime Gateway 2025.9.18.22

- Improved cookie session handling to allow users to remain logged in, even when Runtime is open in an inactive browser tab.

## September 18, 2025

### Connectors 2025.9.17.18

- Addition of the 2 new Oracle CDC connectors.
- Confluence connector - The introduction of a new controller service to handle API rate limits will show the connector as a process group with local changes.
  This can be ignored and will be resolved when upgrading the connector to the next version, when available.

### Runtime Extensions 2025.9.18.18

- Introduced the `UpdateSnowflakeTable` processor, which is like `UpdateSnowflakeDatabase`, but designed for tables and improved case sensitivity.

## September 16, 2025

### Connectors 2025.9.16.18

- SQL Server connector: Exposed the new SQL Server query interval property as a parameter.
- The new controller service for API rate limits in the Jira connector causes the connector to appear as a process group with local changes. You can safely ignore this; it will be fixed in a future connector upgrade.

### Control Plane UI 0.54.0

- Allow users to optionally configure whether end users authenticate over PrivateLink.
- The **Estimated time to completion** shown when creating Snowflake Deployments and Runtimes is now more accurate.

### Openflow Ingress Controller 2025.9.15-14

- Initial release offering privilege isolation for Openflow runtime authentication and authorization to Snowflake deployments.

### Runtime Extensions 2025.9.16.20

- Added support for DATETIME columns with PutBigQuery processor.
- You can now specify the HTTP protocol version in **StandardWebClientServiceProvider**.
- Better logging and increased timeouts for FetchSharepointFile processor.
- Added the option to set the replication slot name in CaptureChangePostgreSQL processor.
- You can now use `-infinity` and `+infinity` with Postgres TIMESTAMPTZ values.
- New controller service StandardAtlassianRequestRateManager to deal with API rate limits for the Jira connector.
- Fixed exceptions thrown from ListMicrosoftDataverseTables when table schema isn’t returned by API.

### Runtime Operator 0.40.0

- Support deploying the new Openflow ingress controller for PuPr release of Snowflake deployments.

### Runtime Server 2025.9.16.19

- New Runtime UI 0.51.0.
- You can now delete individual entries in the component state if the component allows it.
- Improved tooltips for Property and Parameter values, especially when values are long or reference external resources.

## September 15, 2025

### AWS Data Plane Agent 0.41.1

- Fixed an issue from AWS Data Plane Agent 0.39.0 that blocked the first install of an Openflow deployment into a new AWS region.

## September 11, 2025

### Control Plane Core 0.73.0

- Fixed issue preventing runtime deletion in Snowflake deployments when a network policy is present.

### Data Plane Service 0.73.0

- Fixed an issue that prevented runtime deletion in Snowflake deployments when a network policy was present.
- Fixed an issue that prevented new versions of runtime extensions from being used when runtimes were created or upgraded.

### Runtime Extensions 2025.9.11.18

- CaptureChangeSQLServer: A new setting, `Table Changes Query Interval`, is introduced to reduce the resource pressure on the source database. Now, the processor queries the source database every 10 seconds (`10 sec`) by default. To restore the original behavior, change the setting to `0 sec`.

## September 10, 2025

### AWS Data Plane Agent 0.40.0

- Resolved an issue where deployments were left partially upgraded after AWS Data Plane Agent 0.39.0 was used.

### Connectors 2025.9.9.18

- Unstructured connectors: Improved reporting on `ChunkText` failures.

### Runtime Extensions 2025.9.10.7

- Microsoft Dataverse: Fixed handling of schemas that include the `Edm.Date` type.
- Fixed attribute prefix handling in the XML Reader.
- Fixed MongoDB controller service for certain authentication methods when information is provided through the URI.
- Added Azure DevOps Flow Registry Client for Git integration with Azure DevOps to version flows.

### Runtime Server 2025.9.9.20

- Added the ability to change the version of a ghosted component if a bundle with the same coordinates and a different version exists.

## September 8, 2025

### AWS Data Plane Agent 0.37.0

- Added support for AWS Data Plane Agent deployments that have DHCP Option Sets configured on the account.
- Upgraded all EKS nodes from Amazon Linux 2 to Amazon Linux 2023.

### AWS Data Plane Agent 0.38.0

- Added support for AWS accounts that require encrypted EBS volumes by default, even if an unencrypted EBS volume is requested. Customers can enable this by adding IAM Policies to the `*-eks-role IAM Role` that grant access to their KMS keys.

### Control Plane Core 0.72.0

- Error messages are now clearer and more informative when runtime-related failures occur.
- Fixed a rare case where an older deployment version disallowed creating a runtime with the same name as a previously deleted runtime.

### Control Plane UI 0.52.0

- Deployment listing and details now include the deployment version number.
- Control Plane logout page now offers a link back to Snowsight
- Searchable select control (used in **Create Runtime** and **Manage Access**) now offers improved behavior when text overflows available space.
- Fixed a bug that temporarily showed duplicate roles when revoking privileges through the **Manage Access** dialog.

### Data Plane Service 0.70.0

- Added support for AWS Data Plane Agent deployments that have DHCP Option Sets configured on the account.
- Allowed customers to delete a runtime and create a new one with the same name shortly thereafter.

## September 5, 2025

### Connectors 2025.9.4.19

- Confluence Connector: Refresh frequency is now set to 1 minute and is no longer exposed as a parameter.

### Runtime Extensions 2025.9.4.20

- Resolved an incompatibility between the Github Registry Client and the latest Jackson release.
- Fixed attribute prefix handling in XML Reader
- Added `StandardProtobufReader` controller service for Protobuf record processing
- `ListTableName` won’t fail the entire FlowFile if partial input is incorrect.

### Runtime Server 2025.9.4.20

- Introduced Runtime UI 0.50.0
- Added a new logout page that provides users options for logging back in or navigating to the Control Plane.
- Enhanced the searchable select control to display options more clearly when text exceeds available space.
- Fixed casing and icon issues when inputting attributes during extension verification.
- Fixed header styling applied to additionalDetails markdown files.

## September 2, 2025

### AWS Data Plane Agent 0.35.0

- Support for AWS Tags with dots in the Tag key.

### Connectors 2025.9.2.16

- MySQL CDC: Always create a new table (and fail if the table already exists) when replication mode is set to `full`.

### Runtime Extensions 2025.9.2.17

- The GitLab Flow Registry Client now supports versioning flows larger than 2 MB.
- Fixed issue in the MongoDB Controller Service preventing users to authenticate using X509.
- Fixed irrelevant error logs about schema hash in `UpdateSnowflakeDatabase` processor.
- Confluence: Fixed a bug that prevented users from being added to authorized users even though they had permissions to the space from the group level.
- Fixed `NoSuchElementException` thrown in ChunkText processor and better failure handling with dedicated relationship.
- HubSpot: Fixed bug preventing the List processors to properly go through all the pages.

### Runtime Server 2025.9.2.20

- New Runtime UI 0.48.0.
- Upgraded to the latest version of CodeMirror and updated usage throughout the application.

## August 28, 2025

### Connectors 2025.8.28.17

- MS SQL CDC Connector: Added support for incremental only mode.
- HubSpot connector: Fixed table creation on invalid object type.

### Runtime Extensions 2025.8.28.19

- Added StandardProtobufReader Controller Service for Protobuf record processing

## August 27, 2025

### AWS Data Plane Agent 0.33.0

- Fixes health checks for Load Balancer Target Groups, so everything shows green in the AWS Console.

### Control Plane Core v0.68.0

- Supports a finer-grained privilege model for deployments and runtimes including MONITOR and OPERATE privileges.

### Control Plane UI v0.51.0

- Supports a finer-grained privilege model for deployments and runtimes including MONITOR and OPERATE privileges.

### Runtime Operator 0.39.0

- Supports a finer-grained privilege model for deployments and runtimes including MONITOR and OPERATE privileges.

## August 26, 2025

### Runtime Extensions 2025.8.26.18

- MS SQL Server: Fixes handling of datetime when used as a primary key.

## August 21, 2025

### Connectors 2025.8.21.16

- PostgreSQL connector: Supports TOASTed values.

### Runtime Extensions 2025.8.21.17

- Uses Google Ads API v21 (Note, v18 is no longer supported).

### Runtime Server 2025.8.21.17

- New Runtime UI 0.47.0.

## August 20, 2025

### Connectors 2025.8.19.17

- Slack connectors: Fixes handling of attachments by appending the File ID to the filename for the files stored in the stage.

### Runtime Extensions 2025.8.20.10

- Adds Google Cloud support to PutSnowpipeStreaming2.
- Adds support for Incremental Only mode in PostgreSQL CDC connector.
- Fixes error when trying to verify configuration in List Azure processors.

### Runtime Server 2025.8.19.18

- Supports unquoted parameter references with spaces in their names within an expression language.

## August 15, 2025

### Control Plane Core 0.64.0

- Resolves an issue that sometimes caused runtime deletion to fail in Snowflake deployments.

### Runtime Operator 0.38.0

- Resolves an issue facilitating runtime autoscaling in Snowflake deployments.

### Runtime Server 2025.8.14.18

- Improves readability in Provenance Event dialog.

## August 13, 2025

### Control Plane Core 0.62.0

- New AWS BYO-VPC deployments now add the “Private Security Group” to the EKS cluster, making it easier to configure connections to data sources.
- Resolves an issue for new Deployments with a private security group configuration that
  couldn’t pull images from Snowflake over PrivateLink.

### Control Plane UI 0.49.0

- Runtime and Deployment action menus now have separators to help group actions.
- Account roles show in a searchable selection with virtual scrolling.

### Data Plane Service 0.62.0

- Runtime flows no longer disappear after suspend and reactivate due to a conflicting auto scaling operation.

### Runtime Extensions 2025.8.12.20

- Adds FlowFile attributes support for Database and Schema properties in PutSnowflakeInternalStageFile.
- New GetConfluenceSpaces processor.
- PostgreSQL CDC now properly handles DATE, TIME, TIMESTAMP primary keys.

### Runtime Server 2025.8.12.20

- New Runtime UI 0.45.0: Minor improvements to the Component State dialog to improve
  readability of state entries.

## August 12, 2025

### AWS Data Plane Agent 0.32.0

- Fixes issue destroying BYOC deployments that was introduced with 0.29.0.
- Fixes issue from 0.29.0 release where BYOC deployments in AWS Regions with longer names may fail due to IAM Policy length limitations.

## August 7, 2025

### AWS Data Plane Agent 0.30.0

- Upgrades the AMI of EKS nodes when the deployment is upgraded.
- Removes unnecessary IPv6 Security Group rules for ingress and egress.

### Runtime Extensions 2025.8.7.20

- Improves ConsumeKafka by introducing an Inject Offset Output strategy to add a field kafkaOffset to the records.
- Adds the preview tag for Salesforce, Confluence and HubSpot components.
- Better configuration validation in UpdateSnowflakeDatabase to avoid using empty parameters.
- Adds GetConfluencePageContent and GetConfluencePageIds processors for Confluence.
- Fixes UpdateSnowflakeDatabase to properly redirect to the failure relationship when schema is not specified or does not exist.
- Improves error handling of non-authorized calls in HubSpot processors.

### Runtime Server 2025.8.7.20

- New Runtime UI 0.44.0: Improves ConsumeKinesisStream by introducing a schema difference handling strategy to specify how records using the same schema should be grouped.
- Fixes issue in rendering the canvas that surfaced on initial page load.

## August 6, 2025

### Runtime Extensions 2025.8.5.19

- Adds Pipe Info Counter and Channel Error Message to PutSnowpipeStreaming2.
- MySQL connector: Supports enabling the connector in Incremental mode only.
- HubSpot connector: Improves handling of non-supported object types and fixed processing ordering of the events.

### Runtime Server 2025.8.5.19

- New Runtime UI 0.43.0: The Runtime UI now supports labeling extensions in Preview.
  The badge is shown in the create dialog, on the canvas, in the operate palette,
  in the edit dialog, and in listings for extensions not on the canvas.

## August 5, 2025

### AWS Data Plane Agent 0.29.0

- Private deployments: All images and binaries are provided by Snowflake instead of various internet sources.
- Custom Ingress for “Bring Your Own VPC” deployments: Supports enterprise customers
  who use VPNs to access their cloud infrastructure and self-managed TLS certificates.
- Adds end-to-end support for PrivateLink. Previously, data and management communications
  were available over PrivateLink. Now, the deployment can install over PrivateLink, too.

### Control Plane Core 0.60.0

- Adds improvements necessary to support BYOC private deployments.
- Improves handling of outbound grants when transferring ownership of a runtime or deployment.
- Trial accounts are now permitted to use Openflow with relevant parameter enabled.
- Fixes an issue that disrupted use of Control Plane for customers with a large number of Snowflake roles.

### Control Plane UI 0.48.0

- In runtime and deployment listings, more actions in the menus are disabled rather than hidden.
- Removes a link to accept terms. This change prevents problems when the user doesn’t have an active Snowsight session.
- When a new version is detected, prompts the user to reload the CP UI.
- Disallows changing ownership of runtimes in Snowflake deployments.
- Fixes bug that required a Snowflake role, even when the field was hidden.

### Data Plane Service 0.60.0

- Includes improvements necessary to support BYOC private deployments.
- Fixes an issue that disrupted Connector deployment for customers with a large number of Snowflake roles.

### Openflow Runtime Gateway 2025.8.1.14

- Fixes an issue with certificate refresh upon renewal which prevented users from logging into older runtimes.

## July 31, 2025

### Connectors 2025.7.31.17

- Jira: Improved readability of the flow. The scheduling is now exposed via a parameter.

### Runtime Extensions 2025.7.31.18

- Adds File Fragment Size and Count to PutSnowpipeStreaming2.
- Introduces new Confluence processors for the upcoming connector GetConfluenceGroupUsers,
  GetConfluencePagePermissions, GetConfluenceSpacePermissions, ListConfluenceGroups.
- Adds support for TOASTed value in PostgreSQL CDC.
- Fixes initial rendering of canvas when fonts may load slowly.
- Fixes parameter removal in Parameter Contexts owned by a Parameter Provider.

### Runtime Server 2025.7.31.18

- New Runtime UI 0.42.0: Improves formatting in Status History dialog when values are lengthy.

## July 29, 2025

### Runtime Server 2025.7.29.9

- Fixes an issue with scaling that left some nodes in a disconnected state.

## July 24, 2025

### Connectors 2025.7.24.17

- Kafka Connectors: Fixes referenced readers when writing to Iceberg formatted tables.

### Runtime Extensions 2025.7.24.18

- Fixes S3 Location Type in PutSnowpipeStreaming2.

### Runtime Server 2025.7.24.18

- Adds support for users to reset all Counters in a single action.
- Fixes an issue that caused upgrade failure for runtimes with more than 1 node present.

## July 23, 2025

### Control Plane Core 0.58.0

- Adds support for selecting an active role to use in the application, rather than relying on a default role and secondary role inheritance.
- Adds support for considering Snowflake role hierarchy during authorization controls.

### Control Plane UI 0.47.0

- Adds support for selecting an active role to use in the application, rather than relying on a default role and secondary role inheritance.

### Data Plane Service 0.58.0

- Adds support for considering Snowflake role hierarchy during authorization controls.

### Openflow Runtime Gateway 2025.7.22.20

- Adds support for considering Snowflake role hierarchy during authorization controls.

## July 22, 2025

### Runtime Extensions 2025.7.22.19

- A new controller service better supports Slack API rate limits.
- Fixes SnowflakeSignJWT controller service.

## July 16, 2025

### AWS Data Plane Agent 0.25.1

- Fixes upgrades to pull and use the latest host scripts.
  This change enables Openflow to more easily make changes to the agent itself during an upgrade.

## July 15, 2025

### Connectors 2025.7.15.14

- Confluence JIRA connector: Improves type mapping for the JIRA issues.
  Uses the new processor for managing lifecycle of views.
- Slack connectors: Changes defaults for run schedule properties to avoid rate limiting errors.

### Control Plane Core 0.53.0

- Adds support for generating and downloading runtime diagnostic bundles.

### Control Plane UI 0.46.0

- Adds support for generating and downloading runtime diagnostic bundles.

### Data Plane Service 0.53.0

- Adds support for generating and downloading runtime diagnostic bundles.

### Runtime Extensions 2025.7.15.16

- Adds the PutSnowpipeStreaming2 processor using SSv2.

### Runtime Server 2025.7.15.16

- New Runtime UI 0.40.0: Fixes a bug that prevented tooltips from closing on the canvas.

## July 10, 2025

### Control Plane UI 0.45.2

- Adds support for PrivateLink redirects for the Launch Openflow button.
- Fixes an issue where logout doesn’t log the user out if the user revisits soon after.

## July 9, 2025

### Connectors 2025.7.8.14

- PostgreSQL, SQL Server and MySQL Connectors: Change to Journal creation process
  group to remove the false positive error bulletin for PutSnowpipeStreaming
  when it was asked to create channels on tables/streams that don’t yet exist.

### Control Plane Core 0.52.0

- Users must have proper privileges before they can list or view a runtime.

### Control Plane UI 0.45.1

- Fixes a bug that caused runtime and deployment listings not to show and prevented creation of new resources.

### Runtime Extensions 2025.7.9.14

- Git Registry clients have the option to ignore parameter changes when versioning a new version of a flow.
- New HubSpot processor to retrieve the schema of HubSpot objects.
- New processor UpdateSnowflakeView to manage lifecycle of Snowflake views.
- New controller service RemoveFieldRecordReader to drop fields on read.
- Supports PostgreSQL Aurora.
- CaptureChangeSQLServer generates a valid query when the primary key consists of multiple columns.
- UpdateSnowflakeDatabase now checks only column types when required.

### Runtime Server 2025.7.9.14

- New Runtime UI 0.39.0
- Improves colors in canvas for Process Group version control status.
- Improves styling for better alignment with Balto colors.
- Assets are no longer prevented from being re-uploaded in the Manage Assets dialog.
- When using form control to increment a numeric value, output from a dirty Edit Processor form is no longer prevented.

## July 3, 2025

### AWS Data Plane Agent 0.22.2

- Upgrades no longer get stuck when upgrading due to a missing Data Plane UI 0.7.0 image.

## July 1, 2025

### AWS Data Plane Agent 0.22.1

- New deployments no longer fail to install due to mid-handling failure code when
  checking for the presence of AWS ECR repositories.

### Runtime Extensions 2025.7.1.18

- Google Ads: Limits the numbers of calls to Google Ads API when validating the
  components to avoid rate limit errors.

## June 28, 2025

### Runtime Extensions 2025.6.27.21

- Fixes NullPointerException in PutSnowpipeStreaming when empty flow files are being processed
  and Delivery Guarantee is set to `Exactly once`.

## June 27, 2025

### Control Plane Core 0.51.0

- New terms of service flow: Customers can use Control Plane to create
  Snowflake-managed deployments without accepting BYOC and Connector terms.

### Control Plane UI 0.43.0

- New terms of service flow: Customers can use Control Plane to create
  Snowflake-managed deployments without accepting BYOC and Connector terms.

## June 26, 2025

### Connectors 2025.6.26.15

- Kafka Connectors: Ignore column type mismatch in UpdateSnowflakeDatabase for Kafka
  connectors is more resilient in case of issue with schema inference.
- Google Drive & SharePoint Connectors: Improves the flow to avoid a race condition
  where group synchronization kicks off but PERMS\_GROUPS has not been created yet
- Kafka Connectors: Warehouse is no longer needed. The corresponding parameter is removed.

### Runtime Extensions 2025.6.26.16

- Tables without primary keys are retried instead of failed.
- New Alter Strategy in UpdateSnowflakeDatabase processor has the option to ignore column type changes.
- Fixes fetching of HubSpot archived records.

## June 24, 2025

### Control Plane Core 0.50.0

- New deployments send status updates to Openflow Control Plane indicating when upgrades are present.
- The PrPr tag is included on some new connectors.

### Control Plane UI 0.42.0

- New deployments now surface when an upgrade is available, with a link to documentation.
  Earlier deployments can also use this functionality after a migration to a newer version.

### Data Plane Service 0.50.0

- Fixes Create runtime failures where the minimum node count is greater than one.

### Data Plane UI 0.7.0

- Active role now displays in the current user menu.

## June 20, 2025

### AWS Data Plane Agent 0.21.0

- Deployments created with AWS Data Plane Agent 0.20.0 are no longer prevented from
  adopting future updates to EC2 Agent Host scripts.

## June 18, 2025

### AWS Data Plane Agent 0.19.0

- Supports tagging all AWS resources created and managed by Openflow.
  Enables deployments governed by security controls like AWS SCP and cost controls like AWS MAP.

### AWS Data Plane Agent 0.20.0

- New Openflow BYOC deployments and upgrades of existing deployments are no longer blocked by an “Unsupported block type” error.

### Connectors 2025.6.17.15

- JIRA: Multi-projects support flattened views in Snowflake destination.

### Runtime Server 2025.6.17.16

- Process Group metrics are now visible when using the Stateless engine.
- The toolbar renders properly when font size is scaled in the browser settings.
- The UnpackContent shows the TAR option again.

## June 12, 2025

### Connectors 2025.6.12.19

- Google Sheets: Improves failure handling by retrying when ingesting data into Snowflake.
- Workday: Uses TRUNCATE instead of REPLACE when possible on the destination table.
- Sharepoint / Google Drive: Improves failure handling with proper retry / logging in case of failures.
- SQL Server: Prevents stream staleness.
- Box: Properly reflects permissions when groups are removed from files permissions in Box.
- Google Drive (Simple Ingest) - Fixes handling of files being deleted.
- Workday: Fixes clustering configuration to have the first processor run on the primary node only.

### Control Plane UI 0.41.0

- Skeleton loaders are now shown in the deployment and runtime listings when permissions are evaluated.
- Skeleton loaders are now shown in **Create Runtime** and **Add Connector to Runtime** dialogs
  while options are loaded and permissions are evaluated.

### Runtime Extensions 2025.6.12.21

- Adds the possibility to specify multiple projects to fetch JIRA issues when using ‘Simple Search’.
- Improves handling of all fields in the JIRA connector.
  Improves mapping into destination table by using an individual column per field.
- Adds support for the PuPr of Snowflake Structured Maps/Arrays/Objects.
- Google Sheets connector now supports Boolean and numbers to be used in the same column.
- MySQL: Properly handles a changes in the column filtering parameter during replication.
- MySQL: Fixes potential connection leakage when being disconnected from the binlog.
- SQL Server: Fixes column ordering handling in the Journal Log table.

### Runtime Server 2025.6.12.21

- Error reporting now shows in banners instead of toast notifications.
- Adds support for different ranges in the Status History dialog by selecting different start timestamps.
- Introduces a Process Group column to the Parameter Context table to more efficiently see bound Process Groups.

## June 8, 2025

### Runtime Extensions 2025.6.6.16

- Upgrades Snowflake JDBC Driver to 3.24.2
- Resolves an issue that prevented newer runtimes from installing the latest Microsoft Dataverse Connector.
- Removes Microsoft SQL Server replication of logical databases.

### Runtime Gateway 2025.6.8.2

- Adds support for logging in to Openflow runtimes using role names with dashes.

### Runtime Server 2025.6.6.19

- Adds pre-configured version control support for custom flows.
- Gracefully shuts down processors and controller services for stateless process groups.

## May 31, 2025

### Runtime Extensions 2025.5.31.15

- Add kafka.max.offset attribute to Records produced by ConsumeKafka
