# December 8, 2026: Long-running agent tool calls in the Snowflake-managed MCP server are automatically backgrounded

In the Snowflake-managed MCP server, a `CORTEX_AGENT_RUN` or `CODING_AGENT` tool call without `background` is automatically backgrounded if the run takes too long (around 45 seconds). The call returns a handle and the run continues in the background, just like it does with `background` set to `true`. Clients can poll the handle with `ASYNC_AGENT_RUN_STATUS` and read the answer with `AGENT_RUN_RESULT`.

This keeps agent calls within the tool-call timeouts that many MCP clients set.

Clients can still set `background` to `true` to make the tool call return immediately with a handle.

For more information, see [Automatic backgrounding of long calls](/user-guide/snowflake-cortex/cortex-agents-mcp#label-cortex-mcp-agent-wait).
