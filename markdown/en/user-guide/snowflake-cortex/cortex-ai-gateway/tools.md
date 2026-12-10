# Tools

Note

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

Tools is a capability of Cortex AI Gateway that connects AI clients to the business tools your organization already uses through the Model Context Protocol (MCP). Tools works with any agent that supports MCP, including CoCo (CLI, Desktop, and in Snowsight), Cortex Agents (including Snowflake CoWork), Cortex Automations, ChatGPT, Claude, Cursor, and more.

Administrators enable servers and control who can use each server and tool. End users connect to enabled servers and complete any required authorization with the third-party service. To administer Tools, a role needs the `SNOWFLAKE$OPS.MCP$ADMIN` database role, which you can grant to an account role other than `ACCOUNTADMIN`. See [Delegating administration of Tools](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-delegated-administration).

## Where you can use enabled servers

When an administrator enables a server in Tools, the server is automatically available in the following places, to the users who are entitled to access it:

| Surface | Availability |
| --- | --- |
| CoCo Desktop and CoCo CLI | Generally available |
| CoCo in Snowsight | [Public Preview](/release-notes/preview-features) |
| Cortex Agents, including Snowflake CoWork | [Public Preview](/release-notes/preview-features) |
| Cortex Automations | Generally available |
| Other MCP clients, such as Claude, ChatGPT, Cursor, and VS Code | Generally available |

Expand

Show lessSee more

Using Tools in CoCo in Snowsight and in Cortex Agents, including Snowflake CoWork, is in [public preview](/release-notes/preview-features). All other Tools functionality is generally available.

A user authorizes a server once, and that authorization applies in every surface, including non-Snowflake MCP clients that connect through Tools. For example, if you authorize a server in CoCo Desktop, you can use the same authorization in Snowflake CoWork or in Claude. For details, see [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client).

## Get started

1. **Administrators:** [Choose a server](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers), complete its setup, and [enable it and grant access](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections). To restrict a server or its tools to specific roles or users, see [Access control levels](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections#label-gateway-tools-access-levels).
2. **End users:** [Connect from your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client) and complete any required third-party authorization. CoCo Desktop, CoCo CLI, and CoCo in Snowsight discover servers automatically after your administrator configures access.

## What you can do

| Task | Who this is for |
| --- | --- |
| [Browse available MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers) | Administrator and end user |
| [Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) | Administrator |
| [Delegating administration of Tools](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-delegated-administration) | Administrator |
| [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup) | Administrator |
| [Adding a custom MCP server](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-custom-apps) | Administrator |
| [Viewing agent activity](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-activity) | Administrator |
| [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client) | End user |

Expand

Show lessSee more

## Regional availability

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

## Related MCP features

Tools connects your AI clients outward to third-party business tools. If instead you want to expose data in your Snowflake account to an AI client, see [Snowflake-managed MCP server](/user-guide/snowflake-cortex/cortex-agents-mcp).

## Next step

[Browse available MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers)
