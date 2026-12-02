# DROP ZEROCOPY CONNECTOR

Removes a Zero-Copy connector from the schema.

See also:
:   [CREATE ZEROCOPY CONNECTOR](/sql-reference/sql/create-zerocopy-connector) , [ALTER ZEROCOPY CONNECTOR](/sql-reference/sql/alter-zerocopy-connector) , [SHOW ZEROCOPY CONNECTORS](/sql-reference/sql/show-zerocopy-connectors) , [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector)

## Syntax

Copy code

```
DROP ZEROCOPY CONNECTOR [ IF EXISTS ] <name>
```

## Parameters

`name`
:   Specifies the identifier for the connector to drop. If the identifier contains spaces, special characters,
    or mixed-case characters, the entire string must be enclosed in double quotes. Identifiers enclosed
    in double quotes are also case-sensitive.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Zero-Copy connector | OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege). |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- You can drop a connector only when it’s in the `NEW`, `CONNECT_ERROR`, `DISCONNECTED`, or `DISCONNECT_ERROR` state.
  To drop a connected connector, first drop its catalog-linked databases, turn off share back if it’s enabled, and run
  [ALTER ZEROCOPY CONNECTOR … DISCONNECT](/sql-reference/sql/alter-zerocopy-connector).
  When [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector) shows the `DISCONNECTED` state, drop the connector.
- Dropped Zero-Copy connectors can’t be recovered with `UNDROP`.

- When the IF EXISTS clause is specified and the target object doesn’t exist, the command completes successfully
  without returning an error.

## Examples

Drop a connector:

Copy code

```
DROP ZEROCOPY CONNECTOR my_db.my_schema.my_sfdc_connector;
```

Drop a connector, but don’t raise an error if the connector doesn’t exist:

Copy code

```
DROP ZEROCOPY CONNECTOR IF EXISTS my_db.my_schema.my_sfdc_connector;
```
