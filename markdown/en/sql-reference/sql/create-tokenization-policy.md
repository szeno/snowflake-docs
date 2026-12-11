# CREATE TOKENIZATION POLICY

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Creates a new [tokenization policy](/user-guide/tokenization-policies) in the current or specified schema, or replaces an existing tokenization policy.

## Syntax

Copy code

```
CREATE [ OR REPLACE ] TOKENIZATION POLICY [ IF NOT EXISTS ] <name>
        AS ( <col_param> <col_type> )
        RETURNS <col_type> -> <tokenization_expression>
        [ COMMENT = '<string_literal>' ]
```

## Required parameters

`name`
:   Identifier for the tokenization policy; must be unique for your schema.

    The identifier value must start with an alphabetic character and cannot contain spaces or special characters unless the entire identifier
    string is enclosed in double quotes; for example, `"My object"`. Identifiers enclosed in double quotes are also case-sensitive.

    For more information, see [Identifier requirements](/sql-reference/identifiers-syntax).

`AS ( col_param col_type )`
:   Signature of the tokenization policy; specifies the parameter and its data type. When you apply the tokenization policy to a column,
    values written to that column are first passed through this policy using this parameter.

    The data type of the parameter must match the following data types:

    - Data type of the column that has the policy attached to it.
    - Data type that is specified by RETURNS.

`RETURNS col_type`
:   Specifies the data type of the value that is returned by the tokenization policy.

`tokenization_expression`
:   SQL expression that transforms the data that is passed as an argument to the tokenization policy.

    The expression can include conditional logic, built-in functions, or UDFs to transform the data.

    If a UDF or external function is used inside the tokenization policy body, the policy owner must have USAGE on the UDF or external function.

## Optional parameters

`COMMENT = 'string_literal'`
:   Adds a comment or overwrites an existing comment for the tokenization policy.

## Access control requirements

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| CREATE TOKENIZATION POLICY | Schema |  |

Expand

Show lessSee more

Operating on an object in a schema requires at least one privilege on the parent database and at least one privilege on the parent schema.

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Usage notes

Attention

Customers should ensure that no personal data (other than for a User object), sensitive data, export-controlled data, or other regulated data is entered as metadata when using the Snowflake service. For more information, see [Metadata fields in Snowflake](/sql-reference/metadata).

- The OR REPLACE and IF NOT EXISTS clauses are mutually exclusive. They can’t both be used in the same statement.
- CREATE OR REPLACE *<object>* statements are atomic. That is, when an object is replaced, the old object is deleted and the new object is created in a single transaction.

## Example

The following example creates a tokenization policy that tokenizes data being written to the column of a table:

Copy code

```
CREATE OR REPLACE TOKENIZATION POLICY ssn_token_policy
        AS (ssn_value string)
        RETURNS string -> my_tokenize_func(ssn_value)
        COMMENT = 'Used for SSN tokenization';
```
