# Delegating administration of Tools

Note

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

You don’t need the `ACCOUNTADMIN` role to administer Tools. To administer Tools, a role needs the `SNOWFLAKE$OPS.MCP$ADMIN` database role. You can grant this database role to any account role, which lets you delegate administration of Tools to users who don’t have `ACCOUNTADMIN`.

## Database roles for Tools

When you enable a server in Tools, Snowflake creates a managed MCP server object in the `SNOWFLAKE$OPS.MCP` schema. Administration of Tools is controlled by the following database role:

| Database role | Purpose |
| --- | --- |
| `SNOWFLAKE$OPS.MCP$ADMIN` | Lets a role configure MCP servers in Tools, including enabling servers and managing access to them. Use this role to delegate administration. |

Expand

Show lessSee more

## Delegate administration to an account role

The delegated administrator needs the following:

- An account role that has been granted `SNOWFLAKE$OPS.MCP$ADMIN`.
- The `USAGE` privilege on a warehouse.
- That warehouse set as the user’s default warehouse.

Run the following statements as `ACCOUNTADMIN`. Replace the values in the `SET` statements first.

Copy code

```
-- Role that receives MCP admin rights
SET target_role = 'MCP_ADMIN_ROLE';

-- User who will act as MCP administrator
SET target_user = 'SOME_USER';

-- Warehouse the user runs on
SET target_warehouse = 'COMPUTE_WH';

USE ROLE ACCOUNTADMIN;

-- 1. Create the role if needed and assign it to the user
CREATE ROLE IF NOT EXISTS IDENTIFIER($target_role);
GRANT ROLE IDENTIFIER($target_role) TO USER IDENTIFIER($target_user);

-- 2. Grant warehouse usage to the role
GRANT USAGE ON WAREHOUSE IDENTIFIER($target_warehouse) TO ROLE IDENTIFIER($target_role);

-- 3. Grant the MCP admin database role
GRANT DATABASE ROLE SNOWFLAKE$OPS.MCP$ADMIN TO ROLE IDENTIFIER($target_role);

-- 4. Set the user's default warehouse and role
ALTER USER IDENTIFIER($target_user) SET
  DEFAULT_WAREHOUSE = $target_warehouse,
  DEFAULT_ROLE = $target_role;

-- 5. Verify
SHOW GRANTS TO ROLE IDENTIFIER($target_role);
SHOW GRANTS TO USER IDENTIFIER($target_user);
DESC USER IDENTIFIER($target_user);
```

Optionally, grant the new role to the `SYSADMIN` role so that `SYSADMIN` can see the objects that the role owns:

Copy code

```
GRANT ROLE MCP_ADMIN_ROLE TO ROLE SYSADMIN;
```

To test the delegation, have the user sign in with the delegated role, select **AI Gateway** > **MCP & Tools** in Snowsight, and enable or edit a server.

For more information about granting database roles, see [GRANT DATABASE ROLE](/sql-reference/sql/grant-database-role).

## Roll back the delegation

To remove the delegation, run the following statements as `ACCOUNTADMIN`:

Copy code

```
USE ROLE ACCOUNTADMIN;

REVOKE DATABASE ROLE SNOWFLAKE$OPS.MCP$ADMIN FROM ROLE MCP_ADMIN_ROLE;
REVOKE USAGE ON WAREHOUSE <warehouse> FROM ROLE MCP_ADMIN_ROLE;
ALTER USER <user> UNSET DEFAULT_WAREHOUSE, DEFAULT_ROLE;
```

## Troubleshooting

- **The administrator doesn’t see AI Gateway > MCP & Tools, or can’t save changes:** Check that the user’s current role is the delegated role and not `PUBLIC`. Check that `SHOW GRANTS TO ROLE` lists the `MCP$ADMIN` database role.
- **The administrator gets a “No active warehouse” error:** Set the user’s default warehouse and grant `USAGE` on the warehouse to the delegated role, as described in [Delegate administration to an account role](#label-gateway-tools-delegate-role).

## Next step

[Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections)
