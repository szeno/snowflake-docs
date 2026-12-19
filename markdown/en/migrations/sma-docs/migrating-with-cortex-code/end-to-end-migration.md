description:
:   What the spark-migration orchestrator does in assessment, conversion, validation, and deployment, and where each path continues.

# Agentic end-to-end migration

The **spark-migration** skill is a thin orchestrator. It classifies your intent, checks prerequisites, loads or creates a project configuration, then dispatches to a bundled path for assessment, conversion, validation, or deployment. This page describes what the **orchestrator** does in each phase and links to the path pages that walk those steps end to end.

To open CoCo and start the skill, see [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started). For how these phases fit Snowflake’s overall migration approach, see [Migration Approach](/migrations/sma-docs/migration-approach/README).

Some folder names in migration output still include the string `SCOS` (for example, `Conversion-SCOS-*`). Those are literal outputs from the migration tooling. In prose, this guide uses **Snowpark Connect**.

## Choose a path

| Intent | Default behavior | Where the work continues |
| --- | --- | --- |
| Unqualified migrate / convert / assess | Snowpark Connect | [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect) |
| Explicit SMA / Snowpark API / `snowflake.snowpark` | Snowpark API path | [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api) |
| Deploy notebook / code bundle / migrate to dbt | Deploy dispatch (skips conversion routing) | [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns) |

Expand

Show lessSee more

The skill never silently defaults to the Snowpark API path. If the conversion target is ambiguous, it asks. Snowpark Connect v2 is a separate explicit opt-in (by name or config) and is not covered on this page.

## Assessment

Assessment is how the orchestrator prepares a project and, on Snowpark Connect, how it can stop after a readiness report before any rewrite.

### What the orchestrator does

1. **Detect the runtime.** It checks whether CoCo is running locally or in the Snowsight sandbox. Sandbox rules override later steps (conversion-only, limited prompts, no progress UI). See [Using the migration agent in Snowsight](/migrations/sma-docs/migrating-with-cortex-code/using-the-migration-agent-in-snowsight).
2. **Check Git.** Git must be available for non-sandbox runs. If it is missing, the skill tries to install it for your platform and stops if it still cannot run.
3. **Check the SMA CLI (Snowpark API only).** For the Snowpark API path, it locates a verified `sma` executable, saves the path, and stops if none is found. Snowpark Connect skips this check.
4. **Load or create project configuration.** It lists saved projects or creates a new one. Project name is required. Source path, output folder, email, and company can be deferred. Config aliases such as `scos` or `snowpark_api` are normalized to canonical conversion types.
5. **Review settings.** You accept defaults or edit settings. Groups typically include Project, Conversion, Post-Conversion (SMA-only toggles such as notebook migration), and Snowpark Connect options such as progress UI. Mid-run progress phrases are documented on [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-progress-ui).
6. **Apply stop-after-assessment (Snowpark Connect).** By default this is **yes**. On a migrate intent, the orchestrator loads the Connect assessment flow, produces a readiness report and a short narrative summary, then stops and offers to continue with full conversion. Set it to **no** to continue into conversion without that pause. Already-migrated work skips this stop.

### What you should expect

- A saved project configuration you can reuse.
- On Snowpark Connect: a local workspace, HTML readiness report, machine-readable assessment IR, and categories such as Ready / Light Refactor / Active Refactor (not a single numeric score).
- On Snowpark API: no Connect-style readiness report at this stage. Assessment-like visibility comes later from SMA reports and the EWI dashboard after conversion.

### Where to go next

| Path | Assessment detail |
| --- | --- |
| Snowpark Connect | [Assessment](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-assessment) |
| Snowpark API | [Assessment](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-assessment) (points you to SMA reports / dashboard) |
| Assessment-only session | [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough) |

Expand

Show lessSee more

## Notes on notebook migration

Databricks and Jupyter notebooks can appear before, during, or after Spark conversion. The orchestrator can hand off to a bundled notebook migration flow that turns Databricks notebook formats into Snowflake Workspace `.ipynb` files. This is a **migration, not a rewrite**: compatible cells stay as-is; only incompatible patterns are fixed or flagged. Publishing a finished `.ipynb` as a Snowflake Notebook object is a separate deploy step ([Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook)).

### When notebook migration runs

- **After Connect or Snowpark API conversion** (orchestrator mode), when notebooks are present and `run_notebook_migration` is enabled. Updates land in place under the conversion `Output/` tree.
- **On its own**, when you ask for Databricks notebook work without a full project conversion (for example “migrate databricks”, “convert dbx”, “databricks to snowflake”, “migrate notebook”). Standalone mode targets Snowpark Connect setup for PySpark notebooks and can optionally open a PR or upload to Workspace.

### What inputs it accepts

Output is always `.ipynb`. Existing `.ipynb` names stay unchanged. Other Databricks formats (native JSON such as `.python` / `.scala` / `.sql`, exported text with a `# Databricks notebook source` header, and similar) get `.ipynb` **appended** to the full original filename so stems do not collide. Mixed-language notebooks (`%python`, `%scala`, `%sql`, and similar) are handled cell by cell.

### What changes (and what does not)

Typical fixes: magic commands, SQL cell result references (`_sqldf` and related), Databricks helpers (`dbutils.*`, `display()`), and migration notes for unsupported surfaces (for example RDD or streaming).

