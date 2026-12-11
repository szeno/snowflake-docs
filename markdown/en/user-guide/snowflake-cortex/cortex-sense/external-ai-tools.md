# Use Cortex Sense from external AI tools

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use a Cortex Sense object from an external AI tool such as Claude or ChatGPT by connecting that tool to a Cortex Agent through MCP. Snowflake recommends this path for using Sense outside Snowflake.

You’ll first prepare an agent that uses the Cortex Sense object, then expose that agent through a Snowflake-managed MCP server and connect your client. If your team already provides the agent and MCP connection, start with [Verify an answer](#label-cortex-sense-verify-mcp-answer).

## How the connection works

The integration has three parts:

```
Claude, ChatGPT, or another MCP client
                    |
      Snowflake-managed MCP server
                    |
      Cortex Agent using Cortex Sense
```

The external client invokes the Cortex Agent as an MCP tool. The agent then uses its configured Cortex Sense object and other tools to answer. Keep this path in mind when checking access: a successful client connection doesn’t establish permission to use every tool behind it.

![Animated example of Claude and ChatGPT sending questions through a separate Snowflake-managed MCP server to a Cortex Agent, which consults Cortex Sense and returns answers along the same route.](/static/images/user-guide/cortex-sense/agents-mcp.webp)

Illustrative client screens show questions and answers passing through a Cortex Agent connected through the Snowflake-managed MCP server. The sales Cortex Sense object and net revenue retention (NRR) result are examples.

## Prepare the agent

[Add Cortex Sense to a Cortex Agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent) and test a question before connecting an external client. Confirm that the intended user’s role can access the agent, the Cortex Sense object, and the data it queries.

Give the agent a clear name and description so the external client can identify the appropriate business tool.

## Expose the agent through MCP

Follow the [Snowflake-managed MCP server guide](/user-guide/snowflake-cortex/cortex-agents-mcp) to create an MCP server, expose the Cortex Agent as a tool, configure authentication, and grant the required access.

That guide defines the server specification, URL, and supported authentication methods. Access to an MCP server doesn’t automatically grant access to its tools.

In your MCP client, connect to the configured server using its supported connection workflow. Use the external client’s documentation for its setup and plan requirements.

## Verify an answer

Ask the same representative question you tested directly against the agent, such as “What were net sales last quarter?” Check that the external client selected the intended agent, then [verify the answer’s definition, period, and supporting sources](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). Comparing the same question helps you isolate problems introduced by the new connection.

If a connection succeeds but a question fails, distinguish client authentication from access to the server, agent, Cortex Sense object, and data. See [Troubleshoot Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/troubleshoot).

The Cortex Agent used through MCP can’t submit feedback to the Cortex Sense Inbox. Submit feedback through the [`/context-builder` skill](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco#label-cortex-sense-feedback-in-coco) in Snowflake CoCo.

## Understand where results go

The MCP server guide explains that tool results leave Snowflake. Answers, any returned data, generated SQL, and citations go to the client and its model provider under that party’s terms. Choose what the agent can return and grant the calling role appropriate access.

Disconnecting a client doesn’t delete a Cortex Sense object. Use the relevant client or MCP controls to stop that connection; use [Cortex Sense object access controls](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-revoke-access) to stop a role from querying the Cortex Sense object.

## Related guides

- [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership)
- [Troubleshoot Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/troubleshoot)
