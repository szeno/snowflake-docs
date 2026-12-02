# Access control and authentication

Access to Cortex Agents is governed by Snowflake’s role-based access control. This topic covers the database roles and privileges that let users create, manage, and call agents, along with the authentication methods the API supports.

## API access roles

To call the Cortex Agents `agent:run` API, use a role that has been granted one of the following database roles:

- **SNOWFLAKE.CORTEX\_USER**: Grants access to all Covered AI Features, including Cortex Agents.
- **SNOWFLAKE.CORTEX\_AGENT\_USER**: Grants access to Cortex Agents, Snowflake CoWork, and Cortex Code (CoCo) on all surfaces (CLI, Snowsight, and Desktop), without granting access to other Covered AI Features.

By default, the CORTEX\_USER database role is granted to the PUBLIC role, which is automatically granted to all users and roles. If you don’t want all users to have this access, use the `ACCOUNTADMIN` role to run the following command:

Copy code

```
REVOKE DATABASE ROLE SNOWFLAKE.CORTEX_USER FROM ROLE PUBLIC;
```

You can then grant access to specific roles instead. For more information, see [Cortex LLM privileges](/user-guide/snowflake-cortex/aisql-privileges-and-access#label-cortex-llm-privileges).

Caution

The Cortex LLM privileges guidance also recommends revoking `IMPORTED PRIVILEGES` on the `SNOWFLAKE` database from the `PUBLIC` role:

Copy code

```
REVOKE IMPORTED PRIVILEGES ON DATABASE SNOWFLAKE FROM ROLE PUBLIC;
```

This optional revocation affects more than Cortex: it also removes `PUBLIC`’s access to other objects in the shared `SNOWFLAKE` database, such as `ACCOUNT_USAGE` views. Only run this command if you intend to restrict all of that access.

## User requirements

Cortex Agents determines permissions from the Snowflake context of the request. For REST API calls, the authentication method, such as a programmatic access token (PAT), OAuth, key pair authentication, or a session token, identifies the caller. The role used to authorize the request comes from the `X-Snowflake-Role` header, or from the user’s default role if the header is omitted. If the request or session context activates secondary roles, those roles also govern privilege checks and data protection policy evaluation.

For calls made from Snowsight or CoWork, the role selected in the UI is used to authorize the request. If no role is selected, Snowflake uses the user’s default role.

Every user who calls an agent must have:

- An active role with the privileges described on this page.
- Access to any secondary roles that must be active for the run.
- `USAGE` on the warehouses configured for the agent’s tools.

At a minimum, the active role must be granted `USAGE` on the agent and on the database and schema that contain it. Grant `USAGE` on each tool warehouse to a role that is active in the caller’s session:

Copy code

```
GRANT USAGE ON DATABASE <database_name> TO ROLE <role_name>;
GRANT USAGE ON SCHEMA <database_name>.<schema_name> TO ROLE <role_name>;
GRANT USAGE ON AGENT <database_name>.<schema_name>.<agent_name> TO ROLE <role_name>;
GRANT USAGE ON WAREHOUSE <warehouse_name> TO ROLE <role_name>;
```

After you set the required privileges, see [Create and manage agents](/user-guide/snowflake-cortex/cortex-agents-manage).

## Row access policies and masking policies

Queries that agent tools run, such as Cortex Analyst and SQL execution, use the roles that are active for the request, as
described in [User requirements](#label-cortex-agents-user-requirements). Row access policies and masking policies on the underlying tables are
evaluated against those roles.

Which secondary roles are active depends on the caller’s `DEFAULT_SECONDARY_ROLES` setting. With the default, `('ALL')`, every
role granted to the user is active for the agent’s queries in addition to the primary role (the role selected in
Snowsight or CoWork, or the user’s default role), so IS\_ROLE\_IN\_SESSION returns TRUE for any role granted to the user.
A [role-restricted programmatic access token](/user-guide/programmatic-access-tokens#label-pat-generate) doesn’t activate
secondary roles. To limit an agent’s queries to the primary role, set `DEFAULT_SECONDARY_ROLES = ()` for the user.

When you write policies that protect data that agents query, use [IS\_ROLE\_IN\_SESSION](/sql-reference/functions/is_role_in_session) instead of
comparing [CURRENT\_ROLE](/sql-reference/functions/current_role) to a role name. IS\_ROLE\_IN\_SESSION checks the active primary and secondary
role hierarchy, so the policy evaluates every role that’s active for the agent’s queries, including inherited and secondary
roles. A policy that checks only CURRENT\_ROLE can return unexpected results if the agent’s queries run with a different primary
role than you expect.

IS\_ROLE\_IN\_SESSION grants access if *any* active role qualifies. With `DEFAULT_SECONDARY_ROLES = ('ALL')`, the agent’s access is
therefore broader than the role selected in Snowsight or CoWork, because every role granted to the user counts. If you
need the agent’s access limited to the selected role, also set `DEFAULT_SECONDARY_ROLES = ()` for the user, or use a
role-restricted programmatic access token.

Also make the policy restrictive by default: a row access policy should deny access, so that a role that matches no condition
sees no rows, and a masking policy should return the masked value.

The following row access policy uses IS\_ROLE\_IN\_SESSION and denies access by default. Because the conditions are combined with
OR, a user with both roles active sees both US and EU rows:

Copy code

```
CREATE OR REPLACE ROW ACCESS POLICY restrict_by_region
  AS (region VARCHAR) RETURNS BOOLEAN ->
    (IS_ROLE_IN_SESSION('US_DATA_ROLE') AND region = 'US')
    OR (IS_ROLE_IN_SESSION('EU_DATA_ROLE') AND region = 'EU');
```

Don’t use a CASE expression with one IS\_ROLE\_IN\_SESSION branch per role. CASE stops at the first branch that’s true, so a user
with both roles active would see only the rows for the first matching role. For many roles, look up the role in a mapping table
with IS\_ROLE\_IN\_SESSION, as described in [Active role hierarchy & mapping tables](/user-guide/security-row-intro#label-security-row-intro-mapping-table).

Avoid policies like the following, which depend on the primary role only and allow access to all rows for any other role:

Copy code

```
CREATE OR REPLACE ROW ACCESS POLICY restrict_by_region
  AS (region VARCHAR) RETURNS BOOLEAN ->
  CASE
    WHEN CURRENT_ROLE() = 'US_DATA_ROLE' THEN region = 'US'
    ELSE TRUE
  END;
```

For more information about writing policies, see [Understanding row access policies](/user-guide/security-row-intro).

### Troubleshoot unexpected query results

If an agent returns rows that a user shouldn’t see, or doesn’t return rows that the user should see, check which roles the
agent’s queries ran with:

1. Check the user’s default role and default secondary roles:

   Copy code

   ```
   DESCRIBE USER <user_name>;
   ```

   In the output, check `DEFAULT_SECONDARY_ROLES`. If it’s `["ALL"]`, every role granted to the user applies to the agent’s
   queries.
2. Check which roles have USAGE on the agent:

   Copy code

   ```
   SHOW GRANTS ON AGENT <database_name>.<schema_name>.<agent_name>;
   ```
3. Find the role that ran the agent’s queries, and the secondary roles that were active:

   Copy code

   ```
   SELECT query_id, query_text, role_name, secondary_role_stats, agent_type, user_name, start_time
     FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
     WHERE user_name = '<user_name>'
       AND agent_type IS NOT NULL
     ORDER BY start_time DESC
     LIMIT 10;
   ```

   The ACCOUNT\_USAGE.QUERY\_HISTORY view can lag by up to 45 minutes. To check a run that just happened, use the
   [QUERY\_HISTORY\_BY\_USER](/sql-reference/functions/query_history) table function in INFORMATION\_SCHEMA instead. It returns
   `role_name` and `agent_type`, but not `secondary_role_stats`.

If the policy uses CURRENT\_ROLE, rewrite it to use IS\_ROLE\_IN\_SESSION, as shown in the previous example.

## Limiting access to specific roles

To give only a subset of users access to Cortex Agents, use the SNOWFLAKE.CORTEX\_AGENT\_USER database role. Database roles can’t be granted directly to users (see [GRANT DATABASE ROLE](/sql-reference/sql/grant-database-role)), so grant it to a custom role and assign that role to users.

The following example, run with the `ACCOUNTADMIN` role, creates the custom role `cortex_agent_user_role`, grants it the CORTEX\_AGENT\_USER database role, and assigns it to `example_user`:

Copy code

```
USE ROLE ACCOUNTADMIN;
CREATE ROLE cortex_agent_user_role;
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER TO ROLE cortex_agent_user_role;

GRANT ROLE cortex_agent_user_role TO USER example_user;
```

You can also grant the database role to an existing role:

Copy code

```
GRANT DATABASE ROLE SNOWFLAKE.CORTEX_AGENT_USER TO ROLE analyst_role;
```

Important

A role that also has the CORTEX\_USER database role retains access to all Covered AI Features. To restrict such a role to the scope of `CORTEX_AGENT_USER`, revoke CORTEX\_USER from it using the `ACCOUNTADMIN` role:

Copy code

```
REVOKE DATABASE ROLE SNOWFLAKE.CORTEX_USER FROM ROLE analyst_role;
```

If the agent uses Cortex Analyst tools, also grant the `SNOWFLAKE.CORTEX_ANALYST_USER` database role. `CORTEX_AGENT_USER` doesn’t include access to Cortex Analyst.

## Agent privileges

The following privileges control who can create, manage, and use an agent:

| Privilege | Object | Notes |
| --- | --- | --- |
| CREATE AGENT | Schema | Required to create an agent. |
| USAGE | Agent | Required to query the agent to generate responses. The role also needs `USAGE` on the database and schema containing the agent, along with privileges on the objects used by the agent’s tools. See [Additional privileges for tools](#label-cortex-agents-tool-privileges). |
| USAGE | Warehouse | Required on the warehouse configured for a tool to run agent queries and tools. |
| MODIFY | Agent | Permits updating the agent, removing it with [DROP AGENT](/sql-reference/sql/drop-agent), and restoring it with [UNDROP AGENT](/sql-reference/sql/undrop-agent). Restoring the agent also requires `CREATE AGENT` on the schema. |
| MONITOR | Agent | Required to view the agent’s threads, logs, and traces. |
| OWNERSHIP | Agent | Automatically granted to the role that creates the agent. Can be transferred to another role with [GRANT OWNERSHIP](/sql-reference/sql/grant-ownership). |

Expand

Show lessSee more

For role and warehouse requirements, see [User requirements](#label-cortex-agents-user-requirements).

## Additional privileges for tools

Because the agent uses the caller’s session roles, those roles also need privileges on the objects used by the agent’s tools:

Important

`USAGE` on the agent isn’t sufficient on its own. A role that is active in the caller’s session also needs privileges on each tool you expect the agent to use. Grant the privileges in the following table for those tools.

By default (`accept`), a missing privilege on a configured tool doesn’t reject the entire run. The agent continues with the tools the role can access and reports the rest as warnings. Set `orchestration.tool_not_accessible` to `reject` or `legacy` if you want the run to fail instead. For modes, which tools Snowflake checks, and warning format, see [Inaccessible tool handling](/user-guide/snowflake-cortex/cortex-agents-inaccessible-tool-handling).

An `agent_toolset` reference is skipped when the role doesn’t have `USAGE` on the referenced agent.

| Privilege | Object | Notes |
| --- | --- | --- |
| USAGE | Cortex Search service | Required to run the Cortex Search services configured on the agent. The role also needs `USAGE` on the database and schema containing the service. |
| USAGE | Database, schema, table | Required to access the objects referenced in the agent’s semantic view. |
| USAGE | Function or stored procedure | Required to run a custom tool. Stored procedures run with owner’s rights or caller’s rights as defined on the procedure. See [Understanding caller’s rights and owner’s rights stored procedures](/developer-guide/stored-procedure/stored-procedures-rights). |
| USAGE | Referenced agent | Required to expand an `agent_toolset` reference. Silently skipped if missing. See [Agent toolsets](/user-guide/snowflake-cortex/cortex-agents-toolsets). |

Expand

Show lessSee more

## Authentication

Requests to the Cortex Agents API must include an authorization token. Snowflake REST APIs support authentication via programmatic access tokens (PATs), key pair authentication using JSON Web Tokens (JWTs), and OAuth. For details, see [Authenticating Snowflake REST APIs with Snowflake](/developer-guide/snowflake-rest-api/authentication).
