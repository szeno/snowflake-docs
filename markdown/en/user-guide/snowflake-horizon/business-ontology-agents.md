# Use Business Ontology with Cortex Agents

[Preview Feature — Open](/release-notes/preview-features)

Business Ontology public preview is rolling out in phases, so it might not be available in your account or region yet.

Business Ontology stores governed definitions of your business terms, metrics, and entities, organized into domains,
together with the relationships between them and the data objects bound to each one. A
[Cortex Agent](/user-guide/snowflake-cortex/cortex-agents) can use that content when it answers questions about your
business data. For example, to answer “What was Net Revenue last quarter?”, the agent finds the approved Net Revenue
node and the Semantic View bound to it, and queries that view. To answer “Why did Net Revenue drop?”, it follows the
node’s relationships to the metrics it’s derived from and measures each one. The same agent also answers questions
about the definitions themselves, such as “How is Net Revenue defined?”

## Overview

Snowflake recommends adding Business Ontology to agents through a [Cortex Sense](/user-guide/snowflake-cortex/cortex-sense)
context. A context that is linked to a domain includes the domain’s approved nodes, their relationships, and their
representations, along with the other sources it reads; see
[How Cortex Sense works](/user-guide/snowflake-cortex/cortex-sense#label-cortex-sense-overview-how-it-works). The agent retrieves
from the context with a `cortex_sense` tool and runs SQL to compute values.

To set it up:

1. [Create an agent with CoCo](#label-business-ontology-agents-coco), or
   [add an existing domain to an agent](#label-business-ontology-agents-retrofit).
2. [Grant access](#label-business-ontology-agents-sense-access).

Both need a Cortex Sense context that’s linked to the domain. If you generated or imported the ontology into a domain
with CoCo, the context is usually already linked. Otherwise, see [Link a domain to a Cortex Sense context](#label-business-ontology-agents-link-domain).

Agents created earlier with a Business Ontology search tool (`snowscope_search`) keep working, but the `context-builder`
skill doesn’t create new ones; see [Use Business Ontology search in a Cortex Agent](/user-guide/snowflake-horizon/business-ontology-search-agents). To add Cortex
Sense to one, see [Add an existing domain to an agent](#label-business-ontology-agents-retrofit). The agent keeps its
search tool.

## Create an agent with CoCo

In CoCo, invoke the `context-builder` skill (`$context-builder` in the CLI, or type `/` and select
**context-builder** in CoCo Desktop) and ask for an agent, for example:

- “Create an agent for the finance context.”
- “Add Cortex Sense to MY\_DB.MY\_SCHEMA.SALES\_AGENT.”

The first request creates a new agent. The second adds a context to an existing agent; see
[Add an existing domain to an agent](#label-business-ontology-agents-retrofit). In the CoCo CLI, you can
also start from the **Activate** tab of the `/sense` page; see
[Check the build](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-check-the-build).

The agent is attached to a context, not to a domain. You don’t choose a domain when you create the agent: the domain
that the context is bound to determines which governed definitions the agent uses. CoCo attaches one context per agent
unless you ask for an agent that spans several. Each context links to one domain, so to use multiple domains, ask for
an agent that spans their contexts; see [Use multiple domains in one agent](#label-business-ontology-agents-multiple-domains).

The workflow does the following:

1. **Checks the setup.** It confirms that Cortex Sense is enabled for your account and finds the context by name. If
   more than one context matches the name, it asks which one to use.
2. **Derives the agent from the context.** It reads the context’s eval questions, a sample of the context’s documents,
   and its scope, and writes the agent’s instructions from them. It doesn’t ask you to describe the domain.
3. **Shows the agent before it creates it.** In one block, it shows what it learned about the context, the complete
   specification, the instructions in full, the grants that a calling role needs, and the Snowflake Intelligence
   object, if any, that it will add the agent to. You can ask for changes. Nothing is created or changed until you
   confirm.
4. **Creates the agent and reads it back.** It checks that the stored specification binds the `cortex_sense` tool to
   the context. It doesn’t replace an agent that has the same name; it offers to add the context to that agent
   instead. It doesn’t run any grants, so only you can use the agent until you ask CoCo to share it.
5. **Tests the agent.** It asks one question that needs a computed value, preferably one from the context’s eval set,
   and checks that the agent called the context tool, got documents back, ran SQL, and answered. It then gives you the
   link to open the agent in Snowflake CoWork.

The instructions that CoCo writes carry the domain’s vocabulary, the scope of the context, and the agent’s policies.
They don’t name specific tables, columns, or formulas. The agent retrieves those from the context for each question,
so it picks up changes after the context is rebuilt. Governed definitions reach the agent through the context’s index,
so a recent Business Ontology change can take some time to appear in answers.

## Add an existing domain to an agent

To let an agent that already exists answer from a Business Ontology domain, add the Cortex Sense context that’s linked
to the domain. You can ask CoCo to do it, or add it yourself in Agent Studio.

### Add an existing domain with CoCo

Ask CoCo, for example “Add Cortex Sense to MY\_DB.MY\_SCHEMA.SALES\_AGENT.” CoCo also updates the agent’s instructions and
settings for the context. The workflow:

- Adds a `cortex_sense` tool for each context, bound to that context, and `data_to_chart` if the agent doesn’t have it. It keeps every
  existing tool, resource, and setting, including a Business Ontology search tool.
- Appends a Cortex Sense section after the agent’s existing instructions. It doesn’t change the existing instructions.
  If an existing instruction conflicts with the context, for example by preferring other evidence over governed
  definitions, it reports the conflict and stops.
- For an agent with a Cortex Analyst tool, adds `experimental.AgenticAnalystAllowArbitrarySQL: true` and
  `experimental.FallbackWarehouse` if they’re missing, so that the SQL the agent writes from the context isn’t
  blocked. The agent can then query any object that the caller’s role can read, not only Semantic Views. CoCo asks
  which tools the agent should prefer: the context first, the existing tools first, or the context for retrieval only,
  with no SQL from the context. If `AgenticAnalystAllowArbitrarySQL` is already set to `false`, CoCo shows the change
  to `true` separately and asks you to confirm it. Without that confirmation, SQL from the context stays blocked.
- For an agent with a Business Ontology search tool, keeps that tool and its instructions as they are. The agent can
  answer a governed question from either tool.
- Shows the change and a statement that restores the original specification before it applies the change.

For an agent with committed versions beyond `VERSION$1`, a request that doesn’t name a version runs the default
version, not `LIVE`. The workflow writes the change to `LIVE`, tests `LIVE` by name, and then offers to save and
publish a new version. If the agent has committed versions but no `LIVE` version, or CoCo can’t save and publish
versions in your session, it stops without changing the agent. See
[Cortex Agent versioning](/user-guide/snowflake-cortex/cortex-agents-versioning).

The workflow doesn’t change any grants.

### Add an existing domain in Agent Studio

1. If the domain doesn’t have a Cortex Sense context yet, create one with CoCo first. Invoke the `context-builder`
   skill and ask, for example, “Set up Cortex Sense for the Finance domain.” See
   [Link a domain to a Cortex Sense context](#label-business-ontology-agents-link-domain).
2. Sign in to Snowsight.
3. In the navigation menu, select **AI & ML** » **Agent Studio**, and then select the agent.
4. Under **Tools**, select **+ Add**, and then select **Cortex Sense and Business Ontology**.

   ![Tools menu in Agent Studio with Cortex Sense and Business Ontology selected](/static/images/business-ontology/agent-studio-add-tool.png)
5. In the **Add Cortex Sense and Business Ontology** dialog, from the **Cortex Sense and Business Ontology** list,
   select the Cortex Sense object that’s linked to your Business Ontology domain.
6. In **Description**, describe when the agent should use this domain, for example “Use for questions about revenue,
   bookings, and other finance metrics.”

   ![Add Cortex Sense and Business Ontology dialog with the object list and Description field](/static/images/business-ontology/agent-studio-add-cortex-sense.png)
7. Select **Add**. The change takes effect for the agent as soon as you add the tool, including for an agent with
   published versions.
8. To add another domain, repeat steps 4 to 7 and select the Cortex Sense object that’s linked to that domain. See
   [Use multiple domains in one agent](#label-business-ontology-agents-multiple-domains).

Either way, each role that uses the agent needs `USAGE` on the context; see
[Grant access to a Cortex Sense agent](#label-business-ontology-agents-sense-access).

## Use multiple domains in one agent

A Cortex Sense context links to one domain, so for an agent to understand multiple domains, add one Cortex Sense context
for each domain. Use one context per agent unless the agent really needs to answer across domains.

- **With CoCo:** ask for an agent that spans those contexts, for example “Add the finance and sales contexts to
  MY\_DB.MY\_SCHEMA.SALES\_AGENT.” CoCo adds a separate `cortex_sense` tool for each context.
- **In Agent Studio:** add one **Cortex Sense and Business Ontology** tool for each context.

Give each tool a distinct name and a description that says which domain it covers, so the agent picks the right one
for each question.

## Link a domain to a Cortex Sense context

A Cortex Sense context serves the approved nodes of one Business Ontology domain or subdomain. You don’t add nodes to a
context one at a time. To make an existing node available to a context, link the domain that contains the node.

- **The link is permanent.** A context links to at most one domain or subdomain, and you can’t change or remove the
  link afterward. If the context is already linked to a different domain, CoCo doesn’t change it; use or create a
  context for the other domain.
- **Only approved nodes are served.** Draft and deprecated nodes aren’t. To include a node that’s still a draft, ask
  CoCo to review the domain’s drafts and approve it first.
- **A link covers the domain and the subdomains under it.** A subdomain link doesn’t cover its parent domain or the
  parent’s other subdomains, and builds propose drafts only in the linked domain or subdomain.
- **You need privileges on both.** You need `MODIFY` or `OWNERSHIP` on the context and `READ` or higher on the domain.
  Without them, CoCo lists the domain as not linkable.

To link a domain, ask CoCo, for example “Link the Finance domain to the `sales` context.” CoCo does the following:

1. Finds the context and lists the domains you can see. You pick the domain by its exact ID, not by name.
2. Checks that no other context you can see is already linked to that domain. If it can’t check some contexts, it
   names them before asking you to confirm.
3. Shows you the domain and the context, and states that the link is permanent and that later builds can propose
   drafts in the domain. Nothing changes until you confirm.
4. Saves the link and reads it back.

Linking doesn’t start a build, and a build doesn’t approve any drafts. A new node can take a short time to appear in
answers after the context’s index picks it up.

To create a context and link it in one step, ask CoCo to generate the ontology from your sources, for example “Create
an ontology using the Semantic Views in DB1.SCH1 in the Sales domain.” This starts a generation run; see
[Costs](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls). To import a glossary or other file, see
[Import existing definitions](/user-guide/snowflake-horizon/business-ontology#label-business-ontology-import).

A context that isn’t linked to a domain still builds, answers questions, and attaches to agents. It just doesn’t serve
governed definitions, and what it proposes for the ontology stays report-only until you link it.

## Grant access to a Cortex Sense agent

To let a role use the agent, run the following statement with a role authorized to grant access:

Copy code

```
GRANT USAGE ON AGENT <database_name>.<schema_name>.<agent_name> TO ROLE <role_name>;
```

The role also needs the database, schema, warehouse, and Cortex Agents privileges described in
[Access control and authentication](/user-guide/snowflake-cortex/cortex-agents-setup), and `USAGE` on the context. Access to the agent doesn’t grant
access to its context. For the context grant, see
[Querying a context](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-grant-context-access), and for access to
the data that the agent queries, see
[Access to the data](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-access-boundaries).

Before you grant `USAGE` on the context, read [Context access](/user-guide/snowflake-horizon/business-ontology-agents#label-business-ontology-agents-context-access):
`USAGE` lets a role see the domain’s governed definitions without `READ` on the domain, and also exposes the
context’s scope, feedback, conflicts, and eval results.

To use the agent in Snowflake CoWork, each user also needs a default role and a default warehouse.

## Troubleshooting

Use the following checks to investigate missing or unexpected results:

| Symptom | Checks |
| --- | --- |
| CoCo can’t create the agent, and the error says your primary role must have `CREATE AGENT` on the schema. | `CREATE AGENT` is checked against your primary role only; a secondary role with the privilege isn’t enough. Switch to a role that has `CREATE AGENT` on the schema, for example with `USE ROLE`, and try again. |
| The agent doesn’t use governed definitions from your domain. | Check that the context is linked to the domain and that the domain has approved nodes. Draft and deprecated nodes aren’t served. See [Link a domain to a Cortex Sense context](#label-business-ontology-agents-link-domain). |
| The agent defines a metric but can’t compute it. | Bind the node to the data that implements it, preferably a metric of a [Semantic View](/user-guide/views-semantic/overview). See [Business Ontology](/user-guide/snowflake-horizon/business-ontology). |
| The `cortex_sense` tool returns `CortexContext not found`. | The agent points to a context that doesn’t exist or that it names in the wrong case. Remove the Cortex Sense and Business Ontology tool, and add it again from Agent Studio or with CoCo. |
| The agent warns that a tool of type `cortex_sense` is declared but not enabled for this account. | Cortex Sense isn’t enabled for the account. Contact your Snowflake account team. |
| The agent works for you, but other users get an error that the context can’t be resolved. | Grant `USAGE` on the context to the role that those users’ agent requests use. See [Querying a context](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-grant-context-access). |
| The agent’s SQL fails with a missing-warehouse error, or the agent tries several warehouse names. | The Cortex Sense tool has no warehouse. Ask CoCo to add the context to the agent again; CoCo sets the warehouse from the context. |
| The `cortex_sense` tool runs but returns no documents. | The context might not have finished building. See [Check the build](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-check-the-build). |
| The agent answers from general knowledge. | In Agent Studio, check that the agent has a Cortex Sense and Business Ontology tool for your context. Also check that the agent’s instructions require retrieving from the context before answering. |
| A computed value doesn’t match the governed definition. | Compare the bound Semantic View metric with the node’s recorded formula. The formula is documentation: the agent computes values from the bound view, not from the ontology formula. |
| The SQL tool returns `SQL_ARBITRARY_BLOCKED`. | The agent also has a Cortex Analyst tool. Set `experimental.AgenticAnalystAllowArbitrarySQL: true`, or remove the Cortex Analyst tool. |
| A request fails with error `391920`, or warns that a tool is missing an execution environment. | Add an `execution_environment` with a warehouse to each Cortex Analyst tool resource. A top-level `warehouse` key isn’t enough. |
| Two users receive different results. | Compare their access to the ontology domains, their privileges on the bound objects and their tables, and the roles used for their agent requests. |

Expand

Show lessSee more

## Limitations

The following limitations apply to agents that use a Cortex Sense context in this preview:

- **Index lag:** Governed definitions reach the agent through the context’s index, so a recent Business Ontology change
  can take some time to appear in answers.

Attention

`USAGE` on a context gives a role more than answers:

- Serving checks `USAGE` on the Cortex Sense context, not `READ` on the domain, so a role with `USAGE` on a linked
  context can see governed definitions from domains it can’t read.
- `USAGE` also lets the role read the context’s scope, recorded feedback, conflicts, and eval results.

Grant `USAGE` on the context only to roles that are allowed to read the domain and to see that data.
