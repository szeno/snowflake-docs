# SAP® BDC Connect for Snowflake Zero-Copy connector: Security and privileges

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
| `OPERATE` | Zero-Copy connector | Required to connect and disconnect the connector, and to publish data products to SAP® BDC with [SYSTEM$SAP\_PUBLISH\_DATA\_PRODUCT](/sql-reference/functions/system_sap_publish_data_product). |
| `USAGE` | Zero-Copy connector | Required to create a catalog-linked database from the connector, and to add or remove a share (together with `OWNERSHIP` of the share). The owner role of a catalog-linked database must keep this privilege. |
| `MODIFY` | Zero-Copy connector | Required to change the connector’s properties, such as its comment and share back. |
| Any privilege (for example, `MONITOR`) | Zero-Copy connector | Required to view the connector and to list the data products shared with it ([SYSTEM$ZEROCOPY\_CONNECTOR\_LIST\_SHARES](/sql-reference/functions/system_zerocopy_connector_list_shares)). |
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

## Connector states

A Zero-Copy connector moves through the states `NEW`, `CONNECTING`, `CONNECTED`, `CONNECT_ERROR`, `DISCONNECTING`,
`DISCONNECTED`, and `DISCONNECT_ERROR`. For the operations that each state allows, see
[Connector states](/sql-reference/sql/alter-zerocopy-connector#label-alter-zerocopy-connector-states). For an SAP® BDC
connector:

- You create catalog-linked databases and enable share back only while the connector is `CONNECTED`.
- If [ALTER ZEROCOPY CONNECTOR … CONNECT](/sql-reference/sql/alter-zerocopy-connector) fails, the connector is in the `CONNECT_ERROR` state and the
  `connection_error` column shows the reason. Fix the cause and run `CONNECT` again with a new invitation link.
- Before you disconnect, drop the catalog-linked databases created from the connector and turn off share back.
- Zero-Copy connectors and catalog-linked databases don’t support `UNDROP`.

## Transfer ownership of a catalog-linked database

The role that owns a catalog-linked database must have the `USAGE` privilege on the connector. If the owner role loses
this privilege, discovery of new tables stops.

To transfer ownership of a catalog-linked database with [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership), first grant `USAGE`
on the connector to the new owner role, and then transfer the database. The transfer fails if the new owner role doesn’t
have `USAGE` on the connector:

Copy code

```
GRANT USAGE ON ZEROCOPY CONNECTOR my_db.my_schema.my_sap_connector TO ROLE new_owner_role;

GRANT OWNERSHIP ON DATABASE my_sales_order TO ROLE new_owner_role COPY CURRENT GRANTS;
```

Transferring ownership of the database doesn’t transfer ownership of the objects in it. Transfer the schemas, the
tables, the semantic view, and the `UNMASK_PII` tag too, so that Snowflake can keep maintaining them:

Copy code

```
GRANT OWNERSHIP ON ALL SCHEMAS IN DATABASE my_sales_order
  TO ROLE new_owner_role COPY CURRENT GRANTS;

GRANT OWNERSHIP ON ALL ICEBERG TABLES IN DATABASE my_sales_order
  TO ROLE new_owner_role COPY CURRENT GRANTS;

GRANT OWNERSHIP ON SEMANTIC VIEW my_sales_order."SNOWFLAKE$".<semantic_view_name>
  TO ROLE new_owner_role COPY CURRENT GRANTS;

GRANT OWNERSHIP ON TAG my_sales_order."SNOWFLAKE$".UNMASK_PII
  TO ROLE new_owner_role COPY CURRENT GRANTS;
```

To find the name of the semantic view, run `SHOW SEMANTIC VIEWS IN SCHEMA my_sales_order."SNOWFLAKE$";`.
