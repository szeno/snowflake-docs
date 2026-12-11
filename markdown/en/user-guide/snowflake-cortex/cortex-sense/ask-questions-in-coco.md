# Use Cortex Sense in CoCo

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Set up an existing Cortex Sense object for use in CoCo, test its answers, and make it available to your team. The same Cortex Sense object can serve several users, skills, and agents.

Already set up? [Skip to asking a question](#label-cortex-sense-ask-a-question).

![One sales Cortex Sense object is used across CoCo CLI, Desktop, Snowsight, and CoWork; CoCo supports building and querying, and CoWork queries through a configured agent.](/static/images/user-guide/cortex-sense/coco-surfaces.webp)

This illustrative example shows one sales Cortex Sense object used across CoCo CLI, Desktop, Snowsight, and CoWork. CoCo supports building and querying Cortex Sense objects; CoWork queries through a configured Cortex Agent. See [Use Cortex Sense with a Cortex Agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent) for that setup.

## Before you begin

Identify the completed Cortex Sense object you want to use. Get its name and access from its owner if you didn’t build it. Your role needs `USAGE` on the object and the normal permissions required to query the underlying data. Cortex Sense supplies business knowledge; a Cortex Sense object grant doesn’t let you query a table you couldn’t otherwise read.

Choose the querying path for your CoCo surface:

- **CLI or Desktop:** Generate a serving skill for Cortex Sense, or use one your team has already supplied.
- **Snowsight:** Use `/context-builder` to query Cortex Sense directly. You don’t need a separate serving skill.

See the [client matrix](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits#label-cortex-sense-entry-points) for entry points and UI availability across CoCo surfaces.

## Set up Cortex Sense in CoCo

In both CoCo CLI and Desktop, open `/sense`, select the Cortex Sense object, and open the **Activate** tab. Use the workflow in that tab to generate a serving skill.

After generating the skill, follow its setup instructions so it is available to CoCo. If your team has already supplied the skill, use its setup instructions instead. `/sense` itself is the management tool and UI, rather than the serving skill used to ask questions.

In Snowsight, open `/context-builder` and identify the Cortex Sense object you want to query.

## Ask a test question and verify the answer

In CLI or Desktop:

1. Open CoCo with the account and role that can access the Cortex Sense object.
2. Invoke the serving skill generated for the Cortex Sense object you want to use.
3. Ask a question in plain language, such as “What were net sales last quarter?”
4. Check which skill and Cortex Sense object were used before interpreting the answer.

In Snowsight, open `/context-builder`, identify the Cortex Sense object, and ask your question through the skill.

Start with a question whose result you can verify. For the sales example, compare the answer with a trusted sales report for the same period. If the results differ, inspect the definition and filters before deciding that the calculation is wrong.

If the Cortex Sense object can’t be found, check the account, object name, role, and Cortex Sense object grant in [Troubleshoot Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-context-not-found).

Ask for the citations behind the answer, then check that its definition, filters, and reporting period match your question. Use [Inspect citations and verify answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations) for follow-up examples, source checks, and help with missing or conflicting support.

## Make it available to others

After testing the serving skill in CLI or Desktop, share it and its setup instructions with the people who will use it. Grant their roles `USAGE` on the Cortex Sense object, in addition to the normal permissions needed to query the data. See [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership).

A profile is an optional way to distribute the skill. You can build and use the skill without a profile.

For Snowsight users, grant the required access and share the Cortex Sense object’s name so they can query it through `/context-builder`. No separate serving skill is needed.

## Improve answers

If an answer uses the wrong table, misses a filter, or needs operational knowledge, use [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback). That guide covers recording feedback, submitting it for review, approval, and when accepted feedback affects answers. To change what a term means, [edit the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition).

## Related guides

- [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback)
- [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership)
- [Evaluate answer quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality)
- [Use Cortex Sense with a Cortex Agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent)
