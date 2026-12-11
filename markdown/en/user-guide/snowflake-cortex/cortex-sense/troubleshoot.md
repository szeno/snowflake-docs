# Troubleshoot Cortex Sense

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Start with the symptom you’re seeing. Before changing the Cortex Sense object, confirm the account, role, and Cortex Sense object used by the request; a different Cortex Sense object or missing grant can look like a source or answer-quality problem.

Use the following checks to narrow the cause, then follow the linked guide for the fix:

| Symptom | Start here |
| --- | --- |
| The agent using Sense performs no better than the agent using semantic views | [Check source coverage and evaluation questions](#label-cortex-sense-no-lift-over-semantic-views). |
| A source is missing | [Check support, scope, and metadata access](#label-cortex-sense-source-missing). |
| A build is running or has failed | [Inspect or retry a failed build](#label-cortex-sense-build-running-or-failed). |
| A Cortex Sense object can’t be found | [Check the account, name, and grants](#label-cortex-sense-context-not-found). |
| An answer is wrong | [Check the definition and coverage](#label-cortex-sense-wrong-answer). |
| An update isn’t visible | [Check how the change reaches the Cortex Sense object](#label-cortex-sense-change-not-reflected). |
| Sense usage rows all say `INFERENCE` | [Distinguish build usage from query usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-build-vs-query-usage). |
| Usage or evaluation results changed | [Check the recent changes](#label-cortex-sense-unexpected-cost-or-results). |
| A budget has missing usage, no alert, or continued spending | [Check budget scope, notifications, and actions](#label-cortex-sense-budget-troubleshooting). |

Expand

Show lessSee more

## Cortex Sense doesn’t outperform the agent using semantic views

Similar results are common when both agents have access to the same business knowledge, or when the evaluation mainly tests what the existing semantic views already cover. Check what the Cortex Sense object includes and what the evaluation measures to understand the result.

### Check what knowledge is in scope

Cortex Sense builds context from the sources you provide; it can’t create missing business knowledge from nothing. If the Cortex Sense object contains only the same semantic views used by the baseline agent, it’s unlikely to produce substantially better answers.

![Three agent configurations use the same semantic views: directly, through Cortex Sense alone, and through Cortex Sense with additional Power BI and Snowflake query-history knowledge.](/static/images/user-guide/cortex-sense/broader-business-context.webp)

The same semantic views appear in all three examples. The lower configuration also includes Power BI and Snowflake query history, illustrating additional sources that can supply business definitions and relationships. The sources and connections shown are examples.

Identify knowledge your users need that isn’t already captured in those views, such as definitions in dashboards, transformation logic in dbt, or reporting rules in business documentation. [Connect the relevant sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources), [add them to the Cortex Sense object’s scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope), and rebuild. Check that the sources were included successfully before comparing the agents again.

### Check what the evaluation measures

An evaluation focused on questions the semantic views already answer leaves little room for improvement. An already high baseline accuracy score, such as above 90%, is a useful signal that the set might mostly test existing coverage. Inspect the questions and their required knowledge to understand that score.

Keep existing cases to check for regressions, and add real user questions that require knowledge beyond the baseline’s semantic views. For example:

- **Across semantic views:** “How do late deliveries relate to repeat purchases?” might require combining knowledge from delivery and sales views.
- **Across sources:** “What were net sales last quarter under our finance reporting rules?” might require a sales view, return-handling logic from dbt, and fiscal-period rules from business documentation that aren’t captured in the view.

These are illustrative questions; choose cases that reflect your users’ work and the knowledge your sources actually contain. Confirm the expected answers against authoritative sources, then [run both agents on the same evaluation set](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality#label-cortex-sense-start-evaluation-run) under consistent conditions. Inspect results for both existing coverage and the added questions.

### Measure value over time

Answer quality on one evaluation set is only part of the value. Cortex Sense also makes it easier to add knowledge sources and keep that knowledge current as definitions and business needs change. Track the effort needed to add and maintain sources, the range of questions the agent can answer, and answer quality as coverage grows. Use [scheduled refresh](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh) to keep scoped knowledge current, and revisit the evaluation as users’ questions evolve.

## A source is missing or can’t be read

Check these in order:

1. The [source and format](/user-guide/snowflake-cortex/cortex-sense/supported-sources) are supported. A connector can exist even when Sense doesn’t parse all its content.
2. The connector collected metadata before discovery.
3. For initial discovery, the builder can see it in `SHOW METADATA CONNECTORS` and has the [metadata grants](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources#label-cortex-sense-connector-metadata-access). Connector `USAGE` is sufficient; a connector the builder can’t access won’t appear.
4. The source is in scope and the build succeeded.

If you connected a new source after the build, add it to scope and rebuild. For a new object in an existing connector, check whether a wildcard in the saved scope includes it; a list of specific dashboards doesn’t include other dashboards automatically.

Losing connector access later, including through an ownership transfer, doesn’t remove previously indexed knowledge or cause the existing Cortex Sense object’s rebuild to fail. Check the reported error and the new owner’s Snowflake source and evaluation access. See [connector access changes](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-connector-access-changes).

If you’re expecting query history from an external warehouse or database, Cortex Sense currently consumes only Snowflake query history, even if the connector collects external query history.

## A build is still running or has failed

Builds run in the background and take a few hours. Inspect the Cortex Sense object’s build status and source results in Snowflake CoCo.

- **CLI or Desktop:** open `/sense`, select the Cortex Sense object, and inspect **Overview**.
- **Snowsight:** open `/context-builder`, identify the Cortex Sense object, and ask for its build status and source results.

CLI shortcut

Use `/sense <name>` to open the Cortex Sense object directly.

- To retry a failed build, fix the reported issue and ask CoCo to rebuild.
- If scope changed during the build, those edits apply to the next build.

The previous Cortex Sense object remains available during a replacement build. Don’t drop or modify internal schema objects by hand. If the evaluation failed or timed out, follow [evaluation recovery](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-failed-gate). Repeated build failures caused by bad configuration or data can stop refreshes independently of the gate; fix the problem and request a manual refresh.

## The Cortex Sense object can’t be found or used

Confirm that CoCo is using the intended account and role. Verify the Cortex Sense object’s database, schema, and quoted name, such as `<database>.<schema>."sales"`.

CLI connection settings

Check both **Inference Connection** and **SQL Connection** under `/settings`; both should use the intended account and role.

Inspect `SHOW GRANTS ON CORTEX SENSE <database>.<schema>."sales"`; the output names the object type `CORTEX_CONTEXT`. Agent access, Cortex Sense object `USAGE`, and data permissions are separate. See [access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership).

For an external client, also check MCP authentication, server and tool access, and the agent configuration.

## An answer is wrong or lacks supporting sources

Check which Cortex Sense object and skill or agent handled the question, then compare the answer with a result you trust. [Inspect the cited definition, filters, and time period](/user-guide/snowflake-cortex/cortex-sense/inspect-citations). For example, a net sales answer based on a calendar quarter can differ from a report based on a fiscal quarter even when both queries run successfully.

Check source coverage before correcting the definition. Development environments with little query history or business documentation might not represent production quality.

[Add missing sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources), [correct the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition), [submit feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback) to steer how Sense answers, or [refresh stale inputs](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date). Save the question as an [evaluation case](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality). Multiple Cortex Sense objects are supported; Snowflake recommends one Cortex Sense object per agent to reduce conflicting definitions.

## A change isn’t reflected in answers

First identify how the change reaches the Cortex Sense object. Feedback, ontology changes, source updates, and gated rebuilds have different checks:

| Change | Check |
| --- | --- |
| Feedback | Check whether the feedback was recorded or submitted for review. Recorded feedback takes effect after duplicate and conflict checks pass; submitted feedback needs approval by a role with `MODIFY`. See [feedback actions](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-feedback-actions). Check acceptance and the selected Cortex Sense object. |
| Ontology definition | Check that the change was approved in the ontology domain that the Cortex Sense object is bound to. Live ontology changes can affect agent answers immediately; the Cortex Sense object’s indexed copy updates on its next build. See [Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology#label-cortex-sense-ontology-effects). |
| Source or scope | Check the latest rebuild and which scope it used. Source and scope edits are incorporated into the next build; scope exclusions also take effect immediately for queries. |
| External connector metadata | Check whether the connector has collected the change and which metadata was available to the Sense refresh. For a new object, also check that it matches the saved scope. Connector collection runs every 24 hours, independently of the Sense schedule. See [refresh schedules](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh). |
| Gated rebuild | Check whether the builder published the new version. Evaluation results don’t publish it automatically, and refreshes continue while it awaits review. If an evaluation failed or timed out, fix the cause and rerun it manually. See [evaluation recovery](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-failed-gate). |

Expand

Show lessSee more

Approved feedback, scope exclusions, and live ontology changes take effect immediately, even while a rebuilt Cortex Sense object awaits publication. See [When feedback affects answers](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-when-feedback-affects-answers) for how feedback takes effect and [Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology) for live ontology updates.

Turning the gate off publishes the latest version immediately, even without an evaluation result, unless that version is currently kept back. A rollback doesn’t change which version is latest. Later builds publish as soon as they’re ready. Gates are off by default; seeing **Eval gate** in the UI doesn’t mean the gate is enabled.

If evaluations paused after a Cortex Sense object ownership change or the agent was recreated, run gate setup again. Check the Cortex Sense object owner role’s [evaluation access](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-gate-access), including `EXECUTE TASK` on the account; a missing grant can cause evaluation failure at `START`.

## Costs or evaluation results changed unexpectedly

`INFERENCE` rows in `CORTEX_SENSE_USAGE_HISTORY` are build or refresh work, including the initial build. Group rows by `BUILD_ID` to inspect recorded build credits; use the consuming service’s usage records for agent or CoCo requests. See [build versus query usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-build-vs-query-usage).

For usage, check recent builds, scope changes, new sources, evaluations, reruns, and queries. Each refresh reads all sources but skips costly processing for unchanged inputs; each evaluation attempt adds costs. Refreshes and evaluations can continue while a version awaits publication. Use [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage) to attribute Sense credits by Cortex Sense object and build. Allow up to four hours for the Sense usage view to update. Don’t add its credits to the same charges summarized in `METERING_HISTORY`. Consuming-service and evaluation charges are separate from Sense build charges; see [costs](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls).

For evaluations, check changes to questions, expected answers, data periods, inputs, and agent configuration. The Compare workflow runs two agents under consistent conditions. A gate evaluates a rebuilt Cortex Sense object as the Cortex Sense object owner, using the YAML saved at setup and the current agent definition and dataset rows. It reports per-metric scores for manual review. Historical scores from the live version appear only when the YAML, agent version, and dataset match. See [Compare](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) or [evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh).

## Investigate budget spending and notifications

Use the following checks for the budget that tracks the affected Cortex Sense object.

### Sense usage is missing or totals differ

1. [Verify the budget scope](/user-guide/snowflake-cortex/cortex-sense/resource-budgets#label-cortex-sense-verify-budget). Check for a missing or mismatched tag on the Cortex Sense object, or a tag unexpectedly shared with another resource.
2. If the scope is correct, follow the [budget reconciliation example](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-budget-spending) to compare reporting periods and allow for usage delays.

### A notification hasn’t arrived

Check the recipients with `GET_NOTIFICATION_EMAIL()`, the threshold with `GET_NOTIFICATION_THRESHOLD()`, and whether notifications are muted with `GET_NOTIFICATION_MUTE_FLAG()`. Compare projected spending with the configured threshold, then check the recipient’s inbox and spam folder.

For verified recipients, integration grants, and test messages, follow [Notifications for budgets](/user-guide/budgets/notifications). If you use a named integration, [inspect its notification history](/user-guide/budgets/notifications#label-budgets-notifications-history) with a role that has `OWNERSHIP` or `USAGE` on that integration.

### Spending continues after the limit is reached

A spending limit and email notification don’t automatically stop builds or refreshes. If you configured a custom action, call `GET_CUSTOM_ACTIONS()` to inspect its trigger type and threshold, then check the procedure’s permissions and execution. Budget processing is periodic, so an action can run after spending has passed the threshold. See [Troubleshoot budgets](/user-guide/budgets/troubleshoot) for action errors and telemetry.

To reduce ongoing work, follow [Manage recurring spending](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-refresh-spending) with the Cortex Sense object owner.

## Get help

Contact your account team with the client and version, account and role, Cortex Sense object name, operation or question, time of the issue, and status or error. Include source results or a reproducible evaluation question when useful. Don’t send credentials.
