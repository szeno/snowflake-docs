description:
:   Migrate Apache Spark workloads with Snowflake CoCo and the spark-migration skill.

# Migrating with Snowflake CoCo

Snowflake CoCo is the preferred way to migrate Apache Spark and Spark-based workloads to Snowflake. CoCo is an AI agent that runs in Snowsight, as a desktop IDE, and as a CLI. It can read your project, call Snowflake, and run multi-step workflows from a natural-language prompt.

For Spark migrations, CoCo loads the **spark-migration** skill when your prompt matches a migration intent. That skill is a thin router: it detects language and intent, then runs assessment, conversion, validation, and deployment through bundled sub-skills. The default conversion target is [Snowpark Connect](/developer-guide/snowpark-connect/snowpark-connect-getting-started). You can also ask for the [Snowpark API](/developer-guide/snowpark/index) path.

For how those phases fit Snowflake’s overall migration approach, see [Migration Approach](/migrations/sma-docs/migration-approach/README). To open CoCo and start the skill, see [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started).

## In this section

- [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started): access CoCo and invoke spark-migration.
- [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration): the full spark-migration walkthrough (prerequisites, configuration, assessment, conversion, validation, and deployment).
- [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect): the recommended conversion path and the snowpark-connect sub-skill.
- [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api): convert to the Snowpark API when you ask for that path.
- [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough): assessment-only flow.

The [SMA application](/migrations/sma-docs/sma-application/README) remains available for offline or non-CoCo migrations.