Do not expect variable renames, best-practice rewrites, or extra boilerplate that was not in the source, except a Snowpark Connect bootstrap cell when PySpark notebooks need session init before imports. Snowpark API runs skip that cell when SMA already rewrote the session and API surface.

### Prerequisites

- `uv` for scan and validation scripts
- Standalone GitHub workflow: `git` and `gh`
- Orchestrator mode: an existing conversion `Output/` tree that still contains notebooks

Path-specific notes: [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-deployment) and [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-notebook-migration).

## Conversion

Conversion is where the orchestrator picks a conversion type and migration status, then hands off to a path that owns the rewrite.

### What the orchestrator does

1. **Resolve conversion type and migration status.** Unset conversion type defaults to Snowpark Connect. Unset migration status is asked (`migrate` vs `already_migrated`). If config and your words disagree (for example config says Snowpark API but you ask for Connect), the skill confirms before continuing.
2. **Dispatch by path.**

| Migration status | Conversion type | Continues in |
| --- | --- | --- |
| `migrate` | Snowpark Connect (default) | [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect) |
| `migrate` | Snowpark API | [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-conversion) |
| `already_migrated` | Snowpark Connect | [Resume](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-resume) |
| `already_migrated` | Snowpark API | [Post-conversion pipeline](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-validation) |

Expand

Show lessSee more

3. **Pass project context.** Source, output, email, company, and project name go to the child path. After dispatch, that path owns the run and its final summary. Control does not return to the orchestrator until the path finishes or you abort.
4. **Language routing inside the path.** Snowpark Connect supports PySpark, Spark Scala, and Spark Java. Snowpark API is Python only; Scala is offered a switch to Connect.

### What you should expect

- A timestamped conversion workspace (Connect) or an SMA output layout (API).
- Original sources left unchanged; work happens on a copy.
- Reports, inline markers for remaining work, and resume state for interrupted runs.
- Progress dashboard on local Desktop/CLI Connect runs (not in Snowsight sandbox).

### Where to go next

| Path | Conversion detail |
| --- | --- |
| Snowpark Connect | [Conversion](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-conversion) |
| Snowpark API | [Conversion](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-conversion) |
| Snowsight single-file | [Using the migration agent in Snowsight](/migrations/sma-docs/migrating-with-cortex-code/using-the-migration-agent-in-snowsight) |

Expand

Show lessSee more

## Validation

Validation covers already-migrated workflows, direct SMA maintenance intents, and optional parity checks after conversion. The orchestrator either routes you into a path’s validation pipeline or, when you supply a fully specified converted workload, into a language-specific validator.

### What the orchestrator does

1. **Already-migrated output.** You provide (or confirm) an output path that contains `Output/` and `Reports/`. The skill resolves legacy SMA layouts when needed, then dispatches to the matching path’s post-conversion or validation entry.
2. **Direct SMA intents.** Phrases such as “open sma dashboard”, “fix ewis”, “run stage conversion”, or “resume dvp” force Snowpark API + already-migrated, skip the SMA CLI check, and run only the requested post-conversion steps. See [Spark to Snowpark API](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-validation).
3. **Fully specified validation.** When you supply a converted root with `Output/`, the original source, explicit entrypoints, matching source paths, a Snowflake connection, and a model, the orchestrator skips normal config and teardown prompts and loads a validator by entrypoint language (Python, Scala, or Java). Mixed JVM and Python entrypoints are not one batch.
4. **Optional validation after Connect conversion.** After a successful Connect migration, the Connect path can offer end-to-end synthetic validation. That offer and the validator itself are documented on the Connect page.

### What you should expect

- Synthetic or harness-based checks, not full business data acceptance.
- On Snowpark API: EWI dashboard, optional EWI fixer, stage path rewrite, and DVP.
- On Snowpark Connect: optional parity-style validation artifacts under the conversion folder.
- Clear next steps to test with real data yourself.

### Where to go next

| Path | Validation detail |
| --- | --- |
| Snowpark Connect | [Validation](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-validation) |
| Snowpark API | [Validation](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-api#label-coco-api-validation) |

Expand

Show lessSee more

## Deployment

Deployment is a separate intent. The orchestrator skips conversion routing and dispatches to a deploy skill.

### What the orchestrator does

1. **Match the deploy target** from your prompt (notebook, code bundle, or dbt).
2. **Pass deploy context** such as project directory, main file or entrypoint, database, schema, stage, warehouse, object name, and connection.
3. **Hand off.** The deploy skill runs its own blocking approvals and owns its final summary.

### Deployment targets

#### Deploy as a Notebook

Expect stage upload of a notebook project, a `NOTEBOOK` object, and a Snowsight link. Optional headless validation uses `EXECUTE NOTEBOOK`.

See [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook).

#### Deploy as a Code Bundle

Expect either a durable `CODE BUNDLE` for a migrated project or an inline Spark-type code bundle submission for a raw Spark project. Code Bundles may require account enablement.

See [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle).

#### Migrate to dbt

Expect a generated dbt project, parity checks, grant approval, then handoff to Snowflake dbt deploy.

See [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt).

For a short comparison of the three targets, see [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns).

## Related

- [Getting started](/migrations/sma-docs/migrating-with-cortex-code/getting-started)
- [Migrating to Snowpark Connect walkthrough](/migrations/sma-docs/use-cases/migrating-to-snowpark-connect-walkthrough)
- [SMA application](/migrations/sma-docs/sma-application/README)

For questions about the spark-migration skill, contact [sma-support@snowflake.com](mailto:sma-support@snowflake.com).
