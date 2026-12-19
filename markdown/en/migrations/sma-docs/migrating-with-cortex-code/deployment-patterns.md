description:
:   Choose how to publish spark-migration output: Notebook, Code Bundle, or dbt project.

# Deployment patterns

After conversion (and optional validation), the **spark-migration** skill can deploy migrated output to Snowflake. Deployment is a separate intent from conversion. Use prompts such as “deploy notebook”, “deploy code bundle”, or “migrate to dbt”.

For orchestrator-level deploy dispatch, see [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-coco-e2e-deployment).

## Choose a deployment pattern

| Pattern | Best when | Detailed walkthrough |
| --- | --- | --- |
| Notebook | Primary deliverable is a Snowflake Notebook (`.ipynb` plus supporting files) | [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook) |
| Code Bundle | You want a warehouse job for migrated Python, or an inline Spark job for raw PySpark / JAR workloads | [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle) |
| dbt project | You want a dbt project generated from converted Snowpark / Snowpark Connect Python, with parity tests | [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt) |

Expand

Show lessSee more

Each pattern page covers prerequisites, the step-by-step skill flow, artifacts, and stopping points.

## Related

- [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-deployment)
- [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-deployment)
