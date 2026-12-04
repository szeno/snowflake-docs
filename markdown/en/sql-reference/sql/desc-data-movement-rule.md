# DESCRIBE DATA MOVEMENT RULE

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact
[Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Describes the properties of a [data movement rule](/user-guide/data-movement-policies), including the creation date,
name, location, owner, movement type, and the SQL expression that defines the maximum number of rows.

DESCRIBE can be abbreviated to DESC.

See also:
:   [CREATE DATA MOVEMENT RULE](/sql-reference/sql/create-data-movement-rule) , [ALTER DATA MOVEMENT RULE](/sql-reference/sql/alter-data-movement-rule) , [DROP DATA MOVEMENT RULE](/sql-reference/sql/drop-data-movement-rule) , [SHOW DATA MOVEMENT RULES](/sql-reference/sql/show-data-movement-rules)

    [CREATE DATA MOVEMENT POLICY](/sql-reference/sql/create-data-movement-policy) , [ALTER DATA MOVEMENT POLICY](/sql-reference/sql/alter-data-movement-policy) , [DROP DATA MOVEMENT POLICY](/sql-reference/sql/drop-data-movement-policy)

## Syntax

Copy code

```
{ DESC | DESCRIBE } DATA MOVEMENT RULE <name>
```

## Parameters

`name`
:   Specifies the identifier for the data movement rule to describe.

    If the identifier contains spaces or special characters, the entire string must be enclosed in double quotes.
    Identifiers enclosed in double quotes are also case-sensitive.

    For more information, see [Identifier requirements](/sql-reference/identifiers-syntax).

## Output

The output of the command includes the following columns, which describe the properties and metadata of the object:

| Column | Data type | Description |
| --- | --- | --- |
| `created_on` | TIMESTAMP\_LTZ | Date and time when the rule was created. |
| `name` | VARCHAR | Name of the rule. |
| `database_name` | VARCHAR | Database in which the rule is stored. |
| `schema_name` | VARCHAR | Schema in which the rule is stored. |
| `owner` | VARCHAR | Name of the role that owns the rule. |
| `comment` | VARCHAR | Comment for the rule, if any. |
| `type` | VARCHAR | Movement type the rule applies to, for example `COPY_INTO_EXTERNAL_STAGE`. |
| `max_rows_signature` | VARCHAR | Parameter signature of the `MAX_ROWS` expression. The value is `()`. |
| `max_rows_body` | VARCHAR | SQL expression body of the `MAX_ROWS` expression, as written in the `CREATE` or `ALTER` statement. |

Expand

Show lessSee more

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| OWNERSHIP | Data movement rule | OWNERSHIP is a special privilege on an object that is automatically granted to the role that created the object, but can also be transferred using the [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership) command to a different role by the owning role (or any role with the MANAGE GRANTS privilege). |

Expand

Show lessSee more

A role with any privilege on the data movement rule can also describe it.

Operating on an object in a schema requires at least one privilege on the parent database and at least one privilege on the parent schema.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

- `max_rows_body` returns the expression exactly as written, so `(100)` and `100` are returned as different values.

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

The following example creates a data movement rule named `hr_snowsight_limit` and describes it:

Copy code

```
CREATE DATA MOVEMENT RULE hr_snowsight_limit
  TYPE = 'SNOWSIGHT_UI'
  MAX_ROWS AS () RETURNS INTEGER
  -> (500)
  COMMENT = 'Cap Snowsight results';

DESCRIBE DATA MOVEMENT RULE hr_snowsight_limit;
```

```
+-------------------------------+--------------------+---------------+-------------+-----------+-----------------------+--------------+--------------------+---------------+
| created_on                    | name               | database_name | schema_name | owner     | comment               | type         | max_rows_signature | max_rows_body |
|-------------------------------+--------------------+---------------+-------------+-----------+-----------------------+--------------+--------------------+---------------|
| 2026-08-19 09:15:42.123 -0700 | HR_SNOWSIGHT_LIMIT | MYDB          | PUBLIC      | DMP_ADMIN | Cap Snowsight results | SNOWSIGHT_UI | ()                 | (500)         |
+-------------------------------+--------------------+---------------+-------------+-----------+-----------------------+--------------+--------------------+---------------+
```
