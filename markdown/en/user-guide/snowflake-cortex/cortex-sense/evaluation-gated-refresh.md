# Set up evaluation-gated refresh

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Refreshing a Cortex Sense object keeps it current, but changes to its sources can also make answers less accurate. Evaluation-gated refresh lets you check a refreshed or rebuilt Cortex Sense object before making it available to users.

The gate is off by default and is enabled separately for each Cortex Sense object. Its public preview rollout is separate from the Cortex Sense rollout. If the feature isn’t available in your account, contact your account representative.

## How evaluation-gated refresh works

You configure a Cortex Agent and a set of evaluation questions. Cortex Sense automatically evaluates the new Cortex Sense object version using that agent, then you review the results. If the results meet your expectations, publish the update. If they don’t, keep the current version while you investigate. While the gate is on, a rebuilt version waits for your publication decision.

![Animated illustration of a Cortex Sense object being cloned, updated from sources, and evaluated while the agent keeps using the current version, then switching after the builder selects Publish.](/static/images/user-guide/cortex-sense/evaluation-gated-refresh.webp)

While the gate is on, a rebuilt version waits for your publication decision. The target shown is an illustrative quality goal, not a publication requirement.

### Identify the live and latest versions

The gate uses these terms:

- **Live version:** The published Cortex Sense object version that answers queries.
- **Latest version:** The newest completed build, which might not be live yet.
- **Held-back version:** A build you explicitly chose not to publish. Leaving a version unpublished isn’t the same as holding it back.

