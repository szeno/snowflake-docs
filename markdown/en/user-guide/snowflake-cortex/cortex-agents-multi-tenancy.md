# Multi-tenancy for Cortex Agents

Cortex Agents follow a caller’s rights model. Access to the agent, as well as its underlying tools,
is enforced based on the currently active Snowflake user and roles.

However, in certain scenarios, you may want to expose a Cortex Agent to end users who are not
themselves Snowflake users. In such a multi-tenant setting, the application uses a single shared
service Snowflake user and exposes the agent to end users through a controlled interface. The
security considerations here are similar to building an owner’s rights application in Streamlit or
Snowflake App Runtime.

This approach follows a shared responsibility model. Snowflake provides isolation primitives like
per-user RBAC, immutable session attributes, and row access policies, and the app developer is
responsible for configuring both Snowflake and the application layer to enforce tenant boundaries
across data access, workspace/persistent state, conversation history, and request construction.

## Identity models: Per-user identity vs. shared service user

Before designing a multi-tenant Cortex Agent deployment, choose how end users map to Snowflake
identities:

| Model | How it works | Isolation boundary | Recommended for |
| --- | --- | --- | --- |
| **Per-user identity** (recommended when possible) | Each end user authenticates as their own Snowflake user (for example, via OAuth, Snowsight, or Snowflake CoWork). | Snowflake enforces RBAC, row access policies, private user workspaces, and thread ownership per Snowflake user. | Internal enterprise apps and users who already have Snowflake accounts. |
| **Shared service user** (app-mediated) | Your application backend calls `agent:run` as a single Snowflake service user on behalf of many external end users. | Snowflake treats every call as the same Snowflake principal. Your application and Snowflake policies must enforce tenant isolation across all the layers below. | External-facing SaaS apps, customer portals, and helpdesk bots where end users do not have individual Snowflake accounts. |

Expand

Show lessSee more

> **Important:** When you use a shared service user, Snowflake cannot distinguish one app end user
> from another on its own.

## Layer 1: Application-layer boundary

Because all requests from a shared service user execute under the same Snowflake identity, your
application backend must make sure that the control end users have over the `agent:run` request is
strictly regulated. Users must not be allowed to inject arbitrary content into the request body.

Your backend must construct the `agent:run` request body server-side:

- **Inject `variables` server-side** from your own authenticated session/JWT; never accept
  `variables` from the client.
- **Accept only the end user’s prompt text** from the client. Never allow end users to pass any
  other API field raw.

## Layer 2: Agent boundary isolation

Carefully govern which tools are available to the agent. Every tool you attach expands what a
(potentially adversarial) end user can read, modify, or execute under the service user’s identity.
Grant the minimum set of tools required for the use case.

### User- and role-scoped persistence and write-path isolation

When multiple end users share a Snowflake service user and role, they share everything accessible
to that user and role — including the user workspace (skills, `AGENTS.md`, user stage), user
memory, and any tables, stages, or objects the role can read or write.

- **Separate writable locations from readable locations.** Do not give an agent a generic tool
  that can write to a table or stage if that same table or stage can be read by the agent in
  subsequent turns or sessions.
