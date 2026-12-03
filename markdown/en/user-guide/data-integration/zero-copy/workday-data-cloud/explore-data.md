# Explore and query Workday Data Cloud data

This topic describes how to mount the Workday Data Cloud catalog as a catalog-linked database, discover the Workday tables, and query them in Snowflake.

The Zero-Copy connector must be in the `CONNECTED` state before performing any of the steps in this topic. See [Set up the Workday Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/workday-data-cloud/setup).

## List available namespaces

To see what the connector makes available to mount, call [SYSTEM$ZEROCOPY\_CONNECTOR\_LIST\_SHARES](/sql-reference/functions/system_zerocopy_connector_list_shares). Any privilege on the connector is sufficient:

Copy code

```
SELECT SYSTEM$ZEROCOPY_CONNECTOR_LIST_SHARES('my_db.my_schema.my_workday_connector');
```

The function returns a JSON array with one element per namespace. Each namespace becomes a schema when you mount the catalog. The connector must be in the `CONNECTED` state.

## Create a catalog-linked database

Snowflake mounts the whole Workday catalog: every namespace becomes a schema, and every table in a namespace becomes a table in that schema. Selecting individual namespaces isn’t supported, so you name only the connector.

You can mount using the Snowsight UI or SQL.

### Using Snowsight

1. In Snowsight, select **Ingestion** » **Zero-Copy**.
2. Select your Workday connector to open the connector page.
3. Select **Mount all schemas**.

The catalog-linked database and its schemas are listed on the connector page.

### Using SQL

Create the catalog-linked database with [CREATE DATABASE … LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/create-database-zerocopy-linked). The primary role of the session requires `CREATE DATABASE` on the account and `USAGE` on the connector. The owner of the catalog-linked database can be different from the owner of the connector.

Copy code

```
CREATE DATABASE my_workday_db
  LINKED_ZEROCOPY_CONNECTOR = (
    CONNECTOR_NAME = 'my_db.my_schema.my_workday_connector',
    SYNC_INTERVAL_SECONDS = 86400  -- optional
  );
```

