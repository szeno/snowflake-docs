# Available MCP servers

Note

Tools is available to accounts in all Snowflake commercial regions on Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). It isn’t available in government regions, Azure Southeast Asia (Singapore), or GCP Middle East Central2 (Dammam). For the full list of regions, see [Supported cloud regions](/user-guide/intro-regions).

Tools provides the following MCP servers. Select a server in the table for its connection details and any setup it requires.

To add a server that isn’t listed here, see [Adding a custom MCP server](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-custom-apps).

## Connecting to a server

Before you can connect to any of these servers, an administrator must enable it for your organization. See [Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections).

MCP servers that a user can access are automatically available in CoCo (Desktop, CLI, and in Snowsight), Cortex Agents (including Snowflake CoWork), and Cortex Automations. Users must still authorize the servers before they can be used by any agent.

For any other MCP client, select **AI Gateway** > **MCP & Tools** in Snowsight. In the new tab, select **MCP Connections** to find the server’s connection URL and client instructions. See [Adding an MCP server to your AI client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/user-configure-client).

## All servers

The below section provides information on MCP servers available via Cortex AI Gateway. Certain **Private Preview** must be enabled for your account - please reach out to your account representative or support if interested.

In some cases, **additional administrator setup** links to instructions to set up permissions, OAuth clients, credentials, or instance-specific configuration for an MCP server. All servers also require enablement and access grants.

All serversPrivate Preview