For example, suppose version 2 (v2) is live and answering queries, and version 3 (v3) is a newer completed build that hasn’t been published. The version summary shows **live v2 · latest v3**. Choosing **Keep v2 live; hold v3 back** records your decision to hold version 3 back. Rerunning its evaluation clears that decision. See [Turn the gate off](#label-cortex-sense-disable-gate) before disabling the gate.

### Understand what the gate covers

The gate controls publication of the rebuilt Cortex Sense object. Approved feedback, scope exclusions, and live business ontology changes take effect immediately, without an evaluation, including while a rebuilt version awaits publication.

For example, an approved ontology change to the definition of net sales, or accepted feedback that changes which table answers use, can change answers while you review a rebuilt Cortex Sense object. Keeping the current published Cortex Sense object doesn’t freeze all knowledge used by the agent. Evaluate important feedback and ontology changes as part of your review process.

See [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback) and [Inspect and shape knowledge with Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology) for those update paths.

## Before you begin

Have these resources ready:

- A published Cortex Sense object.
- A Cortex Agent whose own Cortex Sense tool uses that Cortex Sense object. Access through a subagent alone isn’t sufficient.
- An existing [Cortex Agent evaluation dataset and YAML configuration](/user-guide/snowflake-cortex/cortex-agents-evaluations).
- A schema for evaluation tasks.
- A warehouse.

The gate uses the agent’s default version. Only the agent’s own Cortex Sense tool sees the Cortex Sense object version under evaluation; subagent calls use the published version.

Choose questions that cover the definitions and business rules the Cortex Sense object needs to support. [Evaluate answer quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) explains how to choose questions and investigate results.

### Check permissions

To manage the gate, use a role with the Cortex Sense builder grant and `MODIFY` on the Cortex Sense object.

Evaluations run as the Cortex Sense object owner role, with secondary roles off, regardless of who sets up or reruns the gate. Check the owner’s [evaluation access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-gate-access) before setup. Setup doesn’t validate grants or check that the dataset exists; missing access or a missing dataset causes an evaluation failure.

### Account for evaluation costs

Each evaluation adds agent inference, judge model, warehouse, and result storage costs to the regular build or refresh costs. Manual reruns also incur these costs. See [evaluation costs](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls#label-cortex-sense-evaluation-costs).

## Set up the gate

1. Open the `context-builder` skill in Snowflake CoCo CLI, Desktop, or Snowsight and identify the published Cortex Sense object.
2. Ask the skill to set up evaluation-gated refresh. Provide the Agent Evaluation YAML that selects the agent, existing dataset, and metrics.
3. Specify the schema for the evaluation tasks and the warehouse to use.
4. Optionally, specify an evaluation time limit of up to 48 hours. The default is 12 hours. Choose a refresh target lag that leaves enough time for evaluation and your review before another build replaces the version awaiting publication. See [refresh timing](#label-cortex-sense-gate-refresh-and-retries).
5. Complete setup through the skill to enable the gate.

Setup is available through the skill; there is no setup UI. Cortex Sense saves a copy of the YAML, schema, warehouse, and time limit. Run setup again to change the YAML. Scope and source-input edits are incorporated into the next build, which is the Cortex Sense object version evaluated.

## Review a new version and decide whether to publish

In CoCo CLI or Desktop, open the Cortex Sense object and select **Eval gate** under the **Accuracy** tab, or ask the `context-builder` skill to guide you through the review. If your client doesn’t show the view, use the skill.

The following example assumes version 2 (v2) is live and version 3 (v3) is the newest completed build, awaiting your publication decision. Use the version numbers shown for your Cortex Sense object.

1. Check which version is live and which is the latest completed build. In this example, the summary shows **live v2 · latest v3**.
2. Review the latest version’s evaluation status, scores, and individual answers. Investigate failed answers, evaluation errors, or a timeout before deciding whether to publish. The following sections explain scores and comparisons.
3. Check the version numbers again before acting. A newer build can replace the version you were reviewing. See [refresh timing](#label-cortex-sense-gate-refresh-and-retries).
4. Choose the outcome you want, using the version numbers shown for your Cortex Sense object:
   - **Publish v3** makes version 3 live.
   - **Keep v2 live; hold v3 back** keeps version 2 live and holds version 3 back while you investigate.
5. Review any confirmation before proceeding, then check which version is live. If you’re using the skill, ask it to confirm the live version and whether the latest version is held back.

For example, you can start a review by asking the skill:

> For the sales Cortex Sense object, show me the live and latest versions, the latest evaluation results, and the questions that failed. Don’t publish or hold back a version yet.

### Understand scores

The gate reports each metric’s average over the questions that metric scored, together with coverage shown as **N of M scored**. There is no single accuracy score or quality threshold for publication. If no question is scored, the evaluation is marked failed rather than assigned a score of zero.

Review individual answers as well as averages. You can publish despite low scores, evaluation errors, or a timeout, or keep the current live version while investigating. Passing an evaluation doesn’t publish the version automatically.

### Compare with the live version

The gate can show the current live Cortex Sense object’s previous evaluation scores beside the new version’s scores. Both evaluations must have used the same YAML, recorded agent version, and dataset. The live Cortex Sense object isn’t evaluated again for this comparison.

The comparison uses an earlier evaluation of the live Cortex Sense object. If you changed the agent’s instructions or other settings since that evaluation, the score difference might reflect those changes as well as the new Cortex Sense object. Showing scores side by side doesn’t guarantee that only the Cortex Sense object changed.

Each evaluation reads the agent’s current definition and the dataset’s current rows. Changes to the dataset can also affect the comparison, even when the dataset is the same object.

## Understand refresh timing and notifications

Refreshes continue on the Cortex Sense object’s schedule while a new version waits for a publication decision. The gate doesn’t pause the schedule. See [refresh schedules](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh) for the seven-day default target lag and the production refresh limit.

### Review before a newer build replaces the version

New versions trigger evaluations automatically, with only one evaluation running at a time. If a newer build finishes while an evaluation is running, that evaluation isn’t canceled. It continues until it finishes or reaches its time limit, continues to incur evaluation costs, and prevents the newer version’s evaluation from starting. If several new versions arrive during the run, only the newest of those versions is evaluated next.

If a newer build completes, it replaces the version awaiting your decision.

For example, suppose version 2 is live and you’re reviewing the newer, unpublished version 3. If version 4 finishes building, version 2 stays live, but you can no longer publish version 3 through the gate. Your next decision is whether to publish version 4 or keep version 2 live and hold version 4 back. You can also rerun an evaluation only for the newest completed version.

Before publishing, holding back, or rerunning an evaluation, check the live and latest version numbers in **Eval gate**, or ask the `context-builder` skill to report them.

Choose a refresh target lag comfortably longer than the configured evaluation time limit plus the time you need to review the results. This leaves time to evaluate and publish a version before another build replaces it. If new builds repeatedly arrive before evaluation and review are complete, the published version can remain unchanged even though refreshes succeed.

### Receive notifications

Cortex Sense sends one email per Cortex Sense object version when its evaluation result is ready. Rerunning the same version doesn’t send another email; inspect the updated result in the product.

Email goes to the Cortex Sense object’s Cortex Sense contact, including one inherited from a parent object such as its schema or database. If no such contact is found, the account’s `ACCOUNTADMIN` users receive it. Set the contact on the Cortex Sense object; building the Cortex Sense object doesn’t create the contact automatically.

Cortex Sense also sends one email when builds start failing because the Cortex Sense object reaches its storage limit. That warning isn’t repeated until a new version publishes.

## Recover from problems

The current live version remains available while you investigate. Refreshes continue, so check which Cortex Sense object version you’re evaluating before rerunning or publishing.

### Recover from a failed or timed-out evaluation

An evaluation that fails or times out isn’t retried automatically. Rerun it manually after addressing the problem. Editing the agent, dataset, or gate configuration doesn’t automatically retry a failed run.

1. Inspect the evaluation error or the answers that need improvement. Check the dataset, expected answers, agent configuration, and the Cortex Sense object owner’s [required permissions](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-gate-access).
2. Fix the cause. If source inputs or scope changed, rebuild the Cortex Sense object to incorporate those changes. If the evaluation YAML changed, run gate setup again.
3. If the rebuild produced a new version, wait for its automatic evaluation to finish and review the results. Otherwise, manually rerun the failed evaluation and review its results. You can’t rerun an evaluation while its current attempt is still running.
4. Check that you’re still reviewing the latest version, then decide whether to publish it or keep the live version. A completed rerun doesn’t publish automatically, and rerunning clears any previous decision to hold that version back.

### Resume evaluations after an ownership or agent change

If the Cortex Sense owner role changes or the agent is recreated, the gate is suspended and no new evaluations start until you run setup again. Refreshes continue building new versions, but those versions wait for evaluation.

Cortex Sense doesn’t send an email when the gate is suspended. After transferring ownership or recreating the agent, check the gate status in **Eval gate** or ask the `context-builder` skill to check it. If the gate is suspended, check the current owner’s [evaluation access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-gate-access), then [run setup again](#label-cortex-sense-gate-setup) with the current agent configuration. Check the latest version’s evaluation result before deciding whether to publish.

### Resume refreshes after build failures

Repeated build failures caused by bad configuration or data can stop Cortex Sense refreshes, with or without a gate. Fix the build problem and request a manual refresh.

## Roll back a published Cortex Sense object

If a gate is configured, you can return to the previous published version without another evaluation. This rollback action is available whether the gate is on or off, and only targets the previous published version.

What happens next depends on the gate:

- **Gate on:** The version you roll back to stays live until you publish another version or turn off the gate.
- **Gate off:** The next build or refresh that produces a new version publishes it automatically.

A rollback doesn’t hold the newer version back. Before turning off the gate after a rollback, [check which version would become live](#label-cortex-sense-disable-gate).

For a Cortex Sense object with no gate configured, you can publish any version that is still retained. The next build or refresh that produces a new version publishes it automatically.

## Turn the gate off

Turning off evaluation-gated refresh lets future builds publish automatically as soon as they’re ready.

It can also publish the newest completed version immediately, regardless of its evaluation result. To prevent that immediate publication, explicitly choose to keep the current version live and hold the newer version back. Simply leaving the newer version unpublished doesn’t prevent it from becoming live when you turn off the gate.

Rerunning an evaluation clears the hold

Rerunning an evaluation clears any previous decision to hold that version back. Turning off the gate afterward can publish that version immediately, even if the rerun hasn’t finished or has failed. To keep the current version live, explicitly hold the newer version back again. Check the **Turn the gate off** label and confirmation before proceeding.

You can turn off the gate through the **Eval gate** view in CoCo CLI or Desktop, or by asking the `context-builder` skill.

### Use the Eval gate view

The following example assumes version 2 (v2) is live and version 3 (v3) is the newest completed build, which hasn’t been published. Use the version numbers shown for your Cortex Sense object.

1. Open the Cortex Sense object in CoCo CLI or Desktop and select **Eval gate** under the **Accuracy** tab.
2. Read the version summary. In this example, it shows **`live v2 · latest v3`**.
3. Read the label for the turn-off option:

   - **`Turn the gate off (publishes v3 now)`** means version 3 will immediately replace the live version.
   - **`Turn the gate off (new versions publish as they build)`** means turning off the gate won’t immediately change the live version.
4. If the newer version would publish and you want to keep the current version live, choose **`Keep v2 live; hold v3 back`**. The version numbers reflect your Cortex Sense object. Check the turn-off label again.
5. Choose **Turn the gate off**. Review the confirmation, including which version will become live, before confirming.

### Ask the context-builder skill

Open `/context-builder` in CoCo and identify the Cortex Sense object. First, ask what turning off the gate would do:

> For the sales Cortex Sense object, show me which version is live, which version is the newest completed build, and whether that newer version is held back. Tell me which version would be live if I turned off evaluation-gated refresh. Don’t change anything yet.

After reviewing the answer, tell the skill which outcome you want. The following examples assume version 2 is live and version 3 is the newest completed build, which hasn’t been published:

- **To allow version 3 to become live:** “Turn off evaluation-gated refresh for the sales Cortex Sense object. It’s okay to publish version 3 immediately.”
- **To keep version 2 live:** “Turn off evaluation-gated refresh for the sales Cortex Sense object, but keep version 2 live. Hold version 3 back first if needed.”

Use your Cortex Sense object name and the version numbers reported by the skill. Review any proposed actions before confirming, then ask the skill to confirm that the gate is off and report which version is live.

With either approach, holding back an existing version doesn’t stop future builds from publishing automatically while the gate is off.

### After a rollback

A rollback makes the previously published version live again. It doesn’t delete the newer version or hold it back.

For this example, suppose you already published version 3 (v3), so it’s now live, and version 2 (v2) is the previous published version. Choosing **Roll back to v2** makes version 2 live again, but version 3 remains the latest build. Turning off the gate can therefore publish version 3 again. To keep version 2 live, choose **Keep v2 live; hold v3 back** first. If another build has completed, check the latest version instead.

## Related guides

- [Evaluate answer quality](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality)
- [Keep a Cortex Sense object up to date](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date)
- [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback)
