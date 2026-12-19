description:
:   Detailed end-to-end Snowpark API path: SMA CLI conversion, EWI dashboard, stage conversion, DVP validation, and deployment handoff.

# Spark to Snowpark API with the Snowflake CoCo migration skill

This page is the end-to-end walkthrough for the **Snowpark API** path (the bundled `snowpark-api` sub-skill). It rewrites PySpark to the native [Snowpark Python API](/developer-guide/snowpark/index) (`snowflake.snowpark`, snake\_case) using the [Snowpark Migration Accelerator (SMA)](/migrations/sma-docs/general/getting-started/README) CLI, then runs a post-conversion pipeline.

This path is an **explicit opt-in**. The default path remains [Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect). For orchestrator routing, see [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration).

## When this path runs

The skill routes here only when you clearly ask for it, for example:

- “SMA”, “SMA CLI”, “run sma”, “Snowpark API”, or a `snowflake.snowpark` rewrite
- Work on already-migrated SMA output (“open sma dashboard”, “fix ewis”, “run stage conversion”, “resume dvp”)
- Project config with `conversion_type` set to `snowpark-api`

If intent is ambiguous, the skill asks. It never silently defaults to this path.

**Languages:** Python (PySpark) only. If Scala is detected, you are prompted to switch to Snowpark Connect.

### Example prompts

```
/spark-migration migrate [path] to snowpark-api using the SMA CLI
```

```
/spark-migration I already ran SMA on [path]; continue with the Snowpark API post-conversion pipeline
```

```
/spark-migration open the SMA dashboard for [path]
```

## Prerequisites

- Verified SMA CLI binary (`sma`). The orchestrator searches PATH and common install locations, saves `sma_cli_path`, and stops if none is found.
- Git (for the post-conversion branch workflow).
- Project fields: input folder, output folder, email, company, project name.
- Input for a fresh SMA run should be a **directory** of PySpark files (not a single notebook path alone).
- For DVP: both the original input path and the SMA output path, plus a Snowflake connection for running tests.

## Configuration

Project config lives at `{skill_directory}/configurations/{project_name}.json` (managed by the skill; avoid hand-editing).

**Shared keys:** `project_name`, `input_folder`, `output_folder`, `email`, `company`, `conversion_type`, `migration_status` (`migrate` or `already_migrated`), `run_notebook_migration`.

**Snowpark API keys:**

| Key | Values | Default | Used for |
| --- | --- | --- | --- |
| `sql_flavor` | `SparkSql`, `HiveSql`, `Databricks` | `SparkSql` | SMA `-f` |
| `enable_jupyter_conversion` | `yes` / `no` | `yes` | SMA `-x` when `no` |
| `generate_checkpoints` | `yes` / `no` | `yes` | SMA `-d` when `no` |
| `run_ewi_fixer` | `yes` / `no` | `yes` | EWI fixer step |
| `run_ewi_fixer.ewi_comments` | `mark` / `remove` | `mark` | Comment handling |
| `run_ewi_fixer.ewi_scope` | `only_pending`, `retry_not_resolved`, `all_reset` | `only_pending` | Fixer scope |
| `run_stage_conversion` | `yes` / `no` | `yes` | Stage path rewrite |
| `run_stage_conversion.stage_name` | string | `migration_stage` | Stage prefix |
| `run_dvp_orchestrator` | `yes` / `no` | `yes` | Data validation pipeline |

Expand

Show lessSee more

Gated steps: `no` skips; `yes` uses saved values; unset asks once and persists.

## Assessment

This path does not produce the Snowpark Connect HTML readiness report. Visibility into readiness comes from:

- SMA conversion reports (`Issues.csv` and inventories)
- The interactive EWI dashboard after conversion

