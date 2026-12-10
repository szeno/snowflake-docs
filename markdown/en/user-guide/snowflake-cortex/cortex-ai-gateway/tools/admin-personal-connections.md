# Distributing and controlling access to MCP servers

Note

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

As an administrator, you enable MCP servers in Tools and control who can access each server and which of its tools they can use. When an AI client connects through Tools, it sees only the servers and tools that the user is entitled to access. Users complete any required authorization with the third-party service.

For a list of all available servers and their authentication requirements, see [Available MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers). Some servers require additional setup before you can enable them. See [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

## Enable an MCP server

1. Sign in to Snowsight.
2. Select **AI Gateway** > **MCP & Tools**. Tools opens in a new tab.
3. Find the MCP server you want to make available to your users.
4. Complete any [provider-specific setup](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).
5. Enable the server.
6. Specify who can access the server: select specific account roles, or select **Everyone** to make the server available to all users.

Once enabled, the server is available to the users who are entitled to access it in CoCo Desktop, CoCo CLI, CoCo in Snowsight, Cortex Agents (including Snowflake CoWork), and Cortex Automations. For the full list, see [Where you can use enabled servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools#label-gateway-tools-surfaces).

## Access control levels

Tools supports two levels of access control:

- **Server access:** Who can access a given MCP server.
- **Tool access:** Who can use a given tool, or set of tools, on a server that they can access.

With Advanced Governance, you can restrict server access and tool access to a specific set of Snowflake roles or users. The levels build on each other: when you restrict a tool, you restrict it to a subset of the users who can access the server. You can’t give a user or role access to a tool if they can’t access the server.

Note

Server-level and tool-level access control require the Advanced Governance add-on. Without Advanced Governance, you specify either specific account roles or **Everyone** when you enable a server, and all of the server’s tools are available to the users who can access it.

## Enable Advanced Governance

Advanced Governance is a paid add-on. Enabling it incurs additional charges.

1. Sign in to Snowsight.
2. Select **AI Gateway** > **MCP & Tools**.
3. In the new tab, select **Settings**.
4. Enable **Advanced Governance**.

## Restrict access to a server

After you enable Advanced Governance, you can restrict a server to specific roles or users.

1. Sign in to Snowsight.
2. Select **AI Gateway** > **MCP & Tools**.
3. In the new tab, select **Access**.
4. Find the policy for the MCP server you want to configure.
5. Select **Edit**.
6. Under **Access**, select the roles or users that can access the server.
7. Select **Save**.

## Restrict access to tools

Tool access is a subset of server access. Only users who can access the server can be given access to its tools.

1. Sign in to Snowsight.
2. Select **AI Gateway** > **MCP & Tools**.
3. In the new tab, select **Access**.
4. Find the policy for the MCP server you want to configure.
5. Select **Edit**.
6. Under **Tools**, select the tools you want to make available.
7. For each tool or set of tools, select the roles or users that can use it.
8. Select **Save**.

### Apply a policy based on tool annotations

To simplify configuration, you can apply a policy to many tools at once based on the tool’s annotations. Servers describe their tools with annotations, such as whether a tool is read-only or destructive. For example, you can allow all read-only tools for one group of users and restrict destructive tools to a smaller group.

Annotations are hints that a server provides about its tools. For the annotations that a tool can have, see [Tool annotations](https://modelcontextprotocol.io/specification/2025-11-25/schema#toolannotations) in the MCP specification.

## Manage new tools

Providers occasionally add or change the tools on a server. For each server, choose how Tools treats new tools:

- **Enable new tools automatically:** New tools are available as soon as the provider adds them.
- **Disable new tools automatically:** New tools are unavailable until an administrator enables them manually.

## Help users connect

CoCo, Cortex Agents, and Cortex Automations pick up enabled servers automatically. Users of other MCP clients can find connection details under **MCP Connections** in Tools. Point users to [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client).

## Next step

[Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup)
