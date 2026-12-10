# Dec 8, 2026: Tools for Cortex AI Gateway (*General availability*)

Tools for Cortex AI Gateway is now generally available. The integrations with CoCo in Snowsight and Cortex Agents, including Snowflake CoWork, are in [public preview](/release-notes/preview-features). Tools connects AI clients
to the business tools your organization already uses through the Model Context
Protocol (MCP), and lets administrators control which servers and tools users can
reach. Tools is available in all Snowflake commercial regions on Amazon Web
Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP), except government regions, Azure
Southeast Asia (Singapore), and GCP Middle East Central2 (Dammam). For more
information, see [Tools](/user-guide/snowflake-cortex/cortex-ai-gateway/tools).

This release also includes the following updates:

- **Use enabled servers in more places.** When an administrator enables a server
  in Tools, the server is automatically available in CoCo in Snowsight, Cortex
  Agents (including Snowflake CoWork), and Cortex Automations, in addition to
  CoCo Desktop and CoCo CLI. A user’s authorization for a server applies in every
  surface, including non-Snowflake MCP clients that connect through Tools. Cortex Automations is generally available. CoCo in Snowsight and
  Cortex Agents are in [public preview](/release-notes/preview-features). For
  details, see
  [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client).
- **Granular access control.** Restrict access to a server, and to individual
  tools on a server, to specific Snowflake roles or users. Users see only the
  servers and tools that they’re entitled to access. You can apply a policy to
  many tools at once based on tool annotations, such as read-only or destructive,
  and choose whether new tools that a provider adds are enabled automatically.
  Granular access control requires the Advanced Governance add-on, which incurs
  additional charges. For details, see
  [Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections).
- **Delegated administration.** Administering Tools no longer requires the
  `ACCOUNTADMIN` role. Grant the `SNOWFLAKE$OPS.MCP$ADMIN` database role to an
  account role to delegate administration of Tools. For details, see
  [Delegating administration of Tools](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-delegated-administration).
