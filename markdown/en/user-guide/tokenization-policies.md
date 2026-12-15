# Tokenization policies

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

A tokenization policy lets you tokenize data during ingestion so that sensitive data is never written to a protected table. For example, you can
use a tokenization policy so that a 16-digit credit card number is replaced with a different 16-digit number before it is stored. The
different 16-digit number is a token.

When data is written to a column that has a tokenization policy, Snowflake tokenizes the data before it stores it in the column. For an overview of tokenization in Snowflake, see [Tokenization](/user-guide/tokenization).

Tokenized values are realistic and consistent across data sets so analysts can safely join data and discover patterns, even in non-secure
test environments.

## How a tokenization policy works

You define a tokenization policy to call a function that produces tokens from raw data. The function can be an external function that
calls a third-party tokenization service, or a user-defined function (UDF) that contains your own tokenization logic. After the policy is
created, you assign it to a column that contains sensitive data. When incoming data is written to the column, Snowflake inserts tokens
that are produced by the function instead of original values.

Implementing a tokenization policy consists of the following tasks:

1. Decide how to produce tokens. You can use a third-party tokenization provider, or write your own tokenization logic in a UDF. For a
   partial list of vendors who provide tokenization services, see [The following partners provide tokenization services that you can call from…](/user-guide/tokenization#label-external-tokenization-partners).
2. In Snowflake, define the tokenization function. For a third-party service, define an
   [external function](/sql-reference/external-functions-introduction). An external function calls executable code that is stored and
   executed outside Snowflake. In this case, the executable code is the tokenization service. For your own logic, define a UDF. For
   details, see [Step 1: Set up tokenization functions](/user-guide/tokenization#label-tokenization-functions).
3. [Create a tokenization policy](#label-tokenization-policy-create) that includes the function in the body of the tokenization policy.
   The function is called at ingestion time.
4. [Assign the tokenization policy](#label-tokenization-policy-apply) to the column that you want to contain tokens rather than raw
   values.

After a tokenization policy is applied to a column, the tokenization function converts raw data to a token whenever one of the following
DML commands is executed on the column:

- [INSERT](/sql-reference/sql/insert)
- [UPDATE](/sql-reference/sql/update)
- [MERGE](/sql-reference/sql/merge)
- [COPY INTO](/sql-reference/sql/copy-into-table) (not supported yet, coming soon)
- [Snowpipe](/user-guide/data-load-snowpipe-intro) (not supported yet, coming soon)

If the tokenization function called from a tokenization policy has a corresponding detokenization function, tokenized values that are
stored in Snowflake can be detokenized at query run time. For more information, see [Detokenize data](#label-tokenization-policy-detokenize).

## Create a tokenization policy

Run a CREATE TOKENIZATION POLICY command to create a new tokenization policy, as shown in the following example:

Copy code

```
CREATE TOKENIZATION POLICY my_cc_policy
  AS (col_value string)
  RETURNS string ->
    db.sch1.my_tokenization_code (col_value);
```

In this example, the following descriptions and behavior are true:

> - `my_cc_policy` is the name of the tokenization policy.
> - `col_value` is the name of the policy’s parameter. When you apply the policy to a column, values written to the column are passed as
>   arguments to the policy using this parameter.
> - `string` is the data type of the policy’s parameter and of the policy’s return value. The parameter, the return value, and the column
>   to which the policy is applied must have the same data type.
> - `my_tokenization_code` is the name of the function that produces tokens. In this example, it’s an external function that calls a
>   tokenization service. It can also be a UDF. The function converts the value of the `col_value` parameter into a token.

For the complete syntax to create a tokenization policy, see [CREATE TOKENIZATION POLICY](/sql-reference/sql/create-tokenization-policy).

## Apply a tokenization policy to a column

To write tokenized data to a column during ingestion, you need to apply the tokenization policy to the column by using the following syntax:

Copy code

```
ALTER TABLE <table> MODIFY COLUMN <col>
  SET TOKENIZATION POLICY <policy> [ USING ( <cond_col_1> [ , <cond_col_2> ... ] ) ] [ FORCE ]
```

Where:

- `USING ( cond_col_1 [ , cond_col_2 ... ] )`

  Applies a conditional tokenization policy. Snowflake passes the value that is written to the column as the first argument of the
  policy, and passes the listed columns, in order, as the remaining arguments. Don’t include the column that you’re applying the policy
  to.
- `FORCE`

  Replaces a tokenization policy that is already set on the column, in a single statement.

For example, to apply the `my_cc_policy` tokenization policy to the `credit_card` column of the `transactions` table, run the
following command:

Copy code

```
ALTER TABLE transactions
  MODIFY COLUMN credit_card
  SET TOKENIZATION POLICY my_cc_policy;
```

When data is written to the `credit_card` column, each value is passed as an argument to the `my_cc_policy` tokenization policy. The
data type of the `credit_card` column must match the data type of the policy’s parameter.

You can also set a tokenization policy on a tag, so that Snowflake tokenizes the data that is written to any column that has the tag. For
more information, see [Tag-based tokenization policies](/user-guide/tag-based-tokenization-policies).

To replace the tokenization policy on the column with a different policy, add the `FORCE` option:

Copy code

```
ALTER TABLE transactions
  MODIFY COLUMN credit_card
  SET TOKENIZATION POLICY new_cc_policy FORCE;
```

## Work with existing tokenization policies

The following sections contain common tasks when you work with an existing tokenization policy:

- [Modify a tokenization policy](#modify-a-tokenization-policy)
- [Detach a tokenization policy](#detach-a-tokenization-policy)
- [Monitor and examine tokenization policies](#monitor-and-examine-tokenization-policies)

### Modify a tokenization policy

Run an [ALTER TOKENIZATION POLICY](/sql-reference/sql/alter-tokenization-policy) command to modify an existing tokenization policy. You can modify the comment and the body that
calls the external function, but you cannot change the arguments or return type of the policy.

For example, to modify the body of the `my_cc_policy` tokenization policy so it calls the `new_tokenize_cc` function, run the
following command:

Copy code

```
ALTER TOKENIZATION POLICY my_cc_policy
    SET BODY -> db.sch1.new_tokenize_cc(cc_num);
```

Where `cc_num` is the parameter of the tokenization policy’s signature that was defined when the policy was created.

Modifying the body of a tokenization policy to call a new tokenization service has no effect on tokens that already exist in the column.

### Detach a tokenization policy

When you detach a tokenization policy from a column, raw data — rather than tokens — is written to the table. Run an ALTER TABLE … MODIFY
COLUMN command to detach a policy from a column, as shown in the following example:

Copy code

```
ALTER TABLE transactions
  MODIFY COLUMN credit_card
  UNSET TOKENIZATION POLICY;
```

### Monitor and examine tokenization policies

You can run a [SHOW TOKENIZATION POLICIES](/sql-reference/sql/show-tokenization-policies) command to list all of the tokenization policies in the account, database, or schema.

To see the definition of a specific tokenization policy, including its signature and body, run a [DESCRIBE TOKENIZATION POLICY](/sql-reference/sql/desc-tokenization-policy)
command.

## Detokenize data

Third parties who provide the tokenization service that is called by the tokenization policy often provide a detokenization service to
obtain the original value from a token. If a column contains tokens, you can define a [masking policy](/user-guide/security-column-intro)
so that it calls the detokenization function to return the actual value instead of the token. You can use SQL logic in the body of the
masking policy to return the actual value for some users while returning the stored token for others.

Suppose you applied a tokenization policy to the column `credit_card` to write tokens to the column instead of actual credit card numbers.
To reveal the actual value to some users, create a masking policy that calls the detokenization function that corresponds to the
tokenization function that is used in the tokenization policy, and then apply the masking policy to the `credit_card` column.

For the complete procedure, including the privileges, an example masking policy, and how to verify the results, see
[Step 3: Detokenize data with masking policies](/user-guide/tokenization#label-tokenization-detokenize).

## Limitations and considerations

- A tokenization policy tokenizes data that is written to the column after you apply the policy. It doesn’t tokenize rows that are
  already in the column. To tokenize existing data, create a new column, apply the tokenization policy to it, copy the existing data
  into the new column, and then write new rows to the new column.
- Writes from external engines (non-Snowflake engines) to Iceberg tables that have a tokenization policy aren’t supported when you use
  the Horizon Iceberg REST catalog (IRC) endpoint. If an external engine writes to the table through a different catalog, Snowflake
  can’t detect the write, and the data isn’t tokenized.
- [Snowpipe Streaming classic architecture](/user-guide/snowpipe-streaming/snowpipe-streaming-classic-overview) isn’t supported on
  tables that have a tokenization policy.
- [COPY INTO](/sql-reference/sql/copy-into-table) with `LOAD_MODE = ADD_FILES_COPY` or `LOAD_MODE = ADD_FILES_REFERENCE` isn’t supported
  on an Iceberg table that has a tokenization policy on any column, whether the policy is applied directly or through a tag. These load
  modes register the staged Parquet files without evaluating their rows, so the policy can’t tokenize the values. To load the files, use
  COPY INTO without a lightweight load mode.
- If a tokenization policy calls an external function, [COPY INTO](/sql-reference/sql/copy-into-table) supports only
  `ON_ERROR = ABORT_STATEMENT`. Any other `ON_ERROR` value returns an error.
- You can’t apply a tokenization policy directly to materialized views, dynamic tables, external tables, hybrid tables, or virtual columns.
- Snowflake tokenizes data again if it’s already tokenized. This can happen when you load tokenized data, or when INSERT … SELECT,
  CTAS, or a dynamic table copies a tokenized column into a column that has a tokenization policy.
- A tokenization policy protects the value that is stored in the column. It doesn’t protect copies of the data that are stored outside
  of the table that has the policy, such as staged files, literals and bind values in the text of SQL statements, error tables, and load
  errors.

## Access control requirements

| Task | Required privileges | Notes |
| --- | --- | --- |
| Create a tokenization policy | CREATE TOKENIZATION POLICY on the schema that contains the policy. |  |
|  | USAGE on the external function or UDF that the tokenization policy calls. |  |
| Apply or detach a tokenization policy | One of the following privileges:   - APPLY TOKENIZATION POLICY on the account. - Both of the following privileges:   - APPLY on the tokenization policy.   - OWNERSHIP on the table. |  |
| Modify or drop a tokenization policy | OWNERSHIP on the tokenization policy. |  |
| List and describe tokenization policies | One of the following privileges:   - APPLY on the tokenization policy. - APPLY TOKENIZATION POLICY on the account. - OWNERSHIP on the tokenization policy. |  |

Expand

Show lessSee more
