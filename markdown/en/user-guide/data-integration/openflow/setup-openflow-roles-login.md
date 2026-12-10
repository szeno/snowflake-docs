# Set up and access Openflow

Feature — Generally Available

Openflow BYOC deployments are available to all accounts in AWS [Commercial regions](/user-guide/intro-regions#label-na-general-regions).

Openflow Snowflake Deployments are available to all accounts in AWS, Azure, and GCP [Commercial regions](/user-guide/intro-regions#label-na-general-regions), [with some exceptions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions). They’re also available in select [AWS government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-aws-government-regions) and select [Azure government regions](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-azure-government-regions). For more information, see [Available regions and considerations](/user-guide/data-integration/openflow/about-spcs#label-openflow-spcs-available-regions).

To use Openflow, you must configure roles and permissions in your Snowflake account, and set up a database. This topic describes how to set up the necessary roles and permissions. For the privilege model, including `OWNERSHIP`, `USAGE`, `OPERATE`, and `MONITOR`, see [Openflow privileges](/user-guide/data-integration/openflow/privileges).

Note

Openflow isn’t automatically available in trial accounts. To enable it, contact your Snowflake account team.

## Set up the Openflow admin roles

The **Openflow Admin role** is used by a deployment engineer to set up Openflow workflows. A Snowflake administrator adds this role by performing the following steps:

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. Open a SQL worksheet.
3. Create a role for the Openflow admin, granting it the permissions to manage integrations required for deployments and, for Snowflake deployments, compute pools. In the SQL below, `OPENFLOW_ADMIN` is a suggested name for the Openflow admin role. You can use any name.

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   CREATE ROLE IF NOT EXISTS OPENFLOW_ADMIN;

   -- Add the role to the role hierarchy so that account administrators can manage
   -- the objects it creates. See https://docs.snowflake.com/en/user-guide/security-access-control-considerations
   GRANT ROLE OPENFLOW_ADMIN TO ROLE SYSADMIN;

   GRANT CREATE ROLE ON ACCOUNT TO ROLE OPENFLOW_ADMIN;

   -- Gen 2 privileges:
   GRANT CREATE OPENFLOW DEPLOYMENT ON ACCOUNT TO ROLE OPENFLOW_ADMIN;
   GRANT CREATE DATABASE ON ACCOUNT TO ROLE OPENFLOW_ADMIN;
   GRANT CREATE INTEGRATION ON ACCOUNT TO ROLE OPENFLOW_ADMIN;

   -- Snowflake deployments (DEPLOYMENT_TYPE = SNOWFLAKE) only:
   GRANT CREATE COMPUTE POOL ON ACCOUNT TO ROLE OPENFLOW_ADMIN;

   -- To add a runtime to an existing gen 1 deployment, also grant:
   -- GRANT CREATE OPENFLOW RUNTIME INTEGRATION ON ACCOUNT TO ROLE OPENFLOW_ADMIN;
   ```
4. Grant the admin role and secondary roles to the Openflow administrator.

   Runtime sign-in fails when a user’s default role is `ACCOUNTADMIN`, `ORGADMIN`, `GLOBALORGADMIN`, or `SECURITYADMIN`. If the Openflow administrator’s default role is one of these, change it to a different role. While a user is signed in, Openflow can authorize actions with any of that user’s roles, not just the default role.

   Setting `DEFAULT_SECONDARY_ROLES = ('ALL')` is recommended but not required. Users who don’t have it set can select a role by using the role picker in the Openflow UI. The selected role must hold the required Openflow grants, and in gen 2, deployments are visible only through that role. For details, see [Openflow privileges](/user-guide/data-integration/openflow/privileges).

   Substitute <OPENFLOW\_USER> with the appropriate username:

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;
   GRANT ROLE OPENFLOW_ADMIN TO USER <OPENFLOW_USER>;
   -- Only if the user's default role is ACCOUNTADMIN, ORGADMIN, GLOBALORGADMIN, or SECURITYADMIN:
   -- ALTER USER <OPENFLOW_USER> SET DEFAULT_ROLE = OPENFLOW_ADMIN;
   ALTER USER <OPENFLOW_USER> SET DEFAULT_SECONDARY_ROLES = ('ALL');
   ```

## Set up the Openflow database and schema

Gen 2 deployments are account-level objects, while runtimes and connectors are schema-level objects.
Snowflake recommends designating one database and schema to hold your Openflow infrastructure objects, which keeps them easy to manage.

1. Create the database and schema that will hold your gen 2 Openflow objects:

   Copy code

   ```
   USE ROLE OPENFLOW_ADMIN;

   CREATE DATABASE IF NOT EXISTS openflow_db;
   CREATE SCHEMA IF NOT EXISTS openflow_db.openflow_schema;
   ```

   This is your Openflow **infrastructure database and schema**, also referred to as the control schema. Your deployments’ runtimes, your connectors, and any secrets those connectors reference live here. You create it once and reuse it.

   Important

   Keep the infrastructure database separate from the databases your connectors write data to.
   Snowflake recommends a dedicated destination database per connector.

   A connector creates destination schemas and tables named after the source’s schemas and tables.
   Those names aren’t under your control and can change as the source changes, so pointing a
   connector at your infrastructure database risks collisions with the Openflow objects that live
   there.
2. Grant the Openflow admin role the ability to create gen 2 objects in that schema:

   Copy code

   ```
   USE ROLE ACCOUNTADMIN;

   GRANT CREATE OPENFLOW RUNTIME ON SCHEMA openflow_db.openflow_schema TO ROLE OPENFLOW_ADMIN;
   GRANT CREATE OPENFLOW CONNECTOR ON SCHEMA openflow_db.openflow_schema TO ROLE OPENFLOW_ADMIN;
   ```

## Delegate access to deployments and runtimes

The following example shows how to give different teams access to specific deployments and runtimes.
It assumes that you’ve already created `OPENFLOW_ADMIN` and the Openflow database and schema, as described earlier in this topic.

For what each privilege on a deployment or runtime allows, see [Openflow privileges](/user-guide/data-integration/openflow/privileges).

Consider a scenario where the following roles should be set up. Role names in angle brackets are placeholders; replace them with names that fit your organization.

- **OPENFLOW\_ADMIN:** Can create, manage, and delete deployments.
- **`<DEPLOYMENT_1_RUNTIME_MANAGER_A>`:** Can create a runtime only within deployment 1. It can modify and delete a runtime that it created within deployment 1, but not a runtime created by `<DEPLOYMENT_1_RUNTIME_MANAGER_B>`.
- **`<DEPLOYMENT_1_RUNTIME_MANAGER_B>`:** Can create a runtime only within deployment 1. It can modify and delete a runtime that it created within deployment 1, but not a runtime created by `<DEPLOYMENT_1_RUNTIME_MANAGER_A>`.
- **`<DEPLOYMENT_1_RUNTIME_VIEWER_A>`:** Can monitor a runtime within deployment 1 that was created by `<DEPLOYMENT_1_RUNTIME_MANAGER_A>`.
- **`<DEPLOYMENT_1_RUNTIME_VIEWER_B>`:** Can monitor a runtime within deployment 1 that was created by `<DEPLOYMENT_1_RUNTIME_MANAGER_B>`.
- **`<DEPLOYMENT_2_RUNTIME_MANAGER>`:** Can create a runtime only within deployment 2.
- **`<DEPLOYMENT_2_RUNTIME_VIEWER>`:** Can monitor a runtime within deployment 2.

![OPENFLOW_ADMIN manages deployments 1 and 2. In deployment 1, runtime managers A and B each create, modify, and delete only their own runtime, and runtime viewers A and B each monitor the runtime created by the matching manager. In deployment 2, one runtime manager creates a runtime and one runtime viewer monitors it.](/static/images/openflow-delegated-access-roles.svg)

To set up Openflow with these roles, follow these steps:

1. Create the delegated roles and assign the relevant privileges:

   Copy code

   ```
   USE ROLE OPENFLOW_ADMIN;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_1_RUNTIME_VIEWER_A>;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_1_RUNTIME_VIEWER_B>;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_2_RUNTIME_MANAGER>;
   CREATE ROLE IF NOT EXISTS <DEPLOYMENT_2_RUNTIME_VIEWER>;

   -- Assign create runtime privilege. (This privilege can't be granted in the Openflow UI.)
   -- Gen 2: runtimes are schema-level objects.
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_2_RUNTIME_MANAGER>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_2_RUNTIME_MANAGER>;
   GRANT CREATE OPENFLOW RUNTIME ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
   GRANT CREATE OPENFLOW RUNTIME ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
   GRANT CREATE OPENFLOW RUNTIME ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_2_RUNTIME_MANAGER>;

   -- Viewer roles need USAGE on the database and schema to see runtimes.
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_1_RUNTIME_VIEWER_A>;
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_1_RUNTIME_VIEWER_B>;
   GRANT USAGE ON DATABASE openflow_db TO ROLE <DEPLOYMENT_2_RUNTIME_VIEWER>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_VIEWER_A>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_1_RUNTIME_VIEWER_B>;
   GRANT USAGE ON SCHEMA openflow_db.openflow_schema TO ROLE <DEPLOYMENT_2_RUNTIME_VIEWER>;

   -- Gen 1 (existing gen 1 deployments only):
   -- GRANT CREATE OPENFLOW RUNTIME INTEGRATION ON ACCOUNT TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
   -- GRANT CREATE OPENFLOW RUNTIME INTEGRATION ON ACCOUNT TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
   -- GRANT CREATE OPENFLOW RUNTIME INTEGRATION ON ACCOUNT TO ROLE <DEPLOYMENT_2_RUNTIME_MANAGER>;

   -- Grant roles to users. (Repeat this step for each user.)
   GRANT ROLE <role_name> TO USER <username>;
   ```
2. To create a deployment, follow these steps:

   1. Sign in to Snowsight and switch to the `OPENFLOW_ADMIN` role.
   2. In the navigation menu, select **Ingestion** » **Openflow**.
   3. Create deployment 1 and deployment 2 as described in [Create an Openflow deployment](/user-guide/data-integration/openflow/setup-openflow-byoc#create-an-openflow-deployment) or [Set up Openflow - Snowflake Deployment: Create deployment](/user-guide/data-integration/openflow/setup-openflow-spcs-deployment).
   4. Grant the runtime managers USAGE on their deployments:

      Copy code

      ```
      USE ROLE OPENFLOW_ADMIN;

      GRANT USAGE ON OPENFLOW DEPLOYMENT <deployment_1_name> TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_A>;
      GRANT USAGE ON OPENFLOW DEPLOYMENT <deployment_1_name> TO ROLE <DEPLOYMENT_1_RUNTIME_MANAGER_B>;
      GRANT USAGE ON OPENFLOW DEPLOYMENT <deployment_2_name> TO ROLE <DEPLOYMENT_2_RUNTIME_MANAGER>;
      ```
3. To create a runtime in deployment 1, follow these steps:

   1. Switch to the `<DEPLOYMENT_1_RUNTIME_MANAGER_A>` role.
   2. Make sure that an execute-as role exists for the runtime and is granted to the user. An
      account administrator typically creates it. See
      [Execute-as role](/user-guide/data-integration/openflow/privileges#label-openflow-execute-as-role).
   3. Create a runtime as described in [Create an Openflow runtime](/user-guide/data-integration/openflow/setup-openflow-byoc#create-an-openflow-runtime) or [Set up Openflow - Snowflake Deployment: Create runtime](/user-guide/data-integration/openflow/setup-openflow-spcs-create-runtime). This role can create runtimes and manage any runtimes it created within this deployment.
   4. Grant `<DEPLOYMENT_1_RUNTIME_VIEWER_A>` read-only access to the runtime:

      Copy code

      ```
      GRANT MONITOR ON OPENFLOW RUNTIME openflow_db.openflow_schema.<runtime_name> TO ROLE <DEPLOYMENT_1_RUNTIME_VIEWER_A>;
      ```
4. Repeat step 3 for `<DEPLOYMENT_1_RUNTIME_MANAGER_B>` and `<DEPLOYMENT_1_RUNTIME_VIEWER_B>` in deployment 1,
   and for `<DEPLOYMENT_2_RUNTIME_MANAGER>` and `<DEPLOYMENT_2_RUNTIME_VIEWER>` in deployment 2.

## Start Openflow

Log in to Openflow by performing the following steps:

1. Sign in to [Snowsight](/user-guide/ui-snowsight-gs#label-snowsight-getting-started-sign-in).
2. In the navigation menu, select **Ingestion** » **Openflow**.
3. Select **Launch Openflow**.

### Troubleshooting login issues

- If you can sign in to Snowflake but can’t sign in to a runtime, try the following:
  - Set the user’s `DEFAULT_ROLE` to a role other than `ACCOUNTADMIN`, `ORGADMIN`, `GLOBALORGADMIN`, or `SECURITYADMIN`. Signing in with one of these as the default role can show the error “The role requested has been explicitly blocked for use with this application by an administrator”, a blank screen, or the error “message: Invalid consent request”.
  - If you rely on secondary roles for Openflow privileges, add default secondary roles to the user:

    Copy code

    ```
    USE ROLE ACCOUNTADMIN;
    ALTER USER <OPENFLOW_USER> SET DEFAULT_SECONDARY_ROLES = ('ALL');
    ```
