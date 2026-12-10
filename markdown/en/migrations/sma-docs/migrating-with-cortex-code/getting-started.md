description:
:   How to access Snowflake CoCo and invoke the spark-migration skill.

# Getting started with Snowflake CoCo

Snowflake CoCo is the preferred way to migrate Apache Spark workloads to Snowflake. This page covers how to open CoCo and how to start the spark-migration skill. The phase-by-phase walkthrough (assessment, conversion, validation, and deployment) is on [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration). For what those phases mean across tools, see [Migration Approach](/migrations/sma-docs/migration-approach/README).

## Access Snowflake CoCo

The spark-migration skill runs in a Snowflake CoCo session that can see your Spark project. Use CoCo Desktop or the CoCo CLI when the source code is on your machine.

- [Overview of Snowflake CoCo](/user-guide/cortex-code/cortex-code): what CoCo is, and where it runs (Snowsight, Desktop, and CLI).
- [CoCo Desktop](/user-guide/cortex-code/cortex-code-desktop/index): install and open the desktop IDE. [Installation, onboarding, and authentication](/user-guide/cortex-code/cortex-code-desktop/onboarding-and-authentication) covers sign-in.
- [CoCo CLI](/user-guide/cortex-code/cortex-code-cli): install and use the command-line agent.

Open the folder that contains the Spark code (Python, Scala, Java, notebooks, or a mix) before you ask CoCo to migrate it.

## Invoke the spark-migration skill

You don’t need to call the skill by name. CoCo loads spark-migration when your prompt matches a migration intent. You don’t need to run `skill("spark-migration")`.

Any of these phrases in a CoCo session will load the skill:

- **Migration:** “convert spark”, “migrate pyspark”, “migrate spark”, “migrate to snowpark”
- **A single activity:** “assess pyspark”, “assess spark”, “spark assessment”, “deploy notebook”, “deploy code bundle”, “migrate spark to dbt”

The simplest prompt is: “migrate my PySpark project to Snowflake”.

How you phrase that first prompt decides what the skill does next:

1. **Intent decides the flow.** Assessment words (“assess”, “analyze”, “readiness”) enter assessment-only mode. See [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough). Conversion words (“migrate”, “convert”, “rewrite”) run an end-to-end conversion. Validation words (“validate”, “verify”) check an already migrated output. Deployment words (“deploy notebook”, “deploy code bundle”, “migrate spark to dbt”) skip conversion and go to deployment.
2. **Language decides the sub-skill.** Python, Scala, Java, or SQL in the project selects the matching path. A mix of those sources works too.
3. **The conversion path defaults to Snowpark Connect.** The skill uses another path only when you say “use the SMA”, “Snowpark API”, or “migrate to SQL”.
4. **Direct shortcuts are accepted, but not recommended.** Phrases such as “fix ewis”, “open sma dashboard”, or “run stage conversion” jump to that step and skip the normal route.

After the skill starts, continue with [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration).
