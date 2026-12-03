# Set up the Workday Data Cloud Zero-Copy connector

This topic describes how to create a Zero-Copy connector for Workday Data Cloud and connect it to your Workday tenant.

The Workday connector authenticates outbound to your Workday tenant: you supply the tenant and credential values directly in the `CONNECT` statement.

For the privileges required for each operation, see [Security and privileges](/user-guide/data-integration/zero-copy/workday-data-cloud/security).

## Prerequisites

Before creating a Zero-Copy connector:

- The role used to create the connector must have `CREATE ZEROCOPY CONNECTOR` on the target schema. By default, the owner role of a schema has this privilege.
- Your Workday administrator must register an API client for integrations in your Workday tenant and supply the six values in the following table.

### Connection values from Workday

All six values are required.

| Value | Description |
| --- | --- |
| `TENANT` | Your Workday tenant name. |
| `DOMAIN` | The Workday services host name of your tenant, used to obtain an access token. For example, `impl-services1.wd12.myworkday.com`. |
| `CATALOG_ENDPOINT` | The Workday Data Cloud catalog host name of your tenant. For example, `impl-catalog.wd12.myworkday.com`. This host is different from `DOMAIN`. |
| `CLIENT_ID` | The API client identifier. |
| `CLIENT_SECRET` | The API client secret. Snowflake stores this value encrypted and never displays it. |
| `REFRESH_TOKEN` | The long-lived refresh token issued for the API client. Snowflake stores this value encrypted and never displays it. |

Expand

Show lessSee more

`DOMAIN` and `CATALOG_ENDPOINT` must be the host names of your Workday tenant only. Don’t include a path or an IP address.

Important

