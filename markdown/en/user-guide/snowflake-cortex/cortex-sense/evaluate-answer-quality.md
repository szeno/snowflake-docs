# Evaluate answer quality

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Use **Compare** to measure how Cortex Sense changes an agent’s answers to business questions. The comparison runs a baseline agent and an agent using Sense on the same evaluation questions, then reports accuracy, tokens, and latency.

Run a comparison after building a Cortex Sense object and repeat it as you improve the sources or definitions. To evaluate rebuilt Cortex Sense objects and manually decide whether to publish them, use the separate [evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) workflow. The gate doesn’t use a target score or publish automatically based on evaluation results.

## Choose representative questions

Start with questions your users actually need answered. You can provide gold-standard questions, draw from user feedback, or review evaluation questions suggested by Sense. Snowflake query history, dashboards, and business documentation help identify the definitions and filters that matter.

For example, “What were net sales last quarter?” tests more than a sum. Its expected answer should specify the reporting period, the net sales definition, and the relevant filters. If your sales team uses fiscal quarters, make that requirement explicit. A result calculated for a calendar quarter shouldn’t pass simply because the SQL ran successfully.

Build a small, understandable set before expanding coverage. Include questions that exercise different business rules, and confirm each expected answer against an authoritative source. When data changes over time, specify the period or comparison method so a valid change isn’t mistaken for a regression.

Use representative inputs. A development account with limited Snowflake query history, dashboards, or business documentation won’t reflect production coverage.

## Create an evaluation set

Use the standard [Cortex Agent evaluation datasets and workflow](/user-guide/snowflake-cortex/cortex-agents-evaluations) to create or edit the dataset. That guide defines expected-answer formats, access rules, and scoring. For evaluation-gated refresh, the dataset must already exist, the agent’s default version is used, and only the agent’s own Cortex Sense tool sees the Cortex Sense object version under evaluation.

Keep the expected answers grounded in your sources. For the sales example, record the trusted result and the definition behind it so a failed case gives you something specific to investigate.

## Start a run

Open the Cortex Sense object in Snowflake CoCo and set up a comparison between a baseline agent and an agent using Cortex Sense. In CLI or Desktop, open `/sense`; in Snowsight, use `/context-builder` and ask to set up the comparison.

1. Select a baseline agent using semantic views.
2. For the agent using Cortex Sense, choose a clone or an agent you already have.
3. Select the same evaluation questions for both agents and run the comparison.

CLI controls

Open **Accuracy**, press `1` for **Compare**, and press `Enter` for **Set up eval**. The **With Cortex Sense** option lets you choose a clone or your own agent.

When Sense creates a clone, it replaces the clone’s semantic-view tools with Cortex Sense and retains the other settings. Your original agent stays unchanged. Both agents run after setup, giving you results from the same comparison rather than an old result for one side.

## Compare results

Review accuracy, tokens, and latency together, then inspect individual failures. An accuracy improvement might be useful even when a few important definitions still need correction. Token usage and latency help you assess the cost and responsiveness of that improvement.

Keep the questions, data conditions, and other relevant configuration consistent between agents. `Lift` is accuracy minus the pre-context baseline. For example, an increase from 75% to 90% accuracy is a lift of 15 percentage points. Treat this as a comparison of the tested questions, and inspect which answers changed before drawing conclusions about wider coverage.

If the agent using Sense performs no better than the agent using semantic views, [check source coverage and what the evaluation measures](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-no-lift-over-semantic-views). The troubleshooting guide also explains how to assess the value of adding and maintaining knowledge over time.

Cortex Sense provides two distinct evaluation workflows:

| Workflow | Purpose |
| --- | --- |
| **Compare** | Compare an agent using Sense with a baseline agent on the same questions. |
| **Eval gate** | Evaluate a rebuilt Cortex Sense object and let the builder decide whether to publish it. Matching historical results from the live version can appear for comparison; the live version isn’t evaluated again. |

Expand

Show lessSee more

CLI controls

In **Accuracy**, `1` opens **Compare** and `2` opens **Eval gate**.

When comparing Sense with a custom context solution, also assess time to build, table coverage, and ongoing maintenance effort alongside evaluation accuracy.

## Investigate failures

First compare the failed answer with the expected answer and [supporting sources](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). For net sales, check the reporting period and treatment of returns before changing a definition. Also check the agent’s configuration: a failed answer doesn’t always mean the context is wrong.

An evaluation can surface specific definitions or filters to correct. This example shows the diagnostic exchange:

```
Ran 20 questions · 16 passed · 4 failed

 ✗ "top accounts by ARR this quarter"
   used calendar quarter; sales uses fiscal
 ✗ "pipeline excluding omitted deals"
   didn't apply the omitted-status filter
 + 2 more

Want me to fix these? I'll update the context and re-run.

> yes
```

Here, Sense offers to update context and rerun after the user agrees. This is the general evaluation workflow. An evaluation-gated refresh run that fails or times out requires a [manual rerun](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-failed-gate); the builder still decides whether to publish after reviewing the result.

Choose the action that addresses the cause:

| Finding | Next action |
| --- | --- |
| A necessary source is missing | [Connect it and add it to scope](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources). |
| A business definition is wrong | [Change the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition). |
| The answer uses the wrong table or misses a filter | [Submit feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback). |
| Source information is stale | [Rebuild the Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date). |
| The role can’t use the Cortex Sense object or data | [Check access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership). |

Expand

Show lessSee more

## Rerun after changes

Repeat the affected questions to check the fix, then rerun the evaluation set to check the other cases. Keep useful examples as regression cases and revisit the set as sources, definitions, and data evolve.

When you have a set that represents the answers you need to protect, [set up evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) to check future rebuilt Cortex Sense objects before they go live.
