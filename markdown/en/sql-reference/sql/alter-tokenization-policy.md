# ALTER TOKENIZATION POLICY

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Replaces the body of an existing tokenization policy or sets a new comment.

If the policy is already applied to a column, changes to the policy’s body have no effect on values already written to the column.

## Syntax

Copy code

```
ALTER TOKENIZATION POLICY [ IF EXISTS ] <name> SET BODY -> <expression>

ALTER TOKENIZATION POLICY [ IF EXISTS ] <name> SET COMMENT = '<string_literal>'

ALTER TOKENIZATION POLICY [ IF EXISTS ] <name> UNSET COMMENT
```

## Parameters

`name`
:   Identifier for the tokenization policy; must be unique in the parent schema of the policy.

    The identifier value must start with an alphabetic character and cannot contain spaces or special characters unless the entire identifier
    string is enclosed in double quotes; for example, `"My object"`. Identifiers enclosed in double quotes are also case-sensitive.

    For more information, see [Identifier requirements](/sql-reference/identifiers-syntax).

`SET ...`
:   Specifies one or more properties to set for the tokenization policy:

    `BODY = expression`
    :   SQL expression that transforms the data that is passed as an argument to the tokenization policy.

        The expression can include conditional logic, built-in functions, or UDFs to transform the data.

        If a UDF or external function is used inside the tokenization policy body, the policy owner must have USAGE on the UDF or external function.

    `COMMENT = 'string_literal'`
    :   Adds a comment or overwrites the existing comment for the tokenization policy.

        Default: No value

`UNSET COMMENT`
:   Removes the comment from the tokenization policy.

## Usage notes

- You can’t change the parameter data type of the tokenization policy. If you need to change the signature, drop the policy and create a new
  one.
- Adding, removing, or changing a tokenization policy doesn’t cause any data already tokenized to be reprocessed.

## Examples

The following example updates the tokenization policy to use a new expression, where `cc_num` is the policy’s parameter:

Copy code

```
ALTER TOKENIZATION POLICY my_token_policy
        SET BODY -> db.sch1.my_tokenization(cc_num);
```

The following example updates the comment for a tokenization policy:

Copy code

```
ALTER TOKENIZATION POLICY my_token_policy SET COMMENT = 'Updated tokenization comment';
```
