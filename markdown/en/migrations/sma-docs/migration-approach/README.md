description:
:   How Snowflake approaches a migration from Spark: assess, convert, validate, and deploy.

# Migration Approach

Snowflake migrates Apache Spark and Spark-based workloads (PySpark, Spark Scala, and Spark Java) through the same sequence of phases whether you use Snowflake CoCo or the Snowpark Migration Accelerator (SMA) application. The preferred tool is [Snowflake CoCo](/migrations/sma-docs/migrating-with-cortex-code/getting-started) with the spark-migration skill. The [SMA application](/migrations/sma-docs/sma-application/README) remains available for offline or non-CoCo migrations.

## Overview

A Spark migration is more than a single conversion. You need to know what the source workload does, produce Snowflake-compatible code, prove that the result behaves as expected, and then place that result where it will run.

Both tools follow that sequence:

- **Assessment:** Understand the source code, Spark API usage, and how ready the workload is to move.
- **Conversion:** Produce Snowflake-compatible code. The default and recommended target is [Snowpark Connect](/developer-guide/snowpark-connect/snowpark-connect-getting-started), which keeps the PySpark API surface. You can also convert to the [Snowpark API](/developer-guide/snowpark/index) when you ask for that path.
- **Validation:** Test that the converted workload behaves as expected.
- **Deployment:** Put the result into Snowflake in a form that matches the new workflow, such as a notebook, a code bundle, or a dbt project.

After validation, you can optimize the workload for how it will run in Snowflake. Optimization is part of finishing the migration. It is not a separate tool.

## How the phases work

### Assessment

Assessment scans the source project and reports what is there: languages, Spark API usage, dependencies, and readiness. Run assessment before conversion so you know the size and shape of the work.

- With Snowflake CoCo, ask for an assessment in a CoCo session. See [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough).
- With the SMA application, use assessment mode. See [Assessment](/migrations/sma-docs/user-guide/assessment/README).

### Conversion

Conversion turns Spark code into a Snowflake target.

- Snowflake CoCo routes to Snowpark Connect unless you explicitly ask for the Snowpark API, the SMA, or SQL. See [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect) and [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api).
- The SMA application converts to the Snowpark API. See [Snowpark API conversion](/migrations/sma-docs/user-guide/snowpark-api-conversion/README).

### Validation

Validation checks that the migrated output still does what the source did. In Snowflake CoCo, words such as “validate” or “verify” direct the spark-migration skill at an already migrated output. The full phase walkthrough is on [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration).

The SMA application reports conversion issues for you to review. See [Issue analysis](/migrations/sma-docs/issue-analysis/approach).

### Deployment

Deployment places the migrated code into Snowflake. With Snowflake CoCo, the spark-migration skill can deploy a notebook, a code bundle, or a dbt project after conversion. See the deployment paths on [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration).

For output from the SMA application, see [Deploying the output code](/migrations/sma-docs/issue-analysis/deploying-the-output-code).

## Choose a tool

| Goal | Start here |
| --- | --- |
| Preferred path: migrate with Snowflake CoCo | [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started) |
| Offline or non-CoCo migration with the SMA application | [Migrating with the SMA Application](/migrations/sma-docs/sma-application/README) |
| Estimate a Databricks workspace, or review SMA output in the Interactive Assessment Application | [Additional tools](/migrations/sma-docs/additional-tools/README) |
| Follow a worked example | [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough) |

Expand

Show lessSee more

## Related topics

- [Getting started with Snowflake CoCo](/migrations/sma-docs/migrating-with-cortex-code/getting-started)
- [Migrating with Snowflake CoCo](/migrations/sma-docs/migrating-with-cortex-code/README)
- [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration)
- [Migrating with the SMA Application](/migrations/sma-docs/sma-application/README)
- [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough)
- [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough)
