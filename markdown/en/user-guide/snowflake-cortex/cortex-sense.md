# Cortex Sense

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Cortex Sense builds and manages business knowledge from sources such as semantic views, Snowflake query history, dbt models, dashboards, and business documentation. It automates the work of learning from those sources and keeping that knowledge current, while you retain control over what’s in scope and what key business terms mean.

![Semantic views, Snowflake query history, BI dashboards, dbt models, and business documents contribute to shared Cortex Sense knowledge used by an agent.](/static/images/user-guide/cortex-sense/shared-context.webp)

This gives agents context beyond what you’ve explicitly curated in semantic views. For example, a semantic view might define net revenue retention (NRR), while the rules for identifying pilot customers live only in a dbt model or dashboard filter. By learning from those sources when they’re included in scope, Cortex Sense can help an agent answer “What is NRR, excluding pilots?” using knowledge that the semantic view alone doesn’t provide.

![Animated illustration of an agent using Cortex Sense to reach knowledge across a selected set of data sources.](/static/images/user-guide/cortex-sense/data-estate-knowledge.webp)

With this knowledge brought together, you can give Snowflake CoCo and Cortex Agents a shared understanding of your data through one context tool. Each new agent can draw on the context you’ve already built, reducing the need to connect and maintain its own set of context sources. You can build accurate agents faster and keep them informed with less manual upkeep.

![Animated example of several context connections converging into one shared Cortex Sense connection for an agent.](/static/images/user-guide/cortex-sense/one-managed-tool.webp)

## How it works

You start by choosing a business domain, such as sales, and selecting the sources that explain that domain. Cortex Sense reads their metadata and usage patterns, then builds a `CORTEX SENSE` object in your chosen database and schema. A domain is the business area the Cortex Sense object covers; it isn’t a separate object you need to create.

Use the Cortex Sense object through CoCo or a Cortex Agent. In CoCo CLI or Desktop, you can generate a serving skill to use in CoCo or attach the Cortex Sense object directly to a Cortex Agent. In Snowsight, query through `/context-builder`. The skill or agent consults the Cortex Sense object to interpret questions and query the appropriate data. The same Cortex Sense object can serve several skills and agents, so each consumer can use the shared business knowledge without a separate build.

Cortex Sense ingests metadata and usage patterns, not data rows. When an agent generates SQL, the user’s data permissions still apply. Cortex Sense lookups happen only when explicitly invoked; standard SQL queries and dashboards run unchanged.

The first build gives you a starting point to validate. Ask questions whose answers you can check, [inspect citations and verify the answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations), and correct misunderstandings. As sources change, refresh the Cortex Sense object. You can also enable [evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) to review evaluation results and manually decide whether to publish a rebuilt version.

For more visibility and control, [export the Cortex Sense object’s ontology into Snowflake Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology). It provides a window into the high-level concepts and relationships in Sense knowledge, which you can inspect and edit to shape the Cortex Sense object.

## Choose your starting point

Build a first Cortex Sense object with the getting started guide, or start asking questions if your team already has one:

| Start with | What you’ll do |
| --- | --- |
| [Build your first Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/get-started) | Follow the getting started guide to prepare sources, select scope, build, and verify a first answer. |
| [Use an existing Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco) | Use a Cortex Sense object your team has already built to ask questions in CoCo. |

Expand

Show lessSee more
