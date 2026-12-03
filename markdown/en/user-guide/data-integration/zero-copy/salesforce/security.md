# Salesforce Data Cloud Zero-Copy connector: Security and privileges

This topic describes the privileges required to create and manage a Zero-Copy
connector and the catalog-linked databases created from it. For the privileges for each command, see
[CREATE ZEROCOPY CONNECTOR](/sql-reference/sql/create-zerocopy-connector), [ALTER ZEROCOPY CONNECTOR](/sql-reference/sql/alter-zerocopy-connector),
[CREATE DATABASE (zero-copy connector-linked)](/sql-reference/sql/create-database-zerocopy-linked), and [ALTER DATABASE (zero-copy connector-linked)](/sql-reference/sql/alter-database-zerocopy-linked).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| `CREATE ZEROCOPY CONNECTOR` | Schema | Required to create a Zero-Copy connector. By default, the schema owner has this privilege. |
| `OPERATE` | Zero-Copy connector | Required to disconnect the connector. |
| `USAGE` | Zero-Copy connector | Required to create a catalog-linked database from the connector. The owner role of a catalog-linked database must keep this privilege. |
| `MODIFY` | Zero-Copy connector | Required to change the connector’s properties, such as its comment. |
| Any privilege (for example, `MONITOR`) | Zero-Copy connector | Required to view the connector and to list the data shares linked to it ([SYSTEM$ZEROCOPY\_CONNECTOR\_LIST\_SHARES](/sql-reference/functions/system_zerocopy_connector_list_shares)). |
| `OWNERSHIP` | Zero-Copy connector | Required to rename or drop the connector. |
| `CREATE DATABASE` | Account | Required to create a catalog-linked database (together with `USAGE` on the connector). |
| `MODIFY` | Catalog-linked database | Required to change the database’s options with [ALTER DATABASE … UPDATE LINKED\_ZEROCOPY\_CONNECTOR](/sql-reference/sql/alter-database-zerocopy-linked). The database owner has this privilege. |
| `OWNERSHIP` | Catalog-linked database | Required to suspend or resume discovery. |
| `USAGE` | Catalog-linked database and its schemas | Required, together with `SELECT` on the views, to query the data. |
| `SELECT` | Views in the catalog-linked database | Required to query a view. |

Expand

Show lessSee more

For the privileges that a system function requires, see the reference page of the function. For example, to read the
Enrollment ID, see [SYSTEM$GET\_ZEROCOPY\_CONNECTOR\_CONFIG](/sql-reference/functions/system_get_zerocopy_connector_config).

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Transfer ownership of a catalog-linked database

The owner role of a catalog-linked database must have the `USAGE` privilege on the connector. Before
you transfer ownership with [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership), grant `USAGE` on the connector to the new owner role:

Copy code

```
GRANT USAGE ON ZEROCOPY CONNECTOR my_db.my_schema.my_sfdc_connector TO ROLE new_owner_role;

GRANT OWNERSHIP ON DATABASE my_sfdc_db TO ROLE new_owner_role COPY CURRENT GRANTS;
```

The transfer fails if the new owner role doesn’t have `USAGE` on the connector. If the owner role
loses `USAGE` later, discovery stops until you grant the privilege again.

## Connector states

A Zero-Copy connector moves through the states `NEW`, `CONNECTING`, `CONNECTED`, `CONNECT_ERROR`, `DISCONNECTING`,
`DISCONNECTED`, and `DISCONNECT_ERROR`. For the operations that each state allows, see
[Connector states](/sql-reference/sql/alter-zerocopy-connector#label-alter-zerocopy-connector-states). For a Salesforce
connector:

- You don’t run `CONNECT` in Snowflake. The connector moves to `CONNECTING` when your Salesforce administrator saves a
  Snowflake V2 Data Share Target with the connector’s Enrollment ID.
- If Salesforce Data Cloud isn’t ready yet, Snowflake retries for a while. While it retries, the `connection_error` column
  says that the connection will be retried. If the connector stays in `CONNECT_ERROR`, your Salesforce administrator
  starts the connection again from Salesforce Data Cloud. See [Troubleshoot the Salesforce Data Cloud Zero-Copy connector](/user-guide/data-integration/zero-copy/salesforce/troubleshooting).
- You create catalog-linked databases only while the connector is `CONNECTED`.
- After you disconnect, your Salesforce administrator can connect the connector again with the same Enrollment ID.
- Zero-Copy connectors and catalog-linked databases don’t support `UNDROP`.
