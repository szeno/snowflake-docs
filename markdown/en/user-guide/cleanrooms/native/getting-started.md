# Native availability of Snowflake Data Clean Rooms: Get started

[Preview Feature](/release-notes/preview-features) — Open

Available to all accounts.

This tutorial walks you through an end-to-end collaboration workflow between two Snowflake accounts using native availability of
Snowflake Data Clean Rooms. You run an overlap analysis that combines customer data from both accounts, without either account
seeing the other account’s underlying data.

The tutorial uses two accounts with the following collaboration roles:

- **Account A** is the collaboration owner, a data provider, and an analysis runner. Its alias in the collaboration is `alice`.
- **Account B** is a data provider. Its alias in the collaboration is `bob`.

Each account shares a table of customers in the collaboration. Account A creates a template that finds the customers who appear in
both tables, and then runs that template to measure the overlap between its customers and account B’s customers. Account A can see
only the aggregated results of the template, not account B’s underlying data.

In this tutorial, you set up roles, create offerings, create and join a collaboration, and run an analysis. Then you share a new
version of a data offering, review the collaboration’s activity history, and clean up.

If you’re new to collaborations, see [Collaborator roles in Collaboration Data Clean Rooms](/user-guide/cleanrooms/roles) to learn
about owners, data providers, and analysis runners.

## Run the tutorial in notebooks

You can also run this tutorial in [Snowflake Notebooks](/user-guide/ui-snowsight/notebooks). Download one notebook for each
account, and then import it into that account in Snowsight:

- [Account A notebook (owner and analysis runner)](/static/samples/clean-rooms/native/DCR-Native-Availability-Account-A-Owner.ipynb)
- [Account B notebook (data provider)](/static/samples/clean-rooms/native/DCR-Native-Availability-Account-B-Provider.ipynb)

Each notebook contains the commands for its account, in tutorial order. It also shows when to wait for the other account and which
values to send to it. Set the variables at the top of each notebook before you run it.

## Prerequisites

Before you begin, make sure that you have the following:

- Two Snowflake accounts. You can use accounts in the same organization or in different organizations. Native availability of Data Clean Rooms isn’t
  supported in government regions or in Virtual Private Snowflake (VPS) deployments.
- In both accounts, access to the `ACCOUNTADMIN` role, or to a role that can create roles and grant account-level privileges.
- A warehouse in each account. Both accounts use their warehouse to create sample data, and account A also uses its warehouse to
  run the analysis.

## Step 1: Set up roles and sample data

In this step, you create a sample customer table and a role named `dcr_admin` in each account, and grant the role the privileges
that it needs for its part of the collaboration. You also create a schema for offerings in each account. To create a data offering,
the role must be able to select from the table that it shares.

The two sample tables share a `hashed_email` column that contains SHA-256 hashes of customer email addresses. About half of the
email addresses appear in both tables, so the tables overlap.

In **account A**, create the sample data and a role that can create collaborations, data offerings, and template offerings:

Copy code

```
USE ROLE ACCOUNTADMIN;

CREATE DATABASE IF NOT EXISTS alice_db;
CREATE OR REPLACE TABLE alice_db.public.customers AS
  SELECT SHA2('user' || (SEQ4() + 500) || '@example.com', 256) AS hashed_email
  FROM TABLE(GENERATOR(ROWCOUNT => 1000));

CREATE ROLE IF NOT EXISTS dcr_admin;
GRANT ROLE dcr_admin TO USER <user_name>;
GRANT CREATE COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
GRANT USAGE ON WAREHOUSE <warehouse_name> TO ROLE dcr_admin;
GRANT USAGE ON DATABASE alice_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA alice_db.public TO ROLE dcr_admin;
GRANT SELECT ON TABLE alice_db.public.customers TO ROLE dcr_admin;

CREATE DATABASE IF NOT EXISTS my_dcr_db;
CREATE SCHEMA IF NOT EXISTS my_dcr_db.offerings;
GRANT USAGE ON DATABASE my_dcr_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA my_dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION DATA OFFERING ON SCHEMA my_dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION TEMPLATE OFFERING ON SCHEMA my_dcr_db.offerings TO ROLE dcr_admin;
```

