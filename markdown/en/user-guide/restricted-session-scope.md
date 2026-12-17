# Restricted Session Scope for agents

When an agent acts on behalf of a user, it inherits the user’s full privileges by default. That can
include write access to production databases, elevated roles such as ACCOUNTADMIN, or access to data
that shouldn’t enter an LLM context. An agent’s work is usually narrower than the user’s full
privilege set, so that inheritance can create governance risk without any change to the user’s
roles.

A Restricted Session Scope (RSS) is a privilege ceiling that limits what an agent can do on behalf
of a user. An RSS doesn’t replace RBAC and can’t grant privileges the user doesn’t already have
through their roles.

You can apply an RSS in three ways:

- **Admin-managed RSS:** An administrator sets `AGENT_RESTRICTED_SESSION_SCOPE` on a
  [session policy](/user-guide/session-policies), then attaches that policy to the account or to
  specific users. The ceiling applies whenever an agent is active for users covered by the policy.
- **User-managed RSS:** A user restricts an individual chat in CoCo CLI, CoCo Desktop, or CoCo in
  Snowsight. This restriction can only narrow the access allowed by RBAC and any admin-managed RSS.
- **Token-bound RSS:** An application attaches an RSS to a delegated access token that it obtains
  through [OAuth token exchange](/user-guide/oauth-token-exchange). The ceiling applies to every
  session created from that token.

`AGENT_RESTRICTED_SESSION_SCOPE` on a session policy applies only when an agent is active. When no
agent is active, that property is ignored. For when
`SYS_CONTEXT('SNOWFLAKE$CURRENT', 'IS_AGENT_ACTIVATED')` returns `TRUE`, see
[IS\_AGENT\_ACTIVATED (SYS\_CONTEXT function)](/sql-reference/functions/is_agent_activated).

## Benefits

Restricted Session Scope helps you:

- Set a privilege ceiling for agents without changing user roles or duplicating the user’s RBAC.
  For example, agents can be read-only in production databases but retain write access to personal
  databases.
- Reduce unintended production writes, privilege escalation through secondary roles, and access to
  sensitive data from agent workflows.
- Keep full RBAC available when no agent is active in the session, or when no RSS is applied. A
  token-bound RSS is the exception: it applies to every session created from the token.
- Apply different agent ceilings account-wide or to specific users through session policy
  attachment.
- Let users further restrict individual CoCo chats to read-only access or selected roles.

## Configure Restricted Session Scope with a session policy

Use a session policy when you want an account-wide or per-user privilege ceiling for agent
sessions. An administrator sets `AGENT_RESTRICTED_SESSION_SCOPE` on a session policy, then attaches
that policy to the account or to users.

To apply an RSS when an agent is active:

1. Set `AGENT_RESTRICTED_SESSION_SCOPE` on a session policy.
2. Attach the session policy to the account or to a user.

You can specify the scope value in any of these ways:

1. Reference a Snowflake predefined scope (easiest starting point).
2. Create an RSS object and reference it by fully qualified name.
3. Embed the RSS YAML inline in the session policy.

For SQL syntax, including the `RSS` alias, `CREATE OR ALTER`, and `ADD AS` / `REMOVE AS` patches,
see [CREATE RESTRICTED SESSION SCOPE](/sql-reference/sql/create-restricted-session-scope) and
[ALTER RESTRICTED SESSION SCOPE](/sql-reference/sql/alter-restricted-session-scope).

### RSS YAML structure

An RSS is defined as a YAML document with two top-level sections and an optional top-level
`extend` key:

Copy code

```
# Optional: extend a predefined scope, then add more privileges
# extend: [SNOWFLAKE$DATA_READ]
privilege_scopes:
  allowed_privileges:
    - privileges: [<group_privilege>]
      account: [all]                 # or databases: [...] or schemas: [...]
    - privileges: [<privilege>]
      object_types: [<object_type>, ...]
      account: [all]                 # or databases: [...] or schemas: [...]
    - privileges: [<privilege>]
      named_objects:
        - type: <object_type>
          names: [<fqn>, ...]
role_scopes:
  blocked_roles: [<role>, ...]  # or allowed_roles: [...]
  # Optional: restrict secondary roles only, primary role untouched
  # blocked_secondary_roles: [...]  # or allowed_secondary_roles: [...]
  allow_role_switching: false   # default: true
```

