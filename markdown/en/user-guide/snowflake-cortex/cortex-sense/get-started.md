# Getting started

[Preview Feature](/release-notes/preview-features) — Open

Cortex Sense is rolling out to all accounts. Rollout completes by January 15, 2027. For immediate access during rollout, contact your account representative. For more information, see [Availability and limits](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits).

Build a Cortex Sense object for one business domain, then use it to answer a question you can verify. This getting started guide uses sales as an example; follow the same steps with your own domain, sources, and business definitions. By the end, you’ll have a Cortex Sense object and a first answer checked against a result you trust.

Use **Snowflake CoCo in CLI, Desktop, or Snowsight**, whichever you prefer.

![Illustrative setup sequence uses /context-builder in CoCo in Snowsight and /sense in CoCo Desktop and CLI.](/static/images/user-guide/cortex-sense/get-started-with-cortex-sense.webp)

Illustrative entry points for the three CoCo surfaces. Use `/context-builder` in Snowsight or `/sense` in Desktop and CLI. The sales object shown is an example.

All three support building, managing, and querying Cortex Sense objects. The following steps identify the entry point for each surface. If your team has already built a Cortex Sense object, start with [Ask questions in CoCo](/user-guide/snowflake-cortex/cortex-sense/ask-questions-in-coco).

## Before you begin

You need:

