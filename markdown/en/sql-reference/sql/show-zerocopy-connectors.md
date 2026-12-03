# SHOW ZEROCOPY CONNECTORS

Lists the Zero-Copy connectors for which you have access privileges.
The output returns the state, partner configuration, and other properties of each connector.

See also:
:   [CREATE ZEROCOPY CONNECTOR](/sql-reference/sql/create-zerocopy-connector) , [ALTER ZEROCOPY CONNECTOR](/sql-reference/sql/alter-zerocopy-connector) , [DROP ZEROCOPY CONNECTOR](/sql-reference/sql/drop-zerocopy-connector) , [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector)

## Syntax

Copy code

```
SHOW ZEROCOPY CONNECTORS [ LIKE '<pattern>' ]
                         [ IN { ACCOUNT | DATABASE [ <db_name> ] | SCHEMA [ <schema_name> ] } ]
                         [ STARTS WITH '<name_string>' ]
                         [ LIMIT <rows> [ FROM '<name_string>' ] ]
```

## Parameters

`LIKE 'pattern'`
:   Optionally filters the command output by object name. The filter uses case-insensitive pattern matching, with support for SQL
    wildcard characters (`%` and `_`).

    For example, the following patterns return the same results:

    `... LIKE '%testing%' ...`
    `... LIKE '%TESTING%' ...`

    Default: No value (no filtering is applied to the output).

`[ IN ... ]`
:   Optionally specifies the scope of the command. Specify one of the following:

    `ACCOUNT`
    :   Returns records for the entire account.

    `DATABASE`, `DATABASE db_name`
    :   Returns records for the current database in use or for a specified database (`db_name`).

        If you specify `DATABASE` without `db_name` and no database is in use, the keyword has no effect on the output.

        Note

        Using SHOW commands without an `IN` clause in a database context can result in fewer than expected results.

        Objects with the same name are only displayed once if no `IN` clause is used. For example, if you have table `t1` in
        `schema1` and table `t1` in `schema2`, and they are both in scope of the database context you’ve specified (that is, the database
        you’ve selected is the parent of `schema1` and `schema2`), then SHOW TABLES only displays one of the `t1` tables.

    `SCHEMA`, `SCHEMA schema_name`
    :   Returns records for the current schema in use or a specified schema (`schema_name`).

        `SCHEMA` is optional if a database is in use or if you specify the fully qualified `schema_name` (for example, `db.schema`).

        If no database is in use, specifying `SCHEMA` has no effect on the output.

    If you omit `IN ...`, the scope of the command depends on whether the session currently has a database in use:

    - If a database is currently in use, the command returns the objects you have privileges to view in the database. This has the
      same effect as specifying `IN DATABASE`.
    - If no database is currently in use, the command returns the objects you have privileges to view in your account. This has the
      same effect as specifying `IN ACCOUNT`.

`STARTS WITH 'name_string'`
:   Optionally filters the command output based on the characters that appear at the beginning of
    the object name. The string must be enclosed in single quotes and is case sensitive.

    For example, the following strings return different results:

    `... STARTS WITH 'B' ...`
    `... STARTS WITH 'b' ...`

    Default: No value (no filtering is applied to the output)