- **Privilege scopes:** Categories of operations that are allowed and the containers they apply to
  (account-wide, specific databases, or specific schemas). Use `USER$` in place of a database name
  to scope to the session user’s own personal database. Operations that aren’t listed are
  implicitly denied. Each entry under `allowed_privileges` takes one of these shapes:
  - **A group privilege**, for example `data read`, `data write`, or `program usage`, is a named
    category of Snowflake operations you list explicitly when you need a custom ceiling. Scope it
    with `account`, `databases`, or `schemas`.
  - **An individual privilege on an object type**, specified under `object_types`, for example
    `cortex search service`, is a fine-grained privilege applied to all objects of that type within
    a container. Scope it with `account`, `databases`, or `schemas`.
  - **An individual privilege on named objects** (`named_objects`, addressed by fully qualified
    name): a fine-grained privilege applied only to the listed objects. Container keys and
    `object_types` are forbidden in this shape.
- **Role scopes:** Roles that can be activated while an agent is active. You can allow specific
  roles, block specific roles, restrict secondary roles only, or disable role switching. A blocked
  role can’t be the primary role (matched by exact name) and can’t be activated as a secondary role.
  Blocking a role doesn’t strip privileges that a non-blocked primary role inherits from it. For
  the matching rules and an example, see [Role scopes](#label-agent-rss-role-scopes).

After an RSS is activated for agent activity in a session, it can’t be changed, unset, or escalated
from within that session. To apply a different scope, close the session and open a new one.

This doesn’t freeze the definition of a named RSS object. Snowflake evaluates an RSS that applies
through a session policy on every request. If an administrator alters the RSS object from a session
that the RSS doesn’t govern, the change takes effect on the next request, including in sessions that
are already open.

### Create an RSS object and reference it

Creating an RSS requires the `CREATE RESTRICTED SESSION SCOPE` privilege on the parent schema. If
you later update the RSS object, policies that reference it pick up the change on the next request,
including in sessions that are already open.

Copy code

```
CREATE RESTRICTED SESSION SCOPE mydb.governance.agent_scope AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, program usage]
      account: [all]
    - privileges: [data write]
      databases: [SANDBOX_DB, USER$]
role_scopes:
  blocked_roles: [ACCOUNTADMIN, SYSADMIN, SECURITYADMIN]
  allow_role_switching: true
$$;

CREATE SESSION POLICY mydb.governance.agent_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'MYDB.GOVERNANCE.AGENT_SCOPE';
```

After you create the object, reference it from a session policy with
`AGENT_RESTRICTED_SESSION_SCOPE`. For a walkthrough of what this YAML allows, see
[Production read-only, write allowed in a sandbox and user’s personal database](#label-agent-rss-example-sandbox-write).

### Embed the RSS YAML inline

Define the scope directly in the session policy without creating a separate object. Useful for
simple or one-off configurations.

Copy code

```
CREATE SESSION POLICY mydb.governance.agent_policy
  AGENT_RESTRICTED_SESSION_SCOPE = $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read]
      account: [all]
$$;
```

### Attach the session policy to the account or a user

**Account-level** (default for users without a user-level override):

Copy code

```
ALTER ACCOUNT SET SESSION POLICY mydb.governance.agent_policy;
```

**Per-user** (overrides the account-level policy for that user):

Copy code

```
ALTER USER <user_name> SET SESSION POLICY mydb.governance.per_user_agent_policy;
```

When a user-level session policy is present, its `AGENT_RESTRICTED_SESSION_SCOPE` is used
exclusively. The account-level policy isn’t consulted or merged for that user.

### Check the active RSS for the current session

`SYS_CONTEXT('SNOWFLAKE$SESSION', 'ACTIVE_RESTRICTED_SESSION_SCOPES')` returns the RSS currently
active for the session, so you can confirm what ceiling is in effect without inspecting the session
policy that applied it. For property details, see
[SYS\_CONTEXT (SNOWFLAKE$SESSION namespace)](/sql-reference/functions/sys_context_snowflake_session).

Copy code

```
SELECT SYS_CONTEXT('SNOWFLAKE$SESSION', 'ACTIVE_RESTRICTED_SESSION_SCOPES');
```

### Predefined scopes

Snowflake provides coarse-grained predefined scopes you can reference directly in a session policy,
without creating an RSS object. You can also extend a predefined scope inside a custom RSS YAML
definition.

`SNOWFLAKE$DATA_READ_WITH_AI` excludes stored procedures because they may run with owner’s rights
and can’t guarantee read-only execution.

| Predefined scope | What it allows | What it doesn’t allow |
| --- | --- | --- |
| `SNOWFLAKE$DATA_READ` | Read-only access to data objects: SELECT on tables, views, streams, stages, and workspaces across the account. | Writes, DDL, grants, and usage on agents, stored procedures, UDFs, or MCP tools. |
| `SNOWFLAKE$DATA_READ_WITH_AI` | Everything in `SNOWFLAKE$DATA_READ`, plus object discovery and USAGE on agents, UDFs, and Cortex Agent MCP servers. | Writes, DDL, grants, and stored procedures. |
| `SNOWFLAKE$DATA_READ_PROGRAM_USAGE` | Everything in `SNOWFLAKE$DATA_READ`, plus invoke UDFs, stored procedures, and other programmatic objects, whether they run with owner’s rights or caller’s rights. Does not add the AI/agent/MCP USAGE path from `SNOWFLAKE$DATA_READ_WITH_AI`; use that scope when you need agent and MCP usage without stored procedures. | Writes and DDL performed directly by the agent outside those programs. |

Expand

Show lessSee more

Copy code

```
CREATE SESSION POLICY mydb.governance.agent_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'SNOWFLAKE$DATA_READ';
```

Note

For programs that run with owner’s rights under `SNOWFLAKE$DATA_READ_PROGRAM_USAGE`, the data-read
restriction doesn’t apply to actions those programs take. A stored procedure running with owner’s
rights can still modify Snowflake objects such as tables, even when this scope is active.

For the YAML that backs each predefined scope, see
[Appendix: Predefined scope YAML](#label-agent-rss-predefined-scope-yaml).

### Group privileges for custom scopes

When you create an RSS object or embed YAML inline, privilege scopes use group privileges: named
categories of operations that map to [high-level caller privileges](/developer-guide/restricted-callers-rights/high-level-caller-privileges). See that topic
for detailed descriptions of each category.

| Group privilege | Scope containers | What it covers |
| --- | --- | --- |
| `data read` | Account, database, schema | SELECT from tables, views, streams, stages, and workspaces in the target container |
| `data write` | Account, database, schema | Write data to tables in the target container. Doesn’t include writes to stages or workspaces. To allow those writes, use an [individual privilege](#label-agent-rss-individual-privileges). |
| `object discovery` | Account, database, schema | Discover objects (for example, using SHOW) without reading their data |
| `compute usage` | Account | Use compute resources such as warehouses and compute pools |
| `program usage` | Account, database, schema | Execute user-defined functions (UDFs), stored procedures, and Streamlit apps |
| `grant management` | Account, database, schema | GRANT and REVOKE on in-account objects |
| `object management` | Account, database, schema | Full control of non-sensitive objects in the target container. Doesn’t include writes to stages or workspaces. |
| `full management` | Account | All operations in the account |

Expand

Show lessSee more

Some group privileges can naturally overlap or subsume others. For example, `object management` subsumes
`object discovery` and `compute usage`. UPDATE and DELETE require the ability to read existing data and can’t be
authorized by `data write` alone; use `data read` in conjunction when those operations are needed.

**Containers:** Privileges can be scoped account-wide (`account: [all]`), to specific databases
(`databases: [db1, db2]`), or to specific schemas (`schemas: [db1.public, db1.private]`). Defining
access to a schema implicitly grants access to its parent database. Warehouses are implicitly
allowed regardless of privilege scope. Personal databases are supported too: use `USER$` in place of
a database name in `databases`, and it resolves to the session user’s own personal database, so one
RSS definition scopes each user to their own data.

**Intersection behavior:** The effective privileges while an agent is active are the intersection of
the user’s RBAC privileges and the RSS. An RSS never expands what RBAC already allows.

### Individual privileges

Instead of a broad group privilege, you can scope an allowed privilege to specific objects, either
by object type or by fully qualified name (FQN). An individual (fine-grained) privilege applies only
to the objects it targets, rather than to every object covered by a group privilege.

#### On an object type

An individual privilege on an object type applies to all objects of the given type within a
container, including objects created later. Set `object_types` to a list of singular SQL
object-type names, written with spaces instead of underscores, for example
`cortex search service`, `mcp server`, `agent`, or `workspace`. The names aren’t case-sensitive.
List only individual privileges, such as `usage` or `write`, in `privileges`. A group privilege
can’t be combined with `object_types`.

As with group privileges, scope the entry with `account: [all]`, `databases: [...]`, or
`schemas: [...]`. The container must be able to hold objects of the type. For example, `schemas`
works only for objects that are stored in a schema, and account-level objects, such as
warehouses, can be scoped only with `account: [all]`. For the object types and privileges that you
can use, see [Supported object types and privileges](#label-agent-rss-individual-privileges-supported).

Copy code

```
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, object discovery]
      account: [all]
    - privileges: [usage]
      object_types: [mcp server]
      account: [all]
```

This example allows `data read` and `object discovery` account-wide, and `usage` on MCP server
objects account-wide.

#### Supported object types and privileges

An `object_types` entry accepts the object types and privileges that you can grant as inherited
caller grants (`GRANT INHERITED CALLER ... ON ALL <object_type_plural> IN ...`). For that syntax,
see [GRANT CALLER](/sql-reference/sql/grant-caller). To list the object types and privileges, call
[EXPLAIN\_GRANTABLE\_PRIVILEGES](/sql-reference/functions/explain_grantable_privileges) with the `INHERITED_CALLER` grant type.
When you specify `grant_type`, you must also specify `grantee`.

Copy code

```
SELECT EXPLAIN_GRANTABLE_PRIVILEGES(grantee => 'ROLE', grant_type => 'INHERITED_CALLER');
```

In the output, each element names an object type in `singular` and lists the privileges for that
type under `privileges`. To check a single object type, add the `object_type` argument:

Copy code

```
SELECT EXPLAIN_GRANTABLE_PRIVILEGES(
  grantee => 'ROLE',
  object_type => 'WORKSPACE',
  grant_type => 'INHERITED_CALLER');
```

Copy code

```
[
  {
    "parent": "SCHEMA",
    "singular": "WORKSPACE",
    "plural": "WORKSPACES",
    "privileges": {
      "OWNERSHIP": ["INHERITED_CALLER"],
      "READ": ["INHERITED_CALLER"],
      "USAGE": ["INHERITED_CALLER"],
      "WRITE": ["INHERITED_CALLER"]
    }
  }
]
```

This output shows that an `object_types: [workspace]` entry accepts the `ownership`, `read`,
`usage`, and `write` privileges.

Keep the following in mind when you read the output:

- The output also lists group privileges, such as `DATA READ` and `DATA WRITE` on databases and
  schemas. You can’t use a group privilege with `object_types`. List it in a group privilege entry
  instead.
- The output covers the object types that are available in your account, so it can differ between
  accounts.

If an `object_types` entry names an object type that Snowflake doesn’t recognize, or a privilege
that you can’t grant on that type, Snowflake rejects the RSS definition with an error.

#### On named objects by FQN

An individual privilege on named objects applies only to the specific objects you list, addressed by
FQN, regardless of what container they live in. Entries are grouped by object type: each entry sets
`type` to a single SQL object-type name and `names` to a list of FQNs of that type. Container keys
(`account`, `databases`, `schemas`) and `object_types` are forbidden in this mode.

Copy code

```
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, object discovery]
      account: [all]
    - privileges: [usage]
      named_objects:
        - type: mcp server
          names: [analytics_db.public.my_mcp]
```

This example allows `data read` and `object discovery` account-wide, and `usage` on one specific MCP
server (`analytics_db.public.my_mcp`), and nothing else of that type.

### Role scopes

| Setting | Behavior |
| --- | --- |
| `allowed_roles: [role1, role2]` | The primary role must be exactly one of these, and secondary roles are limited to these roles plus the roles they inherit. |
| `blocked_roles: [ACCOUNTADMIN, SYSADMIN]` | The listed roles can’t be the primary role (exact name) and can’t be activated as secondary roles - along with the roles they inherit. Inherited privileges through a non-blocked primary role remain. |
| `allow_role_switching: false` | Prevents role switching. The session stays locked to the role active at session open. Default: `true`. |

Expand

Show lessSee more

`allowed_roles` and `blocked_roles` apply to both the primary role and any secondary roles. To
restrict only secondary roles and leave the primary role untouched, use
`allowed_secondary_roles` or `blocked_secondary_roles` instead.

A blocklist matches role names exactly. It doesn’t walk the role hierarchy to find other roles that
inherit a blocked role, and it doesn’t strip privileges that the current primary role already
inherits. For secondary roles, the behavior is the same as
[CREATE SESSION POLICY](/sql-reference/sql/create-session-policy) `BLOCKED_SECONDARY_ROLES`: the listed roles can’t be
activated as secondary roles, but privileges that arrive through the primary role’s hierarchy stay
in the session.

For example, suppose `R3` is granted to `R2`, `R2` is granted to `R1`, and `R1` is the session’s
primary role. If the RSS lists `R2` in `blocked_roles`:

- The agent can’t use `R2` as the primary role, and `R2` can’t be activated as a secondary role.
- Because `R1` isn’t blocked, the session still has the privileges of `R1`, including the
  privileges `R1` inherits from `R2` and `R3`.

If you need those inherited privileges out of agent sessions, block the primary roles that inherit
them, or use `allowed_roles` to list only the roles you want as primary.

### Admin example scenarios

#### Account-wide read-only for agents

Use this as a conservative baseline when agents should read and analyze data and use AI-related
objects, but not write, create objects, or modify anything in the account.

Copy code

```
CREATE SESSION POLICY mydb.governance.agent_readonly_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'SNOWFLAKE$DATA_READ_WITH_AI';

ALTER ACCOUNT SET SESSION POLICY mydb.governance.agent_readonly_policy;
```

#### Production read-only, write allowed in a sandbox and user’s personal database

Allow agents to assist with data engineering work while confining writes to a shared sandbox and to
each user’s personal database. This example uses the same YAML shape as
[Create an RSS object and reference it](#label-agent-rss-create-object).

Copy code

```
CREATE RESTRICTED SESSION SCOPE mydb.governance.prod_readonly_sandbox_write AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, program usage]
      account: [all]
    - privileges: [data write]
      databases: [SANDBOX_DB, USER$]
role_scopes:
  blocked_roles: [ACCOUNTADMIN, SYSADMIN, SECURITYADMIN]
  allow_role_switching: true
$$;

CREATE SESSION POLICY mydb.governance.agent_prod_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'MYDB.GOVERNANCE.PROD_READONLY_SANDBOX_WRITE';

ALTER ACCOUNT SET SESSION POLICY mydb.governance.agent_prod_policy;
```

This definition does the following:

- **Read and programs, account-wide:** `data read` and `program usage` with `account: [all]` let the
  agent SELECT from data objects and invoke UDFs, stored procedures, and Streamlit apps in any
  database the user’s roles already allow. Databases that aren’t listed under `data write` stay
  read-only for the agent.
- **Writes only in a sandbox and personal databases:** `data write` on
  `databases: [SANDBOX_DB, USER$]` lets the agent write in the shared `SANDBOX_DB` database and in
  the session user’s personal database. `USER$` is a placeholder that resolves to that personal
  database at runtime, so one definition covers every user without listing `USER$<username>` by
  name. Writes anywhere else, including production databases, are denied even if the user’s roles
  would allow them.
- **Privileged roles blocked:** `blocked_roles` prevents ACCOUNTADMIN, SYSADMIN, and SECURITYADMIN
  from being used as the primary role, or activated as secondary roles, while the agent is active.
  If the current primary role inherits one of those roles, the inherited privileges remain. See
  [Role scopes](#label-agent-rss-role-scopes).
- **Role switching allowed:** `allow_role_switching: true` (the default) lets the agent switch among
  the user’s other assigned primary roles. Set this key to `false` if you want the session locked to
  the role that was active when the session opened.

The RSS never grants more than the user’s roles already allow. After you create the object, set
`AGENT_RESTRICTED_SESSION_SCOPE` on a session policy to the object’s fully qualified name, then
attach that policy to the account or to specific users.

#### Allow CoCo in Snowsight to save files in private workspaces

When CoCo in Snowsight creates or edits a workspace file, an admin-managed RSS applies to the save.
Saving requires the WRITE privilege on the workspace. Among group privileges, only `full management`
includes WRITE, so under the RSS in the [previous example](#label-agent-rss-example-sandbox-write),
saving a workspace file fails.

Instead of `full management`, allow `write` on workspaces in the user’s personal database:

Copy code

```
ALTER RESTRICTED SESSION SCOPE mydb.governance.prod_readonly_sandbox_write ADD AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [write]
      object_types: [workspace]
      databases: [USER$]
$$;
```

The entry covers all workspaces in the session user’s personal database, including new ones, but
not workspaces in other databases, such as shared workspaces.

You can’t alter a predefined scope. If the session policy references one, such as
`SNOWFLAKE$DATA_READ_WITH_AI`, create an RSS object that extends it with the same entry, and use
that object in the session policy:

Copy code

```
CREATE OR ALTER RESTRICTED SESSION SCOPE mydb.governance.read_with_ai_workspace_write AS $$
extend: [SNOWFLAKE$DATA_READ_WITH_AI]
privilege_scopes:
  allowed_privileges:
    - privileges: [write]
      object_types: [workspace]
      databases: [USER$]
$$;
```

Warning

WRITE on a workspace also authorizes deleting its files and, for a workspace that’s connected to a
Git repository, Git operations such as pull, commit, and push. Make sure that agents should have
this access before you add the entry.

#### Block privileged roles when an agent is active

Prevent elevated roles such as ACCOUNTADMIN, SYSADMIN, or SECURITYADMIN from being used as the
primary role, or activated as secondary roles, while an agent is active, even when the user holds
those roles. Blocking a role doesn’t remove privileges that a non-blocked primary role inherits
from it. For that behavior, see [Role scopes](#label-agent-rss-role-scopes).

Copy code

```
CREATE RESTRICTED SESSION SCOPE mydb.governance.no_privilege_escalation AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, object discovery, program usage]
      account: [all]
    - privileges: [data write]
      databases: [DEV_DB, SANDBOX_DB]
role_scopes:
  blocked_roles: [ACCOUNTADMIN, SYSADMIN, SECURITYADMIN, ORGADMIN]
  allow_role_switching: false
$$;

CREATE SESSION POLICY mydb.governance.no_privesc_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'MYDB.GOVERNANCE.NO_PRIVILEGE_ESCALATION';

ALTER ACCOUNT SET SESSION POLICY mydb.governance.no_privesc_policy;
```

#### Allow data work, block grant and object management

Allow read, sandbox write, and program usage, while leaving grant management and object management
implicitly denied.

Copy code

```
CREATE RESTRICTED SESSION SCOPE mydb.governance.data_operations_only AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, object discovery, program usage]
      account: [all]
    - privileges: [data write]
      databases: [SANDBOX_DB, DEV_DB]
role_scopes:
  blocked_roles: [ACCOUNTADMIN, SECURITYADMIN]
$$;

CREATE SESSION POLICY mydb.governance.data_ops_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'MYDB.GOVERNANCE.DATA_OPERATIONS_ONLY';

ALTER ACCOUNT SET SESSION POLICY mydb.governance.data_ops_policy;
```

#### Restrict access to approved databases

Limit what an agent can reach to databases approved for AI use. Databases that aren’t listed are
inaccessible while the agent is active, even if the user’s roles grant SELECT on them.

Copy code

```
CREATE RESTRICTED SESSION SCOPE mydb.governance.ai_approved_databases AS $$
privilege_scopes:
  allowed_privileges:
    - privileges: [data read]
      databases: [ANALYTICS_DB, REPORTING_DB, METRICS_DB]
    - privileges: [data read, data write]
      databases: [AGENT_SANDBOX_DB]
    - privileges: [program usage]
      databases: [ANALYTICS_DB, REPORTING_DB]
$$;

CREATE SESSION POLICY mydb.governance.ai_scope_policy
  AGENT_RESTRICTED_SESSION_SCOPE = 'MYDB.GOVERNANCE.AI_APPROVED_DATABASES';

ALTER ACCOUNT SET SESSION POLICY mydb.governance.ai_scope_policy;
```

Pair this with masking policies that use
`SYS_CONTEXT('SNOWFLAKE$CURRENT', 'IS_AGENT_ACTIVATED')` on sensitive columns within approved
databases. RSS controls which databases and operations the agent can reach; agent-aware masking
controls which column values are visible within those databases.

## Restrict a CoCo chat

Use user-managed RSS to reduce what CoCo can do in an individual chat. You can apply read-only
access, allow only selected roles, or block selected roles. In CoCo in Snowsight, you can also
apply Adaptive RSS (*Preview*). If an admin-managed RSS also applies, Snowflake enforces the
intersection of both ceilings. A user-managed RSS can’t expand the access allowed by RBAC or the
admin-managed RSS.

The CoCo role picker lists roles granted directly to you. Allowlists and blocklists match those
role names exactly. They don’t walk the role hierarchy, and they don’t strip privileges that the
current primary role already inherits. For example, if `R1` is primary and inherits `R2`, blocking
`R2` prevents using `R2` as the primary or a secondary role, but the session still has the
privileges `R1` inherits from `R2`. For details, see [Role scopes](#label-agent-rss-role-scopes).

### CoCo CLI

To restrict the current CoCo CLI session:

1. Run `/guardrails`.
2. Select **Restrict this session**, then apply an existing RSS or select read-only access.
3. To create a reusable scope, select **Create new restricted session scope**, configure the role
   allowlist or blocklist and read-only access, and enter a name. CoCo stores the definition in
   `USER$<username>.RSS`.
4. Run `/guardrails status` to see the active restriction.

You can also apply a named scope when you start CoCo CLI:

Copy code

```
cortex --with-restricted-session-scope=READONLY_PM
```

For a scope stored in `USER$<username>.RSS`, you can specify its unqualified name, as shown in this
example.

### CoCo Desktop

To restrict the current chat:

1. Select **+**, then **Restrict this session**.
2. Select **Read only** to apply a read-only ceiling, or select **Restrict by role**.
3. For a role restriction, apply a saved allowlist or blocklist, or create a custom restriction by
   selecting roles and choosing **Allow** or **Block**. CoCo stores a custom definition in
   `USER$<username>.RSS` so that you can reuse it in CoCo Desktop, CoCo CLI, or SQL.

### CoCo in Snowsight

To restrict the current chat:

1. In the CoCo panel, select **+**, then **Restrict this chat**.
2. Select **Adaptive** (*Preview*) to start the chat on account-wide data read without
   picking a named scope. Writes outside that ceiling ask before they run. See
   [Adaptive RSS in CoCo (Preview)](/user-guide/adaptive-restricted-session-scope). Or select read-only access or restrict the
   chat to selected roles.
3. Review and apply the restriction. The chat displays the active restriction.

### Change or clear a user-managed RSS

After an RSS is active, you can switch to another RSS, but you can’t remove or relax the ceiling in
the current chat. To clear the restriction, start a new chat without applying an RSS.

In CoCo in Snowsight, Adaptive RSS (*Preview*) is the exception: you can turn it off from
**Restrict this chat** (**Turn off Adaptive**), reset the chat’s scope to data read (**Reset to
data-read**), or widen it by allowing a statement for the rest of the session. See
[Adaptive RSS in CoCo (Preview)](/user-guide/adaptive-restricted-session-scope).

## Considerations

- An RSS is a ceiling on the user’s existing RBAC privileges. It never grants additional privileges.
- `AGENT_RESTRICTED_SESSION_SCOPE` on a session policy applies only when an agent is active
  (`SYS_CONTEXT('SNOWFLAKE$CURRENT', 'IS_AGENT_ACTIVATED')` returns `TRUE`). When no agent is
  active, the property is ignored. For the contexts that set this value, see
  [IS\_AGENT\_ACTIVATED (SYS\_CONTEXT function)](/sql-reference/functions/is_agent_activated).
- Session policies are evaluated for each action. If an agent becomes active during a session,
  Snowflake applies the RSS for actions the agent attempts while `IS_AGENT_ACTIVATED` is `TRUE`.
- If a user has a user-level session policy, that policy fully overrides the account-level policy
  for that user. The two aren’t merged.
- If the session policy doesn’t set `AGENT_RESTRICTED_SESSION_SCOPE`, no agent scope is applied.
  While an agent is active, the agent has the same access as the user.
- If a session policy references an RSS object by fully qualified name, Snowflake blocks
  [DROP RESTRICTED SESSION SCOPE](/sql-reference/sql/drop-restricted-session-scope) until you remove or update that reference.
- Once an RSS is active for agent activity in a session, it can’t be escalated from within that
  session. Close the session and open a new one to apply a different scope. Changes to the RSS
  object made from a session that the RSS doesn’t govern take effect on the next request.
- `allowed_roles` and `blocked_roles` apply to both the primary role and any secondary roles. Use
  `allowed_secondary_roles` or `blocked_secondary_roles` when you want to restrict secondary roles
  only. A blocklist matches role names exactly. If a blocked role is in the hierarchy of the
  current primary role, the session still has the privileges that primary role inherits. For
  details, see [Role scopes](#label-agent-rss-role-scopes).
- RSS and agent-aware masking policies are complementary. RSS controls access scope; masking
  controls data visibility within that scope.
- If an admin-managed RSS and a user-managed RSS both apply, Snowflake enforces their intersection.
  A user-managed RSS can’t exceed the admin-managed ceiling. The same applies to a token-bound RSS
  in an agent-active session.
- For third-party agents, `IS_AGENT_ACTIVATED` returns `TRUE` when the connection goes through the
  Snowflake MCP Server, an OAuth security integration with `IS_AGENTIC = TRUE`, or a token from
  [OAuth token exchange](/user-guide/oauth-token-exchange) with `act` type `agent`. Agents that
  connect through REST APIs or SDKs with standard authentication (key pair or personal access token)
  and none of those mechanisms currently activate the agent context, unless the session uses a
  `SERVICE_AGENT` user.
- The session policy RSS applies to agent-active sessions covered by the policy, regardless of
  client.
- An admin-managed RSS also applies when CoCo in Snowsight saves workspace files. To let CoCo save
  files without `full management`, allow `write` on workspaces. For an example, see
  [Allow CoCo in Snowsight to save files in private workspaces](#label-agent-rss-example-workspace-write).

## Appendix: Predefined scope YAML

The following YAML shows the effective privilege shape of each Snowflake predefined scope. Use these
definitions when you need to understand or extend a built-in scope.

### SNOWFLAKE$DATA\_READ

Copy code

```
privilege_scopes:
  allowed_privileges:
    - privileges: [data read]
      account:
        - all
```

### SNOWFLAKE$DATA\_READ\_PROGRAM\_USAGE

Copy code

```
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, program usage]
      account:
        - all
```

### SNOWFLAKE$DATA\_READ\_WITH\_AI

Copy code

```
privilege_scopes:
  allowed_privileges:
    - privileges: [data read, object discovery]
      account:
        - all
    - privileges: [usage]
      object_types: [agent, mcp server, cortex search service]
      account:
        - all
```