Updating the client secret or refresh token of a connected connector isn’t supported. If your Workday policy sets an expiry on them, plan to replace them before they expire. If either expires or is revoked, queries fail until you replace the credentials. See [Replace expired or revoked credentials](/user-guide/data-integration/zero-copy/workday-data-cloud/security#label-workday-replace-credentials).

`CLIENT_SECRET` and `REFRESH_TOKEN` are credentials. Snowflake stores them encrypted and never displays them again: they don’t appear in [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) or [SHOW ZEROCOPY CONNECTORS](/sql-reference/sql/show-zerocopy-connectors) output. Type them as string literals. For details, see [Security and privileges](/user-guide/data-integration/zero-copy/workday-data-cloud/security).

## Create a database and schema

A Zero-Copy connector is a schema-level object. Before creating one, ensure you have a target database and schema, or create new ones. For reference, see [CREATE DATABASE](/sql-reference/sql/create-database) and [CREATE SCHEMA](/sql-reference/sql/create-schema).

Copy code

```
CREATE DATABASE IF NOT EXISTS my_db;

CREATE SCHEMA IF NOT EXISTS my_db.my_schema;
```

## Create a Zero-Copy connector

You can create the connector using the Snowsight UI or SQL.

### Using Snowsight

1. Sign in to Snowsight.
2. In the navigation menu, select **Ingestion** » **Zero-Copy**.
3. On the **Workday** card, select **Connect**.
4. Enter a **Connector name**, then select the database and schema in which to create the connector.
5. Select **Create connector**.

Snowsight then prompts you for the connection values described in [Connection values from Workday](#label-workday-connection-values). To continue in the UI, see [Connect to your Workday tenant using Snowsight](#label-workday-connect-snowsight).

### Using SQL

Create the connector with [CREATE ZEROCOPY CONNECTOR](/sql-reference/sql/create-zerocopy-connector). Use a fully qualified name
(`<db>.<schema>.<connector>`).

Copy code

```
CREATE ZEROCOPY CONNECTOR IF NOT EXISTS my_db.my_schema.my_workday_connector
  PARTNER = WORKDAY;
```

After creation, the connector is in the `NEW` state. Nothing connects to Workday until you run `ALTER ZEROCOPY CONNECTOR ... CONNECT`.

## Connect to your Workday tenant

Note

The connector must be in the `NEW`, `CONNECT_ERROR`, or `DISCONNECTED` state. See [Connector states](/user-guide/data-integration/zero-copy/workday-data-cloud/security#label-workday-connector-states).

### Using SQL

Use [ALTER ZEROCOPY CONNECTOR … CONNECT](/sql-reference/sql/alter-zerocopy-connector). Replace each placeholder with the value supplied by your Workday administrator.

Copy code

```
ALTER ZEROCOPY CONNECTOR IF EXISTS my_db.my_schema.my_workday_connector
  CONNECT WITH CONFIG = (
    TENANT           = '<tenant>',
    DOMAIN           = '<workday_url>',
    CATALOG_ENDPOINT = '<workday_catalog_url>',
    CLIENT_ID        = '<client_id>',
    CLIENT_SECRET    = '<client_secret>',
    REFRESH_TOKEN    = '<refresh_token>'
  );
```

The statement returns right away. Snowflake then verifies the credentials with Workday in the background. Run [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) until the status settles:

Copy code

```
DESCRIBE ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector;
```

| `status` | Meaning |
| --- | --- |
| `CONNECTING` | Verification is in progress. Run `DESCRIBE` again. |
| `CONNECTED` | The connector is ready to use. You can now mount the catalog. |
| `CONNECT_ERROR` | Verification failed. See the `connection_error` column for the reason. |

Expand

Show lessSee more

If verification fails, read `connection_error`, correct the values, and run `CONNECT` again with all six values. Snowflake doesn’t retry a failed connection. You don’t need to drop and recreate the connector. To change the values of a connected connector, see [Replace expired or revoked credentials](/user-guide/data-integration/zero-copy/workday-data-cloud/security#label-workday-replace-credentials).

### Using Snowsight

1. In the connection panel, enter the tenant, host, and credential values described in [Connection values from Workday](#label-workday-connection-values).
2. Select **Connect**.

Snowsight redirects to the connector page, where the status is shown while Snowflake verifies the credentials. When the connector reaches `CONNECTED`, mount the catalog as described in [Explore and query Workday Data Cloud data](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data).

To review the stored configuration later, open the connector page and select the **Connector details** tab. The tab shows the non-secret options only.

## Verify connector state

To check the full details of a connector, use [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector). For Workday, the `config`
column contains the four non-secret connection values only. For a description of all output columns, see
[DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector).

Copy code

```
DESCRIBE ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector;
```

To list the connectors that the current role can see, use [SHOW ZEROCOPY CONNECTORS](/sql-reference/sql/show-zerocopy-connectors):

Copy code

```
SHOW ZEROCOPY CONNECTORS IN SCHEMA my_db.my_schema;
```

For how often Snowflake refreshes Workday table metadata and discovers new tables, see
[Data freshness and refresh](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data#label-workday-refresh-intervals).

## Remove the integration

Drop the objects in the following order. A connector that still has a catalog-linked database won’t disconnect, and a connected connector won’t drop.

### Disconnect the connector

Note

All catalog-linked databases created from the connector must be dropped before disconnecting. The connector must be in `CONNECTED` or `DISCONNECT_ERROR` state.

Copy code

```
-- 1. Drop the catalog-linked database first
DROP DATABASE IF EXISTS my_workday_db;

-- 2. Disconnect the connector
ALTER ZEROCOPY CONNECTOR IF EXISTS my_db.my_schema.my_workday_connector
  DISCONNECT;
```

The connector enters `DISCONNECTING` state. Run `DESCRIBE` until the status is `DISCONNECTED`:

Copy code

```
DESCRIBE ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector;
```

Disconnecting removes all six stored Workday values, including the credentials. To reconnect, run `CONNECT` again with all six values.

### Drop the connector

To drop a connector, use [DROP ZEROCOPY CONNECTOR](/sql-reference/sql/drop-zerocopy-connector). You can only drop a connector that is in the `NEW`, `CONNECT_ERROR`, `DISCONNECT_ERROR`, or `DISCONNECTED` state. Zero-Copy connectors don’t support `UNDROP`.

Copy code

```
DROP ZEROCOPY CONNECTOR IF EXISTS my_db.my_schema.my_workday_connector;
```

## Next steps

For common problems, see [Troubleshoot the Workday Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/workday-data-cloud/troubleshooting).

When the connector is in the `CONNECTED` state, mount the Workday Data Cloud catalog as a catalog-linked database and query the tables. See [Explore and query Workday Data Cloud data](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data).
