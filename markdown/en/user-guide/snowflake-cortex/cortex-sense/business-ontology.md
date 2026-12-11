# Inspect and shape knowledge with Business Ontology

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Cortex Sense builds knowledge from the sources in scope. That knowledge helps it interpret business questions, but Sense doesn’t provide a browsable view of everything it knows.

The high-level concepts in that knowledge, and the relationships between them, form an ontology. You can export this ontology into Snowflake Business Ontology to inspect those concepts and make edits that shape the knowledge Sense uses. Think of the ontology as a window into Cortex Sense knowledge: it gives you visibility and control over its high-level structure.

You can use Cortex Sense without maintaining a Business Ontology, or bind Cortex Sense to an existing Business Ontology. Once bound, each Cortex Sense build can add drafts to that Business Ontology for review unless you turn drafting off. These drafts aren’t approved automatically. Use this workflow when you want to understand and shape the concepts behind the Cortex Sense object’s answers.

![Animated example of high-level concepts being exported from a detailed Cortex Sense knowledge graph into a business ontology, edited, and reflected back in the Cortex Sense object.](/static/images/user-guide/cortex-sense/curate-through-ontology.webp)

This illustrative sales Cortex Sense object shows an ontology as a window into the high-level concepts within a larger body of knowledge. Review and approve the exported drafts in the ontology domain that the Cortex Sense object is bound to, so Cortex Sense uses its definitions.

## What you can inspect and shape

For a sales Cortex Sense object, you might inspect concepts such as customers, orders, and returns, and review how they relate to one another. You can clarify a business definition or adjust a relationship to reflect how your organization works.

The ontology exposes this conceptual view, rather than every detail Sense has learned from its sources. To investigate the sources behind a particular answer, use [Inspect citations and verify answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). To steer how Sense answers, such as which table to use, use [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback).

## Export the ontology from a Cortex Sense object

Ask Snowflake CoCo to export the Cortex Sense object’s high-level concepts and relationships into Snowflake Business Ontology. The export creates ontology drafts for review in the ontology domain that the Cortex Sense object is bound to.

1. Identify the Cortex Sense object whose knowledge you want to inspect.
2. Ask CoCo to export its ontology. In CLI or Desktop, open the Cortex Sense object through `/sense`; in Snowsight, use `/context-builder`. If the Cortex Sense object isn’t bound to an ontology domain yet, CoCo asks you to choose or create one. The binding is permanent, and later builds can add drafts to that domain.
3. Review the resulting ontology drafts before approving them as governed ontology content.

## Edit concepts and relationships

In Snowflake Business Ontology, inspect the exported concepts and their relationships. Edit definitions or relationships that need to better reflect your business, and follow the ontology review and approval workflow.

For example, if the sales Cortex Sense object’s definition of net sales doesn’t reflect how your organization handles returns, clarify that concept’s definition. You can use the ontology to shape a coherent set of related concepts, as well as refine an individual term.

## How ontology changes affect Cortex Sense

To use the approved ontology in Cortex Sense, bind the Cortex Sense object to the relevant ontology domain. Cortex Sense uses the domain’s approved terms and relationships. Approved ontology definitions take precedence over competing inferences, so editing those definitions shapes the knowledge Sense uses when answering questions.

To change what a term means, edit it in the ontology. Use [feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback) to steer how Cortex Sense answers, such as which table to prefer. Accepted feedback can override approved Business Ontology definitions.

Live ontology changes can affect agent answers immediately without a Cortex Sense rebuild or evaluation, including while a rebuilt Cortex Sense object awaits publication. The Cortex Sense object’s indexed copy of the ontology updates on its next build. An evaluation can use live ontology through its configured agent.

## Check the effect of an edit

After approving a change, ask questions that depend on the affected concept or relationship. Inspect the definitions and supporting sources to confirm that the answers reflect the intended meaning. For the net sales example, check that the answer uses the intended treatment of returns.

Keep important questions as [evaluation cases](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) so you can check them again as the Cortex Sense object changes.

## Continue to the ontology documentation

This guide explains how to use an ontology to inspect and shape Cortex Sense knowledge. For ontology setup, authoring, permissions, and lifecycle management, see [Business Ontology](/user-guide/snowflake-horizon/business-ontology). Business Ontology is rolling out in phases, so it might not be available in your account or region yet.

## Related guides

- [Inspect citations and verify answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations)
- [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback)
- [Keep a Cortex Sense object up to date](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date)
- [Set up evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh)
