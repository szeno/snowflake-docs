# Workday Data Cloud Zero-Copy connector: Security and privileges

This topic describes the privileges required to create and manage a Zero-Copy connector for Workday Data Cloud, how Snowflake protects the Workday credentials, and the states a connector moves through. For the privileges for each command, see [CREATE ZEROCOPY CONNECTOR](/sql-reference/sql/create-zerocopy-connector), [ALTER ZEROCOPY CONNECTOR](/sql-reference/sql/alter-zerocopy-connector), [CREATE DATABASE (zero-copy connector-linked)](/sql-reference/sql/create-database-zerocopy-linked), and [ALTER DATABASE (zero-copy connector-linked)](/sql-reference/sql/alter-database-zerocopy-linked).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| `CREATE ZEROCOPY CONNECTOR` | Schema | Required to create a Zero-Copy connector. By default, the schema owner has this privilege. |
| `OPERATE` | Zero-Copy connector | Required to connect and disconnect the connector. |
| `USAGE` | Zero-Copy connector | Required to create a catalog-linked database from the connector. The owner role of a catalog-linked database must keep this privilege. |
| `MODIFY` | Zero-Copy connector | Required to change the connector’s properties, such as its comment. |
| Any privilege (for example, `MONITOR`) | Zero-Copy connector | Required to view the connector and to list the Workday namespaces available to it ([SYSTEM$ZEROCOPY\_CONNECTOR\_LIST\_SHARES](/sql-reference/functions/system_zerocopy_connector_list_shares)). |
| `OWNERSHIP` | Zero-Copy connector | Required to rename or drop the connector. |
| `CREATE DATABASE` | Account | Required to create a catalog-linked database (together with `USAGE` on the connector). |
| `MODIFY` | Catalog-linked database | Required to change the discovery interval. The database owner has this privilege. |
| `OWNERSHIP` | Catalog-linked database | Required to suspend or resume discovery. |

Expand

Show lessSee more

For the privileges that a system function requires, see the reference page of the function.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Credential handling

The `CONNECT` statement takes six values from your Workday tenant. Snowflake treats two of them as credentials:

- `CLIENT_SECRET`
- `REFRESH_TOKEN`

Snowflake stores both encrypted and never displays them again. They don’t appear in [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) or [SHOW ZEROCOPY CONNECTORS](/sql-reference/sql/show-zerocopy-connectors) output.

Snowflake doesn’t return the stored credentials. Keep them in your own secret store if you need them again, or have your Workday administrator reissue them. `ALTER ... DISCONNECT` removes all six stored values from the connector.

[SYSTEM$GET\_ZEROCOPY\_CONNECTOR\_CONFIG](/sql-reference/functions/system_get_zerocopy_connector_config) doesn’t apply to Workday connectors, because Workday doesn’t need an enrollment code or any other value from Snowflake. Use [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) to review the stored values.

## Replace expired or revoked credentials

If your Workday policy sets an expiry on the client secret or refresh token, or if either is revoked, queries against the mounted tables fail until you replace the credentials. The connector still shows `CONNECTED`. Updating the credentials of a connected connector isn’t supported, so disconnect and reconnect it:

1. Ask your Workday administrator to issue a new client secret, refresh token, or both.
2. Drop every catalog-linked database created from the connector. Record its grants first, because they’re dropped with the database.

   Copy code

   ```
   DROP DATABASE my_workday_db;
   ```
3. Disconnect the connector and run `DESCRIBE ZEROCOPY CONNECTOR` until `status` is `DISCONNECTED`:

   Copy code

   ```
   ALTER ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector DISCONNECT;

   DESCRIBE ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector;
   ```
4. Connect again with all six values, including the new credentials, and wait for `status` to be `CONNECTED`:

   Copy code

   ```
   ALTER ZEROCOPY CONNECTOR my_db.my_schema.my_workday_connector
     CONNECT WITH CONFIG = (
       TENANT           = '<tenant>',
       DOMAIN           = '<workday_url>',
       CATALOG_ENDPOINT = '<workday_catalog_url>',
       CLIENT_ID        = '<client_id>',
       CLIENT_SECRET    = '<new_client_secret>',
       REFRESH_TOKEN    = '<new_refresh_token>'
     );
   ```
5. Re-create the catalog-linked databases and their grants. See [Explore and query Workday Data Cloud data](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data).

Reconnecting resets the table metadata refresh interval to the default of 4 hours. If you changed it, set it again. See [Table metadata refresh](/user-guide/data-integration/zero-copy/workday-data-cloud/explore-data#label-workday-auto-refresh).

## Read-only access

Catalog-linked databases created from a Workday connector are read-only. Workday remains the system of record, so all writes happen in Workday.

## Connector states

A Zero-Copy connector moves through the states `NEW`, `CONNECTING`, `CONNECTED`, `CONNECT_ERROR`, `DISCONNECTING`,
`DISCONNECTED`, and `DISCONNECT_ERROR`. For the operations that each state allows, see
[Connector states](/sql-reference/sql/alter-zerocopy-connector#label-alter-zerocopy-connector-states). For a Workday
connector:

- The connector moves to `CONNECTING` as soon as [ALTER ZEROCOPY CONNECTOR … CONNECT](/sql-reference/sql/alter-zerocopy-connector) stores the credentials, not when
  Workday confirms them. Run `DESCRIBE ZEROCOPY CONNECTOR` until the status is `CONNECTED` or `CONNECT_ERROR`.
- If verification fails, the connector is in the `CONNECT_ERROR` state and the `connection_error` column shows the
  reason. Snowflake doesn’t retry. Correct the values and run `CONNECT` again.
- You create catalog-linked databases only while the connector is `CONNECTED`.
- Before you disconnect, drop the catalog-linked databases created from the connector.
- Zero-Copy connectors and catalog-linked databases don’t support `UNDROP`.
