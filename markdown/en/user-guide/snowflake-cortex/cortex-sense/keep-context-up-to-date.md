# Keep a Cortex Sense object up to date

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

A refresh creates a new Cortex Sense object version from its selected sources to pick up changes in upstream information, such as revised business logic in a dbt model or updated definitions in a dashboard. It reads all sources, but unchanged inputs skip costly processing steps; model calls run only for tables whose inputs changed.

Schedule refreshes for recurring source changes, or request a manual rebuild when you need to incorporate a change sooner. Each Cortex Sense object has a configurable target lag of seven days by default. A Cortex Sense object refreshes at most once every 24 hours.

![Animated illustration of a source definition changing and a Cortex Sense object refresh incorporating the updated knowledge.](/static/images/user-guide/cortex-sense/update-sources-and-refresh.webp)

External metadata must first be available from its connector. The previous Cortex Sense object stays active during the build. When an evaluation gate is enabled, the builder decides whether to publish the replacement after reviewing its results.

## When changes go live

For most sources, changes reach answers when a refreshed or rebuilt Cortex Sense version becomes live. After the updated source is available, wait for the next scheduled refresh or request a [manual rebuild](#label-cortex-sense-rebuild-after-changes). For connected external sources, the connector must collect the updated metadata before Cortex Sense can use it.

Without an evaluation gate, a successful build becomes live automatically. With a gate enabled, the current version stays live until you review and publish the replacement.

### Changes that agents and CoCo pick up without a rebuild

Agents and CoCo using Cortex Sense pick up the following changes when answering queries, without waiting for a rebuilt version to go live. The evaluation gate doesn’t hold these immediate changes back.

- **Business Ontology changes:** Before the next rebuild, Cortex Sense uses updated approved definitions from the bound Business Ontology when answering queries. The next rebuild incorporates those definitions into its indexed knowledge, where they can be reconciled with other source knowledge and checked for conflicts. The rebuilt version follows the normal publication process. See [Inspect and shape knowledge with Business Ontology](/user-guide/snowflake-cortex/cortex-sense/business-ontology).
- **Scope exclusions:** Before the next rebuild, Cortex Sense applies exclusions when answering queries so excluded sources no longer contribute knowledge to answers. The next rebuild updates its built knowledge to reflect the revised scope. A build already in progress keeps its starting scope; the rebuilt version follows the normal publication process. This immediate behavior applies to exclusions, not newly added sources. See [Change the scope later](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope).
- **Accepted feedback:** Feedback applies when Cortex Sense answers a query and remains in effect after later rebuilds. Rebuilding doesn’t incorporate feedback into the built knowledge. Accepted feedback can override approved Business Ontology definitions without changing the original sources. See [Give feedback to Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/give-feedback).

## Rebuild after source changes

For example, if the sales dbt model changes how it calculates net sales, rebuild the Cortex Sense object after that source change is available. Use the existing Cortex Sense object so the skills and agents already connected to it can use the replacement version.

1. Open the existing Cortex Sense object in Snowflake CoCo: `/sense` in CLI or Desktop, or `/context-builder` in Snowsight.
2. Review **Scope** or ask the skill to review the selected sources.
3. Ask CoCo to rebuild the Cortex Sense object with the `context-builder` skill.
4. Check the build result. If an evaluation gate is enabled, review its results and decide whether to publish the replacement. Once the replacement is active, repeat the questions affected by the change and [inspect their sources](/user-guide/snowflake-cortex/cortex-sense/inspect-citations).

The previous Cortex Sense object stays available during the rebuild. Without a gate, a successful replacement becomes active automatically. With a gate enabled, publication is manual; there is no quality-score threshold.

A running build keeps the scope it started with. Scope edits apply to the next build. After fixing a build failure, ask CoCo to rebuild. See [build troubleshooting](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-build-running-or-failed).

## Scheduled refresh

Metadata collection and Cortex Sense object refresh run on separate schedules:

- **Metadata connectors:** Horizon Catalog refreshes metadata from each connected source every 24 hours. See the [connector refresh schedule](/user-guide/snowflake-horizon/connectors#refresh-schedule).
- **Cortex Sense:** Each Cortex Sense object has a configurable target lag of seven days by default. A Cortex Sense object refreshes at most once every 24 hours. Each refresh includes the Snowflake objects and most recent Horizon Catalog metadata within your scope.

Changing the Sense schedule doesn’t change a metadata connector’s collection schedule. Each Sense run uses the latest metadata Horizon Catalog has already collected.

For example, a dashboard change made after the connector’s last collection won’t be available to an intervening Sense refresh. Check connector collection before requesting a rebuild to pick up an external-source change.

Refresh runs as a Snowflake-managed background process. Each refresh:

- Reads sources in scope, using the latest available connector metadata for external sources.
- Adds new objects matching include rules and removes deleted source objects.
- Keeps dependencies outside scope excluded.
- Preserves accepted feedback and definitions.

For sources such as Horizon Catalog metadata, Semantic Views, Business Ontology, Power BI, and stages, the first extraction step reruns in full. Later processing skips unchanged inputs, so a refresh doesn’t repeat every model call.

Choose a schedule that fits how often your sources change and when new metadata becomes available, allowing for [refresh and evaluation costs](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls). Evaluation gating doesn’t pause scheduled refreshes. Repeated build failures caused by bad configuration or data can stop refreshes independently of the gate; fix the problem and request a manual refresh.

## Manage recurring spending

If spending rises, inspect the [build history](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-inspect-a-build) before changing the schedule. A broader scope or more changed inputs can increase work even when the target lag stays the same. Use CoCo to review the scope and schedule with the Cortex Sense object owner. A longer target lag can reduce refresh frequency but can leave answers using older source definitions.

To track future spending and receive alerts, [set up a budget](/user-guide/snowflake-cortex/cortex-sense/resource-budgets).

## Include new connector objects

A wildcard in the saved scope picks up new objects from an already-scoped connector as their metadata is collected and the Cortex Sense object refreshes. The configured refresh schedule and any evaluation gate still apply. For how wildcards, named dashboards, and connector access affect what’s included, see [When connector access changes](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership#label-cortex-sense-connector-access-changes). If a new object isn’t covered, ask CoCo to [review or change the scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build#label-cortex-sense-change-scope).

## Evaluation-gated updates

Enable an evaluation gate to evaluate each new Cortex Sense object version and review the results before deciding whether to publish. There is no minimum score or automatic publication based on results. Refreshes continue while you review a version; if several versions arrive while an evaluation runs, only the newest is evaluated next.

See [Set up evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) for configuration, evaluation retries, rollback, notifications, and turning the gate off. Approved feedback, scope exclusions, and live ontology changes take effect immediately without this gate.

## Verify the update

Check the build result, source coverage, and any evaluation gate before testing the updated answers. For the sales example, repeat the net sales question and confirm that it uses the changed definition. [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage) explains where to inspect build status and the credits associated with the run.

If an answer is stale, check whether the source was included in the build and whether a gate is holding the replacement. See [A change isn’t reflected in answers](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-change-not-reflected).
