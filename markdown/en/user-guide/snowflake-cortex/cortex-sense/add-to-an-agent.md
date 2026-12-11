# Use Cortex Sense with a Cortex Agent

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Connect an existing Cortex Sense object to a [Cortex Agent](/user-guide/snowflake-cortex/cortex-agents) so it can use your business definitions when answering questions. You can configure the connection through CoCo or Agent Studio.

The same Cortex Sense object can also serve CoCo and other agents. You don’t need to build a separate Cortex Sense object for each consumer.

Already set up? [Skip to asking a question](#label-cortex-sense-test-agent).

## Before you begin

Have a completed Cortex Sense object and permission to configure the agent. Note the Cortex Sense object’s fully qualified name, such as `<database>.<schema>."sales"`, including quotes around a case-sensitive object name.

The intended user’s role needs access to the agent, its Cortex Sense object, and the underlying data. These are separate grants. Plan to test with that role so you can confirm the configuration works for the people who will use it.

Use one Cortex Sense object per agent when possible to reduce conflicting information. Multiple Cortex Sense objects are supported when needed, and a role can have access to more than one Cortex Sense object.

## Set up Cortex Sense in the agent

Choose either CoCo or Agent Studio to configure the connection, then test the agent before publishing it.

### Connect through CoCo

Ask CoCo to create an agent using the Cortex Sense object or add the Cortex Sense object to an existing agent. Identify both the Cortex Sense object and the agent you want to configure.

- **CLI or Desktop:** open `/sense`, select the Cortex Sense object, and use **Activate** for the connection setup.
- **Snowsight:** open `/context-builder` and ask to connect the Cortex Sense object to the agent.

Use the selected Cortex Sense object’s fully qualified name and review the resulting tool configuration. Confirm that the agent is connected to the intended Cortex Sense object before testing a question.

### Connect through Agent Studio

If you’re already configuring an agent in Agent Studio:

1. Choose **Tools > Cortex Sense**.
2. Select the Cortex Sense object you want the agent to use.
3. Review the Cortex Sense object’s description to confirm that it covers the intended business domain, then select **Add**.

![Animated Agent Studio example showing Tools, Add, Cortex Sense, selection of a sales Cortex Sense object, and the Cortex Sense object saved as an agent tool in a draft.](/static/images/user-guide/cortex-sense/attach-sense-to-agent.webp)

This illustrative Agent Studio workflow adds a sales Cortex Sense object to an agent and saves the draft. Test the agent, then publish the change to make it available to users.

After either setup path, test the agent before publishing the change.

### Use semantic views with Cortex Sense

Include semantic views in Cortex Sense scope so their curated definitions contribute alongside the Cortex Sense object’s other sources. Their indexed definitions then participate in Sense refresh and conflict detection.

A semantic view attached separately as an agent tool is also supported, but gives the agent another path to choose. Attaching that tool doesn’t add its definitions to Sense scope. Include the view in scope if you want Sense to keep its indexed definitions current and check them for conflicts.

See [Semantic views](/user-guide/views-semantic/overview) for creating and maintaining those definitions.

## Ask a test question and verify the answer

Test the agent using the intended user’s role. If your team has already published the agent, open it in the interface your team provides. Ask a representative question such as “What were net sales last quarter?” Compare the answer with a trusted result and [inspect the definitions and sources it used](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). Check that:

- The intended Cortex Sense object supplies the knowledge needed for the question.
- The answer uses the expected metric definition, filters, and reporting period.
- The intended user’s role can access both the Cortex Sense object and queried data.
- Questions outside the Cortex Sense object’s intended scope behave appropriately.

Record important questions as an [evaluation set](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality). A saved configuration establishes the connection; checking answers establishes whether that connection is useful for the task.

## Make it available to others

After testing, publish the agent change before users can use it. Ensure their roles have access to the agent, its Cortex Sense object, and the underlying data. Follow [Create and manage Cortex Agents](/user-guide/snowflake-cortex/cortex-agents-manage) for the standard publishing and sharing workflow.

CoWork runs on Cortex Agents and can use an agent backed by the same Cortex Sense object. Applications can call the agent through the [Cortex Agents REST API](/user-guide/snowflake-cortex/cortex-agents-rest-api). See [CoWork](/user-guide/snowflake-cortex/snowflake-cowork) for the end-user experience.

For Claude, ChatGPT, or another MCP client, continue with [Use Cortex Sense from external AI tools](/user-guide/snowflake-cortex/cortex-sense/external-ai-tools).

## Improve answers

If testing reveals an incorrect business definition, [change it at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition), such as the bound ontology domain or the semantic view. If the agent used the wrong table or missed a filter, record or submit feedback through [`/context-builder` in CoCo](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco#label-cortex-sense-feedback-in-coco). Cortex Agents can’t submit feedback to the Cortex Sense Inbox.

Follow the [feedback review workflow](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-add-business-knowledge), then ask the original question again after the change takes effect. Retain the question as an evaluation case.

## Related guides

- [Evaluate answer quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality)
- [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership)
- [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback)
- [Use Cortex Sense from external AI tools](/user-guide/snowflake-cortex/cortex-sense/external-ai-tools)