`LIMIT rows [ FROM 'name_string' ]`
:   Optionally limits the maximum number of rows returned, while also enabling “pagination” of the results. The actual number of rows
    returned might be less than the specified limit. For example, the number of existing objects is less than the specified limit.

    The optional `FROM 'name_string'` subclause effectively serves as a “cursor” for the results. This enables fetching the
    specified number of rows following the first row whose object name matches the specified string:

    - The string must be enclosed in single quotes and is case sensitive.
    - The string does not have to include the full object name; partial names are supported.

    Default: No value (no limit is applied to the output)

    Note

    For SHOW commands that support both the `FROM 'name_string'` and `STARTS WITH 'name_string'` clauses, you can combine
    both of these clauses in the same statement. However, both conditions must be met or they cancel out each other and no results are
    returned.

    In addition, objects are returned in lexicographic order by name, so `FROM 'name_string'` only returns rows with a higher
    lexicographic value than the rows returned by `STARTS WITH 'name_string'`.

    For example:

    - `... STARTS WITH 'A' LIMIT ... FROM 'B'` would return no results.
    - `... STARTS WITH 'B' LIMIT ... FROM 'A'` would return no results.
    - `... STARTS WITH 'A' LIMIT ... FROM 'AB'` would return results (if any rows match the input strings).

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| Any privilege (USAGE, OPERATE, MODIFY, MONITOR, or OWNERSHIP) | Zero-Copy connector | The command lists only the connectors on which the role holds a privilege. |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Output

The command output provides connector properties and metadata in the following columns:

| Column | Description |
| --- | --- |
| `name` | Name of the connector. |
| `partner` | Data partner of the connector: `SAP_BDC`, `SALESFORCE`, or `WORKDAY`. |
| `config` | JSON object with the non-secret configuration of the connector. The keys depend on the partner. For the keys, see the output of [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector). Empty values are omitted. |
| `status` | State of the connector: `NEW`, `CONNECTING`, `CONNECTED`, `CONNECT_ERROR`, `DISCONNECTING`, `DISCONNECTED`, or `DISCONNECT_ERROR`. For the operations that each state allows, see [ALTER ZEROCOPY CONNECTOR](/sql-reference/sql/alter-zerocopy-connector). |
| `connection_error` | Message that describes why the last connect or disconnect operation failed. Empty when there is no error. |
| `share_back` | Whether share back is enabled (`true`) or not (`false`). Share back applies only to SAP® BDC connectors. |
| `database_name` | Database in which the connector resides. |
| `schema_name` | Schema in which the connector resides. |
| `owner` | Role that owns the connector. |
| `owner_role_type` | Type of the owner role. |
| `comment` | Comment for the connector. |
| `created_on` | Date and time when the connector was created. |
| `updated_on` | Date and time when the connector was last updated. |

Expand

Show lessSee more

To see the catalog-linked databases and associated shares of a connector, use [DESCRIBE ZEROCOPY CONNECTOR](/sql-reference/sql/desc-zerocopy-connector).

## Usage notes

- The command doesn’t require a running warehouse to execute.
- The command only returns objects for which the current user’s current role has been granted at least one access privilege.
- The MANAGE GRANTS access privilege implicitly allows its holder to see every object in the account. By default, only the account
  administrator (users with the ACCOUNTADMIN role) and security administrator (users with the SECURITYADMIN role) have the
  MANAGE GRANTS privilege.

- To post-process the output of this command, you can use the [pipe operator](/sql-reference/operators-flow)
  (`->>`) or the [RESULT\_SCAN](/sql-reference/functions/result_scan) function. Both constructs treat the output as a
  result set that you can query.

  For example, you can use the pipe operator or RESULT\_SCAN function to select specific columns from the SHOW
  command output or filter the rows.

  When you refer to the output columns, use [double-quoted identifiers](/sql-reference/identifiers-syntax#label-delimited-identifier) for
  the column names. For example, to select the output column `type`, specify `SELECT "type"`.

  You must use double-quoted identifiers because the output column names for SHOW commands are in lowercase.
  The double quotes ensure that the column names in the SELECT list or WHERE clause match the column names
  in the SHOW command output that was scanned.

## Examples

Show all the connectors that you have privileges to view in the account:

Copy code

```
SHOW ZEROCOPY CONNECTORS IN ACCOUNT;
```

Show the connectors in a schema:

Copy code

```
SHOW ZEROCOPY CONNECTORS IN SCHEMA my_db.my_schema;
```

Show the connectors in a database whose names start with `my_sap`:

Copy code

```
SHOW ZEROCOPY CONNECTORS LIKE 'my_sap%' IN DATABASE my_db;
```
