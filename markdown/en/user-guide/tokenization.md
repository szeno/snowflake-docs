# Tokenization

[Enterprise Edition Feature](/user-guide/intro-editions)

This feature requires Enterprise Edition (or higher). To inquire about upgrading, please contact [Snowflake Support](https://docs.snowflake.com/user-guide/contacting-support).

Tokenization replaces sensitive data, such as a credit card number or a Social Security number, with a token. A token is a realistic
substitute value that has no exploitable meaning on its own. The original value is available only from the tokenization system, so a
user or process that reads the token can’t derive the sensitive data from it.

Tokenized values stay consistent across data sets, so analysts can safely join data and discover patterns, even in non-secure test
environments. Users with the appropriate entitlements can still retrieve the original value at query run time.

## How tokenization works in Snowflake

Tokenization in Snowflake consists of the following parts:

1. **A tokenization function.** A function that converts a raw value into a token. The function can be a user-defined function (UDF)
   that contains your own tokenization logic, or an [external function](/sql-reference/external-functions-introduction) that calls a
   third-party tokenization service.
2. **A tokenization policy.** A schema-level object that calls the tokenization function when data is written to a column. The policy
   enforces tokenization on data before Snowflake stores it in the column.
3. **A masking policy for reading tokenized data.** A masking policy that calls a detokenization function at query run time, so that
   authorized users see the original value and everyone else sees the token.

The parts work together as follows:

1. A user or pipeline writes raw data to a column by using INSERT, COPY INTO, UPDATE, or MERGE.
2. The tokenization policy that is applied to the column passes each value to the tokenization function.
3. Snowflake stores the token that the function returns instead of the raw value.
4. When a user queries the column, a masking policy that is applied to the column returns either the stored token or, by calling a
   detokenization function, the original value, depending on the user’s role.

If your data is tokenized outside Snowflake before it’s loaded, for example by a tokenization provider or your own pipeline, you don’t
need a tokenization policy. You can still use a masking policy to detokenize the data at query run time, as described in
[Step 3](#label-tokenization-detokenize).

The following sections describe how to set up tokenization step by step:

- [Step 1: Set up tokenization functions](#label-tokenization-functions)
- [Step 2: Tokenize data with a tokenization policy](#label-tokenization-policy-step)
- [Step 3: Detokenize data with masking policies](#label-tokenization-detokenize)
- [Example: Tokenize and detokenize a column](#label-tokenization-example)

## Step 1: Set up tokenization functions

A tokenization policy calls a function to produce tokens. If you want to detokenize data, you also need a corresponding detokenization
function that a masking policy calls. Use either of the following kinds of functions:

- A UDF that runs in Snowflake. For details, see [User-defined functions overview](/developer-guide/udf/udf-overview).
- An external function that calls a tokenization service that runs outside Snowflake. The service can come from a partner or be your
  own.

A tokenization policy can call any function, so you can choose the kind that suits each use case.

### Use a UDF

To use a UDF:

1. Create the UDF that tokenizes data and, if you want to detokenize data, a second UDF that detokenizes it. For details, see
   [User-defined functions overview](/developer-guide/udf/udf-overview).
2. Make sure the role that owns the policy has USAGE on the UDF.
3. Call the UDF in the body of the tokenization policy or masking policy.

For a complete example, see [Example: Tokenize and detokenize a column](#label-tokenization-example).

### Use an external function

Snowflake supports external functions on AWS, Microsoft Azure, and Google Cloud Platform. External functions are included in the
Snowflake [Standard Edition](/user-guide/intro-editions#label-snowflake-editions-standard). Tokenization policies and the masking policies that detokenize data require
[Enterprise Edition](/user-guide/intro-editions#label-snowflake-editions-enterprise) or higher.

The following partners provide tokenization services that you can call from Snowflake through external functions. Tokenization policies
and masking policies work with these partners. To use these partner integrations, follow the instructions in the partner documentation
or contact the partner to begin the configuration process:

- [ALTR](https://altr.com/use-cases/tokenization/)
- [Baffle](https://baffle.io/snowflake/)
- [Capital One Databolt](https://www.capitalone.com/software/products/databolt/)
- [Comforte](https://insights.comforte.com/how-to-protect-data-on-snowflake)
- [Fortanix](https://support.fortanix.com/hc/en-us/articles/4407049792148-Using-Data-Security-Manager-with-Snowflake)
- [MicroFocus CyberRes Voltage](https://www.microfocus.com/en-us/cyberres/partners/snowflake)
- [Protegrity](https://www.protegrity.com/snowflake-partnership)
- [Privacera](https://privacera.com/partners/snowflake/)
- [SecuPI](https://www.secupi.com/solution/data-access-governance/)
- [Skyflow](https://info.skyflow.com/snowflake-partner-skyflow)
- [Spring Labs](https://springlabs.com/spring-labs-snowflake)
- [Thales](https://thalesdocs.com/ctp/ig/snowflake/index.html)

If your tokenization provider isn’t in the previous list, or you want to call a service directly, create your own external function.
Create the external function in Snowflake and configure your cloud provider environment to communicate with it. For details, see:

- [Creating external functions on AWS](/sql-reference/external-functions-creating-aws)
- [Creating external functions on Microsoft Azure](/sql-reference/external-functions-creating-azure)
- [Creating external functions on GCP](/sql-reference/external-functions-creating-gcp)

Create one external function to tokenize data and, if your provider offers a detokenization service, a second external function to
detokenize data.

### Privileges and dependencies for external functions

An external function depends on an API integration. The following table summarizes the privileges that the custom roles, such as
MASKING\_ADMIN, must have on Snowflake objects. These privileges apply to the custom roles only. The role of a user who queries or writes
to a column doesn’t need them.

| Custom role | Privilege | Object |
| --- | --- | --- |
| Owner of a tokenization policy or of a masking policy that detokenizes data | USAGE | External function |
| External function owner (that is, the role with the OWNERSHIP privilege on the external function) | USAGE | Any API integration objects that are referenced by the external function. |

Expand

Show lessSee more

## Step 2: Tokenize data with a tokenization policy

A [tokenization policy](/user-guide/tokenization-policies) enforces tokenization at ingestion. After you apply the policy to a column,
Snowflake passes every value that is written to the column to the tokenization function, and stores the token that the function
returns.

1. Create the tokenization policy. The body of the policy calls your tokenization function:

   Copy code

   ```
   CREATE TOKENIZATION POLICY my_cc_policy
     AS (col_value string)
     RETURNS string ->
       tokenize_cc(col_value);
   ```
2. Apply the policy to the column that you want to contain tokens rather than raw values:

   Copy code

   ```
   ALTER TABLE transactions
     MODIFY COLUMN credit_card
     SET TOKENIZATION POLICY my_cc_policy;
   ```

The data type of the policy’s parameter, the policy’s return value, and the column must match.

For the complete syntax, privileges, and instructions for modifying, detaching, and monitoring tokenization policies, see
[Tokenization policies](/user-guide/tokenization-policies).

## Step 3: Detokenize data with masking policies

A masking policy lets you control who sees the original value of tokenized data. The body of the masking policy calls a detokenization
function, which can be a UDF or an external function, for some users and returns the stored token for everyone else. Use SQL logic in
the body of the masking policy, such as a condition on `CURRENT_ROLE()`, to decide who sees which value.

This approach works for any column that contains tokens, whether the tokens were written by a tokenization policy or by a tokenization
provider before the data was loaded into Snowflake. You can also assign a masking policy to a tag to apply it to many columns. For
details, see [Tag-based masking policies](/user-guide/tag-based-masking-policies).

To detokenize data:

1. Create a detokenization function that corresponds to the tokenization function. If you use an external function, see
   [Step 1](#label-tokenization-functions).
2. Create a masking policy that calls the detokenization function.
3. Apply the masking policy to the column that contains tokens.

If the column also has a tokenization policy, the masking policy and the tokenization policy both stay in effect: the tokenization
policy applies when data is written, and the masking policy applies when data is read.

### Privileges for masking policies

The following table summarizes the privileges that you use to manage the masking policies that detokenize data:

| Privilege | Usage |
| --- | --- |
| APPLY | Enables executing the unset and set operations for a [masking policy](/user-guide/security-column-intro) on a column.  Note that granting the global APPLY MASKING POLICY privilege (i.e. APPLY MASKING POLICY on ACCOUNT) enables executing the DESCRIBE operation on tables and views.  For syntax examples, see [Masking policy privileges](/user-guide/security-column-intro#label-security-column-privileges-masking-policies). |
| OWNERSHIP | Grants full control over the masking policy. Required to alter most properties of a masking policy. Only a single role can hold this privilege on a specific object at a time. |

Expand

Show lessSee more

Note

Operating on a masking policy also requires USAGE or any other privilege on the parent database and schema.

For the commands that manage masking policies, see [CREATE MASKING POLICY](/sql-reference/sql/create-masking-policy). For more information about how
masking policies work, including their limitations, auditing, and troubleshooting, see [Understanding Column-level Security](/user-guide/security-column-intro) and
[Understanding Dynamic Data Masking](/user-guide/security-column-ddm-intro).

## Example: Tokenize and detokenize a column

The following example tokenizes credit card numbers when they’re written to a table, and then lets only users with the
`CUSTOMER_SERVICE` role see the original numbers. The example uses Snowflake UDFs to tokenize and detokenize the data.

You can also bring your own external functions. To do so, create the external functions as described in
[Step 1](#label-tokenization-functions), and then call them in the bodies of the policies instead of the UDFs in this example.

The role that runs the following statements needs the CREATE FUNCTION, CREATE TABLE, CREATE TOKENIZATION POLICY, and
CREATE MASKING POLICY privileges on the schema, and the APPLY TOKENIZATION POLICY and APPLY MASKING POLICY privileges on the account.

Caution

The UDFs in this example use a simple digit-substitution algorithm, with a substitution key that is stored in the function body, to
illustrate the workflow. This algorithm isn’t secure. For production data, use a tokenization service or a vetted algorithm, and protect your keys.

The masking policy is the only thing that controls who sees the original values, so the detokenization function must not be callable
outside the masking policy. The example limits USAGE on the detokenization function to the role that owns the masking policy. A role
that has USAGE on a function can also see the function body, including the key, by running DESCRIBE FUNCTION.

1. Create a UDF that tokenizes credit card numbers. The UDF replaces each digit with a different digit and keeps the other characters,
   so the token has the same format as the original value:

   Copy code

   ```
   CREATE OR REPLACE FUNCTION tokenize_cc(cc STRING)
     RETURNS STRING
     LANGUAGE SQL
     IMMUTABLE
   AS
   $$
     TRANSLATE(cc, '0123456789', '7310529846')
   $$;
   ```
2. Create a tokenization policy that calls the UDF:

   Copy code

   ```
   CREATE OR REPLACE TOKENIZATION POLICY cc_tokenization_policy
     AS (col_value STRING)
     RETURNS STRING ->
       tokenize_cc(col_value);
   ```
3. Create a table, and then apply the tokenization policy to the `credit_card` column:

   Copy code

   ```
   CREATE OR REPLACE TABLE transactions (id NUMBER, credit_card STRING);

   ALTER TABLE transactions
     MODIFY COLUMN credit_card
     SET TOKENIZATION POLICY cc_tokenization_policy;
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
5. Create a UDF that detokenizes the data, and then create a masking policy that calls it for the `CUSTOMER_SERVICE` role only:

   Copy code

   ```
   CREATE OR REPLACE FUNCTION detokenize_cc(token STRING)
     RETURNS STRING
     LANGUAGE SQL
     IMMUTABLE
   AS
   $$
     TRANSLATE(token, '7310529846', '0123456789')
   $$;

   CREATE OR REPLACE MASKING POLICY cc_detokenize_policy
     AS (val STRING) RETURNS STRING ->
       CASE
         WHEN CURRENT_ROLE() IN ('CUSTOMER_SERVICE') THEN detokenize_cc(val)
         ELSE val
       END;
   ```
6. Make sure that only the role that owns the masking policy has USAGE on the detokenization function. In this example, the role that
   runs the statements creates the function and the masking policy, so it owns both and you don’t need to grant anything. If a
   different role owns the masking policy, grant USAGE on the function to that role:

   Copy code

   ```
   GRANT USAGE ON FUNCTION detokenize_cc(STRING) TO ROLE <masking_policy_owner_role>;
   ```

   Don’t grant USAGE on the function to the roles that query the table, such as `CUSTOMER_SERVICE`. The masking policy calls the
   function for them.
7. Apply the masking policy to the same column:

   Copy code

   ```
   ALTER TABLE transactions
     MODIFY COLUMN credit_card
     SET MASKING POLICY cc_detokenize_policy;
   ```
8. Query the column as two different roles to verify the results:

   Copy code

   ```
   USE ROLE customer_service;
   SELECT credit_card FROM transactions; -- returns the original numbers

   USE ROLE analyst;
   SELECT credit_card FROM transactions; -- returns the tokens
   ```

   The `CUSTOMER_SERVICE` role sees `4111111111111111` and `5500005555555559`. Other roles see `5333333333333333` and
   `2277772222222226`.

   The roles that run these queries need SELECT on the table and USAGE on the database and schema.

## Best practices

### Keep users and roles synchronized

On AWS, synchronize the users and roles in your organization’s identity provider (IdP) with Snowflake and with your tokenization
provider, such as Protegrity. If users and roles aren’t synchronized, you can see unexpected behavior, error messages, and complex
troubleshooting for external functions, API integrations, masking policies, and tokenization policies.

One option is to use [SCIM](/user-guide/scim-intro) to keep users and roles in Snowflake synchronized with your IdP.

### Find the root cause of errors

Tokenization with external functions requires coordinating multiple systems, such as the IdP, Snowflake, Protegrity, AWS, Azure, and
GCP. When an error occurs, verify the following in Snowflake:

- Privileges and current limitations.
- External functions and API integrations.
- Tokenization policies and masking policies.
- The columns that have these policies.

For more information, see:

- [Understanding Column-level Security](/user-guide/security-column-intro)
- [Creating external functions on AWS](/sql-reference/external-functions-creating-aws)
- [Creating external functions on Microsoft Azure](/sql-reference/external-functions-creating-azure)
- [Creating external functions on GCP](/sql-reference/external-functions-creating-gcp)
