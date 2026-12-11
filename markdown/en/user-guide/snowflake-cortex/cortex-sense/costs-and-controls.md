# Understand costs and spending controls

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Cortex Sense charges for the model work used to build and refresh a Cortex Sense object. When an agent or Snowflake CoCo uses that Cortex Sense object to answer a question, the agent or CoCo request and any data queries incur their normal charges. Looking up the Cortex Sense object has no separate Sense query charge.

![Illustrative cost diagram separates Cortex Sense object builds and refreshes from agent and CoCo requests, with an approximate 1,000-credit build example.](/static/images/user-guide/cortex-sense/cost-model.webp)

The 1,000-credit build amount is an illustrative example. Actual build and refresh costs depend on scope and model usage; measure your workload rather than assuming a fixed saving for refreshes. Agent and CoCo requests incur their normal charges.

Use this guide to [understand the charges](#label-cortex-sense-what-is-billed), [plan initial and ongoing spend](#label-cortex-sense-plan-spend), or [manage spending](#label-cortex-sense-manage-spending). If you’re investigating a bill or a particular build, go directly to [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage).

## Understand what is billed

Plan for the work needed both to maintain the Cortex Sense object and to use it. An evaluation gate adds another activity whenever it checks a rebuilt version. The following activities contribute to cost:

| Activity | How it contributes to cost |
| --- | --- |
| Build or refresh a Cortex Sense object | Model inference and embedding work are billed under `CORTEX_SENSE`. Usage depends on the source scope, metadata volume, Snowflake query history, and model tokens. |
| Look up a Cortex Sense object while answering a question | The lookup itself has no separate Sense query charge. |
| Run an agent or CoCo request | The request incurs the service’s normal charges, including tokens added to the request by context. Data queries also incur their normal charges. |
| Evaluate a rebuilt Cortex Sense object or rerun a gate | Evaluation warehouse usage, judge model calls, Cortex Agent usage, and result storage add costs beyond the build. |
| Collect external metadata | Horizon Catalog doesn’t charge for adding connectors or collecting and storing metadata. External-provider compute charges are described under [Connector costs](#label-cortex-sense-connector-costs). |

Expand

Show lessSee more

Build and refresh inference uses the Cortex Inference model rates in the [Snowflake Service Consumption Table](https://www.snowflake.com/legal-files/CreditConsumptionTable.pdf), with no Sense-specific markup. Input, output, and supported cache usage can have different rates.

**Example: a sales Cortex Sense object.** A team builds a Cortex Sense object from its sales definitions and dashboards, refreshes it weekly, and uses it through an agent. Its costs include the initial build, each refresh, and the agent requests that answer questions. If the team enables a gate, each evaluation attempt adds evaluation costs. This example illustrates the cost categories; the same categories apply to Cortex Sense objects for other business domains, with different sources and schedules.

### Evaluation costs

Each evaluation adds costs, including manual reruns and attempts that fail. A failed result doesn’t undo the charges already incurred. There is at most one automatic evaluation per new Cortex Sense object version, plus manual reruns. If several versions arrive while an evaluation runs, only the newest is evaluated next.

The builder selects the evaluation warehouse during gate setup, separately from Sense build processing. The Cortex Sense object owner role needs `USAGE` on that warehouse. Agent runs appear in `CORTEX_AGENT_USAGE_HISTORY`, and judge calls appear in `CORTEX_REST_API_USAGE_HISTORY`. Warehouse credits and result storage are also charged. There is no separate billing line for the gate itself. See the [Cortex Agent evaluation workflow](/user-guide/snowflake-cortex/cortex-agents-evaluations) for evaluation setup and the [gate guide](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh) for publication and recovery behavior.

### Connector costs

The external provider bills for compute used by connector queries, even though Horizon Catalog doesn’t charge for collecting and storing the metadata. Objects from a connector also contribute to Sense build cost when they’re included in scope. Connecting a source, collecting its metadata, and building context from that metadata are separate activities to account for.

See [Horizon Catalog connector costs](/user-guide/snowflake-horizon/connectors#label-horizoncatalog-connectors-cost) for the connector-specific guidance.

## Plan initial and ongoing spend

Start with a bounded scope that represents the questions you want the Cortex Sense object to answer. Build it, check its usefulness, and measure the recorded credits before expanding. The amount and type of knowledge in [scope](/user-guide/snowflake-cortex/cortex-sense/scope-and-build) affect the work required, so a small demo with different inputs won’t necessarily predict production usage.

Use that measured build as a starting point for planning recurring work. Account for how often you intend to refresh, changes to the source scope, and any gate evaluations or reruns. Each [refresh](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date) reads all sources, but unchanged inputs skip costly processing steps and model calls run only for tables whose inputs changed. Its cost varies with the work performed; don’t assume a fixed saving relative to the initial build.

Historical context

Early-preview guidance reported that most customers spent fewer than 1,000 credits on an initial build, with small demo setups costing much less. This isn’t a quote or limit for your workload. Use measurements from your own scope and inputs for planning.

## Evaluate the cost of answering questions

Context can increase the input tokens processed by an agent even though the Sense lookup itself isn’t separately billed. Assess that additional usage alongside the quality of the answers it helps produce. Use [Compare](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) to evaluate accuracy, latency, tokens, and follow-ups on the same questions.

The comparison measures the overall difference between agent requests. Customer-visible usage doesn’t isolate the Sense tool’s token contribution or assign it a separate tool charge. Use [request usage and traces](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-agent-and-coco-usage) to investigate those requests.

## Manage spending

The choices you can make directly are which sources to include, how often to refresh them, and when to run evaluations. Choose a scope that supports the intended questions, then review measured usage before broadening it. Reducing scope can reduce the amount of knowledge available to answers, so check quality when changing the inputs.

Choose refresh frequency based on how quickly your sources change and how fresh the Cortex Sense object needs to be. Each Cortex Sense object has a configurable target lag of seven days by default. A Cortex Sense object refreshes at most once every 24 hours. Changing the Sense schedule doesn’t change Horizon Catalog’s metadata collection schedule; each run uses the metadata already available. See [refresh schedules](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-scheduled-refresh) before changing the cadence.

When an evaluation fails or times out, fix the issue before manually rerunning it; each attempt adds cost. The gate doesn’t pause scheduled refreshes while you investigate or decide whether to publish, so allow for continued build and evaluation costs. Follow [evaluation recovery](/user-guide/snowflake-cortex/cortex-sense/evaluation-gated-refresh#label-cortex-sense-failed-gate) to retry the run. For changes to ongoing work, see [Manage recurring spending](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date#label-cortex-sense-refresh-spending).

## Budgets and quotas

Budgets monitor monthly spending and send notifications; a spending limit doesn’t automatically stop work. Quotas are a separate control. Choose the supported control for the activity you want to manage:

| Control | Current support |
| --- | --- |
| Sense build and refresh budget | [Set up a tag-based budget](/user-guide/snowflake-cortex/cortex-sense/resource-budgets) for one or more Cortex Sense objects to track `CORTEX_SENSE` usage, receive notifications, and optionally run custom actions. |
| Agent and CoCo spending | Use the consuming service’s controls. [Cortex Agents resource budgets](/user-guide/snowflake-cortex/cortex-agents-resource-budgets) cover agent usage, separately from Sense builds and refreshes. |
| Shared-resource budgets for Sense | Not available. |
| Per-user Sense quotas | Not available. Cortex Sense usage doesn’t count toward quotas, and Cortex Sense can’t be added to a quota. |
| Selectable build warehouse or build credit cap | Not available. The evaluation warehouse is configured separately. |

Expand

Show lessSee more

A budget scoped to a Cortex Sense object doesn’t automatically include evaluation or warehouse costs. Account for each [billed activity](#label-cortex-sense-what-is-billed) when planning spend across the workflow.

## Find actual charges

Use [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage) to find recorded credits for a Cortex Sense object, inspect individual builds, and locate agent or CoCo request usage. The guide also explains how to reconcile the usage views without counting the same charges twice.

Sense build and refresh charges include model inference and embedding work. In the Sense usage view, `INFERENCE` identifies model inference during a build or refresh, including the initial build, rather than agent query traffic. For help interpreting those rows, see [build versus query usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage#label-cortex-sense-build-vs-query-usage).

## Related guides

- [Set up budgets for Cortex Sense](/user-guide/snowflake-cortex/cortex-sense/resource-budgets)
- [Monitor builds and usage](/user-guide/snowflake-cortex/cortex-sense/monitor-builds-and-usage)
- [Scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build)
- [Keep a Cortex Sense object up to date](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date)