For a Connect-style readiness assessment, use [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect#label-coco-connect-assessment) or [Using Snowflake CoCo for assessment](/migrations/sma-docs/use-cases/spark-migration-assessment-walkthrough).

## Conversion (SMA CLI)

### Validate the SMA CLI

The skill loads `sma_cli_path`, re-runs detection if needed, and requires an executable binary before continuing.

### Collect CLI options

It reads or asks for Jupyter conversion, SQL flavor, and checkpoints, then derives SMA flags (`-x`, `-f`, `-d`). License acceptance (`-y`) is always passed.

### Run SMA in the background

Canonical form:

```
sma -i {input} -o {output} -e {email} -c {company} -p {project} -y [flags]
```

The skill polls for progress. Success is a successful conversion message plus exit code 0. If there is no new output for a long stretch (about 10 minutes), it asks whether to wait or abort. Non-zero exits surface the error and ask whether to retry.

### Resolve the output layout

| Version | Layout | How it is resolved |
| --- | --- | --- |
| v1 | `{output}/Conversion-<timestamp>/` | Most recent `Conversion-*` folder; `.snowma` metadata can pin the path |
| v2 | `{output}/sma-output/` | Use `sma-output/` as the workload root |
| v3 | `{output}/Conversion_SnowparkAPI/sma-code-process-<timestamp>/` | Always `Conversion_SnowparkAPI` for this path |

Expand

Show lessSee more

The workload root must contain `Output/`, `Reports/`, and `Reports/Issues.csv`. A missing `Issues.csv` means conversion failed silently: check `Logs/` and treat the run as failed. The skill does not copy those folders upward out of the resolved root.

### Hand off

After a successful SMA run, control moves to the post-conversion pipeline (validation section below).

## Validation (post-conversion pipeline)

After conversion, or when you start from already-migrated SMA output, the pipeline runs these steps. Treat DVP as synthetic validation, not full data acceptance testing.

### Initialize Git

- If needed: `git init`, keep pristine SMA output on `main`, and do later edits on `sma/migration-process`.
- If the repo is dirty, you choose stash, commit, or abort.

### EWI dashboard

The skill builds an interactive local dashboard from `Reports/Issues.csv` (and dependency inventories when present), starts a local server, and opens the browser. Modules typically include EWI Tracker, File Tracker, and Dependency Tracker. Data is stored in `sma_storage.sqlite3` under the workload root (`Reports/` must be at that root, not only under a nested `sma-output/Reports/`).

### Notebook migration (optional)

Gated by `run_notebook_migration`. When notebooks are present, the skill can convert Jupyter and Databricks notebook formats in place and record counts. On the Snowpark API path, SMA has usually already rewritten PySpark to Snowpark; notebook migration then polishes Snowflake Workspace `.ipynb` formatting, or converts remaining Databricks file formats to `.ipynb`. For standalone prompts, naming rules, and what the skill changes, see [Notes on notebook migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration#label-coco-e2e-notebook-migration).

### EWI fixer (optional)

Gated by `run_ewi_fixer`. It resolves issue comments using the dashboard database:

- Comment handling: `mark` (`[FIXED]` / `[NOT-FIXED]`) or `remove`
- Scope: pending only, retry not resolved, reset all, or a specific EWI code
- Compiles updated files and commits on the migration branch

### Stage conversion (optional)

Gated by `run_stage_conversion`. The skill:

1. Scans `.py` and `.ipynb` (Python cells) for embedded paths (`s3://`, `hdfs://`, local, relative, existing `@STAGE/` forms).
2. Asks for a stage prefix (default `migration_stage` in pipeline mode).
3. Shows a dry-run preview and waits for approval.
4. Rewrites paths to `@PREFIX/...` forms and writes CSV/JSON replacement reports.
5. Flags dynamic paths that need manual revision.

### Data validation pipeline (DVP) (optional)

Gated by `run_dvp_orchestrator` (default yes). High-level flow:

1. Detect SMA paths and validate structure.
2. Create `dvp/` workspace (overwrite / merge / abort if it exists).
3. Copy source and migrated trees.
4. Convert notebooks to scripts for testing when needed.
5. Bootstrap a shared virtual environment.
6. Generate an ASG (hard gate: failure blocks later steps).
7. Identify entrypoints, adapt sessions, infer I/O schemas, and generate synthetic data.
8. Generate pytest suites, run source then migrated tests, and iterate fixes on migrated failures (bounded attempts).
9. Print a per-step Done / Skipped / Failed summary.

Workspace layout includes `dvp/01-source`, `02-migrated`, `03-tests`, and `04-results`.

### Re-open dashboard and final summary

The pipeline re-opens the dashboard and prints a fixed-format summary table (conversion, dashboard, notebook migration, EWI fixer, stage conversion, DVP, reopen). Direct intents run only the requested subset:

| You say | Typical steps |
| --- | --- |
| open sma dashboard | Git + dashboard (if missing/stale) + reopen |
| fix ewis | Git + dashboard if needed + EWI fixer + reopen |
| run stage conversion | Git + stage conversion + reopen |
| resume dvp | Git + DVP + reopen |

Expand

Show lessSee more

## Results and artifacts

| Artifact | Location |
| --- | --- |
| Converted Snowpark Python | `{output}/Output/` |
| EWI issues | `{output}/Reports/Issues.csv` |
| Inventories | `{output}/Reports/InputFilesInventory.csv`, `ArtifactDependencyInventory.csv` |
| EWI database | `{output}/sma_storage.sqlite3` |
| Dashboard | `{output}/sma-dashboard/` |
| DVP workspace | `{output}/dvp/` |
| Git branches | `main` (pristine SMA), `sma/migration-process` (fixes) |

Expand

Show lessSee more

## Deployment

When converted Snowpark API output is ready to publish:

| Target | Page |
| --- | --- |
| Notebook | [Deploy as a Notebook](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/notebook) |
| Code Bundle | [Deploy as a Code Bundle](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/code-bundle) |
| dbt | [Migrate to dbt](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns/dbt) |

Expand

Show lessSee more

## Known stopping points

- SMA CLI missing or not executable
- SMA non-zero exit or long silence with no new output
- Output layout unresolved or `Issues.csv` missing
- Dirty Git repo when you choose abort
- Dashboard generation failure (blocks later pipeline steps)
- DVP ASG failure (blocks downstream DVP steps)
- Missing bundled skill files (reinstall spark-migration)

## Related

- [Agentic end-to-end migration](/migrations/sma-docs/migrating-with-cortex-code/end-to-end-migration)
- [Spark to Snowpark Connect](/migrations/sma-docs/migrating-with-cortex-code/spark-to-snowpark-connect)
- [Deployment patterns](/migrations/sma-docs/migrating-with-cortex-code/deployment-patterns)
- [Snowpark Migration Accelerator](/migrations/sma-docs/general/getting-started/README)
- [Snowpark Developer Guide](/developer-guide/snowpark/index)