Only `CONNECTOR_NAME` is required, and the whole Workday catalog is mounted. `SYNC_INTERVAL_SECONDS` is optional; see [Discovery of schemas and tables](#label-workday-sync-interval). The share-selection options that other partners use don’t apply to Workday.

The database is created immediately and populated in the background, so the schemas and tables can take a few minutes to appear. To check progress, use [SYSTEM$CATALOG\_LINK\_STATUS](/sql-reference/functions/system_catalog_link_status):

Copy code

```
SELECT SYSTEM$CATALOG_LINK_STATUS('my_workday_db');
```

To confirm the database was created, use [SHOW DATABASES](/sql-reference/sql/show-databases):

Copy code

```
SHOW DATABASES LIKE 'MY_WORKDAY_DB%';
```

## Explore the data

### Data model overview

Snowflake mirrors the structure of the Workday catalog. Each Workday namespace becomes a **schema** in the catalog-linked database, and each Workday table becomes a **table** in that schema.

### Discover schemas and tables

Copy code

```
SHOW SCHEMAS IN DATABASE my_workday_db;
```

To list the tables that Snowflake discovered in a schema:

Copy code

```
SHOW TABLES IN SCHEMA my_workday_db.my_schema;

SHOW ICEBERG TABLES IN SCHEMA my_workday_db.my_schema;
```

Inspect the columns of a table before querying it:

Copy code

```
SHOW COLUMNS IN TABLE my_workday_db.my_schema.my_table;
```

## Query the data

Query the tables exactly as you would any other Snowflake table. Before a query reads a mounted table, Snowflake checks the Workday catalog for the table’s current metadata, so the query reads the data that Workday has committed at that moment. For details, see [Data freshness and refresh](#label-workday-refresh-intervals).

Copy code

```
SELECT * FROM my_workday_db.my_schema.my_table LIMIT 10;

SELECT COUNT(*) FROM my_workday_db.my_schema.my_table;
```

Joins and any other read query work normally, including joining Workday data to your own Snowflake tables:

Copy code

```
SELECT
  w.worker_id,
  w.job_profile,
  h.headcount_target
FROM my_workday_db.my_schema.workers w
JOIN my_planning_db.my_schema.headcount_plan h
  ON w.cost_center = h.cost_center;
```

Replace `my_workday_db`, the schema, and the table and column names with the actual values returned by `SHOW SCHEMAS` and `SHOW TABLES` in your environment. Catalog-linked databases created from a Zero-Copy connector are case-insensitive, so you can use these names without double quotes.

Note

Catalog-linked databases are read-only. `INSERT`, `UPDATE`, `DELETE`, and DDL statements against these tables are rejected, and creating objects such as views inside the catalog-linked database isn’t supported. Workday remains the system of record.

## Data freshness and refresh

Snowflake doesn’t copy Workday data. Three mechanisms keep what you query current:

- **Each query.** Before a query reads a mounted table, Snowflake checks the Workday catalog for the table’s current
  metadata, so the query reads the data that Workday has committed at that moment. This adds some time to each query.
  If Snowflake can’t reach Workday, the query fails instead of returning older data.
- **Table metadata refresh.** Snowflake also refreshes the table metadata of the mounted tables in the background,
  every 4 hours by default. The interval is set per connector and applies to every catalog-linked database created
  from it.
- **Discovery of schemas and tables.** Snowflake adds and removes schemas and tables to match the Workday catalog every
  24 hours by default. A table that is new in Workday appears in the catalog-linked database only after discovery runs.
  Discovery doesn’t refresh table metadata.

### Table metadata refresh

To see the table metadata refresh interval of a connector, call
[SYSTEM$GET\_ZEROCOPY\_METADATA\_AUTO\_REFRESH\_INTERVAL](/sql-reference/functions/system_get_zerocopy_metadata_auto_refresh_interval). To change it, call
[SYSTEM$SET\_ZEROCOPY\_METADATA\_AUTO\_REFRESH\_INTERVAL](/sql-reference/functions/system_set_zerocopy_metadata_auto_refresh_interval), which requires the `MODIFY` privilege
on the connector. The value must be between 30 seconds and 1 day:

Copy code

```
SELECT SYSTEM$GET_ZEROCOPY_METADATA_AUTO_REFRESH_INTERVAL('my_db.my_schema.my_workday_connector');

SELECT SYSTEM$SET_ZEROCOPY_METADATA_AUTO_REFRESH_INTERVAL('my_db.my_schema.my_workday_connector', '1h');
```

If you disconnect and reconnect the connector, the interval returns to the default of 4 hours.

### Discovery of schemas and tables

`SYNC_INTERVAL_SECONDS` controls how often Snowflake discovers new or removed namespaces and tables in the Workday
catalog. The value can range from 30 to 86400 seconds (1 day). The default is 86400 seconds (24 hours). The structure of
the Workday catalog changes far less often than the data inside it, so Snowflake recommends keeping the default.

To read the current value, call [SYSTEM$GET\_CATALOG\_LINKED\_DATABASE\_CONFIG](/sql-reference/functions/system_get_catalog_linked_database_config) and check the
`sync_interval_seconds` field. To change it, use
[ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked):

Copy code

```
ALTER DATABASE my_workday_db
  UPDATE LINKED_ZEROCOPY_CONNECTOR SET SYNC_INTERVAL_SECONDS = 43200;
```

To pick up a new or removed namespace or table without waiting for the next scheduled run, call
[SYSTEM$SYNC\_ZEROCOPY\_OBJECTS](/sql-reference/functions/system_sync_zerocopy_objects). The function starts one discovery run and returns right away:

Copy code

```
SELECT SYSTEM$SYNC_ZEROCOPY_OBJECTS('my_workday_db');
```

Both operations require the `MODIFY` or `OWNERSHIP` privilege on the catalog-linked database. To pause and resume
scheduled discovery, use [ALTER DATABASE … SUSPEND DISCOVERY and RESUME DISCOVERY](/sql-reference/sql/alter-database-zerocopy-linked), which require
the `OWNERSHIP` privilege on the database.

### Check status

The functions that work on any catalog-linked database also work on catalog-linked databases created from a Zero-Copy
connector:

- [SYSTEM$CATALOG\_LINK\_STATUS](/sql-reference/functions/system_catalog_link_status) returns the discovery status of the database, including tables that failed to load.
- [SYSTEM$GET\_CATALOG\_LINKED\_DATABASE\_CONFIG](/sql-reference/functions/system_get_catalog_linked_database_config) returns the settings of the database, such as `sync_interval_seconds` and whether discovery is suspended.
- [SYSTEM$AUTO\_REFRESH\_STATUS](/sql-reference/functions/system_auto_refresh_status) returns the table metadata refresh status of a table.

Copy code

```
SELECT SYSTEM$CATALOG_LINK_STATUS('my_workday_db');
SELECT SYSTEM$AUTO_REFRESH_STATUS('my_workday_db.my_schema.my_table');
```

## Create table as select (CTAS)

To persist query results as a native Snowflake table for use in dashboards, ML models, or data sharing:

Copy code

```
CREATE DATABASE IF NOT EXISTS my_ctas_db;
USE DATABASE my_ctas_db;

-- Snapshot a Workday table into a native Snowflake table
CREATE OR REPLACE TABLE worker_snapshot AS
SELECT *
FROM my_workday_db.my_schema.workers;

SELECT * FROM worker_snapshot LIMIT 10;
```

Unlike the mounted tables, a table created this way is a copy. It doesn’t reflect later changes in Workday until you re-create or refresh it.

## Drop a catalog-linked database

The catalog-linked database must be dropped before you can disconnect or drop the connector. Catalog-linked databases don’t support `UNDROP`. Dropping the database also drops the grants on it.

Copy code

```
DROP DATABASE my_workday_db;
```

For the full teardown sequence, see [Remove the integration](/user-guide/data-integration/zero-copy/workday-data-cloud/setup#label-workday-remove-integration). For common problems, see [Troubleshoot the Workday Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/workday-data-cloud/troubleshooting).
