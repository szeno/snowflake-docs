# Tag-based tokenization policies

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

A [tokenization policy](/user-guide/tokenization-policies) is a schema-level object that calls a function to tokenize data when it’s
written to a column. A [tag](/user-guide/object-tagging/introduction) is a schema-level object that can be assigned to another object,
including databases, schemas, tables, views, and columns. *Tag-based tokenization policies* combine the object tagging and tokenization
policy features to allow a tokenization policy to be set on a tag using an ALTER TAG command. When a tokenization policy is set on a
tag, Snowflake tokenizes the data that is written to a column whenever the tag is set on the column.

For tag inheritance and propagation, see [Understanding tag inheritance and propagation](/user-guide/tag-based-policies#label-tag-based-policies-inheritance) in [Attribute-based access control (ABAC) using tag-based policies](/user-guide/tag-based-policies).

## Before you begin

Before you implement tag-based tokenization policies, you should determine how tags and tokenization policies are currently being used in
your account. Use the following steps:

1. Identify the existing tags and their string values in your Snowflake account.

   - Query the Account Usage [TAG REFERENCES](/sql-reference/account-usage/tag_references) view to obtain all tags and their assigned
     string values.
   - Optionally, query the Account Usage [TAGS](/sql-reference/account-usage/tags) view to obtain a list of tags to ensure that
     duplicate tag naming doesn’t occur later while using tag-based tokenization policies.
2. Identify the existing tokenization policies and their definitions in your Snowflake account.

   - Run the [SHOW TOKENIZATION POLICIES](/sql-reference/sql/show-tokenization-policies) command to obtain a list of existing tokenization policies.
   - Decide whether these policies, in their current form, can be assigned to tags. If necessary, run the
     [DESCRIBE TOKENIZATION POLICY](/sql-reference/sql/desc-tokenization-policy) command to obtain the policy definition.

## Workflow for using a tag-based tokenization policy

1. Create a tag using the [CREATE TAG](/sql-reference/sql/create-tag) command or use an existing tag.
2. Create a tokenization policy using the [CREATE TOKENIZATION POLICY](/sql-reference/sql/create-tokenization-policy) command or use an existing policy.
3. Set the tokenization policy on the tag using an [ALTER TAG](/sql-reference/sql/alter-tag) command.

   For example:

   Copy code

   ```
   ALTER TAG my_tag SET TOKENIZATION POLICY cc_tokenization_policy;
   ```
4. Set the tag on a column.

   For example:

   Copy code

   ```
   ALTER TABLE transactions MODIFY COLUMN credit_card SET TAG my_tag = 'pii';
   ```

   You can also set the tag at the database, schema, or table level. Snowflake tokenizes only the columns whose data type matches the
   data type of the tokenization policy that is set on the tag.
5. Write data to the column, and then query the data to verify that Snowflake tokenizes the data as intended.

For an end-to-end example of this workflow, see [Example: Tokenize a column by using a tag](#label-tag-based-tp-examples).

## Conditional arguments

A tokenization policy that has more than one argument can be set on a tag. After you set the tag on a column, Snowflake passes the value
that is written to the column as the first argument of the policy. The additional arguments map to columns in the same table by name.

## Remove a tokenization policy from a tag

To remove a tokenization policy from a tag, use the ALTER TAG statement with the UNSET TOKENIZATION POLICY clause.

Copy code

```
ALTER TAG my_tag UNSET TOKENIZATION POLICY cc_tokenization_policy;
```

After you remove the policy, Snowflake doesn’t tokenize data that is written to the columns that are protected by the tag.

## Replace a tokenization policy on a tag

You have two options to replace the tokenization policy for a tag-based policy with a different tokenization policy.

Option 1:
:   Unset the policy from a tag in one statement and then set a new policy on the tag in a different statement:

    Copy code

    ```
    ALTER TAG my_tag UNSET TOKENIZATION POLICY cc_tokenization_policy_1;

    ALTER TAG my_tag SET TOKENIZATION POLICY cc_tokenization_policy_2;
    ```

Option 2:
:   Use the `FORCE` keyword to replace the policy in a single statement.

    Note that using the `FORCE` keyword replaces the tokenization policy that has the same [data type](/sql-reference-data-types) as the new
    policy. Tokenization policies of other data types that are set on the tag stay in place.

    > Copy code
    >
    > ```
    > ALTER TAG my_tag SET TOKENIZATION POLICY cc_tokenization_policy_2 FORCE;
    > ```

Important

Exercise caution when replacing a tokenization policy on a tag.

If you replace the policy in two separate statements, Snowflake doesn’t tokenize the data that is written to the protected columns in the
time interval between the UNSET and SET operations. That data is stored as raw values.

Before you replace a policy, consult your internal data administrators to coordinate the best approach.

## Deleting tag-based tokenization policies

The following restrictions apply when attempting to delete a tag-based tokenization policy:

- A tag can’t be [dropped](/sql-reference/sql/drop-tag) if it is assigned to a tokenization policy.
- A tokenization policy can’t be [dropped](/sql-reference/sql/drop-tokenization-policy) if it is assigned to a tag.
- A database or schema can’t be dropped if it contains a tag with a tokenization policy.
- A database or schema can’t be dropped if it contains a tokenization policy that is set on a tag.

To delete either the tag or the tokenization policy, you must first run an ALTER TAG … UNSET TOKENIZATION POLICY command to remove the
association between the tag and policy.

## Access control requirements

| Task | Required privileges/roles | Notes |
| --- | --- | --- |
| Set a tokenization policy on a tag | APPLY TOKENIZATION POLICY on the account |  |
| Set a tag-based tokenization policy on a column, table, or view | One of the following:   - GRANT APPLY TAG on the account - GRANT APPLY on the tag |  |
| Set a tag-based tokenization policy on a database/schema | - APPLY TOKENIZATION POLICY on the account - One of the following:   - GRANT APPLY TAG on the account   - GRANT APPLY on the tag |  |
| Unset a tokenization policy from a tag | APPLY TOKENIZATION POLICY on the account |  |

Expand

Show lessSee more

## Example: Tokenize a column by using a tag

This example sets a tokenization policy on a tag, and then sets the tag on a column. As a result, Snowflake tokenizes the data that is
written to the column.

The example uses the `tokenize_cc` UDF and the `cc_tokenization_policy` tokenization policy that are created in steps 1 and 2 of
[Example: Tokenize and detokenize a column](/user-guide/tokenization#label-tokenization-example). The role that runs the statements needs the following privileges:

- The CREATE TAG and CREATE TABLE privileges on the schema.
- The APPLY TOKENIZATION POLICY and APPLY TAG privileges on the account.

1. Create a tag:

   Copy code

   ```
   CREATE OR REPLACE TAG pii;
   ```
2. Set the tokenization policy on the tag:

   Copy code

   ```
   ALTER TAG pii SET TOKENIZATION POLICY cc_tokenization_policy;
   ```
3. Create a table, and then set the tag on the `credit_card` column:

   Copy code

   ```
   CREATE OR REPLACE TABLE transactions (id NUMBER, credit_card STRING);

   ALTER TABLE transactions
     MODIFY COLUMN credit_card
     SET TAG pii = 'credit_card';
   ```
4. Insert credit card numbers, and then query the table:

   Copy code

   ```
   INSERT INTO transactions VALUES
     (1, '4111111111111111'),
     (2, '5500005555555559');

   SELECT * FROM transactions;
   ```

   ```
   +----+------------------+
   | ID | CREDIT_CARD      |
   |----+------------------|
   |  1 | 5333333333333333 |
   |  2 | 2277772222222226 |
   +----+------------------+
   ```

   Snowflake stored the tokens instead of the original numbers.

## Limitations and considerations

- If a tokenization policy is directly applied to a column and a tag-based tokenization policy is also set on the same column, the
  directly applied tokenization policy takes precedence.
- A tag can support one tokenization policy for each [data type](/sql-reference-data-types). For example, if a tag already has a
  tokenization policy for the NUMBER data type, you can’t assign another tokenization policy with the NUMBER data type to the same tag.
- Snowflake tokenizes a column only when the data type of the column matches the data type of the tokenization policy that is set on the
  tag. When you set the tag on a table, schema, or database, columns of other data types that inherit the tag aren’t tokenized.
- A policy can’t be assigned to a system tag.
- A column can’t be associated with more than one tag-based tokenization policy.
- If a different type of data protection policy, such as a masking policy, is assigned to a tag, you can’t set a tokenization policy on
  the same tag.
- The limitations and considerations in [tokenization policy limitations](/user-guide/tokenization-policies#label-tokenization-policy-limitations) also apply to
  tag-based tokenization policies.