In **account B**, create the sample data and a role that can join collaborations and create data offerings:

Copy code

```
USE ROLE ACCOUNTADMIN;

CREATE DATABASE IF NOT EXISTS bob_db;
CREATE OR REPLACE TABLE bob_db.public.customers AS
  SELECT
    SHA2('user' || SEQ4() || '@example.com', 256) AS hashed_email,
    ARRAY_CONSTRUCT('gold', 'silver', 'bronze')[UNIFORM(0, 2, RANDOM())]::STRING AS status,
    ARRAY_CONSTRUCT('east', 'west')[UNIFORM(0, 1, RANDOM())]::STRING AS region
  FROM TABLE(GENERATOR(ROWCOUNT => 1000));

CREATE ROLE IF NOT EXISTS dcr_admin;
GRANT ROLE dcr_admin TO USER <user_name>;
GRANT IMPORT COLLABORATION ON ACCOUNT TO ROLE dcr_admin;
GRANT USAGE ON DATABASE bob_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA bob_db.public TO ROLE dcr_admin;
GRANT SELECT ON TABLE bob_db.public.customers TO ROLE dcr_admin;

CREATE DATABASE IF NOT EXISTS bob_dcr_db;
CREATE SCHEMA IF NOT EXISTS bob_dcr_db.offerings;
GRANT USAGE ON DATABASE bob_dcr_db TO ROLE dcr_admin;
GRANT USAGE ON SCHEMA bob_dcr_db.offerings TO ROLE dcr_admin;
GRANT CREATE COLLABORATION DATA OFFERING ON SCHEMA bob_dcr_db.offerings TO ROLE dcr_admin;
```

For more information about these privileges, see
[Access control](/user-guide/cleanrooms/native/access-control).

## Step 2: Create data offerings

A data offering defines which tables or views you share, which columns are included, and how analysis runners can use them. In this
step, each account creates a data offering for its customer table.

In **account B**, create the data offering:

Copy code

```
USE ROLE dcr_admin;

CREATE COLLABORATION DATA OFFERING bob_dcr_db.offerings.bob_customers AS $$
api_version: 3.0.0
spec_type: data_offering
title: bob_customers
version: v1
datasets:
  - alias: customers
    data_object_fqn: bob_db.public.customers
    allowed_analyses: template_only
    schema_and_template_policies:
      hashed_email:
        category: join_custom
      status:
        category: passthrough
$$;
```

This specification shares the `hashed_email` and `status` columns of the table as a dataset named `customers`. Because
`allowed_analyses` is `template_only`, analysis runners can query the dataset only through approved templates. The `join_custom`
category allows joining on `hashed_email` when the template enforces join column policies, and the `passthrough` category lets
templates return `status` values. The table also has a `region` column, which you share in a new version of the data offering in
step 7. For more information about the fields in this specification, see
[Data offering specification](/user-guide/cleanrooms/spec-data-offering).

The command returns the offering ID, `bob_customers_v1`, which is built from the `title` and `version` fields. Send this offering ID and
account B’s [account identifier](/user-guide/admin-account-identifier) to the administrator of account A, who needs them to create
the collaboration.

In **account A**, create a data offering for your own customer table in the same way:

Copy code

```
USE ROLE dcr_admin;

CREATE COLLABORATION DATA OFFERING my_dcr_db.offerings.customers AS $$
api_version: 3.0.0
spec_type: data_offering
title: customers
version: v1
datasets:
  - alias: customers
    data_object_fqn: alice_db.public.customers
    allowed_analyses: template_only
    schema_and_template_policies:
      hashed_email:
        category: join_custom
$$;
```

The command returns the offering ID, `customers_v1`.

## Step 3: Create a template offering

A template offering contains the JinjaSQL template that analysis runners can run on shared data. In this step, account A creates a
template that counts the customers who appear in both tables, grouped by a column that the analysis runner chooses when they run
the template.

In **account A**, create the template offering:

Copy code

