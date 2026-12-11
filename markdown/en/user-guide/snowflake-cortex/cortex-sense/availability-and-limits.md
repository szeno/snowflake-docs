# Availability and limits

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Check account availability, client entry points, regional requirements, and current restrictions. Cortex Sense is available across Snowflake CoCo CLI, Desktop, and Snowsight; account rollout timing and permissions determine when you can start using it.

## Account eligibility

Cortex Sense is rolling out to all customers. Rollout completes by January 15, 2027. If you need immediate access during rollout, request enablement through your account representative.

Account availability doesn’t grant builder, Cortex Sense object, or underlying-data permissions. Configure [access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership) separately. Share feedback on accuracy, build performance, and coverage with your account team.

## Clients and entry points

Choose the entry point for the surface you use:

| Surface | Build or manage | Query |
| --- | --- | --- |
| CoCo CLI | Open the `/sense` tool and UI. Use **Activate** for agent and serving-skill setup. | Use a generated serving skill. Profiles are optional for distribution. |
| CoCo Desktop | Open the `/sense` tool and UI. Use **Activate** for agent and serving-skill setup. | Use a generated serving skill. Profiles are optional for distribution. |
| CoCo in Snowsight | Use the `/context-builder` skill. | Query through `/context-builder`. |
| Cortex Agents | [Connect the Cortex Sense object through CoCo or Agent Studio](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent). | Use the configured agent with access to its Cortex Sense object and the underlying data. |
| CoWork | Configure its Cortex Agent. | Query through the agent. |
| External AI tools | Connect to a configured Cortex Agent through MCP. | Ask questions through the agent. |

Expand

Show lessSee more

Use `/context-builder` to submit feedback on all three CoCo surfaces. `/sense` is a tool, not a skill. Agents can’t submit feedback to the Cortex Sense Inbox.

Build, management, and querying are available through the `context-builder` skill in Snowsight. Evaluation-gate setup uses the skill in all three CoCo clients. Gate management views depend on client and account availability; see [View results and manage the gate](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-gate-management).

## Regions and clouds

Cortex Sense is available in regions where you have access to its underlying large language models (LLMs). If LLMs aren’t available in the region, inference uses Snowflake’s cross-region infrastructure. Context supplied to Sense can be sent to the LLM for processing.

## Current restrictions

The following table summarizes current behavior and limitations. Follow the linked task guides for setup and ongoing use:

| Area | Behavior and limitations |
| --- | --- |
| Multiple Cortex Sense objects | Supported for roles and agents. Snowflake recommends one Cortex Sense object per agent to reduce conflicting definitions. |
| Query history | Cortex Sense currently uses only Snowflake query history. Query history collected by external warehouse or database connectors isn’t consumed. |
| Scheduled refresh | Each Cortex Sense object has a configurable target lag of seven days by default, with at most one refresh every 24 hours. Refresh reads all sources but skips costly processing for unchanged inputs. Each run uses Snowflake objects and the latest available Horizon Catalog metadata in scope; see [refresh schedules](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh). New matching objects are added, deleted sources removed, and accepted feedback preserved. New connector objects must match the saved scope, such as a wildcard; see [connector scope and access](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-new-connector-objects). |
| Conflicting definitions | Automatically detected and presented in the Inbox. Only the Cortex Sense object owner can resolve them. |
| Knowledge gaps | Not automatically detected. Users can submit missing knowledge through `/context-builder`. |
| Feedback | Recording feedback requires `MODIFY` and takes effect automatically after duplicate and conflict checks pass. Submitted feedback needs approval by a role with `MODIFY`, regardless of who submitted it. See [feedback actions](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-feedback-actions). Accepted feedback can override approved Business Ontology definitions. |
| Knowledge-base files | Plain text and Markdown supported. PDF, Word, Excel, and PowerPoint are unsupported in public preview. Tableau, Power BI, and dbt file workflows are listed in [Files and formats](/user-guide/snowflake-cortex/cortex-sense/supported-sources#label-cortex-sense-files-and-formats). |
| Build cost controls | [Tag-based budgets](/user-guide/snowflake-cortex/cortex-sense/resource-budgets) track build and refresh credits and send spending notifications. A budget limit doesn’t automatically stop work. There is no selectable build warehouse or enforced build credit cap. Per-user Sense quotas aren’t available. See [costs and controls](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls#label-cortex-sense-budgets-and-quotas). |
| Ontology export and editing | Export high-level concepts and relationships into Snowflake Business Ontology as drafts requiring review, then inspect and edit them to shape Sense knowledge. Start the export through `/sense` in CLI or Desktop, or `/context-builder` in Snowsight. See the [ontology guide](/user-guide/snowflake-cortex/cortex-sense/business-ontology). |
| Evaluation gates | Off by default, with a rollout separate from Cortex Sense. Roles with the builder grant and Cortex Sense object `MODIFY` can manage the gate. Evaluations run as the owner role. Publication is manual, with no quality-score threshold. Refreshes continue while awaiting publication; failed or timed-out evaluations require manual reruns. |

Expand

Show lessSee more

Accepted feedback, scope exclusions, and live ontology changes take effect immediately without a refresh gate. With a gate enabled, the builder decides whether to publish the rebuilt Cortex Sense object after reviewing evaluation results. Rollback to the previous published version is supported when a gate is configured. See [Set up evaluation-gated refresh](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh).

See [Supported sources and formats](/user-guide/snowflake-cortex/cortex-sense/supported-sources) for parsing limits by source.

## Test in a representative environment

Development accounts often lack production-like Snowflake query history, dashboards, and business context. Use representative inputs when checking quality and coverage.

Before relying on a Cortex Sense object:

1. Validate the scope and source access.
2. Run evaluations on business questions.
3. Review build and refresh usage in `CORTEX_SENSE_USAGE_HISTORY`; see [monitoring](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage).
4. Confirm the intended [access controls](/user-guide/snowflake-cortex/cortex-sense/manage-objects).

## Related guides

- [Getting started](/user-guide/snowflake-cortex/cortex-sense/get-started)
- [Supported sources and formats](/user-guide/snowflake-cortex/cortex-sense/supported-sources)