- **Do not mount the user workspace in code execution.** Ensure that agents with a
  `code_execution` tool do not mount the
  [user workspace](/user-guide/snowflake-cortex/cortex-agents-code-execution-tool#user-workspace).
- If the agent has a `code_execution` tool, the sandbox mounts the service user’s personal
  workspace read-write at `/workspace` by default. Code the agent runs there can read files
  uploaded in any thread, and can modify workspace skills and `AGENTS.md` that later requests from
  other end users load. Set `sandbox_config.mount_user_default_workspace` to `false` in the agent
  specification so that the workspace is not mounted.
- Do not store skills or an `AGENTS.md` file in the service user’s personal workspace. When these
  features are enabled, they are loaded into every end user’s requests, even for agents without a
  `code_execution` tool.

Snowflake ensures that the `agent:run` API does not allow callers to author or modify skills, user
memory, or workspace instruction files, unless the agent is invoked through Snowflake CoWork
(which is a surface where per-user identity applies).

### Conversation history (threads)

Cortex Agent [threads](/user-guide/snowflake-cortex/cortex-agents-threads) are owned by the
Snowflake user that created them. With a shared service user, every thread has the same owner, so
Snowflake returns or continues any thread whose `thread_id` your application passes. Store the
mapping from end user to thread IDs in your application, and reject any `thread_id` or
`parent_message_id` that does not belong to the authenticated end user.

### Data isolation (Session attributes + Row Access Policies)

When calling `agent:run` from a shared service user, pass tenant context as immutable session
attributes in the `variables` block and pair them with
[Row Access Policies](/user-guide/security-row-intro) (RAPs) on your Snowflake tables.

**Execution flow**

1. Your application backend authenticates the end user and resolves their tenant identifier (for
   example, `tenant_id` or `region`).
2. Your backend calls `agent:run` with a `variables` block that sets immutable session attributes
   (`is_immutable_session_attribute: true`). Once set, immutable session attributes cannot be
   modified by generated SQL, code execution, or tool invocation during the session.
3. Before executing any generated SQL, Snowflake sets those attributes on the session.
4. The row access policy on each queried table evaluates
   `SYS_CONTEXT('SNOWFLAKE$SESSION_ATTRIBUTES', ...)` and filters rows accordingly.
5. Verify enforcement for each tool you attach before relying on it. Code execution runs on a
   separate session, and MCP servers and other external tools do not run in a Snowflake session.

**Configure variables in `agent:run`**

Copy code

```
POST /api/v2/databases/{database}/schemas/{schema}/agents/{agent_name}:run
```

Copy code

```
{
    "variables": {
        "region": {
            "value": "NORTH",
            "type": "string",
            "is_immutable_session_attribute": true
        }
    }
}
```

**Create a fail-closed row access policy**

Ensure your row access policy returns `FALSE` when the session attribute is `NULL` or unset so a
misconfigured request never exposes rows across tenants:

Copy code

```
CREATE OR REPLACE ROW ACCESS POLICY rap_region_filter
  AS (region_col STRING) RETURNS BOOLEAN ->
    SYS_CONTEXT('SNOWFLAKE$SESSION_ATTRIBUTES', 'region') IS NOT NULL
    AND region_col = SYS_CONTEXT('SNOWFLAKE$SESSION_ATTRIBUTES', 'region');

ALTER TABLE db1.schema1.sales
  ADD ROW ACCESS POLICY rap_region_filter ON (region);
```

**Scope the service user and role to least privilege**

- Grant only the minimum `USAGE` and `SELECT` privileges required on the specific agent, databases,
  schemas, tables, semantic views, and Cortex Search services it needs. See
  [Access control and authentication](/user-guide/snowflake-cortex/cortex-agents-setup).
- Set `DEFAULT_SECONDARY_ROLES = ()` on the service user so secondary roles cannot silently widen
  privileges.
- **Enforce tenant filtering separately for non-table sources:** Row access policies only filter
  SQL queries on tables where the policy is attached — they do not automatically isolate Cortex
  Search services (pass server-side tenant filter predicates) or stage files.

## Layer 3: Defense-in-depth: Prompt injection protections

While Layers 1 and 2 enforce hard security boundaries, you should also add defense-in-depth
protections against prompt injection:

- Enable [Cortex AI Guardrails](/user-guide/snowflake-cortex/cortex-ai-guardrails) to detect and
  block prompt injection attempts and unsafe inputs or outputs.
- Set model selection to `auto`, or if you manually choose a model, continuously update to newer
  models; newer models are generally more resilient to prompt injection and instruction hijacking.

## Access control

The following table describes the privileges required for multi-tenancy configuration:

| Privilege | Object | Required for |
| --- | --- | --- |
| `MODIFY` | Agent | Configuring agent instructions with prompt variables |
| `USAGE` | Agent | Invoking the agent with session attributes |
| `CREATE ROW ACCESS POLICY` | Schema | Creating row access policies |
| `ADD ROW ACCESS POLICY` | Table | Applying a row access policy to a table |
| `OWNERSHIP` | Agent | Full control over the agent configuration |

Expand

Show lessSee more

## Limitations

The following limitations apply to multi-tenancy with Cortex Agents:

- **Session scope:** Session attributes persist for the duration of the interaction and cannot be
  overwritten.
- **User-scoped state:** Workspaces, skills, user memory, and threads are scoped to the Snowflake
  user, not to session attributes. For shared service users, your application must enforce
  isolation for these resources.

Snowflake provides immutable session attributes and row access policies as tools for tenant
isolation. You are responsible for configuring these correctly to enforce your tenant boundaries.
