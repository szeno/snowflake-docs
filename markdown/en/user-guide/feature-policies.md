# Feature policies

A feature policy controls which object types can be created in a given context. You can apply
a feature policy to all native apps in an account, to a specific native app, to all personal
databases in an account, to all regular databases in an account, or to a specific database.

You can block every creation of a listed object type with
`BLOCKED_OBJECT_TYPES_FOR_CREATION`, or attach a YAML policy body with
[conditional rules](#label-feature-policy-rules-overview) that fire only when a SQL expression
you supply evaluates to `TRUE`. For example, a feature policy can permit tables in general but
block temporary tables, or permit tasks but block serverless (no-warehouse) tasks.

Feature policies are schema-level objects. Before creating one, create a dedicated database and
schema to store it.

For details on using feature policies with native apps, see
[Use feature policies to limit the objects an app can create](/developer-guide/native-apps/ui-consumer-feature-policies).

For details on using feature policies with personal databases, see
[Use feature policies with personal databases](/user-guide/personal-databases#label-personal-databases-feature-policies).

## Blockable object types

### Account-level objects (native apps only)

When a native app is installed with
[automated granting of privileges](/developer-guide/native-apps/requesting-auto-privs#privileges-granted-by-automated-granting-of-privileges),
the app can receive privileges that let it create account-level objects such as warehouses,
compute pools, and databases. Once granted, these privileges can’t be directly revoked by the
consumer. A feature policy lets administrators prevent apps from exercising those privileges
to create specific object types, without revoking the underlying privilege.

The following account-level object types can be blocked:

- COMPUTE\_POOLS
- DATABASES
- WAREHOUSES

Attention

Account-level object types are evaluated only when a native app creates the object and the
policy applies to the application’s database. They have no effect for objects that users
create directly.

### Other blockable types

The following object types can be blocked in any context the policy is bound to (native
apps, regular databases, or personal databases) that supports creating that object type:

- AGENTS
- APPLICATION\_SERVICE
- ARTIFACT\_REPOSITORY
- CORTEX\_SEARCH\_SERVICES
- DYNAMIC\_TABLES
- FILE\_FORMATS
- FUNCTIONS
- GIT\_REPOSITORY
- ICEBERG\_TABLES
- MATERIALIZED\_VIEWS
- MCP\_SERVERS
- PROCEDURES
- RESTRICTED\_SESSION\_SCOPE
- SCHEMA
- SECRET
- STAGES
- STREAMLIT
- TABLES
- TASKS
- VIEWS
- WORKSPACE

Each type is accepted in either singular or plural form (for example, both `TABLE` and
`TABLES`). To block only some creations of a type, use
[feature policy rules](#label-feature-policy-rules-overview) instead.

## Conditional rules overview

`BLOCKED_OBJECT_TYPES_FOR_CREATION` blocks every creation of an object type. For
finer control, a feature policy can carry a YAML body with rules that block a
statement only when a SQL expression you supply evaluates to `TRUE`. The
expression can test properties of the statement, such as whether a table is
temporary, which warehouse a task uses, or which schema an object is created
in. So you can allow an object type in general but block specific uses of it.

A policy body can contain two lists of rules:

- `blocked_creation_rules` apply to `CREATE` and `CREATE OR ALTER` statements.
- `blocked_creation_alteration_rules` also apply to standalone `ALTER`
  statements, so a requirement holds for the life of the object.

For example, the following policy allows tables and tasks, but blocks
temporary tables, and blocks any `ALTER TASK` that changes a task’s warehouse.
Each rule’s `error_message` tells a blocked user why the statement failed:

Copy code

```
CREATE FEATURE POLICY governed_objects
  AS $$
    blocked_creation_rules:
      - object_type: TABLE
        block_when: "$IS_TEMPORARY"
        error_message: "Temporary tables aren't allowed. Create a permanent table."
    blocked_creation_alteration_rules:
      - object_type: TASK
        block_when: >
          $REQUEST_OPERATION = 'ALTER'
          AND SYS_CONTEXT('SNOWFLAKE$REQUEST', 'IS_OBJECT_PROPERTY_PRESENT', 'WAREHOUSE')
        error_message: "A task's warehouse can't be changed after the task is created."
  $$;
```

Rules support a subset of the blockable object types. For the policy body
syntax, the supported object types, the properties that rules can test, and
more examples, see [Feature policy rules](/user-guide/feature-policy-rules).

## Privileges required to use feature policies

A [role](/user-guide/security-access-control-overview#label-access-control-overview-roles) used to execute this operation must have the following
[privileges](/user-guide/security-access-control-overview#label-access-control-overview-privileges) at a minimum:

| Privilege | Object | Notes |
| --- | --- | --- |
| CREATE FEATURE POLICY | SCHEMA | Required to create a feature policy. This privilege must be granted on the schema containing the feature policy. |
| APPLY FEATURE POLICY | ACCOUNT |  |
| APPLY or OWNERSHIP | FEATURE POLICY |  |

Expand

Show lessSee more

For instructions on creating a custom role with a specified set of privileges, see [Creating custom roles](/user-guide/security-access-control-configure#label-security-custom-role).

For general information about roles and privilege grants for performing SQL actions on
[securable objects](/user-guide/security-access-control-overview#label-access-control-securable-objects), see [Overview of Access Control](/user-guide/security-access-control-overview).

## Create a feature policy

Use the [CREATE FEATURE POLICY](/sql-reference/sql/create-feature-policy) command to create a
feature policy. The following example creates a policy that blocks task creation:

Copy code

```
CREATE DATABASE feature_policy_db;
CREATE SCHEMA sch;
CREATE FEATURE POLICY feature_policy_db.sch.block_create_task_policy
  BLOCKED_OBJECT_TYPES_FOR_CREATION = (TASKS);
```

Note

Feature policies must be created within a schema.

You can also create a policy that doesn’t restrict any object types. This is useful for
overriding a more general account-level policy on a specific app:

Copy code

```
CREATE FEATURE POLICY feature_policy_db.sch.block_nothing_policy
  BLOCKED_OBJECT_TYPES_FOR_CREATION = ();
```

To create a policy with conditional rules, see
[Feature policy rules](/user-guide/feature-policy-rules).

## Apply a feature policy

### To all native apps

To apply a feature policy to all native apps in the account, use the
[ALTER ACCOUNT](/sql-reference/sql/alter-account) command:

Copy code

```
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.block_create_task_policy
  FOR ALL APPLICATIONS;
```

To replace an existing account-level policy without unsetting it first, use `FORCE`:

Copy code

```
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.new_policy
  FOR ALL APPLICATIONS
  FORCE;
```

To unapply the policy from all native apps:

Copy code

```
ALTER ACCOUNT UNSET FEATURE POLICY FOR ALL APPLICATIONS;
```

### To a specific application

To apply a feature policy when installing an application, use the `WITH FEATURE POLICY` clause of
the [CREATE APPLICATION](/sql-reference/sql/create-application) command:

Copy code

```
CREATE APPLICATION hello_snowflake_app
  WITH FEATURE POLICY = feature_policy_db.sch.block_create_db_policy;
```

To apply a feature policy to an existing application, use the
[ALTER APPLICATION](/sql-reference/sql/alter-application) command:

Copy code

```
ALTER APPLICATION hello_snowflake_app
  SET FEATURE POLICY feature_policy_db.sch.block_create_db_policy;
```

To unapply the policy from a specific application:

Copy code

```
ALTER APPLICATION hello_snowflake_app UNSET FEATURE POLICY;
```

A per-application policy overrides the account-level `FOR ALL APPLICATIONS` policy for that
application. See [Feature policy precedence](#label-feature-policy-precedence) for details.

### To all databases

To apply a feature policy to all regular databases in the account, use the
[ALTER ACCOUNT](/sql-reference/sql/alter-account) command with `FOR ALL DATABASES`:

Copy code

```
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.block_create_task_policy
  FOR ALL DATABASES;
```

This policy also applies to personal databases as a fallback when no `FOR ALL PERSONAL DATABASES`
policy is set. It does not apply to native apps (application instances or application packages).

To replace an existing `FOR ALL DATABASES` policy without unsetting it first, use `FORCE`:

Copy code

```
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.new_policy
  FOR ALL DATABASES
  FORCE;
```

To unapply the policy from all databases:

Copy code

```
ALTER ACCOUNT UNSET FEATURE POLICY FOR ALL DATABASES;
```

### To a specific database

To apply a feature policy to a specific database, use the
[ALTER DATABASE](/sql-reference/sql/alter-database) command:

Copy code

```
ALTER DATABASE my_db
  SET FEATURE POLICY feature_policy_db.sch.block_create_task_policy;
```

To replace an existing database-level policy without unsetting it first, use `FORCE`:

Copy code

```
ALTER DATABASE my_db
  SET FEATURE POLICY feature_policy_db.sch.new_policy
  FORCE;
```

To unapply the policy from the database:

Copy code

```
ALTER DATABASE my_db UNSET FEATURE POLICY;
```

A policy applied directly to a database overrides any account-level policy for that database.
See [Feature policy precedence](#label-feature-policy-precedence) for details.

### To all personal databases

To apply a feature policy to all personal databases in the account, use the
[ALTER ACCOUNT](/sql-reference/sql/alter-account) command with `FOR ALL PERSONAL DATABASES`:

Copy code

```
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.block_app_services_policy
  FOR ALL PERSONAL DATABASES;
```

To unapply the policy from all personal databases:

Copy code

```
ALTER ACCOUNT UNSET FEATURE POLICY FOR ALL PERSONAL DATABASES;
```

Note

The `FOR ALL APPLICATIONS`, `FOR ALL PERSONAL DATABASES`, and `FOR ALL DATABASES` bindings are
independent. Setting or unsetting one has no effect on the others.

## Feature policy precedence

When an object is created, Snowflake walks the following hierarchy and enforces the first matching
policy it finds. A more specific policy always wins over a more general one.

### Regular databases

For objects created inside a regular database (not a personal database or application instance):

1. A policy applied directly to the database (`ALTER DATABASE ... SET FEATURE POLICY`)
2. The account-level `FOR ALL DATABASES` policy
3. No policy applies: the creation is allowed.

### Personal databases

For objects created inside a personal database:

1. A policy applied directly to the database (`ALTER DATABASE ... SET FEATURE POLICY`)
2. The account-level `FOR ALL PERSONAL DATABASES` policy
3. The account-level `FOR ALL DATABASES` policy (personal databases fall under this context when no
   `FOR ALL PERSONAL DATABASES` policy is set)
4. No policy applies: the creation is allowed.

### Native apps (application instances)

For objects created inside a native app:

1. A policy applied directly to the app (`ALTER APPLICATION ... SET FEATURE POLICY` or
   `CREATE APPLICATION ... WITH FEATURE POLICY`)
2. The account-level `FOR ALL APPLICATIONS` policy
3. No policy applies: the creation is allowed.

`FOR ALL DATABASES` does not apply to native apps (application instances or application packages).

### Using an empty policy to lift restrictions

A policy with no blocked object types can be applied at any specific level to explicitly allow
creation of all types, overriding a more general policy. For example, you can block a type for
all databases at the account level while exempting a specific database from that restriction:

Copy code

```
-- Block task creation for all databases.
ALTER ACCOUNT
  SET FEATURE POLICY feature_policy_db.sch.block_tasks
  FOR ALL DATABASES;

-- Exempt my_db from the restriction.
ALTER DATABASE my_db
  SET FEATURE POLICY feature_policy_db.sch.block_nothing;
```

## Delete a feature policy

Use the [DROP FEATURE POLICY](/sql-reference/sql/drop-feature-policy) command:

Copy code

```
DROP FEATURE POLICY feature_policy_db.sch.block_create_task_policy;
```

A feature policy can’t be dropped if it’s currently applied to an object. Unapply it first using
[ALTER ACCOUNT](/sql-reference/sql/alter-account), [ALTER APPLICATION](/sql-reference/sql/alter-application),
or [ALTER DATABASE](/sql-reference/sql/alter-database), then drop it.

## View feature policies

To list the feature policies in the account that you have access to:

Copy code

```
SHOW FEATURE POLICIES ON ACCOUNT;
```

To list the feature policies applied to a specific application:

Copy code

```
SHOW FEATURE POLICIES ON APPLICATION hello_snowflake_app;
```

To list the feature policies applied to a specific database:

Copy code

```
SHOW FEATURE POLICIES ON DATABASE my_db;
```

To view the details of a specific feature policy:

Copy code

```
DESCRIBE FEATURE POLICY feature_policy_db.sch.block_create_task_policy;
```

## Identify feature policy references

The [POLICY\_REFERENCES](/sql-reference/functions/policy_references) Information Schema table function can identify feature policy references. There
are two different syntax options:

1. Return a row for each object that has the specified feature policy assigned to it:

   Copy code

   ```
   USE DATABASE my_db;
   USE SCHEMA information_schema;
   SELECT policy_name,
       policy_kind,
       ref_entity_name,
       ref_entity_domain,
       policy_status
   FROM TABLE(policy_references(policy_name => 'feature_policy_db.sch.block_create_task_policy'));
   ```
2. Return each feature policy assigned to the account:

   Copy code

   ```
   USE DATABASE my_db;
   USE SCHEMA information_schema;
   SELECT policy_name,
       policy_kind,
       ref_entity_name,
       ref_entity_domain,
       policy_status
   FROM TABLE(policy_references(ref_entity_name => 'my_account', ref_entity_domain => 'account'));
   ```

## Replication considerations

Feature policy references at the account level are replicated when the database containing the
policy is included in the replication group, for example by setting
`ALLOWED_DATABASES = feature_policy_db`.

If the account has already been replicated to a target account, do the following:

1. Update the replication or failover group in the source account to include the databases and
   object types required to replicate the feature policy.
2. Execute a refresh operation to update the target account.

Note

The feature policy must be in the same account as the account-level policy assignment.

If you don’t include the policy database in the replication group, Snowflake creates a dangling
reference in the target account. The fully qualified policy name points to the source account’s
database, which doesn’t exist in the target account, so the policy isn’t enforced there.

For more information, see [Replication considerations](/user-guide/account-replication-considerations).