```
USE ROLE dcr_admin;

CREATE COLLABORATION TEMPLATE OFFERING my_dcr_db.offerings.customer_overlap AS $$
api_version: 3.0.0
spec_type: template
title: customer_overlap
version: v1
type: sql_analysis
description: Counts overlapping customers, grouped by a column that the analysis runner chooses.
parameters:
  - name: p1_join_col
    description: Column to join on from the first source table, aliased with p1.
    required: true
  - name: p2_join_col
    description: Column to join on from the second source table, aliased with p2.
    required: true
  - name: group_by_col
    description: Column to group results by, aliased with p1 or p2.
    required: true
template: |
  SELECT COUNT(*), IDENTIFIER({{ group_by_col | column_policy }})
    FROM IDENTIFIER({{ source_table[0] }}) AS p1
    INNER JOIN IDENTIFIER({{ source_table[1] }}) AS p2
    ON IDENTIFIER({{ p1_join_col | join_policy }}) = IDENTIFIER({{ p2_join_col | join_policy }})
    GROUP BY IDENTIFIER({{ group_by_col | column_policy }});
$$;
```

When the template runs, the following values are filled in:

- `source_table[0]` and `source_table[1]` are replaced with the datasets that the analysis runner passes in, in order. The template
  uses the table aliases `p1` and `p2`, which Snowflake Data Clean Rooms requires to enforce the data offering policies.
- `p1_join_col`, `p2_join_col`, and `group_by_col` are replaced with the arguments that the analysis runner passes in.

The `join_policy` and `column_policy` filters enforce the policies in each data offering. `join_policy` checks that a column can be
used in joins, such as a column with the `join_custom` category. `column_policy` checks that a column can be returned in results,
such as a column with the `passthrough` category. If a column doesn’t meet the policy, the analysis fails. For more information,
see [Template specification](/user-guide/cleanrooms/spec-template) and [Custom templates](/user-guide/cleanrooms/custom-templates).

The template offering ID is `customer_overlap_v1`.

## Step 4: Create the collaboration

The collaboration specification defines who’s in the collaboration, what each collaborator can do, and which offerings each analysis
runner can use. In this step, account A creates a collaboration in which `alice` can run the `customer_overlap_v1` template on the
`customers_v1` data offering from `alice` and the `bob_customers_v1` data offering from `bob`.

In **account A**, create the collaboration. Replace the placeholders as follows:

- Replace `<collaboration_title>` with a title for the collaboration. Choose a title that’s different from the titles of other
  collaborations in your accounts.
- Replace the account placeholders with the [account identifiers](/user-guide/admin-account-identifier) of your two accounts.

Copy code

```
CREATE COLLABORATION my_collab AS $$
api_version: 3.0.0
spec_type: collaboration
title: <collaboration_title>
owner: alice
collaborators:
  alice: <org_name>.<account_a_name>
  bob: <org_name>.<account_b_name>
analysis_runners:
  alice:
    data_providers:
      alice:
        data_offerings:
          - id: customers_v1
      bob:
        data_offerings:
          - id: bob_customers_v1
    templates:
      - id: customer_overlap_v1
$$;
```

`my_collab` is the name of the collaboration in account A. The `title` field is the name that all collaborators see. For more
information about the fields in this specification, see [Collaboration specification](/user-guide/cleanrooms/spec-collaboration).

Snowflake creates the collaboration in the background, which can take a few minutes. To check progress, run the following command
until the `status` column shows `CREATED`:

Copy code

```
SHOW COLLABORATIONS LIKE 'my_collab';
```

As the owner, you’re part of the collaboration as soon as it’s created, so you don’t need to join it. Your data offering and
template offering are linked to the collaboration automatically, because the collaboration specification lists them.

## Step 5: Find and join the collaboration

In this step, account B finds the invitation, reviews the collaboration, and joins it.

