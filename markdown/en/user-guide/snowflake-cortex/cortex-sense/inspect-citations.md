# Inspect citations and verify answers

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use citations to understand the business definitions and sources behind an answer, then check whether they support the result. This guide applies when you use Cortex Sense through Snowflake CoCo, a Cortex Agent, or an external AI tool connected to an agent through MCP.

Start with the answer you’re checking and, where possible, a trusted report or query for comparison. A citation helps you investigate the reasoning behind an answer; you still need to check that the definition, filters, and reporting period match your question.

## Ask for supporting sources

Ask which sources and definitions the answer used. Focus a follow-up on the part you want to understand:

```
Which source defines net sales?
Which dates did you include in last quarter?
Show the sources behind the returns filter.
```

Citation displays and SQL controls vary by surface. Inspect the supporting information your client exposes and ask follow-up questions when you need more detail. The goal is to identify the rule used in the answer and the source that supports it.

![Animated CoCo CLI example in which a user asks to explain a citation and receives the Power BI definition behind a net revenue retention answer.](/static/images/user-guide/cortex-sense/answer-provenance.webp)

This illustrative CLI conversation traces a net revenue retention (NRR) answer to its Power BI definition. The result is an example; use the same follow-up approach in any supported surface, whose citation display can differ.

## Check the definition against the question

Follow the cited source to check the business rule. For example, inspect the dbt definition behind net sales and compare its treatment of returns with your trusted sales report. If the two definitions differ, identify the difference before deciding which result is appropriate.

Check these parts together:

| Part of the answer | What to verify |
| --- | --- |
| Metric definition | The cited definition means what your business question intends. For net sales, check which deductions are included. |
| Reporting period | The dates match the question and comparison report. A fiscal quarter can differ from a calendar quarter. |
| Filters and scope | The same products, regions, statuses, or other relevant selections are included. |
| Supporting source | The cited source supports the rule used in this answer and applies to the intended business domain. |

Expand

Show lessSee more

Inspect the SQL when the client exposes it. Compare the calculation and filters with the cited definition and the question. A query that runs successfully can still answer a different business question.

## Investigate missing or conflicting support

First confirm which Cortex Sense object and skill or agent handled the question. Then use the difference you’ve found to choose an action:

| Finding | Next action |
| --- | --- |
| The wrong Cortex Sense object was used | Check the selected skill or agent and the [Cortex Sense object’s account, name, and grants](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-context-not-found). |
| A needed source is missing from the Cortex Sense object | [Make the source available](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources), add it to scope, and rebuild. |
| The answer uses an incorrect definition | [Change the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition), such as the bound ontology domain or the semantic view. |
| The answer uses the wrong table or misses a filter | [Submit feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-add-business-knowledge) with the question, the intended behavior, and a supporting source. |
| Sources disagree about a definition | Ask the Cortex Sense object owner to [resolve the conflicting definitions](/user-guide/snowflake-cortex/cortex-sense/review-inbox#label-cortex-sense-resolve-conflicts). |
| An upstream definition has changed | Check source collection and the latest [Cortex Sense object refresh](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date). |
| Supporting information is missing or the cause is unclear | Follow [answer troubleshooting](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-wrong-answer). |

Expand

Show lessSee more

For an agent answer, [submit feedback through CoCo](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-add-business-knowledge); agents can’t submit feedback to the Cortex Sense Inbox.

## Check the answer again

After the feedback is accepted, the definition change is approved, or the updated Cortex Sense object becomes active, repeat the original question. Inspect the definition, supporting sources, and result again. For the sales example, confirm that the answer uses the intended fiscal-quarter dates and agrees with the trusted result.

Keep important questions as [evaluation cases](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) so you can repeat the checks after later changes.

## Related guides

- [Use Cortex Sense in CoCo](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco)
- [Test an agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent#label-cortex-sense-test-agent)
- [Verify an external-client connection](/user-guide/snowflake-cortex/cortex-sense/external-ai-tools#label-cortex-sense-verify-mcp-answer)
