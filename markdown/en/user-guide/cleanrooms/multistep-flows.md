# Using internal tables for multistep workflows

Feature — Generally Available

Currently available in [these regions](/user-guide/cleanrooms/installing-dcr#label-dcr-supported-regions).

Not available in government and VPS deployments.

## Overview

Many clean room use cases involve running a single SQL query against one or more tables in a clean room and displaying the results in the response.
However, there are use cases where you might require creating an internal table that can be used within subsequent templates to
support a multistep workflow. For example, a machine learning flow, where the model is trained once against a dataset and then run multiple times
against varying input data, either singly or in batches.

## Creating internal tables

You can create internal tables inside a clean room to store intermediary results, or as persistent storage for usage downstream (for example, to save training data that is used for multiple runs). See properties and guidance of internal tables below:

- You can create internal tables by using a clean room template that executes CREATE TABLE, or by running a UDF/UDTF that uses
  Python to create a table.
- Internal tables should be created in a custom non-versioned schema. The template must create the schema first
  (using `CREATE SCHEMA IF NOT EXISTS`) before creating tables in it. Don’t use the default `cleanroom` schema for
  intermediate tables because it’s a versioned schema, and tables stored there are lost when a template with a code spec
  is added to the collaboration.

  A clean room is a Snowflake Native App, so this follows the Native Apps model: tables in a versioned schema are stateless and
  are re-created with each new version or patch, while tables in a regular (non-versioned) schema are stateful and persist across
  versions and patches. For details, see
  [Stateful and stateless objects](/developer-guide/native-apps/versioned-schema#label-native-apps-versioning-stateful-stateless-objs).
- By default, internal tables are only accessible through approved templates in the clean room. To read them outside of
  templates, see [Reading internal tables](#reading-internal-tables).
- Internal tables are deleted when the collaboration is removed. However, if an internal table is designed to have a shorter lifetime than
  the collaboration, consider deleting the table when it’s no longer needed.

## Reading internal tables

You can read internal tables in two ways. Choose the option that fits your use case:

| Option | How it works | Best for |
| --- | --- | --- |
| [Grant privileges to CLEANROOM\_PUBLIC\_ROLE](#grant-privileges-to-cleanroom_public_role) | Grant privileges on the internal table to the clean room’s CLEANROOM\_PUBLIC\_ROLE application role, then query the table directly with SQL. | Ad hoc exploration, debugging, and downstream SQL pipelines that need direct access to the table. |
| [Use a reader template](#use-a-reader-template) | Add an approved template that selects from the internal table and run it like any other template. | Governed access where every read is approved by collaborators, controlled by template logic, and recorded in activity history. |

Expand

Show lessSee more

### Grant privileges to CLEANROOM\_PUBLIC\_ROLE

To read an internal table directly with SQL, grant the corresponding privileges to the CLEANROOM\_PUBLIC\_ROLE application role
of the clean room. Because the table is in a custom schema, grant USAGE on the schema in addition to SELECT on the table.

Internal tables are owned by the clean room application, so you can’t run these grants from your account, even as ACCOUNTADMIN.
Run them from a template instead, either at the end of the template that creates the table or in a separate grant template. For example:

Copy code

```
CALL SAMOOHA_BY_SNOWFLAKE_LOCAL_DB.REGISTRY.REGISTER_TEMPLATE(
  $$
  api_version: 2.0.0
  spec_type: template
  name: grant_analysis_results_access
  version: V1
  type: sql_analysis
  description: Grants read access on intermediate_data.analysis_results to CLEANROOM_PUBLIC_ROLE
  template:
    BEGIN
    GRANT USAGE ON SCHEMA intermediate_data TO APPLICATION ROLE CLEANROOM_PUBLIC_ROLE;
    GRANT SELECT ON TABLE intermediate_data.analysis_results TO APPLICATION ROLE CLEANROOM_PUBLIC_ROLE;
    RETURN 'Granted read access on intermediate_data.analysis_results';
    END;
  $$
  );
```

If the table is re-created with CREATE OR REPLACE, run the grant again, because replacing a table drops its grants.

After the privileges are granted, you can list and query the internal tables in the schema. Internal tables are found at
`SFDCR_collaboration_name.schema_name`. For example:

Copy code

```
SHOW TABLES IN SCHEMA SFDCR_<collaboration_name>.intermediate_data;

SELECT * FROM SFDCR_<collaboration_name>.intermediate_data.analysis_results;
```

Access granted this way isn’t mediated by a template, so reads aren’t recorded in clean room activity history. To remove access,
revoke the privileges from CLEANROOM\_PUBLIC\_ROLE.

### Use a reader template

To read an internal table through the clean room, add a dedicated reader template to the collaboration. This approach provides:

- **Audit trail**: Activity history records who ran the reader template and when.
- **Access control**: The template logic controls exactly what data is returned (for example, filtering columns or applying aggregations).
- **Governance**: Collaborators must approve the reader template, so they keep visibility over what’s being accessed.
- **Revocability**: You can remove the reader template when it’s no longer needed.

For development or temporary troubleshooting in production, you can add a reader template and remove it once you’re done.

Here is an example of a reader template:

Copy code

```
CALL SAMOOHA_BY_SNOWFLAKE_LOCAL_DB.REGISTRY.REGISTER_TEMPLATE(
  $$
  api_version: 2.0.0
  spec_type: template
  name: read_analysis_results
  version: V1
  type: sql_analysis
  description: Reads intermediate analysis results
  template:
    SELECT * FROM intermediate_data.analysis_results;
  $$
  );
```

## Writing internal tables

Here are some examples of creating an internal table in a non-versioned schema:

TemplateUDF

A JinjaSQL template can create an internal table, which is done in some types of [activation](/user-guide/cleanrooms/activation).

This example template creates a custom schema, writes results to a table in that schema, and returns the table name so that it can be passed as a parameter to other templates.

Copy code

```
CALL SAMOOHA_BY_SNOWFLAKE_LOCAL_DB.REGISTRY.REGISTER_TEMPLATE(
  $$
  api_version: 2.0.0
  spec_type: template
  name: my_test_template
  version: V1
  type: sql_analysis
  description: Simple join example. Saves to table analysis_results in a non-versioned schema
  template:
    BEGIN
    CREATE SCHEMA IF NOT EXISTS intermediate_data;
    CREATE OR REPLACE TABLE intermediate_data.analysis_results AS
      SELECT count(*) AS ITEM_COUNT, p1.status, p1.age_band
      FROM IDENTIFIER({{ source_table[0] }}) AS p1
      JOIN IDENTIFIER({{ source_table[1] }}) AS p2
      ON IDENTIFIER({{ join_col_1 | join_policy }}) = IDENTIFIER({{ join_col_2 | join_policy }})
      GROUP BY p1.status, p1.age_band;
    RETURN 'intermediate_data.analysis_results';
    END;
  $$
  );
```

A UDF can create an internal table. This is typically done by executing SQL in Python.

Copy code

```
# Snippet of Python UDF to save results to an internal table
# in a non-versioned schema.
schema_name = 'intermediate_data'
table_name = f'{schema_name}.results'

session.sql(f"CREATE SCHEMA IF NOT EXISTS {schema_name}").collect()
session.sql(f"""
CREATE OR REPLACE TABLE {table_name} AS (
  WITH joint_data AS (
    SELECT
        date,
        p.hashed_email AS hem,
        impression_id
    FROM {source_table} p
  )
  SELECT
    date,
    COUNT(DISTINCT hem) AS reach,
    COUNT(DISTINCT impression_id) AS num_impressions
  FROM joint_data
  GROUP BY date
  ORDER BY date
);
""").collect()
```