1. In **account B**, list the collaborations that you’ve been invited to:

   Copy code

   ```
   USE ROLE dcr_admin;

   SHOW AVAILABLE COLLABORATIONS;
   ```

   Find the latest invitation from account A, and copy the value in its `listing_global_name` column. A new collaboration might
   take a few minutes to appear. Continue after the `is_ready_for_import` column shows `TRUE`.

   Note

   If account B is in a different region than account A, see
   [Cross-region collaborations](/user-guide/cleanrooms/native/reference#label-dcr-native-cross-region-collaborations).
2. Review the collaboration specification before you join. The `requested_collaboration_spec` column shows which collaborators are
   in the collaboration and which of your data offerings are requested:

   Copy code

   ```
   DESCRIBE AVAILABLE COLLABORATION <listing_global_name>;
   ```
3. Join the collaboration:

   Copy code

   ```
   CREATE COLLABORATION my_collab FROM LISTING '<listing_global_name>' ADD ALL OFFERINGS;
   ```

   `ADD ALL OFFERINGS` shares every data offering that the collaboration requests from your account, in this case `bob_customers_v1`,
   as part of joining. Without this clause, you join first, and then approve the requested data offerings individually with the
   `APPROVE_UPDATE_REQUEST` procedure.

   The statement returns when the join is complete.
4. View the details of the collaboration that you joined, including its current collaboration specification:

   Copy code

   ```
   CALL my_collab.COLLABORATION.GET_DETAILS();
   ```

   `my_collab` is the name of the collaboration in account B. The `TITLE` column shows the title that account A chose, and the
   `COLLABORATION_SPEC` column shows the collaborators, their roles, and the offerings that each analysis runner can use.
5. In **account A**, check whether account B has joined the collaboration:

   Copy code

   ```
   CALL my_collab.COLLABORATION.GET_COLLABORATORS();
   ```

   The procedure returns a row for each collaborator. In the row for `bob`, the `COLLABORATOR_STATUS` column shows `JOINED` when
   account B has joined. If it shows a different status, wait a few minutes, and then call the procedure again.

## Step 6: Run an analysis

In this step, account A finds the shared datasets and runs the template on them.

1. In **account A**, list the datasets that are available to you:

   Copy code

   ```
   CALL my_collab.COLLABORATION.VIEW_DATASETS();
   ```

   The `TEMPLATE_VIEW_NAME` column contains the name that you use to pass a dataset to a template. Names have the form
   `<collaborator_alias>.<data_offering_id>.<dataset_alias>`, so your customer dataset is `alice.customers_v1.customers`, and the
   customer dataset from account B is `bob.bob_customers_v1.customers`.
2. List the templates that you can run:

   Copy code

   ```
   CALL my_collab.COLLABORATION.VIEW_TEMPLATES();
   ```
3. Run the template by calling `RUN` with an analysis specification. The specification names the template, the datasets to pass
   to it in the order that the template expects, and the template arguments:

   Copy code

   ```
   USE WAREHOUSE <warehouse_name>;

   CALL my_collab.COLLABORATION.RUN($$
   api_version: 2.0.0
   spec_type: analysis
   template: customer_overlap_v1
   template_configuration:
     view_mappings:
       source_tables:
         - alice.customers_v1.customers
         - bob.bob_customers_v1.customers
     arguments:
       p1_join_col: p1.hashed_email
       p2_join_col: p2.hashed_email
       group_by_col: p2.status
   $$);
   ```

   Each column argument is prefixed with the alias of its table: `p1` for your dataset, and `p2` for account B’s dataset. The procedure returns the number of overlapping customers for each status in account B’s data.

## Step 7: Share a new version of a data offering

Offerings are versioned, so you can change what you share without changing the versions that are already in use. In this step,
account B creates a new version of its data offering that also shares the `region` column, and shares that version with account A.
Account A then runs the same template, grouped by region.

1. In **account B**, add a version to the data offering:

   Copy code

   ```
   USE ROLE dcr_admin;

   ALTER COLLABORATION DATA OFFERING bob_dcr_db.offerings.bob_customers ADD VERSION AS $$
   api_version: 3.0.0
   spec_type: data_offering
   title: bob_customers
   version: v2
   datasets:
     - alias: customers
       data_object_fqn: bob_db.public.customers
       allowed_analyses: template_only
       schema_and_template_policies:
         hashed_email:
           category: join_custom
         status:
           category: passthrough
         region:
           category: passthrough
   $$;
   ```

   The command returns the offering ID of the new version, `bob_customers_v2`.
2. Share the new version with `alice` in the collaboration:

   Copy code

   ```
   CALL my_collab.COLLABORATION.ADD_DATA_OFFERING('bob_customers_v2', ['alice']);
   ```

   Version `v1` stays shared, so analyses that use it keep working.
3. Sharing runs in the background. Check the status of the request:

   Copy code

   ```
   CALL my_collab.COLLABORATION.VIEW_UPDATE_REQUESTS();
   ```

   Run the procedure until the request for `bob_customers_v2` shows `COMPLETED` in the `STATUS` column. The output also includes
   the request for `bob_customers_v1` from when you joined, so look for the row whose `DETAILS` column contains
   `bob_customers_v2`.
4. In **account A**, list the datasets again:

   Copy code

   ```
   CALL my_collab.COLLABORATION.VIEW_DATASETS();
   ```

   The results now include `bob.bob_customers_v2.customers`.
5. Run the template on the new version, grouped by account B’s `region` column:

   Copy code

   ```
   CALL my_collab.COLLABORATION.RUN($$
   api_version: 2.0.0
   spec_type: analysis
   template: customer_overlap_v1
   template_configuration:
     view_mappings:
       source_tables:
         - alice.customers_v1.customers
         - bob.bob_customers_v2.customers
     arguments:
       p1_join_col: p1.hashed_email
       p2_join_col: p2.hashed_email
       group_by_col: p2.region
   $$);
   ```

   The procedure returns the number of overlapping customers for each region in account B’s data.

## Step 8: Review activity history

Data providers can see how analysis runners use their data. In this step, account B reviews the analyses that account A ran.

In **account B**, view the collaboration’s activity history:

Copy code

```
CALL my_collab.COLLABORATION.VIEW_ACTIVITY_HISTORY();
```

The procedure returns a row for each analysis that account A ran on your data in steps 6 and 7. New rows can take a few minutes
to appear, so if account A’s latest analysis isn’t listed yet, wait a few minutes and call the procedure again. In each row, the
`ANALYSIS_RUNNER_ALIAS` column shows `alice`, the `STATUS` column shows whether the analysis succeeded, and the `ACTIVITY_INFO`
column shows the template and which of your data offerings and datasets the analysis used. The template arguments that account A
passed are visible only to account A.

## Step 9: Clean up

When you finish the tutorial, remove the collaboration from both accounts.

1. In **account B**, leave the collaboration:

   Copy code

   ```
   ALTER COLLABORATION my_collab LEAVE;
   ```
2. In **account A**, tear down the collaboration. Tearing down a collaboration terminates it for all collaborators:

   Copy code

   ```
   ALTER COLLABORATION my_collab TEARDOWN;
   ```
3. In **each account**, check the status of the collaboration:

   Copy code

   ```
   DESCRIBE COLLABORATION my_collab;
   ```

   Leaving and tearing down run in the background. Continue after the `status` column shows `REMOVED`. If it shows a different
   status, wait a few minutes, and then run the command again.
4. In **each account**, drop the collaboration object:

   Copy code

   ```
   DROP COLLABORATION my_collab;
   ```

The offerings that you created remain in each account, so you can use them in other collaborations. To remove them, use
[DROP COLLABORATION OFFERING](/user-guide/cleanrooms/native/reference#label-dcr-native-drop-offering).

## Next steps

Now that you’ve completed a collaboration, you can try the following tasks:

- **Delegate access.** Let other roles in your account view the collaboration or run analyses by granting them application roles.
  For more information, see [Access control](/user-guide/cleanrooms/native/access-control).
- **Update a collaboration.** Request new templates with `ADD_TEMPLATE_REQUEST`, and approve requests from other collaborators
  with `APPROVE_UPDATE_REQUEST`. For more information, see
  [API reference](/user-guide/cleanrooms/native/reference).
- **Learn what’s different.** If you already use the Collaboration API, see how its procedures map to native availability in
  [Native equivalents of existing procedures](/user-guide/cleanrooms/native/overview#label-dcr-native-procedure-mapping).