- An account with [Cortex Sense access](/user-guide/snowflake-cortex/cortex-sense/availability-and-limits#label-cortex-sense-account-eligibility).
- Your choice of CoCo CLI, Desktop, or CoCo in Snowsight, using that account.
- An administrator with `ACCOUNTADMIN` to grant builder access.
- A small set of sources and a business question whose answer you can check.

For the example, use a question such as “What were net sales last quarter?” Identify a trusted report or query that gives you the expected result and defines the reporting period. Use your own sources and business definitions throughout the walkthrough.

A build takes a few hours and incurs [usage charges](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls). Start with a bounded domain so you can evaluate its usefulness before expanding it.

Once the Cortex Sense object exists, work with your cost administrator to [set up a budget](/user-guide/snowflake-cortex/cortex-sense/resource-budgets) to track monthly spending and receive alerts.

## 1. Grant builder access

An administrator runs:

Copy code

```
USE ROLE ACCOUNTADMIN;

GRANT DATABASE ROLE SNOWFLAKE.CORTEX_SENSE_BUILDER TO ROLE <builder_role>;
```

Use that builder role for setup. It needs access to the source metadata and becomes the owner of the Cortex Sense object it builds.

## 2. Prepare knowledge sources

Identify the sources that explain your first question. For the sales example, that could be a semantic view, a dbt model that handles returns, and a trusted dashboard. BI and dbt sources often hold valuable definitions, filters, and transformation logic, so connect them before selecting scope when they’re available. You can also start with sources already in Snowflake.

If you need to connect a source or provide files, follow [Choose and connect knowledge sources](/user-guide/snowflake-cortex/cortex-sense/connect-knowledge-sources), including the metadata-access checks. Then return to [Select your scope](#label-cortex-sense-choose-sources) to continue this walkthrough. If your sources are already available to the builder role, continue directly to that step.

## 3. Select your scope

Open your preferred CoCo surface and confirm that the active account and role match the account and builder role you want to use.

CLI connection settings

Open `/settings` and point both **Inference Connection** and **SQL Connection** at that account and role.

Start a Cortex Sense object using the entry point for your surface:

| Surface | Start here |
| --- | --- |
| CoCo CLI | Open `/sense` and choose **+ Start a new Cortex Sense object**. |
| CoCo Desktop | Open `/sense` to begin Cortex Sense object setup. |
| CoCo in Snowsight | Open `/context-builder` and ask to build a Cortex Sense object. |

Expand

Show lessSee more

Describe your business domain and the questions it should answer. For the sales example, ask CoCo to find the sources that define net sales, the treatment of returns, and the reporting calendar. Review the proposed sources and refine them in plain language, such as “Exclude staging and test objects.” Then choose the database and schema for the Cortex Sense object.

Review the selection against your first question. For net sales, it should include the sources that explain the metric, the relevant transactions, and the reporting period. A list of sales tables alone might omit the business logic that makes the answer useful.

CoCo also asks about inputs it couldn’t discover. Provide the relevant inputs and skip any you don’t have yet; you can add them later. Nothing is indexed until you confirm. See [Scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build) for a complete scope example.

## 4. Build and check the Cortex Sense object

Confirm the scope:

```
> looks good
```

The build runs in the background. While it runs, prepare a few questions and their expected answers. Check its progress in the surface you’re using:

- **CLI or Desktop:** open `/sense`, select the Cortex Sense object, and inspect **Overview** for build state and source results.
- **Snowsight:** use `/context-builder` to inspect the Cortex Sense object’s build status and source results.

If the build fails, [check source access and rebuild](/user-guide/snowflake-cortex/cortex-sense/troubleshoot#label-cortex-sense-build-running-or-failed).

When the initial build finishes, the Cortex Sense object is live for the builder role. A Cortex Sense object named `sales` is stored as `<database>.<schema>."sales"`. You can now connect it to a way of asking questions.

## 5. Ask and verify your first answer

In **CLI or Desktop**, generate a serving skill for the Cortex Sense object through `/sense`. The **Activate** tab in the UI can help with this. Follow the generated skill’s setup instructions, using the account and role from the build. When you’re done, adding the skill to a profile can allow you to distribute that skill to other users.

In **Snowsight**, open `/context-builder`, identify the Cortex Sense object, and ask questions through that skill. You don’t need to generate a separate serving skill for this path.

In your chosen surface, ask a question like:

```
What were net sales last quarter?
```

Compare the answer with the trusted result you chose earlier. Then ask to see the citations, with a question like:

```
Which definition of net sales did you use, and which dates did you include?
```

Inspect the supporting sources as well as the number. For example, if your sales report uses a fiscal quarter, an answer based on a calendar quarter needs investigation even if its SQL runs successfully. A useful first result uses the intended Cortex Sense object, follows the business definition, and agrees with a result you can check.

If something differs, use [Inspect citations and verify answers](/user-guide/snowflake-cortex/cortex-sense/inspect-citations) to investigate. To steer how the Cortex Sense object answers, follow [Give feedback](/user-guide/snowflake-cortex/cortex-sense/give-feedback) through `/context-builder`. To change what a term means, [edit the definition at its source](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition).

## Share and improve

Once you’ve checked the first answers, you can give another role access to the Cortex Sense object:

Copy code

```
GRANT USAGE ON CORTEX SENSE <database>.<schema>."sales" TO ROLE <analyst_role>;
```

Keep the quotes around the Cortex Sense object name. Consumers need this grant as well as their normal data permissions; see [Manage access and ownership](/user-guide/snowflake-cortex/cortex-sense/access-and-ownership).

Save useful questions as an [evaluation set](/user-guide/snowflake-cortex/cortex-sense/evaluate-answer-quality) so you can repeat them after changes. You can also [add the Cortex Sense object to an agent](/user-guide/snowflake-cortex/cortex-sense/add-to-an-agent) or [correct a definition](/user-guide/snowflake-cortex/cortex-sense/give-feedback#label-cortex-sense-change-a-definition) that the first questions exposed.

To maintain the Cortex Sense object, [choose a refresh schedule](/user-guide/snowflake-cortex/cortex-sense/keep-context-up-to-date) and [plan ongoing spending](/user-guide/snowflake-cortex/cortex-sense/costs-and-controls). Return to [Scope and build a Cortex Sense object](/user-guide/snowflake-cortex/cortex-sense/scope-and-build) when you need to change its sources or save the scope for future recreation.
