description:
:   Run an assessment-only pass with the Snowflake CoCo spark-migration skill

# Using Snowflake CoCo for assessment

The [**spark-migration**](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration) skill in Snowflake CoCo can assess a codebase written in Python, Scala, Java, and/or SQL. It can also convert and validate a migration from a Spark-based platform to Snowflake. This page focuses on **assessment only**.

The assessment generates an HTML report and additional data files in the output `Reports` directory. You can review all of this before sharing any of it with Snowflake.

For the full Snowpark Connect conversion walkthrough, see [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough). For the classic SMA desktop assessment flow, see the [SMA assessment walkthrough](/migrations/sma-docs/use-cases/assessment-walkthrough/README).

Note

Some folder names in the assessment output still include the string `SCOS` (for example, `Conversion-SCOS-*`). Those are literal outputs from the migration tooling. In prose, this guide uses **Snowpark Connect**.

## Prerequisites

- **Snowflake CoCo**: the spark-migration skill is bundled as a built-in skill. You can call it by name, but it also loads automatically from trigger phrases.
- **Other assistants (optional)**: if you don’t have Snowflake CoCo, you can run the spark-migration skill with another AI coding assistant such as Claude Code, Cursor, or Copilot. Request a zipped version of the skill from your Snowflake contact or from [sma-support@snowflake.com](mailto:sma-support@snowflake.com).
- **Source code available locally**: Python, Scala, Java, or SQL in scripts or notebooks. Pull it from the repo or location where you run your Spark jobs.
- **An output folder** for the assessment workspace.

## 1. Initiate the assessment

In a Snowflake CoCo session, use a prompt such as:

```
Assess my spark workload at /path/to/source-code for Snowflake readiness. Focus on the assessment only.
```

Other phrases that route to assessment include “spark assessment”, “assess spark”, or “assess PySpark” (for Python codebases). You can also start with `/spark-migration` and then describe the assessment request.

## 2. Answer the configuration prompts

The skill sets up a project configuration file so migration context is preserved for later sessions. It detects the source language from file extensions, imports, and build files, then creates a configuration or offers a saved project configuration.

It asks for a project name and a few other fields, including the source code path, output folder, customer email, and customer company. Only the project name is required to create the configuration file.

You can also say “use default values for all fields” to skip detailed setup. For an assessment-only run, the configuration should report values such as:

- **Conversion Type**: `snowpark-connect`
- **Stop After Assessment**: `yes`

## 3. Let it run

After configuration is set, the assessment runs on its own. It reads files locally and writes reports locally. It doesn’t write anything to a Snowflake account or any other remote account.

The skill may prompt you to approve local file changes. Optionally, you can bypass approvals in Snowflake CoCo so the assessment can continue without prompting for each local write.

During the run, the skill sets up a timestamped conversion workspace, copies your source into that workspace (your originals stay unchanged), and applies only mechanical pre-processing on the workspace copy. It then analyzes the code for Snowpark Connect compatibility, adjudicates uncertain findings, and renders the readiness report artifacts. Optionally, it may ask to run an enrichment pass for unresolved data dependencies. That enrichment needs no Snowflake connection.

If the workload has more than 100 Python files, the skill asks you to confirm scale before proceeding.

## 4. Review the results

When the assessment completes, the skill presents the report paths plus a short summary (typically 3 to 5 bullets) in the terminal. That summary usually includes a file category breakdown, top issues by frequency, workload size (files and lines of code), and recommended next steps.

The output layout looks like this:

```
{output_root}/Conversion-SCOS-{timestamp}/
  Output/                                      Source copy
  Reports/
    MigrationReadinessReport_{timestamp}.html  Four-tab report
    AssessmentIR.json                          Machine-readable IR
  migration_state.json                         Phase tracking and resume state
  analysis.json                                Adjudicated findings
```

Each file is placed in one of three categories:

- **Ready**: no compatibility issues found.
- **Light Refactor**: minor, low-risk issues that the fixer is expected to resolve.
- **Active Refactor**: issues that may need your input, such as repointing file paths.

Open the HTML report in a browser. Its tabs are Overview, Additional Discovery, Detailed Compatibility, and Migration Plan.

## 5. Share the results

The output can be large. Snowflake can help you interpret it. After you review the output, share with your Snowflake contact only what you’re comfortable sharing. That can be as little as the Migration Readiness Report HTML file, or the entire `Reports` subfolder.

## 6. Stop here

At the end, the skill asks whether to continue into the full migration. Answer **No** for an assessment-only engagement. The workspace stays saved, and the skill can resume from the completed assessment later if you re-invoke it on the same source.

If you want to go beyond assessment, such as converting your workload or validating that it runs in Snowflake, you can continue with the remaining spark-migration steps. See [Apply fixes](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-spark-migration-apply-fixes) for conversion and [Validation](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-spark-migration-validation) on the [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration) page.

## Related documentation

- [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration): full spark-migration walkthrough
- [Migrating with Snowflake CoCo](/migrations/sma-docs/migrating-with-cortex-code/README): section overview
- [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough): end-to-end conversion path
- [SMA assessment walkthrough](/migrations/sma-docs/use-cases/assessment-walkthrough/README): SMA desktop assessment flow
- [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect): CoCo Snowpark Connect skill overview
