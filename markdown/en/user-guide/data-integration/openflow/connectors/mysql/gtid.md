# Openflow Connector for MySQL: GTID-based replication

Feature — Generally Available

Snowflake connectors are supported in every region where Snowflake Openflow is available.

[Openflow Snowflake deployments](/user-guide/data-integration/openflow/about-spcs) are available to all accounts in AWS, Azure, and GCP Commercial Regions.

[Snowflake Openflow on BYOC deployments](/user-guide/data-integration/openflow/about-byoc) are available to all accounts in AWS Commercial Regions only ([Commercial regions](/user-guide/intro-regions#label-na-general-regions)).

The Openflow Connector for MySQL tracks its place in the CDC stream in one of two ways:

- **Binary log position.** A binary log file name and a byte position in that file. These identify
  a place on the server that wrote them.
- **GTID.** A MySQL
  [Global Transaction Identifier](https://dev.mysql.com/doc/refman/8.4/en/replication-gtids.html),
  which identifies the committed transaction itself.

GTID tracking offers two advantages:

- **Replication survives a source server failover.** A GTID identifies the same transaction on
  every server in a replication topology, so the connector can resume from the transaction where it
  left off after it reconnects to a different server.
- **Large transactions are supported.** With binary log position tracking, a single transaction has
  to fit into a binary log message of no more than 4 GB. GTID tracking identifies transactions
  directly, so that limit doesn’t apply.

The connector moves between the two modes on its own from the source settings. For when GTID
tracking is used, see [Prerequisites](#label-mysql-gtid-prerequisites). For what a switch does, see
[How the connector switches](#label-mysql-gtid-switch).

## Prerequisites

GTID tracking requires all three of the following on the source. When they’re all true, the source
qualifies for GTID tracking:

- The source is MySQL. A MariaDB source uses binary log positions.
- [`gtid_mode`](https://dev.mysql.com/doc/refman/8.4/en/replication-options-gtids.html#sysvar_gtid_mode)
  is exactly `ON`. `ON_PERMISSIVE`, `OFF_PERMISSIVE`, and `OFF` don’t qualify.
- [`replica_preserve_commit_order`](https://dev.mysql.com/doc/refman/8.4/en/replication-options-replica.html#sysvar_replica_preserve_commit_order)
  is `ON`. GTID tracking requires this on every MySQL source, and it has been the default since
  MySQL 8.0.27. For why it matters, see [Limitations](#label-mysql-gtid-limitations).

Enabling `gtid_mode` is a multi-step procedure, and the order of the steps matters. Follow
[Enabling GTID Transactions Online](https://dev.mysql.com/doc/refman/8.4/en/replication-mode-change-online-enable-gtids.html)
in the MySQL documentation. It doesn’t require taking the server down. Change `gtid_mode` one step
at a time, and let the connector catch up between steps. Until `gtid_mode` is `ON`, the connector
is still tracking by binary log position, so it can read transactions that were written without a
GTID.

Warning

Once `gtid_mode` is `ON`, GTID tracking assumes the source no longer retains any transaction that
was written without a GTID. The first such transaction ends the connector’s binary log connection,
and the connector keeps trying to read by GTID.

Let the connector finish reading binary logs that contain those transactions while `gtid_mode` is
still `OFF_PERMISSIVE` or `ON_PERMISSIVE`, then wait for the source to purge them before you set
`gtid_mode` to `ON`. To confirm none are left, see [Check for transactions without GTIDs](#label-mysql-gtid-check-anonymous).

### Check for transactions without GTIDs

Transactions written before you enabled GTIDs appear in the binary log as `Anonymous_Gtid` events.
They can only precede the first transaction that has a GTID, so the start of the oldest retained
binary log tells you whether any are left:

1. List the binary logs the source still retains. The first row is the oldest file.

   Copy code

   ```
   SHOW BINARY LOGS;
   ```
2. Show the first events in that file, substituting the name from step 1 for `<binary_log_file>`:

   Copy code

   ```
   SHOW BINLOG EVENTS IN '<binary_log_file>' LIMIT 10;
   ```
3. Read the `Event_type` column, past the `Format_desc` and `Previous_gtids` header events:

   - `Anonymous_Gtid` means the source still retains transactions without GTIDs.
   - `Gtid` means every retained transaction has a GTID.

### Leave gtid\_purged to the server

Don’t set the `@@GLOBAL.gtid_purged` variable on MySQL manually. The server maintains it as it
purges binary logs, and the connector relies on it to know which transactions the source still
retains. A manually assigned value misrepresents the contents of the binary log, which can lead the
connector to skip transactions that are still available.

Warning

Skipped transactions never reach Snowflake, and the connector has no way to detect that they were missed.

## How the connector switches

The connector decides the tracking mode only when it opens a binary log connection. A connection
that is already open keeps its current mode until it drops.

Lowering `gtid_mode` to `OFF_PERMISSIVE`, through `ON_PERMISSIVE`, makes MySQL close a GTID connection
at the first transaction that has no GTID. That forces the reconnect, and the next connection can switch back to
binary log positions. Raising `gtid_mode` through `ON_PERMISSIVE` doesn’t close a connection that
is reading by file and position. The switch to GTID waits until the connector connects again.

### On a new connector

The first connection adopts GTID when the source qualifies, and binary log positions otherwise.
Adopting a mode on this first connection leaves the schema generation unchanged.

When the new connector adopts GTID, the starting position depends on `Starting Binlog Position`:

- `Latest` starts just past the last transaction the source has executed, from `@@gtid_executed`.
- `Earliest` starts at the oldest transaction the source still retains, from `@@gtid_purged`.

### Switch to GTID tracking

A connector that is tracking by binary log position switches on a later connection, once both of
these are true:

- The source qualifies.
- The connector has recorded a GTID position.

On a connector that is already running, that position is recorded at the start of the next retained
binary log file.

The switch starts a new schema generation for every table in snapshot or incremental replication,
so each of those tables gets a new journal table the next time the connector captures a change to it.
The connector keeps its binary log position and continues to advance it, so a later switch back can
resume on the same server.

Important

A connector that has been tracking by binary log file and position switches to GTID after a runtime
upgrade when the source already qualifies. That includes a connector that kept binary log position
tracking while `gtid_mode` and `replica_preserve_commit_order` were already `ON`. That switch starts
a new schema generation, so each replicated table gets a new journal table the next time the connector
captures a change to it.

### Switch back to binary log positions

A connector that is tracking by GTID switches back on the next connection when all of these are true:

- **The source stops qualifying.** `gtid_mode` is any value other than `ON`, or
  `replica_preserve_commit_order` is off.
- **The stored binary log position belongs to that server’s `server_id`.** A file and position identify
  a place on the server that wrote them, so a position recorded on another server can’t be resumed.
- **The connector has already read a transaction from that server.** Until it has, a failover leaves
  the checkpoint unable to resume, and the connector refuses the connection instead.

The connector resumes from the binary log position it reached under GTID, and it keeps the recorded GTID
position. This switch also starts a new schema generation for every table in snapshot or incremental
replication.

### When replication stops instead of switching

In two cases, the connector keeps GTID tracking and refuses the connection. **position.tracking.mode**
stays `GTID_PREFERRED`.

- **A GTID re-read is in progress** and the source stops qualifying. Keep `gtid_mode` at `ON` and
  `replica_preserve_commit_order` at `ON` until the re-read finishes. The switch back to binary log
  positions happens at the next connection after that, and the connector continues from the position
  it has already reached.
- **After a failover**, before the connector has read a transaction from the new server, and that
  server doesn’t qualify. Turn both settings `ON` on the new server. After the connector has read a
  transaction there, a later change to the settings can switch it to binary log positions.

## See which tracking mode is active

1. Navigate to the Openflow canvas.
2. Open the **Incremental Load** process group.
3. Right-click the topmost processor named **Read MySQL CDC Stream**, then select **View state**.
4. Read **position.tracking.mode**:

   - `GTID_PREFERRED` means the connector is tracking by GTID.
   - `BINLOG_POSITION` means the connector is tracking by binary log file and position.

## Re-read from the earliest position

`Starting Binlog Position` applies whether the connector tracks by GTID or by binary log position.
Setting it to `Earliest` on a running connector re-reads the stream. For the procedure and for how
to tell when the re-read has finished, see
[Specify the starting position of the CDC stream](/user-guide/data-integration/openflow/connectors/mysql/maintenance#label-mysql-connector-start-restart-incremental-load-from-earliest-available-binary-log-position).

A re-read keeps the tracking mode it started with until it finishes. A re-read by GTID starts, and
resumes after each reconnect, only while the source still holds every transaction the connector had
read before the re-read started (`@@gtid_executed`). If the source no longer holds one of those
transactions, the connector stops reading and retries on its next run. A later connection continues
the re-read only when that server still holds them. When a failover has dropped them, retrying never
finishes the re-read. For the case where a GTID re-read refuses to connect because the source stops
qualifying, see [When replication stops instead of switching](#label-mysql-gtid-refused).

## Limitations

- The connector doesn’t support out-of-order transactions. When a multithreaded replica runs with
  `replica_preserve_commit_order` set to `OFF`, it can commit transactions in a different order
  than they appear in its relay log, which MySQL calls gaps in the sequence of executed
  transactions. The connector’s GTID position only moves forward, so a transaction that commits
  behind the position it has already reached isn’t replicated. The connector requires
  `replica_preserve_commit_order` to be `ON` before it will track by GTID.
- Once `gtid_mode` is `ON`, retained binary logs must not contain transactions written without a
  GTID. See [Check for transactions without GTIDs](#label-mysql-gtid-check-anonymous).
