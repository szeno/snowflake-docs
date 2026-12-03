# DESCRIBE HTTP RULE

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

Describes the properties of an [HTTP rule](/user-guide/http-rules), including its specification.

DESCRIBE can be abbreviated to DESC.

See also:
:   [DROP HTTP RULE](/sql-reference/sql/drop-http-rule), [ALTER HTTP RULE](/sql-reference/sql/alter-http-rule), [CREATE HTTP RULE](/sql-reference/sql/create-http-rule),
    [SHOW HTTP RULES](/sql-reference/sql/show-http-rules)

## Syntax

Copy code

```
DESC[RIBE] HTTP RULE <name>
```

## Parameters

`name`
:   Specifies the identifier for the HTTP rule you want to describe.

    If the identifier contains spaces or special characters, the entire
    string must be enclosed in double quotes. Identifiers enclosed in double quotes are case-sensitive.

## Output

The command output provides HTTP rule properties and metadata in the following columns:

| Column | Description |
| --- | --- |
| `created_on` | Date and time when the HTTP rule was created. |
| `name` | Name of the HTTP rule. |
| `database_name` | Database that contains the schema in which the HTTP rule was created. |
| `schema_name` | Schema in which the HTTP rule was created. |
| `owner` | Role that has the OWNERSHIP privilege on the HTTP rule. |
| `specification` | The HTTP rule’s specification, in the normalized YAML form that Snowflake stores. It doesn’t keep the comments, layout, or key order of the specification you supplied, and it includes each destination’s port. |

Expand

Show lessSee more

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | HTTP Rule | OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege). The USAGE privilege isn’t sufficient. |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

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

## Example

Describe the HTTP rule `items_api`:

Copy code

```
DESC HTTP RULE items_api;
```

The `specification` column holds the normalized form of the rule’s specification:

Copy code

```
---
matches:
- destination:
    type: "HOST_PORT"
    value: "example.com:443"
  tls:
    http:
    - method: "GET"
      path: "/v2/items/[0-9]+"
```
