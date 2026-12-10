# Adding an MCP server to your AI client

Note

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

This page is for end users connecting to servers that their administrator has enabled in Tools, and for agent builders who add those servers to agents and automations.

When an administrator enables a server in Tools, the server is automatically available in CoCo (Desktop, CLI, and in Snowsight), Cortex Agents (including Snowflake CoWork), and Cortex Automations. You see only the servers and tools that you’re entitled to access. You don’t need to copy a server URL or add a configuration file entry for these surfaces, but you must authorize your own connection when the server requires user authentication.

Before you begin, confirm that your administrator has enabled the server, completed any provider-specific setup, and given your role access to the server. You also need an account with access to the third-party service when it requires user authorization. See [Available MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers).

## Authorization applies to every surface

When a server requires user authorization, you authorize it once with your own account in the third-party service. That authorization applies in every surface where you use the server, including non-Snowflake MCP clients that connect through Tools. For example, if you add a server in CoCo Desktop, you can use the same authorization when you use the server in Snowflake CoWork or in Claude.

## CoCo Desktop and CLI

Automatic discovery makes an enabled server available in your client. It doesn’t authorize access to your third-party account or complete a provider’s consent flow on your behalf.

### CoCo Desktop

1. Open **Agent Settings** > **MCP** and find the server under **Snowflake Managed**.
2. Connect to the server you want to use. If prompted, complete the authorization flow with your own account in the third-party service.
3. Check the server’s connection status and available tools in the MCP panel.
4. Ask CoCo to perform a task with that service, such as finding an issue or searching a document.

For client controls and troubleshooting, see [MCP support in CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop/mcp-support). Its manual server configuration instructions are for servers you add yourself, not a prerequisite for automatically discovered Tools servers.

### CoCo CLI

1. In a CoCo session, enter `/mcp` and find the server in the **Managed** list.
2. Connect to the enabled server you want to use. If prompted, complete the authorization flow with your own account in the third-party service.
3. Return to the session and ask CoCo to perform a task with that service.

For MCP commands, connection management, and troubleshooting, see [MCP support in CoCo CLI](/user-guide/cortex-code/cortex-code-mcp). You don’t need to run `cortex mcp add` for a server that Tools has already made available to the client.

## CoCo in Snowsight

[Preview Feature](/release-notes/preview-features) — Open

Using servers from Tools in CoCo in Snowsight is in public preview.

Servers that your administrator enabled in Tools, and that you’re entitled to access, are available to CoCo in Snowsight. If a server requires user authorization, authorize it with your own account in the third-party service. Then ask CoCo to perform a task with that service.

For more information about CoCo in Snowsight, see [CoCo in Snowsight](/user-guide/cortex-code/cortex-code-snowsight).

## Cortex Agents (including Snowflake CoWork)

[Preview Feature](/release-notes/preview-features) — Open

Using servers from Tools in Cortex Agents, including Snowflake CoWork, is in public preview.

MCP servers from Tools can be added to any agent or profile from the **Configuration** section. In Agent Studio, open the agent or profile and add the managed MCP server in **Configuration**, in the same way that you add any other MCP server. For more information about configuring agents and adding MCP servers, see [Create and manage agents](/user-guide/snowflake-cortex/cortex-agents-manage) and [MCP Connectors](/user-guide/snowflake-cortex/cortex-agents-mcp-connectors). For information about building agents and profiles in Snowflake CoWork, see [Build agents](/user-guide/snowflake-cortex/snowflake-cowork/build-agents).

Users of the agent authorize the server with their own account in the third-party service. Authorization that you provided in another surface, such as CoCo Desktop, applies here too.

## Cortex Automations

You can attach a server that is enabled in Tools to an automation in the same way that you attach any other MCP server. For how to attach MCP servers to an automation, see [Create an automation in Snowsight](/user-guide/cortex-code/cortex-code-automations#label-cortex-code-automations-create-snowsight) and [Create an automation with CoCo CLI](/user-guide/cortex-code/cortex-code-automations#label-cortex-code-automations-create-cli).

## Other MCP clients

For any other MCP-compatible client, including Claude Desktop, Claude Code, Cursor, and VS Code, add the server using its connection URL.

### Copy the connection URL

1. Sign in to Snowsight.
2. Select **AI Gateway** > **MCP & Tools**. Tools opens in a new tab.
3. Select **MCP Connections**.
4. Find the server you want to connect to and review its client instructions.
5. Copy the connection URL shown for that server.

### Add the URL to your client

Add the URL you copied using your client’s own process for adding a remote MCP server. Most clients accept either a configuration file entry or a command. For example, a configuration file entry usually takes this shape, where `<connection-url>` is the URL you copied:

Copy code

```
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "<connection-url>"
    }
  }
}
```

For the exact file location, field names, and any client-specific requirements, see your client’s documentation.

If the server uses per-user OAuth, complete the authorization prompt with your own account in the third-party service.

## If a server doesn’t appear

If a server you expect isn’t available in your client, check the following:

- Your administrator has enabled the server for your organization. See [Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections).
- Your account role has access to the server. If your administrator restricts access to specific users or tools, your user must be included. Ask your administrator to check these requirements.
- You’re using the Snowflake account where the administrator enabled the server.
- You completed any required authorization prompt with an account that can access the third-party service. Discovery alone doesn’t complete authorization.
- The tools you expect are available to you. Your administrator can limit which tools a server exposes, and to whom. See [Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections#label-gateway-tools-access-control).