| Server | Status | Authentication | Additional administrator setup |
| --- | --- | --- | --- |
| [Adobe CX Enterprise Coworker](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers#label-gateway-tools-server-adobe-cx-coworker) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Amplitude](#label-gateway-tools-server-amplitude) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Anomalo](#label-gateway-tools-server-anomalo) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Apiiro](#label-gateway-tools-server-apiiro) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Apollo](#label-gateway-tools-server-apollo) | Private Preview | OAuth | [GraphQL deployment and authorization](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-apollo) |
| [Asana](#label-gateway-tools-server-asana) | Generally available | OAuth | [Workspace access; custom OAuth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-asana) |
| [Ashby](#label-gateway-tools-server-ashby) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Ataccama](#label-gateway-tools-server-ataccama) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Atlan](#label-gateway-tools-server-atlan) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Atlan trident](#label-gateway-tools-server-atlan-trident) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Atlassian](#label-gateway-tools-server-atlassian) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Attentive](#label-gateway-tools-server-attentive) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Avalara Dev Documentation](#label-gateway-tools-server-avalara-dev-documentation) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Avalara Tax Content](#label-gateway-tools-server-avalara-tax-content) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [AvaTax](#label-gateway-tools-server-avatax) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Azure DevOps](#label-gateway-tools-server-azure-devops) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Bigdata.com](#label-gateway-tools-server-bigdata) | Generally available | OAuth | [Create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigdata) |
| [BigQuery](#label-gateway-tools-server-bigquery) | Generally available | OAuth | [API and MCP enablement; IAM roles; OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigquery) |
| [Box](#label-gateway-tools-server-box) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Braze](#label-gateway-tools-server-braze) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Buildkite](#label-gateway-tools-server-buildkite) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Canva](#label-gateway-tools-server-canva) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Checkmarx](#label-gateway-tools-server-checkmarx) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [ClickUp](#label-gateway-tools-server-clickup) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Cloudflare Audit Logs](#label-gateway-tools-server-cloudflare-audit-logs) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Cloudflare Workers Observability](#label-gateway-tools-server-cloudflare-workers-observability) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [CloudZero](#label-gateway-tools-server-cloudzero) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Collibra](#label-gateway-tools-server-collibra) | Generally available | OAuth | [Instance values; register a user application](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-collibra) |
| [Context7](#label-gateway-tools-server-context7) | Generally available | None | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |
| [Context7 (Authenticated)](#label-gateway-tools-server-context7-oauth) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Cotality](#label-gateway-tools-server-cotality) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [D&B Bulk Match](#label-gateway-tools-server-dnb-bulk-match) | Generally available | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Commercial Graph](#label-gateway-tools-server-dnb-commercial-graph) | Generally available | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Digital Audiences](#label-gateway-tools-server-dnb-digital-audiences) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Finance Analytics](#label-gateway-tools-server-dnb-finance-analytics) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Hoovers](#label-gateway-tools-server-dnb-hoovers) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Risk Analytics](#label-gateway-tools-server-dnb-risk-analytics) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Datadog](#label-gateway-tools-server-datadog) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Datasite](#label-gateway-tools-server-datasite) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [dbt Labs](#label-gateway-tools-server-dbt-labs) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Dovetail](#label-gateway-tools-server-dovetail) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Draw.io](#label-gateway-tools-server-drawio) | Generally available | None | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |
| [FactSet: AI-Ready Data](#label-gateway-tools-server-factset-ai-ready-data) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Fireflies.ai](#label-gateway-tools-server-fireflies) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [GitHub](#label-gateway-tools-server-github) | Generally available | OAuth | [Repository access; custom OAuth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-github) |
| [GitLab](#label-gateway-tools-server-gitlab) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Glean](#label-gateway-tools-server-glean) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Gmail](#label-gateway-tools-server-google-gmail) | Generally available | OAuth | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Gmail (Cortex)](#label-gateway-tools-server-n-google-gmail) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Gong](#label-gateway-tools-server-gong) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Google Calendar](#label-gateway-tools-server-google-calendar) | Generally available | OAuth | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Calendar (Cortex)](#label-gateway-tools-server-n-google-calendar) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Chat](#label-gateway-tools-server-google-chat) | Generally available | OAuth | [Google API, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Docs (Cortex)](#label-gateway-tools-server-n-google-docs) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Drive](#label-gateway-tools-server-google-drive) | Generally available | OAuth | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Drive (Cortex)](#label-gateway-tools-server-n-google-drive) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Forms (Cortex)](#label-gateway-tools-server-n-google-forms) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google People](#label-gateway-tools-server-google-people) | Generally available | OAuth | [Google API, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Sheets (Cortex)](#label-gateway-tools-server-n-google-sheets) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Slides (Cortex)](#label-gateway-tools-server-n-google-slides) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Google Tasks (Cortex)](#label-gateway-tools-server-n-google-tasks) | Generally available | OAuth | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |
| [Granola](#label-gateway-tools-server-granola) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Hightouch](#label-gateway-tools-server-hightouch) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Honeycomb](#label-gateway-tools-server-honeycomb) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [incident.io](#label-gateway-tools-server-incidentio) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Informatica Catalog Discovery](#label-gateway-tools-server-informatica-catalog-discovery) | Private Preview | OAuth | [Create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-informatica) |
| [Intercom](#label-gateway-tools-server-intercom) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [InVideo](#label-gateway-tools-server-invideo) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [IPinfo](#label-gateway-tools-server-ipinfo) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Iterable (EU)](#label-gateway-tools-server-iterable-eu) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Iterable (US)](#label-gateway-tools-server-iterable-us) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Jedify](#label-gateway-tools-server-jedify) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Kensho](#label-gateway-tools-server-kensho) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Klaviyo](#label-gateway-tools-server-klaviyo) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [LaunchDarkly](#label-gateway-tools-server-launchdarkly) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Liftr Insights](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers#label-gateway-tools-server-liftr-insights) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Linear](#label-gateway-tools-server-linear) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Linx](#label-gateway-tools-server-linx) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Lucid](#label-gateway-tools-server-lucid) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Meta Ads](#label-gateway-tools-server-meta-ads) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Microsoft Power BI](#label-gateway-tools-server-power-bi) | Private Preview | OAuth | [Tenant setting; register an Entra app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-power-bi) |
| [Microsoft Work IQ](#label-gateway-tools-server-microsoft-work-iq) | Generally available | OAuth | [Register an Entra app and grant consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-work-iq) |
| [Miro](#label-gateway-tools-server-miro) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Mixpanel](#label-gateway-tools-server-mixpanel) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Monday.com](#label-gateway-tools-server-monday) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Monte Carlo](#label-gateway-tools-server-monte-carlo) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Moody’s Credit](#label-gateway-tools-server-moodys-credit) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Morningstar](#label-gateway-tools-server-morningstar) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Navan](#label-gateway-tools-server-navan) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Neon](#label-gateway-tools-server-neon) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [NetSuite](#label-gateway-tools-server-netsuite) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Nexla](#label-gateway-tools-server-nexla) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Nimble](#label-gateway-tools-server-nimble) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Notion](#label-gateway-tools-server-notion) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Observe](#label-gateway-tools-server-observe) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Okta (Cortex)](#label-gateway-tools-server-n-okta) | Generally available | OAuth | [Organization domain; app integration and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-okta) |
| [Omni](#label-gateway-tools-server-omni) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Outreach](#label-gateway-tools-server-outreach) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [PagerDuty](#label-gateway-tools-server-pagerduty) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Pantomath](#label-gateway-tools-server-pantomath) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [PayPal](#label-gateway-tools-server-paypal) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Plaid](#label-gateway-tools-server-plaid) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Prisma](#label-gateway-tools-server-prisma) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Qlik](#label-gateway-tools-server-qlik) | Generally available | OAuth | [Tenant host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qlik) |
| [Qualtrics](#label-gateway-tools-server-qualtrics) | Private Preview | OAuth | [Brand host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qualtrics) |
| [S&P Global Energy: AI Ready Data](#label-gateway-tools-server-sp-global-energy-ai-ready-data) | Generally available | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-sp-global-energy) |
| [Salesforce](#label-gateway-tools-server-salesforce) | Generally available | OAuth | [External Client App and MCP scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-salesforce) |
| [Seek Insight Cloud](#label-gateway-tools-server-seek-insight-cloud) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Semgrep](#label-gateway-tools-server-semgrep) | Generally available | None | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |
| [Sentry](#label-gateway-tools-server-sentry) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [ServiceNow](#label-gateway-tools-server-servicenow) | Private Preview | OAuth | [Instance values; register an inbound OAuth integration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-servicenow) |
| [Sigma](#label-gateway-tools-server-sigma) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Slack](#label-gateway-tools-server-slack) | Generally available | OAuth | [MCP-enabled application and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-slack) |
| [Smartsheet](#label-gateway-tools-server-smartsheet) | Generally available | OAuth | [Register a Developer Tools app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-smartsheet) |
| [Snowflake](#label-gateway-tools-server-snowflake) | Generally available | OAuth | [MCP server object, privileges, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-snowflake-server) |
| [Sourcebot](#label-gateway-tools-server-sourcebot) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Spinach](#label-gateway-tools-server-spinach) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Splunk](#label-gateway-tools-server-splunk) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Square](#label-gateway-tools-server-square) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Statsig](#label-gateway-tools-server-statsig) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Stripe](#label-gateway-tools-server-stripe) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Supernova.io](#label-gateway-tools-server-supernova) | Generally available | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [TikTok for Business](#label-gateway-tools-server-tiktok-business) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Torii](#label-gateway-tools-server-torii) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Upwind](#label-gateway-tools-server-upwind) | Generally available | Client credentials | [API credentials, organization, and region](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-upwind) |
| [Webflow](#label-gateway-tools-server-webflow) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Wispr Flow](#label-gateway-tools-server-wispr-flow) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Wiz](#label-gateway-tools-server-wiz) | Generally available | Client credentials | [Service account, scopes, and API endpoint](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wiz) |
| [Workato](#label-gateway-tools-server-workato) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Workday](#label-gateway-tools-server-workday) | Generally available | OAuth | [Instance values; register an external agent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-workday) |
| [Wrike](#label-gateway-tools-server-wrike) | Generally available | OAuth | [Custom OAuth client if needed; user consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wrike) |
| [Zapier](#label-gateway-tools-server-zapier) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Zip](#label-gateway-tools-server-zip) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Zoom](#label-gateway-tools-server-zoom) | Generally available | OAuth | [General App and matching scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-zoom) |
| [ZoomInfo](#label-gateway-tools-server-zoominfo) | Generally available | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

| Server | Status | Authentication | Additional administrator setup |
| --- | --- | --- | --- |
| [Apollo](#label-gateway-tools-server-apollo) | Private Preview | OAuth | [GraphQL deployment and authorization](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-apollo) |
| [Ashby](#label-gateway-tools-server-ashby) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Atlan trident](#label-gateway-tools-server-atlan-trident) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Azure DevOps](#label-gateway-tools-server-azure-devops) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Checkmarx](#label-gateway-tools-server-checkmarx) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [D&B Digital Audiences](#label-gateway-tools-server-dnb-digital-audiences) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Finance Analytics](#label-gateway-tools-server-dnb-finance-analytics) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [D&B Hoovers](#label-gateway-tools-server-dnb-hoovers) | Private Preview | OAuth | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |
| [Gong](#label-gateway-tools-server-gong) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Informatica Catalog Discovery](#label-gateway-tools-server-informatica-catalog-discovery) | Private Preview | OAuth | [Create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-informatica) |
| [InVideo](#label-gateway-tools-server-invideo) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Klaviyo](#label-gateway-tools-server-klaviyo) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Liftr Insights](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/available-servers#label-gateway-tools-server-liftr-insights) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Microsoft Power BI](#label-gateway-tools-server-power-bi) | Private Preview | OAuth | [Tenant setting; register an Entra app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-power-bi) |
| [Monday.com](#label-gateway-tools-server-monday) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [NetSuite](#label-gateway-tools-server-netsuite) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Nimble](#label-gateway-tools-server-nimble) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Outreach](#label-gateway-tools-server-outreach) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Qualtrics](#label-gateway-tools-server-qualtrics) | Private Preview | OAuth | [Brand host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qualtrics) |
| [ServiceNow](#label-gateway-tools-server-servicenow) | Private Preview | OAuth | [Instance values; register an inbound OAuth integration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-servicenow) |
| [Sourcebot](#label-gateway-tools-server-sourcebot) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Splunk](#label-gateway-tools-server-splunk) | Private Preview | OAuth | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |
| [Square](#label-gateway-tools-server-square) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Workato](#label-gateway-tools-server-workato) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Zapier](#label-gateway-tools-server-zapier) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |
| [Zip](#label-gateway-tools-server-zip) | Private Preview | OAuth | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

## Adobe CX Enterprise Coworker

Access Adobe CX Enterprise tools (Real-Time CDP, Journey Optimizer, Customer Journey Analytics, Target, AEM, Workfront, and Marketo Engage) through a single governed MCP endpoint, scoped to your organization’s entitlements.

| Property | Value |
| --- | --- |
| Server identifier | `adobe_cx_coworker` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Adobe CX Enterprise Coworker resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Amplitude

Query and create Amplitude analytics content — charts, dashboards, experiments, cohorts, and more — using natural language via the Model Context Protocol.

| Property | Value |
| --- | --- |
| Server identifier | `amplitude` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Amplitude resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Anomalo

Anomalo gives agents current and historical data-quality findings and data issue context, so they can make better decisions when querying data and answering questions.

| Property | Value |
| --- | --- |
| Server identifier | `anomalo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Anomalo resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Apiiro

Apiiro Guardian Agent — Application Security Posture Management (ASPM) for AI coding assistants. Write secure code, query security risks, trigger diff scans, and manage findings.

| Property | Value |
| --- | --- |
| Server identifier | `apiiro` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Apiiro resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Apollo

Note

This server is in Private Preview. Its available tools and behavior might change.

Apollo GraphQL MCP Server makes GraphQL API operations available as tools for AI clients. The available operations depend on the schema and tools configured for your graph.

| Property | Value |
| --- | --- |
| Server identifier | `apollo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [GraphQL deployment and authorization](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-apollo) |

Expand

Show lessSee more

### Setup and authorization

Review the [Apollo GraphQL setup guidance](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-apollo) with the administrator of your graph before connecting. Don’t use Apollo.io sales-platform registration instructions for this server.

For more information, see [Apollo GraphQL deployment and authorization](https://www.apollographql.com/docs/apollo-mcp-server). For connection steps specific to Tools, use the workflow above.

## Asana

Work with Asana tasks, projects, workspaces, and comments from your AI client. Use it to find work, update tasks, and review project context.

| Property | Value |
| --- | --- |
| Server identifier | `asana` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Workspace access; custom OAuth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-asana) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Asana resources you want the AI client to use. Review [workspace access; custom oauth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-asana) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Asana MCP setup](https://developers.asana.com/docs/integrating-with-asanas-mcp-server). For connection steps specific to Tools, use the workflow above.

## Ashby

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Ashby MCP server. Query your recruiting pipeline, prepare for interviews, and take actions in Ashby — all via OAuth, no API key required.

| Property | Value |
| --- | --- |
| Server identifier | `ashby` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Ashby resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Ataccama

Read-only access to Ataccama ONE governance metadata and data quality signals: catalog items, business terms, ownership, lineage, data quality rules, and Data Trust Index scores.

| Property | Value |
| --- | --- |
| Server identifier | `ataccama` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `ataccamaEnvironment` | Your Ataccama ONE environment name, the part before `.ataccama.one` (for example, `mycompany` for `mycompany.ataccama.one`) |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Ataccama resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Atlan

Official Atlan MCP server. Search, explore, govern, and manage data assets through the Atlan context layer.

| Property | Value |
| --- | --- |
| Server identifier | `atlan` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Atlan resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Atlan trident

Note

This server is in Private Preview. Its available tools and behavior might change.

Connect analytics agents to governed metrics, saved queries, and business ontology in Atlan. OAuth access follows your organization and permissions.

| Property | Value |
| --- | --- |
| Server identifier | `atlan-trident` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Atlan trident resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Atlassian

Connect Jira issues and Confluence documentation to your AI client. Search enterprise knowledge, summarize work, and create issues or pages.

| Property | Value |
| --- | --- |
| Server identifier | `atlassian` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Atlassian resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Atlassian connector capabilities](https://docs.natoma.ai/apps/atlassian-remote). For connection steps specific to Tools, use the workflow above.

## Attentive

Connect your Attentive account to AI clients to build, launch, and analyze messaging programs: campaigns, journeys, segments, email design, copy generation, and reporting.

| Property | Value |
| --- | --- |
| Server identifier | `attentive` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Attentive resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Avalara Dev Documentation

Avalara’s official remote MCP server for searching and navigating Avalara’s developer documentation. Read-only — surfaces API reference, guides, and code samples to AI assistants.

| Property | Value |
| --- | --- |
| Server identifier | `avalara-dev-documentation` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Avalara Dev Documentation resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Avalara Tax Content

Avalara’s official remote MCP server for Tax Content — query Avalara’s tax rate, rule, and product taxability content directly from your AI assistant.

| Property | Value |
| --- | --- |
| Server identifier | `avalara-tax-content` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Avalara Tax Content resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## AvaTax

Avalara’s official remote MCP server for AvaTax — query tax calculation, transactions, and reporting data across your Avalara account.

| Property | Value |
| --- | --- |
| Server identifier | `avatax` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the AvaTax resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Azure DevOps

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Azure DevOps remote MCP server hosted by Microsoft. Access work items, pull requests, pipelines, repos, wikis, and test plans via Microsoft Entra OAuth — no local installation required.

| Property | Value |
| --- | --- |
| Server identifier | `azure-devops` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `adoOrg` | Azure DevOps organization name (for example, “contoso” for dev.azure.com/contoso) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Azure DevOps resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Bigdata.com

Bigdata.com remote MCP server by RavenPack. Search financial news, filings, and transcripts for market intelligence and company research.

| Property | Value |
| --- | --- |
| Server identifier | `bigdata` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigdata) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Bigdata.com resources you want the AI client to use. Before enabling the server, [register an OAuth client with Bigdata.com](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigdata). Bigdata.com doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## BigQuery

Explore BigQuery datasets and table schemas and run SQL queries through Google’s hosted MCP server. Access to the underlying data depends on Google Cloud IAM permissions.

| Property | Value |
| --- | --- |
| Server identifier | `bigquery` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [API and MCP enablement; IAM roles; OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigquery) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the BigQuery resources you want the AI client to use. Review [api and mcp enablement; iam roles; oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-bigquery) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Box

Access files, folders, and collaboration features in Box from your AI client. Use it to work with content in the Box account you authorize.

| Property | Value |
| --- | --- |
| Server identifier | `box` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Box resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Box connector capabilities](https://docs.natoma.ai/apps/box). For connection steps specific to Tools, use the workflow above.

## Braze

Official Braze remote MCP server. Manage customer engagement campaigns, segments, users, and analytics.

| Property | Value |
| --- | --- |
| Server identifier | `braze` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Braze resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Buildkite

Buildkite MCP Server - Connect to your CI/CD pipelines, builds, and jobs

| Property | Value |
| --- | --- |
| Server identifier | `buildkite` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Buildkite resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Canva

Official Canva remote MCP server. Search designs, create and export content, manage brand templates, upload assets, and collaborate with comments.

| Property | Value |
| --- | --- |
| Server identifier | `canva` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Canva resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Checkmarx

Note

This server is in Private Preview. Its available tools and behavior might change.

Access Checkmarx One SAST, SCA, IaC, and API security findings through the official Checkmarx MCP server.

| Property | Value |
| --- | --- |
| Server identifier | `checkmarx` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `checkmarxBaseUrl` | Checkmarx One base URL host (for example, `ast.checkmarx.net` or `eu.ast.checkmarx.net`) |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Checkmarx resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## ClickUp

ClickUp MCP Server for task management and project collaboration

| Property | Value |
| --- | --- |
| Server identifier | `clickup` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the ClickUp resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Cloudflare Audit Logs

Access Cloudflare account audit logs from your AI client to investigate recorded account activity.

| Property | Value |
| --- | --- |
| Server identifier | `cloudflare-audit-logs` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Cloudflare Audit Logs resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Cloudflare Workers Observability

Access observability information for Cloudflare Workers from your AI client to investigate your applications.

| Property | Value |
| --- | --- |
| Server identifier | `cloudflare-workers-observability` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Cloudflare Workers Observability resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## CloudZero

Query cloud cost data, get optimization recommendations, and access telemetry metrics from CloudZero using the Model Context Protocol.

| Property | Value |
| --- | --- |
| Server identifier | `cloudzero` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the CloudZero resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Collibra

Official Collibra remote MCP server. Query the data intelligence platform for catalog assets, governance policies, and lineage against your Collibra tenant.

| Property | Value |
| --- | --- |
| Server identifier | `collibra` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; register a user application](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-collibra) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `collibraHost` | Collibra tenant host (for example, `mycompany.collibra.com`), without `https://` or a path | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Collibra resources you want the AI client to use. Before enabling the server, [register an OAuth client with Collibra](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-collibra). Collibra doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Context7

Retrieve current library documentation and code examples for coding tasks. This server doesn’t require a user sign-in.

| Property | Value |
| --- | --- |
| Server identifier | `context7` |
| Authentication | None |
| Additional administrator setup | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |

Expand

Show lessSee more

### Setup and authorization

No provider credentials are required. An administrator must still enable this server and grant access before users can discover it in CoCo.

## Context7 (Authenticated)

Retrieve current library documentation and code examples through an authenticated Context7 connection.

| Property | Value |
| --- | --- |
| Server identifier | `context7-oauth` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Context7 (Authenticated) resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Cotality

Cotality’s official remote MCP server (formerly CoreLogic). Property data, market and trend analytics, and climate risk intelligence, scoped to the tools your license includes.

| Property | Value |
| --- | --- |
| Server identifier | `cotality` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Cotality resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Bulk Match

Match and enrich large volumes of business records against the Dun & Bradstreet Commercial Graph, submitting batch jobs of 500K+ records and retrieving the enriched results.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-bulk-match` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Bulk Match resources you want the AI client to use. Review [request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Commercial Graph

Access the Dun & Bradstreet Commercial Graph to search, match, and enrich company records with D&B Data Blocks, including firmographics, corporate linkage, and risk and financial insights.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-commercial-graph` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Commercial Graph resources you want the AI client to use. Review [request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Digital Audiences

Note

This server is in Private Preview. Its available tools and behavior might change.

Discover and explore over 80,000 business and consumer audience segments from Dun & Bradstreet and its data partners to plan targeted campaigns.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-digital-audiences` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Digital Audiences resources you want the AI client to use. Review [request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Finance Analytics

Note

This server is in Private Preview. Its available tools and behavior might change.

Power AI-driven credit decisioning, portfolio monitoring, and risk management with Dun & Bradstreet data and analytics.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-finance-analytics` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Finance Analytics resources you want the AI client to use. Review [request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Hoovers

Note

This server is in Private Preview. Its available tools and behavior might change.

Access D&B business intelligence, contacts, and buying signals to uncover opportunities and identify the next best action.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-hoovers` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Hoovers resources you want the AI client to use. Review [request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-dnb) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## D&B Risk Analytics

Run risk workflows such as KYC/KYB, screening, entity resolution, and beneficial ownership tracing using the Dun & Bradstreet Commercial Graph.

| Property | Value |
| --- | --- |
| Server identifier | `dnb-risk-analytics` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the D&B Risk Analytics resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Datadog

Official Datadog remote MCP server. Query and retrieve observability insights — logs, metrics, traces, monitors, dashboards, incidents, and more — directly from AI-powered clients via OAuth.

| Property | Value |
| --- | --- |
| Server identifier | `datadog` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `host` | Datadog MCP host: must start with “mcp.” (for example, mcp.us3.datadoghq.com if you sign in at us3.datadoghq.com) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Datadog resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Datasite

Work with Datasite virtual data rooms to manage projects, filerooms, folders, and files, search documents, track Q&A, and manage roles and user access.

| Property | Value |
| --- | --- |
| Server identifier | `datasite` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Datasite resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## dbt Labs

Query metrics, explore metadata, view lineage, and run semantic-layer queries against your dbt Cloud project via the remote dbt MCP server.

| Property | Value |
| --- | --- |
| Server identifier | `dbt-labs` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `dbtHostUrl` | dbt Cloud host (for example, cloud.getdbt.com, or ACCOUNT\_PREFIX.us1.dbt.com for multi-cell accounts). Find it in Account settings > Access URLs > MCP Endpoint URL. | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the dbt Labs resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Dovetail

Official Dovetail remote MCP server. Search customer research workspaces for projects, docs, notes, highlights, and tags, and create new content.

| Property | Value |
| --- | --- |
| Server identifier | `dovetail` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Dovetail resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Draw.io

Draw.io MCP App Server - create and render diagrams inline in chat. Renders draw.io XML as interactive diagrams with zoom, pan, layers, and an “Open in draw.io” button for editing.

| Property | Value |
| --- | --- |
| Server identifier | `drawio` |
| Authentication | None |
| Additional administrator setup | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |

Expand

Show lessSee more

### Setup and authorization

No provider credentials are required. An administrator must still enable this server and grant access before users can discover it in CoCo.

## FactSet: AI-Ready Data

FactSet AI-Ready Data MCP server. Unified access to FactSet’s financial content, including equity prices, fundamentals, consensus estimates, ownership, events and transcripts, supply chain, M&A, funds and ETFs, and macroeconomics.

| Property | Value |
| --- | --- |
| Server identifier | `factset-ai-ready-data` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the FactSet resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Fireflies.ai

Search meeting recordings, transcripts, and AI-generated notes in Fireflies.ai. Use meeting context to find decisions and follow-up work.

| Property | Value |
| --- | --- |
| Server identifier | `fireflies` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Fireflies.ai resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Fireflies.ai connector capabilities](https://docs.natoma.ai/apps/fireflies). For connection steps specific to Tools, use the workflow above.

## GitHub

Work with GitHub repositories, issues, and pull requests through the remote GitHub MCP server. Use it to retrieve development context and perform repository collaboration tasks.

| Property | Value |
| --- | --- |
| Server identifier | `github` |
| Authentication | OAuth |
| Additional administrator setup | [Repository access; custom OAuth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-github) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the GitHub resources you want the AI client to use. Review [repository access; custom oauth client if needed](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-github) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## GitLab

Connect your AI client to GitLab through its OAuth-enabled MCP server. Review the tools available for your authorized account before using it for development work.

| Property | Value |
| --- | --- |
| Server identifier | `gitlab` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the GitLab resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Glean

Search enterprise knowledge, read documents, search people, and chat with Glean’s AI assistant.

| Property | Value |
| --- | --- |
| Server identifier | `glean` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `gleanInstanceName` | Your Glean instance name: the part before `-be.glean.com` (for example, `snowflake` for `https://snowflake-be.glean.com`). Find it in your MCP server URL in Glean under **Settings** > **MCP**. | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Glean resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Gmail

Official Google-hosted Gmail MCP server for managing drafts, labels, and threads, and searching email.

| Property | Value |
| --- | --- |
| Server identifier | `google-gmail` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Gmail resources you want the AI client to use. Review [google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Gmail (Cortex)

Gmail MCP Server for searching, reading, sending, and managing email messages, threads, and labels

| Property | Value |
| --- | --- |
| Server identifier | `n-google-gmail` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Gmail (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Gong

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Gong remote MCP Server with OAuth. Access call recordings, transcripts, and conversation intelligence directly from your AI assistant.

| Property | Value |
| --- | --- |
| Server identifier | `gong` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Gong resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Calendar

Official Google-hosted Calendar MCP server for listing calendars, managing events, and scheduling.

| Property | Value |
| --- | --- |
| Server identifier | `google-calendar` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Calendar resources you want the AI client to use. Review [google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Calendar (Cortex)

Google Calendar MCP Server for listing calendars, managing events, and finding free time slots

| Property | Value |
| --- | --- |
| Server identifier | `n-google-calendar` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Calendar (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Chat

Official Google-hosted Chat MCP Server for searching conversations and listing messages

| Property | Value |
| --- | --- |
| Server identifier | `google-chat` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Google API, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Chat resources you want the AI client to use. Review [google api, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Docs (Cortex)

Google Docs MCP Server for searching, reading, creating, and editing documents

| Property | Value |
| --- | --- |
| Server identifier | `n-google-docs` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Docs (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Drive

Official Google-hosted Drive MCP server for searching, reading, creating, and managing files and permissions.

| Property | Value |
| --- | --- |
| Server identifier | `google-drive` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Drive resources you want the AI client to use. Review [google API, MCP service, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Drive (Cortex)

Google Drive MCP Server for searching, reading, creating, and managing files and permissions

| Property | Value |
| --- | --- |
| Server identifier | `n-google-drive` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Drive (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Forms (Cortex)

Google Forms MCP Server for creating forms, managing questions, and retrieving responses

| Property | Value |
| --- | --- |
| Server identifier | `n-google-forms` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Forms (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google People

Official Google-hosted People API MCP Server for accessing user profiles, contacts, and directory people

| Property | Value |
| --- | --- |
| Server identifier | `google-people` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Google API, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google People resources you want the AI client to use. Review [google api, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Sheets (Cortex)

Google Sheets MCP Server for reading, writing, and managing spreadsheets

| Property | Value |
| --- | --- |
| Server identifier | `n-google-sheets` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Sheets (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Slides (Cortex)

Google Slides MCP Server for creating and editing presentations

| Property | Value |
| --- | --- |
| Server identifier | `n-google-slides` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Slides (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Google Tasks (Cortex)

Google Tasks MCP Server for reading and managing task lists and tasks

| Property | Value |
| --- | --- |
| Server identifier | `n-google-tasks` |
| Authentication | OAuth |
| Additional administrator setup | [Google APIs, scopes, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Google Tasks (Cortex) resources you want the AI client to use. Review [google apis, scopes, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-google) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Granola

Official Granola remote MCP server. Query a user’s Granola meeting notes, transcripts, and templates from AI clients.

| Property | Value |
| --- | --- |
| Server identifier | `granola` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Granola resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Hightouch

Hightouch MCP server for marketing activation. Discover your customer schema, build audiences, create and analyze journeys, generate emails and SMS, and produce ad creatives in natural language, scoped to your workspace permissions.

| Property | Value |
| --- | --- |
| Server identifier | `hightouch` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Hightouch resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Honeycomb

Honeycomb MCP Server - Query, analyze, and visualize observability data including traces, triggers, and SLOs using natural language.

| Property | Value |
| --- | --- |
| Server identifier | `honeycomb` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Honeycomb resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## incident.io

incident.io MCP Server for comprehensive incident management, alerts, workflows, and more

| Property | Value |
| --- | --- |
| Server identifier | `incidentio` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the incident.io resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Informatica Catalog Discovery

Note

This server is in Private Preview. Its available tools and behavior might change.

Informatica Cloud Data Governance and Catalog MCP server. Search and explore data assets, lineage, and business glossary terms across the enterprise catalog.

| Property | Value |
| --- | --- |
| Server identifier | `informatica-catalog-discovery` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-informatica) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Informatica Catalog Discovery resources you want the AI client to use. Review [create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-informatica) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Intercom

Manage customer conversations, access support tickets, retrieve customer profiles, analyze conversation patterns, and handle customer service workflows through Intercom’s messaging platform.

| Property | Value |
| --- | --- |
| Server identifier | `intercom` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Intercom resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## InVideo

Note

This server is in Private Preview. Its available tools and behavior might change.

Turn text prompts into full-length videos with AI-generated scripts, visuals, voiceovers, and subtitles, ready to publish on YouTube, TikTok, Instagram Reels, and other platforms.

| Property | Value |
| --- | --- |
| Server identifier | `invideo` |
| Authentication | OAuth |
| Transport | Server-sent events (SSE) |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the InVideo resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## IPinfo

IPinfo MCP Server

| Property | Value |
| --- | --- |
| Server identifier | `ipinfo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the IPinfo resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Iterable (EU)

Iterable is a cross-channel customer engagement platform for building and running marketing campaigns, journeys, and experiments. Use this server for Iterable projects hosted in the EU data center.

| Property | Value |
| --- | --- |
| Server identifier | `iterable-eu` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Iterable resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Iterable (US)

Iterable is a cross-channel customer engagement platform for building and running marketing campaigns, journeys, and experiments. Use this server for Iterable projects hosted in the US data center.

| Property | Value |
| --- | --- |
| Server identifier | `iterable-us` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Iterable resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Jedify

Jedify remote MCP server. Query your organization’s Context Graph in plain language, edit and version the semantic layer, and build data apps on semantic functions.

| Property | Value |
| --- | --- |
| Server identifier | `jedify` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Jedify resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Kensho

Kensho LLM-ready API MCP server by S&P Global. Query S&P Capital IQ financials and estimates, transactions, transcripts, key developments, and business relationships in natural language with source citations.

| Property | Value |
| --- | --- |
| Server identifier | `kensho` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Kensho resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Klaviyo

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Klaviyo remote MCP server. Work with a brand’s Klaviyo campaigns, flows, segments, lists, profiles, templates, catalogs, coupons, and performance reporting.

| Property | Value |
| --- | --- |
| Server identifier | `klaviyo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Klaviyo resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## LaunchDarkly

Official LaunchDarkly hosted MCP server for managing feature flags, AgentControl configs, and observability. Uses OAuth — no API key required.

| Property | Value |
| --- | --- |
| Server identifier | `launchdarkly` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the LaunchDarkly resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Liftr Insights

Note

This server is in Private Preview. Its available tools and behavior might change.

Access Liftr Insights data on cloud service providers, semiconductors (CPUs, GPUs, TPUs, and accelerators), and cloud architecture (Arm and x86), including multi-year market share, scorecards, and other market signals.

| Property | Value |
| --- | --- |
| Server identifier | `liftr_insights` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Liftr Insights resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Linear

Create, update, and query Linear issues and projects from your AI client. Use it to retrieve project context and maintain work items.

| Property | Value |
| --- | --- |
| Server identifier | `linear` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Linear resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Linear connector capabilities](https://docs.natoma.ai/apps/linear). For connection steps specific to Tools, use the workflow above.

## Linx

Connect to Linx Security for identity governance context across identities, access, and permissions. Review the server’s available tools for the identity workflows you want to use.

| Property | Value |
| --- | --- |
| Server identifier | `linx` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Linx resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Linx Security connector capabilities](https://docs.natoma.ai/apps/linx). For connection steps specific to Tools, use the workflow above.

## Lucid

Official Lucid remote MCP server. Search Lucidchart diagrams and Lucidspark boards, summarize documents, create shareable links, and generate diagrams from datasets or descriptions.

| Property | Value |
| --- | --- |
| Server identifier | `lucid` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Lucid resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Meta Ads

Meta Ads MCP server for managing Facebook and Instagram advertising campaigns, ad sets, and performance data.

| Property | Value |
| --- | --- |
| Server identifier | `meta-ads` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Meta Ads resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Microsoft Power BI

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Microsoft Power BI remote MCP server. Query semantic models, generate DAX queries, and explore data insights using natural language.

| Property | Value |
| --- | --- |
| Server identifier | `power-bi` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Tenant setting; register an Entra app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-power-bi) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Microsoft Power BI resources you want the AI client to use. Review [tenant setting; register an Entra app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-power-bi) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Microsoft Work IQ

Official Microsoft Work IQ MCP server. Ask questions grounded in your Microsoft 365 work data, including email, meetings, files, and chats.

| Property | Value |
| --- | --- |
| Server identifier | `microsoft-work-iq` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Register an Entra app and grant consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-work-iq) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Microsoft Work IQ resources you want the AI client to use. Before enabling the server, [register a Microsoft Entra app and grant admin consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-work-iq). Microsoft Work IQ doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Miro

Miro’s official remote MCP server. Read and write boards, items, diagrams, docs, images, and tables through the Miro MCP API. Admins must enable MCP Server in Miro org settings before users can connect.

| Property | Value |
| --- | --- |
| Server identifier | `miro` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Miro resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Mixpanel

Mixpanel MCP Server - Analyze product and replay data using conversational AI. Query events, session replays, funnels, and user behavior through natural language.

| Property | Value |
| --- | --- |
| Server identifier | `mixpanel` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Mixpanel resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Monday.com

Note

This server is in Private Preview. Its available tools and behavior might change.

Manage Monday.com boards, items, and workflows from your AI client through the platform MCP server. Authorize with the account whose work you want to access.

| Property | Value |
| --- | --- |
| Server identifier | `monday` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Monday.com resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Monday.com MCP servers](https://developer.monday.com/apps/docs/mcp-servers). For connection steps specific to Tools, use the workflow above.

## Monte Carlo

Official Monte Carlo hosted MCP server for data and AI observability. Check table health, trace field-level lineage, find downstream consumers, retrieve incidents, and create monitors.

| Property | Value |
| --- | --- |
| Server identifier | `monte-carlo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Monte Carlo resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Moody’s Credit

Moody’s GenAI-Ready Data MCP server for credit intelligence. Query credit assessments and company credit data, scoped to your Moody’s entitlements.

| Property | Value |
| --- | --- |
| Server identifier | `moodys-credit` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Moody’s Credit resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Morningstar

Access Morningstar’s investment content in AI apps and agents, including global analyst research, market analysis, and key investment data.

| Property | Value |
| --- | --- |
| Server identifier | `morningstar` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Morningstar resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Navan

Official Navan MCP server. Analyze travel and expense program data, including spend summaries, transaction details, and policy information.

| Property | Value |
| --- | --- |
| Server identifier | `navan` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Navan resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Neon

MCP server for interacting with Neon Management API and databases.

| Property | Value |
| --- | --- |
| Server identifier | `neon` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Neon resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## NetSuite

Note

This server is in Private Preview. Its available tools and behavior might change.

NetSuite MCP server. Create and retrieve records, run SuiteQL queries, execute saved searches, and access reports from your AI client.

| Property | Value |
| --- | --- |
| Server identifier | `netsuite` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `netsuiteAccountId` | Your NetSuite account ID (for example, `1234567`, or `1234567-sb1` for a sandbox), found in **Setup** > **Company** > **Company Information** > **Account ID** |
| `netsuiteSuiteAppId` | Optional. SuiteApp bundle ID to scope tools (for example, `com.netsuite.mcpstandardtools`). Leave empty to return all available tools. |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the NetSuite resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Nexla

Nexla MCP Server

| Property | Value |
| --- | --- |
| Server identifier | `nexla` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Nexla resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Nimble

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Nimble remote MCP server. Search the web, extract pages, map sites, and crawl for live web data to ground AI workflows alongside your warehouse data.

| Property | Value |
| --- | --- |
| Server identifier | `nimble` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Nimble resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Notion

Read, create, and update content in Notion pages, databases, and blocks. Use it to retrieve workspace knowledge and maintain documents.

| Property | Value |
| --- | --- |
| Server identifier | `notion` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Notion resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Notion connector capabilities](https://docs.natoma.ai/apps/notion). For connection steps specific to Tools, use the workflow above.

## Observe

Official Observe remote MCP server. Query metrics, traces, events, and logs for observability and monitoring.

| Property | Value |
| --- | --- |
| Server identifier | `observe` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `host` | Observe tenant host that you sign in at (for example, `123456789.observeinc.com` or `123456789.yourorg.observeinc.com`) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Observe resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Okta (Cortex)

Okta MCP Server — manage users, groups, applications, policies, and system logs via user-consent OAuth

| Property | Value |
| --- | --- |
| Server identifier | `n-okta` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Organization domain; app integration and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-okta) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `oktaDomain` | Okta organization domain (for example, your-org.okta.com, your-org.okta-emea.com, your-org.oktapreview.com) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Okta (Cortex) resources you want the AI client to use. Review [organization domain; app integration and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-okta) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Omni

Official Omni hosted MCP server for analytics. Query your Omni semantic model in natural language, run saved queries, search dashboards and apps, and run multi-step agentic analysis, scoped to your Omni permissions.

| Property | Value |
| --- | --- |
| Server identifier | `omni` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Omni resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Outreach

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Outreach remote MCP server. Manage prospects, accounts, opportunities, sequences, tasks, meetings, and deal intelligence via the Outreach Sales Execution Platform.

| Property | Value |
| --- | --- |
| Server identifier | `outreach` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Outreach resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## PagerDuty

Official PagerDuty remote MCP server. Manage incidents, services, teams, schedules, escalation policies, on-call rotations, and alert grouping for incident response automation.

| Property | Value |
| --- | --- |
| Server identifier | `pagerduty` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the PagerDuty resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Pantomath

Official Pantomath remote MCP server for data observability. Triage incidents, trace lineage upstream and downstream, inspect pipeline and asset health, and review data quality checks against your Pantomath workspace.

| Property | Value |
| --- | --- |
| Server identifier | `pantomath` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `pantomathHost` | Pantomath workspace host (for example, `mycompany.pantomath.app`), without `https://` or a path | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Pantomath resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## PayPal

Interact with PayPal’s payment ecosystem to process transactions, manage subscriptions, handle disputes, access customer payment data, generate financial reports, and monitor payment flows.

| Property | Value |
| --- | --- |
| Server identifier | `paypal` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the PayPal resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Plaid

Access bank account data, transaction history, and financial information through Plaid’s secure API. Verify account ownership, categorize spending, analyze financial patterns, and enable payment workflows while maintaining bank-level security and compliance.

| Property | Value |
| --- | --- |
| Server identifier | `plaid` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Plaid resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Prisma

Connect your AI client to Prisma’s remote MCP server for database development workflows. Review the tools available to your authorized Prisma account before enabling database operations.

| Property | Value |
| --- | --- |
| Server identifier | `prisma` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Prisma resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Qlik

Expose tools for Qlik Cloud, including Analytics, Data Quality, Automations, and Data Pipelines.

| Property | Value |
| --- | --- |
| Server identifier | `qlik` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Tenant host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qlik) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `qlikTenantHost` | Your Qlik Cloud tenant hostname (for example, `mytenant.us.qlikcloud.com`), without `https://` or a path |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Qlik resources you want the AI client to use. Review [tenant host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qlik) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Qualtrics

Note

This server is in Private Preview. Its available tools and behavior might change.

Official Qualtrics MCP server. Manage surveys, directories and contacts, mailing lists, samples, libraries, and imported data projects, and read distributions in your Qualtrics brand.

| Property | Value |
| --- | --- |
| Server identifier | `qualtrics` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Brand host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qualtrics) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `host` | Your Qualtrics brand host, `<brand ID>.<datacenter ID>.qualtrics.com`, using the IDs in **Account Settings** > **User** (for example, `acme.yul1.qualtrics.com`) |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Qualtrics resources you want the AI client to use. Review [brand host; create an OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-qualtrics) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## S&P Global Energy: AI Ready Data

Official S&P Global Energy AI Ready Data (AIRD) remote MCP server. Semantically search energy and commodities market reports, news, commentaries, and fundamental analyses to ground agents and RAG workflows.

| Property | Value |
| --- | --- |
| Server identifier | `sp-global-energy-ai-ready-data` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Request OAuth client credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-sp-global-energy) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the S&P Global Energy: AI Ready Data resources you want the AI client to use. Before enabling the server, [register an OAuth client with S&P Global Energy: AI Ready Data](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-sp-global-energy). S&P Global Energy: AI Ready Data doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Salesforce

Connect AI clients to Salesforce-hosted MCP tools using OAuth. The tools and records you can access depend on the Salesforce server and the authorizing user’s permissions.

| Property | Value |
| --- | --- |
| Server identifier | `salesforce` |
| Authentication | OAuth |
| Additional administrator setup | [External Client App and MCP scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-salesforce) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Salesforce resources you want the AI client to use. Review [external client app and mcp scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-salesforce) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Seek Insight Cloud

Seek Insight Cloud lets you ask questions across your apps and bring Insight Cloud intelligence into your conversations and agents.

| Property | Value |
| --- | --- |
| Server identifier | `seek-insight-cloud` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Seek Insight Cloud resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Semgrep

Semgrep MCP Server - AI-powered code security scanning and vulnerability detection

| Property | Value |
| --- | --- |
| Server identifier | `semgrep` |
| Authentication | None |
| Additional administrator setup | [No provider credentials](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections) |

Expand

Show lessSee more

### Setup and authorization

No provider credentials are required. An administrator must still enable this server and grant access before users can discover it in CoCo.

## Sentry

Retrieve and analyze issues and errors from your Sentry.io projects. Create and retrieve projects, query issue details, trigger Seer issue fix runs and query their status. Get application debugging context quickly and improve application reliability.

| Property | Value |
| --- | --- |
| Server identifier | `sentry` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Sentry resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## ServiceNow

Note

This server is in Private Preview. Its available tools and behavior might change.

Connect to a ServiceNow MCP Server Console server. Available tools depend on the server configured in your instance. Requires an OAuth authorization-code client registered in ServiceNow; dynamic client registration is not supported.

| Property | Value |
| --- | --- |
| Server identifier | `servicenow` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; register an inbound OAuth integration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-servicenow) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `serviceNowInstanceUrl` | ServiceNow instance hostname (for example, `your-company.service-now.com`) | None |
| `mcpServerName` | Name of the MCP server in ServiceNow MCP Server Console (the last segment of its server URL). Optional. | `sn_mcp_server_default` |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the ServiceNow resources you want the AI client to use. Before enabling the server, [register an OAuth client with ServiceNow](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-servicenow). ServiceNow doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Sigma

Official Sigma Computing MCP server. Search, explore, and query data in your Sigma organization — locate data sources, describe workbooks and data models, and run analysis using natural language.

| Property | Value |
| --- | --- |
| Server identifier | `sigma` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `sigmaMcpUrl` | Your Sigma MCP URL (found in Sigma > Profile > MCP > Sigma MCP). Format: https://<cloud>-api.sigmacomputing.com/mcp | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Sigma resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Slack

Search Slack conversations and work with messages from your AI client. Authorize access to the workspace you intend to use and review the tools before enabling actions that post or modify content.

| Property | Value |
| --- | --- |
| Server identifier | `slack` |
| Authentication | OAuth |
| Additional administrator setup | [MCP-enabled application and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-slack) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Slack resources you want the AI client to use. Review [mcp-enabled application and scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-slack) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Smartsheet

Official Smartsheet remote MCP server. Manage sheets, reports, dashboards, workspaces, folders, discussions, and attachments.

| Property | Value |
| --- | --- |
| Server identifier | `smartsheet` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Register a Developer Tools app](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-smartsheet) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Smartsheet resources you want the AI client to use. Before enabling the server, [register an OAuth client with Smartsheet](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-smartsheet). Smartsheet doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Snowflake

Connect to an MCP server object in your Snowflake account. Expose configured Cortex Search services, Cortex Analyst semantic views, SQL execution, and supported custom tools to AI clients through a Snowflake-hosted endpoint.

| Property | Value |
| --- | --- |
| Server identifier | `snowflake` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [MCP server object, privileges, and OAuth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-snowflake-server) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `host` | Snowflake account URL (for example, myorg-myaccount.snowflakecomputing.com) | None |
| `database` | Snowflake database name (for example, my\_database) | None |
| `schema` | Snowflake schema name (for example, my\_schema) | None |
| `name` | Name of the Snowflake MCP server (for example, my\_mcp\_server) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Snowflake resources you want the AI client to use. Review [mcp server object, privileges, and oauth client](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-snowflake-server) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Sourcebot

Note

This server is in Private Preview. Its available tools and behavior might change.

Search source code, browse repositories, read files, and query commit history across your self-hosted Sourcebot instance.

| Property | Value |
| --- | --- |
| Server identifier | `sourcebot` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `sourcebotBaseUrl` | Sourcebot instance host (for example, `sourcebot.example.com`), without a protocol or path |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Sourcebot resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Spinach

Query insights and transcripts from your recent Spinach meetings via OAuth.

| Property | Value |
| --- | --- |
| Server identifier | `spinach` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Spinach resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Splunk

Note

This server is in Private Preview. Its available tools and behavior might change.

Connect to the Splunk Cloud MCP server for your deployment.

| Property | Value |
| --- | --- |
| Server identifier | `splunk` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description |
| --- | --- |
| `splunkDeployment` | Splunk Cloud deployment prefix (for example, `my-deployment` for `my-deployment.splunkcloud.com`) |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Splunk resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Square

Note

This server is in Private Preview. Its available tools and behavior might change.

Access Square’s commerce platform to view transaction data, manage customer profiles, track inventory, process payments, and analyze sales patterns.

| Property | Value |
| --- | --- |
| Server identifier | `square` |
| Authentication | OAuth |
| Transport | Server-sent events (SSE) |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Square resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Statsig

Statsig MCP Server - Access feature flags (gates), A/B experiments, dynamic configs, metrics, segments, and audit logs. Manage your Statsig project from AI tools like Cursor and Claude.

| Property | Value |
| --- | --- |
| Server identifier | `statsig` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Statsig resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Stripe

Access Stripe payment data, customers, subscriptions, and transaction history from your AI client. Use it for payment operations and reporting workflows.

| Property | Value |
| --- | --- |
| Server identifier | `stripe` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Stripe resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Stripe connector capabilities](https://docs.natoma.ai/apps/stripe). For connection steps specific to Tools, use the workflow above.

## Supernova.io

Supernova MCP server with dynamic dataset endpoint.

| Property | Value |
| --- | --- |
| Server identifier | `supernova` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `designSystemId` | Supernova design system ID, from your `app.supernova.io` URL (for example, `60216`) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Supernova.io resources you want the AI client to use. Review [instance values; provider access requirements](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-setup-values) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## TikTok for Business

Official TikTok for Business remote MCP server. Manage TikTok Ads campaigns, reporting, audiences, catalogs, and creative assets.

| Property | Value |
| --- | --- |
| Server identifier | `tiktok-business` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the TikTok for Business resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Torii

Query SaaS applications, contracts, and spend data in Torii. The server also supports actions such as updating users, creating contracts, and running workflows, subject to your Torii permissions.

| Property | Value |
| --- | --- |
| Server identifier | `torii` |
| Authentication | OAuth |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Torii resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

For more information, see [Torii MCP capabilities and permissions](https://developers.toriihq.com/docs/connect-claude-to-torii). For connection steps specific to Tools, use the workflow above.

## Upwind

Upwind’s official remote MCP server for runtime cloud security — query findings, investigate incidents, and surface asset context across your cloud workloads.

| Property | Value |
| --- | --- |
| Server identifier | `upwind` |
| Authentication | Client credentials |
| Additional administrator setup | [API credentials, organization, and region](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-upwind) |

Expand

Show lessSee more

### Setup and authorization

An administrator supplies scoped service credentials. Follow [Upwind setup](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-upwind); this flow doesn’t use a callback URL or per-user consent.

## Webflow

Interact with Webflow to manage your websites and more.

| Property | Value |
| --- | --- |
| Server identifier | `webflow` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Webflow resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Wispr Flow

Wispr Flow MCP Server

| Property | Value |
| --- | --- |
| Server identifier | `wispr-flow` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Wispr Flow resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Wiz

Wiz cloud security platform MCP Server with comprehensive security, compliance, and cost optimization tools

| Property | Value |
| --- | --- |
| Server identifier | `wiz` |
| Authentication | Client credentials |
| Additional administrator setup | [Service account, scopes, and API endpoint](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wiz) |

Expand

Show lessSee more

### Setup and authorization

An administrator supplies scoped service credentials. Follow [Wiz setup](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wiz); this flow doesn’t use a callback URL or per-user consent.

## Workato

Note

This server is in Private Preview. Its available tools and behavior might change.

Run enterprise automation recipes, manage integrations between business applications, monitor workflow performance, and create data transformations through Workato’s automation platform.

| Property | Value |
| --- | --- |
| Server identifier | `workato` |
| Authentication | OAuth |
| Transport | Server-sent events (SSE) |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Workato resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Workday

Workday Data Cloud Live Data Query MCP server. Explore catalogs, schemas, and tables and run read-only SQL queries against Workday data via OAuth.

| Property | Value |
| --- | --- |
| Server identifier | `workday` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Instance values; register an external agent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-workday) |

Expand

Show lessSee more

An administrator provides the following values before this server can be enabled:

| Value | Description | Default |
| --- | --- | --- |
| `region` | Workday Agent Gateway region of your tenant: `us`, `eu`, `uk`, `ca`, `au`, `sg`, `in`, `jp`, or `sales` | None |
| `tenantAlias` | Your Workday tenant alias (for example, `acme_prod1`) | None |

Expand

Show lessSee more

For the full setup procedure, see [Setting up MCP servers needing additional configuration](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup).

### Setup and authorization

Use an account with access to the Workday resources you want the AI client to use. Before enabling the server, [register an OAuth client with Workday](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-workday). Workday doesn’t support dynamic client registration, so you must enter your own client ID and secret.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Wrike

Create and update tasks and projects, manage folders and spaces, and retrieve work-management context in Wrike. Users authorize access with their own Wrike accounts.

| Property | Value |
| --- | --- |
| Server identifier | `wrike` |
| Authentication | OAuth |
| Additional administrator setup | [Custom OAuth client if needed; user consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wrike) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Wrike resources you want the AI client to use. Review [custom oauth client if needed; user consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-wrike) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Zapier

Note

This server is in Private Preview. Its available tools and behavior might change.

Search knowledge across your apps and take actions in the 8,000 apps connected to Zapier, such as sending emails, updating CRMs, and scheduling meetings.

| Property | Value |
| --- | --- |
| Server identifier | `zapier` |
| Authentication | OAuth |
| Transport | Server-sent events (SSE) |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Zapier resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Zip

Note

This server is in Private Preview. Its available tools and behavior might change.

Access procurement requests, approvals, and vendors in Zip.

| Property | Value |
| --- | --- |
| Server identifier | `zip` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Zip resources you want the AI client to use. Review [provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Zoom

Official Zoom remote MCP server. Search meetings, access recordings and transcripts, manage Zoom Docs, and search across chat and docs.

| Property | Value |
| --- | --- |
| Server identifier | `zoom` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [General App and matching scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-zoom) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the Zoom resources you want the AI client to use. Review [general app and matching scopes](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-oauth-zoom) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## ZoomInfo

Official ZoomInfo remote MCP server. Search 100M+ companies and 300M+ contacts, enrich profiles, and access CRM and conversation history.

| Property | Value |
| --- | --- |
| Server identifier | `zoominfo` |
| Authentication | OAuth |
| Transport | Streamable HTTP |
| Additional administrator setup | [Review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) |

Expand

Show lessSee more

### Setup and authorization

Use an account with access to the ZoomInfo resources you want the AI client to use. Review [review provider access and consent](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-server-oauth-setup#label-gateway-tools-provider-access) before enabling the server.

When connecting, complete the provider’s authorization flow and review the requested permissions. If consent is blocked, ask the provider administrator to check application approval and the authorizing account’s access.

## Next step

[Distributing and controlling access to MCP servers](/user-guide/snowflake-cortex/cortex-ai-gateway/tools/admin-personal-connections)
